# Perfiles SQL

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** los perfiles SQL se presentaron entre los mecanismos de control de planes, junto con las líneas base (SQL Plan Management), los parches SQL y los *stored outlines*, en [S32D5](S32D5_EXECUTION_PLANS.md) (sección 3.2); el SQL Tuning Advisor que los genera, en [S37D4](S37D4_SQL_TUNING_ADVISOR.md); el *outline* de un plan, en [S37D3](S37D3_DBMS_XPLAN.md). Este documento estudia el **perfil SQL** por dentro: **qué contiene** (indicaciones de estimación `OPT_ESTIMATE`, estadísticas de objetos, parámetros del optimizador, o un *outline* completo en los perfiles manuales); **cómo se asocia** a una sentencia (**firma** exacta o con **coincidencia forzada** de literales); **dónde se guarda** y cómo se consulta; las **categorías** para probar perfiles sin afectar a la producción; su **ciclo de vida** (aceptar, modificar, desactivar, eliminar, **transportar** entre bases); los **perfiles manuales** construidos a partir de un *outline*; la **interacción** con las líneas base y los parches; su **envejecimiento**; y **cuándo usar** cada mecanismo de control. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un perfil SQL es **información adicional** que el optimizador usa al analizar una sentencia concreta, sin que haya que cambiar el código. A diferencia de una línea base, que restringe los planes permitidos, el perfil típico generado por el SQL Tuning Advisor **no fija un plan**: corrige las estimaciones (por ejemplo, "esta unión devuelve 4,4 veces más filas de las que calculas") y deja que el optimizador elija con mejor información.

Esa diferencia es su ventaja y su riesgo:

- el perfil **se adapta** a cambios moderados en los datos;
- pero sus factores pueden quedar **obsoletos** cuando los datos cambian mucho.

Además, existe una forma de perfil que sí fija el plan (el perfil "manual" con un *outline* completo), muy usada en la práctica para estabilizar sentencias de aplicaciones que no se pueden modificar.

---

## 2. Fundamentos y conceptos

### 2.1. Contenido de un perfil

| Tipo de contenido | Ejemplo | Efecto |
| --- | --- | --- |
| **`OPT_ESTIMATE`** | `OPT_ESTIMATE(@"SEL$1", TABLE, "P"@"SEL$1", SCALE_ROWS=4.375)`; `OPT_ESTIMATE(@"SEL$1", JOIN, ("P"@"SEL$1", "L"@"SEL$1"), SCALE_ROWS=12.1)`; `OPT_ESTIMATE(..., INDEX_SCAN, ..., ROWS=...)` | Multiplica o fija la cardinalidad estimada de una tabla, una unión o un recorrido de índice |
| Estadísticas | `TABLE_STATS(...)`, `COLUMN_STATS(...)`, `INDEX_STATS(...)` | Sustituye estadísticas para esta sentencia |
| Parámetros del optimizador | `OPTIMIZER_FEATURES_ENABLE(...)`, `FIRST_ROWS(n)`, `ALL_ROWS` | Cambia el objetivo o la versión del optimizador para la sentencia |
| `IGNORE_OPTIM_EMBEDDED_HINTS` | — | Ignora las indicaciones escritas en la sentencia |
| **Outline completo** (perfiles manuales) | `LEADING(...) USE_HASH(...) INDEX_RS_ASC(...) ...` | Reproduce un plan concreto (efecto parecido a fijarlo) |
| Paralelismo | `PARALLEL` / grado | Ejecución paralela recomendada |

### 2.2. Asociación a una sentencia: la firma

