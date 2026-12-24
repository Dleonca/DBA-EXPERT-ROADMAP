# Semana 69 · Día 5 — Arquitectura avanzada y sistemas distribuidos: Datos externos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Acceso a datos que no residen en las tablas de la base de datos: archivos del servidor, almacenamiento de objetos, formatos de lago de datos (CSV, Parquet, Iceberg), tablas externas de Oracle, `file_fdw`, `COPY`, extensiones de integración con almacenamiento de objetos y motores analíticos; patrones de virtualización frente a carga (ETL/ELT) y CDC; seguridad, rendimiento y gobierno
> **Tecnologías:** PostgreSQL 14–18 (`COPY`, `file_fdw`, `pg_read_server_files`, `COPY ... ON_ERROR` desde 17), extensiones de terceros o de proveedores (`aws_s3` en RDS/Aurora, `azure_storage` en Azure, `pg_parquet`, `pg_duckdb`), Oracle Database 19c/23ai (tablas externas `ORACLE_LOADER`, `ORACLE_DATAPUMP`, `ORACLE_HDFS`/`ORACLE_HIVE`, `ORACLE_BIGDATA`, `DBMS_CLOUD`, tablas híbridas particionadas, directorios). Las extensiones de terceros cambian con rapidez: verificar versiones y soporte.

---

## 1. Introducción

### 1.1 Definición

Los **datos externos** son datos que una base de datos **consulta o carga sin que estén almacenados en sus propias tablas**: archivos en el sistema de archivos del servidor, objetos en almacenamiento en la nube (S3, Azure Blob/ADLS, OCI Object Storage), tablas de un lago de datos en formatos abiertos (Parquet, ORC, Avro, Iceberg, Delta), flujos o salidas de programas. El día 4 trató el acceso a **otras bases de datos** mediante FDW; hoy se amplía a **archivos y lagos de datos** y a los patrones de integración.

### 1.2 Propósito

| Uso | Ejemplo |
|---|---|
| **Ingesta** de archivos | Cargar ficheros diarios de un proveedor (CSV) o de otro sistema |
| **Consulta directa** sin cargar | Explorar un archivo o un histórico en el lago sin duplicarlo |
| **Archivado** | Particiones antiguas exportadas a Parquet en almacenamiento barato y aún consultables |
| **Exportación** | Publicar resultados o extractos para analítica, socios o modelos de IA |
| **Arquitecturas lakehouse** | La base de datos operacional alimenta el lago y consulta datos que viven en él |

### 1.3 Importancia y contexto

Las plataformas de datos modernas combinan bases de datos operacionales, almacenamiento de objetos y motores analíticos. El DBA debe decidir **qué datos se cargan, cuáles se consultan en su lugar y cuáles se replican**, y gestionar la seguridad del acceso del servidor de base de datos a archivos y a la nube. Cierra el bloque de capacidades avanzadas de la semana y prepara el día 6 del calendario ("Soluciones avanzadas").

---

## 2. Fundamentos y conceptos

### 2.1 Formas de acceder a datos externos

| Patrón | Descripción | Ejemplo PostgreSQL | Ejemplo Oracle |
|---|---|---|---|
| **Carga masiva** | Copiar el contenido a tablas | `COPY ... FROM` | SQL*Loader, `INSERT ... SELECT` desde tabla externa, `DBMS_CLOUD.COPY_DATA` |
| **Tabla externa / virtualización** | Consultar el archivo como tabla, leído en cada consulta | `file_fdw`, FDW de Parquet | Tablas externas (`ORGANIZATION EXTERNAL`) |
| **Exportación** | Escribir resultados a archivos/objetos | `COPY ... TO`, extensiones de exportación a S3/Parquet | `ORACLE_DATAPUMP` (CTAS a tabla externa), `DBMS_CLOUD.EXPORT_DATA` |
| **Motor embebido** | Ejecutar consultas analíticas sobre archivos con otro motor dentro del servidor | `pg_duckdb` (DuckDB integrado) | — |
| **Tabla híbrida** | Particiones internas + particiones externas en la misma tabla | Particiones con FDW (día 4) | **Hybrid partitioned tables** (19c+) |
| **CDC hacia el lago** | Flujo continuo de cambios a archivos/objetos | Replicación lógica + Debezium/Kafka | GoldenGate, LogMiner |

