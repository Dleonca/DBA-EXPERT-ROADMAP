# Examen diario — Semana 12, Día 2: Cursores

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 12, Día 2: *Cursores*), `FUNDAMENTALS/S12D2_CURSORES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de funcionamiento y operación):**
  - Ciclo de vida de un cursor (parse, bind, execute, fetch, close); resultado fijado en la instantánea de apertura.
  - Tipos de cursor (implícito, explícito, variable de cursor); desplazables y retenidos.
  - PostgreSQL: sentencias preparadas y portales, `pg_cursors`, `cursor_tuple_fraction`, `WITH HOLD` y `SCROLL`.
  - Oracle: cursor compartido (padre e hijos) frente a área privada; *hard parse*, *soft parse* y sin análisis; `OPEN_CURSORS`, `SESSION_CACHED_CURSORS`, caché de PL/SQL y del controlador.
  - Obtención por lotes entre servidor y cliente en cada controlador.
  - Devolver resultados (`refcursor`, `SYS_REFCURSOR`, `DBMS_SQL.RETURN_RESULT`).
  - Cursores de actualización (`FOR UPDATE`, `WHERE CURRENT OF`, `ORA-01002`); *fetch across commit*.
  - Cursores y plan de ejecución (a nivel introductorio); paginación por desplazamiento frente a por clave.
  - Fugas y `ORA-01000`; cursores e instantánea; cursores y pools; cuándo usar cursores explícitos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SQL dinámico → Semana 12, Día 3; PL/SQL avanzado → Semana 12, Día 4; `BULK COLLECT` en detalle → Semana 12, Día 5.
  - SQL tuning, estadísticas y planes → Semana 13.
  - Monitoreo de sesiones y vistas dinámicas → Semanas 22 y 23.
  - Shared pool y library cache en profundidad → Semana 31; parsing y cursor sharing → Semana 32.
  - Índices → Semana 35; PgBouncer y DRCP → Semana 50.
  - No se pide escribir código completo.

---

## Sección teórica

1. Describe las fases del ciclo de vida de un cursor y su nombre en cada motor. ¿Qué fase no existe para un DML?

2. ¿Por qué el resultado de un cursor se fija al abrirlo? ¿Qué consecuencias tiene un cursor abierto durante mucho tiempo en cada motor?

3. Explica la relación entre sentencia preparada y portal en PostgreSQL. ¿Por qué se dice que un portal es un cursor?

4. Explica `cursor_tuple_fraction`. ¿Qué tipo de planes favorece su valor por defecto y cuándo conviene fijarlo en 1,0?

5. Explica cómo se implementa `WITH HOLD` en PostgreSQL y qué problema causa un cursor retenido olvidado.

6. Explica la estructura de los cursores en Oracle (cursor compartido padre e hijos, área privada) y los tres tipos de análisis con su coste. ¿Qué efecto tienen los literales en lugar de variables de enlace?

7. Explica `OPEN_CURSORS` y `SESSION_CACHED_CURSORS`. ¿Qué indican una proporción alta de `parse count (hard)` y una proporción baja de `session cursor cache hits`?

8. Compara el comportamiento por defecto de libpq, el JDBC de PostgreSQL y el JDBC de Oracle al obtener filas. ¿Qué problema tiene cada extremo?

9. Compara cuándo bloquea las filas un cursor `FOR UPDATE` en cada motor. ¿Qué ocurre en Oracle al hacer `COMMIT` con un cursor `FOR UPDATE` abierto?

---

## Sección práctica

**Ejercicio 1. Obtención por lotes.** Una exportación lee 1.000.000 de filas con una latencia de red de 1 ms.

a) Calcula el tiempo de espera de red con lotes de 10 y de 1.000 filas.
b) ¿Qué configurarías en un cliente JDBC de Oracle, en SQL\*Plus y en python-oracledb?
c) Un cliente JDBC de PostgreSQL se queda sin memoria al leer el resultado. ¿Por qué y cómo se corrige? ¿Qué condición exige `setFetchSize`?
d) ¿Qué alternativas tiene libpq y psycopg para leer por partes?
e) ¿Cada cuántas filas obtiene internamente un bucle `FOR` de cursor en PL/SQL?

**Ejercicio 2. Diagnóstico en Oracle.** Indica la causa probable y la acción:

a) Una aplicación Java falla tras horas de funcionamiento con `ORA-01000: maximum open cursors exceeded`.
b) `parse count (hard)` es el 60 % de `parse count (total)` y la shared pool sufre contención.
c) Un proceso recorre un cursor sobre `pedido`, actualiza filas de `pedido` y confirma cada 500; tras dos horas falla con `ORA-01555`.
d) Un proceso abre un cursor `FOR UPDATE`, confirma a mitad y el siguiente `FETCH` falla.
e) ¿Por qué subir `OPEN_CURSORS` no corrige una fuga?

**Ejercicio 3. Diagnóstico en PostgreSQL.** Indica la causa probable y la acción:

a) Un cliente lee muy despacio un resultado grande y `pg_stat_activity` muestra un `backend_xmin` antiguo mientras el bloat crece.
b) Una función devuelve un `refcursor`, pero la aplicación con autocommit no encuentra el cursor al intentar leerlo.
c) Un cursor `SCROLL` consume mucha memoria temporal.
d) Un cursor declarado devuelve las primeras filas rápido, pero leer el resultado completo es más lento que la consulta equivalente sin cursor.
e) Con PgBouncer en modo transacción, la aplicación pierde cursores `WITH HOLD`.

**Ejercicio 4. Devolver resultados y paginar.** Analiza:

a) ¿Cómo devuelve un procedimiento de Oracle un conjunto de resultados a una aplicación? ¿Qué aporta `DBMS_SQL.RETURN_RESULT`?
b) ¿Qué recomienda el material en PostgreSQL para devolver resultados desde la base?
c) Una aplicación web quiere paginar manteniendo un cursor abierto entre peticiones. ¿Por qué no es viable?
d) Compara la paginación por `OFFSET` y por clave.
e) ¿Cuándo es adecuado un cursor del servidor para recorrer un resultado completo?

**Ejercicio 5. Elegir la técnica.** Indica la técnica adecuada y justifícala:

a) Aplicar el mismo cálculo a un millón de filas.
b) Recorrer un resultado en PL/SQL con lógica compleja por fila.
c) Procesar muchas filas en lotes con control de memoria en PL/SQL.
d) Modificar fila a fila con lógica que no cabe en un `UPDATE`.
e) Recorrer un resultado hacia atrás y varias veces.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Parse (Parse / análisis en la library cache), bind (Bind → portal / bind), execute (instantánea / SCN), fetch (Execute con límite o FETCH / fetch por lotes), close. Un DML no tiene fetch (salvo RETURNING). |
| T2 | Usa la instantánea de la ejecución: no ve cambios ajenos posteriores (en Oracle tampoco los propios). PG retiene el horizonte de VACUUM; Oracle necesita el undo desde la apertura (`ORA-01555`). |
| T3 | Sentencia = consulta analizada con plan. Portal = sentencia + valores + estado de ejecución (posición, instantánea). `Execute` con límite deja el portal suspendido: lectura por partes. |
| T4 | Fracción esperada de filas a leer (0,1): planes de arranque rápido. 1,0 si siempre se lee todo el resultado. |
| T5 | Al confirmar, materializa el resto en memoria o disco. Olvidado, ocupa espacio temporal toda la sesión y, con pools, queda en una conexión compartida. |
| T6 | Padre por texto (`SQL_ID`) e hijos por entorno; área privada en UGA/PGA. Hard: optimizar con latches/mutex (alto). Soft: localizar (moderado). Sin análisis: caché (mínimo). Literales: un padre por valor, hard parse constante. |
| T7 | Máximo de cursores abiertos por sesión (`ORA-01000`) y caché de cursores cerrados. Falta de variables de enlace; caché insuficiente. |
| T8 | libpq y JDBC PG cargan todo el resultado (errores de memoria en el cliente); JDBC Oracle lee de 10 en 10 (demasiados viajes de red). |
| T9 | PG bloquea al obtener cada fila; Oracle al abrir, bloquea todo el resultado. Oracle: el COMMIT libera los bloqueos y el siguiente FETCH da `ORA-01002`. |
| P1 | a) 100.000 viajes ≈ 100 s frente a 1.000 viajes ≈ 1 s. b) `setFetchSize`/`defaultRowPrefetch`, `SET ARRAYSIZE`, `arraysize`/`prefetchrows`. c) Carga todo el resultado: `setFetchSize` con autocommit desactivado. d) Modo de fila única o por bloques, `FETCH_COUNT`, cursores con nombre con `itersize`. e) 100. |
| P2 | a) Fuga de cursores: cerrar los recursos en todos los caminos (try-with-resources). b) Literales: variables de enlace. c) Fetch across commit sobre la misma tabla: procesar por conjuntos o por clave, más undo. d) `ORA-01002`: no confirmar con FOR UPDATE abierto. e) Solo retrasa el error. |
| P3 | a) Instantánea retenida: leer rápido y cerrar. b) La transacción implícita terminó: leer en la misma transacción. c) Materialización para retroceder: `NO SCROLL`. d) `cursor_tuple_fraction` favorece el arranque rápido: 1,0. e) Queda en otra conexión del servidor. |
| P4 | a) `SYS_REFCURSOR` OUT; publica cursores sin declararlos como parámetros (migraciones). b) Función de tabla o consulta directa; `refcursor` dentro de una transacción. c) Cada petición puede ir a otra conexión y el cursor retiene instantánea y recursos. d) OFFSET: el coste crece y es inestable; por clave: coste constante con índice y estable. e) Exportaciones o lotes en una misma sesión y transacción. |
| P5 | a) Una sentencia SQL. b) Bucle FOR (cierra solo). c) `BULK COLLECT … LIMIT`. d) `FOR UPDATE` + `WHERE CURRENT OF` (o lotes). e) Cursor desplazable, asumiendo su coste. |