| Concepto | Detalle |
| --- | --- |
| **Firma exacta** (`EXACT_MATCHING_SIGNATURE` en `V$SQL`) | *Hash* del texto normalizado (espacios y mayúsculas fuera de los literales): sentencias con literales distintos tienen firmas distintas |
| **Firma con coincidencia forzada** (`FORCE_MATCHING_SIGNATURE`) | *Hash* del texto con los **literales sustituidos** por variables: todas las variantes con distintos literales comparten firma |
| `force_match => FALSE` (por defecto) | El perfil se aplica solo al texto exacto |
| `force_match => TRUE` | Se aplica a todas las sentencias con la misma firma forzada: imprescindible para aplicaciones que usan **literales** |
| Prioridad | Un perfil de firma exacta prevalece sobre uno de coincidencia forzada |
| Esquema | La firma no incluye el esquema: el perfil se aplica a la sentencia en cualquier esquema que la analice |

### 2.3. Almacenamiento y consulta

| Elemento | Detalle |
| --- | --- |
| Vista | **`DBA_SQL_PROFILES`**: `NAME`, `CATEGORY`, `SIGNATURE`, `SQL_TEXT`, `TYPE` (`MANUAL`, `AUTO`), `STATUS` (`ENABLED`/`DISABLED`), `FORCE_MATCHING`, `CREATED`, `LAST_MODIFIED`, `DESCRIPTION` |
| Contenido (indicaciones) | Tablas internas del diccionario (`SYS.SQLOBJ$`, `SYS.SQLOBJ$DATA`, columna XML con las indicaciones), compartidas con las líneas base y los parches |
| En el cursor | `V$SQL.SQL_PROFILE` (nombre del perfil aplicado) |
| En el plan | `Note: - SQL profile "SYS_SQLPROF_01..." used for this statement` |
| En AWR | `DBA_HIST_SQLSTAT.SQL_PROFILE` |

### 2.4. Categorías

| Aspecto | Detalle |
| --- | --- |
| Qué son | Etiqueta del perfil (`DEFAULT` por defecto) |
| Qué categoría usa una sesión | Parámetro **`SQLTUNE_CATEGORY`** (por defecto `DEFAULT`), modificable por sesión o sistema |
| Uso | **Probar** un perfil: crearlo en la categoría `PRUEBA`, activarla en una sesión (`ALTER SESSION SET SQLTUNE_CATEGORY = 'PRUEBA'`), medir, y después cambiarlo a `DEFAULT` |
| Ventaja | Validar en producción sin afectar a las demás sesiones |

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida

| Acción | API |
| --- | --- |
| Crear desde el asesor | `DBMS_SQLTUNE.ACCEPT_SQL_PROFILE(task_name, name, category, force_match, replace)` |
| Modificar | `DBMS_SQLTUNE.ALTER_SQL_PROFILE(name, attribute_name => 'STATUS' \| 'CATEGORY' \| 'DESCRIPTION' \| 'NAME', value)` |
| Desactivar | `ALTER_SQL_PROFILE(..., 'STATUS', 'DISABLED')`: deja de aplicarse sin borrarlo (útil para comparar) |
| Eliminar | `DBMS_SQLTUNE.DROP_SQL_PROFILE(name)` |
| Transportar a otra base | `CREATE_STGTAB_SQLPROF` (tabla de transporte) → `PACK_STGTAB_SQLPROF` → Data Pump de la tabla → `UNPACK_STGTAB_SQLPROF` en el destino |
| Efecto en los cursores | Crear, modificar o eliminar un perfil **invalida** los cursores de la sentencia: el siguiente análisis lo aplica (o deja de aplicarlo) |

### 3.2. Perfiles manuales a partir de un *outline*

| Aspecto | Detalle |
| --- | --- |
| Idea | Crear un perfil cuyo contenido es el **outline** completo de un plan bueno (de la caché o de AWR) |
| Herramienta habitual | Script **`coe_xfr_sql_profile.sql`** de Oracle Support (parte de SQLT): genera un script que crea el perfil con las indicaciones del plan elegido, con opción de `force_match` |
| Procedimiento subyacente | `DBMS_SQLTUNE.IMPORT_SQL_PROFILE` (poco documentado; recibe la lista de indicaciones) |
| Uso | Fijar el plan de sentencias de aplicaciones de terceros, especialmente con **literales** (`force_match`), donde las líneas base no ayudan |
| Diferencia con la línea base | El perfil **guía** la generación del plan; una línea base **restringe** los planes aceptables y permite evolución verificada |
| Riesgo | Igual que fijar un plan: deja de ser óptimo si los datos cambian; el *outline* puede dejar de reproducirse tras cambios de índices (el optimizador hace lo que puede con las indicaciones válidas) |

