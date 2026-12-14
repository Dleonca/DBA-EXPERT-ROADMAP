# Semana 40 · Día 2 — Backup y recuperación avanzada: pg_restore

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** pg_restore
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**`pg_restore`** es la utilidad de PostgreSQL que **reconstruye una base de datos a partir de un archivo de `pg_dump`** en formato **custom**, **directory** o **tar**. Lee la tabla de contenidos (TOC) del archivo, decide qué objetos restaurar y en qué orden, y los recrea en una base de datos destino (o genera el script SQL equivalente).

Los dumps en formato **plain** (texto SQL) **no** se restauran con `pg_restore`, sino ejecutándolos con `psql`.

### 1.2 Propósito

- Restaurar una base de datos completa a partir de un backup lógico.
- Restaurar **solo una parte**: un esquema, una tabla, una función, solo la estructura o solo los datos.
- **Reordenar o modificar** la restauración (omitir objetos, cambiar el orden) mediante listas de TOC.
- **Paralelizar** la carga para reducir el tiempo de recuperación.
- Inspeccionar el contenido de un backup sin restaurarlo.

### 1.3 Importancia y contexto

El valor real de un backup se mide en el momento de **restaurarlo**. El día 1 se estudió cómo se genera un dump; hoy se estudia el otro extremo: cómo se convierte de nuevo en una base de datos operativa, cuánto tarda, qué puede fallar y cómo controlarlo.

En un incidente, el DBA suele estar bajo presión de tiempo: conocer `pg_restore` en profundidad (restauración selectiva, paralelismo, tratamiento de errores) marca la diferencia entre recuperar una tabla en minutos o restaurar una base de datos completa durante horas.

---

## 2. Fundamentos y conceptos

### 2.1 Restaurar es reconstruir

A diferencia de un backup físico, donde se copian archivos de vuelta, una restauración lógica **vuelve a ejecutar el trabajo**:

1. Crear todos los objetos (tablas, tipos, funciones...).
2. Insertar todos los datos con `COPY`.
3. Construir todos los índices.
4. Validar todas las restricciones (claves primarias, únicas, foráneas).
5. Crear triggers, políticas, permisos.
6. (Recomendado) Recolectar estadísticas para el optimizador.

Cada paso consume CPU, memoria, E/S y genera WAL. Por eso el tiempo de restauración suele ser **mucho mayor** que el tiempo de dump, y crece especialmente con el número y tamaño de los índices.

### 2.2 La tabla de contenidos (TOC)

El archivo de dump contiene un TOC con una **entrada por objeto**. Cada entrada tiene:

| Campo | Significado |
|---|---|
| **ID de volcado** (*dump ID*) | Identificador interno de la entrada |
| **Tipo** | TABLE, TABLE DATA, INDEX, CONSTRAINT, FK CONSTRAINT, SEQUENCE SET, FUNCTION, ACL, COMMENT, etc. |
| **Esquema y nombre** | Objeto al que se refiere |
| **Propietario** | Rol propietario |
| **Sección** | pre-data, data o post-data |
| **Dependencias** | IDs de las entradas que deben restaurarse antes |

`pg_restore` utiliza las dependencias para decidir el orden correcto y, en modo paralelo, qué entradas pueden ejecutarse simultáneamente.

### 2.3 Modos de salida

| Modo | Opción | Resultado |
|---|---|---|
| **A base de datos** | `-d basedatos` | Se conecta y ejecuta la restauración directamente |
| **A script** | `-f archivo` (sin `-d`) | Genera el SQL equivalente sin ejecutarlo; útil para revisar o editar |
| **Listado** | `-l` | Muestra el TOC sin restaurar nada |

### 2.4 Base de datos destino

