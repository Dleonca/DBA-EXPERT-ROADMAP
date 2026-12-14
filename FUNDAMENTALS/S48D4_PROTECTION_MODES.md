# Semana 48 · Día 4 — Alta disponibilidad empresarial: Protection modes

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Modos de protección de Oracle Data Guard
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **modo de protección** de Data Guard es una política de toda la configuración que define el **equilibrio entre protección de datos, disponibilidad y rendimiento** de la base de datos primaria. Determina:

- Si la primaria debe **esperar** a que una standby confirme el redo antes de completar cada commit.
- Qué ocurre si **ninguna** standby puede confirmar: seguir funcionando (aceptando posible pérdida) o **detenerse** (para no perder nunca datos confirmados).

Oracle define tres modos: **Maximum Performance**, **Maximum Availability** y **Maximum Protection**.

### 1.2 Propósito

Traducir los requisitos de negocio de **RPO** (pérdida de datos aceptable) y **disponibilidad** a una configuración técnica de Data Guard coherente con la red y la topología existentes.

### 1.3 Importancia y contexto

En la semana 47 se vieron los atributos de transporte `SYNC`/`ASYNC` y `AFFIRM`/`NOAFFIRM`. El modo de protección es el **contrato** que esos atributos deben cumplir: no basta con configurar `SYNC`, hay que declarar el modo para que la base de datos sepa cómo comportarse ante fallos. Además, FSFO (día 3) depende directamente del modo elegido.

---

## 2. Fundamentos y conceptos

### 2.1 Los tres modos

| Modo | Transporte requerido | Commit espera a la standby | Si ninguna standby síncrona responde | Pérdida de datos posible |
|---|---|---|---|---|
| **Maximum Performance** (por defecto) | `ASYNC` (o `SYNC`, aunque no se aprovecha) | No | La primaria sigue sin cambios | Sí: el redo no transmitido |
| **Maximum Availability** | `SYNC` con `AFFIRM`, o `SYNC NOAFFIRM` (*Fast Sync*) a al menos una standby | Sí | La primaria **sigue funcionando** sin esperar (tras `NET_TIMEOUT`); la protección se degrada hasta que la standby vuelve y se resincroniza | Cero mientras haya una standby síncrona; posible durante la degradación |
| **Maximum Protection** | `SYNC AFFIRM` a al menos una standby | Sí | La primaria **se detiene** (*shutdown*) para no confirmar transacciones sin protección | **Cero garantizado** |

### 2.2 Protección frente a disponibilidad

```text
           Disponibilidad de la primaria
     alta ◄──────────────────────────────────► baja
     Max Performance    Max Availability    Max Protection
     baja ◄──────────────────────────────────► máxima
           Protección de los datos confirmados
```

- **Maximum Performance:** prioriza el rendimiento; RPO de segundos a minutos según el retraso de transporte.
- **Maximum Availability:** pérdida cero en condiciones normales, pero sin sacrificar la disponibilidad si la standby falla (equivalente a la replicación síncrona "no estricta" de Patroni).
- **Maximum Protection:** pérdida cero absoluta, a costa de detener la primaria si no hay ninguna standby síncrona (equivalente a `synchronous_mode_strict` de Patroni, pero llevado al extremo de detener la instancia).

### 2.3 `PROTECTION_MODE` frente a `PROTECTION_LEVEL`

`V$DATABASE` muestra dos columnas:

| Columna | Significado |
|---|---|
| **`PROTECTION_MODE`** | Modo **configurado** |
| **`PROTECTION_LEVEL`** | Nivel de protección **efectivo** en este momento |

En **Maximum Availability**, si la standby síncrona no está disponible, `PROTECTION_MODE` sigue siendo `MAXIMUM AVAILABILITY` pero `PROTECTION_LEVEL` puede indicar **`RESYNCHRONIZATION`** (o un nivel inferior) mientras la standby se pone al día. La diferencia entre ambas columnas es una alerta: la configuración no está protegiendo como se espera.

### 2.4 Requisitos

| Modo | Requisitos |
|---|---|
| Maximum Performance | Al menos una standby con transporte (normalmente `ASYNC`) |
| Maximum Availability | Al menos una standby con `SYNC` (`AFFIRM` o `NOAFFIRM`); **standby redo logs** en la standby |
| Maximum Protection | Al menos una standby con `SYNC AFFIRM` y standby redo logs; recomendable **dos o más** standbys síncronas para que la caída de una no detenga la primaria |

Todos los modos requieren que la primaria esté en ARCHIVELOG; FORCE LOGGING es altamente recomendable.

### 2.5 Fast Sync (`SYNC NOAFFIRM`)