### 2.2 Formatos de datos

| Formato | Tipo | Características | Uso |
|---|---|---|---|
| **CSV/TSV** | Texto por filas | Universal; sin tipos ni esquema; problemas de delimitadores, codificación y comillas | Intercambio sencillo |
| **JSON / NDJSON** | Texto semiestructurado | Flexible, verboso | APIs, eventos |
| **Avro** | Binario por filas con esquema | Evolución de esquema | Mensajería (Kafka) |
| **Parquet / ORC** | Binario **columnar** comprimido | Lectura selectiva de columnas, estadísticas por grupo de filas (poda), tipos | Analítica, lagos de datos |
| **Iceberg / Delta Lake / Hudi** | **Formatos de tabla** sobre Parquet | Metadatos de tabla: transacciones ACID, instantáneas (*time travel*), evolución de esquema y particiones | Lakehouse |
| Formato de Data Pump (`ORACLE_DATAPUMP`) | Binario propietario | Exportar/importar entre bases de datos Oracle vía tablas externas | Movimiento Oracle–Oracle |

### 2.3 Virtualización frente a carga

| Criterio | Consultar en el lugar (virtualizar) | Cargar en tablas |
|---|---|---|
| Frescura | Siempre la versión actual del archivo | La de la última carga |
| Rendimiento | Se lee/analiza el archivo en cada consulta; sin índices | Índices, estadísticas, caché |
| Almacenamiento | Sin duplicar | Duplicado |
| Consultas frecuentes | Inadecuado | Adecuado |
| Exploración puntual, históricos fríos | Adecuado | Coste innecesario |
| Transacciones/integridad | No | Sí |

---

## 3. Arquitectura

### 3.1 PostgreSQL: mecanismos nativos

| Mecanismo | Descripción | Privilegios |
|---|---|---|
| `COPY tabla FROM 'archivo'` / `TO 'archivo'` | Lee/escribe archivos **en el servidor** | Superusuario o roles `pg_read_server_files` / `pg_write_server_files` |
| `COPY ... FROM PROGRAM 'cmd'` / `TO PROGRAM` | Lee/escribe la salida/entrada de un programa del SO del servidor | Superusuario o `pg_execute_server_program` (equivale a ejecutar comandos como el usuario `postgres`) |
| `\copy` (psql) / `COPY ... FROM STDIN` | El archivo está en el **cliente** y viaja por la conexión | Privilegios normales sobre la tabla |
| `file_fdw` | Tabla externa sobre un archivo del servidor (o la salida de un programa) | Igual que `COPY` desde archivo/programa |
| Opciones de `COPY` | `FORMAT` (csv, text, binary), `HEADER` (`MATCH` en 15+), `DELIMITER`, `NULL`, `ENCODING`, `FORCE_NOT_NULL`, `FREEZE`, `WHERE` (12+), **`ON_ERROR ignore`** y `LOG_VERBOSITY` (17+), `REJECT_LIMIT` (18+) | — |
| `pg_read_file`, `pg_ls_dir` | Funciones de lectura de archivos del servidor | Restringidas (superusuario o concesión explícita) |

### 3.2 PostgreSQL: almacenamiento de objetos y lagos de datos

