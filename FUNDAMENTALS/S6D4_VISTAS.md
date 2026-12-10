# Vistas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las **vistas** (no materializadas): qué son, cómo las almacena cada motor en su diccionario, cómo se expanden y optimizan al consultarlas, cuándo admiten operaciones de escritura (`INSERT`, `UPDATE`, `DELETE`), cómo intervienen en la **seguridad** (privilegios del propietario o del invocador, filtración de datos, seguridad a nivel de fila) y cómo gestiona el DBA sus **dependencias** e invalidaciones a lo largo de los cambios de esquema. Las **vistas materializadas**, que sí almacenan datos, se estudian en [S6D5](S6D5_VISTAS_MATERIALIZADAS.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Se apoya en la fusión de vistas e inserción de predicados vistas en [S5D2](S5D2_SUBCONSULTAS.md) y en la comparación entre CTE, tablas derivadas y vistas de [S5D4](S5D4_CTE.md).

---

## 1. Introducción

Una **vista** (*view*) es una **consulta con nombre almacenada en el diccionario de datos**, que puede usarse en las sentencias SQL como si fuera una tabla:

```sql
CREATE VIEW pedidos_pagados AS
SELECT pedido_id, cliente_id, fecha, total
FROM   pedido
WHERE  estado = 'PAGADO';

SELECT * FROM pedidos_pagados WHERE cliente_id = 4711;
```

Una vista **no almacena datos** (salvo las vistas materializadas): cada vez que se consulta, el motor ejecuta la consulta que la define sobre los datos actuales de las tablas base. Por eso se la llama también **tabla virtual**.

En el modelo de tres niveles de la arquitectura ANSI/SPARC, las vistas implementan el **nivel externo**: cada usuario o aplicación ve los datos con la forma que necesita, independientemente de cómo estén almacenados en el nivel lógico (las tablas).

Las vistas cumplen varias funciones en un sistema empresarial:

| Función | Ejemplo |
| --- | --- |
| **Simplificación** | Ocultar un join de seis tablas detrás de un nombre (`v_factura_completa`) |
| **Abstracción e independencia lógica** | Las aplicaciones consultan la vista; las tablas pueden reorganizarse sin cambiar las aplicaciones |
| **Seguridad** | Exponer solo ciertas columnas (sin salarios ni documentos) o ciertas filas (solo la región del usuario) |
| **Coherencia** | Definir una vez el cálculo de un indicador ("cliente activo", "importe neto") para que todos lo usen igual |
| **Compatibilidad** | Mantener la forma antigua de una tabla mientras se migra a un nuevo diseño |
| **Interfaz para terceros** | Ofrecer a herramientas de informes o integraciones un conjunto estable de objetos |

Para un DBA, las vistas son objetos de primera clase:

- Son una **herramienta de seguridad** central, pero con detalles técnicos (con qué privilegios se ejecutan, cómo pueden filtrar datos) que hay que conocer.
- Crean **dependencias**: cambiar o eliminar una tabla afecta a las vistas que la usan, y a las vistas que usan esas vistas.
- Las **vistas anidadas** (vistas construidas sobre otras vistas) son una causa frecuente de consultas lentas difíciles de diagnosticar, porque ocultan la complejidad real de la consulta.
- El propio **diccionario de datos** que el DBA consulta a diario (`information_schema`, `pg_stat_*`, `DBA_*`, `V$*`) está formado en gran parte por vistas.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis básica

```sql
CREATE [OR REPLACE] VIEW nombre [(columna_1, columna_2, ...)]
AS consulta
[WITH [CASCADED | LOCAL] CHECK OPTION];
```

| Elemento | Función |
| --- | --- |
| `OR REPLACE` | Sustituye la definición de una vista existente conservando sus privilegios (con restricciones en PostgreSQL; ver 4.3) |
| Lista de columnas | Nombres de las columnas de la vista; si se omite, se usan los de la consulta (las expresiones deben tener alias) |
| `consulta` | Cualquier `SELECT` válido: joins, agregados, subconsultas, CTE, funciones de ventana, operadores de conjunto |
| `WITH CHECK OPTION` | En vistas actualizables, impide insertar o modificar filas que luego no serían visibles a través de la vista (sección 2.5) |

Opciones propias de cada motor:

| Motor | Opciones adicionales |
| --- | --- |
| **PostgreSQL** | `TEMPORARY` (vista de la sesión), `RECURSIVE` (vista recursiva, equivalente a una CTE recursiva), `WITH (security_barrier)`, `WITH (security_invoker)` (15+), `WITH (check_option = ...)` |
| **Oracle** | `FORCE` / `NOFORCE` (crear aunque las tablas base no existan o haya errores), `WITH READ ONLY`, `EDITIONING` (vistas de edición para redefinición basada en ediciones), `BEQUEATH CURRENT_USER`, restricciones sobre la vista, `SHARING` en entornos multitenant |

### 2.2. Vista, tabla derivada, CTE y vista materializada

| Construcción | Persistencia de la definición | Persistencia de los datos | Ámbito |
| --- | --- | --- | --- |
| **Tabla derivada / vista en línea** | Ninguna (dentro de la sentencia) | No | Una sentencia |
| **CTE** | Ninguna (dentro de la sentencia) | No (salvo materialización temporal durante la ejecución) | Una sentencia |
| **Vista** | **Diccionario de datos** | **No** | Todas las sesiones con privilegios |
| **Vista materializada** | Diccionario de datos | **Sí** (se refresca) | Todas las sesiones con privilegios |

Para el optimizador, una vista es prácticamente lo mismo que una tabla derivada con nombre: al consultarla, su definición se **sustituye** en la consulta y se optimiza el conjunto (ver sección 4).

