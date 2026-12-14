# Semana 47 · Día 4 — Replicación y alta disponibilidad: Apply services

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Apply Services (servicios de aplicación de redo)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Los **servicios de aplicación** (*Apply Services*) son el componente de Data Guard que **aplica en la base de datos standby el redo recibido** de la primaria, para mantenerla transaccionalmente coherente con ella. Existen dos modalidades:

| Modalidad | Standby | Mecanismo |
|---|---|---|
| **Redo Apply** | Física | **Recuperación de medios** continua: aplica los cambios de bloques del redo directamente a los datafiles |
| **SQL Apply** | Lógica | **Extrae** del redo las operaciones lógicas (con tecnología LogMiner), las transforma en sentencias SQL y las **ejecuta** |

### 1.2 Propósito

- Mantener la standby **al día**, minimizando el **apply lag** y, con él, el tiempo de failover (RTO).
- Proporcionar datos **actualizados** para consultas en la standby (Active Data Guard).
- Permitir un **retraso intencionado** de la aplicación como protección frente a errores lógicos.
- Detectar **problemas** (datafiles ausentes, corrupción, NOLOGGING) antes de que afecten a un failover.

### 1.3 Importancia y contexto

El día 3 trató cómo llega el redo a la standby; hoy, cómo se aplica. Un redo recibido pero no aplicado no se pierde, pero **retrasa el failover** (hay que aplicarlo antes de abrir) y deja **desactualizadas** las consultas en la standby. Además, la aplicación es donde aparecen muchos de los problemas operativos de Data Guard (MRP detenido por errores, datafiles mal creados, bloques sin redo).

---

## 2. Fundamentos y conceptos

### 2.1 Redo Apply

Es la **recuperación de medios** (semana 43) aplicada de forma continua:

- El proceso **MRP0** (*Managed Recovery Process*) coordina la recuperación.
- Procesos **PRnn** leen y aplican el redo en **paralelo** (varios bloques a la vez), agrupando los cambios por bloque.
- La standby está **montada** (o abierta en solo lectura con Active Data Guard).
- Cualquier tipo de dato y operación se aplica, porque se trabaja a nivel de bloque.

### 2.2 Aplicación en tiempo real (*real-time apply*)

| Modo | La aplicación usa... | Retraso típico |
|---|---|---|
| **Basado en archived logs** | Logs completos, una vez archivados en la standby | Al menos un log completo |
| **Tiempo real** | El redo **a medida que llega** a los standby redo logs | Segundos o menos |

Desde 12c, si existen standby redo logs, `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE` usa **tiempo real por defecto** (la antigua cláusula `USING CURRENT LOGFILE` ya no es necesaria y está desaprobada).

### 2.3 Retraso intencionado

- Atributo **`DELAY=minutos`** en el destino de transporte de la primaria: el redo se **envía** inmediatamente, pero la standby espera ese tiempo antes de **aplicarlo**.
- Protege frente a **errores lógicos** (un `DROP TABLE` puede detenerse antes de llegar a la standby).
- Alternativa en entornos con Flashback Database: no usar retraso y, ante un error, hacer **flashback** de la standby a un momento anterior (más flexible, sin penalizar el RTO).
- `RECOVER MANAGED STANDBY DATABASE NODELAY` ignora el retraso (por ejemplo, para un failover).

### 2.4 Active Data Guard: consultas durante la aplicación

- Con la standby en **READ ONLY WITH APPLY**, las consultas ven un estado **consistente** de los datos: el último SCN aplicado de forma coherente (*query SCN*), que avanza a medida que se aplica el redo.
- **`STANDBY_MAX_DATA_DELAY`** (parámetro de sesión) permite a una sesión exigir un retraso máximo: si la standby va más atrasada, la consulta falla en lugar de devolver datos antiguos; con valor 0, la consulta espera a que la standby esté sincronizada con la primaria (requiere configuración síncrona).
- A diferencia de PostgreSQL (S44D2), las consultas en Active Data Guard **no bloquean** la aplicación del redo de la misma manera (no hay cancelaciones por conflictos de snapshot), gracias al modelo de consistencia de lectura de Oracle basado en undo.

### 2.5 SQL Apply (standby lógica)

- El proceso **LSP0** (*Logical Standby Process*) coordina; procesos *reader*, *preparer*, *builder*, *analyzer*, *coordinator* y *applier* extraen y aplican transacciones.
- La standby lógica está **abierta en lectura/escritura**: puede tener índices, vistas materializadas y tablas adicionales.
- **Limitaciones:** no soporta todos los tipos de datos ni todas las operaciones (consultar `DBA_LOGSTDBY_UNSUPPORTED`); requiere *supplemental logging* y claves para identificar filas.
- Uso típico actual: **actualizaciones de versión en rolling** (*transient logical standby*, `DBMS_ROLLING`), más que como standby permanente.

