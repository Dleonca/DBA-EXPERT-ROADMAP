# Semana 73 · Día 3 — DBA Senior: Validación de migraciones

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Validación integral de una migración crítica: niveles (estructura, datos, código, funcional, rendimiento, operación, seguridad), técnicas de comparación de datos (recuentos, sumas de control, hashes por bloques, muestreo, comparación completa), validación continua durante la convivencia, particularidades de las migraciones heterogéneas, pruebas de rendimiento y criterios de aceptación
> **Tecnologías:** PostgreSQL 14–18 (funciones de hash, `pg_stat_statements`, `pg_prewarm`, `amcheck`), Oracle Database 19c/23ai (`ORA_HASH`, `STANDARD_HASH`, `DBMS_COMPARISON`, SQL Performance Analyzer, Database Replay), herramientas de validación (AWS DMS data validation, GoldenGate Veridata, data-diff y similares), pgbench/HammerDB. Complementa S64D1 (validación básica) y S52D2 (pruebas de restauración).

---

## 1. Introducción

### 1.1 Definición

La **validación** de una migración es el conjunto de comprobaciones que demuestran, con evidencias, que el sistema destino es **equivalente o mejor** que el origen en todo lo que importa: que contiene **todos los datos y sin alteraciones**, que la **estructura y el código** son correctos, que las **aplicaciones funcionan**, que el **rendimiento** cumple los objetivos y que la **operación** (backups, alta disponibilidad, monitorización, seguridad) está lista.

### 1.2 Propósito

- **Detectar errores** de la migración (filas perdidas, duplicadas, valores alterados, conversiones incorrectas).
- **Fundamentar la decisión de ir/no ir** (S73D1) con datos objetivos.
- **Evitar regresiones** de rendimiento y funcionales tras el corte.
- **Aportar evidencias** para auditoría y cumplimiento (S72D2): integridad de datos financieros o regulados.
- **Dar confianza** al negocio para aprobar el corte.

### 1.3 Importancia y contexto

Las migraciones fallan de forma silenciosa más a menudo que de forma visible: un recuento de filas idéntico puede ocultar fechas desplazadas por zonas horarias, decimales truncados, caracteres corrompidos por el juego de caracteres, cadenas vacías convertidas en nulos o filas actualizadas que la replicación no aplicó. La validación es la red de seguridad de toda la semana: la estrategia (día 2) y el corte (día 5) dependen de ella, y la vuelta atrás (día 4) se activa cuando falla.

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de validación

| Nivel | Qué se valida | Ejemplos |
|---|---|---|
| **Estructura** | Objetos y definiciones | Tablas, columnas, tipos, restricciones, índices, vistas, secuencias, privilegios |
| **Datos** | Contenido | Recuentos, sumas de control, hashes, comparación fila a fila |
| **Código** | Lógica en la base de datos | Funciones/procedimientos/disparadores convertidos producen los mismos resultados |
| **Funcional** | Aplicaciones y procesos de negocio | Casos de prueba de extremo a extremo, informes, cierres |
| **Rendimiento** | Tiempos y capacidad | Consultas críticas, procesos por lotes, rendimiento bajo carga |
| **Operación** | Capacidad de operar el destino | Backups y restauración, alta disponibilidad, monitorización, alertas, trabajos programados |
| **Seguridad y cumplimiento** | Controles | Usuarios, roles, cifrado, auditoría, enmascaramiento (S72) |
| **Integraciones** | Sistemas conectados | ETL, CDC, APIs, enlaces/FDW, informes externos |

### 2.2 Técnicas de comparación de datos

| Técnica | Detecta | Coste | Limitaciones |
|---|---|---|---|
| **Recuento de filas** | Filas perdidas o sobrantes | Bajo | No detecta valores alterados ni compensaciones (una fila perdida y otra duplicada) |
| **Agregados de control** (sumas, mín/máx, recuentos de nulos, recuentos distintos) | Alteraciones numéricas, nulos, rangos | Bajo–medio | Errores que se compensan; textos |
| **Hash por tabla** | Cualquier diferencia en la tabla | Medio (lectura completa) | No localiza la diferencia |
| **Hash por bloques/rangos de clave** | Diferencias y su localización aproximada | Medio | Requiere clave ordenable y normalización |
| **Comparación fila a fila** | Diferencias exactas | Alto | Volumen; transferencia de datos |
| **Muestreo** | Diferencias probables | Bajo | Puede no detectar errores poco frecuentes |
| **Validación de negocio** | Coherencia semántica (saldos, totales contables) | Variable | Requiere a los usuarios de negocio |

