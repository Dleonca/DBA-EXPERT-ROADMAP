# Diseño de índices

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** las reglas básicas (selectividad, orden de columnas, cobertura, sargabilidad, índices no usados) se estudiaron en [S13D1](S13D1_SQL_TUNING_BASICO.md); los índices sobre claves foráneas, en [S2D3](S2D3_CARDINALIDAD_RELACIONES.md) (sección 5.3); los índices para `EXISTS`, funciones de ventana, consultas recursivas y vistas materializadas, en [S5D3](S5D3_EXISTS_OPERADORES.md), [S6D1](S6D1_WINDOW_FUNCTIONS.md), [S6D3](S6D3_CONSULTAS_RECURSIVAS.md) y [S6D5](S6D5_VISTAS_MATERIALIZADAS.md); los tipos de índice de esta semana, en [S35D1](S35D1_BTREE_AVANZADO.md), [S35D2](S35D2_INDICES_PARCIALES.md), [S35D3](S35D3_GIN_GIST.md) y [S35D4](S35D4_INDICES_ORACLE.md). Este documento cierra la semana con un **método de diseño de índices** aplicable a ambos motores: partir de la **carga de trabajo** (qué consultas, con qué frecuencia y peso); derivar los **caminos de acceso** necesarios; diseñar **índices compuestos** con una regla explícita (igualdad, orden, rango) y decidir la **cobertura**; **consolidar** índices para servir a varias consultas; tener en cuenta el **coste de escritura**, el espacio y la memoria; integrar el diseño con el **particionado**; **validar** antes de crear (índices hipotéticos, invisibles, planes); **medir** después; y **gobernar** el inventario (duplicados, redundantes, no usados, documentación). Incluye los **antipatrones** más frecuentes. Versiones de referencia: **PostgreSQL 17** (notas sobre la **18**) y **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Los índices son la palanca de rendimiento más potente y también la más maltratada:

- se crean a ciegas, uno por columna o "por si acaso";
- se duplican porque nadie revisa los que ya existen;
- se olvidan cuando cambian las consultas.

El resultado típico es una tabla con quince índices de los que cinco se usan, escrituras lentas, `VACUUM` y copias más largos, y las consultas críticas aún sin el índice que necesitan.

Diseñar índices es una disciplina de **ingeniería**: parte de datos sobre la carga de trabajo, aplica reglas explícitas, se valida antes de producción y se revisa periódicamente. El método es el mismo en PostgreSQL y en Oracle; cambian las herramientas y algunos tipos de índice.

---

## 2. Fundamentos y conceptos

### 2.1. Partir de la carga de trabajo

| Fuente | PostgreSQL | Oracle |
| --- | --- | --- |
| Consultas por tiempo total | `pg_stat_statements` (`total_exec_time`, `calls`, `shared_blks_read`) | AWR/ASH (`SQL ordered by Elapsed Time`), `V$SQLSTATS` |
| Planes reales | `auto_explain`, `EXPLAIN (ANALYZE, BUFFERS)` | `DBMS_XPLAN.DISPLAY_CURSOR` con `ALLSTATS LAST` |
| Predicados por columna | Lectura de las consultas | **`SYS.COL_USAGE$`** vía `DBMS_STATS.REPORT_COL_USAGE` |
| Uso de índices | `pg_stat_user_indexes` | `DBA_INDEX_USAGE` |
| Escrituras por tabla | `pg_stat_user_tables` (`n_tup_ins/upd/del`, `n_tup_hot_upd`) | `DBA_TAB_MODIFICATIONS`, `V$SEGMENT_STATISTICS` |

| Principio | Detalle |
| --- | --- |
| Priorizar por **impacto** | Tiempo total = frecuencia × coste: una consulta de 5 ms ejecutada 2 millones de veces pesa más que un informe de 20 s diario |
| Mirar el **conjunto** | Diseñar para las consultas de una tabla en conjunto, no para cada consulta aislada |
| Considerar las **escrituras** | Una tabla con 5 000 inserciones por segundo tolera pocos índices |

### 2.2. Del predicado al camino de acceso

