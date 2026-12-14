# Semana 42 · Día 2 — Backup y recuperación avanzada: Backup sets

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Backup sets
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **backup set** es el **formato propietario de RMAN** para almacenar backups. Es una **estructura lógica** que agrupa el contenido de uno o varios archivos de la base de datos (datafiles, control file, spfile o archived redo logs) y se materializa físicamente en uno o más archivos binarios llamados **backup pieces** (piezas de backup).

Solo RMAN puede crear backup sets y solo RMAN puede **extraer** (restaurar) su contenido.

### 1.2 Propósito

- Almacenar backups de forma **eficiente**: omitiendo bloques no usados, comprimiendo y cifrando.
- Escribir en **cualquier dispositivo**: disco y cinta/SBT (las *image copies* solo pueden ir a disco).
- Permitir **multiplexación**: leer varios archivos a la vez y combinarlos en una misma pieza, para mantener los dispositivos de salida ocupados.
- Ser el formato de los **backups incrementales de nivel 1**.

### 1.3 Importancia y contexto

El backup set es el **formato por defecto** de RMAN y el más usado en producción, especialmente cuando el destino es cinta, una appliance de backup o almacenamiento en la nube. Comprender su estructura es necesario para dimensionar, configurar y diagnosticar backups: tamaño y número de piezas, paralelismo, multiplexación, compresión y su efecto en el tiempo de restauración.

El día 3 estudiará el formato alternativo, las **image copies**, y la comparación entre ambos.

---

## 2. Fundamentos y conceptos

### 2.1 Jerarquía

```text
Backup (comando BACKUP)
 └── Backup set 1  (lógico)           ← un canal produce uno o varios backup sets
      ├── Backup piece 1  (archivo)   ← /backup/ORCL_1a2b3c4d_1_1
      ├── Backup piece 2  (archivo)   ← si se limita el tamaño de pieza o se usa SECTION SIZE
      └── ...
 └── Backup set 2
      └── Backup piece 1
```

| Elemento | Naturaleza | Identificación |
|---|---|---|
| **Backup set** | Lógico: lo que RMAN registra como una unidad de backup | `BS Key`, número de set (`%s`) |
| **Backup piece** | Físico: archivo en disco, o objeto en SBT | `BP Key`, handle (nombre/ruta), número de pieza (`%p`) |
| **Copia** de un backup set | Duplicado de las piezas (duplexing) | Número de copia (`%c`) |

### 2.2 Qué puede contener un backup set

- Un backup set contiene **datafiles** (y opcionalmente control file y spfile) **o** **archived redo logs**, pero **no ambos tipos mezclados**.
- Un backup set de datafiles puede contener varios datafiles (multiplexados).
- El **control file** y el **spfile** pueden ir en un backup set con datafiles o en uno propio (como hace el autobackup).

### 2.3 Compresión de bloques no usados

Al crear un backup set, RMAN **omite bloques que no contienen datos**:

- **Bloques nunca usados** (por encima del *high water mark* de los segmentos o nunca formateados): siempre se omiten en backups de datafiles a backup set (*null block compression*).
- **Bloques no usados actualmente** (*unused block compression*): bloques que pertenecieron a objetos ya eliminados o que están libres en tablespaces gestionados localmente. Se omiten si se cumplen ciertas condiciones (backups a disco o a Oracle Secure Backup, tablespaces gestionados localmente, sin *guaranteed restore points*, entre otras, según la documentación de la versión).

Al restaurar, RMAN **reconstruye** los bloques omitidos como bloques vacíos con formato correcto. Por eso un backup set de una base de datos de 2 TB con 800 GB usados ocupa cerca de 800 GB **antes** de aplicar compresión binaria.

### 2.4 Compresión binaria

Además de omitir bloques vacíos, RMAN puede **comprimir** el contenido (`AS COMPRESSED BACKUPSET`):

