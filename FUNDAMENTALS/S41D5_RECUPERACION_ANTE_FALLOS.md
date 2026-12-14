# Semana 41 · Día 5 — Backup y recuperación avanzada: Recuperación ante fallos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Recuperación ante fallos
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **recuperación ante fallos** es el conjunto de mecanismos, decisiones y procedimientos que permiten **devolver un servicio de base de datos a un estado correcto y operativo** después de un evento que lo ha interrumpido o ha dañado sus datos. Abarca desde la recuperación automática que PostgreSQL realiza al arrancar tras una caída, hasta la reconstrucción completa del servicio en otro sitio tras un desastre.

### 1.2 Propósito

- **Clasificar** el fallo correctamente: no se recupera igual una caída de proceso que un borrado accidental o un disco corrupto.
- **Elegir la estrategia** de menor pérdida de datos y menor tiempo de interrupción compatible con la situación.
- **Ejecutar** la recuperación sin agravar el daño.
- **Verificar** el resultado y **prevenir** la repetición.

### 1.3 Importancia y contexto

Esta semana se estudiaron las piezas: archivado de WAL, PITR, objetivos de recuperación y validación. Hoy se integran en una visión operativa: **ante un fallo concreto, ¿qué se hace?**. Es el tema más cercano a la realidad de una guardia: con presión de tiempo, información incompleta y riesgo de empeorar la situación con una acción precipitada.

La alta disponibilidad mediante réplicas (failover) se estudia en el mes 11; aquí se menciona como una de las opciones de recuperación, pero el foco está en la recuperación desde el propio servidor y desde backups.

---

## 2. Fundamentos y conceptos

### 2.1 RPO y RTO

| Concepto | Definición | Determinado por |
|---|---|---|
| **RPO** (*Recovery Point Objective*) | Pérdida máxima de datos aceptable, medida en tiempo | Archivado de WAL, replicación (síncrona o asíncrona), frecuencia de backups |
| **RTO** (*Recovery Time Objective*) | Tiempo máximo aceptable hasta recuperar el servicio | Tipo de fallo, tamaño de los datos, volumen de WAL a reaplicar, disponibilidad de réplicas, preparación del equipo |

Son **objetivos de negocio**: la arquitectura técnica debe diseñarse para cumplirlos, y las pruebas (día 4) para demostrarlo.

### 2.2 Clasificación de fallos

| Categoría | Ejemplos | ¿Datos en disco intactos? | Mecanismo principal |
|---|---|---|---|
| **Caída de la instancia** | Proceso terminado (OOM killer), `kill -9`, error interno, PANIC | Sí | **Recuperación tras caída** automática |
| **Caída del servidor** | Corte eléctrico, kernel panic, reinicio forzado | Sí (si el almacenamiento respeta la durabilidad) | Recuperación tras caída automática |
| **Agotamiento de recursos** | Disco lleno, `pg_wal` lleno, límite de wraparound de XID | Sí | Liberar el recurso y reiniciar / mantenimiento |
| **Pérdida de almacenamiento** | Disco o volumen destruido, `PGDATA` borrado | No | Restauración de backup + WAL, o failover |
| **Corrupción** | Páginas corruptas, índices inconsistentes, archivos dañados | Parcialmente | Aislar, reparar objetos, o restaurar |
| **Error lógico** | `DROP`, `DELETE`, `UPDATE` erróneos, despliegue defectuoso | Sí, pero con datos incorrectos | **PITR** (normalmente en servidor auxiliar) |
| **Compromiso de seguridad** | Ransomware, borrado malicioso | Incierto | Restauración desde backups aislados/inmutables, PITR |
| **Desastre del sitio** | Pérdida del centro de datos o región | No | Réplica o backups en otro sitio |

### 2.3 Recuperación tras caída (*crash recovery*)

Es la recuperación que PostgreSQL ejecuta **automáticamente** al arrancar si el clúster no se detuvo limpiamente:

1. Lee `global/pg_control`, que indica el estado del clúster y la ubicación del **último checkpoint**.
2. Lee el registro de checkpoint y obtiene el **punto de redo**.
3. **Reaplica** todo el WAL desde el punto de redo hasta el final del WAL disponible en `pg_wal/`.
4. Las transacciones confirmadas (cuyo commit está en el WAL) quedan visibles; las no confirmadas se consideran abortadas.
5. Realiza un checkpoint de fin de recuperación y abre la base de datos.

Gracias al WAL y a las **full page writes**, no se pierde ninguna transacción confirmada, siempre que el almacenamiento haya respetado los `fsync`. La **duración** depende de cuánto WAL hay desde el último checkpoint, por lo que está acotada por `checkpoint_timeout` y `max_wal_size`.

### 2.4 Qué hace PostgreSQL cuando un backend muere

Si un proceso backend termina de forma anormal (por ejemplo, señal `SIGKILL` del OOM killer o un fallo de segmentación), el **postmaster** no puede garantizar que la memoria compartida esté intacta. Por eso:

1. Termina **todos** los demás backends.
2. Reinicializa la memoria compartida.
3. Ejecuta una **recuperación tras caída**.
4. Vuelve a aceptar conexiones.

Para la aplicación, se ve como una desconexión masiva y una breve indisponibilidad. Es el comportamiento por defecto (`restart_after_crash = on`); en entornos gestionados por software de alta disponibilidad puede desactivarse para que sea ese software quien decida.

### 2.5 Principios de actuación

1. **No empeorar:** antes de actuar, preservar el estado (copias de `PGDATA` y logs cuando sea posible).
2. **Diagnosticar antes de reparar:** identificar la categoría del fallo con evidencia (logs del servidor, del sistema operativo, del almacenamiento).
3. **Elegir la opción de menor pérdida de datos** compatible con el RTO.
4. **Comunicar** el estado, las opciones y sus consecuencias a los responsables de negocio.
5. **Verificar** el resultado antes de devolver el servicio.
6. **Analizar la causa raíz** y prevenir la repetición.

---

## 3. Arquitectura: elementos que intervienen en la recuperación

### 3.1 Componentes del clúster relevantes

| Componente | Papel en la recuperación |
|---|---|
| **`pg_control`** | Estado del clúster, último checkpoint, parámetros críticos; si se daña, el clúster no arranca |
| **`pg_wal/`** | WAL local: imprescindible para la recuperación tras caída; puede contener WAL **aún no archivado** |
| **`pg_xact/`** | Estado de commit de las transacciones; su pérdida hace imposible determinar qué es visible |
| **Archivos de datos** (`base/`, tablespaces) | Contenido de tablas e índices |
| **Archivo de WAL** | Recuperación desde archivo, PITR |
| **Backups base** | Punto de partida de una restauración física |
| **Backups lógicos** | Recuperación de objetos concretos, migraciones |
| **Réplicas** | Failover rápido ante pérdida del primario (no protegen de errores lógicos) |

### 3.2 Opciones de recuperación por escenario

```text
                         ┌──────────────────────────┐
                         │      ¿Qué ha fallado?     │
                         └─────────────┬────────────┘
     ┌───────────────┬─────────────────┼───────────────────┬───────────────────┐
     ▼               ▼                 ▼                   ▼                   ▼
 Caída de       Recurso agotado   Almacenamiento     Corrupción          Error lógico /
 instancia o    (disco, XID)      perdido            detectada           malicioso
 servidor
     │               │                 │                   │                   │
     ▼               ▼                 ▼                   ▼                   ▼
 Arranque:       Liberar recurso   Failover a réplica  Aislar el alcance   PITR en servidor
 crash recovery  sin borrar WAL;   o restaurar backup  (checksums,         auxiliar → extraer
 automática      VACUUM (XID)      base + WAL          amcheck); reparar   y reintroducir;
                                   (+ WAL no archivado objeto o restaurar  o PITR del clúster
                                   si se conserva)                          completo
```

---

