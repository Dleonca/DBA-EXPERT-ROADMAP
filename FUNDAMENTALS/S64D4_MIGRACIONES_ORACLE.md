# Semana 64 · Día 4 — Cloud, migraciones y seguridad empresarial: Migraciones Oracle

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Migraciones y actualizaciones de Oracle Database: AutoUpgrade, conversión a multitenant, migraciones de plataforma (RMAN, Data Guard, transportable tablespaces, Data Pump, GoldenGate) y migraciones a la nube
> **Tecnologías:** Oracle Database 11.2.0.4–19c (origen) hacia 19c y 23ai (destino); AutoUpgrade, RMAN, Data Guard, Transportable Tablespaces (TTS/XTTS), Full Transportable Export/Import, Data Pump, GoldenGate, Zero Downtime Migration (ZDM), OCI Database Migration, Cloud Premigration Advisor Tool (CPAT), Database Migration Assistant for Unicode (DMU). Las rutas de actualización soportadas y las herramientas evolucionan: verificar en My Oracle Support y en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

Una **migración de Oracle Database** traslada una base de datos a una **versión** nueva (actualización), a una **arquitectura** distinta (de *non-CDB* a CDB/PDB), a otra **plataforma** (otro servidor, sistema operativo, *endianness*, Exadata, nube) o a otro **juego de caracteres**, o una combinación de ellas. Oracle ofrece métodos **físicos** (que trasladan archivos de datos o usan backups/redo) y **lógicos** (que exportan e importan objetos y datos), con distintos tiempos de parada y requisitos.

### 1.2 Propósito

- Mantener las bases de datos en **versiones con soporte** (19c como versión de soporte prolongado; 23ai como la siguiente versión de soporte prolongado).
- Adoptar la **arquitectura multitenant**, obligatoria en las versiones actuales.
- **Trasladar** bases de datos a hardware nuevo, Exadata o la nube (OCI, Oracle Database@Azure/AWS/Google, RDS).
- **Normalizar** el juego de caracteres (AL32UTF8).

### 1.3 Importancia y contexto

Las migraciones de Oracle combinan las técnicas estudiadas en S42–S48 (RMAN, Data Guard) con herramientas específicas de actualización y traslado. Su planificación es tan importante como en PostgreSQL (S64D1): evaluación, ensayos, corte, validación y vuelta atrás. El día 5 detalla **Data Pump**, la herramienta lógica más usada; el día 6 del calendario trata la **migración entre motores** (por ejemplo, Oracle → PostgreSQL).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de cambio

| Cambio | Ejemplo | Consideraciones |
|---|---|---|
| **Versión** | 12.2 → 19c, 19c → 23ai | Rutas de actualización directa soportadas; `COMPATIBLE`; componentes; zona horaria |
| **Arquitectura** | non-CDB → PDB | La arquitectura non-CDB está **retirada** desde 21c: actualizar a 21c/23ai implica convertir a PDB |
| **Plataforma, misma *endianness*** | Linux x86-64 → Linux x86-64 (otro servidor, Exadata, nube) | Métodos físicos directos (RMAN, Data Guard) |
| **Plataforma, distinta *endianness*** | AIX/Solaris SPARC (big endian) → Linux x86-64 (little endian) | Conversión de archivos de datos (RMAN `CONVERT`, XTTS) o métodos lógicos |
| **Juego de caracteres** | WE8ISO8859P1 → AL32UTF8 | DMU (conversión in situ) o migración lógica con análisis previo de datos |
| **Edición / licencia** | EE → SE2 (o al revés) | Funciones disponibles, opciones usadas |
| **Destino gestionado** | RDS for Oracle, Autonomous Database | Restricciones del servicio (sin SYSDBA, funciones no disponibles): métodos lógicos y evaluación con CPAT |

### 2.2 Métodos de migración

