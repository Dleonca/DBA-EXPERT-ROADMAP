# Actividad práctica — Semana 19, Día 2: Parámetros

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S19D2_PARAMETROS.md`).

1. **Estáticos o dinámicos y con qué alcance.** Para cada cambio, indica si el parámetro es estático o dinámico, qué cláusula `SCOPE` usarías (`MEMORY`, `SPFILE`, `BOTH`), si se puede cambiar a nivel de sesión o de PDB, y cuándo tendría efecto:
   - a) Aumentar `SGA_TARGET` dentro de `SGA_MAX_SIZE`.
   - b) Aumentar `PROCESSES`.
   - c) Cambiar `OPTIMIZER_MODE` solo para una sesión de informes.
   - d) Fijar `UNDO_RETENTION`.
   - e) Cambiar `SGA_MAX_SIZE`.

   Explica la diferencia entre `ALTER SYSTEM ... DEFERRED` y un cambio inmediato.

2. **¿Por qué este parámetro tiene este valor?** En una instancia, el valor de un parámetro en `V$PARAMETER` no coincide con el de `V$SPPARAMETER`. Explica qué significa, qué vistas usarías para ver el valor en memoria, en el SPFILE, por sesión y por PDB, y cómo determina Oracle el valor de un parámetro al arrancar. Describe cómo dejarías registrado el motivo de cada cambio (cláusula `COMMENT`) y dónde queda constancia en el registro de alertas.

3. **`COMPATIBLE` y parámetros ocultos.** Explica qué controla `COMPATIBLE`, por qué subirlo es una decisión sin vuelta atrás y en qué momento de una actualización conviene hacerlo. Explica también qué son los parámetros ocultos (con guion bajo), por qué no deben fijarse sin indicación de Oracle Support y cómo detectarías en una base heredada los parámetros ocultos y los obsoletos fijados.

4. **Inventario y entornos.** Analiza y propone acción:
   - a) Describe el inventario de parámetros no por defecto que generarías para documentar una instancia.
   - b) En RAC, un parámetro debe tener valores distintos en cada instancia: explica cómo se indica con `SID`.
   - c) Una PDB necesita un valor propio de un parámetro modificable por PDB: explica cómo se fija y dónde se guarda.
   - d) Compara la gestión de parámetros de Oracle con la de PostgreSQL (`ALTER SYSTEM`, contextos, archivos).
