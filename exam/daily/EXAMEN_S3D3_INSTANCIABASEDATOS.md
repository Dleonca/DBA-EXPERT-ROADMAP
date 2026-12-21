# Examen diario — Semana 3, Día 3: Instancia frente a base de datos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 3, Día 3: *Instancia vs. base de datos*), `FUNDAMENTALS/S3D3_INSTANCIA_BASEDATOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, en comparación conceptual.
- **Temas incluidos (nivel conceptual y comparativo):**
  - La definición general: la instancia es volátil (procesos y memoria) y la base de datos es persistente (archivos).
  - Por qué cada motor implementa la relación de forma distinta: Oracle 1:1, RAC N:1, multitenant; PostgreSQL 1 instancia ↔ 1 `PGDATA` ↔ N bases.
  - Composición de la instance y de la database en Oracle; instancia, cluster y base de datos en PostgreSQL.
  - Tabla de equivalencias conceptuales y sus límites.
  - Ciclo de estados de Oracle (SHUTDOWN, NOMOUNT, MOUNT, OPEN) frente al arranque directo de PostgreSQL.
  - Qué significa conectarse a "una base de datos" en cada motor.
  - SID frente a `DB_NAME`; OID y `pg_database`.
  - Instance recovery frente a media recovery y su equivalente conceptual en PostgreSQL.
  - Qué se replica en una standby: el contenido, no la instancia.
  - Lectura de los ejemplos ilustrativos (no se pide ejecutarlos).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procesos y memoria frente al sistema operativo → Semana 3, Día 4.
  - Comparación general de motores (licencias, HA, extensibilidad) → Semana 3, Día 5.
  - Clusters, `initdb` y `pg_ctl` en la práctica → Semana 14.
  - Creación de instancias Oracle y CDB/PDB en la práctica → Semana 18.
  - Startup y shutdown en la práctica (modos de shutdown) → Semana 19.
  - Control files y redo (administración) → Semana 20.
  - Recuperación de medios, PITR y RMAN → Semanas 41 a 43.
  - Replicación física y Data Guard → Semanas 44 y 47.
  - RAC, Clusterware y Cache Fusion → Semana 49.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica la distinción general entre **instancia** y **base de datos** válida para cualquier RDBMS. ¿Qué significa la frase "la base de datos es el archivo; la instancia es el programa que lo tiene abierto"?

2. ¿Qué tres fenómenos operativos explica esta distinción, según el material? Explica cada uno brevemente.

3. Compara la relación instancia–datos en Oracle clásico, en Oracle RAC y en PostgreSQL. ¿Por qué PostgreSQL no tiene un equivalente nativo a RAC y cómo resuelve la alta disponibilidad?

4. En PostgreSQL, ¿qué es el cluster de bases de datos y qué relación tiene con `PGDATA`? ¿Por qué existe una advertencia terminológica sobre la palabra *cluster*?

5. ¿Por qué el ciclo NOMOUNT → MOUNT → OPEN de Oracle es una prueba concreta de que instancia y base de datos son entidades separadas? ¿Por qué PostgreSQL no tiene un estado equivalente a NOMOUNT?

6. Explica la diferencia entre **SID** y **DB_NAME** en Oracle. ¿Qué ocurre con ambos en una configuración RAC?

7. Diferencia **instance recovery** y **media recovery**. ¿Cuál requiere backups e intervención del DBA? Describe el equivalente conceptual de cada una en PostgreSQL.

8. En una base standby (Data Guard o replicación física de PostgreSQL), ¿se replica la instancia o la base de datos? Justifícalo.

9. El material advierte que la tabla de equivalencias no debe leerse como una afirmación de identidad. Explica por qué es incorrecto llamar a `PGDATA` "el control file" o decir que el redo es "igual" al WAL.

---

## Sección práctica

**Ejercicio 1. Instancia o base de datos.** Para cada elemento, indica si pertenece a la *instancia* o a la *base de datos* (o al cluster, en PostgreSQL), y en qué motor:

a) SGA
b) Control file
c) `shared_buffers`
d) Subdirectorio `base/16384/`
e) Procesos background (DBWn, LGWR)
f) Online redo log files
g) Proceso backend de una sesión
h) Segmentos en `pg_wal/`
i) PGA
j) Data files

**Ejercicio 2. Interpretar estados.** Explica qué puede y qué no puede hacerse en cada situación de Oracle, y por qué:

a) La instancia está en NOMOUNT y el DBA consulta la ubicación de los data files.
b) El DBA necesita cambiar la base de datos a modo ARCHIVELOG.
c) La instancia está en MOUNT y un usuario de aplicación intenta conectarse para consultar tablas.
d) Un error aparece justo al pasar de MOUNT a OPEN. ¿Por qué importa saber en qué estado ocurrió?