### 3.3. Interacción con líneas base y parches

| Combinación | Resultado |
| --- | --- |
| Perfil + línea base | El optimizador genera su plan **con el perfil**; si ese plan está aceptado en la línea base, se usa; si no, se usa el mejor plan aceptado y el nuevo se añade como **no aceptado** (pendiente de evolución) |
| Perfil + parche SQL | Ambos aportan indicaciones; los parches suelen usarse para indicaciones puntuales (por ejemplo, desactivar una característica) |
| Perfil + indicaciones en el código | Se aplican ambas, salvo `IGNORE_OPTIM_EMBEDDED_HINTS` en el perfil |
| Evolución con el STA | La evolución de líneas base puede recomendar perfiles y el STA puede proponer líneas base de planes alternativos |

### 3.4. Cuándo usar cada mecanismo

| Situación | Mecanismo preferido |
| --- | --- |
| Estimaciones erróneas que no se pueden corregir con estadísticas | **Perfil SQL** del asesor (factores de corrección) |
| Regresión de plan: restaurar un plan conocido y permitir mejoras verificadas | **Línea base** de SPM ([S32D5](S32D5_EXECUTION_PLANS.md)) |
| Aplicación con literales que no se puede modificar | Perfil con `force_match` (del asesor o manual) |
| Una indicación concreta (desactivar una transformación, forzar paralelismo) | **Parche SQL** (`DBMS_SQLDIAG.CREATE_SQL_PATCH`) |
| Corrección de fondo posible | Estadísticas, índices, reescritura: preferibles a cualquier mecanismo de control |
| Sin Tuning Pack | Líneas base y parches (incluidos en EE); los perfiles requieren el Tuning Pack |

---

## 4. Funcionamiento interno

### 4.1. Un perfil de factores que envejece

```text
Diciembre 2025: el STA crea un perfil con OPT_ESTIMATE(TABLE "P", SCALE_ROWS=4.4) y
                OPT_ESTIMATE(JOIN ("P","L"), SCALE_ROWS=12) → hash join, 9 s
Durante 2026: la tabla PEDIDOS crece ×3, la proporción de pendientes del norte se reduce a la mitad
Diciembre 2026: el factor 4,4 ya sobreestima: el optimizador cree que hay 9 veces más filas de las reales
                → elige un plan paralelo innecesario que compite con el cierre mensual
Señales: Note "SQL profile used"; E-Rows muy por encima de A-Rows en las operaciones con OPT_ESTIMATE
Acción: desactivar el perfil, medir; volver a ejecutar el STA o corregir la causa (grupo de columnas)
```

### 4.2. Sentencia con literales de una aplicación de terceros

```text
Aplicación: SELECT ... FROM movimientos WHERE cuenta = 81234567 AND fecha > DATE '2026-12-01'
  → miles de textos distintos (un literal por ejecución); cada uno se analiza y algunos eligen un plan malo
Línea base: se asocia a la firma exacta → no sirve para los demás literales
Perfil con force_match => TRUE a partir del plan bueno (outline) → se aplica a todas las variantes
Alternativa de fondo: CURSOR_SHARING = FORCE para la sesión de la aplicación (S32D4), con sus propios riesgos
```

---

## 5. Conceptos técnicos importantes

### 5.1. Gobierno de los perfiles

| Práctica | Detalle |
| --- | --- |
| Inventario | `DBA_SQL_PROFILES` con descripción del motivo, fecha y sentencia |
| Nombres descriptivos | En lugar de `SYS_SQLPROF_...`, nombres con el `SQL_ID` o el proceso |
| Revisión periódica | Comparar rendimiento con y sin el perfil (desactivarlo en una categoría de prueba) |
| Tras cambios de versión, estadísticas o esquema | Revalidar perfiles y líneas base |
| Transporte | Empaquetar los perfiles junto con las versiones de la aplicación que los necesitan |
| Preferir la corrección de fondo | El perfil es un parche; la causa sigue presente para otras sentencias |