| Componente | Función | Observación |
|---|---|---|
| `aws_s3` (RDS/Aurora) | `aws_s3.table_import_from_s3`, `aws_s3.query_export_to_s3` | Propia de AWS; autenticación con roles IAM asociados a la instancia |
| `azure_storage` (Azure Flexible Server) | Importar/exportar desde Azure Blob Storage | Propia de Azure |
| `pg_parquet` | `COPY ... TO/FROM` en formato Parquet, local o en almacenamiento de objetos | Tercero (código abierto) |
| `pg_duckdb` | Ejecuta consultas analíticas con DuckDB dentro de PostgreSQL; lectura de Parquet/CSV/Iceberg en almacenamiento de objetos | Tercero; precarga; madurez y soporte por evaluar |
| FDW de archivos (`parquet_fdw`, `parquet_s3_fdw`) | Tablas externas sobre Parquet | Terceros |
| Herramientas externas | Exportar con `COPY` a un proceso que escriba en el lago (Spark, DuckDB, servicios ETL) | Separan el cómputo del servidor de base de datos |

### 3.3 Oracle: tablas externas

```text
 CREATE DIRECTORY → objeto de base de datos que apunta a una ruta del servidor (permisos READ/WRITE por usuario)
 CREATE TABLE ... ORGANIZATION EXTERNAL (TYPE <driver> DEFAULT DIRECTORY ... ACCESS PARAMETERS (...) LOCATION (...))
```

| Driver (*access driver*) | Uso |
|---|---|
| `ORACLE_LOADER` | Archivos de texto con la sintaxis de SQL*Loader (delimitados, de ancho fijo); archivos de rechazos (`BADFILE`), registro (`LOGFILE`), descartes |
| `ORACLE_DATAPUMP` | Escritura (`CREATE TABLE ... AS SELECT`) y lectura de archivos binarios Data Pump: descargar y transportar datos |
| `ORACLE_HDFS`, `ORACLE_HIVE` | Datos en Hadoop (con Big Data SQL/conectores) |
| `ORACLE_BIGDATA` (19c+) | Almacenamiento de objetos (OCI, S3, Azure) en CSV, Parquet, ORC, Avro |
| `PREPROCESSOR` (en `ORACLE_LOADER`) | Programa que transforma el archivo antes de leerlo (por ejemplo, descomprimir) |

| Funcionalidad adicional | Descripción |
|---|---|
| **`DBMS_CLOUD`** (Autonomous; instalable en 19c/21c+ locales) | Credenciales para almacenamiento de objetos, `CREATE_EXTERNAL_TABLE`, `COPY_DATA`, `EXPORT_DATA`, tablas externas particionadas |
| **Tablas externas particionadas** (12.2+) | Cada partición apunta a archivos distintos (poda) |
| **Tablas híbridas particionadas** (19c+) | Particiones internas (datos recientes) y externas (históricos en archivos/objetos) en la misma tabla |
| Tablas externas en línea (*inline external tables*, 18c+) | `SELECT ... FROM EXTERNAL (...)` sin crear objeto permanente |
| Paralelismo | Lectura paralela de varios archivos/grupos |

### 3.4 Patrones de arquitectura

```text
 1. Ingesta por lotes:   proveedor → almacenamiento de objetos (zona de aterrizaje) → validación → COPY/carga a staging → MERGE en tablas finales
 2. Archivado consultable: partición antigua → exportación a Parquet en objeto → DETACH/DROP local → tabla externa/híbrida para consultas ocasionales
 3. Operacional → lago:  CDC (replicación lógica/GoldenGate/Debezium) → Kafka → tablas Iceberg/Delta → motores analíticos
 4. Lago → operacional:  resultados agregados o modelos calculados en el lago → carga periódica en tablas de servicio
 5. Consulta federada:   motor de consultas externo (Trino, Spark, servicios cloud) que lee del lago y de la base de datos (vía JDBC/réplica)
```

---

## 4. Funcionamiento interno

### 4.1 Rendimiento de la carga masiva

