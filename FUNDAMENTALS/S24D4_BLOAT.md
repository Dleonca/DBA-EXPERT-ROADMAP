# Hinchazón (*bloat*) en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el origen de las versiones muertas (MVCC) se estudió en [S11D3](S11D3_MVCC.md); la estructura de páginas y tuplas, en [S17D3](S17D3_PAGINAS_TUPLAS.md); `VACUUM`, `VACUUM FULL` y sus alternativas, en [S17D4](S17D4_VACUUM.md) (sección 5.2) y [S24D3](S24D3_VACUUM_AVANZADO.md); la reconstrucción de índices, en [S24D2](S24D2_REINDEX.md). Este documento estudia la **hinchazón** de tablas e índices de forma integral: su **definición** (espacio ocupado que no contiene datos vivos útiles) y sus **componentes** (tuplas muertas, espacio libre reutilizable, relleno por `fillfactor`, páginas vacías); sus **causas**; sus **efectos** reales y cuándo importan; los **métodos de medición** (exactos con `pgstattuple`, aproximados con `pgstattuple_approx`, estimaciones estadísticas a partir de los catálogos, el mapa de espacio libre) y sus limitaciones; la **eliminación** (`VACUUM`, `VACUUM FULL`, `CLUSTER`, `pg_repack`, `pg_squeeze`, `REINDEX CONCURRENTLY`, particionado) y cómo elegir; y la **prevención**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En PostgreSQL, cada `UPDATE` crea una nueva versión de la fila y cada `DELETE` deja la antigua como muerta. `VACUUM` marca ese espacio como **reutilizable**, pero, salvo las páginas vacías del final de la tabla, **no lo devuelve** al sistema operativo. El resultado es que una tabla o un índice pueden ocupar mucho más espacio del que necesitan sus datos vivos: eso es la **hinchazón** (*bloat*).

Cierta cantidad de espacio libre es **normal y deseable**: permite que las nuevas versiones (sobre todo las HOT) se escriban en la misma página. El problema aparece cuando la hinchazón es **excesiva** o **creciente**:

- Tablas de 50 GB con 5 GB de datos vivos.
- Índices diez veces mayores de lo necesario.
- Recorridos secuenciales que leen páginas casi vacías.
- Copias de seguridad y réplicas más grandes y lentas.

El DBA necesita **medir** correctamente la hinchazón (no todas las cifras que circulan son fiables), **decidir** cuándo actuar, **eliminarla** con el método adecuado y, sobre todo, **prevenirla** atacando sus causas.

---

## 2. Fundamentos y conceptos

### 2.1. Componentes del espacio de una tabla

| Componente | Descripción | ¿Problemático? |
| --- | --- | --- |
| **Tuplas vivas** | Datos visibles | No |
| **Tuplas muertas** | Versiones no visibles para ninguna transacción, pendientes de `VACUUM` | Sí si se acumulan (autovacuum insuficiente u horizonte retenido) |
| **Espacio libre reutilizable** | Espacio liberado por `VACUUM`, registrado en el **mapa de espacio libre** (FSM) | Normal en cierta medida; excesivo tras borrados masivos |
| Relleno de **`fillfactor`** | Espacio reservado intencionadamente en cada página | No (es deliberado) |
| Cabeceras, punteros de línea, alineación | Sobrecoste estructural ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 5.1) | No (inevitable, aunque el orden de columnas lo influye) |
| Páginas vacías al final | Se devuelven con el truncado de `VACUUM` | No |

**Hinchazón** = espacio total − (tuplas vivas + sobrecoste estructural + relleno deliberado). En la práctica se mide como el espacio que se recuperaría al reescribir la relación.

### 2.2. Causas

| Causa | Mecanismo |
| --- | --- |
| **Autovacuum insuficiente** | Las tuplas muertas se acumulan más rápido de lo que se limpian; las nuevas versiones no encuentran espacio libre y la tabla crece ([S17D5](S17D5_AUTOVACUUM.md)) |
| **Horizonte retenido** | Transacciones largas, `idle in transaction`, *slots* inactivos, transacciones preparadas o `hot_standby_feedback`: `VACUUM` no puede eliminar nada reciente ([S22D3](S22D3_SESIONES.md)) |
| **Actualizaciones o borrados masivos** | Un `UPDATE` de toda la tabla la duplica; un `DELETE` del 80 % deja la tabla con el mismo tamaño |
| **Actualizaciones no HOT** | Crean entradas nuevas en todos los índices → hinchazón de índices ([S24D2](S24D2_REINDEX.md)) |
| **Patrón cola** | Inserción por un extremo y borrado por el otro: índices con páginas casi vacías |
| **Autovacuum cancelado** repetidamente | DDL o bloqueos frecuentes |
| Valores TOAST actualizados | Hinchazón de la tabla TOAST |
| Tablas temporales o DDL intenso | Hinchazón de catálogos ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md)) |

