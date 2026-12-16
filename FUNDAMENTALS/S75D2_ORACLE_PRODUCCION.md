# Semana 75 · Día 2 — Proyecto final: Oracle en producción

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de implementación (PostgreSQL producción → **Oracle producción** → Usuarios y datos → Rendimiento → Automatización → hito de Implementación)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1), conforme al diseño técnico aprobado (S74D6). Cubre la **oleada 1** del plan: actualización del DW de 12.2 a 19c, nueva standby de TAR en Barcelona, TDE en TAR y la línea base de todas las bases de datos Oracle. La alta disponibilidad detallada (FSFO, pruebas) se trata en **S76D2**.

---

## 1. Objetivo de la fase

Dejar las bases de datos Oracle de Grupo Veltara (ERP, TAR y DWH) en **estado de producción conforme al diseño**:

- **DWH** actualizado de Oracle 12.2 a **19c** con el último Release Update, sin regresiones de rendimiento (salida del riesgo de fin de soporte, M1).
- **TAR** con su tercera base de datos: **standby asíncrona en Barcelona** (DR regional exigido por DORA) y **cifrado TDE** de sus tablespaces (PCI DSS, DORA).
- **ERP, TAR y DWH** con la **línea base** común: Release Update vigente, `FORCE LOGGING` y archivado, FRA, Unified Auditing, cifrado de backups, acceso a packs acorde con las licencias y evaluación de seguridad sin hallazgos críticos.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E2.1 | **Oracle Homes estándar** | Imagen de software 19c con el RU aprobado, instalada de forma idéntica en todos los servidores |
| E2.2 | **DWH en 19c** | Actualización con AutoUpgrade, estadísticas, planes estabilizados, validación |
| E2.3 | **Standby de TAR en Barcelona** | Creada, integrada en la configuración del Broker, sincronizada |
| E2.4 | **TDE en TAR** | Keystore, claves maestras, tablespaces cifrados en primario y standbys, backups cifrados |
| E2.5 | **Línea base aplicada** | Parámetros, auditoría, FRA, archivado, packs, perfiles, cuentas por defecto |
| E2.6 | **Evaluación de seguridad** | Informe DBSAT sin hallazgos críticos abiertos |
| E2.7 | **Registro de cambios** | Cambios normales con planes de vuelta atrás (S71D1) |

---

## 3. Método paso a paso

### Paso 1 — Preparar los servidores y el software

| Elemento | Práctica |
|---|---|
| Paquetes de requisitos | Paquete de preinstalación de Oracle Database 19c para Oracle Linux/RHEL (usuarios, grupos, parámetros del kernel, límites) |
| Memoria | *Huge pages* para la SGA (`USE_LARGE_PAGES = ONLY` cuando sea posible); THP desactivado |
| Software | **Imagen de software** (*gold image*) de 19c con el RU y los parches aprobados; instalación *out-of-place* en un Oracle Home nuevo (permite volver al anterior) |
| Grid/ASM | Versión de Grid Infrastructure igual o superior a la de la base de datos |
| Nuevo servidor de Barcelona | Mismo SO, misma imagen de software, licencias reasignadas validadas (CA-02 de S74D6) |

### Paso 2 — Actualizar el DWH a 19c (AutoUpgrade)

1. Captura de planes y rendimiento en 12.2: **SQL Tuning Set** de las consultas principales y de las cargas (para comparar después; S64D4 §6.5). Como el DWH no tiene Tuning Pack, verificar antes en la documentación de licencias si el STS puede usarse en 12.2; si no, guardar texto, planes y tiempos desde `V$SQL` y `V$SQL_PLAN`.
2. `autoupgrade -mode analyze` y corrección de los avisos; comprobación de la zona horaria y de componentes inválidos.
3. **Punto de restauración garantizado** (lo crea AutoUpgrade) y backup completo verificado.
4. `autoupgrade -mode deploy` en la ventana acordada (el DW tolera una parada nocturna de fin de semana).
5. Estadísticas del diccionario y de objetos fijos; estadísticas de los esquemas según el estándar.
6. Comparación de rendimiento (SQL Performance Analyzer si está licenciado; si no, comparación de tiempos y planes del STS) y corrección de regresiones con **SQL Plan Management** (S75D4).
7. Periodo de estabilización; después, eliminar el punto de restauración y elevar `COMPATIBLE` (punto de no retorno, S73D4).

