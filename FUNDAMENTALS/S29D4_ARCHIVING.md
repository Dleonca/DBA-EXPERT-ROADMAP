# Archivado del WAL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** los parámetros de archivado (`archive_mode`, `archive_command`, `archive_library`, `archive_timeout`, `wal_keep_size`, `max_slot_wal_keep_size`) se presentaron en [S15D5](S15D5_PARAMETROS_SERVIDOR.md) (sección 2.3); los archivos de estado `.ready`/`.done` y el ciclo de vida de los segmentos, en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md); las alertas por fallo del archivado, en [S24D5](S24D5_LOGS.md) y [S26D1](S26D1_COMPARACION_PRODUCCION.md) (ejemplo 6.3). Este documento estudia el archivado **por dentro y como sistema**: para qué sirve (recuperación a un punto en el tiempo, réplicas, auditoría de cambios); el **proceso archivador** y su bucle (detección de segmentos, orden, reintentos, espera); el **contrato** que debe cumplir un comando o módulo de archivado (durabilidad, idempotencia, no sobrescribir); los **módulos de archivado** (15+) frente a los comandos; el archivado de los archivos de **historia** de líneas temporales y de los segmentos **parciales**; `archive_mode = always` en réplicas; la **capacidad** necesaria (el archivado debe ir más rápido que la generación de WAL); el lado de la **restauración** (`restore_command`, `archive_cleanup_command`); las herramientas habituales; la retención y la **verificación** del archivo; y los **modos de fallo**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El WAL de `pg_wal` solo se conserva hasta que los *checkpoints* lo hacen innecesario para la recuperación tras caída ([S29D2](S29D2_CHECKPOINTS.md)). Para poder **restaurar una copia base y reproducir todos los cambios posteriores** —hasta el final o hasta un instante concreto— hace falta guardar **todos** los segmentos en otro lugar: eso es el **archivado**.

El archivado continuo es la base de:

- la **recuperación a un punto en el tiempo** (PITR) tras errores humanos o corrupción lógica;
- las **copias de seguridad en caliente** coherentes (una copia base sin su WAL no sirve);
- la reconstrucción de **réplicas** que se quedaron atrás;
- el análisis de cambios pasados con `pg_waldump`.

Un archivado mal implementado es peligroso de dos formas: si **falla** y nadie lo detecta, `pg_wal` crece hasta llenar el volumen y el servidor se detiene; si **"funciona" sin garantías** (copias no duraderas, archivos sobrescritos), las copias parecen válidas hasta el día en que se necesitan.

---

## 2. Fundamentos y conceptos

### 2.1. El proceso archivador

| Paso | Detalle |
| --- | --- |
| 1. Segmento completo | Cuando un segmento se llena (o se fuerza un cambio), el proceso que lo cierra crea `pg_wal/archive_status/<segmento>.ready` |
| 2. Notificación | Se despierta al **archivador** (proceso auxiliar `archiver`) |
| 3. Búsqueda | El archivador busca archivos `.ready`, priorizando los **más antiguos** y los archivos de **historia**; desde la 15 mantiene una lista en memoria para no recorrer el directorio en cada iteración (importante con miles de segmentos pendientes) |
| 4. Archivar | Ejecuta `archive_command` (con `%p` ruta relativa y `%f` nombre) o llama al módulo `archive_library` |
| 5. Éxito | Si devuelve éxito, renombra `.ready` a **`.done`**: el segmento ya puede reciclarse o eliminarse tras el siguiente *checkpoint* |
| 6. Fallo | Reintenta el **mismo** segmento (no salta al siguiente: el orden importa); tras varios fallos seguidos, espera un tiempo (del orden de un minuto) y vuelve a intentarlo, registrando el error cada vez |
| Estadísticas | **`pg_stat_archiver`**: `archived_count`, `last_archived_wal`, `last_archived_time`, `failed_count`, `last_failed_wal`, `last_failed_time` |
| Título del proceso | `archiver last was 000000010000004A0000001B` |

### 2.2. El contrato del archivado

