# El análisis (*parsing*) en Oracle

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la *library cache*, los cursores padre e hijo, el análisis duro y blando, la caché de cursores de sesión, la protección con *mutex* y la inundación por literales se estudiaron en [S31D3](S31D3_SHARED_POOL.md); el procesamiento completo de una sentencia, en [S32D1](S32D1_PROCESAMIENTO_SQL.md); el SQL dinámico y las variables de enlace, en [S12D3](S12D3_SQL_DINAMICO.md). Este documento estudia el **análisis como fuente de coste**: qué ocurre exactamente en cada **paso** (sintáctico, semántico, búsqueda, verificación de autorización y entorno); el **cálculo del `SQL_ID`** y por qué cualquier diferencia de texto crea otra sentencia; la **jerarquía de cachés** que evitan analizar (caché de cursores de sesión, caché de cursores de PL/SQL, caché de sentencias del cliente, cursores mantenidos abiertos) y su relación con `OPEN_CURSORS` y `SESSION_CACHED_CURSORS`; los **análisis fallidos** y su coste oculto; la **medición** (estadísticas, modelo de tiempo, `tkprof`, ratio análisis/ejecución); los **patrones** de aplicación que provocan análisis excesivo; y el **coste del análisis duro** con muchas particiones o sentencias complejas. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En sistemas OLTP con miles de ejecuciones por segundo, el **análisis** puede llegar a consumir más CPU que la propia ejecución de las sentencias. Y no solo CPU: los análisis compiten por los *mutex* y *latches* de la *library cache* y de la *shared pool*, de modo que un exceso de análisis degrada **a todas** las sesiones.

Oracle ofrece varios niveles para evitar trabajo: compartir cursores entre sesiones (análisis blando en lugar de duro), recordar cursores dentro de una sesión (caché de cursores de sesión) y, sobre todo, **no analizar** reutilizando cursores abiertos. La mejor estrategia la determina la **aplicación**: el DBA puede medir, mitigar y explicar, pero la solución de fondo suele estar en el código.

---

## 2. Fundamentos y conceptos

### 2.1. Pasos del análisis

| Paso | Qué hace | Recursos |
| --- | --- | --- |
| **1. Sintáctico** | Comprueba la gramática del texto | CPU |
| **2. Semántico** | Resuelve nombres (objetos, columnas, sinónimos, esquemas), tipos, y verifica **privilegios** | Consultas a la *row cache* (y SQL recursivo si falta algo) |
| **3. Cálculo del *hash*** | Valor *hash* del texto (y `SQL_ID`) | CPU |
| **4. Búsqueda del padre** | En la tabla *hash* de la *library cache* (con *mutex*) | `library cache: mutex X` si hay contención |
| **5. Búsqueda de un hijo compatible** | Mismos objetos (mismo esquema efectivo), mismo entorno del optimizador, enlaces compatibles, mismo idioma... | Cadena de hijos: coste proporcional a su número |
| **6a. Blando** | Se encontró un hijo: reutilizarlo | — |
| **6b. Duro** | Crear el padre o un hijo nuevo: **optimizar** ([S32D3](S32D3_CBO.md)) y generar el plan | CPU, memoria de la *shared pool*, `latch: shared pool`, `cursor: pin S wait on X` para los demás |

El orden real hace la búsqueda en la *library cache* pronto; si el cursor existe, parte de las comprobaciones se reducen a verificar que el hijo es aplicable a la sesión (autorización y entorno).

### 2.2. `SQL_ID` y texto

| Hecho | Consecuencia |
| --- | --- |
| El `SQL_ID` se calcula a partir del **texto exacto** | Mayúsculas, espacios, comentarios, alias distintos o valores literales producen **otro `SQL_ID`** |
| `FORCE_MATCHING_SIGNATURE` | Firma calculada sustituyendo los literales: agrupa sentencias que solo difieren en literales ([S31D3](S31D3_SHARED_POOL.md), ejemplo 6.3) |
| `EXACT_MATCHING_SIGNATURE` | Firma del texto normalizado (espacios y mayúsculas) |
| Generadores de SQL (ORM) | Pueden producir variaciones (listas `IN` de longitud variable, orden de columnas) que multiplican los `SQL_ID` |

### 2.3. Jerarquía de cachés que evitan analizar

