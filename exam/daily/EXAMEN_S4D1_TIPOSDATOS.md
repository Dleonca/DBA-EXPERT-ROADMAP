# Examen diario — Semana 4, Día 1: Tipos de datos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 4, Día 1: *Tipos de datos*), `FUNDAMENTALS/S4D1_TIPOS_DATOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y de decisión de diseño):**
  - Elementos que definen un tipo; modificadores (longitud, precisión, escala).
  - Longitud fija frente a variable; tipos exactos frente a aproximados; estándar frente a propietario.
  - NULL como ausencia de valor.
  - Familias de tipos en cada motor: numéricos, cadenas, fecha y hora, booleano, binarios y LOB.
  - JSON y XML, otros tipos (UUID, rangos, enumerados) y tipos definidos por el usuario, solo a nivel de identificación.
  - Registro de tipos (`pg_type`, diccionario); representación física de `NUMBER`, `NUMERIC` y fechas.
  - Varlena y TOAST; almacenamiento de NULL; alineación y orden de columnas en PostgreSQL.
  - *Casting* estricto frente a permisivo.
  - Collation y juego de caracteres; zonas horarias; la cadena vacía en Oracle; redondeo.
  - Relación entre tipo e índices; coste de cambiar el tipo de una columna.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Integridad → Semana 4, Día 2.
  - Sintaxis DDL/DML y bloqueos del DDL → Semana 4, Día 3.
  - Restricciones (`CHECK`, `UNIQUE`, claves) en detalle → Semana 4, Día 4.
  - Transacciones → Semana 4, Día 5.
  - Funciones SQL y PL/SQL o PL/pgSQL sobre tipos → Semanas 5 a 8.
  - Parámetros NLS y de sesión en la práctica → Semanas 15 y 19.
  - Páginas, tuplas y TOAST en profundidad → Semana 17, Día 3; Semana 27.
  - Reindexación por cambio de collation → Semana 24, Día 2.
  - Bloques, encadenamiento y migración de filas en Oracle → Semana 34.
  - Tipos de índices (B-tree, GIN, GiST) → Semana 35.
  - JSONB, búsqueda de texto y extensiones como PostGIS y pgvector → Semana 69.
  - `DBMS_REDEFINITION` y operaciones en línea → Semana 71.
  - No se pide escribir DDL.

---

## Sección teórica

1. Explica los cuatro elementos que caracterizan un tipo de dato. ¿Por qué la semántica de comparación de un texto depende de la collation?

2. Explica la diferencia entre tipos **exactos** y **aproximados**. ¿Por qué un tipo de coma flotante nunca debe usarse para importes monetarios?

3. En Oracle, `INTEGER` aparece como `NUMBER(38)` en el diccionario. Explica por qué y qué implica que Oracle no tenga enteros nativos de tamaño fijo en SQL.

4. Explica por qué en Oracle declarar `NUMBER(38)` o `NUMBER(1)` no cambia el espacio que ocupa el valor `7`. ¿Para qué sirve entonces declarar la precisión?

5. Compara `VARCHAR2(20 BYTE)` y `VARCHAR2(20 CHAR)` en una base `AL32UTF8`. ¿Qué ocurre con `n` en `VARCHAR(n)` de PostgreSQL? ¿Por qué en PostgreSQL `TEXT` y `VARCHAR(n)` rinden igual?

6. Compara el `DATE` de Oracle con el `DATE` de PostgreSQL. Explica por qué `timestamptz` de PostgreSQL no guarda la zona horaria y en qué difiere de `TIMESTAMP WITH TIME ZONE` de Oracle.

7. Explica qué es TOAST, cuándo se activa y qué beneficio aporta a las consultas que no leen las columnas grandes.

8. Compara la política de conversión implícita de PostgreSQL y la de Oracle. ¿Qué dos efectos tiene en Oracle comparar una columna de caracteres con un número?

9. ¿Por qué la elección del juego de caracteres es casi irreversible? ¿Qué confusión existe con el nombre `UTF8` en Oracle?

---

## Sección práctica

**Ejercicio 1. Elegir tipos en ambos motores.** Propón el tipo más adecuado en PostgreSQL y en Oracle para cada atributo y justifica la elección:

a) Importe de una factura con dos decimales, hasta 10 millones.
b) Identificador de una tabla de eventos de telemetría con miles de millones de filas.
c) Indicador de "cliente activo".
d) Instante de una transacción en un sistema con usuarios en varios países.
e) Código de país ISO de dos letras.
f) Lectura de un sensor científico donde la velocidad importa más que la exactitud.
g) Fecha de nacimiento.
h) Contrato escaneado en PDF de varios megabytes.

**Ejercicio 2. Predecir resultados.** Explica qué ocurre en cada caso:

a) Se inserta `12345.678` en una columna `NUMERIC(7,2)` y luego `123456.7`.
b) Se guarda `123456` en un `NUMBER(5,-2)` de Oracle.
c) En Oracle, `WHERE fecha_registro = DATE '2026-03-15'` sobre una columna `DATE` con horas distintas de medianoche.
d) En Oracle, se inserta `''` en una columna `VARCHAR2(50) NOT NULL`. ¿Y en PostgreSQL?
e) Se calcula `0.1 + 0.2` en `DOUBLE PRECISION` y en `NUMERIC`.