| Requisito | Por qué |
| --- | --- |
| **Devolver éxito solo si el archivo está guardado de forma duradera** (sincronizado en el destino) | Si devuelve éxito y el archivo se pierde (caída del servidor de archivo antes de sincronizar), el segmento se elimina de `pg_wal` y queda un **hueco** irreparable en la cadena |
| **No sobrescribir** un archivo existente con contenido distinto | Tras una restauración o una réplica promovida mal configurada, dos servidores podrían archivar segmentos con el mismo nombre: sobrescribir destruiría el archivo bueno |
| **Idempotencia**: si el archivo ya existe con el **mismo** contenido, devolver éxito | Un reintento tras una caída a mitad de archivado no debe bloquearse |
| Devolver error (≠ 0) ante cualquier fallo | PostgreSQL reintentará; nunca "tragarse" errores |
| Ser rápido | El archivado debe sostener el ritmo de generación de WAL |
| No depender de recursos interactivos | Se ejecuta sin terminal, como usuario `postgres` |

Un `archive_command = 'cp %p /archivo/%f'` **no** cumple el contrato: no sincroniza, sobrescribe y no comprueba nada. La documentación lo muestra solo como ilustración.

### 2.3. `archive_command` frente a `archive_library`

| Aspecto | `archive_command` | `archive_library` (15+) |
| --- | --- | --- |
| Mecanismo | Un proceso del SO (`system()`) por segmento | Módulo cargado en el archivador, con funciones de inicio, archivado y finalización |
| Coste | Crear un proceso por segmento: limita el rendimiento con mucho WAL | Sin procesos adicionales |
| Ejemplo incluido | — | `basic_archive` (*contrib*): copia a un directorio con sincronización y comprobación de existencia |
| Uso por herramientas | pgBackRest, WAL-G, Barman proporcionan comandos (a menudo con modo **asíncrono** y paralelo interno) | Herramientas que ofrezcan módulo |
| Exclusividad | No pueden configurarse ambos a la vez | — |

### 2.4. Archivos especiales

| Archivo | Archivado | Uso |
| --- | --- | --- |
| **`<timeline>.history`** | Sí, con prioridad | Historia de las líneas temporales: imprescindible para recuperar a través de promociones y PITR anteriores ([S29D5](S29D5_RECOVERY_INTERNALS.md)) |
| **`<segmento>.partial`** | Sí (al promover una réplica, el último segmento incompleto de la línea temporal antigua) | Evita colisiones con el segmento completo que podría archivar el antiguo primario |
| `<segmento>.<lsn>.backup` | Sí | Etiqueta de una copia base (inicio, fin, punto de *checkpoint*) |

### 2.5. `archive_mode`

| Valor | Comportamiento |
| --- | --- |
| `off` | Sin archivado |
| `on` | Archiva en el **primario**; en una réplica no archiva (salvo tras promoverse) |
| **`always`** | También archiva en las **réplicas** los segmentos recibidos o restaurados (permite archivar desde la réplica o tener un segundo archivo independiente) |

Cambiar `archive_mode` requiere **reinicio**; `archive_command` y `archive_library` se recargan. Un truco habitual: activar `archive_mode = on` desde el principio con un comando que devuelva éxito sin hacer nada (`/bin/true`) para poder activar el archivado real más tarde sin reiniciar (con la precaución de que, mientras tanto, no hay archivo).

### 2.6. `archive_timeout`

| Aspecto | Detalle |
| --- | --- |
| Función | Forzar un cambio de segmento si ha pasado ese tiempo desde el último y ha habido actividad |
| Uso | Sistemas con poca escritura: limitar cuánto WAL no archivado podría perderse si se pierde el servidor |
| Coste | Cada cambio forzado archiva un segmento **completo** (16 MB, aunque contenga poco): con valores muy bajos se archiva mucho espacio casi vacío (las herramientas suelen comprimirlo bien) |
| Alternativas | Replicación en *streaming* o `pg_receivewal` para un RPO de segundos sin forzar segmentos |

---

## 3. Arquitectura y componentes

