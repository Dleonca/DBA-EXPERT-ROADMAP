# Semana 40 · Día 3 — Backup y recuperación avanzada: Backups selectivos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Backups selectivos
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **backup selectivo** es una copia de seguridad que incluye **solo una parte** de los datos o de la estructura de una base de datos: determinados esquemas, tablas, tipos de objeto, secciones (estructura o datos), o incluso un subconjunto de filas. Se opone al **backup completo**, que copia todo.

En PostgreSQL, la selección se realiza principalmente con **backups lógicos** (`pg_dump` y `COPY`), porque los backups físicos operan sobre el **clúster completo** y no permiten separar tablas o bases de datos individuales.

La selectividad puede aplicarse en dos momentos:

| Momento | Herramienta | Ejemplo |
|---|---|---|
| **Al generar el backup** | `pg_dump` con filtros, `COPY` | Volcar solo el esquema `contabilidad` |
| **Al restaurar** | `pg_restore` con filtros o listas TOC | Restaurar solo la tabla `pedidos` desde un dump completo |

### 1.2 Propósito

- **Reducir tiempo, tamaño y carga** cuando no se necesita todo (por ejemplo, excluir tablas de logs o auditoría reconstruibles).
- **Proteger objetos críticos** con mayor frecuencia que el resto (por ejemplo, tablas de configuración que se modifican manualmente).
- **Refrescar entornos** de desarrollo y pruebas con una parte de los datos.
- **Exportar** datos a otros sistemas o equipos.
- **Archivar** datos históricos (particiones antiguas) antes de eliminarlos.
- **Cumplir requisitos de privacidad:** excluir o enmascarar datos personales en copias para entornos no productivos.

### 1.3 Importancia y contexto

Los días 1 y 2 presentaron `pg_dump` y `pg_restore` con sus opciones de filtrado. Este día se centra en el **diseño** de backups selectivos: qué se puede y qué no se puede separar, qué problemas de **dependencias** y **consistencia** aparecen, y cuándo un backup selectivo es una buena idea y cuándo es una fuente de riesgo.

Un backup selectivo mal diseñado es peligroso: **parece** un backup, pero en el momento de restaurarlo puede faltar una tabla referenciada, un tipo, una función, una secuencia o la coherencia temporal entre tablas.

---

## 2. Fundamentos y conceptos

### 2.1 Granularidad posible en PostgreSQL

| Nivel | ¿Backup selectivo posible? | Cómo |
|---|---|---|
| Clúster completo | — (es el backup completo) | Backup físico, `pg_dumpall` |
| Base de datos | Sí (lógico) | `pg_dump -d basedatos` |
| Esquema | Sí (lógico) | `pg_dump -n` / `-N` |
| Tabla | Sí (lógico) | `pg_dump -t` / `-T` |
| Tabla con particiones | Sí (lógico) | `--table-and-children` (PG 16+), patrones |
| Solo estructura / solo datos | Sí | `--schema-only` / `--data-only` / `--section` |
| Datos de ciertas tablas excluidos | Sí | `--exclude-table-data` |
| Extensión | Sí | `-e` / `--extension` (PG 14+) |
| Subconjunto de filas | Sí, fuera de `pg_dump` | `COPY (SELECT ...) TO` |
| Tablespace o base de datos en un **backup físico** | **No** | Un backup físico solo es restaurable como clúster completo |

### 2.2 Por qué un backup físico no puede ser selectivo

Los archivos de datos de PostgreSQL no son autónomos:

- El **catálogo del sistema** (qué tablas existen, sus columnas, sus OIDs) vive en cada base de datos y en los catálogos compartidos del clúster (`global/`).
- El **estado de las transacciones** (`pg_xact`), los multixacts y el WAL son **comunes a todo el clúster**.
- La visibilidad de cada fila depende de los identificadores de transacción (XID) y del estado registrado en `pg_xact`.

Copiar solo los archivos de una tabla o de una base de datos y llevarlos a otro clúster **no funciona**: los XID, OIDs y archivos de estado no coincidirían. Por eso, en PostgreSQL, toda selección a nivel de objeto es **lógica**. (Herramientas de backup físico de terceros pueden permitir restaurar físicamente solo ciertas bases de datos **dentro del mismo clúster restaurado**, pero el clúster sigue siendo la unidad de recuperación.)

### 2.3 Dependencias entre objetos

Los objetos de una base de datos forman un **grafo de dependencias**:

```text
  tipo ventas.estado_pedido ──┐
                              ▼
  esquema ventas ──► tabla ventas.pedidos ──► índice pedidos_fecha_idx
                              │      ▲
                              │      └── FK ── tabla ventas.lineas_pedido
                              ▼
          función ventas.total_pedido() ──► vista ventas.resumen_diario
                              │
                              ▼
          secuencia (identity) ventas.pedidos_id_seq
```

Al seleccionar un subconjunto:

- **`pg_dump -t tabla` no incluye automáticamente los objetos de los que la tabla depende** (esquema, tipos, funciones usadas en `DEFAULT` o en `CHECK`, tablas referenciadas por claves foráneas). La documentación lo indica expresamente: con `-t`, `pg_dump` no intenta volcar otros objetos de los que dependan las tablas seleccionadas.
- Sí incluye lo que "pertenece" a la tabla: sus índices, restricciones, triggers, políticas, permisos y la secuencia asociada a columnas identity o serial.
- Al restaurar, si falta una dependencia, la creación del objeto falla (por ejemplo, `type "ventas.estado_pedido" does not exist`) o una clave foránea no puede crearse.

### 2.4 Consistencia temporal entre partes

Un único `pg_dump` siempre es consistente (un solo snapshot), **aunque sea selectivo**. El problema aparece al **dividir** un backup en varias ejecuciones:

```text
02:00  pg_dump -t pedidos          → pedidos tal como estaba a las 02:00
02:40  pg_dump -t lineas_pedido    → lineas_pedido tal como estaba a las 02:40
```

Entre las 02:00 y las 02:40 se crearon pedidos con sus líneas. Al restaurar ambos archivos, `lineas_pedido` contiene líneas de pedidos que **no existen** en `pedidos`: la clave foránea no se podrá crear o habrá datos huérfanos.

Soluciones:

- Incluir todas las tablas relacionadas **en un mismo `pg_dump`** (varios `-t` o un patrón).
- Usar un **snapshot exportado** compartido por varias ejecuciones (`--snapshot`).
- Asumir conscientemente la inconsistencia para tablas sin relación funcional entre sí.

### 2.5 Selección en el backup vs selección en la restauración

| Estrategia | Ventajas | Inconvenientes |
|---|---|---|
| **Backup completo + restauración selectiva** | Siempre se dispone de todo; la selección se decide en el momento de necesidad; un solo snapshot consistente | Mayor tamaño y duración del backup |
| **Backup selectivo** | Menor tamaño, duración y carga | Lo que no se incluyó **no se puede recuperar**; riesgo de dependencias y consistencia |

Como regla profesional: **la restauración selectiva desde un backup completo es la opción por defecto**; el backup selectivo se reserva para casos con una justificación clara (tamaño, frecuencia diferenciada, exportación, privacidad).

---

## 3. Arquitectura y componentes

### 3.1 Mecanismos de selección de `pg_dump`

| Mecanismo | Opciones | Notas |
|---|---|---|
| **Por esquema** | `-n patrón`, `-N patrón` | Incluye todos los objetos del esquema; las extensiones que viven en el esquema no se vuelcan con `-n` (solo con dump completo o `-e`) |
| **Por tabla** | `-t patrón`, `-T patrón` | Incluye tablas, vistas, vistas materializadas, secuencias y tablas foráneas que coinciden |
| **Por tabla y sus hijas** | `--table-and-children`, `--exclude-table-and-children` (PG 16+) | Para tablas particionadas o con herencia |
| **Por datos** | `--exclude-table-data`, `--exclude-table-data-and-children` (PG 16+) | Mantiene la definición, omite filas |
| **Por sección** | `-s`, `-a`, `--section=pre-data\|data\|post-data` | Estructura, datos o post-data por separado |
| **Por extensión** | `-e patrón` (PG 14+), `--exclude-extension` (PG 17+) | Selección de extensiones |
| **Desde archivo** | `--filter=archivo` (PG 17+) | Reglas `include`/`exclude` sobre `table`, `table_data`, `table_and_children`, `schema`, `extension`, `foreign_data`, etc. |
| **Validación** | `--strict-names` | Falla si un patrón `-t`/`-n` no coincide con ningún objeto |

### 3.2 Patrones

Los patrones siguen las reglas de `psql`:

- `*` coincide con cualquier secuencia de caracteres; `?` con un carácter.
- `esquema.tabla` califica por esquema; `ventas.*` = todas las tablas del esquema `ventas`.
- Los nombres se convierten a minúsculas salvo que se escriban entre comillas dobles; en la shell, hay que proteger las comillas y los asteriscos: `-t '"Ventas"."Pedidos"'`, `-t 'ventas.ped*'`.
- Las exclusiones (`-T`, `-N`) se aplican **después** de las inclusiones.

### 3.3 `COPY` para subconjuntos de filas

`pg_dump` no filtra filas. Para respaldar o exportar **un subconjunto de filas** se usa `COPY`:

- `COPY (SELECT ...) TO 'archivo'` — escribe en el **servidor**; requiere superusuario o el rol `pg_write_server_files`.
- `\copy (SELECT ...) TO 'archivo'` — metacomando de `psql` que escribe en la **máquina cliente** con los permisos del usuario conectado.

Es un mecanismo de **exportación de datos**, no un backup completo del objeto: no incluye definición, índices, restricciones ni permisos.

### 3.4 Snapshots exportados

Para que varias herramientas o ejecuciones vean exactamente el mismo estado de la base de datos:

1. Una sesión abre una transacción `REPEATABLE READ` y ejecuta `SELECT pg_export_snapshot();`, que devuelve un identificador.
2. La sesión **debe permanecer abierta** mientras se use el snapshot.
3. Otras sesiones (o `pg_dump --snapshot=id`) importan ese snapshot y ven los mismos datos.

Es el mismo mecanismo que usa internamente el dump paralelo.

---

## 4. Funcionamiento interno

### 4.1 Cómo aplica `pg_dump` la selección

1. Lee **todo** el catálogo de la base de datos.
2. Marca cada objeto como "a volcar" o "no volcar" según las opciones de inclusión y exclusión (primero inclusiones, luego exclusiones).
3. Para los objetos marcados, determina los objetos **dependientes que pertenecen a ellos** (índices, restricciones, triggers, ACLs, comentarios) y los incluye.
4. **No** añade los objetos de los que dependen (esquemas padre, tipos, funciones, tablas referenciadas), salvo los casos documentados (como la secuencia de una columna identity/serial).
5. Bloquea con `ACCESS SHARE` **solo las tablas seleccionadas**.
6. Vuelca en el orden de dependencias.

Una consecuencia relevante del paso 5: un dump selectivo **bloquea menos objetos** y durante menos tiempo, reduciendo su interferencia con DDL concurrente.

### 4.2 Claves foráneas en dumps selectivos

Si se vuelca `lineas_pedido` sin `pedidos`, el dump incluye la restricción `FOREIGN KEY` de `lineas_pedido` hacia `pedidos`. Al restaurar en una base donde `pedidos` no existe:

- La tabla y sus datos se restauran.
- La creación de la clave foránea **falla** (`relation "ventas.pedidos" does not exist`).

Al restaurar en una base donde `pedidos` sí existe pero con datos de otro momento, la clave foránea puede fallar por **filas huérfanas**. Por eso los grupos de tablas relacionadas se respaldan y restauran **juntos**.

### 4.3 Tablas particionadas

En una tabla particionada, los datos residen en las **particiones**, no en la tabla raíz:

- `pg_dump -t ventas.pedidos` sobre la tabla raíz incluye la definición de la raíz pero **no** las particiones (que son tablas distintas), salvo que el patrón también coincida con ellas.
- `--table-and-children=ventas.pedidos` (PG 16+) incluye la raíz y todas sus particiones.
- `--load-via-partition-root` hace que los datos se carguen a través de la tabla raíz, de modo que PostgreSQL decida en qué partición va cada fila al restaurar; útil si el esquema de particionamiento del destino es distinto o si la función de partición depende de la collation o de la codificación.

### 4.4 Restauración selectiva desde un dump completo

`pg_restore` sobre un archivo custom/directory:

1. Lee el TOC completo.
2. Aplica los filtros (`-n`, `-t`, `-I`, `-P`, `-T`, `--section`) o la lista `-L`.
3. Restaura solo las entradas seleccionadas.

A diferencia de `pg_dump -t`, **`pg_restore -t` restaura solo la entrada de la tabla** (estructura y datos), **no sus índices ni restricciones**, que son entradas separadas. Para recuperar una tabla "completa" se usa una lista TOC (ver día 2).

---

## 5. Conceptos técnicos importantes

### 5.1 Casos de uso legítimos

