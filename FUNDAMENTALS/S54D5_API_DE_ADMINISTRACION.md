# Semana 54 · Día 5 — Automatización e infraestructura como código: API de administración

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Consumo y construcción de API de administración de bases de datos con Python
> **Tecnologías:** Python 3.10+, `httpx`/`requests`, FastAPI + Pydantic + Uvicorn; API REST de Patroni (3.x/4.x), Oracle REST Data Services (ORDS) Database API, API HTTP de Prometheus. Los endpoints concretos dependen de la versión de cada producto.

---

## 1. Introducción

### 1.1 Definición

Una **API de administración** es una interfaz programática, normalmente **HTTP/REST** con datos en **JSON**, que permite **consultar el estado** y **ejecutar operaciones** sobre una plataforma de bases de datos sin acceder por SSH ni abrir una sesión SQL interactiva. Para el DBA hay dos perspectivas:

- **Consumir** API existentes: Patroni, ORDS (Oracle), monitorización (Prometheus, Grafana), nubes (AWS, Azure, GCP, OCI), gestores de secretos, herramientas de tickets.
- **Construir** API propias que expongan, de forma controlada, las operaciones del equipo DBA a otros equipos o a otras automatizaciones (autoservicio, integración con portales, orquestadores, pipelines).

### 1.2 Propósito

- **Integrar** la administración de bases de datos con el resto de la plataforma (orquestadores, CI/CD, portales internos, monitorización).
- **Estandarizar** operaciones: la misma operación, con las mismas comprobaciones y el mismo registro, la invoque quien la invoque.
- **Ofrecer autoservicio seguro**: por ejemplo, que un equipo de desarrollo consulte el estado de su base de datos o solicite un refresco de un entorno de pruebas sin acceso privilegiado.
- **Auditar** de forma centralizada quién hizo qué y cuándo.

### 1.3 Importancia y contexto

La administración moderna se apoya en API: Patroni se controla por su API REST (S46D1), la nube expone las bases de datos gestionadas solo por API (semanas 61–65), Kubernetes es una API (semanas 58–59). Esta lección cierra la semana de Python aplicando lo visto (psycopg, python-oracledb, reportes) a la integración por HTTP, y prepara la idea de **herramientas propias** (día 6 del calendario).

---

## 2. Fundamentos y conceptos

### 2.1 Principios REST

| Concepto | Descripción |
|---|---|
| **Recurso** | Entidad identificada por una URL (`/clusters/pg-erp`, `/clusters/pg-erp/backups`) |
| **Métodos HTTP** | `GET` (leer), `POST` (crear / acción), `PUT` (reemplazar), `PATCH` (modificar parcialmente), `DELETE` (eliminar) |
| **Códigos de estado** | `200` OK, `201` creado, `202` aceptado (asíncrono), `204` sin contenido, `400` petición incorrecta, `401` no autenticado, `403` no autorizado, `404` no existe, `409` conflicto, `422` validación, `429` demasiadas peticiones, `500` error interno, `503` no disponible |
| **Representación** | JSON en el cuerpo; cabeceras `Content-Type`, `Accept` |
| **Sin estado** | Cada petición lleva toda la información necesaria (incluida la autenticación) |

### 2.2 Seguridad de los métodos

| Propiedad | Métodos | Implicación |
|---|---|---|
| **Seguro** (no modifica) | `GET`, `HEAD` | Se pueden repetir y cachear |
| **Idempotente** (repetir = mismo resultado) | `GET`, `PUT`, `DELETE` | Se pueden reintentar tras un fallo de red |
| **No idempotente** | `POST` | Reintentar puede duplicar la acción (dos switchovers, dos backups) → usar claves de idempotencia o comprobar el estado antes |

### 2.3 Autenticación y autorización

