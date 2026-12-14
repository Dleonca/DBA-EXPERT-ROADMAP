# Semana 47 · Día 3 — Replicación y alta disponibilidad: Redo transport

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Redo Transport Services (servicios de transporte de redo)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Los **servicios de transporte de redo** (*Redo Transport Services*) son el componente de Data Guard que **envía el redo** generado por la base de datos primaria a sus destinos remotos (standbys, instancias Far Sync, Recovery Appliance), **controla** cómo se confirma esa recepción respecto al commit (síncrono o asíncrono) y **detecta y resuelve huecos** cuando se pierde la continuidad.

### 1.2 Propósito

- Mantener el redo de la primaria **a salvo en otro sitio** tan pronto como sea posible.
- Determinar la **pérdida de datos posible** (RPO) ante un failover.
- Equilibrar protección y **rendimiento** de la primaria (latencia de commit).
- Garantizar la **continuidad** del redo en la standby aun tras interrupciones de red.

### 1.3 Importancia y contexto

El transporte es la mitad "de red" de Data Guard; la aplicación (día 4) es la mitad "de disco y CPU" en la standby. Una configuración puede tener la aplicación perfectamente al día y, aun así, perder datos en un failover si el transporte es asíncrono y la red se retrasa. Comprender los atributos de `LOG_ARCHIVE_DEST_n`, los procesos de transporte y la resolución de huecos es imprescindible para elegir y operar los modos de protección (semana 48).

---

## 2. Fundamentos y conceptos

### 2.1 Destinos de transporte

Cada destino se configura con un parámetro **`LOG_ARCHIVE_DEST_n`** (n = 1…31). Un destino remoto usa el atributo **`SERVICE=`** con un nombre de servicio Oracle Net.

| Atributo | Función |
|---|---|
| **`SERVICE=nombre`** | Destino remoto (alias de `tnsnames.ora` o descriptor) |
| **`LOCATION=ruta`** | Destino local (archivado en disco/FRA) |
| **`SYNC` / `ASYNC`** | Transporte síncrono o asíncrono |
| **`AFFIRM` / `NOAFFIRM`** | Con SYNC: confirmar tras escribir el redo en el **disco** de la standby (AFFIRM) o tras **recibirlo** en memoria (NOAFFIRM, *Fast Sync*, 12c+) |
| **`DB_UNIQUE_NAME=`** | Miembro de destino (debe estar en `LOG_ARCHIVE_CONFIG`) |
| **`VALID_FOR=(tipo_log, rol)`** | Cuándo está activo el destino: tipo de log (`ONLINE_LOGFILES`, `STANDBY_LOGFILES`, `ALL_LOGFILES`) y rol de la base de datos (`PRIMARY_ROLE`, `STANDBY_ROLE`, `ALL_ROLES`) |
| **`NET_TIMEOUT=s`** | Con SYNC: segundos que la primaria espera respuesta antes de considerar fallido el destino |
| **`REOPEN=s`** | Tiempo antes de reintentar un destino que falló |
| **`MAX_FAILURE=n`** | Reintentos antes de desistir de un destino |
| **`ALTERNATE=`** | Destino alternativo si el principal falla |
| **`DELAY=min`** | Retraso en la **aplicación** en la standby (el redo se envía inmediatamente) |
| **`COMPRESSION=ENABLE`** | Comprimir el redo transmitido (requiere **Advanced Compression Option**) |
| **`MANDATORY` / `OPTIONAL`** | Si el archivado en el destino es obligatorio |
| **`GROUP`, `PRIORITY`** (12.2+) | Grupos de destinos con prioridad y conmutación automática |

`LOG_ARCHIVE_DEST_STATE_n` (`ENABLE`, `DEFER`, `ALTERNATE`) habilita o difiere cada destino.

### 2.2 SYNC frente a ASYNC

| | SYNC | ASYNC |
|---|---|---|
| ¿Espera el commit a la standby? | **Sí** | No |
| Pérdida de datos posible | Ninguna (si la standby síncrona confirma) | El redo no enviado/recibido |
| Impacto en la primaria | Latencia de red + escritura en la standby (con AFFIRM) en cada commit | Mínimo |
| Distancia adecuada | Corta (baja latencia) | Cualquiera |
| Modos de protección | Maximum Availability, Maximum Protection | Maximum Performance |

