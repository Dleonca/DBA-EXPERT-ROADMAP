# Semana 55 · Día 4 — Automatización e infraestructura como código: Gestión de scripts SQL

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Gestión de scripts SQL y migraciones de esquema bajo control de versiones
> **Tecnologías:** Flyway, Liquibase, Sqitch (otras: Alembic, migraciones de frameworks); PostgreSQL 12+ y Oracle 19c/23ai. Las funciones de cada herramienta dependen de su edición y versión.

---

## 1. Introducción

### 1.1 Definición

La **gestión de scripts SQL** es el conjunto de prácticas y herramientas para **almacenar, ordenar, revisar, aplicar y rastrear** los cambios SQL que se ejecutan sobre las bases de datos. Su núcleo son las **migraciones de esquema** (*schema migrations*): scripts versionados que llevan el esquema de una base de datos de un estado al siguiente, de forma **ordenada**, **repetible** y **registrada** en la propia base de datos.

También abarca otros tipos de SQL que el DBA mantiene: código en la base de datos (funciones, paquetes, vistas), datos de referencia, consultas de diagnóstico y monitorización, y scripts operativos puntuales.

### 1.2 Propósito

- Que **todas las bases de datos** de un sistema (desarrollo, pruebas, preproducción, producción) tengan el **mismo esquema** para la misma versión de la aplicación.
- Saber en cada momento **qué cambios están aplicados** en cada base de datos.
- **Revisar** los cambios antes de aplicarlos (día 3) y **automatizar** su despliegue.
- Evitar los scripts ejecutados a mano "por correo" o desde el escritorio de alguien, sin registro.

### 1.3 Importancia y contexto

El esquema de la base de datos tiene una dificultad que el código no tiene: **contiene datos**. Una nueva versión de un programa reemplaza a la anterior; una nueva versión del esquema debe **transformar** el existente sin perder datos, a menudo **en caliente**, con tablas de cientos de millones de filas y la aplicación en funcionamiento. Esta lección combina el control de versiones (días 1–3) con el conocimiento de bloqueos, transacciones y rendimiento del DBA.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de scripts SQL

| Tipo | Características | Gestión |
|---|---|---|
| **Migraciones versionadas** | Se aplican **una sola vez**, en orden; no se modifican tras aplicarse | Herramienta de migraciones |
| **Objetos repetibles** (vistas, funciones, paquetes, procedimientos) | Se definen con `CREATE OR REPLACE`; se reaplican cuando cambian | Migraciones repetibles o archivos por objeto |
| **Datos de referencia** (catálogos, parámetros de aplicación) | Inserciones/actualizaciones idempotentes | Migraciones o repetibles con `MERGE`/`ON CONFLICT` |
| **Scripts operativos** (correcciones de datos, purgas puntuales) | Únicos, con aprobación específica | Repositorio + registro del cambio + ejecución controlada |
| **Consultas de diagnóstico y monitorización** | Solo lectura, reutilizables | Biblioteca en el repositorio DBA |

### 2.2 Enfoques de migración

| Enfoque | Descripción | Ejemplos |
|---|---|---|
| **Basado en migraciones** (imperativo) | Secuencia de scripts de cambio; el estado final es el resultado de aplicarlos en orden | Flyway, Liquibase, Sqitch, Alembic |
| **Basado en estado** (declarativo) | Se describe el esquema deseado; una herramienta compara con la base de datos y genera el script de diferencias | Herramientas de *schema diff* (por ejemplo, migra para PostgreSQL), SQL Server Data Tools; algunas funciones de Liquibase |

El enfoque por migraciones es el más extendido: da **control exacto** sobre cómo se transforman los datos (algo que un diff automático no puede decidir: ¿una columna renombrada o una borrada y otra nueva?). Las herramientas de diff son útiles para **detectar desviaciones** (*drift*).

### 2.3 Herramientas principales

| Herramienta | Formato de los cambios | Tabla de control | Características |
|---|---|---|---|
| **Flyway** | Archivos SQL `V<versión>__<descripción>.sql`; repetibles `R__<descripción>.sql`; deshacer `U<versión>__...` (edición de pago) | `flyway_schema_history` | Simple; SQL nativo; checksums; `migrate`, `info`, `validate`, `repair`, `baseline` |
| **Liquibase** | *Changelogs* (XML, YAML, JSON o SQL formateado) con *changesets* identificados por `id` + `author` | `DATABASECHANGELOG`, `DATABASECHANGELOGLOCK` | Abstracción multimotor, `rollback`, *contexts* y *labels*, precondiciones, `runInTransaction` |
| **Sqitch** | Plan (`sqitch.plan`) con cambios con **dependencias**; scripts `deploy`, `revert`, `verify` por cambio | Esquema `sqitch` | Sin números de versión; dependencias explícitas; verificación |
| **Alembic** (Python/SQLAlchemy) | Revisiones en Python con `upgrade`/`downgrade` | `alembic_version` | Integrado con aplicaciones Python |