| Mecanismo | Uso |
|---|---|
| **Usuario/contraseña (Basic)** sobre TLS | Simple; API internas (por ejemplo, Patroni) |
| **Tokens** (Bearer, API keys) | Automatizaciones; caducidad y rotación |
| **OAuth 2.0 / OpenID Connect** | Identidad corporativa; usuarios y servicios (*client credentials*) |
| **mTLS** (certificados de cliente) | Autenticación fuerte entre servicios |
| **Firmas de petición** | Nubes (AWS SigV4, OCI) mediante sus SDK |

**Autorización**: qué puede hacer cada identidad (roles: lector, operador, administrador; por entorno: desarrollo, producción).

### 2.4 Operaciones síncronas y asíncronas

Las operaciones de base de datos pueden durar horas (backup, restauración, clonado). Patrón asíncrono:

```text
POST /clusters/pg-erp/backups      → 202 Accepted  { "trabajo": "a7c1", "estado": "EN_COLA" }
GET  /trabajos/a7c1                → 200 OK        { "estado": "EN_CURSO", "progreso": 40 }
GET  /trabajos/a7c1                → 200 OK        { "estado": "COMPLETADO", "resultado": {...} }
```

La API acepta la petición, la encola, devuelve un identificador y el cliente consulta el estado (o recibe una notificación por webhook).

---

## 3. Arquitectura

### 3.1 API de administración habituales para el DBA

| API | Qué expone |
|---|---|
| **Patroni REST API** (puerto 8008 por defecto) | Rol y salud de cada nodo, topología del clúster, historial, configuración dinámica; acciones de switchover, failover, reinicio, recarga, reinicialización |
| **ORDS Database API** (Oracle REST Data Services) | Operaciones de administración de Oracle por REST: estado, PDB (crear, clonar, abrir/cerrar), sesiones, tablespaces, parámetros, Data Pump, etc. (según versión y configuración) |
| **Oracle Enterprise Manager REST API** | Objetivos, incidencias, trabajos, métricas en entornos gestionados por OEM |
| **Prometheus HTTP API** | Consultas PromQL sobre métricas (semana 60) |
| **Grafana / Alertmanager API** | Paneles, silencios de alertas |
| **API de las nubes** (vía SDK: `boto3`, Azure SDK, OCI SDK) | Bases de datos gestionadas: instancias, snapshots, parámetros, réplicas |
| **Kubernetes API** (operadores, semana 59) | Recursos de clústeres PostgreSQL (CloudNativePG, etc.) |
| **Herramientas internas** | CMDB, tickets, gestor de secretos, chat |

### 3.2 Endpoints principales de la API de Patroni

| Método y ruta | Función |
|---|---|
| `GET /primary` (alias `/leader`) | `200` si el nodo es el primario con bloqueo de líder; `503` si no |
| `GET /replica` | `200` si es réplica en buen estado (admite parámetros como `?lag=16MB`) |
| `GET /read-only` | `200` si acepta lecturas (primario o réplica) |
| `GET /health`, `/liveness`, `/readiness` | Salud del proceso y de PostgreSQL |
| `GET /patroni` | Estado detallado del nodo (rol, timeline, LSN, versión...) |
| `GET /cluster` | Miembros del clúster, roles, estados, lag |
| `GET /history` | Historial de cambios de timeline (failovers/switchovers) |
| `GET /config` · `PATCH /config` | Configuración dinámica del clúster (guardada en el DCS) |
| `POST /switchover` | Switchover planificado (`leader`, `candidate`, `scheduled_at` opcional) |
| `POST /failover` | Failover manual hacia un candidato |
| `POST /restart` · `POST /reload` · `POST /reinitialize` | Reinicio, recarga de configuración, reconstrucción de una réplica |

HAProxy usa los endpoints `GET` como comprobaciones de salud (S46D3); las operaciones que modifican (`POST`, `PATCH`, `PUT`, `DELETE`) deben protegerse con autenticación (`restapi.authentication`), TLS y restricciones de origen (`restapi.allowlist`).

### 3.3 ORDS Database API (Oracle)

