# Actividad práctica — Semana 6, Día 3: Consultas recursivas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S6D3_CONSULTAS_RECURSIVAS.md`).

1. **Elegir el modelo de jerarquía.** Una universidad necesita guardar tres jerarquías distintas. Para cada una, elige el modelo de almacenamiento (lista de adyacencia, ruta materializada, conjuntos anidados o tabla de clausura) y justifica la elección según la frecuencia de lecturas, de cambios y el tipo de consulta:
   - a) La estructura de facultades, escuelas y departamentos: cambia una vez al año y se consulta constantemente para listar subárboles.
   - b) Los prerrequisitos entre asignaturas: una asignatura puede tener varios prerrequisitos (no es un árbol).
   - c) Los comentarios de un foro en hilos, con miles de respuestas nuevas al día.

2. **Escribir consultas recursivas.** Con una tabla `unidad (unidad_id, nombre, padre_id)` en lista de adyacencia:
   - a) Escribe una CTE recursiva que liste todas las unidades bajo una facultad, con su nivel y la ruta completa, ordenadas en profundidad.
   - b) Escribe una consulta que obtenga la cadena de unidades desde un departamento hasta la raíz.
   - c) Escribe la consulta a) con `CONNECT BY` en Oracle y compara ambas formas según el material (portabilidad, orden, funciones disponibles como `LEVEL` o `SYS_CONNECT_BY_PATH`).

3. **Ciclos y recursiones descontroladas.** Un error de datos hace que el departamento A tenga como padre a B y B a A. Explica qué ocurre al ejecutar la consulta 2-a en cada motor sin protección, cómo detectarías el ciclo (`CYCLE` en la CTE de PostgreSQL, `NOCYCLE` y `CONNECT_BY_ISCYCLE` en Oracle) y qué protecciones adicionales pondrías (límite de profundidad, restricciones de integridad sobre la jerarquía). Explica además por qué en el grafo de prerrequisitos del punto 1-b la consulta puede crecer de forma explosiva aunque no haya ciclos.

4. **Recursión al servicio del DBA.** Describe cómo usarías una consulta recursiva para cada tarea administrativa, indicando el punto de partida (miembro ancla), cómo avanza (miembro recursivo) y cuándo termina:
   - a) Encontrar la sesión raíz de una cadena de bloqueos en la que varias sesiones esperan unas a otras.
   - b) Listar todos los objetos (vistas, funciones) que dependen de una tabla antes de modificarla.
   - c) Obtener el orden en que deben cargarse las tablas de un esquema según sus claves foráneas.
