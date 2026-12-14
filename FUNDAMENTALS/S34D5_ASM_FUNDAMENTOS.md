# ASM: fundamentos

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** ASM se presentó como opción de almacenamiento, con su nomenclatura de archivos y `asmcmd lsdg`, en [S18D4](S18D4_ARCHIVOS_FISICOS.md) (sección 2.8 y ejemplo 6.6); la ubicación de archivos de datos en ASM y OMF, en [S20D2](S20D2_DATAFILES.md) (sección 2.5); el espacio realmente utilizable de un grupo de discos (`USABLE_FILE_MB`), en [S25D3](S25D3_TABLESPACE_MANAGEMENT.md) (sección 4.2); la instalación de Grid Infrastructure, en [S18D1](S18D1_INSTALACION_INSTANCIAS.md). Este documento cierra la semana de almacenamiento con los **fundamentos de ASM** desde dentro: la **instancia ASM** y su relación con las bases de datos (quién hace la E/S y cómo se usa el **mapa de extensiones**); los **discos**, los **grupos de discos** y los **grupos de fallo**; la **unidad de asignación** (AU) y las **extensiones** de los archivos ASM; el **reparto** (*striping*) grueso y fino; la **redundancia** (externa, normal, alta, *flex*, extendida), las **copias espejo** y los **discos socios**; el **reequilibrado** y sus fases; la **resincronización rápida** tras la caída temporal de un disco; los **metadatos** (cabecera de disco, directorios); los **atributos** de compatibilidad; el **descubrimiento** y la persistencia de los discos; *Flex ASM*, ADVM y ACFS en una línea; y las vistas y herramientas de administración. Versiones de referencia: **Oracle Grid Infrastructure / ASM 19c**, con notas para **23ai/26ai**.

---

## 1. Introducción

ASM (*Automatic Storage Management*) es el gestor de volúmenes y sistema de archivos de Oracle para los archivos de la base de datos. Sustituye la combinación de gestor de volúmenes del SO, RAID por software y sistema de archivos por un componente que:

- **reparte** cada archivo entre todos los discos del grupo, equilibrando la E/S;
- **replica** los datos entre grupos de fallo si se le pide;
- **reequilibra** automáticamente al añadir o quitar discos, en línea;
- se integra con la base de datos (OMF, RMAN, RAC, Data Guard).

Es el almacenamiento habitual en RAC y en Exadata. Para el DBA, conocer sus fundamentos es necesario para:

- dimensionar los grupos de discos y elegir la redundancia;
- entender qué ocurre cuando falla un disco y cuánto tarda en recuperarse la redundancia;
- interpretar el espacio libre;
- añadir capacidad sin interrumpir el servicio.

---

## 2. Fundamentos y conceptos

### 2.1. La instancia ASM y las bases de datos

| Elemento | Detalle |
| --- | --- |
| **Instancia ASM** | Instancia Oracle especial (`INSTANCE_TYPE = ASM`), sin base de datos ni diccionario propio: monta **grupos de discos** y gestiona sus metadatos |
| Instalación | Parte de **Grid Infrastructure** (con Oracle Restart en un servidor o Clusterware en RAC) |
| Procesos propios | **RBAL** (coordina el reequilibrado y el descubrimiento), **ARBn** (ejecutan el reequilibrado), **GMON** (gestiona la pertenencia de discos y su estado), **MARK** (marca las AU desactualizadas de un disco fuera de línea), más los habituales (PMON, SMON, LGWR, DBWn...) |
| En la instancia de base de datos | **ASMB** (conexión con la instancia ASM) y **RBAL** (abre los discos) |
| Clientes | Bases de datos, ACFS, el registro del clúster (OCR) y los archivos de votación (*voting files*) |
| Privilegios | `SYSASM` (administración de ASM), `SYSDBA` y `SYSOPER` de ASM; grupos del SO `asmadmin`, `asmdba`, `asmoper` |

| Quién hace la E/S | Detalle |
| --- | --- |
| Al **abrir** un archivo | La base de datos pide a ASM el **mapa de extensiones** del archivo (qué AU de qué disco contiene cada extensión) y lo guarda en su SGA |
| En la E/S normal | La base de datos lee y escribe **directamente** en los discos usando el mapa: **ASM no está en el camino de la E/S** |
| Al crear, ampliar o reequilibrar | ASM asigna espacio y actualiza el mapa; la base recibe los cambios |
| Si la instancia ASM cae | Las bases que dependen de ella se detienen (sin *Flex ASM*) |

