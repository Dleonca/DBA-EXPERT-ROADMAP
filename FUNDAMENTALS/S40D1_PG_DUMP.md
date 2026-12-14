# Semana 40 · Día 1 — Backup y recuperación avanzada: pg_dump

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** pg_dump
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**`pg_dump`** es la utilidad oficial de PostgreSQL para generar un **backup lógico** de **una base de datos**. En lugar de copiar los archivos físicos donde PostgreSQL guarda los datos, `pg_dump` se conecta como un cliente más, lee el catálogo y el contenido de las tablas, y produce una representación que permite **reconstruir** la base de datos: sentencias SQL (`CREATE TABLE`, `CREATE INDEX`, `GRANT`...) y los datos (normalmente en formato `COPY`).

### 1.2 Propósito

- **Backup lógico** de una base de datos completa o de parte de ella.
- **Migración** entre versiones mayores de PostgreSQL, entre sistemas operativos o arquitecturas de hardware.
- **Copia de entornos:** refrescar desarrollo o pruebas a partir de producción.
- **Exportación** de esquemas o tablas concretas.
- **Protección frente a errores lógicos** (un `DROP TABLE` o un `DELETE` erróneo) cuando se necesita recuperar objetos concretos.

### 1.3 Importancia y contexto

En la administración de PostgreSQL conviven dos familias de backup:

| Familia | Herramientas | Qué copia |
|---|---|---|
| **Lógica** | `pg_dump`, `pg_dumpall` | La **definición y el contenido** de los objetos, independientemente de cómo se almacenan |
| **Física** | `pg_basebackup`, copias con la API de backup, herramientas como pgBackRest o Barman | Los **archivos de datos** del clúster completo, más el WAL necesario |

`pg_dump` es la herramienta que todo DBA de PostgreSQL usa desde el primer día, pero también una de las que más se malinterpreta: **no es por sí sola una estrategia de backup para bases de datos grandes o críticas**, porque no permite recuperar a un punto en el tiempo y su tiempo de restauración crece con el volumen. Comprender bien qué hace y qué no hace es la base de la semana.

---

## 2. Fundamentos y conceptos

### 2.1 Clúster, base de datos y objetos globales

En PostgreSQL, un **clúster de base de datos** (*database cluster*) es una instancia del servidor que gestiona un directorio de datos (`PGDATA`) y contiene **varias bases de datos**. Hay objetos que pertenecen a una base de datos concreta y otros que son **globales** al clúster:

| Ámbito | Ejemplos | ¿Los incluye `pg_dump`? |
|---|---|---|
| **Base de datos** | Esquemas, tablas, índices, vistas, funciones, secuencias, tipos, extensiones, permisos sobre esos objetos, comentarios | **Sí** |
| **Global del clúster** | Roles (usuarios y grupos), contraseñas, tablespaces, permisos sobre parámetros (PG 15+) | **No** → `pg_dumpall --globals-only` |
| **Configuración del servidor** | `postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf` | **No** → se respaldan como archivos |

Consecuencia: un backup lógico completo de un clúster requiere **`pg_dump` de cada base de datos + `pg_dumpall -g` + copia de la configuración**.

### 2.2 Backup lógico

Un backup lógico describe los datos en términos de **objetos SQL**, no de bloques en disco. Esto implica:

- **Portabilidad:** se puede cargar en otra versión mayor, otro sistema operativo u otra arquitectura.
- **Reorganización:** al restaurar, las tablas se reescriben "limpias" (sin espacio muerto o bloat) y los índices se reconstruyen.
- **Coste de restauración:** reconstruir implica volver a insertar todos los datos, recrear todos los índices, validar todas las restricciones. Para bases de datos de cientos de GB o TB puede tardar horas.
- **Instantánea única:** representa la base de datos en **un único instante** (el momento en que empezó el dump). No contiene cambios posteriores ni permite recuperar a un momento intermedio.

### 2.3 Consistencia: el dump como snapshot MVCC