### 2.3. Clasificación de las vistas

| Tipo | Descripción |
| --- | --- |
| **Vista simple** | Una sola tabla base, sin agregados ni `DISTINCT`; normalmente actualizable |
| **Vista compleja** | Joins, agregados, `DISTINCT`, operadores de conjunto, funciones de ventana; normalmente de solo lectura |
| **Vista de seguridad** | Diseñada para restringir columnas o filas a ciertos usuarios |
| **Vista anidada** | Definida sobre otras vistas |
| **Vista del diccionario** | Vistas del sistema sobre los catálogos internos (`information_schema`, `pg_views`, `DBA_VIEWS`, `V$SESSION`) |
| **Vista de edición** (Oracle) | Vista especial sobre una sola tabla, usada en la redefinición basada en ediciones para cambiar la estructura de una tabla sin interrumpir las aplicaciones |
| **Vista de dualidad JSON-relacional** (Oracle 23ai) | Expone datos relacionales como documentos JSON actualizables |

### 2.4. Vistas actualizables

Una vista es **actualizable** si el motor puede traducir sin ambigüedad un `INSERT`, `UPDATE` o `DELETE` sobre ella a operaciones sobre **una** tabla base. Esto exige que cada fila de la vista corresponda a **exactamente una** fila identificable de la tabla base.

Elementos que, en general, impiden la actualización directa:

- Agregados, `GROUP BY`, `HAVING`, `DISTINCT`.
- Operadores de conjunto (`UNION`, `INTERSECT`, `EXCEPT`/`MINUS`).
- Funciones de ventana.
- `LIMIT` / `OFFSET` / `FETCH FIRST`, `ROWNUM`.
- Joins (con excepciones en Oracle, sección 3.3).
- Columnas calculadas (no pueden recibir valores, aunque el resto de columnas sí).

Cuando una vista no es actualizable por naturaleza, ambos motores permiten definir **triggers `INSTEAD OF`**: código que se ejecuta **en lugar de** la operación sobre la vista y que traduce la operación como el diseñador decida.

### 2.5. `WITH CHECK OPTION`

En una vista actualizable con filtro, por defecto se puede insertar una fila que **no cumple** el filtro de la vista: la fila se guarda en la tabla base, pero no se ve a través de la vista (una fila "que desaparece"). `WITH CHECK OPTION` lo impide:

```sql
CREATE VIEW pedidos_region_norte AS
SELECT * FROM pedido WHERE region = 'NORTE'
WITH CHECK OPTION;

INSERT INTO pedidos_region_norte (pedido_id, region, ...) VALUES (1001, 'SUR', ...);
-- Error: la fila no cumple el filtro de la vista
```

| Variante | Comportamiento | Soporte |
| --- | --- | --- |
| `WITH CASCADED CHECK OPTION` (por defecto en PostgreSQL) | Comprueba las condiciones de esta vista y de **todas** las vistas subyacentes | PostgreSQL; en Oracle, el comportamiento de `WITH CHECK OPTION` es equivalente a *cascaded* |
| `WITH LOCAL CHECK OPTION` | Comprueba solo las condiciones de esta vista (y de las subyacentes que tengan su propia opción) | PostgreSQL |
| `WITH READ ONLY` | Prohíbe cualquier operación DML sobre la vista | Oracle |

`WITH CHECK OPTION` es importante cuando las vistas se usan como mecanismo de **seguridad por filas**: sin ella, un usuario que solo puede ver la región norte podría insertar o mover filas a otras regiones.

---

## 3. Arquitectura y componentes

### 3.1. Almacenamiento de las vistas en PostgreSQL

- Una vista es una entrada en `pg_class` con `relkind = 'v'`, **sin archivo de datos**.
- Su definición se guarda como una **regla de reescritura** (*rewrite rule*) llamada `_RETURN` en el catálogo `pg_rewrite`. La regla no guarda el texto SQL, sino el **árbol de consulta ya analizado** (con referencias internas a tablas y columnas por su identificador).
- Las dependencias con las tablas y columnas base se registran en **`pg_depend`**.
- Consultas útiles: `pg_views` (nombre y definición reconstruida como texto), `pg_get_viewdef('vista'::regclass, true)`, `information_schema.views` y `information_schema.view_column_usage`.

Consecuencias de guardar el árbol analizado:

- Si se **renombra** una tabla o una columna base, la vista **sigue funcionando**: apunta al objeto por su identificador, no por su nombre. Al mostrar la definición, aparece el nombre nuevo.
- Las tablas y columnas de las que depende una vista **no pueden eliminarse** (salvo con `CASCADE`, que elimina también la vista) ni **cambiar de tipo** (`ALTER TABLE ... ALTER COLUMN ... TYPE` falla si una vista usa la columna).
- `SELECT *` en la definición se **expande** al crear la vista: las columnas que se añadan después a la tabla **no** aparecen en la vista.

### 3.2. Almacenamiento de las vistas en Oracle

- Una vista es un objeto del diccionario de tipo `VIEW`, visible en `DBA_OBJECTS` y `DBA_VIEWS`. Su definición se guarda como **texto SQL** (columnas `TEXT` y, desde 12c, `TEXT_VC` en `DBA_VIEWS`).
- Las dependencias se registran en el diccionario y se consultan en `DBA_DEPENDENCIES`.
- Cada vista tiene un **estado**: `VALID` o `INVALID` (en `DBA_OBJECTS.STATUS`).
- Al crear la vista, Oracle analiza la consulta y la compila; con la opción **`FORCE`**, la vista se crea aunque las tablas base no existan o falten privilegios, quedando `INVALID`.

Consecuencias de guardar el texto y el estado:

- Si se **modifica** una tabla base (añadir o eliminar columnas, cambiar tipos, renombrar), las vistas dependientes pueden quedar **`INVALID`**. Oracle intenta **recompilarlas automáticamente** la próxima vez que se usan; si la recompilación falla (por ejemplo, porque se eliminó una columna que la vista usa), la consulta da error.
- Desde Oracle 11g, el seguimiento de dependencias es **de grano fino** (*fine-grained dependency tracking*): un cambio en la tabla solo invalida las vistas que usan los elementos afectados (por ejemplo, añadir una columna no invalida una vista que no la usa).
- Se puede **eliminar** una tabla aunque existan vistas sobre ella; las vistas quedan `INVALID` (y volverían a ser válidas si la tabla se recrea con la estructura adecuada).
- `SELECT *` también se resuelve al **crear** la vista: las columnas que se añaden después a la tabla no aparecen automáticamente en ella. Para incorporarlas hay que volver a ejecutar `CREATE OR REPLACE VIEW`. Conviene comprobar en `DBA_VIEWS` y `DBA_TAB_COLUMNS` qué columnas tiene realmente la vista en la versión en uso.

### 3.3. Vistas de join actualizables en Oracle

Oracle permite `INSERT`, `UPDATE` y `DELETE` sobre vistas con joins, siempre que la operación afecte a una sola tabla base y esa tabla sea **de clave preservada** (*key-preserved*):

- Una tabla es de clave preservada en una vista si **cada fila de la tabla aparece como máximo una vez** en el resultado de la vista. Esto se garantiza cuando la tabla se une a las demás por una **clave primaria o única** de las otras tablas.
- En la vista `pedido JOIN cliente ON pedido.cliente_id = cliente.cliente_id`, **`pedido`** es de clave preservada (cada pedido aparece una vez, porque se une a la clave primaria de cliente), pero **`cliente`** no (un cliente aparece tantas veces como pedidos tenga).
- Por tanto, se pueden modificar las columnas de `pedido` a través de la vista, pero no las de `cliente`.
- La vista **`USER_UPDATABLE_COLUMNS`** (y `DBA_`/`ALL_`) indica qué columnas de cada vista son actualizables, insertables y eliminables.

La misma idea es la que permite actualizar **vistas en línea** con joins ([S5D2](S5D2_SUBCONSULTAS.md), sección 5.4).

### 3.4. Vistas actualizables automáticamente en PostgreSQL

Desde la versión **9.3**, PostgreSQL hace **automáticamente actualizables** las vistas simples que cumplen, entre otras, estas condiciones:

- Exactamente **una tabla** (o una vista actualizable) en el `FROM` del nivel superior.
- Sin `WITH`, `DISTINCT`, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET`, operadores de conjunto ni agregados o funciones de ventana en el nivel superior.
- Las columnas que se modifican deben ser **referencias directas** a columnas de la tabla base (las columnas calculadas son de solo lectura, pero no impiden actualizar las demás).

Para el resto de vistas, PostgreSQL ofrece:

- **Triggers `INSTEAD OF`** (desde la 9.1), el mecanismo recomendado.
- **Reglas** (`CREATE RULE ... DO INSTEAD`), el mecanismo histórico, hoy desaconsejado salvo casos muy específicos por su comportamiento poco intuitivo.

PostgreSQL 17 permite además ejecutar **`MERGE`** sobre vistas actualizables y sobre vistas con triggers `INSTEAD OF`.

### 3.5. Las vistas del diccionario de datos

Ambos motores exponen su diccionario de datos principalmente a través de vistas:

| Motor | Vistas del sistema |
| --- | --- |
| **PostgreSQL** | `information_schema.*` (estándar SQL), `pg_views`, `pg_tables`, `pg_indexes`, `pg_stat_*`, `pg_locks`... sobre los catálogos `pg_*` |
| **Oracle** | Vistas estáticas `USER_*`, `ALL_*`, `DBA_*` (y `CDB_*` en multitenant) sobre las tablas internas del diccionario; vistas dinámicas de rendimiento `V$*` y `GV$*` (para RAC) sobre estructuras en memoria (*fixed tables* `X$`) |

Entender cómo funcionan las vistas ayuda a interpretar el diccionario: por ejemplo, `ALL_TABLES` muestra solo las tablas a las que el usuario tiene acceso porque su definición incluye un filtro por privilegios, y consultar vistas dinámicas grandes (`V$SQL`) con filtros poco selectivos tiene costo real sobre la memoria compartida.

---

## 4. Funcionamiento interno

### 4.1. Expansión de una vista al consultarla

Cuando una consulta usa una vista, el motor la **sustituye** por su definición antes de optimizar:

- **PostgreSQL:** el **sistema de reglas** (*rewriter*) aplica la regla `_RETURN` de la vista y reemplaza la referencia por la consulta de la vista como una subconsulta en el `FROM`. Después, el planificador intenta **aplanarla** (*pull-up*) como cualquier tabla derivada ([S5D2](S5D2_SUBCONSULTAS.md), sección 4.5).
- **Oracle:** el **Query Transformer** aplica **fusión de vistas** (*view merging*: simple o compleja) y, si no puede fusionar, **inserción de predicados** (*predicate pushing*), incluida la inserción de condiciones de join (*join predicate pushdown*).

Ejemplo:

```sql
-- Consulta sobre la vista
SELECT * FROM pedidos_pagados WHERE cliente_id = 4711;

