# Examen diario — Semana 2, Día 4: Claves y restricciones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 2, Día 4: *Claves y restricciones*), `FUNDAMENTALS/S2D4_CLAVES_RESTRICCIONES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a nivel conceptual. Se cubren los estados de las restricciones en Oracle (`ENABLE`/`DISABLE`, `VALIDATE`/`NOVALIDATE`) frente a `NOT VALID` en PostgreSQL, `NULLS NOT DISTINCT` (PostgreSQL 15+) y restricciones diferibles.
- **Temas incluidos (nivel conceptual e introductorio):**
  - Superclave, clave candidata, primaria y alternativa.
  - Qué es una restricción declarativa; tipos de integridad (entidad, referencial, dominio, negocio).
  - Las restricciones principales y la precisión sobre `DEFAULT`.
  - Restricciones a nivel de columna frente a nivel de tabla; nombrado explícito.
  - Estados de las restricciones y `DEFERRABLE`.
  - Qué hace el motor en cada escritura; añadir una restricción sobre una tabla con datos.
  - `NULL` en `UNIQUE`; `PRIMARY KEY` frente a `UNIQUE`; `CHECK` frente a `NOT NULL`; `CHECK` entre columnas.
  - Costo de las restricciones frente al costo de no tenerlas.
  - Lectura de los ejemplos ilustrativos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Normalización → Semana 2, Día 5.
  - Tipos de datos, integridad, DDL y restricciones en la práctica (escribir `CREATE`/`ALTER TABLE`) → Semana 4 (Mes 1).
  - Triggers y lógica procedimental para reglas de negocio complejas → Semanas 7 y 8 (Mes 2).
  - Transacciones, ACID y aislamiento → Semana 4, Día 5; Semana 11 (Mes 3).
  - Cargas masivas y operaciones en línea sobre tablas grandes → Semanas 24, 25 y 71.
  - Backup y recuperación → Semanas 40–43 (Mes 10).
  - Diseño de índices → Semana 35 (Mes 9).
  - No se pide escribir DDL.

---

## Sección teórica

1. Explica la jerarquía **superclave → clave candidata → clave primaria → clave alternativa**. ¿Qué hace que una superclave sea, además, clave candidata?

2. ¿Qué distingue a una restricción declarativa evaluada por el motor de una validación hecha en el código de la aplicación? ¿Por qué esa diferencia es importante para la integridad?

3. Explica los cuatro tipos de integridad del material y qué mecanismo principal protege cada uno. ¿Cuándo una regla de negocio excede lo que puede expresar una restricción declarativa?

4. ¿Por qué `DEFAULT` no es, en sentido estricto, una restricción de integridad? ¿Qué ocurre si se inserta explícitamente `NULL` en una columna con `DEFAULT` y `NOT NULL`?

5. Compara las restricciones a nivel de columna y a nivel de tabla. ¿Qué casos exigen el nivel de tabla? ¿Por qué se recomienda nombrar las restricciones?

6. Explica los estados `ENABLE`/`DISABLE` y `VALIDATE`/`NOVALIDATE` de Oracle. ¿Qué ofrece PostgreSQL como mecanismo más cercano y qué no puede hacer?

7. Compara `PRIMARY KEY` y `UNIQUE` en cantidad por tabla, admisión de `NULL`, función e índice asociado.

8. ¿Por qué un `CHECK` no sustituye a `NOT NULL`? Explícalo con la regla de evaluación del estándar SQL.

9. Explica por qué una `UNIQUE` admite varias filas con `NULL` en ambos motores y qué cambia `NULLS NOT DISTINCT` en PostgreSQL 15+.

---

## Sección práctica

**Ejercicio 1. Identificar claves.** La tabla `vehiculo` tiene las columnas `id_vehiculo` (entero interno), `placa`, `numero_chasis`, `marca`, `modelo` y `color`. `placa` y `numero_chasis` son únicas en el negocio.

a) Identifica dos superclaves que no sean claves candidatas.
b) Identifica las claves candidatas.
c) Si eliges `id_vehiculo` como clave primaria, ¿qué claves quedan como alternativas y cómo deben protegerse?

**Ejercicio 2. Elegir la restricción adecuada.** Para cada regla, indica qué restricción (o combinación) la protege y qué tipo de integridad garantiza:

a) Cada empleado debe tener un nombre.
b) El salario no puede ser negativo y debe existir siempre.
c) La fecha de fin de un contrato debe ser posterior a su fecha de inicio.
d) El correo corporativo no puede repetirse, aunque algunos empleados aún no lo tengan.
e) Si no se indica, el estado de un pedido debe ser "PENDIENTE".
f) El total de una factura debe coincidir con la suma de sus líneas.

**Ejercicio 3. Predecir el resultado.** Para una tabla con `estado VARCHAR(10) DEFAULT 'ACTIVO' CHECK (estado IN ('ACTIVO','INACTIVO'))` sin `NOT NULL`, predice qué ocurre en cada caso y justifícalo:

a) Se inserta una fila sin indicar `estado`.
b) Se inserta una fila con `estado = NULL` de forma explícita.
c) Se inserta una fila con `estado = 'BAJA'`.
d) ¿Qué cambiarías para que la columna sea verdaderamente obligatoria?