| Nivel | Dónde | Qué ahorra | Configuración |
| --- | --- | --- | --- |
| **Cursor mantenido abierto** | Aplicación | **Todo** el análisis: solo *bind* + *execute* | Diseño de la aplicación (sentencias preparadas reutilizadas) |
| **Caché de sentencias del cliente** | Controlador (JDBC *implicit statement cache*, OCI *statement cache*, ODP.NET) | Igual: el controlador mantiene el cursor abierto y lo reutiliza | Parámetros del controlador |
| **Caché de cursores de PL/SQL** | Motor PL/SQL | El SQL estático de PL/SQL se mantiene abierto entre llamadas (hasta `SESSION_CACHED_CURSORS` y `OPEN_CURSORS`) | Automático |
| **Caché de cursores de sesión** | Sesión (UGA) | La búsqueda en la *library cache*: el análisis pasa a ser "más blando" | `SESSION_CACHED_CURSORS` (50 por defecto) |
| **Análisis blando** | *Library cache* | La optimización | Variables de enlace |
| **Análisis duro** | — | Nada | — |

| Parámetro | Detalle |
| --- | --- |
| **`OPEN_CURSORS`** | Máximo de cursores **abiertos** por sesión (incluidos los cacheados por PL/SQL); al superarlo, `ORA-01000: maximum open cursors exceeded` (a menudo por cursores no cerrados en la aplicación) |
| **`SESSION_CACHED_CURSORS`** | Cursores cerrados que la sesión recuerda; un cursor entra en la caché tras analizarse varias veces (3) en la sesión |
| Estadísticas | `session cursor cache hits`, `session cursor cache count`, `opened cursors current` |

### 2.4. Análisis fallidos

| Aspecto | Detalle |
| --- | --- |
| Qué son | Sentencias que **fallan** en el análisis: tabla inexistente, columna inválida, sintaxis, falta de privilegios |
| Coste | Se analizan (incluso con trabajo semántico) pero no se cachean como cursores reutilizables: cada intento repite el coste; además consumen recursos de la *shared pool* |
| Patrón típico | Aplicaciones que comprueban si una tabla existe intentando consultarla; código con errores repetidos en bucle |
| Detección | Estadística `parse count (failures)`; en 19c+, el registro de alertas avisa cuando hay muchos (`WARNING: too many parse errors, count=... SQL hash=...`); el evento 10035 registra los análisis fallidos |

---

## 3. Arquitectura y componentes

### 3.1. Medición del análisis

| Fuente | Información |
| --- | --- |
| `V$SYSSTAT` / `V$SESSTAT` | `parse count (total)`, `parse count (hard)`, `parse count (failures)`, `parse count (describe)`, `parse time cpu`, `parse time elapsed`, `session cursor cache hits` |
| `V$SYS_TIME_MODEL` | `parse time elapsed`, `hard parse elapsed time`, `hard parse (sharing criteria) elapsed time`, `hard parse (bind mismatch) elapsed time`, `failed parse elapsed time` |
| `V$SQLAREA` / `V$SQL` | `PARSE_CALLS` frente a `EXECUTIONS` por sentencia; `LOADS` (cargas: análisis duros), `INVALIDATIONS` |
| `V$SYSMETRIC` | `Hard Parse Count Per Sec`, `Total Parse Count Per Sec`, `Parse Failure Count Per Sec` |
| `tkprof` | Recuentos de *Parse*, *Execute*, *Fetch* y `Misses in library cache during parse` ([S32D1](S32D1_PROCESAMIENTO_SQL.md), sección 4.2) |
| AWR | *Instance Efficiency* (`Soft Parse %`, `Execute to Parse %`), *SQL ordered by Parse Calls* |

| Indicador | Interpretación |
| --- | --- |
| `parse count (hard)` alto | Literales, invalidaciones, incompatibilidades de cursores |
| `PARSE_CALLS ≈ EXECUTIONS` en sentencias frecuentes | La aplicación analiza cada vez (sin reutilizar cursores) |
| `session cursor cache hits` bajo frente a `parse count (total)` | `SESSION_CACHED_CURSORS` insuficiente o sentencias muy variadas |
| `hard parse (sharing criteria)` alto | Hijos nuevos por incompatibilidades ([S32D4](S32D4_CURSOR_SHARING.md)) |
| `failed parse elapsed time` alto | Análisis fallidos repetidos |

### 3.2. Coste del análisis duro

| Factor | Efecto |
| --- | --- |
| Número de tablas en la unión | Las permutaciones de orden de unión crecen muy deprisa (el optimizador las limita) |
| Transformaciones | Cada transformación considerada (desanidamiento, fusión de vistas...) puede requerir costear alternativas ([S32D3](S32D3_CBO.md)) |
| **Particiones** | Estadísticas de muchas particiones, poda en el análisis |
| Estadísticas dinámicas | Consultas de muestreo durante el análisis |
| Histogramas y estadísticas extendidas | Más información que procesar |
| Indicador | `hard parse elapsed time` por análisis duro (dividir por `parse count (hard)`) |