| Caso | Diseño recomendado |
|---|---|
| Excluir tablas grandes y reconstruibles (logs, colas, caché, staging) | Dump completo con `--exclude-table-data` sobre esas tablas: se conserva su estructura |
| Backup frecuente de tablas de configuración críticas | Dump selectivo adicional (más frecuente) **además** del backup completo |
| Refresco de entornos no productivos | Dump completo o selectivo + exclusión/enmascaramiento de datos personales |
| Archivado de particiones antiguas | Dump de la partición (`-t` sobre la partición) antes de `DETACH` y `DROP`, con verificación de restaurabilidad |
| Entrega de datos a otro equipo | Dump de un esquema concreto o `COPY` de consultas |
| Multitenencia por esquema | Dump por esquema (`-n cliente_x`) para entregar o migrar un cliente |
| Exportación de estructura para control de cambios | `--schema-only` |

### 5.2 Riesgos

| Riesgo | Descripción |
|---|---|
| **Omisión inadvertida** | Un objeto nuevo creado después de diseñar el backup no coincide con los patrones y queda fuera |
| **Dependencias incompletas** | Faltan esquemas, tipos, funciones, extensiones o tablas referenciadas |
| **Inconsistencia temporal** | Partes respaldadas en momentos distintos |
| **Falsa sensación de seguridad** | Un backup selectivo exitoso no garantiza que la aplicación sea recuperable |
| **Patrones mal escritos** | Mayúsculas, comillas o comodines interpretados por la shell que no seleccionan lo esperado |
| **Exclusiones peligrosas** | Excluir datos de una tabla que se creía reconstruible pero no lo era |

Medidas de control:

- `--strict-names` para que un patrón sin coincidencias sea un error.
- Revisar periódicamente el contenido del backup (`pg_restore -l`) frente al catálogo actual.
- Mantener las **reglas de selección versionadas** (por ejemplo, en un archivo `--filter`) y revisarlas cuando cambie el modelo de datos.
- **Restaurar** el backup selectivo en un entorno de prueba para comprobar que es autosuficiente.

### 5.3 Privacidad y enmascaramiento

Copiar datos de producción a entornos no productivos suele chocar con normativas de protección de datos. Un backup selectivo puede formar parte de la solución:

- Excluir datos de tablas sensibles (`--exclude-table-data`).
- Exportar con `COPY (SELECT ...)` aplicando transformaciones (anonimización, seudonimización).
- Restaurar y luego enmascarar en el destino antes de abrir el acceso.

`pg_dump` no enmascara datos por sí mismo; existen extensiones y herramientas de terceros para ello.

### 5.4 Relación con RPO y RTO

- Un backup selectivo **frecuente** de tablas críticas puede reducir el **RPO** de esas tablas frente a errores lógicos, sin aumentar el coste del backup completo.
- Un backup completo excluyendo datos reconstruibles reduce el **tiempo de backup y de restauración**, mejorando el **RTO**, siempre que exista un procedimiento documentado para reconstruir los datos excluidos.

---

## 6. Ejemplos ilustrativos

### 6.1 Un esquema completo

```bash
pg_dump -h db01 -U backup_user -d erp \
        -n contabilidad --strict-names \
        -Fc -f /backups/selectivos/erp_contabilidad_2026-12-14.dump
```

**Qué representa:** todos los objetos del esquema `contabilidad` (tablas, vistas, funciones, tipos, secuencias...). Si el esquema depende de objetos de otros esquemas (por ejemplo, un tipo definido en `comun`) o de extensiones, esos objetos **no** se incluyen y deben existir en el destino.

### 6.2 Varias tablas relacionadas en un mismo snapshot

```bash
pg_dump -h db01 -U backup_user -d erp \
        -t 'ventas.pedidos' -t 'ventas.lineas_pedido' -t 'ventas.clientes' \
        --strict-names -Fc -f /backups/selectivos/erp_pedidos.dump
```

**Propósito:** las tres tablas se vuelcan en la misma transacción, por lo que sus datos son coherentes entre sí y las claves foráneas entre ellas podrán crearse al restaurar.

### 6.3 Backup completo sin los datos de tablas reconstruibles

```bash
pg_dump -h db01 -U backup_user -d erp \
        --exclude-table-data='logs.*' \
        --exclude-table-data='ventas.carrito_temporal' \
        -Fd -j 4 -f /backups/logicos/erp_sin_logs.dir
```

**Qué representa:** toda la base de datos con la estructura de las tablas de logs y del carrito temporal, pero sin sus filas. Al restaurar, la aplicación encontrará las tablas creadas y vacías.

