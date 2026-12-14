# Reinicio circular (*wraparound*) de XID y MultiXact

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el congelamiento y sus parámetros (`vacuum_freeze_min_age`, `vacuum_freeze_table_age`, `autovacuum_freeze_max_age`, `vacuum_failsafe_age`) y la respuesta general ante el riesgo se estudiaron en [S17D4](S17D4_VACUUM.md) (secciones 2.4 y 4.3); la estrategia de congelamiento a escala, en [S24D3](S24D3_VACUUM_AVANZADO.md) (sección 2.2); los XID, los MultiXact y su aritmética circular, en [S28D4](S28D4_TRANSACTION_IDS.md). Este documento estudia el **reinicio circular como fallo**: el **mecanismo** por el que se perderían datos; los **límites internos** que PostgreSQL calcula a partir de `datfrozenxid` (*vacuum*, advertencia, detención, reinicio) y sus mensajes; cómo se **calculan y avanzan** `relfrozenxid` y `datfrozenxid`; las **causas** reales por las que el congelamiento no avanza (horizonte retenido, tablas temporales de sesiones largas, autovacuum que nunca termina, bases sin conexiones, *slots*, transacciones preparadas, corrupción); el caso específico de los **MultiXact** (contador y **espacio de miembros**); el **procedimiento de emergencia** paso a paso; la **vigilancia** con umbrales; y lo que cambia (y lo que no) en las versiones recientes. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El **reinicio circular de XID** (*transaction ID wraparound*) es el fallo más grave específico de PostgreSQL: si el contador de 32 bits avanzara hasta que los XID de tuplas no congeladas pasaran a parecer "del futuro", esas tuplas se volverían **invisibles** y los datos parecerían perdidos. PostgreSQL nunca permite que eso ocurra: mucho antes, **deja de aceptar escrituras** en todo el clúster hasta que se congele lo pendiente.

Por eso, en la práctica, el riesgo no es la pérdida de datos, sino una **parada de servicio** (la base solo admite lecturas) que puede durar horas mientras `VACUUM` congela tablas enormes. Ha afectado a organizaciones grandes y es completamente **evitable** con vigilancia y un congelamiento sano.

Este documento recorre el mecanismo, los límites exactos, por qué el congelamiento se atasca en la vida real y cómo actuar si se llega a la situación de emergencia.

---

## 2. Fundamentos y conceptos

### 2.1. El mecanismo del fallo

```text
Espacio circular de XID (2^32 valores):

        pasado (2^31)                 │                futuro (2^31)
 ◄────────────────────────────────── XID actual ──────────────────────────────────►

Tupla con xmin = X, no congelada. Mientras (XID actual − X) < 2^31, X es "pasado": visible.
Si el contador avanzara hasta (XID actual − X) ≥ 2^31, X pasaría a ser "futuro": tupla INVISIBLE.
```

El congelamiento elimina la dependencia: una tupla congelada es visible independientemente del XID actual. Basta con garantizar que **ninguna tupla no congelada** tenga un `xmin` a más de 2³¹ del contador.

### 2.2. `relfrozenxid` y `datfrozenxid`

| Valor | Significado | Cómo avanza |
| --- | --- | --- |
| **`pg_class.relfrozenxid`** | Cota inferior de los `xmin` no congelados de la tabla (todas las tuplas con XID anterior están congeladas) | Solo cuando un `VACUUM` ha recorrido **todas las páginas no *all-frozen*** de la tabla (vacío agresivo, o normal que no omitió ninguna página no congelada) |
| **`pg_database.datfrozenxid`** | Mínimo de `relfrozenxid` de todas las tablas de la base (incluidas TOAST y catálogos) | Al terminar un `VACUUM` (actualización al final; `vac_update_datfrozenxid`) |
| Mínimo del clúster | Mínimo de `datfrozenxid` de todas las bases | Determina los límites (§2.3) y el truncado de `pg_xact` |
| `relminmxid` / `datminmxid` | Lo mismo para MultiXact | Igual |

Una **sola tabla** con `relfrozenxid` antiguo (por ejemplo, una tabla temporal de una sesión que lleva días abierta, o una tabla cuyo `VACUUM` siempre se cancela) mantiene bajo el `datfrozenxid` de su base y, con él, el límite de **todo el clúster**.

### 2.3. Límites calculados

A partir del `datfrozenxid` más antiguo del clúster (`oldest_xid`), PostgreSQL calcula (en `SetTransactionIdLimit`):