### 2.3. Efectos

| Efecto | Cuándo importa |
| --- | --- |
| **Espacio en disco** | Siempre que el almacenamiento sea un recurso limitado o caro; también multiplica copias y réplicas |
| **Recorridos secuenciales** más lentos | Tablas que se recorren completas (informes, `count(*)`, consultas sin índice adecuado) |
| **Caché menos eficaz** | Las páginas medio vacías ocupan `shared_buffers` y la caché del SO con pocos datos útiles |
| **Índices más profundos y grandes** | Más páginas leídas por búsqueda, peor uso de la caché |
| `VACUUM` más largo | Recorre más páginas |
| **Copias de seguridad** y restauraciones más lentas | Copias físicas (se copia el espacio hinchado) |
| Recorridos de índice "solo índice" menos eficaces | Si el mapa de visibilidad no está al día |

Una tabla con hinchazón moderada que se accede siempre por índice y cuyo espacio libre se reutiliza puede **no merecer** intervención; una tabla recorrida completa cada pocos minutos con un 70 % de hinchazón sí.

### 2.4. Métodos de medición

| Método | Precisión | Coste | Observaciones |
| --- | --- | --- | --- |
| **`pgstattuple(tabla)`** | **Exacta** | **Lee la tabla completa** | Devuelve tamaño, tuplas vivas y muertas (número y bytes), espacio libre |
| **`pgstattuple_approx(tabla)`** | Aproximada | Omite las páginas *all-visible* (usa el FSM para ellas) | Mucho más rápida en tablas con mapa de visibilidad al día |
| **`pgstatindex(índice)`** | Exacta para B-tree | Lee el índice completo | `avg_leaf_density` ([S24D2](S24D2_REINDEX.md), sección 3.3) |
| **Estimaciones estadísticas** | Orientativa | Muy bajo (solo catálogos y estadísticas) | Calculan el tamaño "esperado" a partir de `reltuples`, el ancho medio de las columnas (`pg_stats.avg_width`) y el sobrecoste por tupla y página, y lo comparan con el real; dependen de estadísticas recientes y fallan con columnas sin estadísticas, TOAST o tipos especiales |
| `pg_stat_user_tables.n_dead_tup` | Solo tuplas muertas (estimación) | Nulo | No mide el espacio libre ya limpiado |
| **`pg_freespacemap`** (`pg_freespace(tabla)`) | Espacio libre registrado por página | Bajo | Útil para ver cuánto espacio reutilizable hay |
| Comparación con una copia reescrita | Exacta | Alto | En un entorno de pruebas |

Lo habitual es usar una **estimación estadística** para detectar candidatos en toda la base, y **`pgstattuple_approx`/`pgstatindex`** para confirmar antes de actuar.

---

## 3. Arquitectura y componentes

### 3.1. Métodos de eliminación

| Método | Qué hace | Bloqueo | Espacio adicional | Devuelve espacio al SO |
| --- | --- | --- | --- | --- |
| **`VACUUM`** | Marca las tuplas muertas como reutilizables; trunca páginas vacías del final | `SHARE UPDATE EXCLUSIVE` | No | Solo las páginas finales |
| **`VACUUM FULL`** | Reescribe la tabla y sus índices compactos | **`ACCESS EXCLUSIVE`** todo el tiempo | Tamaño final | Sí |
| `CLUSTER` | Como `VACUUM FULL`, ordenando por un índice | `ACCESS EXCLUSIVE` | Tamaño final | Sí |
| **`pg_repack`** | Crea una copia, captura los cambios con disparadores, reconstruye índices y conmuta | Breves al inicio y al final | Tamaño final + registro de cambios | Sí |
| `pg_squeeze` | Similar, usando decodificación lógica; puede programarse | Breves | Similar | Sí |
| **`REINDEX CONCURRENTLY`** | Solo índices | Breves | Tamaño del índice | Sí (para los índices) |
| **Particionado + `DROP`/`DETACH`** | Elimina particiones completas | Breve | No | Sí |
| `TRUNCATE` | Vacía la tabla | `ACCESS EXCLUSIVE` | No | Sí |
| Recrear y copiar (`CREATE TABLE AS` + intercambio) | Manual | Según el procedimiento | Tamaño final | Sí |