---

## 3. Arquitectura y componentes

### 3.1 Procesos de Redo Apply

```text
Standby redo logs / archived logs
            │
            ▼
   PR00 (lector / log merger) ── lee el redo, lo distribuye
            │
     ┌──────┼──────┬──────┐
     ▼      ▼      ▼      ▼
   PR01   PR02   PR03   ...      ← procesos de aplicación (por bloques)
     │      │      │
     ▼      ▼      ▼
            Datafiles de la standby

   MRP0 coordina; checkpoints de recuperación (restartpoints) periódicos
```

- El grado de paralelismo se ajusta automáticamente según las CPU; puede indicarse con `PARALLEL n`.
- **Multi-Instance Redo Apply** (12.2+, standby en RAC): la aplicación se reparte entre **varias instancias** de la standby (`INSTANCES ALL`), acelerándola para primarias con mucha carga de redo.

### 3.2 Comandos de control de Redo Apply

| Sentencia | Efecto |
|---|---|
| `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT [FROM SESSION];` | Inicia la aplicación en segundo plano (tiempo real si hay SRLs) |
| `... DISCONNECT NODELAY` | Inicia ignorando el `DELAY` configurado |
| `... PARALLEL n` | Grado de paralelismo |
| `... USING INSTANCES ALL` (RAC, 12.2+) | Multi-Instance Redo Apply |
| `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;` | Detiene la aplicación |
| `RECOVER MANAGED STANDBY DATABASE UNTIL ...` | Aplicar hasta un punto (por ejemplo, para extraer datos antes de un error) |

Con el Broker, la aplicación se controla mediante el estado de la base de datos (`APPLY-ON`, `APPLY-OFF`) en lugar de estas sentencias.

### 3.3 Vistas de supervisión

| Vista | Información |
|---|---|
| `V$DATAGUARD_STATS` | `apply lag`, `apply finish time` (tiempo estimado para aplicar el redo recibido), `transport lag` |
| `V$RECOVERY_PROGRESS` | Tasa de aplicación (activa y media), redo aplicado, último SCN/tiempo aplicado |
| `V$DATAGUARD_PROCESS` | MRP0 y PRnn: acción actual, thread, secuencia, bloque |
| `V$ARCHIVED_LOG` (`APPLIED`) | Logs aplicados |
| `V$STANDBY_EVENT_HISTOGRAM` | Distribución histórica del `apply lag` |
| `V$DATABASE` (`CURRENT_SCN` en la standby) | SCN aplicado |
| Alert log de la standby | Inicio/fin de la aplicación, logs aplicados, errores |

---

## 4. Funcionamiento interno

### 4.1 Ciclo de aplicación

1. RFS escribe el redo recibido en un standby redo log.
2. PR00 lee el redo (del SRL en curso en tiempo real, o de archived logs para huecos y retrasos).
3. Los cambios se agrupan por bloque y se distribuyen a los procesos de aplicación.
4. Cada proceso lee el bloque (desde el buffer cache o disco), aplica los cambios y lo escribe (de forma diferida, como en la primaria).
5. MRP0 avanza el **SCN aplicado** y, periódicamente, realiza puntos de control de la recuperación.
6. Con Active Data Guard, el *query SCN* avanza y las consultas ven los nuevos datos.

### 4.2 Errores que detienen la aplicación

| Situación | Síntoma | Resolución |
|---|---|---|
| Datafile añadido con `STANDBY_FILE_MANAGEMENT=MANUAL` | `ORA-01111`/`ORA-01110`, archivo `UNNAMEDnnnnn` | `ALTER SYSTEM SET standby_file_management=MANUAL`; `ALTER DATABASE CREATE DATAFILE '...UNNAMED...' AS '<ruta>'` (o `AS NEW`); volver a `AUTO`; reanudar |
| Sin espacio en la standby para un datafile nuevo | Error de creación de archivo | Añadir espacio; reanudar |
| Hueco de redo no resuelto | La aplicación espera un log que no llega | Resolver el hueco (día 3) |
| Corrupción en un bloque del redo o de un datafile | Errores de recuperación | Analizar; recuperar bloques o datafiles desde la primaria (`RESTORE ... FROM SERVICE`) |
| Escrituras perdidas detectadas (`DB_LOST_WRITE_PROTECT`) | `ORA-00752` (lost write en la primaria) | Situación grave: la primaria tiene datos incoherentes; evaluar failover a la standby |
| Operaciones NOLOGGING | Bloques marcados inválidos (no detiene la aplicación) | Recuperar los datafiles afectados desde la primaria |

