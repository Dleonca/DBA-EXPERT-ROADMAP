# *Checkpoints* por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la definición de *checkpoint*, sus parámetros (`checkpoint_timeout`, `max_wal_size`, `min_wal_size`, `checkpoint_completion_target`, `checkpoint_warning`, `checkpoint_flush_after`), los compromisos entre *checkpoints* frecuentes y espaciados y el procedimiento general se estudiaron en [S15D5](S15D5_PARAMETROS_SERVIDOR.md) (secciones 2.2 y 4.1, ejemplo 6.2); la escritura de búferes y las imágenes de página completa, en [S27D3](S27D3_BUFFER_MANAGER.md); el WAL, en [S29D1](S29D1_WAL.md). Este documento estudia el *checkpoint* **como algoritmo**: el **punto de *redo*** y por qué no coincide con el registro de *checkpoint*; las **fases** de `CreateCheckPoint` (determinación del *redo*, escritura de los búferes **ordenada y equilibrada** por tablespaces, **sincronización** con la cola de peticiones de `fsync`, registro, actualización de `pg_control`, reciclado de segmentos, truncado de SLRU); los **tipos** de *checkpoint* y sus banderas (por tiempo, por WAL, inmediato, forzado, de parada, de fin de recuperación); el **control del ritmo** (progreso por tiempo y por WAL); los **puntos de reinicio** (*restartpoints*) en las réplicas; la lectura detallada de `log_checkpoints`; la relación con el **tiempo de recuperación** y con el **volumen de WAL**; y una **metodología de ajuste** basada en el ritmo de generación de WAL. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El *checkpoint* es el mecanismo que **limita** dos cosas que, de otro modo, crecerían sin fin:

- el **WAL** que hay que conservar en `pg_wal` (solo hace falta el posterior al último *checkpoint* para la recuperación tras caída);
- el **tiempo de recuperación** (solo hay que reproducir el WAL desde el último *checkpoint*).

A cambio, escribe en disco todas las páginas sucias, y su primera modificación posterior obliga a registrar **imágenes de página completa** en el WAL. Un *checkpoint* mal ajustado produce **picos de E/S** que degradan las consultas, **WAL excesivo** que satura réplicas y archivado, o **recuperaciones** que tardan mucho más de lo aceptable.

---

## 2. Fundamentos y conceptos

### 2.1. El punto de *redo*

| Concepto | Detalle |
| --- | --- |
| **Punto de *redo*** | LSN desde el que habría que reproducir el WAL tras una caída; se fija **al inicio** del *checkpoint* (posición de inserción del WAL en ese momento) |
| Registro de *checkpoint* | Se escribe **al final**, cuando todas las páginas sucias al inicio ya están en disco; contiene el punto de *redo* y el estado (siguiente XID, OID, MultiXact, `oldestXid`...) |
| ¿Por qué no coinciden? | El *checkpoint* dura minutos (escritura repartida); mientras tanto, la actividad continúa. Todo lo modificado **antes** del punto de *redo* está garantizado en disco al terminar; lo posterior puede no estarlo y se reproduce desde el WAL |
| `pg_control` | Guarda la ubicación del **último registro de *checkpoint*** completado; la recuperación empieza leyendo ese registro para obtener su punto de *redo* |
| Imágenes completas | Se deciden comparando el `pd_lsn` de la página con el punto de *redo* actual: si la página no se ha modificado desde el *redo*, la siguiente modificación lleva imagen completa |

### 2.2. Fases de `CreateCheckPoint`