## 4. Funcionamiento interno: escenarios y procedimientos

### 4.1 Caída de la instancia o del servidor

**Síntomas:** la base de datos deja de responder; en el log aparece la terminación anómala o no hay log (caída del servidor).

**Procedimiento:**

1. Comprobar la causa en el log de PostgreSQL y del sistema (`dmesg`, journal): OOM killer, error de hardware, falta de espacio...
2. Corregir la causa inmediata si impide el arranque (por ejemplo, espacio en disco).
3. Arrancar PostgreSQL (o dejar que el servicio lo haga): la recuperación tras caída es **automática**.
4. Seguir el log: `database system was interrupted`, `redo starts at ...`, `redo done at ...`, `database system is ready to accept connections`.
5. Analizar la causa raíz (por ejemplo, memoria mal dimensionada, S39D3).

**Qué no hacer:** borrar `postmaster.pid` sin comprobar que no hay un postmaster en ejecución; eliminar archivos de `pg_wal`; ejecutar `pg_resetwal` "para que arranque".

### 4.2 `pg_wal` lleno

**Causas típicas:** archivado fallando (S41D1), slot de replicación inactivo reteniendo WAL, `max_wal_size` mayor que el volumen, pico de escritura excepcional.

**Efecto:** PostgreSQL no puede escribir WAL y se detiene con PANIC; no podrá arrancar hasta que haya espacio.

**Procedimiento:**

1. **No borrar segmentos de `pg_wal`**: muchos pueden ser imprescindibles para la recuperación tras caída o no estar archivados.
2. Liberar espacio de forma segura: ampliar el volumen, mover otros archivos del mismo sistema de archivos (logs, temporales), o, si `pg_wal` es un enlace a otro volumen, ampliar ese volumen.
3. Arrancar: la recuperación tras caída aplica el WAL.
4. Resolver la causa: reparar el archivado y dejar que se ponga al día; eliminar slots huérfanos (`pg_drop_replication_slot`) tras confirmar que no se necesitan; ajustar `max_slot_wal_keep_size`.
5. Vigilar que los segmentos `.ready` se archivan y el espacio se libera tras los siguientes checkpoints.

### 4.3 Riesgo de wraparound de XID

**Síntoma:** advertencias en el log (`database "x" must be vacuumed within N transactions`) y, si se alcanza el límite, rechazo de comandos que asignen nuevos XID (`database is not accepting commands that assign new transaction IDs to avoid wraparound data loss`).

**Procedimiento (resumen):**

1. Identificar las bases de datos y tablas con mayor `age(datfrozenxid)` / `age(relfrozenxid)`.
2. Eliminar lo que impide congelar: transacciones abiertas antiguas, transacciones preparadas huérfanas (`pg_prepared_xacts`), slots de replicación con `xmin` antiguo.
3. Ejecutar `VACUUM` (sin `FULL`) sobre las tablas más antiguas. Las versiones actuales de la documentación indican que puede hacerse en modo normal, sin necesidad del modo monousuario que se recomendaba antiguamente; debe consultarse la documentación de la versión en uso.
4. Revisar la configuración de autovacuum para que no vuelva a ocurrir.

Este escenario no requiere restaurar backups: es un fallo de **mantenimiento**, pero puede causar indisponibilidad total.

### 4.4 Pérdida del almacenamiento de datos

**Opciones, de menor a mayor RTO:**

1. **Failover a una réplica** (mes 11): si hay una réplica al día, promoverla. RPO: lo no replicado (cero con replicación síncrona).
2. **Restaurar backup base + WAL archivado** (recuperación completa, sin objetivo): se recupera hasta el último segmento archivado (o hasta el último WAL recibido por `pg_receivewal`).
3. **Restaurar el último backup lógico**: solo si no hay backups físicos; RPO = antigüedad del dump.

**Procedimiento de restauración física completa:**

