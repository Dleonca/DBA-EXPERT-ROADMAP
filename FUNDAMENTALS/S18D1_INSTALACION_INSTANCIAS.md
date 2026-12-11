# Instalación de Oracle Database y creación de instancias

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** la arquitectura general de Oracle (instancia y base de datos, memoria, procesos, archivos, estados de arranque) se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) y [S3D3](S3D3_INSTANCIA_BASEDATOS.md); la preparación del sistema operativo Linux (grupos del sistema para Oracle, límites, memoria, páginas enormes), en la Semana 9 ([S9D3](S9D3_USUARIOS_PERMISOS.md), [S9D5](S9D5_MEMORIA_CPU.md)). Este documento aborda la **instalación del software** de Oracle Database y la **creación de bases de datos e instancias** en entornos profesionales: el **modelo de versiones** (versiones de soporte prolongado, actualizaciones trimestrales); la **arquitectura óptima flexible** (OFA: `ORACLE_BASE`, `ORACLE_HOME`, inventario central); los **grupos del sistema operativo** y la separación de funciones; los **requisitos previos** (paquete de preinstalación, parámetros del kernel, límites, memoria compartida); los **métodos de instalación** (imagen *gold*, instalador interactivo y silencioso con archivo de respuestas, RPM, contenedores, Oracle Database Free); los ***homes* de solo lectura**; el **parcheo** (OPatch, *Release Updates*, `datapatch`, parcheo fuera del sitio); la **identidad** de una base y de una instancia (`ORACLE_SID`, `DB_NAME`, `DB_UNIQUE_NAME`, `DBID`, `INSTANCE_NAME`, servicios); la **creación de bases** con **DBCA** (interactivo y silencioso, plantillas) y con **`CREATE DATABASE`**; las **decisiones irreversibles** (juego de caracteres, tamaño de bloque); el **archivo de contraseñas**, `oratab` y el arranque automático; y las **tareas posteriores a la creación**. La memoria se estudia en [S18D2](S18D2_SGA_PGA.md), los procesos en [S18D3](S18D3_PROCESOS_BACKGROUND.md), los archivos en [S18D4](S18D4_ARCHIVOS_FISICOS.md) y la arquitectura multitenant en [S18D5](S18D5_CDB_PDB.md); los parámetros, el SPFILE y el arranque y parada, en la Semana 19. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai** en Oracle Linux 8/9.

---

## 1. Introducción

Instalar Oracle Database tiene dos fases claramente separadas:

| Fase | Resultado | Herramientas |
| --- | --- | --- |
| **Instalación del software** | Un ***Oracle home***: los binarios, bibliotecas y herramientas de una versión concreta, parcheados a un nivel concreto | Imagen *gold*, `runInstaller`, RPM, OPatch |
| **Creación de la base de datos** | Los **archivos** de la base (archivos de datos, de control, de *redo*) y la **configuración** de una **instancia** que los abre | DBCA, `CREATE DATABASE` |

Un mismo *home* puede servir a varias bases, y un servidor puede tener varios *homes* de versiones o niveles de parche distintos. Esta separación es la base del parcheo **fuera del sitio** (se prepara un *home* nuevo ya parcheado y se mueven las bases a él con una parada breve) y de las actualizaciones de versión.

En producción, ninguna de las dos fases se hace "con los valores por defecto": hay decisiones de estructura (rutas, grupos, separación de funciones), de seguridad (contraseñas, privilegios administrativos), de diseño de la base (juego de caracteres, tamaño de bloque, arquitectura multitenant, modo de archivado) y de operación (parches, arranque automático) que condicionan años de administración. Algunas, como el **juego de caracteres** o el **tamaño de bloque**, son prácticamente irreversibles.

---

## 2. Fundamentos y conceptos

### 2.1. Modelo de versiones de Oracle

| Concepto | Detalle |
| --- | --- |
| **Versión** | Desde 2018, Oracle numera las versiones por año (18c, 19c, 21c, 23ai, y la denominación 26ai para la siguiente evolución de la línea 23); algunas son de **soporte prolongado** (*long term release*): **19c** y **23ai/26ai**; otras son de **innovación** (21c), con soporte corto |
| ***Release Update*** (RU) | Paquete **trimestral** (enero, abril, julio, octubre) acumulativo con correcciones de seguridad y errores, y a veces funcionalidades menores; el nivel de parche se expresa como `19.25.0.0.0` (19c RU 25) |
| *Monthly Recommended Patches* (MRP) | Parches recomendados mensuales sobre las RU recientes (en algunas plataformas y versiones) |
| Parches puntuales (*one-off*) | Correcciones específicas, a veces combinadas en parches fusionados (*merge patches*) |
| *Critical Patch Update* (CPU) | Programa trimestral de parches de seguridad de Oracle, alineado con las RU |
| Soporte | Las versiones de soporte prolongado tienen años de soporte *Premier* y extendido; las fechas concretas se consultan en las políticas de soporte de Oracle |