| Fase | Detalle |
| --- | --- |
| 1. Inicio | Determinar el tipo y las banderas; registrar el inicio (`checkpoint starting: time`) |
| 2. **Punto de *redo*** | Tomar la posición de inserción actual del WAL (en la 17+ se escribe un registro `XLOG_CHECKPOINT_REDO` que marca explícitamente la posición) |
| 3. Estructuras pequeñas | Volcar SLRU (`pg_xact`, `pg_commit_ts`, `pg_subtrans`, MultiXact), estado de *slots* de replicación, archivos de *snapshots* lógicos, estado de transacciones preparadas de larga duración |
| 4. **`BufferSync`** | Marcar con `BM_CHECKPOINT_NEEDED` todas las páginas sucias **en este momento**; **ordenarlas** por tablespace, relación, *fork* y bloque; escribirlas **intercalando tablespaces** para repartir la E/S entre dispositivos; pausar entre escrituras para cumplir el ritmo (§2.4) |
| 5. **Sincronización** (`ProcessSyncRequests`) | Ejecutar `fsync` de todos los archivos modificados desde el último *checkpoint* (registrados en la **cola de peticiones de sincronización** que todos los procesos alimentan al escribir) |
| 6. Registro | Escribir el registro de *checkpoint* en el WAL y sincronizarlo |
| 7. **`pg_control`** | Actualizar la ubicación del último *checkpoint* (escritura atómica de un archivo pequeño) |
| 8. Limpieza | **Reciclar o eliminar** segmentos de WAL anteriores al nuevo punto de *redo* (respetando archivado, *slots* y `wal_keep_size`); **truncar** `pg_xact`/`pg_subtrans`/MultiXact según los límites de congelamiento |
| 9. Fin | Registrar estadísticas (`checkpoint complete: ...`) |

### 2.3. Tipos de *checkpoint*

| Tipo / bandera | Origen | Ritmo |
| --- | --- | --- |
| **`time`** | Pasó `checkpoint_timeout` | Repartido |
| **`wal`** | El WAL desde el último *redo* se acerca a `max_wal_size` | Repartido (pero el intervalo es más corto de lo previsto) |
| **`immediate`** | `CHECKPOINT` manual, `pg_basebackup` con `--checkpoint=fast`, `CREATE DATABASE` (estrategia de copia de archivos) | **Sin pausas**: lo más rápido posible |
| `force` | Se ejecuta aunque no haya habido actividad | — |
| **`shutdown`** | Parada del servidor (modos *smart* y *fast*) | Inmediato; al terminar, la recuperación posterior es instantánea |
| **`end-of-recovery`** | Al terminar una recuperación (salvo promoción rápida, que lo hace después en segundo plano) | Inmediato |
| `wait` | El solicitante espera a que termine | — |
| Copia base | `pg_backup_start(fast => false)` | Repartido (la copia espera) |

Un `CHECKPOINT` manual antes de una parada planificada reduce la duración de la parada (el *checkpoint* de parada tendrá poco que escribir) ([S19D4](S19D4_STARTUP_SHUTDOWN.md), para el equivalente en Oracle).

### 2.4. Control del ritmo

El *checkpointer* compara su progreso (fracción de páginas escritas) con dos referencias y se adelanta si va retrasado:

| Referencia | Cálculo |
| --- | --- |
| **Tiempo** | Tiempo transcurrido / (`checkpoint_timeout` × `checkpoint_completion_target`) |
| **WAL** | WAL generado desde el *redo* / (WAL previsto por *checkpoint* × `checkpoint_completion_target`), donde el WAL previsto se estima a partir de `max_wal_size` y de la distancia media reciente |
| Decisión | Si el progreso de la escritura es mayor que ambas fracciones, **duerme** (hasta 100 ms) y absorbe peticiones de sincronización; si no, sigue escribiendo |

Consecuencia: con `checkpoint_completion_target = 0.9` y `checkpoint_timeout = 15min`, las escrituras se reparten en unos 13,5 minutos; pero si el WAL crece deprisa, el *checkpointer* acelera para terminar antes de llegar a `max_wal_size`.

### 2.5. `max_wal_size` como límite blando

| Aspecto | Detalle |
| --- | --- |
| Significado | Volumen de WAL **entre** *checkpoints* que dispara uno nuevo (no es un límite estricto del tamaño de `pg_wal`) |
| Tamaño real de `pg_wal` | Puede superarlo: WAL desde el *redo* del *checkpoint* anterior (hasta que el actual termina) + segmentos retenidos por archivado, *slots*, `wal_keep_size` + segmentos reciclados preparados |
| `min_wal_size` | Por debajo de este volumen, los segmentos antiguos se **reciclan** (renombran) en lugar de eliminarse: evita crear archivos en picos |
| `checkpoint_warning` | Si los *checkpoints* por WAL ocurren más a menudo que este valor (30 s), aviso en el registro |

---

## 3. Arquitectura y componentes

### 3.1. La cola de peticiones de sincronización