### 5.2. Perfiles SQL frente a mecanismos de PostgreSQL

| Necesidad | Oracle | PostgreSQL |
| --- | --- | --- |
| Corregir estimaciones de una sentencia sin cambiar el código | Perfil SQL (`OPT_ESTIMATE`) | Sin equivalente nativo; `pg_hint_plan` admite la pista `Rows` para corregir filas de uniones |
| Fijar un plan sin cambiar el código | Perfil manual, línea base, parche | `pg_hint_plan` con tabla de pistas por consulta |
| Aplicar a variantes con literales | `force_match` | `pg_hint_plan` normaliza por identificador de consulta |
| Probar en una sesión | Categoría `SQLTUNE_CATEGORY` | `SET` de parámetros o pistas en la sesión |

---

## 6. Ejemplos ilustrativos

### 6.1. Aceptar un perfil en una categoría de prueba

```sql
EXEC DBMS_SQLTUNE.ACCEPT_SQL_PROFILE(task_name => 'TUNE_3fz8m2kq9wx7b', name => 'PRF_3fz8m2kq9wx7b_VENTAS_REGION', category => 'PRUEBA', force_match => TRUE);
ALTER SESSION SET sqltune_category = 'PRUEBA';
-- ejecutar la sentencia y comparar con DISPLAY_CURSOR ALLSTATS LAST
ALTER SESSION SET sqltune_category = 'DEFAULT';
EXEC DBMS_SQLTUNE.ALTER_SQL_PROFILE('PRF_3fz8m2kq9wx7b_VENTAS_REGION', 'CATEGORY', 'DEFAULT');
```

### 6.2. Perfiles existentes y su uso

```sql
SELECT name, category, status, type, force_matching, created, SUBSTR(sql_text, 1, 60) AS texto
FROM   dba_sql_profiles ORDER BY created DESC;
SELECT sql_id, child_number, plan_hash_value, sql_profile, executions
FROM   v$sql WHERE sql_profile IS NOT NULL;
```

### 6.3. Ver las indicaciones de un perfil

```sql
SELECT x.hint
FROM   dba_sql_profiles p
JOIN   sys.sqlobj$ so ON so.signature = p.signature AND so.category = p.category AND so.obj_type = 1
JOIN   sys.sqlobj$data sd ON sd.signature = so.signature AND sd.category = so.category
                         AND sd.obj_type = so.obj_type AND sd.plan_id = so.plan_id,
       XMLTABLE('/outline_data/hint' PASSING XMLTYPE(sd.comp_data) COLUMNS hint VARCHAR2(4000) PATH '.') x
WHERE  p.name = 'PRF_3fz8m2kq9wx7b_VENTAS_REGION';
-- Consulta sobre tablas internas del diccionario: solo lectura y con privilegios de SYS
```

### 6.4. Desactivar para comparar y eliminar

```sql
EXEC DBMS_SQLTUNE.ALTER_SQL_PROFILE('PRF_3fz8m2kq9wx7b_VENTAS_REGION', 'STATUS', 'DISABLED');
-- medir sin el perfil
EXEC DBMS_SQLTUNE.DROP_SQL_PROFILE('PRF_3fz8m2kq9wx7b_VENTAS_REGION');
```

### 6.5. Transportar perfiles a otra base

```sql
EXEC DBMS_SQLTUNE.CREATE_STGTAB_SQLPROF(table_name => 'STG_PERFILES', schema_name => 'DBA_ADMIN');
EXEC DBMS_SQLTUNE.PACK_STGTAB_SQLPROF(profile_name => 'PRF_%', staging_table_name => 'STG_PERFILES', staging_schema_owner => 'DBA_ADMIN');
-- Exportar la tabla con Data Pump, importarla en el destino y allí:
EXEC DBMS_SQLTUNE.UNPACK_STGTAB_SQLPROF(replace => TRUE, staging_table_name => 'STG_PERFILES', staging_schema_owner => 'DBA_ADMIN');
```