-- Lo que el optimizador acaba evaluando tras fusionar la vista
SELECT pedido_id, cliente_id, fecha, total
FROM   pedido
WHERE  estado = 'PAGADO' AND cliente_id = 4711;
```

Con la vista fusionada, el optimizador puede usar el índice sobre `pedido (cliente_id)`. Una vista simple **no tiene costo de rendimiento** respecto a escribir la consulta directamente.

### 4.2. Cuándo una vista no se fusiona

Igual que una tabla derivada, una vista no se fusiona completamente cuando contiene elementos que cambiarían de significado al integrarse en la consulta externa ([S5D2](S5D2_SUBCONSULTAS.md), sección 3.3):

- Agregados, `GROUP BY`, `DISTINCT` (Oracle puede aplicar fusión compleja si es más barata).
- Funciones de ventana (`ROW_NUMBER() OVER (...)`): un filtro externo sobre una columna que no sea de `PARTITION BY` cambiaría el resultado de la función, por lo que no puede insertarse dentro ([S6D2](S6D2_FUNCIONES_ANALITICAS.md), sección 5.5).
- `LIMIT`, `ROWNUM`, `FETCH FIRST`.
- Funciones volátiles (PostgreSQL).
- Opciones de seguridad que actúan como barrera (`security_barrier`, sección 5.3).

En esos casos, la vista se evalúa como un bloque y solo se insertan los predicados seguros. Un filtro sobre una columna agregada o sobre el resultado de una función de ventana se aplica **después** de calcular la vista completa.

### 4.3. Modificación de vistas: `CREATE OR REPLACE`

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Añadir columnas al final | Sí | Sí |
| Cambiar el nombre, el tipo o el orden de columnas existentes | **No**: hay que eliminar y recrear la vista (y las que dependen de ella) | Sí, sin restricciones |
| Privilegios concedidos sobre la vista | Se conservan | Se conservan |
| Vistas dependientes | Siguen funcionando si no se rompe la compatibilidad | Pueden quedar `INVALID` y recompilarse en el siguiente uso |
| `ALTER VIEW` | Cambia nombre, propietario, esquema y opciones (`security_barrier`, `security_invoker`, `check_option`), no la consulta | `ALTER VIEW ... COMPILE`, añadir o quitar restricciones sobre la vista; no la consulta |

La restricción de PostgreSQL implica que cambiar el tipo de una columna usada por una cadena de vistas obliga a **eliminar y recrear** todas las vistas de la cadena, en el orden correcto, dentro de una transacción (aprovechando el DDL transaccional; [S4D3](S4D3_DDL_DML.md), sección 4.2). Es una tarea habitual en los despliegues que el DBA debe planificar.

### 4.4. Ejecución de una operación DML sobre una vista

Para un `UPDATE` sobre una vista actualizable:

1. El motor sustituye la vista por su definición.
2. Traduce la operación a la tabla base: las columnas de la vista se convierten en columnas de la tabla, y el filtro de la vista se **añade** a la condición del `UPDATE`.
3. Si existe `WITH CHECK OPTION`, comprueba que las filas modificadas siguen cumpliendo el filtro de la vista (y de las subyacentes, si es *cascaded*).
4. Se aplican los triggers y restricciones de la **tabla base** con normalidad.

```sql
UPDATE pedidos_pagados SET total = total * 0.9 WHERE cliente_id = 4711;
-- se ejecuta como:
UPDATE pedido SET total = total * 0.9 WHERE estado = 'PAGADO' AND cliente_id = 4711;
```

Si la vista tiene un trigger `INSTEAD OF`, el motor **no** hace esta traducción: ejecuta el trigger por cada fila afectada, y el trigger decide qué hacer.

### 4.5. Vistas anidadas

Una vista definida sobre otra, que a su vez se define sobre otra, se expande **completamente** al consultarla:

```text
v_informe_gerencia
  └── v_ventas_enriquecidas        (join de 4 tablas + v_clientes_activos)
        └── v_clientes_activos      (join de 3 tablas con filtro)
              └── v_direccion_principal (subconsulta con ROW_NUMBER)