| Tipo de consulta | Camino de acceso deseado |
| --- | --- |
| Búsqueda por clave (pocas filas) | Índice con todas las columnas de igualdad |
| Rango acotado (pocas filas) | Igualdades + columna de rango al final |
| "Los N más recientes de X" | Igualdades + columna de ordenación, en el sentido del `ORDER BY` (evita ordenar, permite parar) |
| Agregación sobre muchas filas de un subconjunto | Índice de cobertura (*index-only* / *fast full scan*) o vista materializada |
| Unión por bucles anidados | Índice en la columna de unión de la tabla **interior** |
| Claves foráneas con borrados en el padre | Índice en la clave foránea del hijo |
| Subconjunto pequeño y caliente | Índice parcial (PostgreSQL) o emulación (Oracle) |
| Contención, arreglos, texto, rangos | Métodos especializados ([S35D3](S35D3_GIN_GIST.md)) |
| Recorridos masivos de una gran tabla | **Ningún índice**: recorrido completo, particionado, BRIN o *zone maps* |

### 2.3. Regla para índices compuestos: igualdad, orden, rango

```text
Columnas del índice, en este orden:
  1. Columnas con predicados de IGUALDAD (=, IN con pocos valores)
     — entre ellas, el orden importa poco para la búsqueda; prioriza las que comparten otras consultas
  2. Columnas de ORDENACIÓN (ORDER BY), en el mismo sentido (o el inverso completo)
  3. Columna de RANGO (>, <, BETWEEN, LIKE 'x%') — una; las posteriores solo filtran
  4. (Opcional) columnas para COBERTURA: INCLUDE en PostgreSQL; al final de la clave en Oracle
```

| Matiz | Detalle |
| --- | --- |
| Rango antes que orden | Si el rango es muy selectivo y el resultado pequeño, se puede preferir `igualdad + rango` y ordenar después |
| Selectividad de la primera columna | Importa menos de lo que suele creerse para la búsqueda; importa para compartir el índice con otras consultas y para el *skip scan* |
| `IN` con muchos valores | Se comporta como varias igualdades (PostgreSQL 17+ en un solo recorrido; Oracle con `INLIST ITERATOR`) |
| Columnas con `OR` | Mejor reescribir o tener índices separados combinables (*bitmap* en PostgreSQL, *OR expansion* en Oracle) |

### 2.4. Cobertura

| Aspecto | Detalle |
| --- | --- |
| Beneficio | Evitar el acceso a la tabla: decisivo cuando el acceso a la tabla es disperso (mala correlación o *clustering factor*) |
| PostgreSQL | `INCLUDE`; el *index-only scan* depende del **mapa de visibilidad** (tablas muy actualizadas tienen `Heap Fetches` altos) |
| Oracle | Columnas añadidas a la clave; *fast full scan* para agregaciones |
| Coste | Índice más ancho: más espacio, más memoria y escrituras; las columnas actualizadas a menudo en `INCLUDE` impiden HOT en PostgreSQL |
| Criterio | Cubrir solo las consultas **críticas y frecuentes**, no todas |

### 2.5. Consolidación

| Situación | Consolidación |
| --- | --- |
| Índices `(a)` y `(a, b)` | `(a)` es **redundante** (el compuesto sirve para `a` sola), salvo que `(a)` sea único, mucho menor y críticamente más rápido, o soporte una restricción |
| `(a, b)` y `(b, a)` | Necesarios solo si hay consultas con igualdad solo sobre `b` y el *skip scan* no basta |
| `(a, b)` y `(a, c)` | Valorar `(a, b, c)` si las consultas por `c` también filtran por `a` y no hay rango en `b` |
| Índice de clave primaria y otro con la misma columna inicial | Revisar si el segundo aporta algo |
| Índices idénticos con otro nombre | Eliminar (frecuente tras migraciones y herramientas ORM) |

---

## 3. Arquitectura y componentes

### 3.1. Coste de cada índice

| Coste | PostgreSQL | Oracle |
| --- | --- | --- |
| Escritura | Cada `INSERT` y cada `UPDATE` no HOT escribe en **todos** los índices; las columnas indexadas impiden HOT | Cada DML mantiene los índices afectados (con *undo* y *redo*) |
| WAL / *redo* | Proporcional a los índices | Proporcional a los índices ([S33D2](S33D2_REDO_INTERNALS.md), sección 2.2) |
| Memoria | Compite por `shared_buffers` y la caché del SO | Compite por la *buffer cache* |
| Mantenimiento | `VACUUM` recorre cada índice; `REINDEX` | Estadísticas; reconstrucciones ocasionales |
| Planificación | Más índices = más alternativas que evaluar | Igual |
| Copias, réplicas | Más datos en copias físicas y más WAL | Más *redo* hacia Data Guard |
| Bloqueos | `CREATE INDEX` sin `CONCURRENTLY` bloquea escrituras | Sin `ONLINE`, bloqueo `TM` |

