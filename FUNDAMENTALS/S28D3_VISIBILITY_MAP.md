# El mapa de visibilidad (*visibility map*)

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el mapa de visibilidad se ha mencionado como componente de MVCC ([S11D3](S11D3_MVCC.md), sección 3.1), como optimización de `VACUUM` ([S17D4](S17D4_VACUUM.md), sección 2.3) y en relación con las tablas de solo inserción ([S24D3](S24D3_VACUUM_AVANZADO.md)). Este documento lo estudia como **estructura interna**: su **formato** (el *fork* `_vm`, dos bits por página del *heap*, tamaño); la **semántica exacta** de los bits *all-visible* y *all-frozen* y su relación con la bandera `PD_ALL_VISIBLE` de la página; **quién los pone** (`VACUUM`, `COPY FREEZE`) y **quién los borra** (cualquier modificación o bloqueo) y cómo se registra en el WAL; sus **usos**: los **recorridos solo de índice** (y su coste cuando el mapa no está al día), la **omisión de páginas** en `VACUUM` y los vacíos agresivos; su influencia en el **planificador** (`relallvisible`, y `relallfrozen` en la 18); la extensión **`pg_visibility`** para inspeccionarlo y verificarlo; la **corrupción** del mapa y su reparación; y el **mapa de espacio libre** como estructura hermana. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Comprobar la visibilidad de cada tupla es caro: hay que leer su cabecera, compararla con la instantánea y, a veces, consultar `pg_xact` ([S28D1](S28D1_MVCC_PROFUNDO.md)). Pero en una tabla estable, la inmensa mayoría de las páginas solo contienen tuplas que **todas** las transacciones pueden ver. El **mapa de visibilidad** registra precisamente eso, página a página, con dos bits:

- ***all-visible***: todas las tuplas de la página son visibles para todas las transacciones actuales y futuras (no hay tuplas muertas ni versiones no confirmadas).
- ***all-frozen***: además, todas están **congeladas**.

Con esa información, PostgreSQL puede:

- responder consultas **solo con el índice** sin visitar la tabla (recorridos solo de índice);
- hacer que `VACUUM` **omita** páginas que no necesitan limpieza ni congelamiento;
- estimar mejor el coste de los planes.

Un mapa de visibilidad desactualizado hace que los recorridos solo de índice visiten la tabla igualmente y que `VACUUM` lea más páginas de las necesarias: es una causa silenciosa de rendimiento pobre.

---

## 2. Fundamentos y conceptos

### 2.1. Formato

| Aspecto | Detalle |
| --- | --- |
| Ubicación | *Fork* `vm` de cada tabla (archivo `<relfilenode>_vm`) ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)) |
| Contenido | **2 bits por página** del *heap* |
| Tamaño | Una página del mapa (8 KB, menos la cabecera) cubre unas **32 000 páginas** del *heap* (≈ 250 MB de tabla): el mapa de una tabla de 1 TB ocupa unos 32 MB |
| Índices | Los índices **no** tienen mapa de visibilidad |
| Bit *all-frozen* | Añadido en la **9.6**; antes solo existía *all-visible* |
| Acceso | A través del gestor de búferes como cualquier página (*fork* `vm`) |

### 2.2. Semántica de los bits

| Estado | Significado | Garantía |
| --- | --- | --- |
| Ninguno | La página puede contener tuplas muertas, no confirmadas o no visibles para alguien | Hay que comprobar tupla a tupla |
| ***all-visible*** | Todas las tuplas son visibles para **todas** las instantáneas (presentes y futuras) | Se puede omitir la comprobación de visibilidad y `VACUUM` normal puede saltar la página |
| ***all-visible* + *all-frozen*** | Además, todas las tuplas están congeladas | Incluso un `VACUUM` agresivo (anti-reinicio circular) puede saltarla |
| *all-frozen* sin *all-visible* | Estado inválido | Indicaría corrupción |

### 2.3. `PD_ALL_VISIBLE` en la página