### 4.3 Actualizar una standby muy retrasada o con huecos irrecuperables

Cuando faltan archived logs que ya no existen, o el retraso es enorme, es más rápido **actualizar la standby con un incremental** que aplicar (o recuperar) todo el redo:

- **18c+:** `RECOVER STANDBY DATABASE FROM SERVICE <primaria>;` (RMAN): calcula el SCN de la standby, toma de la primaria por la red un backup **incremental** desde ese SCN, lo aplica, actualiza el control file de la standby y la deja lista para reanudar la aplicación.
- **Versiones anteriores:** procedimiento manual: `BACKUP INCREMENTAL FROM SCN` en la primaria, copia, `CATALOG`, `RECOVER DATABASE NOREDO` en la standby, y restauración del control file de standby.

Es el equivalente Oracle a "rebobinar/reconstruir" un standby en PostgreSQL, pero **incremental**.

### 4.4 Flashback de la standby

Con Flashback Database en la standby:

- Se puede llevar la standby a un **punto anterior** (por ejemplo, para examinar datos antes de un error lógico) sin afectar a la primaria; al reanudar la aplicación, vuelve a avanzar.
- Tras un **flashback de la primaria** o un **failover**, la standby puede **seguir** a la nueva incarnation haciendo flashback a un SCN anterior al `RESETLOGS` y reanudando la aplicación, en lugar de reconstruirse.

---

## 5. Conceptos técnicos importantes

### 5.1 Apply lag y RTO

```text
Tiempo de failover ≈ detección + aplicación del redo pendiente (apply finish time) + apertura
```

- **`apply finish time`** en `V$DATAGUARD_STATS` estima cuánto tardaría la standby en aplicar todo el redo ya recibido: es el componente de aplicación del RTO.
- Un `DELAY` de 4 horas implica que, en un failover, habría que aplicar hasta 4 horas de redo (salvo que se renuncie a ese redo, lo que implicaría pérdida de datos).

### 5.2 Rendimiento de la aplicación

| Factor | Influencia |
|---|---|
| Tasa de redo de la primaria | La aplicación debe sostenerla en los picos |
| E/S de la standby | Lecturas aleatorias de bloques a modificar y escrituras |
| CPU | Procesos de aplicación en paralelo |
| Memoria (buffer cache) | Bloques ya en caché se aplican sin lectura |
| Tipo de carga | Cargas masivas con muchos bloques dispersos son más costosas |
| Consultas en la standby (ADG) | Compiten por E/S y CPU |
| RAC en la standby | Multi-Instance Redo Apply para cargas muy altas |

MAA recomienda que la standby tenga capacidad equivalente a la primaria y medir la **tasa de aplicación** (`V$RECOVERY_PROGRESS`) frente a la **tasa de redo** en el pico.

### 5.3 Detección de escrituras perdidas

Con `DB_LOST_WRITE_PROTECT` (S43D5), la primaria registra en el redo las versiones de los bloques que **lee**; la standby, al aplicar, compara esa información con sus propios bloques. Si detecta que la primaria leyó una versión **anterior** a la que debería (una escritura que el almacenamiento confirmó pero no persistió), lo señala con `ORA-00752`. Es uno de los mecanismos con los que Data Guard protege frente a corrupciones silenciosas del almacenamiento de la primaria.

### 5.4 SQL Apply y transiciones

- Las standbys lógicas pueden tener **skip rules** (`DBMS_LOGSTDBY.SKIP`) para no aplicar ciertos esquemas o tablas.
- Sus errores (por ejemplo, operaciones no soportadas) pueden detener SQL Apply; se gestionan con `DBA_LOGSTDBY_EVENTS` y procedimientos de `DBMS_LOGSTDBY`.
- Una standby física puede convertirse temporalmente en lógica para una actualización en rolling y volver a física (*transient logical standby*).

---

## 6. Ejemplos ilustrativos

### 6.1 Iniciar y detener Redo Apply

```sql
-- Standby montada o abierta en solo lectura
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;

-- Detener (por ejemplo, para mantenimiento o para abrir en solo lectura sin ADG)
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
```

**Qué representa:** el control básico de la aplicación. Con standby redo logs, la aplicación es en tiempo real.

### 6.2 Estado de la aplicación

```sql
SELECT name, value, time_computed
FROM   v$dataguard_stats
WHERE  name IN ('transport lag', 'apply lag', 'apply finish time');
```

