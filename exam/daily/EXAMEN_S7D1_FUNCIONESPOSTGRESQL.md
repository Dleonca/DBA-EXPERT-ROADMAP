# Examen diario — Semana 7, Día 1: Funciones en PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 7, Día 1: *Funciones PostgreSQL*), `FUNDAMENTALS/S7D1_FUNCIONES_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño y administración de funciones):**
  - Sintaxis general y cuerpo SQL estándar (14+).
  - Lenguajes, de confianza y sin confianza; modos de argumento; valores por defecto y notación con nombre; tipos de retorno (escalar, compuesto, `SETOF`, `TABLE`, polimórficos).
  - Volatilidad (`IMMUTABLE`/`STABLE`/`VOLATILE`) y el peligro de una falsa inmutabilidad; `STRICT`.
  - Catálogo `pg_proc`; cuerpo como cadena frente a cuerpo estándar (dependencias, `search_path`).
  - `SECURITY DEFINER` y el secuestro del `search_path`; privilegio `EXECUTE` concedido a `PUBLIC`.
  - Atributos para el optimizador: `COST`, `ROWS`, `PARALLEL`, `LEAKPROOF`, `SUPPORT`; `SET` por función.
  - Sobrecarga y resolución de llamadas; *function manager* y coste por fila.
  - Integración en línea (*inlining*) de funciones escalares y de tabla; `Function Scan` y tuplestore.
  - Funciones y transacciones; funciones en índices, columnas generadas y restricciones; volcado y restauración con `search_path` vacío.
  - Funciones del sistema, agregados propios, extensiones y monitoreo, a nivel de identificación; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lenguaje PL/pgSQL en detalle (variables, control de flujo, cursores, SQL dinámico) → Semana 7, Día 2.
  - Procedimientos y control de transacciones → Semana 7, Día 3.
  - Triggers → Semana 7, Día 4; manejo de excepciones → Semana 7, Día 5.
  - PL/SQL de Oracle → Semana 8.
  - PL/pgSQL avanzado, cursores y SQL dinámico → Semana 12.
  - Roles, privilegios y `search_path` como seguridad → Semana 16.
  - Monitoreo (`pg_stat_statements`, `auto_explain`) → Semana 22.
  - Índices de expresión → Semana 35; paralelismo → Semana 38.
  - Backups (`pg_dump`/`pg_restore`) → Semana 40; extensiones → Semana 69.
  - No se pide escribir funciones completas.

---

## Sección teórica

1. Compara los lenguajes `SQL`, `plpgsql` y `C` para escribir funciones. ¿Qué diferencia hay entre un lenguaje de confianza y uno sin confianza, y por qué permitir los sin confianza equivale a dar acceso al servidor?

2. Explica las tres categorías de volatilidad, la promesa de cada una y lo que permite al optimizador. ¿Por qué `WHERE fecha > now() - interval '1 day'` puede usar un índice y la versión con `clock_timestamp()` no?

3. ¿Por qué declarar `IMMUTABLE` una función que no lo es es más grave que dejarla `VOLATILE`? Describe tres consecuencias y pon dos ejemplos de funciones que parecen inmutables pero no lo son.

4. Explica `STRICT`. ¿Qué ventaja tiene y qué efecto puede tener sobre la integración en línea?

5. Compara el cuerpo como cadena (`AS $$ ... $$`) y el cuerpo SQL estándar (`RETURN`/`BEGIN ATOMIC`): almacenamiento, momento de análisis, dependencias y resolución de nombres.

6. Explica `SECURITY DEFINER`, para qué sirve y el riesgo del secuestro del `search_path`. ¿Cómo se protege una función de este tipo? ¿Por qué hay que revocar `EXECUTE` de `PUBLIC`?

7. Explica los atributos `COST`, `ROWS` y `PARALLEL`. ¿Por qué el valor por defecto `PARALLEL UNSAFE` puede perjudicar a una consulta analítica?

8. ¿Qué es la integración en línea de una función SQL? Enumera las condiciones para integrar una función de tabla y explica qué ocurre si la misma función se declara `VOLATILE` o se escribe en PL/pgSQL.