- Por defecto, `pg_restore -d destino` restaura **dentro de una base de datos ya existente**.
- Con `-C` / `--create`, `pg_restore` se conecta a la base indicada en `-d` (habitualmente `postgres`), ejecuta `CREATE DATABASE` con el nombre original del dump y restaura en ella.
- Con `-c` / `--clean`, elimina los objetos antes de recrearlos (se recomienda combinar con `--if-exists` para evitar errores cuando el objeto no existe).

Lo más predecible y seguro es restaurar en una **base de datos nueva y vacía**, creada a partir de `template0`, para evitar que objetos añadidos a `template1` (extensiones, funciones) colisionen con los del dump.

---

## 3. Arquitectura y componentes

### 3.1 Componentes

```text
┌──────────────────────────┐
│ Archivo de dump          │  custom / directory / tar
│  TOC + definiciones      │
│  + datos comprimidos     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐     conexiones libpq      ┌──────────────────────────┐
│ pg_restore               │ ────────────────────────► │ Servidor PostgreSQL      │
│  - lee y filtra el TOC   │  (1 o N conexiones)       │  base de datos destino   │
│  - ordena dependencias   │                           │  CREATE · COPY · INDEX   │
│  - planifica paralelismo │                           └──────────────────────────┘
└──────────────────────────┘
```

- **pg_restore es un cliente**: puede ejecutarse en el servidor destino o en otra máquina que tenga acceso al archivo.
- Con **`-j N`**, abre **N conexiones** y reparte entre ellas las entradas que no dependen unas de otras.
- El servidor destino realiza el trabajo pesado (carga, indexación, validación).

### 3.2 Requisitos previos en el destino

| Requisito | Por qué |
|---|---|
| **Roles** existentes | `ALTER ... OWNER TO` y `GRANT` fallan si el rol no existe (restaurar antes `pg_dumpall -g` o usar `--no-owner`/`--no-privileges`) |
| **Tablespaces** existentes | Si el dump asigna tablespaces (salvo `--no-tablespaces`) |
| **Extensiones instaladas** en el sistema | `CREATE EXTENSION` requiere los archivos de la extensión en el servidor |
| **Versión** igual o más nueva | No se garantiza la restauración en versiones anteriores |
| **Codificación y collations** compatibles | Diferencias de collation pueden afectar a índices y a la ordenación |
| **Espacio en disco** | Datos + índices + WAL generado durante la carga |
| **Permisos** del rol que restaura | Crear objetos en los esquemas, crear la base de datos con `-C`, etc. |

### 3.3 Compatibilidad del binario

`pg_restore` debe ser de una versión **igual o más nueva** que el `pg_dump` que generó el archivo: el formato del archivo puede cambiar entre versiones y un `pg_restore` antiguo puede no entender un archivo generado por un `pg_dump` más nuevo.

---

## 4. Funcionamiento interno

### 4.1 Paso a paso de una restauración

1. **Lectura del TOC** del archivo.
2. **Filtrado:** se aplican las opciones de selección (`-n`, `-t`, `-I`, `--section`, `-L`, `-a`, `-s`...). Las entradas no seleccionadas se descartan.
3. **Ordenación** por dependencias y por sección.
4. **Pre-data:** creación de esquemas, tipos, funciones, tablas, secuencias.
5. **Data:** carga de cada tabla con `COPY ... FROM stdin`, fijación de valores de secuencias, large objects.
6. **Post-data:** creación de índices, restricciones (incluidas claves primarias y foráneas), triggers, reglas, políticas.
7. **ACLs y comentarios** (se procesan al final para no interferir con la creación).
8. Informe de errores, si los hubo.

### 4.2 Restauración paralela

Con `-j N` (solo formatos **custom** y **directory**):

1. Las entradas de **pre-data** se procesan en serie en una conexión (son rápidas y tienen muchas dependencias entre sí).
2. Las entradas de **data** y **post-data** se reparten entre N trabajadores respetando dependencias: por ejemplo, el índice de una tabla solo se crea cuando su `TABLE DATA` terminó; una clave foránea solo cuando existen las claves primarias que referencia.
3. `pg_restore` prioriza las tareas más grandes primero para equilibrar la carga.

