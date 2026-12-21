# Examen diario — Semana 8, Día 1: PL/SQL en Oracle

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 8, Día 1: *PL/SQL Oracle*), `FUNDAMENTALS/S8D1_PLSQL_ORACLE.md`.
- **Motores involucrados:** Oracle Database. PL/pgSQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de lenguaje, arquitectura y operación introductoria):**
  - Unidades de PL/SQL; estructura de bloque.
  - Sistema de tipos (`PLS_INTEGER`, `BOOLEAN`, `%TYPE`/`%ROWTYPE`, registros); colecciones (arrays asociativos, tablas anidadas, VARRAY).
  - SQL estático (`SELECT INTO` con `NO_DATA_FOUND`/`TOO_MANY_ROWS`, `RETURNING`, DDL no permitido); atributos del cursor implícito; cursores explícitos y `REF CURSOR`; control de flujo.
  - Motor PL/SQL frente a motor SQL y cambios de contexto; transpilador SQL (23ai), a nivel de identificación.
  - Compilación, validación contra el diccionario, estado `VALID`/`INVALID` y vistas del diccionario; compilación interpretada frente a nativa.
  - Dependencias e invalidación; efectos operativos (cascadas, *library cache lock/pin*, `ORA-04021`).
  - PL/SQL en la memoria (shared pool, PGA/UGA, caché de cursores).
  - SQL dinámico (`EXECUTE IMMEDIATE`, `USING`, `DBMS_ASSERT`, `DBMS_SQL`); parámetros de compilación y compilación condicional.
  - Ejecución de una unidad; coste fila a fila; `BULK COLLECT` y `FORALL`; transacciones; entrada y salida (`DBMS_OUTPUT`, `DBMS_APPLICATION_INFO`).
  - `PLS_INTEGER` frente a `NUMBER`; advertencias; seguridad (visión general); paquetes suministrados y herramientas, a nivel de identificación; comparación con PL/pgSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Bloques anónimos en detalle (alcance, `DBMS_OUTPUT`, variables de sustitución) → Semana 8, Día 2.
  - Procedimientos, funciones, `AUTHID` y transacciones autónomas → Semana 8, Día 3.
  - Paquetes y estado de sesión → Semana 8, Día 4.
  - Triggers y excepciones → Semana 8, Día 5.
  - PL/SQL avanzado, cursores avanzados, SQL dinámico y bulk processing en profundidad → Semana 12.
  - Parámetros de instancia → Semana 19; usuarios, roles y privilegios → Semana 21.
  - Diccionario y vistas dinámicas en profundidad → Semana 23; Scheduler → Semanas 23 y 25; estadísticas (`DBMS_STATS`) → Semana 25.
  - Shared pool y PGA en profundidad → Semana 31; cursor sharing y CBO → Semana 32.
  - No se pide escribir código PL/SQL completo.

---

## Sección teórica

1. Enumera las unidades de PL/SQL y cuáles se almacenan en la base de datos. ¿Qué es una unidad de programa almacenada?

2. Explica por qué `PLS_INTEGER` es preferible a `NUMBER` para contadores e índices. ¿Qué diferencia de límite tiene `VARCHAR2` en PL/SQL respecto a SQL? ¿Desde cuándo existe `BOOLEAN` en SQL?

3. Compara arrays asociativos, tablas anidadas y VARRAY: índice, tamaño, uso en SQL y uso típico.

4. Explica el comportamiento de `SELECT ... INTO` ante cero o varias filas en PL/SQL. ¿Qué atributos ofrece el cursor implícito `SQL`? ¿Por qué el DDL requiere SQL dinámico?

5. Explica la arquitectura de dos motores (PL/SQL y SQL) y el concepto de **cambio de contexto**. Enumera tres formas de reducir su coste.

6. Describe el proceso de compilación de una unidad almacenada. ¿Qué ocurre si la compilación falla? ¿Qué vistas del diccionario usa el DBA para ver el código, los errores y las dependencias?

7. Explica el seguimiento de dependencias de grano fino y la recompilación automática. ¿Qué efectos operativos tienen las invalidaciones (cascadas, esperas de *library cache lock/pin*, `ORA-04021`) en un sistema activo?

