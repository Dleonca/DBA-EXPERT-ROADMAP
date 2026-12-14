# Procesamiento de una sentencia SQL en Oracle

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la secuencia general de una consulta y de un DML se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (secciones 4.1 y 4.2); los cursores desde PL/SQL, en [S12D2](S12D2_CURSORES.md); la *library cache*, el análisis duro y blando y la protección con *mutex*, en [S31D3](S31D3_SHARED_POOL.md); la *buffer cache* y el *redo buffer*, en [S31D2](S31D2_BUFFER_CACHE.md) y [S31D4](S31D4_REDO_BUFFER.md). Este documento abre la semana con una visión **de extremo a extremo** del procesamiento de una sentencia en el servidor: las **llamadas** del cliente (*parse*, *bind*, *execute*, *fetch*, *close*) y los **viajes de red**; las **etapas** del análisis y la optimización (que se detallan en [S32D2](S32D2_PARSING.md) y [S32D3](S32D3_CBO.md)); la **generación del árbol de operaciones** (*row source*); la **ejecución** de una consulta (modelo iterativo, lectura consistente, *array fetch*); la ejecución de un **DML** (búsqueda en modo consistente, obtención en modo actual, *undo*, *redo*, índices, restricciones, disparadores) y el **reinicio** por coherencia de escritura; el **SQL recursivo**; los **cambios de contexto** entre PL/SQL y SQL; la **atomicidad a nivel de sentencia**; y cómo se reparte el **tiempo** de una sentencia en el modelo de tiempo. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Para optimizar una sentencia hay que saber **dónde** se gasta su tiempo: en la red (demasiados viajes), en el análisis (análisis duros repetidos), en la optimización (planes caros de calcular), en la ejecución (lecturas lógicas y físicas, ordenaciones, uniones), en la generación de *redo* y *undo*, en esperas por bloqueos o en la devolución de filas al cliente.

Oracle procesa cada sentencia en **fases bien definidas**, y cada fase deja rastro en estadísticas, eventos de espera y trazas. Esta semana recorre esas fases:

| Documento | Fase |
| --- | --- |
| [S32D1](S32D1_PROCESAMIENTO_SQL.md) (este) | Visión completa: llamadas, ejecución de consultas y DML |
| [S32D2](S32D2_PARSING.md) | Análisis (*parsing*) |
| [S32D3](S32D3_CBO.md) | Optimizador basado en costes |
| [S32D4](S32D4_CURSOR_SHARING.md) | Compartición de cursores |
| [S32D5](S32D5_EXECUTION_PLANS.md) | Planes de ejecución y su estabilidad |

---

## 2. Fundamentos y conceptos

### 2.1. Llamadas del cliente

| Llamada (OCI) | Función | Viaje de red |
| --- | --- | --- |
| **Parse** | Enviar el texto; el servidor lo analiza (o encuentra un cursor compartido) | Puede agruparse con otras llamadas |
| **Bind** | Asociar valores a las variables de enlace | Normalmente con la ejecución |
| **Execute** | Ejecutar: para un DML, todo el trabajo; para una consulta, preparar el primer resultado | Sí |
| **Fetch** | Obtener filas (en **lotes** de `arraysize`/`prefetch` filas) | Uno por lote |
| **Close** | Cerrar el cursor | Diferido/agrupado |

| Concepto | Detalle |
| --- | --- |
| **Viaje de red** (*round trip*) | Cada intercambio cliente-servidor; visible como espera **`SQL*Net message from client`** (inactiva) entre llamadas y como estadística `SQL*Net roundtrips to/from client` |
| *Array fetch* | Devolver muchas filas por viaje (`arraysize` en SQL*Plus, `setFetchSize` en JDBC, *prefetch* en OCI) |
| Operaciones por lotes | `executeBatch`, `FORALL` en PL/SQL, inserciones con *array binding*: muchas filas por llamada |
| Consecuencia | Una aplicación que obtiene 1 000 000 filas con un tamaño de lote de 10 hace 100 000 viajes: el tiempo está en la red, no en la base |

### 2.2. Etapas en el servidor

