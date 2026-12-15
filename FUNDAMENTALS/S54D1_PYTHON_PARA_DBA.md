# Semana 54 · Día 1 — Automatización e infraestructura como código: Python para DBA

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Python como lenguaje de automatización para el DBA
> **Tecnologías:** Python 3.10+ (algunas funciones requieren 3.11+, se indica); bibliotecas estándar y de terceros. Los controladores de base de datos (psycopg y python-oracledb) se tratan en los días 2 y 3.

---

## 1. Introducción

### 1.1 Definición

**Python** es un lenguaje de programación interpretado, de propósito general, con una biblioteca estándar muy amplia y un ecosistema enorme de paquetes. Para el DBA es el paso natural **después de Bash** (semana 53): permite escribir automatizaciones con **lógica compleja**, **estructuras de datos ricas**, **acceso nativo a las bases de datos** mediante controladores, **manejo de JSON/YAML/CSV**, **llamadas a API** y **generación de informes**, con código más legible, probable y mantenible.

### 1.2 Propósito

- Automatizar tareas que en Bash serían frágiles: análisis de datos, comparación de configuraciones, inventarios, informes, orquestación de varias bases de datos.
- Acceder a PostgreSQL y Oracle **directamente** (sin analizar la salida de `psql`/`sqlplus`), con parámetros seguros y tipos de datos reales.
- Integrarse con **API** (Patroni, ORDS, nubes, monitorización, tickets) y con herramientas de infraestructura (Ansible está escrito en Python, semana 56).
- Construir **herramientas propias** del equipo DBA (día 6 de esta semana en el calendario).

### 1.3 Importancia y contexto

Esta semana cubre Python para DBA (hoy), los controladores **psycopg** (PostgreSQL, día 2) y **python-oracledb** (Oracle, día 3), la generación de **reportes** (día 4) y el uso y la construcción de **API de administración** (día 5). Esta lección establece las bases: entorno, estructura de un programa, biblioteca estándar útil, configuración, secretos, registro, errores y empaquetado.

---

## 2. Fundamentos y conceptos

### 2.1 Bash frente a Python

| Criterio | Bash | Python |
|---|---|---|
| Orquestar comandos del sistema | Excelente | Bueno (`subprocess`) |
| Lógica y estructuras de datos | Limitado | Excelente (listas, diccionarios, clases, tipos) |
| Acceso a bases de datos | Analizando la salida de clientes | Controladores nativos con parámetros y tipos |
| JSON / YAML / CSV / Excel / HTML | Con herramientas externas (`jq`) | Bibliotecas estándar y de terceros |
| API HTTP | `curl` + `jq` | `requests` / `httpx` |
| Manejo de errores | Códigos de salida, `trap` | Excepciones con tipos y contexto |
| Pruebas | Bats, limitado | `pytest`, completo |
| Disponibilidad | En todos los servidores | Casi siempre, pero la **versión** y los **paquetes** varían |

Regla práctica: **Bash** para envolver y encadenar comandos sencillos; **Python** cuando hay lógica, datos, API o el script supera unas decenas de líneas con decisiones.

### 2.2 Versiones de Python

- Python 2 está fuera de soporte desde 2020: todo el código nuevo es Python 3.
- Cada versión menor de Python 3 tiene soporte durante unos 5 años. Los controladores modernos exigen versiones recientes (consultar la documentación de cada uno).
- El **Python del sistema** (el que trae la distribución, por ejemplo `/usr/bin/python3`) lo usa el propio sistema operativo: **no** se deben instalar paquetes en él con `pip`. Muchas distribuciones lo impiden (PEP 668, *externally managed environment*).

### 2.3 Entornos virtuales

Un **entorno virtual** (`venv`) es un directorio con un intérprete de Python aislado y sus propios paquetes:

```bash
python3 -m venv /opt/dba/venv
/opt/dba/venv/bin/pip install --upgrade pip
/opt/dba/venv/bin/pip install -r /opt/dba/requirements.txt
/opt/dba/venv/bin/python /opt/dba/bin/inventario.py
```

| Ventaja | Explicación |
|---|---|
| Aislamiento | No interfiere con el Python del sistema ni con otras herramientas |
| Reproducibilidad | Mismas versiones de paquetes en todos los servidores (`requirements.txt` con versiones fijadas) |
| Sin privilegios | No requiere `root` para instalar paquetes |

Herramientas de gestión: `pip` + `venv` (estándar), `pipx` (instalar herramientas de línea de comandos aisladas), `uv` o `poetry` (gestores modernos de dependencias y entornos).

