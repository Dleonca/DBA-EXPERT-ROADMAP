# Semana 40 · Día 5 — Backup y recuperación avanzada: pg_basebackup

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** pg_basebackup
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**`pg_basebackup`** es la herramienta oficial de PostgreSQL para realizar **backups físicos en caliente** de un clúster completo. Se conecta al servidor mediante el **protocolo de replicación**, solicita un backup base y recibe a través de la red una copia de todos los archivos del clúster, opcionalmente junto con el **WAL** necesario para que la copia sea consistente.

Un **backup base** (*base backup*) es la copia física de partida sobre la que se aplica el WAL para recuperar el clúster, ya sea hasta su punto de consistencia, hasta un momento concreto (PITR) o de forma continua (réplica).

### 1.2 Propósito

- **Backups físicos** del clúster sin detener el servicio.
- **Inicializar réplicas físicas** (standbys) para replicación en streaming.
- Base para **PITR** junto con el archivado de WAL.
- **Clonar** clústeres para entornos de prueba.
- Desde PostgreSQL 17, **backups incrementales** nativos.

### 1.3 Importancia y contexto

El día 4 explicó qué es un backup físico en caliente: copia difusa de archivos + `backup_label` + WAL del intervalo, y los riesgos de hacerlo manualmente con la API de bajo nivel. `pg_basebackup` **automatiza todo ese procedimiento** de forma segura: inicia y finaliza el backup en el servidor, excluye los archivos que no deben copiarse, genera el `backup_label`, incluye el WAL si se solicita, verifica checksums y produce un manifiesto verificable.

Es la herramienta física de referencia incluida en PostgreSQL y la que usan, directa o indirectamente, muchos procedimientos de alta disponibilidad. Para estrategias empresariales con grandes volúmenes, retenciones complejas o repositorios remotos se suelen usar herramientas de terceros (pgBackRest, Barman), pero comprender `pg_basebackup` es imprescindible para entender cualquiera de ellas.

---

## 2. Fundamentos y conceptos

### 2.1 Protocolo de replicación

PostgreSQL tiene dos modos de conexión:

- **Conexión normal:** ejecuta SQL contra una base de datos.
- **Conexión de replicación** (`replication=true` o `replication=database`): permite comandos especiales del protocolo de replicación, como `BASE_BACKUP`, `START_REPLICATION`, `CREATE_REPLICATION_SLOT` o `IDENTIFY_SYSTEM`.

`pg_basebackup` usa una conexión de replicación **física**. Esto implica:

| Requisito | Configuración |
|---|---|
| Rol con atributo **`REPLICATION`** (o superusuario) | `CREATE ROLE backup_repl WITH LOGIN REPLICATION PASSWORD '...';` |
| Entrada en **`pg_hba.conf`** para la pseudo-base de datos `replication` | `host replication backup_repl 10.0.0.0/24 scram-sha-256` |
| **`max_wal_senders`** suficiente | Cada `pg_basebackup` usa uno (o dos con `-X stream`) |
| **`wal_level`** = `replica` o `logical` | Valor por defecto: `replica` |

En el servidor, cada conexión de replicación es atendida por un proceso **walsender**.

### 2.2 Qué recibe el cliente

El servidor envía:

1. El contenido de cada **tablespace** como un flujo tipo tar (el directorio de datos principal es el tablespace "base").
2. El **`backup_label`** y, si hay tablespaces, el **`tablespace_map`**.
3. El **`backup_manifest`** (salvo `--no-manifest`).
4. Opcionalmente, el **WAL** del intervalo.

El cliente escribe esos flujos como **directorio plano** (formato plain) o como **archivos tar** (formato tar), según la opción `-F`.

### 2.3 Métodos de inclusión del WAL