```text
1. Comprobación sintáctica          → ¿está bien escrita?                       (ORA-00900..)
2. Comprobación semántica           → ¿existen los objetos y columnas? ¿privilegios?   (row cache)
3. Búsqueda en la shared pool       → hash del texto → ¿cursor padre e hijo reutilizable?
      ├─ sí  → ANÁLISIS BLANDO → saltar a 6
      └─ no  → ANÁLISIS DURO
4. Optimización                     → transformaciones, estimaciones, elección del plan  (S32D3)
5. Generación de row sources        → árbol ejecutable (plan) en la library cache
6. Ejecución                        → recorrer el árbol de operaciones
7. Obtención (consultas)            → devolver filas en lotes
```

### 2.3. Árbol de operaciones (*row sources*)

| Concepto | Detalle |
| --- | --- |
| ***Row source*** | Operación que produce filas (recorrido de tabla, acceso por índice, unión, ordenación, agregación...) |
| Árbol | Cada operación consume las filas de sus hijas: el plan de ejecución es este árbol ([S13D3](S13D3_PLANES_EJECUCION.md)) |
| Modelo iterativo | La operación raíz pide filas a sus hijas, que piden a las suyas: muchas operaciones son **en tubería** (devuelven filas en cuanto las tienen) |
| Operaciones bloqueantes | Ordenaciones, agregaciones *hash*, construcción de la tabla *hash* de una unión: deben consumir toda su entrada antes de devolver la primera fila |
| Consecuencia | Con `FIRST_ROWS` o `FETCH FIRST n ROWS`, los planes en tubería devuelven las primeras filas rápido |

---

## 3. Arquitectura y componentes

### 3.1. Ejecución de una consulta

| Aspecto | Detalle |
| --- | --- |
| Instantánea | El **SCN** de la sentencia se fija al empezar la ejecución (o de la transacción en `SERIALIZABLE`/`READ ONLY`) ([S11D3](S11D3_MVCC.md)) |
| Lecturas | **Lecturas consistentes** (*consistent gets*) de cada bloque a ese SCN, con clones CR si hace falta ([S31D2](S31D2_BUFFER_CACHE.md)) |
| Áreas de trabajo | Ordenaciones y *hash* en la PGA, con posible volcado al temporal ([S31D5](S31D5_PGA.md)) |
| Lecturas físicas | `db file sequential read` (un bloque), `db file scattered read` (multibloque en caché), `direct path read` |
| Obtención | En lotes; entre lotes, la sentencia "espera al cliente" |
| Coherencia | Todas las filas, aunque la obtención dure horas, son del mismo SCN (o `ORA-01555` si el *undo* ya no alcanza) |

### 3.2. Ejecución de un DML

| Paso | Detalle |
| --- | --- |
| 1. Localizar las filas | Con **lecturas consistentes** al SCN de la sentencia (como una consulta) |
| 2. Obtener cada bloque en **modo actual** | `db block gets`: la versión actual del bloque, para modificarla |
| 3. Comprobar la fila | ¿Sigue cumpliendo las condiciones en la versión actual? ¿Está bloqueada por otra transacción? (si lo está, esperar `enq: TX - row lock contention`) |
| 4. Generar ***undo*** | Imagen anterior de la fila/columnas en el segmento de *undo* de la transacción (con su propio *redo*) |
| 5. Generar ***redo*** | Vectores de cambio del bloque de datos y del *undo* ([S31D4](S31D4_REDO_BUFFER.md)) |
| 6. Modificar el bloque | Fila, entrada en la ITL, byte de bloqueo |
| 7. Índices | Mantener cada índice afectado (con su *undo* y *redo*) |
| 8. Restricciones | Comprobar unicidad, claves foráneas (bloqueos sobre el padre/hijos), `CHECK` |
| 9. Disparadores | Antes/después, por fila o sentencia |
| 10. Resultado | Filas procesadas; la transacción sigue abierta hasta `COMMIT` |

### 3.3. Coherencia de escritura y reinicio de la sentencia