Política habitual en organizaciones: estandarizar una versión de soporte prolongado, aplicar la RU más reciente (o la anterior) cada trimestre o semestre, y planificar la migración a la siguiente versión de soporte prolongado.

### 2.2. Arquitectura óptima flexible (OFA)

La **OFA** (*Optimal Flexible Architecture*) es la convención de Oracle para organizar rutas y nombres:

| Elemento | Ruta habitual | Contenido |
| --- | --- | --- |
| **`ORACLE_BASE`** | `/u01/app/oracle` | Raíz de los archivos de Oracle de un usuario del sistema: *homes*, diagnóstico, administración, configuración |
| **`ORACLE_HOME`** | `/u01/app/oracle/product/19.0.0/dbhome_1` | Binarios de una instalación |
| **Inventario central** (`oraInventory`) | `/u01/app/oraInventory` | Registro de todos los *homes* instalados en el servidor; su ubicación se indica en `/etc/oraInst.loc` |
| Diagnóstico (ADR) | `$ORACLE_BASE/diag` | Registro de alertas, trazas, incidentes ([S18D4](S18D4_ARCHIVOS_FISICOS.md)) |
| Administración | `$ORACLE_BASE/admin/<db_unique_name>` | Archivos de auditoría y scripts de creación (*adump*, *scripts*) |
| Datos | `/u02/oradata/<DB_UNIQUE_NAME>` o grupos de discos ASM (`+DATA`) | Archivos de la base |
| Área de recuperación rápida | `/u03/fra` o `+FRA` | Copias, *redo* archivado, registros de *flashback* |

Seguir la OFA facilita la convivencia de varias versiones y bases, el trabajo de otros administradores y el uso de herramientas que suponen esta estructura.

### 2.3. Grupos del sistema operativo y separación de funciones

| Grupo | Privilegio administrativo de Oracle | Uso |
| --- | --- | --- |
| `oinstall` | — (grupo del inventario) | Propietario del inventario central |
| **`dba`** (OSDBA) | **`SYSDBA`** | Administración completa |
| `oper` (OSOPER) | `SYSOPER` | Arranque, parada, copias básicas sin ver datos |
| `backupdba` (OSBACKUPDBA) | `SYSBACKUP` | Copias y recuperación con RMAN |
| `dgdba` (OSDGDBA) | `SYSDG` | Administración de Data Guard |
| `kmdba` (OSKMDBA) | `SYSKM` | Gestión de claves de cifrado (TDE) |
| `racdba` (OSRACDBA) | `SYSRAC` | Administración de RAC |
| `asmadmin`, `asmdba`, `asmoper` | `SYSASM`, ... | Administración de ASM (con Grid Infrastructure) |

Los miembros de estos grupos pueden conectarse **localmente** con el privilegio correspondiente **sin contraseña** (autenticación del sistema operativo: `sqlplus / as sysdba`). Por eso pertenecer al grupo `dba` equivale a tener control total de la base ([S9D3](S9D3_USUARIOS_PERMISOS.md)). La **separación de funciones** (*role separation*) usa grupos distintos para que, por ejemplo, el equipo de copias tenga `SYSBACKUP` sin `SYSDBA`, y en instalaciones con Grid Infrastructure se usan usuarios distintos (`grid` para ASM y Clusterware, `oracle` para la base).

### 2.4. Requisitos previos

| Requisito | Medio habitual |
| --- | --- |
| Paquetes del sistema, usuario, grupos, parámetros del kernel y límites | Paquete **`oracle-database-preinstall-19c`** (o `-23ai`) en Oracle Linux: instala dependencias, crea el usuario `oracle` y los grupos básicos, y fija `sysctl` y `limits.conf` |
| Parámetros del kernel | Memoria compartida (`kernel.shmmax`, `kernel.shmall`, `kernel.shmmni`), semáforos (`kernel.sem`), descriptores (`fs.file-max`, `fs.aio-max-nr`), puertos efímeros (`net.ipv4.ip_local_port_range`), búferes de red |
| Límites del usuario `oracle` | `nofile`, `nproc`, `stack`, `memlock` (necesario para páginas enormes) |
| **Páginas enormes** | Reservar `vm.nr_hugepages` para la SGA y **desactivar las páginas enormes transparentes** ([S18D2](S18D2_SGA_PGA.md)) |
| Espacio | *Home* (unos GB), inventario, `/tmp`, archivos de datos, FRA |
| Red | Nombre del servidor resoluble (DNS y `/etc/hosts`), sin cortafuegos que bloquee el puerto del *listener* ([S10D2](S10D2_DNS.md), [S10D4](S10D4_SSH_FIREWALL.md)) |
| `/dev/shm` | Suficiente si se usa la gestión automática de memoria (AMM) |

El instalador ejecuta **verificaciones de requisitos** (*prerequisite checks*) e informa de lo que falta; ignorarlas sin analizar es fuente de problemas posteriores.

### 2.5. Métodos de instalación del software

