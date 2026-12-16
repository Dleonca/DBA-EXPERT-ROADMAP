# Actividad práctica — Semana 4, Día 2: Integridad

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S4D2_INTEGRIDAD.md`).

1. **Clasificar reglas de integridad.** Para una plataforma de préstamos de bicicletas compartidas, clasifica cada regla en su categoría de integridad lógica (entidad, dominio, referencial o definida por el usuario/negocio) o en integridad transaccional o física. Para cada una, decide si la implementarías de forma declarativa o procedimental, y con qué mecanismo concreto del material.
   - a) Cada bicicleta tiene un identificador único.
   - b) El nivel de batería de una bicicleta eléctrica está entre 0 y 100.
   - c) Todo préstamo debe referenciar a un usuario existente.
   - d) Un usuario no puede tener más de 2 préstamos activos a la vez.
   - e) Una misma bicicleta no puede estar reservada en dos intervalos de tiempo que se solapan.
   - f) Si el servidor se cae en mitad del cobro de un préstamo, no debe quedar cobrado sin registrar el préstamo.
   - g) Un bloque de datos dañado en disco debe detectarse antes de que alguien lea información corrupta.

2. **La condición de carrera.** El equipo de desarrollo valida la regla 1-d así: "consultamos cuántos préstamos activos tiene el usuario y, si son menos de 2, insertamos el nuevo préstamo". Describe, con una secuencia de pasos de dos sesiones simultáneas (como en el material), cómo ese diseño puede terminar con 3 préstamos activos. Después propón dos soluciones fiables distintas y explica qué cambiaría si la aplicación usara `SERIALIZABLE` en PostgreSQL frente a `SERIALIZABLE` en Oracle Database.

3. **La base de datos como última línea de defensa.** Un responsable de producto propone eliminar las restricciones de la base de datos porque "la aplicación ya valida todo y así las inserciones son más rápidas". Redacta una respuesta argumentada de un párrafo usando al menos tres razones del material (por ejemplo: varias aplicaciones o cargas que escriben en la misma base, ayuda al optimizador, confiabilidad de las restricciones, concurrencia). Incluye qué harías si el problema real fuera una carga masiva puntual de millones de filas.

4. **Corrupción lógica frente a física.** Para cada incidente, decide si es corrupción lógica o física, qué mecanismo de cada motor lo detectaría o lo habría evitado y si una réplica o un backup ayudarían a recuperarse:
   - a) Un script con un `UPDATE` sin `WHERE` cambia el estado de todos los préstamos a "devuelto".
   - b) Una controladora de disco defectuosa escribe bloques incompletos en un archivo de datos.
   - c) Una carga masiva se hizo con las restricciones deshabilitadas y dejó préstamos que apuntan a usuarios inexistentes.