1. Si el servidor original conserva **parte** del almacenamiento (por ejemplo, `pg_wal` en otro volumen intacto), **copiar los segmentos de WAL no archivados** antes de cualquier otra acción: permiten recuperar hasta el último instante.
2. Preparar un servidor con la misma versión mayor y la misma estructura de directorios (o mapeos de tablespaces).
3. Restaurar el backup base más reciente.
4. Colocar en `pg_wal/` los segmentos no archivados recuperados (si los hay).
5. Configurar `restore_command`, **sin objetivo** (recuperar todo), `recovery.signal`.
6. Arrancar, seguir la recuperación, verificar.
7. Redirigir la aplicación, reconfigurar réplicas y archivado, tomar un **nuevo backup base**.

### 4.5 Corrupción de datos

**Síntomas típicos:**

- `ERROR: invalid page in block N of relation base/16384/24611`
- `WARNING: page verification failed, calculated checksum X but expected Y`
- `ERROR: could not read block N in file "...": read only 0 of 8192 bytes`
- `ERROR: missing chunk number 0 for toast value ...`
- Resultados distintos para la misma consulta con y sin índice.

**Procedimiento:**

1. **Preservar evidencia**: copiar `PGDATA` (o al menos los archivos afectados) y los logs; revisar errores de hardware (`dmesg`, SMART, logs de la cabina). La causa más frecuente es el hardware o la capa de almacenamiento.
2. **Delimitar el alcance**: `pg_amcheck`, `pg_checksums --check` (con el clúster detenido, sobre una copia si es posible), identificación de objetos afectados (`pg_relation_filenode`, `pg_filenode_relation`).
3. **Elegir la reparación según el alcance:**

| Alcance | Opción |
|---|---|
| Solo un **índice** | `REINDEX` (preferiblemente `REINDEX ... CONCURRENTLY`) reconstruye el índice desde la tabla |
| Algunas **páginas de una tabla** | Recuperar la tabla desde un backup (PITR en auxiliar + extracción) y reemplazar los datos; o extraer las filas legibles de la tabla dañada |
| **Múltiples objetos** o catálogos | Restaurar el clúster desde backup + WAL (si la corrupción es posterior al backup) |
| **Corrupción en el backup también** | Buscar un backup anterior a la corrupción; recuperar lo posible y reconstruir el resto |

4. **Herramientas de último recurso** (solo con plena comprensión de sus consecuencias y tras preservar una copia):
   - **`zero_damaged_pages = on`**: al leer una página con cabecera dañada, la pone a cero en memoria, **perdiendo todas sus filas**, para poder continuar leyendo el resto.
   - **`ignore_checksum_failure = on`**: continúa ante un fallo de checksum, con riesgo de propagar datos corruptos.
   - Ambos sirven para **extraer** lo legible, no para "reparar".
5. Tras recuperar el servicio: corregir la causa (hardware, firmware, configuración de caché de escritura), y ejecutar comprobaciones completas.

### 4.6 Error lógico

Es el escenario de PITR (días 2 y 3):

1. **Determinar el alcance**: qué objetos y datos, desde cuándo, qué ha ocurrido después.
2. **Decidir** entre:
   - **PITR en servidor auxiliar + reintroducción** (habitual): conserva los cambios legítimos posteriores.
   - **PITR del clúster completo**: solo si el error afecta a todo o si los cambios posteriores no son válidos.
   - **Backup lógico**: si el objeto afectado se puede recuperar de un dump suficientemente reciente y la pérdida es aceptable.
3. Determinar el **objetivo exacto** (`pg_waldump`, logs, puntos de restauración).
4. Ejecutar, inspeccionar con `pause`, extraer, reintroducir, verificar.

**Importante:** las réplicas **no** protegen de errores lógicos; una réplica con retardo configurado (`recovery_min_apply_delay`) sí puede ofrecer una ventana para detener la aplicación antes de que el error llegue a ella.

### 4.7 Pérdida de `pg_wal` o de `pg_control`