| Algoritmo | Características | Licencia |
|---|---|---|
| **BASIC** (por defecto) | Buena tasa de compresión, uso alto de CPU | Incluido |
| **LOW** | Muy rápido, compresión moderada | Advanced Compression Option |
| **MEDIUM** | Equilibrio entre velocidad y tasa; recomendado en muchos casos | Advanced Compression Option |
| **HIGH** | Máxima compresión, muy costoso en CPU; útil con ancho de banda limitado | Advanced Compression Option |

La compresión **reduce** el espacio y el tráfico de E/S/red, pero **aumenta** el uso de CPU tanto al respaldar como al restaurar. Datos ya comprimidos (tablas comprimidas, LOBs con documentos comprimidos) apenas ganan.

### 2.5 Multiplexación

Un canal puede **leer varios archivos simultáneamente** y entrelazar sus bloques en la misma pieza. Objetivo: que la lectura combinada de varios archivos sea suficiente para mantener el **dispositivo de salida** (históricamente, una unidad de cinta que necesitaba un flujo continuo) trabajando a pleno rendimiento.

```text
Nivel de multiplexación = mínimo(FILESPERSET, MAXOPENFILES, número de archivos asignados al canal)
```

| Parámetro | Por defecto | Significado |
|---|---|---|
| `FILESPERSET` | 64 | Máximo de archivos por backup set |
| `MAXOPENFILES` | 8 | Máximo de archivos que un canal lee a la vez |

Efecto en la **restauración**: para restaurar un solo datafile, RMAN debe leer las piezas donde está multiplexado junto a otros archivos. Con mucha multiplexación, restaurar un archivo pequeño puede implicar leer piezas muy grandes. Por eso, en disco, suele preferirse una multiplexación baja o `FILESPERSET` pequeño.

### 2.6 Duplexing

RMAN puede escribir **varias copias idénticas** de un backup set al mismo tiempo (hasta 4), en ubicaciones distintas:

- `BACKUP COPIES 2 ...` o `CONFIGURE DATAFILE BACKUP COPIES FOR DEVICE TYPE DISK TO 2;`
- Útil para tener simultáneamente una copia local y otra en otro destino.
- No aplica a backups en la FRA de forma combinada (las copias deben ir a destinos fuera de ella o según las restricciones documentadas).

Alternativa frecuente: `BACKUP BACKUPSET` (copiar después backup sets existentes a otro dispositivo, por ejemplo de disco a cinta).

---

## 3. Arquitectura y componentes

### 3.1 Flujo de datos en un canal

```text
 Datafiles                 Canal (sesión de servidor)                    Dispositivo
┌──────────┐   lectura   ┌───────────────────────────────────────┐   ┌──────────────────┐
│ df 1     │ ──────────► │ Buffers de entrada (por archivo)      │   │                  │
│ df 2     │ ──────────► │   ▼  comprobación de bloques          │   │ Backup piece     │
│ df 3     │ ──────────► │   ▼  descarte de bloques no usados    │──►│ (disco o SBT)    │
└──────────┘             │   ▼  compresión / cifrado             │   │                  │
                         │ Buffers de salida                     │   └──────────────────┘
                         └───────────────────────────────────────┘
```

- **Buffers de entrada:** su número y tamaño dependen del nivel de multiplexación y del tipo de almacenamiento (por ejemplo, ASM).
- **Comprobación:** cabecera, checksum y, con `CHECK LOGICAL`, coherencia lógica.
- **Buffers de salida:** dependen del dispositivo (disco o SBT).
- La memoria se toma de la **PGA** (E/S síncrona) o de la **SGA**/large pool (con E/S de esclavos).

### 3.2 Nombres de piezas: variables de formato

| Variable | Significado |
|---|---|
| `%U` | Nombre único generado por el sistema (por defecto: `%u_%p_%c`) |
| `%u` | Nombre de 8 caracteres derivado del número de backup set y la hora |
| `%d` | Nombre de la base de datos |
| `%T` | Fecha `YYYYMMDD` |
| `%s` | Número de backup set |
| `%p` | Número de pieza dentro del set |
| `%c` | Número de copia (duplexing) |
| `%t` | Marca de tiempo del backup set |
| `%I` | DBID |

El formato **debe garantizar nombres únicos** (por eso se incluye `%U`, o `%s` y `%p`); un nombre repetido provocaría un error o sobrescritura.