### 2.3 AFFIRM frente a NOAFFIRM con SYNC

| Combinación | La standby confirma cuando... | Protección |
|---|---|---|
| `SYNC AFFIRM` | El redo está escrito **en los standby redo logs (disco)** | Pérdida cero incluso si la standby cae justo después |
| `SYNC NOAFFIRM` (*Fast Sync*) | El redo se ha **recibido en memoria** en la standby (antes de escribirlo) | Pérdida cero salvo fallo **simultáneo** de primaria y standby antes de que la standby escriba; menor latencia |
| `ASYNC` (NOAFFIRM implícito) | La primaria no espera | Posible pérdida |

### 2.4 Huecos de redo (*gaps*)

Un **hueco** es una secuencia de redo que la standby **no ha recibido** (por ejemplo, porque la red estuvo caída o la standby parada mientras la primaria seguía generando y archivando logs). Mientras exista un hueco, la standby **no puede aplicar** el redo posterior.

Mecanismos de resolución:

| Mecanismo | Funcionamiento |
|---|---|
| **Detección por la primaria** | Al restablecerse el contacto, la primaria (su ARCn) detecta los logs que faltan y los envía |
| **FAL** (*Fetch Archive Log*) | La standby, al detectar un hueco durante la aplicación, solicita los archived logs al servidor indicado en **`FAL_SERVER`** (la primaria u otra standby) |
| **Manual** | Copiar los archived logs a la standby y registrarlos (`ALTER DATABASE REGISTER LOGFILE` o RMAN `CATALOG`) |
| **Incremental desde la primaria** | Si los logs ya no existen: `RECOVER STANDBY DATABASE FROM SERVICE` (18c+) aplica un incremental desde la primaria y salta el hueco (día 4) |

---

## 3. Arquitectura y componentes

### 3.1 Procesos de transporte

```text
PRIMARIA                                              STANDBY
┌─────────────────────────────────┐                ┌──────────────────────────────┐
│ LGWR ── escribe online redo     │                │                              │
│   │                             │                │                              │
│   ├─ SYNC:  NSSn  ──────────────┼── Oracle Net ──► RFS (sync) ─► SRL            │
│   │         (LGWR espera la     │                │      └── confirma (AFFIRM:   │
│   │          confirmación)      │◄───────────────┤          tras escribir SRL)  │
│   │                             │                │                              │
│   └─ ASYNC: TTnn  ──────────────┼── Oracle Net ──► RFS (async) ─► SRL           │
│             (lee del log buffer │                │                              │
│              o del online log)  │                │ ARCn: archiva SRL llenos     │
│                                 │                │                              │
│ ARCn: archivado local;          │── archived ───►│ RFS (gap) ─► archived logs   │
│       resolución de huecos      │   logs         │                              │
└─────────────────────────────────┘                └──────────────────────────────┘
```

| Proceso | Ubicación | Papel |
|---|---|---|
| **LGWR** | Primaria | Escribe el redo localmente; en SYNC, el commit espera a que NSSn obtenga la confirmación |
| **NSSn** (*Network Server SYNC*) | Primaria | Envía el redo de forma síncrona |
| **TTnn** (*Redo Transport Slave*) | Primaria | Envía el redo de forma asíncrona, leyendo del redo log buffer (si aún está) o de los online redo logs |
| **ARCn** | Primaria | Archiva localmente; envía archived logs para resolver huecos; *ping* de destinos |
| **RFS** (*Remote File Server*) | Standby | Recibe el redo y lo escribe en los standby redo logs (o como archived log en la resolución de huecos) |
| **ARCn** | Standby | Archiva los SRL llenos en la standby |

(Los nombres de procesos han cambiado entre versiones: en versiones anteriores a 12c existían LNSn; consultar `V$DATAGUARD_PROCESS` en la versión en uso.)

### 3.2 Standby redo logs en el transporte

- RFS escribe el redo recibido en un **standby redo log** disponible (del mismo tamaño o mayor que el online redo log de origen).
- Cuando la primaria cambia de log, la standby **archiva** el SRL lleno y empieza a usar otro.
- Si no hay SRLs disponibles (todos pendientes de archivar o de tamaño insuficiente), RFS escribe directamente archived logs y se pierde la aplicación en tiempo real; el alert log de la standby avisa.