Algunas sentencias generadas (decenas de uniones, miles de valores en `IN`) pueden tardar **segundos** solo en analizarse; mientras, otras sesiones con el mismo texto esperan `cursor: pin S wait on X`.

---

## 4. Funcionamiento interno

### 4.1. Tres versiones de la misma lógica

| Versión | Llamadas por ejecución | Análisis |
| --- | --- | --- |
| Concatenar el valor en el texto | Parse + Execute + Fetch | **Duro** cada vez |
| Variable de enlace, preparar y cerrar en cada ejecución | Parse + Bind + Execute + Fetch + Close | **Blando** (o de la caché de sesión) cada vez |
| Variable de enlace, sentencia preparada reutilizada (o caché de sentencias del controlador) | Bind + Execute + Fetch | **Ninguno** |

### 4.2. `ORA-01000` frente a la caché de cursores

| Síntoma | Causa habitual | Acción |
| --- | --- | --- |
| `ORA-01000` en una aplicación | Cursores (`ResultSet`, `Statement`) no cerrados: fuga en la aplicación | Corregir el cierre; `V$OPEN_CURSOR` por sesión y `SQL_ID` muestra cuáles |
| `ORA-01000` en PL/SQL con muchos cursores cacheados | `OPEN_CURSORS` bajo para el volumen de SQL estático | Aumentar `OPEN_CURSORS` |
| Aumentar `OPEN_CURSORS` sin corregir la fuga | Solo retrasa el error y consume memoria | Corregir la aplicación |

---

## 5. Conceptos técnicos importantes

### 5.1. Patrones de aplicación y su remedio

| Patrón | Efecto | Remedio |
| --- | --- | --- |
| Literales en lugar de variables de enlace | Análisis duros, inundación de la *library cache* | Variables de enlace; `CURSOR_SHARING = FORCE` como paliativo ([S32D4](S32D4_CURSOR_SHARING.md)) |
| Preparar y cerrar en cada ejecución | Análisis blandos continuos | Caché de sentencias del controlador; reutilizar sentencias |
| Listas `IN` de longitud variable | Un `SQL_ID` por longitud | Tablas temporales, colecciones (`TABLE(:coleccion)`), agrupar por tamaños |
| SQL generado con variaciones de formato | `SQL_ID` distintos para lo mismo | Normalizar en la aplicación |
| Comprobar existencia de objetos consultándolos | Análisis fallidos | Consultar el diccionario |
| DDL en tiempo de ejecución (tablas de trabajo) | Invalidaciones y análisis duros | Tablas temporales globales |
| Conexiones de vida corta | Se pierde la caché de cursores de sesión | *Pools* de conexiones |