| Factor | PostgreSQL | Oracle |
|---|---|---|
| Ruta de carga | `COPY` (mucho más rápido que `INSERT` fila a fila) | Carga directa (`APPEND`/*direct path*) desde tablas externas o SQL*Loader |
| Índices y restricciones | Crear/activar después de cargas iniciales grandes; o cargar en *staging* sin índices | Igual; `NOLOGGING` con cuidado (afecta a la recuperación y a Data Guard) |
| WAL/redo | Tabla `UNLOGGED` para staging (no se replica ni sobrevive a caídas); `COPY ... FREEZE` en tabla creada/truncada en la misma transacción | `NOLOGGING`/direct path |
| Paralelismo | Varias sesiones `COPY` sobre archivos/particiones distintos | `PARALLEL` en la tabla externa y en el `INSERT` |
| Errores | Por defecto, un error aborta toda la carga; `ON_ERROR ignore` (17+) omite filas con errores de conversión | `REJECT LIMIT`, `BADFILE` con las filas rechazadas |
| Validación | Staging con tipos `text` y conversión controlada | Reglas en `ACCESS PARAMETERS` + staging |

### 4.2 Lectura de formatos columnares

- Parquet guarda los datos **por columnas** y en **grupos de filas** con estadísticas (mín/máx): un lector puede leer solo las columnas pedidas y saltar grupos que no cumplen el filtro (**proyección y poda**).
- Leer Parquet o Iceberg desde la base de datos operacional consume CPU y red del servidor: para analítica intensiva, un motor separado (o réplica) es preferible.
- Los formatos de tabla (Iceberg) añaden un **catálogo de metadatos**: el lector debe soportar el formato de tabla, no solo Parquet.

### 4.3 Acceso del servidor a archivos y a la nube

| Aspecto | Consideración |
|---|---|
| Ubicación de los archivos | `COPY FROM 'archivo'` y las tablas externas leen del **servidor de base de datos**, no del cliente: en servicios gestionados no hay acceso al sistema de archivos (se usan extensiones de almacenamiento de objetos o `\copy`) |
| Identidad | Roles IAM/identidades gestionadas asociadas a la instancia mejor que claves estáticas (S62D4) |
| Red | Puntos de conexión privados al almacenamiento de objetos (*VPC endpoints*, *private endpoints*) |
| Alta disponibilidad | Los archivos locales del primario no existen en la réplica: las tablas externas sobre archivos locales fallan tras un failover si no hay almacenamiento compartido |
| Backups | Los datos externos **no** forman parte de los backups de la base de datos: su protección es responsabilidad del almacenamiento (versionado, replicación, retención) |

### 4.4 Consistencia

- Una tabla externa refleja el archivo **en el momento de leerlo**: si el archivo se reemplaza durante una consulta, el resultado es indefinido.
- Patrón seguro: escribir en un nombre temporal y **renombrar** atómicamente; o usar formatos de tabla con instantáneas (Iceberg).
- La carga en staging + `MERGE` en una transacción da atomicidad a la ingestión (S66D3).

---

## 5. Conceptos técnicos importantes

### 5.1 Seguridad

| Riesgo | Medida |
|---|---|
| `COPY ... PROGRAM` / `pg_execute_server_program` | Ejecución de comandos del SO como `postgres`: conceder solo a administradores y auditarlo (pgaudit) |
| `pg_read_server_files` | Lectura de cualquier archivo accesible por `postgres` (incluidos archivos de configuración y claves) |
| Directorios de Oracle con permisos amplios | Conceder `READ`/`WRITE` solo sobre directorios dedicados; no apuntar a rutas del sistema |
| `PREPROCESSOR` de Oracle | Requiere `EXECUTE` sobre el directorio del programa: controlar estrictamente |
| Credenciales de almacenamiento de objetos | Identidades gestionadas, credenciales en `DBMS_CLOUD` con mínimo privilegio, rotación |
| Datos personales en archivos exportados | Cifrado, retención, seudonimización; los archivos escapan a RLS y auditoría de la base de datos |
| Archivos de origen no confiables | Validar antes de cargar (formato, tamaño, contenido) |

### 5.2 Gobierno de datos externos

| Aspecto | Práctica |
|---|---|
| Catálogo | Registrar qué datos externos se usan, origen, formato, esquema, propietario y frescura |
| Contratos de datos | Esquema y semántica acordados con el productor; versionado |
| Evolución de esquema | Detección de columnas nuevas o cambios de tipo antes de la carga |
| Calidad | Recuento de filas, rechazos, duplicados, rangos; alertas |
| Linaje | Del archivo a la tabla final y a los informes |
| Retención | Zona de aterrizaje con caducidad; archivos procesados archivados o eliminados |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Consultar repetidamente una tabla externa grande | Lecturas completas del archivo en cada consulta |
| Cargar directamente en tablas finales sin staging | Datos inválidos en producción; cargas parciales |
| `INSERT` fila a fila desde la aplicación | Cargas lentas (latencia, día 3) |
| Archivos locales del primario como fuente de tablas externas | Fallo tras failover; no replicados |
| Conceder `pg_execute_server_program` o directorios amplios a usuarios de aplicación | Riesgo de ejecución de comandos y fuga de datos |
| Suponer que los backups incluyen los datos externos | Pérdida de datos externos sin copia |
| Ignorar codificación, separadores y formatos de fecha | Rechazos masivos o datos corruptos |
| Usar `NOLOGGING`/`UNLOGGED` para datos que deben sobrevivir y replicarse | Datos ausentes tras recuperación o en la standby |

### 5.4 Datos externos e IA

Los lagos de datos y los archivos son también la fuente de documentos para casos de IA (búsqueda semántica, RAG): se extrae el texto, se generan *embeddings* y se almacenan junto a los datos relacionales (pgvector en PostgreSQL, tipo `VECTOR` y AI Vector Search en Oracle 23ai), conservando referencias al documento original externo.

---

## 6. Ejemplos ilustrativos

### 6.1 Ingesta robusta de un CSV con staging (PostgreSQL 17+)

```sql
CREATE UNLOGGED TABLE staging.tarifas_proveedor (
  codigo text, descripcion text, precio text, vigente_desde text);

TRUNCATE staging.tarifas_proveedor;
COPY staging.tarifas_proveedor
  FROM '/datos/entrada/tarifas_20261215.csv'
  WITH (FORMAT csv, HEADER match, DELIMITER ';', ENCODING 'LATIN1', ON_ERROR ignore, LOG_VERBOSITY verbose);

BEGIN;
MERGE INTO catalogo.tarifas t
USING (
  SELECT codigo, descripcion,
         replace(precio, ',', '.')::numeric(12,2) AS precio,
         to_date(vigente_desde, 'DD/MM/YYYY')       AS vigente_desde
  FROM   staging.tarifas_proveedor
  WHERE  codigo IS NOT NULL AND precio ~ '^[0-9]+(,[0-9]{1,2})?$'
) s ON t.codigo = s.codigo
WHEN MATCHED AND (t.descripcion, t.precio, t.vigente_desde)
                  IS DISTINCT FROM (s.descripcion, s.precio, s.vigente_desde) THEN
  UPDATE SET precio = s.precio, descripcion = s.descripcion, vigente_desde = s.vigente_desde
WHEN NOT MATCHED THEN
  INSERT (codigo, descripcion, precio, vigente_desde) VALUES (s.codigo, s.descripcion, s.precio, s.vigente_desde);
COMMIT;
```

**Qué representa:** la carga en dos fases: el archivo (en el servidor, leído por un rol con `pg_read_server_files`) entra en una tabla de staging sin replicar y con tipos texto (`HEADER match` verifica los nombres de columna; `ON_ERROR ignore` omite y registra las filas con errores de conversión de tipos, lo que aporta más cuando el staging tiene columnas tipadas: con columnas `text` casi no se producen; no cubre otros errores, como un número de columnas incorrecto); después, la validación y la conversión se aplican en un `MERGE` transaccional (PG 15+). Si el archivo está en el cliente, `\copy` con las mismas opciones.

### 6.2 `file_fdw`: consultar el log del servidor como tabla

```sql
CREATE EXTENSION IF NOT EXISTS file_fdw;
CREATE SERVER archivos FOREIGN DATA WRAPPER file_fdw;

CREATE FOREIGN TABLE dba.log_postgres_csv (
  log_time timestamptz(3), user_name text, database_name text, process_id int,
  connection_from text, session_id text, session_line_num bigint, command_tag text,
  session_start_time timestamptz, virtual_transaction_id text, transaction_id bigint,
  error_severity text, sql_state_code text, message text, detail text, hint text,
  internal_query text, internal_query_pos int, context text, query text, query_pos int,
  location text, application_name text, backend_type text, leader_pid int, query_id bigint)
SERVER archivos
OPTIONS (filename '/var/lib/pgsql/18/data/log/postgresql-Mon.csv', format 'csv');

SELECT error_severity, sql_state_code, count(*)
FROM   dba.log_postgres_csv
WHERE  log_time >= now() - interval '1 hour' AND error_severity IN ('ERROR', 'FATAL')
GROUP  BY 1, 2 ORDER BY 3 DESC;
```

**Qué representa:** un archivo del servidor (el log en formato `csvlog`) consultado con SQL sin cargarlo; cada consulta lee el archivo completo. Las columnas deben coincidir con el formato `csvlog` de la versión instalada (la lista varía entre versiones).

### 6.3 Exportar e importar con almacenamiento de objetos (RDS/Aurora PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS aws_s3 CASCADE;

-- Exportar el resultado de una consulta a S3 (CSV)
SELECT * FROM aws_s3.query_export_to_s3(
  'SELECT * FROM ventas WHERE fecha < DATE ''2025-01-01''',
  aws_commons.create_s3_uri('erp-archivo', 'ventas/anteriores_2025.csv', 'eu-west-1'),
  options := 'format csv, header true');

-- Importar un archivo de S3 a una tabla
SELECT aws_s3.table_import_from_s3(
  'staging.tarifas_proveedor', '', '(format csv, header true, delimiter '';'')',
  aws_commons.create_s3_uri('erp-entrada', 'tarifas/tarifas_20261215.csv', 'eu-west-1'));
```

**Qué representa:** en un servicio gestionado no hay acceso al sistema de archivos del servidor: el intercambio con archivos se hace con extensiones del proveedor que acceden al almacenamiento de objetos con el rol IAM asociado a la instancia (sin claves en SQL). Es específico de AWS; Azure ofrece `azure_storage` con funciones equivalentes.

### 6.4 Tabla externa y descarga con Data Pump (Oracle)

```sql
CREATE DIRECTORY dir_entrada AS '/u01/datos/entrada';
CREATE DIRECTORY dir_logs    AS '/u01/datos/logs';
GRANT READ ON DIRECTORY dir_entrada TO etl;
GRANT READ, WRITE ON DIRECTORY dir_logs TO etl;

CREATE TABLE etl.tarifas_ext (
  codigo        VARCHAR2(20),
  descripcion   VARCHAR2(200),
  precio        VARCHAR2(20),               -- texto: llega con coma decimal
  vigente_desde DATE)
ORGANIZATION EXTERNAL (
  TYPE ORACLE_LOADER
  DEFAULT DIRECTORY dir_entrada
  ACCESS PARAMETERS (
    RECORDS DELIMITED BY NEWLINE CHARACTERSET WE8ISO8859P1
    SKIP 1
    BADFILE dir_logs:'tarifas.bad'  LOGFILE dir_logs:'tarifas.log'
    FIELDS TERMINATED BY ';' OPTIONALLY ENCLOSED BY '"'
    MISSING FIELD VALUES ARE NULL
    (codigo, descripcion, precio CHAR(20),
     vigente_desde CHAR DATE_FORMAT DATE MASK "DD/MM/YYYY"))
  LOCATION ('tarifas_20261215.csv'))
REJECT LIMIT 100;

-- Carga directa en la tabla final
INSERT /*+ APPEND */ INTO catalogo.tarifas (codigo, descripcion, precio, vigente_desde)
SELECT codigo, descripcion,
       TO_NUMBER(precio, '99999999D99', 'NLS_NUMERIC_CHARACTERS='',.'''),
       vigente_desde
FROM   etl.tarifas_ext;
COMMIT;

-- Descarga de datos a un archivo Data Pump mediante una tabla externa
CREATE TABLE etl.ventas_2024_dp
ORGANIZATION EXTERNAL (TYPE ORACLE_DATAPUMP DEFAULT DIRECTORY dir_logs LOCATION ('ventas_2024.dmp'))
AS SELECT * FROM ventas WHERE fecha < DATE '2025-01-01';
```

**Qué representa:** el archivo del servidor se consulta como tabla con reglas de formato, conversión y rechazos (hasta 100 filas con error se registran en el *bad file* antes de fallar), y se carga en ruta directa; la segunda tabla externa escribe datos en formato Data Pump que otra base de datos Oracle puede leer con una tabla externa equivalente. El precio se lee como texto y se convierte en el `INSERT`: `ORACLE_LOADER` no admite expresiones SQL en la lista de campos, a diferencia de SQL*Loader. Un precio mal formado no va al *bad file*, sino que hace fallar el `INSERT`.

### 6.5 Tabla híbrida particionada: históricos en almacenamiento de objetos (Oracle 19c+)

```sql
CREATE TABLE ventas_hibrida (
  venta_id NUMBER, fecha DATE, tienda NUMBER, importe NUMBER(12,2))
  EXTERNAL PARTITION ATTRIBUTES (
    TYPE ORACLE_LOADER DEFAULT DIRECTORY dir_archivo
    ACCESS PARAMETERS (FIELDS TERMINATED BY ',' (venta_id, fecha CHAR DATE_FORMAT DATE MASK "YYYY-MM-DD", tienda, importe))
    REJECT LIMIT UNLIMITED)
PARTITION BY RANGE (fecha) (
  PARTITION p2023 VALUES LESS THAN (DATE '2024-01-01') EXTERNAL LOCATION ('ventas_2023.csv'),
  PARTITION p2024 VALUES LESS THAN (DATE '2025-01-01') EXTERNAL LOCATION ('ventas_2024.csv'),
  PARTITION p2025 VALUES LESS THAN (DATE '2026-01-01'),
  PARTITION p2026 VALUES LESS THAN (DATE '2027-01-01'));

SELECT tienda, SUM(importe) FROM ventas_hibrida WHERE fecha >= DATE '2024-06-01' GROUP BY tienda;
```

**Qué representa:** una sola tabla lógica con los años recientes en particiones internas (índices, DML, backups) y los históricos en archivos externos de solo lectura; la poda de particiones evita leer los archivos si la consulta no los necesita. Requiere la opción Partitioning; las particiones externas no admiten DML ni índices.

---

## 7. Datos externos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Carga de archivos | `COPY`, `\copy` | SQL*Loader, tablas externas + `INSERT /*+ APPEND */` |
| Tablas sobre archivos | `file_fdw`, FDW de terceros | Tablas externas (`ORACLE_LOADER`, `ORACLE_DATAPUMP`, `ORACLE_BIGDATA`), en línea (18c+) |
| Almacenamiento de objetos | Extensiones de proveedor (`aws_s3`, `azure_storage`), terceros (`pg_parquet`, `pg_duckdb`) | `DBMS_CLOUD`, `ORACLE_BIGDATA` |
| Parquet/columnar | Extensiones de terceros | `ORACLE_BIGDATA` (Parquet, ORC, Avro) |
| Mezcla interna/externa | Particiones con FDW | **Tablas híbridas particionadas** |
| Gestión de errores | `ON_ERROR ignore` (17+), `REJECT_LIMIT` (18+) | `BADFILE`, `REJECT LIMIT` |
| Control de acceso | Roles `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` | Objetos `DIRECTORY` con privilegios `READ`/`WRITE`/`EXECUTE` |

---

## 8. Enfoque profesional DBA

- **Decidir conscientemente** entre cargar, virtualizar, replicar (CDC) o exportar, según frecuencia de consulta, frescura y volumen.
- **Cargar en dos fases** (staging + validación + `MERGE`) con rutas de carga masiva y gestión de rechazos.
- **Controlar estrictamente** los privilegios de acceso a archivos y programas del servidor y las credenciales de almacenamiento de objetos.
- **Tener en cuenta la alta disponibilidad y los backups**: los archivos externos no se replican ni se respaldan con la base de datos.
- **Separar la analítica pesada** sobre lagos de datos del servidor operacional.
- **Gobernar** los datos externos: catálogo, contratos, calidad, linaje, retención y protección de datos personales.
- **Evaluar con cautela** las extensiones de terceros (madurez, soporte, compatibilidad con servicios gestionados).

---

## 9. Consideraciones técnicas

- **`COPY` con archivo** lee del servidor; `\copy`, del cliente.
- **`pg_execute_server_program`** equivale a ejecutar comandos del SO como `postgres`.
- **Las tablas externas** se leen completas en cada consulta y no tienen índices.
- **Los datos externos** quedan fuera de los backups, la replicación y la seguridad (RLS, auditoría) de la base de datos.
- **Las extensiones de almacenamiento de objetos** dependen del proveedor o son de terceros.
- **Las tablas híbridas** (Oracle 19c+) requieren la opción Partitioning; `DBMS_CLOUD` está integrado en Autonomous y debe instalarse en versiones locales.

---

## 10. Resumen conceptual

- **Datos externos**: archivos, almacenamiento de objetos y lagos de datos accedidos o cargados por la base de datos.
- **Patrones**: carga masiva, tabla externa (virtualización), exportación, motor embebido, tabla híbrida, CDC hacia el lago.
- **Formatos**: CSV, JSON, Avro, **Parquet/ORC** (columnar), formatos de tabla **Iceberg/Delta**.
- **PostgreSQL**: `COPY`/`\copy` (con `ON_ERROR`), `file_fdw`, roles de acceso a archivos, extensiones `aws_s3`/`azure_storage`, `pg_parquet`, `pg_duckdb`.
- **Oracle**: objetos `DIRECTORY`, tablas externas (`ORACLE_LOADER`, `ORACLE_DATAPUMP`, `ORACLE_BIGDATA`), `DBMS_CLOUD`, **tablas híbridas particionadas**.
- **Profesionalmente**: elección cargar/virtualizar, staging y validación, seguridad, HA y backups, separación de la analítica, gobierno de datos.

---

## 11. Referencias y documentación

- [PostgreSQL — COPY](https://www.postgresql.org/docs/current/sql-copy.html)
- [PostgreSQL — file_fdw](https://www.postgresql.org/docs/current/file-fdw.html)
- [PostgreSQL — Predefined Roles (pg_read_server_files, pg_execute_server_program)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [Amazon RDS for PostgreSQL — Importing data from Amazon S3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.S3Import.html)
- [Oracle Database Utilities 19c — External Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Database Administrator's Guide 19c — Managing External Tables / Hybrid Partitioned Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Apache Parquet — documentación](https://parquet.apache.org/docs/)
- [Apache Iceberg — documentación](https://iceberg.apache.org/docs/latest/)
