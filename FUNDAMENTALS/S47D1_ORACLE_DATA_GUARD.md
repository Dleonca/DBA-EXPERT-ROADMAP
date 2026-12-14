# Semana 47 · Día 1 — Replicación y alta disponibilidad: Oracle Data Guard

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Oracle Data Guard (visión general y arquitectura)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Oracle Data Guard** es la tecnología de Oracle Database para crear, mantener, gestionar y supervisar una o más **bases de datos standby** que protegen a una **base de datos primaria** frente a fallos, desastres, errores humanos y corrupción. Las standbys se mantienen sincronizadas **transmitiendo y aplicando el redo** generado por la primaria.

Data Guard está **incluido** en Oracle Database **Enterprise Edition** sin coste adicional; algunas capacidades avanzadas forman parte de la opción **Active Data Guard**, con licencia propia.

### 1.2 Propósito

- **Alta disponibilidad:** sustituir rápidamente a la primaria ante un fallo (*failover*).
- **Recuperación ante desastres:** standbys en otros centros de datos o regiones.
- **Protección de datos:** con modos síncronos, **pérdida de datos cero**.
- **Mantenimiento planificado** con mínima parada: *switchover* para aplicar parches, actualizar hardware o sistema operativo (*Standby-First Patch Apply*), y actualizaciones de versión en rolling.
- **Descarga de carga:** backups, consultas de solo lectura e informes en la standby (estas últimas con Active Data Guard).
- **Detección y reparación de corrupción** (validación de redo, detección de *lost writes*, reparación automática de bloques con Active Data Guard).

### 1.3 Importancia y contexto

Data Guard es el pilar de la arquitectura de alta disponibilidad de Oracle (*Maximum Availability Architecture*, MAA), junto con RAC, Flashback y RMAN. Es el equivalente funcional de la replicación física de PostgreSQL (semanas 44 y 46), pero con un conjunto **integrado** de servicios de transporte, aplicación, gestión de roles, modos de protección y herramienta de gestión (Broker).

Esta semana cubre los fundamentos: arquitectura (hoy), standby física (día 2), transporte del redo (día 3), aplicación (día 4) y switchover (día 5). La semana 48 trata el Broker, Fast-Start Failover, los modos de protección y el retraso.

---

## 2. Fundamentos y conceptos

### 2.1 Roles

| Rol | Descripción |
|---|---|
| **Primary** | Base de datos de producción: abierta en lectura/escritura, genera el redo |
| **Physical standby** | Copia física, bloque a bloque, de la primaria; aplica el redo (**Redo Apply**) |
| **Logical standby** | Base de datos que recibe el redo, lo transforma en SQL y lo aplica (**SQL Apply**); puede tener estructuras adicionales; uso menos frecuente |
| **Snapshot standby** | Standby física convertida temporalmente en base de datos de lectura/escritura (para pruebas); sigue **recibiendo** redo pero no lo aplica; al volver a física, descarta los cambios locales y aplica el redo acumulado |
| **Far Sync instance** | Instancia ligera (control file, standby redo logs, sin datafiles) que recibe redo síncronamente cerca de la primaria y lo reenvía a standbys lejanas (requiere Active Data Guard) |

Una **configuración Data Guard** es una primaria más hasta 30 destinos standby (directos), más los standbys en cascada.

### 2.2 Identidad de las bases de datos

| Atributo | Primaria y standby físicas |
|---|---|
| `DB_NAME` | **Igual** |
| **DBID** | **Igual** (son la misma base de datos lógica) |
| **`DB_UNIQUE_NAME`** | **Distinto**: identifica a cada miembro de la configuración (por ejemplo, `ORCL_MAD` y `ORCL_BCN`) |

`LOG_ARCHIVE_CONFIG='DG_CONFIG=(ORCL_MAD,ORCL_BCN)'` declara los `DB_UNIQUE_NAME` que forman la configuración.

### 2.3 Servicios de Data Guard