| Método | Opción | Funcionamiento | Consideraciones |
|---|---|---|---|
| **stream** (por defecto) | `-X stream` | Abre una **segunda conexión de replicación** y transmite el WAL en paralelo mientras se copian los datos | No depende de que el servidor conserve el WAL hasta el final; requiere un walsender adicional |
| **fetch** | `-X fetch` | Recoge el WAL **al final** del backup | El servidor debe conservar todo el WAL generado durante el backup (`wal_keep_size` suficiente o un slot); si se recicla antes, el backup falla |
| **none** | `-X none` | No incluye WAL | El backup solo es restaurable si el WAL del intervalo está disponible en el **archivo de WAL** |

Un backup con `-X stream` o `-X fetch` es **autosuficiente**: puede restaurarse hasta su punto de consistencia sin el archivo de WAL. Para PITR más allá de ese punto, sigue siendo necesario el archivado continuo.

### 2.4 Slots de replicación y backups

Un **slot de replicación** garantiza que el servidor **no elimine el WAL** que un consumidor aún no ha recibido.

- `-S nombre_slot` hace que el streaming de WAL de `pg_basebackup` use ese slot.
- `-C` / `--create-slot` crea el slot al inicio del backup (útil al crear una réplica que después usará el mismo slot, sin perder WAL entre el fin del backup y el arranque de la réplica).
- Sin slot y con `-X stream`, PostgreSQL usa un **slot temporal** durante el backup (desde PG 10), que se elimina al terminar.

Riesgo: un slot permanente que no se consume (por ejemplo, porque la réplica nunca arrancó) **retiene WAL indefinidamente** y puede llenar el disco del primario. `max_slot_wal_keep_size` limita esa retención.

---

## 3. Arquitectura y componentes

### 3.1 Esquema de funcionamiento

```text
┌──────────────────────────────┐                          ┌───────────────────────────────┐
│ pg_basebackup (cliente)      │   conexión 1: BASE_BACKUP│ Servidor PostgreSQL           │
│                              │ ────────────────────────►│ walsender 1                   │
│  - recibe datos (tar stream) │ ◄──── archivos del ──────│  - checkpoint de inicio       │
│  - escribe plain o tar       │       clúster            │  - lee PGDATA y tablespaces   │
│  - compresión cliente        │                          │  - verifica checksums         │
│  - genera/recibe manifiesto  │   conexión 2: WAL stream │  - compresión servidor (op.)  │
│                              │ ────────────────────────►│ walsender 2                   │
│                              │ ◄──── segmentos WAL ─────│  - envía WAL en tiempo real   │
└──────────────┬───────────────┘                          └───────────────────────────────┘
               ▼
┌──────────────────────────────┐
│ Directorio de backup          │
│  base (plain o base.tar)      │
│  <oid>.tar por tablespace     │
│  pg_wal / pg_wal.tar          │
│  backup_label, backup_manifest│
└──────────────────────────────┘
```

### 3.2 Formatos de salida

| Formato | Opción | Resultado | Uso típico |
|---|---|---|---|
| **plain** (por defecto) | `-Fp` | Un directorio idéntico a un `PGDATA`; los tablespaces se escriben en sus **mismas rutas** (o remapeadas con `-T`) | Crear réplicas, restauraciones directas |
| **tar** | `-Ft` | `base.tar`, un `<oid>.tar` por tablespace y `pg_wal.tar` (con `-X stream`) | Backups para almacenar; compresión cómoda |

**Advertencia:** en formato plain, si el clúster tiene tablespaces y se ejecuta `pg_basebackup` **en el mismo servidor** sin `-T`, intentará escribir los tablespaces en sus rutas originales, que ya están en uso. Hay que remapearlos con `--tablespace-mapping=antigua=nueva`.

### 3.3 Compresión

| Ubicación | Opción | Efecto |
|---|---|---|
| **Cliente** | `-z`, `-Z nivel`, `--compress=client-gzip:6` | El servidor envía sin comprimir; comprime el cliente (más tráfico de red, CPU en el cliente) |
| **Servidor** (PG 15+) | `--compress=server-zstd:5`, `server-lz4`, `server-gzip` | Comprime el servidor antes de enviar (menos tráfico de red, CPU en el servidor) |