Introducido en 12c, permite Maximum Availability con menor latencia: la standby confirma al **recibir** el redo en memoria, antes de escribirlo en sus standby redo logs. El riesgo residual es la pérdida simultánea de primaria y standby en el intervalo de microsegundos/milisegundos antes de la escritura en la standby: aceptable en la mayoría de los casos, y por eso Fast Sync es una opción habitual en MAA. En el Broker corresponde a `LogXptMode = 'FASTSYNC'`.

---

## 3. Arquitectura: cómo se configura el modo

### 3.1 Con SQL

```sql
-- En la primaria (con los destinos ya configurados con el transporte adecuado)
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PERFORMANCE;
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY;
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PROTECTION;
```

- Subir de Maximum Performance a Maximum Availability puede hacerse con la base de datos **abierta**.
- Pasar a **Maximum Protection** desde Maximum Performance requiere históricamente la base de datos **montada** (no abierta); desde Maximum Availability puede hacerse abierta si la standby está sincronizada. Consultar las restricciones de la versión.

### 3.2 Con el Broker

```text
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY LogXptMode = 'SYNC';      -- o 'FASTSYNC', 'ASYNC'
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability;   -- MaxPerformance | MaxProtection
```

El Broker comprueba que el transporte configurado es compatible con el modo solicitado y rechaza la operación si no lo es (por ejemplo, Maximum Availability sin ninguna standby `SYNC`/`FASTSYNC`).

### 3.3 Combinación con la topología

| Topología | Modo habitual |
|---|---|
| Standby local cercana (latencia < 1–2 ms) | Maximum Availability con `SYNC`/`FASTSYNC` |
| Standby remota lejana | Maximum Performance (`ASYNC`) |
| Standby local + standby remota | Maximum Availability (SYNC a la local, ASYNC a la remota) |
| Far Sync cercana + standby remota | Maximum Availability (SYNC a la Far Sync, que reenvía ASYNC) |
| Requisito regulatorio de pérdida cero absoluta | Maximum Protection con **dos** standbys síncronas (o standby + Far Sync redundantes) |

---

## 4. Funcionamiento interno

### 4.1 Commit en Maximum Availability

1. LGWR escribe el redo localmente y NSSn lo envía a la standby síncrona.
2. El commit espera a que la standby confirme (al escribir en el SRL con `AFFIRM`, o al recibir con `NOAFFIRM`).
3. Si la standby no responde en `NET_TIMEOUT` segundos:
   - El destino se marca como no disponible.
   - El commit **se completa** sin la confirmación (la primaria sigue funcionando).
   - El nivel de protección baja (`PROTECTION_LEVEL` distinto del modo).
4. Cuando la standby vuelve, se resuelven los huecos y, una vez sincronizada, se restablece el nivel de protección **automáticamente**.

Mientras la protección está degradada, un fallo de la primaria implicaría pérdida de los datos no transmitidos: la degradación debe detectarse y resolverse rápido.

### 4.2 Commit en Maximum Protection

1. Igual que Maximum Availability mientras haya al menos una standby síncrona confirmando.
2. Si **ninguna** standby síncrona puede confirmar:
   - La primaria **no** completa el commit sin protección.
   - Tras reintentos, **la instancia primaria se detiene**.
3. Para volver a funcionar hay que restablecer una standby síncrona o **bajar el modo** (lo que requiere decisión explícita del responsable).

### 4.3 Commit en Maximum Performance

1. LGWR escribe localmente; el commit se completa.
2. TTnn envía el redo de forma asíncrona.
3. El RPO real en cada instante es el **transport lag** (día 5).

### 4.4 Interacción con Fast-Start Failover

| Modo | FSFO |
|---|---|
| Maximum Availability | FSFO en **pérdida cero** (*Zero Data Loss Mode*); el failover solo se hace si la standby objetivo está sincronizada |
| Maximum Performance | FSFO con **pérdida acotada** por `FastStartFailoverLagLimit` (*Potential Data Loss Mode*) |
| Maximum Protection | En general no se combina con FSFO (consultar la documentación de la versión para los casos soportados) |

---

## 5. Conceptos técnicos importantes

### 5.1 Coste de latencia de los modos síncronos

```text
Tiempo de commit (SYNC AFFIRM) ≈ max(escritura local, RTT de red + escritura en SRL remoto)
Tiempo de commit (FASTSYNC)    ≈ max(escritura local, RTT de red)
Tiempo de commit (ASYNC)       ≈ escritura local
```

- El impacto se aprecia en el evento **`log file sync`** de la primaria y en el throughput de transacciones cortas.
- MAA recomienda medir el impacto con la carga real antes de adoptar un modo síncrono, y mantener las standbys síncronas a baja latencia (Far Sync para distancias mayores).

### 5.2 Selección del modo

