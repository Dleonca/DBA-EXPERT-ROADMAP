# Semana 49 · Día 3 — Alta disponibilidad empresarial: ASM avanzado

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Oracle Automatic Storage Management (ASM) avanzado
> **Motor:** Oracle Grid Infrastructure / Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Oracle Automatic Storage Management (ASM)** es el gestor de volúmenes y sistema de archivos de Oracle diseñado específicamente para los archivos de la base de datos. Agrupa discos en **grupos de discos** (*disk groups*), reparte (**striping**) los datos uniformemente entre todos los discos del grupo y, opcionalmente, los **duplica** (**mirroring**) entre **grupos de fallo** (*failure groups*), sin necesidad de un gestor de volúmenes del sistema operativo.

ASM forma parte de **Grid Infrastructure** y es el almacenamiento habitual de Oracle RAC, de Exadata y de muchas instalaciones de instancia única.

### 1.2 Propósito

- **Simplificar** la gestión del almacenamiento: los archivos se crean y se nombran automáticamente (OMF) dentro de grupos de discos.
- **Rendimiento**: distribución uniforme de la E/S en todos los discos.
- **Disponibilidad**: espejo entre failure groups, tolerancia al fallo de discos o de cabinas completas.
- **Operaciones en línea**: añadir, eliminar o sustituir discos con **reequilibrado** (*rebalance*) automático sin detener la base de datos.
- **Almacenamiento compartido** coherente para RAC.

### 1.3 Importancia y contexto

En el día 2 se vio que Clusterware almacena el OCR y los voting files normalmente en ASM; en RAC, todos los archivos de la base de datos residen en ASM. Comprender la redundancia, los failure groups, el reequilibrado y la recuperación de discos es esencial para garantizar que el **almacenamiento compartido**, que es una sola copia de los datos en RAC, no sea un punto de fallo. Este tema profundiza en los aspectos avanzados, partiendo de lo visto anteriormente sobre ASM como destino de backups y FRA.

---

## 2. Fundamentos y conceptos

### 2.1 Estructuras

| Estructura | Descripción |
|---|---|
| **Disco ASM** | Dispositivo (LUN, partición, disco) asignado a ASM |
| **Grupo de discos** | Conjunto de discos gestionado como una unidad; los archivos se reparten entre todos sus discos |
| **Failure group** | Subconjunto de discos de un grupo que pueden fallar juntos (por ejemplo, los de una misma controladora o cabina); las copias espejo se colocan en failure groups **distintos** |
| **Allocation Unit (AU)** | Unidad básica de asignación en un disco (configurable al crear el grupo: 1, 2, 4, 8, 16, 32 o 64 MB; los asistentes de versiones recientes suelen proponer 4 MB) |
| **Extent** | Unidad de asignación de un archivo, compuesta por una o más AU; los tamaños de extent crecen automáticamente en archivos grandes (*variable extent size*) |
| **Archivo ASM** | Datafile, redo log, control file, archived log, backup piece, spfile, OCR, voting file... con nombre OMF (`+DATA/ORCL/DATAFILE/users.271.1150000123`) |

### 2.2 Striping

| Tipo | Tamaño de la franja | Uso |
|---|---|---|
| **Coarse** (grueso) | El tamaño de la AU | Datafiles, archived logs, backups (por defecto para la mayoría de archivos) |
| **Fine** (fino) | 128 KB | Archivos pequeños sensibles a la latencia (antiguamente control files y redo logs; configurable mediante plantillas) |

Cada archivo se reparte entre **todos** los discos del grupo: un datafile de 100 GB en un grupo de 10 discos tiene su contenido distribuido uniformemente en los 10, y su E/S también.

### 2.3 Redundancia

| Tipo | Copias de cada extent | Failure groups mínimos | Tolera |
|---|---|---|---|
| **EXTERNAL** | 1 (ASM no duplica; confía en la redundancia de la cabina) | 1 | Nada a nivel ASM |
| **NORMAL** | 2 | 2 (3 si contiene voting files) | Fallo de un failure group |
| **HIGH** | 3 | 3 (5 si contiene voting files) | Fallo de dos failure groups |
| **FLEX** (12.2+) | Configurable por **file group** (por base de datos o PDB) | 3 | Según la redundancia de cada file group |
| **EXTENDED** (12.2+) | Para clústeres extendidos entre sitios | Por sitio | Pérdida de un sitio |