| Método | Tipo | Parada | Cambia versión | Cambia plataforma (*endian*) | Comentario |
|---|---|---|---|---|---|
| **AutoUpgrade** (actualización in situ) | Físico | Media (actualización del diccionario) | Sí | No | Método recomendado de actualización; incluye conversión a PDB |
| **RMAN** (backup/restore/duplicate) | Físico | Según tamaño (incremental para reducirla) | No (salvo restaurar y actualizar) | Misma *endianness* (o `CONVERT`) | Traslados de servidor |
| **Data Guard** (standby + switchover) | Físico | **Minutos** | No (salvo *rolling upgrade* con standby lógica transitoria) | Misma plataforma (con combinaciones heterogéneas limitadas) | Traslado a hardware/nube con parada mínima |
| **Transportable Tablespaces (TTS)** / **Cross-platform TTS (XTTS)** con backups incrementales | Físico | Reducida (solo la fase final) | Sí (con importación de metadatos) | **Sí** | Bases de datos grandes entre plataformas |
| **Full Transportable Export/Import** (FTEX, 12c+) | Físico + lógico | Reducida | Sí | Sí | Toda la base de datos mediante TTS + Data Pump |
| **Unplug/plug** de PDB, **clones remotos** y **relocate** de PDB | Físico | Mínima (relocate en línea) | Sí (plug en versión superior + actualización del PDB) | Misma *endianness* | Movimientos entre CDB |
| **Data Pump** (día 5) | Lógico | Proporcional al tamaño | Sí | Sí | Universal; reorganiza; requiere parada salvo con GoldenGate |
| **GoldenGate** (replicación lógica) | Lógico | **Casi nula** | Sí | Sí | Producto con licencia; también heterogéneo |
| **Zero Downtime Migration (ZDM)** | Orquestador | Mínima | Según método | Según método | Automatiza migraciones a OCI/Exadata (físicas con Data Guard o lógicas con Data Pump + GoldenGate) |
| **OCI Database Migration / AWS DMS** | Servicio | Mínima (online) | Sí | Sí | Servicios gestionados de migración |

### 2.3 Herramientas de evaluación

| Herramienta | Uso |
|---|---|
| **AutoUpgrade (modo `analyze`)** | Comprobaciones previas a la actualización (componentes inválidos, parámetros obsoletos, espacio, estadísticas) |
| **CPAT** (Cloud Premigration Advisor Tool) | Compatibilidad de una base de datos con destinos cloud (Autonomous, servicios gestionados) |
| **DMU** (Database Migration Assistant for Unicode) | Análisis y conversión del juego de caracteres |
| `V$TRANSPORTABLE_PLATFORM` | *Endianness* de las plataformas |
| `DBA_REGISTRY`, `DBA_REGISTRY_SQLPATCH`, `DBA_FEATURE_USAGE_STATISTICS` | Componentes, parches y funciones/opciones usadas (licencias en el destino) |
| SQL Performance Analyzer / Database Replay (Real Application Testing, con licencia) | Detección de regresiones de rendimiento |

---

## 3. Arquitectura

### 3.1 AutoUpgrade

```text
 Archivo de configuración (config.cfg) ──► autoupgrade.jar
   global.autoupg_log_dir=...
   upg1.source_home=/u01/app/oracle/product/12.2.0/dbhome_1
   upg1.target_home=/u01/app/oracle/product/19.0.0/dbhome_1
   upg1.sid=FACT
   upg1.target_cdb=CDB19          (opcional: conversión a PDB)
   upg1.restoration=YES           (restore point garantizado para vuelta atrás)

 Modos: analyze → fixups → deploy (o upgrade)
   analyze : comprobaciones sin cambios, informe HTML/JSON
   fixups  : correcciones automáticas previas
   deploy  : todo el proceso: prechecks, restore point, actualización, postchecks, conversión a PDB
```