### 2.4 Bibliotecas útiles para el DBA

| Área | Biblioteca estándar | Terceros habituales |
|---|---|---|
| Argumentos de línea de comandos | `argparse` | `click`, `typer` |
| Registro | `logging` | — |
| Rutas y archivos | `pathlib`, `shutil`, `tempfile` | — |
| Comandos del sistema | `subprocess` | — |
| Fechas | `datetime`, `zoneinfo` (3.9+) | — |
| Configuración | `configparser`, `tomllib` (3.11+, solo lectura), `json` | `PyYAML` |
| Datos | `csv`, `json`, `statistics` | `pandas` |
| HTTP | `urllib.request` | `requests`, `httpx` |
| Correo | `smtplib`, `email` | — |
| Concurrencia | `concurrent.futures`, `asyncio` | — |
| Bases de datos | — (`sqlite3` es estándar) | `psycopg`, `oracledb`, `SQLAlchemy` |
| Plantillas / informes | `string.Template` | `jinja2`, `openpyxl`, `matplotlib` |
| Secretos | `getpass`, `os.environ` | `keyring`, clientes de gestores de secretos (Vault, nubes) |
| Pruebas | `unittest` | `pytest` |
| Calidad | — | `ruff`, `mypy`, `black` |

### 2.5 La interfaz DB-API 2.0 (PEP 249)

Los controladores de bases de datos en Python siguen una interfaz común:

| Elemento | Función |
|---|---|
| `connect(...)` | Abre una **conexión** |
| `conn.cursor()` | Crea un **cursor** para ejecutar sentencias |
| `cur.execute(sql, params)` | Ejecuta una sentencia con **parámetros** separados del SQL |
| `cur.executemany(sql, seq)` | Ejecuta con muchos conjuntos de parámetros |
| `cur.fetchone()`, `fetchmany(n)`, `fetchall()` | Obtiene filas |
| `cur.description` | Metadatos de las columnas |
| `conn.commit()`, `conn.rollback()` | Control de transacciones |
| `conn.close()` | Cierre |
| Excepciones (`DatabaseError`, `IntegrityError`, `OperationalError`...) | Jerarquía común de errores |

La sintaxis de los **marcadores de parámetros** difiere: psycopg usa `%s` / `%(nombre)s`; python-oracledb usa `:1` / `:nombre`. Conocer la interfaz común facilita pasar de un motor a otro.

---

## 3. Arquitectura: estructura de una herramienta DBA en Python

### 3.1 Organización del proyecto

```text
dba-tools/
├── pyproject.toml            # metadatos, dependencias, punto de entrada
├── requirements.txt          # versiones fijadas para despliegue (o lock file)
├── README.md
├── src/dbatools/
│   ├── __init__.py
│   ├── cli.py                # argumentos y punto de entrada
│   ├── config.py             # carga y validación de configuración
│   ├── log.py                # configuración del registro
│   ├── pg.py                 # funciones de acceso a PostgreSQL (día 2)
│   ├── ora.py                # funciones de acceso a Oracle (día 3)
│   ├── checks/               # comprobaciones (backups, réplicas, espacio...)
│   └── report.py             # generación de informes (día 4)
├── config/
│   └── inventario.yaml       # sin secretos
└── tests/
    └── test_checks.py
```

### 3.2 Capas de un programa

| Capa | Responsabilidad |
|---|---|
| **Interfaz** (CLI) | Argumentos, ayuda, códigos de salida |
| **Configuración** | Leer inventario y opciones; validar; obtener secretos de fuentes seguras |
| **Lógica** | Comprobaciones, decisiones, transformaciones (funciones puras y probables) |
| **Acceso a datos** | Conexiones, consultas, transacciones (módulos `pg`, `ora`) |
| **Salida** | Registro, informes, notificaciones |

Separar la lógica del acceso a datos permite **probarla** sin bases de datos reales.

### 3.3 Configuración y secretos

| Elemento | Dónde |
|---|---|
| Inventario (hosts, puertos, servicios, entornos, umbrales) | Archivos YAML/TOML versionados (semana 55) |
| Credenciales PostgreSQL | `.pgpass`, certificados, variables `PG*` (libpq las lee directamente) |
| Credenciales Oracle | Wallet (Secure External Password Store), autenticación externa (modo Thick) |
| Otros secretos (API, correo) | Variables de entorno inyectadas por el planificador (`LoadCredential=`, `EnvironmentFile=` con permisos), `keyring`, gestor de secretos |
| **Nunca** | Contraseñas en el código, en el repositorio o en los logs |

### 3.4 Ejecución y despliegue

