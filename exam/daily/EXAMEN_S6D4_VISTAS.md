# Examen diario — Semana 6, Día 4: Vistas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 6, Día 4: *Vistas*), `FUNDAMENTALS/S6D4_VISTAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño, funcionamiento y administración):**
  - Funciones de las vistas en un sistema empresarial; sintaxis y opciones por motor.
  - Vista frente a tabla derivada, CTE y vista materializada; clasificación de vistas.
  - Vistas actualizables y triggers `INSTEAD OF`, a nivel de propósito; `WITH CHECK OPTION` (cascaded/local) y `WITH READ ONLY`.
  - Almacenamiento: `pg_rewrite` con el árbol analizado frente al texto con estado `VALID`/`INVALID` en Oracle; expansión de `SELECT *`.
  - Vistas de join con clave preservada en Oracle; actualización automática en PostgreSQL 9.3+.
  - Vistas del diccionario de datos.
  - Expansión y fusión de vistas; cuándo no se fusionan; `CREATE OR REPLACE`; DML a través de vistas; vistas anidadas.
  - Privilegios del propietario frente al invocador (`security_invoker`, `BEQUEATH`); relación con RLS y VPD.
  - Filtración de datos y `security_barrier`/`LEAKPROOF`.
  - Dependencias e invalidación (`utlrp.sql`); vistas como capa de compatibilidad; restricciones sobre vistas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vistas materializadas → Semana 6, Día 5.
  - Programación de triggers `INSTEAD OF` → Semanas 7 y 8.
  - Roles, `GRANT`/`REVOKE` y privilegios en la práctica → Semanas 16 y 21.
  - Catálogos y diccionario como monitoreo → Semanas 22 y 23.
  - Planes de ejecución → Semanas 36 y 37.
  - Seguridad avanzada: RLS y VPD en profundidad → Semanas 65 y 72.
  - Edition-Based Redefinition y operaciones en línea → Semana 71.
  - JSON y vistas de dualidad → Semana 69.
  - No se pide escribir DDL.

---

## Sección teórica

1. ¿Qué es una vista y por qué se la llama tabla virtual? Enumera cuatro funciones que cumple en un sistema empresarial.

2. ¿Qué hace a una vista actualizable? Enumera los elementos que impiden la actualización directa y el mecanismo que permite actualizar vistas que no lo son por naturaleza.

3. Explica `WITH CHECK OPTION`, sus variantes `CASCADED` y `LOCAL`, y `WITH READ ONLY`. ¿Por qué es importante cuando la vista se usa como seguridad por filas?

4. Compara cómo almacenan las vistas PostgreSQL y Oracle. Explica las consecuencias de cada enfoque al renombrar una tabla, al cambiar el tipo de una columna y al eliminar una tabla base.

5. ¿Qué significa que `SELECT *` en una vista se expande al crearla? ¿Qué ocurre al añadir columnas a la tabla base?

6. Explica el concepto de tabla de **clave preservada** en una vista de join de Oracle. En la vista `pedido JOIN cliente`, ¿qué tabla puede modificarse y por qué?

7. Explica cómo se expande y fusiona una vista al consultarla. ¿Por qué una vista simple no tiene coste de rendimiento? ¿Cuándo no se fusiona?

8. Explica el modelo de privilegios del propietario (*definer rights*). ¿Qué cambia `security_invoker` en PostgreSQL 15+? ¿Qué requisito tiene el propietario para conceder acceso a la vista a terceros?

9. Explica cómo una vista de seguridad puede filtrar datos mediante una función de usuario y cómo lo evitan `security_barrier` y `LEAKPROOF` en PostgreSQL.

---

## Sección práctica

**Ejercicio 1. Actualizabilidad.** Indica si cada vista es actualizable directamente en cada motor y justifícalo:

a) `SELECT pedido_id, cliente_id, total FROM pedido WHERE estado = 'PAGADO'`
b) `SELECT cliente_id, SUM(total) AS total FROM pedido GROUP BY cliente_id`
c) `SELECT p.pedido_id, p.total, c.nombre FROM pedido p JOIN cliente c ON c.cliente_id = p.cliente_id` (se intenta modificar `p.total` y luego `c.nombre`).
d) `SELECT pedido_id, total * 1.19 AS total_iva, fecha FROM pedido` (se intenta modificar `fecha` y luego `total_iva`).
e) Una vista con `UNION ALL` de pedidos actuales e históricos.

¿Cómo verificarías en Oracle qué columnas son actualizables?

**Ejercicio 2. `WITH CHECK OPTION`.** Sobre `CREATE VIEW pedidos_norte AS SELECT * FROM pedido WHERE region = 'NORTE'`:

a) Sin `CHECK OPTION`, un usuario inserta un pedido con `region = 'SUR'` a través de la vista. ¿Qué ocurre?
b) Con `WITH CHECK OPTION`, ¿qué ocurre con el mismo `INSERT` y con un `UPDATE` que cambia la región a `'SUR'`?
c) Una vista `pedidos_norte_grandes` se define sobre `pedidos_norte` con `total > 1000` y `WITH LOCAL CHECK OPTION`. ¿Qué condiciones se comprueban?
d) Describe cómo se traduce `UPDATE pedidos_norte SET total = total * 0.9 WHERE cliente_id = 7`.

**Ejercicio 3. Cambios de esquema y dependencias.** Analiza el efecto en cada motor:

a) Renombrar la columna `total` de `pedido` usada por tres vistas.
b) Cambiar el tipo de `pedido.total` de `NUMERIC(10,2)` a `NUMERIC(12,2)` con una cadena de cinco vistas anidadas.
c) Eliminar la tabla `pedido`.
d) Tras aplicar un parche en Oracle, aparecen cientos de objetos `INVALID`. ¿Qué haría el DBA?
e) Cambiar el tipo de una columna existente de una vista con `CREATE OR REPLACE VIEW`.
f) Explica las "dos filosofías" de gestión de dependencias del material.

**Ejercicio 4. Rendimiento de vistas.** Analiza:

a) `SELECT * FROM pedidos_pagados WHERE cliente_id = 4711` sobre una vista simple. ¿Puede usar un índice sobre `cliente_id`? ¿Por qué?
b) Una vista con `ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha)` se consulta con `WHERE fecha >= DATE '2026-01-01'`. ¿Se inserta el filtro? ¿Por qué?
c) Un informe sobre `v_informe_gerencia` tarda minutos y la vista se apoya en otras tres vistas. Enumera los problemas típicos de las vistas anidadas y cómo empezarías el diagnóstico en cada motor.
d) ¿Por qué la eliminación de joins innecesarios dentro de vistas depende de las claves declaradas?

**Ejercicio 5. Seguridad con vistas.** Un banco quiere que los asesores solo vean los clientes de su sucursal y sin el número de documento.

a) Describe una solución con vistas y el modelo de privilegios que la hace funcionar.
b) Un asesor crea una función que registra sus argumentos y la usa en un filtro sobre la vista. ¿Qué riesgo existe y cómo se mitiga en PostgreSQL?
c) La tabla tiene políticas RLS en PostgreSQL. ¿Qué políticas se aplican al consultar la vista sin `security_invoker` y con él?
d) ¿Qué mecanismo recomienda el material en Oracle para la seguridad por filas en lugar de las vistas con filtros?
e) Describe cómo usar una vista como capa de compatibilidad al dividir `cliente` en `cliente` y `cliente_contacto` sin romper las aplicaciones antiguas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Consulta con nombre guardada que no almacena datos y se ejecuta sobre los datos actuales. Simplificación, abstracción, seguridad, coherencia, compatibilidad e interfaz para terceros. |
| T2 | Cada fila corresponde a una fila de una tabla base. Lo impiden agregados, `DISTINCT`, conjuntos, ventanas, `LIMIT`, joins (con excepciones) y columnas calculadas. Solución: triggers `INSTEAD OF`. |
| T3 | Impide filas que "desaparecen". `CASCADED` comprueba también las vistas subyacentes; `LOCAL` solo la propia; `READ ONLY` prohíbe el DML (Oracle). Sin la opción, el usuario podría escribir en otras regiones. |
| T4 | PG guarda el árbol analizado (por identificador): renombrar funciona; cambiar el tipo o eliminar falla salvo `CASCADE`. Oracle guarda texto con estado: los cambios invalidan la vista, que se recompila; se puede eliminar la tabla y la vista queda `INVALID`. |
| T5 | `*` se convierte en la lista de columnas al crear la vista; las nuevas columnas no aparecen hasta recrearla. |
| T6 | Cada fila de la tabla aparece como máximo una vez. `pedido` se une a la PK de cliente, así que es modificable; `cliente` se repite y no lo es. |
| T7 | La definición sustituye a la vista y se fusiona; con los filtros dentro se usan índices. No se fusiona con agregados, ventanas, `LIMIT`, funciones volátiles o `security_barrier`. |
| T8 | La vista accede con los privilegios del propietario y el usuario solo necesita privilegio sobre la vista. `security_invoker` usa los privilegios y RLS del usuario. El propietario necesita `WITH GRANT OPTION`. |
| T9 | El optimizador evalúa la función antes del filtro de la vista y la función ve filas ocultas. `security_barrier` evalúa primero las condiciones de la vista, salvo funciones `LEAKPROOF`. |
| P1 | a) Sí en ambos. b) No. c) Oracle: `p.total` sí, `c.nombre` no (clave preservada); PG: no automáticamente (trigger). d) `fecha` sí, `total_iva` no (calculada). e) No: `INSTEAD OF`. Oracle: `USER_UPDATABLE_COLUMNS`. |
| P2 | a) Se inserta y no se ve a través de la vista. b) Ambos fallan. c) `total > 1000` y las subyacentes que tengan su propia opción (sin opción en `pedidos_norte`, solo la local). d) `UPDATE pedido … WHERE region = 'NORTE' AND cliente_id = 7`. |
| P3 | a) PG: las vistas siguen funcionando; Oracle: `INVALID` y fallan al recompilar. b) PG: eliminar y recrear la cadena en una transacción; Oracle: invalidación y recompilación. c) PG: error salvo `CASCADE`; Oracle: permitido, vistas `INVALID`. d) `utlrp.sql`/`UTL_RECOMP` y revisar `DBA_OBJECTS`. e) PG no lo permite; Oracle sí. f) PG impide; Oracle permite y difiere. |
| P4 | a) Sí, por fusión. b) No: cambiaría el resultado de la función (fecha no es de `PARTITION BY`). c) Tablas repetidas, columnas no usadas, límites del optimizador, bloques no fusionables. Expandir con `pg_get_viewdef` o `DBMS_UTILITY.EXPAND_SQL_TEXT`. d) Hace falta demostrar que el join no cambia la cardinalidad (PK/FK). |
| P5 | a) Vista con las columnas permitidas y filtro por sucursal; conceder solo la vista (definer rights). b) Filtración: `security_barrier` con funciones no `LEAKPROOF`. c) Sin `security_invoker`, las del propietario; con él, las del usuario. d) VPD / Real Application Security. e) Vista con el nombre antiguo sobre las tablas nuevas, `INSTEAD OF` para escrituras, migrar y retirar. |
