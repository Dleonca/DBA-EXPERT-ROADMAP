# Examen diario — Semana 7, Día 3: Procedimientos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 7, Día 3: *Procedimientos*), `FUNDAMENTALS/S7D3_PROCEDIMIENTOS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño y operación de procedimientos):**
  - Sintaxis, atributos no aplicables y `CALL`.
  - Funciones frente a procedimientos y criterio de elección; parámetros `IN`, `INOUT` y `OUT` (14+).
  - `COMMIT`/`ROLLBACK [AND CHAIN]` dentro de procedimientos; contexto atómico y no atómico y las causas de `invalid transaction termination`.
  - Catálogo (`prokind = 'p'`); implementación del `COMMIT` interno; cursores materializados tras el `COMMIT`.
  - Efectos sobre bloqueos, VACUUM, WAL, réplicas, recuperación y `pg_stat_activity`.
  - Ejecución por lotes y errores; instantánea y aislamiento tras el `COMMIT`; procedimientos anidados.
  - Interacción con controladores (JDBC, psycopg, ORM, `pg_cron`) y con poolers.
  - Tamaño del lote; procesos reanudables e idempotentes; sentencias no admitidas.
  - Seguridad (`SECURITY DEFINER` y `SET` impiden el `COMMIT`; `EXECUTE` a `PUBLIC`); observabilidad; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Triggers → Semana 7, Día 4.
  - Bloques `EXCEPTION`, subtransacciones y reestructuración de errores → Semana 7, Día 5.
  - PL/SQL y transacciones autónomas → Semana 8.
  - Transacciones y aislamiento en profundidad → Semana 11.
  - PL/pgSQL avanzado → Semana 12.
  - Parámetros y logs del servidor → Semana 15; vacuum → Semana 17.
  - Jobs y `pg_cron` → Semana 22, Día 5.
  - WAL y replicación → Semanas 29 y 44; PgBouncer → Semana 50.
  - No se pide escribir procedimientos completos.

---

## Sección teórica

1. Compara funciones y procedimientos en invocación, valor de retorno, conjuntos de filas, control de transacciones y uso en índices o triggers. ¿Cuándo debe elegirse cada uno?

2. Explica los parámetros `IN`, `INOUT` y `OUT` de un procedimiento. ¿Qué devuelve `CALL` cuando hay parámetros de salida? ¿Qué se pasa en la posición de un `OUT`?

3. Explica qué hacen `COMMIT`, `ROLLBACK` y `COMMIT AND CHAIN` dentro de un procedimiento. ¿Se interrumpe la ejecución del código tras un `COMMIT`?

4. Define contexto **atómico** y **no atómico**. Enumera cinco situaciones en las que un `COMMIT` dentro de un procedimiento produce `invalid transaction termination` y explica por qué.

5. Explica cómo implementa PostgreSQL el `COMMIT` dentro de un procedimiento: confirmación, nueva transacción, conservación del estado de PL/pgSQL y cursores.

6. ¿Qué ocurre con un bucle `FOR r IN SELECT ... LOOP ... COMMIT; END LOOP;` respecto a la instantánea de la consulta y a la materialización de sus filas?

7. Describe el efecto de los `COMMIT` intermedios sobre los bloqueos, VACUUM, WAL, réplicas, la recuperación ante una caída y `pg_stat_activity`.

8. En procedimientos anidados, ¿tiene cada procedimiento su propia transacción? ¿Qué confirma un `COMMIT` en un procedimiento interior?

9. ¿Por qué un procedimiento con `SECURITY DEFINER` o con cláusulas `SET` no puede hacer `COMMIT`? ¿Qué implica para el uso de `search_path` en procedimientos por lotes?

---

## Sección práctica

**Ejercicio 1. Diagnosticar `invalid transaction termination`.** Indica en cada caso si el `COMMIT` interno funciona y por qué:

a) En `psql`: `CALL purgar(90);`
b) En `psql`: `BEGIN; CALL purgar(90); COMMIT;`
c) Una aplicación Python con `psycopg` usa la conexión con la configuración por defecto.
d) Una aplicación JDBC con `setAutoCommit(false)`.
e) `SELECT f_lanzar();`, donde la función hace `CALL purgar(90)`.
f) El procedimiento tiene `SET search_path = ventas, public`.
g) El `COMMIT` está dentro de un bloque `BEGIN ... EXCEPTION WHEN OTHERS ... END`.
h) Una tarea de `pg_cron` ejecuta `CALL purgar(90)`.

**Ejercicio 2. Diseñar una purga por lotes.** Debes eliminar 200 millones de registros de log de más de 90 días en una tabla en producción.

a) Explica por qué un único `DELETE` es problemático (bloqueos, VACUUM, WAL, réplicas).
b) Describe el diseño del procedimiento por lotes: selección de cada lote, `COMMIT`, criterio de parada.
c) ¿Cómo elegirías el tamaño del lote? ¿Qué problemas producen los lotes de 1 fila y los de 50 millones?
d) El servidor cae a mitad del proceso. ¿Qué se conserva y qué se pierde? ¿Cómo lo harías reanudable e idempotente?
e) Describe cómo mostrarías el progreso de forma visible desde cualquier sesión.

**Ejercicio 3. Funciones o procedimientos.** Indica qué usarías y justifícalo:

a) Calcular el precio con impuestos para usarlo en un `SELECT`.
b) Un proceso nocturno que recalcula saldos de millones de cuentas confirmando cada 10.000.
c) Una regla para un índice de expresión.
d) Una rutina que devuelve el conjunto de pedidos de un cliente.
e) Una acción que contabiliza un pedido y debe ser atómica con la sentencia que la llama.