- Si se pierde **`pg_wal`** con el servidor caído, la recuperación tras caída no es posible: los archivos de datos pueden estar inconsistentes. La opción correcta es **restaurar desde backup + WAL archivado**.
- **`pg_resetwal`** permite arrancar un clúster sin WAL válido, reinicializando el WAL y `pg_control`. La documentación advierte que el resultado puede contener datos **inconsistentes** y debe usarse solo como **último recurso** para extraer datos (con `pg_dump`) y reconstruir el clúster, nunca para continuar operando con él.

---

## 5. Conceptos técnicos importantes

### 5.1 Durabilidad y almacenamiento

La recuperación tras caída asume que lo que PostgreSQL sincronizó con `fsync` está realmente en almacenamiento persistente. Si:

- `fsync = off`, o
- la controladora usa caché de escritura volátil sin batería, o
- el sistema de virtualización ignora las sincronizaciones,

una caída puede dejar el clúster **corrupto** sin posibilidad de recuperación automática. La prevención está en la configuración (S39D4).

### 5.2 Duración de la recuperación tras caída

```text
WAL a reaplicar ≈ WAL generado desde el último checkpoint
                ≤ aproximadamente max_wal_size (o lo generado en checkpoint_timeout)
```

Checkpoints más espaciados reducen la E/S en operación normal pero alargan la recuperación tras caída. Es un equilibrio entre rendimiento y RTO ante caídas.

### 5.3 Preservar antes de actuar

En fallos con daño en disco (corrupción, pérdida parcial), muchas acciones son **irreversibles**: `pg_resetwal`, `zero_damaged_pages`, sobrescribir `PGDATA` con un backup. Copiar el estado dañado antes permite:

- Volver atrás si la acción empeora la situación.
- Extraer datos que no estén en ningún backup (por ejemplo, WAL no archivado).
- Analizar la causa raíz posteriormente.

### 5.4 Runbooks

Un **runbook** es un procedimiento documentado para un escenario concreto: síntomas, comprobaciones, decisiones, comandos, verificaciones, contactos y comunicación. Sus características deseables:

- Escrito antes del incidente y **probado** en simulacros.
- Con **puntos de decisión explícitos** (por ejemplo, "si la réplica está al día, failover; si no, restauración").
- Con la información necesaria **accesible sin el sistema caído** (rutas del repositorio, credenciales en una bóveda, contactos).
- Revisado tras cada incidente.

### 5.5 Post-mortem

Tras recuperar el servicio:

- **Cronología** de los hechos.
- **Causa raíz** y factores contribuyentes.
- **Impacto**: tiempo de indisponibilidad, datos perdidos o recuperados, frente a RPO y RTO.
- **Acciones** preventivas (monitorización, configuración, procedimientos, arquitectura).
- En formato **sin culpables** (*blameless*), orientado a mejorar el sistema.

---

## 6. Ejemplos ilustrativos

### 6.1 Log de una recuperación tras caída

```text
LOG:  database system was interrupted; last known up at 2026-12-18 03:12:44 UTC
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at B/7A0012F8
LOG:  invalid record length at B/7C3F1A20: expected at least 24, got 0
LOG:  redo done at B/7C3F19E8 system usage: CPU: user: 3.10 s, system: 1.22 s, elapsed: 9.84 s
LOG:  checkpoint starting: end-of-recovery immediate wait
LOG:  checkpoint complete: ...
LOG:  database system is ready to accept connections
```

**Interpretación:** tras una caída, PostgreSQL reaplicó unos 36 MB de WAL en 10 segundos. El mensaje `invalid record length ... got 0` **no es un error**: es la forma normal de detectar el final del WAL válido (a partir de ahí, el segmento contiene datos antiguos o ceros). Ninguna transacción confirmada se perdió.

### 6.2 Backend terminado por el OOM killer

```text
LOG:  server process (PID 48211) was terminated by signal 9: Killed
DETAIL:  Failed process was running: SELECT ... FROM ventas.pedidos p JOIN ...
LOG:  terminating any other active server processes
LOG:  all server processes terminated; reinitializing
LOG:  database system was interrupted; last known up at 2026-12-18 10:02:11 UTC
LOG:  database system was not properly shut down; automatic recovery in progress
...
LOG:  database system is ready to accept connections
```

