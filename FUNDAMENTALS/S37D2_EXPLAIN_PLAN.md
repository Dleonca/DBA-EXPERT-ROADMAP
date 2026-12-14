# `EXPLAIN PLAN` y la tabla de planes

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** `EXPLAIN PLAN` frente a `DBMS_XPLAN.DISPLAY_CURSOR`, la anatomía de un plan y el método de lectura se estudiaron en [S13D3](S13D3_PLANES_EJECUCION.md) (secciones 3.3 y 3.4, y ejemplo 6.4 sobre las variables de enlace); el orden de ejecución, los planes paralelos y con particiones, en [S32D5](S32D5_EXECUTION_PLANS.md); el CBO y sus costes, en [S37D1](S37D1_ORACLE_CBO.md). Este documento estudia la sentencia **`EXPLAIN PLAN`** como herramienta: su **sintaxis** y su **funcionamiento** (análisis sin ejecución); la **tabla de planes** (`PLAN_TABLE`, su implementación como tabla temporal global, sus **columnas** y el contenido de `OTHER_XML`); los **motivos** por los que el plan explicado puede **diferir** del real (variables de enlace, conversión de tipos, entorno del optimizador, características adaptativas, estadísticas en el momento del análisis); los **usos legítimos** (sentencias aún no ejecutadas, DDL, estimación del tamaño de índices, comparación de alternativas con indicaciones); **AUTOTRACE** y las herramientas cliente; y la equivalencia con **`V$SQL_PLAN`** y `DBA_HIST_SQL_PLAN`. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

`EXPLAIN PLAN` es la herramienta más antigua y más usada para ver un plan en Oracle, y también la más malinterpretada. Su resultado **no** es el plan que ejecuta la base de datos: es el plan que el optimizador **elegiría ahora**, en esta sesión, para el texto dado, **sin** conocer los valores de las variables de enlace y **sin** ejecutar nada.

A menudo coincide con el real. Cuando no coincide, lleva a conclusiones equivocadas. Por ejemplo, se "demuestra" que la consulta usa un índice cuando en producción hace un recorrido completo.

Bien usado, `EXPLAIN PLAN` es valioso:

- para sentencias que todavía no existen en la caché;
- para DDL;
- para comparar alternativas con indicaciones;
- para estimar el tamaño de un índice antes de crearlo.

Este documento explica qué hace exactamente y cuándo se puede confiar en él.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis

```sql
EXPLAIN PLAN
  [SET STATEMENT_ID = 'etiqueta']
  [INTO [esquema.]tabla_de_planes]
FOR sentencia;
```