### Paso 3 — Crear la standby de TAR en Barcelona

1. Red y Oracle Net entre CPD1, CPD2 y Barcelona; entradas de `tnsnames.ora` para los tres sitios.
2. Copia del archivo de contraseñas y del **keystore de TDE** (si ya se ha implantado) al nuevo servidor.
3. Creación de la standby con **RMAN `DUPLICATE ... FOR STANDBY FROM ACTIVE DATABASE`** (o desde backup si el ancho de banda lo aconseja).
4. Alta en el **Broker** con transporte **ASYNC** y `RedoRoutes` que mantengan SYNC hacia CPD2 (S68D1).
5. Verificación del retraso de transporte y de aplicación (`V$DATAGUARD_STATS`).

### Paso 4 — Implantar TDE en TAR

1. Keystore por software (o gestor externo de claves), con contraseña custodiada por el rol `SYSKM` y separada de los DBA operativos (S74D5).
2. Clave maestra; keystore de apertura automática local para el arranque, si la política lo permite.
3. Cifrado **en línea** de los tablespaces de aplicación (`ENCRYPTION ONLINE ... ENCRYPT`) en una ventana de baja carga, vigilando el redo generado y el retraso de las standbys.
4. `ENCRYPT_NEW_TABLESPACES = ALWAYS` para que los nuevos tablespaces se creen cifrados.
5. Copia del keystore a CPD2 y Barcelona; copia de seguridad del keystore fuera de la base de datos.
6. Backups RMAN cifrados; prueba de restauración con el keystore.

### Paso 5 — Aplicar la línea base común

| Elemento | Estándar (S74D6 §5.3) |
|---|---|
| Release Update | Último RU aprobado en ERP, TAR y DWH (Standby-First en las configuraciones con Data Guard) |
| `FORCE LOGGING` y `ARCHIVELOG` | Activados (bases de datos con Data Guard o con requisitos de PITR) |
| FRA | Dimensionada; alertas de ocupación |
| *Block Change Tracking* | Activado (backups incrementales rápidos) |
| Unified Auditing | Modo puro, políticas de S74D5, envío al SIEM |
| Packs de gestión | `CONTROL_MANAGEMENT_PACK_ACCESS` según las licencias de cada base de datos (DWH: sin packs de gestión licenciados) |
| Cuentas y perfiles | Cuentas por defecto bloqueadas; perfiles con verificación de contraseñas; cuentas nominales para personas |
| Privilegios administrativos | `SYSBACKUP`, `SYSDG`, `SYSKM` en lugar de `SYSDBA` para las tareas correspondientes |
| Evaluación | DBSAT y CIS Benchmark; corrección o excepción documentada |

---

## 4. Plantillas

### 4.1 Archivo de configuración de AutoUpgrade

```ini
global.autoupg_log_dir=/u01/autoupgrade/logs
global.keystore=/u01/autoupgrade/keystore          # si la base de datos usa TDE

upg1.source_home=/u01/app/oracle/product/12.2.0.1/dbhome_1
upg1.target_home=/u01/app/oracle/product/19.0.0/dbhome_ru2xxx
upg1.sid=DWHPRD
upg1.restoration=yes                                 # punto de restauración garantizado
upg1.timezone_upg=yes
upg1.target_version=19
upg1.run_utlrp=yes
upg1.drop_grp_after_upgrade=no                       # se elimina manualmente tras la estabilización
```

### 4.2 Registro de cambio Oracle (resumen)