| Elemento | Detalle |
| --- | --- |
| Problema | Cuando un proceso escribe una página al archivo, esta queda en la caché del SO; alguien debe hacer `fsync` antes de considerar el *checkpoint* completo |
| Solución | Cada escritura registra una **petición** (archivo y segmento) en una cola de memoria compartida; el *checkpointer* la **absorbe** periódicamente en su tabla de pendientes y en la fase de sincronización hace `fsync` de cada archivo una sola vez |
| Cola llena | Si se llena, el proceso que escribe debe hacer el `fsync` él mismo; se ve en `pg_stat_io.fsyncs` de los procesos cliente (16+; en versiones anteriores, `pg_stat_bgwriter.buffers_backend_fsync`) |
| Error de `fsync` | Desde la 12, un fallo de `fsync` provoca un `PANIC` (no se puede confiar en reintentar tras un error de escritura del SO) ([S24D5](S24D5_LOGS.md)) |

### 3.2. Puntos de reinicio en las réplicas

| Aspecto | Detalle |
| --- | --- |
| *Restartpoint* | Equivalente al *checkpoint* en una réplica: escribe las páginas sucias y actualiza `pg_control` para que, si la réplica cae, su recuperación empiece más adelante |
| Cuándo | Solo puede hacerse en la posición de un **registro de *checkpoint* del primario** ya reproducido; se dispara por `checkpoint_timeout` o `max_wal_size` de la réplica |
| Consecuencia | Si el primario hace *checkpoints* poco frecuentes, la réplica no puede hacer *restartpoints* más frecuentes y acumula WAL |
| Estadísticas | `pg_stat_checkpointer.restartpoints_timed`, `restartpoints_req`, `restartpoints_done` (17+) |
| Registro | `restartpoint starting: time`, `restartpoint complete: ...`, `recovery restart point at 4A/...` |

### 3.3. Lectura de `log_checkpoints`

```text
LOG:  checkpoint starting: time
LOG:  checkpoint complete: wrote 412331 buffers (19.7%), wrote 12 SLRU buffers; 0 WAL file(s) added, 12 removed, 31 recycled;
      write=809.112 s, sync=1.204 s, total=810.880 s; sync files=402, longest=0.211 s, average=0.003 s;
      distance=3612331 kB, estimate=3702114 kB; lsn=4A/1B2C3D40, redo lsn=4A/0F00A1B8
```

| Campo | Lectura |
| --- | --- |
| `starting: time` / `wal` | Motivo: lo ideal es `time` en la mayoría |
| `wrote N buffers (X%)` | Páginas escritas y porcentaje de `shared_buffers` |
| `WAL file(s) added/removed/recycled` | Segmentos creados, eliminados y reciclados (`added` frecuente: `min_wal_size` pequeño) |
| `write` | Tiempo de escritura (≈ `checkpoint_timeout × completion_target` si va por tiempo) |
| **`sync`**, `longest`, `average` | Sincronización: segundos indican almacenamiento lento o demasiada *writeback* acumulada en el SO |
| `sync files` | Archivos sincronizados |
| **`distance`** | WAL generado entre los dos últimos *checkpoints* |
| `estimate` | Media móvil de la distancia, usada para el ritmo |
| `lsn`, `redo lsn` | Posición del registro de *checkpoint* y del punto de *redo* |

---

## 4. Funcionamiento interno

### 4.1. *Checkpoints* y tiempo de recuperación

| Factor | Efecto en la recuperación tras caída |
| --- | --- |
| WAL desde el último *redo* | Volumen a reproducir: hasta `max_wal_size` más el WAL del *checkpoint* en curso |
| Velocidad de reproducción | Un proceso (*startup*) aplica los registros; con precarga (15+) más rápido en almacenamiento con latencia ([S29D5](S29D5_RECOVERY_INTERNALS.md)) |
| Estimación grosera | Tiempo ≈ WAL a reproducir / velocidad de reproducción medida (por ejemplo, en una prueba de caída controlada) |

No existe en PostgreSQL un parámetro de "tiempo objetivo de recuperación" como `FAST_START_MTTR_TARGET` de Oracle ([S18D3](S18D3_PROCESOS_BACKGROUND.md)): se controla indirectamente con `checkpoint_timeout` y `max_wal_size`.

