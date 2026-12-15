# Semana 54 · Día 3 — Automatización e infraestructura como código: python-oracledb

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** python-oracledb, el controlador de Oracle Database para Python, aplicado a tareas DBA
> **Tecnologías:** python-oracledb 2.x/3.x (algunas funciones dependen de la versión, se indica); Oracle Database 19c y 23ai (el modo Thin requiere Oracle Database 12.1 o superior). Python 3.9+ según la versión del controlador.

---

## 1. Introducción

### 1.1 Definición

**python-oracledb** (paquete `oracledb`) es el controlador oficial de Oracle para conectar Python con **Oracle Database**. Es el **sucesor de cx_Oracle** (renombrado y renovado en 2022, versión 1.0) y cumple la interfaz DB-API 2.0 (S54D1). Su característica principal son los dos modos de funcionamiento:

- **Thin** (por defecto): implementado íntegramente en Python, se conecta directamente a la base de datos **sin necesidad de bibliotecas cliente de Oracle** (Instant Client).
- **Thick**: usa las bibliotecas de **Oracle Client** (Instant Client o un `ORACLE_HOME`), con un conjunto de funciones adicional.

### 1.2 Propósito

- Ejecutar consultas, PL/SQL y comandos administrativos desde Python con **variables bind** y tipos reales.
- Recoger información del diccionario y de las vistas dinámicas (`DBA_*`, `V$*`) para comprobaciones, inventarios e informes (día 4).
- Invocar paquetes administrativos (`DBMS_STATS`, `DBMS_SCHEDULER`, `DBMS_SPACE`...) desde herramientas propias.
- Integrar Oracle en API y servicios (día 5).

### 1.3 Importancia y contexto

Para el DBA de Oracle, python-oracledb sustituye a muchos scripts de `sqlplus` (semana 53) cuando se necesita lógica, estructuras de datos o integración. El modo Thin simplifica enormemente el despliegue (un `pip install` en cualquier servidor o contenedor, sin instalar el cliente de Oracle). Esta lección es el equivalente para Oracle de lo visto con psycopg (día 2), y conviene leerlas en paralelo.

---

## 2. Fundamentos y conceptos

### 2.1 Instalación y modos

```bash
/opt/dba/venv/bin/pip install oracledb
```

| Aspecto | Thin | Thick |
|---|---|---|
| Bibliotecas cliente | No necesarias | Oracle Client (Instant Client 11.2+ según versión del controlador) |
| Activación | Por defecto | `oracledb.init_oracle_client(...)` **antes** de la primera conexión |
| Versiones de base de datos | 12.1+ | Las que admita la versión del cliente |
| Archivos de red (`tnsnames.ora`, `sqlnet.ora`) | Lee `tnsnames.ora` (con `config_dir` o `TNS_ADMIN`); `sqlnet.ora` no se usa en general | Uso completo como cualquier cliente Oracle |
| Autenticación externa (SO `/`, wallet SEPS) | Limitada / no disponible según versión | Sí |
| Funciones avanzadas | La mayoría (pool, DRCP, SSL/mTLS con wallet, asíncrono, Data Guard/RAC básico) | Todas las del cliente de Oracle (incluidas algunas aún no disponibles en Thin) |

La lista de diferencias entre modos se reduce con cada versión del controlador: **consultar la tabla de compatibilidad** de la versión instalada antes de decidir.

### 2.2 Conexión

```python
import oracledb

conn = oracledb.connect(user="dba_mon", password=pw, dsn="dbora01.example.com:1521/orcl_ro")
```

| Forma del `dsn` | Ejemplo |
|---|---|
| **Easy Connect** | `host:puerto/servicio` |
| **Easy Connect Plus** | `tcps://host:2484/servicio?wallet_location=/opt/dba/wallet&retry_count=3` |
| **Alias de `tnsnames.ora`** | `ORCL_RO` (con `config_dir="/opt/oracle/network/admin"` o `TNS_ADMIN`) |
| **Descriptor completo** | `(DESCRIPTION=(ADDRESS_LIST=...)(CONNECT_DATA=(SERVICE_NAME=...)))` |

**Conectar a un servicio**, no a un SID, y preferir servicios con rol (S49D5, S48): por ejemplo un servicio solo activo en la primaria o en la standby de lectura.