```

Una consulta aparentemente simple sobre `v_informe_gerencia` puede convertirse en una consulta de **quince tablas** con varias subconsultas que no se pueden fusionar. Problemas típicos:

- Se **repiten** tablas: varias capas unen la misma tabla `cliente` sin que nadie lo note.
- Se calculan **columnas que la consulta final no usa**: los joins que las aportan solo se eliminan si el optimizador puede demostrar que no cambian el número de filas (eliminación de joins, que requiere claves y claves foráneas declaradas; [S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.6).
- Se superan los **límites de búsqueda** del optimizador (`join_collapse_limit`, `from_collapse_limit` en PostgreSQL) y el plan empeora.
- Una vista intermedia con agregados o funciones de ventana impide insertar los filtros de la consulta final, y se calcula **completa**.

El diagnóstico empieza por **expandir mentalmente** (o con `pg_get_viewdef` / `DBMS_UTILITY.EXPAND_SQL_TEXT` en Oracle) la consulta real que se ejecuta.

---

## 5. Conceptos técnicos importantes

### 5.1. Privilegios: con qué permisos se ejecuta una vista

El modelo clásico en ambos motores es que una vista accede a las tablas base **con los privilegios de su propietario** (*definer rights*), no con los del usuario que la consulta:

- Al usuario que consulta la vista le basta con el privilegio **sobre la vista**; no necesita privilegios sobre las tablas base.
- Esto es lo que hace de las vistas un **mecanismo de seguridad**: se puede conceder acceso a un subconjunto de columnas o filas sin conceder acceso a la tabla.
- Para que el propietario de una vista pueda **conceder** acceso a ella a terceros, debe tener los privilegios sobre las tablas base **con opción de concesión** (`WITH GRANT OPTION` en ambos motores). En Oracle, si el propietario no la tiene, recibe `ORA-01720: grant option does not exist`.

Variantes con privilegios del invocador:

| Motor | Mecanismo |
| --- | --- |
| **PostgreSQL 15+** | `WITH (security_invoker = true)`: la vista accede a las tablas base con los privilegios **del usuario que la consulta**, y se aplican sus políticas de seguridad a nivel de fila |
| **Oracle 12c+** | Las vistas siempre usan los privilegios del propietario para acceder a las tablas; `BEQUEATH CURRENT_USER` hace que las **funciones** con derechos del invocador llamadas desde la vista se ejecuten con los privilegios del usuario que consulta |

### 5.2. Vistas y seguridad a nivel de fila

Las vistas son la forma clásica de restringir filas (`WHERE region = 'NORTE'`), pero exigen una vista por cada grupo de usuarios o un filtro basado en el usuario actual (`WHERE region = (SELECT region FROM usuario_region WHERE usuario = CURRENT_USER)`). Ambos motores ofrecen mecanismos más robustos, que actúan sobre la tabla misma:

| Motor | Mecanismo |
| --- | --- |
| **PostgreSQL** | **Row-Level Security** (RLS): `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` + `CREATE POLICY` |
| **Oracle** | **Virtual Private Database** (VPD, `DBMS_RLS`), *Real Application Security*, y *Oracle Label Security* (opción con licencia) |

Interacción con las vistas que el DBA debe conocer:

- En **PostgreSQL**, una vista normal (sin `security_invoker`) accede a la tabla como su **propietario**: se aplican las políticas RLS **del propietario**, no las del usuario. Si el propietario es también el propietario de la tabla (y la tabla no tiene `FORCE ROW LEVEL SECURITY`), **no se aplica ninguna política**, y la vista puede exponer todas las filas. Con `security_invoker = true`, se aplican las políticas del usuario que consulta.
- En **Oracle**, las políticas VPD se aplican a la consulta sobre la tabla aunque se acceda a través de una vista, en función del contexto de la sesión.

### 5.3. Filtración de datos a través de vistas

Una vista que filtra filas por seguridad puede **filtrar información** si el optimizador evalúa una función del usuario **antes** que el filtro de la vista:

```sql
-- Vista de seguridad: solo los clientes de la región del usuario
CREATE VIEW mis_clientes AS
SELECT * FROM cliente WHERE region = current_setting('app.region');

-- Un usuario malintencionado crea una función que registra todo lo que recibe
-- y la usa en un filtro sobre la vista:
SELECT * FROM mis_clientes WHERE funcion_espia(documento);
```

Tras fusionar la vista, el optimizador puede evaluar `funcion_espia(documento)` sobre **todas** las filas de `cliente` antes de aplicar el filtro de región (si la considera más barata), y la función puede registrar (por ejemplo, con `RAISE NOTICE`) los documentos de clientes de otras regiones.

- **PostgreSQL:** las vistas creadas `WITH (security_barrier)` garantizan que las condiciones de la vista se evalúan **antes** que cualquier función de la consulta externa que no esté marcada como **`LEAKPROOF`** (función que no revela información de sus argumentos; solo un superusuario puede marcarla así). El costo es que el optimizador tiene menos libertad, y algunos filtros externos no pueden usar índices. Las políticas RLS tienen esta protección incorporada.
- **Oracle:** el optimizador respeta los límites de seguridad de las vistas y de VPD en sus transformaciones; los mecanismos recomendados para seguridad de filas son VPD y *Real Application Security* más que las vistas con filtros.

### 5.4. Dependencias e invalidación

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Registro de dependencias | `pg_depend` | `DBA_DEPENDENCIES` |
| Eliminar una tabla usada por vistas | Error salvo `CASCADE` (que elimina las vistas) | Permitido; las vistas quedan `INVALID` |
| Cambiar el tipo de una columna usada por vistas | Error: hay que eliminar y recrear las vistas | Permitido; las vistas se invalidan y se recompilan al usarse |
| Renombrar tablas o columnas | Las vistas siguen funcionando (referencias por identificador) | Las vistas quedan `INVALID` y fallan al recompilar si usaban el nombre antiguo |
| Detección de objetos inválidos | No aplica (las vistas no pueden quedar inválidas) | `DBA_OBJECTS WHERE status = 'INVALID'` |
| Recompilación masiva | No aplica | `UTL_RECOMP`, script `utlrp.sql` (habitual tras actualizaciones y parches) |

Son dos filosofías distintas: **PostgreSQL impide** dejar vistas rotas y obliga a gestionar los cambios de forma explícita; **Oracle permite** el cambio y gestiona la validez de forma diferida, con el riesgo de descubrir una vista rota cuando una aplicación la usa.

### 5.5. Vistas como capa de compatibilidad en cambios de esquema

Las vistas permiten cambiar el diseño físico sin romper las aplicaciones:

1. Se crea la nueva estructura (por ejemplo, se divide `cliente` en `cliente` y `cliente_contacto`).
2. Se renombra la tabla antigua o se elimina, y se crea una **vista con el nombre antiguo** que reconstruye su forma a partir de las tablas nuevas.
3. Las aplicaciones antiguas siguen consultando "la tabla" (ahora una vista); si también escriben, se añaden triggers `INSTEAD OF` o se aprovecha la actualización automática si es posible.
4. Se migran las aplicaciones a las tablas nuevas y, finalmente, se elimina la vista.

Oracle formaliza este patrón con la **redefinición basada en ediciones** (*Edition-Based Redefinition*): las **vistas de edición** (`CREATE EDITIONING VIEW`) permiten que versiones antiguas y nuevas de una aplicación vean estructuras distintas de la misma tabla al mismo tiempo, durante una actualización en caliente.

### 5.6. Restricciones y vistas

- **Oracle** permite declarar `PRIMARY KEY`, `UNIQUE` y `FOREIGN KEY` sobre vistas, solo en estado `DISABLE NOVALIDATE` (opcionalmente `RELY`): no se verifican, pero informan al optimizador y a las herramientas ([S4D4](S4D4_RESTRICCIONES.md), sección 3.8).
- **PostgreSQL** no admite restricciones sobre vistas; las restricciones se definen en las tablas base.

### 5.7. Vistas de dualidad JSON-relacional (Oracle 23ai)

Oracle 23ai introduce las **vistas de dualidad JSON-relacional** (*JSON-relational duality views*): exponen datos almacenados en tablas relacionales normalizadas como **documentos JSON** que las aplicaciones pueden leer y **escribir** (insertar, actualizar, reemplazar documentos completos), con control de concurrencia optimista mediante etiquetas (*ETags*). Combinan el modelo de documentos ([S1D2](S1D2_DBMS_TYPES.md)) con la integridad relacional. PostgreSQL no tiene un equivalente nativo; se aproxima con vistas que construyen JSON (`json_build_object`, `json_agg`) y triggers `INSTEAD OF` para la escritura.

---

## 6. Ejemplos ilustrativos

### 6.1. Vista de seguridad por columnas

```sql
-- Vista para el área comercial: sin documento, salario ni datos sensibles
CREATE VIEW v_empleado_publico AS
SELECT empleado_id, nombre, apellido, departamento_id, correo_corporativo
FROM   empleado;