La compresión solo es compatible con el formato **tar** en el lado cliente; con compresión en el servidor y formato plain, el cliente descomprime al escribir. Métodos disponibles: `gzip`, `lz4`, `zstd` (según compilación). `zstd` admite además compresión con varios hilos (`server-zstd:level=5,workers=4`).

### 3.4 Destinos (*targets*) (PG 15+)

Con `-t` / `--target`:

- `client` (por defecto): el backup se envía al cliente.
- `server:/ruta`: el backup se escribe en una ruta **del propio servidor** (requiere superusuario o el rol `pg_write_server_files`); útil cuando el cliente se ejecuta en otra máquina y no se quiere transferir el backup por la red.
- `blackhole`: descarta el backup (pruebas de rendimiento).

Con destinos distintos de `client`, el WAL no puede transmitirse con `-X stream` y debe obtenerse del archivo (`-X none` o `fetch`, según la combinación permitida en la versión).

### 3.5 Manifiesto

El **`backup_manifest`** (PG 13+) es un JSON con la versión del manifiesto, la lista de archivos (ruta, tamaño, fecha, checksum), el rango de WAL necesario (timeline, LSN inicial y final) y un checksum del propio manifiesto. Lo genera el servidor.

- `--manifest-checksums=CRC32C|SHA224|SHA256|SHA384|SHA512|NONE` (por defecto CRC32C, rápido y suficiente para detectar errores accidentales; los algoritmos SHA ofrecen garantía criptográfica a cambio de CPU).
- `--no-manifest` omite el manifiesto.
- **`pg_verifybackup`** usa el manifiesto para verificar el backup. En versiones anteriores a PG 18 solo verificaba backups en formato plain; PG 18 añadió soporte para formato tar.

---

## 4. Funcionamiento interno

### 4.1 Secuencia de un backup con `-X stream`

1. **Conexión** de replicación y comprobación de la identidad del sistema (`IDENTIFY_SYSTEM`).
2. **Segunda conexión** para el WAL y creación de un slot temporal (o uso del slot indicado).
3. Envío del comando **`BASE_BACKUP`** con las opciones (etiqueta, checkpoint rápido, manifiesto, compresión, incremental...).
4. El servidor ejecuta el equivalente interno de **`pg_backup_start`**: fuerza full page writes, solicita un **checkpoint** (*spread* por defecto, *fast* con `-c fast`) y registra el LSN de inicio.
5. El proceso de WAL empieza a **recibir segmentos** desde el LSN de inicio.
6. El servidor **recorre los tablespaces** y envía sus archivos, excluyendo los que no deben copiarse; al leer cada página, **verifica su checksum** (si el clúster los tiene).
7. Al terminar los archivos, el servidor ejecuta el equivalente de **`pg_backup_stop`**: obtiene el LSN final y genera `backup_label` y `tablespace_map`.
8. Se envía el **manifiesto**.
9. El proceso de WAL continúa hasta recibir el WAL **hasta el LSN final** y se detiene.
10. El cliente sincroniza los archivos escritos a disco (`fsync`, salvo `--no-sync`) y termina con código 0.

Si cualquier paso falla, el backup **no es válido**: el código de salida es distinto de cero y el directorio parcial debe descartarse.

### 4.2 Checkpoint de inicio: rápido o distribuido

- Con `-c spread` (por defecto), el backup **espera** a que termine un checkpoint distribuido según `checkpoint_completion_target`; puede parecer que "no avanza" durante minutos al principio.
- Con `-c fast`, el checkpoint se ejecuta inmediatamente, generando un **pico de escritura** en el servidor.

### 4.3 Backup desde una réplica

`pg_basebackup` puede ejecutarse contra un **standby**:

- Reduce la carga de lectura en el primario.
- El backup no puede forzar un checkpoint en el standby; se basa en el último **restartpoint**, y el fin del backup depende de la reproducción de WAL en la réplica.
- Requiere `hot_standby = on`, `max_wal_senders` en la réplica y, para que el backup sea útil, que la réplica esté al día.
- `full_page_writes` debe estar activo en el primario.
- El `backup_label` indicará `BACKUP FROM: standby`.

### 4.4 Backups incrementales (PG 17+)

PostgreSQL 17 introdujo backups incrementales nativos basados en **resúmenes de WAL**:

1. Se activa **`summarize_wal = on`**: el proceso **WAL summarizer** analiza el WAL y registra qué bloques de cada relación se modificaron, guardando resúmenes en `pg_wal/summaries/`. `wal_summary_keep_time` controla cuánto tiempo se conservan.
2. Se toma un **backup completo** con manifiesto.
3. Para un incremental, se pasa a `pg_basebackup --incremental=ruta/backup_manifest` el **manifiesto del backup anterior** (completo o incremental). El servidor usa los resúmenes de WAL para determinar qué bloques cambiaron desde ese backup y envía **solo esos bloques** (archivos `INCREMENTAL.*`), además de los archivos completos que no admiten envío parcial.
4. Para restaurar, **`pg_combinebackup`** combina el completo y la **cadena** de incrementales en un **backup sintético completo**, que se restaura como cualquier backup físico.

Consideraciones:

- Si falta algún eslabón de la cadena, los incrementales posteriores son inútiles.
- Los resúmenes deben cubrir todo el intervalo desde el backup anterior; si se perdieron o no existían, el incremental falla.
- `pg_combinebackup` necesita espacio para el backup sintético resultante (o puede usar `--link`/`--copy-file-range`/`--clone` según versión y sistema de archivos para reducir copias).
- Reduce el tamaño y la duración de los backups en clústeres grandes con pocos cambios diarios, pero la restauración requiere el paso adicional de combinación.

### 4.5 Creación de una réplica con `-R`

Con **`-R`** / `--write-recovery-conf`, `pg_basebackup`:

- Crea el archivo **`standby.signal`** en el directorio del backup.
- Añade a **`postgresql.auto.conf`** el parámetro **`primary_conninfo`** con los datos de conexión usados (y `primary_slot_name` si se indicó `-S`).

El resultado es un `PGDATA` listo para arrancar como **réplica en streaming** del servidor de origen. La replicación física se desarrolla en el mes 11.

---

## 5. Conceptos técnicos importantes

### 5.1 Opciones principales

| Opción | Efecto |
|---|---|
| `-h`, `-p`, `-U`, `-d conninfo` | Conexión (con `-d` se pasa una cadena de conexión completa) |
| `-D directorio` | Directorio de destino (debe no existir o estar vacío; `-` para tar a stdout en ciertos casos) |
| `-F p\|t` | Formato plain o tar |
| `-X stream\|fetch\|none` | Método de inclusión del WAL |
| `-c fast\|spread` | Tipo de checkpoint inicial |
| `-P` / `--progress` | Muestra progreso (con un coste: el servidor estima primero el tamaño total) |
| `-v` | Mensajes detallados |
| `-l etiqueta` | Etiqueta del backup (aparece en `backup_label`) |
| `-z`, `-Z`, `--compress=[client-\|server-]método[:nivel]` | Compresión |
| `-t` / `--target` (PG 15+) | Destino: `client`, `server:/ruta`, `blackhole` |
| `-T antigua=nueva` | Remapear tablespaces (formato plain) |
| `--waldir=ruta` | Ubicación del directorio de WAL en el backup plain (p. ej., en otro volumen) |
| `-r tasa` / `--max-rate` | Limitar la velocidad de transferencia (p. ej., `100M`) para reducir el impacto |
| `-S slot`, `-C` | Usar / crear un slot de replicación |
| `-R` | Escribir la configuración de réplica |
| `--incremental=manifiesto` (PG 17+) | Backup incremental respecto al backup indicado |
| `--manifest-checksums`, `--no-manifest`, `--manifest-force-encode` | Control del manifiesto |
| `--no-verify-checksums` | No verificar checksums de páginas |
| `--no-sync` | No hacer `fsync` al terminar (solo para pruebas) |
| `--no-slot` | No usar slot temporal con `-X stream` |
| `--no-estimate-size` | Omitir la estimación de tamaño con `-P` |