| Servicio | Función |
|---|---|
| **Redo Transport Services** | Envían el redo de la primaria a las standbys, de forma síncrona o asíncrona; detectan y resuelven huecos (día 3) |
| **Apply Services** | Aplican el redo en las standbys: Redo Apply (física) o SQL Apply (lógica) (día 4) |
| **Role Transitions** | Cambian los roles: **switchover** (planificado, sin pérdida) y **failover** (no planificado) (día 5) |

### 2.4 Modos de protección (adelanto)

| Modo | Transporte | Comportamiento |
|---|---|---|
| **Maximum Performance** (por defecto) | `ASYNC` | Mínimo impacto en la primaria; posible pérdida de datos en failover |
| **Maximum Availability** | `SYNC` | Pérdida cero si la standby síncrona está disponible; si no responde, la primaria continúa (se degrada temporalmente a asíncrono) |
| **Maximum Protection** | `SYNC` | Pérdida cero garantizada; si ninguna standby síncrona confirma, **la primaria se detiene** |

Se estudian en detalle en la semana 48.

### 2.5 Active Data Guard

Opción con licencia que añade, entre otras:

| Capacidad | Descripción |
|---|---|
| **Real-Time Query** | Abrir la standby física en **solo lectura mientras aplica redo** |
| **Automatic Block Media Repair** | Reparación automática de bloques corruptos entre primaria y standby (S43D5) |
| **Far Sync** | Instancias Far Sync para protección síncrona a larga distancia |
| **Backups incrementales rápidos en la standby** | Block Change Tracking en la standby |
| **DML Redirection** (19c+) | Ejecutar DML ocasional en la standby, que se redirige a la primaria |
| **Rolling upgrades** con `DBMS_ROLLING` | Actualizaciones de versión con mínima parada |
| **Global Data Services** y otras | Enrutamiento basado en servicios entre réplicas |

Sin Active Data Guard, una standby física **no puede estar abierta mientras aplica redo** (puede abrirse en solo lectura con la aplicación detenida).

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura general

```text
┌────────────────────── PRIMARY (ORCL_MAD) ──────────────────────┐
│ Sesiones ─► redo log buffer ─► LGWR ─► Online redo logs        │
│                         │                                      │
│        Transporte: SYNC (NSSn) / ASYNC (TTnn)                  │
│        ARCn: archivado local y resolución de huecos            │
└─────────────────────────┼──────────────────────────────────────┘
                          │ Oracle Net (servicio de la standby)
┌─────────────────────────▼────────────── PHYSICAL STANDBY (ORCL_BCN) ─┐
│ RFS (Remote File Server) ─► Standby redo logs (SRL)                  │
│                                │  ARCn archiva los SRL llenos         │
│                                ▼                                      │
│ MRP0 (Managed Recovery Process) + PRnn ─► datafiles                  │
│ (Redo Apply en tiempo real)                                           │
│ Opcional: abierta READ ONLY WITH APPLY (Active Data Guard)            │
└───────────────────────────────────────────────────────────────────────┘
```

### 3.2 Procesos principales

| Proceso | Ubicación | Función |
|---|---|---|
| **LGWR** | Primaria | Escribe el redo; en transporte síncrono, el commit espera la confirmación de la standby |
| **NSSn** | Primaria | Transporte **síncrono** del redo (12c+) |
| **TTnn** | Primaria | Transporte **asíncrono** del redo (*Redo Transport Slave*, 12c+) |
| **ARCn** | Primaria y standby | Archivado local; en la primaria, envío de archived logs para resolver huecos; en la standby, archivado de los standby redo logs |
| **RFS** | Standby | Recibe el redo y lo escribe en los standby redo logs (o en archived logs) |
| **MRP0** | Standby física | Coordina la aplicación del redo (Redo Apply) |
| **PRnn** | Standby física | Procesos de recuperación en paralelo |
| **LSP0** | Standby lógica | Coordina SQL Apply |
| **DMON** | Todas | Proceso del Data Guard Broker (si se usa) |

