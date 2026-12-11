# Usuarios y permisos en Linux

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia el modelo de **identidad y control de acceso** de Linux aplicado a los servidores de bases de datos: usuarios, grupos e identificadores (UID/GID), los archivos de cuentas, el superusuario y la delegación de privilegios con `sudo`, los **permisos** de archivos y directorios (lectura, escritura, ejecución, bits especiales, `umask`, listas de control de acceso), el **control de acceso obligatorio** con **SELinux**, y su aplicación concreta a PostgreSQL y Oracle: las cuentas del sistema operativo de cada motor, los **grupos de administración de Oracle** (`oinstall`, `dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba` y los de ASM), la **autenticación del sistema operativo** (`/ as sysdba`, autenticación `peer` de PostgreSQL), y los permisos exigidos sobre directorios de datos, binarios y archivos sensibles. Los fundamentos del kernel se vieron en [S9D1](S9D1_LINUX_KERNEL.md) y los procesos y servicios en [S9D2](S9D2_PROCESOS_SERVICIOS.md); los sistemas de archivos, en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md). La seguridad **dentro** de la base (roles, privilegios, auditoría) se estudiará en el módulo de seguridad del plan; el rol del DBA y el principio de mínimo privilegio, en [S1D1](S1D1_ROLDBA.md). Versiones de referencia: Oracle Linux 8/9, RHEL 8/9, SLES 15, Ubuntu LTS; PostgreSQL 17/18; Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Linux es un sistema **multiusuario**: cada proceso se ejecuta en nombre de un **usuario**, y cada archivo pertenece a un usuario y a un grupo. El kernel decide en cada acceso si el usuario del proceso puede leer, escribir o ejecutar el archivo, enviar una señal a otro proceso o usar un recurso privilegiado. Este modelo es la **primera capa de seguridad** de un servidor de bases de datos.

En un servidor de bases de datos, las identidades del sistema operativo cumplen funciones críticas:

- **Aislar el motor:** los archivos de datos, los registros de transacciones y la configuración deben ser accesibles **solo** para la cuenta del motor (`postgres`, `oracle`), de modo que ni otros usuarios del sistema ni otros servicios puedan leerlos o alterarlos directamente, saltándose todos los controles de la base.
- **Autenticar a los administradores:** tanto Oracle (`sqlplus / as sysdba`) como PostgreSQL (autenticación `peer`) pueden confiar en la identidad del sistema operativo para conceder acceso administrativo **sin contraseña**. Quien controla la cuenta o el grupo adecuados controla la base de datos.
- **Separar funciones:** Oracle define **grupos del sistema operativo** que se corresponden con privilegios administrativos distintos (instalación, administración, copias de seguridad, Data Guard, gestión de claves), lo que permite repartir responsabilidades entre personas.
- **Limitar el impacto de un compromiso:** si un atacante consigue ejecutar código como la cuenta de la aplicación, los permisos del sistema operativo deben impedirle acceder a los archivos de la base.

Para un DBA, este tema es esencial porque muchas instalaciones fallan, muchos arranques se niegan a funcionar y muchos incidentes de seguridad tienen su origen en **propietarios, grupos o permisos incorrectos**, en una pertenencia a grupos demasiado amplia o en un uso descuidado de `root` y `sudo`.

---

## 2. Fundamentos y conceptos

### 2.1. Usuarios, grupos e identificadores

| Concepto | Descripción |
| --- | --- |
| **Usuario** | Identidad con la que se ejecutan procesos y se poseen archivos; el kernel la representa con un número, el **UID** (*User ID*) |
| **Grupo** | Conjunto de usuarios que comparten permisos; representado por un **GID** (*Group ID*) |
| **Grupo principal** | El grupo asignado a la cuenta en `/etc/passwd`; es el grupo propietario por defecto de los archivos que crea el usuario |
| **Grupos secundarios** | Grupos adicionales a los que pertenece el usuario (`/etc/group`) |
| **`root`** | El **superusuario**, con UID **0**: el kernel omite casi todas las comprobaciones de permisos para él |

El kernel trabaja **con números**, no con nombres: los nombres son una traducción que hacen las bibliotecas del sistema a partir de los archivos de cuentas (o de un directorio como LDAP). Consecuencia importante: si dos servidores asignan UID distintos a la cuenta `oracle` y comparten archivos (por NFS, al copiar copias de seguridad o en un clúster RAC), los archivos aparecerán con el **propietario equivocado**. Por eso, en entornos con varios nodos, los UID y GID de las cuentas de la base deben ser **idénticos** en todos los servidores.

Rangos habituales de UID:

| Rango | Uso |
| --- | --- |
| 0 | `root` |
| 1–999 (aprox.) | **Cuentas de sistema** y de servicio (por ejemplo, la cuenta `postgres` creada por los paquetes) |
| 1000 en adelante | Cuentas de personas |

### 2.2. Archivos de cuentas

| Archivo | Contenido | Permisos típicos |
| --- | --- | --- |
| **`/etc/passwd`** | Una línea por usuario: `nombre:x:UID:GID:comentario:directorio_personal:intérprete` | Legible por todos |
| **`/etc/shadow`** | Contraseñas cifradas (hash) y políticas de caducidad | Solo `root` |
| **`/etc/group`** | Grupos y sus miembros: `nombre:x:GID:miembro1,miembro2` | Legible por todos |
| `/etc/gshadow` | Contraseñas de grupo (rara vez usadas) | Solo `root` |
| `/etc/login.defs` | Valores por defecto: rangos de UID, caducidad de contraseñas, `UMASK` | Legible por todos |

Comandos de gestión: `useradd`, `usermod`, `userdel`, `groupadd`, `groupmod`, `passwd`, `chage` (caducidad). Comandos de consulta: `id usuario` (UID, GID y grupos), `groups`, `getent passwd usuario` (consulta incluyendo directorios externos como LDAP).

### 2.3. El superusuario y la delegación de privilegios

`root` puede hacer prácticamente cualquier cosa: leer cualquier archivo, matar cualquier proceso, cargar módulos del kernel, cambiar la configuración del sistema. Por eso:

- **No** se trabaja habitualmente como `root`, ni se permite el acceso remoto directo como `root` (`PermitRootLogin no` en SSH).
- Las tareas que requieren privilegios se ejecutan con **`sudo`**, que permite a usuarios concretos ejecutar comandos concretos como otro usuario (normalmente `root`), dejando **registro** de cada uso.
- `su - usuario` cambia a otro usuario (pidiendo **su** contraseña); `sudo -iu usuario` hace lo mismo según las reglas de `sudo`, pidiendo la contraseña **propia**.

