# Semana 64 · Día 5 — Cloud, migraciones y seguridad empresarial: Data Pump

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Oracle Data Pump: exportación e importación lógica, modos, filtros, transformaciones, rendimiento, consistencia, control de trabajos y uso en migraciones
> **Tecnologías:** Oracle Database 19c y 23ai (Data Pump `expdp`/`impdp`, paquete `DBMS_DATAPUMP`), Data Pump con almacenamiento de objetos (Autonomous Database, `DBMS_CLOUD`), RDS for Oracle. Algunas opciones requieren licencias (Advanced Compression para ciertos modos de compresión, Advanced Security para cifrado de volcados en algunos casos): verificar.

---

## 1. Introducción

### 1.1 Definición

**Oracle Data Pump** es la utilidad de Oracle para **mover datos y metadatos** entre bases de datos de forma lógica. Exporta objetos (tablas, índices, código PL/SQL, usuarios, privilegios...) y sus datos a **archivos de volcado** (*dump files*) en un formato propio, o los transfiere directamente entre bases de datos mediante un **database link**, y permite importarlos aplicando **filtros** y **transformaciones** (cambiar esquema, tablespace, atributos de almacenamiento). Se ejecuta **en el servidor**: los clientes `expdp` e `impdp` (o el paquete PL/SQL `DBMS_DATAPUMP`) solo lanzan y controlan **trabajos** que realizan procesos de la base de datos.

### 1.2 Propósito

- **Migraciones** entre versiones, plataformas (cualquier *endianness*) y destinos (incluidos servicios gestionados y Autonomous Database) (día 4).
- **Copias lógicas** de esquemas o tablas (refrescos de entornos, entregas a otros equipos, archivo).
- **Transporte de metadatos** en Transportable Tablespaces y Full Transportable (día 4).
- **Reorganización** (cambiar tablespaces, compresión, particionamiento en el destino).
- **Extracción de DDL** (`SQLFILE`) para revisar o versionar.

Data Pump **no** sustituye a RMAN como estrategia de backup (S42): no permite recuperación a un instante ni aplicación de redo.

### 1.3 Importancia y contexto

Data Pump es al mundo Oracle lo que `pg_dump`/`pg_restore` a PostgreSQL (S40D1–D2, S64D1), con más capacidades: paralelismo interno, filtros y transformaciones muy ricos, control de trabajos reanudables, importación por red y transporte de metadatos. Es la herramienta lógica fundamental de cualquier DBA de Oracle y la base de muchas migraciones a la nube.

---

## 2. Fundamentos y conceptos

### 2.1 Arquitectura

```text
 Cliente expdp/impdp (o DBMS_DATAPUMP)  ──conexión──►  Base de datos
                                                        ├── Proceso de control (DMnn): coordina el trabajo
                                                        ├── Tabla maestra (master table) del trabajo:
                                                        │     estado, objetos, progreso → permite reanudar
                                                        ├── Procesos de trabajo (DWnn) en paralelo
                                                        └── Archivos de volcado y log en un DIRECTORY object
                                                              (ruta del servidor, o almacenamiento de objetos)
```

| Concepto | Descripción |
|---|---|
| **Objeto DIRECTORY** | Alias de una ruta del **servidor** (`CREATE DIRECTORY dp_dir AS '/u02/dpump'`) con privilegios de lectura/escritura; los archivos se escriben en el servidor, no en el cliente |
| **Trabajo** (*job*) | Ejecución de una exportación/importación con nombre; sobrevive a la desconexión del cliente |
| **Tabla maestra** | Tabla en el esquema del usuario que ejecuta el trabajo; registra el progreso y se incluye en el volcado |
| **Métodos de acceso a datos** | *Direct path* (más rápido) o *external tables* (cuando direct path no es posible: ciertas estructuras, paralelismo intra-tabla, transformaciones); Data Pump elige automáticamente |

### 2.2 Modos de exportación/importación

| Modo | Parámetro | Contenido |
|---|---|---|
| **Completo** | `FULL=Y` | Toda la base de datos (salvo esquemas del sistema que Oracle mantiene) |
| **Esquemas** | `SCHEMAS=fact,comun` | Objetos y datos de esquemas (modo por defecto para el propio usuario) |
| **Tablas** | `TABLES=fact.facturas,fact.lineas` | Tablas (y particiones) concretas con sus objetos dependientes |
| **Tablespaces** | `TABLESPACES=datos_fact` | Tablas contenidas en esos tablespaces |
| **Transportable** | `TRANSPORT_TABLESPACES=...` / `TRANSPORTABLE=ALWAYS` | Solo metadatos; los datos viajan como archivos de datos (día 4) |

