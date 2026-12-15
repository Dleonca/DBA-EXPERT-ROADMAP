# Semana 54 · Día 2 — Automatización e infraestructura como código: psycopg

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** psycopg 3, el controlador de PostgreSQL para Python, aplicado a tareas DBA
> **Tecnologías:** psycopg 3.1/3.2 (algunas funciones dependen de la versión, se indica), `psycopg_pool`, libpq 14+ recomendada; PostgreSQL 12+ (servidores en soporte). Python 3.10+.

---

## 1. Introducción

### 1.1 Definición

**psycopg** es el controlador (adaptador) más usado para conectar Python con **PostgreSQL**. La versión actual, **psycopg 3** (paquete `psycopg`), es una reescritura de **psycopg2** que mantiene la interfaz DB-API 2.0 (S54D1) y añade: enlace de parámetros en el servidor, soporte asíncrono, `COPY` moderno, modo *pipeline*, fábricas de filas, preparación automática de sentencias y un pool de conexiones separado (`psycopg_pool`). Está construido sobre **libpq**, la biblioteca cliente oficial de PostgreSQL, por lo que hereda su forma de conectarse (cadenas de conexión, variables `PG*`, `.pgpass`, SSL).

### 1.2 Propósito

- Ejecutar consultas y comandos administrativos desde Python con **parámetros seguros** y **tipos reales**.
- Controlar **transacciones** con precisión.
- Cargar y extraer datos de forma eficiente (`COPY`).
- Recoger métricas e información de catálogo para comprobaciones, inventarios e informes (día 4).
- Integrar PostgreSQL en herramientas y API propias (día 5).

### 1.3 Importancia y contexto

Con psycopg, el DBA deja de analizar la salida de `psql` (semana 53) y trabaja con **filas tipadas**, **excepciones** con su código SQLSTATE y **control transaccional** explícito. Conocer psycopg2 sigue siendo útil porque abunda en código existente; esta lección se centra en psycopg 3 y señala las diferencias principales.

---

## 2. Fundamentos y conceptos

### 2.1 Instalación

| Variante | Instalación | Uso |
|---|---|---|
| **Binaria** | `pip install "psycopg[binary]"` | Incluye libpq precompilada; la más cómoda |
| **Pura Python** | `pip install psycopg` | Usa la libpq del sistema |
| **Compilada local** | `pip install "psycopg[c]"` | Compila la extensión C contra la libpq del sistema (máximo rendimiento, requiere compilador y cabeceras) |
| **Pool** | `pip install "psycopg[pool]"` (o `psycopg-pool`) | Pool de conexiones |

En producción se fija la versión exacta en `requirements.txt`.

### 2.2 Conexión

```python
import psycopg

conn = psycopg.connect("host=db01 port=5432 dbname=postgres user=dba_monitor application_name=check_lag connect_timeout=5")
# o con argumentos:
conn = psycopg.connect(host="db01", dbname="postgres", user="dba_monitor", application_name="check_lag")
```

| Fuente de parámetros | Comentario |
|---|---|
| Cadena `key=value` o URI `postgresql://...` | Formato libpq |
| Argumentos con nombre | Se combinan con la cadena |
| Variables de entorno `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGAPPNAME`, `PGSSLMODE`... | libpq las lee automáticamente |
| `~/.pgpass` / `PGPASSFILE` | Contraseña sin escribirla en el código |
| Varios hosts: `host=db01,db02 target_session_attrs=read-write` | libpq prueba los hosts y elige el primario (S50D1) |

### 2.3 Cursores y ejecución

```python
with conn.cursor() as cur:
    cur.execute("SELECT datname, pg_database_size(datname) FROM pg_database WHERE datallowconn")
    for datname, tam in cur:              # el cursor es iterable
        print(datname, tam)

# Atajo: conn.execute crea un cursor y ejecuta
filas = conn.execute("SELECT now()").fetchone()
```

### 2.4 Parámetros

```python
cur.execute("SELECT * FROM pg_stat_activity WHERE datname = %s AND state = %s", (db, "active"))
cur.execute("SELECT * FROM pg_stat_activity WHERE usename = %(usuario)s", {"usuario": u})
```

- Los valores **nunca** se concatenan en el SQL: se pasan separados.
- El marcador es siempre `%s` (o `%(nombre)s`), sea cual sea el tipo; `%t` y `%b` fuerzan el formato texto/binario.
- Los parámetros representan **valores**, no **identificadores** (nombres de tablas, columnas, esquemas). Para identificadores se usa el módulo `psycopg.sql`.