### 5.2 Rendimiento e impacto

- **Monohilo**: `pg_basebackup` transfiere los archivos secuencialmente por una conexión. En clústeres de varios TB, la duración la determina el throughput de esa única conexión (lectura en el servidor, red, escritura en el destino, compresión). Las herramientas de terceros suelen ofrecer paralelismo.
- **Carga en el servidor:** lectura completa del clúster (E/S), checkpoint inicial, CPU si se comprime en el servidor, y la verificación de checksums.
- **`--max-rate`** limita el ancho de banda para proteger la carga productiva, a costa de alargar el backup.
- **Durante el backup**, el WAL generado debe conservarse o transmitirse; con `-X fetch` sin retención suficiente, el backup puede fallar al final.

### 5.3 Códigos de salida y mensajes

- Código **0**: backup completo y sincronizado.
- Código distinto de **0**: el backup no es válido.
- Mensajes como `checksum verification failed in file "...", block N` indican **páginas corruptas** en el origen: el backup se completa (por defecto con estado de error al final si hubo fallos) y el problema debe investigarse en el origen.

### 5.4 `pg_verifybackup` y `pg_combinebackup`

| Herramienta | Función |
|---|---|
| **`pg_verifybackup`** (PG 13+) | Verifica un backup contra su manifiesto: archivos presentes, tamaños, checksums y, si es posible, WAL necesario (usa `pg_waldump` para analizarlo) |
| **`pg_combinebackup`** (PG 17+) | Reconstruye un backup completo sintético a partir de un completo y su cadena de incrementales |

### 5.5 Comparación con herramientas de terceros

| Capacidad | `pg_basebackup` | Herramientas especializadas (pgBackRest, Barman...) |
|---|---|---|
| Backup completo | Sí | Sí |
| Incremental / diferencial | Incremental desde PG 17 | Sí, en todas las versiones soportadas |
| Paralelismo | No | Sí |
| Gestión de retención y catálogo | No | Sí |
| Archivado de WAL integrado | No (se configura aparte) | Sí |
| Repositorios remotos / almacenamiento de objetos | No nativo | Sí (S3, Azure, GCS...) |
| Cifrado | No nativo | Sí |
| Restauración y PITR automatizados | No | Sí |

`pg_basebackup` es suficiente para clústeres pequeños o medianos y para crear réplicas; para estrategias empresariales completas se suele complementar o sustituir por herramientas especializadas.

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación del servidor

```sql
CREATE ROLE backup_repl WITH LOGIN REPLICATION PASSWORD '********';
```

```text
# pg_hba.conf — permitir conexiones de replicación del servidor de backups
# TYPE  DATABASE     USER         ADDRESS          METHOD
host    replication  backup_repl  10.0.5.20/32     scram-sha-256
```

```ini
# postgresql.conf
wal_level       = replica
max_wal_senders = 10
```

**Qué representa:** los requisitos mínimos. La palabra clave `replication` en la columna `DATABASE` de `pg_hba.conf` se refiere a las conexiones de replicación física, no a una base de datos con ese nombre. Tras modificar `pg_hba.conf` basta con recargar la configuración.

### 6.2 Backup en formato tar con WAL en streaming y compresión en el servidor