- ORDS publica, cuando se habilita, un conjunto de servicios REST de administración bajo rutas como `/ords/_/db-api/stable/` (nivel de CDB/PDB, para gestión de PDB) y `/ords/<esquema>/_/db-api/stable/` (nivel de esquema/PDB).
- Ejemplos de recursos (dependen de la versión de ORDS y de la base de datos): `database/pdbs/`, `database/monitoring/sessions/`, `database/storage/tablespaces/`, `database/parameters/`, `database/datapump/jobs/`.
- El catálogo de servicios disponibles se obtiene en `.../db-api/stable/metadata-catalog/` (OpenAPI).
- La autorización se basa en roles de ORDS (por ejemplo, *SQL Administrator*, *System Administrator*) asignados a usuarios de ORDS o de la base de datos.
- Es la forma en que muchas consolas y automatizaciones administran Oracle sin `sqlplus`, también en Oracle Cloud.

### 3.4 Arquitectura de una API DBA propia

```text
 Clientes: portal interno, pipelines CI/CD, chatops, otros servicios
        │  HTTPS + OIDC / mTLS
        ▼
 API DBA (FastAPI)
   ├── Autenticación y autorización (roles por entorno)
   ├── Validación de peticiones (Pydantic)
   ├── Auditoría (quién, qué, cuándo, resultado) → repositorio DBA / SIEM
   ├── Operaciones de lectura ── psycopg / oracledb (usuario de solo lectura) / repositorio DBA
   ├── Operaciones de acción ── cola de trabajos ──► trabajadores (runbooks como código, S52D4)
   │                                                  ├── Patroni API, pgBackRest, RMAN, ORDS
   │                                                  └── registro, idempotencia, modo simulación
   └── Documentación OpenAPI automática (/docs)
```

Principios:

- **Lecturas** directas y rápidas; **acciones** encoladas, con trabajadores que aplican las mismas salvaguardas que los runbooks.
- **La API no da acceso arbitrario**: no existe un endpoint "ejecutar SQL"; solo operaciones definidas, validadas y auditadas.
- **Privilegios mínimos** en las credenciales que usa la API frente a las bases de datos.

---

## 4. Funcionamiento interno

### 4.1 Cliente HTTP robusto

| Aspecto | Práctica |
|---|---|
| **Tiempos máximos** | Siempre (`timeout=`); sin él, una petición puede esperar indefinidamente |
| **Verificación TLS** | Activada (`verify=True` o la CA interna); nunca desactivarla en producción |
| **Reintentos** | Solo en errores transitorios (`502`, `503`, `504`, errores de conexión) y en métodos idempotentes; con espera exponencial |
| **Sesión / cliente reutilizable** | `httpx.Client` / `requests.Session`: reutiliza conexiones y configuración |
| **Códigos de estado** | Comprobarlos (`raise_for_status()`) y tratar cada caso |
| **Credenciales** | Desde el entorno o un gestor de secretos; nunca en el código ni en los logs |
| **Identificación** | Cabecera `User-Agent` propia y un identificador de correlación (`X-Request-ID`) |

### 4.2 Paginación y límites

- Las API devuelven las colecciones grandes por **páginas** (`limit`/`offset`, cursores, enlaces `next`); el cliente debe recorrerlas.
- Muchas API aplican **límites de frecuencia** (`429 Too Many Requests` con `Retry-After`): respetarlos.

### 4.3 Concurrencia y conflictos

- Dos operaciones simultáneas sobre el mismo recurso (dos switchovers, un backup y una restauración) deben impedirse: **bloqueos por recurso** en la API (por ejemplo, un bloqueo asesor en el repositorio PostgreSQL, `pg_try_advisory_lock`) y respuesta `409 Conflict`.
- **Claves de idempotencia** (`Idempotency-Key`): si el cliente repite un `POST` con la misma clave, la API devuelve el resultado del primero en lugar de ejecutar de nuevo.
- **Control optimista**: versiones o `ETag`/`If-Match` al modificar configuración.

### 4.4 FastAPI en pocas líneas