### 3.3 Tamaño de las piezas

- **`MAXPIECESIZE`** (en la configuración del canal): limita el tamaño de cada pieza; útil cuando el sistema de archivos o el destino tienen límites de tamaño de archivo.
- **`SECTION SIZE`** (*multisection backup*): divide un datafile grande en **secciones** que se respaldan en paralelo por distintos canales, cada una en su propia pieza. Resuelve el problema de un datafile enorme (por ejemplo, en un tablespace bigfile) que de otro modo sería procesado por un único canal.

### 3.4 Registro en el repositorio

Cada backup set y cada pieza se registra en el control file (y en el catálogo): claves, handle, dispositivo, tamaño, tipo, nivel incremental, SCN y tiempo de checkpoint de cada datafile incluido, etiqueta, estado (`AVAILABLE`, `EXPIRED`, `UNAVAILABLE`), compresión y cifrado.

---

## 4. Funcionamiento interno

### 4.1 Creación de backup sets en un `BACKUP DATABASE` con 4 canales

1. RMAN obtiene la lista de datafiles y sus tamaños.
2. Los **distribuye** entre los 4 canales, intentando equilibrar el volumen.
3. Para cada canal, agrupa sus archivos en backup sets según `FILESPERSET`.
4. Cada canal lee sus archivos (hasta `MAXOPENFILES` a la vez), procesa los bloques y escribe la pieza (o varias, si se alcanza `MAXPIECESIZE` o se usa `SECTION SIZE`).
5. Al terminar cada set, se registra en el repositorio.
6. Si `CONTROLFILE AUTOBACKUP` está activo, se crea al final un backup set adicional con control file y spfile.

### 4.2 Restauración desde un backup set

1. RMAN consulta el repositorio y selecciona los backup sets necesarios (el más reciente adecuado; si hay incrementales, el nivel 0 y luego los nivel 1 en el `RECOVER`).
2. Asigna canales y lee las piezas.
3. **Extrae** de cada pieza los bloques del archivo a restaurar (descartando los de otros archivos multiplexados) y escribe el datafile, **reconstruyendo** los bloques omitidos.
4. Si una pieza no está disponible o está dañada, RMAN intenta **otra copia** (duplexada) o **otro backup** anterior (*restore failover*), siempre que existan en el repositorio.

### 4.3 Incrementales en backup sets

Los backups **incrementales de nivel 1** se almacenan **siempre** como backup sets: contienen únicamente los bloques cuyo SCN es posterior al del backup de referencia. En la fase de `RECOVER`, RMAN aplica esos bloques sobre los datafiles restaurados, sustituyendo bloque a bloque, antes de aplicar redo.

### 4.4 Cifrado

Modos de cifrado de backup sets (las image copies no se cifran):

| Modo | Clave | Restauración |
|---|---|---|
| **Transparente** | Keystore (wallet) de la base de datos | Requiere el keystore abierto; transparente para el operador |
| **Por contraseña** | `SET ENCRYPTION ON IDENTIFIED BY ... ONLY` | Requiere la contraseña (`SET DECRYPTION IDENTIFIED BY`) |
| **Dual** | Keystore **o** contraseña | Cualquiera de los dos |

Sin el keystore o la contraseña, **el backup es irrecuperable**. La custodia de claves forma parte de la estrategia de backup.

---

## 5. Conceptos técnicos importantes

### 5.1 Backup sets frente a image copies (adelanto)

| Aspecto | Backup set | Image copy |
|---|---|---|
| Formato | Propietario de RMAN | Copia exacta del archivo |
| Dispositivo | Disco y SBT | Solo disco |
| Bloques no usados | Omitidos | Copiados |
| Compresión / cifrado | Sí | No |
| Multiplexación | Sí | No |
| Incrementales de nivel 1 | Sí (único formato) | No (solo nivel 0) |
| Restauración | Requiere extraer con RMAN | Puede usarse directamente (`SWITCH`) |

### 5.2 Rendimiento: dónde está el cuello de botella