### 4.2. *Checkpoints* y volumen de WAL

Tras cada *checkpoint*, la primera modificación de cada página registra su imagen completa (8 KB, o menos comprimida). En una base con un conjunto de trabajo de 50 GB que se modifica de forma dispersa:

| Intervalo entre *checkpoints* | Imágenes completas por intervalo (orden de magnitud) |
| --- | --- |
| 5 minutos | Hasta 50 GB de imágenes cada 5 minutos si todas las páginas se tocan |
| 30 minutos | Las mismas páginas, una vez cada 30 minutos: hasta 6 veces menos WAL de imágenes |

Por eso espaciar los *checkpoints* reduce tanto el WAL (y con él la carga de réplicas, archivado y copias) como las escrituras repetidas de las mismas páginas.

---

## 5. Conceptos técnicos importantes

### 5.1. Metodología de ajuste

| Paso | Detalle |
| --- | --- |
| 1. Fijar el objetivo de recuperación | Tiempo máximo aceptable tras una caída (por ejemplo, 5 minutos) y comprobar la velocidad de reproducción |
| 2. Fijar `checkpoint_timeout` | Habitualmente 15–30 min, compatible con el objetivo |
| 3. Medir el ritmo de WAL | Distancia (`distance`) de los *checkpoints* por tiempo, o WAL por hora en la punta |
| 4. Fijar `max_wal_size` | Por encima del WAL generado en un `checkpoint_timeout` en la punta (con margen), para que casi todos sean por tiempo |
| 5. `min_wal_size` | Suficiente para que no se creen segmentos en los picos |
| 6. Compresión | `wal_compression = lz4`/`zstd` para reducir imágenes completas |
| 7. *Writeback* | `checkpoint_flush_after` y parámetros del núcleo para evitar picos de `sync` |
| 8. Verificar | `pg_stat_checkpointer` (`num_timed` frente a `num_requested`), `log_checkpoints` (`sync`, `distance`), latencia de las consultas durante los *checkpoints*, espacio de `pg_wal` |

### 5.2. *Checkpoints* de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 33) |
| --- | --- | --- |
| Tipo predominante | Completo periódico (por tiempo o WAL) | **Incremental** continuo (DBWn escribe según la cola de *checkpoint*) + completos en ocasiones concretas |
| Control | `checkpoint_timeout`, `max_wal_size`, `checkpoint_completion_target` | `FAST_START_MTTR_TARGET`, tamaño del *redo* |
| Imágenes completas tras el *checkpoint* | Sí | No |
| Bloqueo por *checkpoint* lento | No bloquea (más WAL en `pg_wal`) | `Checkpoint not complete` bloquea el cambio de grupo de *redo* ([S20D4](S20D4_REDO_LOGS.md)) |
| Réplicas | *Restartpoints* | La *standby* gestiona sus propios *checkpoints* durante la aplicación |

---

## 6. Ejemplos ilustrativos

### 6.1. Proporción de *checkpoints* por tiempo y su coste (17+)

```sql
SELECT num_timed, num_requested, num_done,
       ROUND(100.0 * num_requested / NULLIF(num_timed + num_requested, 0), 1) AS pct_por_wal,
       write_time / 1000 AS escritura_s, sync_time / 1000 AS sync_s,
       buffers_written, slru_written, stats_reset
FROM   pg_stat_checkpointer;
```

### 6.2. WAL generado por intervalo para dimensionar `max_wal_size`

```bash
grep "checkpoint complete" /var/log/postgresql/postgresql-*.log | \
  sed -E 's/.*distance=([0-9]+) kB.*/\1/' | sort -n | tail -5
# las distancias mayores en los checkpoints por tiempo indican el WAL por intervalo en la punta
```

Si la punta genera 6 GB por intervalo de 15 minutos, un `max_wal_size` de 8–10 GB deja casi todos los *checkpoints* por tiempo.

### 6.3. Configuración orientativa

```ini
checkpoint_timeout = 15min
max_wal_size = 10GB
min_wal_size = 2GB
checkpoint_completion_target = 0.9
wal_compression = lz4
log_checkpoints = on
```

### 6.4. *Checkpoint* manual antes de una parada planificada