| Método | Funcionamiento | Uso |
| --- | --- | --- |
| **Imagen *gold* / archivo ZIP** (18c+) | Se descomprime el archivo de la versión **directamente en el `ORACLE_HOME`** y se ejecuta `runInstaller` desde allí para registrarlo y configurarlo | Método estándar desde 18c |
| `runInstaller` interactivo | Asistente gráfico | Instalaciones puntuales |
| **`runInstaller -silent -responseFile`** | Instalación desatendida con un **archivo de respuestas** | Automatización |
| Aplicar RU durante la instalación | `runInstaller -applyRU <ruta>` instala el *home* ya parcheado | Evitar parchear después |
| ***Gold image* propia** | `runInstaller -createGoldImage`: imagen de un *home* ya parcheado para desplegarla en otros servidores | Estandarización |
| **RPM** | Paquete RPM de la base (19c/23ai, para instalaciones de instancia única) | Entornos sencillos o de pruebas |
| Oracle Database **Free** (23ai) | Edición gratuita con límites de recursos, instalable por RPM o contenedor | Desarrollo y aprendizaje |
| Contenedores | Imágenes oficiales (Oracle Container Registry) | Desarrollo y pruebas |
| Ansible y herramientas de automatización | Roles que encadenan preparación, instalación, parcheo y creación | Entornos grandes |

Tras instalar, se ejecutan como `root` los scripts **`orainstRoot.sh`** (configura el inventario) y **`root.sh`** (configura archivos del sistema como `/etc/oratab` y permisos).

### 2.6. *Homes* de solo lectura

Desde 18c (y por defecto en versiones posteriores), un *home* puede configurarse como **de solo lectura**: los archivos de configuración y de ejecución que antes se escribían dentro de `ORACLE_HOME` (`dbs/` con SPFILE y archivo de contraseñas, `network/admin/` con los archivos de red, registros) se ubican fuera:

| Variable / ruta | Contenido |
| --- | --- |
| `ORACLE_BASE_HOME` (`$ORACLE_BASE/homes/<nombre_home>`) | Archivos específicos del *home* que se escriben (por ejemplo, `network/admin`) |
| `ORACLE_BASE_CONFIG` (`$ORACLE_BASE/dbs`) | SPFILE, archivos de contraseñas y de parámetros |
| `orabasehome`, `orabaseconfig` | Utilidades que devuelven esas rutas |

Ventaja: el *home* puede sustituirse por otro (parcheo fuera del sitio, imagen *gold*) sin mover configuraciones. Inconveniente: los administradores deben saber que los archivos ya no están en las rutas clásicas.

### 2.7. Parcheo

| Elemento | Función |
| --- | --- |
| **OPatch** | Utilidad que aplica parches al *home* (`opatch apply`, `opatch lspatches`, `opatch lsinventory`); se actualiza a menudo y debe estar al día antes de aplicar una RU |
| **`datapatch`** | Aplica en la **base de datos** (en cada contenedor de una CDB) los cambios de SQL asociados a los parches (paquetes, vistas del diccionario); se ejecuta tras abrir la base con el *home* parcheado |
| `DBA_REGISTRY_SQLPATCH` | Historial de los parches de SQL aplicados en la base |
| **Parcheo en el sitio** | Se detienen las bases, se parchea el *home*, se arrancan y se ejecuta `datapatch`: parada larga |
| **Parcheo fuera del sitio** | Se instala un *home* nuevo ya parcheado (con `-applyRU` o una imagen *gold*), se detiene cada base, se arranca desde el nuevo *home* (copiando SPFILE, archivo de contraseñas y archivos de red si no son de solo lectura) y se ejecuta `datapatch`: parada mínima y vuelta atrás sencilla |
| AutoUpgrade | Herramienta de Oracle que automatiza actualizaciones de versión y también parcheos fuera del sitio en versiones recientes |

### 2.8. Identidad de una base y de una instancia

| Identificador | Ámbito | Descripción |
| --- | --- | --- |
| **`DB_NAME`** | Base de datos | Nombre de la base (hasta 8 caracteres), grabado en los archivos de control y de datos |
| **`DB_UNIQUE_NAME`** | Base de datos | Nombre único global (distingue el primario de sus *standby* de Data Guard, que comparten `DB_NAME`); usado en rutas (ADR, OMF) |
| **`DBID`** | Base de datos | Número interno generado al crear la base; usado por RMAN para identificarla |
| `DB_DOMAIN` | Base de datos | Dominio opcional para los nombres de servicio globales |
| **`ORACLE_SID`** | Instancia (variable de entorno) | Identificador de la instancia en el servidor: determina qué SPFILE se lee (`spfile<SID>.ora`) y el nombre de los procesos (`ora_pmon_<SID>`) |
| `INSTANCE_NAME` | Instancia | Nombre de la instancia (normalmente igual al SID; en RAC, `ORCL1`, `ORCL2`...) |
| **Servicios** | Base / PDB | Nombres con los que se conectan los clientes (`SERVICE_NAME`); cada PDB tiene su servicio por defecto ([S18D5](S18D5_CDB_PDB.md)) |