Un backup set tiene tres fases que pueden limitar el rendimiento:

1. **Lectura** de los datafiles (E/S de entrada).
2. **Procesamiento** (CPU: comprobación de bloques, compresión, cifrado).
3. **Escritura** al dispositivo (E/S de salida, red, MML).

`V$BACKUP_ASYNC_IO` / `V$BACKUP_SYNC_IO` muestran estadísticas de E/S por archivo y ayudan a localizar el cuello: si los buffers de salida esperan, el dispositivo es lento; si el canal está siempre en CPU, la compresión es el límite.

### 5.3 Restauración selectiva y granularidad

Gracias al repositorio, RMAN sabe qué backup set contiene cada datafile, archived log, control file o spfile, y puede restaurar **un único archivo** desde backups de la base de datos completa. Esta es una diferencia clave frente a PostgreSQL, donde el backup físico se restaura como clúster.

### 5.4 Conservación a largo plazo

- **`KEEP UNTIL TIME 'fecha'`** o **`KEEP FOREVER`** (este último requiere catálogo de recuperación): crea un backup de **archivado** que la política de retención no considera obsoleto.
- Un backup `KEEP` es autocontenido: RMAN incluye los archived logs necesarios para hacerlo consistente, y no puede usarse como base de incrementales.

### 5.5 Backup de backups

- `BACKUP BACKUPSET ...` copia backup sets existentes (por ejemplo, del disco a cinta) y permite liberar luego el disco (`DELETE INPUT`).
- Estrategia típica *disk-to-disk-to-tape*: backup diario a disco (restauración rápida) y copia posterior a cinta/nube (retención larga y protección fuera del sitio).

---

## 6. Ejemplos ilustrativos

### 6.1 Backup de la base de datos en backup sets comprimidos

```text
RMAN> BACKUP AS COMPRESSED BACKUPSET DATABASE
        FORMAT '/backup/ORCL/%d_%T_%U'
        TAG 'FULL_20261215';
```

```text
Starting backup at 15-DEC-26
using channel ORA_DISK_1
using channel ORA_DISK_2
channel ORA_DISK_1: starting compressed full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00005 name=+DATA/ORCL/DATAFILE/ventas.270.1150000001
input datafile file number=00001 name=+DATA/ORCL/DATAFILE/system.256.1150000000
...
channel ORA_DISK_1: starting piece 1 at 15-DEC-26
channel ORA_DISK_2: starting compressed full datafile backup set
...
channel ORA_DISK_1: finished piece 1 at 15-DEC-26
piece handle=/backup/ORCL/ORCL_20261215_3t3c4k2p_1_1 tag=FULL_20261215 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:41:12
...
Finished backup at 15-DEC-26

Starting Control File and SPFILE Autobackup at 15-DEC-26
piece handle=/fra/ORCL/AUTOBACKUP/2026_12_15/o1_mf_s_1150123456_mx8k2p_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 15-DEC-26
```

**Qué representa:** cada canal crea backup sets con varios datafiles multiplexados; cada set se escribe en una o más piezas con nombre único (`%U`). Al final, el autobackup genera un backup set propio con control file y spfile en la FRA.

### 6.2 Listado de backup sets

```text
RMAN> LIST BACKUP SUMMARY;

Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
3210    B  F  A DISK        15-DEC-26       1       1       YES        FULL_20261215
3211    B  F  A DISK        15-DEC-26       1       1       YES        FULL_20261215
3212    B  F  A DISK        15-DEC-26       1       1       NO         TAG20261215T014530
3213    B  A  A DISK        15-DEC-26       1       1       YES        TAG20261215T070002
```

**Interpretación:** `TY B` = backup set; `LV F` = full, `0`/`1` = nivel incremental, `A` = archived logs; `S A` = disponible (*AVAILABLE*). El set 3212 sin compresión es el autobackup de control file/spfile.

### 6.3 Contenido de un backup set