### 2.4 Principios de las migraciones

| Principio | Explicación |
|---|---|
| **Inmutabilidad** | Una migración aplicada **no se modifica**: se corrige con otra migración (las herramientas detectan cambios por checksum) |
| **Orden determinista** | Versiones únicas y ordenables |
| **Atomicidad** | Cada migración se aplica completa o no se aplica (posible en PostgreSQL gracias a la DDL transaccional; en Oracle, cada DDL confirma) |
| **Idempotencia** donde sea posible | `IF NOT EXISTS`, `CREATE OR REPLACE`, comprobaciones previas — especialmente en Oracle |
| **Compatibilidad** | El esquema nuevo debe funcionar con la versión de la aplicación en ejecución durante el despliegue |
| **Reversibilidad planificada** | Saber cómo se deshace (script de reversión, o migración "hacia delante" de corrección) |
| **Registro** | La base de datos sabe qué tiene aplicado |

---

## 3. Arquitectura

### 3.1 Flujo de una migración

```text
 Desarrollador/DBA escribe V2026.12.15.1__facturas_estado.sql
        │
        ▼ rama + PR (día 2–3)
 CI: lint (SQLFluff, Squawk) + aplicar en BD efímera + pruebas
        │
        ▼ merge a main
 Pipeline de despliegue
   ├── Desarrollo      → flyway migrate (automático)
   ├── Pruebas / Pre   → flyway migrate (automático o con aprobación)
   └── Producción      → flyway validate + migrate en ventana / con aprobación
        │
        ▼
 flyway_schema_history: versión, descripción, checksum, quién, cuándo, duración, éxito
```

### 3.2 Estructura del repositorio

```text
erp-db/
├── flyway.toml                         # configuración (sin contraseñas)
├── sql/
│   ├── versioned/
│   │   ├── V2026.11.30.1__crear_esquema_auditoria.sql
│   │   ├── V2026.12.15.1__facturas_estado_columna.sql
│   │   └── V2026.12.15.2__facturas_estado_indice.sql
│   ├── repeatable/
│   │   ├── R__vista_facturas_pendientes.sql
│   │   └── R__fn_calcular_impuestos.sql
│   └── datos_referencia/
│       └── R__estados_factura.sql
├── tests/                              # pgTAP / utPLSQL
└── operativos/                         # scripts puntuales, con su ticket
    └── 2026-12-10_CHG-0398_corregir_fechas_lote_77.sql
```

### 3.3 Tabla de control

```text
flyway_schema_history
installed_rank | version        | description              | type | checksum   | installed_by | installed_on        | execution_time | success
---------------+----------------+--------------------------+------+------------+--------------+---------------------+----------------+--------
            41 | 2026.11.30.1   | crear esquema auditoria  | SQL  | 1183042711 | flyway_erp   | 2026-12-01 01:10:02 |            312 | t
            42 | 2026.12.15.1   | facturas estado columna  | SQL  | -912873411 | flyway_erp   | 2026-12-16 01:05:11 |            845 | t
```

La herramienta compara los archivos del repositorio con esta tabla: aplica los pendientes, y **falla** si una migración aplicada ha cambiado (checksum distinto) o falta.

### 3.4 Separación de credenciales y privilegios

| Usuario | Privilegios | Uso |
|---|---|---|
| **Propietario del esquema / usuario de migraciones** | DDL sobre el esquema | Solo la herramienta de migraciones, desde el pipeline |
| **Usuario de la aplicación** | DML sobre las tablas necesarias | La aplicación; **sin** DDL |
| **Usuarios de lectura** | `SELECT` | Informes, monitorización |

Las migraciones deben incluir los `GRANT` necesarios para que el usuario de la aplicación acceda a los objetos nuevos (o usar privilegios por defecto: `ALTER DEFAULT PRIVILEGES` en PostgreSQL).

---

## 4. Funcionamiento interno