| Característica | Descripción |
|---|---|
| Varias bases de datos en paralelo | Un archivo de configuración con varias entradas |
| Restore point garantizado | Vuelta atrás con Flashback Database (no compatible con todos los escenarios, por ejemplo, tras cambiar `COMPATIBLE`) |
| Conversión non-CDB → PDB | Integrada (`target_cdb`) |
| Reanudación | Continúa tras un fallo corregido |
| Parches | Puede aplicar el último RU en el Oracle Home de destino (versiones recientes de AutoUpgrade) |
| Supervisión | Consola interactiva (`lsj`, `status`) |

### 3.2 Migración con Data Guard a una plataforma nueva (misma *endianness*)

```text
 Origen (servidor antiguo, 19c)  ──redo──►  Standby física en el destino (Exadata/OCI/nuevo servidor, 19c)
                                             creada con RMAN DUPLICATE FOR STANDBY o restore from service
 Corte: switchover (minutos) → el destino pasa a primario; el antiguo queda como standby (vuelta atrás = switchover inverso)
```

Es el método preferido para trasladar bases de datos grandes entre servidores de la misma plataforma con parada mínima (y es la base del modo físico de ZDM hacia OCI).

### 3.3 XTTS con backups incrementales (distinta *endianness*)

```text
 Fase 1 (sin parada): backup nivel 0 de los tablespaces en el origen → conversión y restauración en el destino
 Fase 2 (sin parada, repetida): backups incrementales nivel 1 → conversión y aplicación en el destino
                                (el destino se mantiene cerca del origen)
 Fase 3 (parada): tablespaces en READ ONLY en el origen → último incremental → aplicación
                  → exportación de metadatos (Data Pump transportable) → importación en el destino
                  → tablespaces en READ WRITE en el destino
```

La parada se limita al último incremental y a la importación de metadatos. Oracle proporciona procedimientos y scripts para este método (con variantes según versión, documentados en My Oracle Support).

### 3.4 Conversión a multitenant

| Método | Funcionamiento |
|---|---|
| AutoUpgrade con `target_cdb` | Actualiza y convierte a PDB en un mismo proceso |
| Manual: `DBMS_PDB.DESCRIBE` + `CREATE PLUGGABLE DATABASE ... USING` + `noncdb_to_pdb.sql` | Generar XML, conectar a la CDB (con `COPY`, `NOCOPY` o `MOVE`) y ejecutar el script de conversión |
| Clon remoto de una non-CDB | `CREATE PLUGGABLE DATABASE ... FROM noncdb@dblink` + `noncdb_to_pdb.sql` |
| Data Pump hacia una PDB nueva | Migración lógica |

---

## 4. Funcionamiento interno

### 4.1 Actualización in situ: qué ocurre

1. Prechecks (componentes válidos, espacio en SYSTEM/SYSAUX, parámetros obsoletos, estadísticas del diccionario).
2. Restore point garantizado (si se configura).
3. Arranque de la base de datos con el Oracle Home nuevo en modo `UPGRADE`.
4. Actualización del diccionario de datos y de los componentes (en paralelo) con los scripts de actualización.
5. Recompilación de objetos inválidos (`utlrp.sql`).
6. Postchecks y correcciones posteriores (*fixups*): actualización del archivo de zona horaria, estadísticas.
7. (Opcional) Conversión a PDB.

La duración depende sobre todo del número de componentes y objetos del diccionario, no del volumen de datos de usuario.

### 4.2 `COMPATIBLE` y vuelta atrás

| Situación | Vuelta atrás posible |
|---|---|
| Tras actualizar, con `COMPATIBLE` sin cambiar | Flashback al restore point garantizado o *downgrade* oficial |
| Tras **subir `COMPATIBLE`** | No se puede volver a la versión anterior por flashback/downgrade: solo **restaurar backup** (o migración lógica) |

Por eso `COMPATIBLE` se sube **días o semanas después** de la actualización, cuando ya no se prevé volver atrás (y es necesario para usar funciones nuevas).

### 4.3 Zona horaria

