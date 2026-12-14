# Semana 48 · Día 2 — Alta disponibilidad empresarial: Broker

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Oracle Data Guard Broker
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

El **Data Guard Broker** es un marco de gestión **distribuido** integrado en Oracle Database que centraliza la **creación, configuración, supervisión y operación** de una configuración Data Guard. En lugar de mantener a mano parámetros `LOG_ARCHIVE_DEST_n`, estados de aplicación y sentencias de cambio de rol en cada base de datos, el DBA define la configuración **una vez** y el Broker la aplica y mantiene coherente en todos los miembros.

Se usa mediante la línea de comandos **DGMGRL** o mediante **Oracle Enterprise Manager**.

### 1.2 Propósito

- **Simplificar** la gestión: una configuración lógica en lugar de decenas de parámetros dispersos.
- **Automatizar** transiciones de rol: switchover, failover y **reinstate** con un comando.
- **Habilitar Fast-Start Failover** (día 3), que requiere el Broker.
- **Supervisar** el estado de la configuración y detectar inconsistencias.
- **Gestionar** los modos de protección, las rutas de redo y las propiedades de cada miembro.

### 1.3 Importancia y contexto

La semana 47 configuró Data Guard con SQL para entender sus mecanismos. En producción, la práctica recomendada por Oracle (MAA) es gestionar Data Guard **con el Broker**: reduce errores humanos, coordina las transiciones de rol y es un requisito para el failover automático. Una vez habilitado, el Broker es el "dueño" de la configuración: modificar los parámetros manualmente provoca inconsistencias.

---

## 2. Fundamentos y conceptos

### 2.1 Objetos del Broker

| Objeto | Descripción |
|---|---|
| **Configuración** | Conjunto lógico de la primaria y sus standbys (y Far Sync, Recovery Appliance) gestionado como una unidad |
| **Miembro** | Cada base de datos (primaria, standby física/lógica/snapshot), Far Sync o Recovery Appliance de la configuración |
| **Instancia** | Instancias de cada miembro (varias en RAC) |
| **Propiedades** | Atributos configurables de la configuración y de cada miembro (`LogXptMode`, `DelayMins`, `RedoRoutes`, `FastStartFailoverThreshold`...) |
| **Estados** | Estado operativo de cada miembro: `TRANSPORT-ON`/`TRANSPORT-OFF` (primaria), `APPLY-ON`/`APPLY-OFF` (standby) |

### 2.2 Componentes

| Componente | Función |
|---|---|
| **DMON** (*Data Guard Monitor*) | Proceso de fondo en cada instancia de cada miembro; ejecuta las órdenes del Broker y se comunica con los DMON de los demás miembros |
| **Archivos de configuración del Broker** | Dos archivos binarios por miembro (`DG_BROKER_CONFIG_FILE1`, `DG_BROKER_CONFIG_FILE2`) con la definición de la configuración, sincronizados entre miembros |
| **DGMGRL** | Cliente de línea de comandos |
| **Enterprise Manager** | Interfaz gráfica |
| **Observer** | Proceso cliente (DGMGRL) que supervisa la configuración para Fast-Start Failover (día 3) |

### 2.3 Parámetros necesarios

| Parámetro | Valor |
|---|---|
| `DG_BROKER_START` | `TRUE` en todos los miembros (arranca DMON) |
| `DG_BROKER_CONFIG_FILE1`, `DG_BROKER_CONFIG_FILE2` | Ubicación de los archivos de configuración (en RAC, en almacenamiento compartido, por ejemplo ASM) |
| Registro de servicios | El Broker necesita poder conectarse a cada instancia, incluso detenida o en NOMOUNT, para reiniciarla durante transiciones de rol: tradicionalmente mediante un servicio estático `<db_unique_name>_DGMGRL` en el listener; en versiones recientes y con Oracle Clusterware/Restart puede no ser necesario (consultar la documentación de la versión) |

