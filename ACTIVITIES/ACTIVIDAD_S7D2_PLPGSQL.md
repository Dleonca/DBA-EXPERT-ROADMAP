# Actividad práctica — Semana 7, Día 2: PL/pgSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S7D2_PLPGSQL.md`).

1. **Escribir una función con validaciones.** Escribe en PL/pgSQL una función `registrar_matricula(p_estudiante_id, p_curso_id)` para una academia que: compruebe que el estudiante y el curso existen, que el curso tiene cupo disponible y que el estudiante no está ya matriculado; inserte la matrícula y devuelva el identificador creado. Usa variables con tipos anclados (`%TYPE`), mensajes con `RAISE` adecuados al nivel de severidad y la variable `FOUND` o `GET DIAGNOSTICS` donde corresponda. Indica qué problema de concurrencia sigue existiendo en la comprobación del cupo y cómo lo resolverías con lo estudiado en semanas anteriores.

2. **Fila a fila frente a por conjuntos.** Un desarrollador escribe una función que recorre con un bucle `FOR` 2 millones de facturas y ejecuta un `UPDATE` por cada una para aplicar un descuento. Explica, según el material, el costo de cruzar la frontera entre PL/pgSQL y el ejecutor SQL en cada iteración, reescribe la lógica como una sola sentencia sobre el conjunto y explica en qué casos el procesamiento por lotes con arreglos sería un punto intermedio razonable.

3. **SQL dinámico seguro.** Hay que escribir un bloque `DO` administrativo que recorra las tablas de un esquema y ejecute `ANALYZE` sobre cada una, y una función que filtre una tabla por una columna y un valor recibidos como parámetros. Para cada caso, escribe la parte dinámica de forma segura usando `format()` con `%I` y `%L` o `EXECUTE ... USING`, y explica con un ejemplo concreto de valor malicioso qué ocurriría si se concatenaran las cadenas directamente.

4. **Diagnóstico de funciones PL/pgSQL.** Analiza cada situación, explica la causa según el material y propone la corrección:
   - a) Una función con una variable llamada `estado` y una consulta `UPDATE pedido SET estado = 'X' WHERE estado = 'Y'` falla con un error de referencia ambigua.
   - b) Una función rápida se vuelve lenta a partir de la sexta ejecución en la misma sesión, porque el motor cambia a un plan genérico para una sentencia interna.
   - c) Una función tarda 20 segundos y no sabes cuál de sus 15 sentencias internas es la lenta. Describe qué herramientas del material (por ejemplo, `auto_explain` con sentencias anidadas o `pg_stat_statements` con seguimiento de sentencias internas) usarías y qué parámetros activarías.