```bash
pg_basebackup -h db01 -U backup_repl \
              -D /backups/fisicos/2026-12-14 \
              -Ft -X stream \
              --compress=server-zstd:5 \
              -c fast -l "diario 2026-12-14" -P -v
```

```text
pg_basebackup: initiating base backup, waiting for checkpoint to complete
pg_basebackup: checkpoint completed
pg_basebackup: write-ahead log start point: A/3F000028 on timeline 1
pg_basebackup: starting background WAL receiver
pg_basebackup: created temporary replication slot "pg_basebackup_48211"
412345678/412345678 kB (100%), 2/2 tablespaces
pg_basebackup: write-ahead log end point: A/44000100
pg_basebackup: waiting for background process to finish streaming ...
pg_basebackup: syncing data to disk ...
pg_basebackup: renaming backup_manifest.tmp to backup_manifest
pg_basebackup: base backup completed
```

```text
/backups/fisicos/2026-12-14/
├── base.tar.zst        ← directorio de datos principal
├── 16410.tar.zst       ← tablespace con OID 16410
├── pg_wal.tar          ← WAL desde A/3F000028 hasta A/44000100
└── backup_manifest
```

**Qué representa:** un backup autosuficiente del clúster, comprimido en el servidor (reduciendo el tráfico de red), con todo el WAL necesario para alcanzar la consistencia. La salida muestra los LSN de inicio y fin, el slot temporal y los tablespaces procesados.

### 6.3 Verificación del backup

```bash
pg_verifybackup /backups/fisicos/2026-12-14
```

```text
backup successfully verified
```

**Qué representa:** comprobación de que los archivos coinciden con el manifiesto y de que el WAL necesario está presente. En versiones anteriores a PG 18, `pg_verifybackup` no verifica directamente backups en formato tar: era necesario extraerlos antes o verificar backups plain.

### 6.4 Crear una réplica física

```bash
# En el servidor que será réplica, con PostgreSQL detenido y PGDATA vacío
pg_basebackup -h db01 -U backup_repl \
              -D /pgdata/17/main \
              -Fp -X stream -C -S replica_db02 -R -P
```

```ini
# postgresql.auto.conf generado (fragmento)
primary_conninfo  = 'user=backup_repl passfile=''/var/lib/postgresql/.pgpass'' host=db01 port=5432 sslmode=prefer'
primary_slot_name = 'replica_db02'
```

```bash
pg_ctl -D /pgdata/17/main start   # arranca como standby gracias a standby.signal
```

**Qué representa:** en un solo paso se crea un slot permanente en el primario, se copia el clúster con su WAL y se genera la configuración de réplica. Al arrancar, el servidor se conecta al primario y continúa recibiendo WAL desde donde terminó el backup, sin huecos gracias al slot. El rol usado en el ejemplo se reutiliza para la replicación; en producción puede convenir un rol específico.

### 6.5 Backup de un clúster con tablespaces en el mismo servidor (formato plain)

```bash
pg_basebackup -h localhost -U backup_repl \
              -D /backups/clon/main \
              -Fp -X stream \
              -T /pgdata/ts_historico=/backups/clon/ts_historico
```

**Propósito:** evitar que el backup intente escribir en la ruta del tablespace de producción. El mapeo se refleja en los enlaces simbólicos de `pg_tblspc/` de la copia.

### 6.6 Backups incrementales y combinación (PG 17+)

```ini
# postgresql.conf del servidor de origen
summarize_wal         = on
wal_summary_keep_time = '10d'
```

```bash
# Domingo: backup completo
pg_basebackup -h db01 -U backup_repl -D /backups/full_2026-12-13 -Fp -X stream

# Lunes: incremental respecto al completo
pg_basebackup -h db01 -U backup_repl -D /backups/incr_2026-12-14 -Fp -X stream \
              --incremental=/backups/full_2026-12-13/backup_manifest

# Martes: incremental respecto al del lunes
pg_basebackup -h db01 -U backup_repl -D /backups/incr_2026-12-15 -Fp -X stream \
              --incremental=/backups/incr_2026-12-14/backup_manifest

# Restauración: combinar la cadena en un backup completo sintético
pg_combinebackup -o /restauracion/main \
                 /backups/full_2026-12-13 \
                 /backups/incr_2026-12-14 \
                 /backups/incr_2026-12-15
```