### 2.4 El Broker como fuente de verdad

Una vez habilitada la configuración:

- El Broker **genera y gestiona** los parámetros de Data Guard (`LOG_ARCHIVE_DEST_n`, `LOG_ARCHIVE_CONFIG`, `FAL_SERVER`, estados de aplicación...).
- Los cambios deben hacerse **a través del Broker** (`EDIT ... SET PROPERTY`, `EDIT ... SET STATE`); si se modifican con `ALTER SYSTEM`, el Broker detecta **propiedades inconsistentes** y puede sobrescribirlas.
- Desde 19c, muchas propiedades del Broker que correspondían a parámetros de inicialización se gestionan directamente como parámetros (`EDIT DATABASE ... SET PARAMETER`), y algunas propiedades antiguas están desaprobadas; consultar la documentación de la versión.

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura

```text
         DGMGRL / Enterprise Manager
                    │  conexión Oracle Net a cualquier miembro
                    ▼
┌───────────── Primaria ORCL_MAD ─────────────┐      ┌──────── Standby ORCL_BCN ───────┐
│ DMON  ◄────────── comunicación DMON ────────┼──────► DMON                             │
│  │                                          │      │  │                               │
│  ├─ dr1ORCL_MAD.dat / dr2ORCL_MAD.dat       │      │  ├─ dr1ORCL_BCN.dat / dr2...     │
│  └─ gestiona LOG_ARCHIVE_DEST_n, estados    │      │  └─ gestiona apply, FAL, etc.    │
└─────────────────────────────────────────────┘      └─────────────────────────────────┘
                         ▲                                   ▲
                         └────────── Observer (FSFO) ────────┘
```

- Basta conectarse a **un** miembro: su DMON coordina con los demás.
- Los archivos de configuración se mantienen **sincronizados** en todos los miembros; existen dos copias por miembro para alternar actualizaciones de forma segura.

### 3.2 Propiedades frecuentes

| Propiedad | Ámbito | Función |
|---|---|---|
| `LogXptMode` | Miembro | Modo de transporte hacia el miembro: `SYNC`, `ASYNC`, `FASTSYNC` (SYNC + NOAFFIRM) |
| `RedoRoutes` | Miembro | Rutas de redo por rol (cascada, Far Sync) |
| `DelayMins` | Standby | Retraso de aplicación |
| `ApplyParallel` / `ApplyInstances` | Standby | Paralelismo y Multi-Instance Redo Apply |
| `NetTimeout`, `ReopenSecs`, `MaxFailure` | Miembro | Atributos del destino de transporte |
| `StaticConnectIdentifier` / `DGConnectIdentifier` | Miembro | Identificadores de conexión usados por el Broker |
| `ApplyLagThreshold`, `TransportLagThreshold`, `TransportDisconnectedThreshold` | Standby | Umbrales de aviso de retraso (día 5) |
| `FastStartFailoverTarget` | Miembro | Standby objetivo de FSFO |
| `FastStartFailoverThreshold`, `FastStartFailoverLagLimit`, `FastStartFailoverAutoReinstate`, `FastStartFailoverPmyShutdown`, `ObserverOverride`, `ObserverReconnect` | Configuración | Comportamiento de FSFO (día 3) |
| `CommunicationTimeout` | Configuración | Tiempo de espera de la comunicación entre DMON |

### 3.3 Comandos principales de DGMGRL