- Entorno virtual en una ruta fija (`/opt/dba/venv`) y ejecución con su intérprete (shebang `#!/opt/dba/venv/bin/python` o invocación explícita).
- Programación con systemd timers o cron (S53D5), con el mismo tratamiento de entorno, bloqueos y registro.
- Despliegue con gestión de configuración (semana 56) o como paquete instalable (`pip install` desde un repositorio interno).

---

## 4. Funcionamiento interno

### 4.1 Excepciones

```python
try:
    resultado = comprobar_backup(stanza)
except subprocess.CalledProcessError as e:
    log.error("pgbackrest falló (código %s): %s", e.returncode, e.stderr.strip())
    raise SystemExit(2)
except Exception:
    log.exception("Error inesperado")      # registra la traza completa
    raise SystemExit(1)
```

- Las excepciones se **propagan** hasta que alguien las captura; si nadie lo hace, el programa termina con código 1 y una traza.
- Capturar **excepciones concretas** donde se sepa tratarlas; capturar `Exception` solo en el nivel superior para registrar y salir con un código definido.
- `try/finally` y los **gestores de contexto** (`with`) garantizan la liberación de recursos (equivalente a `trap EXIT` de Bash).

### 4.2 Gestores de contexto

```python
with open(ruta, "w", encoding="utf-8") as f:   # el archivo se cierra siempre
    f.write(contenido)

with psycopg.connect(dsn) as conn:             # la conexión se cierra siempre (día 2)
    ...
```

Los controladores de bases de datos, los archivos, los bloqueos y los clientes HTTP se usan con `with` para no dejar recursos abiertos.

### 4.3 Ejecución de comandos externos

```python
import subprocess

r = subprocess.run(
    ["pgbackrest", "--stanza=pg-erp", "info", "--output=json"],
    capture_output=True, text=True, check=True, timeout=120,
)
```

| Práctica | Motivo |
|---|---|
| Lista de argumentos, **sin `shell=True`** | Evita la inyección de comandos y problemas de comillas |
| `check=True` | Lanza `CalledProcessError` si el código de salida es distinto de 0 |
| `timeout=` | Evita esperas indefinidas |
| `capture_output=True, text=True` | Obtener stdout/stderr como texto |
| Rutas absolutas o `PATH` controlado | Mismo motivo que en Bash bajo cron |

### 4.4 Concurrencia

- Para comprobar **muchos servidores** en paralelo (operaciones de E/S: red, base de datos), `concurrent.futures.ThreadPoolExecutor` es simple y eficaz.
- Limitar el número de hilos (`max_workers`) para no saturar las bases de datos.
- Cada hilo debe usar **su propia conexión** (o un pool, días 2 y 3).
- `asyncio` con controladores asíncronos es una alternativa para gran escala.

---

## 5. Conceptos técnicos importantes

### 5.1 Registro con `logging`

| Concepto | Descripción |
|---|---|
| **Logger** | Objeto que emite mensajes (`logging.getLogger(__name__)`) |
| **Nivel** | DEBUG, INFO, WARNING, ERROR, CRITICAL |
| **Handler** | Destino: consola (`StreamHandler`), archivo (`RotatingFileHandler`, `TimedRotatingFileHandler`), syslog (`SysLogHandler`) |
| **Formatter** | Formato del mensaje (marca de tiempo, nivel, módulo) |

Los principios de S53D4 se aplican igual: marca de tiempo con zona, identificador de ejecución, sin secretos, y bajo systemd basta con escribir en stderr para que journald lo recoja.

### 5.2 Fechas y zonas horarias

- Usar fechas **con zona horaria** (`datetime.now(timezone.utc)`, `zoneinfo.ZoneInfo("Europe/Madrid")`); las fechas "ingenuas" (sin zona) generan errores al comparar con valores de la base de datos (`timestamptz`, `TIMESTAMP WITH TIME ZONE`).
- Los controladores convierten tipos de fecha de la base de datos a `datetime` de Python; conviene conocer cómo tratan la zona horaria (días 2 y 3).

### 5.3 Tipos de datos

| Tipo de base de datos | Tipo Python habitual |
|---|---|
| Enteros | `int` (sin límite de tamaño) |
| `numeric`/`NUMBER` con decimales | `decimal.Decimal` (precisión exacta) o `float` según configuración |
| Texto | `str` |
| Fechas y marcas de tiempo | `datetime.date`, `datetime.datetime` |
| Intervalos | `datetime.timedelta` |
| JSON | `dict`/`list` |
| Binarios | `bytes` |
| NULL | `None` |

