# Actividad práctica — Semana 8, Día 1: PL/SQL en Oracle

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S8D1_PLSQL_ORACLE.md`).

1. **Tipos y SQL dentro de PL/SQL.** Escribe un fragmento de PL/SQL para una aseguradora que lea los datos de una póliza por su número y calcule la prima con un recargo según la edad del asegurado. Usa tipos anclados (`%TYPE`, `%ROWTYPE`), un `SELECT INTO` y el tratamiento de las excepciones `NO_DATA_FOUND` y `TOO_MANY_ROWS`. Justifica por qué anclar los tipos a las columnas es mejor que declararlos a mano y en qué casos usarías `PLS_INTEGER` en lugar de `NUMBER` para un contador.

2. **Cambio de contexto y procesamiento masivo.** Un proceso nocturno recorre con un cursor 5 millones de pólizas y ejecuta un `UPDATE` por cada fila. Explica, según el material, qué son los cambios de contexto entre el motor PL/SQL y el motor SQL y por qué este patrón es lento. Reescribe el diseño con `BULK COLLECT ... LIMIT` y `FORALL`, justifica el tamaño de `LIMIT` que elegirías en función de la memoria de la sesión (PGA) y explica qué aportaría `SAVE EXCEPTIONS` si algunas pólizas violan una restricción. Indica también cuándo una sola sentencia SQL sería mejor que cualquier versión en PL/SQL.

3. **Compilación, dependencias e invalidación.** Un DBA modifica una columna de la tabla `poliza` y, a continuación, varios procedimientos aparecen como inválidos. Explica por qué ocurre, qué vistas del diccionario consultarías para ver el estado y los errores de compilación de los objetos, y cómo se recompilan (automáticamente en la siguiente llamada o de forma explícita). Explica además qué diferencia hay entre la compilación interpretada y la nativa y qué aportarían las advertencias del compilador (`PLSQL_WARNINGS`) antes de desplegar.

4. **Seguridad e instrumentación.** Analiza cada situación y propone una solución basada en el material:
   - a) Un procedimiento construye con SQL dinámico un `SELECT` concatenando el nombre de una tabla y un valor recibidos como parámetros. Indica cómo lo harías seguro con variables de enlace y `DBMS_ASSERT`.
   - b) Un proceso que tarda 3 horas no informa de su avance y el equipo de operaciones no sabe si está bloqueado. Describe cómo lo instrumentarías con `DBMS_APPLICATION_INFO` y desde qué vista lo observarías.
   - c) Un desarrollador usa `DBMS_OUTPUT` para depurar un proceso en producción y no ve ningún mensaje hasta que termina. Explica por qué.