### 2.2. Discos, grupos de discos y grupos de fallo

| Concepto | Detalle |
| --- | --- |
| **Disco ASM** | Dispositivo de bloques (LUN, partición, disco NVMe, archivo NFS certificado) presentado a ASM |
| **Grupo de discos** | Conjunto de discos que ASM gestiona como una unidad; los archivos se reparten entre todos (`+DATA`, `+RECO`/`+FRA`) |
| **Grupo de fallo** (*failure group*) | Subconjunto de discos de un grupo que pueden fallar a la vez (misma controladora, misma cabina, mismo servidor de almacenamiento); las copias espejo de una extensión van a grupos de fallo **distintos** |
| Por defecto | Cada disco es su propio grupo de fallo |
| Grupo de fallo de quórum | Contiene solo archivos de votación (para clústeres extendidos o con dos cabinas) |
| Recomendaciones | Discos del mismo tamaño y rendimiento dentro de un grupo; pocos grupos (habitualmente datos y recuperación) |

### 2.3. Unidades de asignación y extensiones

| Concepto | Detalle |
| --- | --- |
| **AU** (*allocation unit*) | Unidad mínima de espacio de un disco: 1, 2, 4, 8, 16, 32 o 64 MB, fijada al crear el grupo (atributo `au_size`; 1 MB por defecto con `CREATE DISKGROUP`, 4 MB habitual en las herramientas de instalación y en sistemas modernos) |
| **Extensión de archivo** | Cada archivo ASM se compone de extensiones; cada extensión ocupa una o varias AU de un disco |
| **Extensiones variables** | Las primeras extensiones de un archivo tienen 1 AU; en archivos muy grandes (a partir de ~20 000 extensiones), las siguientes ocupan varias AU, lo que acorta el mapa de extensiones (los multiplicadores dependen de `compatible.rdbms`) |
| Mapa de extensiones | Lista ordenada de extensiones físicas (disco + AU) de cada archivo: la base lo usa para traducir "bloque N del archivo" a "disco D, posición P" |

### 2.4. Reparto (*striping*)

| Tipo | Unidad | Uso |
| --- | --- | --- |
| **Grueso** (*coarse*) | Una extensión (una o más AU) por disco, en rotación | La mayoría de archivos (datos, *redo* en versiones modernas, archivados, copias) |
| **Fino** (*fine*) | 128 KB repartidos entre 8 AU de discos distintos | Archivos pequeños y sensibles a la latencia (históricamente, archivos de control) |
| Plantillas (*templates*) | Cada tipo de archivo tiene una plantilla que fija su reparto y su redundancia (`V$ASM_TEMPLATE`) | Se pueden crear plantillas propias |

El reparto equilibra la E/S entre todos los discos: añadir discos aumenta capacidad **y** rendimiento.

### 2.5. Redundancia

| Tipo | Copias | Grupos de fallo mínimos | Uso |
| --- | --- | --- | --- |
| **Externa** (`EXTERNAL`) | 1 (la protección la da la cabina: RAID) | 1 | Cabinas con RAID propio |
| **Normal** | 2 | 2 (3 si alberga archivos de votación) | Protección frente al fallo de un grupo de fallo |
| **Alta** (`HIGH`) | 3 | 3 (5 con archivos de votación) | Protección frente a dos fallos; Exadata en producción |
| ***Flex*** (12.2+) | Por **grupo de archivos** (cada base o PDB puede tener su redundancia) | 3 | Consolidación con requisitos distintos |
| **Extendida** (12.2+) | Copias por **sitio** | Por sitio | Clústeres extendidos entre centros |