### 2.5 Composición segura de SQL: `psycopg.sql`

```python
from psycopg import sql

consulta = sql.SQL("ANALYZE {tabla}").format(tabla=sql.Identifier("ventas", "facturas"))
conn.execute(consulta)                           # ANALYZE "ventas"."facturas"

q = sql.SQL("SELECT {cols} FROM {t} WHERE id = %s").format(
    cols=sql.SQL(", ").join(map(sql.Identifier, ["id", "importe"])),
    t=sql.Identifier("facturas"),
)
```

| Clase | Uso |
|---|---|
| `sql.SQL` | Fragmento de SQL literal (constante del programa, nunca entrada externa) |
| `sql.Identifier` | Identificador entrecomillado correctamente |
| `sql.Literal` | Valor incrustado como literal (cuando no se pueden usar parámetros) |
| `sql.Placeholder` | Marcador `%s` / `%(nombre)s` generado |

### 2.6 Transacciones

| Modo | Comportamiento |
|---|---|
| **Por defecto** (`autocommit=False`) | La primera sentencia abre una transacción; hay que llamar a `commit()` o `rollback()` |
| **`autocommit=True`** | Cada sentencia se confirma sola; necesario para comandos que no pueden ejecutarse en una transacción (`VACUUM`, `CREATE DATABASE`, `CREATE INDEX CONCURRENTLY`, `ALTER SYSTEM`) |
| **Bloque `with conn.transaction():`** | Transacción explícita: confirma al salir sin error, revierte si hay excepción; anidado crea **SAVEPOINT** |
| **`with psycopg.connect(...) as conn:`** | Al salir: **confirma** si no hubo excepción, **revierte** si la hubo, y **cierra** la conexión (diferente de psycopg2, donde `with conn` no cerraba) |

Una conexión **sin autocommit** que solo lee y no confirma queda en estado *idle in transaction*: retiene instantáneas, impide la limpieza de vacuum y aparece en las comprobaciones de S39. Para herramientas de monitorización es preferible `autocommit=True`.

---

## 3. Arquitectura

### 3.1 Capas

```text
 Código Python (herramienta DBA)
        │  execute(), copy(), pipeline(), transaction()
        ▼
 psycopg  ── adaptación de tipos Python ⇄ PostgreSQL (texto/binario)
        │
        ▼
 libpq  ── protocolo de PostgreSQL, SSL, .pgpass, multi-host, cancelación
        │
        ▼
 Servidor PostgreSQL (o PgBouncer)
```

### 3.2 Adaptación de tipos

| PostgreSQL | Python |
|---|---|
| `integer`, `bigint` | `int` |
| `numeric` | `Decimal` |
| `real`, `double precision` | `float` |
| `text`, `varchar` | `str` |
| `boolean` | `bool` |
| `date`, `timestamp`, `timestamptz` | `date`, `datetime` (con zona en `timestamptz`, según la `TimeZone` de la sesión) |
| `interval` | `timedelta` |
| `json`, `jsonb` | `dict`/`list` (al escribir, envolver en `psycopg.types.json.Jsonb(...)`) |
| `bytea` | `bytes` |
| Arrays | `list` |
| `uuid` | `uuid.UUID` |
| `inet`/`cidr` | `ipaddress` |
| `pg_lsn` | `str` (tratar como texto; operar en SQL) |

Es posible registrar adaptadores personalizados.

### 3.3 Fábricas de filas (*row factories*)

```python
from psycopg.rows import dict_row, namedtuple_row, class_row

conn = psycopg.connect(dsn, row_factory=dict_row)
fila = conn.execute("SELECT pid, state FROM pg_stat_activity LIMIT 1").fetchone()
fila["state"]
```

`class_row(MiDataclass)` construye objetos de una clase propia, útil para tipar los resultados.

### 3.4 Pool de conexiones

```python
from psycopg_pool import ConnectionPool

pool = ConnectionPool("dbname=postgres application_name=api_dba", min_size=1, max_size=5, open=True)
with pool.connection() as conn:        # obtiene y devuelve la conexión
    conn.execute("SELECT 1")
pool.close()
```