`pg_dump` obtiene una copia **consistente** sin detener la base de datos gracias a **MVCC** (*Multi-Version Concurrency Control*): abre una transacción con nivel de aislamiento `REPEATABLE READ` (o `SERIALIZABLE` con `--serializable-deferrable`) y todas sus lecturas ven la base de datos tal como estaba al inicio de esa transacción. Las sesiones de la aplicación siguen leyendo y escribiendo con normalidad.

### 2.4 Formatos de salida

| Formato | Opción | Descripción | Restauración |
|---|---|---|---|
| **Plain** (texto SQL) | `-Fp` (por defecto) | Un script SQL legible | `psql` |
| **Custom** | `-Fc` | Archivo único, comprimido por defecto, con tabla de contenidos (TOC) | `pg_restore` (selectiva, reordenable, paralela) |
| **Directory** | `-Fd` | Un directorio con un archivo por tabla y un `toc.dat` | `pg_restore` (selectiva y paralela); es **el único que permite dump paralelo** (`-j`) |
| **Tar** | `-Ft` | Archivo tar compatible | `pg_restore` (selectiva; sin restauración paralela) |

En entornos profesionales se usan casi siempre **custom** o **directory**: permiten restaurar objetos concretos, reordenar la restauración, paralelizarla y consultar el contenido sin restaurarlo.

### 2.5 Compatibilidad entre versiones

- `pg_dump` puede volcar desde servidores de **versiones anteriores** a la suya (en versiones actuales, hasta 9.2).
- No se garantiza que un dump pueda cargarse en una **versión anterior** a la del servidor de origen.
- Para una migración entre versiones mayores, la práctica recomendada es usar el **`pg_dump` de la versión destino** (la más nueva) contra el servidor de origen.
- `pg_dump` **no puede** volcar desde un servidor de versión **más nueva** que él mismo.

---

## 3. Arquitectura y componentes

### 3.1 Componentes que intervienen

```text
┌──────────────┐  conexión libpq (protocolo normal)   ┌──────────────────────────┐
│   pg_dump    │ ───────────────────────────────────► │  Servidor PostgreSQL     │
│ (cliente)    │                                      │  backend dedicado        │
│              │ ◄───── catálogo + datos (COPY) ───── │  transacción REPEATABLE  │
└──────┬───────┘                                      │  READ, READ ONLY         │
       │                                              └──────────────────────────┘
       ▼
┌──────────────────────────────┐
│ Archivo / directorio de dump │  plain SQL · custom · directory · tar
└──────────────────────────────┘
```

- **`pg_dump` es un cliente**: se ejecuta donde se quiera (en el propio servidor o en otra máquina) y se conecta mediante `libpq`, con las mismas reglas de autenticación (`pg_hba.conf`) que cualquier aplicación.
- **El servidor** dedica un backend (o varios, en modo paralelo) a atender las consultas del dump.
- **El archivo de salida** se escribe en el sistema de archivos de la máquina donde se ejecuta `pg_dump`.

### 3.2 Estructura interna de un archivo custom/directory

Un archivo en formato custom o directory contiene:

- **TOC (*Table Of Contents*):** lista de todos los objetos del dump con su tipo, esquema, nombre, propietario, dependencias y la **sección** a la que pertenecen.
- **Definiciones:** el SQL necesario para crear cada objeto.
- **Datos:** el contenido de cada tabla en formato `COPY`, comprimido.

Las **secciones** organizan el dump en tres fases:

| Sección | Contenido | Por qué se separa |
|---|---|---|
| **pre-data** | Esquemas, tipos, funciones, tablas (sin índices ni restricciones que dependen de datos), secuencias | Debe existir antes de cargar datos |
| **data** | Contenido de tablas, valores de secuencias, large objects | Carga masiva |
| **post-data** | Índices, restricciones (`PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`, `CHECK` no inline), triggers, reglas, políticas | Crear índices y validar restricciones **después** de cargar los datos es mucho más rápido que mantenerlos durante la carga |

