# Examen diario — Semana 11, Día 4: Aislamiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 11, Día 4: *Aislamiento*), `FUNDAMENTALS/S11D4_AISLAMIENTO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y operativo):**
  - Serializabilidad y formas de lograrla (S2PL, ejecución en serie, SSI).
  - Catálogo de anomalías (P0, P1, P4, P2, A5A, P3, A5B, anomalía de solo lectura).
  - Aislamiento de instantánea y la regla del primer confirmador.
  - Niveles del estándar frente a lo que ofrece cada motor, con su matriz de anomalías; la instantánea por sentencia y el patrón leer-calcular-escribir.
  - Implementación de cada nivel en ambos motores (`40001`, `ORA-08177`, `INITRANS`).
  - SSI: bloqueos `SIRead`, antidependencias rw, estructura peligrosa, promoción y falsos positivos; `SERIALIZABLE READ ONLY DEFERRABLE`.
  - Instantáneas dentro de funciones (VOLATILE frente a STABLE; SQL dentro de PL/SQL); aislamiento en réplicas.
  - Sesgo de escritura paso a paso; actualización perdida en cada nivel; fantasmas en lectura confirmada y reinicio de Oracle.
  - Técnicas para evitar anomalías en lectura confirmada; lógica de reintento; coste de cada nivel; elección del nivel; relación con los bloqueos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Locks, modos de bloqueo y deadlocks en detalle → Semana 11, Día 5.
  - PL/pgSQL y PL/SQL avanzados → Semana 12.
  - Transacciones complejas → Semana 13, Día 4.
  - Internals de MVCC → Semana 28; consistencia de lectura y locks en Oracle → Semana 33.
  - Índices (GiST para `EXCLUDE`) → Semana 35; planes → Semana 36.
  - `pg_dump` y Data Pump → Semana 40; réplicas → Semanas 44 y 47.
  - No se pide escribir código de aplicación.

---

## Sección teórica

1. ¿Qué significa que una ejecución concurrente sea serializable? Compara S2PL, la ejecución en serie y SSI en funcionamiento y coste.

2. Explica las anomalías lectura sucia, actualización perdida, lectura no repetible, sesgo de lectura, fantasma y sesgo de escritura.

3. Explica el aislamiento de instantánea y la regla del primer confirmador. ¿Qué anomalías previene y cuáles no? ¿Por qué no es serializable?

4. Compara lo que exige el estándar para cada nivel con lo que ofrecen PostgreSQL y Oracle. ¿Por qué el `SERIALIZABLE` de Oracle no es serializable en sentido estricto? ¿Qué ocurre si se pide `REPEATABLE READ` en Oracle o `READ UNCOMMITTED` en PostgreSQL?

5. ¿Por qué el patrón "leer en una sentencia, calcular en la aplicación y escribir en otra" es inseguro en lectura confirmada? ¿Es un defecto de la base de datos?

6. Explica los componentes de SSI: bloqueos `SIRead`, antidependencias rw y la estructura peligrosa. ¿Por qué hay falsos positivos y qué los aumenta?

7. Explica `SERIALIZABLE READ ONLY DEFERRABLE`. ¿Para qué casos es ideal?

8. ¿Con qué instantánea se ejecuta el SQL dentro de una función en cada motor? ¿Qué implica en Oracle para la lectura consistente de una consulta que llama a funciones PL/SQL?

9. Explica los requisitos de una lógica de reintento correcta y por qué en SSI un reintento tras un error `40001` no falla por el mismo conflicto.

---

## Sección práctica

**Ejercicio 1. Clasificar anomalías y niveles.** Identifica la anomalía y el nivel mínimo que la evita en cada motor:

a) Un informe lee el saldo de la cuenta A, otra transacción transfiere de A a B y confirma, y el informe lee el saldo de B: el total no cuadra.
b) Dos procesos leen un stock de 10, restan en la aplicación y escriben 9.
c) Dos médicos de guardia se dan de baja a la vez y la guardia queda vacía.
d) Una transacción cuenta los pedidos pendientes dos veces y obtiene números distintos porque otra insertó pedidos.
e) Una transacción de solo lectura ve un estado incompatible con cualquier orden en serie de dos transacciones de escritura.

**Ejercicio 2. Sesgo de escritura paso a paso.** Para el caso de los médicos de guardia:

a) Describe la secuencia de las dos transacciones y por qué ninguna detecta conflicto en aislamiento de instantánea.
b) Explica cómo SSI detecta el ciclo de antidependencias en PostgreSQL `SERIALIZABLE`.
c) Propón dos soluciones en lectura confirmada que funcionen en ambos motores.
d) ¿Qué técnica usarías en Oracle, dado que su `SERIALIZABLE` no lo evita?
e) ¿Qué ocurre si una de las rutas de código no aplica la técnica elegida?

**Ejercicio 3. Actualización perdida en cada nivel.** Completa el comportamiento:

a) `UPDATE cuenta SET saldo = saldo - 30 WHERE id = 1` en lectura confirmada en ambos motores.
b) `SELECT saldo` → cálculo en la aplicación → `UPDATE ... SET saldo = :valor` en lectura confirmada y en los niveles con detección.
c) `SELECT ... FOR UPDATE` → cálculo → `UPDATE`.
d) Concurrencia optimista con columna de versión.
e) ¿Por qué Oracle reinicia sentencias en lectura confirmada y PostgreSQL no? ¿Qué diferencia sutil produce en un `UPDATE ... WHERE estado = 'PENDIENTE'`?