| Elemento | Detalle |
| --- | --- |
| `SET STATEMENT_ID` | Etiqueta para distinguir varios planes en la misma tabla |
| `INTO` | Tabla de planes alternativa (por defecto, `PLAN_TABLE`) |
| Sentencias admitidas | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CREATE TABLE ... AS SELECT`, `CREATE INDEX`, `ALTER INDEX ... REBUILD` |
| Qué hace | **Analiza y optimiza** la sentencia (con las estadísticas y parámetros actuales de la sesión) y escribe el plan en la tabla; **no** la ejecuta, **no** la deja en la caché de cursores como un cursor normal |
| Visualización | `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY)` ([S37D3](S37D3_DBMS_XPLAN.md)) |
| Transacción | Las filas de la tabla de planes forman parte de la transacción de la sesión |

### 2.2. La tabla de planes

| Aspecto | Detalle |
| --- | --- |
| Implementación (10g+) | `PLAN_TABLE` es un **sinónimo público** de `SYS.PLAN_TABLE$`, una **tabla temporal global** (`ON COMMIT PRESERVE ROWS`): cada sesión ve solo sus filas y desaparecen al cerrarla |
| Tabla propia | Se puede crear con `@?/rdbms/admin/utlxplan.sql` para conservar planes entre sesiones |
| Versiones antiguas | Tablas `PLAN_TABLE` creadas por esquemas en versiones antiguas pueden carecer de columnas: `DBMS_XPLAN` avisa de que la tabla está obsoleta |

### 2.3. Columnas principales

| Columna | Contenido |
| --- | --- |
| `STATEMENT_ID`, `PLAN_ID`, `TIMESTAMP` | Identificación del plan |
| `ID`, `PARENT_ID`, `DEPTH`, `POSITION` | Estructura del árbol; en la fila 0, `POSITION` contiene el **coste total** |
| `OPERATION`, `OPTIONS` | Operación (`TABLE ACCESS`, `INDEX`, `HASH JOIN`...) y variante (`FULL`, `RANGE SCAN`, `BY INDEX ROWID BATCHED`...) |
| `OBJECT_OWNER`, `OBJECT_NAME`, `OBJECT_ALIAS`, `OBJECT_TYPE` | Objeto accedido y su alias en la consulta (`P@SEL$1`) |
| `QBLOCK_NAME` | Bloque de consulta (`SEL$1`, `SEL$5DA710D3` tras transformaciones) |
| `COST`, `IO_COST`, `CPU_COST` | Coste total y su descomposición |
| `CARDINALITY`, `BYTES` | Filas y bytes estimados |
| `TIME` | Tiempo estimado en segundos |
| `TEMP_SPACE` | Espacio temporal estimado (ordenaciones, *hash*) |
| `ACCESS_PREDICATES`, `FILTER_PREDICATES` | Predicados de acceso y de filtro |
| `PROJECTION` | Columnas que produce cada operación |
| `PARTITION_START`, `PARTITION_STOP`, `PARTITION_ID` | Particiones (`KEY`, números, `INVALID`) |
| `DISTRIBUTION`, `OTHER_TAG` | Distribución y papel en planes paralelos (`PARALLEL_TO_PARALLEL`, `PARALLEL_FROM_SERIAL`...) |
| **`OTHER_XML`** | XML con información adicional (fila 1 normalmente) |

### 2.4. `OTHER_XML`

| Elemento | Contenido |
| --- | --- |
| `<info type="plan_hash">` | Valor *hash* del plan |
| `<info type="dynamic_sampling">` | Nivel de estadísticas dinámicas usado |
| `<info type="adaptive_plan">` | Plan adaptativo |
| `<info type="db_version">`, `parse_schema` | Versión y esquema |
| `<outline_data>` | **Indicaciones completas** que reproducen el plan (el *outline*) |
| `<hint_usage>` (19c+) | Indicaciones usadas, no usadas o con errores |
| `<peeked_binds>` | **Ausente** en `EXPLAIN PLAN` (no hay valores espiados); presente en `V$SQL_PLAN` |
| `<displaymap>` | Correspondencia de líneas en planes adaptativos |

---

## 3. Arquitectura y componentes

### 3.1. Por qué el plan explicado puede diferir del real

| Causa | Detalle |
| --- | --- |
| **Variables de enlace** | `EXPLAIN PLAN` no espía valores: usa selectividades por defecto (5 % para rangos) o la densidad; el cursor real se optimizó con el valor espiado ([S32D4](S32D4_CURSOR_SHARING.md)) |
| **Tipos de las variables** | En `EXPLAIN PLAN`, todas las variables se tratan como `VARCHAR2`: una columna `NUMBER` comparada con `:b` puede mostrar una conversión que en la ejecución real no existe (o al revés) |
| **Entorno del optimizador** | Parámetros de la sesión (`OPTIMIZER_MODE`, `CURSOR_SHARING`, `NLS_SORT`, paralelismo) distintos de los de la aplicación |
| **Estadísticas** | Pueden haber cambiado desde que se analizó el cursor real |
| **Características adaptativas** | El plan explicado muestra el plan **por defecto**; el real puede haber cambiado en ejecución (`+ADAPTIVE` en `DISPLAY_CURSOR`) |
| **Retroalimentación y directivas** | Ejecuciones anteriores pueden haber reoptimizado el cursor real |
| **Líneas base, perfiles, parches** | Sí se aplican en `EXPLAIN PLAN` (aparecen en `Note`), pero si la sentencia no es textualmente idéntica, no |
| **Texto distinto** | Espacios, mayúsculas o literales en lugar de variables: otra sentencia para el optimizador |
| **Sustitución de literales** (`CURSOR_SHARING = FORCE`) | La aplicación usa variables generadas por el sistema; `EXPLAIN PLAN` con literales ve valores concretos |

Regla práctica: para una sentencia que ya se ha ejecutado, el plan válido es el de **`V$SQL_PLAN`** (`DISPLAY_CURSOR`), el del historial (`DBA_HIST_SQL_PLAN`) o el de SQL Monitor; `EXPLAIN PLAN` es una hipótesis.

### 3.2. Usos legítimos

| Uso | Detalle |
| --- | --- |
| Sentencias nuevas | Revisar el plan probable antes de desplegar código |
| Alternativas con indicaciones | Comparar costes y formas de distintas variantes (siempre de la misma sentencia) |
| DDL | Plan de `CREATE TABLE AS SELECT`, `CREATE INDEX` (lectura de la tabla, ordenación) |
| **Tamaño estimado de un índice** | La sección `Note` de `EXPLAIN PLAN FOR CREATE INDEX` muestra `estimated index size: N bytes` (con estadísticas de la tabla) |
| Transformaciones | Ver bloques de consulta y *outline* tras las transformaciones |
| Comprobar la poda de particiones | `Pstart`/`Pstop` con valores literales |
| Planes de sentencias que no se pueden ejecutar | DML sobre producción, consultas muy largas |

### 3.3. AUTOTRACE y herramientas cliente

| Herramienta | Plan mostrado | Estadísticas |
| --- | --- | --- |
| SQL*Plus `SET AUTOTRACE ON / TRACEONLY EXPLAIN STATISTICS` | Obtenido con **`EXPLAIN PLAN`** tras ejecutar la sentencia: puede no ser el que se ejecutó | Reales de la sesión (`consistent gets`, `physical reads`, `redo size`, `sorts`, filas) |
| `SET AUTOTRACE TRACEONLY EXPLAIN` | Plan explicado, **sin ejecutar** las consultas (los DML sí se ejecutan) | — |
| SQL Developer / SQLcl | "Explain Plan" = `EXPLAIN PLAN`; "Autotrace" en SQL Developer = plan real de la caché con estadísticas de ejecución | Según la herramienta y la versión |
| Requisitos de AUTOTRACE | Rol `PLUSTRACE` (o acceso a `V$SESSTAT`, `V$STATNAME`, `V$MYSTAT`) | — |

### 3.4. Tabla de planes frente a vistas de planes reales

| Fuente | Contenido adicional |
| --- | --- |
| `PLAN_TABLE` | Plan explicado |
| `V$SQL_PLAN` | Mismas columnas + `SQL_ID`, `CHILD_NUMBER`, `PLAN_HASH_VALUE`, `ADDRESS`, `HASH_VALUE`; `OTHER_XML` con los enlaces espiados |
| `V$SQL_PLAN_STATISTICS_ALL` | + estadísticas de ejecución por operación (`LAST_OUTPUT_ROWS`, `LAST_CR_BUFFER_GETS`, `LAST_ELAPSED_TIME`, memoria) |
| `DBA_HIST_SQL_PLAN` | Planes históricos de AWR (Diagnostics Pack) |
| `DBA_SQLSET_PLANS` | Planes en conjuntos de ajuste |
| `V$SQL_PLAN_MONITOR` | Actividad por operación en tiempo real (Tuning Pack) |

---

## 4. Funcionamiento interno

### 4.1. Plan explicado frente a real con una variable de enlace

```text
Sentencia de la aplicación: SELECT * FROM pedidos WHERE estado = :b1   (con :b1 = 'CERRADO', 95 % de filas)
EXPLAIN PLAN FOR ... WHERE estado = :b1
  → sin valor espiado: selectividad = densidad (valor no popular) → 0,1 % → INDEX RANGE SCAN