Estrategia habitual: **recuentos y agregados para todas las tablas**, **hashes por bloques para las tablas críticas**, **comparación fila a fila de los bloques con diferencias**, **validación de negocio** de los indicadores clave.

### 2.3 Normalización para comparar

Para comparar hashes entre sistemas distintos (o versiones con comportamientos diferentes), los valores deben **representarse igual** en ambos lados:

| Aspecto | Problema | Normalización |
|---|---|---|
| Números | `1.50` frente a `1.5`; precisión distinta | Formato fijo (`to_char`, escala explícita) |
| Fechas y horas | Zona horaria de la sesión, precisión (segundos frente a microsegundos), `DATE` de Oracle con hora | Convertir a UTC y formato ISO con precisión fija |
| Texto | Juego de caracteres, espacios finales (`CHAR`), normalización Unicode | Codificación UTF-8, recorte coherente, misma forma Unicode |
| Nulos y cadenas vacías | Oracle trata `''` como `NULL`; PostgreSQL no | Representación explícita del nulo (`'<NULL>'`) y regla para `''` |
| Booleanos | `NUMBER(1)`/`CHAR(1)` en Oracle frente a `boolean` | Mapeo explícito |
| Orden | El hash de un conjunto depende del orden | Ordenar por clave o usar agregaciones conmutativas (suma de hashes) |
| Tipos binarios/LOB | Tamaño, codificación | Hash del contenido (`md5`/`sha256` en ambos lados) |

### 2.4 Validación continua frente a validación final

| Momento | Objetivo |
|---|---|
| **Tras la carga inicial** | Confirmar que la copia es completa y correcta antes de la convivencia |
| **Durante la convivencia** (continua) | Detectar divergencias de la replicación (cambios no aplicados, conflictos) con tiempo para corregir |
| **En el corte** (rápida) | Confirmar en segundos que no hay pérdida en los últimos cambios (recuentos de control, último identificador, hash de tablas pequeñas críticas) |
| **Tras el corte** (hipercuidado) | Validación funcional y de negocio en producción; comparación de informes |

Con validación continua, la validación del corte puede ser mínima (S73D2, ensayo de 6.5).

---

## 3. Arquitectura del plan de validación

### 3.1 Contenido del plan

| Sección | Contenido |
|---|---|
| Alcance | Bases de datos, esquemas, tablas, objetos y procesos en alcance |
| Clasificación de tablas | Críticas (financieras, maestros), importantes, auxiliares, históricas |
| Técnicas por clase | Por ejemplo: críticas → hash por bloques + fila a fila de diferencias; auxiliares → recuentos |
| Normalización | Reglas de representación para cada tipo |
| Exclusiones justificadas | Tablas de log, temporales, de sesión; columnas con valores que cambian legítimamente (marcas de tiempo de replicación) |
| Herramientas y automatización | Scripts, herramientas de validación de las plataformas de migración |
| Momentos | Tras la carga, continua, corte, poscorte |
| Criterios de aceptación | Diferencias permitidas (normalmente cero en datos; tolerancias en rendimiento) |
| Gestión de diferencias | Registro, análisis de causa, corrección, revalidación |
| Responsables y aprobaciones | Técnicos y de negocio |
| Evidencias | Informes fechados y archivados (S72D2) |

### 3.2 Validación de la estructura

| Comprobación | PostgreSQL | Oracle |
|---|---|---|
| Objetos por tipo y esquema | `pg_class`, `pg_proc`, `information_schema` | `DBA_OBJECTS` |
| Columnas y tipos | `information_schema.columns` | `DBA_TAB_COLUMNS` |
| Restricciones | `pg_constraint` (incluido estado `convalidated`) | `DBA_CONSTRAINTS` (`STATUS`, `VALIDATED`) |
| Índices válidos | `pg_index.indisvalid` | `DBA_INDEXES.STATUS` |
| Objetos inválidos | — (funciones se validan al ejecutar) | `DBA_OBJECTS WHERE status = 'INVALID'` |
| Secuencias (valor) | `pg_sequences.last_value` | `DBA_SEQUENCES.LAST_NUMBER` |
| Privilegios | `information_schema.role_table_grants`, `pg_roles` | `DBA_TAB_PRIVS`, `DBA_ROLE_PRIVS` |
| Comparación automatizada | Diff de `pg_dump --schema-only` normalizado | `DBMS_METADATA` + diff; herramientas de comparación |