### 6.6. Perfil manual desde un plan bueno de AWR (Oracle Support)

```text
SQL> @coe_xfr_sql_profile.sql 3fz8m2kq9wx7b 1877564110
-- genera coe_xfr_sql_profile_3fz8m2kq9wx7b_1877564110.sql con el outline del plan y FORCE_MATCH configurable
SQL> @coe_xfr_sql_profile_3fz8m2kq9wx7b_1877564110.sql
-- Revisar el script generado antes de ejecutarlo; requiere Tuning Pack
```

---

## 7. Enfoque profesional DBA

- **Saber qué contiene un perfil**: factores de corrección, estadísticas, parámetros o un *outline* completo.
- **Entender las firmas** y usar `force_match` en aplicaciones con literales.
- **Probar con categorías** antes de activar en `DEFAULT`.
- **Gestionar el ciclo de vida**: nombres, descripciones, revisión, desactivación, transporte.
- **Conocer la interacción** con líneas base y parches y elegir el mecanismo adecuado.
- **Vigilar el envejecimiento** de los perfiles de factores y preferir la corrección de fondo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Perfiles de factores antiguos | Estimaciones distorsionadas | Revisión periódica |
| Perfiles manuales sin documentación | Nadie sabe por qué existe un plan fijo | Inventario con motivo |
| `force_match` en sentencias con literales de selectividad muy distinta | Un plan para todos los valores | Evaluar la distribución |
| Consultas a `SQLOBJ$` en producción | Tablas internas | Solo lectura y diagnóstico |
| Perfiles sin Tuning Pack | Incumplimiento | Líneas base o parches |
| Cambios de índices o esquema | El *outline* deja de reproducirse | Revalidar tras cambios |

---

## 9. Resumen conceptual

- Un **perfil SQL** aporta al optimizador información adicional para una sentencia concreta, sin cambiar el código. El del asesor contiene **`OPT_ESTIMATE`** (factores de cardinalidad), estadísticas y parámetros. Un perfil manual puede contener un ***outline*** completo.
- Se asocia a la **firma exacta** o, con **`force_match`**, a todas las variantes con distintos literales.
- Se guarda en las tablas de objetos SQL del diccionario y se consulta en `DBA_SQL_PROFILES`, `V$SQL.SQL_PROFILE` y la sección `Note` del plan.
- Las **categorías** (`SQLTUNE_CATEGORY`) permiten probarlo en una sesión. Se crea, modifica, desactiva, elimina y **transporta** con `DBMS_SQLTUNE`.
- Con una **línea base**, el perfil guía la generación del plan y la línea base decide si es aceptable. Con un **parche**, ambos aportan indicaciones.
- Los perfiles de factores **envejecen**: se revisan periódicamente y no sustituyen la corrección de fondo. Requieren **Tuning Pack**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Managing SQL Profiles](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-sql-profiles.html)
- [Oracle Database 19c — SQL Tuning Guide: Overview of SQL Plan Management (relación entre perfiles y líneas base)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/overview-of-sql-plan-management.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_SQLTUNE` (`ACCEPT_SQL_PROFILE`, `ALTER_SQL_PROFILE`, `DROP_SQL_PROFILE`, `CREATE_STGTAB_SQLPROF`, `PACK_STGTAB_SQLPROF`, `UNPACK_STGTAB_SQLPROF`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQLTUNE.html)
- [Oracle Database 19c — Reference: `DBA_SQL_PROFILES`, `SQLTUNE_CATEGORY`, `V$SQL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_SQLDIAG` (parches SQL)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQLDIAG.html)
- My Oracle Support: SQLT (SQLTXPLAIN) y `coe_xfr_sql_profile.sql` (requiere cuenta de soporte)
