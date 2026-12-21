# Examen diario — Semana 9, Día 3: Usuarios y permisos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 9, Día 3: *Usuarios y permisos*), `FUNDAMENTALS/S9D3_USUARIOS_PERMISOS.md`.
- **Motores involucrados:** Linux, con las cuentas y permisos de PostgreSQL y Oracle Database en el sistema operativo.
- **Temas incluidos (nivel operativo y de seguridad del sistema operativo):**
  - Usuarios, grupos, UID/GID y rangos; archivos de cuentas; `root`, `sudo`, `visudo` y mínimo privilegio.
  - Permisos `rwx` sobre archivos y directorios, notación octal, `namei -l`.
  - Bits especiales (setuid, setgid, sticky) y el binario `oracle` (`6751`); `umask`; ACL POSIX.
  - Cuentas de servicio.
  - Cuentas y comprobaciones de seguridad de PostgreSQL (no arranca como root, permisos del directorio, `server.key`, `.pgpass`).
  - Autenticación `peer` y `pg_ident.conf`, a nivel de mecanismo.
  - Grupos de Oracle (`oinstall`, OSDBA, OSOPER, OSBACKUPDBA, OSDGDBA, OSKMDBA, OSRACDBA, ASM); cuentas `oracle` y `grid`.
  - Autenticación del sistema operativo en Oracle (`/ as sysdba`, `SQLNET.AUTHENTICATION_SERVICES`, archivo de contraseñas, `OPS$`).
  - Propiedad de los archivos de Oracle; SELinux (DAC frente a MAC, etiquetas, `semanage`/`restorecon`).
  - Componentes PAM, SSH, auditd, LDAP/SSSD y capacidades; decisión de acceso del kernel; UID real, efectivo y guardado.
  - Scripts `root.sh` y `orainstRoot.sh`; separación de funciones; archivos sensibles; copias y permisos; acceso de grupo (`initdb -g`); errores típicos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Sistemas de archivos y montaje → Semana 9, Día 4; memoria y CPU → Semana 9, Día 5.
  - SSH, firewall y TLS → Semana 10.
  - Instalación de PostgreSQL (`initdb`) → Semana 14; roles, `pg_hba.conf` y SSL en detalle → Semana 16.
  - Instalación de Oracle → Semana 18; usuarios, roles, privilegios y auditoría en Oracle → Semana 21.
  - Copias de seguridad → Semanas 40 a 43; ASM → Semanas 34 y 49; TDE y seguridad avanzada → Semanas 65 y 72.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. ¿Por qué el kernel trabaja con UID y GID y no con nombres? ¿Qué problema causa al copiar archivos entre servidores con UID distintos?

2. Explica el uso de `sudo` frente a trabajar como `root`, y la diferencia entre `su - usuario` y `sudo -iu usuario`. ¿Por qué se edita `sudoers` con `visudo`? ¿Qué significa mínimo privilegio en este contexto?

3. Explica el significado de `r`, `w` y `x` sobre un archivo y sobre un directorio. ¿Por qué con `w` sobre un directorio se puede borrar un archivo ajeno? ¿Qué se necesita en todos los directorios de una ruta?

4. Explica los bits setuid, setgid y sticky. ¿Por qué el binario `oracle` tiene permisos `6751`? ¿Usa PostgreSQL setuid?

5. Explica la `umask` y calcula los permisos resultantes con `0022` y `0027`. ¿Respeta PostgreSQL la `umask` al crear archivos en su directorio de datos?

6. Enumera las comprobaciones de seguridad propias de PostgreSQL sobre la cuenta y los permisos.

7. Explica la autenticación `peer` paso a paso. ¿Por qué el UID no puede falsificarse? ¿Qué implica la línea `local all postgres peer`?

8. Explica los grupos administrativos de Oracle y el privilegio que otorga cada uno. ¿Por qué pertenecer al grupo `dba` equivale a tener `SYSDBA`? ¿Cómo se exige contraseña también en las conexiones locales?