Limitaciones:

- **No compatible con `--single-transaction`** (`-1`): cada trabajador usa su propia conexión y transacción.
- **No disponible con formato tar** ni con entrada desde `stdin` (requiere acceso aleatorio al archivo).
- La paralelización es **por objeto**: la carga de una tabla enorme o la creación de un índice enorme la realiza un único trabajador (aunque el propio servidor puede usar workers paralelos en `CREATE INDEX` según `max_parallel_maintenance_workers`).

### 4.3 Comportamiento ante errores

- **Por defecto**, `pg_restore` **continúa** cuando un comando falla y al final informa: `pg_restore: warning: errors ignored on restore: N`. El código de salida es distinto de cero.
- **`-e` / `--exit-on-error`:** se detiene en el primer error.
- **`-1` / `--single-transaction`:** toda la restauración en una transacción: o termina completa o no deja nada. Implica detenerse ante el primer error.
- **`--no-data-for-failed-tables`:** si falla la creación de una tabla (por ejemplo, porque ya existe), no carga sus datos, evitando duplicarlos en la tabla existente.
- **`--transaction-size=N`** (PG 17+): agrupa la restauración en transacciones de N objetos, reduciendo la sobrecarga de miles de transacciones pequeñas en dumps con muchísimos objetos.

Muchos errores "esperables" (por ejemplo, `role "x" does not exist` si se restaura en otro entorno) no impiden que los datos se carguen; pero **todo error debe revisarse**: un error en la creación de una clave primaria o de un índice único puede pasar desapercibido y dejar la base de datos sin integridad.

### 4.4 Restauración solo de datos

Con `-a` / `--data-only` se cargan datos en tablas existentes. Problemas típicos:

- **Claves foráneas:** el orden de carga puede violar restricciones. `--disable-triggers` desactiva temporalmente los triggers (incluidos los internos que validan claves foráneas) durante la carga; requiere privilegios de superusuario y deja la integridad bajo responsabilidad del DBA.
- **Datos existentes:** `COPY` añade filas; si la tabla tiene datos, pueden duplicarse o violar claves únicas.

---

## 5. Conceptos técnicos importantes

### 5.1 Opciones principales

| Opción | Efecto |
|---|---|
| `-d basedatos` | Base de datos a la que conectarse (destino, o inicial con `-C`) |
| `-f archivo` | Escribir el script SQL en lugar de ejecutarlo |
| `-l` | Listar el TOC |
| `-L archivo` | Restaurar solo las entradas listadas en el archivo, en ese orden |
| `-j N` | Trabajadores paralelos |
| `-C` / `--create` | Crear la base de datos antes de restaurar |
| `-c` / `--clean` + `--if-exists` | Eliminar objetos antes de recrearlos |
| `-1` / `--single-transaction` | Restaurar todo en una sola transacción |
| `-e` / `--exit-on-error` | Detenerse ante el primer error |
| `-s` / `--schema-only`, `-a` / `--data-only` | Solo estructura / solo datos |
| `--section=...` | Restaurar solo pre-data, data y/o post-data |
| `-n esquema` / `-N esquema` | Incluir / excluir esquemas |
| `-t tabla` | Restaurar una tabla concreta (también vistas, vistas materializadas, secuencias y tablas foráneas con ese nombre) |
| `-I índice`, `-P 'funcion(args)'`, `-T trigger` | Restaurar un índice, una función o un trigger concretos |
| `-O` / `--no-owner` | No restaurar propietarios: los objetos pertenecerán al rol que restaura |
| `-x` / `--no-privileges` | No restaurar `GRANT`/`REVOKE` |
| `--no-tablespaces` | Crear todo en el tablespace por defecto |
| `--role=rol` | Ejecutar la restauración con `SET ROLE` |
| `--disable-triggers` | Desactivar triggers durante una carga de solo datos |
| `--no-data-for-failed-tables` | No cargar datos en tablas cuya creación falló |
| `--strict-names` | Fallar si un patrón de selección no coincide con nada |
| `--use-set-session-authorization` | Usar `SET SESSION AUTHORIZATION` en lugar de `ALTER OWNER` |
| `--transaction-size=N` (PG 17+) | Confirmar cada N objetos |
| `--no-statistics` y relacionadas (PG 18+) | Controlar la restauración de estadísticas del optimizador incluidas en el dump |