La vista **`V$DATAGUARD_PROCESS`** (12.2+) muestra estos procesos y su estado (sustituye a `V$MANAGED_STANDBY`, desaprobada).

### 3.3 Standby redo logs (SRL)

Los **standby redo logs** son archivos de redo en la standby (y, por previsión de cambio de rol, también en la primaria) donde RFS escribe el redo recibido **en tiempo real**:

- Permiten la **aplicación en tiempo real** (*real-time apply*): MRP aplica el redo a medida que llega, sin esperar a que se archive un log completo.
- Son necesarios para los modos `SYNC` y para minimizar la pérdida en modo asíncrono.
- Recomendación habitual: **mismo tamaño** que los online redo logs y **un grupo más** que los grupos de online redo logs por thread.

### 3.4 Parámetros de inicialización principales

| Parámetro | Función |
|---|---|
| `DB_UNIQUE_NAME` | Nombre único de cada miembro |
| `LOG_ARCHIVE_CONFIG` | `DG_CONFIG=(...)`: miembros de la configuración |
| `LOG_ARCHIVE_DEST_n` | Destinos: local y remotos (`SERVICE=...`), con atributos de transporte |
| `LOG_ARCHIVE_DEST_STATE_n` | Habilitar/diferir cada destino |
| **`FAL_SERVER`** | En la standby: de qué base de datos obtener archived logs faltantes (*Fetch Archive Log*) |
| **`STANDBY_FILE_MANAGEMENT=AUTO`** | Crear automáticamente en la standby los datafiles añadidos en la primaria |
| `DB_FILE_NAME_CONVERT`, `LOG_FILE_NAME_CONVERT` | Conversión de rutas si difieren entre sitios |
| `REMOTE_LOGIN_PASSWORDFILE=EXCLUSIVE` | Autenticación del transporte de redo mediante el password file |

La autenticación del transporte usa el **password file** (que debe ser idéntico en todos los miembros, o gestionarse según la versión) o SSL.

### 3.5 Vistas clave

| Vista | Información |
|---|---|
| `V$DATABASE` | `DATABASE_ROLE`, `OPEN_MODE`, `PROTECTION_MODE`, `PROTECTION_LEVEL`, `SWITCHOVER_STATUS`, `FORCE_LOGGING`, `FLASHBACK_ON` |
| `V$DATAGUARD_STATS` | `transport lag`, `apply lag`, `apply finish time` (en la standby) |
| `V$DATAGUARD_PROCESS` | Procesos de Data Guard |
| `V$DATAGUARD_STATUS` | Mensajes de eventos de Data Guard |
| `V$ARCHIVE_DEST`, `V$ARCHIVE_DEST_STATUS` | Estado de los destinos de transporte, errores, huecos |
| `V$ARCHIVE_GAP` | Huecos de archived logs en la standby |
| `V$STANDBY_LOG` | Standby redo logs |
| `V$RECOVERY_PROGRESS` | Progreso de la aplicación |
| `V$ARCHIVED_LOG` (`APPLIED`) | Logs recibidos y aplicados |

---

## 4. Funcionamiento interno

### 4.1 Flujo del redo

1. Una transacción genera redo en el **redo log buffer** de la primaria.
2. **LGWR** lo escribe en el online redo log.
3. El redo se **transmite** a cada standby:
   - **SYNC:** el proceso NSSn envía el redo mientras LGWR escribe; el commit espera la confirmación de la standby (con `AFFIRM`, tras escribir en su SRL).
   - **ASYNC:** TTnn lee el redo (del log buffer o del online redo log) y lo envía sin que el commit espere.
4. **RFS** en la standby escribe el redo en un **standby redo log**.
5. **MRP** aplica el redo a los datafiles (en tiempo real con SRLs).
6. Cuando el online redo log de la primaria cambia (*log switch*), el SRL correspondiente se **archiva** en la standby.