### 5.2. Análisis en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Reutilización entre sesiones | Sí (*library cache*) | No (cada sesión analiza y planifica) |
| Sentencias preparadas | Cursores compartidos + caché de sesión | Preparadas por sesión; planes genéricos o a medida (`plan_cache_mode`) ([S27D5](S27D5_BACKEND_PROCESSES.md), sección 2.4) |
| Coste de literales | Inundación de memoria compartida, *mutex* | CPU de planificación por ejecución; sin memoria compartida afectada |
| Análisis fallidos | Coste en la *shared pool*, aviso en el registro | Error ordinario |
| Medición | `parse count`, modelo de tiempo | `pg_stat_statements.total_plan_time` (con `track_planning`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Ratio análisis/ejecución por sentencia

```sql
SELECT sql_id, parse_calls, executions,
       ROUND(parse_calls / NULLIF(executions, 0), 2) AS analisis_por_ejec,
       loads, invalidations, SUBSTR(sql_text, 1, 60) AS texto
FROM   v$sqlarea
WHERE  executions > 10000
ORDER  BY parse_calls DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.2. Composición del tiempo de análisis

```sql
SELECT stat_name, ROUND(value / 1e6) AS segundos
FROM   v$sys_time_model
WHERE  stat_name LIKE '%parse%' ORDER BY value DESC;
```

### 6.3. Caché de cursores de sesión

```sql
SELECT n.name, s.value
FROM   v$sesstat s JOIN v$statname n USING (statistic#)
WHERE  s.sid = SYS_CONTEXT('USERENV', 'SID')
AND    n.name IN ('parse count (total)', 'parse count (hard)', 'session cursor cache hits', 'session cursor cache count');

ALTER SYSTEM SET session_cached_cursors = 300 SCOPE = SPFILE;   -- estático: efectivo tras reiniciar
```

### 6.4. Cursores abiertos por sesión (posible fuga)

```sql
SELECT s.sid, s.username, s.module, COUNT(*) AS cursores_abiertos
FROM   v$open_cursor oc JOIN v$session s ON s.sid = oc.sid
GROUP  BY s.sid, s.username, s.module ORDER BY cursores_abiertos DESC FETCH FIRST 10 ROWS ONLY;

SELECT sql_id, COUNT(*) FROM v$open_cursor WHERE sid = 412 GROUP BY sql_id ORDER BY 2 DESC;
```

### 6.5. Análisis fallidos

```sql
SELECT name, value FROM v$sysstat WHERE name IN ('parse count (failures)', 'parse count (total)');
```

```text
2026-12-14T10:22:03.118341+00:00
WARNING: too many parse errors, count=2104 SQL hash=0x8a2f1c04
PARSE ERROR: ospid=48211, error=942 for statement:
SELECT 1 FROM tmp_control_proceso
Additional information: hd=0x... phd=0x... flg=0x28 cisid=112 sid=112 ciuid=112 uid=112
```

(Mensaje ilustrativo del registro de alertas en 19c+: el error 942 indica una tabla inexistente consultada en bucle.)

### 6.6. Caché de sentencias en JDBC (fragmento de configuración)

```java
// Oracle JDBC: caché implícita de sentencias por conexión (fragmento orientativo)
OracleConnection oconn = conn.unwrap(OracleConnection.class);
oconn.setImplicitCachingEnabled(true);
oconn.setStatementCacheSize(100);
// Con UCP o pools de aplicación, la caché suele configurarse en las propiedades del pool
```

---

## 7. Enfoque profesional DBA

- **Conocer los pasos del análisis** y qué recurso consume cada uno.
- **Medir** el análisis con estadísticas, modelo de tiempo y la relación análisis/ejecución por sentencia.
- **Promover la jerarquía de cachés**: variables de enlace, sentencias reutilizadas, caché de sentencias del controlador, `SESSION_CACHED_CURSORS` adecuado.
- **Distinguir `ORA-01000`** por fugas de cursores de una configuración insuficiente.
- **Detectar análisis fallidos** y sentencias con análisis duros muy costosos.
- **Trasladar a los equipos de desarrollo** los patrones correctos con datos concretos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aumentar `OPEN_CURSORS` ante `ORA-01000` sin investigar | Fuga oculta | `V$OPEN_CURSOR` |
| `SESSION_CACHED_CURSORS` muy alto | Memoria por sesión | Valores de cientos, no miles, salvo necesidad |
| Sentencias con miles de valores en `IN` | Análisis lentos y muchos `SQL_ID` | Colecciones o tablas temporales |
| Análisis fallidos en bucle | Coste oculto en la *shared pool* | Corregir la aplicación |
| Conexiones sin *pool* | Pérdida de cachés por sesión | *Pools* |
| DDL frecuente | Invalidaciones y análisis duros | Diseño |

---

## 9. Resumen conceptual

- El análisis incluye comprobación **sintáctica**, **semántica** (nombres, tipos, privilegios), cálculo del ***hash*** y búsqueda del **padre** y de un **hijo** compatible; si no lo hay, **análisis duro** con optimización.
- El **`SQL_ID`** depende del texto exacto; `FORCE_MATCHING_SIGNATURE` agrupa sentencias que solo difieren en literales.
- Una **jerarquía de cachés** evita trabajo: cursores mantenidos abiertos y caché de sentencias del cliente (sin análisis), caché de cursores de PL/SQL, **caché de cursores de sesión** (`SESSION_CACHED_CURSORS`), análisis blando; `OPEN_CURSORS` limita los abiertos (`ORA-01000`).
- Los **análisis fallidos** repiten su coste y se detectan con `parse count (failures)` y avisos en el registro de alertas.
- El análisis se mide con estadísticas, el **modelo de tiempo**, `V$SQLAREA` (`PARSE_CALLS` frente a `EXECUTIONS`, `LOADS`) y `tkprof`; los remedios de fondo están en la **aplicación**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: SQL Processing (SQL Parsing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/sql-processing.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Shared Pool (Session Cursor Cache)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-shared-pool-and-large-pool.html)
- [Oracle Database 19c — Reference: `OPEN_CURSORS`, `SESSION_CACHED_CURSORS`, `V$OPEN_CURSOR`, `V$SQLAREA`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — JDBC Developer's Guide: Statement and Result Set Caching](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/)