```text
NAME               VALUE           TIME_COMPUTED
------------------ --------------- --------------------
transport lag      +00 00:00:00    12/23/2026 16:20:11
apply lag          +00 00:07:42    12/23/2026 16:20:11
apply finish time  +00 00:03:15.2  12/23/2026 16:20:11
```

**Interpretación:** la standby ha recibido todo el redo (sin riesgo de pérdida), pero va 7 min 42 s atrasada en la aplicación; aplicar lo pendiente tardaría unos 3 minutos. En un failover ahora mismo, el RTO aumentaría en esos 3 minutos. Hay que investigar por qué la aplicación no sigue el ritmo.

### 6.3 Tasa de aplicación

```sql
SELECT item, units, sofar, total, timestamp
FROM   v$recovery_progress
WHERE  item IN ('Active Apply Rate', 'Average Apply Rate', 'Maximum Apply Rate', 'Redo Applied', 'Last Applied Redo')
ORDER  BY start_time DESC;
```

```text
ITEM                UNITS        SOFAR
------------------- ------------ ----------
Active Apply Rate   KB/sec            41210
Average Apply Rate  KB/sec            38904
Maximum Apply Rate  KB/sec            96120
Redo Applied        Megabytes        912004
Last Applied Redo   SCN+Time     ...
```

**Interpretación:** la standby aplica en promedio ~38 MB/s y como máximo ~96 MB/s. Si los picos de redo de la primaria (día 3: 68 MB/s) superan la tasa sostenida, el `apply lag` crece en esos picos.

### 6.4 Datafile `UNNAMED` por gestión manual

```text
-- Alert log de la standby
File #48 added to control file as 'UNNAMED00048' because the parameter STANDBY_FILE_MANAGEMENT is set to MANUAL
MRP0: Background Media Recovery terminated with error 1274
ORA-01274: cannot add data file that was originally created as '+DATA/ORCL_MAD/DATAFILE/ventas_2027.301.1151000001'
```

```sql
-- Corrección en la standby
ALTER DATABASE CREATE DATAFILE '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/UNNAMED00048' AS NEW;
ALTER SYSTEM SET standby_file_management = AUTO SCOPE = BOTH;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

**Qué representa:** con gestión manual, la aplicación se detuvo al llegar la creación de un datafile; se crea el archivo (en la ubicación OMF por defecto con `AS NEW`), se corrige el parámetro y se reanuda. Lección: `STANDBY_FILE_MANAGEMENT=AUTO`.

### 6.5 Actualizar una standby con un hueco irrecuperable (18c+)

```text
-- En la standby (montada), con RMAN conectado a ella como target
RMAN> RECOVER STANDBY DATABASE FROM SERVICE ORCL_MAD;
```

```text
Starting recover at 23-DEC-26
...
starting incremental datafile backup set restore from service ORCL_MAD
...
Finished recover at 23-DEC-26
```

```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

**Qué representa:** en lugar de reconstruir la standby, RMAN obtiene de la primaria un incremental desde el SCN de la standby y lo aplica, saltando el hueco de archived logs perdidos. La salida real incluye más pasos (restauración del control file de standby, catalogación de archivos).

### 6.6 Consultas con frescura garantizada (Active Data Guard)

```sql
-- En una sesión de la standby
ALTER SESSION SET standby_max_data_delay = 5;
SELECT SUM(importe) FROM ventas.pedidos WHERE fecha = TRUNC(SYSDATE);
-- Si la standby va más de 5 s atrasada:
-- ORA-03172: STANDBY_MAX_DATA_DELAY of 5 seconds exceeded
```

**Qué representa:** la aplicación de informes recibe un error explícito en lugar de datos más antiguos de lo tolerable, y puede reintentar o consultar la primaria.

### 6.7 Retraso intencionado y consulta antes de un error

```sql
-- En la primaria: aplicar con 120 minutos de retraso en la standby ORCL_LIS
ALTER SYSTEM SET log_archive_dest_3 =
  'SERVICE=ORCL_LIS ASYNC DELAY=120 VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_LIS' SCOPE = BOTH;
```

```sql
-- Ante un DROP TABLE erróneo en la primaria a las 10:05, en ORCL_LIS (que va 2 h atrás):
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
-- Avanzar justo hasta antes del error
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE UNTIL TIME '2026-12-23 10:04:59';
ALTER DATABASE OPEN READ ONLY;
-- Extraer la tabla (Data Pump a través de un enlace de base de datos, o exportación)
```