| Límite | Valor aproximado (distancia desde `oldest_xid`) | Efecto al alcanzarlo |
| --- | --- | --- |
| **`xidVacLimit`** | `autovacuum_freeze_max_age` (200 millones por defecto) | Autovacuum lanza vacíos **anti-reinicio circular** en las tablas afectadas, aunque autovacuum esté desactivado, y en bases sin conexiones |
| **`xidWarnLimit`** | ~2 100 millones − 40 millones | **Advertencias** en cada asignación de XID: `WARNING: database "x" must be vacuumed within N transactions` (con `HINT` sobre transacciones preparadas y *slots*) |
| **`xidStopLimit`** | ~2 100 millones − 3 millones | **Rechazo** de toda nueva asignación de XID: `ERROR: database is not accepting commands that assign new transaction IDs to avoid wraparound data loss in database "x"`; solo funcionan las transacciones de lectura y `VACUUM` |
| `xidWrapLimit` | 2³¹ | El punto de pérdida de datos (nunca se alcanza gracias al anterior) |
| `vacuum_failsafe_age` | 1 600 millones (por tabla) | `VACUUM` entra en **modo de emergencia** en esa tabla: sin control de coste, sin limpieza de índices, solo congelar ([S17D4](S17D4_VACUUM.md), sección 2.3) |

(Los márgenes exactos de advertencia y detención se han ajustado en algunas versiones; los mensajes y la documentación de la versión instalada son la referencia.)

### 2.4. MultiXact: dos recursos que pueden agotarse

| Recurso | Límite | Protección |
| --- | --- | --- |
| **Contador de MultiXactId** | 32 bits, circular como los XID | `autovacuum_multixact_freeze_max_age` (400 millones), `vacuum_multixact_freeze_table_age`, `vacuum_multixact_failsafe_age`; advertencias y detención análogas |
| **Espacio de miembros** (`pg_multixact/members`) | 2³² entradas de miembro en total | Si el uso de miembros supera cierto umbral (en torno a la mitad del espacio), autovacuum reduce el umbral efectivo de congelamiento de MultiXact para liberar espacio de forma más agresiva; si se agota: `ERROR: multixact "members" limit exceeded` y las operaciones que necesiten crear MultiXact fallan |

Los MultiXact con muchos miembros (muchos bloqueadores simultáneos de las mismas filas) consumen espacio de miembros muy deprisa aunque el contador avance poco: por eso hay que vigilar ambos ([S28D2](S28D2_TUPLAS.md), sección 2.6).

---

## 3. Arquitectura y componentes

### 3.1. Por qué el congelamiento no avanza: causas reales

| Causa | Mecanismo | Detección |
| --- | --- | --- |
| **Horizonte retenido** | Las tuplas solo se congelan si son visibles para todos; una transacción antigua impide congelar lo posterior a su `xmin` | `pg_stat_activity.backend_xmin`, *slots*, réplicas con *feedback* ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 2.5) |
| **Transacciones preparadas olvidadas** | Su XID sigue "en curso" | `pg_prepared_xacts` |
| ***Slots* de replicación abandonados** | `xmin`/`catalog_xmin` antiguos | `pg_replication_slots` |
| **Tablas temporales de sesiones largas** | Autovacuum **no puede** procesar tablas temporales ajenas; su `relfrozenxid` queda fijo mientras la sesión exista | `pg_class` con `relpersistence = 't'` y edad alta; terminar la sesión propietaria |
| **Autovacuum que nunca termina** en una tabla enorme | Se cancela por bloqueos, va demasiado despacio por el control de coste, o no da abasto | Registro de autovacuum, `pg_stat_progress_vacuum` ([S24D3](S24D3_VACUUM_AVANZADO.md)) |
| Autovacuum anti-reinicio bloqueado | Los vacíos anti-reinicio **no** se cancelan por conflictos de bloqueo, pero sí pueden quedar esperando a un bloqueo fuerte | `pg_locks`, `pg_stat_activity` |
| **Errores en `VACUUM`** de una tabla | Corrupción, índices dañados, errores de funciones de índices de expresión: el vacío falla siempre en la misma tabla | Registro (`ERROR` en `automatic vacuum of table ...`) |
| Bases con `datallowconn = false` | Autovacuum sí las procesa (`template0`); un problema si alguien creó tablas en una base sin conexiones | `pg_database` |
| Trabajadores insuficientes | Muchas tablas grandes alcanzan el umbral a la vez | Todos los trabajadores ocupados durante horas |

### 3.2. Vigilancia