| Situación | Comportamiento de Oracle |
| --- | --- |
| Una fila encontrada en modo consistente ha **cambiado** en modo actual de forma que afecta a las columnas usadas en la condición | Oracle **revierte** lo que la sentencia llevaba hecho (*rollback* hasta un punto de guardado implícito), toma un **SCN nuevo** y **reinicia** la sentencia (*write consistency restart*), esta vez bloqueando las filas en modo `SELECT FOR UPDATE` antes de modificarlas |
| Consecuencia | La sentencia completa ve un estado coherente; su coste puede **duplicarse**; los disparadores pueden ejecutarse dos veces (por eso los disparadores no deben tener efectos no transaccionales) |
| Diferencia con PostgreSQL | PostgreSQL usa `EvalPlanQual` fila a fila sin reiniciar la sentencia ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 3.1) |

### 3.4. Atomicidad a nivel de sentencia

| Situación | Comportamiento |
| --- | --- |
| Error durante una sentencia (restricción violada en la fila 50 000 de 100 000) | Se deshacen **solo los cambios de esa sentencia** (punto de guardado implícito); la transacción sigue con los cambios anteriores |
| Diferencia con PostgreSQL | En PostgreSQL, un error **aborta toda la transacción** (estado `idle in transaction (aborted)`) salvo que se usen *savepoints* |
| Excepciones de DML en lote | `FORALL ... SAVE EXCEPTIONS` y `LOG ERRORS INTO` para continuar ante errores por fila ([S12D5](S12D5_BULK_PROCESSING.md)) |

### 3.5. SQL recursivo

| Origen | Ejemplos |
| --- | --- |
| Análisis | Consultas al diccionario que no están en la *row cache* |
| Gestión del espacio | Asignar extensiones, actualizar segmentos |
| Secuencias | Actualizar `SEQ$` cuando se agota la caché |
| DDL | Todo el DDL se implementa con SQL recursivo sobre el diccionario |
| Disparadores, funciones PL/SQL, auditoría | Sentencias ejecutadas en nombre de la sentencia de usuario |
| Medida | Estadística `recursive calls`; en las trazas, `dep > 0` |

### 3.6. Cambios de contexto PL/SQL ↔ SQL

| Situación | Coste |
| --- | --- |
| Un bucle PL/SQL que ejecuta un `SELECT`/`INSERT` por iteración | Un cambio al motor SQL y vuelta por fila |
| Una consulta que llama a una función PL/SQL por fila | Un cambio al motor PL/SQL por fila |
| Mitigación | Procesamiento por conjuntos, `BULK COLLECT`/`FORALL`, `PRAGMA UDF` o funciones en la cláusula `WITH` (12c+), *result cache* de funciones, *scalar subquery caching* ([S12D4](S12D4_PLSQL_AVANZADO.md), [S12D5](S12D5_BULK_PROCESSING.md)) |

---

## 4. Funcionamiento interno

### 4.1. El tiempo de una sentencia en el modelo de tiempo

| Componente (`V$SESS_TIME_MODEL`) | Fase |
| --- | --- |
| `parse time elapsed`, `hard parse elapsed time` | Análisis (y optimización en el duro) |
| `sql execute elapsed time` | Ejecución (incluye lecturas, esperas) |
| `PL/SQL execution elapsed time` | Código PL/SQL |
| `connection management call elapsed time` | Conexiones y desconexiones |
| `DB CPU` | CPU dentro de todo lo anterior |
| Fuera del DB time | `SQL*Net message from client` (la aplicación o la red) |

### 4.2. Traza 10046 y `tkprof`: las fases a la vista

```text
SELECT * FROM pedidos WHERE cliente_id = :b1

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse     5000      0.41       0.44          0          0          0           0
Execute   5000      0.22       0.25          0          0          0           0
Fetch    10000      1.92       2.30         12      40220          0       52031
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total    20000      2.55       2.99         12      40220          0       52031

Misses in library cache during parse: 1          ← un análisis duro; 4 999 blandos
Elapsed times include waiting on following events:
  Event waited on                             Times   Max. Wait  Total Waited
  SQL*Net message to client                   10000        0.00          0.01
  SQL*Net message from client                 10000        0.92        212.33   ← el tiempo está en el cliente
  db file sequential read                        12        0.01          0.04
```