### 3.3 Red

| Aspecto | Consideración |
|---|---|
| **Ancho de banda** | Debe superar la **tasa de generación de redo en el pico** (no la media); si no, el transporte se retrasa (ASYNC) o los commits se ralentizan (SYNC) |
| **Latencia** | Determina el coste por commit en SYNC; MAA recomienda SYNC solo con latencias bajas (del orden de unos pocos ms de ida y vuelta) |
| **Parámetros de red** | Tamaño de buffers TCP (`SEND_BUF_SIZE`, `RECV_BUF_SIZE`), `SDU` en Oracle Net para enlaces con mucha latencia |
| **Compresión** | `COMPRESSION=ENABLE` reduce el ancho de banda a costa de CPU (licencia Advanced Compression) |
| **Cifrado** | Cifrado nativo de Oracle Net (`SQLNET.ENCRYPTION_*`) o TLS, para proteger los datos en tránsito |
| **Red dedicada** | Separar el tráfico de Data Guard del de clientes cuando el volumen es alto |

### 3.4 Far Sync

Una instancia **Far Sync** (Active Data Guard) resuelve el dilema distancia/protección:

```text
Primaria (Madrid) ── SYNC (baja latencia, 1 ms) ──► Far Sync (Madrid, otro CPD)
                                                         │
                                                         └── ASYNC (larga distancia) ──► Standby (Lisboa)
```

- La primaria envía síncronamente a la Far Sync cercana (pérdida cero) sin pagar la latencia de la distancia.
- La Far Sync reenvía de forma asíncrona a la standby remota.
- Ante un desastre en Madrid que destruya la primaria pero no la Far Sync, la standby remota puede recibir de la Far Sync el redo pendiente y hacer failover sin pérdida.

---

## 4. Funcionamiento interno

### 4.1 Transporte síncrono paso a paso

1. Una sesión hace `COMMIT`; LGWR escribe el redo en el online redo log local.
2. En paralelo, NSSn envía ese redo a la standby.
3. RFS lo recibe; con `AFFIRM`, lo escribe en el SRL y confirma; con `NOAFFIRM`, confirma al recibirlo.
4. Cuando LGWR ha terminado su escritura local **y** NSSn ha recibido la confirmación, se completa el commit.
5. Si la standby no responde en `NET_TIMEOUT` segundos, la primaria marca el destino como fallido y, según el modo de protección:
   - **Maximum Availability:** continúa sin esperar a ese destino (el commit se completa); el destino queda en "resolución de huecos" hasta que vuelva.
   - **Maximum Protection:** si no queda ningún destino síncrono disponible, **la primaria se detiene** para no confirmar sin protección.

### 4.2 Transporte asíncrono paso a paso

1. LGWR escribe el redo localmente; el commit se completa.
2. TTnn lee el redo (del log buffer o, si ya no está, del online redo log) y lo envía a RFS.
3. RFS lo escribe en el SRL.
4. Si la red no da abasto, TTnn se retrasa respecto a LGWR: aumenta el **transport lag** y, con él, la pérdida potencial.

### 4.3 Interrupción y recuperación del transporte

1. La red se corta: el destino pasa a estado de error (`V$ARCHIVE_DEST_STATUS.STATUS = 'ERROR'`); la primaria sigue funcionando (salvo Maximum Protection) y archivando localmente.
2. La primaria reintenta según `REOPEN`.
3. Al restablecerse la red:
   - El transporte de redo actual se reanuda.
   - Los archived logs generados durante la interrupción (el hueco) se envían mediante ARCn y/o FAL.
4. La standby aplica el hueco y alcanza al flujo actual.

La política de borrado de archived logs en la primaria debe impedir que se eliminen logs aún no enviados/aplicados en las standbys (`CONFIGURE ARCHIVELOG DELETION POLICY TO APPLIED ON ALL STANDBY` o `SHIPPED TO ALL STANDBY`, S42D4).

### 4.4 `VALID_FOR` y cambios de rol

Configurar los destinos con `VALID_FOR` adecuado permite que **la misma configuración** funcione en ambos roles:

| Destino | `VALID_FOR` | Efecto |
|---|---|---|
| Archivado local | `(ALL_LOGFILES, ALL_ROLES)` | Siempre archiva localmente (online redo en primaria, SRL en standby) |
| Envío a la otra base de datos | `(ONLINE_LOGFILES, PRIMARY_ROLE)` | Solo envía redo cuando esta base de datos es la primaria |