### 2.9. Decisiones irreversibles o costosas de cambiar

| Decisión | Por qué |
| --- | --- |
| **Juego de caracteres de la base** (`NLS_CHARACTERSET`) | Determina cómo se almacenan los textos `CHAR`/`VARCHAR2`/`CLOB`; cambiarlo requiere migración (herramienta DMU) o volcado y recarga. **`AL32UTF8`** (Unicode) es la recomendación de Oracle para bases nuevas y obligatorio para muchas funcionalidades |
| Juego de caracteres nacional | `AL16UTF16` (por defecto) para `NCHAR`/`NVARCHAR2` |
| **Tamaño de bloque** (`DB_BLOCK_SIZE`) | Fijado al crear la base para `SYSTEM` y el tablespace por defecto; 8 kB es la elección habitual (otros tamaños son posibles en tablespaces adicionales con cachés propias) |
| Arquitectura **multitenant** | Desde 21c, las bases no-CDB ya no están soportadas; en 19c, la no-CDB está **obsoleta**: las bases nuevas deben ser CDB |
| Nombre de la base (`DB_NAME`) | Cambiable con la utilidad `nid`, con procedimiento y riesgos |
| Almacenamiento (sistema de archivos frente a ASM) | Migrable, pero con esfuerzo |

---

## 3. Arquitectura y componentes

### 3.1. Creación con DBCA

**DBCA** (*Database Configuration Assistant*) crea, configura y elimina bases de datos:

| Aspecto | Detalle |
| --- | --- |
| Modos | Interactivo (gráfico) o **silencioso** (`dbca -silent -createDatabase ...` con parámetros o archivo de respuestas) |
| **Plantillas** | *General Purpose or Transaction Processing* y *Data Warehouse* incluyen **archivos de datos preconstruidos** (la creación es rápida: se restauran y adaptan); *Custom Database* crea la base desde cero con `CREATE DATABASE` y los scripts del diccionario (más lento, más flexible) |
| Qué configura | Archivos de datos, de control y de *redo*; SPFILE; archivo de contraseñas; `oratab`; contraseñas de `SYS`/`SYSTEM`; memoria; juego de caracteres; CDB y PDB; FRA y modo de archivado; Enterprise Manager Express; registro en el *listener*; componentes opcionales |
| Scripts | Puede generar los scripts SQL y de *shell* equivalentes (útil para revisar o automatizar) |
| Otras operaciones | Crear y eliminar PDB, configurar opciones, crear plantillas a partir de una base existente |

### 3.2. Creación manual con `CREATE DATABASE`

La creación manual muestra lo que DBCA hace internamente:

1. Variables de entorno: `ORACLE_HOME`, `ORACLE_SID`, `PATH`.
2. **Archivo de parámetros** mínimo (`DB_NAME`, `CONTROL_FILES`, memoria, `DB_BLOCK_SIZE`, `ENABLE_PLUGGABLE_DATABASE=TRUE` para CDB) y **archivo de contraseñas** (`orapwd`).
3. Arranque de la instancia en **`NOMOUNT`** (sin archivos de control: solo memoria y procesos).
4. **`CREATE DATABASE`** con los archivos de *redo*, `SYSTEM`, `SYSAUX`, *undo*, temporal, juego de caracteres y, para una CDB, `ENABLE PLUGGABLE DATABASE` y la configuración de la semilla (`SEED FILE_NAME_CONVERT`).
5. Ejecución de los scripts del diccionario y de los paquetes PL/SQL (`catalog.sql`, `catproc.sql`, ... mediante **`catcon.pl`** en todos los contenedores de una CDB), que crean las vistas `DBA_*`, `V$` y los paquetes `DBMS_*`.
6. Creación del SPFILE a partir del archivo de parámetros (Semana 19).
7. `datapatch`, recompilación de objetos inválidos (`utlrp.sql`) y configuración adicional.

### 3.3. Archivos y configuración resultantes

| Elemento | Ubicación habitual | Función |
| --- | --- | --- |
| SPFILE | `$ORACLE_HOME/dbs/spfile<SID>.ora` (o `ORACLE_BASE_CONFIG/dbs`, o en ASM) | Parámetros de la instancia (Semana 19) |
| **Archivo de contraseñas** | `$ORACLE_HOME/dbs/orapw<SID>` (o equivalente) | Contraseñas de los usuarios con privilegios administrativos (`SYS`, y otros con `SYSDBA`, `SYSBACKUP`...) para la autenticación **remota** con esos privilegios |
| **`/etc/oratab`** | Sistema | Líneas `SID:ORACLE_HOME:Y|N`: qué *home* usa cada instancia y si se arranca con `dbstart` |
| Archivos de red | `$ORACLE_HOME/network/admin` o `ORACLE_BASE_HOME` | `listener.ora`, `sqlnet.ora`, `tnsnames.ora` ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| Diagnóstico | `$ORACLE_BASE/diag/rdbms/<db_unique_name>/<SID>/` | Registro de alertas y trazas |
| Auditoría del SO | `$ORACLE_BASE/admin/<db_unique_name>/adump` | Archivos de auditoría obligatoria |