### 3.3 Permisos necesarios

`pg_dump` necesita poder **leer** todos los objetos que vuelca. Habitualmente se ejecuta con:

- Un **superusuario**, o
- Un rol con el rol predefinido **`pg_read_all_data`** (PG 14+), que permite leer todas las tablas, vistas y secuencias, sin necesitar privilegios de superusuario.

Si se usa **seguridad a nivel de fila** (RLS), por defecto `pg_dump` falla al encontrar una tabla con políticas que el rol no puede omitir; la opción `--enable-row-security` vuelca solo las filas visibles para ese rol (lo que produce un backup **parcial**).

### 3.4 `pg_dumpall`

Complemento de `pg_dump` que vuelca **todo el clúster** en un script SQL:

- Sin opciones: roles, tablespaces y **todas** las bases de datos (internamente llama a `pg_dump` para cada una), en formato plain.
- `-g` / `--globals-only`: solo roles y tablespaces.
- `-r` / `--roles-only`, `-t` / `--tablespaces-only`.
- `--no-role-passwords`: omite los hashes de contraseñas (útil si no se tiene acceso a `pg_authid`).

La práctica habitual es combinar **`pg_dumpall -g`** (globales) con **`pg_dump -Fc` o `-Fd` por base de datos**, porque el formato plain de `pg_dumpall` no permite restauración selectiva ni paralela.

---

## 4. Funcionamiento interno

### 4.1 Paso a paso de un `pg_dump`

1. **Conexión** al servidor y verificación de la versión.
2. **Inicio de transacción** `REPEATABLE READ` (`SERIALIZABLE, READ ONLY, DEFERRABLE` si se usa `--serializable-deferrable`). A partir de aquí, todas las lecturas ven el mismo snapshot.
3. **Lectura del catálogo** del sistema (`pg_class`, `pg_namespace`, `pg_proc`, `pg_constraint`, etc.) para obtener todos los objetos y sus dependencias.
4. **Bloqueo de tablas:** se adquiere un lock **`ACCESS SHARE`** sobre cada tabla que se va a volcar. Este lock es compatible con `SELECT`, `INSERT`, `UPDATE` y `DELETE`, pero **incompatible con el lock `ACCESS EXCLUSIVE`** que requieren `DROP TABLE`, `TRUNCATE`, la mayoría de `ALTER TABLE`, `VACUUM FULL`, `CLUSTER` y `REINDEX` sin `CONCURRENTLY`. Se mantienen hasta el final del dump.
5. **Ordenación por dependencias:** se construye el orden en que los objetos deben recrearse (un tipo antes que la tabla que lo usa, una función antes que el índice que la invoca...).
6. **Volcado de definiciones** (pre-data).
7. **Volcado de datos:** para cada tabla se ejecuta `COPY tabla TO STDOUT` (o `SELECT` si se pidió `--inserts`), y los datos se escriben (comprimidos según el formato).
8. **Volcado de post-data:** índices, restricciones, triggers.
9. **Fin de la transacción** y liberación de locks.

### 4.2 Interacción con DDL concurrente

Si durante el dump otra sesión intenta un `ALTER TABLE` sobre una tabla ya bloqueada por `pg_dump`, esa sesión **espera** hasta que el dump termine. Y como las demás sesiones que lleguen después pidiendo cualquier lock sobre esa tabla se encolan **detrás** del `ALTER TABLE` en espera, el efecto puede ser que **la tabla quede inaccesible para la aplicación** durante el resto del dump.

A la inversa: si hay una sesión con un lock incompatible ya concedido cuando `pg_dump` intenta bloquear, el dump espera. La opción `--lock-wait-timeout` hace que `pg_dump` falle en lugar de esperar indefinidamente.

### 4.3 Efecto de la transacción larga