Tras un switchover, la nueva primaria activa automáticamente su destino remoto y la nueva standby lo desactiva, sin cambiar parámetros.

---

## 5. Conceptos técnicos importantes

### 5.1 Dimensionamiento

| Dato | Cómo obtenerlo |
|---|---|
| Tasa de redo media y en pico | AWR: `Redo size per second`; `V$ARCHIVED_LOG` por hora; `DBA_HIST_SYSMETRIC_SUMMARY` (métrica *Redo Generated Per Sec*) |
| Ancho de banda necesario | Pico de redo × (1 + margen) / (1 − sobrecarga del protocolo); con compresión, dividir por la tasa de compresión medida |
| Latencia | Medida de ida y vuelta entre sitios (y su variabilidad) |
| Impacto de SYNC | Comparar el evento de espera de commit con y sin SYNC en pruebas |

### 5.2 Eventos de espera relacionados

| Evento | Significado |
|---|---|
| `log file sync` | Espera del commit; en SYNC incluye la espera de la standby |
| `SYNC Remote Write` | Tiempo de escritura síncrona remota (en la primaria) |
| `Redo Transport MISC`, `Redo Transport Open`, `Redo Transport Close` | Operaciones del transporte |
| `LGWR wait for redo copy` y relacionados | Contención en la generación de redo |

En la primaria, `log file sync` con SYNC ≈ escritura local + red + escritura remota (con AFFIRM).

### 5.3 Supervisión

| Indicador | Vista |
|---|---|
| Estado y errores de cada destino | `V$ARCHIVE_DEST_STATUS` (`STATUS`, `ERROR`, `GAP_STATUS`), `V$ARCHIVE_DEST` |
| Retraso de transporte | `V$DATAGUARD_STATS` (`transport lag`) en la standby |
| Huecos | `V$ARCHIVE_GAP` en la standby; `GAP_STATUS` en la primaria |
| Procesos | `V$DATAGUARD_PROCESS` |
| Mensajes | `V$DATAGUARD_STATUS`, alert log |
| Redo recibido | `V$ARCHIVED_LOG` en la standby (`REGISTRAR = 'RFS'`) |

### 5.4 Destinos múltiples y grupos

- Una primaria puede enviar a varias standbys con atributos distintos (por ejemplo, SYNC a la local y ASYNC a la remota).
- Con **grupos de destinos** y prioridades (12.2+), si el destino preferente falla, el redo se envía automáticamente a otro del mismo grupo (útil con varias Far Sync).
- **Cascada:** una standby puede reenviar el redo a otras (`VALID_FOR=(STANDBY_LOGFILES,STANDBY_ROLE)` en la standby intermedia).

---

## 6. Ejemplos ilustrativos

### 6.1 Destino síncrono local y asíncrono remoto

```sql
-- Primaria ORCL_MAD
ALTER SYSTEM SET log_archive_config = 'DG_CONFIG=(ORCL_MAD,ORCL_MAD2,ORCL_LIS)' SCOPE = BOTH;

-- Standby en otro CPD de la misma ciudad: síncrona
ALTER SYSTEM SET log_archive_dest_2 =
  'SERVICE=ORCL_MAD2 SYNC AFFIRM NET_TIMEOUT=10 REOPEN=15
   VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_MAD2' SCOPE = BOTH;

-- Standby remota en otra región: asíncrona
ALTER SYSTEM SET log_archive_dest_3 =
  'SERVICE=ORCL_LIS ASYNC NOAFFIRM REOPEN=30
   VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_LIS' SCOPE = BOTH;
```

**Qué representa:** pérdida cero frente a la caída de la primaria (protegida por la standby síncrona cercana) y protección ante desastres regionales (standby remota asíncrona). Si la standby síncrona no responde en 10 s, el destino se marca fallido.

### 6.2 Estado de los destinos

```sql
SELECT dest_id, dest_name, status, type, database_mode, recovery_mode,
       protection_mode, synchronization_status, synchronized, gap_status, error
FROM   v$archive_dest_status
WHERE  dest_id IN (2, 3);
```