| Mecanismo | Detalle |
| --- | --- |
| Copia primaria y secundaria | Cada extensión tiene una copia **primaria** (la que se lee normalmente) y una o dos secundarias en otros grupos de fallo |
| **Discos socios** (*partners*) | Cada disco tiene un número limitado de discos socios (en otros grupos de fallo) donde van las copias de sus extensiones: así, la pérdida simultánea de dos discos solo pierde datos si son socios entre sí |
| Lectura | De la copia primaria; si falla, de la secundaria, y ASM **repara** la copia dañada escribiéndola de nuevo |
| Escritura | En todas las copias (la base de datos escribe en todas) |
| Espacio | Las copias consumen espacio bruto: de ahí `USABLE_FILE_MB` y `REQUIRED_MIRROR_FREE_MB` ([S25D3](S25D3_TABLESPACE_MANAGEMENT.md), sección 4.2) |

---

## 3. Arquitectura y componentes

### 3.1. Reequilibrado (*rebalance*)

| Aspecto | Detalle |
| --- | --- |
| Cuándo | Al **añadir**, **eliminar** o **cambiar el tamaño** de discos; tras perder un disco (para restaurar la redundancia); manualmente |
| Qué hace | Mueve extensiones para que **cada disco** tenga una parte proporcional a su tamaño de cada archivo; en redundancia, recrea las copias perdidas |
| En línea | Las bases siguen funcionando; los mapas de extensiones se actualizan a medida que se mueven |
| **Potencia** (`POWER`) | De 0 a 1024 (`ASM_POWER_LIMIT`, 1 por defecto, o `REBALANCE POWER n` en cada operación): más potencia = más rápido y más E/S de reequilibrado |
| Fases | Planificación, **reubicación** de extensiones (la más larga), **compactación** (mover los datos hacia el inicio de los discos); en redundancia, también una fase de reconstrucción de copias |
| Seguimiento | `V$ASM_OPERATION` (fase, potencia, `EST_WORK`, `SOFAR`, `EST_MINUTES`) |
| Varias operaciones | Agruparlas en un solo `ALTER DISKGROUP` (añadir y quitar a la vez) para reequilibrar una sola vez |
| Eliminar un disco | `DROP DISK` no es inmediato: el disco se vacía mediante reequilibrado y solo entonces se libera (estado `DROPPING`) |

### 3.2. Caída temporal de un disco: resincronización rápida

| Paso | Detalle |
| --- | --- |
| El disco deja de responder | ASM lo pone **fuera de línea** (`OFFLINE`); las lecturas usan las otras copias |
| Mientras está fuera de línea | **MARK** registra qué extensiones cambian (quedan desactualizadas en ese disco) |
| `DISK_REPAIR_TIME` (atributo del grupo; 3,6 h por defecto) | Tiempo que ASM espera antes de **eliminar** el disco del grupo; `FAILGROUP_REPAIR_TIME` para grupos de fallo enteros |
| Si vuelve a tiempo | `ALTER DISKGROUP ... ONLINE DISK`: solo se copian las extensiones cambiadas (**resincronización rápida**) |
| Si no vuelve | ASM lo elimina y reequilibra para restaurar la redundancia en los discos restantes (requiere `REQUIRED_MIRROR_FREE_MB` libre) |
| Solo en redundancia normal, alta o *flex* | Con redundancia externa, perder un disco desmonta el grupo |

### 3.3. Metadatos

| Estructura | Detalle |
| --- | --- |
| **Cabecera de disco** (AU 0, bloque 0) | Nombre del disco y del grupo, grupo de fallo, tamaño de AU, compatibilidad, marca de tiempo de creación |
| Tabla de espacio libre y **tabla de asignación** (en la AU 0) | Qué AU del disco están ocupadas y por qué archivo |
| **PST** (*partner and status table*) | Discos socios y estado de cada disco; la gestiona GMON |
| Archivos de metadatos del grupo | Directorio de archivos (con los mapas de extensiones), directorio de discos, directorio de cambios activos (ACD, *journal* de los cambios de metadatos), directorio de operaciones en curso (COD, para reanudar o deshacer operaciones como el reequilibrado), plantillas, alias, atributos |
| Protección | Los metadatos se replican según la redundancia del grupo (incluso más copias que los datos) |
| Copia | `asmcmd md_backup` / `md_restore`: copia de la **estructura** del grupo (no de los datos) |
| Herramientas internas | `kfed` (leer y reparar cabeceras) y `amdu` (extraer datos de discos no montables): solo con Soporte |

### 3.4. Atributos y compatibilidad

