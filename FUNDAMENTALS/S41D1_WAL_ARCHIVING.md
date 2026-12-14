# Semana 41 · Día 1 — Backup y recuperación avanzada: WAL archiving

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** WAL archiving (archivado continuo del WAL)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

El **archivado de WAL** (*WAL archiving* o *continuous archiving*) es el mecanismo por el cual PostgreSQL **copia cada segmento completo del Write-Ahead Log a un repositorio externo** (el **archivo de WAL**) antes de reutilizarlo o eliminarlo. El resultado es una secuencia ininterrumpida de todos los cambios realizados en el clúster desde un momento dado.

### 1.2 Propósito

Combinado con un **backup base** (semana 40), el archivo de WAL permite:

- **Restaurar el clúster hasta el último cambio archivado**, no solo hasta el momento del backup.
- **Recuperar a un punto en el tiempo** (PITR, día 2): volver al instante anterior a un error.
- **Completar backups físicos** tomados con `-X none` o con herramientas que dependen del archivo.
- **Alimentar réplicas** que se ponen al día a partir del archivo cuando el streaming no está disponible.

### 1.3 Importancia y contexto

Sin archivado de WAL, la pérdida máxima de datos (RPO) es la distancia entre backups. Con archivado, el RPO baja a **minutos o segundos**. Por eso, en cualquier base de datos de producción con requisitos de recuperación serios, el archivado de WAL es **la pieza central de la estrategia de backup física**.

A la vez, es una pieza delicada: si el archivado falla y nadie lo detecta, el WAL se acumula en el servidor hasta **llenar el disco y detener PostgreSQL**; y si se archiva de forma no duradera, el backup puede ser inservible justo cuando se necesita.

---

## 2. Fundamentos y conceptos

### 2.1 Repaso: el WAL

- Todo cambio se registra en el **WAL** antes de aplicarse a los archivos de datos.
- El WAL es un flujo continuo identificado por **LSN** (*Log Sequence Number*), almacenado en `pg_wal/` como **segmentos** de tamaño fijo (16 MB por defecto; se fija en `initdb --wal-segsize`).
- Tras cada **checkpoint**, los segmentos anteriores al punto de redo ya no son necesarios para la recuperación tras caída y PostgreSQL los **recicla** (los renombra para reutilizarlos) o los **elimina**.

El archivado interviene **entre** "segmento completado" y "segmento reciclado": PostgreSQL no recicla un segmento hasta que se ha archivado con éxito.

### 2.2 Nomenclatura de segmentos

```text
000000010000000A0000003F
└──┬───┘└──┬───┘└──┬───┘
timeline  log id  número de segmento dentro del "log id"
```

- Los 8 primeros dígitos hexadecimales son la **timeline**.
- Los 16 siguientes identifican la posición en el flujo de WAL.
- El archivo de WAL también contiene:
  - Archivos de **historia de timeline** (`00000002.history`), que registran en qué LSN nació cada timeline.
  - Archivos de **backup** (`...0000003F.00000028.backup`), que marcan el inicio y fin de un backup base.
  - Segmentos **parciales** (`.partial`), generados al cambiar de timeline o por `pg_receivewal`.

### 2.3 Archivado basado en segmentos

El archivado clásico copia **segmentos completos**. Consecuencia directa:

- Un segmento solo se archiva cuando **se llena** (16 MB) o cuando se fuerza un cambio de segmento.
- En un sistema con poca actividad, un segmento puede tardar horas en llenarse; los cambios de ese periodo **no estarían archivados**.
- **`archive_timeout`** fuerza un cambio de segmento si ha pasado ese tiempo desde el último, acotando el RPO. Cada cambio forzado archiva un segmento de 16 MB (aunque contenga pocos datos), por lo que valores muy bajos aumentan el volumen del archivo.

### 2.4 Archivado por streaming

La alternativa para un RPO cercano a cero es **recibir el WAL en tiempo real** por el protocolo de replicación con **`pg_receivewal`**, que escribe segmentos en un directorio a medida que llegan los registros (el segmento en curso con sufijo `.partial`). Se estudia en la sección 4.4.

### 2.5 Requisitos de un archivado correcto