### 3.4. Arranque automático

| Mecanismo | Funcionamiento |
| --- | --- |
| `dbstart` / `dbshut` | Scripts que arrancan y detienen las instancias marcadas con `Y` en `/etc/oratab` (y el *listener*); se integran en una unidad de `systemd` propia |
| **Oracle Restart** | Con Grid Infrastructure para servidor independiente: registra la base, el *listener* y ASM como recursos y los arranca, detiene y reinicia automáticamente en el orden correcto (`srvctl`) |
| RAC | Oracle Clusterware gestiona los recursos |

---

## 4. Funcionamiento interno

### 4.1. Qué hace el instalador

1. Comprueba requisitos (sistema operativo, paquetes, kernel, espacio, memoria).
2. Registra el *home* en el **inventario central** (`oraInventory`).
3. **Enlaza** (*relink*) los binarios con las bibliotecas del sistema y las opciones seleccionadas (edición, opciones).
4. Configura el *home* (solo lectura o no).
5. Pide ejecutar `orainstRoot.sh` y `root.sh` como `root`.
6. Opcionalmente, lanza DBCA y NETCA (configuración del *listener*).

### 4.2. `CREATE DATABASE` por dentro

1. La instancia en `NOMOUNT` tiene memoria y procesos, pero no archivos.
2. `CREATE DATABASE` crea los **archivos de control** (indicados en `CONTROL_FILES`), los grupos de ***redo*** en línea y los archivos de datos de `SYSTEM`, `SYSAUX`, *undo* y temporal.
3. Crea el **diccionario de datos** base en `SYSTEM` (las tablas internas como `OBJ$`, `TAB$`, `USER$`), los usuarios `SYS` y `SYSTEM`, y genera el `DBID`.
4. Para una CDB, crea `CDB$ROOT` y la semilla `PDB$SEED` con sus propios archivos.
5. Deja la base **abierta**; los scripts posteriores completan el diccionario visible y los paquetes.

### 4.3. Autenticación administrativa

| Conexión | Cómo se autentica `SYSDBA` |
| --- | --- |
| Local (`sqlplus / as sysdba`) con usuario del SO en el grupo OSDBA | **Sistema operativo**: sin contraseña |
| Remota (`sqlplus sys@ORCL as sysdba`) | **Archivo de contraseñas** (si `REMOTE_LOGIN_PASSWORDFILE = EXCLUSIVE` o `SHARED`) |
| Remota sin archivo de contraseñas | No permitida |

El archivo de contraseñas contiene los usuarios a los que se ha concedido algún privilegio administrativo (`V$PWFILE_USERS`); se crea con `orapwd` y, desde 12.2, tiene un formato que impone reglas de complejidad. En Data Guard debe copiarse a las *standby* (o gestionarse en ASM).

---

## 5. Conceptos técnicos importantes

### 5.1. Estándar de instalación

| Elemento | Ejemplo de estándar |
| --- | --- |
| Versión y RU | 19c con la RU del trimestre anterior; *homes* nuevos por RU (fuera del sitio) |
| Rutas | OFA; *homes* de solo lectura; datos en ASM o en volúmenes dedicados |
| Grupos | Separación de funciones con `dba`, `oper`, `backupdba`, `dgdba`, `kmdba` |
| Sistema operativo | Paquete de preinstalación, páginas enormes, THP desactivadas, límites |
| Base | CDB, `AL32UTF8`, bloque de 8 kB, `ARCHIVELOG`, `FORCE LOGGING` si habrá Data Guard, FRA dimensionada, *redo* multiplexado y dimensionado, archivos de control multiplexados |
| Seguridad | Contraseñas fuertes de `SYS`/`SYSTEM`, archivo de contraseñas en formato 12.2, auditoría unificada, cuentas por defecto bloqueadas |
| Automatización | Archivos de respuestas de instalación y de DBCA versionados; Ansible |

### 5.2. Tareas posteriores a la creación

| Tarea | Motivo |
| --- | --- |
| Verificar `datapatch` y objetos inválidos (`DBA_REGISTRY_SQLPATCH`, `utlrp.sql`) | Base coherente con el nivel de parche del *home* |
| Activar `ARCHIVELOG` (si DBCA no lo hizo) y `FORCE LOGGING` | Recuperabilidad y Data Guard ([S11D2](S11D2_ACID.md)) |
| Multiplexar archivos de control y miembros de *redo* | Protección frente a la pérdida de un disco (Semana 20) |
| Configurar RMAN y realizar la **primera copia completa** | Sin copia no hay recuperación |
| Revisar parámetros de memoria y procesos | [S18D2](S18D2_SGA_PGA.md), Semana 19 |
| Configurar el *listener*, servicios y TLS | [S10D3](S10D3_PUERTOS_SOCKETS.md), [S10D5](S10D5_TLS_CERTIFICADOS.md) |
| Políticas de contraseñas (perfiles), cuentas por defecto, auditoría | Seguridad (Semana 21) |
| Arranque automático (Oracle Restart o `systemd`) | Disponibilidad tras reinicios |
| Registro en el inventario de la organización y en el monitoreo | Operación |