GRANT SELECT ON v_empleado_publico TO rol_comercial;
-- rol_comercial no tiene ningún privilegio sobre la tabla empleado
```

El rol comercial puede consultar la vista, pero un `SELECT * FROM empleado` le devuelve un error de permisos. La vista accede a `empleado` con los privilegios de su propietario.

### 6.2. Vista con `WITH CHECK OPTION`

```sql
CREATE VIEW v_pedidos_norte AS
SELECT pedido_id, cliente_id, region, fecha, total
FROM   pedido
WHERE  region = 'NORTE'
WITH CHECK OPTION;

-- Permitido: la fila sigue siendo del norte
UPDATE v_pedidos_norte SET total = 150 WHERE pedido_id = 10;

-- Rechazado: la fila dejaría de ser visible a través de la vista
UPDATE v_pedidos_norte SET region = 'SUR' WHERE pedido_id = 10;
-- PostgreSQL: new row violates check option for view "v_pedidos_norte"
-- Oracle:     ORA-01402: view WITH CHECK OPTION where-clause violation
```

### 6.3. Vista de join actualizable en Oracle

```sql
CREATE VIEW v_pedido_cliente AS
SELECT p.pedido_id, p.estado, p.total, c.cliente_id, c.nombre AS cliente
FROM   pedido  p
JOIN   cliente c ON c.cliente_id = p.cliente_id;      -- cliente_id es PK de cliente

-- ¿Qué columnas se pueden modificar?
SELECT column_name, updatable, insertable, deletable
FROM   user_updatable_columns
WHERE  table_name = 'V_PEDIDO_CLIENTE';
```

```text
COLUMN_NAME  UPDATABLE  INSERTABLE  DELETABLE
-----------  ---------  ----------  ---------
PEDIDO_ID    YES        YES         YES
ESTADO       YES        YES         YES
TOTAL        YES        YES         YES
CLIENTE_ID   NO         NO          NO
CLIENTE      NO         NO          NO
```

`PEDIDO` es de clave preservada en la vista; `CLIENTE` no. Un `UPDATE v_pedido_cliente SET estado = 'ANULADO' WHERE pedido_id = 10` funciona; uno que modifique `cliente` falla con `ORA-01779: cannot modify a column which maps to a non key-preserved table`.

### 6.4. Trigger `INSTEAD OF`

```sql
-- PostgreSQL: vista que combina dos tablas y permite insertar en ambas
CREATE VIEW v_cliente_completo AS
SELECT c.cliente_id, c.nombre, k.telefono, k.correo
FROM   cliente c
LEFT JOIN cliente_contacto k ON k.cliente_id = c.cliente_id;

CREATE FUNCTION v_cliente_completo_ins() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO cliente (cliente_id, nombre) VALUES (NEW.cliente_id, NEW.nombre);
    INSERT INTO cliente_contacto (cliente_id, telefono, correo)
    VALUES (NEW.cliente_id, NEW.telefono, NEW.correo);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_v_cliente_completo_ins
INSTEAD OF INSERT ON v_cliente_completo
FOR EACH ROW EXECUTE FUNCTION v_cliente_completo_ins();
```

```sql
-- Oracle: equivalente con un trigger INSTEAD OF en PL/SQL
CREATE OR REPLACE TRIGGER trg_v_cliente_completo_ins
INSTEAD OF INSERT ON v_cliente_completo
FOR EACH ROW
BEGIN
    INSERT INTO cliente (cliente_id, nombre) VALUES (:NEW.cliente_id, :NEW.nombre);
    INSERT INTO cliente_contacto (cliente_id, telefono, correo)
    VALUES (:NEW.cliente_id, :NEW.telefono, :NEW.correo);
END;
/
```

Los triggers se estudiarán en detalle en la Semana 7 (PostgreSQL) y la Semana 8 (Oracle).

### 6.5. `security_barrier` y `security_invoker` en PostgreSQL

```sql
-- La condición de la vista se evalúa antes que las funciones no LEAKPROOF de la consulta externa
CREATE VIEW mis_clientes WITH (security_barrier) AS
SELECT * FROM cliente WHERE region = current_setting('app.region');