Con redundancia NORMAL/HIGH, la **capacidad utilizable** es aproximadamente la mitad/un tercio de la bruta, menos el espacio reservado para poder restaurar la redundancia tras perder un failure group.

### 2.4 Failure groups

- Por defecto, **cada disco es su propio failure group**.
- Se definen explícitamente para reflejar los dominios de fallo reales: por ejemplo, un failure group por controladora o por cabina; así, la pérdida de una cabina completa no destruye ambas copias.
- **Quorum failure group**: failure group que solo contiene voting files (sin datos), útil para tener el tercer voto en un tercer sitio (por ejemplo, un disco NFS pequeño) en clústeres extendidos.

### 2.5 Instancia ASM

ASM se ejecuta como una **instancia** especial (`+ASM1`, `+ASM2`...) que:

- Monta los grupos de discos y gestiona sus metadatos.
- **No** accede a los datos en nombre de la base de datos: entrega a las instancias de base de datos el **mapa de extents** de cada archivo; las instancias de base de datos hacen la E/S **directamente** a los discos.
- Con **Flex ASM** (12c+), no es necesario que haya una instancia ASM en cada nodo: las bases de datos pueden usar una instancia ASM remota a través de la red, y si una instancia ASM cae, las bases de datos se conectan a otra.

---

## 3. Arquitectura y componentes

### 3.1 Esquema

```text
┌──────────── Nodo 1 ─────────────┐   ┌──────────── Nodo 2 ─────────────┐
│ Instancia BD ORCL1              │   │ Instancia BD ORCL2              │
│   ASMB ── metadatos ── +ASM1    │   │   ASMB ── metadatos ── +ASM2    │
│   │  (mapa de extents)  RBAL    │   │   │                      RBAL   │
│   │                     ARBn    │   │   │                      ARBn   │
│   │                     GMON    │   │   │                      GMON   │
│   └── E/S directa ──┐           │   │   └── E/S directa ──┐           │
└─────────────────────┼───────────┘   └─────────────────────┼───────────┘
                      ▼                                     ▼
        Grupo de discos DATA (NORMAL)
        ┌───────── FG cabina_A ─────────┐   ┌───────── FG cabina_B ─────────┐
        │ disk1  disk2  disk3  disk4    │   │ disk5  disk6  disk7  disk8    │
        │ (extent primario o espejo)    │   │ (copia espejo en otra cabina) │
        └───────────────────────────────┘   └───────────────────────────────┘
```

### 3.2 Procesos de ASM

| Proceso | Función |
|---|---|
| **RBAL** | Coordina el reequilibrado de los grupos de discos |
| **ARBn** / **ARB0…** | Realizan el movimiento de extents durante el reequilibrado |
| **GMON** | Gestiona la pertenencia de los discos (online/offline) en los grupos de discos |
| **MARK** | Marca extents como desactualizados (*stale*) cuando un disco está offline |
| **ASMB** (en la instancia de base de datos) | Comunica la instancia de base de datos con la instancia ASM |
| **SCRB** (12c+) | *Scrubbing*: comprobación y reparación de corrupción lógica con la copia espejo |

### 3.3 Atributos de los grupos de discos

| Atributo | Función |
|---|---|
| `au_size` | Tamaño de la AU (al crear el grupo) |
| `compatible.asm` | Versión mínima de ASM que puede montar el grupo; habilita funcionalidades |
| `compatible.rdbms` | Versión mínima de base de datos que puede usar el grupo |
| `compatible.advm` | Para volúmenes ADVM/ACFS |
| **`disk_repair_time`** | Tiempo que un disco puede estar offline antes de ser eliminado del grupo (3,6 h en versiones antiguas; 12 h por defecto desde 12.2; comprobar en la versión instalada) |
| `failgroup_repair_time` | Equivalente para failure groups completos |
| `content.type` | `data`, `recovery`, `system`: optimiza la colocación de copias espejo |
| `sector_size`, `logical_sector_size` | Tamaño de sector (512 B o 4 KB) |
| `appliance.mode`, `thin_provisioned`, `access_control.enabled` | Otras características |

