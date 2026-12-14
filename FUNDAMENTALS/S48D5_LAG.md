# Semana 48 · Día 5 — Alta disponibilidad empresarial: Lag en Data Guard

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Lag (retraso) en Oracle Data Guard
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

El **lag** en Data Guard es la distancia, medida en **tiempo**, entre el estado de la primaria y el de una standby. Se distinguen dos componentes principales:

| Componente | Definición | Determina |
|---|---|---|
| **Transport lag** | Cuánto redo generado por la primaria **no ha llegado** todavía a la standby, expresado en tiempo | La **pérdida de datos** posible en un failover (RPO real) |
| **Apply lag** | Cuánto redo **recibido** por la standby no se ha **aplicado** todavía, expresado en tiempo de antigüedad de los datos | El **tiempo adicional** de failover (RTO) y la **frescura** de las consultas en la standby |

Y un indicador derivado:

| Indicador | Definición |
|---|---|
| **Apply finish time** | Tiempo estimado que tardaría la standby en aplicar todo el redo recibido |

### 1.2 Propósito

- Conocer el **RPO** y el **RTO** reales en cada momento, no los teóricos.
- Saber si **FSFO** está en condiciones de actuar (dentro de `FastStartFailoverLagLimit` en Maximum Performance).
- Garantizar la **frescura** de los datos servidos por Active Data Guard.
- **Detectar** problemas de red, de la standby o de la carga antes de que afecten a un failover.

### 1.3 Importancia y contexto

Igual que en PostgreSQL (S44D5), el lag es la métrica operativa central de una configuración replicada. Esta lección cierra la semana conectando el retraso con todo lo anterior: el transporte (S47D3) produce el transport lag, la aplicación (S47D4) el apply lag, los modos de protección (día 4) definen cuánto transport lag es aceptable, y FSFO (día 3) se apoya en ambos para decidir.

---

## 2. Fundamentos y conceptos

### 2.1 Cómo se calculan

Data Guard incluye en el redo **marcas de tiempo** de la primaria y envía periódicamente información de estado incluso sin actividad. La standby calcula:

- **Transport lag:** diferencia entre la hora actual de la primaria (conocida por la standby a partir del último redo o latido recibido) y la hora del último redo recibido.
- **Apply lag:** diferencia entre la hora del último redo recibido (o la hora actual de la primaria) y la hora del último redo aplicado.

Los valores se muestran en **`V$DATAGUARD_STATS`** en la standby, con columnas `TIME_COMPUTED` (cuándo se calculó) y **`DATUM_TIME`** (hora de la última información recibida de la primaria). Si la standby **deja de recibir** información de la primaria, `DATUM_TIME` deja de avanzar: los valores de lag pueden quedar **desactualizados** y deben interpretarse junto con esa columna.

### 2.2 Relación con el RPO y el RTO

```text
Failover en el instante t:
  Datos perdidos  ≈ transport lag en t            (redo que nunca llegó)
  Tiempo extra    ≈ apply finish time en t        (aplicar lo recibido antes de abrir)
```

| Modo de protección | Transport lag esperado |
|---|---|
| Maximum Availability / Protection (standby síncrona) | ≈ 0 (si es mayor, la protección está degradada) |
| Maximum Performance (asíncrono) | Segundos en condiciones normales; puede crecer en picos de redo o con problemas de red |

### 2.3 Retraso intencionado

- Con `DelayMins` (Broker) o `DELAY` (atributo de destino), el **apply lag** es intencionadamente alto, pero el **transport lag** debe ser bajo (el redo está a salvo en la standby, solo pendiente de aplicar).
- En esas standbys, el umbral de alerta del apply lag debe ajustarse al retraso configurado.

### 2.4 Umbrales del Broker

| Propiedad | Función |
|---|---|
| **`TransportLagThreshold`** | Genera una advertencia en el estado del Broker si el transport lag supera el valor (segundos) |
| **`ApplyLagThreshold`** | Ídem para el apply lag |
| **`TransportDisconnectedThreshold`** | Advertencia si la standby no recibe nada de la primaria durante ese tiempo |
| **`FastStartFailoverLagLimit`** | En Maximum Performance con FSFO: el failover automático solo se permite si el lag está por debajo de este valor |