```text
DEST_ID DEST_NAME          STATUS TYPE     DATABASE_MODE   RECOVERY_MODE                 PROTECTION_MODE      SYNCHRONIZATION_STATUS SYNCHRONIZED GAP_STATUS ERROR
------- ------------------ ------ -------- --------------- ----------------------------- -------------------- ---------------------- ------------ ---------- -----
      2 LOG_ARCHIVE_DEST_2 VALID  PHYSICAL MOUNTED-STANDBY MANAGED REAL TIME APPLY       MAXIMUM AVAILABILITY OK                     YES          NO GAP
      3 LOG_ARCHIVE_DEST_3 VALID  PHYSICAL OPEN_READ-ONLY  MANAGED REAL TIME APPLY       MAXIMUM AVAILABILITY CHECK CONFIGURATION    NO           NO GAP
```

**Interpretación:** el destino 2 está sincronizado (`SYNCHRONIZED = YES`); el destino 3, al ser asíncrono, no se considera sincronizado (es lo esperado). Ninguno tiene huecos.

### 6.3 Detectar y resolver un hueco

```sql
-- En la standby
SELECT thread#, low_sequence#, high_sequence# FROM v$archive_gap;
--  THREAD#  LOW_SEQUENCE#  HIGH_SEQUENCE#
--        1           1501            1508
```

```text
-- Alert log de la standby
FAL[client]: Failed to request gap sequence
 GAP - thread 1 sequence 1501-1508
 DBID 2847561930 branch 1150000000
FAL[client]: All defined FAL servers have been attempted.
```

**Interpretación:** faltan las secuencias 1501 a 1508 y FAL no pudo obtenerlas (por ejemplo, porque se borraron de la primaria). Opciones: restaurarlas de un backup de la primaria y registrarlas en la standby, o actualizar la standby con un incremental desde la primaria (día 4).

```sql
-- Si se copian manualmente a la standby:
ALTER DATABASE REGISTER LOGFILE '/arch_restore/1_1501_1150000000.arc';
```

### 6.4 Tasa de redo para dimensionar la red

```sql
SELECT TO_CHAR(begin_time, 'YYYY-MM-DD HH24') AS hora,
       ROUND(MAX(maxval) / 1024 / 1024, 1)   AS redo_pico_mb_s,
       ROUND(AVG(average) / 1024 / 1024, 1)  AS redo_medio_mb_s
FROM   dba_hist_sysmetric_summary
WHERE  metric_name = 'Redo Generated Per Sec'
  AND  begin_time > SYSDATE - 7
GROUP  BY TO_CHAR(begin_time, 'YYYY-MM-DD HH24')
ORDER  BY redo_pico_mb_s DESC
FETCH  FIRST 5 ROWS ONLY;
```

```text
HORA          REDO_PICO_MB_S REDO_MEDIO_MB_S
------------- -------------- ---------------
2026-12-20 02           68.4            41.2
2026-12-21 02           66.9            39.8
2026-12-18 14           22.1             9.7
```

**Interpretación:** los procesos nocturnos generan picos de ~68 MB/s (≈ 550 Mbit/s). Un enlace de 1 Gbit/s es justo para ese pico sin compresión; en esas horas, el transporte asíncrono acumulará retraso si el enlace es menor. Requiere AWR (Diagnostics Pack).

### 6.5 Retraso de transporte

```sql
-- En la standby
SELECT name, value, unit, time_computed
FROM   v$dataguard_stats
WHERE  name = 'transport lag';
--  transport lag  +00 00:00:42  day(2) to second(0) interval  12/23/2026 02:31:10
```

**Interpretación:** durante el pico nocturno, la standby asíncrona va 42 segundos por detrás en la **recepción**: si la primaria se perdiera en ese momento, se perderían hasta 42 s de transacciones. Es el RPO real en ese instante.

### 6.6 Cascada desde una standby

```sql
-- En la standby ORCL_MAD2 (que recibe de la primaria), reenviar a ORCL_LIS
ALTER SYSTEM SET log_archive_dest_3 =
  'SERVICE=ORCL_LIS ASYNC
   VALID_FOR=(STANDBY_LOGFILES,STANDBY_ROLE) DB_UNIQUE_NAME=ORCL_LIS' SCOPE = BOTH;
```