### 2.3 Parámetros principales

| Parámetro | Función |
|---|---|
| `DIRECTORY`, `DUMPFILE`, `LOGFILE` | Ubicación y nombres (`%U` genera varios archivos para el paralelismo) |
| `FILESIZE` | Tamaño máximo de cada archivo de volcado |
| `PARALLEL` | Número de procesos de trabajo |
| `CONTENT` | `ALL`, `DATA_ONLY`, `METADATA_ONLY` |
| `INCLUDE` / `EXCLUDE` | Filtrado de tipos de objeto (`EXCLUDE=STATISTICS`, `INCLUDE=TABLE:"IN ('FACTURAS')"`) |
| `QUERY` | Filtro de filas (`QUERY=fact.facturas:"WHERE fecha >= DATE '2026-01-01'"`) |
| `FLASHBACK_TIME` / `FLASHBACK_SCN` | **Consistencia** de toda la exportación a un instante |
| `COMPRESSION`, `COMPRESSION_ALGORITHM` | Compresión de metadatos (sin licencia adicional) o de datos (licencia Advanced Compression) |
| `ENCRYPTION`, `ENCRYPTION_PASSWORD`/`ENCRYPTION_PWD_PROMPT` | Cifrado del volcado (licencia según modalidad) |
| `REMAP_SCHEMA`, `REMAP_TABLESPACE`, `REMAP_TABLE`, `REMAP_DATA` | Cambiar esquema, tablespace, nombre de tabla, transformar valores (enmascaramiento) |
| `TRANSFORM` | `SEGMENT_ATTRIBUTES:N`, `STORAGE:N`, `DISABLE_ARCHIVE_LOGGING:Y`, `TABLE_COMPRESSION_CLAUSE`, `LOB_STORAGE:SECUREFILE`... |
| `TABLE_EXISTS_ACTION` | Comportamiento si la tabla existe: `SKIP`, `APPEND`, `TRUNCATE`, `REPLACE` |
| `NETWORK_LINK` | Exportar/importar a través de un database link, **sin archivos de volcado** |
| `VERSION` | Generar un volcado compatible con una versión anterior |
| `SQLFILE` | En importación: escribir el DDL en un archivo en lugar de ejecutarlo |
| `ESTIMATE_ONLY`, `ESTIMATE` | Estimar el tamaño sin exportar |
| `METRICS=Y`, `LOGTIME=ALL` | Tiempos y estadísticas detalladas en el log |
| `PARFILE` | Archivo de parámetros (evita problemas de comillas en el shell) |

---

## 3. Arquitectura: uso en migraciones

### 3.1 Patrones

| Patrón | Descripción |
|---|---|
| **Volcado + transferencia + importación** | `expdp` en el origen → copia de archivos (scp, almacenamiento de objetos, `DBMS_FILE_TRANSFER`) → `impdp` en el destino |
| **Importación por red** (`NETWORK_LINK`) | `impdp` en el destino lee directamente del origen por database link: sin archivos intermedios ni espacio de staging; sin paralelismo intra-tabla en algunas versiones; dependiente de la red |
| **Desde almacenamiento de objetos** | Autonomous Database (y otras) importan volcados directamente desde Object Storage/S3/Blob con una credencial (`DBMS_CLOUD`) |
| **Metadatos para transportable** | `TRANSPORTABLE=ALWAYS` + `FULL=Y` (FTEX) o `TRANSPORT_TABLESPACES` (día 4) |
| **Combinado con GoldenGate** | Exportación consistente a un SCN (`FLASHBACK_SCN`) e inicio de la replicación de GoldenGate desde ese SCN → migración con parada casi nula |

### 3.2 Consistencia

- **Por defecto**, cada tabla se exporta de forma consistente consigo misma, pero **no** con las demás (cada una en un instante distinto).
- Con **`FLASHBACK_TIME=SYSTIMESTAMP`** o **`FLASHBACK_SCN=<scn>`**, toda la exportación es consistente a un mismo instante (usa *undo*: se necesita `UNDO_RETENTION` y espacio de undo suficientes para la duración de la exportación; si no, `ORA-01555`).
- Para migraciones con aplicaciones detenidas, la consistencia viene dada por la ausencia de cambios; para exportaciones "en caliente", usar siempre `FLASHBACK_*`.

### 3.3 Privilegios