**Ejercicio 3. Diagnóstico de rendimiento.** Explica la causa según el material y propón la corrección conceptual:

a) En Oracle, `WHERE codigo_cliente = 1001` es lento y falla a veces con `ORA-01722`; `codigo_cliente` es `VARCHAR2` con índice.
b) Una tabla PostgreSQL con 500 millones de filas alterna columnas `BOOLEAN` y `BIGINT` y ocupa más de lo esperado.
c) Una clave primaria con `UUID` v4 provoca inserciones dispersas en el índice.
d) Tras actualizar la biblioteca del sistema operativo, algunas consultas sobre índices de texto devuelven resultados inconsistentes en PostgreSQL.

**Ejercicio 4. Cambiar tipos en producción.** Analiza el coste y el bloqueo de cada cambio:

a) PostgreSQL: ampliar `VARCHAR(50)` a `VARCHAR(100)`.
b) PostgreSQL: cambiar una columna `INTEGER` a `BIGINT` en una tabla de 300 millones de filas.
c) Oracle: ampliar `VARCHAR2(50)` a `VARCHAR2(100)`.
d) Oracle: reducir `VARCHAR2(100)` a `VARCHAR2(30)`.
e) Explica por qué el material concluye que elegir bien el tipo al diseñar es mucho más barato.

**Ejercicio 5. Migración entre motores.** Una aplicación migra de Oracle 19c a PostgreSQL. Identifica el riesgo o la adaptación de cada elemento:

a) Columnas `CHAR(1)` con valores `'S'/'N'` que simulan booleanos.
b) Código que asume que `''` equivale a NULL.
c) Columnas `DATE` usadas para guardar fecha y hora.
d) JSON guardado en `CLOB` con la restricción `IS JSON`.
e) Identificadores `RAW(16)` generados con `SYS_GUID()`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Dominio, operaciones, representación física y semántica de comparación. La collation decide igualdades y orden lingüístico (mayúsculas, tildes, `ñ`). |
| T2 | Exactos sin pérdida; aproximados IEEE 754, donde 0,1 no tiene representación binaria exacta. Se producen errores en sumas y en comparaciones por igualdad. |
| T3 | Los nombres ANSI se traducen a tipos nativos. Un entero es un `NUMBER` con escala 0, de longitud variable. |
| T4 | Base 100 de longitud variable: el tamaño depende del valor. La precisión valida el dominio. |
| T5 | BYTE limita bytes y puede no admitir 20 caracteres multibyte; CHAR limita caracteres, con el tope de 4.000 bytes. En PostgreSQL `n` siempre son caracteres. Misma representación interna: solo cambia la validación del límite. |
| T6 | El `DATE` de Oracle incluye hora hasta segundos; el de PG es solo fecha. `timestamptz` convierte a UTC y muestra en la `TimeZone` de la sesión (8 bytes); Oracle sí guarda la zona (13 bytes). |
| T7 | Por encima de unos 2 KB comprime o trocea en una tabla TOAST con puntero. Las lecturas que no piden esas columnas no tocan la tabla TOAST. |
| T8 | PostgreSQL es estricto (error), con conversiones registradas en `pg_cast`. Oracle es permisivo: convierte la columna, puede dar `ORA-01722` e impide usar el índice normal. |
| T9 | Se fija al crear la base y cambiarlo implica migrar datos. `UTF8` de Oracle es antiguo (CESU-8); se recomienda `AL32UTF8`. |
| P1 | a) `NUMERIC(10,2)` / `NUMBER(10,2)`. b) `BIGINT` o identidad / `NUMBER`. c) `BOOLEAN` / `NUMBER(1)` o `CHAR(1)` + `CHECK` (o `BOOLEAN` desde 23ai). d) `timestamptz` / `TIMESTAMP WITH (LOCAL) TIME ZONE`. e) `CHAR(2)` justificado por longitud fija. f) `DOUBLE PRECISION` / `BINARY_DOUBLE`. g) `DATE` (en Oracle incluye hora 00:00). h) `BYTEA` o large object / `BLOB`, evitando `BFILE` por backups. |
| P2 | a) Redondea a `12345.68`; el segundo da error de desbordamiento. b) `123500`. c) No encuentra las filas con hora distinta de medianoche; usar un rango. d) Oracle lo rechaza (es NULL); PostgreSQL lo acepta. e) `0.30000000000000004` frente a `0.3`. |
| P3 | a) Conversión implícita de la columna: comparar con un literal de texto o corregir el tipo. b) Relleno de alineación: ordenar las columnas de mayor a menor. c) Usar secuencial o UUIDv7. d) La collation de libc cambió: reindexar. |
| P4 | a) Sin reescritura (binariamente compatible). b) Reescribe tabla e índices con `ACCESS EXCLUSIVE`. c) Operación de diccionario. d) Exige que los datos quepan; si no, columna nueva o redefinición. e) Los cambios en producción implican bloqueos, reescrituras y ventanas. |
| P5 | a) Convertir a `BOOLEAN` y documentar la convención. b) PostgreSQL distingue `''` de NULL. c) `timestamp` en PG. d) `JSON` o `JSONB`. e) `UUID` nativo. |