Mientras dura el dump, su snapshot impide que **VACUUM** elimine las versiones de filas que aún podrían ser visibles para él (el `xmin` de la transacción frena el horizonte de limpieza en **todo el clúster**). Un dump de varias horas sobre una base con muchas actualizaciones provoca:

- Acumulación de filas muertas (bloat) durante el dump.
- Si se ejecuta en una **réplica** (*hot standby*), conflictos con la aplicación de WAL: el dump puede ser cancelado (según `max_standby_streaming_delay`) o, con `hot_standby_feedback = on`, el efecto de retención de filas muertas se traslada al primario.

### 4.4 Dump paralelo

Con formato **directory** y `-j N`:

1. El proceso principal abre su transacción y **exporta su snapshot** (`pg_export_snapshot()`).
2. Lanza **N conexiones adicionales**, cada una de las cuales **importa el mismo snapshot** (`SET TRANSACTION SNAPSHOT`). Así todas ven exactamente la misma versión de la base de datos.
3. Cada trabajador vuelca tablas distintas en paralelo, escribiendo un archivo por tabla.

Consideraciones:

- Se necesitan **N + 1 conexiones** disponibles.
- La paralelización es **por tabla**: una única tabla enorme se vuelca con un solo trabajador.
- Si otra sesión pide un lock exclusivo sobre una tabla entre que el proceso principal la bloquea y un trabajador la lee, el trabajador podría quedar en espera detrás; `pg_dump` lo detecta y aborta el dump para evitar un interbloqueo.
- Aumenta la carga simultánea de CPU y E/S en el servidor.

### 4.5 Qué se escribe para cada tipo de objeto

| Objeto | Representación en el dump |
|---|---|
| Tabla | `CREATE TABLE` + `COPY ... FROM stdin` con los datos |
| Secuencia | `CREATE SEQUENCE` + `SELECT pg_catalog.setval(...)` con su valor actual |
| Columnas identity / serial | Definición de la columna + secuencia asociada |
| Índice | `CREATE INDEX` (post-data) |
| Clave primaria / única / foránea | `ALTER TABLE ... ADD CONSTRAINT` (post-data) |
| Vista / vista materializada | `CREATE VIEW` / `CREATE MATERIALIZED VIEW ... WITH NO DATA` + `REFRESH MATERIALIZED VIEW` |
| Función / procedimiento | `CREATE FUNCTION` / `CREATE PROCEDURE` |
| Extensión | `CREATE EXTENSION` (los objetos de la extensión no se vuelcan uno a uno; se recrean al instalarla) |
| Permisos | `GRANT` / `REVOKE` |
| Propietarios | `ALTER ... OWNER TO` |
| Large objects | Contenido de `pg_largeobject` mediante funciones específicas |
| Tabla unlogged | Definición + datos (salvo `--no-unlogged-table-data`) |
| Estadísticas del optimizador | PG 18 añade la posibilidad de volcarlas (opciones `--statistics`, `--no-statistics`, `--statistics-only`); en versiones anteriores no se vuelcan y hay que ejecutar `ANALYZE` tras restaurar |

---

## 5. Conceptos técnicos importantes

### 5.1 Opciones principales