### 4.1 Transacciones y migraciones

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| DDL transaccional | **Sí**: una migración con varias sentencias puede ejecutarse en una transacción y revertirse entera si falla | **No**: cada DDL hace commit implícito; un fallo a mitad deja la migración **parcialmente aplicada** |
| Sentencias que no admiten transacción | `CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY`, `ALTER TYPE ... ADD VALUE` (antes de PG 12), `VACUUM`, `CREATE DATABASE` | — |
| Consecuencia | Configurar la migración como **no transaccional** en la herramienta (por ejemplo, `runInTransaction:false` en Liquibase; configuración por script en Flyway) y ponerla en su propio archivo | Migraciones **pequeñas** (idealmente una DDL por migración) y **reejecutables** tras un fallo parcial |

### 4.2 Bloqueos durante las migraciones

La mayoría de la DDL requiere bloqueos fuertes. En PostgreSQL, `ALTER TABLE` suele tomar `ACCESS EXCLUSIVE`: aunque la operación sea instantánea, **espera** a que terminen las transacciones que usan la tabla y, mientras espera, **bloquea a todas las nuevas** (cola de bloqueos). Una transacción larga puede convertir una migración de milisegundos en una caída del servicio.

Medidas:

| Medida | PostgreSQL | Oracle |
|---|---|---|
| Tiempo máximo de espera del bloqueo | `SET lock_timeout = '5s'` | `ALTER SESSION SET ddl_lock_timeout = 5` |
| Tiempo máximo de la sentencia | `SET statement_timeout` | `call_timeout` del cliente / Resource Manager |
| Índices sin bloquear escrituras | `CREATE INDEX CONCURRENTLY` | `CREATE INDEX ... ONLINE` |
| Restricciones sin validar todo bajo bloqueo | `ADD CONSTRAINT ... NOT VALID` + `VALIDATE CONSTRAINT` | `ENABLE NOVALIDATE` + `ENABLE VALIDATE` |
| Redefinición de tablas en línea | Herramientas externas (por ejemplo, pg_repack para reorganizar) | `DBMS_REDEFINITION`, `ALTER TABLE ... MOVE ONLINE` |
| Reintento | La herramienta o el pipeline reintenta si se agotó `lock_timeout` | Ídem |

### 4.3 Operaciones costosas según la versión

| Operación | PostgreSQL | Oracle |
|---|---|---|
| Añadir columna con valor por defecto constante | Sin reescritura desde PG 11 | Sin reescritura desde 11g (`NOT NULL` + default) / 12c (nullable + default) |
| Cambiar el tipo de una columna | Reescribe la tabla (salvo casos compatibles, por ejemplo ampliar `varchar`) | Según el cambio; ampliar longitudes es inmediato |
| Añadir `NOT NULL` | Recorre la tabla (desde PG 12 puede apoyarse en un `CHECK ... NOT NULL` ya validado) | Valida filas (puede usarse `NOVALIDATE` en restricciones) |
| Rellenar una columna nueva (*backfill*) | `UPDATE` masivo: genera WAL, tuplas muertas, bloqueos de filas | Genera redo/undo |

Los rellenos masivos se hacen **por lotes**, fuera de la migración de esquema o en migraciones separadas, con pausas y control de la replicación (lag, S44D5).

### 4.4 Patrón expand/contract (despliegue sin parada)

Para cambios incompatibles (renombrar una columna, cambiar su tipo, dividir una tabla):

```text
1. EXPAND    Añadir lo nuevo sin quitar lo viejo (columna nueva, nullable).
2. MIGRAR    La aplicación escribe en ambas; relleno por lotes de los datos históricos.
3. CAMBIAR   La aplicación lee de lo nuevo.
4. CONTRACT  Cuando ninguna versión de la aplicación usa lo viejo, eliminarlo (migración posterior).
```

Cada paso es compatible con la versión anterior y la siguiente de la aplicación, lo que permite desplegar sin parada y revertir la aplicación en cualquier punto.

---

## 5. Conceptos técnicos importantes

### 5.1 Idempotencia en cada motor