### 3.2. Cómo elegir

| Situación | Método |
| --- | --- |
| Hinchazón por tuplas muertas pendientes | `VACUUM` (y corregir por qué autovacuum no llegaba) |
| Espacio libre que se **volverá a usar** (la tabla crece) | No hacer nada: el espacio se reutilizará |
| Tabla con mucho espacio libre que **no** se reutilizará (tras purgar el histórico), con ventana disponible | `VACUUM FULL` |
| Igual, **sin ventana** (tabla en uso continuo) | `pg_repack` o `pg_squeeze` |
| Solo los índices hinchados | `REINDEX CONCURRENTLY` |
| Purga periódica de datos antiguos | **Particionado** por tiempo y eliminación de particiones (prevención) |
| Tabla pequeña | `VACUUM FULL` (segundos) |

Requisitos de `pg_repack`: la extensión instalada en la base, una **clave primaria o única no nula**, espacio para la copia y que no haya DDL concurrente sobre la tabla; genera WAL equivalente a reescribir la tabla.

---

## 4. Funcionamiento interno

### 4.1. Por qué un `DELETE` masivo no reduce la tabla

```text
Antes:  [páginas 1..1000 llenas de filas vivas]                           tamaño 8 MB
DELETE del 80 % de las filas (repartidas por toda la tabla) + VACUUM:
Después:[páginas 1..1000, cada una con un 20 % de filas vivas y 80 % libre] tamaño 8 MB
```

`VACUUM` solo puede truncar las páginas **vacías del final**. Si las filas vivas están repartidas, todas las páginas siguen en uso. El espacio libre se reutilizará en las siguientes inserciones; si no las hay, solo una reescritura devuelve el espacio.

### 4.2. Por qué la tabla crece aunque haya espacio libre

1. Una actualización necesita espacio para la nueva versión.
2. Busca primero en la **misma página** (para que sea HOT); si no hay, consulta el **FSM**.
3. Si el FSM no tiene información (las páginas aún no se han vaciado) o las páginas libres están por debajo del espacio necesario, **amplía** la tabla.

Si autovacuum va retrasado, el FSM no refleja el espacio que existirá tras la limpieza: la tabla crece aunque, en régimen, no lo necesitaría. Por eso la hinchazón suele **estabilizarse** en un nivel que depende de la relación entre la velocidad de modificación y la de limpieza.

---

## 5. Conceptos técnicos importantes

### 5.1. Prevención

| Medida | Efecto |
| --- | --- |
| **Autovacuum ajustado** (umbrales por tabla, coste, trabajadores) | Las tuplas muertas se limpian antes de forzar el crecimiento |
| **Horizonte despejado** | Tiempos máximos (`idle_in_transaction_session_timeout`, `transaction_timeout`), vigilancia de *slots* y réplicas |
| **HOT** y `fillfactor` | Menos hinchazón de índices; poda dentro de la página |
| **Particionado** y eliminación de particiones | Purgas sin tuplas muertas |
| **Lotes** en modificaciones masivas, con `VACUUM` entre lotes | El espacio se reutiliza dentro de la operación |
| Evitar `UPDATE` que no cambian nada | Sin versiones innecesarias (`WHERE col IS DISTINCT FROM nuevo_valor`) |
| Claves secuenciales (UUID v7, `bigint` identidad) en lugar de aleatorias | Índices más compactos |
| Orden de columnas | Menos relleno por alineación (en el diseño inicial) |
| Vigilancia periódica | Detectar tendencias antes de que el problema sea grande |