| Atributo | Significado |
| --- | --- |
| **`compatible.asm`** | Versión mínima del software ASM que puede montar el grupo; habilita funciones de metadatos |
| **`compatible.rdbms`** | Versión mínima de la base de datos que puede usar el grupo; habilita funciones visibles para las bases (extensiones variables, *flex*...) |
| `compatible.advm` | Para volúmenes ADVM/ACFS |
| `au_size` | Tamaño de la AU (solo al crear) |
| `sector_size` | 512 o 4096 bytes |
| `disk_repair_time`, `failgroup_repair_time` | Tiempos de espera ante discos fuera de línea |
| `content.type` | `data`, `recovery`, `system`: distribuye los discos socios de forma distinta para que los grupos de datos y de recuperación no compartan socios |
| Regla | La compatibilidad solo puede **aumentarse**, nunca reducirse |

### 3.5. Descubrimiento y persistencia de los discos

| Aspecto | Detalle |
| --- | --- |
| `ASM_DISKSTRING` | Patrón de rutas donde la instancia ASM busca discos (por ejemplo, `/dev/oracleasm/*`, `AFD:*`) |
| Estado de la cabecera (`HEADER_STATUS`) | `CANDIDATE` (sin uso), `PROVISIONED` (preparado por ASMLIB/AFD), `MEMBER` (en un grupo), `FORMER` (fue miembro, eliminado limpiamente), `FOREIGN` (contiene otros datos), `CONFLICT`, `INCOMPATIBLE`, `UNKNOWN` |
| Persistencia de nombres y permisos | Reglas **udev**, **ASMLIB** u **ASM Filter Driver** (AFD, que además impide escrituras ajenas a Oracle en los discos); el estado de soporte de ASMLIB y AFD depende de la versión de Grid y del kernel: comprobarlo en la documentación de la versión |
| Riesgo | Reutilizar como disco del SO uno con cabecera `MEMBER` o `FORMER` destruye los datos de ASM |

### 3.6. *Flex ASM*, ADVM y ACFS

| Componente | Detalle |
| --- | --- |
| ***Flex ASM*** (12c+, estándar en clústeres modernos) | Solo algunos nodos ejecutan una instancia ASM (3 por defecto); las bases de los demás nodos se conectan a ellas por la red de ASM; si una instancia ASM cae, sus clientes se reconectan a otra |
| **ADVM** | Volúmenes dinámicos sobre ASM |
| **ACFS** | Sistema de archivos de clúster sobre ADVM, para archivos que no son de la base (binarios compartidos, exportaciones, archivos de aplicación) |

---

## 4. Funcionamiento interno

### 4.1. Lectura de un bloque de datos en ASM

```text
La base necesita el bloque 4542 del archivo 7 (+DATA/ERP/DATAFILE/app_data.284.1186453021), bloques de 8 KB, AU de 4 MB
1. Posición en el archivo: 4542 × 8 KB = 35,5 MB → extensión lógica nº 8 del archivo (35,5 MB / 4 MB)
2. Mapa de extensiones en la SGA de la base: extensión 8 → copia primaria en disco DATA_0003, AU 18211
                                                           copia secundaria en DATA_0011 (otro grupo de fallo)
3. La base lee directamente del disco DATA_0003 el desplazamiento AU 18211 × 4 MB + 3,5 MB
4. Si la lectura falla (error de E/S o bloque corrupto): leer de DATA_0011 y reescribir la copia primaria
```

### 4.2. Añadir capacidad en línea

```text
1. Presentar las LUN nuevas a todos los nodos; asegurar permisos y persistencia (udev/ASMLIB/AFD)
2. Comprobar que aparecen como CANDIDATE o PROVISIONED (V$ASM_DISK.HEADER_STATUS)
3. ALTER DISKGROUP data ADD DISK ... REBALANCE POWER 8;
4. ASM empieza a usar los discos nuevos para asignaciones inmediatamente; el reequilibrado mueve extensiones
   para repartir los archivos existentes también entre ellos (V$ASM_OPERATION)
5. Sin parada de las bases; la E/S de reequilibrado compite con la de producción: elegir potencia y horario
```

---

## 5. Conceptos técnicos importantes

### 5.1. Decisiones de diseño