V$SQL_PLAN del cursor real
  → espiado 'CERRADO' (histograma de frecuencia: 95 %) → TABLE ACCESS FULL
Conclusión equivocada habitual: "el plan usa el índice". Correcta: mirar DISPLAY_CURSOR con +PEEKED_BINDS
```

### 4.2. Conversión de tipo aparente

```text
Columna NUMERO_FACTURA es NUMBER; la aplicación envía :b1 como NUMBER
EXPLAIN PLAN FOR ... WHERE numero_factura = :b1
  → :b1 se trata como VARCHAR2 → filter(numero_factura = TO_NUMBER(:b1)) — sigue usando el índice, el
    TO_NUMBER se aplica a la variable
Caso inverso peligroso: columna VARCHAR2 y la aplicación envía NUMBER
  → en la ejecución real: filter(TO_NUMBER(codigo) = :b1) → el índice de CODIGO no se usa
  → EXPLAIN PLAN (que trata :b1 como VARCHAR2) muestra INDEX RANGE SCAN: falso negativo
```

---

## 5. Conceptos técnicos importantes

### 5.1. Cuándo fiarse de `EXPLAIN PLAN`

| Situación | Fiabilidad |
| --- | --- |
| Sentencia con literales, sin histogramas sensibles, mismo entorno | Alta |
| Sentencia con variables de enlace y columnas con histograma | Baja |
| Tipos de variables distintos de `VARCHAR2` sobre columnas no `VARCHAR2` | Media/baja |
| Sentencia que ya está en la caché | Usar `DISPLAY_CURSOR` |
| Planes adaptativos o reoptimizados | Baja |
| DDL y estimación de índices | Alta (es la herramienta adecuada) |

### 5.2. `EXPLAIN PLAN` frente a `EXPLAIN` de PostgreSQL

| Aspecto | Oracle `EXPLAIN PLAN` | PostgreSQL `EXPLAIN` |
| --- | --- | --- |
| Ejecución | Nunca | Solo con `ANALYZE` |
| Dónde queda el plan | Tabla de planes | Salida directa |
| Parámetros | Sin valores ni tipos reales | `EXPLAIN (GENERIC_PLAN)` (16+) o con valores concretos |
| Plan real de una sentencia ejecutada | `V$SQL_PLAN` / `DISPLAY_CURSOR` | No hay caché global: `auto_explain` o repetir con `ANALYZE` |
| Estimación del tamaño de índices | Sí (`CREATE INDEX`) | No (extensiones como `hypopg`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Varios planes con etiqueta

```sql
EXPLAIN PLAN SET STATEMENT_ID = 'FULL' FOR
  SELECT /*+ FULL(p) */ SUM(total) FROM ventas.pedidos p WHERE fecha >= DATE '2026-12-01';
