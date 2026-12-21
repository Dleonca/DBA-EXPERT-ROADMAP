# Examen diario — Semana 8, Día 5: Triggers y excepciones (Oracle)

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 8, Día 5: *Triggers y excepciones*), `FUNDAMENTALS/S8D5_TRIGGERS_EXCEPCIONES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño, funcionamiento y operación):**
  - Tipos de triggers (DML, `INSTEAD OF`, compuestos, de sistema DDL y de eventos).
  - Momento, nivel y eventos; `:NEW`/`:OLD`; predicados condicionales; orden de ejecución y `FOLLOWS`/`PRECEDES`.
  - Triggers compuestos; triggers de sistema y funciones de atributos de evento; `ADMINISTER DATABASE TRIGGER`.
  - Tipos de excepciones; excepciones predefinidas; `RAISE`, `RAISE_APPLICATION_ERROR` y `PRAGMA EXCEPTION_INIT`.
  - Información del error (`SQLCODE`, `SQLERRM`, `FORMAT_ERROR_STACK`, `FORMAT_ERROR_BACKTRACE`, `UTL_CALL_STACK`).
  - Restricciones de los triggers (`ORA-04092`); tabla mutante (`ORA-04091`) y sus soluciones.
  - Reinicio de sentencias y triggers ejecutados más de una vez; propagación de excepciones.
  - Excepciones y transacciones en Oracle frente a PostgreSQL; errores en triggers (incluido `LOGON`).
  - Usos y alternativas de los triggers; desactivación y comportamiento en cargas; triggers con Data Guard, GoldenGate y EBR, a nivel de identificación.
  - Patrones y antipatrones de manejo de excepciones; registro global con `SERVERERROR`; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Transacciones, aislamiento, reinicio de sentencias y locks en profundidad → Semana 11.
  - PL/SQL avanzado → Semana 12.
  - Alert log → Semana 19, Día 5.
  - Auditoría unificada y profiles → Semana 21.
  - Consistencia de lectura y locks internos → Semana 33.
  - Data Pump y SQL\*Loader → Semanas 24, 25 y 40.
  - Flashback → Semana 43; Data Guard → Semana 47; GoldenGate y replicación lógica → Semana 67.
  - Edition-Based Redefinition → Semana 71.
  - No se pide escribir triggers ni bloques completos.

---

## Sección teórica

1. Enumera los tipos de triggers de Oracle y su uso típico. ¿En qué se diferencia estructuralmente un trigger de Oracle de uno de PostgreSQL?

2. Explica `:NEW` y `:OLD` según la operación. ¿Por qué se escriben sin dos puntos en la cláusula `WHEN`? ¿En qué triggers puede asignarse `:NEW`?

3. Describe el orden de ejecución de los triggers durante una sentencia DML. ¿En qué difiere de PostgreSQL la ejecución de los triggers `AFTER` por fila? ¿Cómo se garantiza el orden entre varios triggers del mismo tipo?

4. Explica el error de **tabla mutante**: qué es una tabla mutante, por qué Oracle prohíbe consultarla en un trigger por fila y qué excepción existe con `INSERT ... VALUES`. ¿Por qué una transacción autónoma no es una solución?

5. Explica cómo un trigger compuesto procesa filas por conjuntos y evita la tabla mutante. ¿Cómo se hacía antes de 11g?

6. Explica por qué un trigger `BEFORE` puede ejecutarse más de una vez por fila. ¿Qué efectos peligrosos produce y qué regla de diseño se deriva?

7. Compara los cuatro tipos de excepciones (predefinidas, internas sin nombre, de usuario, de aplicación) y cómo se captura cada una. ¿Por qué los errores que deben llegar a la aplicación se lanzan con `RAISE_APPLICATION_ERROR` y no con `RAISE` de una excepción de usuario?

8. Explica las reglas de propagación de excepciones: excepciones en la sección declarativa, dentro de un manejador y la imposibilidad de volver al punto del error.

9. Compara el comportamiento de Oracle y PostgreSQL ante un error de sentencia, una excepción capturada en un bloque y una excepción no capturada en una llamada de nivel superior. ¿Por qué el manejador de Oracle "debe decidir"?

---

## Sección práctica

**Ejercicio 1. Tabla mutante.** Se quiere impedir que un empleado gane más que su jefe con un trigger `BEFORE INSERT OR UPDATE OF salario ON empleado FOR EACH ROW` que consulta el salario del jefe en la misma tabla.

a) ¿Qué ocurre en un `UPDATE`? ¿Y en un `INSERT ... VALUES` de una fila?
b) Explica por qué Oracle considera inseguro el resultado.
c) Describe la solución con un trigger compuesto.
d) Enumera otras soluciones del material y descarta la que no es válida.

**Ejercicio 2. Analizar el manejo de excepciones.** Analiza este bloque en Oracle:

```sql
BEGIN
    INSERT INTO cuenta_movimiento (...) VALUES (...);   -- (1) correcto
    UPDATE cuenta SET saldo = saldo - 100 WHERE ...;    -- (2) falla por CHECK
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
```

a) ¿Qué queda pendiente en la transacción? ¿Qué ocurre si después se hace `COMMIT`?
b) Identifica los antipatrones presentes.
c) Propón una versión correcta con `SAVEPOINT`, registro y decisión explícita.
d) ¿Qué ocurriría con el mismo código en PostgreSQL?
e) ¿Qué información debería registrarse para saber en qué línea ocurrió el error?

**Ejercicio 3. Diseño de errores de aplicación.** Un paquete de pagos debe informar a las aplicaciones de "saldo insuficiente" y "cliente bloqueado".

a) Describe cómo lanzar estos errores (rango de códigos, mensaje, tercer argumento).
b) ¿Cómo capturaría otro módulo PL/SQL el error de cliente bloqueado por nombre?
c) ¿Qué recibe la aplicación si se lanza `RAISE e_saldo_insuficiente` y nadie lo captura?
d) Describe un paquete centralizado de errores.
e) Describe el patrón "registrar y relanzar" con transacción autónoma.

**Ejercicio 4. Triggers de sistema y operación.** Analiza:

a) Un trigger `AFTER LOGON ON DATABASE` tiene un error. ¿Qué ocurre con las conexiones y quién puede conectarse igualmente?
b) Diseña un registro global de errores con `AFTER SERVERERROR ON DATABASE`: qué filtrar, cómo escribir y qué vigilar.
c) Un trigger `BEFORE UPDATE` envía un correo con `UTL_SMTP` por cada cambio y algunos clientes reciben dos correos. Explica la causa y la solución.
d) Un DBA desactiva todos los triggers de una tabla con `DISABLE ALL TRIGGERS`. ¿Se desactiva también la integridad referencial, como en PostgreSQL?
e) Una carga con `INSERT /*+ APPEND */` sobre una tabla con triggers habilitados no usa la ruta directa. ¿Por qué?

**Ejercicio 5. Elegir trigger o alternativa.** Indica qué usarías y justifícalo:

a) Asignar la fecha de alta.
b) Generar claves sustitutas (patrón clásico con secuencia y trigger).
c) Calcular un valor derivado de columnas de la misma fila.
d) Historial de versiones de filas para auditoría.
e) Hacer actualizable una vista con joins.
f) Auditar todos los `DROP` en un esquema.
g) Prohibir un `DELETE` de facturas emitidas con un mensaje claro.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | DML, `INSTEAD OF`, compuesto, sistema DDL y eventos (`LOGON`, `SERVERERROR`, etc.), con su uso. En Oracle el cuerpo va dentro de `CREATE TRIGGER`, sin función separada. |
| T2 | INSERT: OLD NULL; UPDATE: antes y después; DELETE: NEW NULL. Es una cuestión de sintaxis del `WHEN`. `:NEW` solo se asigna en BEFORE por fila. |
| T3 | BEFORE sentencia → por fila (BEFORE fila, operación y restricciones, AFTER fila) → diferibles inmediatas → AFTER sentencia. Los AFTER por fila se ejecutan intercalados, no encolados. Orden no garantizado salvo `FOLLOWS`/`PRECEDES`. |
| T4 | Tabla bajo DML (incluidas las cascadas). Estado intermedio: el resultado dependería del orden. `INSERT … VALUES` de una fila no muta. La autónoma no ve los cambios en curso y decide con datos incorrectos. |
| T5 | Acumula claves en AFTER EACH ROW y procesa en AFTER STATEMENT (FORALL), cuando la tabla ya no muta. Antes de 11g: tres triggers y un paquete con estado. |
| T6 | El reinicio de sentencias (write consistency) revierte y reejecuta. Los efectos no transaccionales (autónomas, `UTL_SMTP`/`HTTP`, variables de paquete) se duplican. Los triggers no deben tener efectos externos: encolar en una tabla o AQ. |
| T7 | Predefinidas por nombre; sin nombre con `EXCEPTION_INIT` u `OTHERS`/`SQLCODE`; de usuario por nombre; de aplicación (−20000..−20999) con `EXCEPTION_INIT`. Una excepción de usuario no capturada llega como `ORA-06510` sin mensaje de negocio. |
| T8 | La de la sección declarativa no se captura en el mismo bloque. La de un manejador se propaga al bloque exterior. No se puede volver: usar bloques anidados por iteración. `OTHERS` va al final. |
| T9 | Oracle revierte la sentencia; PG aborta la transacción. Oracle con excepción capturada no revierte el bloque; PG sí (subtransacción). No capturada: Oracle revierte la llamada; PG, la transacción. Cambios parciales: hacer ROLLBACK, relanzar o continuar conscientemente. |
| P1 | a) UPDATE: `ORA-04091`; INSERT de una fila: funciona. b) Estado intermedio dependiente del orden. c) Recoger los ids en AFTER EACH ROW y validar en AFTER STATEMENT. d) Trigger por sentencia, restricción declarativa, lógica en la API; la autónoma no es válida. |
| P2 | a) El INSERT (1) queda pendiente; con COMMIT queda un movimiento sin saldo. b) `OTHERS` sin RAISE, sin ROLLBACK, `DBMS_OUTPUT` como único tratamiento, solo SQLERRM. c) `SAVEPOINT`, `ROLLBACK TO`, registro autónomo y `RAISE`. d) Se revierte todo el bloque (subtransacción). e) `FORMAT_ERROR_BACKTRACE` / `UTL_CALL_STACK`. |
| P3 | a) `RAISE_APPLICATION_ERROR(-200xx, mensaje, TRUE)`. b) `PRAGMA EXCEPTION_INIT` con −200xx. c) `ORA-06510`. d) Catálogo de códigos y mensajes con procedimientos de lanzamiento y registro uniformes. e) Procedimiento autónomo que hace INSERT y COMMIT, seguido de `RAISE`. |
| P4 | a) Impide las conexiones afectadas; los usuarios con `ADMINISTER DATABASE TRIGGER` pueden entrar. b) Filtrar errores esperados (`NO_DATA_FOUND`), escribir con autónoma y un manejador que nunca falle, vigilar el volumen. c) Reinicio de sentencia: encolar y enviar desde otro proceso. d) No: en Oracle las FK no son triggers. e) Con triggers habilitados, la ruta directa no es posible. |
| P5 | a) `DEFAULT` (o `DEFAULT ON NULL`). b) Identidad o `DEFAULT secuencia.NEXTVAL`. c) Columna virtual. d) Flashback Data Archive (o trigger funcional). e) `INSTEAD OF`. f) Trigger de sistema DDL o auditoría unificada. g) Trigger con `RAISE_APPLICATION_ERROR` o lógica en la API. |