**Qué representa:** la standby con retraso actúa como "máquina del tiempo" de dos horas. Tras extraer los datos, se vuelve a montar y se reanuda la aplicación normal. Con Flashback Database en la standby, se obtendría lo mismo sin retraso permanente. (Abrir en solo lectura y luego reanudar la aplicación implica Active Data Guard si se hacen a la vez.)

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Apply Services | PostgreSQL |
|---|---|---|
| Mecanismo físico | Redo Apply: MRP0 + PRnn en paralelo | Proceso startup único (con prefetch, PG 15+) |
| Multi-instancia | Multi-Instance Redo Apply (RAC) | No aplicable |
| Tiempo real | Con standby redo logs | Por defecto (streaming) |
| Retraso intencionado | `DELAY` en el destino | `recovery_min_apply_delay` en el standby |
| Consultas durante la aplicación | Active Data Guard (licencia), sin cancelaciones por conflictos de snapshot | Hot standby (incluido), con conflictos y cancelaciones |
| Exigir frescura | `STANDBY_MAX_DATA_DELAY` | No nativo (`remote_apply` en el primario o lógica de la aplicación) |
| Actualizar standby atrasada | `RECOVER STANDBY DATABASE FROM SERVICE` (incremental) | `pg_rewind` o reconstrucción con `pg_basebackup` |
| Standby lógica | SQL Apply | Replicación lógica (otro mecanismo) |

---

## 8. Enfoque profesional DBA

- **Mantener la aplicación en tiempo real** (SRLs) y supervisar `apply lag` y `apply finish time`.
- **Dimensionar la standby** para sostener la tasa de aplicación en los picos (y consultas ADG).
- **Usar `STANDBY_FILE_MANAGEMENT=AUTO`** y FORCE LOGGING para evitar detenciones y bloques inválidos.
- **Conocer la recuperación** de una standby con huecos irrecuperables (`RECOVER STANDBY DATABASE FROM SERVICE`).
- **Evaluar `DELAY` frente a Flashback** para la protección contra errores lógicos.
- **Controlar el uso de Active Data Guard** (licencias) y ofrecer `STANDBY_MAX_DATA_DELAY` a las aplicaciones que lo necesiten.
- **Activar `DB_LOST_WRITE_PROTECT`** según las recomendaciones MAA.
- **Revisar el alert log** de la standby como parte de la supervisión diaria.

---

## 9. Consideraciones técnicas

- **Un error en la aplicación** detiene MRP: el redo se sigue recibiendo pero no se aplica (el RTO crece).
- **`USING CURRENT LOGFILE`** está desaprobado: la aplicación en tiempo real es la predeterminada con SRLs.
- **`DELAY`** aumenta el RTO de failover si se quiere aplicar todo el redo.
- **Active Data Guard** es necesario para consultar mientras se aplica.
- **SQL Apply** no soporta todos los tipos de datos ni operaciones.
- **Multi-Instance Redo Apply** requiere standby en RAC (12.2+).
- **`RECOVER STANDBY DATABASE FROM SERVICE`** requiere 18c+.
- **La tasa de aplicación** debe medirse en los picos, no en promedio.

---

## 10. Resumen conceptual

- Los **Apply Services** aplican en la standby el redo recibido: **Redo Apply** (física) o **SQL Apply** (lógica).
- **Redo Apply** es recuperación de medios continua con **MRP0** y procesos **PRnn** en paralelo; con standby redo logs, en **tiempo real**.
- **`DELAY`** introduce un retraso intencionado de aplicación; **Flashback Database** es una alternativa más flexible.
- Con **Active Data Guard**, la standby se consulta en **READ ONLY WITH APPLY**; **`STANDBY_MAX_DATA_DELAY`** permite exigir frescura.
- Se supervisa con **`V$DATAGUARD_STATS`** (`apply lag`, `apply finish time`), **`V$RECOVERY_PROGRESS`** y **`V$DATAGUARD_PROCESS`**.
- Errores típicos: datafiles `UNNAMED`, falta de espacio, huecos, corrupción, escrituras perdidas.
- Una standby con huecos irrecuperables se actualiza con **`RECOVER STANDBY DATABASE FROM SERVICE`** (18c+).

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Apply Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Concepts and Administration — Managing Physical and Snapshot Standby Databases](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Concepts and Administration — SQL Apply Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database Backup and Recovery Reference — RECOVER (STANDBY DATABASE FROM SERVICE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [Oracle Database 19c Reference — V$DATAGUARD_STATS, V$RECOVERY_PROGRESS, STANDBY_MAX_DATA_DELAY](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database High Availability Overview and Best Practices — Redo Apply Performance](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