En migraciones heterogéneas, la estructura se compara contra el **mapeo diseñado** (tipo Oracle → tipo PostgreSQL esperado), no contra el origen literal.

### 3.3 Validación del rendimiento

| Técnica | Descripción |
|---|---|
| Línea base del origen | Tiempos de consultas críticas (percentiles), procesos por lotes, rendimiento en picos |
| Reproducción de consultas | Ejecutar las consultas principales (de `pg_stat_statements`/AWR) en el destino y comparar tiempos y planes |
| Captura y reproducción de carga | Oracle **Database Replay** y **SQL Performance Analyzer** (Real Application Testing); en PostgreSQL, herramientas de reproducción de logs (pgreplay) o pruebas de carga de la aplicación |
| Pruebas de carga | pgbench/HammerDB con escenarios representativos, pruebas de la aplicación (k6, JMeter) |
| Procesos críticos | Cierres, facturación, cargas del DW: tiempos de extremo a extremo |
| Condiciones del destino | Estadísticas recogidas, caché caliente, misma configuración que tendrá en producción |

### 3.4 Validación operativa

| Elemento | Prueba |
|---|---|
| Backups | Backup completo correcto y **restauración probada** del destino (S52D2) |
| Alta disponibilidad | Failover/switchover probado en el destino (S52D3) |
| Monitorización y alertas | Métricas y alertas del destino activas y probadas (S60, S70) |
| Trabajos programados | Todos los trabajos migrados, activados en el momento adecuado (no duplicados con el origen) |
| Seguridad | Usuarios, roles, autenticación, TLS, auditoría hacia el SIEM (S72) |
| Documentación | Ficha de servicio, runbooks actualizados (S71D5) |

---

## 4. Funcionamiento interno: técnicas de comparación

### 4.1 Hash por bloques de clave

```text
 1. Dividir la tabla por rangos de clave primaria (por ejemplo, bloques de 100 000 ids)
 2. En cada sistema, calcular por bloque: recuento + hash agregado de las filas normalizadas
 3. Comparar bloque a bloque; los bloques iguales se descartan
 4. Para los bloques distintos, subdividir (o comparar fila a fila) hasta localizar las filas
 5. Registrar las diferencias, analizar la causa, corregir y revalidar
```

Ventajas: se transfieren pocos datos (un hash por bloque), se paraleliza por bloques y se localizan las diferencias. Con replicación activa, las filas que cambian durante la comparación producen **falsos positivos**: se revalidan los bloques con diferencias tras unos minutos o se compara a un punto consistente (instantánea a un LSN/SCN).

### 4.2 Consistencia temporal de la comparación

| Situación | Enfoque |
|---|---|
| Origen sin escrituras (corte, sistemas congelados) | Comparación directa |
| Replicación activa | Revalidar diferencias tras el retraso de replicación; o comparar datos modificados antes de una marca de tiempo |
| Instantánea consistente en ambos | Oracle: consulta `AS OF SCN`; PostgreSQL: réplica pausada en un LSN (`pg_wal_replay_pause()`), instantánea exportada |
| Herramientas de validación integradas | Gestionan la revalidación de filas en vuelo (DMS data validation, GoldenGate Veridata) |

### 4.3 Validación de migraciones heterogéneas

| Área | Comprobaciones específicas |
|---|---|
| Tipos numéricos | Precisión y escala (`NUMBER` sin precisión → `numeric`/`bigint`/`double precision`); redondeos |
| Fechas | `DATE` de Oracle (con hora) → `timestamp(0)`; zonas horarias de `TIMESTAMP WITH TIME ZONE`; fechas fuera de rango |
| Texto | Juego de caracteres de origen, longitud en bytes frente a caracteres, caracteres no válidos en UTF-8 |
| Nulos y vacíos | Cadenas vacías (Oracle) → `NULL` o `''` según decisión, aplicada de forma coherente |
| LOB | Tamaños y hashes de contenido |
| Código convertido | Pruebas unitarias de funciones/procedimientos con los mismos datos de entrada en ambos sistemas |
| Semántica de consultas | Ordenaciones (collation), comparaciones de texto con espacios, división entera, funciones de fecha |
| Secuencias e identidades | Valores siguientes correctos |

### 4.4 Validación funcional y de negocio