### 3.2. Índices y particionado

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Índices por partición | Siempre locales (un índice por partición) | Locales o globales |
| Unicidad | Debe incluir la clave de partición | Local si incluye la clave de partición; si no, global |
| Poda + índice | La poda selecciona particiones; el índice busca dentro | Igual (índice local con o sin prefijo) |
| Datos antiguos | Particiones antiguas sin ciertos índices (crear el índice solo en las recientes) | Indexación parcial (`INDEXING OFF`) |
| Purga | `DROP`/`DETACH` de partición: sin coste en índices | `DROP PARTITION` con índices locales o mantenimiento asíncrono de globales |

### 3.3. Validar antes de crear

| Técnica | PostgreSQL | Oracle |
| --- | --- | --- |
| Índice **hipotético** | Extensión `hypopg`: `EXPLAIN` muestra si se usaría, sin crearlo | Índices virtuales (`NOSEGMENT`), uso de diagnóstico poco documentado; preferible probar en una copia |
| Índice real **sin afectar** a la producción | Crear en una réplica o copia y comparar planes | Crear **`INVISIBLE`** (con `ONLINE`) y probar en una sesión con `OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE` |
| Asesores | — (herramientas externas) | **SQL Access Advisor** (Tuning Pack), **indexación automática** (según plataforma y licencia) |
| Medir el efecto | `EXPLAIN (ANALYZE, BUFFERS)` antes y después; `pg_stat_statements` | `DISPLAY_CURSOR` antes y después; SQL Performance Analyzer (Real Application Testing) |
| Construcción en línea | `CREATE INDEX CONCURRENTLY` | `CREATE INDEX ... ONLINE` |

### 3.4. Gobierno del inventario

| Revisión | PostgreSQL | Oracle |
| --- | --- | --- |
| **No usados** | `idx_scan = 0` en un periodo representativo (incluido cierre de mes), en el primario **y** en las réplicas | `DBA_INDEX_USAGE`, teniendo en cuenta el muestreo |
| **Duplicados / redundantes** | Comparar `pg_index.indkey`, `indclass`, `indpred`, `indexprs` | Comparar `DBA_IND_COLUMNS` |
| Que soportan restricciones | `pg_constraint.conindid` | `DBA_CONSTRAINTS.INDEX_NAME` |
| Inválidos | `indisvalid = false` ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md)) | `STATUS = 'UNUSABLE'` |
| Retirada segura | Documentar la definición, eliminar con `DROP INDEX CONCURRENTLY` y vigilar | Hacer **invisible**, observar un ciclo, eliminar |
| Documentación | Comentario (`COMMENT ON INDEX`) con la consulta o requisito que lo justifica | Igual (registro de cambios) |

---

## 4. Funcionamiento interno

### 4.1. Diseño para una tabla con varias consultas

```text
Tabla ventas.pedido (60 M filas, 400 inserciones/s, 150 actualizaciones/s de estado)
Consultas críticas (pg_stat_statements / AWR):
  Q1  WHERE id = ?                                           (PK)                 2 000/s
  Q2  WHERE cliente_id = ? ORDER BY fecha DESC LIMIT 20                           600/s
  Q3  WHERE cliente_id = ? AND fecha >= ? AND estado = ?                           40/s
  Q4  WHERE estado = 'PENDIENTE' ORDER BY fecha LIMIT 100                          10/s
  Q5  borrado en cliente (FK cliente_id)                                           raro
Índices existentes: PK(id), (cliente_id), (fecha), (estado), (cliente_id, estado)

Diseño:
  PK(id)                                     → Q1
  (cliente_id, fecha DESC)                   → Q2 (orden y LIMIT), Q3 (igualdad + rango; estado filtra en el índice),
                                               Q5 (FK). Sustituye a (cliente_id) y (cliente_id, estado)
  (fecha) WHERE estado = 'PENDIENTE'         → Q4 (PostgreSQL; en Oracle, columna virtual + índice)
  Eliminar (fecha) y (estado) si no los usa nada más (verificar con estadísticas de uso)
Resultado: de 5 índices a 3; Q2 sin ordenación; menos coste de escritura; las actualizaciones de estado
  siguen sin ser HOT por el índice parcial (aceptado a cambio de Q4)
```

### 4.2. Ciclo de un cambio de índices