- Indicado para procesos **de larga duración** (servicios, API del día 5) que ejecutan muchas consultas.
- Comprueba conexiones, reconecta, limita el tamaño y espera con tiempo máximo.
- Para un script que se ejecuta una vez, basta una conexión.
- En `psycopg_pool` recientes se recomienda abrir el pool explícitamente (`open=True` o usarlo como gestor de contexto).

---

## 4. Funcionamiento interno

### 4.1 Enlace de parámetros en el servidor

psycopg 3 envía, por defecto, el **SQL y los valores por separado** (protocolo extendido de PostgreSQL), en lugar de incrustarlos en el texto como hacía psycopg2. Consecuencias:

| Efecto | Detalle |
|---|---|
| Mayor seguridad y eficiencia | El servidor nunca interpreta los valores como SQL |
| **No se pueden usar parámetros en sentencias que no los admiten** | `SET statement_timeout = %s`, la mayoría de DDL (`CREATE TABLE ... DEFAULT %s`), `NOTIFY canal, %s` → usar funciones (`SELECT set_config('statement_timeout', %s, false)`, `SELECT pg_notify(%s, %s)`), `sql.Literal` o `psycopg.ClientCursor` (enlace en el cliente, como psycopg2) |
| Una sola sentencia por `execute` con parámetros | Varias sentencias separadas por `;` solo sin parámetros |

### 4.2 Preparación automática de sentencias

- Una consulta ejecutada más de `prepare_threshold` veces (5 por defecto) en la misma conexión se **prepara** en el servidor, evitando reanalizarla.
- Con **PgBouncer en modo transacción**, las sentencias preparadas solo funcionan si PgBouncer las soporta (1.21+ con `max_prepared_statements`); en caso contrario, desactivar con `prepare_threshold=None` (S50D3).

### 4.3 Cursores del lado del servidor

```python
with conn.cursor(name="exportar_eventos") as cur:      # cursor con nombre → DECLARE en el servidor
    cur.itersize = 10_000
    cur.execute("SELECT * FROM auditoria.eventos WHERE fecha >= %s", (desde,))
    for fila in cur:
        procesar(fila)
```

- Un cursor **normal** trae **todo** el resultado a la memoria del cliente al ejecutar.
- Un cursor **con nombre** lo recorre por bloques: imprescindible para resultados grandes.
- Requiere una transacción abierta (salvo cursores `WITH HOLD`).

### 4.4 COPY

```python
with conn.cursor() as cur:
    with cur.copy("COPY staging.inventario (host, db, tamano) FROM STDIN") as copy:
        for fila in filas:
            copy.write_row(fila)

    with cur.copy("COPY (SELECT * FROM pg_stat_statements) TO STDOUT") as copy:
        for fila in copy.rows():
            ...
```

`COPY` es la forma más rápida de cargar o extraer volúmenes grandes; psycopg 3 adapta las filas automáticamente (o permite escribir bloques en bruto con `copy.write()`).

### 4.5 Modo pipeline

Con libpq 14+, `conn.pipeline()` envía varias sentencias sin esperar la respuesta de cada una, reduciendo el efecto de la latencia de red. `executemany()` lo usa automáticamente en las versiones que lo soportan (3.1+). Útil para muchas inserciones o actualizaciones pequeñas contra servidores lejanos.

### 4.6 Cancelación y tiempos máximos

| Mecanismo | Uso |
|---|---|
| `connect_timeout` | Tiempo máximo para establecer la conexión |
| `options="-c statement_timeout=30s"` en la conexión | Tiempo máximo de cada sentencia en esa sesión |
| `lock_timeout`, `idle_in_transaction_session_timeout` | Igual, para esperas de bloqueos y transacciones abandonadas |
| `conn.cancel()` / `conn.cancel_safe()` (3.2+) | Cancela la consulta en curso desde otro hilo |

Las herramientas administrativas deben fijar **siempre** tiempos máximos para no quedarse bloqueadas (ni bloquear a otros) en un servidor con problemas.

---

## 5. Conceptos técnicos importantes

### 5.1 Excepciones

| Clase | Cuándo |
|---|---|
| `psycopg.OperationalError` | Problemas de conexión, servidor caído, cancelaciones |
| `psycopg.errors.UniqueViolation`, `ForeignKeyViolation`... (subclases de `IntegrityError`) | Violaciones de restricciones |
| `psycopg.errors.QueryCanceled` | `statement_timeout` o cancelación |
| `psycopg.errors.LockNotAvailable` | `lock_timeout` / `NOWAIT` |
| `psycopg.errors.SerializationFailure`, `DeadlockDetected` | Errores **reintentables** (S53D3) |
| `psycopg.errors.InsufficientPrivilege` | Permisos |
| `psycopg.ProgrammingError` | Errores de uso (SQL incorrecto, parámetros) |