Conexiones administrativas: `mode=oracledb.AUTH_MODE_SYSDBA` (o `SYSOPER`, `SYSBACKUP`, `SYSDG`...). Para herramientas de monitorización se usa un **usuario con privilegios mínimos** (por ejemplo `SELECT_CATALOG_ROLE` o privilegios concretos sobre vistas), no `SYS`.

### 2.3 Credenciales

| Opción | Modo |
|---|---|
| Contraseña obtenida de un gestor de secretos / variable de entorno inyectada | Thin y Thick |
| **Wallet** con Secure External Password Store (`user` y `password` vacíos, `dsn` = alias del wallet) | Thick (`externalauth=True`) |
| Autenticación del sistema operativo (`/` como SYSDBA local) | Thick |
| Tokens (OCI IAM, Azure AD/Entra ID) | Ambos (según versión) |
| **Nunca** | Contraseñas en el código o en el repositorio |

### 2.4 Variables bind

```python
cur.execute("SELECT segment_name, bytes FROM dba_segments WHERE owner = :propietario AND bytes > :minimo",
            propietario="VENTAS", minimo=10 * 1024**3)
cur.execute("SELECT * FROM dba_users WHERE username = :1", ["HR"])
```

- Las **variables bind** separan los valores del SQL: seguridad (sin inyección) y **rendimiento** (el SQL se comparte en la *shared pool* en lugar de generar un *hard parse* por cada valor literal, S39).
- Igual que en PostgreSQL, las binds son para **valores**, no para identificadores. Los nombres de objetos deben **validarse** (lista blanca obtenida del diccionario, expresiones regulares estrictas o `DBMS_ASSERT.SIMPLE_SQL_NAME`/`ENQUOTE_NAME`) antes de incluirse en el texto SQL.

### 2.5 Transacciones

| Aspecto | Comportamiento |
|---|---|
| Por defecto | Sin autocommit: las DML quedan pendientes hasta `conn.commit()` |
| `conn.autocommit = True` | Cada sentencia se confirma |
| DDL | Oracle realiza un **commit implícito** antes y después de cada DDL (diferencia importante con PostgreSQL, donde la DDL es transaccional) |
| `with oracledb.connect(...) as conn:` | Al salir, **cierra** la conexión; lo no confirmado se **revierte** (no hay commit automático) |
| Savepoints | Mediante SQL (`SAVEPOINT x` / `ROLLBACK TO x`) |

---

## 3. Arquitectura

### 3.1 Capas

```text
 Código Python
      │ execute(), executemany(), callproc(), callfunc(), var()
      ▼
 python-oracledb
      ├── Modo Thin: protocolo Oracle Net (TNS) implementado en Python ───┐
      └── Modo Thick: Oracle Client (OCI) ─────────────────────────────────┤
                                                                           ▼
                                      Listener → servicio → instancia (RAC / Data Guard)
```

### 3.2 Adaptación de tipos

| Oracle | Python (por defecto) |
|---|---|
| `NUMBER` entero | `int` |
| `NUMBER` con decimales | `float` (con `oracledb.defaults.fetch_decimals = True` → `Decimal`) |
| `VARCHAR2`, `CHAR` | `str` |
| `DATE`, `TIMESTAMP` | `datetime` (sin zona) |
| `TIMESTAMP WITH TIME ZONE` | `datetime` (comportamiento según versión/modo; verificar) |
| `INTERVAL DAY TO SECOND` | `timedelta` |
| `CLOB`, `BLOB` | Objetos LOB (con `oracledb.defaults.fetch_lobs = False` → `str`/`bytes` directamente, adecuado para tamaños moderados) |
| `RAW` | `bytes` |
| `BOOLEAN` (23ai, también en PL/SQL) | `bool` |
| `JSON` (21c+) | `dict`/`list` |
| `VECTOR` (23ai) | `array.array` (versiones recientes del controlador) |
| `NULL` | `None` |

### 3.3 Pool de conexiones

```python
pool = oracledb.create_pool(user="api_dba", password=pw, dsn="dbora01/orcl_ro",
                            min=1, max=5, increment=1)
with pool.acquire() as conn:
    ...
```