```text
# dmesg / journal del sistema
Out of memory: Killed process 48211 (postgres) total-vm:..., anon-rss:31877412kB ...
```

**Interpretación:** una consulta consumió ~30 GB de memoria privada y el kernel terminó su proceso; PostgreSQL reinició todos los backends por seguridad. La recuperación es automática; la acción correctiva es evitar que vuelva a ocurrir (configuración de `work_mem`, número de conexiones, `vm.overcommit_memory = 2`, revisión de la consulta).

### 6.3 Diagnóstico de `pg_wal` lleno

```sql
-- Tras liberar espacio y arrancar: ¿qué retiene WAL?
SELECT slot_name, slot_type, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retenido
FROM   pg_replication_slots
ORDER  BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;

SELECT last_archived_wal, last_failed_wal, last_failed_time FROM pg_stat_archiver;
```

```text
 slot_name        | slot_type | active | wal_status | wal_retenido
------------------+-----------+--------+------------+--------------
 replica_antigua  | physical  | f      | extended   | 182 GB
```

**Interpretación:** un slot de una réplica retirada retiene 182 GB de WAL. Tras confirmar que la réplica ya no existe, se elimina el slot (`SELECT pg_drop_replication_slot('replica_antigua');`) y el WAL se recicla en los siguientes checkpoints. Prevención: `max_slot_wal_keep_size` y alertas sobre slots inactivos.

### 6.4 Identificar el objeto afectado por un error de página

```text
ERROR:  invalid page in block 18231 of relation base/16384/24611
```

```sql
-- En la base de datos con OID 16384:
SELECT pg_filenode_relation(0, 24611)::regclass AS relacion;
--  relacion
-- ----------------------------
--  ventas.pedidos_cliente_idx
```

**Interpretación:** el bloque dañado pertenece a un **índice**. La reparación es reconstruirlo desde la tabla (`REINDEX INDEX CONCURRENTLY ventas.pedidos_cliente_idx;`), tras comprobar que la tabla está íntegra (`pg_amcheck` o `verify_heapam`). Si el objeto fuera una tabla, se evaluaría la recuperación desde backup. (El primer argumento `0` indica el tablespace por defecto de la base de datos.)

### 6.5 Extraer lo legible de una tabla dañada (último recurso)

```sql
-- En una COPIA del clúster dañado, nunca sobre el único ejemplar
SET zero_damaged_pages = on;   -- requiere superusuario
COPY ventas.pedidos TO '/rescate/pedidos_legibles.csv' WITH (FORMAT csv);
```

**Qué representa:** las páginas que no superan la verificación (cabecera dañada o, con checksums activos, checksum incorrecto) se ponen a cero en memoria al leerlas y sus filas se pierden; el resto se exporta. Después se compara con la versión recuperada mediante PITR para reconstruir la tabla lo mejor posible. Es una técnica de rescate, no de reparación. La alternativa `ignore_checksum_failure` hace lo contrario: usa la página aunque su checksum no coincida, con el riesgo de leer datos corruptos.

### 6.6 Recuperación completa tras perder el volumen de datos (conservando `pg_wal`)

```bash
# 1. Rescatar el WAL no archivado del volumen superviviente
mkdir -p /rescate/pg_wal
cp -a /pgwal/17/main/0000000* /rescate/pg_wal/

# 2. Restaurar el backup base más reciente en el nuevo volumen
tar -C /pgdata/17/main -xf /backups/fisicos/2026-12-17/base.tar
rm -rf /pgdata/17/main/pg_wal/*

# 3. Aportar el WAL no archivado
cp -a /rescate/pg_wal/* /pgdata/17/main/pg_wal/

# 4. Recuperación completa desde el archivo, sin objetivo
echo "restore_command = 'cp /archivo_wal/db01/%f %p'" >> /pgdata/17/main/postgresql.auto.conf
touch /pgdata/17/main/recovery.signal
pg_ctl -D /pgdata/17/main start
```