```text
CHG-xxxx  Sistema / base de datos / entorno
Acción:            [actualización / standby / TDE / RU]
Riesgo:            [bajo / medio / alto] — motivo
Ventana:           [fecha y duración]; impacto en servicio
Verificaciones previas: backup verificado, Data Guard sincronizado, espacio en FRA, keystore respaldado
Plan:              pasos y responsables
Vuelta atrás:      [punto de restauración garantizado / Oracle Home anterior / switchback]; duración
Verificación posterior: [comprobaciones]
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión | Motivo |
|---|---|---|
| Orden | 1) RU en ERP/TAR (Standby-First), 2) standby de Barcelona, 3) TDE en TAR, 4) DWH 12.2 → 19c | Reducir riesgo: la standby nueva nace ya en el RU vigente; TDE con las tres bases de datos disponibles |
| TDE sobre la standby nueva | Copiar el keystore a Barcelona **antes** de cifrar, para que la standby aplique el redo de la conversión | Evitar la detención de la aplicación de redo |
| Método de la standby de Barcelona | `DUPLICATE FROM ACTIVE DATABASE` con secciones (`SECTION SIZE`) y compresión, fuera de horas pico | 1,9 TB a través del enlace sin preparar backups intermedios |
| DWH | AutoUpgrade in situ en el mismo servidor, Oracle Home nuevo *out-of-place* | Mínima complejidad; vuelta atrás con punto de restauración garantizado |
| `COMPATIBLE` del DWH | Se eleva tras 4 semanas de estabilización (incluido un cierre mensual) | Mantener la vuelta atrás (S73D4) |

---

## 6. Ejemplo resuelto

### 6.1 Actualización del DWH con AutoUpgrade

```bash
# Captura previa de consultas (en 12.2) en un SQL Tuning Set para comparar después
sqlplus / as sysdba @captura_sts_dwh.sql

java -jar autoupgrade.jar -config dwh_19c.cfg -mode analyze
# Revisar /u01/autoupgrade/logs/DWHPRD/<n>/prechecks/dwhprd_preupgrade.html y corregir avisos

java -jar autoupgrade.jar -config dwh_19c.cfg -mode deploy
# Consola interactiva: lsj (estado de trabajos), status -job <n>
```

```sql
-- Tras la actualización
SELECT version_full FROM v$instance;                         -- 19.x.y
SELECT comp_id, status FROM dba_registry ORDER BY 1;         -- todos VALID
SELECT name, guarantee_flashback_database FROM v$restore_point;   -- punto creado por AutoUpgrade
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
EXEC DBMS_STATS.GATHER_FIXED_OBJECTS_STATS;                  -- con carga representativa
```

**Qué representa:** la actualización más controlada posible: análisis previo, punto de restauración garantizado para volver atrás, Oracle Home nuevo sin tocar el anterior, verificación de componentes y estadísticas. El SQL Tuning Set capturado en 12.2 permite comparar planes y tiempos en 19c (S75D4).

### 6.2 Standby de TAR en Barcelona

```sql
-- En el servidor de Barcelona: instancia en NOMOUNT con un pfile mínimo (DB_NAME=TAR, DB_UNIQUE_NAME=TAR_BCN)
```

```text
RMAN> CONNECT TARGET sys@tar_cpd1
RMAN> CONNECT AUXILIARY sys@tar_bcn
RMAN> DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
        USING COMPRESSED BACKUPSET SECTION SIZE 32G
        DORECOVER
        SPFILE
          SET db_unique_name='TAR_BCN'
          SET fal_server='TAR_CPD1','TAR_CPD2'
          SET log_archive_dest_1='LOCATION=USE_DB_RECOVERY_FILE_DEST VALID_FOR=(ALL_LOGFILES,ALL_ROLES) DB_UNIQUE_NAME=TAR_BCN'
        NOFILENAMECHECK;
