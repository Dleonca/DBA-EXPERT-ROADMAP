# Actividad práctica — Semana 2, Día 1: Modelo ER

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S2D1_MODELO_ER.md`).

**Caso para toda la actividad.** Un gimnasio con varias sedes quiere un sistema para gestionar a sus socios. Cada socio se identifica con su documento de identidad y registra nombre, fecha de nacimiento, uno o varios teléfonos y una dirección (calle, número y ciudad). Cada socio pertenece a una sede principal. El gimnasio ofrece clases (spinning, yoga, funcional...) impartidas por entrenadores; un socio puede inscribirse en muchas clases y una clase tiene muchos socios inscritos, guardando la fecha de inscripción. Cada clase tiene sesiones numeradas (sesión 1, 2, 3...) que solo tienen sentido dentro de su clase. El sistema debe mostrar la edad de cada socio.

1. **Identificación de elementos.** A partir del caso, identifica las entidades y clasifícalas como fuertes o débiles, justificando la clasificación de cada entidad débil. Para cada entidad, enumera sus atributos y marca cuáles son simples, compuestos, multivaluados o derivados, y cuál sería su atributo clave.

2. **Diagrama en notación Crow's Foot.** Representa en Markdown (con texto, como en el material) todas las relaciones del caso usando la notación Crow's Foot. Para cada línea, indica la cardinalidad y la participación mínima (obligatoria u opcional) e incluye una frase que explique cómo se lee en lenguaje de negocio. Si alguna regla del caso no permite decidir la participación, indica qué supuesto haces.

3. **Del modelo ER al modelo relacional.** Transforma tu modelo a un esquema relacional en forma de lista de tablas, indicando para cada una sus columnas, su clave primaria y sus claves foráneas. Explica cómo resolviste: la relación muchos a muchos, el atributo multivaluado, el atributo compuesto, el atributo derivado y la entidad débil.

4. **Decisiones de integridad.** Para dos de las claves foráneas de tu esquema, decide qué acción referencial aplicarías ante el borrado del registro padre (por ejemplo, impedir el borrado, borrar en cascada o dejar el valor en nulo) y justifica tu decisión según lo que significaría para el gimnasio. Después decide si usarías una clave natural o una clave sustituta para la entidad socio y argumenta tu elección con las ventajas e inconvenientes descritos en el material.