- Las rutas se declaran con decoradores (`@app.get`, `@app.post`); los parámetros y cuerpos se validan con modelos **Pydantic** (tipos, rangos, patrones).
- Las **dependencias** (`Depends`) inyectan autenticación, conexiones y autorización en cada ruta.
- Genera automáticamente la especificación **OpenAPI** y documentación interactiva (`/docs`).
- Se ejecuta con un servidor ASGI (**Uvicorn**), detrás de un proxy inverso con TLS.

---

## 5. Conceptos técnicos importantes

### 5.1 Seguridad de una API de administración

| Riesgo | Control |
|---|---|
| Acceso no autorizado a operaciones críticas | Autenticación fuerte (OIDC, mTLS), roles por entorno, aprobación para producción |
| Inyección (SQL, comandos) | Validación estricta de entradas; sin SQL ni comandos arbitrarios; parámetros y listas blancas |
| Exposición de secretos | Respuestas y logs sin credenciales; secretos en gestor |
| Abuso / denegación | Límites de frecuencia, tamaños máximos, tiempos máximos |
| Falta de trazabilidad | Auditoría de cada petición (identidad, operación, parámetros, resultado, duración) |
| Exposición de red | Solo en redes internas; TLS; proxy inverso; listas de origen |
| Información sensible en errores | Mensajes genéricos al cliente; detalle en el log interno |

### 5.2 Diseño de operaciones

| Operación | Diseño |
|---|---|
| Consultar estado (`GET`) | Lectura con usuario de solo lectura o desde el repositorio DBA |
| Backup bajo demanda (`POST`) | Asíncrono, idempotente por clave, bloqueo por clúster |
| Switchover (`POST`) | Solo rol "operador" + entorno permitido; comprobaciones previas (lag, salud) como en el runbook; modo simulación; auditoría; notificación |
| Refresco de un entorno de pruebas (`POST`) | Autoservicio para el equipo propietario, nunca sobre producción como destino |
| Cambio de parámetros (`PATCH`) | Lista blanca de parámetros y rangos; control de versión; registro del valor anterior |

### 5.3 Versionado de la API

- Incluir la versión en la ruta (`/v1/...`) o en cabeceras.
- No romper contratos existentes: añadir campos es compatible; eliminarlos o cambiar su significado, no.
- Documentar con OpenAPI y publicar los cambios.

### 5.4 Observabilidad

- Registrar cada petición con identificador de correlación (S53D4), duración y código de estado.
- Exponer métricas (peticiones, errores, latencia) para Prometheus (semana 60).
- Endpoint de salud propio (`/health`) para el balanceador.

---

## 6. Ejemplos ilustrativos

### 6.1 Cliente de la API de Patroni

```python
# src/dbatools/patroni.py
from __future__ import annotations
import logging
import os
import httpx

log = logging.getLogger(__name__)

class PatroniClient:
    def __init__(self, nodos: list[str], ca: str = "/etc/dba/ca.pem"):
        self.nodos = nodos                     # ["https://db01:8008", "https://db02:8008", ...]
        auth = (os.environ["PATRONI_API_USER"], os.environ["PATRONI_API_PASSWORD"])
        self.http = httpx.Client(timeout=10.0, verify=ca, auth=auth,
                                 headers={"User-Agent": "dbatools/1.4"})

    def cluster(self) -> dict:
        """Topología desde el primer nodo que responda."""
        for n in self.nodos:
            try:
                r = self.http.get(f"{n}/cluster")
                r.raise_for_status()
                return r.json()
            except httpx.HTTPError as e:
                log.warning("nodo=%s sin respuesta: %s", n, e)
        raise RuntimeError("Ningún nodo de Patroni responde")

    def primario(self) -> str | None:
        for n in self.nodos:
            try:
                if self.http.get(f"{n}/primary").status_code == 200:
                    return n
            except httpx.HTTPError:
                continue
        return None

    def switchover(self, lider: str, candidato: str, simular: bool = True) -> dict:
        estado = self.cluster()
        miembros = {m["name"]: m for m in estado["members"]}
        cand = miembros.get(candidato)
        if not cand or cand.get("state") not in ("streaming", "running"):
            raise ValueError(f"Candidato no apto: {candidato} ({cand and cand.get('state')})")
        if (cand.get("lag") or 0) > 16 * 1024 * 1024:
            raise ValueError(f"Lag del candidato demasiado alto: {cand['lag']} bytes")
        if simular:
            log.info("[SIMULACIÓN] switchover %s → %s", lider, candidato)
            return {"simulado": True}
        url = self.primario()
        if url is None:
            raise RuntimeError("No hay primario identificable")
        r = self.http.post(f"{url}/switchover", json={"leader": lider, "candidate": candidato})
        r.raise_for_status()
        return {"respuesta": r.text}
```