EXPLAIN PLAN SET STATEMENT_ID = 'IDX' FOR
  SELECT /*+ INDEX(p pedidos_fecha_ix) */ SUM(total) FROM ventas.pedidos p WHERE fecha >= DATE '2026-12-01';
SELECT statement_id, cost, cardinality FROM plan_table WHERE id = 0;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(statement_id => 'IDX'));
```

### 6.2. Tamaño estimado de un índice

```sql
EXPLAIN PLAN FOR CREATE INDEX ventas.pedidos_cli_fecha_ix ON ventas.pedidos (cliente_id, fecha);
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
-- Note
-- -----
--    - estimated index size: 402M bytes
```

### 6.3. Consultar la tabla de planes directamente

```sql
SELECT LPAD(' ', depth * 2) || operation || ' ' || options AS operacion, object_name, cost, cardinality,
       access_predicates, filter_predicates
FROM   plan_table WHERE statement_id = 'IDX' ORDER BY id;
```

### 6.4. *Outline* desde `OTHER_XML`

```sql
SELECT EXTRACTVALUE(VALUE(h), '/hint') AS indicacion
FROM   plan_table p,
       TABLE(XMLSEQUENCE(EXTRACT(XMLTYPE(p.other_xml), '/*/outline_data/hint'))) h