| Rol | Permite |
|---|---|
| `DATAPUMP_EXP_FULL_DATABASE` | Exportaciones completas y de otros esquemas |
| `DATAPUMP_IMP_FULL_DATABASE` | Importaciones completas y en otros esquemas, `REMAP_SCHEMA` |
| Privilegios `READ`/`WRITE` sobre el `DIRECTORY` | Acceso a la ruta |
| Sin roles especiales | Exportar/importar el propio esquema |

En servicios gestionados: RDS for Oracle (usuario maestro, directorio `DATA_PUMP_DIR`), Autonomous Database (usuario `ADMIN`, directorio `DATA_PUMP_DIR`, credenciales de `DBMS_CLOUD`).

---

## 4. Funcionamiento interno

### 4.1 Paralelismo

- `PARALLEL=N` permite hasta N procesos de trabajo: en exportación, varias tablas a la vez y, para tablas grandes, varios procesos por tabla (particiones o *granules*); en importación, carga de datos en paralelo y, en versiones recientes, también metadatos (índices, restricciones, paquetes) en paralelo.
- Se necesitan al menos **tantos archivos de volcado como procesos** (`DUMPFILE=fact_%U.dmp`) para no serializar la escritura.
- Las tablas pequeñas no se benefician; las grandes, particionadas, sí.
- Ajustar al número de CPU y a la capacidad de E/S; en importación, la creación de índices suele ser la fase más larga.

### 4.2 Fases de una importación y aceleración

| Fase | Aceleración |
|---|---|
| Creación de objetos (usuarios, tablas) | — |
| Carga de datos | `PARALLEL`, direct path, `TRANSFORM=DISABLE_ARCHIVE_LOGGING:Y` (reduce el redo de tablas e índices; no aplicable si la base de datos tiene `FORCE LOGGING`, como en Data Guard) |
| Índices | Paralelismo; tamaño de `PGA`/`SORT` adecuado |
| Restricciones (validación) | Paralelismo; validar después (`ENABLE NOVALIDATE`) solo si se acepta el riesgo |
| Estadísticas | `EXCLUDE=STATISTICS` y recopilarlas después (a menudo más rápido y fiable) |
| Código PL/SQL, recompilación | `utlrp.sql` tras la importación |

### 4.3 Control de trabajos

Un trabajo se puede **supervisar, detener y reanudar**:

| Acción | Cómo |
|---|---|
| Ver trabajos | `DBA_DATAPUMP_JOBS`, `DBA_DATAPUMP_SESSIONS`, `V$SESSION_LONGOPS` |
| Adjuntarse a un trabajo | `expdp system ATTACH=SYS_EXPORT_SCHEMA_01` (o `impdp ... ATTACH=...`) |
| Modo interactivo (Ctrl-C o tras `ATTACH`) | `STATUS`, `PARALLEL=n` (cambiar en caliente), `STOP_JOB` (detener reanudable), `START_JOB` (reanudar), `KILL_JOB` (cancelar y eliminar la tabla maestra), `ADD_FILE` |
| Trabajos huérfanos | Tablas maestras de trabajos fallidos (`NOT RUNNING`): eliminarlas si no se van a reanudar |

### 4.4 Compatibilidad entre versiones

