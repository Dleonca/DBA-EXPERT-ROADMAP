# Examen diario — Semana 7, Día 5: Manejo de excepciones (PostgreSQL)

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 7, Día 5: *Manejo de excepciones*), `FUNDAMENTALS/S7D5_MANEJO_EXCEPCIONES.md`.
- **Motores involucrados:** PostgreSQL. PL/SQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño, funcionamiento y operación):**
  - Niveles de severidad (de `DEBUG` a `PANIC`); códigos `SQLSTATE` y clases; campos de un error.
  - `RAISE` (niveles, `USING`, códigos propios); bloque `EXCEPTION` (condiciones, `OTHERS` y sus exclusiones, `SQLSTATE`/`SQLERRM`, `RAISE;`); `GET STACKED DIAGNOSTICS`.
  - Sistema de errores del servidor; transacción abortada (`25P02`) y alternativas (`SAVEPOINT`, `ON_ERROR_ROLLBACK`).
  - Bloque `EXCEPTION` como subtransacción y sus consecuencias; coste de las subtransacciones (subXID, caché de 64, `pg_subtrans`, `subtransaction_buffers`).
  - Propagación entre funciones y triggers; granularidad de los bloques protegidos.
  - Errores que no conviene capturar; registro persistente y el problema de la reversión; ausencia de `FINALLY`.
  - Antipatrones y patrones correctos; errores de negocio estructurados.
  - Configuración del servidor para el diagnóstico; errores en la aplicación; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Manejo de excepciones en PL/SQL (`RAISE_APPLICATION_ERROR`, `PRAGMA AUTONOMOUS_TRANSACTION`) → Semana 8, Día 5.
  - Transacciones, aislamiento, locks y deadlocks en profundidad → Semana 11.
  - PL/pgSQL avanzado → Semana 12.
  - Parámetros y configuración de logs → Semana 15, Día 4.
  - Monitoreo y vistas de estadísticas → Semana 22.
  - Internals de XID, MVCC y SLRU → Semana 28; logs y mantenimiento → Semana 24, Día 5.
  - No se pide escribir funciones completas.

---

## Sección teórica

1. Explica los niveles de severidad y su efecto. ¿Qué diferencia hay entre un mensaje y una excepción? ¿Qué niveles pueden capturarse en PL/pgSQL?

2. Explica la estructura de un código `SQLSTATE` y por qué las aplicaciones y los manejadores deben decidir según el código y no según el mensaje. Menciona las clases `23`, `40` y `P0`.

3. Enumera los campos de un error de PostgreSQL. ¿Por qué el campo de restricción (`CONSTRAINT_NAME`) es especialmente útil para las aplicaciones?

4. Explica el bloque `EXCEPTION`: formas de la condición, qué errores excluye `OTHERS`, qué ocurre si ningún manejador coincide y qué hace `RAISE;`.

5. Explica qué ocurre en PostgreSQL con la transacción tras un error y qué alternativas existen para continuar dentro de la misma transacción. ¿En qué difiere de Oracle?

6. Explica por qué un bloque con `EXCEPTION` crea una subtransacción y enumera sus seis consecuencias (cambios, variables, bloqueos, transacción principal, `COMMIT`, coste).

7. Explica el coste de las subtransacciones y el problema del desbordamiento de la caché de 64 subXID por proceso. ¿Qué patrones generan muchas subtransacciones?

8. ¿Por qué no deben capturarse en el servidor `40001`, `40P01`, `57014`, los errores `53xxx` ni los `XX`? ¿Dónde debe manejarse cada uno?

9. Explica por qué registrar un error en una tabla desde el manejador y luego relanzarlo no funciona. Describe las opciones reales del material.

---

## Sección práctica

**Ejercicio 1. Analizar bloques.** Para este bloque:

```sql
BEGIN
    INSERT INTO cliente (correo, nombre) VALUES (p_correo, p_nombre);
    INSERT INTO auditoria_alta (correo) VALUES (p_correo);
EXCEPTION
    WHEN unique_violation THEN
        RAISE NOTICE 'El cliente % ya existía', p_correo;
END;
```

a) Describe paso a paso qué ocurre si el primer `INSERT` viola la unicidad.
b) ¿Qué ocurre con el primer `INSERT` si falla el segundo con una violación de unicidad en `auditoria_alta`?
c) ¿Qué ocurre si el segundo `INSERT` falla con `foreign_key_violation`?
d) Una variable local se modificó dentro del bloque antes del error. ¿Conserva su valor en el manejador?
e) *(Ejemplo ilustrativo; no se pide ejecutarlo.)* ¿Qué alternativa evitaría la excepción en el flujo normal?

**Ejercicio 2. Granularidad en un proceso por lotes.** Una carga procesa 500.000 registros y algunos son inválidos.

a) Compara un bloque `EXCEPTION` por registro con un único bloque para todo el bucle: qué se deshace ante un error y qué coste tiene cada uno.
b) Explica por qué el patrón de un bloque por registro puede degradar a todo el servidor en un sistema concurrido.
c) Describe la opción intermedia que propone el material.
d) ¿Qué patrón aplicarías para "procesar lo que se pueda y registrar lo que falle" sin perder el registro de errores?

**Ejercicio 3. Identificar antipatrones.** Explica el problema de cada fragmento o práctica y la alternativa correcta:

a) `EXCEPTION WHEN OTHERS THEN NULL;`
b) Insertar y capturar `unique_violation` para implementar un *upsert*.
c) Reintentar dentro de la función cuando se recibe `serialization_failure`.
d) `IF SQLERRM LIKE '%duplicate key%' THEN ...`
e) Un manejador `WHEN query_canceled THEN ...` que continúa el proceso.
f) Bloques `EXCEPTION` en todas las funciones "por si acaso".