| Pregunta | Implicación |
|---|---|
| ¿Es aceptable perder segundos de transacciones en un desastre? | Sí → Maximum Performance puede bastar |
| ¿Debe ser cero la pérdida en el fallo de la primaria, sin afectar a la disponibilidad si la standby falla? | Maximum Availability |
| ¿Es preferible detener el servicio antes que perder una sola transacción? | Maximum Protection (con redundancia de standbys síncronas) |
| ¿Hay una standby a baja latencia? | Si no, los modos síncronos requieren Far Sync o aceptar latencia |

### 5.3 Supervisión

| Indicador | Fuente |
|---|---|
| Modo y nivel | `V$DATABASE.PROTECTION_MODE`, `PROTECTION_LEVEL` |
| Estado de los destinos síncronos | `V$ARCHIVE_DEST_STATUS` (`SYNCHRONIZATION_STATUS`, `SYNCHRONIZED`) |
| Estado en el Broker | `SHOW CONFIGURATION` (avisos de protección no alcanzada) |
| Latencia de commit | Evento `log file sync`, AWR |
| Retraso de transporte | `V$DATAGUARD_STATS` (día 5) |

Alerta clave: **`PROTECTION_LEVEL` ≠ `PROTECTION_MODE`** en Maximum Availability.

### 5.4 Cambios de modo y transiciones de rol

- Tras un switchover, el modo se mantiene para la configuración; los destinos deben estar configurados de forma simétrica (`VALID_FOR`, propiedades del Broker en ambos miembros) para que la nueva primaria pueda cumplirlo.
- Tras un failover, la configuración puede necesitar un reinstate de la antigua primaria antes de volver a alcanzar el nivel de protección.

---

## 6. Ejemplos ilustrativos

### 6.1 Consultar el modo y el nivel

```sql
SELECT db_unique_name, protection_mode, protection_level, database_role
FROM   v$database;
```

```text
DB_UNIQUE_NAME PROTECTION_MODE       PROTECTION_LEVEL      DATABASE_ROLE
-------------- --------------------- --------------------- -------------
ORCL_MAD       MAXIMUM AVAILABILITY  MAXIMUM AVAILABILITY  PRIMARY
```

**Interpretación:** el modo configurado se cumple.

### 6.2 Degradación en Maximum Availability

```text
-- Alert log de la primaria
LGWR: Attempting destination LOG_ARCHIVE_DEST_2 network reconnect (16198)
LGWR: Destination LOG_ARCHIVE_DEST_2 network reconnect abandoned
Error 16198 for archive log file 3 to 'ORCL_BCN'
LGWR: Failed to archive log 3 thread 1 sequence 1588 (16198)
```

```sql
SELECT protection_mode, protection_level FROM v$database;
--  MAXIMUM AVAILABILITY   RESYNCHRONIZATION
```

**Interpretación:** la standby síncrona dejó de responder (error de tiempo de espera de red); la primaria sigue funcionando, pero en este momento **no** hay protección de pérdida cero. Cuando la standby vuelva y se ponga al día, el nivel volverá a `MAXIMUM AVAILABILITY`. Esta diferencia debe disparar una alerta inmediata. (Los mensajes exactos varían por versión; en 12c+ el envío síncrono lo realiza NSSn en nombre de LGWR.)

### 6.3 Configuración de Maximum Availability con el Broker

```text
DGMGRL> EDIT DATABASE ORCL_MAD  SET PROPERTY LogXptMode = 'FASTSYNC';
DGMGRL> EDIT DATABASE ORCL_MAD2 SET PROPERTY LogXptMode = 'FASTSYNC';
DGMGRL> EDIT DATABASE ORCL_LIS  SET PROPERTY LogXptMode = 'ASYNC';
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability;
Succeeded.
DGMGRL> SHOW CONFIGURATION;

Configuration - dg_erp
  Protection Mode: MaxAvailability
  Members:
  ORCL_MAD  - Primary database
    ORCL_MAD2 - Physical standby database
    ORCL_LIS  - Physical standby database
Configuration Status:
SUCCESS
```

**Qué representa:** la standby local (`ORCL_MAD2`) recibe en Fast Sync (pérdida cero), la remota (`ORCL_LIS`) en asíncrono (DR). `LogXptMode` en la primaria se configura de forma simétrica para cuando `ORCL_MAD2` sea primaria y `ORCL_MAD` standby.

### 6.4 Rechazo por configuración incompatible

```text
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxProtection;
Error: ORA-16627: operation disallowed since no member would remain to support protection mode
Failed.
```

**Interpretación:** ninguna standby tiene `SYNC AFFIRM` (Fast Sync no basta para Maximum Protection): el Broker impide un modo que dejaría a la primaria sin posibilidad de cumplirlo (y, por tanto, detenida).