Toda excepción de servidor expone `e.sqlstate` (código de 5 caracteres) y `e.diag` (mensaje primario, detalle, sugerencia, posición, esquema, tabla...).

Tras un error, la transacción queda **abortada**: es necesario `rollback()` antes de seguir usando la conexión (o usar bloques `transaction()` / savepoints, que lo gestionan).

### 5.2 Mensajes del servidor (NOTICE)

Los avisos (`RAISE NOTICE`, mensajes de `VACUUM VERBOSE`) se capturan con un manejador:

```python
conn.add_notice_handler(lambda diag: log.info("servidor: %s", diag.message_primary))
```

### 5.3 LISTEN/NOTIFY

```python
conn = psycopg.connect(dsn, autocommit=True)
conn.execute("LISTEN eventos_dba")
for notif in conn.notifies():          # bloquea esperando notificaciones
    procesar(notif.channel, notif.payload)
```

Útil para herramientas que reaccionan a eventos generados en la base de datos.

### 5.4 Información de la conexión

`conn.info` expone: `server_version` (por ejemplo `170002`), `backend_pid`, `transaction_status`, `parameter_status("TimeZone")`, `host`, `port`, `dbname`. Útil para registrar con qué servidor se trabaja y adaptar consultas a la versión (vistas y columnas cambian entre versiones de PostgreSQL).

### 5.5 Diferencias principales con psycopg2

| Aspecto | psycopg2 | psycopg 3 |
|---|---|---|
| Paquete / importación | `psycopg2` | `psycopg` |
| Enlace de parámetros | Cliente (incrustados en el SQL) | Servidor por defecto (`ClientCursor` disponible) |
| `with conn:` | Transacción, **no** cierra | Transacción **y** cierre |
| `COPY` | `copy_expert`, `copy_from` | `cursor.copy()` con adaptación de filas |
| Asíncrono | Limitado | `AsyncConnection`, `AsyncCursor` nativos |
| Pool | `psycopg2.pool` básico | `psycopg_pool` completo (también asíncrono) |
| Fábricas de filas | `cursor_factory` (`RealDictCursor`) | `row_factory` (`dict_row`, `class_row`) |
| Pipeline / preparación automática | No | Sí |

---

## 6. Ejemplos ilustrativos

### 6.1 Módulo de acceso a PostgreSQL para las herramientas DBA

```python
# src/dbatools/pg.py
from __future__ import annotations
import logging
from contextlib import contextmanager
from typing import Iterator

import psycopg
from psycopg.rows import dict_row

log = logging.getLogger(__name__)

@contextmanager
def conectar(conninfo: str, app: str, solo_lectura: bool = True,
             timeout_s: int = 30) -> Iterator[psycopg.Connection]:
    """Conexión con application_name, tiempos máximos y autocommit para lectura."""
    opciones = f"-c statement_timeout={timeout_s}s -c lock_timeout=5s"
    if solo_lectura:
        opciones += " -c default_transaction_read_only=on"
    with psycopg.connect(conninfo, application_name=app, connect_timeout=5,
                         options=opciones, autocommit=solo_lectura,
                         row_factory=dict_row) as conn:
        log.debug("conectado a %s:%s (PG %s, pid %s)", conn.info.host, conn.info.port,
                  conn.info.server_version, conn.info.backend_pid)
        yield conn
```

**Qué representa:** un punto único de conexión que garantiza que todas las herramientas se identifican (`application_name`), tienen tiempos máximos y, si solo leen, no pueden modificar datos ni dejar transacciones abiertas.

### 6.2 Comprobación de retraso de réplicas

```python
from .pg import conectar

SQL_LAG = """
SELECT application_name, client_addr, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes,
       replay_lag
FROM   pg_stat_replication
"""

def comprobar_lag(conninfo: str, max_bytes: int) -> list[dict]:
    with conectar(conninfo, app="check_lag") as conn:
        if conn.execute("SELECT pg_is_in_recovery() AS r").fetchone()["r"]:
            raise RuntimeError("El nodo no es primario")
        problemas = []
        for r in conn.execute(SQL_LAG):
            if r["lag_bytes"] is None or r["lag_bytes"] > max_bytes or r["state"] != "streaming":
                problemas.append(r)
        return problemas
```