### 3.1. Capacidad del archivado

| Condición | Consecuencia |
| --- | --- |
| Ritmo de archivado ≥ ritmo de generación de WAL | `pg_wal` estable |
| Ritmo de archivado < ritmo de generación (sostenido) | Acumulación de `.ready`, `pg_wal` creciendo, **retraso** del archivo (el RPO real empeora) |
| Archivado detenido (fallo) | `pg_wal` crece hasta llenar el volumen → `PANIC` y parada |

| Factor de capacidad | Mejora |
| --- | --- |
| Un proceso por segmento con `archive_command` | Herramientas con archivado **asíncrono y paralelo** (pgBackRest `archive-async`, WAL-G) o `archive_library` |
| Compresión | Reduce la transferencia (lz4, zstd) |
| Red y almacenamiento de destino | Ancho de banda y latencia suficientes |
| Picos de WAL (creación de índices, cargas, `VACUUM` de congelamiento) | Margen de capacidad y de espacio en `pg_wal` |

### 3.2. Retención en `pg_wal` y en el archivo

| Mecanismo | Retiene en `pg_wal` | Riesgo |
| --- | --- | --- |
| Archivado pendiente (`.ready`) | Hasta archivar | Fallo del archivado → volumen lleno |
| *Slots* de replicación | Hasta que el consumidor confirma | *Slot* abandonado → volumen lleno (limitar con `max_slot_wal_keep_size`) |
| `wal_keep_size` | Un mínimo fijo | — |
| `max_wal_size` / `min_wal_size` | Ciclo normal | — |

| Archivo | Retención |
| --- | --- |
| Política | Según la ventana de recuperación (por ejemplo, 14–35 días) y las copias base: el WAL anterior a la **copia base más antigua conservada** ya no sirve |
| Herramientas | pgBackRest, Barman y WAL-G gestionan la retención de copias y WAL juntas |
| `pg_archivecleanup` | Elimina del archivo los segmentos anteriores a uno dado (uso manual o como `archive_cleanup_command` en réplicas) |

### 3.3. El lado de la restauración

| Parámetro | Función |
| --- | --- |
| **`restore_command`** | Comando para **recuperar** un segmento del archivo durante la recuperación (`%f` nombre, `%p` ruta destino); debe devolver error si el archivo no existe (es normal al llegar al final del archivo) |
| `archive_cleanup_command` | En réplicas que leen de un archivo compartido, eliminar los segmentos que ya no necesita (con `%r`, el último segmento necesario) |
| `recovery_end_command` | Comando al terminar la recuperación |
| Orden de búsqueda en recuperación | Archivo (`restore_command`) → `pg_wal` local → *streaming* (en réplicas) ([S29D5](S29D5_RECOVERY_INTERNALS.md)) |

### 3.4. Herramientas

| Herramienta | Características del archivado |
| --- | --- |
| **pgBackRest** | `archive-push` con modo asíncrono y procesos paralelos, compresión, cifrado, repositorios locales y en la nube, verificación por suma de comprobación, `archive-get` para la restauración |
| **Barman** | Archivado por `archive_command` (`barman-wal-archive`) o por *streaming* (`pg_receivewal`), catálogo de copias |
| **WAL-G** | Archivado a almacenamiento de objetos, paralelo y comprimido |
| `pg_receivewal` | Recibe el WAL por el protocolo de replicación (*streaming*) en tiempo real, con *slot*: RPO cercano a cero |
| Servicios gestionados | Archivado integrado en la plataforma |

---

## 4. Funcionamiento interno

### 4.1. Un fallo de archivado de principio a fin

```text
Día 1 10:00  La credencial del almacenamiento de objetos caduca
      10:00  archive_command falla: LOG: archive command failed with exit code 1
             DETAIL: The failed archive command was: pgbackrest --stanza=erp archive-push pg_wal/0000000100000052000000A1
      10:01  Reintentos; WARNING: archiving write-ahead log file "...A1" failed too many times, will try again later
      ...    pg_stat_archiver.failed_count crece; last_archived_time se queda en 09:59
Día 3 14:20  pg_wal ocupa todo su volumen (los segmentos no archivados no se pueden reciclar)
      14:20  PANIC: could not write to file "pg_wal/xlogtemp.1234": No space left on device → servidor detenido
```