-- PostgreSQL 15+: la vista aplica los privilegios y políticas RLS del usuario que consulta
CREATE VIEW v_pedidos_visibles WITH (security_invoker = true) AS
SELECT pedido_id, cliente_id, fecha, total FROM pedido;
```

En el segundo caso, si `pedido` tiene políticas RLS, cada usuario verá a través de la vista solo las filas que sus políticas le permiten, y necesitará privilegios propios sobre `pedido`.

### 6.6. Expandir la consulta real de una vista anidada

```sql
-- PostgreSQL: definición de la vista (solo un nivel)
SELECT pg_get_viewdef('v_informe_gerencia'::regclass, true);
```

```sql
-- Oracle: texto de la consulta con todas las vistas expandidas recursivamente
DECLARE
    v_salida CLOB;
BEGIN
    DBMS_UTILITY.EXPAND_SQL_TEXT(
        input_sql_text  => 'SELECT * FROM v_informe_gerencia',
        output_sql_text => v_salida);
    DBMS_OUTPUT.PUT_LINE(v_salida);
END;
/
```

Ver la consulta completa que se ejecuta realmente es el primer paso para diagnosticar una vista anidada lenta. En PostgreSQL, el plan de `EXPLAIN` muestra directamente las tablas base de todas las vistas.

### 6.7. Impacto de un cambio de tipo en PostgreSQL

```sql
ALTER TABLE pedido ALTER COLUMN total TYPE NUMERIC(14,2);
-- ERROR: cannot alter type of a column used by a view or rule
-- DETAIL: rule _RETURN on view v_pedidos_norte depends on column "total"
```

```sql
-- Procedimiento: eliminar y recrear dentro de una transacción
BEGIN;
DROP VIEW v_pedidos_norte;              -- y las vistas que dependan de ella, en orden inverso
ALTER TABLE pedido ALTER COLUMN total TYPE NUMERIC(14,2);
CREATE VIEW v_pedidos_norte AS ...;      -- definición original
GRANT SELECT ON v_pedidos_norte TO ...;  -- volver a conceder los privilegios
COMMIT;
```

Al eliminar y recrear la vista se pierden sus privilegios y comentarios, que deben volver a aplicarse. Los scripts de despliegue deben **guardar la definición y los privilegios** de las vistas antes de eliminarlas (por ejemplo, con `pg_dump --schema-only` de esos objetos).

### 6.8. Objetos inválidos en Oracle

```sql
-- Vistas (y otros objetos) inválidos
SELECT owner, object_type, object_name, last_ddl_time
FROM   dba_objects
WHERE  status = 'INVALID'
ORDER  BY owner, object_type, object_name;

-- Recompilar una vista concreta
ALTER VIEW ventas.v_pedido_cliente COMPILE;