| Indicador | Consulta base | Umbrales orientativos |
| --- | --- | --- |
| Edad de XID por base | `age(datfrozenxid)` | Aviso > 500 M; crítico > 1 000 M (con `autovacuum_freeze_max_age` = 200 M, una edad que supera mucho ese valor indica que el congelamiento no avanza) |
| Edad de MultiXact por base | `mxid_age(datminmxid)` | Aviso > 800 M; crítico > 1 200 M |
| Tablas más antiguas | `age(relfrozenxid)` en `pg_class` (incluidas TOAST y temporales) | Las que más se acercan al umbral |
| Porcentaje hasta la detención | `age(datfrozenxid) / 2 000 000 000` | Crítico > 50 % |
| Uso del espacio de miembros de MultiXact | Tamaño de `pg_multixact/members` o funciones de la versión (`pg_get_multixact_stats` en versiones recientes, confirmar) | Crecimiento sostenido |
| Ritmo de consumo de XID | [S28D4](S28D4_TRANSACTION_IDS.md), sección 3.1 | Proyección: días hasta el umbral crítico |
| Retenciones | Transacciones largas, preparadas, *slots*, *feedback* | Ninguna antigua sin justificar |

---

## 4. Funcionamiento interno

### 4.1. Procedimiento de emergencia (servidor rechazando escrituras)

| Paso | Acción |
| --- | --- |
| 1. **Confirmar** | Mensaje `database is not accepting commands that assign new transaction IDs...` en el registro y en las aplicaciones; identificar la base indicada |
| 2. **Comunicar** | Incidente de máxima severidad: la base está en solo lectura ([S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md)) |
| 3. **Eliminar retenciones** | Terminar transacciones antiguas y sesiones con tablas temporales antiguas; `ROLLBACK PREPARED` de transacciones preparadas olvidadas; eliminar *slots* de replicación abandonados (valorando el impacto en la réplica o el consumidor); detener consultas largas en réplicas con *feedback* |
| 4. **Localizar las tablas** | Las de mayor `age(relfrozenxid)` en la base afectada (y sus TOAST) |
| 5. **`VACUUM` en modo normal** | Conectado normalmente (las lecturas y `VACUUM` funcionan): `VACUUM (FREEZE, VERBOSE)` o simplemente `VACUUM` de las tablas más antiguas, empezando por la peor, sin control de coste (el manual no lo aplica por defecto), con `INDEX_CLEANUP OFF` si el tiempo apremia (14+), en paralelo sobre tablas distintas (`vacuumdb --min-xid-age --jobs`) |
| 6. **No** usar `VACUUM FULL` | Requiere asignar un XID y reescribir: más lento y puede fallar |
| 7. Modo de usuario único | La documentación actual lo **desaconseja** salvo que no haya otra opción: impide usar `vacuumdb` en paralelo, no tiene autovacuum y oculta los mensajes; desde la 14 se puede hacer todo en modo normal |
| 8. **Verificar** | `age(datfrozenxid)` desciende por debajo del límite de advertencia; las escrituras vuelven a funcionar |
| 9. **Análisis posterior** | Por qué no avanzó el congelamiento y qué vigilancia faltó |

### 4.2. Cálculo del tiempo de recuperación

El tiempo de la emergencia depende de cuántos datos hay que **leer** para congelar:

| Factor | Efecto |
| --- | --- |
| Tamaño de las tablas no congeladas | Un vacío agresivo lee todas las páginas no *all-frozen* |
| Mapa *all-frozen* | Cuanto más congelado esté ya, menos hay que leer ([S28D3](S28D3_VISIBILITY_MAP.md)) |
| Índices | `INDEX_CLEANUP OFF` evita recorrerlos |
| Paralelismo | Varias tablas a la vez (no una misma tabla) |
| Almacenamiento | Ancho de banda de lectura y escritura |

Una base de varios TB con tablas nunca congeladas puede necesitar muchas horas: de ahí la importancia de la **prevención**.

---

## 5. Conceptos técnicos importantes

### 5.1. Prevención

| Medida | Detalle |
| --- | --- |
| Vigilancia con umbrales muy por debajo de los límites | §3.2, con alertas y proyección temporal |
| Horizonte despejado | `idle_in_transaction_session_timeout`, `transaction_timeout`, vigilancia de *slots* y transacciones preparadas |
| Autovacuum con capacidad suficiente | Trabajadores, coste y memoria acordes con el tamaño ([S17D5](S17D5_AUTOVACUUM.md)) |
| Congelamiento escalonado de tablas grandes antes de llegar al umbral | Horas valle ([S24D3](S24D3_VACUUM_AVANZADO.md), ejemplo 6.3) |
| Congelar tras cargas masivas | `VACUUM (FREEZE)` o `COPY FREEZE` |
| Particionado por tiempo | Particiones antiguas congeladas una vez y para siempre |
| Reducir el consumo de XID | Lotes, evitar subtransacciones por fila ([S28D4](S28D4_TRANSACTION_IDS.md)) |
| Vigilar MultiXact | Patrones de bloqueo compartido intensivo |
| Errores de `VACUUM` | Alerta ante cualquier `ERROR` en el vacío de una tabla |