`sudo` se configura en **`/etc/sudoers`** y en archivos de **`/etc/sudoers.d/`**, siempre editados con **`visudo`** (que comprueba la sintaxis antes de guardar; un `sudoers` con errores puede dejar el sistema sin forma de obtener privilegios).

```text
# /etc/sudoers.d/dba (editar con: visudo -f /etc/sudoers.d/dba)
# Los miembros del grupo dbadmins pueden convertirse en postgres y gestionar su servicio
%dbadmins ALL=(postgres) ALL
%dbadmins ALL=(root) /usr/bin/systemctl start postgresql-17, /usr/bin/systemctl stop postgresql-17, \
                     /usr/bin/systemctl restart postgresql-17, /usr/bin/systemctl reload postgresql-17, \
                     /usr/bin/systemctl status postgresql-17
```

La regla de oro es el **mínimo privilegio**: conceder solo los comandos necesarios. Dar `ALL` como `root` a todo el equipo de bases de datos equivale a darles control total del servidor.

### 2.4. Permisos básicos de archivos y directorios

Cada archivo tiene un **propietario** (usuario), un **grupo** y tres conjuntos de permisos, para el **propietario** (*u*), el **grupo** (*g*) y los **demás** (*o*):

```text
-rw-r-----  1 postgres postgres  4096 dic 10 08:00 postgresql.conf
drwx------ 21 postgres postgres  4096 dic 10 08:00 data
│└┬┘└┬┘└┬┘     │        │
│ │  │  │      │        └── grupo propietario
│ │  │  │      └─────────── usuario propietario
│ │  │  └── permisos de los demás
│ │  └───── permisos del grupo
│ └──────── permisos del propietario
└────────── tipo: '-' archivo, 'd' directorio, 'l' enlace simbólico
```

| Permiso | Sobre un archivo | Sobre un directorio |
| --- | --- | --- |
| **`r`** (lectura, 4) | Leer el contenido | **Listar** los nombres de los archivos |
| **`w`** (escritura, 2) | Modificar el contenido | **Crear, borrar y renombrar** archivos dentro (independientemente de los permisos de esos archivos) |
| **`x`** (ejecución, 1) | Ejecutarlo como programa | **Atravesarlo**: acceder a los archivos de dentro conociendo su nombre |

Los permisos se expresan en **notación octal** sumando los valores: `rwx` = 7, `rw-` = 6, `r-x` = 5, `r--` = 4. Así, `0640` es `rw-r-----` y `0700` es `rwx------`.

Detalles que causan problemas frecuentes:

- Para acceder a un archivo hay que tener permiso **`x` en todos los directorios** de su ruta. Un archivo con `0644` dentro de un directorio con `0700` de otro usuario es inaccesible.
- Con permiso `w` sobre un **directorio**, se puede **borrar** un archivo de otro usuario aunque no se tenga ningún permiso sobre el archivo (salvo con el *sticky bit*, sección 2.5).
- Los permisos de los **enlaces simbólicos** no importan: se aplican los del archivo de destino.

Comandos: `chmod` (permisos), `chown` (propietario y grupo), `chgrp` (grupo), `ls -l`, `stat`, `namei -l ruta` (permisos de cada componente de una ruta, muy útil para diagnosticar "permission denied").

### 2.5. Bits especiales

| Bit | Octal | Sobre un archivo ejecutable | Sobre un directorio |
| --- | --- | --- | --- |
| **setuid** | 4000 | El programa se ejecuta con el **UID del propietario del archivo**, no del usuario que lo lanza (aparece como `s` en la posición `x` del propietario) | Sin efecto en Linux |
| **setgid** | 2000 | El programa se ejecuta con el **GID del grupo del archivo** | Los archivos creados dentro **heredan el grupo del directorio** |
| **sticky** | 1000 | Sin efecto relevante | Solo el **propietario** de un archivo (o del directorio, o `root`) puede borrarlo o renombrarlo, aunque otros tengan `w` en el directorio (por ejemplo, `/tmp`, con `1777`) |

El bit **setuid** es fundamental en **Oracle**: el ejecutable `$ORACLE_HOME/bin/oracle` tiene habitualmente permisos **`6751`** (`-rwsr-s--x`), propiedad de `oracle:oinstall` (o del grupo correspondiente). Así, cuando un usuario local del sistema operativo inicia una conexión local (*bequeath*), el proceso servidor se ejecuta como **`oracle`**, con acceso a los archivos de datos y a la SGA, aunque quien lo lanzó sea otro usuario. Si los permisos de este binario se alteran (por ejemplo, al copiar el `ORACLE_HOME` sin conservar permisos), las conexiones locales fallan con errores como `ORA-12547: TNS:lost contact` o `ORA-27140`. Los parches y el reenlazado (*relink*) de Oracle restablecen estos permisos, y algunos pasos de la instalación ejecutados como `root` (`root.sh`) los aplican a otros binarios.

PostgreSQL, en cambio, **no usa setuid**: todo el servidor se ejecuta como la cuenta `postgres`, y de hecho **se niega a arrancar como `root`**.

### 2.6. `umask`

La **`umask`** es una máscara que determina qué permisos se **quitan** a los archivos y directorios nuevos que crea un proceso. Los archivos se crean, en principio, con `0666` y los directorios con `0777`, y se les restan los bits de la `umask`:

| `umask` | Archivos nuevos | Directorios nuevos | Uso |
| --- | --- | --- | --- |
| `0022` | `0644` (`rw-r--r--`) | `0755` | Habitual por defecto; requerido por la instalación de Oracle para la cuenta `oracle` |
| `0027` | `0640` | `0750` | Más restrictivo: sin acceso para los demás |
| `0077` | `0600` | `0700` | Solo el propietario |

PostgreSQL controla por sí mismo los permisos de lo que crea en su directorio de datos (independientemente de la `umask` heredada): por defecto, directorios `0700` y archivos `0600`; con `initdb -g` (**acceso de grupo**, PostgreSQL 11+), `0750` y `0640`.

### 2.7. Listas de control de acceso (ACL)

Las **ACL POSIX** permiten conceder permisos a usuarios o grupos **adicionales** al propietario y al grupo del archivo:

```bash
setfacl -m u:backup:rx /u02/backups          # el usuario backup puede leer y atravesar el directorio
setfacl -d -m g:auditoria:r /var/log/pgsql   # ACL por defecto: los archivos nuevos heredan el permiso
getfacl /u02/backups
```

Cuando un archivo tiene ACL, `ls -l` muestra un `+` tras los permisos (`drwxr-x---+`). Son útiles para dar acceso de lectura a los registros o a las copias de seguridad a un equipo concreto **sin** añadirlo al grupo del motor, que le daría mucho más acceso del necesario.

### 2.8. Cuentas de servicio

Las cuentas con las que se ejecutan los motores (`postgres`, `oracle`, `grid`) son **cuentas de servicio**, no personales. Buenas prácticas:

- **Nadie inicia sesión directamente** con ellas por SSH con contraseña: los administradores se conectan con su cuenta personal y cambian con `sudo -iu postgres`, de modo que queda registro de **quién** actuó.
- Bloquear la contraseña (`passwd -l`) si no se necesita, o usar autenticación por **claves SSH** solo donde haga falta (por ejemplo, para copias entre nodos de un clúster o entre primario y standby).
- Si una cuenta no necesita intérprete de comandos interactivo, asignarle `/sbin/nologin` (no es el caso habitual de `oracle`, que requiere un intérprete para la administración; sí puede serlo para cuentas auxiliares).
- Directorio personal con permisos restrictivos y sin archivos sensibles legibles por otros (`.pgpass`, scripts con contraseñas).

---

## 3. Arquitectura y componentes

### 3.1. Cuentas del sistema operativo de PostgreSQL

| Elemento | Valor habitual |
| --- | --- |
| Usuario del sistema operativo | **`postgres`** (creado por los paquetes; UID de sistema) |
| Grupo principal | `postgres` |
| Directorio personal | `/var/lib/pgsql` (familia Red Hat) o `/var/lib/postgresql` (Debian/Ubuntu) |
| Propietario del directorio de datos | `postgres:postgres`, permisos **`0700`** (o `0750` con acceso de grupo) |
| Binarios | Propiedad de `root`, ejecutables por todos (`/usr/pgsql-17/bin/` o `/usr/lib/postgresql/17/bin/`) |
| Configuración | En el directorio de datos (Red Hat) o en `/etc/postgresql/17/main/` (Debian) |

PostgreSQL aplica varias comprobaciones de seguridad propias:

- **No arranca como `root`** (`"root" execution of the PostgreSQL server is not permitted`): el servidor debe ejecutarse con una cuenta sin privilegios, para que un fallo de seguridad en el motor no comprometa el sistema completo.
- **No arranca si el directorio de datos tiene permisos demasiado abiertos** (`data directory "..." has invalid permissions`, `Permissions should be u=rwx (0700) or u=rwx,g=rx (0750)`).
- **No usa la clave privada SSL** si sus permisos permiten la lectura a otros (debe ser `0600` propiedad de `postgres`, o `0640` propiedad de `root` con grupo `postgres`).
- El archivo **`.pgpass`** de un cliente (contraseñas guardadas) se ignora si tiene permisos más abiertos que `0600`.

### 3.2. Autenticación del sistema operativo en PostgreSQL

PostgreSQL puede usar la identidad del sistema operativo para autenticar conexiones, mediante el archivo **`pg_hba.conf`**:

| Método | Funcionamiento |
| --- | --- |
| **`peer`** | Solo para conexiones **locales por socket Unix**: el kernel informa al servidor del UID del proceso cliente; PostgreSQL obtiene el nombre de usuario del sistema operativo y lo compara con el rol de la base solicitado |
| `ident` | Equivalente para conexiones TCP, consultando un servidor *ident* en el cliente (poco usado y poco fiable) |
| Mapas de usuarios (`pg_ident.conf`) | Permiten que un usuario del sistema operativo se conecte con un rol de base de nombre distinto (por ejemplo, el usuario `mgarcia` como rol `dba_admin`) |

Con la configuración habitual de los paquetes (`local all postgres peer`), el usuario del sistema operativo **`postgres`** puede conectarse como el **superusuario `postgres`** de la base **sin contraseña**. Por eso, el acceso a la cuenta `postgres` del sistema operativo equivale al acceso de superusuario a todas las bases de la instancia, y debe protegerse en consecuencia (acceso solo mediante `sudo`, con registro).

### 3.3. Cuentas y grupos del sistema operativo de Oracle

Oracle define un modelo de **grupos del sistema operativo** asociados a privilegios administrativos. La documentación de instalación distingue entre una configuración mínima (un usuario `oracle` con los grupos `oinstall` y `dba`) y una configuración con **separación de funciones** (*job role separation*):

| Grupo (nombre habitual) | Nombre en la documentación | Privilegio que otorga | Uso |
| --- | --- | --- | --- |
| **`oinstall`** | Grupo del inventario (*Oracle Inventory group*) | Propiedad del **inventario central** de software Oracle (`oraInventory`) | Grupo principal de las cuentas que instalan software Oracle |
| **`dba`** | OSDBA | **`SYSDBA`**: control total de la base | Administradores de la base |
| `oper` | OSOPER | **`SYSOPER`**: arrancar, parar, copias de seguridad básicas, sin ver datos | Operadores |
| `backupdba` | OSBACKUPDBA | **`SYSBACKUP`** (12c+): copias de seguridad y recuperación con RMAN | Equipo de copias de seguridad |
| `dgdba` | OSDGDBA | **`SYSDG`** (12c+): administración de Data Guard | Equipo de alta disponibilidad |
| `kmdba` | OSKMDBA | **`SYSKM`** (12c+): gestión de claves de cifrado (TDE, *wallets*) | Responsables de seguridad |
| `racdba` | OSRACDBA | **`SYSRAC`** (12.2+): operaciones de RAC | Administración de clústeres |
| `asmadmin` | OSASM | **`SYSASM`**: administración de ASM | Administradores del almacenamiento (Grid) |
| `asmdba` | OSDBA de ASM | Acceso de las bases de datos a ASM | La cuenta `oracle` debe pertenecer a él |
| `asmoper` | OSOPER de ASM | Operaciones de ASM sin administración completa | Operadores de almacenamiento |

Configuración típica con separación de funciones:

| Cuenta | Grupo principal | Grupos secundarios | Función |
| --- | --- | --- | --- |
| **`oracle`** | `oinstall` | `dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba`, `asmdba` | Propietario del software de la base de datos (`ORACLE_HOME`) |
| **`grid`** | `oinstall` | `asmadmin`, `asmdba`, `asmoper`, `racdba` | Propietario de Grid Infrastructure y ASM |

Los nombres de los grupos se fijan **al instalar** el software (quedan registrados en `$ORACLE_HOME/rdbms/lib/config.c`) y no deben cambiarse después sin seguir el procedimiento documentado (reenlazado). El paquete de preinstalación ([S9D1](S9D1_LINUX_KERNEL.md), sección 3.7) crea la configuración básica.

### 3.4. Autenticación del sistema operativo en Oracle

Oracle permite conectarse con privilegios administrativos **sin contraseña de la base** si el usuario del sistema operativo pertenece al grupo correspondiente:

```bash
sqlplus / as sysdba          # el usuario del SO pertenece al grupo OSDBA (dba)
sqlplus / as sysbackup       # pertenece a OSBACKUPDBA
rman target /                # RMAN con autenticación del sistema operativo
```

Es la **autenticación del sistema operativo** (*OS authentication*) para los privilegios administrativos. Funciona para conexiones **locales** (por defecto; la autenticación remota por sistema operativo, `REMOTE_OS_AUTHENT`, está obsoleta y debe estar desactivada). Implica que:

- **Pertenecer al grupo `dba`** del sistema operativo **equivale a tener `SYSDBA`** sobre todas las bases del servidor creadas con ese software. La gestión de la membresía de ese grupo es una decisión de seguridad crítica.
- Puede deshabilitarse con `SQLNET.AUTHENTICATION_SERVICES = (NONE)` en `sqlnet.ora`, obligando a usar contraseña (y el **archivo de contraseñas**) también para las conexiones locales.

Las conexiones administrativas **remotas** (`sqlplus sys@ORCL as sysdba`) se autentican con el **archivo de contraseñas** (`$ORACLE_HOME/dbs/orapw<SID>`), controlado por el parámetro `REMOTE_LOGIN_PASSWORDFILE`.

Existe además la autenticación externa de **usuarios normales** con el prefijo `OS_AUTHENT_PREFIX` (por defecto `OPS$`): un usuario de base `OPS$JPEREZ IDENTIFIED EXTERNALLY` puede conectarse con `sqlplus /` desde la cuenta del sistema operativo `jperez`. Se usa en algunos procesos por lotes, con las mismas precauciones.

### 3.5. Propiedad y permisos de los archivos de Oracle

| Elemento | Propietario y grupo habituales | Observaciones |
| --- | --- | --- |
| `ORACLE_BASE` (`/u01/app/oracle`) | `oracle:oinstall` | `0775` en la instalación inicial |
| `ORACLE_HOME` (software) | `oracle:oinstall` | Binarios con permisos específicos, algunos con setuid |
| `$ORACLE_HOME/bin/oracle` | `oracle:oinstall` (o grupo ASM en configuraciones con Grid) | **`6751`** (setuid y setgid) |
| Inventario (`/u01/app/oraInventory`) | `oracle:oinstall` (o `grid:oinstall`) | `0770`; ubicación indicada en `/etc/oraInst.loc` |
| Archivos de datos, redo, control (en sistema de archivos) | `oracle:oinstall` (o `oracle:asmadmin` según configuración) | `0640` o más restrictivo |
| Discos de ASM | `grid:asmadmin` | Con permisos fijados por reglas `udev` o *ASM Filter Driver* |
| Archivo de contraseñas (`orapwORCL`) | `oracle:oinstall` | `0640` o más restrictivo |
| Billeteras (*wallets*) de TDE o credenciales | `oracle:oinstall` | `0600`; contienen claves |
| `/etc/oratab` | `oracle:oinstall` | `0664` |
| Scripts ejecutados como `root` en la instalación | `root.sh`, `orainstRoot.sh` | Fijan permisos y propietarios que requieren `root` |

### 3.6. SELinux: control de acceso obligatorio

Además de los permisos tradicionales (**control de acceso discrecional**, DAC: el propietario decide), **SELinux** aplica un **control de acceso obligatorio** (MAC): una política del sistema decide qué **tipo** de proceso puede acceder a qué **tipo** de archivo o puerto, independientemente de los permisos tradicionales.

- Cada proceso y cada archivo tienen una **etiqueta** (*contexto*) con la forma `usuario:rol:tipo:nivel`. Lo relevante en la práctica es el **tipo**.
- El proceso de PostgreSQL se ejecuta con el tipo **`postgresql_t`**; sus archivos de datos deben tener el tipo **`postgresql_db_t`**; sus registros, `postgresql_log_t`; su puerto, `postgresql_port_t` (5432 por defecto).
- Un acceso debe ser permitido **tanto** por los permisos tradicionales **como** por SELinux.

Modos: **`enforcing`** (aplica la política y registra los rechazos), **`permissive`** (solo registra), **`disabled`**. Se consulta con `getenforce` y `sestatus`.

Situación típica: el DBA mueve el directorio de datos de PostgreSQL a `/datos/pgsql` con los permisos tradicionales correctos, y el servicio no arranca con un error de permisos. La causa es que los archivos de la nueva ruta tienen un tipo genérico (`default_t`) que `postgresql_t` no puede usar. La solución no es desactivar SELinux, sino **etiquetar** la nueva ruta:

```bash
sudo semanage fcontext -a -t postgresql_db_t "/datos/pgsql(/.*)?"
sudo restorecon -Rv /datos/pgsql
```

Oracle Database se ejecuta normalmente en un dominio **no restringido** por la política de SELinux por defecto (sus procesos no tienen una política específica como PostgreSQL), por lo que SELinux afecta menos al motor en sí, aunque sí a otros componentes y a las configuraciones que se aparten de lo estándar. Oracle soporta sus productos con SELinux en modo `enforcing`.

### 3.7. Otros componentes de seguridad del sistema