| Requisito | Significado |
|---|---|
| **Completitud** | No puede faltar ningún segmento: un hueco corta la cadena; nada posterior al hueco es recuperable desde backups anteriores |
| **Durabilidad** | Un segmento solo debe darse por archivado cuando está **persistido** en el destino (sincronizado a disco o confirmado por el almacenamiento remoto) |
| **No sobrescritura** | Nunca sobrescribir un archivo existente con contenido distinto: puede indicar dos clústeres archivando en el mismo lugar |
| **Separación** | El archivo debe estar **fuera del servidor** de base de datos (y preferiblemente fuera del sitio): perder el servidor no debe implicar perder el archivo |
| **Retención coherente** | Conservar todo el WAL desde el **backup base más antiguo** que se quiera poder usar |

---

## 3. Arquitectura y componentes

### 3.1 Componentes

```text
                    ┌────────────────────────── Servidor PostgreSQL ───────────────────────────┐
 Sesiones ──► WAL ─►│ pg_wal/                                                                   │
                    │   000000010000000A0000003F  (completo)                                    │
                    │   000000010000000A00000040  (en uso)                                      │
                    │   archive_status/                                                          │
                    │       000000010000000A0000003F.ready   ← pendiente de archivar            │
                    │       000000010000000A0000003E.done    ← ya archivado                     │
                    │                                                                           │
                    │ proceso archiver ── ejecuta archive_command / archive_library ──┐        │
                    └─────────────────────────────────────────────────────────────────│────────┘
                                                                                      ▼
                                                               ┌───────────────────────────────┐
                                                               │ Archivo de WAL                │
                                                               │ (NFS, servidor de backups,    │
                                                               │  almacenamiento de objetos)   │
                                                               └───────────────────────────────┘
```

| Componente | Función |
|---|---|
| **`archive_mode`** | Activa el archivado: `off`, `on`, `always` (también archiva en un standby lo que recibe). Requiere **reinicio** |
| **Proceso `archiver`** | Proceso de fondo que detecta segmentos pendientes y los archiva |
| **`archive_command`** | Comando de shell que copia un segmento al archivo |
| **`archive_library`** (PG 15+) | Alternativa: módulo cargable que implementa el archivado sin lanzar un proceso de shell por segmento |
| **`pg_wal/archive_status/`** | Archivos de estado `.ready` (pendiente) y `.done` (archivado) |
| **`archive_timeout`** | Fuerza cambio de segmento tras un tiempo máximo |
| **`pg_stat_archiver`** | Vista con estadísticas del archivado |
| **`pg_receivewal`** | Cliente que recibe WAL por streaming y lo guarda en un directorio |

### 3.2 `archive_command`

Se ejecuta con la shell del sistema para cada segmento. Marcadores:

- **`%p`**: ruta del archivo a archivar, relativa al directorio de datos (p. ej., `pg_wal/000000010000000A0000003F`).
- **`%f`**: nombre del archivo, sin ruta.
- `%%`: un `%` literal.

**Contrato:** el comando debe devolver **código de salida 0 solo si el archivo quedó archivado de forma segura**; cualquier otro código indica fallo, y PostgreSQL **reintentará** el mismo segmento más tarde (los segmentos se archivan en orden; no se avanza mientras uno falla).

### 3.3 `archive_library` (PG 15+)

Permite usar un **módulo de archivado** cargado en el proceso archiver, en lugar de un comando de shell:

- Evita el coste de crear un proceso por segmento (relevante con alto volumen de WAL).
- PostgreSQL incluye el módulo de ejemplo **`basic_archive`** (`archive_library = 'basic_archive'`, con `basic_archive.archive_directory`), que copia a un directorio con escritura duradera.
- Las herramientas de backup de terceros pueden ofrecer sus propios módulos o comandos.
- `archive_command` y `archive_library` no deben configurarse a la vez (PostgreSQL lo rechaza).

### 3.4 Archivado en standbys

- Con `archive_mode = on`, un standby **no archiva** (el primario es responsable).
- Con `archive_mode = always`, el standby archiva los segmentos que recibe o restaura. Útil para tener el archivo alimentado desde la réplica (reduciendo carga en el primario) o para tener un archivo independiente por sitio. Requiere cuidar que primario y standby no escriban en el **mismo** destino con contenidos diferentes.