**Qué representa:** una cadena completo → incremental → incremental. Cada incremental contiene solo los bloques modificados según los resúmenes de WAL. Para restaurar al estado del martes se combinan los tres directorios en orden; el resultado es un `PGDATA` completo restaurable. Si el directorio del lunes se pierde, el del martes ya no sirve.

### 6.7 Backup con impacto limitado

```bash
pg_basebackup -h db01 -U backup_repl -D /backups/fisicos/limitado \
              -Ft -X stream -z --max-rate=80M -c spread
```

**Propósito:** limitar el ancho de banda a 80 MB/s y usar un checkpoint distribuido para reducir el impacto en la carga productiva. El backup tardará más, lo que también prolonga el periodo durante el cual se acumula WAL a transmitir.

### 6.8 Supervisión del backup en curso

```sql
SELECT pid, phase,
       pg_size_pretty(backup_total)    AS total_estimado,
       pg_size_pretty(backup_streamed) AS enviado,
       tablespaces_total, tablespaces_streamed
FROM   pg_stat_progress_basebackup;
```

```sql
SELECT pid, application_name, client_addr, state, sent_lsn
FROM   pg_stat_replication
WHERE  application_name = 'pg_basebackup';
```

**Qué representan:** `pg_stat_progress_basebackup` (PG 13+) muestra la fase (`waiting for checkpoint to finish`, `streaming database files`, `waiting for wal archiving to finish`, `transferring wal files`...) y el progreso. `pg_stat_replication` muestra los walsenders asociados al backup, incluido el de streaming de WAL.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL `pg_basebackup` | Oracle RMAN |
|---|---|---|
| Ejecución | Cliente que recibe el backup por el protocolo de replicación | Cliente que dirige canales del servidor que leen datafiles |
| Unidad | Clúster completo | Base de datos, tablespaces, datafiles, archivelogs |
| Incremental | PG 17+ (resúmenes de WAL + `pg_combinebackup`) | Niveles 0 y 1 (diferencial y acumulativo), con *block change tracking* |
| Paralelismo | No | Varios canales |
| Catálogo de backups | Manifiesto por backup; sin catálogo central | Control file / recovery catalog |
| Verificación | Checksums de página, manifiesto, `pg_verifybackup` | `VALIDATE`, `RESTORE ... VALIDATE`, `CHECK LOGICAL` |
| Crear una réplica | `pg_basebackup -R` | `DUPLICATE ... FOR STANDBY FROM ACTIVE DATABASE` |
| Combinar incrementales | `pg_combinebackup` en la restauración | Aplicación de incrementales durante `RECOVER`, o *incrementally updated backups* |

RMAN se estudia en las semanas 42–43.

---

## 8. Enfoque profesional DBA

- **Configurar un rol dedicado** con `REPLICATION`, autenticación robusta (`scram-sha-256` o certificados) y entradas específicas en `pg_hba.conf`.
- **Elegir el método de WAL** de forma consciente: `-X stream` para backups autosuficientes; `-X none` solo si el archivado de WAL está garantizado y monitorizado.
- **Verificar cada backup:** código de salida, mensajes de checksums, `pg_verifybackup`.
- **Restaurar periódicamente** y medir el RTO, incluida la combinación de incrementales si se usan.
- **Gestionar los slots:** eliminar los slots creados para réplicas que no llegaron a arrancar; configurar `max_slot_wal_keep_size`.
- **Planificar el impacto:** horario, `--max-rate`, checkpoint distribuido, posibilidad de respaldar desde una réplica.
- **Definir el almacenamiento y la retención** de backups (que `pg_basebackup` no gestiona) y copiarlos fuera del servidor y del sitio.
- **Proteger los backups:** contienen todo el clúster; `pg_basebackup` no cifra, por lo que el cifrado debe aplicarse en el almacenamiento o en el transporte (SSL en la conexión).
- **Valorar herramientas especializadas** cuando el tamaño, la retención, la frecuencia o los requisitos de PITR lo justifiquen.