Detección temprana: alertas sobre `pg_stat_archiver` (fallos recientes, antigüedad de `last_archived_time`), número de `.ready` y ocupación de `pg_wal` ([S24D5](S24D5_LOGS.md)).

### 4.2. Por qué no hay que borrar segmentos de `pg_wal` a mano

Ante un volumen lleno, borrar segmentos de `pg_wal` puede eliminar WAL **necesario para la recuperación tras caída** (posterior al último *redo*), dejando el clúster irrecuperable, y siempre rompe la cadena del archivo. Las acciones correctas son: restaurar el archivado (o, si se acepta perder la cadena del archivo, desactivarlo con un comando que devuelva éxito y hacer después una copia base nueva), ampliar el volumen o eliminar el *slot* abandonado.

---

## 5. Conceptos técnicos importantes

### 5.1. Verificación del archivo

| Verificación | Cómo |
| --- | --- |
| Continuidad | Las herramientas comprueban que no hay huecos entre la copia base y el último segmento (`pgbackrest check`, `barman check`) |
| Integridad | Sumas de comprobación de cada segmento |
| **Restauración real** | Prueba periódica de PITR a un instante concreto ([S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md), sección 4.2) |
| Retraso | Diferencia entre el segmento actual y el último archivado |
| Prueba de archivado | `pgbackrest check` fuerza un cambio de segmento y verifica que llega al archivo |

### 5.2. Archivado de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle ([S20D4](S20D4_REDO_LOGS.md)) |
| --- | --- | --- |
| Unidad | Segmento de WAL (16 MB por defecto) | Grupo de *redo* lleno |
| Proceso | Archivador (uno), comando o módulo externo | ARCn (varios), integrado |
| Destinos | Los que implemente el comando o la herramienta | `LOG_ARCHIVE_DEST_n` (locales, FRA, Data Guard) |
| Catálogo | Herramientas externas | Archivo de control / catálogo de RMAN (`V$ARCHIVED_LOG`) |
| Fallo | `pg_wal` crece hasta llenarse | El cambio de grupo espera (`archiving needed`): la base se detiene antes, sin llenar disco |
| Forzar cambio | `archive_timeout`, `pg_switch_wal()` | `ARCHIVE_LAG_TARGET`, `ALTER SYSTEM SWITCH LOGFILE` |
| Retención | Herramienta de copias | RMAN (política de borrado) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado del archivado

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time,
       now() - last_archived_time AS desde_ultimo_archivado
FROM   pg_stat_archiver;

SELECT pg_walfile_name(pg_current_wal_lsn()) AS segmento_actual;
```

### 6.2. Segmentos pendientes de archivar

```sql
SELECT count(*) AS pendientes
FROM   pg_ls_archive_statusdir()
WHERE  name LIKE '%.ready';
```

(`pg_ls_archive_statusdir()` existe desde la 12; requiere privilegios de superusuario o `pg_monitor`.)

### 6.3. Módulo `basic_archive` (15+)

```ini
archive_mode = on
archive_library = 'basic_archive'
basic_archive.archive_directory = '/u06/archivo_wal/erp'
```

### 6.4. pgBackRest con archivado asíncrono (fragmento)

```ini
# postgresql.conf
archive_mode = on
archive_command = 'pgbackrest --stanza=erp archive-push %p'
```

```ini
# /etc/pgbackrest/pgbackrest.conf
[global]
repo1-path=/u06/pgbackrest
repo1-retention-full=4
compress-type=zst
archive-async=y
process-max=4
spool-path=/var/spool/pgbackrest

