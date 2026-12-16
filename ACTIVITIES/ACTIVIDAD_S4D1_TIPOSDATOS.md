# Actividad práctica — Semana 4, Día 1: Tipos de datos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S4D1_TIPOS_DATOS.md`).

1. **Elegir el tipo adecuado en los dos motores.** Una aerolínea necesita guardar estos datos de cada reserva: código de reserva (6 caracteres alfanuméricos fijos), nombre del pasajero, precio pagado en dólares con centavos, millas acumuladas (número entero que puede llegar a varios millones), fecha y hora de salida del vuelo en la zona horaria del aeropuerto, indicador de equipaje facturado (sí/no), observaciones de texto libre que pueden ser muy largas y la foto escaneada del pasaporte. Construye una tabla con el tipo que usarías en PostgreSQL y en Oracle Database para cada dato, con sus modificadores (longitud, precisión, escala). Justifica las elecciones que no sean evidentes, en especial: el tipo del precio (exacto o aproximado), el de la fecha de salida y el del indicador de equipaje en Oracle.

2. **Bugs provocados por el tipo de dato.** Para cada situación, explica la causa según el material, qué consecuencia tiene para el negocio y cómo la corregirías:
   - a) En Oracle, `SELECT * FROM vuelo WHERE fecha_salida = DATE '2026-06-10'` no devuelve vuelos que sí salen ese día.
   - b) La suma de 1 000 000 de importes guardados como coma flotante no coincide por unos centavos con el total contable.
   - c) En Oracle, una consulta que filtra `pasaporte = 45678912` sobre una columna `VARCHAR2` indexada tarda mucho y a veces falla con un error de conversión.
   - d) Una aplicación migrada de PostgreSQL a Oracle deja de encontrar los clientes cuyo segundo apellido se guardó como cadena vacía `''`.

3. **Zonas horarias y ordenación.** La aerolínea opera vuelos entre Bogotá, Madrid y Ciudad de México y necesita calcular la duración real de cada vuelo y mostrar las horas al pasajero en su zona local. Decide qué tipo de fecha y hora usarías en cada motor para no perder el instante absoluto, y explica qué problema tendrías si guardaras la hora local sin zona. Después explica por qué dos bases de datos con la misma información pueden ordenar los nombres de pasajeros de forma distinta, y qué dos configuraciones del material revisarías (collation y juego de caracteres).

4. **Cambiar un tipo en producción.** La columna `observaciones` se creó como `VARCHAR(200)` y ahora se necesitan hasta 2 000 caracteres; además, `millas` se creó como entero de 4 bytes y está cerca de su límite. Analiza para cada cambio si el motor puede hacerlo solo modificando metadatos o si necesitará reescribir la tabla, qué impacto tendría en una tabla de 50 millones de filas en uso y qué planificarías antes de ejecutarlo.
