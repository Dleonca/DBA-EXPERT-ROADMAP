# Actividad práctica — Semana 5, Día 3: EXISTS y operadores

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S5D3_EXISTS_OPERADORES.md`).

**Esquema de la actividad:**

```text
socio    (socio_id PK, nombre, plan)
reserva  (reserva_id PK, socio_id FK, clase_id FK, fecha, estado)
clase    (clase_id PK, nombre, instructor_id)      -- instructor_id puede ser NULL en clases sin asignar
instructor (instructor_id PK, nombre)
```

1. **La trampa de `NOT IN`.** Escribe una consulta con `NOT IN` para obtener los instructores que no tienen ninguna clase asignada. Explica, con la lógica de tres valores, qué devuelve esa consulta cuando existe al menos una clase con `instructor_id` nulo, y por qué. Escribe dos alternativas correctas (con `NOT EXISTS` y con la condición de exclusión de nulos) y explica cuál preferirías y por qué, incluyendo cómo trata cada motor estos casos en el plan (anti-join y anti-join consciente de NULL).

2. **`EXISTS`, `IN`, `ANY` y `ALL`.** Escribe una consulta para cada necesidad y justifica el operador elegido:
   - a) Los socios que tienen al menos una reserva confirmada.
   - b) Los socios cuyo número de reservas es mayor que el de todos los socios del plan "básico".
   - c) Las clases cuyo instructor está en una lista de identificadores recibida como parámetro.

   Para la b), explica qué devolvería `ALL` si no existiera ningún socio del plan "básico" y si ese resultado tiene sentido de negocio.

3. **`COUNT(*) > 0` frente a `EXISTS`.** Un desarrollador comprueba si un socio tiene reservas con `SELECT COUNT(*) FROM reserva WHERE socio_id = :id` y compara con 0 en la aplicación. Explica por qué `EXISTS` suele ser preferible, qué índice apoyaría la comprobación y por qué un semi-join no multiplica filas aunque el socio tenga muchas reservas.

4. **Operadores de conjunto.** Escribe consultas para: (a) la lista de nombres que aparecen como socio o como instructor, sin repeticiones; (b) los nombres que son a la vez socio e instructor; (c) los socios que no son instructores. Explica cuándo usarías `UNION ALL` en lugar de `UNION` y qué costo evita. Después escribe una forma de comparar dos tablas completas con la misma estructura (por ejemplo, `reserva` y una copia `reserva_respaldo`) para detectar filas que están en una y no en la otra, y explica qué cambiaría si alguna columna admite NULL.