```sql
CHECKPOINT;          -- inmediato; reduce el trabajo del checkpoint de parada
```

```bash
pg_ctl stop -m fast -D $PGDATA
```

### 6.5. Información del último *checkpoint*

```sql
SELECT checkpoint_lsn, redo_lsn, redo_wal_file, timeline_id, checkpoint_time
FROM   pg_control_checkpoint();
```

```bash
pg_controldata $PGDATA | grep -E "Latest checkpoint|REDO|Time of latest"
```

### 6.6. *Restartpoints* en una réplica (17+)

```sql
SELECT restartpoints_timed, restartpoints_req, restartpoints_done FROM pg_stat_checkpointer;
```

---

## 7. Enfoque profesional DBA

- **Entender el punto de *redo*** y las fases del *checkpoint* para interpretar `log_checkpoints` y `pg_control`.
- **Ajustar con método**: objetivo de recuperación, `checkpoint_timeout`, ritmo de WAL medido, `max_wal_size` con margen, `min_wal_size`, compresión, *writeback*.
- **Procurar que los *checkpoints* sean por tiempo** y vigilar los solicitados por WAL.
- **Vigilar la fase de sincronización** (`sync`, `longest`) como indicador del almacenamiento.
- **Recordar el efecto en el WAL** (imágenes completas) y en réplicas, archivado y copias.
- **Conocer los *restartpoints*** de las réplicas y su dependencia del primario.
- **Usar `CHECKPOINT` manual** antes de paradas planificadas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `max_wal_size` por defecto (1 GB) en sistemas con mucha escritura | *Checkpoints* por WAL continuos, WAL excesivo | Dimensionar con el ritmo medido |
| `checkpoint_timeout` muy largo | Recuperación larga, `pg_wal` grande | Equilibrio con el objetivo de recuperación |
| `checkpoint_completion_target` bajo | Ráfagas de escritura | 0,9 |
| `sync` de varios segundos | Bloqueos de E/S para las consultas | `*_flush_after`, núcleo, almacenamiento |
| `pg_wal` sin margen para `max_wal_size` + retenciones | Volumen lleno | Dimensionar el volumen |
| `CHECKPOINT` manual en horas punta | Pico de E/S | Solo antes de paradas o pruebas |
| *Checkpoints* poco frecuentes en el primario | Réplicas que no pueden hacer *restartpoints* | Coherencia de parámetros |

---

## 9. Resumen conceptual

- Un *checkpoint* garantiza en disco todas las páginas sucias existentes en su **punto de *redo*** (fijado al inicio) y escribe su **registro** al final; `pg_control` apunta al último completado.
- Sus fases: *redo*, SLRU y estructuras pequeñas, **`BufferSync`** (páginas ordenadas y repartidas entre tablespaces), **sincronización** de los archivos registrados en la **cola de peticiones**, registro, `pg_control`, **reciclado** de segmentos y **truncado** de SLRU.
- Hay *checkpoints* por **tiempo**, por **WAL**, **inmediatos**, de **parada** y de **fin de recuperación**; el ritmo se regula comparando el progreso con el **tiempo** y el **WAL** consumidos (`checkpoint_completion_target`).
- **`max_wal_size`** es un límite blando; las réplicas hacen ***restartpoints*** solo en las posiciones de *checkpoint* del primario.
- `log_checkpoints` informa de motivo, búferes, segmentos, tiempos de escritura y **sincronización** y **distancia** de WAL.
- Espaciar los *checkpoints* reduce escrituras e **imágenes completas** (WAL) a cambio de recuperaciones más largas; se ajustan midiendo el ritmo de WAL.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — WAL Configuration (checkpoints)](https://www.postgresql.org/docs/17/wal-configuration.html)
- [PostgreSQL 17 — CHECKPOINT](https://www.postgresql.org/docs/17/sql-checkpoint.html)
- [PostgreSQL 17 — `pg_stat_checkpointer`](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-CHECKPOINTER-VIEW)
- [PostgreSQL 17 — pg_controldata](https://www.postgresql.org/docs/17/app-pgcontroldata.html)
- [PostgreSQL — código fuente: `src/backend/postmaster/checkpointer.c`, `src/backend/access/transam/xlog.c` (`CreateCheckPoint`)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)