- **Casos de prueba** de los procesos críticos (alta de pedido, facturación, cierre contable) ejecutados en el destino con resultados comparados.
- **Informes de control** del negocio (saldos, totales por periodo, número de clientes activos) ejecutados en ambos sistemas y comparados por los usuarios clave.
- **Pruebas en paralelo** (*parallel run*): ejecutar procesos en ambos sistemas con los mismos datos y comparar resultados (especialmente en heterogéneas).
- **Aprobación formal** del negocio como criterio de ir/no ir.

---

## 5. Conceptos técnicos importantes

### 5.1 Gestión de diferencias

| Paso | Descripción |
|---|---|
| Registro | Tabla, clave, columnas, valores en origen y destino, momento |
| Clasificación | Error de migración, diferencia esperada (por decisión de diseño), falso positivo (en vuelo), defecto del origen |
| Causa | Conversión de tipos, collation, replicación (conflicto, fila sin clave), carga incompleta |
| Corrección | Ajustar el proceso (no solo los datos), recargar la tabla o resincronizar |
| Revalidación | Repetir la comparación |
| Cierre y evidencia | Registro de la resolución |

Corregir los **datos** sin corregir el **proceso** reproduce el error en el ensayo siguiente o en el corte.

### 5.2 Criterios de aceptación típicos

| Ámbito | Criterio |
|---|---|
| Datos críticos | Cero diferencias no explicadas en hashes por bloques |
| Resto de datos | Recuentos y agregados iguales; muestreo sin diferencias |
| Estructura | Todos los objetos esperados presentes y válidos; diferencias solo las documentadas |
| Código | 100 % de pruebas unitarias del código convertido superadas |
| Funcional | 100 % de casos críticos superados; aprobación del negocio |
| Rendimiento | Consultas críticas p95 ≤ origen + 10 % (o dentro del SLO); procesos por lotes dentro de su ventana |
| Operación | Backup y restauración probados; failover probado; alertas operativas |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Validar solo recuentos | Valores alterados no detectados |
| Comparar sin normalizar | Diferencias falsas (o hashes que nunca coinciden) que se acaban ignorando |
| Validar solo al final | Problemas descubiertos en el corte, sin tiempo |
| Ignorar diferencias "pequeñas" | Errores sistemáticos de conversión en producción |
| Pruebas de rendimiento con destino frío o sin estadísticas | Conclusiones erróneas |
| No validar la operación (backups, HA) | Destino en producción sin protección |
| Excluir tablas sin justificar | Datos perdidos en tablas olvidadas |
| Validación sin evidencias archivadas | Sin respaldo ante auditorías o disputas |

### 5.4 Rendimiento de la validación

- Las comparaciones completas leen todas las tablas en ambos sistemas: programarlas en horas de baja carga, usar réplicas de lectura o instantáneas, paralelizar por tabla y por bloque.
- Calcular los hashes **en el servidor** (sin transferir filas) y transferir solo resultados por bloque.
- Reutilizar índices de la clave primaria para recorrer por rangos.

---

## 6. Ejemplos ilustrativos

### 6.1 Recuentos y agregados de control (PostgreSQL)

```sql
-- Genera, para cada tabla del esquema, una consulta de control: recuento y, si la clave es numérica, suma de los ids
SELECT format('SELECT %L AS tabla, count(*) AS filas, %s AS suma_id FROM %I.%I;',
              c.relname,
              CASE WHEN a.atttypid IN ('int2'::regtype, 'int4'::regtype, 'int8'::regtype, 'numeric'::regtype)
                   THEN format('sum(%I)::numeric', a.attname)
                   ELSE 'NULL::numeric' END,            -- sin clave primaria, o clave uuid/texto: solo recuento
              n.nspname, c.relname)
FROM   pg_class c
JOIN   pg_namespace n ON n.oid = c.relnamespace
LEFT   JOIN pg_index i ON i.indrelid = c.oid AND i.indisprimary
LEFT   JOIN pg_attribute a ON a.attrelid = c.oid AND a.attnum = i.indkey[0]
WHERE  n.nspname = 'ventas' AND c.relkind IN ('r', 'p')
ORDER  BY c.relname;
-- Ejecutar el resultado en origen y destino (por ejemplo, con \gexec en psql) y comparar las salidas
```

**Qué representa:** el primer nivel de validación, generado automáticamente para todas las tablas: barato y útil para detectar cargas incompletas; insuficiente por sí solo (no detecta valores alterados), por lo que se complementa con hashes en las tablas críticas.

### 6.2 Hash por bloques con normalización (PostgreSQL)

