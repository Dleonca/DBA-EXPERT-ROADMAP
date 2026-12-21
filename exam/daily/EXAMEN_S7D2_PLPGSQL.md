# Examen diario — Semana 7, Día 2: PL/pgSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 7, Día 2: *PL/pgSQL*), `FUNDAMENTALS/S7D2_PLPGSQL.md`.
- **Motores involucrados:** PostgreSQL. PL/SQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de lenguaje y funcionamiento del intérprete):**
  - Estructura de bloque; bloques anónimos `DO`.
  - Variables, `%TYPE`, `%ROWTYPE`, `record`, `CONSTANT`.
  - SQL en PL/pgSQL: `PERFORM`, `SELECT INTO [STRICT]`, `RETURNING INTO`, `FOUND`, `GET DIAGNOSTICS`.
  - Control de flujo y la sentencia `CASE` frente a la expresión; bucles.
  - Devolución de resultados (`RETURN NEXT`/`QUERY` y tuplestore).
  - Intérprete: analizador, caché por sesión, SPI, expresiones simples; ciclo de vida y validación tardía de las sentencias.
  - Caché de planes de las sentencias internas (cinco planes personalizados y luego genérico, `plan_cache_mode`).
  - SQL dinámico con `EXECUTE`, `USING` y `format(%I/%L)`; inyección SQL.
  - Coste de cruzar la frontera PL/pgSQL–SQL (fila a fila frente a conjuntos); bucles y cursores.
  - Conflicto de nombres variable/columna (`variable_conflict`); las funciones PL/pgSQL como caja negra para el optimizador.
  - `RAISE`/`ASSERT`; `extra_warnings`/`extra_errors`; herramientas de diagnóstico; arreglos con `unnest`; comparación con PL/SQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procedimientos y `COMMIT` en el servidor → Semana 7, Día 3.
  - Triggers → Semana 7, Día 4.
  - Bloques `EXCEPTION`, subtransacciones y manejo de errores en detalle → Semana 7, Día 5.
  - PL/SQL → Semana 8.
  - PL/pgSQL avanzado, cursores avanzados y SQL dinámico en profundidad → Semana 12.
  - Parámetros de logging (`client_min_messages`, `log_min_messages`) → Semana 15, Día 4.
  - Monitoreo con `pg_stat_statements` y `auto_explain` → Semana 22.
  - Seguridad avanzada y auditoría de código → Semanas 65 y 72.
  - No se pide escribir funciones completas.

---

## Sección teórica

1. Describe la estructura de un bloque PL/pgSQL. ¿Por qué el `BEGIN` de un bloque no inicia una transacción? ¿Para qué usa el DBA los bloques `DO`?

2. Explica `%TYPE`, `%ROWTYPE` y `record`. ¿Qué ventaja tiene `%TYPE` ante cambios de esquema? ¿Conservan las variables su valor entre llamadas?

3. Compara `SELECT ... INTO` con y sin `STRICT` cuando la consulta devuelve cero, una o varias filas. ¿Por qué `INTO STRICT` es la forma segura y qué comportamiento tiene PL/SQL por defecto?

4. Explica la diferencia entre la sentencia `CASE` de PL/pgSQL y la expresión `CASE` de SQL cuando ninguna rama se cumple. ¿Para qué sirven `FOUND` y `GET DIAGNOSTICS ... ROW_COUNT`?

5. Describe el ciclo de vida de una función PL/pgSQL en una sesión. ¿Por qué un error en una sentencia SQL de una rama que nunca se ejecutó en pruebas puede aparecer en producción? ¿Qué herramienta lo detecta?

6. Explica cómo se cachean los planes de las sentencias internas de una función PL/pgSQL. ¿Qué síntoma produce el cambio a plan genérico con datos sesgados? ¿Se cachean las sentencias de `EXECUTE`?

7. ¿Por qué procesar fila a fila en un bucle con un `UPDATE` por fila es mucho más lento que una sentencia por conjuntos? Enuncia el principio general del material.

8. Explica el conflicto de nombres entre variables y columnas, las opciones de `plpgsql.variable_conflict` y la práctica recomendada para evitarlo.

9. ¿Por qué una función PL/pgSQL es una caja negra para el optimizador? ¿Por qué usarla como filtro (`WHERE es_cliente_vip(cliente_id)`) en consultas grandes suele ser mala idea?

---

## Sección práctica

**Ejercicio 1. Analizar fragmentos.** Explica el comportamiento de cada fragmento:

a) `SELECT saldo INTO v_saldo FROM cuenta WHERE cliente_id = p_cliente;` cuando el cliente tiene tres cuentas.
b) El mismo fragmento con `INTO STRICT` cuando el cliente no tiene cuentas.
c) `UPDATE cuenta SET saldo = saldo - p_monto WHERE cuenta_id = p_cuenta AND saldo >= p_monto;` seguido de `IF NOT FOUND THEN RAISE EXCEPTION ...`. ¿Qué validación consigue?
d) `CASE v_tipo WHEN 'A' THEN ... WHEN 'B' THEN ... END CASE;` cuando `v_tipo = 'C'`.
e) Una función `RETURNS SETOF` que usa `RETURN NEXT` para generar 5 millones de filas. ¿Cuándo recibe el llamante la primera fila y dónde se almacenan?

**Ejercicio 2. SQL dinámico seguro.** Revisa estos casos e indica el riesgo y la forma correcta:

a) `EXECUTE 'SELECT * FROM cliente WHERE nombre = ''' || p_nombre || '''';`
b) Una función recibe el nombre de una tabla y cuenta sus filas concatenando el nombre.
c) Una función recibe la dirección de ordenación (`ASC`/`DESC`) del usuario.
d) Una función `SECURITY DEFINER` con SQL dinámico vulnerable. ¿Por qué el riesgo es mayor?
e) ¿Cuándo es necesario el SQL dinámico y cuándo no?