| Operación | PostgreSQL | Oracle |
|---|---|---|
| Crear tabla si no existe | `CREATE TABLE IF NOT EXISTS` | `CREATE TABLE IF NOT EXISTS` (23ai); en versiones anteriores, bloque PL/SQL que captura ORA-00955 |
| Añadir columna si no existe | `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` | Bloque PL/SQL que consulta `USER_TAB_COLUMNS` o captura ORA-01430 |
| Crear índice si no existe | `CREATE INDEX IF NOT EXISTS` | 23ai: `IF NOT EXISTS`; antes, PL/SQL |
| Eliminar si existe | `DROP ... IF EXISTS` | `DROP ... IF EXISTS` (23ai); antes, PL/SQL |
| Objetos de código | `CREATE OR REPLACE FUNCTION/VIEW` | `CREATE OR REPLACE PACKAGE/VIEW/PROCEDURE` |
| Datos de referencia | `INSERT ... ON CONFLICT DO UPDATE` | `MERGE` |

### 5.2 Desviaciones (*drift*)

Cambios aplicados a mano fuera de las migraciones (un índice creado durante un incidente, una columna añadida directamente en producción) hacen que el esquema real **no coincida** con el repositorio. Detección:

- Comparar el esquema de producción con el generado desde cero por las migraciones (herramientas de diff, `pg_dump --schema-only` normalizado, `DBMS_METADATA.GET_DDL`, `DBMS_COMPARISON` / comparación de esquemas).
- Regularizar: crear la migración que refleja el cambio (idempotente, para no fallar donde ya existe).

### 5.3 Scripts operativos (correcciones de datos)

| Requisito | Motivo |
|---|---|
| En el repositorio, con su ticket y revisión | Trazabilidad |
| Comprobación previa: cuántas filas afecta (`SELECT count(*)` con el mismo `WHERE`) | Evitar afectar más filas de lo previsto |
| Transacción explícita con verificación antes del `COMMIT` | Poder revertir si el resultado no es el esperado |
| Copia de seguridad de las filas afectadas (tabla de respaldo o exportación) | Reversión de datos |
| Ejecución por lotes en volúmenes grandes | Bloqueos, WAL/redo, lag de réplicas |
| Registro de la ejecución (quién, cuándo, filas afectadas) | Evidencia |

### 5.4 Código en la base de datos

- Un archivo por objeto (función, paquete, vista), con `CREATE OR REPLACE`, gestionado como **migración repetible**: la herramienta lo reaplica cuando cambia su checksum.
- En Oracle, la recompilación puede invalidar objetos dependientes (comprobar `DBA_OBJECTS` con `STATUS = 'INVALID'` y recompilar con `UTL_RECOMP`), y reemplazar un paquete en uso puede producir ORA-04068 en sesiones activas. **Edition-Based Redefinition** (EBR) permite desplegar versiones nuevas del código sin interrumpir a las sesiones que usan la anterior.
- En PostgreSQL, `CREATE OR REPLACE FUNCTION` no puede cambiar el tipo de retorno; las vistas tienen restricciones similares (no se pueden eliminar columnas con `OR REPLACE`).

---

## 6. Ejemplos ilustrativos

### 6.1 Migración PostgreSQL segura (expand)

```sql
-- V2026.12.15.1__facturas_estado_columna.sql
SET lock_timeout = '5s';
SET statement_timeout = '60s';

ALTER TABLE facturas ADD COLUMN IF NOT EXISTS estado text;
ALTER TABLE facturas ADD CONSTRAINT facturas_estado_chk
      CHECK (estado IN ('EMITIDA', 'PAGADA', 'ANULADA')) NOT VALID;
COMMENT ON COLUMN facturas.estado IS 'Estado de la factura (CHG-2026-0431)';
```

```sql
-- V2026.12.15.2__facturas_estado_indice.sql   (configurada como NO transaccional)
SET lock_timeout = '5s';
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_facturas_estado ON facturas (estado);
```

```sql
-- V2026.12.20.1__facturas_estado_validar.sql   (tras el relleno por lotes)
ALTER TABLE facturas VALIDATE CONSTRAINT facturas_estado_chk;   -- no bloquea escrituras
```

**Qué representa:** el cambio dividido en migraciones pequeñas: columna nullable sin reescritura, restricción `NOT VALID` (instantánea), índice concurrente en su propia migración no transaccional, y validación posterior con un bloqueo que permite lecturas y escrituras. Un `CREATE INDEX CONCURRENTLY` fallido deja un índice `INVALID` que hay que eliminar antes de reintentar (`IF NOT EXISTS` no lo detectaría como problema).

### 6.2 Migración Oracle reejecutable