**Atención:** al seleccionar con `-t`, `pg_restore` restaura **solo** ese objeto; no incluye sus índices, restricciones ni triggers (que son entradas separadas del TOC), salvo que también se seleccionen o se use una lista `-L`.

### 5.2 Listas TOC: control fino de la restauración

El flujo habitual para restauraciones complejas es:

1. Generar la lista: `pg_restore -l archivo.dump > lista.txt`.
2. Editarla: **comentar** con `;` las líneas que no se quieren restaurar, o **reordenarlas**.
3. Restaurar con `pg_restore -L lista.txt ...`.

Esto permite, por ejemplo, restaurar toda la base de datos excepto una tabla de auditoría enorme, omitir una extensión que no existe en el destino, o restaurar una tabla con todos sus índices y restricciones.

### 5.3 Rendimiento de la restauración

La restauración es una **carga masiva**. Factores que la aceleran:

| Factor | Explicación |
|---|---|
| **`-j N`** | Paraleliza carga de tablas y creación de índices; N se ajusta según núcleos y capacidad de E/S del destino |
| **`maintenance_work_mem`** alto | Acelera la creación de índices y la validación de claves foráneas |
| **`max_wal_size`** alto | Reduce checkpoints durante la carga |
| **Sin archivado ni réplicas durante la carga** (si es aceptable) | Con `wal_level = minimal` y `archive_mode = off` (requiere reinicio), y `--single-transaction`, PostgreSQL puede evitar escribir en el WAL los datos de tablas creadas en la misma transacción |
| **`synchronous_commit = off`** durante la restauración | Reduce la espera por escritura de WAL en cada commit (aceptable porque, ante un fallo, se repetiría la restauración) |
| **Autovacuum** | Puede competir con la carga; algunas guías recomiendan desactivarlo temporalmente y ejecutar `VACUUM ANALYZE` al final |
| **Almacenamiento y CPU del destino** | La creación de índices es intensiva en CPU y E/S |

Tras restaurar, es imprescindible **recolectar estadísticas** (`ANALYZE`, o `vacuumdb --analyze-in-stages` para tener estadísticas mínimas rápidamente), salvo que en PG 18+ se hayan restaurado las estadísticas desde el dump. Sin estadísticas, el optimizador elige planes muy malos y la base de datos restaurada "funciona pero va lenta".

Los parámetros que debilitan la durabilidad (`fsync`, `full_page_writes`, `wal_level = minimal`) deben **revertirse** al terminar, y en el caso de `wal_level = minimal`, debe realizarse un **nuevo backup físico base**, porque el WAL generado no permite recuperar a partir de backups anteriores.

### 5.4 Restaurar dumps en formato plain

```bash
psql -h destino -U postgres -d postgres \
     -v ON_ERROR_STOP=1 --single-transaction \
     -f ventas.sql
```

- `ON_ERROR_STOP=1` detiene la ejecución en el primer error (por defecto `psql` continúa).
- `--single-transaction` hace la carga atómica.
- No hay selección de objetos ni paralelismo: la única forma de restaurar parcialmente un dump plain es editar el archivo.

---

## 6. Ejemplos ilustrativos

### 6.1 Restauración completa en una base nueva