---

## 3. Arquitectura: fuentes de información

### 3.1 Vistas en la standby

| Vista | Información |
|---|---|
| **`V$DATAGUARD_STATS`** | `transport lag`, `apply lag`, `apply finish time`, `estimated startup time`; columnas `VALUE`, `UNIT`, `TIME_COMPUTED`, `DATUM_TIME` |
| **`V$STANDBY_EVENT_HISTOGRAM`** | Histograma de valores de apply lag y transport lag a lo largo del tiempo (útil para ver la distribución, no solo el valor actual) |
| `V$RECOVERY_PROGRESS` | Tasas de aplicación (activa, media, máxima) |
| `V$DATAGUARD_PROCESS` | Estado de RFS, MRP0, PRnn |
| `V$ARCHIVE_GAP` | Huecos (que detienen la aplicación y hacen crecer el apply lag) |
| `V$ARCHIVED_LOG` (`APPLIED`, `COMPLETION_TIME`) | Logs recibidos y aplicados |

### 3.2 Vistas en la primaria

| Vista | Información |
|---|---|
| `V$ARCHIVE_DEST_STATUS` | Estado de cada destino, sincronización, huecos, errores |
| `V$ARCHIVE_DEST` (`APPLIED_SCN`, en algunas versiones) | Último SCN aplicado por la standby, según la información recibida |
| `V$DATABASE.CURRENT_SCN` | Para comparar con el SCN de la standby |
| AWR / métricas | Tasa de generación de redo (picos) |

### 3.3 Broker

- `SHOW DATABASE <standby>`: muestra *Transport Lag*, *Apply Lag*, *Average Apply Rate*, *Real Time Query*.
- `SHOW CONFIGURATION`: advertencias cuando se superan los umbrales.
- `VALIDATE DATABASE`: incluye el estado del lag en la evaluación de preparación para cambios de rol.

### 3.4 Medición independiente (latido de aplicación)

Como complemento a las vistas, una **tabla de latido** actualizada periódicamente en la primaria y consultada en la standby (con Active Data Guard) mide el retraso **real de extremo a extremo** visto por las consultas, igual que en PostgreSQL (S44D5).

---

## 4. Funcionamiento interno: causas del lag

### 4.1 Causas del transport lag

| Causa | Indicadores | Acción |
|---|---|---|
| Ancho de banda insuficiente en picos de redo | Lag que crece en ventanas de carga (procesos batch, cargas masivas) | Más ancho de banda, compresión del transporte (licencia), reducir el redo de los procesos (por ejemplo, evitar actualizaciones innecesarias) |
| Latencia alta o pérdida de paquetes | Lag variable; retransmisiones | Ajustes de red (buffers TCP, SDU), red dedicada |
| Destino en error o desconectado | `V$ARCHIVE_DEST_STATUS` con error; `TransportDisconnectedThreshold` | Restablecer la conectividad; los huecos se resolverán |
| Standby redo logs insuficientes o mal dimensionados | Avisos en el alert log de la standby | Añadir o redimensionar SRLs |
| Procesos de transporte lentos en la primaria | Esperas de transporte en AWR | Revisar CPU/red de la primaria |

### 4.2 Causas del apply lag

| Causa | Indicadores | Acción |
|---|---|---|
| Tasa de aplicación inferior a la generación de redo | `Active Apply Rate` < redo por segundo en el pico | Más recursos en la standby (E/S, CPU, memoria), paralelismo, Multi-Instance Redo Apply (RAC) |
| Aplicación detenida | MRP0 ausente, `APPLY-OFF`, errores en el alert log | Resolver el error (datafile `UNNAMED`, espacio, corrupción) y reanudar |
| Huecos sin resolver | `V$ARCHIVE_GAP` | Resolver el hueco (FAL, manual, incremental) |
| Retraso intencionado | `DelayMins` > 0 | Esperado |
| Snapshot standby | El redo se recibe pero no se aplica | Esperado mientras dure; considerar en FSFO |
| Competencia con consultas ADG o backups | Apply lag que crece durante informes o backups | Programar cargas, dimensionar la standby |
| Operaciones costosas en la primaria (creación de índices, cargas directas, DDL masivos) | Picos de lag tras esas operaciones | Planificarlas; evaluar su impacto en la standby |

