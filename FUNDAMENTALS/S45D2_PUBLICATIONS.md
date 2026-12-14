# Semana 45 · Día 2 — Replicación y alta disponibilidad: Publications

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Publications (publicaciones)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Una **publicación** (*publication*) es un objeto de una base de datos PostgreSQL que define **qué cambios** se ofrecen a la replicación lógica: qué **tablas**, qué **operaciones** (`INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`), y opcionalmente qué **filas** (filtros) y qué **columnas** (listas de columnas). Se crea en el servidor **publicador** con `CREATE PUBLICATION`.

Las suscripciones (día 3) se conectan al publicador y piden recibir los cambios de una o varias publicaciones.

### 1.2 Propósito

- Delimitar con precisión **el conjunto de datos replicado**.
- Separar flujos de replicación con propósitos distintos (por ejemplo, una publicación para informes y otra para un microservicio).
- Reducir el volumen transferido y proteger datos que no deben salir de la base de datos (columnas sensibles, filas de otros clientes).

### 1.3 Importancia y contexto

La publicación es el "contrato" del lado del origen. Una publicación mal definida puede replicar datos sensibles, provocar errores en el **publicador** (por ejemplo, `UPDATE` que fallan por falta de identidad de réplica) o dejar fuera tablas nuevas sin que nadie lo advierta.

---

## 2. Fundamentos y conceptos

### 2.1 Ámbito de una publicación

| Forma | Sintaxis | Incluye |
|---|---|---|
| Tablas concretas | `FOR TABLE t1, t2` | Las tablas listadas |
| Todas las tablas | `FOR ALL TABLES` | Todas las tablas de la base de datos, **incluidas las que se creen en el futuro** (requiere superusuario) |
| Esquemas completos (PG 15+) | `FOR TABLES IN SCHEMA s1, s2` | Todas las tablas de esos esquemas, **incluidas las futuras** |
| Combinación (PG 15+) | `FOR TABLE t1, TABLES IN SCHEMA s2` | Ambas |
| Vacía | `CREATE PUBLICATION p;` | Ninguna tabla (se añaden después con `ALTER PUBLICATION`) |

Una publicación pertenece a **una base de datos**; no abarca todo el clúster.

### 2.2 Operaciones publicadas

```sql
CREATE PUBLICATION p FOR TABLE t WITH (publish = 'insert, update, delete, truncate');
```

- Por defecto se publican las cuatro.
- Publicar solo `insert` es útil, por ejemplo, para tablas de eventos que solo se añaden y se purgan en el origen sin que el destino deba purgarse.
- Las operaciones no publicadas **no se replican**, pero siguen ejecutándose normalmente en el publicador.

### 2.3 Identidad de réplica (*replica identity*)

Para replicar `UPDATE` y `DELETE`, el publicador debe incluir en el WAL los datos que permitan **identificar la fila** en el suscriptor. Eso se controla por tabla con `ALTER TABLE ... REPLICA IDENTITY`:

| Modo | Qué se registra de la fila antigua | Requisitos / efectos |
|---|---|---|
| **`DEFAULT`** | Columnas de la **clave primaria** (si cambian, o siempre que se necesiten para identificarla) | Modo por defecto; si no hay clave primaria, equivale a `NOTHING` |
| **`USING INDEX nombre`** | Columnas de un **índice único** no parcial, no diferible, sobre columnas `NOT NULL` | Alternativa cuando no hay PK pero sí una clave única |
| **`FULL`** | **Todas las columnas** de la fila antigua | Funciona sin claves, pero aumenta el WAL y obliga al suscriptor a buscar la fila comparando todas las columnas (lento sin índices adecuados) |
| **`NOTHING`** | Nada | `UPDATE` y `DELETE` no se pueden replicar |

**Consecuencia crítica:** si una tabla con identidad `NOTHING` (o `DEFAULT` sin clave primaria) se incluye en una publicación que publica `update` o `delete`, entonces **los `UPDATE`/`DELETE` sobre esa tabla fallan en el publicador**:

```text
ERROR:  cannot update table "logs" because it does not have a replica identity and publishes updates
HINT:  To enable updating the table, set REPLICA IDENTITY using ALTER TABLE.
```

Añadir una tabla a una publicación puede, por tanto, **romper la aplicación** en producción.

### 2.4 Filtros de filas (PG 15+)

```sql
CREATE PUBLICATION pub_norte FOR TABLE ventas.pedidos WHERE (region = 'NORTE');
```