Explica también qué ocurre en PostgreSQL desde `pg_ctl start -D ...` hasta que el servidor acepta conexiones, si el apagado anterior no fue limpio.

**Ejercicio 3. Diagnóstico de incidentes.** Clasifica cada incidente como *falla de instancia* o *falla de base de datos*, y describe el tipo de recuperación en ambos motores:

a) Corte de energía en el servidor; los discos están intactos.
b) Un disco con un data file (o con parte de `PGDATA`) se daña de forma irreparable.
c) El sistema operativo mata el proceso principal del motor por falta de memoria.
d) Un administrador borra por error un archivo de datos.

**Ejercicio 4. Aprovisionamiento.** Un equipo pide "crear una nueva base de datos" para la aplicación de reportes. Describe qué implica la petición en:

a) Oracle clásico (non-CDB).
b) Oracle multitenant.
c) PostgreSQL, con un cluster ya en ejecución.
d) Explica por qué la configuración de memoria debe planearse para la carga combinada en los casos b) y c).

**Ejercicio 5. Conexiones y contexto.** Analiza cada situación:

a) Un desarrollador conectado a la base `ventas` de PostgreSQL intenta pasar a la base `analitica` con un comando como `USE analitica`.
b) Un DBA ejecuta una consulta sobre `pg_database` desde la base `postgres` y ve también las bases `ventas` y `analitica`. ¿Qué demuestra eso?
c) En Oracle multitenant, una aplicación se conecta con éxito pero no encuentra sus tablas.
d) Un equipo asume que "siempre hay una instancia por base de datos". Refuta la afirmación con un ejemplo de cada motor.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Instancia = procesos y memoria, volátil, desaparece al detener el servidor. Base de datos = archivos persistentes. Detener el servidor no destruye los datos: solo los deja inaccesibles. |
| T2 | Servidor activo con la base aún no accesible; detener sin dañar los archivos; distinguir una falla de instancia de una falla de base de datos. |
| T3 | Oracle 1:1, RAC N:1 con almacenamiento compartido, PostgreSQL 1:1:N. Dos instancias no pueden abrir el mismo `PGDATA` para escritura; la alta disponibilidad se hace con replicación de instancias completas. |
| T4 | Conjunto de bases administradas por una instancia en un único `PGDATA` inicializado con `initdb`. No significa un clúster de alta disponibilidad. |
| T5 | En NOMOUNT la instancia existe sin base asociada; en MOUNT se lee el control file; en OPEN se toma el control de los archivos. En PostgreSQL la instancia queda ligada a su `PGDATA` desde el inicio. |
| T6 | SID = instancia en el sistema operativo; `DB_NAME` = base, guardado en el control file y en las cabeceras. En RAC hay un SID por nodo y un mismo `DB_NAME`. |
| T7 | Instance recovery: automática, con online redo, roll forward y roll back. Media recovery: archivos dañados, restaurar backup y aplicar redo, iniciada por el DBA. PostgreSQL: recuperación automática con WAL frente a restauración de backup más WAL (PITR). |
| T8 | Se replica el contenido mediante redo o WAL. Las instancias son independientes. |
| T9 | Solo cumplen propósitos análogos: formato, administración y comandos son propios de cada motor. La información de control de PostgreSQL está repartida (`PG_VERSION`, `global/`, configuración). |
| P1 | a) Instancia (Oracle). b) Base (Oracle). c) Instancia (PG). d) Cluster/base (PG). e) Instancia (Oracle). f) Base (Oracle). g) Instancia (PG). h) Cluster (PG). i) Instancia (Oracle). j) Base (Oracle). |
| P2a | No: el control file aún no se ha leído. |
| P2b | Se hace en MOUNT. |
| P2c | No: los data files no están abiertos. |
| P2d | El estado indica qué componente falló (por ejemplo, data files o redo, o recuperación). Para PostgreSQL: lee la configuración, crea la memoria compartida, recupera con WAL y acepta conexiones a todas las bases. |
| P3 | a) y c): falla de instancia, con recuperación automática (redo o WAL). b) y d): falla de base de datos, media recovery: restaurar backup y aplicar redo o WAL. |
| P4 | a) Instancia y base completas. b) Una nueva PDB en una CDB existente. c) `CREATE DATABASE` sin crear una instancia nueva. d) La memoria es propiedad de la instancia y se comparte entre las PDB o bases que administra. |
| P5 | a) No existe; hay que abrir una nueva conexión indicando `dbname`. b) Relación 1 instancia : N bases. c) Servicio o contenedor equivocado; verificar el service name y la PDB. d) RAC (N:1) y PostgreSQL (1:N). |