| Decisión | Criterio |
| --- | --- |
| Redundancia | Externa si la cabina ya protege y es fiable; normal o alta si ASM debe proteger (almacenamiento local, Exadata, varias cabinas) |
| Grupos de fallo | Reflejar los dominios de fallo reales (controladora, cabina, servidor de almacenamiento) |
| Tamaño de AU | 4 MB es una elección habitual para bases medianas y grandes |
| Número de grupos | Pocos: `+DATA` y `+RECO` (más uno para el clúster si procede) |
| Discos | Mismo tamaño y rendimiento; varios por grupo para repartir la E/S |
| Espacio libre | En redundancia, reservar `REQUIRED_MIRROR_FREE_MB` para poder restaurar la redundancia tras un fallo |
| Compatibilidad | Subir `compatible.*` solo cuando todas las bases y nodos lo soportan |

### 5.2. ASM frente al almacenamiento de PostgreSQL

| Aspecto | Oracle con ASM | PostgreSQL ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) |
| --- | --- | --- |
| Capa de almacenamiento | Gestor propio de volúmenes y archivos | Sistema de archivos del SO (XFS, ext4) sobre LVM/RAID |
| Reparto entre discos | ASM (por extensiones) | LVM o RAID |
| Réplica | Redundancia de ASM o de la cabina | RAID o la cabina |
| Añadir discos en línea | Reequilibrado automático | Ampliar el volumen y el sistema de archivos |
| Almacenamiento compartido entre nodos | Sí (RAC) | No (arquitectura sin disco compartido; réplicas) |
| Herramientas | `asmcmd`, vistas `V$ASM_*` | Herramientas del SO |

---

## 6. Ejemplos ilustrativos

### 6.1. Grupos de discos (en la instancia ASM)

```sql
-- sqlplus / as sysasm   (autenticación del sistema operativo)
SELECT name, type AS redundancia, allocation_unit_size/1024/1024 AS au_mb, state,
       total_mb, free_mb, required_mirror_free_mb, usable_file_mb, offline_disks
FROM   v$asm_diskgroup;
```

### 6.2. Discos, grupos de fallo y estado

```sql
SELECT g.name AS grupo, d.name AS disco, d.failgroup, d.path, d.header_status, d.mode_status, d.state,
       d.total_mb, d.free_mb, d.repair_timer
FROM   v$asm_disk d LEFT JOIN v$asm_diskgroup g ON g.group_number = d.group_number
ORDER  BY g.name, d.failgroup, d.name;
-- V$ASM_DISK provoca un descubrimiento de discos; V$ASM_DISK_STAT no (más barata para consultas frecuentes)
```

### 6.3. Atributos de un grupo

```sql
SELECT a.name, a.value FROM v$asm_attribute a JOIN v$asm_diskgroup g ON g.group_number = a.group_number
WHERE  g.name = 'DATA' AND a.name IN ('compatible.asm', 'compatible.rdbms', 'au_size', 'disk_repair_time',
                                       'failgroup_repair_time', 'sector_size', 'content.type');
```

### 6.4. Añadir discos y seguir el reequilibrado

```sql
ALTER DISKGROUP data ADD DISK '/dev/oracleasm/data05' NAME data_0005,
                              '/dev/oracleasm/data06' NAME data_0006
REBALANCE POWER 8;

SELECT group_number, operation, pass, state, power, sofar, est_work, est_minutes FROM v$asm_operation;
```

### 6.5. Disco fuera de línea y resincronización

```sql
SELECT name, mode_status, repair_timer FROM v$asm_disk WHERE mode_status = 'OFFLINE';
ALTER DISKGROUP data ONLINE DISK data_0003;     -- tras reparar la ruta: solo copia lo cambiado
```

### 6.6. `asmcmd`

```text
$ asmcmd lsdg                          # grupos: redundancia, AU, espacio, discos fuera de línea
$ asmcmd lsdsk -k -G DATA              # discos del grupo con grupo de fallo y tamaño
$ asmcmd lsop                          # operaciones en curso (reequilibrado)
$ asmcmd du +DATA/ERP                  # espacio usado por una base (con y sin copias espejo)
$ asmcmd iostat -G DATA -t             # E/S por disco
$ asmcmd md_backup /backup/asm_md_data.bkp -G DATA   # copia de los metadatos del grupo
```