```bash
# 1. Globales (roles y tablespaces) en el servidor destino
psql -h db02 -U postgres -d postgres -v ON_ERROR_STOP=1 -f globales_2026-12-14.sql

# 2. Crear la base de datos y restaurar en paralelo
pg_restore -h db02 -U postgres -d postgres --create -j 8 \
           --exit-on-error \
           /backups/logicos/ventas_2026-12-14.dump

# 3. Estadísticas para el optimizador
vacuumdb -h db02 -U postgres -d ventas --analyze-in-stages
```

**Qué representa:** el procedimiento completo de una restauración lógica en un servidor nuevo: primero los objetos globales, después la base de datos con paralelismo y, por último, las estadísticas. `--analyze-in-stages` genera primero estadísticas muy básicas (rápidas) y luego las completas, para que la base de datos sea usable cuanto antes.

### 6.2 Inspeccionar el contenido de un dump

```bash
pg_restore -l /backups/logicos/ventas_2026-12-14.dump | head -30
```

```text
;
; Archive created at 2026-12-14 02:00:03 UTC
;     dbname: ventas
;     TOC Entries: 412
;     Compression: gzip
;     Format: CUSTOM
;     Integer: 4 bytes
;     Offset: 8 bytes
;     Dumped from database version: 17.2
;     Dumped by pg_dump version: 17.2
;
; Selected TOC Entries:
;
5;2615 16390 SCHEMA - ventas app_ventas
3;3079 16391 EXTENSION - pgcrypto
220;1259 16420 TABLE ventas clientes app_ventas
221;1259 16428 TABLE ventas pedidos app_ventas
3520;0 16420 TABLE DATA ventas clientes app_ventas
3521;0 16428 TABLE DATA ventas pedidos app_ventas
3360;2606 16426 CONSTRAINT ventas clientes clientes_pkey app_ventas
3362;2606 16434 CONSTRAINT ventas pedidos pedidos_pkey app_ventas
3365;1259 16440 INDEX ventas pedidos_cliente_idx app_ventas
3368;2606 16445 FK CONSTRAINT ventas pedidos pedidos_cliente_fk app_ventas
3601;0 0 ACL - SCHEMA ventas app_ventas
```

**Qué representa:** la cabecera indica cuándo, desde qué versión y con qué `pg_dump` se generó el archivo. Cada línea es una entrada del TOC: `ID;OID-catálogo OID-objeto TIPO esquema nombre propietario`. Este listado permite verificar que el backup contiene lo esperado sin restaurarlo, y es la base para construir listas de restauración selectiva.

### 6.3 Recuperar una tabla borrada por error con sus índices y restricciones

```bash
# 1. Generar la lista completa y quedarse con las entradas de la tabla
pg_restore -l ventas_2026-12-14.dump > lista_completa.txt
grep -E ' (TABLE|TABLE DATA|CONSTRAINT|INDEX|TRIGGER|ACL) ventas (pedidos|pedidos_.*) ' \
     lista_completa.txt > lista_pedidos.txt

# 2. Revisar lista_pedidos.txt manualmente (dependencias, FKs hacia otras tablas)

# 3. Restaurar solo esas entradas en una base de datos auxiliar
createdb -h db01 -U postgres -T template0 ventas_recuperacion
pg_restore -h db01 -U postgres -d ventas_recuperacion -L lista_pedidos.txt \
           ventas_2026-12-14.dump
```

**Propósito:** recuperar una tabla concreta con su estructura completa. Restaurar en una **base de datos auxiliar** y desde ahí copiar los datos necesarios a producción es más seguro que restaurar directamente sobre producción: permite comparar, filtrar y validar antes de mezclar datos. El filtro con `grep` es ilustrativo; en la práctica la lista se revisa a mano, porque los nombres de índices y restricciones no siempre siguen el patrón de la tabla.

### 6.4 Excluir una tabla grande de la restauración