Cada versión incluye archivos de zona horaria más recientes; los datos `TIMESTAMP WITH TIME ZONE` deben ajustarse a la versión de zona horaria (*DST upgrade*, automatizable con AutoUpgrade). En migraciones con Data Pump o TTS, la versión de zona horaria del destino debe ser igual o superior a la del origen.

### 4.4 Estadísticas y rendimiento tras migrar

| Acción | Motivo |
|---|---|
| Estadísticas del diccionario (`DBMS_STATS.GATHER_DICTIONARY_STATS`) y de objetos fijos (`GATHER_FIXED_OBJECTS_STATS`, con carga representativa) | Rendimiento de consultas internas y de las vistas `V$` |
| Estadísticas de los esquemas de aplicación (si se migró lógicamente) | Planes correctos |
| **SQL Plan Management**: capturar *baselines* en el origen y cargarlas en el destino | Evitar regresiones de planes con el optimizador nuevo |
| `OPTIMIZER_FEATURES_ENABLE` | Mitigación temporal (no recomendable a largo plazo) |
| SQL Tuning Sets + SQL Performance Analyzer (licencia) | Comparar el rendimiento de las consultas antes del corte |

---

## 5. Conceptos técnicos importantes

### 5.1 Elección del método

```text
 ¿Cambia la endianness?
  ├── Sí → XTTS con incrementales (grandes) / FTEX / Data Pump (pequeñas-medianas) / GoldenGate (parada nula)
  └── No
       ¿Cambia la versión?
        ├── No → Data Guard + switchover (parada mínima) / RMAN duplicate / relocate de PDB
        └── Sí
             ¿Se puede actualizar en el sitio (mismo servidor o tras trasladar con Data Guard)?
              ├── Sí → AutoUpgrade (con conversión a PDB si procede)
              └── No (destino gestionado, reorganización, juego de caracteres) → Data Pump / FTEX / GoldenGate
 ¿Parada casi nula y presupuesto/licencia? → GoldenGate (o ZDM lógico con GoldenGate)
```

### 5.2 Migraciones a la nube

| Destino | Métodos típicos |
|---|---|
| **OCI Base Database / Exadata** | ZDM (físico con Data Guard o lógico), RMAN, Data Guard, XTTS |
| **Autonomous Database** | Lógicos: Data Pump (desde Object Storage), GoldenGate, OCI Database Migration; CPAT para la evaluación; sin acceso físico |
| **RDS for Oracle** | Data Pump (vía S3 o `DBMS_FILE_TRANSFER`), AWS DMS, RMAN *transportable* en casos concretos |
| **Oracle Database@Azure/AWS/Google** | Como OCI (ZDM, Data Guard, Data Pump) |
| **EC2/VMs** | Cualquier método físico o lógico (licencias según política de nubes autorizadas) |

### 5.3 Juego de caracteres

- Migrar a **AL32UTF8** es habitual al modernizar; los datos en juegos de un byte pueden **crecer** (caracteres acentuados ocupan más bytes) y desbordar columnas definidas en bytes (`VARCHAR2(50 BYTE)`).
- **DMU** analiza los datos (caracteres no válidos, expansión) y convierte in situ; alternativa: migración lógica a una base de datos AL32UTF8 tras ajustar columnas (`CHAR` semantics).
- Autonomous Database usa AL32UTF8: la evaluación es obligatoria.

### 5.4 Riesgos frecuentes

| Riesgo | Mitigación |
|---|---|
| Rutas de actualización no soportadas | Consultar la matriz de actualizaciones directas; actualización en dos pasos si es necesario |
| Objetos inválidos o componentes en mal estado | `analyze` de AutoUpgrade; corregir antes |
| Subir `COMPATIBLE` demasiado pronto | Esperar a la estabilización |
| Regresiones de rendimiento | SPM, pruebas de carga, estadísticas |
| Funciones/opciones no disponibles en el destino (licencias, servicios gestionados) | `DBA_FEATURE_USAGE_STATISTICS`, CPAT |
| Conversión de juego de caracteres con pérdida/truncamiento | DMU, análisis previo |
| Tiempo de copia infravalorado (redes, nube) | Ensayos, incrementales, transferencia física de datos |
| Sin vuelta atrás | Restore point garantizado, standby antigua tras switchover, origen intacto |