8. Explica dónde reside en memoria el código compilado, las variables locales y el estado de los paquetes. ¿Por qué un `BULK COLLECT` sin `LIMIT` es un riesgo para la PGA?

9. Explica la diferencia entre compilación interpretada y nativa. ¿Por qué la compilación nativa no acelera el SQL?

---

## Sección práctica

**Ejercicio 1. Procesamiento masivo.** Un proceso recorre un millón de pedidos pendientes y, para cada uno, ejecuta un `UPDATE` con un cálculo.

a) Explica el coste de la versión fila a fila en cambios de contexto y en undo/redo.
b) Si el cálculo puede expresarse en SQL, ¿cuál es la mejor solución?
c) Si cada fila requiere lógica procedural, describe el patrón con `BULK COLLECT ... LIMIT` y `FORALL`. ¿Cuántos cambios de contexto aproximados implica con lotes de 1.000?
d) ¿Por qué `FORALL` no es un bucle? ¿Cuántas sentencias DML puede contener?
e) Con `PLSQL_OPTIMIZE_LEVEL = 2`, ¿qué optimiza automáticamente Oracle en un bucle `FOR` de cursor y qué no?
f) ¿Qué permite `FORALL ... SAVE EXCEPTIONS`?

**Ejercicio 2. SQL dinámico seguro.** Analiza cada caso:

a) Un procedimiento construye `'SELECT * FROM cliente WHERE nombre = ''' || p_nombre || ''''`.
b) Un procedimiento recibe el nombre de una tabla para contar sus filas.
c) Una aplicación concatena los valores en el texto en cada llamada a `EXECUTE IMMEDIATE`. ¿Qué efecto tiene sobre la shared pool?
d) `EXECUTE IMMEDIATE 'CREATE TABLE tmp_carga ...'` en medio de una transacción con cambios pendientes. ¿Qué ocurre?
e) ¿Cuándo es necesario `DBMS_SQL` en lugar de `EXECUTE IMMEDIATE`?

**Ejercicio 3. Diagnóstico operativo.** Indica la causa probable según el material y la acción del DBA:

a) Un procedimiento compiló "con errores" pero aparece en el esquema; al llamarlo, da `ORA-04063`.
b) Tras añadir una columna a `pedido`, unos procedimientos se invalidan y otros no.
c) Un despliegue que recompila un paquete en horario laboral espera indefinidamente y termina con `ORA-04021`; mientras tanto, muchas sesiones esperan en *library cache lock*.
d) Un procedimiento compila con éxito accediendo a una tabla de otro esquema, pero solo cuando el privilegio se concede directamente y no a través de un rol. ¿Por qué?
e) Un proceso de carga consume varios gigabytes de PGA por sesión y llega a `PGA_AGGREGATE_LIMIT`.
f) Un operador quiere ver el progreso de un proceso de seis horas, pero `DBMS_OUTPUT.PUT_LINE` no muestra nada hasta el final.

**Ejercicio 4. Compilación y calidad.** Analiza:

a) ¿Qué detectan las advertencias `PLW-06009` y `PLW-07204` y por qué conviene activarlas en desarrollo?
b) Describe un uso de la compilación condicional para mantener un único código fuente para Oracle 19c y 23ai, y otro para activar trazas de depuración sin coste en producción.
c) ¿Qué conserva `ALTER ... COMPILE REUSE SETTINGS`?
d) ¿Cuándo tiene sentido compilar una unidad en modo nativo?

**Ejercicio 5. Comparación con PL/pgSQL.** Explica las diferencias que encontraría un desarrollador que migra de PL/pgSQL a PL/SQL en:

a) La validación de las sentencias SQL al compilar.
b) `SELECT INTO` sin filas.
c) El lugar donde se guarda el código compilado.
d) El procesamiento masivo.
e) El privilegio `EXECUTE` por defecto.
f) El coste de los bloques `EXCEPTION`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Bloque anónimo (no se almacena), procedimiento, función, paquete, trigger y cuerpo de tipo (se almacenan). Objetos del esquema gestionados como unidades. |
| T2 | Aritmética nativa de 32 bits, más rápida que la decimal en software de `NUMBER`. `VARCHAR2` admite 32.767 en PL/SQL frente a 4.000 en SQL. `BOOLEAN` en SQL desde 23ai. |
| T3 | Asociativo: índice entero o cadena, disperso, en SQL solo si se declara en un paquete, para búsquedas en memoria. Anidada: desde 1, usable en SQL si es tipo de esquema (`TABLE()`). VARRAY: denso, tamaño máximo fijo. |
| T4 | `NO_DATA_FOUND` / `TOO_MANY_ROWS`. `SQL%ROWCOUNT`, `%FOUND`, `%NOTFOUND`, `%ISOPEN`, `%BULK_*`. El SQL estático no admite DDL: `EXECUTE IMMEDIATE`. |
| T5 | El motor PL/SQL envía el SQL al motor SQL; cada transferencia tiene un coste y millones se notan. Reducirlo con SQL por conjuntos, `BULK COLLECT`/`FORALL` y menos llamadas a funciones desde SQL (`PRAGMA UDF`, `WITH FUNCTION`, caché de resultados). |
| T6 | Analiza, resuelve nombres, valida el SQL contra el diccionario, comprueba privilegios directos, genera código y lo guarda. Si falla, se crea `INVALID`. `DBA_SOURCE`, `DBA_ERRORS`, `DBA_OBJECTS`, `DBA_DEPENDENCIES`, `DBA_PLSQL_OBJECT_SETTINGS`. |
| T7 | Solo se invalida lo afectado por el elemento cambiado y se recompila al usarse. Cascadas, recompilaciones concurrentes con esperas, imposibilidad de recompilar en uso (`ORA-04021`): ventanas de despliegue. |
| T8 | Código en la shared pool, compartido; variables locales en la PGA/UGA; estado de paquetes en la UGA. `BULK COLLECT` sin LIMIT carga todo en la PGA. |
| T9 | Interpretado = m-code; nativo = código máquina. Solo acelera la parte procedural; el SQL lo ejecuta el motor SQL. |
| P1 | a) Un millón de cambios de contexto y de ejecuciones, con undo/redo disperso. b) Un único `UPDATE`. c) Fetch por lotes, lógica, `FORALL`: unos 2.000 cambios. d) Es una sentencia con array binding y contiene un único DML. e) El fetch se hace de 100 en 100; los DML internos siguen fila a fila. f) Continuar y recoger errores en `SQL%BULK_EXCEPTIONS` (`ORA-24381` al final). |
| P2 | a) Inyección: `USING`. b) `DBMS_ASSERT`. c) Hard parse por valor: contamina la shared pool. d) COMMIT implícito de lo pendiente. e) Cuando el número o tipo de columnas o binds se desconoce hasta la ejecución. |
| P3 | a) Se creó `INVALID`: revisar `DBA_ERRORS`. b) Dependencias de grano fino. c) No se recompila en uso: ventana de despliegue. d) En unidades con derechos del propietario, los roles no cuentan. e) `BULK COLLECT` sin LIMIT: usar LIMIT. f) `DBMS_OUTPUT` se muestra al final: usar `DBMS_APPLICATION_INFO` y `V$SESSION_LONGOPS`. |
| P4 | a) `OTHERS` sin `RAISE` (error silenciado) y conversión que perjudica el plan. b) `$IF DBMS_DB_VERSION.VERSION >= 23` y `$IF $$depuracion` con `PLSQL_CCFLAGS`. c) Los parámetros con los que se compiló. d) Con mucha lógica procedural, no con mucho SQL. |
| P5 | a) Oracle valida al crear; PG al ejecutar. b) Oracle lanza error; PG da NULL salvo STRICT. c) Shared pool compartida frente a memoria de cada sesión. d) `BULK`/`FORALL` frente a SQL por conjuntos o `unnest`. e) Oracle no concede `EXECUTE` a PUBLIC. f) Oracle sin subtransacción; PG con subtransacción. |