```text
; Fragmento de lista.txt editada: el ';' inicial comenta la línea
220;1259 16420 TABLE ventas clientes app_ventas
221;1259 16428 TABLE ventas pedidos app_ventas
222;1259 16450 TABLE ventas auditoria app_ventas
3520;0 16420 TABLE DATA ventas clientes app_ventas
3521;0 16428 TABLE DATA ventas pedidos app_ventas
;3522;0 16450 TABLE DATA ventas auditoria app_ventas
```

```bash
pg_restore -d ventas_dev -j 4 -L lista.txt ventas_2026-12-14.dump
```

**Qué representa:** se crea la tabla `auditoria` (su estructura), pero no se cargan sus datos. Es una técnica habitual al refrescar entornos de desarrollo desde producción.

### 6.5 Generar el script SQL de una función para revisarlo

```bash
pg_restore -P 'calcular_descuento(numeric, integer)' -n ventas \
           -f calcular_descuento.sql ventas_2026-12-14.dump
```

**Propósito:** extraer la definición de un objeto tal como existía en el momento del backup, por ejemplo para comparar con la versión actual tras un despliegue problemático.

### 6.6 Restauración a otro entorno sin propietarios ni permisos

```bash
pg_restore -h dev01 -U dev_admin -d ventas_dev \
           --no-owner --no-privileges --no-tablespaces -j 4 \
           ventas_2026-12-14.dump
```

**Qué representa:** en un entorno donde no existen los mismos roles ni tablespaces que en producción, todos los objetos se crean como propiedad de `dev_admin`, sin `GRANT` y en el tablespace por defecto.

### 6.7 Configuración temporal para acelerar una restauración grande

```ini
# Ajustes temporales en el servidor destino durante la restauración (revertir al terminar)
maintenance_work_mem = 2GB
max_wal_size         = 64GB
checkpoint_timeout   = 30min
synchronous_commit   = off
autovacuum           = off
```

**Qué representan:** ajustes que reducen el coste de checkpoints, aceleran la creación de índices y evitan la competencia del autovacuum. Solo son apropiados en un servidor dedicado a la restauración o fuera de servicio, y deben deshacerse antes de devolverlo a producción. Al reactivar autovacuum, conviene ejecutar `VACUUM (ANALYZE)` para establecer el mapa de visibilidad y las estadísticas.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL `pg_restore` | Oracle Data Pump `impdp` |
|---|---|---|
| Ejecución | Cliente que envía SQL al servidor | Trabajo en el servidor (master + workers) |
| Selección | `-n`, `-t`, `-I`, `-P`, `-T`, listas TOC `-L` | `SCHEMAS`, `TABLES`, `INCLUDE`, `EXCLUDE`, `QUERY` |
| Transformaciones | Limitadas (`--no-owner`, `--no-tablespaces`, `--role`) | Amplias: `REMAP_SCHEMA`, `REMAP_TABLESPACE`, `REMAP_TABLE`, `TRANSFORM`, `REMAP_DATA` |
| Paralelismo | `-j` por objeto | `PARALLEL`, incluso dentro de una tabla |
| Generar SQL sin ejecutar | `-f archivo` | `SQLFILE=` |
| Tabla existente | `--clean`, `--no-data-for-failed-tables`, `--data-only` | `TABLE_EXISTS_ACTION=SKIP\|APPEND\|TRUNCATE\|REPLACE` |

Diferencia relevante: en PostgreSQL, renombrar esquemas durante la restauración no es una función nativa de `pg_restore` (se resuelve restaurando en una base auxiliar, renombrando con `ALTER SCHEMA ... RENAME`, o editando el script), mientras que en Oracle `REMAP_SCHEMA` lo resuelve directamente.

---

## 8. Enfoque profesional DBA