### 5.3. Oracle frente a PostgreSQL en la instalación

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Separación software/datos | *Home* / base de datos | Instalación / clúster ([S14D1](S14D1_INSTALACION_AVANZADA.md)) |
| Creación de la base | DBCA o `CREATE DATABASE` + scripts del diccionario | `initdb` ([S14D3](S14D3_INITDB.md)) |
| Parches | RU trimestrales con OPatch + `datapatch` | Versiones menores (sustituir binarios) |
| Inventario | `oraInventory` | Gestor de paquetes |
| Administración local sin contraseña | Grupo OSDBA (`/ as sysdba`) | `peer` en `pg_hba.conf` |
| Decisión de codificación | Juego de caracteres de la base | Codificación por base |
| Licencia | Comercial (ediciones y opciones) | Libre |

---

## 6. Ejemplos ilustrativos

### 6.1. Preparación con el paquete de preinstalación

```bash
sudo dnf install -y oracle-database-preinstall-19c
id oracle
# uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba)
sudo sysctl -a 2>/dev/null | grep -E 'kernel.sem|shmmax|file-max|ip_local_port_range'
sudo install -d -o oracle -g oinstall -m 0775 /u01/app/oracle /u01/app/oraInventory
```

### 6.2. Instalación silenciosa con imagen *gold* y RU

```bash
# Como oracle: descomprimir el software directamente en el ORACLE_HOME
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.0.0/dbhome_19_25
mkdir -p $ORACLE_HOME && cd $ORACLE_HOME
unzip -q /stage/LINUX.X64_193000_db_home.zip
# Actualizar OPatch al de la RU (descomprimiendo el OPatch nuevo en $ORACLE_HOME/OPatch)

./runInstaller -silent -ignorePrereqFailure -applyRU /stage/RU_19_25 \
    -responseFile /stage/db_install.rsp
```

```ini
# /stage/db_install.rsp (fragmento)
oracle.install.option=INSTALL_DB_SWONLY
UNIX_GROUP_NAME=oinstall
INVENTORY_LOCATION=/u01/app/oraInventory
ORACLE_BASE=/u01/app/oracle
oracle.install.db.InstallEdition=EE
oracle.install.db.OSDBA_GROUP=dba
oracle.install.db.OSOPER_GROUP=oper
oracle.install.db.OSBACKUPDBA_GROUP=backupdba
oracle.install.db.OSDGDBA_GROUP=dgdba
oracle.install.db.OSKMDBA_GROUP=kmdba
oracle.install.db.OSRACDBA_GROUP=racdba
```

```bash
# Como root, al terminar
/u01/app/oraInventory/orainstRoot.sh
/u01/app/oracle/product/19.0.0/dbhome_19_25/root.sh

# Comprobar el nivel de parche del home
$ORACLE_HOME/OPatch/opatch lspatches
```

Ejemplo orientativo: `-ignorePrereqFailure` solo debe usarse tras revisar y aceptar conscientemente los avisos; las rutas y nombres de archivos dependen de la versión descargada.

### 6.3. Creación silenciosa de una CDB con DBCA

```bash
dbca -silent -createDatabase \
     -templateName General_Purpose.dbc \
     -gdbName ERP -sid ERP -databaseConfigType SI \
     -createAsContainerDatabase true -numberOfPDBs 1 -pdbName ERPPDB \
     -characterSet AL32UTF8 -nationalCharacterSet AL16UTF16 \
     -storageType FS -datafileDestination /u02/oradata \
     -enableArchive true -recoveryAreaDestination /u03/fra -recoveryAreaSize 200000 \
     -redoLogFileSize 2048 \
     -memoryMgmtType AUTO_SGA -totalMemory 32768 \
     -emConfiguration NONE \
     -sysPassword "$SYS_PWD" -systemPassword "$SYSTEM_PWD" -pdbAdminPassword "$PDBADMIN_PWD"
```

Las contraseñas se toman de variables de entorno cargadas desde un gestor de secretos, no se escriben en la línea de comandos ni en archivos de respuestas versionados. Los nombres exactos de las opciones dependen de la versión de DBCA.

### 6.4. Fragmentos de una creación manual

```text
# initERP.ora mínimo (CDB)
db_name=ERP
db_unique_name=ERP
control_files='/u02/oradata/ERP/control01.ctl','/u03/fra/ERP/control02.ctl'
db_block_size=8192
sga_target=24G
pga_aggregate_target=6G
enable_pluggable_database=true
db_recovery_file_dest=/u03/fra
db_recovery_file_dest_size=200G
```

