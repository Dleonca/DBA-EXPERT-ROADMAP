# Actividad práctica — Semana 3, Día 3: Instancia frente a base de datos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S3D3_INSTANCIA_BASEDATOS.md`).

1. **¿Instancia o base de datos?** Clasifica cada elemento como parte de la instancia o de la base de datos (en Oracle) o del cluster de datos (en PostgreSQL), y justifica en una línea: SGA, data files, proceso postmaster, directorio `PGDATA`, control file, `shared_buffers`, online redo logs, procesos backend, segmentos de WAL en `pg_wal`, PGA, SID, archivos de configuración del cluster.

2. **Topologías.** Representa en Markdown, con un diagrama sencillo de cajas, cada una de estas configuraciones e indica cuántas instancias y cuántas bases de datos (o clusters) hay en cada una:
   - a) Un servidor PostgreSQL con las bases de datos `ventas`, `rrhh` y `contabilidad`.
   - b) Una base de datos Oracle clásica (no multitenant).
   - c) Una base de datos Oracle con RAC de dos nodos.
   - d) Una CDB de Oracle con tres PDB.
   - e) Un servidor PostgreSQL primario y su servidor standby con replicación física.

   Después explica qué configuración usarías en cada motor si una empresa quiere aislar tres aplicaciones en bases de datos separadas compartiendo un mismo servidor, y qué comparten y qué no en cada caso.

3. **¿Qué tipo de recuperación?** Para cada incidente, decide si se trata de un caso equivalente a *instance recovery* o a *media recovery*, indica si se resuelve de forma automática o requiere que el DBA actúe con backups, y explica qué mecanismo de registro de cambios se utiliza en Oracle y en PostgreSQL.
   - a) Un corte de energía apaga el servidor durante una carga de datos; los discos no sufren daños.
   - b) Un administrador borra por error un archivo dentro de `PGDATA`.
   - c) El sistema operativo mata el proceso principal de la instancia Oracle por falta de memoria.
   - d) Falla la controladora de disco y se corrompen varios data files.

4. **Errores de conexión e identificación.** Una aplicación debe conectarse a la base de datos `inventario`, que vive en un servidor PostgreSQL en el que también existen otras bases de datos, y a una PDB Oracle llamada `INVPDB` dentro de una CDB. Explica qué datos necesita indicar la aplicación para llegar a la base de datos correcta en cada motor y qué ocurre en cada uno, según el material, al conectarse a "una base de datos". Después explica por qué afirmar que "la standby es una segunda instancia de la misma instancia" es incorrecto.