- **Conocer y medir el RTO de la restauración lógica:** cronometrar restauraciones completas en un entorno representativo. Es frecuente descubrir que un dump de 30 minutos tarda 4 horas en restaurarse.
- **Restaurar en bases auxiliares** cuando se recuperan objetos concretos, y trasladar datos a producción de forma controlada.
- **Dominar las listas TOC:** son la herramienta de precisión de `pg_restore`.
- **Revisar todos los errores:** usar `--exit-on-error` cuando se requiere fidelidad completa; si se permite continuar, analizar el registro y justificar cada error.
- **Preparar el destino:** roles, tablespaces, extensiones, versión, espacio en disco, parámetros de carga.
- **Recolectar estadísticas al terminar** (salvo restauración de estadísticas en PG 18+) y revisar la configuración final (autovacuum activo, parámetros de durabilidad restablecidos).
- **Validar el resultado:** recuentos de filas de tablas críticas, existencia de restricciones e índices, pruebas funcionales de la aplicación.
- **Practicar restauraciones periódicas** como parte de la política de backups: la verificación de un backup es su restauración.

---

## 9. Consideraciones técnicas

- **Solo formatos custom, directory y tar**; los dumps plain se cargan con `psql`.
- **`-j` no funciona con tar, con `stdin` ni con `--single-transaction`.**
- **Seleccionar una tabla no incluye sus índices ni restricciones**: usar listas TOC para restauraciones completas de objetos.
- **El orden importa con `-L`:** las entradas se restauran en el orden del archivo; si se reordenan, deben respetarse las dependencias.
- **Restaurar sobre una base existente** con `--clean` elimina objetos: verificar siempre el destino (`-d`) antes de ejecutar.
- **Errores silenciosos:** sin `--exit-on-error`, una restauración "completa" puede haber fallado en objetos importantes; revisar el código de salida y el log.
- **Collations:** restaurar en un sistema con una versión distinta de la biblioteca de collations (glibc/ICU) puede producir índices ordenados de forma distinta a la del origen; al ser una restauración lógica, los índices se reconstruyen en destino, lo cual evita índices corruptos, pero puede cambiar el orden de resultados en consultas sin `ORDER BY` explícito.
- **Large objects y muchos objetos pequeños:** dumps con cientos de miles de objetos se benefician de `--transaction-size` (PG 17+).
- **Seguridad:** el script generado con `-f` contiene todos los datos en texto plano.

---

## 10. Resumen conceptual

- `pg_restore` reconstruye una base de datos a partir de dumps **custom, directory o tar**, usando el **TOC** y sus **dependencias**.
- Restaurar es **rehacer el trabajo**: crear objetos, cargar datos con `COPY`, construir índices, validar restricciones; por eso suele tardar más que el dump.
- Permite **restauración selectiva** (`-n`, `-t`, `-I`, `-P`, `-T`, `--section`) y control total mediante **listas TOC** (`-l` / `-L`).
- Permite **paralelismo** (`-j`) en formatos custom y directory, incompatible con `--single-transaction`.
- Por defecto **continúa ante errores**; `--exit-on-error` o `--single-transaction` cambian ese comportamiento.
- Requiere un destino preparado: roles, tablespaces, extensiones, versión igual o superior.
- Tras restaurar: **`ANALYZE`** (salvo estadísticas restauradas en PG 18+), revisión de errores y validación funcional.
- La restauración de objetos concretos se hace preferentemente en una **base auxiliar**.

---

## 11. Referencias y documentación

- [pg_restore — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [Backup and Restore — Restoring the Dump](https://www.postgresql.org/docs/current/backup-dump.html#BACKUP-DUMP-RESTORE)
- [Populating a Database (rendimiento de cargas masivas)](https://www.postgresql.org/docs/current/populate.html)
- [psql — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-psql.html)
- [vacuumdb (--analyze-in-stages)](https://www.postgresql.org/docs/current/app-vacuumdb.html)
- [Template Databases (template0)](https://www.postgresql.org/docs/current/manage-ag-templatedbs.html)
- [Notas de versión de PostgreSQL](https://www.postgresql.org/docs/release/)
- [Oracle Database 19c Utilities — Data Pump Import](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/datapump-import-utility.html) (referencia comparativa)