---

## 9. Consideraciones técnicas

- **El directorio de destino debe estar vacío** o no existir.
- **Formato plain y tablespaces en el mismo servidor:** usar `-T`.
- **`-X fetch`** puede fallar si el WAL se recicla durante el backup; `-X stream` es más robusto.
- **Monohilo:** en clústeres muy grandes la duración puede ser excesiva.
- **Slots permanentes** creados con `-C` retienen WAL si no se consumen.
- **Compatibilidad de versiones:** el backup solo se restaura en la misma versión mayor; el binario `pg_basebackup` debe ser compatible con la versión del servidor (en general, de la misma versión mayor o más nuevo).
- **Incrementales (PG 17+):** dependen de `summarize_wal`, de la retención de resúmenes y de la integridad de toda la cadena.
- **Tablas unlogged:** no se respaldan sus datos.
- **Backup desde réplica:** depende del estado de la réplica; si está muy retrasada, el backup refleja ese retraso.
- **`--no-sync`** deja el backup expuesto a pérdida ante una caída del servidor de backups: solo para pruebas.
- **Opciones dependientes de versión:** compresión en servidor y destinos (PG 15), incrementales (PG 17), verificación de tar con `pg_verifybackup` (PG 18).

---

## 10. Resumen conceptual

- `pg_basebackup` realiza **backups físicos en caliente** del clúster completo a través del **protocolo de replicación**, automatizando el inicio, la copia, el fin, el `backup_label` y el manifiesto.
- Requiere un rol con **`REPLICATION`**, una entrada `replication` en `pg_hba.conf` y **walsenders** disponibles.
- Formatos **plain** (un `PGDATA` listo para usar) y **tar** (archivos por tablespace, cómodos de comprimir y almacenar).
- El WAL puede incluirse con **`-X stream`** (por defecto, más robusto) o **`-X fetch`**, o depender del archivo de WAL con **`-X none`**.
- Verifica los **checksums de página** y genera un **`backup_manifest`** verificable con **`pg_verifybackup`**.
- Con **`-R`** (y `-C -S`) prepara directamente una **réplica física**.
- Desde **PG 17**, admite **backups incrementales** basados en resúmenes de WAL, combinables con **`pg_combinebackup`**.
- Es **monohilo** y no gestiona retención, catálogo, cifrado ni archivado: para estrategias empresariales se complementa con archivado de WAL y, a menudo, con herramientas especializadas.

---

## 11. Referencias y documentación

- [pg_basebackup — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
- [pg_combinebackup](https://www.postgresql.org/docs/current/app-pgcombinebackup.html)
- [Making a Base Backup](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-BASE-BACKUP)
- [Streaming Replication Protocol — BASE_BACKUP](https://www.postgresql.org/docs/current/protocol-replication.html)
- [Replication Slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
- [The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [Write Ahead Log — WAL Summarization (summarize_wal)](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-SUMMARIZATION)
- [Base Backup Progress Reporting (pg_stat_progress_basebackup)](https://www.postgresql.org/docs/current/progress-reporting.html#BASEBACKUP-PROGRESS-REPORTING)
- [Backup Manifest Format](https://www.postgresql.org/docs/current/backup-manifest-format.html)
- [PostgreSQL 17 Release Notes](https://www.postgresql.org/docs/17/release-17.html)
- [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html)
- [Oracle Database 19c Backup and Recovery User's Guide — RMAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