9. Explica la diferencia entre control de acceso discrecional (DAC) y obligatorio (MAC). ¿Qué tipos de SELinux usa PostgreSQL? ¿Por qué un acceso debe ser permitido por ambos mecanismos?

---

## Sección práctica

**Ejercicio 1. Diagnosticar "Permission denied".** Indica la causa probable según el material y la solución:

a) PostgreSQL no arranca: `data directory "/var/lib/pgsql/17/data" has invalid permissions`.
b) PostgreSQL no arranca tras mover el directorio de datos a `/datos/pgsql`; los permisos tradicionales son correctos y `postgres` es el propietario.
c) Un tablespace en `/u03/ts_ventas` produce `could not open file ... Permission denied`.
d) `sqlplus / as sysdba` falla con `ORA-01031` para un DBA recién añadido al grupo `dba` que sigue en su sesión anterior.
e) Las conexiones locales a Oracle fallan con `ORA-12547` tras restaurar el `ORACLE_HOME` desde una copia.
f) Un archivo de 0644 dentro de `/home/oracle/scripts` (0700) no es legible por el usuario de monitoreo.
g) Archivos restaurados en otro servidor aparecen con un propietario numérico sin nombre.

**Ejercicio 2. Diseñar el acceso al servidor.** Un equipo de tres DBA, un operador de copias y un equipo de auditoría necesitan acceder a un servidor PostgreSQL de producción.

a) Diseña la regla de `sudo` para que los DBA puedan convertirse en `postgres` y gestionar el servicio sin ser `root`.
b) ¿Por qué nadie debe iniciar sesión directamente como `postgres` por SSH con contraseña?
c) El equipo de auditoría debe leer los registros de PostgreSQL sin entrar en el grupo `postgres`. ¿Qué mecanismo usarías?
d) El operador de copias necesita leer el directorio de datos con otra cuenta. ¿Qué opción de `initdb` lo permite y qué riesgo tiene?
e) ¿Qué riesgo implica que un DBA pueda convertirse en el usuario `postgres` del sistema operativo?

**Ejercicio 3. Separación de funciones en Oracle.** Diseña las cuentas y grupos para un servidor con Oracle, ASM y Data Guard, con equipos de DBA, copias, alta disponibilidad, claves de cifrado y almacenamiento.

a) Indica qué grupos asignarías a las cuentas `oracle` y `grid`.
b) Indica qué grupo y privilegio administrativo correspondería a cada equipo.
c) ¿Por qué los nombres de los grupos no pueden cambiarse libremente después de instalar?
d) ¿Qué scripts deben ejecutarse como `root` durante la instalación y qué hacen?
e) ¿Por qué la autenticación externa `OPS$` remota es un riesgo?

**Ejercicio 4. Archivos sensibles.** Indica el riesgo y los permisos recomendados de:

a) `server.key` de PostgreSQL.
b) `.pgpass` de una cuenta que ejecuta copias.
c) El archivo de contraseñas `orapwORCL`.
d) Una billetera de TDE.
e) Las copias de seguridad y las exportaciones.
f) Los registros del motor.

**Ejercicio 5. Copias y restauraciones.** Analiza:

a) Un directorio de datos de PostgreSQL se restaura como `root`. ¿Qué ocurre al arrancar?
b) ¿Qué opciones de `tar` o `rsync` conservan propietarios, permisos, ACL y etiquetas de SELinux?
c) Describe el orden en que el kernel decide un acceso: propietario, grupo, demás, ACL y SELinux. Si el UID coincide con el propietario y los permisos del grupo son más amplios, ¿cuáles se aplican?
d) ¿Por qué desactivar SELinux para resolver un problema de acceso es una mala práctica y qué debe hacerse en su lugar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Los nombres los traducen las bibliotecas a partir de los archivos de cuentas o LDAP. Con UID distintos, los archivos cambian de propietario efectivo o aparecen números sin nombre. |
| T2 | `sudo` registra quién ejecuta qué con comandos concretos; no se trabaja como root ni se accede remotamente como root. `su` pide la contraseña del destino; `sudo -iu`, la propia según las reglas. `visudo` comprueba la sintaxis para no quedar sin acceso. Conceder solo los comandos necesarios. |
| T3 | Archivo: leer, modificar, ejecutar. Directorio: listar, crear/borrar/renombrar, atravesar. Con `w` se modifica el directorio, no el archivo (salvo sticky). Se necesita `x` en cada directorio de la ruta. |
| T4 | setuid: UID del propietario. setgid: grupo del archivo, o herencia de grupo en directorios. sticky: solo el propietario borra (`/tmp`). `oracle` permite que cualquier usuario cree procesos servidor como `oracle`. PG no usa setuid y se niega a arrancar como root. |
| T5 | Resta permisos a 0666/0777: 0644/0755 y 0640/0750. PG fija los suyos: 0700/0600, o 0750/0640 con `-g`. |
| T6 | No arranca como root, rechaza un directorio de datos con permisos abiertos, exige `server.key` 0600 (o 0640 de root con grupo postgres), ignora `.pgpass` con permisos más abiertos que 0600. |
| T7 | Socket Unix, `SO_PEERCRED` (el kernel da el UID), traducción a nombre, línea de `pg_hba`, coincidencia o mapa de `pg_ident`. El UID lo aporta el kernel. Quien pueda ser `postgres` en el SO es superusuario de la base. |
| T8 | oinstall: inventario. dba: SYSDBA. oper: SYSOPER. backupdba: SYSBACKUP. dgdba: SYSDG. kmdba: SYSKM. racdba: SYSRAC. asmadmin: SYSASM. asmdba/asmoper. `/ as sysdba` sin contraseña para miembros del grupo. `SQLNET.AUTHENTICATION_SERVICES = (NONE)`. |
| T9 | DAC: decide el propietario. MAC: decide la política. `postgresql_t`, `postgresql_db_t`, `postgresql_log_t`, `postgresql_port_t`. El kernel evalúa permisos tradicionales y la política: cualquiera de los dos puede denegar. |
| P1 | a) Permisos más abiertos que 0700/0750: `chmod 0700`. b) Etiquetas de SELinux: `semanage fcontext` y `restorecon`. c) Propietario o etiqueta del directorio del tablespace. d) La sesión no recogió el grupo nuevo: volver a iniciar sesión. e) Setuid del binario `oracle` alterado. f) Falta `x` en el directorio: `namei -l`. g) UID/GID distintos entre servidores. |
| P2 | a) `%dbadmins ALL=(postgres) ALL` y `systemctl` del servicio con comandos concretos. b) Se pierde el registro de quién actuó: usar cuentas personales y `sudo -iu`. c) ACL (`setfacl`). d) `initdb -g`; todo el grupo puede leer todos los datos. e) Superusuario de la base por `peer`. |
| P3 | a) `oracle`: oinstall + dba, oper, backupdba, dgdba, kmdba, racdba, asmdba. `grid`: oinstall + asmadmin, asmdba, asmoper, racdba. b) DBA: SYSDBA; copias: SYSBACKUP; HA: SYSDG; claves: SYSKM; almacenamiento: SYSASM. c) Quedan registrados en `config.c` y exigen reenlazar. d) `orainstRoot.sh` (oraInst.loc, inventario) y `root.sh` (permisos, oratab, utilidades). e) Confía en la identidad del cliente remoto. |
| P4 | a) Suplantación o descifrado: 0600. b) Robo de credenciales: 0600. c) Ataque a las contraseñas de SYS: 0640 o más restrictivo. d) Robo de claves: 0600 en directorio restringido. e) Copia completa de los datos: acceso restringido y cifrado. f) Pueden contener datos o contraseñas: acceso restringido. |
| P5 | a) No arranca (propietario o permisos incorrectos): `chown`. b) `tar --xattrs --selinux --acls`, `rsync -aAX`. c) root → propietario (solo sus permisos) → grupo o ACL → demás → SELinux; se aplican los del propietario. d) Pierde la protección MAC; configurar las etiquetas o puertos. |