### 4.3 Lag y FSFO

- En **Maximum Availability**, FSFO solo puede actuar si la standby objetivo está **sincronizada**: un transport lag distinto de cero (protección degradada) hace que FSFO no esté *ready*.
- En **Maximum Performance**, FSFO actúa solo si el lag está por debajo de **`FastStartFailoverLagLimit`**; si un pico lo supera en el momento del fallo, el failover automático **no se produce** (protección del RPO) y la decisión pasa a ser manual.

### 4.4 Lag en topologías complejas

- **Cascada:** el lag de la standby final es la suma de los tramos; se mide en cada standby.
- **Far Sync:** el lag relevante para el RPO de un desastre regional es el de la standby remota respecto a la Far Sync, más el de la Far Sync respecto a la primaria (normalmente ≈ 0).
- **RAC:** el lag considera todos los threads; un thread retrasado (por ejemplo, una instancia con problemas de transporte) afecta al conjunto.

---

## 5. Conceptos técnicos importantes

### 5.1 Interpretación correcta de `V$DATAGUARD_STATS`

| Situación | Lectura |
|---|---|
| `transport lag` = 0, `apply lag` = 0 | Standby al día |
| `transport lag` = 0, `apply lag` alto | Sin riesgo de pérdida; failover más lento; consultas desactualizadas |
| `transport lag` alto | Riesgo de pérdida de datos igual a ese valor |
| `DATUM_TIME` antiguo | La standby no recibe información de la primaria: los valores no reflejan la realidad (posible desconexión o primaria caída) |
| `apply finish time` alto | El failover tardaría al menos ese tiempo adicional |

### 5.2 Alertas recomendadas

| Alerta | Umbral orientativo |
|---|---|
| Transport lag en standby síncrona | > 0 sostenido (protección degradada) |
| Transport lag en standby asíncrona | Según RPO acordado (por ejemplo, > 30–60 s) |
| Apply lag en standby de HA/FSFO | Según RTO (por ejemplo, > 60 s) |
| Apply lag en standby con ADG para informes | Según la frescura requerida |
| `DATUM_TIME` sin avanzar | > `TransportDisconnectedThreshold` |
| FSFO no listo | Cualquier estado distinto de *ready* |
| `PROTECTION_LEVEL` ≠ `PROTECTION_MODE` | Inmediato |

### 5.3 Relación con la capacidad

El lag es también un **indicador de capacidad** (S39D1): un apply lag que aparece cada noche en el proceso batch indica que la standby está en el límite; si la carga crece, el lag se extenderá y comprometerá el RTO. Conviene registrar la serie histórica (por ejemplo, desde `V$STANDBY_EVENT_HISTOGRAM` o la monitorización) y revisarla en la planificación de capacidad.

---

## 6. Ejemplos ilustrativos

### 6.1 Consulta completa en la standby

```sql
SELECT name, value, unit, time_computed, datum_time
FROM   v$dataguard_stats
ORDER  BY name;
```

```text
NAME                     VALUE              UNIT                            TIME_COMPUTED        DATUM_TIME
------------------------ ------------------ ------------------------------- -------------------- --------------------
apply finish time        +00 00:02:41.300   day(2) to second(3) interval    12/26/2026 02:41:10  12/26/2026 02:41:09
apply lag                +00 00:06:12       day(2) to second(0) interval    12/26/2026 02:41:10  12/26/2026 02:41:09
estimated startup time   14                 second                          12/26/2026 02:41:10
transport lag            +00 00:00:00       day(2) to second(0) interval    12/26/2026 02:41:10  12/26/2026 02:41:09
```

**Interpretación:** a las 02:41 (durante el batch nocturno), la standby ha recibido todo el redo (`DATUM_TIME` actual, transport lag 0: sin riesgo de pérdida), pero va 6 min 12 s atrasada en la aplicación; un failover ahora tardaría al menos 2 min 41 s adicionales en aplicar lo pendiente, más ~14 s de arranque. El RTO real en este instante es mayor que el habitual.