```sql
-- V2026.12.15.1__facturas_estado_columna.sql (Oracle 19c)
ALTER SESSION SET ddl_lock_timeout = 5;

DECLARE
  v_existe NUMBER;
BEGIN
  SELECT COUNT(*) INTO v_existe
  FROM   user_tab_columns
  WHERE  table_name = 'FACTURAS' AND column_name = 'ESTADO';
  IF v_existe = 0 THEN
    EXECUTE IMMEDIATE 'ALTER TABLE facturas ADD (estado VARCHAR2(10))';
  END IF;
END;
/

DECLARE
  e_ya_existe EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_ya_existe, -2264);       -- ORA-02264: nombre ya usado por otra restricción
BEGIN
  EXECUTE IMMEDIATE q'[ALTER TABLE facturas ADD CONSTRAINT facturas_estado_chk
                       CHECK (estado IN ('EMITIDA','PAGADA','ANULADA')) ENABLE NOVALIDATE]';
EXCEPTION
  WHEN e_ya_existe THEN NULL;
END;
/
```

**Qué representa:** como en Oracle cada DDL confirma, la migración se escribe para poder **reejecutarse** tras un fallo parcial (comprobando la existencia o capturando el error concreto). En 23ai, `ALTER TABLE ... ADD IF NOT EXISTS` simplifica parte de este código (verificar la sintaxis disponible en la versión).

### 6.3 Liquibase con changesets formateados en SQL

```sql
--liquibase formatted sql

--changeset dba.lopez:2026-12-15-01 labels:CHG-2026-0431
--comment: Columna estado en facturas
SET lock_timeout = '5s';
ALTER TABLE facturas ADD COLUMN estado text;
--rollback ALTER TABLE facturas DROP COLUMN estado;

--changeset dba.lopez:2026-12-15-02 runInTransaction:false
CREATE INDEX CONCURRENTLY idx_facturas_estado ON facturas (estado);
--rollback DROP INDEX CONCURRENTLY idx_facturas_estado;
```

**Qué representa:** cada *changeset* tiene identificador y autor, su instrucción de reversión y, cuando es necesario, se ejecuta fuera de una transacción.

### 6.4 Comandos de Flyway en el pipeline

```bash
flyway -configFiles=conf/erp-prod.toml info        # estado: aplicadas, pendientes, fallidas
flyway -configFiles=conf/erp-prod.toml validate    # checksums y orden coinciden con el repositorio
flyway -configFiles=conf/erp-prod.toml migrate     # aplicar pendientes
```

**Qué representa:** antes de migrar producción se comprueba que la historia aplicada coincide con el repositorio (sin migraciones modificadas ni ausentes). Las credenciales se inyectan por variables de entorno o un gestor de secretos, no en el archivo de configuración. (La sintaxis de configuración, TOML o `.conf`, depende de la versión de Flyway.)

### 6.5 Script operativo de corrección de datos

```sql
-- operativos/2026-12-10_CHG-0398_corregir_fechas_lote_77.sql
-- Ticket: CHG-0398 · Autor: dba.lopez · Revisado por: dba.ruiz
-- Filas esperadas: 1.214
\set ON_ERROR_STOP on
BEGIN;
SET LOCAL lock_timeout = '5s';

CREATE TABLE respaldo.facturas_chg0398 AS
SELECT * FROM facturas WHERE lote = 77 AND fecha_emision > now();

UPDATE facturas
SET    fecha_emision = fecha_emision - interval '1 year'
WHERE  lote = 77 AND fecha_emision > now();

-- Verificación antes de confirmar
SELECT count(*) AS respaldadas FROM respaldo.facturas_chg0398;
SELECT count(*) AS pendientes  FROM facturas WHERE lote = 77 AND fecha_emision > now();
-- Si respaldadas = 1214 y pendientes = 0 → COMMIT; en caso contrario → ROLLBACK
```

**Qué representa:** una corrección de datos con respaldo de las filas afectadas, transacción explícita, verificación antes de confirmar y referencia al cambio aprobado. El `COMMIT` lo decide el operador tras comprobar los recuentos.

### 6.6 Detección de desviaciones en PostgreSQL

```bash
# Esquema generado desde cero en CI frente al de producción (solo estructura)
pg_dump --schema-only --no-owner --no-privileges -d erp_ci   | grep -v '^--' > /tmp/esperado.sql
pg_dump --schema-only --no-owner --no-privileges -h db01 -d erp | grep -v '^--' > /tmp/real.sql
diff -u /tmp/esperado.sql /tmp/real.sql > /tmp/drift.diff || echo "Desviaciones detectadas"
```