```text
RMAN> LIST BACKUPSET 3210;

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
3210    Full    96.20G     DISK        00:41:12     15-DEC-26
        BP Key: 3410   Status: AVAILABLE  Compressed: YES  Tag: FULL_20261215
        Piece Name: /backup/ORCL/ORCL_20261215_3t3c4k2p_1_1
  List of Datafiles in backup set 3210
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 88231940   15-DEC-26             NO     +DATA/ORCL/DATAFILE/system.256.1150000000
  5       Full 88231944   15-DEC-26             NO     +DATA/ORCL/DATAFILE/ventas.270.1150000001
```

**Qué representa:** el backup set lógico 3210, su pieza física (`BP Key 3410`) y los datafiles que contiene, con el **SCN de checkpoint** de cada uno en el momento del backup. Al ser un backup en caliente, los SCN pueden diferir entre archivos: el redo los hará consistentes.

### 6.4 Control de multiplexación, tamaño de pieza y secciones

```text
RUN {
  ALLOCATE CHANNEL d1 DEVICE TYPE DISK FORMAT '/backup/ORCL/%d_%U' MAXPIECESIZE 32G;
  ALLOCATE CHANNEL d2 DEVICE TYPE DISK FORMAT '/backup/ORCL/%d_%U' MAXPIECESIZE 32G;
  ALLOCATE CHANNEL d3 DEVICE TYPE DISK FORMAT '/backup/ORCL/%d_%U' MAXPIECESIZE 32G;
  ALLOCATE CHANNEL d4 DEVICE TYPE DISK FORMAT '/backup/ORCL/%d_%U' MAXPIECESIZE 32G;
  BACKUP AS COMPRESSED BACKUPSET
         SECTION SIZE 64G
         FILESPERSET 1
         DATABASE TAG 'FULL_MS';
}
```

**Qué representa:** cada backup set contiene un solo datafile (restauraciones individuales más rápidas), los datafiles grandes se dividen en secciones de 64 GB procesadas en paralelo por los cuatro canales, y ninguna pieza supera los 32 GB.

### 6.5 Duplexing y copia a SBT

```text
RMAN> BACKUP COPIES 2 ARCHIVELOG ALL NOT BACKED UP
        FORMAT '/backup/ORCL/arch_%U', '/backup_remoto/ORCL/arch_%U';

RMAN> RUN {
        ALLOCATE CHANNEL t1 DEVICE TYPE SBT PARMS 'SBT_LIBRARY=/opt/mml/lib/libobk.so';
        BACKUP BACKUPSET COMPLETED BEFORE 'SYSDATE-1' DELETE INPUT;
      }
```

**Qué representa:** los archived logs no respaldados se escriben simultáneamente en dos destinos; después, los backup sets de más de un día se copian a cinta mediante la biblioteca del proveedor y se eliminan del disco. La cadena `PARMS` y la ruta de la biblioteca dependen del software de gestión de medios.

### 6.6 Cifrado por contraseña

```text
RMAN> SET ENCRYPTION ON IDENTIFIED BY "********" ONLY;
RMAN> BACKUP AS COMPRESSED BACKUPSET DATABASE TAG 'FULL_CIFRADO';

-- Para restaurar:
RMAN> SET DECRYPTION IDENTIFIED BY "********";
RMAN> RESTORE DATABASE FROM TAG 'FULL_CIFRADO';
```

**Qué representa:** un backup cifrado que solo puede restaurarse con la contraseña. Útil para enviar backups fuera de la organización (por ejemplo, para restaurar en otro entorno sin compartir el keystore). Si la contraseña se pierde, el backup es inservible.

### 6.7 Rendimiento de E/S de un backup

```sql
SELECT filename, type, status,
       ROUND(effective_bytes_per_second / 1024 / 1024) AS mb_s,
       io_count, ready, long_waits
FROM   v$backup_async_io
WHERE  type IN ('INPUT', 'OUTPUT', 'AGGREGATE')
  AND  close_time > SYSDATE - 1
ORDER  BY close_time DESC;
```