### 6.2 Distribución histórica del apply lag

```sql
SELECT name, time, unit, count, last_time_updated
FROM   v$standby_event_histogram
WHERE  name = 'apply lag'
  AND  count > 0
ORDER  BY time;
```

```text
NAME       TIME  UNIT     COUNT  LAST_TIME_UPDATED
---------- ----- -------- ------ --------------------
apply lag      0 seconds  812301 12/26/2026 10:15:02
apply lag      1 seconds   41022 12/26/2026 10:14:58
apply lag      2 seconds    3110 12/26/2026 09:02:11
apply lag      5 seconds     902 12/26/2026 03:12:40
apply lag      6 minutes      71 12/26/2026 02:44:19
```

**Interpretación:** la standby está casi siempre al día, pero hay episodios de varios minutos (en torno a las 02:40–02:45, coincidiendo con el batch). La distribución muestra el patrón que una sola lectura de `V$DATAGUARD_STATS` no revela.

### 6.3 Umbrales de aviso en el Broker

```text
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY TransportLagThreshold = 30;
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY ApplyLagThreshold = 120;
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY TransportDisconnectedThreshold = 30;

DGMGRL> SHOW CONFIGURATION;
...
  ORCL_BCN - Physical standby database
    Warning: ORA-16853: apply lag has exceeded specified threshold
Configuration Status:
WARNING
```

**Qué representa:** el Broker convierte los umbrales en advertencias visibles en el estado de la configuración, que la monitorización puede vigilar (estado `WARNING` frente a `SUCCESS`).

### 6.4 Tasa de aplicación frente a tasa de redo

```sql
-- En la standby
SELECT item, sofar, units FROM v$recovery_progress
WHERE  item IN ('Active Apply Rate', 'Average Apply Rate', 'Maximum Apply Rate');
--  Active Apply Rate   31842 KB/sec
--  Average Apply Rate  38904 KB/sec
--  Maximum Apply Rate  96120 KB/sec
```

```sql
-- En la primaria (pico del batch, AWR)
SELECT MAX(maxval) / 1024 / 1024 AS redo_pico_mb_s
FROM   dba_hist_sysmetric_summary
WHERE  metric_name = 'Redo Generated Per Sec'
  AND  begin_time > SYSDATE - 1;
--  68,4
```

**Interpretación:** en el pico, la primaria genera ~68 MB/s y la standby aplica en ese momento ~31 MB/s: el apply lag crece inevitablemente durante el batch. Opciones: aumentar la capacidad de E/S de la standby, Multi-Instance Redo Apply si es RAC, reducir el redo del proceso batch o aceptar el lag nocturno y reflejarlo en el RTO acordado para esa franja.

### 6.5 Latido de aplicación con Active Data Guard

```sql
-- En la primaria (job cada 10 s)
UPDATE dba_hb.latido SET ts = SYSTIMESTAMP WHERE id = 1;
COMMIT;

-- En la standby (ADG)
SELECT SYSTIMESTAMP - ts AS retraso_real FROM dba_hb.latido WHERE id = 1;
--  +000000000 00:00:01.420000
```

**Qué representa:** retraso de extremo a extremo tal como lo perciben las consultas en la standby, independiente del cálculo interno; requiere relojes sincronizados y Active Data Guard (para consultar con la aplicación en marcha).

### 6.6 Comprobación de FSFO frente al lag

```text
DGMGRL> SHOW FAST_START FAILOVER;
Fast-Start Failover: Enabled in Potential Data Loss Mode
  Lag Limit:          30 seconds
  Active Target:      ORCL_LIS
  ...
DGMGRL> SHOW DATABASE ORCL_LIS;
  Transport Lag:      48 seconds (computed 1 second ago)
...
Database Status:
WARNING   (avisos de retraso según los umbrales configurados)
```