```text
1. Evidencia: consultas y su peso; planes actuales; uso de los índices existentes
2. Propuesta: índices a crear, modificar y retirar, con la consulta que justifica cada uno
3. Validación: hypopg / índice invisible / copia; planes y medición
4. Despliegue: CONCURRENTLY / ONLINE, fuera de puntas; retirar primero haciendo invisible (Oracle)
5. Medición: tiempos de las consultas, coste de escritura, tamaño, uso real del índice nuevo
6. Registro: documentación del índice y del cambio
```

---

## 5. Conceptos técnicos importantes

### 5.1. Antipatrones

| Antipatrón | Consecuencia | Alternativa |
| --- | --- | --- |
| Un índice por columna | Muchos índices poco útiles; los compuestos necesarios no existen | Diseño por consultas |
| Índices creados por el ORM o por sugerencias automáticas sin revisión | Duplicados y redundantes | Revisión periódica |
| Indexar columnas de baja cardinalidad en OLTP (B-tree sobre un booleano) | Índice raramente útil | Índice parcial o compuesto |
| *Bitmap* en OLTP (Oracle) | Bloqueos | B*-tree |
| Índices "por si acaso" en tablas de inserción masiva | Inserciones lentas | Solo los necesarios; crear tras la carga |
| Funciones sobre columnas sin índice de expresión | Recorridos completos | Reescritura o índice de expresión |
| Eliminar índices "no usados" sin periodo representativo | Rotura de procesos mensuales | Ventana larga, invisibilidad |
| No indexar claves foráneas | Bloqueos y recorridos en borrados del padre | Índice en el hijo |
| Reconstruir índices de forma rutinaria | Coste sin beneficio | Solo con evidencia ([S24D2](S24D2_REINDEX.md)) |
| Indexar para un informe nocturno en una tabla OLTP | Coste permanente para un uso puntual | Réplica, vista materializada, particionado |

### 5.2. Diferencias de diseño entre motores

| Tema | PostgreSQL | Oracle |
| --- | --- | --- |
| Subconjuntos | Índices parciales | Funciones con `NULL`, columnas virtuales, indexación parcial por particiones |
| Cobertura | `INCLUDE` + mapa de visibilidad | Columnas en la clave; IOT |
| Orden físico | `CLUSTER` puntual; BRIN si hay correlación | IOT, *attribute clustering*, `TABLE_CACHED_BLOCKS` |
| Baja cardinalidad en análisis | Combinación de *bitmaps* en memoria, BRIN | Índices *bitmap* |
| Texto, JSON, rangos | GIN, GiST | Oracle Text, índices JSON y multivalor |
| Impacto en actualizaciones | HOT: cada columna indexada cuenta | Mantenimiento de índices afectados |
| Validación | `hypopg`, réplica | Invisible, SQL Access Advisor, indexación automática |

---

## 6. Ejemplos ilustrativos

### 6.1. Consultas candidatas (PostgreSQL)

```sql
SELECT queryid, calls, ROUND(total_exec_time) AS ms_total, ROUND(mean_exec_time, 2) AS ms_medio,
       shared_blks_read, LEFT(query, 80) AS consulta
FROM   pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
```

### 6.2. Uso de columnas en predicados (Oracle)

```sql
SELECT DBMS_STATS.REPORT_COL_USAGE('VENTAS', 'PEDIDOS') FROM dual;
-- Por columna: EQ (igualdad), RANGE, LIKE, NULL, EQ_JOIN... — base para diseñar índices compuestos
```

### 6.3. Índices redundantes por prefijo (PostgreSQL)

```sql
SELECT a.indexrelid::regclass AS redundante, b.indexrelid::regclass AS cubierto_por
FROM   pg_index a JOIN pg_index b
  ON   a.indrelid = b.indrelid AND a.indexrelid <> b.indexrelid
 AND   b.indkey::text LIKE a.indkey::text || ' %'          -- las columnas de a son prefijo de las de b
 AND   a.indpred IS NULL AND b.indpred IS NULL AND a.indexprs IS NULL AND b.indexprs IS NULL
 AND   NOT a.indisunique
WHERE  a.indrelid::regclass::text LIKE 'ventas.%';
-- Revisar también clases de operadores, intercalación y orden antes de eliminar
```

