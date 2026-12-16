# Actividad práctica — Semana 2, Día 5: Normalización (1FN a BCNF)

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S2D5_NORMALIZACION_1FN_2FN_3FN_BCNF.md`).

**Tabla de partida.** Una academia de idiomas guarda sus matrículas en una única tabla:

| matricula_id | alumno_doc | alumno_nombre | alumno_telefonos | curso_cod | curso_nombre | nivel | profesor_doc | profesor_nombre | sede | sede_ciudad | fecha_matricula | nota_final |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1010 | Laura Gómez | 3001112222, 3105556666 | ING-B1 | Inglés intermedio | B1 | 5001 | Marta Ruiz | Norte | Bogotá | 2026-02-01 | 4.2 |
| 2 | 1010 | Laura Gómez | 3001112222, 3105556666 | FRA-A1 | Francés básico | A1 | 5002 | Jean Petit | Norte | Bogotá | 2026-02-03 | 3.8 |
| 3 | 1020 | Pedro Díaz | 3209998888 | ING-B1 | Inglés intermedio | B1 | 5001 | Marta Ruiz | Centro | Medellín | 2026-02-05 | 4.5 |

Reglas de negocio: cada curso tiene un único profesor y se imparte en una única sede; cada sede está en una ciudad; un alumno no puede matricularse dos veces en el mismo curso.

1. **Problemas y dependencias.** Describe una anomalía de inserción, una de actualización y una de eliminación concretas que se producirían con esta tabla. Después enumera todas las dependencias funcionales que identifiques y todas las claves candidatas (considera también la combinación alumno–curso), indicando cuáles son atributos primos.

2. **Normalización paso a paso.** Lleva la tabla a 1FN, luego a 2FN y luego a 3FN. En cada paso, indica qué regla incumplía la tabla, qué dependencia (multivaluada, parcial o transitiva) eliminas y qué tablas resultan, con sus claves primarias y foráneas. Si eliges `matricula_id` como clave primaria, explica cómo afecta esa decisión al análisis de dependencias parciales.

3. **Verificación de la descomposición y BCNF.** Comprueba que tu descomposición final conserva la unión sin pérdida y las dependencias del esquema original, explicando cómo lo verificaste. Después supón que la regla cambia: ahora un mismo curso puede impartirse por varios profesores, pero cada profesor enseña un solo curso, y cada alumno tiene un único profesor por curso. Analiza si la tabla de matrículas resultante seguiría cumpliendo 3FN y BCNF, qué claves candidatas aparecen y qué descomposición propondrías, incluida la dependencia que se dejaría de poder verificar sin un `JOIN`, si la hay.

4. **¿Desnormalizar?** La dirección quiere un informe diario con el número de alumnos y la nota media por sede y ciudad, y propone volver a guardar la ciudad y el nombre del curso dentro de la tabla de matrículas "para que sea más rápido". Evalúa la propuesta usando los cinco puntos que el material indica revisar antes de desnormalizar, decide si la aceptarías y, si propones otra alternativa, justifícala.