---

## 4. Funcionamiento interno

### 4.1 Ciclo de vida de un segmento

1. El servidor escribe registros de WAL en el segmento actual.
2. Al **llenarse** (o al forzarse el cambio con `archive_timeout` o `pg_switch_wal()`), se pasa al siguiente segmento y se crea `archive_status/<segmento>.ready`.
3. El **archiver** detecta el `.ready` y ejecuta `archive_command` (o la función del módulo de `archive_library`).
4. Si el comando devuelve 0, el archiver renombra el estado a `.done`.
5. En el siguiente **checkpoint**, los segmentos marcados `.done` y anteriores al punto de redo se **reciclan o eliminan** (según `min_wal_size`/`max_wal_size`).
6. Si el comando falla, el segmento permanece `.ready`; el archiver espera y lo **reintenta** (los fallos se registran en el log y en `pg_stat_archiver`). Los segmentos siguientes **no se archivan** hasta que este se archive.

### 4.2 Consecuencia del fallo sostenido

Mientras un segmento no se archiva, **ninguno** de los posteriores puede reciclarse. El directorio `pg_wal/` crece sin límite:

```text
Fallo del destino de archivado
        ▼
Segmentos .ready acumulándose en pg_wal/
        ▼
Volumen de pg_wal lleno
        ▼
PostgreSQL no puede escribir WAL → PANIC → la instancia se detiene
```

Este es uno de los incidentes más frecuentes en PostgreSQL. La prevención es **monitorizar** `pg_stat_archiver` y el espacio de `pg_wal`. La solución, al producirse, es **reparar el archivado** (no borrar segmentos manualmente: eliminar archivos de `pg_wal` puede hacer el clúster irrecuperable).

### 4.3 Archivos de timeline e historia

Cuando una recuperación termina (PITR, promoción de un standby), se crea una **nueva timeline** y un archivo `0000000N.history`. Ese archivo **se archiva** igual que los segmentos y es imprescindible para recuperaciones posteriores que atraviesen el cambio de timeline. El archivo de WAL debe tratarlo con el mismo cuidado que los segmentos.

### 4.4 `pg_receivewal`: archivado por streaming

`pg_receivewal` se conecta como cliente de replicación física y recibe el WAL **a medida que se genera**:

- Escribe en un directorio local los segmentos; el segmento en curso tiene sufijo `.partial` y se renombra al completarse.
- Con un **slot de replicación** (`-S`, creado con `--create-slot`), el servidor conserva el WAL que `pg_receivewal` aún no ha recibido, aunque se desconecte temporalmente.
- Con **`--synchronous`**, confirma (`flush`) cada escritura inmediatamente; si además se configura como standby síncrono (incluyendo su `application_name` en `synchronous_standby_names`), los commits del primario **esperan** a que el WAL esté en el receptor: RPO cero, a costa de latencia en cada commit y de que una caída del receptor bloquee los commits.
- Admite compresión (`--compress`).

Puede usarse **en lugar de** `archive_command` o **además** de él.

### 4.5 Cambio de segmento forzado

- **`archive_timeout = N`**: si en N segundos no se ha cambiado de segmento y hubo actividad, se fuerza el cambio.
- **`SELECT pg_switch_wal();`**: fuerza un cambio inmediato (por ejemplo, justo antes de una intervención, para que todo lo anterior quede archivado). Devuelve el LSN final del segmento cerrado.
- `pg_backup_stop()` también fuerza un cambio de segmento para que el WAL del backup quede completo y archivable.

---

## 5. Conceptos técnicos importantes

### 5.1 Durabilidad del destino

Un `cp` a un sistema de archivos local o NFS devuelve éxito cuando los datos están en la caché del sistema operativo, **no necesariamente en disco**. Si el servidor de destino cae justo después, el segmento puede perderse o quedar truncado, mientras PostgreSQL ya lo dio por archivado y lo recicló. Por eso:

- Los módulos y herramientas profesionales sincronizan (`fsync`) el archivo y su directorio antes de devolver éxito.
- Con almacenamiento de objetos (S3 y similares), el éxito se basa en la confirmación del servicio.
- El ejemplo `cp` de la documentación es **didáctico**, no una configuración de producción.