**Interpretación:** con un transport lag de 48 s y un `LagLimit` de 30 s, si la primaria fallara ahora **no habría failover automático**: el observer lo impediría para no superar la pérdida acordada. La configuración debe alertar de este estado (FSFO no *ready*). Los códigos de aviso concretos dependen de la situación y de la versión.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Data Guard | PostgreSQL |
|---|---|---|
| Retraso de recepción | `transport lag` (V$DATAGUARD_STATS) | `pg_current_wal_lsn() - flush_lsn`, `write_lag`/`flush_lag` |
| Retraso de aplicación | `apply lag` | `replay_lag`, `flush_lsn - replay_lsn` |
| Tiempo estimado para aplicar lo recibido | `apply finish time` | No nativo (estimar con la tasa de aplicación) |
| Histórico | `V$STANDBY_EVENT_HISTOGRAM` | Monitorización externa |
| Umbrales integrados | `TransportLagThreshold`, `ApplyLagThreshold` (Broker) | En la herramienta de monitorización / Patroni (`maximum_lag_on_failover`) |
| Límite para failover automático | `FastStartFailoverLagLimit` | `maximum_lag_on_failover` |
| Medición con inactividad | `DATUM_TIME` y latidos internos | Trampa de `pg_last_xact_replay_timestamp()`; tabla de latido |

---

## 8. Enfoque profesional DBA

- **Supervisar por separado** transport lag (RPO) y apply lag (RTO, frescura), y `apply finish time`.
- **Comprobar `DATUM_TIME`** para no confiar en valores desactualizados.
- **Configurar umbrales del Broker** coherentes con el RPO/RTO y con el rol de cada standby (HA, DR, informes, con retraso).
- **Analizar la distribución histórica** (`V$STANDBY_EVENT_HISTOGRAM`) y los picos, no solo el valor actual.
- **Comparar la tasa de aplicación** con la tasa de redo en el pico y dimensionar la standby en consecuencia.
- **Integrar el lag en FSFO**: alertar cuando FSFO no esté listo por lag.
- **Usar latidos** de extremo a extremo para validar la frescura en standbys con Active Data Guard.
- **Incorporar el lag** a la planificación de capacidad y a los acuerdos de RPO/RTO por franja horaria si es necesario.

---

## 9. Consideraciones técnicas

- **Los valores de lag dependen de la información recibida**: sin comunicación con la primaria, pueden quedar congelados.
- **El apply lag intencionado** (`DelayMins`) no indica un problema; el transport lag sí.
- **Una snapshot standby** acumula apply lag por diseño.
- **En Maximum Availability**, cualquier transport lag sostenido indica protección degradada.
- **Los picos de redo** son la causa más habitual de lag en configuraciones asíncronas y en la aplicación.
- **Los relojes** de primaria y standby deben estar sincronizados para que las mediciones basadas en tiempo sean fiables.
- **Los nombres de propiedades y mensajes** del Broker pueden variar entre versiones.

---

## 10. Resumen conceptual

- **Transport lag**: redo no recibido por la standby → **pérdida de datos** posible en un failover.
- **Apply lag**: redo recibido pero no aplicado → **tiempo adicional** de failover y **antigüedad** de los datos consultados; **apply finish time** estima ese tiempo.
- Se consultan en **`V$DATAGUARD_STATS`** (con `TIME_COMPUTED` y **`DATUM_TIME`**), con histórico en **`V$STANDBY_EVENT_HISTOGRAM`** y tasas en **`V$RECOVERY_PROGRESS`**.
- El Broker ofrece **`TransportLagThreshold`**, **`ApplyLagThreshold`** y **`TransportDisconnectedThreshold`**; FSFO usa **`FastStartFailoverLagLimit`**.
- Causas: **red** y **picos de redo** (transporte); **capacidad de la standby**, **errores**, **huecos**, **retrasos intencionados** y **competencia con consultas/backups** (aplicación).
- El lag debe supervisarse por rol de standby, con umbrales ligados al RPO/RTO y a la capacidad.

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Monitoring Primary, Physical Standby, and Snapshot Standby Databases](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database 19c Reference — V$DATAGUARD_STATS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-DATAGUARD_STATS.html)
- [Oracle Database 19c Reference — V$STANDBY_EVENT_HISTOGRAM](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-STANDBY_EVENT_HISTOGRAM.html)
- [Oracle Data Guard Broker 19c — Database Properties (ApplyLagThreshold, TransportLagThreshold)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices — Monitoring Data Guard / Redo Apply Performance](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