**Qué representa:** throughput efectivo de lectura (INPUT) y escritura (OUTPUT) de cada archivo. Un `long_waits` alto en la salida indica que el dispositivo de destino es el cuello de botella; en la entrada, que lo es la lectura de los datafiles.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle backup set | PostgreSQL |
|---|---|---|
| Formato | Propietario, solo legible por RMAN | `pg_basebackup` tar o plain (archivos estándar); formatos de herramientas de terceros |
| Omisión de bloques vacíos | Sí | No: se copian los archivos completos (el espacio libre dentro de los archivos se copia) |
| Multiplexación | Sí | No |
| Restauración de un archivo concreto | Sí | No (clúster) |
| Incrementales | Nivel 1 como backup set | Archivos `INCREMENTAL.*` (PG 17) combinados con `pg_combinebackup` |
| Cifrado nativo | Sí (con licencia en disco) | No nativo |

---

## 8. Enfoque profesional DBA

- **Elegir backup sets** para backups a cinta/SBT/nube, incrementales, compresión y cifrado.
- **Ajustar multiplexación y `FILESPERSET`** pensando en la **restauración**, no solo en el backup.
- **Usar `SECTION SIZE`** para datafiles grandes y aprovechar el paralelismo.
- **Elegir el algoritmo de compresión** según CPU disponible, ancho de banda y licencia; medir su efecto también al restaurar.
- **Gestionar el cifrado** con custodia de claves (keystore respaldado, contraseñas en una bóveda) y probar la restauración cifrada.
- **Nombrar piezas** con formatos únicos y descriptivos; usar etiquetas significativas.
- **Mantener varias copias** (duplexing o `BACKUP BACKUPSET`) en distintas ubicaciones.
- **Supervisar** el rendimiento con `V$BACKUP_ASYNC_IO` y los trabajos con `V$RMAN_BACKUP_JOB_DETAILS`.
- **Validar** regularmente con `RESTORE ... VALIDATE` y `VALIDATE BACKUPSET`.

---

## 9. Consideraciones técnicas

- **Solo RMAN** puede restaurar el contenido de un backup set: sin RMAN (y sin el repositorio o la capacidad de catalogar las piezas) no hay restauración.
- **Archived logs y datafiles** no se mezclan en el mismo backup set.
- **Alta multiplexación** penaliza la restauración de archivos individuales.
- **Compresión LOW/MEDIUM/HIGH** requiere Advanced Compression Option; **cifrado a disco** requiere Advanced Security Option (con excepciones documentadas).
- **La compresión de bloques no usados** tiene condiciones (por ejemplo, no se aplica si existen guaranteed restore points); verificar en la documentación de la versión.
- **Piezas perdidas** invalidan su backup set; `CROSSCHECK` marca su estado como `EXPIRED`.
- **Incrementales de nivel 1** dependen de su nivel 0 y de los nivel 1 anteriores (diferenciales): perder uno rompe la cadena hasta el siguiente nivel 0 o acumulativo.

---

## 10. Resumen conceptual

- Un **backup set** es una unidad lógica de backup de RMAN, almacenada en una o varias **backup pieces** (archivos binarios propietarios).
- Contiene datafiles (más control file/spfile) **o** archived logs, nunca ambos mezclados.
- **Omite bloques no usados** y admite **compresión** (BASIC incluida; LOW/MEDIUM/HIGH con licencia) y **cifrado** (transparente, contraseña o dual).
- Admite **multiplexación** (`FILESPERSET`, `MAXOPENFILES`), **duplexing** (`COPIES`), **piezas limitadas** (`MAXPIECESIZE`) y **multisección** (`SECTION SIZE`).
- Es el formato de los **incrementales de nivel 1** y el único válido para **SBT**.
- Restaurar implica que RMAN **extraiga** los archivos; con duplicados o backups anteriores, RMAN aplica *restore failover*.
- Su diseño debe equilibrar velocidad de backup, espacio y, sobre todo, **velocidad de restauración**.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Backing Up the Database*, *Configuring the RMAN Environment: Advanced Topics* y *Tuning RMAN Performance*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *BACKUP*, *formatSpec*, *CONFIGURE* y *LIST*
- [Oracle Database 19c Reference — V$BACKUP_SET, V$BACKUP_PIECE, V$BACKUP_ASYNC_IO](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
