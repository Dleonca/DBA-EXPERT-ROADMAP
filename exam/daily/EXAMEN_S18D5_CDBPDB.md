# Examen diario — Semana 18, Día 5: CDB y PDB

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 18, Día 5: *CDB y PDB*), `FUNDAMENTALS/S18D5_CDB_PDB.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de arquitectura y operación):**
  - Contenedores (`CDB$ROOT`, `PDB$SEED`, PDB, raíz de aplicación) y qué es propio de cada uno.
  - Diccionario en una CDB (enlaces de metadatos y de datos).
  - Usuarios, roles y privilegios comunes y locales (`C##`, `CONTAINER = ALL/CURRENT`, `PDB_DBA`).
  - Conexión a una PDB (servicios, `SET CONTAINER`, `ORACLE_PDB_SID`); modos de apertura y `SAVE STATE`.
  - *Undo* local y compartido; parámetros por PDB.
  - Ciclo de vida de una PDB (crear, clonar en caliente, remota, actualizable, instantánea, desconectar, conectar, reubicar, eliminar, proxy).
  - Contenedores de aplicación; gestión de recursos entre PDB; aislamiento y seguridad (*lockdown profiles*, `PATH_PREFIX`).
  - Copias, PDB PITR, *flashback* de PDB, Data Guard y RAC; parcheo y actualización desconectando; licencias.
  - Creación desde la semilla, clonación en caliente y desconexión/conexión por dentro.
  - Vistas de una CDB; diseño de la consolidación; comparación con los clústeres de PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SQL\*Plus, parámetros y arranque de la instancia → Semana 19.
  - Tablespaces y undo en administración → Semana 20; usuarios, roles, perfiles y auditoría → Semana 21.
  - Resource Manager en profundidad → Semana 34.
  - RMAN y PITR en práctica → Semanas 42 y 43; Data Guard → Semanas 47 y 48; RAC → Semana 49.
  - Migraciones y AutoUpgrade → Semana 64; TDE → Semanas 65 y 72.

---

## Sección teórica

1. Describe los contenedores de una CDB y su `CON_ID`. ¿Qué tiene cada contenedor propio y qué comparte toda la CDB?

2. Explica los enlaces de metadatos y de datos del diccionario. ¿Por qué permiten desconectar y conectar una PDB?

3. Distingue usuarios y roles comunes y locales y los privilegios concedidos con `CONTAINER = ALL` y `CURRENT`. ¿Para qué deben usarse los usuarios comunes?

4. ¿Cómo debe conectarse una aplicación a su PDB? ¿Qué permite `ALTER SESSION SET CONTAINER` y qué aporta `ORACLE_PDB_SID`?

5. Explica los modos de apertura de una PDB. ¿Qué ocurre al arrancar la CDB y qué hace `SAVE STATE`?

6. Compara el *undo* local y el compartido. ¿Qué funcionalidades requieren *undo* local?

7. ¿Qué parámetros pueden fijarse por PDB, dónde se guardan y qué ocurre si una PDB no fija un parámetro?

8. Describe los mecanismos de gestión de recursos y de aislamiento entre PDB. ¿Qué es el problema del vecino ruidoso?

9. Explica el impacto de multitenant en copias, recuperación, Data Guard y parcheo. ¿Qué es la actualización desconectando?

---

## Sección práctica

**Ejercicio 1. Consolidación.** Se van a consolidar cinco aplicaciones en CDB.

a) ¿Qué criterios usarías para decidir qué aplicaciones comparten CDB?
b) ¿Qué implicaciones de licencia hay en 19c y cómo evitarías superarlas sin querer?
c) ¿Qué gestión de recursos configurarías desde el principio?
d) ¿Cómo diseñarías los usuarios (comunes y locales) y los servicios?
e) ¿Qué perfiles de bloqueo y restricciones aplicarías a las PDB?
f) ¿Qué riesgo añade que una caída de la CDB afecte a todas las PDB y cómo lo tendrías en cuenta?

**Ejercicio 2. Ciclo de vida.** Elige la operación adecuada y justifícala:

a) Crear un entorno de pruebas a partir de la PDB de producción sin detenerla.
b) Disponer de una copia de solo lectura para informes que se refresca cada noche.
c) Crear diez entornos de desarrollo con muy poco espacio.
d) Mover una PDB a otra CDB con una interrupción mínima.
e) Actualizar una sola aplicación a una versión nueva sin actualizar las demás.
f) Dar transparencia de ubicación a una PDB remota.

**Ejercicio 3. Recuperación y diagnóstico.** Analiza:

a) Un error lógico borró datos en una PDB hace una hora. ¿Qué opciones tienes sin afectar a las demás?
b) Al conectar una PDB, queda en `RESTRICTED`. ¿Qué vista consultas y qué haces?
c) Tras reiniciar la CDB, las PDB quedan en `MOUNTED`. ¿Por qué y cómo lo evitas?
d) Un usuario común `C##MONITOR` no puede entrar en una PDB. ¿Por qué?
e) Tras parchear el *home*, una PDB cerrada durante `datapatch` muestra violaciones al abrirse. ¿Qué ocurre?
f) Una PDB consume toda la CPU y degrada a las demás. ¿Qué configurarías?

**Ejercicio 4. Funcionamiento interno.** Describe:

a) La creación de una PDB desde la semilla.
b) La clonación en caliente y el papel del *redo* y del *undo* local.
c) La desconexión y conexión, incluida la comprobación de compatibilidad.
d) La diferencia entre un manifiesto `.xml` y un archivo `.pdb`.
e) Las opciones `NOCOPY`, `COPY` y `MOVE` al conectar.

**Ejercicio 5. Vistas y comparación.** Analiza:

a) Compara el ámbito de las vistas `DBA_*`, `CDB_*` y `V$*` en la raíz y en una PDB.
b) ¿Qué vistas muestran los contenedores, su estado, las violaciones y los estados guardados?
c) ¿Cómo sabe una sesión en qué contenedor está?
d) Compara multitenant con los clústeres de PostgreSQL en movilidad, recuperación por unidad, usuarios y límites de recursos.
e) ¿Por qué la analogía "PDB = base de datos de PostgreSQL" es incompleta?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | CDB (0), CDB$ROOT (1: metadatos comunes y usuarios comunes, sin datos de aplicación), PDB$SEED (2), PDB (3+), raíz de aplicación. Cada uno con su SYSTEM/SYSAUX (y undo local); control files y redo son de la CDB. |
| T2 | Los metadatos de Oracle están en la raíz y las PDB tienen enlaces; algunos objetos comparten también los datos. La PDB solo contiene sus objetos propios: es portátil. |
| T3 | Comunes (C##, en todos los contenedores) y locales (en una PDB); privilegios en todos los contenedores o solo en el actual. Los comunes son para administrar la CDB (DBA, monitoreo); las aplicaciones, locales. |
| T4 | Mediante un servicio de su PDB (nunca la raíz ni el SID). SET CONTAINER: un usuario común cambia de contenedor. ORACLE_PDB_SID: conexión local directa a una PDB (19c+). |
| T5 | MOUNTED, READ WRITE, READ ONLY, MIGRATE, RESTRICTED. Al arrancar quedan en MOUNTED salvo SAVE STATE (o servicios en RAC/Restart). |
| T6 | Compartido: uno en la raíz; local: uno por PDB (por defecto desde 12.2). Clon en caliente, reubicación, clones actualizables y PITR más flexible. |
| T7 | Los de ISPDB_MODIFIABLE (OPEN_CURSORS, SGA_TARGET…); en PDB_SPFILE$; heredan de la raíz; viajan con la PDB. |
| T8 | Plan de la CDB (SHARES, UTILIZATION_LIMIT), perfiles, memoria, E/S, CPU_COUNT y sesiones por PDB; lockdown profiles, PATH_PREFIX, PDB_OS_CREDENTIAL, TDE por PDB. Vecino ruidoso: una PDB degrada a las demás. |
| T9 | RMAN de la CDB o por PDB; PDB PITR y flashback de PDB; Data Guard de toda la CDB; datapatch en cada contenedor. Desconectar, conectar en una CDB nueva y actualizar solo esa PDB. |
| P1 | a) Versión y parches, disponibilidad (DG es de la CDB), ventanas y rendimiento compatibles. b) Hasta 3 PDB de usuario sin la opción Multitenant: MAX_PDBS. c) Plan de la CDB y límites de memoria por PDB. d) Locales para las aplicaciones, comunes con privilegios mínimos para los administradores; un servicio por aplicación o tipo de carga. e) Lockdown (ALTER SYSTEM, red, SO), PATH_PREFIX, CREATE_FILE_DEST. f) Impacto conjunto: agrupar por requisitos de disponibilidad y limitar el número. |
| P2 | a) Clon en caliente (undo local). b) Clon actualizable. c) Copias instantáneas (snapshot copy). d) Relocate. e) Desconectar y actualizar en una CDB nueva. f) Proxy PDB. |
| P3 | a) Flashback de la PDB o PDB PITR. b) PDB_PLUG_IN_VIOLATIONS: resolver parches, opciones y parámetros. c) Sin SAVE STATE: guardar el estado o usar servicios. d) Le falta CREATE SESSION/SET CONTAINER en esa PDB. e) datapatch quedó pendiente: ejecutarlo para esa PDB. f) SHARES/UTILIZATION_LIMIT y CPU_COUNT por PDB. |
| P4 | a) Copia los datafiles de la semilla, registra CON_ID/DBID/GUID, crea el admin con PDB_DBA, queda MOUNTED y al abrir registra el servicio. b) Copia difusa con el origen abierto, aplica el redo de la copia y revierte con el undo local las transacciones en curso. c) Cerrar y UNPLUG con manifiesto → CHECK_PLUG_COMPATIBILITY → CREATE … USING → abrir (datapatch o actualización). d) .xml: manifiesto (los archivos aparte); .pdb: comprimido con manifiesto y datafiles. e) Usar los archivos en su sitio, copiarlos o moverlos. |
| P5 | a) DBA_*: contenedor actual; CDB_*: todos con CON_ID desde la raíz; V$: toda la CDB en la raíz y filtrada en una PDB. b) V$CONTAINERS, V$PDBS, DBA/CDB_PDBS, PDB_PLUG_IN_VIOLATIONS, DBA_PDB_SAVED_STATES. c) SYS_CONTEXT('USERENV','CON_NAME'/'CON_ID'). d) Oracle: movilidad física, PITR por PDB, usuarios comunes y locales, límites de memoria/CPU/E/S; PG: volcado o replicación lógica, restaurar el clúster, roles globales, límites de conexión. e) Las bases de PG no tienen independencia operativa (recuperación, movilidad, usuarios locales). |
