# Examen diario — Semana 12, Día 1: PL/pgSQL avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 12, Día 1: *PL/pgSQL avanzado*), `FUNDAMENTALS/S12D1_PLPGSQL_AVANZADO.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como referencia (paquetes, colecciones).
- **Temas incluidos (nivel de diseño y rendimiento):**
  - Tipos compuestos, `%ROWTYPE`, `record`, `%TYPE` (y arreglos con `%TYPE` en la versión 17).
  - Arreglos y sus operaciones (`array_agg`, `unnest`, `= ANY`, `FOREACH`); tipos polimórficos y `anycompatible`; funciones `VARIADIC`.
  - JSON en PL/pgSQL (`jsonb_to_recordset`, `JSON_TABLE`).
  - Estado de sesión sin paquetes (GUC propios, tablas temporales, extensiones); `pg_notify`.
  - Representación expandida de arreglos; materialización de funciones `SETOF` y `LIMIT` exterior.
  - Planes genéricos y personalizados (`plan_cache_mode`).
  - Organización del código sin paquetes (esquemas, extensiones).
  - Herramientas de calidad (`plpgsql_check`, pgTAP, pldebugger, `track_functions`); compilación perezosa.
  - Coste de los patrones habituales; recursión y `max_stack_depth`; funciones y paralelismo.
  - Diseño de APIs de base de datos; versionado y despliegue (`CREATE OR REPLACE`, sobrecargas, Flyway repetibles); pruebas con pgTAP; perfilado; elección del lenguaje.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cursores en detalle → Semana 12, Día 2; SQL dinámico → Semana 12, Día 3.
  - PL/SQL avanzado → Semana 12, Día 4; bulk processing → Semana 12, Día 5.
  - Planes de ejecución y estadísticas → Semana 13; Semana 36.
  - Monitoreo (`pg_stat_statements`, `auto_explain`) → Semana 22.
  - Paralelismo → Semana 38; JSONB y extensiones → Semana 69.
  - No se pide escribir funciones completas.

---

## Sección teórica

1. Compara tipo compuesto con nombre, `%ROWTYPE`, `record` y `%TYPE`. ¿Cuándo es útil `record` y qué limitación tiene?

2. ¿Por qué los arreglos son "el puente" entre la aplicación, PL/pgSQL y SQL? Menciona las operaciones clave para usarlos en SQL.

3. Explica los pseudotipos polimórficos y la diferencia entre `anyelement` y `anycompatible`. ¿Para qué sirve `VARIADIC`?

4. Explica el patrón eficiente para procesar un documento JSON con muchas líneas en PL/pgSQL. ¿Qué funciones lo permiten?

5. ¿Cómo se mantiene estado de sesión en PostgreSQL sin paquetes? Compara los GUC propios, las tablas temporales y las extensiones. ¿Qué problema tienen con pools en modo transacción?

6. Explica las características de `pg_notify`: transaccionalidad, fusión, tamaño y por qué no es una cola fiable.

7. Explica por qué una función PL/pgSQL `RETURNS SETOF` no aplica un `LIMIT` exterior y qué consecuencias tiene. ¿Qué alternativas existen para volúmenes grandes?

8. Explica la compilación perezosa de PL/pgSQL y por qué los errores aparecen tarde. ¿Qué herramienta permite detectarlos antes?

9. Explica la heurística de planes personalizados y genéricos de las sentencias internas. ¿Qué síntoma produce un plan genérico inadecuado y cómo se corrige?

---

## Sección práctica

**Ejercicio 1. Reescribir patrones costosos.** Para cada patrón, explica el coste y propón la alternativa:

a) Un bucle que hace `SELECT ... INTO` por cada uno de 10.000 identificadores.
b) Concatenar texto en un bucle para construir un informe.
c) Un bloque `BEGIN ... EXCEPTION` dentro de un bucle de 100.000 iteraciones.
d) Recorrer un arreglo JSON elemento a elemento para insertar líneas de pedido.
e) Una función PL/pgSQL llamada por fila en una consulta de 20 millones de filas.
f) `RETURN NEXT` fila a fila desde un bucle sobre una consulta.

Enuncia el principio común.

**Ejercicio 2. Diseñar una API de base de datos.** Una aplicación debe registrar pedidos con sus líneas.

a) Diseña la interfaz por conjuntos (parámetros y tipo de entrada).
b) ¿Cómo devolverías los errores de negocio?
c) ¿Cómo organizarías el código en esquemas para separar la API pública de la implementación, y qué privilegios aplicarías?
d) ¿Dónde pasarías el contexto (usuario, empresa) y por qué no como estado de sesión?
e) ¿Debe la función hacer `COMMIT`? Justifica.

**Ejercicio 3. Despliegue y versionado.** Analiza:

a) Se cambia el tipo de retorno de una función con `CREATE OR REPLACE`. ¿Qué ocurre?
b) Se añade un parámetro a una función existente. ¿Qué ocurre con la versión anterior?
c) ¿Cómo gestiona Flyway las funciones con migraciones repetibles?
d) ¿Qué ventaja da el DDL transaccional al desplegar un conjunto de funciones?
e) ¿Qué ocurre con las sesiones existentes tras desplegar una nueva versión de una función?
f) ¿Qué comprobaciones harías tras el despliegue?