| Opción | Efecto |
|---|---|
| `-d`, `-h`, `-p`, `-U` | Base de datos, host, puerto, usuario |
| `-F p/c/d/t` | Formato de salida |
| `-f archivo` | Archivo (o directorio, en formato `d`) de salida |
| `-j N` | Trabajadores paralelos (solo formato directory) |
| `-Z nivel` / `--compress=método:nivel` | Compresión. PG 16+ admite `gzip`, `lz4` y `zstd` (p. ej., `--compress=zstd:5`) |
| `-s` / `--schema-only` | Solo definiciones |
| `-a` / `--data-only` | Solo datos |
| `--section=pre-data\|data\|post-data` | Volcar solo una o varias secciones |
| `-n` / `-N` | Incluir / excluir esquemas (admite patrones) |
| `-t` / `-T` | Incluir / excluir tablas (admite patrones) |
| `--exclude-table-data=patrón` | Volcar la definición pero no los datos de ciertas tablas |
| `-O` / `--no-owner` | No incluir `ALTER ... OWNER` (los objetos pertenecerán a quien restaure) |
| `-x` / `--no-privileges` | No incluir `GRANT`/`REVOKE` |
| `-C` / `--create` | Incluir `CREATE DATABASE` y la conexión a ella |
| `-c` / `--clean` + `--if-exists` | Incluir `DROP` antes de cada `CREATE` (solo plain; en otros formatos se decide en `pg_restore`) |
| `--inserts`, `--column-inserts`, `--rows-per-insert` | Datos como `INSERT` en lugar de `COPY` (más portables, mucho más lentos) |
| `--lock-wait-timeout=tiempo` | Abortar si no se obtienen los locks a tiempo |
| `--serializable-deferrable` | Snapshot serializable garantizado, sin riesgo de anomalías de serialización |
| `--snapshot=id` | Usar un snapshot exportado por otra sesión |
| `--no-tablespaces` | No incluir asignaciones de tablespace |
| `--quote-all-identifiers` | Citar todos los identificadores (útil al migrar a versiones con nuevas palabras reservadas) |
| `-e` / `--extension` (PG 14+) | Volcar solo ciertas extensiones |
| `--table-and-children`, `--exclude-table-and-children` (PG 16+) | Incluir/excluir una tabla junto con sus particiones o tablas hijas |
| `--load-via-partition-root` | Los datos de particiones se cargan a través de la tabla raíz (útil si cambia el esquema de particionamiento) |
| `--filter=archivo` (PG 17+) | Leer patrones de inclusión/exclusión desde un archivo |
| `--large-objects` / `--no-large-objects` | Incluir o excluir large objects (antes de PG 16: `--blobs` / `--no-blobs`) |

### 5.2 Compresión

- El formato **custom** comprime por defecto; el formato **directory** también comprime cada archivo de datos.
- La compresión consume CPU del lado del cliente (donde se ejecuta `pg_dump`), no del servidor.
- `zstd` y `lz4` (PG 16+) suelen ofrecer mejor relación velocidad/compresión que `gzip`.
- En formato plain sin compresión, puede comprimirse externamente con una tubería (`pg_dump ... | zstd > archivo.sql.zst`).

### 5.3 COPY frente a INSERT

`COPY` es el mecanismo de carga masiva de PostgreSQL: mucho más rápido que `INSERT` fila a fila. Las opciones `--inserts` solo tienen sentido para cargar los datos en otros sistemas gestores o cuando se necesitan scripts editables; restaurar con `INSERT` puede ser decenas de veces más lento.

### 5.4 Objetos no incluidos o que requieren atención

- **Roles y tablespaces** (globales): `pg_dumpall -g`.
- **Configuración del servidor**: archivos de configuración.
- **Parámetros de base de datos y de rol** (`ALTER DATABASE ... SET`, `ALTER ROLE ... IN DATABASE ... SET`): se incluyen con `--create` en `pg_dump` (desde PG 11) y en `pg_dumpall`.
- **Extensiones:** el dump contiene `CREATE EXTENSION`; los binarios de la extensión deben estar instalados en el servidor destino y, preferiblemente, en una versión compatible.
- **Suscripciones y publicaciones** de replicación lógica: se vuelcan, pero las suscripciones se crean de forma que no se conecten automáticamente al restaurar (para evitar efectos no deseados).
- **Estadísticas del optimizador:** solo en PG 18+ y según las opciones usadas; en otro caso, `ANALYZE` tras restaurar.

### 5.5 Limitaciones como estrategia de backup