```

```text
DGMGRL> ADD DATABASE tar_bcn AS CONNECT IDENTIFIER IS tar_bcn MAINTAINED AS PHYSICAL;
DGMGRL> EDIT DATABASE tar_cpd1 SET PROPERTY RedoRoutes = '(LOCAL : tar_cpd2 SYNC, tar_bcn ASYNC)';
DGMGRL> EDIT DATABASE tar_cpd2 SET PROPERTY RedoRoutes = '(LOCAL : tar_cpd1 SYNC, tar_bcn ASYNC)';
DGMGRL> EDIT DATABASE tar_bcn  SET PROPERTY RedoRoutes = '(LOCAL : tar_cpd1 ASYNC, tar_cpd2 ASYNC)';
DGMGRL> ENABLE DATABASE tar_bcn;
DGMGRL> SHOW CONFIGURATION VERBOSE;
DGMGRL> SHOW DATABASE tar_bcn;            -- Transport Lag / Apply Lag en segundos
```

**Qué representa:** la creación de la tercera base de datos de la configuración de TAR sin parada del primario: copia directa por red en secciones paralelas, alta en el Broker y rutas de redo que mantienen la protección SYNC hacia CPD2 y añaden ASYNC hacia Barcelona, con rutas preparadas para cualquier rol (tras un failover a CPD2, el nuevo primario sigue enviando a Barcelona). La sintaxis de `RedoRoutes` debe validarse con la documentación de la versión.

### 6.3 TDE en TAR

```sql
-- Configuración del keystore (19c: parámetros WALLET_ROOT y TDE_CONFIGURATION)
ALTER SYSTEM SET WALLET_ROOT = '/u01/app/oracle/admin/TAR/wallet' SCOPE = SPFILE;
-- (reinicio)
ALTER SYSTEM SET TDE_CONFIGURATION = 'KEYSTORE_CONFIGURATION=FILE' SCOPE = BOTH;

-- Como usuario con SYSKM
ADMINISTER KEY MANAGEMENT CREATE KEYSTORE IDENTIFIED BY "********";
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "********";
ADMINISTER KEY MANAGEMENT SET KEY IDENTIFIED BY "********" WITH BACKUP USING 'clave_inicial';
ADMINISTER KEY MANAGEMENT CREATE LOCAL AUTO_LOGIN KEYSTORE FROM KEYSTORE IDENTIFIED BY "********";   -- solo si la política lo permite

-- Copiar el keystore (directorio WALLET_ROOT/tde) a CPD2 y Barcelona antes de cifrar

-- Cifrado en línea de los tablespaces de aplicación (uno a uno, vigilando redo y retraso de standbys)
ALTER TABLESPACE tar_datos  ENCRYPTION ONLINE USING 'AES256' ENCRYPT;
ALTER TABLESPACE tar_indices ENCRYPTION ONLINE USING 'AES256' ENCRYPT;
ALTER SYSTEM SET ENCRYPT_NEW_TABLESPACES = ALWAYS SCOPE = BOTH;

SELECT tablespace_name, encrypted FROM dba_tablespaces ORDER BY 1;
SELECT wrl_type, status, wallet_type FROM v$encryption_wallet;
```

**Qué representa:** el cifrado transparente de los datos de TAR sin parada: el keystore con separación de funciones (`SYSKM`), la clave maestra con copia de seguridad, el cifrado en línea tablespace a tablespace (genera redo y necesita espacio temporal adicional) y la política para que los nuevos tablespaces nazcan cifrados. Requiere la opción **Advanced Security** (S74D4). Las contraseñas del keystore se custodian en el gestor de secretos con acceso restringido, nunca en scripts.

### 6.4 Línea base y verificación

```sql
ALTER DATABASE FORCE LOGGING;
ALTER DATABASE ENABLE BLOCK CHANGE TRACKING USING FILE '+DATA';
ALTER SYSTEM SET db_recovery_file_dest_size = 4T SCOPE = BOTH;     -- según S74D3
ALTER SYSTEM SET control_management_pack_access = 'DIAGNOSTIC+TUNING' SCOPE = BOTH;   -- ERP y TAR; 'NONE' en DWH