### 5.2 Comprobación de existencia

La documentación recomienda que el comando **falle si el archivo ya existe** en el destino, para no sobrescribir el archivo de otro clúster o de otra timeline. Matiz: si el archivo existe **con contenido idéntico** (por ejemplo, el archiver reintenta tras haber copiado pero antes de registrar el éxito), lo correcto es devolver **éxito**; si existe con contenido distinto, **error**. Las herramientas especializadas implementan esta lógica.

### 5.3 Volumen del archivo y compresión

- El volumen archivado diario equivale a la **generación de WAL** (ver S39, capacity planning) más los segmentos forzados por `archive_timeout`.
- Los segmentos se comprimen muy bien cuando están parcialmente vacíos (cambios forzados), pero PostgreSQL **no** pone a cero el resto del segmento reciclado por defecto (`wal_init_zero` afecta a segmentos nuevos), por lo que la compresión varía.
- `wal_compression` (PG 15+: `pglz`, `lz4`, `zstd`) reduce el tamaño de las imágenes completas de páginas en el WAL, y por tanto el volumen archivado.

### 5.4 Retención

```text
Backups base:  B1 (día 1) ─────── B2 (día 8) ─────── B3 (día 15)
WAL archivado: ├─────────────────────────────────────────────────►
                ▲
         Para poder restaurar desde B1 y avanzar hasta hoy,
         hay que conservar TODO el WAL desde el inicio de B1.
```

- El WAL anterior al **inicio del backup base más antiguo conservado** ya no es útil y puede eliminarse.
- Eliminar WAL sin coordinarlo con los backups rompe la recuperación.
- Herramientas como `pg_archivecleanup` (pensada sobre todo para standbys) o la gestión de retención de pgBackRest/Barman aplican esta lógica.

### 5.5 Monitorización

| Indicador | Fuente | Alerta |
|---|---|---|
| Fallos de archivado | `pg_stat_archiver.failed_count`, `last_failed_wal`, `last_failed_time` | Cualquier fallo reciente sin éxito posterior |
| Retraso del archivado | Número de `.ready` en `archive_status`, o diferencia entre el WAL actual y `last_archived_wal` | Varios segmentos pendientes |
| Espacio de `pg_wal` | Sistema de archivos | Umbral de ocupación |
| Edad del último archivado | `now() - last_archived_time` | Mayor que `archive_timeout` + margen en sistemas activos |
| Continuidad del archivo | Comprobación de huecos en la secuencia del repositorio | Cualquier hueco |
| Espacio del repositorio | Almacenamiento del archivo | Umbral y tendencia |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración didáctica (documentación oficial)

```ini
# postgresql.conf
wal_level       = replica
archive_mode    = on
archive_command = 'test ! -f /mnt/archivo_wal/%f && cp %p /mnt/archivo_wal/%f'
archive_timeout = 300
```

**Qué representa:** archiva cada segmento en `/mnt/archivo_wal`, fallando si el archivo ya existe. Ilustra el contrato (`%p`, `%f`, código de salida), pero `cp` no garantiza la durabilidad del archivo en destino ni gestiona el caso de "archivo idéntico ya existente". `archive_mode` requiere reiniciar; `archive_command` solo recargar.

### 6.2 Archivado con el módulo `basic_archive` (PG 15+)

```ini
# postgresql.conf
archive_mode   = on
archive_library = 'basic_archive'
basic_archive.archive_directory = '/mnt/archivo_wal'
```

**Qué representa:** archivado sin lanzar un proceso de shell por segmento; el módulo copia a un archivo temporal, lo sincroniza a disco y lo renombra, y trata como éxito el caso de un archivo idéntico ya existente. Es un módulo de referencia: en producción se suele usar el mecanismo de la herramienta de backup elegida.

### 6.3 Archivado delegado en una herramienta de backup

```ini
# postgresql.conf (ejemplo con pgBackRest, herramienta de terceros)
archive_mode    = on
archive_command = 'pgbackrest --stanza=principal archive-push %p'
```