---

## 6. Ejemplos ilustrativos

### 6.1 Actualización 12.2 non-CDB → 19c PDB con AutoUpgrade

```text
# config_fact.cfg
global.autoupg_log_dir=/u01/autoupgrade/logs
upg1.source_home=/u01/app/oracle/product/12.2.0.1/dbhome_1
upg1.target_home=/u01/app/oracle/product/19.0.0/dbhome_1
upg1.sid=FACT
upg1.target_cdb=CDB19
upg1.target_pdb_name=FACTPDB
upg1.restoration=YES
upg1.timezone_upg=YES
```

```bash
java -jar autoupgrade.jar -config config_fact.cfg -mode analyze      # informe de comprobaciones
java -jar autoupgrade.jar -config config_fact.cfg -mode fixups       # correcciones previas (opcional)
java -jar autoupgrade.jar -config config_fact.cfg -mode deploy       # actualización completa
# Consola: upg> lsj     upg> status -job 101
```

**Qué representa:** la herramienta recomendada por Oracle ejecuta comprobaciones, crea un restore point garantizado, actualiza el diccionario, ajusta la zona horaria y convierte la base de datos en PDB de una CDB 19c. La versión de AutoUpgrade debe ser la más reciente (se descarga de My Oracle Support); los parámetros disponibles cambian entre versiones de la herramienta.

### 6.2 Traslado a un servidor nuevo con Data Guard

```sql
-- Destino: standby creada desde el servicio del primario (12c+), con RMAN
-- RMAN> CONNECT TARGET sys@FACT_ORIG
-- RMAN> CONNECT AUXILIARY sys@FACT_NUEVO
-- RMAN> DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE USING COMPRESSED BACKUPSET SECTION SIZE 64G NOFILENAMECHECK;

-- Configuración del Broker y verificación (S47–S48)
-- DGMGRL> CREATE CONFIGURATION migra AS PRIMARY DATABASE IS 'FACT_ORIG' CONNECT IDENTIFIER IS FACT_ORIG;
-- DGMGRL> ADD DATABASE 'FACT_NUEVO' AS CONNECT IDENTIFIER IS FACT_NUEVO;
-- DGMGRL> ENABLE CONFIGURATION;
-- DGMGRL> VALIDATE DATABASE 'FACT_NUEVO';

-- Corte (minutos)
-- DGMGRL> SWITCHOVER TO 'FACT_NUEVO';
```

**Qué representa:** la base de datos se copia al nuevo servidor sin parada (duplicación desde la base de datos activa, comprimida y en secciones para paralelizar) y se mantiene sincronizada con el redo; el corte es un switchover. La vuelta atrás es otro switchover hacia el servidor antiguo, que queda como standby. Requiere la misma plataforma y versión.

### 6.3 Full Transportable Export/Import entre plataformas (esquema)

```sql
-- Origen (12.1+): tablespaces de usuario en solo lectura durante la fase final
ALTER TABLESPACE datos_fact READ ONLY;
ALTER TABLESPACE indices_fact READ ONLY;
```

```bash
expdp system FULL=Y TRANSPORTABLE=ALWAYS VERSION=12 DIRECTORY=dp_dir DUMPFILE=ftex_fact.dmp LOGFILE=ftex_exp.log METRICS=Y
# Copiar archivos de datos al destino (convertir endianness con RMAN CONVERT si es necesario)
impdp system FULL=Y DIRECTORY=dp_dir DUMPFILE=ftex_fact.dmp LOGFILE=ftex_imp.log \
      TRANSPORT_DATAFILES='+DATA/CDB19/FACTPDB/datafile/datos_fact01.dbf','+DATA/CDB19/FACTPDB/datafile/indices_fact01.dbf'
```