| Comando | Función |
|---|---|
| `CREATE CONFIGURATION ... AS PRIMARY DATABASE IS ... CONNECT IDENTIFIER IS ...` | Crear la configuración con la primaria |
| `ADD DATABASE ... AS CONNECT IDENTIFIER IS ...` | Añadir una standby |
| `ADD FAR_SYNC ...` | Añadir una instancia Far Sync |
| `ENABLE CONFIGURATION` / `DISABLE CONFIGURATION` | Activar/desactivar la gestión del Broker |
| `SHOW CONFIGURATION [VERBOSE]` | Estado global |
| `SHOW DATABASE [VERBOSE] nombre` | Estado y propiedades de un miembro |
| `VALIDATE DATABASE nombre` (12c+) | Comprobación exhaustiva de preparación para cambios de rol |
| `VALIDATE NETWORK CONFIGURATION FOR ALL` (versiones recientes) | Comprobación de la conectividad entre miembros |
| `EDIT DATABASE nombre SET PROPERTY prop = valor` | Modificar propiedades |
| `EDIT DATABASE nombre SET STATE = 'APPLY-OFF' \| 'APPLY-ON' \| 'TRANSPORT-OFF' \| 'TRANSPORT-ON'` | Detener/reanudar aplicación o transporte |
| `EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability` | Cambiar el modo de protección (día 4) |
| `SWITCHOVER TO nombre` | Switchover |
| `FAILOVER TO nombre [IMMEDIATE]` | Failover (completo o inmediato) |
| `REINSTATE DATABASE nombre` | Reincorporar la antigua primaria tras un failover |
| `CONVERT DATABASE nombre TO SNAPSHOT STANDBY \| PHYSICAL STANDBY` | Snapshot standby |
| `ENABLE FAST_START FAILOVER` / `START OBSERVER` / `SHOW FAST_START FAILOVER` | FSFO (día 3) |
| `SHOW DATABASE nombre StatusReport`, `InconsistentProperties`, `LogXptStatus` | Diagnóstico |

---

## 4. Funcionamiento interno

### 4.1 Creación de una configuración

1. Las bases de datos (primaria y standby) ya existen y la standby recibe/aplica redo, o al menos está creada (S47D2).
2. `DG_BROKER_START=TRUE` y archivos de configuración en todos los miembros.
3. Conectado con DGMGRL a la primaria: `CREATE CONFIGURATION`.
4. `ADD DATABASE` para cada standby.
5. `ENABLE CONFIGURATION`: el Broker comprueba los miembros, **configura** los destinos de transporte y los estados de aplicación según las propiedades, y empieza a supervisar.

Si los parámetros `LOG_ARCHIVE_DEST_n` ya existían, el Broker los toma o los reemplaza por los suyos (en algunas versiones hay que eliminarlos previamente para evitar conflictos; consultar la documentación).

### 4.2 Switchover con el Broker

`SWITCHOVER TO 'ORCL_BCN'` realiza, de forma coordinada:

1. Comprobaciones de preparación (como `VALIDATE`).
2. Conversión de la primaria en standby (end-of-redo, cierre de sesiones).
3. Conversión de la standby en primaria y su apertura.
4. **Reinicio** de la antigua primaria como standby (por eso necesita poder conectarse a instancias detenidas: servicio estático o Clusterware).
5. Activación del transporte y de la aplicación según los nuevos roles.
6. Gestión de los servicios basados en rol (con Clusterware/Restart).

Todo con un comando y con mensajes de progreso; si algo falla, el Broker informa del estado y de los pasos para completar o revertir.

### 4.3 Failover con el Broker

| Tipo | Comportamiento |
|---|---|
| `FAILOVER TO 'ORCL_BCN'` (completo) | Aplica **todo** el redo recibido antes de convertir la standby en primaria: pérdida mínima posible; las demás standbys pueden seguir a la nueva primaria |
| `FAILOVER TO 'ORCL_BCN' IMMEDIATE` | No aplica el redo pendiente: más rápido, **más pérdida**; las demás standbys pueden quedar inhabilitadas; solo cuando el completo no es posible |

Tras el failover, la antigua primaria queda **deshabilitada** (*disabled*) en la configuración; con Flashback Database, `REINSTATE DATABASE` la convierte en standby de la nueva primaria.

### 4.4 Supervisión continua

DMON supervisa periódicamente cada miembro y registra **advertencias** (`WARNING`) o **errores** (`ERROR`) en el estado de la configuración, por ejemplo:

- Destino de transporte con errores.
- Retrasos por encima de los umbrales configurados.
- Propiedades inconsistentes con los parámetros reales.
- Standby que no aplica (`APPLY-OFF` inesperado, MRP caído).
- Problemas de FSFO (observer desconectado, objetivo no sincronizado).

El **log del Broker** (`drc<SID>.log` en el directorio de trazas) y el alert log complementan el diagnóstico.

---

## 5. Conceptos técnicos importantes

### 5.1 `VALIDATE DATABASE`

Comprobación exhaustiva de un miembro, que informa de:

- Si está preparado para switchover y failover.
- Configuración de standby redo logs (en ambos lados) y su tamaño.
- Retraso de transporte y aplicación.
- Configuración de Flashback Database.
- Parámetros relevantes, tempfiles, estado de los datafiles.
- En RAC, estado de las instancias.

Debe ejecutarse antes de cualquier transición de rol planificada y periódicamente como parte de la supervisión.

### 5.2 Coherencia entre Broker y parámetros

| Situación | Consecuencia | Corrección |
|---|---|---|
| Se cambia un `LOG_ARCHIVE_DEST_n` con `ALTER SYSTEM` | `InconsistentProperties`/advertencia; el Broker puede restablecer su valor | Hacer el cambio con `EDIT ... SET PROPERTY` |
| Se detiene MRP con SQL | El Broker detecta estado inconsistente con `APPLY-ON` | Usar `SET STATE='APPLY-OFF'` |
| Archivos de configuración del Broker dañados o desincronizados | Errores al mostrar o modificar la configuración | Recrear la configuración o restaurar los archivos (son parte de lo que conviene respaldar) |

### 5.3 Seguridad

- DGMGRL se conecta con un usuario con privilegio `SYSDG` (12c+, mínimo privilegio para Data Guard) o `SYSDBA`.
- Los identificadores de conexión y el password file deben estar coherentes en todos los miembros.
- El observer necesita credenciales (habitualmente en un **wallet** para no exponer contraseñas).

### 5.4 Broker y Enterprise Manager

Enterprise Manager usa el Broker por debajo: asistentes para crear standbys, añadirlos a la configuración, hacer switchover/failover y configurar FSFO, además de gráficos de retraso y alertas. La CLI (DGMGRL) es imprescindible para automatización, scripts y diagnóstico.

---

## 6. Ejemplos ilustrativos

### 6.1 Habilitar el Broker

```sql
-- En ambos miembros (en RAC, archivos en almacenamiento compartido)
ALTER SYSTEM SET dg_broker_config_file1 = '+DATA/ORCL_MAD/dr1ORCL_MAD.dat' SCOPE = BOTH;
ALTER SYSTEM SET dg_broker_config_file2 = '+RECO/ORCL_MAD/dr2ORCL_MAD.dat' SCOPE = BOTH;
ALTER SYSTEM SET dg_broker_start = TRUE SCOPE = BOTH;
```

**Qué representa:** arranque de DMON y ubicación de los dos archivos de configuración del Broker (en la standby, con sus rutas propias).

### 6.2 Crear la configuración

```text
$ dgmgrl sys@ORCL_MAD
DGMGRL> CREATE CONFIGURATION dg_erp AS
          PRIMARY DATABASE IS ORCL_MAD
          CONNECT IDENTIFIER IS ORCL_MAD;
Configuration "dg_erp" created with primary database "ORCL_MAD"

DGMGRL> ADD DATABASE ORCL_BCN AS CONNECT IDENTIFIER IS ORCL_BCN MAINTAINED AS PHYSICAL;
Database "ORCL_BCN" added

DGMGRL> ENABLE CONFIGURATION;
Enabled.
```

**Qué representa:** a partir de aquí, el Broker gestiona el transporte de `ORCL_MAD` a `ORCL_BCN` y la aplicación en `ORCL_BCN`.