**Ejercicio 4. Diseño de errores de negocio.** Una función `registrar_pago` debe informar a la aplicación cuando el saldo es insuficiente.

a) Describe cómo emitirías el error (nivel, código propio, mensaje, detalle, sugerencia).
b) ¿Qué recomendaciones da el material para elegir códigos propios?
c) ¿Cómo obtendría la aplicación el código y la restricción del error en JDBC y en psycopg 3?
d) Describe el patrón "enriquecer y relanzar" y cuándo es útil.
e) ¿Qué errores debería reintentar la aplicación y cómo?

**Ejercicio 5. Diagnóstico y configuración.** Analiza:

a) En `psql`, tras un error dentro de `BEGIN`, todas las sentencias devuelven `current transaction is aborted`. ¿Qué código es y cómo se continúa?
b) ¿Qué parámetros configurarías para que el log registre la sentencia que falló, el `SQLSTATE`, el usuario y la aplicación, y para facilitar el análisis automatizado?
c) ¿Por qué se recomienda `lc_messages` en inglés en los servidores?
d) Las sentencias que fallan no aparecen en `pg_stat_statements`. ¿Dónde se analizan y qué indicadores de `pg_stat_database` ayudan?
e) Código migrado desde Oracle depende de conservar los cambios previos de un bloque cuando se captura un error. ¿Qué ocurre en PostgreSQL y por qué?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | DEBUG/LOG/INFO/NOTICE/WARNING continúan la ejecución; ERROR aborta la sentencia y la transacción; FATAL cierra la sesión; PANIC reinicia el servidor. Mensajes: continúan; excepciones: interrumpen. Solo ERROR es capturable. |
| T2 | Dos caracteres de clase y tres de condición. Los mensajes cambian con la versión y `lc_messages`; los códigos son estables. 23 = integridad, 40 = reversión, P0 = PL/pgSQL. |
| T3 | Severidad, SQLSTATE, mensaje, detalle, sugerencia, contexto, posición y objetos. La restricción permite mapear a un mensaje de negocio sin analizar el texto. |
| T4 | Nombre, clase, `SQLSTATE 'x'` u `OTHERS` (excluye `57014` y `P0004`). Sin coincidencia se propaga. `RAISE;` relanza el error original. Un error dentro del manejador se propaga. |
| T5 | La transacción queda abortada (`25P02`) y el `COMMIT` responde ROLLBACK. Alternativas: `SAVEPOINT` y `ROLLBACK TO`, bloque `EXCEPTION`, `ON_ERROR_ROLLBACK`. Oracle revierte solo la sentencia. |
| T6 | Savepoint implícito: se deshacen los cambios del bloque, las variables se conservan, se liberan los bloqueos del bloque, la transacción principal sigue, no se permite `COMMIT`/`ROLLBACK`, y el coste se paga siempre. |
| T7 | Creación, subXID si escribe (`pg_subtrans`). Más de 64 subtransacciones abiertas desbordan la caché y las demás sesiones consultan `pg_subtrans` (contención). `subtransaction_buffers` (17+). Patrones: bloque en un bucle, funciones por fila, autosave o `ON_ERROR_ROLLBACK`. |
| T8 | 40001/40P01: repetir la transacción completa con nueva instantánea desde la aplicación. 57014: respetar la cancelación. 53xxx: el manejador también fallará; propagar y alertar. XX: propagar y escalar. |
| T9 | Al relanzar, la transacción aborta y el INSERT del log se revierte. Opciones: registrar sin relanzar (estado de retorno), `RAISE LOG`/`WARNING`, conexión independiente (dblink, pg_background), registrar en la aplicación. |
| P1 | a) Subtransacción, 23505, se revierte lo hecho, el manejador emite NOTICE y continúa. b) Se deshace también el primer INSERT y se ejecuta el manejador. c) No hay manejador: se revierte la subtransacción y el error se propaga. d) Sí. e) `INSERT … ON CONFLICT`. |
| P2 | a) Por registro: solo se pierde ese, pero hay 500.000 subtransacciones. Global: barato, pero todo o nada. b) Desbordamiento de subXID y consumo de XID: contención en `pg_subtrans`. c) Lotes con reintento por elemento solo en el lote que falla. d) Bloque por elemento con registro sin relanzar (el log en la transacción principal persiste porque no se relanza) o validar antes. |
| P3 | a) Silencia todo: capturar condiciones concretas. b) Una subtransacción por operación: `ON CONFLICT`. c) No resuelve nada: reintentar desde la aplicación. d) Mensaje frágil: usar SQLSTATE o CONSTRAINT_NAME. e) Anula `statement_timeout` y la cancelación del DBA. f) Coste sin beneficio y errores ocultos. |
| P4 | a) `RAISE EXCEPTION … USING ERRCODE = 'código propio', DETAIL, HINT`. b) No terminar en `000`, evitar las clases del sistema, reservar una clase y documentarla. c) `getSQLState()`/`getServerErrorMessage()`; `e.sqlstate`, `e.diag.constraint_name`. d) Añadir contexto (qué elemento) y relanzar, útil en lotes. e) 40001/40P01 repitiendo la transacción completa con límite; 55P03 según el caso. |
| P5 | a) 25P02: ROLLBACK, o savepoints / `ON_ERROR_ROLLBACK`. b) `log_min_error_statement = error`, `log_line_prefix` con `%e %u %a %m %p`, `log_error_verbosity`, `csvlog`/`jsonlog`. c) Facilita búsquedas y herramientas. d) En el log; `xact_rollback`, `deadlocks`, `conflicts`. e) PG deshace todo el bloque (subtransacción); Oracle solo la sentencia: reestructurar. |