```sql
-- Bloques de 100 000 ids: recuento y hash agregado conmutativo (independiente del orden)
SELECT pedido_id / 100000 AS bloque,
       count(*) AS filas,
       sum(('x' || substr(md5(
             concat_ws('|',
               pedido_id,
               coalesce(cliente_id::text, '<NULL>'),
               coalesce(to_char(fecha AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS'), '<NULL>'),
               coalesce(to_char(total, 'FM999999999990.00'), '<NULL>'),
               coalesce(estado, '<NULL>'))), 1, 15))::bit(60)::bigint) AS hash_bloque
FROM   ventas.pedidos
GROUP  BY 1 ORDER BY 1;
```

**Qué representa:** cada fila se normaliza (UTC con precisión fija, número con dos decimales, nulos explícitos), se calcula su MD5 y se suman los primeros 60 bits como entero; la suma es independiente del orden de lectura. Comparando las salidas de origen y destino por bloque, solo los bloques distintos requieren análisis fila a fila. Todas las columnas que admiten nulos llevan `coalesce`: `concat_ws` omite los nulos, y sin él `(1, NULL, 5)` y `(1, 5, NULL)` darían el mismo texto. `md5` se usa aquí como suma de control, no como protección criptográfica.

### 6.3 Equivalente en Oracle para comparar con PostgreSQL

```sql
SELECT TRUNC(pedido_id / 100000) AS bloque,
       COUNT(*) AS filas,
       SUM(TO_NUMBER(SUBSTR(STANDARD_HASH(
             pedido_id || '|' || NVL(TO_CHAR(cliente_id), '<NULL>') || '|' ||
             NVL(TO_CHAR(SYS_EXTRACT_UTC(CAST(fecha AS TIMESTAMP)), 'YYYY-MM-DD"T"HH24:MI:SS'), '<NULL>') || '|' ||
             NVL(TO_CHAR(total, 'FM999999999990.00'), '<NULL>') || '|' ||
             NVL(estado, '<NULL>'), 'MD5'), 1, 15), 'XXXXXXXXXXXXXXX')) AS hash_bloque
FROM   ventas.pedidos
GROUP  BY TRUNC(pedido_id / 100000) ORDER BY 1;
```

**Qué representa:** la misma normalización y el mismo cálculo en Oracle para que los resultados sean comparables entre motores (migración heterogénea). Detalles como la zona horaria asumida para `DATE` (aquí se trata como hora de la sesión al convertirla), los formatos numéricos y los separadores deben verificarse con filas de prueba antes de confiar en la comparación; `STANDARD_HASH` devuelve `RAW` y su conversión a texto hexadecimal es implícita en `SUBSTR`.

### 6.4 Comparación con `DBMS_COMPARISON` (Oracle → Oracle)

```sql
BEGIN
  DBMS_COMPARISON.CREATE_COMPARISON(
    comparison_name => 'cmp_pedidos',
    schema_name     => 'VENTAS', object_name => 'PEDIDOS',
    dblink_name     => 'DESTINO_LINK');
END;
/
DECLARE
  info DBMS_COMPARISON.COMPARISON_TYPE;
  igual BOOLEAN;
BEGIN
  igual := DBMS_COMPARISON.COMPARE(comparison_name => 'cmp_pedidos', scan_info => info, perform_row_dif => TRUE);
  DBMS_OUTPUT.PUT_LINE('Iguales: ' || CASE WHEN igual THEN 'SÍ' ELSE 'NO (scan_id ' || info.scan_id || ')' END);
END;
/
SELECT local_rowid, remote_rowid, index_value FROM user_comparison_row_dif WHERE comparison_name = 'CMP_PEDIDOS';
```

**Qué representa:** entre bases de datos Oracle (por ejemplo, migración de plataforma o versión), el paquete `DBMS_COMPARISON` compara tablas por rangos mediante hashes a través de un enlace de base de datos y localiza las filas distintas (con opción de convergencia). Para heterogéneas se usan técnicas como 6.2/6.3 o herramientas específicas.

### 6.5 Comparación de rendimiento de consultas críticas

```sql
-- PostgreSQL: top de consultas del origen (exportar texto y estadísticas)
SELECT queryid, calls, round(mean_exec_time::numeric, 2) AS ms_medio,
       round((total_exec_time / sum(total_exec_time) OVER ()) * 100, 1) AS pct_tiempo, query
FROM   pg_stat_statements ORDER BY total_exec_time DESC LIMIT 50;
```