### 6.3 Estado de la configuración

```text
DGMGRL> SHOW CONFIGURATION;

Configuration - dg_erp

  Protection Mode: MaxPerformance
  Members:
  ORCL_MAD - Primary database
    ORCL_BCN - Physical standby database

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 41 seconds ago)
```

```text
DGMGRL> SHOW DATABASE ORCL_BCN;

Database - ORCL_BCN

  Role:               PHYSICAL STANDBY
  Intended State:     APPLY-ON
  Transport Lag:      0 seconds (computed 1 second ago)
  Apply Lag:          0 seconds (computed 1 second ago)
  Average Apply Rate: 38.20 MByte/s
  Real Time Query:    ON
  Instance(s):
    ORCL

Database Status:
SUCCESS
```

**Interpretación:** la configuración está sana (`SUCCESS`), en Maximum Performance, sin FSFO; la standby aplica en tiempo real, sin retraso, y con consultas en tiempo real (Active Data Guard).

### 6.4 Validar antes de un switchover

```text
DGMGRL> VALIDATE DATABASE ORCL_BCN;

  Database Role:     Physical standby database
  Primary Database:  ORCL_MAD

  Ready for Switchover:  Yes
  Ready for Failover:    Yes (Primary Running)

  Flashback Database Status:
    ORCL_MAD:  On
    ORCL_BCN:  On

  Managed by Clusterware:
    ORCL_MAD:  YES
    ORCL_BCN:  YES

  Standby Apply-Related Information:
    Apply State:      Running
    Apply Lag:        0 seconds (computed 1 second ago)
    Apply Delay:      0 minutes
```

**Qué representa:** la standby está preparada para switchover y failover, con Flashback activado en ambos lados (necesario para reinstate) y gestionada por Clusterware (los reinicios de instancias durante el switchover se coordinan con él). La salida real incluye más secciones (redo logs, transporte, parámetros).

### 6.5 Switchover y reinstate

```text
DGMGRL> SWITCHOVER TO ORCL_BCN;
Performing switchover NOW, please wait...
Operation requires a connection to database "ORCL_BCN"
Connecting ...
Connected to "ORCL_BCN"
Connected as SYSDG.
New primary database "ORCL_BCN" is opening...
Oracle Clusterware is restarting database "ORCL_MAD" ...
Connected to "ORCL_MAD"
Switchover succeeded, new primary is "ORCL_BCN"
```

```text
-- Tras un failover (no planificado), cuando la antigua primaria vuelve:
DGMGRL> REINSTATE DATABASE ORCL_MAD;
Reinstating database "ORCL_MAD", please wait...
Reinstatement of database "ORCL_MAD" succeeded
```

**Qué representa:** un solo comando para todo el switchover (S47D5) y otro para el reinstate (flashback + conversión en standby + reanudación de la aplicación).

### 6.6 Modificar propiedades y estados

```text
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY LogXptMode = 'SYNC';
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY ApplyLagThreshold = 60;
DGMGRL> EDIT DATABASE ORCL_BCN SET STATE = 'APPLY-OFF';   -- detener la aplicación (mantenimiento)
DGMGRL> EDIT DATABASE ORCL_BCN SET STATE = 'APPLY-ON';
```

**Qué representa:** cambiar el modo de transporte, fijar un umbral de aviso de retraso de aplicación (60 s) y pausar/reanudar la aplicación, todo a través del Broker para mantener la coherencia.

### 6.7 Detectar inconsistencias

```text
DGMGRL> SHOW DATABASE ORCL_MAD InconsistentProperties;
INCONSISTENT PROPERTIES
   INSTANCE_NAME        PROPERTY_NAME         MEMORY_VALUE         SPFILE_VALUE         BROKER_VALUE
            ORCL           LogXptMode                 ASYNC                 ASYNC                 SYNC
```

