# Semana 40 · Día 4 — Backup y recuperación avanzada: Backups físicos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Backups físicos
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **backup físico** es una copia de los **archivos** en los que PostgreSQL almacena el clúster de base de datos: el directorio de datos (`PGDATA`), los tablespaces adicionales y los segmentos de **WAL** necesarios para que esa copia sea consistente. No se describe el contenido en términos de objetos SQL, como en un backup lógico, sino que se replica el almacenamiento tal como el servidor lo utiliza.

### 1.2 Propósito

- **Recuperar un clúster completo** tras la pérdida del servidor, del almacenamiento o de los archivos de datos.
- Servir de **base** para la recuperación a un punto en el tiempo (**PITR**, *Point-In-Time Recovery*) combinándolo con el WAL archivado.
- **Crear réplicas** (standbys) para replicación física.
- **Clonar** entornos de forma rápida cuando el volumen es grande.

### 1.3 Importancia y contexto

En bases de datos de producción medianas y grandes, el backup físico es **la base de la estrategia de recuperación**:

| Necesidad | Backup lógico (`pg_dump`) | Backup físico + WAL |
|---|---|---|
| Restaurar 2 TB | Horas: recrear todo, índices incluidos | Copiar archivos + aplicar WAL |
| Pérdida de datos máxima (RPO) | Desde el último dump | Hasta el último WAL archivado (segundos o minutos) |
| Volver al instante anterior a un error | No | Sí (PITR) |
| Migrar a otra versión mayor | Sí | No |
| Restaurar una tabla concreta | Sí | No directamente |

Ambas familias son complementarias. Este día establece los fundamentos del backup físico; el día 5 estudia `pg_basebackup`, y la semana 41 desarrolla el archivado de WAL y PITR.

---

## 2. Fundamentos y conceptos

### 2.1 El directorio de datos

Un backup físico copia la estructura del clúster. Sus componentes principales:

| Ruta en `PGDATA` | Contenido |
|---|---|
| `base/` | Un subdirectorio por base de datos (nombrado por su OID) con los archivos de tablas e índices |
| `global/` | Catálogos compartidos por todo el clúster (`pg_database`, `pg_authid`...) y `pg_control` |
| `pg_wal/` | Segmentos de WAL (16 MB por defecto) |
| `pg_xact/` | Estado de confirmación de las transacciones (commit log) |
| `pg_multixact/`, `pg_subtrans/` | Estado de multixacts y subtransacciones |
| `pg_tblspc/` | Enlaces simbólicos a los tablespaces definidos por el usuario |
| `pg_replslot/` | Estado de los slots de replicación |
| `pg_logical/`, `pg_snapshots/`, `pg_twophase/`... | Estado de decodificación lógica, snapshots exportados, transacciones preparadas |
| `PG_VERSION` | Versión mayor del clúster |
| `postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf` | Configuración (en muchas distribuciones Debian/Ubuntu, la configuración reside fuera de `PGDATA`, en `/etc/postgresql/`) |
| `postmaster.pid`, `postmaster.opts` | Estado del proceso en ejecución (no deben restaurarse) |

Cada tabla o índice es un **relfilenode**: uno o varios archivos (segmentos de 1 GB) con el número del nodo como nombre, más los archivos de **forks** (`_fsm`, mapa de espacio libre; `_vm`, mapa de visibilidad; `_init`, para tablas unlogged).

### 2.2 Limitaciones intrínsecas

Un backup físico:

- Es del **clúster completo**: todas las bases de datos juntas.
- Solo se puede restaurar en la **misma versión mayor** de PostgreSQL (16 → 16, no 16 → 17).
- Requiere **misma arquitectura** y plataforma compatible (tamaño de palabra, orden de bytes, opciones de compilación como el tamaño de bloque) y, en la práctica, **bibliotecas de collation compatibles** (la misma versión de glibc o ICU) para que los índices sobre texto sigan siendo válidos.
- Copia el almacenamiento **tal cual**: también el bloat y, si existe, la **corrupción** de bloques.

### 2.3 Consistencia: por qué no basta copiar archivos

Con el servidor en marcha, los archivos de datos cambian continuamente: los procesos escriben bloques modificados en momentos distintos. Una copia de archivos mientras el servidor funciona contiene bloques de instantes diferentes: es una copia **inconsistente** (*fuzzy*). Además, una escritura de bloque de 8 kB podría copiarse a medias (**página rota**, *torn page*).

