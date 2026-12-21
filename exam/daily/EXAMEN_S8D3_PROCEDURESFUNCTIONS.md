# Examen diario — Semana 8, Día 3: Procedures y Functions (Oracle)

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 8, Día 3: *Procedures y Functions*), `FUNDAMENTALS/S8D3_PROCEDURES_FUNCTIONS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño, seguridad y rendimiento):**
  - Sintaxis y atributos; procedimientos frente a funciones.
  - Parámetros (`IN`, `OUT`, `IN OUT`, sin tamaño, `%TYPE`, copia y `NOCOPY`); valores por defecto y notación con nombre.
  - Sobrecarga solo en paquetes; formas de invocación.
  - `AUTHID DEFINER` frente a `CURRENT_USER` y por qué no cuentan los roles; `INHERIT PRIVILEGES`, CBAC y `ACCESSIBLE BY`.
  - Privilegios relacionados (`EXECUTE`, privilegios `ANY`); vistas del diccionario (`DBA_PROCEDURES`, `DBA_ARGUMENTS`).
  - Transacciones autónomas: funcionamiento, usos, riesgos (`ORA-06519`, bloqueos mutuos).
  - Reglas de pureza de funciones en SQL (`ORA-14551`, `ORA-14552`, `ORA-04091`).
  - Coste de las funciones en SQL y técnicas (`PRAGMA UDF`, `WITH FUNCTION`, `DETERMINISTIC`, caché de subconsultas, `RESULT_CACHE`, transpilador, macros SQL).
  - `DETERMINISTIC` y `PARALLEL_ENABLE`; caché de resultados; funciones de tabla y `PIPELINED`; macros SQL.
  - Recompilación y dependencias; diseño de interfaces; subprogramas como API; escalada con SQL dinámico; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Paquetes, sobrecarga y estado de sesión → Semana 8, Día 4.
  - Triggers, tabla mutante en triggers y excepciones → Semana 8, Día 5.
  - PL/SQL avanzado y bulk processing → Semana 12.
  - Usuarios, roles, privilegios y profiles → Semana 21.
  - Scheduler → Semanas 23 y 25.
  - Shared pool, result cache en profundidad y PGA → Semana 31; cursor sharing → Semana 32.
  - Índices basados en funciones → Semana 35; paralelismo → Semana 38.
  - Edition-Based Redefinition → Semana 71.
  - No se pide escribir subprogramas completos.

---

## Sección teórica

1. Compara procedimientos y funciones en propósito, retorno, invocación, uso en SQL y control de transacciones. ¿En qué difiere Oracle de PostgreSQL respecto a `COMMIT` en funciones?

2. Explica los modos `IN`, `OUT` e `IN OUT` y su mecanismo de paso por defecto. ¿Por qué los parámetros no admiten restricciones de tamaño? ¿Qué ocurre con los argumentos `OUT` si el subprograma termina con una excepción?

3. Explica `NOCOPY`: ventaja, riesgo y por qué es solo una sugerencia.

4. ¿Por qué no pueden sobrecargarse los subprogramas independientes en Oracle? ¿Dónde sí se permite?

5. Compara `AUTHID DEFINER` y `AUTHID CURRENT_USER`: privilegios efectivos, resolución de nombres, privilegios que necesita quien llama, riesgo principal y uso típico. ¿Por qué no cuentan los roles en el modelo del propietario?

6. Explica `INHERIT PRIVILEGES`, el control de acceso basado en código (CBAC) y `ACCESSIBLE BY`.

7. Explica cómo funciona una transacción autónoma, qué ocurre si termina con cambios pendientes y cuáles son sus usos legítimos y sus riesgos.

8. Explica las reglas de pureza de una función llamada desde SQL y los errores `ORA-14551`, `ORA-14552` y `ORA-04091`.

9. Explica el coste de una función PL/SQL llamada en una consulta sobre millones de filas y describe cuatro técnicas para reducirlo.

---

## Sección práctica

**Ejercicio 1. Diseñar una API segura.** El esquema `VENTAS` tiene las tablas de pedidos y la cuenta `APP_WEB` debe registrar pedidos sin acceso directo a las tablas.

a) Describe el diseño con `AUTHID DEFINER` y los privilegios que necesita cada cuenta.
b) El procedimiento compila con errores porque `VENTAS` accede a una tabla de `MAESTROS` a través de un rol. ¿Por qué y cómo se corrige?
c) ¿Por qué el procedimiento `registrar_pedido` no debería hacer `COMMIT` internamente?
d) Enumera recomendaciones de diseño de la interfaz (prefijos, tipos anclados, notación con nombre, valores por defecto).
e) ¿Qué ventajas e inconvenientes tiene el patrón de "subprogramas como API"?

**Ejercicio 2. Detectar la escalada.** Analiza este procedimiento propiedad de `ADMIN`, con `EXECUTE` concedido a varios usuarios:

```sql
CREATE OR REPLACE PROCEDURE admin.borrar_tabla_temporal (p_nombre VARCHAR2) IS
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE ' || p_nombre;
END;
```

a) Explica la vulnerabilidad.
b) Propón las protecciones del material.
c) ¿Qué riesgo tiene conceder `CREATE ANY PROCEDURE` y `EXECUTE ANY PROCEDURE` al mismo usuario?
d) Un usuario muy privilegiado ejecuta una utilidad `AUTHID CURRENT_USER` creada por un usuario menos privilegiado. ¿Qué mecanismo lo protege?

**Ejercicio 3. Transacciones autónomas.** Analiza:

a) Describe un procedimiento de registro de errores que conserva el registro aunque la operación principal haga `ROLLBACK`.
b) El procedimiento autónomo intenta salir sin `COMMIT`. ¿Qué error ocurre?
c) La transacción principal bloqueó una fila de `cuenta` y el procedimiento autónomo intenta actualizar esa misma fila. ¿Qué ocurre?
d) Un desarrollador usa una transacción autónoma para hacer `COMMIT` dentro de un trigger. ¿Qué indica eso del diseño?
e) ¿Qué inconsistencia puede producir registrar "pedido creado" en una transacción autónoma?

**Ejercicio 4. Funciones en SQL.** Una función `tasa_cambio(moneda, fecha)` lee una tabla de cotizaciones diarias y se usa en una consulta de 20 millones de filas con unas 30 combinaciones distintas por día.

a) ¿Qué coste tiene sin optimizar?
b) Compara `RESULT_CACHE`, `DETERMINISTIC` y la caché de subconsultas escalares para este caso.
c) ¿Puede declararse `DETERMINISTIC`? ¿Qué riesgo tiene declararla así para usarla en un índice?
d) ¿Cómo eliminarías por completo los cambios de contexto reescribiendo la lógica?
e) Si la función intentara insertar un registro de uso, ¿qué error daría al llamarla desde el `SELECT`?

**Ejercicio 5. Funciones de tabla y macros.** Analiza:

a) Compara una función de tabla normal y una `PIPELINED` en memoria, momento de la primera fila y paralelismo.
b) Describe un uso de `PIPELINED` en un proceso ETL dentro de la base.
c) ¿Qué es una macro SQL de tabla y por qué no tiene coste por fila? ¿A qué mecanismo de PostgreSQL equivale conceptualmente?
d) Explica cuatro diferencias entre Oracle y PostgreSQL en los subprogramas (derechos por defecto, roles, sobrecarga, `EXECUTE`).

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Procedimiento = acción, sin retorno, se invoca como sentencia y no se usa en SQL. Función = valor, `RETURN`, se usa en expresiones y en SQL si es pura. Ambos admiten `COMMIT` desde PL/SQL (no desde SQL); en PG, las funciones no. |
| T2 | IN: solo lectura, por referencia. OUT: empieza en NULL, por valor. IN OUT: lee y modifica, por valor. La restricción la impone el argumento real. Con excepción, los OUT no se copian y el llamante conserva sus valores. |
| T3 | Paso por referencia que evita copiar colecciones grandes; si falla a mitad, el argumento queda parcialmente modificado; el compilador puede ignorarla. |
| T4 | El nombre identifica al objeto en el esquema; la sobrecarga solo se permite en paquetes. |
| T5 | DEFINER: privilegios directos del propietario, nombres en su esquema, quien llama solo necesita `EXECUTE`, riesgo de escalada, para APIs. CURRENT_USER: invocador con roles, nombres en ejecución, quien llama necesita privilegios sobre los objetos, riesgo de código malicioso, para utilidades. Los roles cambian por sesión y el código necesita privilegios estables. |
| T6 | `INHERIT PRIVILEGES`: el invocador privilegiado debe permitir que el código del propietario use sus privilegios. CBAC: conceder roles a una unidad de programa. `ACCESSIBLE BY`: lista blanca de llamantes. |
| T7 | Suspende la principal y usa una transacción nueva que no ve los cambios no confirmados; debe terminar con COMMIT/ROLLBACK (si no, `ORA-06519`); lo confirmado persiste aunque la principal revierta. Usos: log, auditoría, contadores. Riesgos: deadlock con la principal, inconsistencias, esquivar restricciones. |
| T8 | Función almacenada con parámetros IN de tipos SQL y retorno SQL. En un SELECT no puede hacer DML (`14551`); en ningún SQL COMMIT ni DDL (`14552`); en DML sobre la tabla no puede leerla ni modificarla (`04091`). |
| T9 | Una ejecución y un cambio de contexto por fila. Técnicas: reescribir en SQL, `PRAGMA UDF`, `WITH FUNCTION`, `DETERMINISTIC`, `(SELECT f() FROM dual)`, `RESULT_CACHE`, transpilador, macros SQL. |
| P1 | a) Procedimientos de `VENTAS` con DEFINER y solo `EXECUTE` para `APP_WEB`. b) Los roles no cuentan: `GRANT` directo a `VENTAS`. c) El llamante debe controlar la atomicidad. d) `p_`, `%TYPE`, `=>`, valores por defecto al final, validar al principio. e) Seguridad, coherencia y rendimiento frente a más código en la base y dependencia del motor. |
| P2 | a) Cualquiera con `EXECUTE` borra tablas a las que llega `ADMIN` o inyecta texto. b) `DBMS_ASSERT`, listas blancas, comprobar el esquema permitido, privilegios mínimos o CURRENT_USER. c) Permite ejecutar código con los privilegios de cualquier usuario. d) `INHERIT PRIVILEGES`. |
| P3 | a) Procedimiento con `PRAGMA AUTONOMOUS_TRANSACTION`, INSERT y COMMIT. b) `ORA-06519`. c) Bloqueo mutuo detectado (deadlock). d) Diseño equivocado. e) Registro confirmado de una operación que se revirtió. |
| P4 | a) 20 millones de llamadas y cambios de contexto. b) `RESULT_CACHE` (entre sesiones, invalidación automática), `DETERMINISTIC` (reutiliza por fetch), caché escalar (pocos valores). c) No: lee una tabla que cambia; en un índice daría valores incorrectos. d) Join con la tabla de cotizaciones. e) `ORA-14551`. |
| P5 | a) Normal: colección completa en PGA, primera fila al final. PIPELINED: en flujo con `PIPE ROW`, primera fila inmediata, paralelizable. b) Cursor de entrada, transformación por fila e `INSERT … SELECT` desde la función. c) Devuelve texto SQL integrado en el análisis; equivale a la integración en línea de PG. d) DEFINER frente a INVOKER; roles no cuentan frente a sí cuentan; sin sobrecarga independiente frente a con sobrecarga; `EXECUTE` solo del propietario frente a PUBLIC. |