### 5.2. Lo que cambia y lo que no en las versiones recientes

| Versión | Cambio |
| --- | --- |
| 9.4 | Congelamiento con bits (conserva el `xmin`) |
| 9.6 | Bit *all-frozen*: los vacíos agresivos omiten páginas ya congeladas |
| 13 | Vacíos por inserciones: tablas de solo inserción congeladas a tiempo |
| 14 | `vacuum_failsafe_age`, `INDEX_CLEANUP OFF` automático en emergencia; recomendaciones para no usar el modo de usuario único |
| 16 | Congelamiento oportunista de páginas que se escriben de todas formas |
| 17 | Almacén de TID más eficiente (vacíos más rápidos en tablas grandes) |
| 18 | Congelamiento anticipado de páginas *all-visible* (`vacuum_max_eager_freeze_failure_rate`), `relallfrozen` |
| **No cambia** | Los XID de las tuplas siguen siendo de **32 bits**: el congelamiento sigue siendo obligatorio (los XID de 64 bits en las tuplas son una propuesta largamente discutida, no disponible en las versiones estables actuales) |

### 5.3. Reinicio circular frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Identificador | XID de 32 bits en las tuplas | SCN de 48 bits |
| Riesgo de agotamiento | Real, evitado con congelamiento continuo | Teórico; Oracle limita el **ritmo** de crecimiento del SCN (*SCN headroom*), con problemas raros documentados en entornos con enlaces de base de datos |
| Mantenimiento necesario | Congelamiento (`VACUUM`) | Ninguno equivalente |
| Fallo | Base en solo lectura hasta congelar | — |

---

## 6. Ejemplos ilustrativos

### 6.1. Edad y proyección por base

```sql
SELECT datname, age(datfrozenxid) AS edad_xid, mxid_age(datminmxid) AS edad_mxid,
       ROUND(100.0 * age(datfrozenxid) / 2000000000, 1) AS pct_hasta_detencion
FROM   pg_database ORDER BY age(datfrozenxid) DESC;
```

### 6.2. Tablas que retienen `datfrozenxid` (incluidas temporales y TOAST)

```sql
SELECT c.oid::regclass AS tabla, c.relkind, c.relpersistence,
       age(c.relfrozenxid) AS edad_xid, mxid_age(c.relminmxid) AS edad_mxid,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS tamano
FROM   pg_class c
WHERE  c.relkind IN ('r', 't', 'm')
ORDER  BY age(c.relfrozenxid) DESC LIMIT 15;
```

```text
           tabla             | relkind | relpersistence | edad_xid  | tamano
-----------------------------+---------+----------------+-----------+--------
 pg_temp_14.tmp_calculos     | r       | t              | 1402331022| 8192 bytes
 pg_toast.pg_toast_16422     | t       | p              |  912033441| 410 GB
 app.historico               | r       | p              |  911203112| 1210 GB
```

La primera fila es una tabla **temporal** de una sesión abierta desde hace semanas: autovacuum no puede congelarla. Terminar la sesión propietaria (identificable por el número del esquema `pg_temp_N`, que corresponde a su número de proceso interno) resuelve el bloqueo.

### 6.3. Retenciones en un solo vistazo

```sql
SELECT 'sesion' AS origen, pid::text AS id, age(backend_xmin) AS edad FROM pg_stat_activity WHERE backend_xmin IS NOT NULL
UNION ALL
SELECT 'preparada', gid, age(transaction) FROM pg_prepared_xacts
UNION ALL
SELECT 'slot', slot_name, GREATEST(age(xmin), age(catalog_xmin)) FROM pg_replication_slots
ORDER  BY edad DESC NULLS LAST LIMIT 10;
```

### 6.4. Congelar las tablas más antiguas en paralelo (emergencia o prevención)

```bash
vacuumdb --dbname=erp --min-xid-age=1000000000 --jobs=4 --verbose --no-index-cleanup
```

```sql
-- O manualmente, la peor primero
VACUUM (FREEZE, VERBOSE, INDEX_CLEANUP OFF) app.historico;
```

### 6.5. Mensajes en el registro a lo largo del deterioro