-- Recompilar todos los objetos inválidos de un esquema
EXEC UTL_RECOMP.RECOMP_SERIAL('VENTAS');
```

Tras cada despliegue y tras cada parche o actualización del motor, el DBA comprueba que no queden objetos inválidos inesperados.

---

## 7. Enfoque profesional DBA

- **Usar las vistas como interfaz estable** entre las aplicaciones o herramientas externas y el esquema físico, y como capa de compatibilidad durante los cambios de diseño.
- **Diseñar las vistas de seguridad con criterio:** conocer que se ejecutan con los privilegios del propietario, gestionar `WITH GRANT OPTION`, usar `WITH CHECK OPTION` en vistas actualizables, y preferir mecanismos nativos de seguridad por filas (RLS en PostgreSQL, VPD en Oracle) cuando el control por filas es un requisito real. En PostgreSQL, evaluar `security_barrier` y `security_invoker`.
- **Controlar el anidamiento de vistas:** limitar la profundidad, revisar la consulta expandida y el plan de las vistas usadas por informes críticos, y evitar vistas "genéricas" que unen muchas tablas para servir a todos los casos.
- **Gestionar dependencias en los despliegues:** en PostgreSQL, planificar la eliminación y recreación de cadenas de vistas (con sus privilegios) ante cambios de tipo de columnas; en Oracle, revisar y recompilar objetos inválidos tras cada cambio de esquema, parche o actualización.
- **Evitar `SELECT *` en las definiciones de vistas:** la lista de columnas se fija al crear la vista, lo que produce sorpresas cuando las tablas cambian.
- **Documentar las vistas:** propósito, consumidores, privilegios y supuestos (por ejemplo, con `COMMENT ON VIEW`), ya que suelen sobrevivir a quienes las crearon.
- **Conocer las vistas del diccionario** del motor como herramienta diaria, y el costo de consultarlas (las vistas dinámicas de Oracle y algunas de PostgreSQL acceden a estructuras en memoria compartida).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `SELECT *` en la definición de la vista | Las columnas añadidas después a la tabla no aparecen en la vista hasta recrearla | Lista explícita de columnas |
| Vistas anidadas en varios niveles | Consultas enormes, joins repetidos, filtros que no se insertan | Limitar el anidamiento; revisar la consulta expandida |
| Vista con agregados o funciones de ventana filtrada desde fuera | Se calcula completa antes de filtrar | Filtros dentro de la vista, parámetros o reescritura |
| Vista de seguridad por filas sin `WITH CHECK OPTION` | Usuarios que insertan o mueven filas fuera de su ámbito | `WITH CHECK OPTION` |
| Vista de seguridad sin `security_barrier` (PostgreSQL) | Filtración de datos mediante funciones del usuario | `security_barrier` o RLS |
| Vista sin `security_invoker` sobre tablas con RLS (PostgreSQL) | Se aplican las políticas del propietario; posible exposición de todas las filas | `security_invoker = true` (15+) |
| Propietario sin `WITH GRANT OPTION` sobre las tablas base | No puede conceder la vista a otros (`ORA-01720` en Oracle) | Concesiones con opción de concesión al propietario |
| Cambio de tipo de columna usada por vistas (PostgreSQL) | El `ALTER TABLE` falla | Eliminar y recrear las vistas en una transacción, con sus privilegios |
| `CREATE OR REPLACE VIEW` cambiando columnas existentes (PostgreSQL) | Error | `DROP` y `CREATE` |
| Cambios en tablas base (Oracle) | Vistas `INVALID` descubiertas por las aplicaciones | Revisión de objetos inválidos y recompilación tras cada despliegue |
| `CREATE FORCE VIEW` (Oracle) | Vistas inválidas desde su creación | Usar solo cuando el orden de creación lo exige, y verificar después |
| DML sobre vistas de join (Oracle) | `ORA-01779` en tablas sin clave preservada | Revisar `USER_UPDATABLE_COLUMNS`; triggers `INSTEAD OF` |
| Reglas (`CREATE RULE`) en PostgreSQL | Comportamiento difícil de prever | Triggers `INSTEAD OF` o vistas actualizables automáticamente |
| Joins innecesarios en vistas genéricas | Costo adicional en cada consulta | Declarar claves y claves foráneas para permitir la eliminación de joins; vistas específicas |
| Vistas con cálculos costosos consultadas con mucha frecuencia | Recalcular en cada consulta | Vistas materializadas ([S6D5](S6D5_VISTAS_MATERIALIZADAS.md)) |

---

## 9. Resumen conceptual

- Una **vista** es una consulta con nombre guardada en el diccionario de datos; **no almacena datos** y se recalcula en cada consulta sobre los datos actuales.
- Sirve para **simplificar**, **abstraer** el esquema físico, aplicar **seguridad** por columnas o filas, garantizar **coherencia** en los cálculos y mantener **compatibilidad** durante los cambios de diseño.
- **PostgreSQL** guarda la vista como una **regla de reescritura** con el árbol de consulta ya analizado (`pg_rewrite`): las vistas sobreviven a renombrados, pero impiden eliminar o cambiar el tipo de las columnas que usan. **Oracle** guarda el **texto** y un **estado** (`VALID`/`INVALID`): los cambios en las tablas base invalidan las vistas, que se recompilan al usarse.
- Al consultarla, la vista se **expande** y el optimizador la fusiona con la consulta externa si es seguro; una vista simple no tiene costo de rendimiento. Agregados, funciones de ventana, `LIMIT`/`ROWNUM` y barreras de seguridad limitan la fusión.
- Las **vistas anidadas** ocultan consultas muy complejas y son una causa frecuente de problemas de rendimiento.
- Las vistas simples son **actualizables** (automáticamente en PostgreSQL 9.3+; en Oracle, también las de join sobre tablas de **clave preservada**). Para el resto, triggers **`INSTEAD OF`**.
- **`WITH CHECK OPTION`** impide escribir a través de la vista filas que luego no serían visibles; Oracle ofrece además **`WITH READ ONLY`**.
- Las vistas se ejecutan, por defecto, con los **privilegios del propietario**; PostgreSQL 15+ permite **`security_invoker`**. **`security_barrier`** (PostgreSQL) protege contra la filtración de datos a través de funciones; para seguridad por filas, **RLS** (PostgreSQL) y **VPD** (Oracle) son más robustos.
- El DBA gestiona las **dependencias** de las vistas en cada cambio de esquema: recreación ordenada en PostgreSQL, revisión y recompilación de objetos inválidos en Oracle.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Views (tutorial)](https://www.postgresql.org/docs/current/tutorial-views.html)
- [PostgreSQL — CREATE VIEW (vistas actualizables, `CHECK OPTION`, `security_barrier`, `security_invoker`)](https://www.postgresql.org/docs/current/sql-createview.html)
- [PostgreSQL — ALTER VIEW](https://www.postgresql.org/docs/current/sql-alterview.html)
- [PostgreSQL — Views and the Rule System](https://www.postgresql.org/docs/current/rules-views.html)
- [PostgreSQL — Rules and Privileges (`security_barrier`, `LEAKPROOF`)](https://www.postgresql.org/docs/current/rules-privileges.html)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL — Dependency Tracking](https://www.postgresql.org/docs/current/ddl-depend.html)
- [PostgreSQL — CREATE TRIGGER (`INSTEAD OF`)](https://www.postgresql.org/docs/current/sql-createtrigger.html)
- [PostgreSQL — `pg_views`](https://www.postgresql.org/docs/current/view-pg-views.html), [`pg_rewrite`](https://www.postgresql.org/docs/current/catalog-pg-rewrite.html)
- [PostgreSQL — The Information Schema](https://www.postgresql.org/docs/current/information-schema.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: CREATE VIEW](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-VIEW.html)
- [Oracle Database 19c — SQL Language Reference: ALTER VIEW](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-VIEW.html)
- [Oracle Database 19c — Administrator's Guide: Managing Views, Sequences, and Synonyms (vistas de join actualizables, tablas de clave preservada)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-views-sequences-and-synonyms.html)
- [Oracle Database 19c — Concepts: Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/partitions-views-and-other-schema-objects.html)
- [Oracle Database 19c — Development Guide: Schema Object Dependency](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/schema-object-dependency.html)
- [Oracle Database 19c — Development Guide: Edition-Based Redefinition (editioning views)](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)
- [Oracle Database 19c — Security Guide: Using Oracle Virtual Private Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/using-oracle-vpd-to-control-data-access.html)
- [Oracle Database 19c — PL/SQL Packages: `UTL_RECOMP`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/UTL_RECOMP.html), [`DBMS_UTILITY.EXPAND_SQL_TEXT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_UTILITY.html)
- [Oracle Database 19c — Reference: `USER_UPDATABLE_COLUMNS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_UPDATABLE_COLUMNS.html)
- [Oracle Database 23ai — JSON-Relational Duality Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/jsnvu/)