PostgreSQL resuelve el problema con el **WAL**:

1. Todo cambio se registra primero en el WAL.
2. Si se conoce el punto del WAL en que comenzó la copia y se dispone de **todo el WAL generado hasta que terminó**, al restaurar se puede **reaplicar** ese WAL sobre la copia inconsistente y llevarla a un estado consistente.
3. Durante un backup en caliente, PostgreSQL fuerza las **full page writes** (imágenes completas de página en el WAL tras cada checkpoint) aunque `full_page_writes` esté desactivado, para que la recuperación pueda reparar páginas rotas.

Esta es la idea central: **un backup físico en caliente = copia de archivos + WAL desde el inicio hasta el fin de la copia**.

### 2.4 Tipos de backup físico

| Tipo | Descripción | Consistencia |
|---|---|---|
| **En frío** (*cold*, offline) | Servidor detenido limpiamente; se copian los archivos | Consistente por sí mismo (requiere tiempo de inactividad) |
| **En caliente** (*hot*, online) con la **API de backup** | Servidor en marcha; se marca el inicio y el fin con `pg_backup_start()` / `pg_backup_stop()` | Consistente con el WAL del intervalo |
| **`pg_basebackup`** | Herramienta que automatiza el backup en caliente a través del protocolo de replicación | Consistente; puede incluir el WAL necesario |
| **Snapshot de almacenamiento** | Instantánea atómica del sistema de archivos o volumen (LVM, ZFS, cabina, disco cloud) | Consistente ante caída (*crash-consistent*) si es atómica y abarca todos los volúmenes; si no, debe usarse la API de backup |
| **Herramientas especializadas** | pgBackRest, Barman, WAL-G (proyectos de terceros) | Gestionan backups completos, diferenciales/incrementales, archivado de WAL, compresión, cifrado, retención y verificación |

### 2.5 Completo, diferencial e incremental

| Tipo | Contenido | Restauración |
|---|---|---|
| **Completo** (*full*) | Todos los archivos | Por sí solo (+ WAL) |
| **Diferencial** | Cambios desde el último completo | Completo + último diferencial (+ WAL) |
| **Incremental** | Cambios desde el último backup de cualquier tipo | Completo + cadena de incrementales (+ WAL) |

Históricamente, PostgreSQL solo ofrecía backups completos de forma nativa (los incrementales los aportaban herramientas de terceros). **PostgreSQL 17** introdujo **backups incrementales nativos** con `pg_basebackup --incremental` y la herramienta **`pg_combinebackup`**, apoyados en el **resumen de WAL** (`summarize_wal`). Se estudian en el día 5.

---

## 3. Arquitectura y componentes

### 3.1 Elementos de un backup físico en caliente

```text
            inicio del backup                        fin del backup
                   │                                        │
WAL ───────────────┼────────────────────────────────────────┼──────────────►
                   │◄────── WAL imprescindible ────────────►│
                   │                                        │
Archivos   ┌───────┴────────────────────────────────────────┴───────┐
de datos   │  copia "difusa": cada archivo copiado en un momento    │
           └────────────────────────────────────────────────────────┘

Resultado del backup:
  - Copia de PGDATA (+ tablespaces)
  - backup_label      → punto de inicio (LSN, checkpoint, timeline)
  - tablespace_map    → ubicación de tablespaces (si los hay)
  - WAL del intervalo → incluido en el backup o disponible en el archivo de WAL
  - backup_manifest   → lista de archivos con checksums (pg_basebackup, PG 13+)
```

### 3.2 Checkpoint de inicio

El backup comienza con un **checkpoint**: todos los bloques sucios se escriben a disco y se registra un punto de inicio de recuperación (**REDO LSN**). La recuperación empezará a reaplicar WAL desde ese punto.

- **Checkpoint rápido (*fast*):** se ejecuta inmediatamente a máxima velocidad; el backup empieza antes pero genera un pico de E/S.
- **Checkpoint distribuido (*spread*):** respeta `checkpoint_completion_target`; menos impacto pero el inicio del backup puede tardar minutos.

### 3.3 `backup_label` y `tablespace_map`