| Elemento | Detalle |
| --- | --- |
| Bandera de la página | `PD_ALL_VISIBLE` en `pd_flags` de la cabecera de la propia página del *heap* ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 2.2) |
| Invariante | Si el bit del mapa está puesto, la bandera de la página **también** |
| Uso | Los recorridos secuenciales, que ya tienen la página en memoria, consultan la bandera en lugar del mapa para omitir la comprobación de visibilidad de cada tupla |
| Coherencia | Ambos se ponen y se borran juntos, con registros de WAL, para que sigan coherentes tras una caída |

### 2.4. Quién pone los bits

| Operación | Bits | Condiciones |
| --- | --- | --- |
| **`VACUUM`** (y autovacuum) | *all-visible* y, si congela todas las tuplas, *all-frozen* | Tras limpiar la página, si todas las tuplas restantes son visibles para todos (`xmin` anterior al horizonte de limpieza) |
| **`COPY ... FREEZE`** | *all-visible* y *all-frozen* | En una tabla creada o vaciada (`TRUNCATE`) en la misma transacción |
| Poda de página | **No** pone bits del mapa | Solo limpia la página |
| Inserciones, actualizaciones normales | **No** | — |

Consecuencia: en una tabla **de solo inserción**, nadie ponía los bits hasta que llegaba el vacío por congelamiento; desde la 13, autovacuum se lanza también por número de **inserciones** (`autovacuum_vacuum_insert_threshold`, `..._scale_factor`) precisamente para mantener el mapa al día ([S24D3](S24D3_VACUUM_AVANZADO.md), sección 2.2).

### 2.5. Quién borra los bits

| Operación | Efecto |
| --- | --- |
| `INSERT` en la página | Borra *all-visible* (y *all-frozen*) |
| `UPDATE` (página de la versión antigua y de la nueva) | Borra los bits de ambas páginas |
| `DELETE` | Borra los bits |
| **Bloqueos de fila** (`SELECT ... FOR UPDATE/SHARE`, claves foráneas) | Borran **all-frozen** (el `xmax` de bloqueo hace que la página ya no esté totalmente congelada); *all-visible* se conserva si las tuplas siguen siendo visibles para todos |
| Registro | El borrado se incluye en el registro de WAL de la operación (en el primario y, por tanto, en las réplicas) |

Por eso, en tablas con modificaciones repartidas por todas las páginas, el mapa casi nunca está al día; en tablas donde las modificaciones se concentran en las páginas recientes (datos que se insertan y luego no cambian), la mayor parte del mapa permanece *all-visible*.

---

## 3. Arquitectura y componentes

### 3.1. Recorridos solo de índice

| Paso | Detalle |
| --- | --- |
| 1 | El índice contiene todas las columnas que necesita la consulta (índice que la **cubre**, con `INCLUDE` si hace falta) |
| 2 | Para cada entrada del índice, se mira el **bit *all-visible*** de la página del *heap* a la que apunta |
| 3 | Si está puesto: se devuelve el valor **sin visitar el *heap*** |
| 4 | Si no: hay que visitar la tupla en el *heap* para comprobar su visibilidad (**heap fetch**) |

| En `EXPLAIN (ANALYZE)` | Significado |
| --- | --- |
| `Index Only Scan` | El plan elegido |
| **`Heap Fetches: N`** | Número de visitas al *heap* por páginas no *all-visible*; idealmente cercano a 0 |

Un `Index Only Scan` con `Heap Fetches` del orden de las filas devueltas es, en la práctica, un `Index Scan` normal: la causa es un mapa de visibilidad desactualizado (autovacuum insuficiente, horizonte retenido o tabla muy modificada).

### 3.2. El mapa en `VACUUM`