Los atributos `compatible.*` **solo pueden aumentarse**, nunca reducirse.

### 3.4 Asignación de discos

| Método | Descripción |
|---|---|
| **ASM Filter Driver (ASMFD)** | Controlador del kernel (Linux) que identifica los discos ASM y **filtra escrituras no autorizadas** (protege frente a escrituras accidentales con `dd`, etc.) |
| **ASMLIB** | Biblioteca anterior para identificar discos (sigue existiendo, con su propio ciclo de vida) |
| **udev** | Reglas del sistema operativo para nombres y permisos persistentes |

### 3.5 ACFS y ADVM

- **ADVM** (*ASM Dynamic Volume Manager*): volúmenes sobre grupos de discos ASM.
- **ACFS** (*ASM Cluster File System*): sistema de archivos de clúster sobre ADVM, para archivos que no son de la base de datos (binarios compartidos, exportaciones, archivos de aplicación), con snapshots y replicación.

---

## 4. Funcionamiento interno

### 4.1 Reequilibrado (*rebalance*)

Cada vez que cambia la composición de un grupo de discos (se añade, elimina o redimensiona un disco), ASM **redistribuye** los extents para mantener el reparto uniforme:

1. RBAL calcula el plan de reequilibrado.
2. Los procesos ARBn mueven extents entre discos, en línea, mientras la base de datos funciona.
3. Al terminar, el reparto es uniforme y, en una eliminación, el disco queda libre para retirarse.

| Control | Efecto |
|---|---|
| **`ASM_POWER_LIMIT`** (parámetro de la instancia ASM) / cláusula `REBALANCE POWER n` | Intensidad del reequilibrado (más potencia = más rápido, más impacto en la E/S) |
| `V$ASM_OPERATION` | Progreso y tiempo estimado (`EST_MINUTES`) |
| Fases | En versiones recientes: `COMPACT`, `REBALANCE`, `RESYNC`, `PREPARE`... visibles en `V$ASM_OPERATION.PASS` |

Buenas prácticas: añadir o eliminar **varios discos en una sola operación** (un solo reequilibrado), y ajustar la potencia a la ventana disponible.

### 4.2 Fallo de un disco con redundancia (*fast mirror resync*)

1. Un disco deja de responder: ASM lo pone **OFFLINE**.
2. Las lecturas se sirven desde la copia espejo; las escrituras se registran como pendientes (los extents del disco quedan marcados como desactualizados).
3. Empieza a contar **`disk_repair_time`**:
   - Si el disco vuelve antes (fallo transitorio: cable, controladora, reinicio de cabina), `ALTER DISKGROUP ... ONLINE DISK` → ASM **resincroniza** solo los extents modificados durante la ausencia (*fast mirror resync*), sin reequilibrado completo.
   - Si no vuelve a tiempo, ASM **elimina** (*drop*) el disco del grupo y **reequilibra** para restaurar la redundancia en los discos restantes (si hay espacio suficiente).
4. El disco averiado se sustituye y se añade de nuevo (`ADD DISK`, o `REPLACE DISK` en versiones recientes, que evita un doble reequilibrado).

### 4.3 Lecturas preferentes (*preferred read failure groups*)

En **clústeres extendidos**, cada nodo puede leer preferentemente de los discos de su sitio (parámetro de ASM `ASM_PREFERRED_READ_FAILURE_GROUPS`), evitando la latencia de leer del sitio remoto. Las escrituras siempre van a ambas copias.

### 4.4 Recuperación de corrupción con el espejo

Si la base de datos lee un bloque corrupto de un extent, ASM puede intentar leer la **copia espejo** y, si es válida, **reparar** la copia dañada (con redundancia normal o alta). El *scrubbing* (12c+) permite realizar esta comprobación de forma proactiva (`ALTER DISKGROUP ... SCRUB`).

---

## 5. Conceptos técnicos importantes

### 5.1 Diseño de grupos de discos