[erp]
pg1-path=/var/lib/postgresql/17/main
```

```bash
pgbackrest --stanza=erp check
```

### 6.5. Forzar un cambio de segmento

```sql
SELECT pg_switch_wal();        -- cierra el segmento actual (que se archivará)
```

### 6.6. Lado de la restauración

```ini
# En la instancia que se restaura (postgresql.conf o postgresql.auto.conf)
restore_command = 'pgbackrest --stanza=erp archive-get %f "%p"'
recovery_target_time = '2026-12-14 10:41:00+00'
recovery_target_action = 'pause'
```

---

## 7. Enfoque profesional DBA

- **Entender el bucle del archivador** (`.ready`/`.done`, orden, reintentos) y su relación con el reciclado de `pg_wal`.
- **Exigir el contrato** a cualquier comando o módulo: durabilidad, no sobrescribir, idempotencia, errores honestos; usar herramientas probadas.
- **Dimensionar la capacidad** del archivado por encima del ritmo de WAL en la punta, con modo asíncrono y compresión.
- **Vigilar** fallos, retraso y segmentos pendientes, con alertas tempranas, y dimensionar `pg_wal` con margen.
- **Conservar** los archivos de historia y los segmentos parciales, y alinear la retención del archivo con la de las copias base.
- **Verificar** el archivo y **ensayar** la restauración a un punto en el tiempo.
- **No borrar nunca** segmentos de `pg_wal` a mano.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `archive_command = 'cp ...'` | Archivos no duraderos, sobrescritos | Herramientas o `basic_archive` |
| Comando que devuelve 0 siempre | Huecos silenciosos | Errores honestos |
| Archivado sin alertas | Volumen lleno y parada | `pg_stat_archiver` y espacio |
| Archivado más lento que el WAL | Retraso creciente | Asíncrono, paralelo, compresión |
| Dos servidores archivando al mismo destino | Colisiones | Rutas por servidor y línea temporal, comandos que no sobrescriben |
| `archive_timeout` muy bajo | Mucho espacio en segmentos casi vacíos | Compresión o *streaming* |
| Retención del archivo menor que la de las copias base | Copias inutilizables | Gestión conjunta |
| Borrar segmentos de `pg_wal` | Clúster irrecuperable | Nunca |

---

## 9. Resumen conceptual

- El **archivado** guarda todos los segmentos del WAL fuera de `pg_wal`, base de la **recuperación a un punto en el tiempo**, de las copias en caliente y de la reconstrucción de réplicas.
- El **archivador** procesa los segmentos `.ready` en orden, ejecuta `archive_command` o el módulo `archive_library` (15+), los marca `.done` al tener éxito y **reintenta** sin saltarse ninguno si falla; `pg_stat_archiver` refleja su estado.
- El comando o módulo debe cumplir un **contrato**: éxito solo si el archivo es **duradero**, **no sobrescribir** contenido distinto e **idempotencia**.
- Se archivan también los archivos de **historia**, los segmentos **parciales** y las etiquetas de copia; `archive_mode = always` archiva en réplicas; `archive_timeout` fuerza cambios de segmento.
- El archivado debe ir **más rápido** que la generación de WAL; si falla, **`pg_wal` crece hasta detener el servidor**.
- En la restauración, **`restore_command`** recupera los segmentos; las herramientas (pgBackRest, Barman, WAL-G) aportan archivado asíncrono, compresión, retención y **verificación**.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/17/continuous-archiving.html)
- [PostgreSQL 17 — Archive Modules](https://www.postgresql.org/docs/17/archive-modules.html) y [basic_archive](https://www.postgresql.org/docs/17/basic-archive.html)
- [PostgreSQL 17 — Write Ahead Log: Archiving (parámetros)](https://www.postgresql.org/docs/17/runtime-config-wal.html#RUNTIME-CONFIG-WAL-ARCHIVING)
- [PostgreSQL 17 — `pg_stat_archiver`](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ARCHIVER-VIEW)
- [PostgreSQL 17 — pg_receivewal](https://www.postgresql.org/docs/17/app-pgreceivewal.html) y [pg_archivecleanup](https://www.postgresql.org/docs/17/pgarchivecleanup.html)
- [pgBackRest — User Guide](https://pgbackrest.org/user-guide.html)