**Qué representa:** la primaria solo envía a `ORCL_MAD2`; esta reenvía el redo recibido a `ORCL_LIS`, ahorrando a la primaria el tráfico hacia la región remota.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Redo Transport | PostgreSQL streaming |
|---|---|---|
| Configuración | `LOG_ARCHIVE_DEST_n` con atributos | `primary_conninfo` en el standby; `synchronous_standby_names` en el primario |
| Síncrono/asíncrono | `SYNC`/`ASYNC` por destino | `synchronous_commit` + `synchronous_standby_names` |
| Nivel de confirmación | `AFFIRM` (disco), `NOAFFIRM` (memoria) | `on` (flush), `remote_write` (escrito sin fsync), `remote_apply` (aplicado) |
| Iniciativa de la conexión | La primaria se conecta a la standby | El standby se conecta al primario |
| Resolución de huecos | Automática (ARCn, FAL) | Slots / `wal_keep_size` / `restore_command` |
| Compresión del transporte | `COMPRESSION=ENABLE` (licencia) | No nativa (`wal_compression` reduce las imágenes completas) |
| Larga distancia con pérdida cero | Far Sync (ADG) | No nativo (standby síncrono cercano + asíncrono lejano en cascada) |

---

## 8. Enfoque profesional DBA

- **Elegir SYNC o ASYNC por destino** según distancia, latencia y RPO; usar Far Sync si se necesita pérdida cero a distancia.
- **Dimensionar la red** con la tasa de redo **en el pico**, y medir la latencia real.
- **Configurar `VALID_FOR`** para que los cambios de rol no requieran modificar parámetros.
- **Ajustar `NET_TIMEOUT` y `REOPEN`** según la tolerancia a fallos de red.
- **Garantizar standby redo logs** adecuados en todos los miembros.
- **Proteger los archived logs** no enviados con la política de borrado de RMAN.
- **Cifrar** el transporte y evaluar la compresión (con su licencia).
- **Supervisar** el estado de los destinos, el `transport lag` y los huecos; alertar sobre errores.

---

## 9. Consideraciones técnicas

- **SYNC** añade la latencia de red (y de escritura remota con AFFIRM) a cada commit.
- **`NET_TIMEOUT`** demasiado alto bloquea commits ante problemas de red; demasiado bajo provoca desconexiones innecesarias.
- **ASYNC** con red insuficiente acumula retraso en los picos: el RPO real puede ser mucho mayor que el habitual.
- **Sin SRLs adecuados**, se pierde la recepción en tiempo real.
- **Archived logs borrados** antes de enviarse crean huecos no resolubles por FAL.
- **La compresión** del transporte requiere Advanced Compression Option; **Far Sync** requiere Active Data Guard.
- **Los nombres de procesos** de transporte varían entre versiones.

---

## 10. Resumen conceptual

- Los **Redo Transport Services** envían el redo de la primaria a sus destinos mediante **`LOG_ARCHIVE_DEST_n`** con `SERVICE=`.
- **SYNC** (NSSn) hace que el commit espere la confirmación de la standby; **ASYNC** (TTnn) no; **AFFIRM** confirma tras escribir en disco, **NOAFFIRM** al recibir.
- En la standby, **RFS** escribe el redo en los **standby redo logs**, que ARCn archiva al llenarse.
- **`VALID_FOR`**, **`DB_UNIQUE_NAME`**, **`NET_TIMEOUT`**, **`REOPEN`**, **`DELAY`** y **`COMPRESSION`** controlan el comportamiento de cada destino.
- Los **huecos** se resuelven automáticamente (ARCn, **FAL**) o manualmente; si los logs ya no existen, con un incremental desde la primaria.
- La red debe dimensionarse para el **pico de redo**; la latencia limita el uso de SYNC; **Far Sync** permite pérdida cero a distancia.
- Se supervisa con **`V$ARCHIVE_DEST_STATUS`**, **`V$DATAGUARD_STATS`** (`transport lag`) y **`V$ARCHIVE_GAP`**.

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Redo Transport Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Concepts and Administration — LOG_ARCHIVE_DEST_n Parameter Attributes](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database 19c Reference — LOG_ARCHIVE_DEST_n, V$ARCHIVE_DEST_STATUS, V$ARCHIVE_GAP](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database High Availability Overview and Best Practices — Configuring Data Guard (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Database Net Services Administrator's Guide — Optimizing Performance (SDU, buffers)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