**Qué representa:** una comparación sencilla que revela objetos creados fuera de las migraciones (requiere normalizar diferencias irrelevantes; herramientas especializadas de diff dan mejores resultados).

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| DDL transaccional | Sí | No (commit implícito) |
| Idempotencia | `IF [NOT] EXISTS` en casi toda la DDL | `IF [NOT] EXISTS` desde 23ai; PL/SQL antes |
| Espera de bloqueos | `lock_timeout` | `ddl_lock_timeout` |
| Índices en línea | `CONCURRENTLY` (fuera de transacción) | `ONLINE` |
| Restricciones sin validación inmediata | `NOT VALID` + `VALIDATE` | `ENABLE NOVALIDATE` + `VALIDATE` |
| Despliegue de código sin parada | Versionado de funciones por nombre/esquema | Edition-Based Redefinition |
| Pruebas | pgTAP | utPLSQL |
| Extracción de DDL | `pg_dump --schema-only` | `DBMS_METADATA.GET_DDL` |

---

## 8. Enfoque profesional DBA

- **Todo SQL que cambia bases de datos** pasa por el repositorio, revisión y una herramienta de migraciones (o, para scripts operativos, un procedimiento controlado).
- **Migraciones inmutables, pequeñas y ordenadas**; correcciones con nuevas migraciones.
- **Diseñar para producción**: `lock_timeout`/`ddl_lock_timeout`, operaciones en línea, `NOT VALID`, rellenos por lotes, separación de migraciones no transaccionales.
- **Patrón expand/contract** para cambios incompatibles y despliegues sin parada.
- **Idempotencia** donde sea posible, especialmente en Oracle.
- **Separar usuarios** de migración y de aplicación; gestionar privilegios en las migraciones.
- **Detectar desviaciones** y regularizarlas.
- **Probar en CI** con la misma versión de la base de datos y, para cambios grandes, con volúmenes realistas.

---

## 9. Consideraciones técnicas

- **Una migración aplicada no debe modificarse**: la herramienta fallará la validación.
- **En Oracle**, un fallo a mitad de migración deja cambios parciales.
- **`CREATE INDEX CONCURRENTLY`** fallido deja un índice inválido.
- **Una DDL instantánea puede bloquear** el servicio si espera tras una transacción larga.
- **Los rellenos masivos** generan WAL/redo y lag de réplicas.
- **Las funciones de rollback** de las herramientas no recuperan datos eliminados.
- **Las funciones avanzadas** (deshacer en Flyway, algunas de Liquibase) dependen de la edición comercial.
- **La sintaxis** (`IF NOT EXISTS` en Oracle, comportamiento de `ADD COLUMN`) depende de la versión de la base de datos.

---

## 10. Resumen conceptual

- La **gestión de scripts SQL** ordena, revisa, aplica y registra los cambios en las bases de datos; su núcleo son las **migraciones versionadas**.
- Tipos: **versionadas**, **repetibles** (código, vistas), **datos de referencia**, **operativas**, **diagnóstico**.
- Herramientas: **Flyway** (`flyway_schema_history`), **Liquibase** (`DATABASECHANGELOG`, rollback), **Sqitch** (dependencias, deploy/revert/verify).
- Principios: **inmutabilidad**, **orden**, **atomicidad** (PostgreSQL) o **reejecutabilidad** (Oracle), **compatibilidad**, **reversibilidad**, **registro**.
- Producción: **bloqueos** (`lock_timeout`, `ddl_lock_timeout`), operaciones **en línea**, **NOT VALID / NOVALIDATE**, **rellenos por lotes**, **expand/contract**.
- Control: **separación de usuarios**, **detección de desviaciones**, scripts operativos con **respaldo, verificación y registro**.

---

## 11. Referencias y documentación

- [Flyway — Documentación](https://documentation.red-gate.com/fd)
- [Liquibase — Documentación](https://docs.liquibase.com/)
- [Sqitch — Documentación](https://sqitch.org/docs/)
- [PostgreSQL — ALTER TABLE (notas sobre bloqueos y reescrituras)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — CREATE INDEX (Building Indexes Concurrently)](https://www.postgresql.org/docs/current/sql-createindex.html)
- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Oracle Database Development Guide — Edition-Based Redefinition](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)
- [Oracle Database Administrator's Guide — Redefining Tables Online](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Squawk — Linter for Postgres migrations](https://squawkhq.com/)