- **`backup_label`:** archivo de texto que indica, entre otros datos, el **LSN de inicio** (*START WAL LOCATION*), la ubicación del checkpoint, el método de backup, si se hizo desde un primario o un standby, la hora y la etiqueta. Al arrancar sobre una copia restaurada, PostgreSQL lo lee para saber **desde dónde debe empezar la recuperación**. Sin este archivo, el servidor creería que puede empezar desde el último checkpoint registrado en `pg_control` de la copia, lo cual puede provocar **corrupción silenciosa**.
- **`tablespace_map`:** relaciona los OIDs de los tablespaces con sus rutas, para recrear los enlaces de `pg_tblspc/` al restaurar.

### 3.4 Componentes de la API de backup de bajo nivel

| Función (PG 15+) | Antes de PG 15 | Función |
|---|---|---|
| `pg_backup_start(label, fast)` | `pg_start_backup()` | Inicia el backup: checkpoint y registro del punto de inicio |
| `pg_backup_stop(wait_for_archive)` | `pg_stop_backup()` | Finaliza el backup; devuelve el contenido de `backup_label` y `tablespace_map` y el LSN final |

En PostgreSQL 15 se **eliminó el modo de backup exclusivo**, que escribía `backup_label` directamente en `PGDATA` y podía impedir el rearranque del servidor si este caía durante el backup. Solo existe el modo **no exclusivo**: la sesión que llama a `pg_backup_start()` **debe permanecer abierta** hasta `pg_backup_stop()`, y la herramienta de backup es responsable de guardar el `backup_label` devuelto **junto con la copia**, no en el `PGDATA` de producción.

### 3.5 El WAL necesario

Hay dos formas de garantizar que el WAL del intervalo esté disponible:

1. **Archivado continuo de WAL** (`archive_mode = on` + `archive_command` o `archive_library`): cada segmento completado se copia a un repositorio. Es la base de PITR (semana 41).
2. **Incluir el WAL en el propio backup**: `pg_basebackup -X stream` o `-X fetch`. El backup es autosuficiente para restaurarse en el estado del final de la copia, pero sin archivado no permite PITR posterior.

`pg_backup_stop(wait_for_archive => true)` espera a que el último segmento de WAL necesario se haya archivado, garantizando que el backup sea restaurable a partir del archivo.

---

## 4. Funcionamiento interno

### 4.1 Backup en frío paso a paso

1. Detener el servidor de forma limpia (`pg_ctl stop -m fast`).
2. Copiar `PGDATA` completo y los directorios de tablespaces (respetando enlaces simbólicos, propietarios y permisos).
3. Copiar los archivos de configuración si residen fuera de `PGDATA`.
4. Arrancar el servidor.

Al estar detenido limpiamente, el último checkpoint garantiza que todos los datos están en los archivos: la copia es consistente sin WAL adicional. Su gran desventaja es el **tiempo de inactividad**.

### 4.2 Backup en caliente con la API de bajo nivel paso a paso

1. Conectar con un rol con permisos (superusuario, o rol con `EXECUTE` sobre las funciones de backup).
2. Ejecutar `SELECT pg_backup_start(label => 'etiqueta', fast => false);` y **mantener la sesión abierta**.
   - PostgreSQL fuerza full page writes, realiza un checkpoint y devuelve el LSN de inicio.
3. Copiar `PGDATA` y los tablespaces con una herramienta de copia de archivos (rsync, tar, cp, snapshot...). Algunos archivos y directorios deben excluirse (ver 4.4).
   - Los archivos cambian durante la copia: es normal. Algunas herramientas avisan de archivos modificados o desaparecidos durante la copia; esas advertencias son esperables en este contexto.
4. Ejecutar `SELECT * FROM pg_backup_stop(wait_for_archive => true);` en la **misma sesión**.
   - Devuelve el LSN final y el contenido de `backup_label` y `tablespace_map`.
   - Fuerza el cambio de segmento de WAL y, si se pidió, espera a que se archive.
5. Guardar el contenido de `backup_label` (y `tablespace_map`) **en el directorio raíz de la copia**.
6. Registrar el LSN de inicio y fin para saber qué WAL es necesario.

### 4.3 Qué ocurre al restaurar (visión general)

