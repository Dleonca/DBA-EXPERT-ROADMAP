# Actividad práctica — Semana 17, Día 5: Autovacuum

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S17D5_AUTOVACUUM.md`).

1. **Calcular el umbral de activación.** Con los valores por defecto (`autovacuum_vacuum_threshold = 50`, `autovacuum_vacuum_scale_factor = 0.2`, `autovacuum_analyze_threshold = 50`, `autovacuum_analyze_scale_factor = 0.1`), calcula cuántas filas muertas o modificadas hacen falta para que autovacuum procese y analice: (a) una tabla de 1 000 filas; (b) una tabla de 10 millones; (c) una tabla de 2 000 millones. Explica por qué los valores por defecto funcionan mal en tablas muy grandes y qué ajuste por tabla propondrías para la c), incluido el umbral por inserciones.

2. **Por qué autovacuum "no da abasto".** En un servidor con 300 tablas activas, la hinchazón crece y siempre hay 3 trabajadores ocupados. Explica, según el material, cómo decide el lanzador qué base y qué tablas procesar, cómo se reparte el límite de coste entre los trabajadores y por qué aumentar solo `autovacuum_max_workers` puede no acelerar nada. Propón una configuración global orientada a almacenamiento moderno y explica cómo verificarías su efecto con las estadísticas de actividad de autovacuum por tabla.

3. **Patrones de carga y ajustes.** Para cada patrón, decide qué ajustes por tabla o globales aplicarías y justifica:
   - a) Una tabla de colas que se inserta y borra miles de veces por minuto y debe seguir siendo pequeña.
   - b) Una tabla de solo inserciones (registros de eventos) que nunca se actualiza.
   - c) Una tabla particionada por día: qué procesa autovacuum y qué hay que hacer manualmente con las estadísticas de la tabla padre.
   - d) Tablas temporales usadas por procesos largos.

4. **Cancelaciones, monitoreo y lo que no se debe hacer.** Analiza y propone acción:
   - a) Autovacuum se cancela una y otra vez en la misma tabla por conflictos de bloqueo con un proceso que ejecuta DDL frecuente: explica cómo lo detectarías en los registros y qué harías.
   - b) Describe la consulta que mostraría los trabajadores en curso y las tablas candidatas con su umbral efectivo.
   - c) Un equipo propone desactivar autovacuum en una tabla grande "porque consume recursos". Explica qué ocurriría a medio plazo y qué otras prácticas el material desaconseja.