| Limitación | Consecuencia |
|---|---|
| Una instantánea por ejecución | El **RPO** (*Recovery Point Objective*, pérdida máxima de datos tolerable) es el intervalo entre dumps: con dumps diarios, se puede perder hasta un día de cambios |
| Sin recuperación a un punto en el tiempo | No se puede volver al instante anterior a un error si no coincide con un dump |
| Restauración lenta en volúmenes grandes | El **RTO** (*Recovery Time Objective*, tiempo máximo de recuperación tolerable) puede ser de muchas horas |
| Transacción larga en el origen | Bloat y bloqueo de DDL durante el dump |
| Carga en el servidor | Lectura completa de todas las tablas |

Por eso, en producción, `pg_dump` se usa como **complemento** de los backups físicos con archivado de WAL (semanas 40–41), no como sustituto.

---

## 6. Ejemplos ilustrativos

### 6.1 Dump completo en formato custom

```bash
pg_dump -h db01 -p 5432 -U backup_user -d ventas \
        -Fc -Z 6 \
        -f /backups/logicos/ventas_2026-12-14.dump
```

**Qué representa:** un archivo único, comprimido, que contiene toda la base de datos `ventas` en un estado consistente. Podrá restaurarse completo o parcialmente con `pg_restore`.

### 6.2 Dump paralelo en formato directory con zstd

```bash
pg_dump -h db01 -U backup_user -d ventas \
        -Fd -j 8 --compress=zstd:3 \
        -f /backups/logicos/ventas_2026-12-14.dir
```

```text
/backups/logicos/ventas_2026-12-14.dir/
├── toc.dat          ← tabla de contenidos y definiciones
├── 4021.dat.zst     ← datos de una tabla
├── 4022.dat.zst
├── 4023.dat.zst
└── ...
```

**Qué representa:** 8 trabajadores volcando tablas en paralelo con el mismo snapshot. Cada tabla queda en su propio archivo comprimido, identificado por el número de entrada en el TOC. Reduce significativamente el tiempo de dump en bases de datos con muchas tablas medianas o grandes.

### 6.3 Globales del clúster

```bash
pg_dumpall -h db01 -U postgres --globals-only -f /backups/logicos/globales_2026-12-14.sql
```

```sql
-- Fragmento ilustrativo del contenido
CREATE ROLE app_ventas;
ALTER ROLE app_ventas WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN
      NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:...';
CREATE ROLE lectura;
GRANT lectura TO app_ventas;
CREATE TABLESPACE ts_historico OWNER postgres LOCATION '/pgdata/ts_historico';
```

**Qué representa:** los objetos que `pg_dump` no incluye. Sin este archivo, al restaurar un dump en un servidor nuevo, los `ALTER ... OWNER TO app_ventas` y los `GRANT` fallarían por no existir los roles.

### 6.4 Fragmento de un dump en formato plain

```sql
--
-- PostgreSQL database dump
--
SET statement_timeout = 0;
SET lock_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;

CREATE TABLE public.clientes (
    id bigint NOT NULL,
    nombre text NOT NULL,
    email text,
    creado_en timestamp with time zone DEFAULT now() NOT NULL
);
ALTER TABLE public.clientes OWNER TO app_ventas;

ALTER TABLE public.clientes ALTER COLUMN id ADD GENERATED ALWAYS AS IDENTITY (
    SEQUENCE NAME public.clientes_id_seq START WITH 1 INCREMENT BY 1 CACHE 1
);

COPY public.clientes (id, nombre, email, creado_en) FROM stdin;
1	Ana Torres	ana@example.com	2026-01-10 09:12:44+00
2	Luis Pérez	\N	2026-01-11 17:03:02+00
\.

SELECT pg_catalog.setval('public.clientes_id_seq', 2, true);

ALTER TABLE ONLY public.clientes
    ADD CONSTRAINT clientes_pkey PRIMARY KEY (id);

CREATE INDEX clientes_email_idx ON public.clientes USING btree (email);

GRANT SELECT ON TABLE public.clientes TO lectura;
```

**Qué representa:**