| Elemento | Descripción |
|---|---|
| Pool en el cliente | Reutiliza conexiones; tamaño mínimo/máximo; comprobación de conexiones (`ping_interval`) |
| **DRCP** (*Database Resident Connection Pooling*) | Pool en el **servidor** (`dsn=".../servicio:pooled"`, `cclass`, `purity`), útil con muchos procesos cliente |
| Uso | Servicios y API de larga duración (día 5); para un script puntual basta una conexión |

---

## 4. Funcionamiento interno

### 4.1 Obtención de filas: `arraysize` y `prefetchrows`

- El cursor trae las filas del servidor en **bloques** de `cursor.arraysize` filas (100 por defecto); `prefetchrows` controla cuántas llegan en la primera ida y vuelta.
- Aumentar `arraysize` (por ejemplo 1000–5000) reduce las idas y vueltas al extraer muchas filas; consume más memoria por bloque.
- Iterar sobre el cursor (`for fila in cur`) procesa los bloques sin cargar todo el resultado; `fetchall()` lo carga entero.

### 4.2 Operaciones masivas: `executemany`

```python
cur.executemany("INSERT INTO dba_inv.segmentos (owner, nombre, bytes) VALUES (:1, :2, :3)",
                filas, batcherrors=True)
for err in cur.getbatcherrors():
    log.error("fila %s: %s", err.offset, err.message)
conn.commit()
```

- **Array binding**: un único viaje de red para muchas filas, órdenes de magnitud más rápido que ejecutar fila a fila.
- `batcherrors=True` permite que las filas válidas se procesen y se informe de las erróneas.
- Versiones recientes ofrecen además carga directa (*direct path load*) para volúmenes muy grandes.

### 4.3 PL/SQL: procedimientos, funciones y variables de salida

```python
cur.callproc("dbms_stats.gather_table_stats", keyword_parameters={"ownname": "VENTAS", "tabname": "FACTURAS", "degree": 4})

usado = cur.callfunc("dbms_utility.get_time", int)

libre = cur.var(int)
cur.execute("BEGIN :libre := mi_paquete.espacio_libre_mb(:ts); END;", libre=libre, ts="USERS")
libre.getvalue()
```

### 4.4 Mensajes de `DBMS_OUTPUT`

```python
cur.callproc("dbms_output.enable", [None])          # sin límite
cur.execute("BEGIN mi_paquete.diagnostico; END;")
linea, estado = cur.var(str), cur.var(int)
while True:
    cur.callproc("dbms_output.get_line", (linea, estado))
    if estado.getvalue() != 0:
        break
    log.info("plsql: %s", linea.getvalue())
```

### 4.5 Tiempos máximos e instrumentación

| Atributo | Uso |
|---|---|
| `conn.call_timeout` (milisegundos) | Tiempo máximo de cada llamada al servidor; al vencer, la operación se interrumpe con error |
| `tcp_connect_timeout` / parámetros de Easy Connect | Tiempo máximo para conectar |
| `conn.module`, `conn.action`, `conn.client_identifier`, `conn.clientinfo` | **Trazabilidad de extremo a extremo**: visibles en `V$SESSION`, ASH, AWR, auditoría (equivalente a `application_name` en PostgreSQL, S53D4) |
| `conn.dbop` | Operación de base de datos para monitorización (*Real-Time Database Operations*, requiere licencia de Tuning Pack) |

### 4.6 Caché de sentencias

El controlador mantiene una **caché de sentencias** por conexión (`stmtcachesize`, 20 por defecto): las sentencias repetidas reutilizan el cursor ya analizado, reduciendo el *parse* en el servidor. Combinado con variables bind, minimiza la carga en la shared pool.

---

## 5. Conceptos técnicos importantes

### 5.1 Excepciones

```python
try:
    cur.execute("SELECT * FROM tabla_inexistente")
except oracledb.DatabaseError as e:
    (error,) = e.args
    log.error("código=%s completo=%s mensaje=%s", error.code, error.full_code, error.message)
```

| Clase | Ejemplos |
|---|---|
| `oracledb.DatabaseError` (base) | Cualquier error de la base de datos |
| `oracledb.IntegrityError` | ORA-00001 (clave única), ORA-02291 (clave ajena) |
| `oracledb.OperationalError` | Conexión, red, tiempos máximos |
| `oracledb.ProgrammingError` | ORA-00942 (tabla no existe), ORA-00904 (columna no válida), uso incorrecto |
| `oracledb.InterfaceError` | Errores del propio controlador (`DPY-nnnn`) |