| Práctica | Motivo |
|---|---|
| Dos grupos principales: **DATA** (datafiles, control files, redo) y **RECO** (FRA: archived logs, backups, flashback, copias de control file y redo) | Separar los datos de su protección |
| Grupo dedicado para **OCR/voting files** (por ejemplo, `OCRVOTE` o `GRID`) en redundancia normal o alta | Aislar la configuración del clúster |
| **Discos del mismo tamaño y rendimiento** en cada grupo | El reparto uniforme supone discos homogéneos; un disco lento o pequeño limita a todos |
| **Failure groups** alineados con los dominios de fallo reales | La redundancia sirve para algo solo si las copias están en dominios independientes |
| **Redundancia EXTERNAL** solo si la cabina proporciona RAID y alta disponibilidad | Evitar duplicar la protección (y el coste) o quedarse sin ella |
| Reservar **espacio libre** para restaurar la redundancia tras perder un failure group | `REQUIRED_MIRROR_FREE_MB` y `USABLE_FILE_MB` en `V$ASM_DISKGROUP` |

### 5.2 Espacio: `USABLE_FILE_MB`

En `V$ASM_DISKGROUP`:

| Columna | Significado |
|---|---|
| `TOTAL_MB`, `FREE_MB` | Espacio bruto total y libre |
| `REQUIRED_MIRROR_FREE_MB` | Espacio que debe quedar libre para restaurar la redundancia tras perder el failure group más grande |
| **`USABLE_FILE_MB`** | Espacio realmente utilizable para nuevos archivos teniendo en cuenta la redundancia y el espacio requerido para la reconstrucción |

Un `USABLE_FILE_MB` **negativo** significa que, si falla un failure group, ASM **no podrá** restaurar la redundancia completa: hay que añadir capacidad.

### 5.3 Herramientas

| Herramienta | Uso |
|---|---|
| **`asmcmd`** | Navegar por los archivos (`ls`, `du`, `cp`), gestionar grupos de discos (`lsdg`, `lsdsk`, `lsop`, `mkdg`, `chdg`), afinidad, plantillas, ACFS (`volcreate`...), copia de spfile/password file |
| **SQL*Plus** en la instancia ASM (`sqlplus / as sysasm`) | `CREATE/ALTER/DROP DISKGROUP`, vistas `V$ASM_*` |
| **`asmca`** | Asistente gráfico |
| **`srvctl`** | Estado de ASM y grupos de discos como recursos de Clusterware |
| **`amdu`** | Utilidad de diagnóstico para extraer datos de discos ASM (uso con soporte) |

### 5.4 Vistas principales

| Vista | Información |
|---|---|
| `V$ASM_DISKGROUP` | Grupos: estado, tipo de redundancia, espacio, `USABLE_FILE_MB`, `OFFLINE_DISKS` |
| `V$ASM_DISK` | Discos: grupo, failure group, ruta, estado (`MOUNT_STATUS`, `HEADER_STATUS`, `MODE_STATUS`), tamaño, errores, `REPAIR_TIMER` |
| `V$ASM_OPERATION` | Operaciones en curso (rebalance, resync) y estimaciones |
| `V$ASM_FILE`, `V$ASM_ALIAS` | Archivos y nombres |
| `V$ASM_ATTRIBUTE` | Atributos de cada grupo |
| `V$ASM_CLIENT` | Instancias de base de datos que usan cada grupo |
| `V$ASM_DISK_IOSTAT` | Estadísticas de E/S por disco y cliente |

### 5.5 Seguridad y privilegios

- Privilegio **`SYSASM`** para administrar ASM (separado de `SYSDBA`); grupos del sistema operativo `asmadmin`, `asmdba`, `asmoper` para la separación de funciones.
- Con `access_control.enabled`, control de acceso a archivos ASM por usuario.
- ASMFD protege los discos frente a escrituras accidentales fuera de ASM.

---

## 6. Ejemplos ilustrativos

### 6.1 Crear un grupo de discos con failure groups por cabina

```sql
-- Conectado a la instancia ASM como SYSASM
CREATE DISKGROUP DATA NORMAL REDUNDANCY
  FAILGROUP cabina_a DISK 'AFD:DATA_A01', 'AFD:DATA_A02', 'AFD:DATA_A03', 'AFD:DATA_A04'
  FAILGROUP cabina_b DISK 'AFD:DATA_B01', 'AFD:DATA_B02', 'AFD:DATA_B03', 'AFD:DATA_B04'
  ATTRIBUTE 'au_size' = '4M',
            'compatible.asm' = '19.0.0.0.0',
            'compatible.rdbms' = '19.0.0.0.0',
            'disk_repair_time' = '8h',
            'content.type' = 'data';
```