**Qué representa:** las filas llegan como diccionarios con tipos reales (`lag_bytes` como `Decimal`, `replay_lag` como `timedelta`), sin analizar texto; la lógica decide a partir de ellos (S44D5).

### 6.3 Mantenimiento con identificadores seguros y autocommit

```python
from psycopg import sql

def vacuum_tablas(conninfo: str, tablas: list[tuple[str, str]]) -> None:
    with conectar(conninfo, app="vacuum_selectivo", solo_lectura=False, timeout_s=3600) as conn:
        conn.autocommit = True                                    # VACUUM no admite transacción
        for esquema, tabla in tablas:
            q = sql.SQL("VACUUM (ANALYZE, VERBOSE) {}").format(sql.Identifier(esquema, tabla))
            log.info("Ejecutando %s", q.as_string(conn))
            conn.execute(q)
```

**Qué representa:** los nombres de tabla (procedentes, por ejemplo, de una consulta de tablas con muchas tuplas muertas) se insertan como **identificadores** entrecomillados, nunca concatenados; `VACUUM` exige autocommit.

### 6.4 Transacción con savepoints y reintento

```python
import time
import psycopg
from psycopg import errors

def mover_lote(conn: psycopg.Connection, desde, hasta, intentos: int = 3) -> int:
    for n in range(1, intentos + 1):
        try:
            with conn.transaction():
                cur = conn.execute(
                    "WITH m AS (DELETE FROM eventos WHERE fecha >= %s AND fecha < %s RETURNING *) "
                    "INSERT INTO eventos_historico SELECT * FROM m", (desde, hasta))
                return cur.rowcount
        except (errors.SerializationFailure, errors.DeadlockDetected) as e:
            log.warning("intento=%d sqlstate=%s %s", n, e.sqlstate, e.diag.message_primary)
            time.sleep(2 ** n)
    raise RuntimeError("No se pudo mover el lote tras varios intentos")
```

**Qué representa:** la transacción es atómica (borrar e insertar a la vez) y se revierte sola ante una excepción; solo los errores reintentables provocan un nuevo intento (S53D3).

### 6.5 Carga de inventario con COPY

```python
def cargar_inventario(conn, filas: list[tuple[str, str, int]]) -> None:
    with conn.transaction():
        conn.execute("TRUNCATE staging.inventario")
        with conn.cursor().copy("COPY staging.inventario (host, db, tamano_bytes) FROM STDIN") as cp:
            for f in filas:
                cp.write_row(f)
        conn.execute("""
            INSERT INTO dba.inventario AS i (host, db, tamano_bytes, actualizado)
            SELECT host, db, tamano_bytes, now() FROM staging.inventario
            ON CONFLICT (host, db) DO UPDATE SET tamano_bytes = EXCLUDED.tamano_bytes,
                                                 actualizado  = EXCLUDED.actualizado""")
```

**Qué representa:** carga masiva rápida en una tabla intermedia y fusión transaccional en la tabla definitiva del repositorio DBA.

### 6.6 Versión asíncrona: muchas instancias a la vez

```python
import asyncio
import psycopg

async def version(dsn: str) -> tuple[str, str]:
    try:
        async with await psycopg.AsyncConnection.connect(dsn, connect_timeout=5, autocommit=True) as conn:
            cur = await conn.execute("SELECT current_setting('server_version')")
            return dsn, (await cur.fetchone())[0]
    except psycopg.OperationalError as e:
        return dsn, f"ERROR: {e}"

async def main(dsns: list[str]) -> None:
    sem = asyncio.Semaphore(20)
    async def limitado(d):
        async with sem:
            return await version(d)
    for dsn, v in await asyncio.gather(*(limitado(d) for d in dsns)):
        print(dsn, v)
```

**Qué representa:** la interfaz asíncrona de psycopg 3 permite consultar cientos de instancias con concurrencia limitada (20) en un solo proceso.

---

## 7. Comparación con Oracle (python-oracledb, día 3)