```sql
STARTUP NOMOUNT PFILE='/u01/app/oracle/dbs/initERP.ora';

CREATE DATABASE ERP
  USER SYS IDENTIFIED BY "&sys_pwd" USER SYSTEM IDENTIFIED BY "&system_pwd"
  LOGFILE GROUP 1 ('/u02/oradata/ERP/redo01a.log','/u03/fra/ERP/redo01b.log') SIZE 2G,
          GROUP 2 ('/u02/oradata/ERP/redo02a.log','/u03/fra/ERP/redo02b.log') SIZE 2G,
          GROUP 3 ('/u02/oradata/ERP/redo03a.log','/u03/fra/ERP/redo03b.log') SIZE 2G
  CHARACTER SET AL32UTF8 NATIONAL CHARACTER SET AL16UTF16
  EXTENT MANAGEMENT LOCAL
  DATAFILE '/u02/oradata/ERP/system01.dbf' SIZE 1G AUTOEXTEND ON NEXT 256M
  SYSAUX DATAFILE '/u02/oradata/ERP/sysaux01.dbf' SIZE 1G AUTOEXTEND ON NEXT 256M
  DEFAULT TEMPORARY TABLESPACE temp TEMPFILE '/u02/oradata/ERP/temp01.dbf' SIZE 2G
  UNDO TABLESPACE undotbs1 DATAFILE '/u02/oradata/ERP/undotbs01.dbf' SIZE 4G
  ENABLE PLUGGABLE DATABASE
    SEED FILE_NAME_CONVERT = ('/u02/oradata/ERP/', '/u02/oradata/ERP/pdbseed/');
```

```bash
# Diccionario y paquetes en todos los contenedores
$ORACLE_HOME/perl/bin/perl $ORACLE_HOME/rdbms/admin/catcon.pl -n 1 -l /tmp -b catalog $ORACLE_HOME/rdbms/admin/catalog.sql
$ORACLE_HOME/perl/bin/perl $ORACLE_HOME/rdbms/admin/catcon.pl -n 1 -l /tmp -b catproc $ORACLE_HOME/rdbms/admin/catproc.sql
$ORACLE_HOME/OPatch/datapatch -verbose
```

Ejemplo ilustrativo y simplificado: una creación manual completa incluye más scripts (componentes opcionales, *pupbld*, recompilación) y conviene generarlos con DBCA (`-generateScripts`) para revisarlos.

### 6.5. Entorno, `oratab` y archivo de contraseñas

```text
# /etc/oratab
ERP:/u01/app/oracle/product/19.0.0/dbhome_19_25:Y
```

```bash
. oraenv <<< ERP                    # fija ORACLE_SID y ORACLE_HOME según oratab
echo $ORACLE_SID $ORACLE_HOME

orapwd file=$(orabaseconfig)/dbs/orapwERP format=12.2 entries=10     # pide la contraseña de SYS
```

```sql
SELECT username, sysdba, sysoper, sysbackup, sysdg, syskm FROM v$pwfile_users;
```

### 6.6. Identidad de la base y de la instancia

```sql
SELECT name, db_unique_name, dbid, cdb, log_mode, force_logging, created FROM v$database;
SELECT instance_name, host_name, version_full, status, startup_time FROM v$instance;
SELECT parameter, value FROM nls_database_parameters
WHERE  parameter IN ('NLS_CHARACTERSET', 'NLS_NCHAR_CHARACTERSET');
SELECT patch_id, action, status, description, action_time FROM dba_registry_sqlpatch ORDER BY action_time;
```

### 6.7. Parcheo fuera del sitio (esquema)

```bash
# 1. Nuevo home con la RU siguiente (instalación silenciosa con -applyRU) en .../dbhome_19_26
# 2. Copiar (si el home no es de solo lectura) SPFILE, archivo de contraseñas y archivos de red al nuevo home
# 3. Ventana de mantenimiento:
sqlplus / as sysdba <<< "SHUTDOWN IMMEDIATE"
sed -i 's#dbhome_19_25#dbhome_19_26#' /etc/oratab
. oraenv <<< ERP
sqlplus / as sysdba <<< "STARTUP"
$ORACLE_HOME/OPatch/datapatch -verbose
# 4. Vuelta atrás si fuese necesaria: volver al home anterior y ejecutar datapatch para revertir
```

---

## 7. Enfoque profesional DBA