**Qué representa:** cada extent tiene su copia primaria en una cabina y su espejo en la otra: la pérdida completa de una cabina no provoca pérdida de datos. `disk_repair_time` de 8 h da margen para resolver fallos transitorios sin reequilibrado completo.

### 6.2 Estado y espacio de los grupos de discos

```bash
asmcmd lsdg
```

```text
State    Type    Rebal  Sector  Logical_Sector  Block       AU  Total_MB   Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Voting_files  Name
MOUNTED  NORMAL  N         512             512   4096  4194304   8388608   3145728          1048576          1048576              0             N  DATA/
MOUNTED  NORMAL  N         512             512   4096  4194304   4194304   1572864           524288           524288              0             N  RECO/
MOUNTED  NORMAL  N         512             512   4096  1048576     30720     29696            10240             9728              0             Y  OCRVOTE/
```

**Interpretación:** en DATA, de 8 TB brutos quedan 3 TB libres, pero solo 1 TB es utilizable para archivos nuevos (redundancia normal y reserva para reconstruir tras perder un failure group). OCRVOTE contiene los voting files.

### 6.3 Discos y su estado

```sql
SELECT g.name AS grupo, d.failgroup, d.name AS disco, d.path,
       d.mount_status, d.mode_status, d.state, d.repair_timer,
       d.total_mb, d.free_mb, d.read_errs, d.write_errs
FROM   v$asm_disk d
JOIN   v$asm_diskgroup g ON g.group_number = d.group_number
ORDER  BY g.name, d.failgroup, d.name;
```

**Qué representa:** inventario de discos con su failure group, estado (`ONLINE`/`OFFLINE`), temporizador de reparación (si está offline) y errores de E/S.

### 6.4 Disco offline temporal y resincronización

```text
-- Alert log de ASM
WARNING: Disk 5 (DATA_B02) in group 1 mode 0x7f is now being offlined
...
NOTE: disk DATA_B02 has been offlined; repair timer started (28800 seconds)
```

```sql
-- Tras resolver el problema de la controladora (antes de que expire el temporizador)
ALTER DISKGROUP DATA ONLINE DISK DATA_B02;
```

```sql
SELECT group_number, operation, pass, state, power, sofar, est_work, est_minutes
FROM   v$asm_operation;
--  1  ONLIN  RESYNC  RUN  4  18210  20480  1
```

**Interpretación:** el disco volvió y ASM resincroniza solo los extents modificados durante su ausencia (fast mirror resync), en lugar de un reequilibrado completo.

### 6.5 Sustituir un disco averiado

```sql
-- El disco DATA_A03 falló definitivamente y fue eliminado tras disk_repair_time.
-- Añadir el disco nuevo y reequilibrar con potencia moderada:
ALTER DISKGROUP DATA ADD FAILGROUP cabina_a DISK 'AFD:DATA_A03N' REBALANCE POWER 8;

-- Alternativa (versiones recientes), si el disco aún figura como offline en el grupo:
ALTER DISKGROUP DATA REPLACE DISK DATA_A03 WITH 'AFD:DATA_A03N' POWER 8;
```

**Qué representa:** la incorporación de un disco nuevo con su reequilibrado; `REPLACE DISK` reconstruye el contenido del disco sustituido directamente (similar a una resincronización) sin un doble reequilibrado.

### 6.6 Añadir capacidad en una sola operación

```sql
ALTER DISKGROUP DATA
  ADD FAILGROUP cabina_a DISK 'AFD:DATA_A05', 'AFD:DATA_A06'
  ADD FAILGROUP cabina_b DISK 'AFD:DATA_B05', 'AFD:DATA_B06'
  REBALANCE POWER 6;
```

```sql
SELECT operation, pass, state, power, sofar, est_work, est_minutes FROM v$asm_operation;
```

**Qué representa:** los cuatro discos se añaden en una única operación (un solo reequilibrado), manteniendo el equilibrio entre failure groups.

### 6.7 Navegar por los archivos con asmcmd

```bash
asmcmd ls -l +DATA/ORCL/DATAFILE/
asmcmd du +DATA/ORCL
asmcmd lsof -G DATA            # archivos abiertos por las instancias
asmcmd spget                   # ubicación del spfile de ASM
```