**Ejercicio 4. Casos operativos.** Analiza:

a) Un procedimiento nocturno de seis horas se ejecuta a través de PgBouncer en modo transacción. ¿Cambia de conexión a mitad? ¿Qué riesgo existe para las demás conexiones?
b) Se quiere automatizar `VACUUM` y `CREATE INDEX CONCURRENTLY` dentro de un procedimiento. ¿Es posible? ¿Qué alternativas hay?
c) Tras un `COMMIT` interno, el procedimiento quiere usar el nivel `REPEATABLE READ`. ¿Cómo se fija y en qué momento?
d) En `pg_stat_activity`, `query_start` muestra el inicio del `CALL` hace tres horas, pero `xact_start` es de hace dos segundos. ¿Cómo se interpreta?
e) Un proceso por lotes necesita privilegios elevados y confirmaciones intermedias. ¿Qué diseño propone el material?

**Ejercicio 5. Migración desde Oracle.** Un procedimiento PL/SQL recorre un cursor, procesa cada fila dentro de un bloque con manejador de excepciones y hace `COMMIT` cada 1.000 filas; además, usa `PRAGMA AUTONOMOUS_TRANSACTION` para registrar errores.

a) Explica qué partes no funcionan tal cual en PostgreSQL y por qué.
b) ¿Qué diferencia de derechos por defecto existe entre los procedimientos de ambos motores?
c) ¿Cómo se simulan las transacciones autónomas en PostgreSQL según el material?
d) Compara el comportamiento de los cursores tras un `COMMIT` en ambos motores.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La función se usa en expresiones, devuelve un valor o conjunto, no controla transacciones y puede ir en índices o triggers. El procedimiento se invoca con `CALL`, no devuelve valor (sí `INOUT`/`OUT`) y puede hacer `COMMIT`. La función para resultados en consultas o atómicos con la sentencia; el procedimiento para acciones y confirmaciones por partes. |
| T2 | IN de entrada, INOUT de entrada y salida, OUT solo salida (14+). `CALL` devuelve una fila con los valores finales; en los OUT se pasa normalmente NULL. |
| T3 | Confirman o revierten y abren automáticamente una nueva transacción; `AND CHAIN` hereda las características. El código continúa. |
| T4 | No atómico: `CALL` de nivel superior fuera de `BEGIN`, o desde `CALL`/`DO` sin funciones intermedias. Atómico: `BEGIN` explícito, función en la cadena, `SECURITY DEFINER`, `SET`, bloque `EXCEPTION`, driver sin autocommit. |
| T5 | Confirma como al final de una sentencia (WAL y bloqueos), inicia una transacción con instantánea nueva, el intérprete conserva variables y posición, y los cursores `FOR` se vuelven *holdable* materializando las filas restantes. |
| T6 | La consulta usa la instantánea del inicio; en el primer `COMMIT` se materializan todas las filas restantes (memoria o disco) y no ve los cambios posteriores. |
| T7 | Libera bloqueos, VACUUM puede limpiar lo confirmado, un registro y `fsync` por commit, las réplicas aplican por lotes, ante una caída se conservan los lotes confirmados, `xact_start` se renueva y `query_start` no. |
| T8 | No: un `COMMIT` confirma todo lo pendiente de la transacción vigente, incluido lo del procedimiento externo. |
| T9 | No se permite cambiar de transacción con privilegios distintos, y el parámetro se restauraría a mitad. Calificar los objetos y fijar el `search_path` en el rol. |
| P1 | a) Sí. b) No (BEGIN explícito). c) No: autocommit desactivado; activarlo. d) No. e) No: hay una función en la cadena. f) No. g) No (subtransacción). h) Sí. |
| P2 | a) Transacción enorme: bloqueos, VACUUM retenido, pico de WAL y retraso de réplicas. b) Bucle `DELETE … WHERE fecha < límite` con `LIMIT` por clave o ctid, `COMMIT`, salir cuando no haya filas. c) Miles a decenas de miles, objetivo de 0,5–5 s; lotes de 1: un commit por fila; enormes: transacción larga y mucho trabajo perdido. d) Lotes confirmados conservados, el actual perdido; condición de "lo que falta" o tabla de control y recorrido por clave. e) Tabla de progreso confirmada en cada lote, `RAISE LOG`, `application_name`. |
| P3 | a) Función. b) Procedimiento. c) Función IMMUTABLE. d) Función SETOF. e) Función. |
| P4 | a) No cambia de conexión, pero ocupa una conexión del servidor horas: pool dedicado o conexión directa. b) No; usar `psql`/`vacuumdb`/`reindexdb` o `pg_cron` directamente. c) `SET TRANSACTION ISOLATION LEVEL` justo después del `COMMIT`, o `COMMIT AND CHAIN`. d) El `CALL` lleva tres horas y el lote actual empezó hace dos segundos. e) Procedimiento invocador que orquesta funciones `SECURITY DEFINER` acotadas por lote, o un rol con los privilegios necesarios. |
| P5 | a) `COMMIT` dentro de un bloque con `EXCEPTION` no está permitido y no hay `PRAGMA AUTONOMOUS_TRANSACTION`: reestructurar. b) PG usa invocador; Oracle usa definidor. c) Conexiones separadas (dblink, pg_background). d) PG materializa los cursores `FOR` y continúa; en Oracle siguen abiertos con riesgo de `ORA-01555`. |