**Qué representa:** los datos de usuario viajan como **archivos de datos** (rápido, sin exportar filas) y Data Pump transporta los metadatos y los objetos del diccionario; combinable con backups incrementales (XTTS) para reducir la parada en bases de datos grandes. `VERSION=12` es necesario cuando el origen es 11.2.0.3+ y se quiere el modo transportable completo; los detalles dependen de las versiones.

### 6.4 Migración a Autonomous Database con Data Pump desde Object Storage

```sql
-- En Autonomous Database: credencial para Object Storage
BEGIN
  DBMS_CLOUD.CREATE_CREDENTIAL(credential_name => 'CRED_OBJ', username => 'usuario_oci', password => '<auth_token>');
END;
/
```

```bash
# En el origen: exportación de esquemas con opciones recomendadas para Autonomous
expdp system SCHEMAS=FACT,COMUN DIRECTORY=dp_dir DUMPFILE=fact_%U.dmp FILESIZE=5G PARALLEL=8 \
      EXCLUDE=CLUSTER,DB_LINK FLASHBACK_TIME=SYSTIMESTAMP LOGFILE=fact_exp.log
# Subir los archivos al bucket de Object Storage (oci os object put / bulk-upload)

# Importación en Autonomous (cliente con el wallet / TLS)
impdp admin@atperp_high DIRECTORY=data_pump_dir CREDENTIAL=CRED_OBJ \
      DUMPFILE=https://objectstorage.eu-frankfurt-1.oraclecloud.com/n/<ns>/b/migracion/o/fact_%U.dmp \
      PARALLEL=8 TRANSFORM=SEGMENT_ATTRIBUTES:N REMAP_TABLESPACE=%:DATA EXCLUDE=CLUSTER,DB_LINK LOGFILE=fact_imp.log
```

**Qué representa:** una migración lógica a Autonomous Database (que no admite métodos físicos): exportación consistente en paralelo, transferencia a Object Storage e importación directa desde el bucket, ignorando atributos de almacenamiento y remapeando tablespaces (Autonomous los gestiona). Para parada mínima se añadiría GoldenGate u OCI Database Migration en modo online. Las opciones concretas recomendadas por Oracle para Autonomous deben consultarse en su documentación (y evaluarse antes con CPAT).

### 6.5 Captura y traslado de planes con SQL Plan Management

```sql
-- Origen: crear un SQL Tuning Set con las consultas principales y empaquetarlo
EXEC DBMS_SQLTUNE.CREATE_SQLSET(sqlset_name => 'STS_FACT');
-- (cargar desde el cursor cache / AWR con DBMS_SQLTUNE.LOAD_SQLSET)
-- Exportarlo en una tabla de staging y trasladarla con Data Pump

-- Destino: cargar baselines desde el STS para mantener los planes conocidos
DECLARE n PLS_INTEGER;
BEGIN
  n := DBMS_SPM.LOAD_PLANS_FROM_SQLSET(sqlset_name => 'STS_FACT', sqlset_owner => 'SYSTEM');
END;
/
```

**Qué representa:** los planes de ejecución buenos del origen se trasladan como *baselines* al destino, de modo que el optimizador de la versión nueva no los cambie sin verificación; después se evolucionan planes mejores de forma controlada. Cargar desde AWR requiere licencia de Diagnostics Pack; SPM está disponible en Enterprise Edition.

---

## 7. Migraciones Oracle y PostgreSQL