**Qué representa:** un cliente reutilizable con TLS verificado, credenciales del entorno y tiempos máximos; el switchover aplica las comprobaciones previas del runbook (estado y lag del candidato), tiene modo simulación por defecto y **no se reintenta** automáticamente (es una acción no idempotente). Los nombres de los campos de `/cluster` (`members`, `state`, `lag`) dependen de la versión de Patroni.

### 6.2 Consulta a la Database API de ORDS

```python
import os
import httpx

base = "https://ords.interno.example.com/ords/dbadmin/_/db-api/stable"
auth = (os.environ["ORDS_USER"], os.environ["ORDS_PASSWORD"])

with httpx.Client(timeout=30, verify="/etc/dba/ca.pem", auth=auth) as c:
    r = c.get(f"{base}/database/storage/tablespaces/")
    r.raise_for_status()
    for ts in r.json().get("items", []):
        print(ts.get("tablespace_name"), ts.get("used_percent"))
```

**Qué representa:** la misma información que se obtendría con `sqlplus` o python-oracledb, accesible por HTTPS desde cualquier herramienta, con la autorización gestionada por ORDS. La ruta exacta, los campos y la paginación (`items`, `hasMore`, `links`) deben verificarse en el catálogo OpenAPI de la versión de ORDS instalada.

### 6.3 Consulta a Prometheus

```python
import httpx

def lag_replicas(prom: str) -> dict[str, float]:
    q = 'max by (instance) (pg_replication_lag_seconds)'    # nombre según el exporter usado
    r = httpx.get(f"{prom}/api/v1/query", params={"query": q}, timeout=10)
    r.raise_for_status()
    datos = r.json()["data"]["result"]
    return {d["metric"]["instance"]: float(d["value"][1]) for d in datos}
```

**Qué representa:** las métricas recogidas por la monitorización también son una fuente para herramientas y reportes (los nombres de las métricas dependen del exporter, semana 60).

### 6.4 API DBA propia con FastAPI (lectura)

```python
# api/main.py
from __future__ import annotations
from datetime import datetime
from fastapi import Depends, FastAPI, HTTPException, Path
from pydantic import BaseModel
from psycopg_pool import ConnectionPool
from psycopg.rows import dict_row

from .seguridad import Identidad, identidad_actual, requiere_rol
from .auditoria import auditar

app = FastAPI(title="API DBA", version="1.0.0")
repo = ConnectionPool("service=repo_dba application_name=api_dba",
                      min_size=1, max_size=5, open=True,
                      kwargs={"row_factory": dict_row, "autocommit": True})

NOMBRE = r"^[a-z][a-z0-9-]{1,40}$"

class EstadoBackup(BaseModel):
    instancia: str
    ultimo_ok: datetime | None
    horas: float | None
    semaforo: str

@app.get("/v1/instancias/{instancia}/backups/estado", response_model=EstadoBackup)
def estado_backup(instancia: str = Path(pattern=NOMBRE),
                  ident: Identidad = Depends(requiere_rol("lector"))):
    with repo.connection() as conn:
        fila = conn.execute("""
            SELECT instancia, max(fin) FILTER (WHERE estado = 'OK') AS ultimo_ok
            FROM   dba.backups WHERE instancia = %s GROUP BY instancia""", (instancia,)).fetchone()
    if fila is None:
        raise HTTPException(status_code=404, detail="Instancia desconocida")
    horas = None
    if fila["ultimo_ok"]:
        horas = (datetime.now(fila["ultimo_ok"].tzinfo) - fila["ultimo_ok"]).total_seconds() / 3600
    semaforo = "ROJO" if horas is None or horas > 48 else "AMBAR" if horas > 26 else "VERDE"
    auditar(ident, "GET estado_backup", {"instancia": instancia}, "OK")
    return EstadoBackup(instancia=instancia, ultimo_ok=fila["ultimo_ok"], horas=horas, semaforo=semaforo)

@app.get("/health")
def health():
    return {"estado": "ok"}
```