**Qué representa:** el WAL archivado lleva el clúster hasta el último segmento archivado, y los segmentos rescatados de `pg_wal` permiten avanzar hasta el último cambio escrito antes del fallo. Así el RPO efectivo puede ser prácticamente cero aunque el archivado vaya con retraso. Los segmentos del archivo y de `pg_wal` se usan según disponibilidad: el servidor busca primero con `restore_command` y después en `pg_wal`.

### 6.7 Estructura de un runbook (fragmento)

```text
RUNBOOK DB-03 — Pérdida del almacenamiento de datos del primario (db01)

Síntomas: errores de E/S en el log; volumen /pgdata no accesible; alertas de la cabina.

1. Declarar incidente y avisar a: [guardia infraestructura], [responsable aplicación].
2. ¿Réplica db02 disponible y con lag < 1 min? (consultar panel X)
     SÍ → ejecutar RUNBOOK HA-01 (failover). Fin.
     NO → continuar.
3. Preservar: copiar /pgwal/17/main a /rescate (si el volumen es accesible).
4. Provisionar volumen nuevo (procedimiento INF-12).
5. Restaurar último backup base: ruta y comandos en anexo A.
6. Aportar WAL rescatado; restore_command (anexo B); recovery.signal; arrancar.
7. Verificar: log sin errores, consistencia, comprobaciones del anexo C.
8. Abrir a la aplicación (cambiar DNS/VIP, anexo D).
9. Reconfigurar archivado y réplica; nuevo backup base.
10. Registrar tiempos y abrir post-mortem.

RPO esperado: ≤ 1 min.  RTO esperado: ≤ 2 h (último simulacro: 1 h 21 min).
```

**Qué representa:** un procedimiento concreto, con decisiones explícitas, referencias a otros procedimientos y objetivos medidos en simulacros.

---

## 7. Comparación con Oracle Database

| Escenario | PostgreSQL | Oracle Database |
|---|---|---|
| Caída de instancia | Crash recovery automática desde el último checkpoint | **Instance recovery** automática (roll forward con redo online + rollback con undo) |
| Pérdida de un archivo de datos | Restaurar el clúster completo (+ WAL) | Restaurar y recuperar **solo ese datafile** (con la base de datos abierta, según el caso) |
| Bloques corruptos | Reindexar, extraer, restaurar el clúster | **Block media recovery** (RMAN `RECOVER ... BLOCK`) |
| Error lógico | PITR (en auxiliar) | Flashback Query/Table/Drop/Database, TSPITR, `RECOVER TABLE`, DBPITR |
| Diagnóstico asistido | Logs, `pg_amcheck` | **Data Recovery Advisor** (RMAN `LIST FAILURE`, `ADVISE FAILURE`; desaprobado en versiones recientes), alert log, ADR |
| Pérdida de logs online | Restaurar desde backup + archivo | Recuperación incompleta y `OPEN RESETLOGS`, según el grupo afectado |

Oracle ofrece recuperación física a nivel de datafile y bloque; en PostgreSQL la unidad física es el clúster, lo que hace más relevantes las réplicas y el PITR en servidores auxiliares. Oracle se estudia en la semana 43.

---

## 8. Enfoque profesional DBA

