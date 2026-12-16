# Actividad práctica — Semana 18, Día 5: CDB y PDB

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S18D5_CDB_PDB.md`).

1. **Diseñar la consolidación.** Una empresa quiere consolidar 12 bases Oracle en CDB: 3 críticas de producción, 5 de producción no críticas y 4 de pruebas. Diseña cuántas CDB crearías y qué PDB irían en cada una, considerando el aislamiento, el parcheo (todas las PDB de una CDB comparten el software), la gestión de recursos, las copias y la alta disponibilidad, y las licencias (cuántas PDB permite cada edición sin la opción Multitenant). Justifica tu diseño.

2. **Usuarios y privilegios comunes y locales.** Para cada cuenta, decide si debe ser común (creada en la raíz, con el prefijo correspondiente) o local (en una PDB) y justifica:
   - a) El DBA que administra todas las PDB.
   - b) El usuario de la aplicación de ventas.
   - c) La cuenta de monitoreo que lee vistas de rendimiento de todos los contenedores.
   - d) Un analista que solo consulta la PDB de reportes.

   Explica qué significa conceder un privilegio de forma común o local y cómo se conectaría la aplicación a su PDB mediante un servicio propio.

3. **Ciclo de vida de una PDB.** Describe cómo harías cada operación y qué precondiciones tiene: (a) crear una PDB desde la semilla y hacer que se abra automáticamente al reiniciar la CDB; (b) clonar en caliente una PDB de producción para pruebas y mantener un clon actualizable; (c) desconectar una PDB de una CDB en 19c y conectarla en otra CDB, comprobando antes la compatibilidad; (d) recuperar una sola PDB a un punto en el tiempo. Indica qué papel tiene el *undo* local en estas operaciones.

4. **Recursos, seguridad y comparación.** Analiza y propone acción:
   - a) Una PDB de pruebas consume toda la CPU y afecta a la PDB crítica: diseña un plan de recursos de la CDB con participaciones y límites.
   - b) Hay que impedir que los administradores de una PDB accedan al sistema operativo o a otras PDB: explica qué aportan los perfiles de bloqueo (*lockdown profiles*).
   - c) Compara el modelo multitenant de Oracle con varios clústeres o varias bases en un clúster de PostgreSQL en cuanto a aislamiento, memoria compartida, parcheo y operación.