**Ejercicio 4. Diagnóstico de rendimiento.** Una función de búsqueda es rápida al principio de cada sesión y luego se vuelve lenta para ciertos clientes con muchos pedidos.

a) Explica la causa más probable.
b) Describe los pasos de perfilado del material para localizar la función, la sentencia y la línea.
c) Propón dos remedios.
d) Una consulta que llama a una función PL/pgSQL que solo calcula no usa un plan paralelo. ¿Por qué y cómo se corrige?
e) Una función recursiva falla con `stack depth limit exceeded`. ¿Qué alternativa propone el material para recorrer jerarquías?

**Ejercicio 5. Calidad y pruebas.** Analiza:

a) Una función con una columna mal escrita en una rama de error se creó sin problemas y falló en producción. ¿Cómo lo habrías evitado?
b) Describe una prueba unitaria con pgTAP: preparación, aserciones y por qué no deja datos.
c) ¿Qué comprobaciones de estructura ofrece pgTAP?
d) ¿Cuándo elegirías SQL, PL/pgSQL, PL/Python o una extensión en C para una función?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Compuesto: estructura fija en el catálogo. `%ROWTYPE`: estructura de la tabla. `record`: sin estructura hasta asignarse. `%TYPE`: tipo de una columna. `record` sirve para consultas variables o SQL dinámico, pero su estructura no se conoce al compilar. |
| T2 | Pasan conjuntos en una sola llamada o sentencia: `array_agg`, `= ANY`, `unnest` (`WITH ORDINALITY`), arreglos de compuestos. |
| T3 | El tipo se resuelve en cada llamada. `anyelement` exige el mismo tipo; `anycompatible` convierte a un tipo común. `VARIADIC` recibe un número variable de argumentos como arreglo. |
| T4 | Convertir el JSON en filas con una sola sentencia e insertar en bloque: `jsonb_to_recordset`, `jsonb_populate_recordset`, `JSON_TABLE`. |
| T5 | `set_config`/`current_setting` (solo texto), tablas temporales (coste de catálogo), extensiones (fuera del núcleo). En modo transacción se pierden o se mezclan entre clientes: usar el ámbito de transacción. |
| T6 | Se entrega al confirmar y se descarta si se revierte; las idénticas se fusionan; < 8.000 bytes (enviar un ID); se pierde si nadie escucha: para entrega garantizada, outbox. |
| T7 | Acumula en un tuplestore y entrega al terminar: memoria o disco, latencia, el LIMIT no la detiene, estimación ROWS. Función SQL integrable, vista o cursor. |
| T8 | Solo se valida la sintaxis; las sentencias se analizan en su primera ejecución (ramas raras). `plpgsql_check` en integración continua. |
| T9 | 5 planes personalizados y luego genérico si no es claramente peor. Lentitud tras las primeras ejecuciones con datos sesgados. `plan_cache_mode = force_custom_plan` en la función, o SQL dinámico. |
| P1 | a) N ejecuciones: JOIN o `= ANY`. b) Copia creciente: `string_agg`. c) Subtransacción por iteración: validar antes y agrupar. d) Elemento a elemento: `jsonb_to_recordset`/`JSON_TABLE`. e) Llamada interpretada por fila y caja negra: función SQL integrable o expresión. f) `RETURN QUERY` o función SQL. "PL/pgSQL orquesta; SQL procesa". |
| P2 | a) JSON o arreglo de compuestos de líneas, una sola llamada. b) SQLSTATE propio con DETAIL/HINT. c) Esquema de API más esquema interno; `GRANT EXECUTE` solo a la API, `REVOKE FROM PUBLIC`; DEFINER con `search_path` si hace falta. d) Como parámetro o variable de transacción. e) No: la transacción la controla quien llama. |
| P3 | a) No se permite: hay que hacer DROP y recrear. b) Se crea una sobrecarga y la anterior sigue: eliminarla. c) `R__` se reaplica con `CREATE OR REPLACE` cuando cambia. d) Se despliega todo en una transacción. e) Recogen la nueva versión en su siguiente llamada. f) `plpgsql_check` y pruebas. |
| P4 | a) Cambio a plan genérico con datos sesgados. b) `pg_stat_user_functions` → `pg_stat_statements.track = all` / `auto_explain` anidado → perfilador de `plpgsql_check` → comparar con EXPLAIN de valores concretos. c) `force_custom_plan` o EXECUTE dinámico. d) Es PARALLEL UNSAFE por defecto: declarar SAFE si cumple los requisitos. e) `WITH RECURSIVE`. |
| P5 | a) `plpgsql_check` en CI. b) Preparar datos, llamar, `is`/`results_eq`/`throws_ok`, dentro de una transacción que se revierte. c) `has_function`, `function_returns`, `is_definer`, `function_privs_are`. d) SQL si la lógica cabe en una consulta; PL/pgSQL para lógica procedural; PL/Python para bibliotecas y cálculo; C o Rust para máximo rendimiento con riesgo. |