- **Clasificar el fallo antes de actuar**, con evidencia de los logs de PostgreSQL, del sistema operativo y del almacenamiento.
- **Preservar** el estado dañado y el WAL no archivado antes de cualquier acción irreversible.
- **Conocer el comportamiento automático** (crash recovery, reinicio tras muerte de un backend) para no interferir con él.
- **Nunca borrar archivos de `pg_wal`, `pg_xact` u otros directorios internos** para "liberar espacio" o "arreglar" un arranque.
- **Reservar `pg_resetwal`, `zero_damaged_pages` e `ignore_checksum_failure`** para rescate de datos, sobre copias y con plena comprensión de sus consecuencias.
- **Mantener runbooks** por escenario, probados en simulacros, accesibles aunque el sistema esté caído.
- **Conocer el RPO y el RTO reales** de cada sistema (medidos, no supuestos) y comunicarlos.
- **Comunicar** opciones y consecuencias a negocio cuando la recuperación implique pérdida de datos.
- **Realizar post-mortems** y convertir sus conclusiones en monitorización, configuración y procedimientos.
- **Diseñar para la recuperación:** checksums de datos, durabilidad del almacenamiento, archivado fuera del servidor, réplicas, backups inmutables fuera del sitio.

---

## 9. Consideraciones técnicas

- **La recuperación tras caída solo es fiable si el almacenamiento respeta `fsync`.**
- **Las réplicas replican los errores lógicos y, en algunos casos, la corrupción lógica**; no sustituyen a los backups.
- **El WAL no archivado del servidor dañado** puede ser la diferencia entre perder minutos o nada.
- **`pg_resetwal` produce clústeres potencialmente inconsistentes**: extraer datos y reconstruir.
- **`zero_damaged_pages` elimina filas** de forma silenciosa al leer páginas dañadas.
- **Reiniciar repetidamente** un servidor que falla puede destruir evidencia y agravar daños en el almacenamiento.
- **Los fallos de almacenamiento** suelen afectar a varias capas: verificar también backups y réplicas que compartan infraestructura.
- **Tras cualquier recuperación con nueva timeline**, las réplicas existentes pueden necesitar reconstruirse (o `pg_rewind`, que se estudiará en el mes 11).
- **Dependencia de versión:** mensajes de log, recomendaciones sobre wraparound y herramientas (`pg_amcheck` desde PG 14, `pg_combinebackup` desde PG 17) varían; usar la documentación de la versión desplegada.

---

## 10. Resumen conceptual

- La recuperación ante fallos empieza por **clasificar** el fallo: caída, recurso agotado, pérdida de almacenamiento, corrupción, error lógico, compromiso de seguridad o desastre del sitio.
- **Caídas** de instancia o servidor: **recuperación tras caída automática** desde el último checkpoint, sin pérdida de transacciones confirmadas si el almacenamiento es duradero.
- **Recursos agotados** (`pg_wal` lleno, wraparound): liberar el recurso y corregir la causa, **sin borrar WAL**.
- **Pérdida de almacenamiento:** failover a réplica o **backup base + WAL archivado + WAL no archivado rescatado**.
- **Corrupción:** preservar, delimitar con checksums y `amcheck`, reparar por objeto (REINDEX) o restaurar; las herramientas de rescate son último recurso.
- **Errores lógicos:** **PITR**, normalmente en servidor auxiliar.
- **Principios:** no empeorar, diagnosticar antes de reparar, menor pérdida de datos compatible con el RTO, comunicar, verificar y aprender (post-mortem).
- **Runbooks probados** y RPO/RTO **medidos** convierten la recuperación en un proceso predecible.

---

## 11. Referencias y documentación

- [Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
- [WAL Configuration (checkpoints y recuperación)](https://www.postgresql.org/docs/current/wal-configuration.html)
- [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Routine Vacuuming — Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [Developer Options (zero_damaged_pages, ignore_checksum_failure)](https://www.postgresql.org/docs/current/runtime-config-developer.html)
- [Error Handling (restart_after_crash, data_sync_retry)](https://www.postgresql.org/docs/current/runtime-config-error-handling.html)
- [pg_resetwal](https://www.postgresql.org/docs/current/app-pgresetwal.html)
- [pg_amcheck](https://www.postgresql.org/docs/current/app-pgamcheck.html)
- [REINDEX](https://www.postgresql.org/docs/current/sql-reindex.html)
- [Managing Kernel Resources — Linux Memory Overcommit](https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)
- [Replication Slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
- [PostgreSQL Wiki — Corruption](https://wiki.postgresql.org/wiki/Corruption)
- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