Los errores del controlador tienen prefijo **`DPY-`** (por ejemplo, conexión cerrada); los del servidor, **`ORA-`**. `error.isrecoverable` indica si el error es recuperable (relevante con Application Continuity / Transaction Guard).

**Errores reintentables** típicos: ORA-00060 (deadlock), ORA-08177 (serialización), errores de red/servicio no disponible durante un switchover (ORA-12514, ORA-12541...), con reintento acotado y reconexión.

### 5.2 Conexión en entornos de alta disponibilidad

- Usar **servicios** gestionados por Clusterware/Data Guard Broker, que solo se ejecutan en el rol adecuado (S48, S49D5).
- Descriptores con varias direcciones y reintentos (`retry_count`, `retry_delay`, `ADDRESS_LIST` con `FAILOVER=ON`) permiten reconectar tras un switchover.
- FAN, Application Continuity y Transaction Guard dependen del modo y de la versión del controlador: verificar en la documentación antes de diseñar sobre ellos.

### 5.3 Modo Thin y cliente de Oracle: cuándo elegir cada uno

| Situación | Modo |
|---|---|
| Herramientas de monitorización, inventario, informes, API | **Thin** (despliegue sencillo, contenedores) |
| Necesidad de autenticación del SO o wallet SEPS | Thick |
| Funciones avanzadas no disponibles aún en Thin | Thick |
| Herramientas que ya conviven con un `ORACLE_HOME` en el servidor | Cualquiera |

### 5.4 Compatibilidad con cx_Oracle

El código de cx_Oracle funciona en general con python-oracledb en modo Thick (y en gran parte en Thin) cambiando la importación (`import oracledb as cx_Oracle` como transición). Diferencias principales: `connect()` usa argumentos con nombre, el modo Thin es el predeterminado y algunos comportamientos y nombres se modernizaron. Conviene migrar y probar.

---

## 6. Ejemplos ilustrativos

### 6.1 Módulo de acceso a Oracle para las herramientas DBA

```python
# src/dbatools/ora.py
from __future__ import annotations
import logging
import os
from contextlib import contextmanager
from typing import Iterator

import oracledb

log = logging.getLogger(__name__)
oracledb.defaults.fetch_lobs = False
oracledb.defaults.fetch_decimals = True

@contextmanager
def conectar(dsn: str, usuario: str, modulo: str, accion: str = "",
             timeout_ms: int = 60_000) -> Iterator[oracledb.Connection]:
    clave = os.environ["DBA_ORA_PASSWORD"]          # inyectada por el planificador / gestor de secretos
    with oracledb.connect(user=usuario, password=clave, dsn=dsn) as conn:
        conn.call_timeout = timeout_ms
        conn.module, conn.action = modulo, accion
        log.debug("conectado a %s (Oracle %s, modo %s)", dsn, conn.version,
                  "thin" if conn.thin else "thick")
        yield conn
```

```python
def filas_dict(cur: oracledb.Cursor):
    """Convierte las filas del cursor en diccionarios con los nombres de columna en minúsculas."""
    cols = [d[0].lower() for d in cur.description]
    cur.rowfactory = lambda *fila: dict(zip(cols, fila))
    return cur
```

**Qué representa:** punto único de conexión con instrumentación (`module`/`action` visibles en `V$SESSION` y ASH), tiempo máximo por llamada y tipos predecibles (`Decimal`, LOB como texto). El `rowfactory` permite trabajar con diccionarios, como con `dict_row` en psycopg.

### 6.2 Comprobación de espacio de tablespaces

```python
SQL_TS = """
SELECT tablespace_name,
       ROUND(used_space * ts.block_size / 1024 / 1024 / 1024, 1) AS usado_gb,
       ROUND(tablespace_size * ts.block_size / 1024 / 1024 / 1024, 1) AS max_gb,
       ROUND(used_percent, 1) AS pct
FROM   dba_tablespace_usage_metrics m
JOIN   dba_tablespaces ts USING (tablespace_name)
WHERE  used_percent > :umbral
ORDER  BY used_percent DESC
"""

def tablespaces_llenos(dsn: str, umbral: float = 85.0) -> list[dict]:
    with conectar(dsn, "dba_mon", modulo="check_ts") as conn:
        cur = filas_dict(conn.cursor())
        cur.execute(SQL_TS, umbral=umbral)
        return cur.fetchall()
```