| Tipo de `VACUUM` | Uso del mapa |
| --- | --- |
| **Normal** | Omite las páginas *all-visible* (no tienen tuplas muertas); solo omite rangos de al menos **32 páginas consecutivas** (`SKIP_PAGES_THRESHOLD`) para no perjudicar la lectura secuencial anticipada |
| **Agresivo** (por `vacuum_freeze_table_age` o anti-reinicio circular) | Omite solo las páginas ***all-frozen*** |
| Congelamiento anticipado (18) | Recorre una parte de las páginas *all-visible* no congeladas para congelarlas sin esperar al vacío agresivo ([S17D4](S17D4_VACUUM.md), sección 2.3) |
| `DISABLE_PAGE_SKIPPING` | No omite ninguna página (para reconstruir un mapa sospechoso) |
| Actualización de `relfrozenxid` | Un `VACUUM` normal que omite páginas *all-visible* no congeladas **no** puede avanzar `relfrozenxid`; uno que solo omite las *all-frozen* sí |

### 3.3. El mapa en el planificador

| Estadística | Uso |
| --- | --- |
| **`pg_class.relallvisible`** | Número de páginas *all-visible* según el último `VACUUM`/`ANALYZE` |
| `pg_class.relallfrozen` (18+) | Páginas *all-frozen*; usada también por autovacuum en la 18 para decidir vacíos por inserción |
| Coste del `Index Only Scan` | El planificador estima la fracción de visitas al *heap* como `1 − relallvisible / relpages`: con un mapa desactualizado, el `Index Only Scan` parece caro y puede no elegirse |

### 3.4. `pg_visibility`

| Función | Uso |
| --- | --- |
| `pg_visibility_map(rel)` | Bits del mapa para cada página |
| **`pg_visibility_map_summary(rel)`** | Recuento de páginas *all-visible* y *all-frozen* (barato: solo lee el mapa) |
| `pg_visibility(rel)` | Bits del mapa **y** bandera `PD_ALL_VISIBLE` de cada página (lee el *heap*) |
| **`pg_check_visible(rel)`** | Devuelve los TID de tuplas **no** visibles para todos en páginas marcadas *all-visible*: detecta **corrupción** del mapa |
| `pg_check_frozen(rel)` | Igual para *all-frozen* |
| `pg_truncate_visibility_map(rel)` | Elimina el mapa (se reconstruye con el siguiente `VACUUM`): recuperación de un mapa corrupto |

---

## 4. Funcionamiento interno

### 4.1. Cuándo `VACUUM` puede marcar una página *all-visible*

```text
Para cada página procesada:
  1. Podar y eliminar tuplas muertas (si están por debajo del horizonte)
  2. Para cada tupla restante:
       ¿xmin confirmado y anterior al horizonte de limpieza (visible para todos)?  ¿xmax inválido o abortado?
       ¿congelable? (según vacuum_freeze_min_age, oportunista en 16+)
  3. Si TODAS las tuplas son visibles para todos → poner PD_ALL_VISIBLE + bit all-visible (con WAL)
     Si además todas quedan congeladas → bit all-frozen
```

Si hay una transacción antigua que retiene el horizonte, las tuplas recientes no son "visibles para todos" y la página no puede marcarse: un **horizonte retenido** impide a la vez la limpieza **y** la actualización del mapa, degradando los recorridos solo de índice.

### 4.2. Por qué el mapa está detrás de las réplicas de lectura

En una réplica, los bits del mapa llegan por el WAL desde el primario. Si en la réplica hay consultas largas, sus instantáneas pueden necesitar versiones que el primario ya considera visibles para todos; por eso la réplica, al aplicar el WAL que pone bits *all-visible* o limpia tuplas, puede generar **conflictos de recuperación** ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 3.2). Los recorridos solo de índice en la réplica usan los bits recibidos.

---

## 5. Conceptos técnicos importantes

### 5.1. Mapa de espacio libre: la estructura hermana