Usar `Decimal` (no `float`) para valores monetarios o de precisión exacta.

### 5.4 Calidad del código

| Herramienta | Uso |
|---|---|
| `ruff` | Análisis estático y formato (sustituye a flake8, isort y en gran parte a black) |
| `mypy` | Comprobación de tipos a partir de anotaciones |
| `pytest` | Pruebas unitarias y de integración |
| Anotaciones de tipo | Documentan las interfaces y permiten detectar errores |

---

## 6. Ejemplos ilustrativos

### 6.1 Esqueleto de una herramienta de línea de comandos

```python
#!/opt/dba/venv/bin/python
"""check_space.py — Comprueba el espacio libre de los directorios de datos y backups."""
from __future__ import annotations

import argparse
import logging
import shutil
import sys
import uuid
from pathlib import Path

log = logging.getLogger("check_space")
RUN_ID = uuid.uuid4().hex[:8]


def configurar_logging(nivel: str) -> None:
    logging.basicConfig(
        level=nivel,
        format=f"%(asctime)s %(levelname)-7s run={RUN_ID} %(name)s: %(message)s",
        stream=sys.stderr,
    )


def porcentaje_libre(ruta: Path) -> float:
    uso = shutil.disk_usage(ruta)
    return uso.free / uso.total * 100


def main(argv: list[str] | None = None) -> int:
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("rutas", nargs="+", type=Path)
    p.add_argument("--umbral", type=float, default=20.0, help="%% libre mínimo")
    p.add_argument("--log-level", default="INFO")
    args = p.parse_args(argv)
    configurar_logging(args.log_level)

    avisos = 0
    for ruta in args.rutas:
        libre = porcentaje_libre(ruta)
        if libre < args.umbral:
            log.warning("ruta=%s libre=%.1f%% umbral=%.1f%%", ruta, libre, args.umbral)
            avisos += 1
        else:
            log.info("ruta=%s libre=%.1f%%", ruta, libre)
    return 1 if avisos else 0


if __name__ == "__main__":
    sys.exit(main())
```

**Qué representa:** la estructura típica: documentación, registro configurado con identificador de ejecución, argumentos con `argparse`, lógica en funciones probables y un código de salida significativo para el planificador.

### 6.2 Inventario en YAML y validación

```yaml
# config/inventario.yaml (sin secretos)
postgresql:
  - nombre: pg-erp
    host: db01.example.com
    puerto: 5432
    entorno: produccion
    tier: 0
oracle:
  - nombre: ORCL
    dsn: dbora01.example.com:1521/orcl_rw
    entorno: produccion
    tier: 1
```

```python
from dataclasses import dataclass
import yaml

@dataclass(frozen=True)
class InstanciaPG:
    nombre: str
    host: str
    puerto: int = 5432
    entorno: str = "desarrollo"
    tier: int = 3

def cargar_inventario(ruta: str) -> list[InstanciaPG]:
    with open(ruta, encoding="utf-8") as f:
        datos = yaml.safe_load(f)
    return [InstanciaPG(**d) for d in datos.get("postgresql", [])]
```

**Qué representa:** el inventario como datos estructurados y tipados; `yaml.safe_load` (no `yaml.load`) evita la ejecución de objetos arbitrarios. Un campo desconocido o ausente provoca un error al cargar, en lugar de un fallo silencioso más tarde.

### 6.3 Invocar una herramienta y procesar su JSON

```python
import json
import subprocess
from datetime import datetime, timezone

def ultimo_backup(stanza: str) -> datetime | None:
    r = subprocess.run(
        ["pgbackrest", f"--stanza={stanza}", "info", "--output=json"],
        capture_output=True, text=True, check=True, timeout=120,
    )
    info = json.loads(r.stdout)
    backups = info[0].get("backup", [])
    if not backups:
        return None
    return datetime.fromtimestamp(backups[-1]["timestamp"]["stop"], tz=timezone.utc)
```

**Qué representa:** lo que en Bash requería `jq` y aritmética de fechas, en Python se expresa con estructuras nativas y fechas con zona horaria (la estructura del JSON depende de la versión de pgBackRest).

### 6.4 Comprobaciones en paralelo

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def comprobar(inst: InstanciaPG) -> tuple[str, bool, str]:
    try:
        ...  # conectar y consultar (día 2)
        return inst.nombre, True, "OK"
    except Exception as e:
        return inst.nombre, False, str(e)

with ThreadPoolExecutor(max_workers=8) as pool:
    futuros = [pool.submit(comprobar, i) for i in inventario]
    for f in as_completed(futuros):
        nombre, ok, detalle = f.result()
        (log.info if ok else log.error)("instancia=%s ok=%s detalle=%s", nombre, ok, detalle)