### 4.2 Detección y resolución de huecos

Si la standby deja de recibir redo durante un tiempo (red caída, standby parada), al reconectar existen **huecos** (*gaps*) de archived logs:

- La primaria detecta el hueco y su ARCn envía los archived logs faltantes.
- La standby también puede solicitarlos con **FAL** (`FAL_SERVER`).
- Si los archived logs ya no existen en la primaria (borrados sin respaldo), hay que restaurarlos desde backups o **recuperar la standby** con un incremental desde la primaria (día 4).

### 4.3 Transiciones de rol

| Transición | Descripción |
|---|---|
| **Switchover** | Intercambio planificado de roles; sin pérdida de datos; ambas bases de datos siguen en la configuración (día 5) |
| **Failover** | La standby asume el rol de primaria tras un fallo; puede haber pérdida de datos según el modo; la antigua primaria queda fuera de la configuración hasta su **reinstate** (con Flashback Database) o reconstrucción |
| **Conversión a snapshot standby** | Temporal, para pruebas; reversible |

### 4.4 Gestión: SQL*Plus frente a Broker

| Método | Características |
|---|---|
| **SQL*Plus** (parámetros y sentencias `ALTER DATABASE`) | Control manual detallado; base para entender el funcionamiento |
| **Data Guard Broker** (`DGMGRL`, Enterprise Manager) | Gestión centralizada de la configuración, comprobaciones de salud, switchover/failover en un comando, **Fast-Start Failover** |

Esta semana se usan principalmente comandos SQL para comprender los mecanismos; el Broker se estudia en la semana 48.

---

## 5. Conceptos técnicos importantes

### 5.1 Requisitos

| Requisito | Detalle |
|---|---|
| Edición | Enterprise Edition (Active Data Guard: opción con licencia) |
| Versión | Primaria y standby física con la misma versión (salvo durante procedimientos de actualización en rolling o *Standby-First* parches) |
| Plataforma | Misma plataforma, con algunas combinaciones heterogéneas soportadas (consultar la nota de soporte correspondiente) |
| ARCHIVELOG | Obligatorio en la primaria |
| **FORCE LOGGING** | Muy recomendado (obligatorio en la práctica): evita bloques sin redo en la standby (S42D4) |
| Red | Ancho de banda suficiente para el **pico** de generación de redo; latencia acorde al modo (SYNC requiere baja latencia) |
| Almacenamiento de la standby | Capacidad y rendimiento similares a la primaria (debe poder sustituirla) |

### 5.2 Data Guard frente a otras soluciones Oracle

| Solución | Protege frente a | Tipo |
|---|---|---|
| **RAC** | Fallo de un servidor (nodo) | Activo-activo sobre almacenamiento compartido (una sola copia de datos) |
| **Data Guard** | Fallo del sitio, del almacenamiento, corrupción, desastre | Copias independientes de los datos |
| **GoldenGate** | Necesidades de replicación lógica, heterogénea, bidireccional | Replicación lógica |
| **Flashback** | Errores lógicos recientes | Retroceso en el tiempo |
| **RMAN** | Pérdida de datos, retención a largo plazo | Backup y recuperación |

En MAA se combinan: RAC para HA local + Data Guard para DR y protección de datos + RMAN para backups + Flashback para errores humanos.

### 5.3 Data Guard y multitenant

- Data Guard opera a nivel de **CDB**: la standby contiene el CDB completo con todas sus PDBs.
- Las PDBs creadas o enchufadas en la primaria se propagan a la standby (con consideraciones sobre la copia de sus datafiles).
- Versiones recientes (21c/23ai) introducen mecanismos de Data Guard a nivel de PDB (*DG PDB*) con limitaciones; consultar la documentación de la versión.

---

## 6. Ejemplos ilustrativos

### 6.1 Rol y estado de cada base de datos

```sql
SELECT db_unique_name, database_role, open_mode, protection_mode,
       protection_level, switchover_status, force_logging, flashback_on
FROM   v$database;
```