**Qué representa:** un endpoint de lectura que consulta el **repositorio DBA** (día 4), no las bases de datos de producción; valida el parámetro con un patrón, exige el rol "lector", audita la petición y devuelve un modelo tipado que aparece documentado automáticamente en `/docs`.

### 6.5 Acción asíncrona con idempotencia y bloqueo

```python
import uuid
from fastapi import Header, status
from pydantic import BaseModel, Field

class PeticionBackup(BaseModel):
    tipo: str = Field(pattern="^(full|diff|incr)$")
    motivo: str = Field(min_length=10, max_length=200)

@app.post("/v1/instancias/{instancia}/backups", status_code=status.HTTP_202_ACCEPTED)
def lanzar_backup(peticion: PeticionBackup,
                  instancia: str = Path(pattern=NOMBRE),
                  idempotency_key: str = Header(..., alias="Idempotency-Key", max_length=64),
                  ident: Identidad = Depends(requiere_rol("operador"))):
    with repo.connection() as conn:
        previo = conn.execute("SELECT id, estado FROM dba.trabajos WHERE clave_idempotencia = %s",
                              (idempotency_key,)).fetchone()
        if previo:
            return {"trabajo": previo["id"], "estado": previo["estado"], "repetida": True}
        activo = conn.execute("""SELECT id FROM dba.trabajos
                                 WHERE instancia = %s AND operacion = 'backup'
                                   AND estado IN ('EN_COLA', 'EN_CURSO')""", (instancia,)).fetchone()
        if activo:
            raise HTTPException(status_code=409, detail=f"Ya hay un backup en curso ({activo['id']})")
        trabajo = uuid.uuid4().hex[:12]
        conn.execute("""INSERT INTO dba.trabajos (id, instancia, operacion, parametros, estado,
                                                  solicitante, clave_idempotencia, creado)
                        VALUES (%s, %s, 'backup', %s, 'EN_COLA', %s, %s, now())""",
                     (trabajo, instancia, peticion.model_dump_json(), ident.usuario, idempotency_key))
    auditar(ident, "POST backup", {"instancia": instancia, **peticion.model_dump()}, f"EN_COLA {trabajo}")
    return {"trabajo": trabajo, "estado": "EN_COLA", "consultar": f"/v1/trabajos/{trabajo}"}
```

**Qué representa:** la API **no** ejecuta el backup: lo registra en una cola de trabajos que procesan trabajadores (con las salvaguardas de los runbooks); exige un motivo, impide duplicados por **clave de idempotencia** y devuelve `409` si ya hay un backup en curso. En una implementación real, la comprobación y la inserción deben ser atómicas (restricción única parcial sobre trabajos activos o bloqueo asesor) para evitar carreras entre peticiones simultáneas.

### 6.6 Autorización por rol y entorno (esquema)

```python
# api/seguridad.py (esquema; la validación del token depende del proveedor OIDC)
from dataclasses import dataclass
from fastapi import Depends, HTTPException, Request

@dataclass
class Identidad:
    usuario: str
    roles: set[str]

def identidad_actual(request: Request) -> Identidad:
    token = request.headers.get("Authorization", "").removeprefix("Bearer ").strip()
    if not token:
        raise HTTPException(status_code=401, detail="No autenticado")
    reclamaciones = validar_token_oidc(token)          # firma, emisor, audiencia, caducidad
    return Identidad(usuario=reclamaciones["preferred_username"],
                     roles=set(reclamaciones.get("roles", [])))

def requiere_rol(rol: str):
    def comprobar(ident: Identidad = Depends(identidad_actual)) -> Identidad:
        if rol not in ident.roles:
            raise HTTPException(status_code=403, detail="Permiso insuficiente")
        return ident
    return comprobar
```