### 6.4 Reglas en archivo (PG 17+)

```text
# /etc/backup/erp_filtro.txt
include schema ventas
include schema contabilidad
include table_and_children ventas.historico_pedidos
exclude table_data logs.*
exclude table_data_and_children ventas.historico_pedidos_2019*
```

```bash
pg_dump -h db01 -U backup_user -d erp \
        --filter=/etc/backup/erp_filtro.txt \
        -Fc -f /backups/selectivos/erp_filtrado.dump
```

**Qué representa:** las reglas de selección quedan en un archivo legible y versionable, en lugar de una línea de comandos larga y difícil de mantener. Los nombres de patrones y tipos de objeto admitidos deben consultarse en la documentación de la versión en uso.

### 6.5 Tabla particionada con todas sus particiones

```bash
pg_dump -h db01 -U backup_user -d erp \
        --table-and-children='ventas.movimientos' \
        --load-via-partition-root \
        -Fc -f /backups/selectivos/movimientos.dump
```

**Propósito:** respaldar una tabla particionada completa (raíz y particiones). Con `--load-via-partition-root`, al restaurar los datos se insertan a través de la tabla raíz y PostgreSQL los enruta a la partición correspondiente.

### 6.6 Archivado de una partición antes de eliminarla

```bash
# 1. Respaldar la partición de 2019
pg_dump -h db01 -U backup_user -d erp -t 'ventas.movimientos_2019' --strict-names \
        -Fc -f /archivo/movimientos_2019.dump

# 2. Verificar que se puede restaurar (en una base auxiliar)
createdb -h aux01 -U postgres -T template0 verif_archivo
pg_restore -h aux01 -U postgres -d verif_archivo --exit-on-error /archivo/movimientos_2019.dump
psql -h aux01 -U postgres -d verif_archivo -c "SELECT count(*) FROM ventas.movimientos_2019;"
```

```sql
-- 3. Solo tras la verificación, en producción:
ALTER TABLE ventas.movimientos DETACH PARTITION ventas.movimientos_2019;
DROP TABLE ventas.movimientos_2019;
```

**Qué representa:** un procedimiento de archivado seguro: respaldo selectivo, comprobación de que la copia es restaurable y contiene las filas esperadas, y solo después eliminación. Para restaurar la partición en una base sin la tabla raíz, puede ser necesario restaurarla como tabla independiente (la entrada del dump incluye la relación de partición con la raíz, que fallaría si la raíz no existe).

### 6.7 Subconjunto de filas con `\copy`

```sql
-- Desde psql en la máquina cliente
\copy (SELECT id, cliente_id, fecha, importe FROM ventas.pedidos WHERE fecha >= DATE '2026-11-01' AND fecha < DATE '2026-12-01') TO '/exportaciones/pedidos_2026_11.csv' WITH (FORMAT csv, HEADER)
```

**Qué representa:** una exportación de las filas de noviembre en CSV. Es útil para análisis o intercambio; para recuperarlas habría que tener la tabla creada y cargarlas con `\copy ... FROM`. No contiene definición ni restricciones.

### 6.8 Varias ejecuciones con un snapshot compartido

```sql
-- Sesión A (debe permanecer abierta mientras duren los dumps)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT pg_export_snapshot();
--  pg_export_snapshot
-- ---------------------
--  00000004-000003A1-1
```

```bash
# Dos dumps independientes que ven exactamente el mismo estado
pg_dump -d erp --snapshot=00000004-000003A1-1 -n ventas       -Fc -f ventas.dump
pg_dump -d erp --snapshot=00000004-000003A1-1 -n contabilidad -Fc -f conta.dump
```

**Propósito:** generar archivos separados por esquema (por ejemplo, para distintos destinatarios o retenciones) manteniendo la coherencia temporal entre ellos.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Selección lógica por esquema/tabla | `pg_dump -n/-t` | Data Pump `SCHEMAS`, `TABLES`, `INCLUDE`, `EXCLUDE` |
| Filtrado de filas en el export | No en `pg_dump`; `COPY (SELECT ...)` | Data Pump `QUERY` y `SAMPLE` |
| Enmascaramiento en el export | No nativo | `REMAP_DATA` con funciones PL/SQL |
| Backup **físico** selectivo | No: la unidad es el clúster | **Sí**: RMAN permite respaldar y restaurar tablespaces o datafiles individuales, y desde 12c recuperar tablas concretas (`RECOVER TABLE`) a partir de backups RMAN |
| Transportar un subconjunto físico | No | Transportable tablespaces |