| Aspecto | Oracle | PostgreSQL |
|---|---|---|
| Actualización in situ | **AutoUpgrade** (diccionario actualizado en el sitio) | **`pg_upgrade`** (catálogo recreado, datos reutilizados) |
| Traslado físico con parada mínima | **Data Guard** + switchover | Standby física + promoción (misma versión) |
| Cambio de plataforma (endianness) | **XTTS**, FTEX, `RMAN CONVERT` | Migración lógica |
| Lógica | **Data Pump**, GoldenGate | `pg_dump`/`pg_restore`, replicación lógica |
| Arquitectura obligatoria nueva | non-CDB → **PDB** | — |
| Riesgos propios | `COMPATIBLE`, zona horaria, juego de caracteres, regresiones de planes, licencias | Collation/glibc, extensiones, secuencias, estadísticas |

---

## 8. Enfoque profesional DBA

- **Evaluar** con AutoUpgrade (`analyze`), CPAT, DMU, `V$TRANSPORTABLE_PLATFORM` y uso de funciones/opciones.
- **Elegir el método** según versión, *endianness*, tamaño, parada, destino y licencias.
- **AutoUpgrade** como método estándar de actualización, con restore point garantizado y conversión a PDB.
- **Data Guard** para traslados con parada mínima en la misma plataforma; **XTTS/FTEX** entre plataformas; **Data Pump/GoldenGate** para destinos gestionados o reorganizaciones.
- **Proteger el rendimiento** (estadísticas, SPM, pruebas) y **retrasar `COMPATIBLE`**.
- **Ensayar**, documentar el corte y la vuelta atrás, validar y supervisar.

---

## 9. Consideraciones técnicas

- **Las rutas de actualización directa** tienen versiones mínimas de origen.
- **La arquitectura non-CDB** no existe desde 21c.
- **Subir `COMPATIBLE`** impide la vuelta atrás por flashback o downgrade.
- **La endianness distinta** impide métodos físicos sin conversión.
- **La zona horaria** del destino debe ser igual o superior.
- **Las opciones y packs** (Real Application Testing, Diagnostics Pack, GoldenGate) requieren licencia.
- **Los servicios gestionados** solo admiten métodos lógicos (y sus restricciones).
- **Las herramientas** (AutoUpgrade, ZDM, CPAT) se actualizan con frecuencia: usar la última versión.

---

## 10. Resumen conceptual

- Las migraciones Oracle combinan cambios de **versión**, **arquitectura** (non-CDB → **PDB**), **plataforma** (*endianness*), **juego de caracteres** y **destino** (nube, servicios gestionados).
- Métodos **físicos**: **AutoUpgrade** (in situ), **RMAN**, **Data Guard** (switchover), **TTS/XTTS** e **FTEX**, unplug/plug y relocate de PDB. **Lógicos**: **Data Pump**, **GoldenGate**. **Orquestadores**: **ZDM**, servicios de migración.
- Evaluación: **AutoUpgrade analyze**, **CPAT**, **DMU**, plataformas, uso de funciones.
- Claves: **restore point garantizado**, **`COMPATIBLE`** tardío, **zona horaria**, **estadísticas**, **SQL Plan Management**, licencias, ensayos y vuelta atrás.

---

## 11. Referencias y documentación

- [Oracle Database Upgrade Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Database 23ai — Upgrade Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/upgrd/)
- AutoUpgrade — capítulo "Using AutoUpgrade for Oracle Database Upgrades" de la Upgrade Guide anterior (y nota de My Oracle Support con la última versión de la herramienta)
- [Oracle Database Administrator's Guide — Transporting Data (TTS, FTEX)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/transporting-data.html)
- [Oracle Zero Downtime Migration](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/)
- [OCI Database Migration](https://docs.oracle.com/en-us/iaas/database-migration/index.html)
- [Oracle Database Migration Assistant for Unicode](https://docs.oracle.com/en/database/oracle/oracle-database/19/dumag/)
- Oracle — Cloud Premigration Advisor Tool (CPAT), documentado en My Oracle Support
- Blog de Oracle "Upgrade your Database – NOW!" (equipo de producto de actualizaciones y migraciones)