- **Gestionar el ciclo de versiones**: estandarizar una versión de soporte prolongado, aplicar RU con regularidad y planificar migraciones.
- **Seguir la OFA** y usar *homes* de solo lectura, conociendo dónde quedan los archivos de configuración.
- **Diseñar la separación de funciones** con los grupos del sistema operativo y recordar que pertenecer a OSDBA equivale a control total.
- **Preparar el sistema** con el paquete de preinstalación, páginas enormes y THP desactivadas, y revisar las verificaciones de requisitos en lugar de ignorarlas.
- **Automatizar** la instalación (imágenes *gold*, archivos de respuestas, `-applyRU`, Ansible) y la creación de bases (DBCA silencioso o scripts revisados).
- **Parchear fuera del sitio** con `datapatch` y vuelta atrás planificada.
- **Tomar con cuidado las decisiones irreversibles**: `AL32UTF8`, bloque de 8 kB, CDB.
- **Completar las tareas posteriores**: `ARCHIVELOG`, multiplexación, primera copia, seguridad, arranque automático, monitoreo.
- **Proteger las credenciales administrativas** (contraseñas de `SYS`, archivo de contraseñas) y no exponerlas en scripts ni en la línea de comandos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Ignorar las verificaciones de requisitos | Fallos e inestabilidad posteriores | Corregir o documentar cada aviso |
| Instalar sin la RU actual | Vulnerabilidades y errores conocidos | `-applyRU` o parchear antes de crear bases |
| OPatch desactualizado | Fallos al aplicar la RU | Actualizarlo primero |
| Olvidar `datapatch` | Diccionario desalineado con los binarios | `datapatch` tras cada parche |
| Parcheo en el sitio de muchas bases | Parada larga y vuelta atrás difícil | Fuera del sitio |
| Juego de caracteres distinto de `AL32UTF8` | Migraciones costosas en el futuro | `AL32UTF8` |
| Crear bases no-CDB en 19c | Arquitectura obsoleta | CDB |
| Contraseñas en archivos de respuestas o en la línea de comandos | Exposición | Gestores de secretos; variables de entorno temporales |
| Usuarios con acceso al grupo `dba` sin necesidad | Control total de la base | Separación de funciones |
| Archivo de contraseñas no sincronizado en Data Guard | Fallos de transporte o de conexión administrativa | Copiarlo o gestionarlo en ASM |
| `/etc/oratab` desactualizado tras cambiar de *home* | Herramientas y arranque automático con el *home* equivocado | Actualizarlo |
| Sin páginas enormes con SGA grande | Consumo de memoria en tablas de páginas e inestabilidad | Páginas enormes ([S18D2](S18D2_SGA_PGA.md)) |

---

## 9. Resumen conceptual

- La instalación tiene dos fases: el **software** (un ***Oracle home*** de una versión y un nivel de parche) y la **base de datos** (archivos y configuración de la instancia); un *home* sirve a varias bases y un servidor puede tener varios *homes*.
- Oracle publica versiones anuales, con **19c** y **23ai/26ai** como versiones de soporte prolongado, y ***Release Updates* trimestrales** acumulativas; los parches se aplican al *home* con **OPatch** y a la base con **`datapatch`**, preferiblemente **fuera del sitio**.
- La **OFA** organiza `ORACLE_BASE`, `ORACLE_HOME`, el **inventario central**, el diagnóstico y la administración; los ***homes* de solo lectura** (18c+) sacan la configuración a `ORACLE_BASE_HOME` y `ORACLE_BASE_CONFIG`.
- Los **grupos del sistema operativo** (`dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba`) otorgan privilegios administrativos (`SYSDBA`, `SYSOPER`, `SYSBACKUP`...) con autenticación local sin contraseña; las conexiones administrativas remotas usan el **archivo de contraseñas**.
- La preparación usa el **paquete de preinstalación**, páginas enormes y límites; la instalación, imágenes ***gold*** con archivo de respuestas y `-applyRU`, seguida de `orainstRoot.sh` y `root.sh`.
- La base se crea con **DBCA** (plantillas con archivos preconstruidos o personalizada, modo silencioso) o con **`CREATE DATABASE`** en `NOMOUNT` seguido de los scripts del diccionario (`catcon.pl`).
- Su identidad comprende `DB_NAME`, `DB_UNIQUE_NAME`, `DBID`, `ORACLE_SID`/`INSTANCE_NAME` y los servicios; `/etc/oratab` asocia cada SID a su *home*.
- Las decisiones **irreversibles** (juego de caracteres **`AL32UTF8`**, tamaño de bloque, arquitectura **CDB**) se toman con cuidado, y la creación se completa con archivado, multiplexación, primera copia, seguridad y arranque automático.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle Database 23ai — Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/23/ladbi/)
- [Oracle Database 19c — Database Installation Guide: Optimal Flexible Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/optimal-flexible-architecture.html)
- [Oracle Database 19c — Database Installation Guide: Oracle Database Operating System Groups and Users (separación de funciones)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle Database 19c — Database Installation Guide: Read-Only Oracle Homes](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle Database 19c — Administrator's Guide: Creating and Configuring an Oracle Database (DBCA y `CREATE DATABASE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/creating-and-configuring-an-oracle-database.html)
- [Oracle Database 19c — Administrator's Guide: Creating and Maintaining a Password File](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Globalization Support Guide: Choosing a Character Set](https://docs.oracle.com/en/database/oracle/oracle-database/19/nlspg/choosing-character-set.html)
- [Oracle — OPatch User's Guide y Database Patching (`datapatch`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle — AutoUpgrade Utility](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Database Free](https://www.oracle.com/database/free/)