| Aspecto | psycopg 3 | python-oracledb |
|---|---|---|
| Biblioteca cliente | libpq (incluida en `[binary]`) | Ninguna en modo Thin; Oracle Client en Thick |
| Marcador de parámetros | `%s`, `%(n)s` | `:1`, `:n` |
| Identificadores seguros | `psycopg.sql.Identifier` | Validación + `DBMS_ASSERT` / lista blanca |
| Autocommit por defecto | No | No |
| Resultados grandes | Cursor con nombre | `arraysize` / `prefetchrows` (cursor recorre por bloques) |
| Carga masiva | `COPY` | `executemany` con array binding, direct path load (versiones recientes) |
| Pool | `psycopg_pool` | `oracledb.create_pool` (y DRCP en servidor) |
| Asíncrono | `AsyncConnection` | `connect_async` (modo Thin, 2.0+) |
| Códigos de error | `e.sqlstate` (SQLSTATE) | `e.args[0].code` (ORA-nnnnn) |

---

## 8. Enfoque profesional DBA

- **Centralizar las conexiones** en un módulo con `application_name`, tiempos máximos y modo solo lectura cuando corresponda.
- **Usar parámetros** para valores y **`psycopg.sql`** para identificadores; nunca concatenar.
- **Gestionar transacciones explícitamente**; `autocommit` para monitorización y comandos que no admiten transacción.
- **Tratar excepciones por tipo y SQLSTATE**; reintentar solo los errores reintentables.
- **Usar cursores con nombre** para resultados grandes y **`COPY`** para volúmenes.
- **Tener en cuenta PgBouncer** (preparación automática) y el **enlace en el servidor** (sentencias que no aceptan parámetros).
- **Adaptar consultas a la versión** del servidor (`conn.info.server_version`).
- **Usar un usuario con privilegios mínimos** (por ejemplo, roles `pg_monitor`, `pg_read_all_stats`) para herramientas de monitorización.

---

## 9. Consideraciones técnicas

- **`with psycopg.connect()`** cierra la conexión al salir (cambio respecto a psycopg2).
- **El enlace en el servidor** impide parámetros en `SET`, DDL y `NOTIFY`.
- **Conexiones sin autocommit** que solo leen quedan *idle in transaction*.
- **La preparación automática** puede fallar con PgBouncer en modo transacción antiguo.
- **Cursores normales** cargan todo el resultado en memoria.
- **`timestamptz`** se devuelve según la `TimeZone` de la sesión.
- **Las conexiones no deben compartirse entre hilos** para uso concurrente; usar un pool.
- **Las vistas de sistema** cambian entre versiones de PostgreSQL.

---

## 10. Resumen conceptual

- **psycopg 3** es el controlador moderno de PostgreSQL para Python, basado en **libpq** y compatible con **DB-API 2.0**.
- **Parámetros** (`%s`) para valores, **`psycopg.sql`** para identificadores.
- **Transacciones**: sin autocommit por defecto; `with conn.transaction()` (con savepoints anidados); `autocommit` para monitorización y `VACUUM`/DDL concurrente; `with connect()` confirma/revierte y cierra.
- Funciones avanzadas: **enlace en el servidor**, **preparación automática**, **cursores con nombre**, **COPY**, **pipeline**, **fábricas de filas**, **pool**, **asíncrono**, **LISTEN/NOTIFY**.
- Errores con **SQLSTATE** y **`diag`**; tiempos máximos y cancelación.
- Buenas prácticas DBA: módulo de conexión centralizado, `application_name`, solo lectura, privilegios mínimos, compatibilidad con PgBouncer y con la versión del servidor.

---

## 11. Referencias y documentación

- [Psycopg 3 — Documentación](https://www.psycopg.org/psycopg3/docs/)
- [Psycopg 3 — Differences from psycopg2](https://www.psycopg.org/psycopg3/docs/basic/from_pg2.html)
- [Psycopg 3 — Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [Psycopg 3 — Using COPY TO and COPY FROM](https://www.psycopg.org/psycopg3/docs/basic/copy.html)
- [Psycopg 3 — psycopg.sql (SQL string composition)](https://www.psycopg.org/psycopg3/docs/api/sql.html)
- [Psycopg 3 — Connection pools](https://www.psycopg.org/psycopg3/docs/advanced/pool.html)
- [PostgreSQL — libpq Connection Strings](https://www.postgresql.org/docs/current/libpq-connect.html)
- [PostgreSQL — Appendix A. Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [PostgreSQL — Predefined Roles (pg_monitor)](https://www.postgresql.org/docs/current/predefined-roles.html)