**Qué representa:** el umbral se pasa como variable bind; `DBA_TABLESPACE_USAGE_METRICS` tiene en cuenta el autoextend (el tamaño máximo), por lo que mide el riesgo real de llenado.

### 6.3 Rol de la base de datos y estado de Data Guard

```python
def estado_dg(conn) -> dict:
    cur = filas_dict(conn.cursor())
    cur.execute("""SELECT database_role, open_mode, protection_mode, switchover_status,
                          force_logging, flashback_on
                   FROM v$database""")
    estado = cur.fetchone()
    if estado["database_role"] != "PRIMARY":
        cur.execute("SELECT name, value FROM v$dataguard_stats WHERE name IN ('transport lag', 'apply lag')")
        estado["lags"] = {r["name"]: r["value"] for r in cur}
    return estado
```

**Qué representa:** la herramienta adapta lo que comprueba al rol de la base de datos (S47–S48); los valores de lag de `V$DATAGUARD_STATS` llegan como texto con formato de intervalo (`+00 00:00:05`) y deben interpretarse.

### 6.4 Validación de identificadores antes de construir SQL

```python
import re

PATRON = re.compile(r"^[A-Z][A-Z0-9_$#]{0,127}$")

def recopilar_estadisticas(conn, propietario: str, tablas: list[str]) -> None:
    cur = conn.cursor()
    cur.execute("SELECT table_name FROM dba_tables WHERE owner = :o", o=propietario)
    existentes = {r[0] for r in cur}
    for t in tablas:
        if not PATRON.match(t) or t not in existentes:
            raise ValueError(f"Tabla no válida o inexistente: {t!r}")
        conn.action = f"stats {propietario}.{t}"
        cur.callproc("dbms_stats.gather_table_stats",
                     keyword_parameters={"ownname": propietario, "tabname": t, "cascade": True})
```

**Qué representa:** en este caso no se construye SQL dinámico (los nombres viajan como **parámetros** de `DBMS_STATS`), pero se validan contra el diccionario para fallar pronto y con un mensaje claro; `action` refleja en todo momento qué tabla se está procesando.

### 6.5 Historial de backups RMAN

```python
SQL_RMAN = """
SELECT session_key, input_type, status,
       start_time, end_time,
       ROUND(output_bytes / 1024 / 1024 / 1024, 1) AS salida_gb,
       elapsed_seconds
FROM   v$rman_backup_job_details
WHERE  start_time > SYSDATE - :dias
ORDER  BY start_time DESC
"""

def backups_recientes(conn, dias: int = 7) -> list[dict]:
    cur = filas_dict(conn.cursor())
    cur.arraysize = 500
    cur.execute(SQL_RMAN, dias=dias)
    return cur.fetchall()
```

**Qué representa:** la información de los trabajos de RMAN (S42) disponible para informes y comprobaciones: estado (`COMPLETED`, `FAILED`, `COMPLETED WITH WARNINGS`...), duración y volumen.

### 6.6 Modo Thick cuando es necesario

```python
import oracledb

# Debe llamarse una sola vez, antes de cualquier conexión
oracledb.init_oracle_client(config_dir="/opt/oracle/network/admin")   # en Linux, las bibliotecas
                                                                      # se localizan vía LD_LIBRARY_PATH/ldconfig
conn = oracledb.connect(dsn="ORCL_DBA", externalauth=True)           # credenciales del wallet SEPS
```

**Qué representa:** activación del modo Thick para usar el wallet de contraseñas (Secure External Password Store) sin manejar la contraseña en Python. La disponibilidad de funciones en cada modo debe comprobarse en la versión concreta del controlador.

---

## 7. Comparación con PostgreSQL (psycopg, día 2)

| Aspecto | python-oracledb | psycopg 3 |
|---|---|---|
| Dependencia cliente | Ninguna (Thin) / Oracle Client (Thick) | libpq (incluida en `[binary]`) |
| Marcador | `:nombre`, `:1` | `%(nombre)s`, `%s` |
| DDL y transacciones | DDL con commit implícito | DDL transaccional |
| `with connect()` | Cierra (revierte lo no confirmado) | Confirma/revierte y cierra |
| Identificación de la sesión | `module`, `action`, `client_identifier` | `application_name` |
| Tiempo máximo | `call_timeout` | `statement_timeout` (servidor) |
| Resultados grandes | `arraysize`, iteración | Cursores con nombre |
| Carga masiva | `executemany` (array binding), direct path | `COPY` |
| Filas como diccionarios | `rowfactory` | `row_factory=dict_row` |
| Pool en el servidor | DRCP | Externo (PgBouncer) |
| Errores | `ORA-`/`DPY-` (`error.code`, `full_code`) | SQLSTATE (`e.sqlstate`) |