| Componente | Función | Relevancia |
| --- | --- | --- |
| **PAM** (*Pluggable Authentication Modules*) | Autenticación y sesión del sistema (incluidos los límites de `limits.conf`) | Políticas de contraseñas, límites de recursos para las sesiones interactivas |
| **SSH** (`sshd_config`) | Acceso remoto | Sin acceso directo como `root`; autenticación por claves; cuentas permitidas |
| **auditd** | Auditoría del sistema operativo | Registro de accesos a archivos sensibles, uso de `sudo`, cambios de cuentas |
| **Directorios externos** (LDAP, Active Directory con SSSD) | Identidades centralizadas | Identidades personales de los administradores; las cuentas de servicio suelen ser locales |
| **Capacidades** (*capabilities*) | División de los privilegios de `root` en unidades (por ejemplo, `CAP_NET_BIND_SERVICE` para usar puertos < 1024) | Permiten dar a un programa solo el privilegio concreto que necesita |

---

## 4. Funcionamiento interno

### 4.1. Cómo decide el kernel un acceso a un archivo

Cuando un proceso intenta abrir un archivo, el kernel comprueba, en orden:

1. **Permisos tradicionales** sobre cada directorio de la ruta (necesita `x`) y sobre el archivo:
   - Si el UID efectivo del proceso es **0** (`root`), el acceso se concede casi siempre (para ejecutar hace falta al menos un bit `x`).
   - Si el UID efectivo coincide con el **propietario**, se aplican los permisos del propietario (y solo esos, aunque los del grupo fueran más amplios).
   - Si no, si el GID efectivo o alguno de los **grupos secundarios** coincide con el grupo del archivo (o con una entrada de ACL), se aplican los del grupo.
   - Si no, los de los **demás**.
2. **ACL**, si existen, refinando lo anterior.
3. **SELinux** (u otro módulo de seguridad), si está activo: aunque los permisos tradicionales permitan el acceso, la política puede denegarlo.

Si cualquiera de las comprobaciones falla, la llamada al sistema devuelve `EACCES` (*Permission denied*) o `EPERM`. Los rechazos de SELinux se registran como eventos `AVC` en el registro de auditoría.

### 4.2. Identidad de los procesos: real, efectiva y guardada

Cada proceso tiene, para el usuario y para el grupo, varios identificadores:

- **Real** (*real UID*): quién lanzó el proceso.
- **Efectivo** (*effective UID*): con quién se comprueban los permisos.
- **Guardado** (*saved UID*): permite a un programa con setuid alternar entre identidades.

Normalmente coinciden. Con un ejecutable **setuid**, el UID efectivo pasa a ser el del propietario del archivo. Es el mecanismo del binario `oracle` (sección 2.5) y también el de comandos del sistema como `passwd` o `sudo`.

Los **grupos secundarios** de un proceso se fijan al iniciar la sesión: si se añade a un usuario a un grupo (`usermod -aG dba jperez`), los procesos que ya estaban en ejecución **no** obtienen el nuevo grupo; el usuario debe volver a iniciar sesión (o usar `newgrp`). Lo mismo ocurre con los servicios: hay que reiniciarlos.

### 4.3. Autenticación `peer` en PostgreSQL paso a paso

1. El cliente (`psql`) se conecta al **socket Unix** del servidor (por ejemplo, `/var/run/postgresql/.s.PGSQL.5432`).
2. El servidor pide al kernel las credenciales del proceso al otro lado del socket (llamada `getsockopt` con `SO_PEERCRED`): el kernel devuelve el **UID** del cliente, que no puede falsificarse.
3. PostgreSQL traduce el UID a un nombre de usuario del sistema operativo.
4. Busca en `pg_hba.conf` la primera línea que coincide con el tipo de conexión (`local`), la base y el rol solicitados.
5. Si el método es `peer`, comprueba que el nombre del sistema operativo coincide con el rol solicitado (o que existe una correspondencia en el mapa de `pg_ident.conf` indicado con `map=`).
6. Si coincide, la conexión se acepta sin contraseña.

Los permisos del **propio socket** (parámetros `unix_socket_permissions` y `unix_socket_group`, por defecto `0777`) determinan además qué usuarios del sistema operativo pueden siquiera intentar conectarse por esa vía.

### 4.4. Autenticación del sistema operativo en Oracle paso a paso

Para `sqlplus / as sysdba`:

1. `sqlplus` (ejecutado como el usuario `jperez`) inicia una conexión local *bequeath*: lanza el binario `oracle` (setuid `oracle`), que crea el proceso servidor.
2. El proceso servidor comprueba la identidad del usuario del sistema operativo que inició la conexión y si pertenece al grupo **OSDBA** configurado en el software (por ejemplo, `dba`).
3. Si pertenece, la sesión se abre como **`SYS`** con privilegio `SYSDBA`, sin contraseña.
4. Si no, la conexión falla con `ORA-01017: invalid username/password; logon denied` (o `ORA-01031: insufficient privileges`).

Con `SQLNET.AUTHENTICATION_SERVICES = (NONE)`, el paso 2 se omite y se exige la contraseña.

### 4.5. Permisos en la instalación y en los parches de Oracle

La instalación de Oracle se ejecuta como la cuenta **`oracle`** (no como `root`), y en determinados momentos pide ejecutar scripts como **`root`**:

| Script | Función |
| --- | --- |
| `orainstRoot.sh` | Crea `/etc/oraInst.loc` y fija los permisos del inventario |
| `root.sh` | Fija propietarios y permisos de binarios que lo requieren, crea `/etc/oratab`, instala utilidades en `/usr/local/bin` (`oraenv`, `dbhome`, `coraenv`); en Grid Infrastructure, además, configura los servicios del clúster |

Los parches (`opatch`, actualizaciones de versión) y el **reenlazado** de los binarios pueden modificar permisos; en Grid Infrastructure, algunos pasos requieren desbloquear (`rootcrs.sh -unlock`) y bloquear de nuevo la instalación como `root`. Copiar un `ORACLE_HOME` con herramientas que no conservan propietarios y bits especiales (por ejemplo, un `cp` sin `-p` o una extracción sin `--same-owner`) produce instalaciones con errores difíciles de diagnosticar; para clonar se usan los procedimientos documentados.

---

## 5. Conceptos técnicos importantes

### 5.1. Separación de funciones

La **separación de funciones** (*separation of duties*) consiste en repartir los privilegios de modo que ninguna persona tenga, por sí sola, control total:

| Función | Privilegios necesarios |
| --- | --- |
| Administrador del sistema operativo | `root` mediante `sudo` |
| Administrador de la base de datos | Cuenta `oracle`/`postgres` mediante `sudo`; `SYSDBA` o superusuario de la base |
| Operador de copias de seguridad | `SYSBACKUP` (Oracle) / rol con privilegios de réplica y lectura (PostgreSQL); acceso al almacenamiento de copias |
| Administrador de Data Guard | `SYSDG` |
| Responsable de claves de cifrado | `SYSKM`; acceso a las billeteras |
| Desarrolladores | Sin acceso al sistema operativo del servidor de producción |

Oracle facilita esta separación con sus grupos administrativos específicos desde 12c. PostgreSQL no tiene un equivalente tan granular en el sistema operativo (todo se ejecuta como `postgres`), pero permite repartir funciones **dentro** de la base con roles predefinidos (`pg_monitor`, `pg_read_all_data`, `pg_checkpoint`, `pg_maintain`...) y con `sudo` restringido a comandos concretos.

### 5.2. Archivos sensibles

| Archivo | Riesgo si es legible o modificable por otros | Permisos recomendados |
| --- | --- | --- |
| Directorio de datos de PostgreSQL | Lectura directa de todos los datos; manipulación | `0700` (o `0750` con acceso de grupo controlado) |
| `pg_hba.conf` | Alteración de las reglas de autenticación | Propiedad de `postgres`, `0600`/`0640` |
| Clave privada SSL (`server.key`) | Suplantación del servidor, descifrado del tráfico | `0600` |
| `.pgpass`, archivos de servicio con contraseñas | Robo de credenciales | `0600` |
| Archivos de datos, redo y control de Oracle | Lectura directa de los datos | Solo la cuenta del motor (y su grupo) |
| Archivo de contraseñas de Oracle (`orapw*`) | Ataques contra las contraseñas de `SYS` | `0640` o más restrictivo |
| Billeteras de Oracle (TDE, credenciales) | Robo de claves de cifrado o de credenciales | `0600`, directorio restringido |
| `sqlnet.ora`, `tnsnames.ora`, `listener.ora` | Alteración de la configuración de red y de autenticación | Modificables solo por `oracle` |
| Copias de seguridad y exportaciones | Copia completa de los datos | Solo el equipo autorizado; cifrado |
| Registros del motor | Pueden contener sentencias con datos o contraseñas | Acceso restringido |
| Scripts con contraseñas | Robo de credenciales | Evitar contraseñas en claro; billeteras o archivos protegidos |

### 5.3. Copias de seguridad y permisos

Las herramientas de copia trabajan con la identidad del sistema operativo:

- `pg_basebackup`, `pg_dump` y RMAN escriben los archivos con el **propietario** del proceso que los ejecuta y con su `umask`.
- Al **restaurar**, los archivos deben quedar con el propietario y los permisos que el motor exige: un directorio de datos de PostgreSQL restaurado como `root` no arrancará; una base Oracle restaurada con propietario incorrecto fallará al abrir los archivos.
- Las herramientas de copia a nivel de sistema de archivos deben **conservar** propietarios, grupos, permisos, ACL y etiquetas de SELinux (`tar --xattrs --selinux --acls`, `rsync -aAX`).
- Al copiar datos entre servidores, los **UID y GID** deben coincidir (sección 2.1).

### 5.4. Acceso de grupo al directorio de datos de PostgreSQL

Desde PostgreSQL 11, `initdb --allow-group-access` (`-g`) crea el directorio de datos con permisos `0750`/`0640`, permitiendo que los miembros del grupo `postgres` **lean** los archivos. Útil para:

- Herramientas de copia de seguridad que se ejecutan con otra cuenta del mismo grupo.
- Procesos de monitoreo que leen los registros.

Debe usarse con cuidado: cualquier miembro del grupo puede leer **todos los datos** de la instancia.

### 5.5. Errores típicos de permisos

| Síntoma | Causa habitual |
| --- | --- |
| PostgreSQL no arranca: `data directory ... has invalid permissions` | Directorio de datos con permisos más abiertos que `0700`/`0750` |
| PostgreSQL no arranca tras mover `PGDATA`, con permisos aparentemente correctos | Etiquetas de SELinux; o falta de `x` en algún directorio de la ruta |
| `could not open file ... Permission denied` en una ruta de tablespace | Directorio del tablespace no propiedad de `postgres`, o sin etiqueta SELinux |
| Oracle: `ORA-01031: insufficient privileges` con `/ as sysdba` | El usuario del sistema operativo no pertenece al grupo OSDBA, o la sesión no ha recogido el grupo nuevo |
| Oracle: `ORA-12547` o `ORA-27140` en conexiones locales | Permisos (setuid) del binario `oracle` alterados |
| Oracle: errores al crear archivos de datos en un sistema de archivos nuevo | Directorio no propiedad de `oracle:oinstall` |
| Instalación de Oracle que falla en las comprobaciones previas | Grupos o límites no configurados; `umask` distinta de `022` |
| Archivos restaurados con propietario numérico desconocido | UID/GID distintos entre servidores |

---

## 6. Ejemplos ilustrativos

### 6.1. Consultar la identidad y los grupos

```bash
id postgres
# uid=26(postgres) gid=26(postgres) groups=26(postgres)

id oracle
# uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),
#     54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba)

getent group dba            # miembros del grupo OSDBA: todos tienen SYSDBA en el servidor
```

Los UID y GID `54321`–`54330` son los que usa por convención el paquete de preinstalación de Oracle; mantenerlos idénticos en todos los servidores evita problemas al compartir archivos.

### 6.2. Crear las cuentas y grupos de Oracle con separación de funciones

```bash
sudo groupadd -g 54321 oinstall
sudo groupadd -g 54322 dba
sudo groupadd -g 54323 oper
sudo groupadd -g 54324 backupdba
sudo groupadd -g 54325 dgdba
sudo groupadd -g 54326 kmdba
sudo groupadd -g 54330 racdba
sudo useradd  -u 54321 -g oinstall -G dba,oper,backupdba,dgdba,kmdba,racdba oracle

sudo mkdir -p /u01/app/oracle /u01/app/oraInventory
sudo chown -R oracle:oinstall /u01/app
sudo chmod -R 775 /u01/app
```

Orientativo: en Oracle Linux, el paquete `oracle-database-preinstall-*` realiza la creación básica. Con Grid Infrastructure se añaden la cuenta `grid` y los grupos de ASM.

### 6.3. Permisos del binario `oracle`

