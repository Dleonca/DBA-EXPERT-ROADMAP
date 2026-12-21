# Examen diario — Semana 18, Día 1: Instalación y creación de instancias

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 18, Día 1: *Instalación y creación de instancias*), `FUNDAMENTALS/S18D1_INSTALACION_INSTANCIAS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de planificación e instalación):**
  - Modelo de versiones (versiones por año, soporte prolongado, RU, MRP, parches puntuales, CPU).
  - Arquitectura OFA (`ORACLE_BASE`, `ORACLE_HOME`, inventario central, ADR, FRA).
  - Grupos del SO y separación de funciones (`SYSDBA`, `SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`).
  - Requisitos previos (paquete de preinstalación, kernel, límites, páginas enormes) y métodos de instalación (imagen ZIP, silenciosa, `-applyRU`, *gold image*, RPM, Free).
  - *Homes* de solo lectura; parcheo (OPatch, `datapatch`, en el sitio y fuera del sitio).
  - Identidad de una base y una instancia (`DB_NAME`, `DB_UNIQUE_NAME`, `DBID`, `ORACLE_SID`, servicios).
  - Decisiones irreversibles o costosas (juego de caracteres, tamaño de bloque, multitenant).
  - Creación con DBCA y manual con `CREATE DATABASE`; archivos resultantes (`oratab`, archivo de contraseñas); arranque automático.
  - Qué hace el instalador; `CREATE DATABASE` por dentro; autenticación administrativa.
  - Estándar de instalación; tareas posteriores; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SGA y PGA → Semana 18, Día 2; procesos → Semana 18, Día 3; archivos físicos → Semana 18, Día 4; CDB y PDB → Semana 18, Día 5.
  - SQL\*Plus, parámetros, SPFILE/PFILE, arranque y parada, alert log → Semana 19.
  - Tablespaces, datafiles, control files, redo y undo → Semana 20; usuarios, perfiles y auditoría → Semana 21.
  - ASM → Semana 34; RMAN → Semana 42; Data Guard → Semana 47; RAC → Semana 49.
  - Ansible → Semana 56; contenedores → Semana 57; migraciones y AutoUpgrade → Semana 64.

---

## Sección teórica

1. Explica el modelo de versiones de Oracle: versiones de soporte prolongado, RU y parches puntuales. ¿Qué expresa `19.25.0.0.0`? ¿Qué política de versiones suele adoptar una organización?

2. Explica la arquitectura OFA: `ORACLE_BASE`, `ORACLE_HOME`, inventario central, ADR y FRA. ¿Qué ventajas tiene seguirla?

3. Explica los grupos del sistema operativo y los privilegios administrativos asociados. ¿Por qué pertenecer al grupo `dba` equivale a ser `SYSDBA`?

4. ¿Qué hace el paquete `oracle-database-preinstall`? ¿Por qué no deben ignorarse las verificaciones de requisitos del instalador?

5. Compara la instalación desde la imagen ZIP, la silenciosa con archivo de respuestas, `-applyRU` y la *gold image* propia. ¿Qué scripts se ejecutan como `root` después?

6. ¿Qué es un *home* de solo lectura? ¿Dónde quedan el SPFILE y la configuración de red? ¿Qué ventaja e inconveniente tiene?

7. Explica OPatch y `datapatch`. Compara el parcheo en el sitio y fuera del sitio en tiempo de parada y vuelta atrás.

8. Distingue `DB_NAME`, `DB_UNIQUE_NAME`, `DBID`, `ORACLE_SID`, `INSTANCE_NAME` y los servicios.

9. ¿Qué decisiones de la creación son irreversibles o costosas? ¿Por qué se recomienda `AL32UTF8` y por qué las bases nuevas deben ser CDB?

---

## Sección práctica

**Ejercicio 1. Planificación.** Una organización va a instalar Oracle 19c en Oracle Linux para una base de producción que tendrá Data Guard.

a) Propón las rutas OFA para el *home*, el inventario, los datos y la FRA.
b) ¿Qué grupos del SO crearías y quién pertenecería a cada uno?
c) ¿Qué preparación del SO harías (paquete, kernel, límites, páginas enormes, THP)?
d) ¿Qué método de instalación usarías para dejar el *home* ya parcheado y estandarizado?
e) Enumera las decisiones de creación de la base del estándar (CDB, juego de caracteres, bloque, archivado, logging).
f) ¿Qué tareas posteriores a la creación son imprescindibles antes de entrar en producción?

**Ejercicio 2. Parcheo trimestral.** Hay que aplicar la RU de este trimestre a tres bases que comparten un *home*.

a) Describe el parcheo en el sitio y su impacto.
b) Describe el parcheo fuera del sitio, qué archivos hay que llevar al nuevo *home* y qué hay que actualizar.
c) ¿Qué paso es obligatorio tras abrir cada base con el *home* parcheado?
d) ¿Cómo comprobarías el nivel de parche del *home* y de la base?
e) ¿Por qué hay que actualizar OPatch antes?
f) ¿Cómo sería la vuelta atrás en cada modalidad?

**Ejercicio 3. Creación de la base.** Analiza:

a) Compara las plantillas de DBCA con archivos preconstruidos y la *Custom Database*.
b) Describe los pasos de una creación manual con `CREATE DATABASE`.
c) ¿Qué puede hacer la instancia en `NOMOUNT` y por qué la creación empieza ahí?
d) ¿Qué crea `CREATE DATABASE` y qué completan los scripts posteriores? ¿Para qué sirve `catcon.pl`?
e) ¿Qué ventaja tiene que DBCA genere los scripts equivalentes?

**Ejercicio 4. Autenticación administrativa y archivos.** Analiza:

a) ¿Cómo se autentica `sqlplus / as sysdba` y cómo `sqlplus sys@ORCL as sysdba`?
b) ¿Qué ocurre con una conexión remota `SYSDBA` sin archivo de contraseñas?
c) ¿Qué contiene el archivo de contraseñas y cómo se consulta? ¿Qué cambió en el formato 12.2?
d) ¿Qué contiene `/etc/oratab` y para qué sirve?
e) Compara `dbstart`/`dbshut` con Oracle Restart para el arranque automático.

**Ejercicio 5. Diagnóstico y comparación.** Analiza:

a) Tras un parcheo fuera del sitio, una base arranca pero `DBA_REGISTRY_SQLPATCH` no muestra la nueva RU. ¿Qué falta?
b) Un administrador no encuentra el SPFILE en `$ORACLE_HOME/dbs`. ¿Por qué puede ocurrir?
c) Se creó una base con un juego de caracteres de un solo byte y ahora hay que almacenar textos en varios idiomas. ¿Qué opciones hay?
d) Compara la instalación, creación y parcheo de Oracle con los de PostgreSQL.
e) ¿Por qué la autenticación por el SO de Oracle se parece a `peer` de PostgreSQL y qué implica para la seguridad?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Versiones anuales, algunas de soporte prolongado (19c, 23ai); RU trimestrales acumulativas; parches puntuales y CPU. 19.25 = RU 25 de 19c. Estandarizar una LTR, aplicar la RU reciente o la anterior y planificar la siguiente versión. |
| T2 | Base de los archivos, binarios de una instalación, registro de los homes (/etc/oraInst.loc), diagnóstico, área de recuperación. Convivencia de versiones, trabajo de otros DBA y herramientas. |
| T3 | dba→SYSDBA, oper→SYSOPER, backupdba, dgdba, kmdba, racdba, asm*. Los miembros se conectan localmente sin contraseña (autenticación del SO). |
| T4 | Instala dependencias, crea el usuario y los grupos, fija kernel y límites. Ignorar las verificaciones genera problemas posteriores. |
| T5 | ZIP: descomprimir en el home y runInstaller; silent: desatendida; -applyRU: home ya parcheado; gold image: home parcheado para replicar. orainstRoot.sh y root.sh. |
| T6 | Los archivos escritos van fuera del home: ORACLE_BASE_CONFIG/dbs (SPFILE, orapw) y ORACLE_BASE_HOME (network/admin). Permite cambiar de home sin mover configuraciones; las rutas clásicas cambian. |
| T7 | OPatch parchea el home; datapatch aplica los cambios SQL en la base (cada contenedor). En el sitio: parada larga; fuera del sitio: home nuevo, parada breve por base y vuelta atrás volviendo al home anterior. |
| T8 | Nombre (8 caracteres), nombre único (primario vs standby), número interno (RMAN), identificador de instancia en el servidor (SPFILE y procesos), nombre de instancia (RAC), nombres de conexión de los clientes. |
| T9 | Juego de caracteres, bloque, multitenant, DB_NAME, almacenamiento. AL32UTF8 representa todo Unicode; la no-CDB está obsoleta en 19c y sin soporte desde 21c. |
| P1 | a) /u01/app/oracle/product/19.0.0/dbhome_1, /u01/app/oraInventory, /u02/oradata o +DATA, /u03/fra o +FRA. b) oinstall, dba, oper, backupdba, dgdba, kmdba con separación por funciones. c) Paquete preinstall, kernel, límites (memlock), nr_hugepages, THP desactivado. d) -applyRU o gold image con archivo de respuestas. e) CDB, AL32UTF8, 8 kB, ARCHIVELOG, FORCE LOGGING, FRA, redo y control multiplexados. f) datapatch/utlrp, multiplexar, RMAN y primera copia completa, listener/TLS, seguridad, arranque automático, monitoreo. |
| P2 | a) Detener las tres, opatch apply, arrancar y datapatch: parada larga de todas. b) Home nuevo parcheado; copiar SPFILE, orapw y archivos de red; actualizar oratab/servicios; arrancar cada base desde él. c) datapatch. d) opatch lspatches/lsinventory; DBA_REGISTRY_SQLPATCH. e) Las RU exigen versiones recientes de OPatch. f) En el sitio: rollback del parche (y datapatch); fuera: volver al home anterior (y datapatch -rollback). |
| P3 | a) Preconstruidas: rápidas (se restauran y adaptan); Custom: desde cero (más control y más tiempo). b) Entorno → pfile y orapwd → NOMOUNT → CREATE DATABASE → catalog/catproc con catcon.pl → SPFILE → datapatch/utlrp. c) Tiene memoria y procesos, sin control files: puede crear la base. d) Control files, redo, SYSTEM/SYSAUX/undo/temp, diccionario base, SYS/SYSTEM, DBID, CDB$ROOT/PDB$SEED; los scripts crean vistas y paquetes; catcon.pl los ejecuta en todos los contenedores. e) Revisarlos y automatizarlos. |
| P4 | a) Grupo OSDBA del SO (sin contraseña); archivo de contraseñas (REMOTE_LOGIN_PASSWORDFILE). b) No permitida. c) Usuarios con privilegios administrativos (V$PWFILE_USERS); el formato 12.2 impone complejidad. d) SID:HOME:Y/N: qué home usa cada instancia y si arranca con dbstart. e) Scripts integrados en systemd frente a recursos gestionados con srvctl, orden y reinicio automático. |
| P5 | a) Falta ejecutar datapatch. b) Home de solo lectura (ORACLE_BASE_CONFIG/dbs) o SPFILE en ASM. c) Migración con DMU o volcado y recarga en una base AL32UTF8. d) Home/base frente a instalación/clúster; DBCA/CREATE DATABASE frente a initdb; RU + OPatch + datapatch frente a menores; oraInventory frente al gestor de paquetes; licencia. e) Ambos confían en la identidad del SO: proteger las cuentas y grupos del SO. |