1. Se coloca la copia en un `PGDATA` vacío (y los tablespaces en sus rutas).
2. El `backup_label` está presente en la raíz.
3. Se proporciona el WAL: en `pg_wal/` (si va incluido) o mediante `restore_command` desde el archivo de WAL.
4. Se crea **`recovery.signal`** (recuperación a partir del archivo) o **`standby.signal`** (arranque como réplica). Desde PG 12, los parámetros de recuperación (`restore_command`, `recovery_target_*`) se definen en `postgresql.conf` y ya no existe `recovery.conf`.
5. Al arrancar, PostgreSQL lee `backup_label`, entra en **modo recuperación** y reaplica el WAL desde el LSN de inicio.
6. Al alcanzar el **punto de consistencia** (el LSN final del backup), la base de datos ya es consistente. A partir de ahí, puede seguir aplicando WAL (para PITR o como standby) o finalizar la recuperación y abrirse para lectura/escritura, creando una nueva **timeline**.

El detalle de los objetivos de recuperación y las timelines corresponde a la semana 41.

### 4.4 Qué se excluye de un backup físico

Contenidos que no deben copiarse o cuyo contenido se omite (lo que hace `pg_basebackup` automáticamente):

| Elemento | Motivo |
|---|---|
| `postmaster.pid`, `postmaster.opts` | Estado del proceso en ejecución; un `postmaster.pid` restaurado puede impedir el arranque |
| Contenido de `pg_wal/` | Se gestiona aparte (incluido explícitamente o desde el archivo de WAL) |
| Contenido de `pg_replslot/` | Los slots se refieren al servidor original |
| `pg_dynshmem/`, `pg_notify/`, `pg_serial/`, `pg_snapshots/`, `pg_stat_tmp/`, `pg_subtrans/` (contenido) | Se reinicializan al arrancar |
| Archivos y directorios temporales (`pgsql_tmp*`) | Temporales de consultas |
| Forks principales de **tablas unlogged** | Las tablas unlogged se vacían tras una recuperación; solo se necesita su fork `_init` |
| `backup_label` / `tablespace_map` antiguos | Pertenecen a backups anteriores |

### 4.5 Snapshots de almacenamiento

Un snapshot **atómico** de un volumen captura todos sus bloques en un mismo instante, como si el servidor hubiera sufrido un corte de energía. PostgreSQL está diseñado para recuperarse de una caída mediante su WAL, por lo que:

- Si **`PGDATA`, `pg_wal` y todos los tablespaces** están en volúmenes cuyo snapshot es **simultáneo y atómico** (un solo volumen, o un grupo de consistencia de la cabina), el snapshot es restaurable como si se arrancara tras una caída.
- Si están en volúmenes distintos cuyos snapshots no son simultáneos, el snapshot **no** es fiable por sí solo: hay que envolverlo con `pg_backup_start()` / `pg_backup_stop()` y conservar el WAL del intervalo.
- Un snapshot que reside en la misma cabina o cuenta cloud que los datos **no protege** ante el fallo de esa cabina o cuenta: debe copiarse a otro lugar para considerarse un backup.

---

## 5. Conceptos técnicos importantes

### 5.1 LSN y timeline

- **LSN** (*Log Sequence Number*): posición en el flujo de WAL, expresada como `X/YYYYYYYY` (p. ej., `0/9000028`). Identifica el punto exacto de inicio y fin de un backup.
- **Timeline:** cada vez que una recuperación termina y la base de datos se abre, comienza una nueva línea de tiempo de WAL (los nombres de segmento empiezan por el número de timeline). Un backup registra su timeline de inicio. Se estudia en detalle en la semana 41.

### 5.2 Nombre de los segmentos de WAL

```text
000000010000000A0000003F
└──┬───┘└──┬───┘└──┬───┘
timeline  "log"  segmento
```

El backup indica en `backup_label` el primer segmento necesario (por ejemplo, `START WAL LOCATION: A/3F000028 (file 000000010000000A0000003F)`). Todos los segmentos desde ese hasta el del LSN final son **imprescindibles**.

### 5.3 Checksums de datos

Si el clúster se inicializó con **checksums de datos** (`initdb --data-checksums`, o activados posteriormente con `pg_checksums --enable` con el servidor detenido), cada página lleva una suma de verificación:

- `pg_basebackup` **verifica los checksums** de las páginas mientras las copia (salvo `--no-verify-checksums`) e informa de páginas corruptas.
- Permite detectar corrupción **antes** de que el backup la propague y se convierta en la única copia disponible.
- En PostgreSQL 18, `initdb` habilita los checksums de datos **por defecto** (se pueden desactivar con `--no-data-checksums`); en versiones anteriores había que solicitarlos explícitamente. Un `pg_upgrade` requiere que origen y destino coincidan en este ajuste.

### 5.4 Manifiesto y verificación

`pg_basebackup` genera (por defecto, desde PG 13) un **`backup_manifest`**: archivo JSON con la lista de archivos, sus tamaños, sus checksums (CRC32C por defecto) y el rango de WAL necesario. La herramienta **`pg_verifybackup`** comprueba:

- Que todos los archivos del manifiesto existen y no hay archivos extra inesperados.
- Que tamaños y checksums coinciden.
- Que el WAL necesario está presente y es legible (con el backup en formato plain y el WAL incluido).

Verificar que un backup **está íntegro** no sustituye a **restaurarlo** periódicamente, pero detecta pronto errores de copia y corrupción en el almacenamiento de backups.

### 5.5 Métricas de una estrategia física

| Métrica | Determinada por |
|---|---|
| **RPO** | Frecuencia de archivado de WAL (`archive_timeout`, streaming a un receptor de WAL) |
| **RTO** | Tamaño del backup base, velocidad de copia/restauración y cantidad de WAL a reaplicar desde el backup base |
| **Ventana de recuperación** | Retención de backups base y del WAL archivado |
| **Coste de almacenamiento** | Tamaño de backups completos, incrementales y WAL acumulado |

Un backup base reciente reduce el WAL a reaplicar y, por tanto, el RTO; por eso se combinan backups completos periódicos con incrementales o con archivado continuo.

### 5.6 Buenas prácticas de la regla 3-2-1

- **3** copias de los datos (producción + 2 backups).
- En **2** soportes o tecnologías diferentes.
- **1** copia fuera del sitio (otra región, otro proveedor, almacenamiento inmutable).

En entornos actuales se añade la **inmutabilidad** (copias que no pueden modificarse ni borrarse durante su retención) como protección frente a ransomware y errores administrativos.

---

## 6. Ejemplos ilustrativos

### 6.1 Backup en frío

```bash
pg_ctl -D /pgdata/17/main stop -m fast

tar -C /pgdata/17 -cf - main | zstd -T0 > /backups/fisicos/frio_2026-12-14.tar.zst
# (más los directorios de tablespaces y la configuración externa, si existen)

pg_ctl -D /pgdata/17/main start
```

**Qué representa:** con el servidor detenido limpiamente, la copia es consistente. Su simplicidad lo hace útil en entornos pequeños o ventanas de mantenimiento, pero exige indisponibilidad.

### 6.2 Backup en caliente con la API de bajo nivel (esquema conceptual)

```sql
-- Sesión 1: debe permanecer abierta durante todo el backup
SELECT pg_backup_start(label => 'backup_diario_2026-12-14', fast => false);
--  pg_backup_start
-- -----------------
--  A/3F000028
```

```bash
# Otra terminal: copia de archivos con exclusiones
rsync -a --delete \
      --exclude='postmaster.pid' --exclude='postmaster.opts' \
      --exclude='pg_wal/*' --exclude='pg_replslot/*' \
      --exclude='pg_stat_tmp/*' --exclude='pgsql_tmp*' \
      /pgdata/17/main/ /backups/fisicos/2026-12-14/main/
```

```sql
-- Sesión 1: finalizar el backup
SELECT lsn, labelfile, spcmapfile
FROM   pg_backup_stop(wait_for_archive => true);
```

```text
-- Contenido devuelto en labelfile (se guarda como backup_label en la raíz de la copia):
START WAL LOCATION: A/3F000028 (file 000000010000000A0000003F)
CHECKPOINT LOCATION: A/3F000060
BACKUP METHOD: streamed
BACKUP FROM: primary
START TIME: 2026-12-14 02:00:05 UTC
LABEL: backup_diario_2026-12-14
START TIMELINE: 1
```

**Qué representa:** el procedimiento manual que automatizan `pg_basebackup` y las herramientas de backup. Muestra los elementos imprescindibles: inicio con checkpoint, copia difusa, fin con obtención del `backup_label` y garantía de archivado del WAL. En producción **no se recomienda programar este procedimiento a mano**, por la cantidad de detalles críticos (mantener la sesión, guardar el label, exclusiones, verificación); se usan herramientas probadas.