### 5.2. Hinchazón en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Origen principal | Versiones muertas en la tabla (MVCC) | Espacio libre por borrados (HWM alta) |
| Limpieza de versiones | `VACUUM` | No aplica (*undo*) |
| Compactación en línea | `pg_repack`, `pg_squeeze` (extensiones) | **`ALTER TABLE ... SHRINK SPACE`** (ASSM), `ALTER TABLE ... MOVE ONLINE` (12.2+), redefinición en línea (`DBMS_REDEFINITION`) |
| Índices | `REINDEX CONCURRENTLY` | `ALTER INDEX ... REBUILD ONLINE`, `SHRINK SPACE`, `COALESCE` |
| Asesor | No nativo | *Segment Advisor* (Semana 25) |

---

## 6. Ejemplos ilustrativos

### 6.1. Medición exacta y aproximada

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;

SELECT pg_size_pretty(table_len) AS tamano, tuple_percent, dead_tuple_percent, free_percent
FROM   pgstattuple('app.sesiones_web');

SELECT pg_size_pretty(table_len) AS tamano, approx_tuple_percent, dead_tuple_percent, approx_free_percent
FROM   pgstattuple_approx('app.sesiones_web');
```

```text
 tamano | tuple_percent | dead_tuple_percent | free_percent
--------+---------------+--------------------+--------------
 38 GB  |         11.84 |               2.10 |        84.31
```

Lectura: solo el 12 % del espacio contiene filas vivas; el 84 % es espacio libre (ya limpiado). Si la tabla no va a recuperar ese volumen de datos, es candidata a reescritura en línea.

### 6.2. Estimación rápida de candidatos (orientativa)

```sql
-- Comparación entre el tamaño real y una estimación del tamaño de las tuplas vivas
SELECT c.oid::regclass AS tabla,
       pg_size_pretty(pg_relation_size(c.oid))                           AS tamano_real,
       pg_size_pretty((c.reltuples * (24 + 4 + COALESCE(w.ancho, 0)))::bigint) AS estimado_vivo,
       ROUND(100 * (1 - (c.reltuples * (24 + 4 + COALESCE(w.ancho, 0))) / NULLIF(pg_relation_size(c.oid), 0))) AS pct_hinchazon_aprox
FROM   pg_class c
JOIN   pg_namespace n ON n.oid = c.relnamespace
LEFT   JOIN (SELECT schemaname, tablename, SUM(avg_width) AS ancho
             FROM pg_stats GROUP BY schemaname, tablename) w
       ON w.schemaname = n.nspname AND w.tablename = c.relname