-- Unified Auditing en modo puro (requiere enlazar el binario con uniaud_on, con la base de datos parada)
SELECT value FROM v$option WHERE parameter = 'Unified Auditing';     -- TRUE

-- Políticas de auditoría del estándar (extracto)
CREATE AUDIT POLICY vel_cambios_privilegios
  ACTIONS GRANT, REVOKE, CREATE USER, ALTER USER, DROP USER, CREATE ROLE, DROP ROLE;
AUDIT POLICY vel_cambios_privilegios;
CREATE AUDIT POLICY vel_acceso_tarjetas ACTIONS SELECT ON tar_app.cuentas_tarjeta, SELECT ON tar_app.movimientos
  WHEN 'SYS_CONTEXT(''USERENV'',''SESSION_USER'') NOT IN (''TAR_APP_SVC'')' EVALUATE PER SESSION;
AUDIT POLICY vel_acceso_tarjetas;
```

```bash
# Evaluación de seguridad
./dbsat collect -n sys@tar_cpd1 tar_cpd1_dbsat
./dbsat report tar_cpd1_dbsat
```

**Qué representa:** la línea base común aplicada y comprobada: protección del redo para Data Guard, backups incrementales eficientes, FRA dimensionada, acceso a packs acorde con las licencias (S71D4), auditoría de cambios de privilegios y de accesos a datos de tarjeta por cuentas distintas de la aplicación (S74D5) y evaluación DBSAT con plan para los hallazgos. Los nombres de tablas son ilustrativos del paquete del fabricante.

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| DWH en 19c | Componentes válidos; sin regresiones no resueltas en las consultas y cargas capturadas; carga nocturna terminada antes de las 06:00 |
| Vuelta atrás disponible | Punto de restauración garantizado hasta el final de la estabilización; Oracle Home 12.2 conservado |
| TAR con tres sitios | Broker sin errores; SYNC a CPD2 y ASYNC a Barcelona con retraso < 30 s |
| TDE | Todos los tablespaces de aplicación de TAR cifrados en las tres bases de datos; keystore respaldado; restauración de prueba correcta |
| Línea base | RU vigente, auditoría en el SIEM, packs según licencias, DBSAT sin críticos |
| Trazabilidad | Cada acción con su registro de cambio y verificación |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Elevar `COMPATIBLE` justo después de actualizar | Vuelta atrás imposible ante problemas tardíos |
| No capturar planes antes de actualizar | Regresiones difíciles de diagnosticar |
| Cifrar con TDE sin el keystore en las standbys | Detención de la aplicación de redo |
| Perder el keystore o su contraseña | Datos y backups ilegibles |
| Packs de gestión accesibles sin licencia (DWH) | Riesgo en auditoría de licencias (S72D2) |
| Instalar parches in situ sin Oracle Home alternativo | Vuelta atrás lenta |
| Standby nueva con RU distinto del primario | Problemas de aplicación de redo y en futuros switchovers |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S75D4 Rendimiento | Estabilización de planes del DWH en 19c; impacto de TDE en TAR |
| S75D5 Automatización | Parches, AutoUpgrade y verificación de línea base como código |
| S76D2 HA Oracle | FSFO, observador, pruebas de switchover/failover en los tres sitios |
| S76D3–D4 Backups y recuperación | RMAN cifrado, pruebas de restauración (DW: condición C-02) |
| S77D3 Auditoría | Verificación de la línea base y de los controles |

---

## 10. Referencias

- Migraciones y actualizaciones Oracle: S64D4 · Data Guard y DR: Etapa IV · Cifrado: S65D1 · Auditoría: S65D3
- [Oracle Database Upgrade Guide 19c (AutoUpgrade)](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Data Guard Concepts and Administration 19c — Creating a Physical Standby](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Broker 19c — RedoRoutes](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database Advanced Security Guide 19c — Transparent Data Encryption](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [Oracle Database Security Assessment Tool (DBSAT)](https://www.oracle.com/database/technologies/security/dbsat.html)