```text
-- En la primaria
DB_UNIQUE_NAME DATABASE_ROLE    OPEN_MODE   PROTECTION_MODE     PROTECTION_LEVEL    SWITCHOVER_STATUS FORCE_LOGGING FLASHBACK_ON
-------------- ---------------- ----------- ------------------- ------------------- ----------------- ------------- ------------
ORCL_MAD       PRIMARY          READ WRITE  MAXIMUM PERFORMANCE MAXIMUM PERFORMANCE TO STANDBY        YES           YES

-- En la standby (con Active Data Guard)
ORCL_BCN       PHYSICAL STANDBY READ ONLY WITH APPLY MAXIMUM PERFORMANCE MAXIMUM PERFORMANCE NOT ALLOWED YES   YES
```

**Interpretación:** la primaria puede hacer switchover (`TO STANDBY`); la standby está abierta en solo lectura mientras aplica redo (Active Data Guard). Ambas tienen FORCE LOGGING y Flashback Database.

### 6.2 Parámetros esenciales en la primaria

```sql
ALTER SYSTEM SET log_archive_config = 'DG_CONFIG=(ORCL_MAD,ORCL_BCN)' SCOPE = BOTH;
ALTER SYSTEM SET log_archive_dest_1 = 'LOCATION=USE_DB_RECOVERY_FILE_DEST VALID_FOR=(ALL_LOGFILES,ALL_ROLES) DB_UNIQUE_NAME=ORCL_MAD' SCOPE = BOTH;
ALTER SYSTEM SET log_archive_dest_2 = 'SERVICE=ORCL_BCN ASYNC NOAFFIRM VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_BCN' SCOPE = BOTH;
ALTER SYSTEM SET fal_server = 'ORCL_BCN' SCOPE = BOTH;
ALTER SYSTEM SET standby_file_management = 'AUTO' SCOPE = BOTH;
```

**Qué representa:** la configuración de dos miembros: archivado local en la FRA (válido en cualquier rol) y envío asíncrono a `ORCL_BCN` solo cuando esta base de datos sea primaria. `FAL_SERVER` se configura para cuando cambie el rol. Se estudia en detalle en los días 2 y 3.

### 6.3 Retrasos de transporte y aplicación

```sql
-- En la standby
SELECT name, value, time_computed
FROM   v$dataguard_stats
WHERE  name IN ('transport lag', 'apply lag', 'apply finish time');
```

```text
NAME               VALUE                TIME_COMPUTED
------------------ -------------------- --------------------
transport lag      +00 00:00:00         12/23/2026 10:14:02
apply lag          +00 00:00:01         12/23/2026 10:14:02
apply finish time  +00 00:00:00.000     12/23/2026 10:14:02
```

**Interpretación:** la standby ha recibido todo el redo y lo aplica con un segundo de retraso: en un failover, no habría pérdida y la aplicación pendiente sería inmediata.

### 6.4 Procesos de Data Guard en la standby

```sql
SELECT name, role, action, client_role, thread#, sequence#, block#
FROM   v$dataguard_process
ORDER  BY name;
```

```text
NAME  ROLE                    ACTION        CLIENT_ROLE  THREAD# SEQUENCE#  BLOCK#
----- ----------------------- ------------- ------------ ------- --------- -------
MRP0  managed recovery        IDLE          none               0         0       0
PR00  recovery logmerger      APPLYING_LOG  none               1      1452   82211
PR01  recovery apply slave    IDLE          none               0         0       0
rfs   RFS async               IDLE          async              1      1452   82214
```

