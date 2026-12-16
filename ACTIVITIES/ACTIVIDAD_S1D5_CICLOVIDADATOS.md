# Actividad práctica — Semana 1, Día 5: Ciclo de vida de los datos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S1D5_CICLO_VIDA_DATOS.md`).

1. **Recorrido de un dato.** Elige un dato concreto de una clínica (por ejemplo, una cita médica o un resultado de laboratorio). Construye una tabla con las seis etapas del ciclo de vida del material y, para cada etapa, describe qué le ocurre a ese dato, qué valor tiene para la clínica en ese momento (crítico, analítico, solo legal o sin valor) y una responsabilidad concreta del DBA. Inventa tus propios ejemplos: no reutilices las ventas del material.

2. **¿Backup, archivado o retención?** Clasifica cada una de las siguientes situaciones como backup, archivado, retención o legal hold, y justifica en una línea por qué no corresponde a las otras opciones.
   - a) Cada noche se genera una copia completa de la base de datos de la clínica para poder recuperarla ante un fallo.
   - b) Las historias clínicas de pacientes sin consultas en los últimos 8 años se trasladan a un tablespace de almacenamiento económico.
   - c) La normativa exige conservar las historias clínicas durante un número mínimo de años antes de poder eliminarlas.
   - d) Un proceso judicial impide borrar los registros de un paciente aunque ya haya vencido su plazo de conservación.
   - e) Un directivo propone borrar los datos antiguos "porque total, ya están en los backups".

3. **Plan de separación de datos calientes y fríos.** La tabla de citas de la clínica crece 2 millones de filas al año y las consultas diarias solo usan las citas de los últimos 6 meses. Propón una estrategia de archivado: qué criterio de antigüedad usarías, cómo organizarías la tabla para poder mover los datos antiguos sin hacerlo fila por fila, hacia dónde los moverías y cómo verificarías que siguen siendo recuperables. Después indica qué diferencia habría al implementarla en PostgreSQL frente a Oracle Database, según lo que describe el material.

4. **Una solicitud de borrado.** Un paciente ejerce su derecho al olvido y pide que se eliminen todos sus datos. Enumera todos los lugares de la arquitectura de la clínica donde podrían seguir existiendo sus datos después de borrarlos de la tabla operativa, y explica qué harías en cada caso. Después analiza qué harías si parte de esos datos estuviera sujeta a una obligación legal de conservación, y a quién escalarías la decisión. Por último, explica por qué el espacio de las filas borradas podría no liberarse de inmediato en PostgreSQL.