| Lectura | Interpretación |
| --- | --- |
| `Parse count` = `Execute count` | La aplicación analiza en cada ejecución (no reutiliza el cursor): análisis blandos evitables |
| `Misses in library cache` | Análisis duros |
| `query` / `current` | Lecturas consistentes / en modo actual |
| `SQL*Net message from client` dominante | La base espera a la aplicación |

(La traza 10046 se activa con `DBMS_MONITOR.SESSION_TRACE_ENABLE(..., waits => TRUE, binds => TRUE)` y se formatea con `tkprof`; [S13D1](S13D1_SQL_TUNING_BASICO.md), sección 3.2.)

---

## 5. Conceptos técnicos importantes

### 5.1. Dónde se va el tiempo y qué hacer

| Fase dominante | Señal | Acción |
| --- | --- | --- |
| Red / cliente | `SQL*Net message from client`, muchos viajes | *Array fetch*, lotes, menos llamadas |
| Análisis | `parse count` ≈ ejecuciones, análisis duros | Variables de enlace, reutilizar cursores, caché de sentencias ([S32D2](S32D2_PARSING.md)) |
| Optimización | `hard parse elapsed time` alto con pocos análisis duros | Sentencias muy complejas, muchas particiones ([S32D3](S32D3_CBO.md)) |
| Ejecución: lecturas lógicas | `query` alto por fila devuelta | Plan, índices ([S32D5](S32D5_EXECUTION_PLANS.md)) |
| Ejecución: E/S | `db file sequential/scattered read`, `direct path read` | Plan, caché |
| DML | `redo size`, mantenimiento de índices, bloqueos | Índices innecesarios, lotes, diseño |
| PL/SQL | Cambios de contexto | Procesamiento por conjuntos |

### 5.2. Procesamiento SQL: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S27D1](S27D1_ARQUITECTURA_INTERNA.md)) |
| --- | --- | --- |
| Cursores y planes | Compartidos en la *library cache* | Por sesión |
| Coherencia de escritura | Reinicio de la sentencia | `EvalPlanQual` por fila |
| Error en una sentencia | Revierte solo la sentencia | Aborta la transacción |
| Obtención | Lotes (*array fetch*) en el protocolo | Filas en flujo; cursores del lado del servidor para lotes |
| Traza detallada | 10046 + `tkprof` | `auto_explain`, `log_min_duration_statement` |

---

## 6. Ejemplos ilustrativos

### 6.1. Viajes de red por ejecución

```sql
SELECT s.sid, s.username, s.module,
       MAX(DECODE(n.name, 'SQL*Net roundtrips to/from client', st.value)) AS viajes,
       MAX(DECODE(n.name, 'execute count', st.value))                      AS ejecuciones,
       MAX(DECODE(n.name, 'user calls', st.value))                         AS llamadas
FROM   v$sesstat st JOIN v$statname n USING (statistic#) JOIN v$session s ON s.sid = st.sid
WHERE  n.name IN ('SQL*Net roundtrips to/from client', 'execute count', 'user calls') AND s.type = 'USER'
GROUP  BY s.sid, s.username, s.module ORDER BY viajes DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.2. Efecto del tamaño de lote

```sql
SET ARRAYSIZE 15
SET AUTOTRACE TRACEONLY STATISTICS
SELECT * FROM app.movimientos WHERE fecha >= DATE '2026-12-01';
--   SQL*Net roundtrips to/from client: 68004
SET ARRAYSIZE 500
SELECT * FROM app.movimientos WHERE fecha >= DATE '2026-12-01';
--   SQL*Net roundtrips to/from client: 2042
```

### 6.3. Reinicio por coherencia de escritura (observación)

```sql
-- Demostración en pruebas: un disparador BEFORE UPDATE por fila que cuenta sus ejecuciones en una variable de paquete
CREATE OR REPLACE PACKAGE contador AS n NUMBER := 0; END;
/
CREATE OR REPLACE TRIGGER t_cuenta BEFORE UPDATE ON app.stock FOR EACH ROW
BEGIN contador.n := contador.n + 1; END;
/
-- Sesión 1: UPDATE app.stock SET cantidad = 5 WHERE producto = 'A';   (sin confirmar)
-- Sesión 2: UPDATE app.stock SET cantidad = cantidad + 1 WHERE cantidad > 0;   → espera
-- Sesión 1: COMMIT
-- Sesión 2: EXEC DBMS_OUTPUT.PUT_LINE(contador.n);   → más ejecuciones que filas actualizadas si hubo reinicio
```

Por eso los disparadores no deben tener efectos fuera de la transacción: una sentencia reiniciada los ejecuta de nuevo.

### 6.4. Atomicidad por sentencia

```sql
INSERT INTO t VALUES (1);
INSERT INTO t VALUES (1);        -- ORA-00001: solo falla esta sentencia
INSERT INTO t VALUES (2);
COMMIT;                          -- se confirman 1 y 2
```

### 6.5. Cambios de contexto evitados

```sql
-- Por fila (lento)
FOR r IN (SELECT id FROM app.pedidos WHERE estado = 'NUEVO') LOOP
  UPDATE app.pedidos SET estado = 'PROCESADO' WHERE id = r.id;