### 6.5 Medir el coste de la sincronía

```sql
-- En la primaria: evolución del tiempo medio de "log file sync" antes y después del cambio de modo (AWR)
SELECT TO_CHAR(s.begin_interval_time, 'YYYY-MM-DD HH24:MI') AS inicio,
       ROUND((e.time_waited_micro - LAG(e.time_waited_micro) OVER (ORDER BY e.snap_id))
           / NULLIF(e.total_waits - LAG(e.total_waits) OVER (ORDER BY e.snap_id), 0) / 1000, 2) AS ms_medio
FROM   dba_hist_system_event e
JOIN   dba_hist_snapshot s ON s.snap_id = e.snap_id AND s.instance_number = e.instance_number
WHERE  e.event_name = 'log file sync'
  AND  s.begin_interval_time > SYSDATE - 2
ORDER  BY e.snap_id;
```

**Qué representa:** la latencia media de commit por intervalo AWR; un salto (por ejemplo, de 0,8 ms a 2,1 ms) tras activar Maximum Availability cuantifica el coste de la protección (requiere Diagnostics Pack).

---

## 7. Comparación con PostgreSQL

| Oracle | PostgreSQL (con Patroni) | Comportamiento |
|---|---|---|
| Maximum Performance | Replicación asíncrona | Sin espera; posible pérdida |
| Maximum Availability (SYNC AFFIRM) | `synchronous_commit = on` + `synchronous_mode` (no estricto) | Espera a la standby; si no responde, se degrada a asíncrono (Patroni vacía `synchronous_standby_names`) |
| Maximum Availability (FASTSYNC) | `synchronous_commit = remote_write` (aproximación) | Confirmación antes de la persistencia en disco del standby |
| Maximum Protection | `synchronous_mode_strict` | Oracle **detiene** la primaria; PostgreSQL **bloquea** las escrituras sin detener la instancia |
| `PROTECTION_LEVEL` ≠ `PROTECTION_MODE` | `sync_state` sin standbys `sync`/`quorum` | Indicador de protección degradada |

---

## 8. Enfoque profesional DBA

- **Derivar el modo del RPO del negocio**, no de la costumbre; documentar la decisión.
- **Medir la latencia** entre sitios y el impacto en `log file sync` antes de activar un modo síncrono.
- **Usar Fast Sync** para Maximum Availability cuando sea aceptable, reduciendo el coste de latencia.
- **Evitar Maximum Protection con una sola standby**: su caída detendría la producción.
- **Alertar** cuando `PROTECTION_LEVEL` no coincida con `PROTECTION_MODE`.
- **Configurar los destinos de forma simétrica** para que el modo se mantenga tras cambios de rol.
- **Coordinar** el modo con FSFO (pérdida cero o acotada).
- **Revisar** el modo tras cambios de topología o de red.

---

## 9. Consideraciones técnicas

- **Maximum Availability** se degrada silenciosamente si no se supervisa `PROTECTION_LEVEL`.
- **Maximum Protection** detiene la primaria si no hay standby síncrona: requiere redundancia.
- **Fast Sync** no es válido para Maximum Protection (requiere `SYNC AFFIRM`).
- **`NET_TIMEOUT`** determina cuánto se bloquean los commits antes de degradar en Maximum Availability.
- **Los modos síncronos** sobre enlaces de alta latencia penalizan cada commit.
- **Cambiar a Maximum Protection** puede requerir la base de datos montada, según el modo de partida y la versión.

---

## 10. Resumen conceptual

- Los **modos de protección** definen el equilibrio entre **protección**, **disponibilidad** y **rendimiento**.
- **Maximum Performance** (ASYNC, por defecto): sin espera; posible pérdida.
- **Maximum Availability** (SYNC o FASTSYNC): pérdida cero mientras haya standby síncrona; si falla, la primaria **continúa** (protección degradada hasta resincronizar).
- **Maximum Protection** (SYNC AFFIRM): pérdida cero **garantizada**; si no hay standby síncrona, la primaria **se detiene**.
- **`PROTECTION_MODE`** (configurado) frente a **`PROTECTION_LEVEL`** (efectivo): su diferencia indica protección degradada.
- Se configura con **`ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE ...`** o con el **Broker** (`LogXptMode` + `EDIT CONFIGURATION SET PROTECTION MODE`).
- El modo determina el tipo de **FSFO** (pérdida cero o acotada).

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Oracle Data Guard Protection Modes](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Broker 19c — Managing Data Protection Modes](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices — Configuring Data Guard Protection Modes](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Database 19c Reference — V$DATABASE (PROTECTION_MODE, PROTECTION_LEVEL)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-DATABASE.html)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