### 6.7. Clientes de ASM (bases conectadas)

```sql
SELECT group_number, instance_name, db_name, status, software_version, compatible_version FROM v$asm_client;
```

---

## 7. Enfoque profesional DBA

- **Entender la arquitectura**: ASM gestiona metadatos y mapas de extensiones; la base hace la E/S directamente.
- **Diseñar grupos de discos** con la redundancia, los grupos de fallo y el tamaño de AU adecuados.
- **Interpretar el espacio** con `USABLE_FILE_MB` y `REQUIRED_MIRROR_FREE_MB`.
- **Añadir y retirar discos** en línea, controlando la potencia del reequilibrado.
- **Gestionar caídas de discos** con la resincronización rápida y `DISK_REPAIR_TIME`.
- **Proteger los metadatos** (`md_backup`) y dejar `kfed`/`amdu` para Soporte.
- **Coordinarse con los equipos** de sistemas y almacenamiento en la presentación y persistencia de los discos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Redundancia externa sobre almacenamiento sin RAID | Pérdida del grupo con un disco | Redundancia normal o alta |
| Discos de tamaños distintos | Reparto desigual de E/S | Discos homogéneos |
| Sin espacio para restaurar la redundancia | Tras un fallo, el grupo queda sin protección | Vigilar `USABLE_FILE_MB` ≥ 0 |
| Reequilibrado con potencia alta en horas punta | Impacto en la E/S de producción | Potencia moderada o ventana |
| Reutilizar discos con cabecera `MEMBER`/`FORMER` | Destrucción de datos | Verificar `HEADER_STATUS` |
| Subir `compatible.*` sin comprobar | No se puede revertir; bases antiguas no montan | Planificar |
| Usar `kfed`/`amdu` sin Soporte | Daños en los metadatos | Solo con Soporte |
| `DISK_REPAIR_TIME` corto | Reequilibrados completos por incidencias breves | Ajustarlo al tiempo real de reparación |

---

## 9. Resumen conceptual

- ASM es el gestor de volúmenes y archivos de Oracle: una **instancia ASM** gestiona los grupos de discos y los **mapas de extensiones**, y las bases de datos hacen la E/S **directamente** sobre los discos.
- Los archivos se dividen en **extensiones** formadas por **AU** (1–64 MB) y se **reparten** (grueso o fino) entre todos los discos del **grupo**.
- La **redundancia** (externa, normal, alta, *flex*, extendida) guarda copias en **grupos de fallo** distintos, sobre **discos socios**.
- El **reequilibrado** redistribuye las extensiones en línea al cambiar los discos, con una **potencia** configurable; la **resincronización rápida** recupera un disco caído temporalmente copiando solo lo cambiado.
- Los **metadatos** (cabeceras, tablas de asignación, PST, directorios, ACD, COD) se replican y se pueden copiar con `md_backup`; los **atributos** `compatible.*` solo pueden subir.
- Los discos se descubren con `ASM_DISKSTRING` y se hacen persistentes con udev, ASMLIB o AFD.
- *Flex ASM*, ADVM y ACFS amplían ASM en clústeres; `asmcmd` y las vistas `V$ASM_*` son las herramientas de administración.

---

## Referencias y documentación oficial

- [Oracle Automatic Storage Management Administrator's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle ASM Administrator's Guide 19c — Introducing Oracle ASM; Administering Oracle ASM Disk Groups; Managing Oracle ASM Disk Group Attributes; Oracle ASM Fast Mirror Resync](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle ASM Administrator's Guide 19c — ASMCMD Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle Grid Infrastructure Installation and Upgrade Guide for Linux 19c — Configuring Storage for Oracle Grid Infrastructure (udev, ASMLIB, ASM Filter Driver)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Database 19c — Reference: `V$ASM_DISKGROUP`, `V$ASM_DISK`, `V$ASM_ATTRIBUTE`, `V$ASM_OPERATION`, `V$ASM_CLIENT`, `V$ASM_TEMPLATE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 23ai — Automatic Storage Management Administrator's Guide (cambios de la versión)](https://docs.oracle.com/en/database/oracle/oracle-database/23/ostmg/)