**Interpretación:** alguien cambió el modo de transporte fuera del Broker; los valores en memoria y spfile no coinciden con lo que el Broker espera. Se corrige reafirmando el valor con `EDIT ... SET PROPERTY`. (La salida y las propiedades disponibles dependen de la versión.)

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Data Guard Broker | PostgreSQL + Patroni |
|---|---|---|
| Naturaleza | Integrado en la base de datos (DMON) | Agente externo (Python) |
| Configuración centralizada | Archivos de configuración del Broker sincronizados entre miembros | Configuración dinámica en el DCS (etcd) |
| CLI | DGMGRL | `patronictl` |
| Validación previa | `VALIDATE DATABASE` | `patronictl list`, comprobaciones de la API |
| Switchover / failover | `SWITCHOVER TO`, `FAILOVER TO` | `patronictl switchover`, `failover` |
| Reincorporación | `REINSTATE DATABASE` (Flashback) | `pg_rewind` automático |
| Failover automático | Fast-Start Failover + Observer | Nativo en Patroni (consenso en el DCS) |
| Gestión de parámetros | Propiedades del Broker (o parámetros vía Broker en 19c+) | `patronictl edit-config` |

---

## 8. Enfoque profesional DBA

- **Gestionar Data Guard con el Broker** en producción y prohibir cambios manuales de parámetros de Data Guard.
- **Preparar** correctamente `DG_BROKER_START`, los archivos de configuración (en almacenamiento compartido en RAC) y la conectividad del Broker (servicios estáticos o Clusterware).
- **Usar `VALIDATE DATABASE`** antes de cada transición y periódicamente.
- **Configurar umbrales** de retraso y alertas basadas en el estado del Broker.
- **Usar `SYSDG`** y wallets para credenciales.
- **Respaldar** los archivos de configuración del Broker como parte de la documentación de la configuración (o documentar cómo recrearla).
- **Practicar** switchover, failover y reinstate con DGMGRL.
- **Revisar el log del Broker** (`drc*.log`) ante cualquier problema.

---

## 9. Consideraciones técnicas

- **Modificar parámetros de Data Guard fuera del Broker** genera inconsistencias.
- **El Broker necesita conectarse a instancias detenidas** para reiniciarlas en las transiciones (servicio estático o Clusterware).
- **Archivos de configuración** en RAC deben estar en almacenamiento compartido y accesible por todas las instancias.
- **`FAILOVER ... IMMEDIATE`** pierde más datos y puede inhabilitar otras standbys.
- **El reinstate** requiere Flashback Database en la antigua primaria.
- **Propiedades y comandos** han cambiado entre versiones (algunas propiedades pasaron a gestionarse como parámetros en 19c).
- **Fast-Start Failover** requiere el Broker.

---

## 10. Resumen conceptual

- El **Data Guard Broker** centraliza la gestión de una configuración Data Guard mediante el proceso **DMON** y los **archivos de configuración del Broker** sincronizados en todos los miembros.
- Se opera con **DGMGRL** o **Enterprise Manager**; una vez habilitado, es la **fuente de verdad** de la configuración.
- Objetos: **configuración**, **miembros**, **propiedades** y **estados** (`APPLY-ON/OFF`, `TRANSPORT-ON/OFF`).
- Comandos clave: **`CREATE CONFIGURATION`**, **`ADD DATABASE`**, **`ENABLE CONFIGURATION`**, **`SHOW CONFIGURATION`**, **`VALIDATE DATABASE`**, **`SWITCHOVER TO`**, **`FAILOVER TO`**, **`REINSTATE DATABASE`**, **`EDIT ... SET PROPERTY/STATE`**.
- Simplifica las transiciones de rol y es **requisito** de Fast-Start Failover.

---

## 11. Referencias y documentación

- [Oracle Data Guard Broker 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Broker — DGMGRL Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Broker — Properties](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Broker 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices — Data Guard Broker](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Database Security Guide — Administrative privileges (SYSDG)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