- Los `SET` iniciales fijan un entorno de sesión predecible para la restauración; `search_path` vacío obliga a que todos los nombres estén calificados con el esquema, lo que evita ataques o errores por resolución de nombres.
- `check_function_bodies = false` permite crear funciones que referencian objetos aún no creados.
- La tabla se crea sin clave primaria ni índices; los datos se cargan con `COPY` (`\N` representa `NULL`); después se fija el valor de la secuencia y, por último (post-data), se crean la clave primaria, los índices y los permisos.

### 6.5 Dump de solo esquema para comparar o versionar

```bash
pg_dump -h db01 -U backup_user -d ventas --schema-only --no-owner --no-privileges \
        -f /tmp/ventas_estructura.sql
```

**Propósito:** obtener la estructura de la base de datos sin datos, útil para comparar esquemas entre entornos o para revisar cambios. No es un backup.

### 6.6 Dump desde una réplica con protección frente a locks

```bash
pg_dump -h replica01 -U backup_user -d ventas -Fd -j 4 \
        --lock-wait-timeout=30s \
        -f /backups/logicos/ventas_desde_replica.dir
```

**Qué representa:** se descarga al primario de la lectura del dump ejecutándolo en una réplica. Hay que configurar la réplica para que el dump no sea cancelado por conflictos de recuperación (por ejemplo, un `max_standby_streaming_delay` adecuado en una réplica dedicada a backups) y tener en cuenta los efectos de `hot_standby_feedback`. El timeout evita esperas indefinidas por locks.

### 6.7 Variables de entorno y autenticación no interactiva

```bash
# ~/.pgpass (permisos 0600): host:puerto:base:usuario:contraseña
db01:5432:*:backup_user:********

export PGHOST=db01 PGUSER=backup_user PGDATABASE=ventas
pg_dump -Fc -f /backups/logicos/ventas.dump
```

**Qué representa:** en scripts programados, las credenciales se obtienen del archivo `.pgpass` (o de autenticación por certificado), nunca escritas en la línea de comandos, donde serían visibles para otros usuarios del sistema en la lista de procesos.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL `pg_dump` | Oracle Data Pump `expdp` |
|---|---|---|
| Naturaleza | Cliente que se conecta como sesión normal | Trabajo ejecutado **en el servidor** (procesos master y worker), controlado por un cliente |
| Destino | Archivo en la máquina del cliente | Archivo en un `DIRECTORY` del servidor |
| Consistencia | Siempre consistente (snapshot de la transacción) | Consistente solo si se indica `FLASHBACK_SCN` / `FLASHBACK_TIME` (o `CONSISTENT=Y` en modo legado) |
| Ámbito | Una base de datos; globales con `pg_dumpall` | Modos FULL, SCHEMA, TABLE, TABLESPACE, TRANSPORTABLE |
| Paralelismo | `-j` en formato directory, por tabla | `PARALLEL`, también dentro de una tabla grande |
| Formato | SQL legible o archivo propio con TOC | Formato binario propietario (dump file set) |
| Herramienta de carga | `psql` / `pg_restore` | `impdp` |

En Oracle, el equivalente a `pg_dump` como "backup lógico" es Data Pump; los backups físicos de producción se hacen con RMAN (semanas 42–43). La misma regla aplica a ambos motores: **el backup lógico complementa al físico, no lo sustituye**.

---

## 8. Enfoque profesional DBA