**Ejercicio 4. Diagnóstico.** Indica la causa y la acción:

a) Una aplicación en PostgreSQL `SERIALIZABLE` sufre muchos errores `40001` en transacciones largas que hacen exploraciones secuenciales.
b) En Oracle `SERIALIZABLE`, aparece `ORA-08177` con frecuencia en tablas con muchas transacciones por bloque.
c) Una consulta en una réplica de PostgreSQL falla con `cannot use serializable mode in a hot standby`.
d) Un informe de Oracle que llama a funciones PL/SQL que consultan otras tablas devuelve totales incoherentes.
e) Tras introducir reintentos automáticos, un proceso envía correos duplicados.
f) Una transacción `SERIALIZABLE` convive con otra en `READ COMMITTED` que modifica los mismos datos. ¿Están garantizadas las propiedades serializables?

**Ejercicio 5. Elegir el nivel.** Recomienda el nivel o la técnica y justifica:

a) OLTP general con actualizaciones atómicas y restricciones bien diseñadas.
b) Un informe financiero que debe ver un estado coherente de varias tablas, en cada motor.
c) Reglas de negocio entre filas difíciles de proteger con bloqueos, en PostgreSQL.
d) Una exportación lógica consistente en cada motor.
e) Un proceso por lotes de seis horas.
f) Reservas de salas que no deben solaparse.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Equivale a algún orden en serie. S2PL: bloqueos hasta el final, las lecturas bloquean y hay deadlocks. Serie: sin concurrencia. SSI: MVCC + detección con abortos y falsos positivos. |
| T2 | Definiciones correctas según el catálogo del material. |
| T3 | Instantánea por transacción; la segunda escritura sobre la misma fila falla. Previene P0, P1, P2, A5A, P3 (en lecturas) y P4. No previene A5B ni la anomalía de solo lectura (escrituras en filas distintas sin conflicto). |
| T4 | El estándar marca mínimos. PG: RU = RC, RR = SI sin fantasmas, SER = SSI. Oracle: RC y SER = SI con `ORA-08177`. RR no existe en Oracle (error); RU en PG se trata como RC. |
| T5 | La segunda sentencia ve otro estado y sobrescribe; lo causa el patrón de la aplicación, no la base. |
| T6 | SIRead registra lecturas sin bloquear; rw cuando el lector no vio una escritura concurrente; pivote con aristas entrante y saliente cuando el extremo confirmó primero: aborta. Es conservador. Lo aumentan la promoción de bloqueos, las exploraciones secuenciales y las transacciones largas. |
| T7 | Espera una instantánea segura y luego se ejecuta sin bloqueos de predicado ni riesgo de 40001: informes y `pg_dump` largos. |
| T8 | PG: VOLATILE toma instantánea nueva por sentencia; STABLE/IMMUTABLE usan la del llamante. Oracle: cada SQL dentro de PL/SQL obtiene su propio SCN: no hay lectura consistente de sentencia salvo SERIALIZABLE o READ ONLY. |
| T9 | Repetir toda la transacción con las lecturas, límite de intentos, backoff con jitter, no repetir efectos externos (outbox), medir la tasa. Las transacciones con las que colisionó ya terminaron. |
| P1 | a) Sesgo de lectura: RR en PG; SERIALIZABLE o READ ONLY en Oracle. b) Actualización perdida: RR en PG, SER en Oracle (o técnicas en RC). c) Sesgo de escritura: SERIALIZABLE en PG; en Oracle, técnicas explícitas. d) Fantasma: RR en PG; SER en Oracle. e) Anomalía de solo lectura: SERIALIZABLE en PG. |
| P2 | a) Ambos leen 2, modifican filas distintas, sin conflicto de escritura. b) Aristas rw en ambos sentidos: ciclo, aborta con 40001. c) Materializar el conflicto con una fila de turno `FOR UPDATE`, bloqueo de asesoramiento o `DBMS_LOCK`. d) Igual que c). e) La protección falla. |
| P3 | a) Correcto: espera y aplica sobre el último valor. b) RC: pérdida; RR/SER: 40001 / `ORA-08177`. c) Correcto en RC; error si cambió tras la instantánea en los niveles altos. d) Correcto en todos (0 filas = conflicto). e) Oracle reinicia con nueva instantánea; PG reevalúa solo las filas encontradas y no ve filas nuevas que empiezan a cumplir el predicado. |
| P4 | a) Falsos positivos por promoción y exploraciones secuenciales: índices, transacciones cortas, reintentos. b) Conflictos e ITL: `INITRANS` más alto. c) Usar RR o RC en la réplica. d) Cada SQL de la función usa otro SCN: SERIALIZABLE/READ ONLY o reescribir. e) Efectos externos repetidos: después del COMMIT o outbox. f) No: las garantías solo aplican entre transacciones serializables. |
| P5 | a) RC. b) PG: RR o SERIALIZABLE READ ONLY DEFERRABLE; Oracle: READ ONLY o SERIALIZABLE. c) SERIALIZABLE con reintentos. d) `pg_dump` (RR, `--serializable-deferrable`); Data Pump con `FLASHBACK_SCN/TIME`. e) RC para no retener instantáneas. f) `EXCLUDE USING gist` en PG; bloqueos o materialización en Oracle. |