- Solo se replican las filas que cumplen la condición.
- Restricciones de la expresión: debe ser simple, sin funciones no inmutables, sin subconsultas, sin funciones definidas por el usuario, referenciando solo columnas de la tabla.
- Si la publicación publica `update` o `delete`, las columnas usadas en el filtro deben formar parte de la **identidad de réplica**, para que el publicador pueda evaluar el filtro sobre la fila antigua.
- **Transformación de operaciones:** un `UPDATE` que hace que una fila **entre** en el filtro se envía como `INSERT`; uno que hace que **salga** se envía como `DELETE`; si la fila nunca cumple el filtro, no se envía nada.
- La sincronización inicial (día 3) también aplica el filtro.

### 2.5 Listas de columnas (PG 15+)

```sql
CREATE PUBLICATION pub_clientes FOR TABLE ventas.clientes (id, nombre, ciudad);
```

- Solo se replican las columnas indicadas.
- Si la publicación publica `update` o `delete`, la lista debe incluir las columnas de la **identidad de réplica**.
- Útil para **excluir datos sensibles** (por ejemplo, documentos de identidad, datos bancarios) del flujo replicado.
- En el suscriptor, las columnas no replicadas pueden no existir o tomar valores por defecto.

### 2.6 Tablas particionadas

| Opción | Comportamiento |
|---|---|
| `publish_via_partition_root = false` (por defecto) | Los cambios se publican **con la identidad de la partición** donde ocurrieron; el suscriptor necesita las mismas particiones (o tablas con esos nombres) |
| `publish_via_partition_root = true` | Los cambios se publican **como si ocurrieran en la tabla raíz**; el suscriptor puede tener otra estructura de particiones o una tabla no particionada |

Publicar una tabla particionada incluye todas sus particiones, presentes y futuras.

---

## 3. Arquitectura y componentes

### 3.1 Catálogo

| Vista / tabla | Contenido |
|---|---|
| `pg_publication` | Publicaciones: nombre, propietario, `puballtables`, operaciones publicadas (`pubinsert`, `pubupdate`...), `pubviaroot` |
| `pg_publication_rel` | Tablas incluidas explícitamente, con filtros (`prqual`) y columnas (`prattrs`) |
| `pg_publication_namespace` (PG 15+) | Esquemas incluidos |
| **`pg_publication_tables`** | Vista que **resuelve** todas las tablas efectivamente publicadas (incluidas las de `FOR ALL TABLES` y esquemas), con filtros y columnas |

En `psql`: `\dRp+` lista las publicaciones con su detalle.

### 3.2 Permisos

| Operación | Requisito |
|---|---|
| `CREATE PUBLICATION ... FOR TABLE` | Privilegio `CREATE` en la base de datos y ser propietario de las tablas |
| `FOR ALL TABLES` / `FOR TABLES IN SCHEMA` | Superusuario |
| Leer los datos para la sincronización inicial | El rol de conexión de la suscripción necesita `SELECT` sobre las tablas |
| Recibir cambios | El rol de conexión necesita el atributo `REPLICATION` (o superusuario) |

### 3.3 Cómo usa la publicación el walsender

1. La suscripción, al conectar, indica los **nombres de las publicaciones**.
2. El walsender lógico, mediante `pgoutput`, decodifica cada cambio del WAL.
3. Para cada cambio, comprueba si la tabla pertenece a alguna de esas publicaciones (según la definición vigente en el catálogo **en el momento del cambio**), si la operación está publicada, si la fila cumple el filtro y qué columnas enviar.
4. Envía solo lo que corresponde.

Como la decodificación usa el catálogo **histórico** (tal como era cuando se generó el WAL), los cambios de definición de una publicación surten efecto para el WAL generado **después** del cambio.

---

## 4. Funcionamiento interno

### 4.1 Modificar una publicación

| Operación | Sintaxis |
|---|---|
| Añadir tablas | `ALTER PUBLICATION p ADD TABLE t3;` |
| Quitar tablas | `ALTER PUBLICATION p DROP TABLE t1;` |
| Reemplazar la lista | `ALTER PUBLICATION p SET TABLE t2, t3;` |
| Añadir/quitar esquemas (PG 15+) | `ALTER PUBLICATION p ADD TABLES IN SCHEMA s;` |
| Cambiar operaciones u opciones | `ALTER PUBLICATION p SET (publish = 'insert');` |
| Cambiar filtro o columnas | `ALTER PUBLICATION p SET TABLE t WHERE (...)` / `(col1, col2)` |
| Renombrar, cambiar propietario | `ALTER PUBLICATION p RENAME TO ...`, `OWNER TO ...` |
| Eliminar | `DROP PUBLICATION p;` |