- **Conocer el alcance exacto:** `pg_dump` vuelca una base de datos; los roles, tablespaces y la configuración se respaldan por separado.
- **Elegir el formato adecuado:** custom o directory para backups; plain para scripts de estructura o intercambio.
- **Medir duración y tamaño:** el tiempo de dump y, sobre todo, el **tiempo de restauración** deben conocerse y compararse con el RTO acordado.
- **Planificar la ventana:** evitar coincidir con despliegues que ejecutan DDL, con mantenimiento (`VACUUM FULL`, `REINDEX`) y con picos de carga.
- **Vigilar el impacto:** transacción larga (bloat), locks frente a DDL, carga de E/S y CPU; considerar ejecutarlo en una réplica.
- **Gestionar credenciales de forma segura:** `.pgpass` con permisos restrictivos, roles dedicados con los privilegios mínimos (`pg_read_all_data`).
- **Proteger los archivos de dump:** contienen todos los datos (incluidos datos personales y hashes de contraseñas en el dump de globales). Cifrado, permisos, retención y copia fuera del servidor.
- **Comprobar el resultado:** código de salida del proceso, revisión de errores, y **restauraciones de prueba periódicas**. Un backup que nunca se ha restaurado no es un backup verificado.
- **Usar `pg_dump` de la versión adecuada:** en migraciones, el de la versión destino.

---

## 9. Consideraciones técnicas

- **No sustituye al backup físico + WAL** en bases de datos críticas: no hay PITR y el RTO crece con el tamaño.
- **Bloqueo de DDL:** cualquier operación que requiera `ACCESS EXCLUSIVE` sobre una tabla volcada espera al final del dump, y puede encolar a la aplicación detrás.
- **Transacciones largas:** retrasan la limpieza de VACUUM en todo el clúster.
- **Tablas muy grandes:** el paralelismo no ayuda dentro de una tabla; una tabla de 2 TB marca el mínimo de duración del dump.
- **Large objects:** muchos large objects ralentizan dump y restauración y aumentan el consumo de memoria del TOC.
- **Dependencias externas:** extensiones instaladas, collations del sistema operativo (cambios de versión de glibc o ICU pueden afectar a índices sobre texto), tablespaces con rutas que deben existir en destino.
- **Codificación:** el dump se genera en la codificación del servidor por defecto (`-E` permite elegir otra); el destino debe ser compatible.
- **Seguridad:** el formato plain es texto legible; los demás formatos están comprimidos, no cifrados.
- **Versionado:** opciones como `--filter` (PG 17), `--table-and-children` (PG 16), compresión `zstd`/`lz4` (PG 16) y estadísticas (PG 18) no existen en versiones anteriores; un script de backup debe adaptarse a la versión del binario.

---

## 10. Resumen conceptual

- `pg_dump` genera un **backup lógico** y **consistente** de **una base de datos**, mediante una transacción `REPEATABLE READ` que no bloquea lecturas ni escrituras.
- No incluye **roles, tablespaces ni configuración**: se complementa con `pg_dumpall -g` y copia de archivos de configuración.
- Formatos: **plain** (SQL, con `psql`), **custom**, **directory** y **tar** (con `pg_restore`). **Directory** es el único que permite dump paralelo; **custom/directory** son los habituales en backups.
- Organiza el contenido en **pre-data, data y post-data** para restaurar eficientemente: tablas, luego datos, luego índices y restricciones.
- Adquiere locks `ACCESS SHARE`: no bloquea DML, pero sí DDL exclusivo; su transacción larga frena VACUUM.
- Es portable entre versiones (hacia versiones iguales o más nuevas) y plataformas: herramienta principal de **migración**.
- Como estrategia de backup tiene un RPO igual al intervalo entre dumps y un RTO que crece con el volumen; en producción **complementa** al backup físico con archivado de WAL.

---

## 11. Referencias y documentación

- [pg_dump — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-pgdump.html)
- [pg_dumpall — PostgreSQL Documentation](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
- [Backup and Restore — SQL Dump](https://www.postgresql.org/docs/current/backup-dump.html)
- [Explicit Locking — Table-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-TABLES)
- [Snapshot Synchronization Functions (pg_export_snapshot)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-SNAPSHOT-SYNCHRONIZATION)
- [Predefined Roles (pg_read_all_data)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [The Password File (.pgpass)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [Notas de versión de PostgreSQL](https://www.postgresql.org/docs/release/)
- [Oracle Database 19c Utilities — Data Pump Export](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-data-pump-export-utility.html) (referencia comparativa)