**Qué representa:** la autenticación y la autorización se resuelven como **dependencias** reutilizables; cada ruta declara el rol que necesita. La validación del token debe usar una biblioteca y la configuración del proveedor de identidad corporativo.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| API de HA | Patroni REST API (estado, switchover, failover, configuración) | Data Guard Broker (`dgmgrl`; sin API REST propia), OEM REST API, ORDS en algunas operaciones |
| API REST de administración general | No integrada (herramientas externas, operadores de Kubernetes, API propias) | ORDS Database API |
| Backups por API | Herramientas sin API REST nativa (pgBackRest se invoca por línea de comandos) → envolver en API propia | RMAN sin API REST nativa; OEM y servicios cloud la ofrecen |
| Bases de datos gestionadas en la nube | API del proveedor (RDS, Azure, Cloud SQL...) | API del proveedor (OCI Autonomous / Base Database, RDS for Oracle...) |

---

## 8. Enfoque profesional DBA

- **Consumir API** con clientes robustos: TLS verificado, tiempos máximos, reintentos solo en operaciones idempotentes, credenciales fuera del código.
- **Proteger las API de administración** existentes (Patroni, ORDS): autenticación, TLS, restricciones de red.
- **Construir API propias** solo con operaciones definidas, validadas, autorizadas por rol y entorno, auditadas y, en el caso de acciones, asíncronas, idempotentes y con bloqueo por recurso.
- **Reutilizar los runbooks como código** como lógica de las acciones.
- **Servir lecturas desde el repositorio DBA** para no cargar las bases de datos de producción.
- **Versionar y documentar** la API (OpenAPI) y monitorizarla.

---

## 9. Consideraciones técnicas

- **Los endpoints y campos** de Patroni, ORDS y las nubes cambian entre versiones.
- **`POST` no es idempotente**: no reintentar acciones automáticamente sin claves de idempotencia.
- **Desactivar la verificación TLS** expone credenciales y operaciones.
- **Las API internas** deben exponerse solo en redes de administración.
- **Las operaciones largas** no deben ejecutarse dentro de la petición HTTP.
- **Los errores** devueltos al cliente no deben revelar detalles internos.
- **La API es un componente crítico**: su indisponibilidad no debe impedir la administración de emergencia (los runbooks deben poder ejecutarse sin ella).

---

## 10. Resumen conceptual

- Las **API de administración** (REST/JSON) permiten consultar y operar la plataforma de forma programática, integrable y auditable.
- **Consumir**: Patroni REST API (`/primary`, `/cluster`, `/switchover`...), ORDS Database API, Prometheus, nubes, Kubernetes, con clientes HTTP robustos.
- **Construir**: API propias (FastAPI + Pydantic) con **autenticación** (OIDC, mTLS), **autorización** por rol y entorno, **validación**, **auditoría**, operaciones **asíncronas** (202 + trabajo), **idempotencia** y **bloqueo** por recurso.
- Principios REST: recursos, métodos, códigos de estado, **seguridad** e **idempotencia** de los métodos.
- Nunca exponer ejecución arbitraria de SQL o comandos; servir lecturas desde el repositorio DBA; las acciones reutilizan los runbooks como código.

---

## 11. Referencias y documentación

- [Patroni — REST API](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [Patroni — YAML Configuration (restapi)](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [Oracle REST Data Services — Documentación (Database API)](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/)
- [Prometheus — HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/)
- [FastAPI — Documentación](https://fastapi.tiangolo.com/)
- [Pydantic — Documentación](https://docs.pydantic.dev/)
- [HTTPX — Documentación](https://www.python-httpx.org/)
- [RFC 9110 — HTTP Semantics (métodos seguros e idempotentes, códigos de estado)](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
