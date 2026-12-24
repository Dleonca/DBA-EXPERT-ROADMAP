# Examen diario — Semana 54, Día 2: psycopg

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 54, Día 2: *psycopg*), `FUNDAMENTALS/S54D2_PSYCOPG.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de desarrollo seguro):**
  - Conexión, credenciales y varios servidores.
  - Parámetros e identificadores.
  - Transacciones, autocommit y reintentos.
  - Cursores con nombre, `COPY` y pool.
  - Sentencias preparadas y PgBouncer.
  - Tiempos máximos, excepciones y tipos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - python-oracledb → Semana 54, Día 3; reportes → Día 4; API → Día 5.
  - Contenedores para pruebas → Semana 57; operaciones en línea → Semana 71.
  - Python para DBA (Semana 54, Día 1), transacciones, `VACUUM` y replicación se dan por conocidos.

---

## Sección teórica

1. ¿Por qué los valores se pasan como parámetros y no con una *f-string*?

2. ¿Por qué no se puede pasar el nombre de una tabla con `%s`? ¿Qué se usa?

3. ¿Qué ocurre al salir de `with psycopg.connect(...)`, con y sin error?

4. ¿Por qué una herramienta de supervisión debe usar `autocommit=True`?

5. ¿Qué diferencia hay entre un cursor normal y uno con nombre?

6. ¿Cuándo conviene un pool y cuándo basta una conexión?

7. ¿Por qué puede fallar la preparación automática con PgBouncer?

8. ¿Qué tiempos máximos fijarías y qué problema evita cada uno?

9. ¿Qué estado tiene la transacción después de un error y cómo se recupera?

---

## Sección práctica

**Ejercicio 1. Predecir y corregir.** Di qué falla y escribe la versión correcta:

a) `conn.execute(f"SELECT * FROM clientes WHERE nombre = '{nombre}'")`
b) `conn.execute("ANALYZE %s", (tabla,))`
c) `conn.execute("SET statement_timeout = %s", ("30s",))`
d) `conn.execute("VACUUM facturas")` en una conexión nueva por defecto
e) `conn.execute("SELECT * FROM t WHERE id = %s", (5))`

**Ejercicio 2. Escribir una conexión segura.**

a) Conecta al primario entre `db01` y `db02`, con nombre de aplicación y 5 segundos máximos para conectar.
b) Añade límites de sentencia y de bloqueo, y solo lectura por defecto.
c) ¿Dónde pones la contraseña?
d) Haz que las filas lleguen como diccionarios.
e) Escribe la consulta que lista las sesiones de una base que llevan más de N minutos activas, con parámetros.

**Ejercicio 3. Mover datos con transacciones.** Hay que pasar filas antiguas de `eventos` a `eventos_historico`.

a) Escribe la operación como una transacción atómica.
b) Reintenta solo los errores que lo permiten.
c) ¿Por qué el reintento debe rodear toda la transacción?
d) Son 80 millones de filas. ¿Lo harías en una sola transacción? Propón otra forma.
e) ¿Qué ocurre con una transacción anidada si falla el bloque interior y se captura el error?

**Ejercicio 4. Diagnosticar.**

a) Una herramienta consulta cada minuto y aparece siempre como *idle in transaction*. Explica el daño y la corrección.
b) Un script que exporta una tabla de 60 GB se queda sin memoria.
c) Insertar 500.000 filas una a una tarda 25 minutos. Da dos alternativas.
d) A través de PgBouncer en modo transacción aparece un error de sentencia preparada inexistente.
e) Llega una excepción con `sqlstate` 57014. ¿Qué significa y qué revisas?

**Ejercicio 5. Diseñar una herramienta.** Debe ejecutar `VACUUM (ANALYZE)` en las diez tablas con más tuplas muertas.

a) Escribe la consulta que obtiene esquema, tabla y tuplas muertas.
b) Escribe el bucle con identificadores seguros.
c) ¿Qué modo de transacción y qué límites usas?
d) ¿Cómo captas los mensajes del servidor?
e) Falla una tabla por permisos. ¿Cómo sigues y con qué resultado terminas?
f) ¿Qué comprobarías antes para no ejecutarla en una réplica?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El servidor nunca los interpreta como SQL; también maneja los tipos. |
| T2 | Representa un valor; `sql.Identifier`. |
| T3 | Confirma o revierte, y en ambos casos cierra. |
| T4 | Evita transacciones abiertas que frenan la limpieza. |
| T5 | Trae todo al cliente; lee por bloques dentro de una transacción. |
| T6 | Servicio duradero con muchas consultas; script puntual. |
| T7 | La siguiente transacción puede usar otra conexión del servidor. |
| T8 | Conexión, sentencia, bloqueo y transacción inactiva; evitan esperas indefinidas. |
| T9 | Abortada: `rollback()` o bloque `transaction()`. |
| P1 | a) Inyección: `%s`. b) Identificador: `sql.SQL` e `Identifier`. c) `SET` no admite parámetros: `set_config`. d) No admite transacción: autocommit. e) `(5)` no es una tupla: `(5,)`. |
| P2 | a) `host=db01,db02 target_session_attrs=read-write`. b) `options` con `-c`. c) `.pgpass` o certificado. d) `dict_row`. e) `pg_stat_activity`, `state = 'active'` y `make_interval(mins => %s)` o equivalente. |
| P3 | a) `DELETE ... RETURNING` con `INSERT` en `transaction()`. b) `SerializationFailure` y `DeadlockDetected`, con límite y espera. c) El servidor ya la ha revertido entera. d) Lotes por rango, confirmados por separado y repetibles. e) Se vuelve al *savepoint*; la exterior puede continuar. |
| P4 | a) Retiene limpieza y puede guardar bloqueos: autocommit. b) Cursor con nombre o `COPY`. c) `COPY` o `executemany`. d) `prepare_threshold=None` o versión y configuración compatibles. e) Sentencia cancelada: límite de tiempo, cancelación manual o consulta lenta. |
| P5 | a) `pg_stat_user_tables` ordenada por `n_dead_tup`, con `LIMIT 10`. b) `sql.Identifier(esquema, tabla)`. c) Autocommit, límite amplio y `lock_timeout` corto. d) `add_notice_handler`. e) Capturar por tabla, registrar y salir con error. f) `pg_is_in_recovery()`. |