**Importante:** añadir una tabla a la publicación **no** hace que los suscriptores empiecen a recibirla automáticamente: cada suscripción debe ejecutar **`ALTER SUBSCRIPTION ... REFRESH PUBLICATION`** (día 3), que también realiza la sincronización inicial de la nueva tabla. Con `FOR ALL TABLES` o `TABLES IN SCHEMA`, las tablas nuevas entran en la publicación automáticamente, pero el suscriptor igualmente necesita crearlas y refrescar.

### 4.2 Varias publicaciones sobre la misma tabla

Una tabla puede estar en varias publicaciones. Si una suscripción recibe varias publicaciones que incluyen la misma tabla con filtros o columnas distintos:

- **Filtros:** se combinan con `OR` (una fila se envía si cumple cualquiera de ellos); si alguna publicación no tiene filtro para esa tabla, se envían todas las filas.
- **Listas de columnas:** en versiones recientes deben ser **iguales** entre publicaciones de la misma suscripción; si difieren, la suscripción falla con error.

### 4.3 Impacto en el publicador

- Una publicación por sí sola **no genera trabajo**: el coste aparece cuando existen slots/suscripciones que la consumen.
- `REPLICA IDENTITY FULL` aumenta el **volumen de WAL** (se registra la fila antigua completa en cada `UPDATE`/`DELETE`).
- Los filtros de filas y las listas de columnas se evalúan en el **walsender**, consumiendo CPU del publicador, pero reducen el tráfico y el trabajo del suscriptor.

### 4.4 Columnas generadas (PG 18)

Hasta PG 17, las **columnas generadas** (`GENERATED ALWAYS AS ... STORED`) no se replicaban: el suscriptor las calculaba localmente. PG 18 añade la opción de publicarlas (`publish_generated_columns`) para destinos que no tienen la misma definición (por ejemplo, sistemas externos o tablas sin la columna generada). Comprobar la sintaxis exacta en la documentación de la versión.

---

## 5. Conceptos técnicos importantes

### 5.1 Diseño de publicaciones

| Recomendación | Motivo |
|---|---|
| Una publicación por **flujo o consumidor** | Permite modificar un flujo sin afectar a otros |
| Preferir **listas explícitas** de tablas para flujos críticos | Evita incluir tablas nuevas sin preparación (identidad de réplica, esquema en el suscriptor) |
| Usar `FOR ALL TABLES` en **migraciones/actualizaciones** | Garantiza que no falte nada |
| **Revisar la identidad de réplica** antes de añadir tablas | Evita errores en la aplicación del publicador |
| Usar **listas de columnas** para datos sensibles | Minimiza la exposición |
| Documentar el **propósito** de cada publicación | Facilita la gestión y la retirada |

### 5.2 Comprobación de identidades de réplica

Antes de publicar `update`/`delete`, se identifican las tablas sin clave primaria ni identidad adecuada (ejemplo 6.4). Opciones por orden de preferencia:

1. Añadir una **clave primaria**.
2. Usar un **índice único** existente (`REPLICA IDENTITY USING INDEX`).
3. Usar **`REPLICA IDENTITY FULL`**, aceptando más WAL y, en el suscriptor, búsquedas costosas salvo que exista un índice utilizable.
4. Publicar solo `insert` para esa tabla (si el caso de uso lo permite).

### 5.3 Seguridad

- Una publicación expone datos a cualquier suscriptor que pueda conectarse con un rol con permisos suficientes. El control de acceso está en `pg_hba.conf`, el atributo `REPLICATION` y los privilegios `SELECT`.
- Los filtros y listas de columnas son una herramienta de **minimización de datos**, no un sustituto del control de acceso.
- El tráfico debe cifrarse (SSL).

### 5.4 Publicaciones y TRUNCATE

- Si se publica `truncate`, un `TRUNCATE` en el publicador vacía las tablas correspondientes en el suscriptor.
- Si varias tablas relacionadas por claves foráneas se truncan juntas, el suscriptor las trunca juntas (si están en la suscripción); si alguna tabla referenciante no está suscrita, el `TRUNCATE` en el suscriptor puede fallar.

---

## 6. Ejemplos ilustrativos

### 6.1 Publicación de tablas concretas

```sql
CREATE PUBLICATION pub_catalogo
  FOR TABLE ventas.productos, ventas.categorias
  WITH (publish = 'insert, update, delete');
```