**Ejercicio 3. Rendimiento.** Explica la causa probable según el material y la mejora:

a) Un bucle `FOR r IN SELECT ... LOOP UPDATE ... WHERE pedido_id = r.pedido_id; END LOOP;` sobre un millón de pedidos tarda una hora.
b) Una aplicación inserta 500 etiquetas de un producto llamando a una función por cada etiqueta.
c) Una función de búsqueda es rápida las primeras cinco llamadas de cada sesión y luego se vuelve lenta para ciertos clientes.
d) Un servicio abre una conexión nueva por petición, sin pooler, y llama a funciones PL/pgSQL complejas. ¿Qué coste se paga en cada petición?
e) Un cálculo numérico con millones de iteraciones en un bucle PL/pgSQL es lento. ¿Qué alternativas propone el material?

**Ejercicio 4. Calidad y diagnóstico.** Analiza:

a) Un desarrollador usa `ASSERT p_monto > 0` para validar la entrada del usuario. ¿Por qué es incorrecto?
b) ¿Qué detectan `shadowed_variables`, `strict_multi_assignment` y `too_many_rows`, y cómo conviene activarlos en desarrollo y en producción?
c) ¿Qué herramientas usarías para perfilar qué línea de una función consume más tiempo y para depurarla paso a paso?
d) Una función con un parámetro llamado `cliente_id` falla al compilar con `column reference "cliente_id" is ambiguous`. Explica por qué y cómo se corrige.

**Ejercicio 5. Cursores y bloques anónimos.** Analiza:

a) ¿Carga un `FOR fila IN consulta LOOP` todas las filas en memoria? ¿Por qué?
b) Compara un cursor ligado, uno no ligado (`refcursor`) y una función que devuelve un `refcursor`.
c) Un DBA necesita ejecutar `ANALYZE` sobre todas las tablas del esquema `staging`. Describe cómo lo haría con un bloque `DO` y qué técnica de construcción del nombre usaría.
d) Explica dos diferencias entre PL/pgSQL y PL/SQL respecto a `SELECT INTO` sin filas y respecto al coste de los bloques `EXCEPTION`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Etiqueta, `DECLARE`, `BEGIN…END`, `EXCEPTION`. `BEGIN` es un delimitador; la transacción la controla el llamante. `DO` sirve para scripts administrativos puntuales sin crear una función. |
| T2 | `%TYPE`: tipo de una columna, se adapta si cambia. `%ROWTYPE`: una fila de la tabla. `record`: toma la forma de lo asignado. Se reinicializan en cada entrada al bloque. |
| T3 | Sin STRICT: 0 filas = NULL, varias = la primera sin error. Con STRICT: `NO_DATA_FOUND` / `TOO_MANY_ROWS`. Convierte anomalías en errores. PL/SQL falla por defecto. |
| T4 | La sentencia `CASE` da error `CASE_NOT_FOUND`; la expresión devuelve NULL. `FOUND` indica si hubo filas; `ROW_COUNT` cuántas. |
| T5 | Al crear: texto con comprobación sintáctica. Primera llamada: compila y cachea por sesión. Cada SQL se prepara en su primera ejecución, así que los errores se detectan tarde. `plpgsql_check`. |
| T6 | Sentencias preparadas con variables como parámetros: 5 planes personalizados y luego genérico. "Rápida al principio, lenta después". `plan_cache_mode` por función. `EXECUTE` no se cachea. |
| T7 | Coste fijo por sentencia multiplicado por las filas, frente a un solo recorrido. PL/pgSQL debe orquestar SQL por conjuntos. |
| T8 | Una variable y una columna con el mismo nombre. `error` (defecto), `use_variable`, `use_column` (`#variable_conflict`). Usar prefijos `p_`/`v_` y calificar columnas. |
| T9 | No se integra; usa COST 100 y ROWS 1000; se ejecuta por fila. Mejor un join, una subconsulta o una función SQL integrable. |
| P1 | a) Asigna la primera de forma no determinista, sin error. b) `NO_DATA_FOUND`. c) Saldo suficiente o cuenta existente de forma atómica. d) `CASE_NOT_FOUND`. e) Al terminar la función; en el tuplestore (memoria y luego disco). |
| P2 | a) Inyección: `= $1 USING p_nombre`. b) Inyección por identificador: `format('%I')`. c) Lista blanca. d) Se ejecuta con los privilegios del propietario. e) Para la estructura (tablas, columnas, DDL); los valores, siempre con `USING`. |
| P3 | a) Frontera fila a fila: un único `UPDATE`. b) Arreglo con `unnest` en una sola llamada. c) Plan genérico con datos sesgados: `plan_cache_mode = force_custom_plan`. d) Compilación de funciones y preparación de planes por sesión: usar un pooler. e) SQL por conjuntos, C, PL/Python, tipos sin modificador. |
| P4 | a) Puede desactivarse (`check_asserts = off`); validar con `IF` + `RAISE`. b) Ocultamiento, desajuste de `INTO`, varias filas sin STRICT; como errores en desarrollo y advertencias en producción. c) `plprofiler` o `plpgsql_check` (perfil) y `pldebugger`. d) Conflicto variable/columna: renombrar con `p_` y calificar. |
| P5 | a) No: cursor implícito por lotes. b) El ligado tiene consulta fija; el no ligado la recibe al abrir (estática o dinámica); el devuelto permite al llamante hacer `FETCH` por partes en la transacción. c) `FOR` sobre `pg_tables` con `EXECUTE format('ANALYZE staging.%I', …)`. d) PL/SQL da error sin filas; en PL/pgSQL cada bloque `EXCEPTION` crea una subtransacción. |