### 6.3 Restauración de un backup físico (visión general)

```bash
# 1. Servidor destino detenido, PGDATA vacío
# 2. Copiar los archivos del backup (incluido backup_label en la raíz)
# 3. Configurar la obtención de WAL desde el archivo
cat >> /pgdata/17/main/postgresql.auto.conf <<'EOF'
restore_command = 'cp /archivo_wal/%f %p'
EOF

# 4. Indicar que se debe realizar recuperación desde el archivo
touch /pgdata/17/main/recovery.signal

# 5. Arrancar: PostgreSQL leerá backup_label y reaplicará el WAL
pg_ctl -D /pgdata/17/main start
```

**Qué representa:** el esquema de restauración: archivos + `backup_label` + fuente de WAL + archivo de señal. Sin objetivo de recuperación explícito, PostgreSQL aplicará todo el WAL disponible y luego finalizará la recuperación. Los objetivos (`recovery_target_time`, etc.) y el comportamiento al llegar a ellos se estudian en la semana 41.

### 6.4 Verificar la configuración de checksums y el estado del clúster

```bash
pg_controldata /pgdata/17/main | grep -E 'cluster state|checksum|Latest checkpoint location|TimeLineID'
```

```text
Database cluster state:               in production
Latest checkpoint location:           A/52000060
Latest checkpoint's TimeLineID:       1
Data page checksum version:           1
```

**Qué representa:** `pg_controldata` lee el archivo `global/pg_control`. `Data page checksum version: 1` indica que los checksums de datos están activos (0 = desactivados). También muestra el estado del clúster y el último checkpoint, información útil al diagnosticar una restauración.

### 6.5 Configuración mínima para backups físicos en caliente con archivado

```ini
# postgresql.conf
wal_level       = replica      # necesario para backups en caliente y réplicas
archive_mode    = on
archive_command = 'test ! -f /archivo_wal/%f && cp %p /archivo_wal/%f'
archive_timeout = 300          # forzar cambio de segmento cada 5 min como máximo (acota el RPO)
max_wal_senders = 10           # conexiones de replicación (pg_basebackup, réplicas)
```

**Qué representa:** la configuración básica que hace posibles los backups físicos en caliente y la recuperación posterior. El `archive_command` de ejemplo es ilustrativo: en producción debe garantizar que la copia sea **duradera** (sincronizada a disco y, preferiblemente, enviada fuera del servidor), no sobrescriba archivos existentes y devuelva un código de error si falla; por eso se suelen usar herramientas especializadas. La semana 41 profundiza en este punto.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Herramienta nativa principal | `pg_basebackup` (y API de backup) | **RMAN** (*Recovery Manager*) |
| Unidad de backup | Clúster completo | Base de datos, tablespace, datafile, archivelogs, control file, spfile |
| Restauración parcial física | No | Sí (datafile, tablespace, bloques individuales con *block media recovery*) |
| Backup en caliente | API de backup / `pg_basebackup`; WAL necesario | RMAN con la base de datos en modo ARCHIVELOG; o `ALTER DATABASE BEGIN BACKUP` para copias con herramientas externas |
| Incremental nativo | Desde PG 17 (`--incremental` + `pg_combinebackup`) | Desde hace muchas versiones (niveles 0/1, block change tracking) |
| Registro del punto de inicio | `backup_label` | Control file / catálogo de recuperación, SCN |
| Catálogo de backups | No nativo (lo aportan herramientas de terceros) | Control file y recovery catalog |
| Detección de corrupción al copiar | Checksums de página en `pg_basebackup` | RMAN valida bloques al respaldar (`VALIDATE`, `CHECK LOGICAL`) |

Oracle se estudiará en detalle en las semanas 42 y 43. La diferencia conceptual clave: en Oracle la granularidad física es el **datafile**; en PostgreSQL, el **clúster**.

---

## 8. Enfoque profesional DBA