**Qué representa:** el patrón habitual en producción: la herramienta comprime, cifra si se configura, envía al repositorio (local, remoto o almacenamiento de objetos), verifica la escritura y gestiona la retención junto con los backups base. Puede usar envío asíncrono y paralelo para volúmenes altos de WAL.

### 6.4 Estado del archivado

```sql
SELECT archived_count,
       last_archived_wal,
       last_archived_time,
       failed_count,
       last_failed_wal,
       last_failed_time,
       now() - last_archived_time AS desde_ultimo_archivado
FROM   pg_stat_archiver;
```

```text
 archived_count | last_archived_wal        | last_archived_time     | failed_count | last_failed_wal          | last_failed_time
----------------+--------------------------+------------------------+--------------+--------------------------+------------------------
          84211 | 000000010000000A0000003E | 2026-12-15 10:41:07+00 |           37 | 000000010000000A0000003F | 2026-12-15 10:52:31+00
```

**Interpretación:** el último éxito fue a las 10:41 con el segmento `...3E`; desde entonces, el siguiente (`...3F`) falla repetidamente (último fallo a las 10:52). El archivado está **detenido**: el log del servidor mostrará el error del comando, y `pg_wal` empezará a crecer.

### 6.5 Segmentos pendientes

```sql
-- Requiere privilegios para pg_ls_archive_statusdir (PG 12+)
SELECT count(*) FILTER (WHERE name LIKE '%.ready') AS pendientes,
       count(*) FILTER (WHERE name LIKE '%.done')  AS archivados_no_reciclados
FROM   pg_ls_archive_statusdir();
```

**Qué representa:** el número de segmentos esperando a ser archivados. En un sistema sano es 0 o un número pequeño y estable.

### 6.6 Forzar el archivado del WAL actual

```sql
SELECT pg_switch_wal();
--  pg_switch_wal
-- ---------------
--  A/40000110

SELECT pg_walfile_name('A/40000110');
--  000000010000000A00000040
```

**Propósito:** cerrar el segmento actual para que se archive inmediatamente, por ejemplo antes de un cambio de riesgo o al terminar una carga importante, de modo que esos cambios queden protegidos en el archivo.

### 6.7 Archivado por streaming con `pg_receivewal`

```bash
# En el servidor de backups
pg_receivewal -h db01 -U backup_repl -S archivo_stream --create-slot --if-not-exists

pg_receivewal -h db01 -U backup_repl -S archivo_stream \
              -D /archivo_wal/db01 --compress=zstd --synchronous -v
```

```text
/archivo_wal/db01/
├── 000000010000000A0000003E.zst
├── 000000010000000A0000003F.zst
└── 000000010000000A00000040.partial.zst   ← segmento en curso
```

**Qué representa:** un receptor continuo de WAL. El slot garantiza que el primario conserve el WAL si el receptor se desconecta (vigilar que no se acumule indefinidamente; `max_slot_wal_keep_size` lo limita). El segmento `.partial` contiene los cambios más recientes, lo que permite recuperar hasta casi el último instante. Debe ejecutarse como servicio supervisado que se reinicie ante fallos.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Activación | `archive_mode = on` (reinicio) | Modo **ARCHIVELOG** (`ALTER DATABASE ARCHIVELOG` con la base de datos montada) |
| Unidad archivada | Segmento de WAL (16 MB por defecto) | Online redo log completo → **archived redo log** |
| Proceso | `archiver` + comando o módulo | **ARCn** |
| Destino | Lo que haga el comando/módulo | `LOG_ARCHIVE_DEST_n` (local, FRA, standby remoto) |
| Forzar cambio | `pg_switch_wal()`, `archive_timeout` | `ALTER SYSTEM SWITCH LOGFILE` / `ARCHIVE LOG CURRENT`, `ARCHIVE_LAG_TARGET` |
| Fallo del archivado | Acumulación en `pg_wal` → disco lleno → parada | Si no hay grupos de redo disponibles, la base de datos se detiene esperando el archivado (`archiver error`) |
| Gestión de retención | Externa (herramientas) | RMAN y la FRA con políticas de retención |