Esta diferencia es importante: en Oracle, la arquitectura (datafiles por tablespace, SCN y control file) permite backups y restauraciones **físicas** parciales; en PostgreSQL, la selectividad es **lógica**.

---

## 8. Enfoque profesional DBA

- **Usar backups selectivos como complemento**, no como sustituto del backup completo del clúster.
- **Preferir la restauración selectiva** desde un backup completo cuando el objetivo es poder recuperar objetos concretos.
- **Agrupar en un mismo snapshot** los objetos relacionados por claves foráneas o por lógica de negocio.
- **Documentar y versionar las reglas de selección**, y revisarlas con cada cambio del modelo de datos.
- **Usar `--strict-names`** y revisar el TOC resultante para detectar omisiones.
- **Probar la restaurabilidad** del backup selectivo en un entorno vacío: si falla por dependencias, el backup no es autosuficiente.
- **Documentar cómo reconstruir** lo que se excluye (por ejemplo, tablas de caché o staging).
- **Cumplir requisitos de privacidad** al copiar datos a entornos no productivos.
- **Gestionar la retención** de forma diferenciada cuando haya backups con distintos propósitos (operativo, archivado, exportación).

---

## 9. Consideraciones técnicas

- **No existe backup físico selectivo** en PostgreSQL: el clúster es la unidad de backup y recuperación física.
- **`pg_dump -t` no arrastra dependencias** (esquemas, tipos, funciones, tablas referenciadas); `pg_restore -t` no arrastra índices ni restricciones.
- **Varias ejecuciones = varios snapshots**, salvo que se use `--snapshot`.
- **Particiones:** la tabla raíz no contiene datos; usar `--table-and-children` (PG 16+) o patrones.
- **Extensiones:** `-n` no vuelca extensiones del esquema; deben existir en el destino o volcarse con `-e`.
- **Patrones y shell:** comillas, mayúsculas y comodines deben protegerse correctamente.
- **Objetos nuevos:** un backup basado en listas explícitas no incluye objetos creados después; uno basado en esquemas sí, pero puede incluir más de lo previsto.
- **Disponibilidad de opciones por versión:** `--filter` (PG 17), `--table-and-children` y variantes (PG 16), `-e` (PG 14); el binario de `pg_dump` determina qué opciones existen.
- **`COPY ... TO` en el servidor** requiere privilegios elevados (`pg_write_server_files` o superusuario); `\copy` usa los permisos del cliente.

---

## 10. Resumen conceptual

- Un **backup selectivo** respalda solo una parte de la base de datos: esquemas, tablas, secciones, datos excluidos o subconjuntos de filas.
- En PostgreSQL, la selectividad es **lógica** (`pg_dump`, `COPY`); un backup físico solo se restaura como clúster completo.
- La selección puede hacerse **al respaldar** o **al restaurar**; la opción por defecto recomendada es **backup completo + restauración selectiva**.
- Riesgos principales: **dependencias** no incluidas, **inconsistencia temporal** entre ejecuciones y **omisiones** de objetos nuevos.
- Herramientas clave: `-n/-N`, `-t/-T`, `--exclude-table-data`, `--table-and-children` (PG 16+), `--filter` (PG 17+), `--strict-names`, `--snapshot`, `COPY (SELECT ...)`.
- Un backup selectivo solo es fiable si se ha **restaurado con éxito en un entorno vacío**.

---

## 11. Referencias y documentación

- [pg_dump — opciones de selección y patrones](https://www.postgresql.org/docs/current/app-pgdump.html)
- [pg_restore — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [psql — Patterns](https://www.postgresql.org/docs/current/app-psql.html#APP-PSQL-PATTERNS)
- [COPY — PostgreSQL Documentation](https://www.postgresql.org/docs/current/sql-copy.html)
- [Snapshot Synchronization Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-SNAPSHOT-SYNCHRONIZATION)
- [Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Dependency Tracking](https://www.postgresql.org/docs/current/ddl-depend.html)
- [Predefined Roles (pg_write_server_files, pg_read_all_data)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [Oracle Database 19c Utilities — Data Pump Filtering](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-data-pump-export-utility.html) (referencia comparativa)
- [Oracle Database 19c Backup and Recovery User's Guide — Recovering Tables and Table Partitions](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