- Un volcado se puede importar en la **misma versión o en una superior**.
- Para importar en una versión **inferior**, exportar con `VERSION=<versión destino>` (los objetos con funciones no soportadas en esa versión se omiten o producen errores).
- La versión de **zona horaria** del destino debe ser igual o superior a la del origen para datos `TIMESTAMP WITH TIME ZONE`.
- El **juego de caracteres** se convierte en la importación si difiere; en conversiones a AL32UTF8, las columnas pueden necesitar más bytes (S64D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Data Pump frente a otras opciones

| Necesidad | Herramienta |
|---|---|
| Backup con PITR | **RMAN** (S42), no Data Pump |
| Migración entre plataformas pequeña/mediana, reorganización, destino gestionado | **Data Pump** |
| Migración de bases de datos muy grandes entre plataformas | **XTTS/FTEX** (Data Pump solo para metadatos) |
| Parada casi nula | Data Pump (carga inicial a un SCN) + **GoldenGate** |
| Copia de un esquema para pruebas | Data Pump (con `REMAP_SCHEMA`, `REMAP_DATA` para enmascarar) o clon de PDB |
| Extraer DDL | `impdp ... SQLFILE=` o `DBMS_METADATA.GET_DDL` |

### 5.2 Rendimiento: buenas prácticas

| Práctica | Motivo |
|---|---|
| `PARALLEL` acorde a CPU y E/S + `%U` en `DUMPFILE` | Aprovechar los recursos |
| `EXCLUDE=STATISTICS` y recopilar después | Evitar tiempo de importación de estadísticas y obtener estadísticas frescas |
| `METRICS=Y`, `LOGTIME=ALL` | Identificar qué fase/objeto consume el tiempo |
| `TRANSFORM=DISABLE_ARCHIVE_LOGGING:Y` (si no hay `FORCE LOGGING`) | Menos redo durante la carga |
| Tamaño adecuado de `STREAMS_POOL_SIZE` (Data Pump usa el *streams pool*) | Evitar esperas en la cola de mensajes |
| Estadísticas del diccionario actualizadas | Data Pump hace muchas consultas al diccionario |
| Evitar `NETWORK_LINK` para volúmenes muy grandes sin red rápida | La red se convierte en el cuello de botella |
| Comprimir el volcado (con licencia) o transferir comprimido | Menos tiempo de transferencia |

### 5.3 Seguridad

- Los archivos de volcado contienen **todos los datos** de lo exportado: cifrarlos (`ENCRYPTION`), restringir permisos en el directorio del servidor y en el almacenamiento de objetos, y eliminarlos tras su uso.
- `REMAP_DATA` con una función PL/SQL permite **enmascarar** datos personales al copiar a entornos no productivos (alternativa: Data Masking de Oracle/Data Safe, S62D2).
- Las contraseñas no deben ir en la línea de comandos (visibles en `ps`): usar `PARFILE` con permisos restrictivos, el prompt interactivo o credenciales de wallet; `ENCRYPTION_PWD_PROMPT=YES` para la contraseña de cifrado.

### 5.4 Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `ORA-39002`/`ORA-39070`/`ORA-29283` | Directorio inexistente o sin permisos en el servidor | Comprobar el `DIRECTORY` y la ruta del sistema operativo |
| `ORA-01555` durante la exportación | `FLASHBACK_*` con undo insuficiente | Aumentar `UNDO_RETENTION`/tablespace de undo; exportar en periodos de menos carga |
| `ORA-39083` (objeto no creado) | Dependencias, usuarios/roles ausentes, privilegios | Revisar el log; crear previamente usuarios/roles; reimportar el objeto |
| `ORA-01031` | Privilegios insuficientes | Roles `DATAPUMP_*` |
| `ORA-31634`/trabajo ya existe | Nombre de trabajo en uso (tabla maestra huérfana) | `JOB_NAME` distinto o eliminar la tabla maestra |
| `ORA-12899` (valor demasiado largo) | Expansión al convertir el juego de caracteres | Ajustar columnas (`CHAR` semantics) antes de importar |
| Importación muy lenta en índices | Paralelismo/PGA insuficientes | `PARALLEL`, memoria, crear índices después |

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación: directorio y privilegios

```sql
-- Como DBA en el origen y en el destino
CREATE OR REPLACE DIRECTORY dp_migra AS '/u02/dpump/migra';
GRANT READ, WRITE ON DIRECTORY dp_migra TO migra_dp;
GRANT DATAPUMP_EXP_FULL_DATABASE, DATAPUMP_IMP_FULL_DATABASE TO migra_dp;

-- Estimación del tamaño antes de exportar
-- expdp migra_dp SCHEMAS=FACT ESTIMATE_ONLY=YES ESTIMATE=STATISTICS
```

**Qué representa:** un usuario dedicado a la migración con los roles de Data Pump y acceso a un directorio del servidor (la ruta debe existir con permisos para el usuario del sistema operativo `oracle`); la estimación previa ayuda a dimensionar el espacio y el tiempo.

### 6.2 Exportación consistente y paralela de esquemas (archivo de parámetros)

```text
# exp_fact.par  (permisos 0600; la contraseña se pide de forma interactiva)
SCHEMAS=FACT,COMUN
DIRECTORY=dp_migra
DUMPFILE=fact_%U.dmp
FILESIZE=10G
LOGFILE=exp_fact.log
PARALLEL=8
FLASHBACK_TIME=SYSTIMESTAMP
EXCLUDE=STATISTICS
METRICS=Y
LOGTIME=ALL
JOB_NAME=EXP_FACT_MIGRA
ENCRYPTION=ALL
ENCRYPTION_PWD_PROMPT=YES
```

```bash
expdp migra_dp PARFILE=exp_fact.par
```

**Qué representa:** exportación de dos esquemas consistente a un mismo instante, en 8 procesos con varios archivos de 10 GB, sin estadísticas (se recalcularán en el destino), con métricas detalladas y volcado cifrado (la contraseña de cifrado se introduce de forma interactiva). El cifrado de volcados puede requerir la opción Advanced Security según la modalidad.

### 6.3 Importación con transformaciones

```text
# imp_fact.par
DIRECTORY=dp_migra
DUMPFILE=fact_%U.dmp
LOGFILE=imp_fact.log
PARALLEL=8
REMAP_SCHEMA=FACT:FACT_PRE
REMAP_TABLESPACE=DATOS_FACT:USERS,INDICES_FACT:USERS
TRANSFORM=DISABLE_ARCHIVE_LOGGING:Y
TRANSFORM=LOB_STORAGE:SECUREFILE
TABLE_EXISTS_ACTION=SKIP
METRICS=Y
LOGTIME=ALL
ENCRYPTION_PWD_PROMPT=YES
```

```bash
impdp migra_dp PARFILE=imp_fact.par
```

```sql
-- Después de importar
EXEC DBMS_STATS.GATHER_SCHEMA_STATS('FACT_PRE', degree => 8);
@?/rdbms/admin/utlrp.sql
SELECT owner, object_type, count(*) FROM dba_objects WHERE status = 'INVALID' AND owner = 'FACT_PRE' GROUP BY owner, object_type;
```

**Qué representa:** importación en otro esquema y tablespace (por ejemplo, para refrescar preproducción), con menos redo durante la carga y LOB convertidos a SecureFiles; después se recopilan estadísticas, se recompilan objetos y se comprueba que no queden inválidos.

### 6.4 Importación por red sin archivos de volcado

```sql
-- En el destino: database link hacia el origen
CREATE DATABASE LINK origen_fact CONNECT TO migra_dp IDENTIFIED BY "..." USING 'origen:1521/fact_svc';
```

```bash
impdp migra_dp NETWORK_LINK=origen_fact SCHEMAS=FACT DIRECTORY=dp_migra LOGFILE=imp_red_fact.log \
      PARALLEL=4 FLASHBACK_SCN=81234567890 EXCLUDE=STATISTICS
# SCN obtenido previamente en el origen: SELECT current_scn FROM v$database;
```

**Qué representa:** la importación lee directamente del origen a través del database link, sin espacio intermedio ni transferencia de archivos; útil para esquemas pequeños o medianos y redes rápidas. `FLASHBACK_SCN` (obtenido del origen) da consistencia. La contraseña del database link queda en el diccionario del destino: eliminar el enlace al terminar.

### 6.5 Supervisión y control de un trabajo en curso

```sql
SELECT owner_name, job_name, operation, job_mode, state, degree, attached_sessions
FROM   dba_datapump_jobs;

SELECT sid, serial#, opname, sofar, totalwork, ROUND(sofar / NULLIF(totalwork, 0) * 100, 1) AS pct
FROM   v$session_longops
WHERE  opname LIKE 'EXP_FACT_MIGRA%' AND sofar <> totalwork;
```

```text
$ expdp migra_dp ATTACH=EXP_FACT_MIGRA
Export> STATUS
Export> PARALLEL=12          -- aumentar el paralelismo en caliente
Export> STOP_JOB=IMMEDIATE   -- detener (reanudable)
$ expdp migra_dp ATTACH=EXP_FACT_MIGRA
Export> START_JOB            -- reanudar desde donde quedó
Export> CONTINUE_CLIENT      -- volver a ver el progreso
```

**Qué representa:** los trabajos de Data Pump son independientes de la sesión del cliente: se pueden supervisar desde el diccionario, ajustar en caliente, detener por una ventana de mantenimiento y reanudar después gracias a la tabla maestra.

### 6.6 Extraer el DDL sin importar

```bash
impdp migra_dp DIRECTORY=dp_migra DUMPFILE=fact_%U.dmp SQLFILE=ddl_fact.sql INCLUDE=TABLE,INDEX,CONSTRAINT,PACKAGE
```

**Qué representa:** el DDL de los objetos del volcado se escribe en un archivo para revisarlo (por ejemplo, antes de una migración entre motores, o para versionarlo, S55D4) sin crear nada en la base de datos.

---

## 7. Data Pump y las herramientas de PostgreSQL

| Aspecto | Oracle Data Pump | PostgreSQL `pg_dump`/`pg_restore` |
|---|---|---|
| Ejecución | En el **servidor** (trabajos, DIRECTORY) | En el **cliente** (conexión normal) |
| Paralelismo | `PARALLEL` en exportación e importación | `-j` con formato directorio |
| Consistencia | Por tabla por defecto; `FLASHBACK_TIME/SCN` para todo | Instantánea consistente de toda la base de datos por defecto |
| Filtros | `INCLUDE`/`EXCLUDE`/`QUERY` muy ricos | `-n`/`-t`/`-T`/`--exclude-*`, `-L` en `pg_restore` |
| Transformaciones | `REMAP_*`, `TRANSFORM` | `--no-owner`, `--no-privileges`, edición de la lista |
| Por red sin archivos | `NETWORK_LINK` | Tubería `pg_dump | psql`/`pg_restore` |
| Reanudable | Sí (tabla maestra) | No |
| Extraer DDL | `SQLFILE` | `--schema-only` |
| Volcado para versión anterior | `VERSION=` | No (se restaura en igual o superior) |

---

## 8. Enfoque profesional DBA

- **Usar Data Pump** para migraciones lógicas, refrescos, transporte de metadatos y extracción de DDL; **RMAN** para los backups.
- **Garantizar la consistencia** con `FLASHBACK_TIME/SCN` en exportaciones en caliente (con undo suficiente).
- **Paralelizar** con varios archivos (`%U`), medir con `METRICS`/`LOGTIME`, excluir estadísticas y recopilarlas después.
- **Transformar** en la importación (esquemas, tablespaces, atributos de almacenamiento, enmascaramiento).
- **Proteger los volcados** (cifrado, permisos, eliminación) y no exponer contraseñas.
- **Controlar los trabajos** (supervisión, detener/reanudar) y limpiar tablas maestras huérfanas.
- **Comprobar después** objetos inválidos, estadísticas, recuentos y privilegios.

---

## 9. Consideraciones técnicas

- **Los archivos se escriben en el servidor** (objeto DIRECTORY), no en el cliente.
- **Sin `FLASHBACK_*`**, la exportación no es consistente entre tablas.
- **`DISABLE_ARCHIVE_LOGGING`** no tiene efecto con `FORCE LOGGING` (Data Guard).
- **La compresión de datos y algunos modos de cifrado** requieren licencias adicionales.
- **Los volcados** solo se importan en versiones iguales o superiores salvo con `VERSION`.
- **La zona horaria y el juego de caracteres** del destino deben ser compatibles.
- **`NETWORK_LINK`** depende de la red y tiene limitaciones (por ejemplo, con algunos tipos de datos como LONG).
- **Data Pump no es un backup** con recuperación a un instante.

---

## 10. Resumen conceptual

- **Data Pump** (`expdp`/`impdp`, `DBMS_DATAPUMP`) mueve datos y metadatos de forma lógica mediante **trabajos en el servidor**, con **tabla maestra** (reanudables), **procesos paralelos** y **objetos DIRECTORY**.
- **Modos**: completo, esquemas, tablas, tablespaces, **transportable**.
- **Parámetros clave**: `PARALLEL` + `%U`, `FLASHBACK_TIME/SCN` (consistencia), `INCLUDE`/`EXCLUDE`/`QUERY`, `REMAP_*`, `TRANSFORM`, `NETWORK_LINK`, `VERSION`, `SQLFILE`, `METRICS`/`LOGTIME`, `ENCRYPTION`.
- **Usos**: migraciones (incluidas Autonomous/RDS desde almacenamiento de objetos), refrescos con enmascaramiento, metadatos de TTS/FTEX, carga inicial para GoldenGate, extracción de DDL.
- **Buenas prácticas**: consistencia, paralelismo, estadísticas después, menos redo en la carga, seguridad de los volcados, control de trabajos y validación posterior.

---

## 11. Referencias y documentación

- [Oracle Database Utilities 19c (Part I: Oracle Data Pump — Export, Import, parámetros, modo interactivo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Database PL/SQL Packages and Types Reference — DBMS_DATAPUMP](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_DATAPUMP.html)
- [Oracle Database 23ai — Utilities](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/)
- [Autonomous Database — Import Data Using Oracle Data Pump](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/load-data-data-pump.html)
- [Amazon RDS for Oracle — Importing using Oracle Data Pump](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Oracle.Procedural.Importing.DataPump.html)
- [Oracle Database Licensing Information User Manual (Advanced Compression, Advanced Security)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