**Ejercicio 4. Introducir una restricción en producción.** La tabla `movimiento`, con 400 millones de filas, debe empezar a cumplir la regla `monto > 0`. Se sabe que existen algunas filas históricas con monto 0.

a) Explica qué ocurriría al añadir la restricción de forma convencional.
b) Describe cómo la introducirías en PostgreSQL y en Oracle sin validar de inmediato los datos existentes (mecanismo, no sintaxis).
c) ¿Qué riesgo deja esta técnica y qué plan posterior es imprescindible?
d) Si en Oracle se planea desactivar la restricción durante una carga masiva nocturna, ¿qué ventaja y qué riesgo tiene? ¿Cuál sería el enfoque habitual en PostgreSQL?

**Ejercicio 5. Migrar restricciones entre motores.** Un sistema PostgreSQL 16 usa una `UNIQUE` con `NULLS NOT DISTINCT` sobre `codigo_externo` y se va a migrar a Oracle.

a) Explica qué comportamiento se perdería.
b) Propón cómo abordar la diferencia conceptualmente.
c) Enumera otras dos diferencias de restricciones entre motores que el DBA debería revisar en la misma migración.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Superclave = identifica de forma única, aunque sobren atributos. Candidata = superclave mínima. Primaria = la candidata elegida. Alternativas = el resto, protegidas con `UNIQUE`. |
| T2 | La restricción la evalúa el motor en cada escritura y protege el dato frente a cualquier proceso o acceso directo. La validación en la aplicación puede saltarse. |
| T3 | Entidad (PK), referencial (FK), dominio (tipo, `NOT NULL`, `CHECK`, `DEFAULT`, dominios), negocio (`CHECK`, triggers, procedimientos, aplicación). Una regla excede lo declarativo cuando depende de otras filas o tablas o de lógica condicional. |
| T4 | `DEFAULT` asigna un valor si no se proporciona y no rechaza nada. Con `NULL` explícito no se aplica el valor por defecto y `NOT NULL` rechaza la fila. |
| T5 | Columna: una sola columna. Tabla: varias columnas (PK o `UNIQUE` compuestas, `CHECK` entre columnas). Nombrar facilita el diagnóstico y el mantenimiento. |
| T6 | `ENABLE`/`DISABLE` aplica o no la restricción a operaciones nuevas; `VALIDATE`/`NOVALIDATE` indica si los datos existentes la cumplen. PostgreSQL ofrece `NOT VALID` + `VALIDATE CONSTRAINT`, pero no puede deshabilitar temporalmente sin eliminar. |
| T7 | PK: una, sin `NULL`, identificador oficial referenciado por claves foráneas. `UNIQUE`: varias, admite `NULL`, clave alternativa. Ambas crean un índice único automáticamente. |
| T8 | Si la expresión evalúa a `NULL`, el `CHECK` se considera satisfecho. Hacen falta `NOT NULL` y `CHECK` juntos. |
| T9 | Dos `NULL` no se consideran iguales, así que se admiten varios. `NULLS NOT DISTINCT` los trata como iguales y rechaza más de uno. Oracle no tiene equivalente. |
| P1a | Por ejemplo, (`id_vehiculo`, `color`) o (`placa`, `marca`): identifican, pero no son mínimas. |
| P1b | `id_vehiculo`, `placa`, `numero_chasis`. |
| P1c | `placa` y `numero_chasis`, protegidas con `UNIQUE`. |
| P2 | a) `NOT NULL` (dominio). b) `NOT NULL` + `CHECK` (dominio). c) `CHECK` entre columnas a nivel de tabla (negocio o dominio). d) `UNIQUE`, que admite varios `NULL`. e) `DEFAULT` (no es integridad en sentido estricto). f) Excede lo declarativo: trigger, procedimiento o aplicación. |
| P3 | a) Se asigna 'ACTIVO'. b) Se acepta `NULL`: el `DEFAULT` no se aplica y el `CHECK` evalúa a `NULL`, que se considera satisfecho. c) Se rechaza por el `CHECK`. d) Añadir `NOT NULL`. |
| P4a | Validaría todas las filas existentes y rechazaría la operación por las filas con monto 0 (con un coste alto de verificación). |
| P4b | PostgreSQL: `NOT VALID` y validación posterior. Oracle: `ENABLE NOVALIDATE`. Ambos protegen las escrituras nuevas desde ese momento. |
| P4c | Quedan filas antiguas que no cumplen la regla; hay que depurarlas y completar la validación después. |
| P4d | Oracle: `DISABLE`/`ENABLE` acelera la carga a cambio de permitir datos inválidos durante esa ventana. PostgreSQL: eliminar y recrear la restricción, o validar los datos antes de cargar. |
| P5a | Oracle admitiría varias filas con `codigo_externo` nulo. |
| P5b | Reimplementar la regla con otro mecanismo (por ejemplo, lógica adicional o revisar si la columna debería ser `NOT NULL`). No se exige una técnica concreta fuera del material, pero sí reconocer que no hay traducción directa. |
| P5c | Por ejemplo: estados `ENABLE`/`DISABLE`/`NOVALIDATE` frente a `NOT VALID`; `ON UPDATE` en claves foráneas; dominios reutilizables (visto en días anteriores). Se acepta cualquier diferencia respaldada por el material de la semana. |