Ambos motores comparten el principio: **la recuperación completa requiere una cadena ininterrumpida de logs desde el backup**. Oracle se estudia en la semana 42 (Archivelog).

---

## 8. Enfoque profesional DBA

- **Activar el archivado desde el inicio** en producción: `archive_mode` requiere reinicio, mejor tenerlo listo antes de necesitarlo.
- **Usar mecanismos duraderos y probados** (herramientas de backup o módulos), no un `cp` sin sincronización.
- **Archivar fuera del servidor** y, según el nivel de criticidad, fuera del sitio y con inmutabilidad.
- **Monitorizar** fallos, retraso, espacio de `pg_wal` y del repositorio, y continuidad del archivo.
- **Responder a fallos de archivado como incidentes prioritarios**: cada minuto de fallo acerca la parada por disco lleno y amplía el periodo no protegido.
- **Nunca borrar manualmente archivos de `pg_wal`** para liberar espacio.
- **Dimensionar** el repositorio según la generación de WAL y la retención; acotar el RPO con `archive_timeout` o `pg_receivewal`.
- **Coordinar la retención** del WAL con la de los backups base.
- **Archivar los archivos `.history`** y verificar que el repositorio los contiene.
- **Probar la recuperación** con el archivo real (días 2 y 4): el archivo solo es válido si una restauración lo consume con éxito.

---

## 9. Consideraciones técnicas

- **`archive_mode` requiere reinicio**; `archive_command`/`archive_library` se cambian con recarga.
- **Un comando que devuelve 0 sin haber copiado** (por ejemplo, `archive_command = 'true'` o un script que ignora errores) es peor que no archivar: da una falsa sensación de protección.
- **Un comando que falla siempre** detiene el reciclado y llena el disco.
- **Comandos lentos** retrasan el archivado y aumentan el WAL pendiente; con alto volumen se usan herramientas con envío asíncrono o `archive_library`.
- **`archive_timeout` bajo** aumenta el volumen del archivo (segmentos completos casi vacíos).
- **Varios clústeres en el mismo destino** sin separación provocan colisiones de nombres.
- **Slots de `pg_receivewal`** inactivos retienen WAL en el primario.
- **`wal_level = minimal`** impide el archivado (requiere `replica` o `logical`).
- **Seguridad:** el WAL contiene los datos modificados; el archivo requiere la misma protección que los backups.

---

## 10. Resumen conceptual

- El **archivado de WAL** copia cada segmento completo a un repositorio externo antes de que se recicle, creando una cadena continua de cambios.
- **Backup base + WAL archivado** permite recuperar hasta el último segmento archivado y realizar **PITR**.
- Se configura con **`archive_mode`** y **`archive_command`** (`%p`, `%f`, código 0 = éxito) o **`archive_library`** (PG 15+).
- El proceso **archiver** usa `archive_status/*.ready` y `*.done`; un fallo bloquea el reciclado y puede **llenar `pg_wal`** y detener la instancia.
- El archivado debe ser **completo, duradero, sin sobrescrituras, fuera del servidor** y con **retención coherente** con los backups base.
- **`archive_timeout`** y **`pg_receivewal`** acotan el RPO; `pg_receivewal --synchronous` con replicación síncrona permite RPO cero.
- **`pg_stat_archiver`** es la vista clave de monitorización.

---

## 11. Referencias y documentación

- [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Setting Up WAL Archiving](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-ARCHIVING-WAL)
- [Write Ahead Log — Archiving (parámetros)](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-ARCHIVING)
- [Archive Modules](https://www.postgresql.org/docs/current/archive-modules.html)
- [basic_archive](https://www.postgresql.org/docs/current/basic-archive.html)
- [pg_receivewal](https://www.postgresql.org/docs/current/app-pgreceivewal.html)
- [pg_stat_archiver](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ARCHIVER-VIEW)
- [Backup Control Functions (pg_switch_wal, pg_walfile_name)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-BACKUP)
- [WAL Internals](https://www.postgresql.org/docs/current/wal-internals.html)
- [pg_archivecleanup](https://www.postgresql.org/docs/current/pgarchivecleanup.html)
- [Oracle Database 19c Administrator's Guide — Managing Archived Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-archived-redo-log-files.html) (referencia comparativa)