WHERE  c.relkind = 'r' AND n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    pg_relation_size(c.oid) > 1024 * 1024 * 1024
ORDER  BY pg_relation_size(c.oid) - c.reltuples * (24 + 4 + COALESCE(w.ancho, 0)) DESC
LIMIT  20;
```

Estimación deliberadamente simple (cabecera de 24 bytes y puntero de 4 por tupla, sin alineación, `fillfactor`, nulos ni TOAST): sirve para **ordenar** candidatos, no para dar cifras exactas. Las consultas de estimación más completas que circulan en la comunidad (y las de herramientas como `check_postgres` o los exportadores de monitoreo) tienen en cuenta más factores, pero siguen siendo aproximadas.

### 6.3. Espacio libre registrado en el FSM

```sql
CREATE EXTENSION IF NOT EXISTS pg_freespacemap;
SELECT COUNT(*) AS paginas, pg_size_pretty(SUM(avail)) AS libre_registrado
FROM   pg_freespace('app.sesiones_web');
```

### 6.4. Reescritura en línea con `pg_repack`

```bash
pg_repack --dbname=erp --table=app.sesiones_web --jobs=2 --wait-timeout=60 --no-kill-backend
```

### 6.5. Solo los índices

```sql
SET lock_timeout = '5s';
REINDEX INDEX CONCURRENTLY app.sesiones_web_caduca_idx;
```

### 6.6. Purga sin hinchazón mediante particiones

```sql
-- En lugar de: DELETE FROM app.sesiones_web WHERE caduca < now() - interval '30 days';
ALTER TABLE app.sesiones_web DETACH PARTITION app.sesiones_web_2026_10 CONCURRENTLY;
DROP TABLE app.sesiones_web_2026_10;
```

### 6.7. Evitar actualizaciones que no cambian nada

```sql
UPDATE app.clientes c
SET    segmento = s.segmento
FROM   staging.segmentos s
WHERE  s.cliente_id = c.id
AND    c.segmento IS DISTINCT FROM s.segmento;     -- sin esta condición, se crea una versión nueva de cada fila
```

### 6.8. Seguimiento de la tendencia

```sql
-- Guardar periódicamente (por ejemplo, semanalmente con pg_cron) el tamaño y las filas vivas estimadas
INSERT INTO dba_mon.historico_tamanos (fecha, tabla, tamano, filas_estimadas)
SELECT now(), c.oid::regclass::text, pg_total_relation_size(c.oid), c.reltuples::bigint
FROM   pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE  c.relkind = 'r' AND n.nspname = 'app';
```

Una tabla cuyo tamaño crece mucho más que su número de filas está acumulando hinchazón.

---

## 7. Enfoque profesional DBA

- **Medir con el método adecuado**: estimaciones para detectar, `pgstattuple_approx`/`pgstatindex` para confirmar; conocer las limitaciones de cada uno.
- **Decidir según el efecto**: actuar cuando la hinchazón afecta al rendimiento, al espacio o a las copias, no por una cifra aislada.
- **Elegir el método de eliminación**: `VACUUM` si son tuplas muertas, `pg_repack`/`pg_squeeze` en línea, `VACUUM FULL` en ventana, `REINDEX CONCURRENTLY` para índices, particionado para purgas.
- **Atacar las causas**: autovacuum, horizonte, actualizaciones masivas, actualizaciones no HOT, patrones de claves.
- **Prevenir** desde el diseño (particionado, `fillfactor`, lotes) y **vigilar tendencias**.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tomar una estimación como cifra exacta | Intervenciones innecesarias | Confirmar con `pgstattuple*` |
| `pgstattuple` sobre tablas enormes en horas de carga | E/S intensa | `pgstattuple_approx` o ventana |
| `VACUUM FULL` en producción sin ventana | Bloqueo total de la tabla | `pg_repack` |
| Reescribir sin corregir la causa | La hinchazón vuelve | Diagnóstico previo |
| Reescribir una tabla que volverá a crecer | Beneficio temporal | No actuar |
| `pg_repack` sin espacio suficiente | Volumen lleno | Espacio para la copia |
| `pg_repack` con DDL concurrente | Fallo o bloqueos | Coordinar |
| Purgas con `DELETE` masivo recurrentes | Hinchazón cíclica | Particionado |
| `UPDATE` masivos de columnas indexadas | Hinchazón de índices | Lotes, revisar el diseño |
| Ignorar las tablas TOAST | Hinchazón oculta | Medir también TOAST |

---

## 9. Resumen conceptual

- La **hinchazón** es el espacio de una tabla o índice que no contiene datos vivos útiles: tuplas **muertas** pendientes de limpieza y espacio **libre** que no se reutiliza; el relleno de `fillfactor` y cierto espacio libre son normales.
- Sus causas son **autovacuum insuficiente**, **horizonte retenido**, **modificaciones masivas**, **actualizaciones no HOT**, patrones de cola y cancelaciones de autovacuum.
- Sus efectos (espacio, recorridos, caché, índices, copias) determinan si merece intervención.
- Se mide con **`pgstattuple`** (exacta, costosa), **`pgstattuple_approx`**, **`pgstatindex`**, **estimaciones estadísticas** (rápidas, orientativas) y el **FSM**.
- Se elimina con `VACUUM` (reutilización), **`VACUUM FULL`**/`CLUSTER` (bloqueo total), **`pg_repack`**/`pg_squeeze` (en línea), **`REINDEX CONCURRENTLY`** (índices) o **particionado**.
- Se previene con autovacuum ajustado, horizonte despejado, HOT y `fillfactor`, particionado, lotes, claves secuenciales y vigilancia de tendencias.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming: Recovering Disk Space](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-SPACE-RECOVERY)
- [PostgreSQL 17 — pgstattuple](https://www.postgresql.org/docs/17/pgstattuple.html)
- [PostgreSQL 17 — pg_freespacemap](https://www.postgresql.org/docs/17/pgfreespacemap.html)
- [PostgreSQL 17 — Free Space Map](https://www.postgresql.org/docs/17/storage-fsm.html)
- [PostgreSQL 17 — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/17/storage-hot.html)
- [pg_repack — documentación](https://reorg.github.io/pg_repack/)
- [pg_squeeze — repositorio](https://github.com/cybertec-postgresql/pg_squeeze)
