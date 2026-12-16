# Actividad práctica — Semana 18, Día 2: SGA y PGA

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S18D2_SGA_PGA.md`).

1. **Elegir el modo de gestión de la memoria.** Compara la gestión automática de memoria (AMM), la gestión automática de la memoria compartida (ASMM) y la gestión manual en cuanto a qué parámetros se fijan, qué automatiza Oracle y su compatibilidad con las páginas enormes de Linux. Para un servidor dedicado de 256 GB con una CDB de producción, decide el modo de gestión, el tamaño de la SGA y de la PGA (objetivo y límite) y cuántas páginas enormes reservarías. Justifica cada valor.

2. **Componentes de la SGA.** Para cada síntoma, indica qué componente de la SGA o de la PGA está implicado, cómo lo confirmarías con las vistas o los asesores del material y qué harías:
   - a) `ORA-04031`: no se puede asignar memoria compartida.
   - b) Muchas lecturas físicas de la misma tabla pequeña muy consultada.
   - c) Las ordenaciones de un informe se resuelven en disco en varias pasadas.
   - d) Muchas sesiones esperan para escribir en el *log buffer*.
   - e) La aplicación usa literales en lugar de variables de enlace y la *shared pool* se fragmenta.

3. **Lectura de un bloque y análisis de una sentencia.** Describe paso a paso qué ocurre en la memoria cuando una sesión ejecuta por primera vez una consulta que lee un bloque que no está en la *buffer cache*: análisis en la *shared pool* (análisis completo o parcial), asignación en la PGA, lectura del bloque y su colocación en la *buffer cache*. Explica qué cambia la segunda vez que se ejecuta la misma consulta con otro valor en una variable de enlace.

4. **Memoria en una CDB y comparación con PostgreSQL.** Una CDB aloja una PDB crítica y tres PDB de pruebas que a veces consumen toda la memoria. Explica cómo limitarías la memoria por PDB con los parámetros del material y qué efecto tienen. Después construye una tabla que compare la memoria de Oracle con la de PostgreSQL (SGA frente a `shared_buffers`, PGA frente a `work_mem`, uso de la caché del sistema operativo, límites globales de memoria de trabajo).