```bash
ls -l $ORACLE_HOME/bin/oracle
# -rwsr-s--x 1 oracle oinstall 474156432 dic  1 10:20 /u01/app/oracle/product/19.0.0/dbhome_1/bin/oracle
```

La `s` en las posiciones de ejecución del propietario y del grupo indica los bits **setuid** y **setgid** (`6751`). Si aparecen como `-rwxr-x--x`, las conexiones locales de usuarios distintos de `oracle` fallarán; se corrigen reenlazando o restableciendo los permisos según la documentación del parche o la versión.

### 6.4. Diagnosticar un "permission denied" en una ruta

```bash
sudo -u postgres ls /datos/pgsql/17/data
# ls: cannot open directory '/datos/pgsql/17/data': Permission denied

namei -l /datos/pgsql/17/data
# f: /datos/pgsql/17/data
# dr-xr-xr-x root     root     /
# drwx------ root     root     datos          ← falta x para postgres en este directorio
# drwxr-xr-x postgres postgres pgsql
# drwxr-xr-x postgres postgres 17
# drwx------ postgres postgres data

ls -Z /datos/pgsql/17          # etiqueta SELinux de cada elemento
```

`namei -l` muestra los permisos de **cada** componente de la ruta; el problema está en un directorio intermedio. Si los permisos son correctos y el acceso sigue fallando, la siguiente comprobación es la etiqueta de SELinux.

### 6.5. Mover el directorio de datos de PostgreSQL con SELinux

```bash
sudo systemctl stop postgresql-17
sudo mkdir -p /datos/pgsql/17
sudo rsync -aAX /var/lib/pgsql/17/data/ /datos/pgsql/17/data/     # conserva propietarios, ACL y atributos
sudo chown -R postgres:postgres /datos/pgsql
sudo chmod 700 /datos/pgsql/17/data

sudo semanage fcontext -a -t postgresql_db_t "/datos/pgsql(/.*)?"
sudo restorecon -Rv /datos/pgsql

sudo systemctl edit postgresql-17       # Environment=PGDATA=/datos/pgsql/17/data/
sudo systemctl start postgresql-17

sudo ausearch -m AVC -ts recent         # comprobar que no hay rechazos de SELinux
```

El procedimiento combina los tres niveles: propietario y permisos tradicionales, etiqueta de SELinux y configuración del servicio ([S9D2](S9D2_PROCESOS_SERVICIOS.md), sección 6.3).

### 6.6. Autenticación `peer` con mapa de usuarios

```text
# pg_hba.conf
# TIPO   BASE    USUARIO    DIRECCIÓN   MÉTODO
local    all     postgres               peer
local    all     all                    peer   map=admins
host     all     all        10.0.4.0/24 scram-sha-256
```

```text
# pg_ident.conf
# MAPA     USUARIO_SO   ROL_BD
admins     mgarcia      dba_admin
admins     jperez       dba_admin
admins     /^(.*)$      \1          # el resto: mismo nombre en el SO y en la base
```

Los administradores `mgarcia` y `jperez` se conectan localmente como el rol `dba_admin` con su propia cuenta del sistema operativo, sin compartir la cuenta `postgres`, de modo que los registros identifican a la persona. Las conexiones remotas usan contraseña con `scram-sha-256`.

### 6.7. Desactivar la autenticación del sistema operativo en Oracle

```ini
# $ORACLE_HOME/network/admin/sqlnet.ora
SQLNET.AUTHENTICATION_SERVICES = (NONE)
```

```bash
sqlplus / as sysdba
# ORA-01017: invalid username/password; logon denied
sqlplus sys as sysdba         # ahora se exige la contraseña (archivo de contraseñas)
```

Es una medida de endurecimiento en entornos donde la pertenencia al grupo `dba` del sistema operativo no debe bastar por sí sola. Debe planificarse: scripts de mantenimiento, RMAN y herramientas que usan `/ as sysdba` deberán usar credenciales (por ejemplo, almacenadas en una **billetera de credenciales**).

### 6.8. `sudo` restringido para un operador de copias de seguridad

```text
# /etc/sudoers.d/backup (editar con visudo -f)
Cmnd_Alias PG_BACKUP = /usr/pgsql-17/bin/pg_basebackup *, /usr/pgsql-17/bin/pg_verifybackup *
%opbackup ALL=(postgres) NOPASSWD: PG_BACKUP
```

Los miembros del grupo `opbackup` pueden ejecutar como `postgres` solo las herramientas de copia y verificación, no un intérprete de comandos completo. `sudo` registra cada ejecución (en el journal o en `/var/log/secure`).

---

## 7. Enfoque profesional DBA