| Aspecto | Mapa de visibilidad (`_vm`) | Mapa de espacio libre (`_fsm`) |
| --- | --- | --- |
| Pregunta | ¿Es la página visible para todos / está congelada? | ¿Cuánto espacio libre tiene la página? |
| Precisión | Exacta (debe serlo: la corrección depende de ella) | Aproximada (categorías de 1/256 de página); puede estar desactualizada sin riesgo de corrección |
| Estructura | Mapa de bits plano | Árbol de máximos de tres niveles |
| Quién la actualiza | `VACUUM`, `COPY FREEZE`; cualquier modificación borra bits | `VACUUM` (y ciertas operaciones al encontrar páginas con espacio) |
| Uso | Recorridos solo de índice, omisión de páginas en `VACUUM` | Elegir dónde insertar ([S28D2](S28D2_TUPLAS.md), sección 2.1) |
| Índices | No | Sí (páginas reciclables de los índices) |

### 5.2. Cómo mantener el mapa al día

| Medida | Efecto |
| --- | --- |
| Autovacuum por inserciones (13+) ajustado en tablas de solo inserción | Bits puestos poco después de las cargas |
| `VACUUM` tras cargas masivas (o `COPY FREEZE`) | Mapa completo y congelado de una vez |
| Horizonte despejado | Las páginas pueden marcarse |
| Evitar bloqueos de fila masivos innecesarios | No se pierde *all-frozen* |
| Particionado por tiempo | Las particiones antiguas quedan *all-visible* y *all-frozen* de forma estable |

### 5.3. Mapa de visibilidad frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Necesidad | Sí (la visibilidad está en el *heap*) | No: los índices contienen las claves y el `ROWID`; la consistencia de lectura se resuelve en el bloque con la ITL y el *undo* |
| Recorridos solo de índice | Dependen del mapa | Siempre posibles (*index fast full scan*, accesos que no visitan la tabla) |
| Omisión de bloques en el mantenimiento | `VACUUM` usa el mapa | No aplica |

---

## 6. Ejemplos ilustrativos

### 6.1. Resumen del mapa de una tabla

```sql
CREATE EXTENSION IF NOT EXISTS pg_visibility;
SELECT c.relpages, v.all_visible, v.all_frozen,
       ROUND(100.0 * v.all_visible / NULLIF(c.relpages, 0), 1) AS pct_visible,
       ROUND(100.0 * v.all_frozen  / NULLIF(c.relpages, 0), 1) AS pct_frozen
FROM   pg_class c, pg_visibility_map_summary('app.eventos') v
WHERE  c.oid = 'app.eventos'::regclass;
```

```text
 relpages | all_visible | all_frozen | pct_visible | pct_frozen
----------+-------------+------------+-------------+------------
  4194304 |     3920112 |    3701221 |        93.5 |       88.2
```

### 6.2. `Heap Fetches` antes y después de `VACUUM`

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM app.eventos WHERE fecha >= '2026-12-01';
--  Index Only Scan using eventos_fecha_idx on eventos (actual rows=2104331)
--    Heap Fetches: 2104331                 ← mapa desactualizado: visita el heap por cada fila
--    Buffers: shared hit=4022 read=198331

VACUUM app.eventos;

EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM app.eventos WHERE fecha >= '2026-12-01';
--    Heap Fetches: 0
--    Buffers: shared hit=5810
```

### 6.3. Tabla de solo inserción: autovacuum por inserciones

```sql
SELECT relname, n_ins_since_vacuum, last_autovacuum, n_live_tup
FROM   pg_stat_user_tables WHERE relname = 'eventos';

ALTER TABLE app.eventos SET (autovacuum_vacuum_insert_threshold = 1000000,
                             autovacuum_vacuum_insert_scale_factor = 0);
