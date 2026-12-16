# Actividad práctica — Semana 2, Día 3: Cardinalidad y relaciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S2D3_CARDINALIDAD_RELACIONES.md`).

1. **Cardinalidad y participación a partir de reglas de negocio.** Para cada regla de un hospital, determina el tipo de relación (1:1, 1:N o N:M), la cardinalidad mínima y máxima de cada lado con la notación (mín, máx) del material, y en qué tabla colocarías la clave foránea (o si necesitas una entidad asociativa). Justifica en una línea cada decisión.
   - a) Cada paciente tiene como máximo una historia clínica, y toda historia clínica pertenece a un único paciente; puede haber pacientes registrados que aún no tienen historia clínica.
   - b) Un médico atiende muchas citas; cada cita la atiende un único médico.
   - c) Un paciente puede tener varias alergias registradas, y una misma alergia puede presentarse en muchos pacientes; para cada caso se guarda la gravedad.
   - d) Cada médico pertenece a un departamento; un departamento puede no tener médicos asignados al crearse.

2. **Relaciones especiales.** En el mismo hospital: (a) cada médico puede tener un médico supervisor, que también es médico del hospital; (b) se quiere registrar qué medicamento recetó cada médico a cada paciente, sabiendo que la combinación de los tres datos es lo que tiene significado. Identifica el grado de cada relación y represéntala en Markdown como esquema de tablas (columnas, clave primaria y claves foráneas). En la relación (b), explica por qué no sería equivalente descomponerla en tres relaciones binarias.

3. **Acciones referenciales con criterio.** Para las claves foráneas que definiste en los puntos 1 y 2, elige la acción ante el borrado del registro padre (`RESTRICT`/`NO ACTION`, `CASCADE`, `SET NULL` o `SET DEFAULT`) y justifica cada elección con lo que significaría para el hospital. Identifica al menos un caso en el que `CASCADE` sería peligroso y describe qué información podría perderse sin que nadie lo anticipara. Después explica qué harías si el hospital necesitara cambiar el valor de una clave primaria referenciada, en PostgreSQL y en Oracle Database, teniendo en cuenta la diferencia que describe el material sobre `ON UPDATE`.

4. **Rendimiento e inserciones cruzadas.** Elige dos claves foráneas de tu diseño y decide si crearías un índice explícito sobre ellas, justificando qué operaciones se verían afectadas si no existiera. Después plantea una situación del hospital en la que dos filas tengan que insertarse en la misma transacción y se referencien mutuamente, y explica qué tipo de verificación de la restricción usarías y por qué.