```

**Qué representa:** comprobación concurrente limitada a 8 instancias a la vez; los errores de una instancia no detienen las demás.

### 6.5 Prueba unitaria de la lógica

```python
# tests/test_checks.py
from datetime import datetime, timedelta, timezone
from dbatools.checks import evaluar_antiguedad

def test_backup_antiguo_genera_alerta():
    ahora = datetime(2026, 12, 15, 8, 0, tzinfo=timezone.utc)
    ultimo = ahora - timedelta(hours=30)
    assert evaluar_antiguedad(ultimo, ahora, max_horas=26) == "CRITICO"

def test_sin_backups_genera_alerta():
    assert evaluar_antiguedad(None, datetime.now(timezone.utc), max_horas=26) == "CRITICO"
```

**Qué representa:** la lógica de decisión, separada del acceso a datos, se prueba con valores controlados y sin bases de datos reales.

---

## 7. Comparación entre motores (desde Python)

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Controlador | **psycopg** (3.x; psycopg2 en código heredado) | **python-oracledb** (sucesor de cx_Oracle) |
| Dependencias nativas | `psycopg[binary]` incluye libpq; o libpq del sistema | Modo **Thin** sin bibliotecas cliente; modo **Thick** con Oracle Client |
| Marcadores de parámetros | `%s`, `%(nombre)s` | `:1`, `:nombre` |
| Credenciales sin contraseña en código | `.pgpass`, certificados, `peer` local | Wallet, autenticación externa (Thick) |
| Abstracción común | DB-API 2.0, SQLAlchemy | DB-API 2.0, SQLAlchemy |

---

## 8. Enfoque profesional DBA

- **Usar Python** cuando la automatización requiera lógica, datos, API o mantenibilidad que Bash no ofrece.
- **Aislar** las herramientas en entornos virtuales con dependencias fijadas; no tocar el Python del sistema.
- **Estructurar** el código en capas (CLI, configuración, lógica, datos, salida) y **probar** la lógica.
- **Gestionar secretos** fuera del código y del repositorio.
- **Registrar** con `logging` siguiendo el estándar del equipo.
- **Ejecutar comandos** sin `shell=True`, con `check` y `timeout`.
- **Versionar y desplegar** las herramientas como cualquier otro código (semanas 55–56).

---

## 9. Consideraciones técnicas

- **El Python del sistema** no debe modificarse; las versiones disponibles varían por distribución.
- **Las dependencias** deben fijarse y revisarse (actualizaciones de seguridad).
- **Los paquetes binarios** (controladores) dependen de la arquitectura y de la versión de Python.
- **`float`** no es adecuado para valores exactos; usar `Decimal`.
- **Fechas sin zona horaria** causan errores sutiles.
- **`yaml.load`** sin cargador seguro y **`shell=True`** con entradas variables son riesgos de seguridad.
- **Los hilos** comparten memoria: no compartir conexiones entre hilos salvo que el controlador lo permita.

---

## 10. Resumen conceptual

- **Python** complementa a Bash cuando hay lógica, datos, API o se necesita mantenibilidad y pruebas.
- **Entornos virtuales** y dependencias fijadas garantizan aislamiento y reproducibilidad.
- La **biblioteca estándar** (`argparse`, `logging`, `pathlib`, `subprocess`, `datetime`, `json`, `csv`, `concurrent.futures`) cubre la mayoría de necesidades; se añaden `psycopg`, `oracledb`, `PyYAML`, `requests`, `jinja2`, `pytest`.
- **DB-API 2.0** define la interfaz común de los controladores (conexión, cursor, parámetros, transacciones, excepciones).
- Buenas prácticas: **capas**, **excepciones** concretas, **gestores de contexto**, **subprocess sin shell**, **fechas con zona**, **`Decimal`**, **secretos fuera del código**, **pruebas** y **análisis estático**.

---

## 11. Referencias y documentación

- [Python 3 — Documentación oficial](https://docs.python.org/3/)
- [Python — venv](https://docs.python.org/3/library/venv.html)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python — logging HOWTO](https://docs.python.org/3/howto/logging.html)
- [PEP 249 — Python Database API Specification v2.0](https://peps.python.org/pep-0249/)
- [PEP 668 — Marking Python base environments as "externally managed"](https://peps.python.org/pep-0668/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Psycopg 3](https://www.psycopg.org/psycopg3/docs/)
- [python-oracledb](https://python-oracledb.readthedocs.io/)
- [pytest](https://docs.pytest.org/)