- **Definir las cuentas y grupos del sistema operativo** de cada motor según la documentación de instalación, con **UID y GID idénticos** en todos los servidores relacionados (clústeres, primario y standby, servidores de copias).
- **Aplicar la separación de funciones** con los grupos administrativos de Oracle (`SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC`) y con roles predefinidos y `sudo` restringido en PostgreSQL.
- **Controlar la pertenencia a los grupos críticos** (`dba`, `asmadmin`, grupo `postgres` con acceso de grupo): equivale a acceso administrativo total a la base. Revisarla periódicamente.
- **Proteger las cuentas de servicio:** sin inicio de sesión directo, acceso solo mediante `sudo` con registro, claves SSH solo donde haga falta, sin `root` remoto.
- **Verificar propietarios y permisos** de directorios de datos, binarios (incluido el setuid del binario `oracle`), archivos de configuración, claves, billeteras, archivos de contraseñas, copias de seguridad y registros.
- **Mantener SELinux en modo `enforcing`** y etiquetar correctamente las rutas y puertos no estándar, en lugar de desactivarlo.
- **Decidir conscientemente la autenticación del sistema operativo:** `peer` en PostgreSQL (con mapas para identificar a las personas), `/ as sysdba` en Oracle, y su desactivación (`AUTHENTICATION_SERVICES = (NONE)`) donde la política lo exija.
- **Conservar permisos, ACL y etiquetas** en copias, restauraciones y clonaciones.
- **Coordinarse con los administradores de sistemas y de seguridad** en la gestión de identidades, políticas de contraseñas, auditoría (`auditd`) y endurecimiento del servidor.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| UID/GID distintos entre servidores | Archivos con propietario incorrecto en NFS, copias y clústeres | Identificadores fijos e idénticos |
| Pertenencia amplia al grupo `dba` | `SYSDBA` para todos sus miembros | Membresía mínima; separación de funciones |
| Acceso directo por SSH a `oracle`/`postgres` | Acciones sin trazabilidad personal | Acceso con cuentas personales y `sudo` |
| `sudo` con `ALL` para el equipo de bases de datos | Control total del servidor | Comandos concretos con `Cmnd_Alias` |
| Editar `sudoers` sin `visudo` | Errores que bloquean el uso de `sudo` | `visudo` |
| Directorio de datos con permisos abiertos | PostgreSQL no arranca; exposición de los datos | `0700` (o `0750` controlado) |
| Clave SSL o `.pgpass` con permisos abiertos | Ignorados por PostgreSQL; exposición de secretos | `0600` |
| Binario `oracle` sin setuid | Fallos en conexiones locales | Reenlazado o restauración de permisos documentada |
| Copiar `ORACLE_HOME` sin conservar permisos | Instalación defectuosa | Procedimientos de clonación documentados |
| `umask` distinta de `022` en la instalación de Oracle | Fallos en las comprobaciones o permisos incorrectos | `umask 022` para la cuenta `oracle` |
| SELinux desactivado para "resolver" accesos | Pérdida de una capa de seguridad | `semanage fcontext` + `restorecon`; `semanage port` |
| Grupo añadido a un usuario con sesiones abiertas | El grupo no se aplica hasta un nuevo inicio de sesión | Volver a iniciar sesión o reiniciar el servicio |
| Autenticación del SO en Oracle sin controlar | Acceso `SYSDBA` por pertenencia al grupo | Revisión de membresías o `AUTHENTICATION_SERVICES = (NONE)` |
| `REMOTE_OS_AUTHENT` activo | Suplantación de usuarios desde la red | Desactivado (obsoleto) |
| Restauraciones como `root` | Archivos con propietario incorrecto | Restaurar como la cuenta del motor o corregir propietarios |
| Copias de seguridad legibles por todos | Exposición de los datos | Permisos restrictivos y cifrado |

---

## 9. Resumen conceptual

- Linux identifica a usuarios y grupos por **UID** y **GID**; los nombres son una traducción. Las cuentas se definen en `/etc/passwd`, `/etc/shadow` y `/etc/group`. `root` (UID 0) omite casi todas las comprobaciones de permisos.
- Los privilegios se delegan con **`sudo`** (configurado con `visudo`), aplicando el **mínimo privilegio** y dejando registro; no se accede directamente como `root` ni como las cuentas de servicio.
- Los archivos tienen **propietario**, **grupo** y permisos **`r`/`w`/`x`** para propietario, grupo y demás (notación octal). En directorios, `r` lista, `w` permite crear y borrar, y `x` permite atravesar. Los bits **setuid**, **setgid** y **sticky** modifican la identidad de ejecución, la herencia de grupo y el borrado en directorios compartidos. La **`umask`** fija los permisos de los archivos nuevos; las **ACL** añaden permisos a usuarios o grupos concretos.
- **SELinux** añade un **control de acceso obligatorio** basado en etiquetas: un acceso debe ser permitido por los permisos tradicionales **y** por la política. Las rutas y puertos no estándar se **etiquetan**, no se desactiva SELinux.
- **PostgreSQL** se ejecuta como la cuenta **`postgres`**, se niega a arrancar como `root` o con un directorio de datos con permisos abiertos (`0700`/`0750`), y su autenticación **`peer`** confía en la identidad del sistema operativo de las conexiones locales.
- **Oracle** se ejecuta como la cuenta **`oracle`** (y `grid` para Grid Infrastructure), con el grupo del inventario **`oinstall`** y los grupos administrativos **`dba`** (SYSDBA), `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba` y los de ASM. El binario `oracle` tiene **setuid**. **`/ as sysdba`** concede `SYSDBA` sin contraseña a los miembros del grupo OSDBA.
- Los archivos sensibles (datos, configuración de autenticación, claves, billeteras, archivos de contraseñas, copias de seguridad) deben ser accesibles solo por las cuentas autorizadas, y las copias y restauraciones deben conservar propietarios, permisos, ACL y etiquetas.
- El DBA define las cuentas y grupos, aplica la separación de funciones, controla las membresías críticas y verifica los permisos, en coordinación con los administradores de sistemas y de seguridad.

---

## Referencias y documentación oficial

### Linux

- [Linux man-pages — credentials(7), capabilities(7), passwd(5), shadow(5), group(5)](https://man7.org/linux/man-pages/)
- [Linux man-pages — chmod(1), chown(1), umask(2), acl(5), setfacl(1), getfacl(1), namei(1)](https://man7.org/linux/man-pages/)
- [sudo — sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/)
- [Red Hat Enterprise Linux 9 — Configuring basic system settings: Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/)
- [Red Hat Enterprise Linux 9 — Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/)
- [Red Hat Enterprise Linux 9 — Using SELinux: Changing SELinux contexts for a PostgreSQL data directory](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/)

### PostgreSQL

- [PostgreSQL — The PostgreSQL User Account](https://www.postgresql.org/docs/current/postgres-user.html)
- [PostgreSQL — Creating a Database Cluster (permisos, `initdb --allow-group-access`)](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Peer Authentication](https://www.postgresql.org/docs/current/auth-peer.html)
- [PostgreSQL — User Name Maps (`pg_ident.conf`)](https://www.postgresql.org/docs/current/auth-username-maps.html)
- [PostgreSQL — Secure TCP/IP Connections with SSL (permisos de la clave)](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL — The Password File (`.pgpass`)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [PostgreSQL — Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)

### Oracle Database

- [Oracle Database 19c — Installation Guide for Linux: Configuring Users, Groups and Environments for Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/configuring-users-groups-and-environments-for-oracle-database.html)
- [Oracle Database 19c — Installation Guide for Linux: Oracle Groups and Users (separación de funciones)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/creating-operating-system-privileges-groups.html)
- [Oracle Database 19c — Administrator's Guide: Database Administrator Authentication (OS authentication, password file)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/getting-started-with-database-administration.html)
- [Oracle Database 19c — Security Guide: Administrative Privileges (SYSBACKUP, SYSDG, SYSKM, SYSRAC)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-privilege-and-role-authorization.html)
- [Oracle Database 19c — Net Services Reference: `SQLNET.AUTHENTICATION_SERVICES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Grid Infrastructure 19c — Installation Guide for Linux: Configuring Users, Groups and Environments for Grid Infrastructure](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
