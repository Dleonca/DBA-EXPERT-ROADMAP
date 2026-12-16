# Actividad práctica — Semana 2, Día 4: Claves y restricciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S2D4_CLAVES_RESTRICCIONES.md`).

1. **De la superclave a la clave primaria.** Una empresa de alquiler de vehículos guarda en la tabla `vehiculos` estos atributos: placa, número de chasis (VIN), marca, modelo, color, año, sede actual y kilometraje. La placa y el VIN son únicos para cada vehículo. Identifica dos superclaves que no sean mínimas, todas las claves candidatas y cuál elegirías como clave primaria (o si añadirías una clave sustituta). Justifica tu elección y explica cómo protegerías la unicidad de las claves candidatas que no elijas.

2. **Diseño de restricciones.** Para la tabla `alquileres` (identificador, vehículo, cliente, fecha de inicio, fecha de fin prevista, kilometraje de salida, kilometraje de entrada y estado: reservado, en curso o cerrado), define las restricciones necesarias para garantizar integridad de entidad, de dominio y referencial. Escríbelas como fragmento de definición de tabla con nombres explícitos, e indica cuáles declararías a nivel de columna y cuáles a nivel de tabla, y por qué. Incluye al menos una regla que compare dos columnas de la misma fila.

3. **Casos límite.** Analiza y responde razonadamente:
   - a) Si declaras `CHECK (kilometraje_entrada >= kilometraje_salida)` sin `NOT NULL`, ¿qué ocurre al registrar un alquiler que aún no ha terminado? ¿Es el comportamiento que quieres para esta columna?
   - b) La empresa quiere guardar el correo electrónico del cliente como opcional, pero sin que dos clientes compartan el mismo correo. Decide qué restricción usarías y explica cómo se comportaría con varios clientes sin correo en PostgreSQL (incluida la opción `NULLS NOT DISTINCT`) y en Oracle Database.
   - c) La regla "un vehículo no puede tener dos alquileres en curso al mismo tiempo" ¿puede garantizarse con una restricción `CHECK`? Justifica tu respuesta con lo que dice el material sobre las reglas que involucran otras filas.

4. **Añadir una restricción en producción.** La tabla `alquileres` ya tiene 3 millones de filas y algunas antiguas tienen la fecha de fin anterior a la de inicio por errores de carga. Se quiere añadir ahora la restricción que lo impide para los datos nuevos, sin bloquear la operación por validar todo el histórico. Describe el plan que seguirías en PostgreSQL y en Oracle Database usando los mecanismos que presenta el material, qué harías después con los datos históricos incorrectos y qué riesgo asumes mientras la restricción no esté validada.