9. Explica la sobrecarga de funciones y cómo resuelve PostgreSQL una llamada. ¿Por qué `CREATE OR REPLACE FUNCTION` con otros tipos de argumento es una fuente de confusión en los despliegues?

---

## Sección práctica

**Ejercicio 1. Elegir la volatilidad.** Indica la volatilidad correcta de cada función y justifícala:

a) Calcula el IVA de un importe con una tasa fija pasada como argumento.
b) Devuelve el nombre del mes de una fecha con `to_char(fecha, 'Month')`.
c) Obtiene la tasa de cambio vigente leyendo una tabla de parámetros.
d) Inserta un registro de auditoría y devuelve su identificador.
e) Convierte un `timestamptz` a `date`.
f) Devuelve `random()` multiplicado por un factor.

¿En cuáles podría crearse un índice de expresión y por qué?

**Ejercicio 2. Diagnóstico de problemas.** Explica la causa probable según el material y la corrección:

a) Un índice de expresión sobre una función declarada `IMMUTABLE` que lee una tabla de categorías devuelve resultados incorrectos tras actualizar la tabla.
b) Una restauración con `pg_restore` falla en una función SQL que usa un nombre de tabla sin calificar.
c) Una consulta analítica grande no se ejecuta en paralelo; llama a una función propia que solo hace cálculos.
d) Una función de tabla escrita en PL/pgSQL devuelve normalmente 5 filas, y los joins posteriores eligen planes malos.
e) Tras un despliegue, la aplicación sigue ejecutando la versión antigua de una función cuyo tipo de argumento cambió de `integer` a `bigint`.
f) Una función PL/pgSQL trivial llamada sobre 10 millones de filas hace la consulta mucho más lenta que escribir la expresión directamente.

**Ejercicio 3. Seguridad.** Una aplicación debe registrar pagos llamando a `registrar_pago()` sin tener `INSERT` sobre la tabla `pagos`.

a) Describe cómo se diseñaría la función (atributo de seguridad, `SET search_path`, nombres calificados).
b) Explica cómo podría un usuario malintencionado explotar la función si no fija el `search_path`.
c) ¿Qué ocurre con el privilegio `EXECUTE` al crearla y qué debe hacer el DBA?
d) ¿Qué cambió en PostgreSQL 15 respecto a crear objetos en el esquema `public`?
e) Un desarrollador pide instalar `plpython3u`. ¿Qué implica para la seguridad?

**Ejercicio 4. Integración en línea.** Para `pedidos_de_cliente(p_cliente bigint) RETURNS SETOF pedido LANGUAGE SQL STABLE AS $$ SELECT * FROM pedido WHERE cliente_id = p_cliente $$`:

a) Describe qué ve el planificador al ejecutar `SELECT * FROM pedidos_de_cliente(4711) WHERE estado = 'PAGADO'`.
b) ¿Qué cambia si se añade `SECURITY DEFINER`, `SET work_mem = '64MB'` o `STRICT`?
c) ¿Qué cambia si se reescribe en PL/pgSQL?
d) ¿Qué nodo del plan indica que la función no se integró y qué estimación usa por defecto?

**Ejercicio 5. Transacciones, monitoreo y comparación.** Analiza:

a) Una función intenta ejecutar `COMMIT` tras procesar cada lote. ¿Qué ocurre y qué alternativa existe?
b) Una función `VOLATILE` produce un error no capturado. ¿Qué pasa con la sentencia y la transacción?
c) El DBA quiere saber qué funciones consumen más tiempo y qué sentencias internas son lentas. ¿Qué parámetros y herramientas configuraría?
d) Una aplicación migra de Oracle a PostgreSQL. Explica las dos diferencias por defecto (seguridad de ejecución y privilegio `EXECUTE`) y su riesgo.
e) ¿Qué requisito de volatilidad exigen las columnas generadas y las claves de particionamiento con expresión, y por qué?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | SQL: integrable, sin variables. PL/pgSQL: procedural. C: máximo rendimiento, pero puede tumbar el servidor. De confianza: sin acceso fuera de la base. Sin confianza (`u`, C): actúa como el usuario `postgres` del sistema operativo y solo lo crean superusuarios. |
| T2 | IMMUTABLE: siempre igual, evaluable al planificar, apta para índices. STABLE: igual durante la sentencia, apta para búsquedas por índice. VOLATILE: sin supuestos, se evalúa por fila. `now()` es STABLE; `clock_timestamp()` es VOLATILE. |
| T3 | PG confía en la declaración: índices con valores antiguos, valores congelados en planes, restauraciones fallidas. Ejemplos: `to_char` con mes (`lc_time`), conversión de `timestamptz` (TimeZone), lectura de tablas, `lower` según collation. |
| T4 | Si hay un argumento NULL no ejecuta la función y devuelve NULL. Puede impedir la integración en línea si la expresión no garantiza el mismo comportamiento. |
| T5 | Cadena: `prosrc`, analizado al ejecutar, sin dependencias, nombres según el `search_path` de cada ejecución. Estándar: `prosqlbody`, analizado al crear, dependencias en `pg_depend`, nombres fijados (como una vista). |
| T6 | Se ejecuta con los privilegios del propietario para permitir algo concreto. Los nombres no calificados se resuelven con el `search_path` del llamante, que puede inyectar objetos. Protección: `SET search_path = pg_catalog, esquema, pg_temp` y calificar. `EXECUTE` se concede a `PUBLIC` por defecto. |
| T7 | COST ordena los filtros (los caros al final); ROWS estima las filas de una SRF (1000 por defecto); PARALLEL SAFE/RESTRICTED/UNSAFE. Una función UNSAFE impide el paralelismo de toda la consulta. |
| T8 | Sustituir la llamada por el cuerpo para optimizar el conjunto. Condiciones: un solo `SELECT`, STABLE/IMMUTABLE, no STRICT, no DEFINER, sin SET. Si no: caja negra, `Function Scan`, tuplestore y ROWS 1000. |
| T9 | La firma es nombre + tipos de entrada (no el retorno). Busca en el `search_path`, filtra por aridad, prefiere coincidencia exacta y luego conversiones implícitas; puede fallar por ambigüedad. Con otros tipos se crea una nueva sobrecarga sin reemplazar la anterior. |
| P1 | a) IMMUTABLE. b) STABLE (lc_time). c) STABLE. d) VOLATILE. e) STABLE (TimeZone). f) VOLATILE. Índice de expresión solo con a). |
| P2 | a) Falsa inmutabilidad: STABLE y sin índice, o reindexar. b) `search_path` vacío en la restauración: calificar, `SET search_path` o cuerpo estándar. c) PARALLEL UNSAFE por defecto: declarar `PARALLEL SAFE`. d) ROWS 1000 por defecto: `ROWS 5`. e) `CREATE OR REPLACE` creó una sobrecarga: eliminar la antigua. f) Coste de llamada por fila y caja negra: función SQL integrable o expresión directa. |
| P3 | a) `SECURITY DEFINER`, `SET search_path` seguro y nombres calificados. b) Crear objetos u operadores homónimos en un esquema prioritario o en `pg_temp`. c) Se concede a PUBLIC: `REVOKE` y `GRANT` al rol adecuado. d) `public` ya no concede `CREATE` a todos. e) Acceso al sistema operativo como `postgres`; solo superusuarios. |
| P4 | a) `pedido WHERE cliente_id = 4711 AND estado = 'PAGADO'` con índices. b) Cualquiera de los tres impide la integración. c) Caja negra. d) `Function Scan`, ROWS 1000. |
| P5 | a) Error: las funciones no controlan transacciones; usar `PROCEDURE` + `CALL` (11+). b) Falla la sentencia y la transacción queda abortada. c) `track_functions`, `pg_stat_user_functions`, `pg_stat_statements.track = all`, `auto_explain.log_nested_statements`. d) PG usa invoker y `EXECUTE` a PUBLIC; Oracle usa definer y solo el propietario: riesgo de exponer funciones o de cambiar privilegios efectivos. e) IMMUTABLE: el valor se guarda o determina la partición y debe ser estable. |