### 6.4. Índice hipotético (PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS hypopg;
SELECT * FROM hypopg_create_index('CREATE INDEX ON ventas.pedido (cliente_id, fecha DESC)');
EXPLAIN SELECT * FROM ventas.pedido WHERE cliente_id = 42 ORDER BY fecha DESC LIMIT 20;
-- Index Scan using "<13542>btree_ventas_pedido_cliente_id_fecha" ... (hipotético)
SELECT hypopg_reset();
```

### 6.5. Índice invisible para validar (Oracle)

```sql
CREATE INDEX ventas.pedidos_cli_fecha_ix ON ventas.pedidos (cliente_id, fecha DESC) INVISIBLE ONLINE;
ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
-- ejecutar las consultas críticas y comparar planes con DBMS_XPLAN.DISPLAY_CURSOR
ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
ALTER INDEX ventas.pedidos_cli_fecha_ix VISIBLE;      -- tras validar
```

### 6.6. Documentar el porqué

```sql
COMMENT ON INDEX ventas.pedido_cliente_fecha_ix IS
  'Q2 historial de cliente (ORDER BY fecha DESC LIMIT) y Q3; sustituye a pedido_cliente_ix. Cambio 2026-12-14';
```

### 6.7. Peso de los índices frente a la tabla

```sql
SELECT relname, pg_size_pretty(pg_table_size(relid)) AS tabla, pg_size_pretty(pg_indexes_size(relid)) AS indices,
       n_tup_ins + n_tup_upd + n_tup_del AS escrituras, n_tup_hot_upd
FROM   pg_stat_user_tables ORDER BY pg_indexes_size(relid) DESC LIMIT 10;
```

---

## 7. Enfoque profesional DBA

- **Diseñar a partir de la carga de trabajo**, priorizando por tiempo total.
- **Aplicar la regla igualdad–orden–rango** y decidir la cobertura con criterio.
- **Consolidar**: pocos índices que sirvan a muchas consultas, sin duplicados ni redundantes.
- **Considerar el coste de escritura**, el espacio, HOT y las réplicas.
- **Integrar índices y particionado**.
- **Validar antes** (hipotéticos, invisibles, copias) y **medir después**.
- **Gobernar el inventario**: revisiones periódicas, retirada segura y documentación del porqué de cada índice.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Crear índices en producción sin `CONCURRENTLY`/`ONLINE` | Bloqueo de escrituras | Construcción en línea |
| `CREATE INDEX CONCURRENTLY` fallido | Índice inválido que se sigue manteniendo | Detectar y eliminar ([S24D2](S24D2_REINDEX.md)) |
| Estadísticas de uso reiniciadas o solo del primario | Conclusiones erróneas | Revisar réplicas y fecha del último reinicio |
| Índices que soportan restricciones | No se pueden eliminar sin la restricción | Comprobar antes |
| Asesores automáticos sin revisión | Índices redundantes | Revisión humana |
| Licencias (SQL Access Advisor, indexación automática, compresión avanzada) | Incumplimiento | Verificar |

---

## 9. Resumen conceptual

- El diseño de índices parte de la **carga de trabajo** (consultas por tiempo total, planes, predicados, escrituras) y busca un **conjunto** de índices para cada tabla.
- Cada patrón de consulta tiene un **camino de acceso** deseado. A veces el mejor es **no usar índice**.
- Los índices compuestos siguen la regla **igualdad – orden – rango**, con **cobertura** solo para lo crítico.
- **Consolidar** elimina redundantes y duplicados. Cada índice tiene un **coste** de escritura, WAL o *redo*, memoria, mantenimiento y planificación.
- El diseño se integra con el **particionado** (índices locales, indexación parcial, purga por particiones).
- Se **valida** antes de crear (`hypopg`, índices invisibles, copias) y se **mide** después.
- El inventario se **gobierna**: revisión periódica, retirada segura y documentación.

---

## Referencias y documentación oficial

- [PostgreSQL — Indexes (capítulo completo: Multicolumn, Combining Multiple Indexes, Index-Only Scans, Partial, Examining Index Usage)](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL — pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) y [Cumulative Statistics: `pg_stat_user_indexes`](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [HypoPG — Hypothetical Indexes for PostgreSQL](https://hypopg.readthedocs.io/)
- [Oracle Database 19c — SQL Tuning Guide: Optimizer Access Paths; SQL Access Advisor](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — Administrator's Guide: Managing Indexes (Guidelines for Managing Indexes, invisible indexes, Managing Auto Indexes)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-indexes.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_STATS.REPORT_COL_USAGE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_STATS.html)