```

### 6.4. Carga con `COPY FREEZE`

```sql
BEGIN;
TRUNCATE staging.ventas_mes;
COPY staging.ventas_mes FROM '/u05/cargas/ventas_202612.csv' WITH (FORMAT csv, FREEZE);
COMMIT;
SELECT * FROM pg_visibility_map_summary('staging.ventas_mes');    -- todo visible y congelado
```

### 6.5. Verificar la coherencia del mapa

```sql
SELECT * FROM pg_check_visible('app.eventos');    -- sin filas: coherente
SELECT * FROM pg_check_frozen('app.eventos');
-- Si devolviera TID: mapa corrupto → pg_truncate_visibility_map('app.eventos') y VACUUM (con ventana)
```

### 6.6. Bloqueos de fila y pérdida de *all-frozen*

```sql
SELECT * FROM pg_visibility_map_summary('app.clientes');        -- all_frozen alto
SELECT * FROM app.clientes WHERE region = 'NORTE' FOR SHARE;     -- bloquea miles de filas
SELECT * FROM pg_visibility_map_summary('app.clientes');        -- all_frozen menor; all_visible igual
```

---

## 7. Enfoque profesional DBA

- **Conocer la semántica** de *all-visible* y *all-frozen*, quién los pone y quién los borra.
- **Vigilar el mapa** en tablas con recorridos solo de índice (`Heap Fetches`, `pg_visibility_map_summary`, `relallvisible`).
- **Mantenerlo al día**: autovacuum por inserciones, `VACUUM` tras cargas, `COPY FREEZE`, horizonte despejado.
- **Entender su papel en `VACUUM`** (omisión de páginas, vacíos agresivos, avance de `relfrozenxid`).
- **Verificarlo** con `pg_check_visible`/`pg_check_frozen` ante sospechas de corrupción y saber reconstruirlo.
- **Diseñar** tablas y particiones para que las páginas antiguas permanezcan visibles y congeladas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tablas de solo inserción con autovacuum por defecto (≤ 12) | Mapa vacío, recorridos solo de índice inútiles | Actualizar o `VACUUM` programado |
| Horizonte retenido | Páginas que no pueden marcarse | Tiempos máximos |
| Modificaciones repartidas por toda la tabla | Mapa siempre desactualizado | Diseño (particionado), frecuencia de `VACUUM` |
| `SELECT ... FOR SHARE` masivos | Pérdida de *all-frozen*, vacíos agresivos más costosos | Bloquear lo necesario |
| `pg_visibility(rel)` sobre tablas enormes | Lee todo el *heap* | `pg_visibility_map_summary` |
| Mapa corrupto | Resultados **incorrectos** en recorridos solo de índice | Verificar y reconstruir |
| Estadística `relallvisible` antigua | Planes que evitan `Index Only Scan` | `VACUUM`/`ANALYZE` |

---

## 9. Resumen conceptual

- El **mapa de visibilidad** (*fork* `_vm`) guarda **dos bits por página** del *heap*: ***all-visible*** (todas las tuplas visibles para todos) y ***all-frozen*** (además, congeladas, desde la 9.6); una página del mapa cubre unas 32 000 páginas.
- La bandera **`PD_ALL_VISIBLE`** de la página se mantiene coherente con el mapa, con registros de WAL.
- Los bits los pone **`VACUUM`** (y `COPY FREEZE`); los borra **cualquier modificación**, y los **bloqueos de fila** borran *all-frozen*.
- Los **recorridos solo de índice** solo evitan el *heap* en páginas *all-visible* (`Heap Fetches`); **`VACUUM`** omite las páginas *all-visible* (normal) o *all-frozen* (agresivo); el **planificador** usa `relallvisible` (y `relallfrozen` en la 18).
- **`pg_visibility`** permite resumirlo, inspeccionarlo, verificarlo y reconstruirlo.
- Mantenerlo al día exige autovacuum por inserciones, `VACUUM` tras cargas, horizonte despejado y un diseño que concentre las modificaciones.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Visibility Map](https://www.postgresql.org/docs/17/storage-vm.html)
- [PostgreSQL 17 — Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/17/indexes-index-only-scans.html)
- [PostgreSQL 17 — pg_visibility](https://www.postgresql.org/docs/17/pgvisibility.html)
- [PostgreSQL 17 — Free Space Map](https://www.postgresql.org/docs/17/storage-fsm.html)
- [PostgreSQL 17 — COPY (`FREEZE`)](https://www.postgresql.org/docs/17/sql-copy.html)
- [PostgreSQL — código fuente: `src/backend/access/heap/visibilitymap.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/access/heap/visibilitymap.c)