---

## 8. Enfoque profesional DBA

- **Preferir el modo Thin** para herramientas y API; usar Thick solo cuando se necesite una función exclusiva.
- **Conectar a servicios** (con rol) y configurar reintentos para entornos RAC/Data Guard.
- **Usar variables bind** siempre; **validar** identificadores contra el diccionario.
- **Instrumentar** las sesiones con `module`, `action` y `client_identifier`.
- **Fijar tiempos máximos** (`call_timeout`) y gestionar errores `ORA-`/`DPY-` por tipo.
- **Usar `executemany`** con array binding para cargas, y `arraysize` adecuado para extracciones.
- **Tener en cuenta el commit implícito de la DDL** en la lógica transaccional.
- **Usar usuarios de privilegios mínimos** y gestionar las credenciales fuera del código.
- **Respetar las licencias**: consultar vistas de AWR/ASH (`DBA_HIST_*`, `V$ACTIVE_SESSION_HISTORY`) requiere Diagnostics Pack.

---

## 9. Consideraciones técnicas

- **Thin** requiere Oracle Database 12.1+ y no lee `sqlnet.ora` como un cliente completo.
- **`init_oracle_client()`** debe llamarse antes de la primera conexión; después, el modo no puede cambiarse en el proceso.
- **`NUMBER`** se devuelve como `float` salvo que se configure `Decimal`.
- **`DATE`/`TIMESTAMP`** no tienen zona horaria.
- **LOB grandes** como `str` pueden consumir mucha memoria.
- **La DDL confirma** implícitamente la transacción en curso.
- **`call_timeout`** interrumpe la llamada; la conexión puede quedar inutilizable y debe cerrarse.
- **Las funciones disponibles** en cada modo cambian entre versiones del controlador.

---

## 10. Resumen conceptual

- **python-oracledb** es el controlador oficial de Oracle para Python, sucesor de cx_Oracle, con modos **Thin** (sin cliente Oracle, por defecto) y **Thick** (con Oracle Client).
- Conexión con **Easy Connect**, alias de **tnsnames** o descriptores; a **servicios**; credenciales fuera del código (wallet en Thick).
- **Variables bind** (`:nombre`) para seguridad y rendimiento; identificadores **validados**.
- **Transacciones** sin autocommit por defecto; **DDL con commit implícito**; `with connect()` cierra sin confirmar.
- Funciones clave: **`arraysize`**, **`executemany`** con array binding, **`callproc`/`callfunc`/`var`**, **`DBMS_OUTPUT`**, **`call_timeout`**, **instrumentación** (`module`/`action`), **pool** y **DRCP**.
- Errores **`ORA-`** y **`DPY-`** con `code` y `full_code`; reintentos acotados en errores transitorios.

---

## 11. Referencias y documentación

- [python-oracledb — Documentación](https://python-oracledb.readthedocs.io/)
- python-oracledb — User Guide, apéndice "Oracle Database Features Supported by python-oracledb" (diferencias Thin/Thick), en la documentación anterior
- [python-oracledb — Connecting to Oracle Database](https://python-oracledb.readthedocs.io/en/latest/user_guide/connection_handling.html)
- [python-oracledb — Using Bind Variables](https://python-oracledb.readthedocs.io/en/latest/user_guide/bind.html)
- [python-oracledb — Batch Statement and Bulk Copy Operations](https://python-oracledb.readthedocs.io/en/latest/user_guide/batch_statement.html)
- python-oracledb — User Guide, apéndice de migración desde cx_Oracle, en la documentación anterior
- [Oracle Database PL/SQL Packages and Types Reference — DBMS_APPLICATION_INFO, DBMS_STATS, DBMS_OUTPUT](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database Net Services Administrator's Guide — Easy Connect](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Database Licensing Information User Manual (Diagnostics y Tuning Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