**Qué representa:** un flujo limitado a dos tablas, sin propagar `TRUNCATE` (por ejemplo, para proteger al destino de vaciados accidentales).

### 6.2 Publicación por esquema (PG 15+)

```sql
CREATE PUBLICATION pub_contabilidad FOR TABLES IN SCHEMA contabilidad;
```

**Qué representa:** todas las tablas del esquema `contabilidad`, incluidas las que se creen en el futuro. Requiere superusuario. Las tablas nuevas deben crearse también en el suscriptor antes de refrescar la suscripción.

### 6.3 Filtro de filas y lista de columnas

```sql
ALTER TABLE ventas.pedidos REPLICA IDENTITY USING INDEX pedidos_id_region_uk;

CREATE PUBLICATION pub_region_norte
  FOR TABLE ventas.pedidos (id, region, cliente_id, fecha, importe, estado)
        WHERE (region = 'NORTE');
```

**Qué representa:** el suscriptor de la región norte recibe solo sus pedidos y solo las columnas necesarias. Como se publican `update` y `delete`, la columna `region` (usada en el filtro) forma parte de la identidad de réplica (índice único sobre `id, region`), y las columnas de la identidad están incluidas en la lista. Si un pedido cambia de región `NORTE` a `SUR`, el suscriptor del norte recibe un `DELETE`.

### 6.4 Detectar tablas sin identidad de réplica utilizable

```sql
SELECT n.nspname AS esquema, c.relname AS tabla,
       CASE c.relreplident
            WHEN 'd' THEN 'DEFAULT' WHEN 'n' THEN 'NOTHING'
            WHEN 'f' THEN 'FULL'    WHEN 'i' THEN 'INDEX' END AS replica_identity
FROM   pg_class c
JOIN   pg_namespace n ON n.oid = c.relnamespace
WHERE  c.relkind IN ('r', 'p')
  AND  n.nspname NOT IN ('pg_catalog', 'information_schema')
  AND  (c.relreplident = 'n'
        OR (c.relreplident = 'd'
            AND NOT EXISTS (SELECT 1 FROM pg_index i
                            WHERE i.indrelid = c.oid AND i.indisprimary)));
```

**Qué representa:** tablas que, si se añaden a una publicación con `update`/`delete`, harían fallar esas operaciones en el publicador. Debe revisarse antes de cualquier `FOR ALL TABLES` o `ADD TABLE`.

### 6.5 Tablas efectivamente publicadas

```sql
SELECT pubname, schemaname, tablename, attnames, rowfilter
FROM   pg_publication_tables
ORDER  BY pubname, schemaname, tablename;
```

```text
     pubname      | schemaname | tablename |               attnames                 |      rowfilter
------------------+------------+-----------+----------------------------------------+---------------------
 pub_catalogo     | ventas     | categorias| {id,nombre}                            |
 pub_catalogo     | ventas     | productos | {id,nombre,precio,categoria_id}        |
 pub_region_norte | ventas     | pedidos   | {id,region,cliente_id,fecha,importe,estado} | (region = 'NORTE'::text)
```

**Qué representa:** la vista resuelve el contenido real de cada publicación (columnas y filtros incluidos; `attnames` y `rowfilter` existen desde PG 15).

### 6.6 Publicar una tabla particionada a través de la raíz

```sql
CREATE PUBLICATION pub_movimientos
  FOR TABLE contabilidad.movimientos
  WITH (publish_via_partition_root = true);
```

**Qué representa:** el suscriptor puede tener `contabilidad.movimientos` como tabla simple o con otro esquema de particionado: los cambios llegan como cambios de la tabla raíz.

### 6.7 Añadir una tabla de forma segura

```sql
-- 1. Publicador: comprobar identidad de réplica
SELECT relreplident FROM pg_class WHERE oid = 'ventas.devoluciones'::regclass;   -- 'd' y con PK: OK

-- 2. Suscriptor: crear la tabla con la misma estructura (pg_dump -s -t ventas.devoluciones)

-- 3. Publicador: añadirla a la publicación
ALTER PUBLICATION pub_catalogo ADD TABLE ventas.devoluciones;

-- 4. Suscriptor: refrescar la suscripción (copia inicial de la nueva tabla)
ALTER SUBSCRIPTION sub_catalogo REFRESH PUBLICATION;
```