- **Usar herramientas probadas** (`pg_basebackup`, pgBackRest, Barman, WAL-G) en lugar de scripts caseros sobre la API de bajo nivel.
- **Garantizar el WAL:** un backup base sin su WAL no es restaurable. Monitorizar el archivado (`pg_stat_archiver`: `failed_count`, `last_failed_wal`) es tan importante como el propio backup.
- **Activar checksums de datos** y verificar los backups (`pg_verifybackup` o la verificación de la herramienta usada).
- **Restaurar periódicamente** en un entorno aislado: comprobar que el servidor arranca, alcanza la consistencia y la aplicación funciona; medir el **RTO real**.
- **Respaldar también** la configuración (si está fuera de `PGDATA`), los tablespaces, los scripts y la documentación de restauración.
- **Aplicar la regla 3-2-1**, con copias fuera del sitio e inmutables.
- **Definir y documentar RPO, RTO y retención**, y diseñar la frecuencia de backups base y el archivado en función de ellos.
- **Proteger los backups:** contienen todos los datos del clúster; cifrado en tránsito y en reposo, control de accesos.
- **Conocer las restricciones:** misma versión mayor, misma arquitectura, collations compatibles.
- **Coordinar snapshots de almacenamiento** con el equipo de infraestructura: atomicidad entre volúmenes y copia fuera de la cabina de origen.

---

## 9. Consideraciones técnicas

- **Sin `backup_label`, la restauración puede corromperse** silenciosamente: nunca eliminarlo de una copia ni restaurar sin él.
- **El modo exclusivo ya no existe** desde PG 15; scripts antiguos con `pg_start_backup()`/`pg_stop_backup()` deben actualizarse.
- **La sesión de `pg_backup_start()` debe mantenerse abierta**: si se cierra, el backup se aborta.
- **Las réplicas** pueden usarse como origen de backups físicos (reduciendo la carga del primario), pero el backup depende de que la réplica esté al día y del WAL disponible.
- **El backup copia la corrupción** existente: sin checksums ni verificación, puede descubrirse solo al restaurar.
- **Tablas unlogged:** quedan vacías tras restaurar un backup físico.
- **Tablespaces:** sus rutas deben existir (o remapearse) en el destino.
- **Snapshots no atómicos** entre volúmenes requieren la API de backup y el WAL.
- **Collations:** restaurar en un sistema operativo con otra versión de glibc puede invalidar el orden de índices sobre texto; puede ser necesario reconstruirlos (`REINDEX`).
- **Espacio:** durante la restauración se necesita espacio para los datos y para el WAL que se reaplica.

---

## 10. Resumen conceptual

- Un **backup físico** copia los archivos del **clúster completo** (`PGDATA`, tablespaces) más el **WAL** necesario.
- Solo es restaurable en la **misma versión mayor** y plataforma compatible; no permite restaurar objetos individuales directamente.
- **En frío:** servidor detenido, consistente por sí mismo. **En caliente:** copia difusa + WAL desde el inicio hasta el final de la copia.
- La **API de backup** (`pg_backup_start` / `pg_backup_stop`, PG 15+, solo modo no exclusivo) marca el intervalo y produce el **`backup_label`**, imprescindible para restaurar.
- El backup físico + **archivado de WAL** es la base de **PITR** y de las **réplicas físicas**.
- Los **snapshots de almacenamiento** son válidos si son atómicos y abarcan todos los volúmenes; si no, deben combinarse con la API de backup.
- **Checksums de datos**, **manifiestos** y **`pg_verifybackup`** permiten detectar corrupción y errores de copia; la prueba definitiva es la **restauración periódica**.
- PostgreSQL 17 añade **backups incrementales nativos**.

---

## 11. Referencias y documentación

- [Backup and Restore — File System Level Backup](https://www.postgresql.org/docs/current/backup-file.html)
- [Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Making a Base Backup Using the Low Level API](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-LOWLEVEL-BASE-BACKUP)
- [Backup Control Functions (pg_backup_start, pg_backup_stop)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-BACKUP)
- [Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [Data Checksums](https://www.postgresql.org/docs/current/checksums.html)
- [pg_checksums](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [pg_controldata](https://www.postgresql.org/docs/current/app-pgcontroldata.html)
- [pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
- [Write Ahead Log — configuración de archivado](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-ARCHIVING)
- [PostgreSQL 15 Release Notes (eliminación del backup exclusivo)](https://www.postgresql.org/docs/15/release-15.html)
- [PostgreSQL 17 Release Notes (backups incrementales)](https://www.postgresql.org/docs/17/release-17.html)
- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