WHERE  p.statement_id = 'IDX' AND p.other_xml IS NOT NULL;
```

### 6.5. AUTOTRACE en SQL*Plus

```text
SQL> SET AUTOTRACE TRACEONLY STATISTICS
SQL> SELECT COUNT(*) FROM ventas.pedidos WHERE cliente_id = 42;

Statistics
----------------------------------------------------------
          0  recursive calls
          0  db block gets
         52  consistent gets
          0  physical reads
          0  redo size
          1  rows processed
```

### 6.6. Comparar con el plan real

```sql
SELECT /* prueba_37 */ * FROM ventas.pedidos WHERE estado = :b1;
SELECT sql_id, child_number, plan_hash_value FROM v$sql WHERE sql_text LIKE 'SELECT /* prueba_37 */%';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('&sql_id', NULL, 'TYPICAL +PEEKED_BINDS'));
```

---

## 7. Enfoque profesional DBA

- **Entender qué hace `EXPLAIN PLAN`**: optimizar sin ejecutar, sin valores ni tipos reales de las variables.
- **Conocer la tabla de planes** y sus columnas, incluido `OTHER_XML` con el *outline*.
- **Identificar las causas** de divergencia con el plan real y usar `DISPLAY_CURSOR` para sentencias ya ejecutadas.
- **Usarlo donde aporta**: código nuevo, DDL, estimación de índices, comparación de alternativas.
- **Saber qué muestra cada herramienta cliente** (AUTOTRACE, SQL Developer, SQLcl).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Diagnosticar producción con `EXPLAIN PLAN` | Plan distinto del real | `DISPLAY_CURSOR`, AWR, SQL Monitor |
| `AUTOTRACE` para afirmar qué plan se usó | El plan mostrado es explicado | Plan de la caché |
| `EXPLAIN PLAN` de DML | No se ejecuta, pero `AUTOTRACE` sí ejecuta DML | Transacción revertida |
| Tablas de planes antiguas en esquemas | Columnas ausentes | Eliminarlas y usar la pública |
| Comparar costes de sentencias distintas | Sin significado | Solo variantes de la misma sentencia |

---

## 9. Resumen conceptual

- `EXPLAIN PLAN` **optimiza sin ejecutar** y guarda el plan en la **tabla de planes**. `PLAN_TABLE` es una tabla temporal global accesible por un sinónimo público.
- Sus columnas describen el árbol, los costes, las cardinalidades, los predicados, la proyección, las particiones y el paralelismo. **`OTHER_XML`** contiene el *outline*, el uso de indicaciones y la información adaptativa.
- Puede **diferir del plan real** por las **variables de enlace** (sin valores espiados, tratadas como `VARCHAR2`), el entorno, las estadísticas, las características adaptativas, la reoptimización y el texto exacto.
- Es útil para **código nuevo**, **DDL**, la **estimación del tamaño de índices** y la **comparación de alternativas**. Para sentencias ejecutadas manda `V$SQL_PLAN`.
- **AUTOTRACE** de SQL*Plus combina un plan explicado con estadísticas reales.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Language Reference: `EXPLAIN PLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/EXPLAIN-PLAN.html)
- [Oracle Database 19c — SQL Tuning Guide: Generating and Displaying Execution Plans; PLAN_TABLE Columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html)
- [Oracle Database 19c — SQL Tuning Guide: Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — SQL*Plus User's Guide and Reference: Tuning SQL*Plus (AUTOTRACE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database 19c — Reference: `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL`, `DBA_HIST_SQL_PLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