```text
 Informe de validación de rendimiento — ENSAYO 2 (destino PG 17, estadísticas recogidas, caché caliente)
 Consulta (queryid)        Origen ms medio   Destino ms medio   Δ        Plan            Estado
 -7731...  pedidos cliente      4,1               3,6            −12 %    igual           OK
 3389...   informe ventas día   820               1 450          +77 %    hash→nested     REVISAR (estadísticas extendidas)
 9120...   saldo cliente        1,2               1,1             −8 %    igual           OK
 Proceso por lotes "cierre diario": origen 42 min → destino 38 min                         OK
 Acción: CREATE STATISTICS sobre (region, fecha) en ventas.pedidos → repetir: 790 ms (−4 %) → OK
```

**Qué representa:** la validación de rendimiento compara consultas y procesos críticos en condiciones equivalentes, detecta regresiones de plan y documenta su corrección antes del corte; en Oracle, SQL Performance Analyzer automatiza la comparación de planes y tiempos entre versiones (con licencia).

---

## 7. Validación en PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Hash de filas | `md5()`, `sha256()` (11+), `hashtext` (no estable entre versiones) | `STANDARD_HASH`, `ORA_HASH`, `DBMS_CRYPTO.HASH` |
| Comparación entre bases de datos | Scripts por bloques, herramientas externas | **`DBMS_COMPARISON`** (Oracle–Oracle), GoldenGate Veridata |
| Instantánea consistente | Réplica pausada, instantánea exportada | `AS OF SCN` (Flashback Query) |
| Integridad física | `amcheck`, checksums de datos | `DBMS_REPAIR`, `RMAN VALIDATE`, `ANALYZE ... VALIDATE STRUCTURE` |
| Rendimiento | `pg_stat_statements`, `auto_explain`, pgbench | SQL Performance Analyzer, Database Replay (Real Application Testing), AWR |
| Objetos inválidos | — | `DBA_OBJECTS`, `utlrp.sql` |

---

## 8. Enfoque profesional DBA

- **Definir un plan de validación** por niveles, con técnicas proporcionales a la criticidad de cada tabla.
- **Normalizar** las representaciones antes de comparar, especialmente entre motores.
- **Validar de forma continua** durante la convivencia y reducir al mínimo la validación del corte.
- **Gestionar las diferencias** corrigiendo la causa en el proceso.
- **Validar rendimiento y operación** con el destino en condiciones reales.
- **Involucrar al negocio** en la validación funcional y en la aprobación.
- **Archivar evidencias** fechadas de todas las validaciones.

---

## 9. Consideraciones técnicas

- **Los recuentos iguales** no garantizan datos iguales.
- **La replicación activa** produce falsos positivos en comparaciones no consistentes.
- **`hashtext`** de PostgreSQL no es estable entre versiones: usar `md5`/`sha256` para comparar.
- **Las conversiones heterogéneas** (fechas, decimales, nulos, juegos de caracteres) son la principal fuente de diferencias.
- **SQL Performance Analyzer y Database Replay** requieren licencia (Real Application Testing).
- **Las comparaciones completas** consumen recursos en ambos sistemas.

---

## 10. Resumen conceptual

- **Validación**: demostrar con evidencias que el destino es equivalente o mejor en datos, estructura, código, funcionalidad, rendimiento, operación, seguridad e integraciones.
- **Técnicas de datos**: recuentos, agregados, hashes por tabla y por bloques, fila a fila, muestreo, validación de negocio.
- **Normalización** de números, fechas, texto, nulos/vacíos, booleanos, orden y LOB.
- **Momentos**: tras la carga, continua, en el corte (rápida), poscorte.
- **Heterogéneas**: tipos, fechas, juegos de caracteres, nulos, código y semántica.
- **Gestión de diferencias**, **criterios de aceptación** y **evidencias**.

---

## 11. Referencias y documentación

- [PostgreSQL — String Functions (md5, sha256)](https://www.postgresql.org/docs/current/functions-binarystring.html)
- [PostgreSQL — amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [PostgreSQL — pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [Oracle Database PL/SQL Packages and Types Reference 19c — DBMS_COMPARISON](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_COMPARISON.html)
- [Oracle Database SQL Language Reference 19c — STANDARD_HASH](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/STANDARD_HASH.html)
- [Oracle Database Testing Guide 19c (SQL Performance Analyzer, Database Replay)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/)
- [AWS DMS — Data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)