**Qué representa:** gestión cotidiana de los archivos almacenados en ASM sin necesidad de acceder a los discos.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle ASM | PostgreSQL |
|---|---|---|
| Gestión de almacenamiento | Integrada (volúmenes, striping, espejo, reequilibrado en línea) | Sistema de archivos del SO (XFS, ext4) + LVM/RAID/cabina |
| Almacenamiento compartido para clúster activo-activo | Sí (base de RAC) | No aplicable (cada nodo con su almacenamiento) |
| Redundancia | NORMAL/HIGH/FLEX en ASM o EXTERNAL (cabina) | RAID del SO/cabina; réplicas a nivel de base de datos |
| Añadir capacidad en línea | `ADD DISK` + rebalance | Ampliar LVM/volumen + sistema de archivos; tablespaces adicionales |
| Reparación con el espejo | Lectura de la copia espejo y reparación | Depende del RAID; a nivel de base de datos, checksums detectan pero no reparan |

---

## 8. Enfoque profesional DBA

- **Diseñar grupos de discos** separando datos (DATA), recuperación (RECO) y configuración del clúster (OCR/voting).
- **Alinear failure groups** con los dominios de fallo reales (controladoras, cabinas, sitios).
- **Elegir la redundancia** según la protección que ofrece la cabina; no duplicar ni dejar huecos.
- **Vigilar `USABLE_FILE_MB`**, discos offline, errores de E/S y operaciones en curso.
- **Ajustar `disk_repair_time`** para tolerar fallos transitorios y conocer el procedimiento de resincronización.
- **Agrupar cambios de discos** en una sola operación y controlar la potencia del reequilibrado.
- **Usar ASMFD** (o el método soportado) para proteger los discos.
- **Mantener `compatible.*`** en niveles coherentes con las versiones, sabiendo que no se pueden reducir.

---

## 9. Consideraciones técnicas

- **Discos heterogéneos** en un grupo degradan el rendimiento y el equilibrio.
- **EXTERNAL** no protege a nivel ASM: depende totalmente de la cabina.
- **`USABLE_FILE_MB` negativo** implica que la redundancia no podría restaurarse tras un fallo.
- **Un reequilibrado** con mucha potencia compite con la E/S de producción.
- **`compatible.*`** solo puede aumentarse.
- **Perder más failure groups** de los que tolera la redundancia desmonta el grupo (y con él las bases de datos que lo usan).
- **Funcionalidades** como FLEX/EXTENDED redundancy, `REPLACE DISK`, scrubbing y Flex ASM dependen de la versión y de `compatible.asm`.

---

## 10. Resumen conceptual

- **ASM** gestiona el almacenamiento de Oracle en **grupos de discos**, con **striping** uniforme y **mirroring** opcional entre **failure groups**.
- Estructuras: **discos**, **grupos de discos**, **failure groups**, **AU** y **extents**; archivos OMF.
- Redundancia: **EXTERNAL**, **NORMAL** (2 copias), **HIGH** (3 copias), **FLEX** y **EXTENDED** (12.2+).
- La instancia ASM gestiona metadatos; la **E/S la hacen directamente** las instancias de base de datos.
- **Rebalance** (RBAL, ARBn, `ASM_POWER_LIMIT`) redistribuye en línea; **fast mirror resync** y **`disk_repair_time`** gestionan fallos transitorios.
- **`USABLE_FILE_MB`** indica el espacio realmente utilizable con redundancia.
- Herramientas: **`asmcmd`**, SQL*Plus (`SYSASM`), **`asmca`**, vistas **`V$ASM_*`**; **ASMFD** protege los discos; **ACFS** para archivos no de base de datos.

---

## 11. Referencias y documentación

- [Oracle Automatic Storage Management Administrator's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle Automatic Storage Management Administrator's Guide 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/ostmg/)
- [Oracle ASM — Administering Oracle ASM Disk Groups (failure groups, redundancia, rebalance)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle ASM — ASMCMD Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle ACFS Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/acfsg/)
- [Oracle Database 19c Reference — V$ASM_DISKGROUP, V$ASM_DISK, V$ASM_OPERATION](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