END LOOP;
-- Por conjunto
UPDATE app.pedidos SET estado = 'PROCESADO' WHERE estado = 'NUEVO';
```

---

## 7. Enfoque profesional DBA

- **Conocer las llamadas** del cliente y medir los **viajes de red**: muchos problemas "de la base" están en la red o en la aplicación.
- **Recorrer las etapas** del procesamiento y saber qué estadística o espera corresponde a cada una.
- **Entender la ejecución de un DML** (modo consistente y actual, *undo*, *redo*, índices, restricciones) para estimar su coste.
- **Conocer el reinicio por coherencia de escritura** y la **atomicidad por sentencia**, y sus diferencias con PostgreSQL.
- **Detectar SQL recursivo** y cambios de contexto excesivos.
- **Usar la traza 10046 y `tkprof`** para ver las fases de una sentencia concreta.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tamaños de lote pequeños en extracciones masivas | Tiempo en la red | *Array fetch* |
| Aplicaciones que reanalizan en cada ejecución | CPU y *mutex* | Reutilizar sentencias |
| Disparadores con efectos externos (correo, archivos) | Duplicados por reinicios | Efectos solo transaccionales o tras `COMMIT` |
| DML fila a fila desde la aplicación | Viajes, *redo*, `log file sync` | Lotes |
| Trazas 10046 en producción con `binds` | Volumen y datos sensibles | Acotadas en tiempo y sesión |

---

## 9. Resumen conceptual

- El cliente interactúa con llamadas **parse**, **bind**, **execute**, **fetch** y **close**; cada intercambio es un **viaje de red**, y el *array fetch* y las operaciones por lotes los reducen.
- En el servidor, una sentencia pasa por **comprobación sintáctica y semántica**, **búsqueda en la *shared pool*** (análisis blando o duro), **optimización**, **generación del árbol de operaciones** y **ejecución**.
- Las consultas leen en **modo consistente** a un SCN; los DML localizan filas en modo consistente, las modifican en **modo actual** y generan ***undo*** y ***redo***, mantienen índices y comprueban restricciones.
- Si una fila cambia de forma relevante, Oracle **reinicia la sentencia**; un error deshace **solo la sentencia**.
- El **SQL recursivo** y los **cambios de contexto** PL/SQL ↔ SQL añaden coste oculto; el **modelo de tiempo** y la **traza 10046** muestran dónde se gasta el tiempo.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: SQL Processing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/sql-processing.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (statement-level read consistency, write consistency)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — SQL Tuning Guide: Performing Application Tracing (10046, `tkprof`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/performing-application-tracing.html)
- [Oracle Database 19c — Concepts: Transactions (statement-level atomicity)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Measuring Database Performance (modelo de tiempo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/measuring-database-performance.html)