**Qué representa:** RFS recibe la secuencia 1452 del thread 1 y los procesos de recuperación la aplican (bloque 82211, muy cerca del recibido, 82214): aplicación en tiempo real. Los nombres de roles y acciones pueden variar entre versiones.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Data Guard | PostgreSQL (replicación física + Patroni) |
|---|---|---|
| Unidad replicada | Redo | WAL |
| Envío | NSSn/TTnn → RFS, a standby redo logs | walsender → walreceiver, a `pg_wal` |
| Aplicación | Redo Apply en paralelo (MRP + PRnn) | Proceso startup único (con prefetch) |
| Lectura en standby | Active Data Guard (licencia) | Hot standby (incluido) |
| Standby escribible temporal | Snapshot standby | No nativo (clonar o promover una copia) |
| Resolución de huecos | Automática (ARCn, FAL) | Slots, `wal_keep_size`, `restore_command` |
| Modos de protección | Tres modos integrados | `synchronous_commit` + `synchronous_standby_names` |
| Gestión y failover automático | Broker + Fast-Start Failover (integrado) | Patroni + DCS (externo) |
| Reincorporación de la antigua primaria | Reinstate con Flashback Database | `pg_rewind` |

---

## 8. Enfoque profesional DBA

- **Diseñar la configuración** según RPO/RTO: número y ubicación de standbys, modo de protección, Far Sync si hay distancia.
- **Preparar la primaria** desde el inicio: ARCHIVELOG, FORCE LOGGING, Flashback Database, standby redo logs, password file gestionado.
- **Dimensionar la red** para el pico de redo y la standby como la primaria.
- **Conocer las licencias**: qué está incluido en EE y qué requiere Active Data Guard o Advanced Compression (compresión del transporte).
- **Supervisar** roles, retrasos de transporte y aplicación, errores de destinos y huecos.
- **Practicar** switchover y failover; usar la standby para validar backups y parches (Standby-First).
- **Usar el Broker** en producción para simplificar la gestión y habilitar Fast-Start Failover (semana 48).
- **Combinar** Data Guard con RMAN (backups, que pueden hacerse en la standby) y Flashback.

---

## 9. Consideraciones técnicas

- **Data Guard requiere Enterprise Edition**; Standard Edition no lo incluye.
- **Abrir la standby mientras aplica** requiere Active Data Guard.
- **Sin FORCE LOGGING**, las operaciones NOLOGGING dejan bloques inutilizables en la standby.
- **Sin standby redo logs**, no hay aplicación en tiempo real ni transporte síncrono adecuado.
- **`STANDBY_FILE_MANAGEMENT=MANUAL`** obliga a crear manualmente en la standby los datafiles nuevos.
- **La red** limita el modo de protección: SYNC a larga distancia penaliza cada commit.
- **Multitenant**: la configuración es del CDB completo.
- **Las vistas** de procesos cambiaron (`V$MANAGED_STANDBY` → `V$DATAGUARD_PROCESS`).

---

## 10. Resumen conceptual

- **Data Guard** mantiene **standbys** sincronizadas con la **primaria** transmitiendo y aplicando **redo**; incluido en Enterprise Edition.
- Tipos de standby: **física** (Redo Apply), **lógica** (SQL Apply), **snapshot** (temporalmente escribible) e instancias **Far Sync**.
- Primaria y standby física comparten **DB_NAME y DBID** y se distinguen por **`DB_UNIQUE_NAME`**.
- Servicios: **Redo Transport** (SYNC/ASYNC, resolución de huecos), **Apply** (en tiempo real con standby redo logs) y **Role Transitions** (switchover, failover).
- Procesos: **LGWR, NSSn, TTnn, ARCn** (primaria); **RFS, MRP0, PRnn** (standby).
- **Modos de protección**: Maximum Performance, Availability y Protection.
- **Active Data Guard** (licencia) añade lectura con aplicación, reparación automática de bloques, Far Sync y más.
- Gestión con SQL*Plus o con el **Broker** (semana 48).

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
- [Oracle Data Guard Broker 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Maximum Availability Architecture (MAA)](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [Oracle Database 19c Reference — V$DATAGUARD_STATS, V$DATAGUARD_PROCESS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c Licensing Information User Manual (Active Data Guard)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