**Qué representa:** el orden correcto: identidad de réplica → tabla en el suscriptor → publicación → refresco. Invertir los pasos 2 y 4 provoca errores en la suscripción.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL publicaciones | Oracle GoldenGate (referencia) |
|---|---|---|
| Definición del conjunto replicado | `CREATE PUBLICATION` (tablas, esquemas, filtros, columnas) | Parámetros de *Extract*: `TABLE`, `TABLEEXCLUDE`, `FILTER`, `COLS`/`COLSEXCEPT` |
| Identificación de filas | `REPLICA IDENTITY` | **Supplemental logging** (`ADD TRANDATA`, `ADD SCHEMATRANDATA`) para registrar columnas clave en el redo |
| Efecto de no tener clave | UPDATE/DELETE fallan en el publicador si se publican | Se usan todas las columnas como clave (`KEYCOLS` recomendable) |
| Transformaciones | Limitadas (filtros, columnas, raíz de partición) | Amplias (mapeos, funciones, columnas calculadas) |

El concepto de **supplemental logging** en Oracle cumple el mismo papel que la identidad de réplica: hacer que el log contenga los datos necesarios para identificar la fila en el destino.

---

## 8. Enfoque profesional DBA

- **Diseñar publicaciones por flujo**, con propósito y responsable documentados.
- **Verificar identidades de réplica** antes de publicar `update`/`delete`; preferir claves primarias.
- **Usar listas de columnas y filtros** para minimizar datos sensibles y tráfico.
- **Controlar el alcance** de `FOR ALL TABLES` y `TABLES IN SCHEMA`: incluyen tablas futuras.
- **Coordinar los cambios** de publicación con los suscriptores (esquema y `REFRESH PUBLICATION`).
- **Revisar periódicamente** `pg_publication_tables` frente a lo esperado.
- **Evaluar el coste** de `REPLICA IDENTITY FULL` (WAL y rendimiento del suscriptor).
- **Eliminar publicaciones** sin consumidores como parte de la retirada de flujos.

---

## 9. Consideraciones técnicas

- **Añadir tablas sin identidad de réplica** a publicaciones con `update`/`delete` rompe esas operaciones en el publicador.
- **`FOR ALL TABLES` y `TABLES IN SCHEMA`** requieren superusuario e incluyen tablas futuras.
- **Las tablas nuevas** no llegan al suscriptor sin `REFRESH PUBLICATION`.
- **Filtros de filas**: expresiones simples; columnas del filtro en la identidad de réplica si se publican `update`/`delete`.
- **Listas de columnas**: deben incluir la identidad de réplica si se publican `update`/`delete`; deben coincidir entre publicaciones de una misma suscripción.
- **Filtros y columnas** requieren PG 15+ en el publicador.
- **No se publican** vistas, vistas materializadas, tablas foráneas, tablas temporales ni unlogged.
- **Una publicación es por base de datos.**

---

## 10. Resumen conceptual

- Una **publicación** define qué cambios ofrece el publicador: **tablas** (`FOR TABLE`, `FOR ALL TABLES`, `FOR TABLES IN SCHEMA`), **operaciones** (`publish`), **filas** (`WHERE`, PG 15+) y **columnas** (PG 15+).
- La **identidad de réplica** (`DEFAULT`, `USING INDEX`, `FULL`, `NOTHING`) es imprescindible para replicar `UPDATE`/`DELETE`; sin ella, esas operaciones **fallan en el publicador**.
- Los filtros transforman `UPDATE` en `INSERT`/`DELETE` cuando una fila entra o sale del filtro.
- **`publish_via_partition_root`** permite estructuras de particiones distintas en el suscriptor.
- Cambiar una publicación exige **`REFRESH PUBLICATION`** en los suscriptores.
- Se consulta con **`pg_publication_tables`** y `\dRp+`.

---

## 11. Referencias y documentación

- [Logical Replication — Publication](https://www.postgresql.org/docs/current/logical-replication-publication.html)
- [Logical Replication — Row Filters](https://www.postgresql.org/docs/current/logical-replication-row-filter.html)
- [Logical Replication — Column Lists](https://www.postgresql.org/docs/current/logical-replication-col-lists.html)
- [CREATE PUBLICATION](https://www.postgresql.org/docs/current/sql-createpublication.html)
- [ALTER PUBLICATION](https://www.postgresql.org/docs/current/sql-alterpublication.html)
- [ALTER TABLE — REPLICA IDENTITY](https://www.postgresql.org/docs/current/sql-altertable.html#SQL-ALTERTABLE-REPLICA-IDENTITY)
- [pg_publication_tables](https://www.postgresql.org/docs/current/view-pg-publication-tables.html)
- [Oracle GoldenGate Documentation](https://docs.oracle.com/en/middleware/goldengate/) (referencia comparativa)
