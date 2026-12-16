# Actividad práctica — Semana 3, Día 5: Comparación de motores

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S3D5_COMPARACION_MOTORES.md`).

1. **Matriz de comparación para un caso.** Una cadena de clínicas con presupuesto ajustado necesita un nuevo sistema de citas (carga OLTP), quiere alta disponibilidad y su equipo tiene experiencia con SQL estándar pero no con un motor concreto. Construye una tabla con al menos seis de las dimensiones de comparación del material y, para cada una, describe cómo se comportan PostgreSQL y Oracle Database en este caso. Asigna un peso (alto, medio o bajo) a cada dimensión según las necesidades de la cadena de clínicas y concluye qué motor recomendarías y por qué. Explica qué cambio en el caso haría que tu recomendación fuera la contraria.

2. **No traducir término por término.** Para cada par de elementos, explica qué problema resuelve cada uno y si son equivalentes directos, parciales o no tienen contraparte en el otro motor, según lo estudiado esta semana:
   - a) Autovacuum en PostgreSQL y undo en Oracle.
   - b) Un cluster de PostgreSQL con varias bases de datos y una CDB de Oracle con varias PDB.
   - c) Un *pooler* externo (PgBouncer) y Shared Server de Oracle.
   - d) WAL en PostgreSQL y redo log en Oracle.

3. **El costo oculto de una funcionalidad.** Un proyecto en Oracle Database necesita particionar sus tablas más grandes y tener un clúster activo de varios nodos. Analiza qué implicaciones de licenciamiento tendría según el material (ediciones y opciones con costo adicional) y compara qué supondría cubrir las mismas necesidades con PostgreSQL, en qué parte estaría el costo principal en cada caso y qué factores, además de la licencia, debería incluir un DBA en la comparación.

4. **Estimar el esfuerzo de una migración.** Una empresa quiere migrar una aplicación de Oracle a PostgreSQL. La aplicación tiene 40 procedimientos almacenados en PL/SQL y muchas consultas que usan `DUAL`, `DECODE` y la sintaxis propia de paginación de Oracle. Explica qué partes de la aplicación necesitarían más esfuerzo de adaptación y por qué, usando lo que el material dice sobre el cumplimiento del estándar SQL y la portabilidad del código procedural. Después decide si pasar a un servicio administrado en la nube eliminaría alguna de las responsabilidades del DBA y justifica tu respuesta.