```text
LOG:  automatic aggressive vacuum to prevent wraparound of table "erp.app.historico": index scans: 0 ...
WARNING:  database "erp" must be vacuumed within 38912004 transactions
HINT:  To avoid XID assignment failures, execute a database-wide VACUUM in that database.
       You might also need to commit or roll back old prepared transactions, or drop stale replication slots.
ERROR:  database is not accepting commands that assign new transaction IDs to avoid wraparound data loss in database "erp"
HINT:  Execute a database-wide VACUUM in that database.
```

### 6.6. Contadores del último *checkpoint*

```sql
SELECT next_xid, oldest_xid, oldest_xid_dbid, next_multixact_id, oldest_multi_xid, oldest_multi_dbid
FROM   pg_control_checkpoint();
```

---

## 7. Enfoque profesional DBA

- **Entender el mecanismo** (aritmética circular, `relfrozenxid`, `datfrozenxid`) y los **límites** que de él se derivan.
- **Vigilar** la edad de XID y MultiXact (incluido el espacio de miembros) con umbrales muy por debajo de los límites y con proyección temporal.
- **Encontrar la causa** cuando el congelamiento no avanza: horizonte, transacciones preparadas, *slots*, **tablas temporales** de sesiones largas, vacíos que fallan o no terminan.
- **Tener preparado el procedimiento de emergencia**: eliminar retenciones, `VACUUM` en modo normal de las peores tablas en paralelo, sin `VACUUM FULL` ni modo de usuario único salvo necesidad.
- **Prevenir** con autovacuum con capacidad, congelamientos escalonados, congelamiento tras cargas, particionado y reducción del consumo de XID.
- **Conocer la evolución** de las versiones y que los XID de las tuplas siguen siendo de 32 bits.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Vigilar solo el XID y no el MultiXact | Agotamiento de miembros inesperado | Vigilar ambos |
| Sesiones con tablas temporales abiertas durante semanas | `datfrozenxid` bloqueado | Tiempos máximos, vida de las conexiones |
| `VACUUM` que falla siempre en una tabla | Congelamiento bloqueado | Alerta sobre errores de vacío |
| `VACUUM FULL` en la emergencia | Más lento y necesita XID | `VACUUM` normal |
| Modo de usuario único por costumbre | Sin paralelismo ni visibilidad | Modo normal |
| Eliminar *slots* sin valorar | Réplica o consumidor lógico roto | Evaluar y comunicar |
| Desactivar autovacuum | Los vacíos anti-reinicio se lanzan igualmente, tarde y todos a la vez | Mantenerlo activado y ajustado |
| Confiar en que "PostgreSQL lo resuelve solo" | Parada de servicio | Vigilancia y prevención |

---

## 9. Resumen conceptual

- Con XID de **32 bits** comparados de forma circular, una tupla no congelada con un `xmin` a más de 2³¹ del contador se volvería invisible; el **congelamiento** lo evita.
- **`relfrozenxid`** (por tabla) y **`datfrozenxid`** (por base) son cotas de los XID no congelados; solo avanzan tras recorrer todas las páginas no *all-frozen*, y la tabla más antigua determina el límite del clúster.
- A partir del `datfrozenxid` más antiguo se calculan los límites: **vacío anti-reinicio** (`autovacuum_freeze_max_age`), **advertencias** (~40 millones antes de la detención) y **detención** de la asignación de XID (~3 millones antes del límite), además del **modo de emergencia** de `VACUUM` por tabla.
- Los **MultiXact** tienen su propio contador y un **espacio de miembros** que puede agotarse antes.
- El congelamiento se atasca por **horizonte retenido**, **transacciones preparadas**, ***slots***, **tablas temporales** de sesiones largas o **vacíos que fallan o no terminan**.
- En la emergencia: eliminar retenciones y ejecutar **`VACUUM` en modo normal** sobre las peores tablas, en paralelo y sin limpieza de índices; la prevención (vigilancia, autovacuum, congelamiento escalonado, particionado) hace innecesaria la emergencia.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming: Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL 17 — Multixacts and Wraparound](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-MULTIXACT-WRAPAROUND)
- [PostgreSQL 17 — Automatic Vacuuming: parámetros de congelamiento](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- [PostgreSQL 17 — vacuumdb (`--min-xid-age`, `--min-mxid-age`)](https://www.postgresql.org/docs/17/app-vacuumdb.html)
- [PostgreSQL 17 — Control Data Functions (`pg_control_checkpoint`)](https://www.postgresql.org/docs/17/functions-info.html#FUNCTIONS-CONTROLDATA)
- [PostgreSQL — código fuente: `src/backend/access/transam/varsup.c` (límites), `src/backend/commands/vacuum.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)
