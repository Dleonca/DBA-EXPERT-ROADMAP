# Semana 54 · Día 4 — Automatización e infraestructura como código: Reportes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Generación automatizada de reportes DBA con Python
> **Tecnologías:** Python 3.10+, psycopg 3, python-oracledb, Jinja2, openpyxl, matplotlib, pandas (opcional), `smtplib`/`email`. PostgreSQL 14+ y Oracle 19c/23ai (las vistas consultadas pueden variar entre versiones; las de AWR/ASH requieren licencia de Diagnostics Pack).

---

## 1. Introducción

### 1.1 Definición

Un **reporte** (informe) DBA es un documento generado a partir de datos recogidos de las bases de datos, sus herramientas y su infraestructura, que presenta de forma organizada el **estado**, la **evolución** o el **cumplimiento** de un aspecto del servicio: inventario, capacidad, backups, replicación, rendimiento, seguridad, incidencias. Un reporte **automatizado** se genera sin intervención manual, con una frecuencia definida, y se distribuye o publica a su audiencia.

### 1.2 Propósito

- **Informar** del estado del servicio a equipos técnicos, responsables y auditores.
- **Detectar tendencias** que la monitorización en tiempo real no muestra (crecimiento, degradación lenta).
- **Aportar evidencia** de cumplimiento (backups, pruebas de restauración, accesos) (S52D1).
- **Apoyar decisiones**: planificación de capacidad (S39D1), priorización de mejoras, presupuestos.
- **Ahorrar tiempo**: lo que se elaboraba a mano cada mes se genera solo y sin errores de transcripción.

### 1.3 Importancia y contexto

Las semanas anteriores mostraron cómo obtener datos de PostgreSQL (psycopg, día 2) y Oracle (python-oracledb, día 3). Esta lección trata cómo convertirlos en **información útil**: qué datos recoger, cómo almacenarlos históricamente, cómo presentarlos (tablas, gráficos, semáforos), en qué formatos (HTML, Excel, CSV, PDF) y cómo distribuirlos. Los reportes son también la cara visible del trabajo del DBA hacia el resto de la organización.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de reportes DBA

| Reporte | Contenido | Frecuencia típica | Audiencia |
|---|---|---|---|
| **Inventario** | Instancias, versiones, entornos, tamaños, parches, propietarios | Semanal / mensual | DBA, arquitectura, auditoría |
| **Capacidad** | Crecimiento de bases de datos y tablespaces, proyección de llenado, uso de CPU/memoria/E/S | Mensual | DBA, infraestructura, dirección |
| **Backups** | Último backup por base de datos, estado, duración, tamaño, cumplimiento de la política | Diario | DBA, auditoría |
| **Pruebas de restauración/DR** | Pruebas realizadas, RTA/RPA frente a objetivos | Mensual / trimestral | DBA, continuidad de negocio |
| **Replicación y HA** | Lag, estado de réplicas, switchovers/failovers | Diario | DBA |
| **Rendimiento** | Top consultas, esperas, tendencias | Semanal | DBA, desarrollo |
| **Seguridad** | Usuarios privilegiados, cuentas sin uso, contraseñas caducadas, parches de seguridad | Mensual | Seguridad, auditoría |
| **Salud diaria** | Resumen con semáforos de todo lo anterior | Diario | Guardia DBA |

### 2.2 Características de un buen reporte

| Característica | Significado |
|---|---|
| **Orientado a la audiencia** | Dirección: resumen y riesgos; técnicos: detalle |
| **Accionable** | Destaca lo que requiere acción (excepciones), no solo datos |
| **Comparativo** | Muestra la evolución (frente a la semana o el mes anterior) |
| **Con umbrales explícitos** | Verde/ámbar/rojo con criterios documentados |
| **Fiable y reproducible** | Mismos datos → mismo reporte; fuente y momento de los datos indicados |
| **Completo** | Indica qué **no** se pudo recoger (una instancia inaccesible no debe desaparecer del reporte) |
| **Puntual** | Llega cuando se necesita |

### 2.3 Del dato al reporte

```text
 Recolección  →  Almacenamiento histórico  →  Análisis  →  Presentación  →  Distribución
 (psycopg,       (repositorio DBA:            (umbrales,    (HTML, Excel,     (correo, portal,
  oracledb,       tablas de métricas)          tendencias,   CSV, gráficos)    almacenamiento,
  herramientas)                                proyecciones)                   API)
```

Separar estas fases permite reutilizar los datos para varios reportes y regenerar un reporte sin volver a consultar las bases de datos.

---

## 3. Arquitectura

### 3.1 Repositorio DBA

Un **repositorio central** (normalmente una base de datos PostgreSQL de administración) donde los recolectores guardan las métricas con marca de tiempo:

| Tabla | Contenido |
|---|---|
| `dba.instancias` | Inventario: nombre, motor, versión, host, entorno, tier, propietario |
| `dba.metricas_tamano` | Tamaño por base de datos / tablespace y fecha |
| `dba.backups` | Resultado de cada backup (de pgBackRest, RMAN) |
| `dba.ejecuciones` | Ejecuciones de scripts (S53D4) |
| `dba.pruebas_restauracion` | Pruebas de restauración (S52D2) |
| `dba.recoleccion_errores` | Instancias que no se pudieron consultar y por qué |

Ventajas: **historia** (los catálogos de las bases de datos solo muestran el presente), **consultas cruzadas** entre motores, **independencia** de la disponibilidad de cada base de datos en el momento de generar el reporte.

### 3.2 Componentes de software

| Componente | Herramienta |
|---|---|
| Recolectores | Scripts Python con psycopg/oracledb (días 2–3), programados (S53D5) |
| Análisis | SQL en el repositorio; Python (`statistics`, pandas) |
| Plantillas HTML | **Jinja2** |
| Excel | **openpyxl** (o `pandas.DataFrame.to_excel`) |
| CSV | `csv` (biblioteca estándar) |
| Gráficos | **matplotlib** (imágenes PNG/SVG incrustadas) |
| PDF | Conversión de HTML (por ejemplo, WeasyPrint) cuando se requiera |
| Distribución | `smtplib` + `email.message`, publicación en un servidor web o almacenamiento, API (día 5) |
| Alternativas | Grafana (semana 60) para paneles interactivos; los reportes cubren lo periódico, documental y de evidencia |

### 3.3 Reportes y paneles

| Aspecto | Reporte | Panel (dashboard) |
|---|---|---|
| Naturaleza | Documento en un momento dado | Vista interactiva en tiempo real |
| Uso | Evidencia, revisión periódica, distribución | Operación, diagnóstico |
| Conservación | Archivado (auditoría) | Efímero |
| Audiencia | Amplia (incluso no técnica) | Técnica |

Ambos se complementan; el reporte se archiva como evidencia de lo que se sabía en una fecha.

---

## 4. Funcionamiento interno

### 4.1 Recolección robusta

- **Una instancia que falla no detiene la recolección** de las demás; el fallo se registra en `dba.recoleccion_errores` y aparece en el reporte como "sin datos".
- **Tiempos máximos** en cada conexión y consulta (días 2 y 3).
- **Usuario de solo lectura** con privilegios mínimos.
- **Marca de tiempo** de la recolección (no la del reporte) almacenada con cada dato.
- **Idempotencia**: recolectar dos veces el mismo día no duplica datos (`ON CONFLICT ... DO UPDATE`).

### 4.2 Cálculos de tendencia y proyección

| Cálculo | Uso |
|---|---|
| Diferencia frente al periodo anterior | Crecimiento semanal/mensual |
| Regresión lineal sobre la historia (`statistics.linear_regression`, 3.10+, o `regr_slope` en SQL) | Ritmo de crecimiento diario |
| Días hasta el llenado = espacio libre / crecimiento diario | Planificación de capacidad (S39D1) |
| Percentiles (p95) de duraciones | Detectar degradación de backups o tareas |

PostgreSQL ofrece funciones de regresión (`regr_slope`, `regr_intercept`) que permiten hacer estos cálculos directamente en el repositorio.

### 4.3 Plantillas

Jinja2 separa **datos** y **presentación**: el código Python prepara un diccionario de datos; la plantilla HTML define el aspecto. Ventajas: cambiar el diseño sin tocar la lógica, reutilizar bloques (cabecera, semáforos), **escapado automático** de HTML (`autoescape`), que evita que un valor con caracteres especiales (o malicioso) rompa el documento.

### 4.4 Correo electrónico

- Construir el mensaje con `email.message.EmailMessage`: parte de texto (resumen) + alternativa HTML + adjuntos (Excel, CSV).
- Imágenes de gráficos: incrustadas como adjuntos relacionados (`cid:`) o en línea en base64 (algunos clientes de correo no muestran imágenes base64).
- Envío con `smtplib.SMTP` + `starttls()` y autenticación con credenciales fuera del código, o a través de un relé interno.
- Tamaño: los clientes y servidores limitan el tamaño de los mensajes; para reportes grandes, enviar un resumen y un **enlace** al reporte completo.
- Datos sensibles: no enviar por correo información que no deba salir del perímetro (nombres de usuarios privilegiados, vulnerabilidades).

---

## 5. Conceptos técnicos importantes

### 5.1 Consultas fuente típicas

| Dato | PostgreSQL | Oracle |
|---|---|---|
| Versión | `SHOW server_version` / `version()` | `V$INSTANCE.VERSION_FULL` (18c+) / `V$VERSION` |
| Tamaño de bases de datos | `pg_database_size()` | `DBA_DATA_FILES`, `DBA_SEGMENTS`, `CDB_*` en multitenant |
| Uso de espacio | Sistema de archivos + tamaños | `DBA_TABLESPACE_USAGE_METRICS` |
| Backups | `pgbackrest info --output=json` | `V$RMAN_BACKUP_JOB_DETAILS`, catálogo RMAN |
| Replicación | `pg_stat_replication`, `pg_replication_slots` | `V$DATAGUARD_STATS`, `V$ARCHIVE_DEST_STATUS` |
| Actividad y rendimiento | `pg_stat_database`, `pg_stat_statements` (extensión) | `V$SYSSTAT`, `V$SQLSTATS`; `DBA_HIST_*` (Diagnostics Pack) |
| Seguridad | `pg_roles` (superusuarios, `rolvaliduntil`) | `DBA_USERS` (`ACCOUNT_STATUS`, `EXPIRY_DATE`, `LAST_LOGIN`), `DBA_ROLE_PRIVS`, `DBA_SYS_PRIVS` |
| Parámetros | `pg_settings` | `V$PARAMETER`, `V$SPPARAMETER` |

### 5.2 Licencias en Oracle

Las vistas `DBA_HIST_*` (AWR), `V$ACTIVE_SESSION_HISTORY` y los informes AWR/ASH forman parte del **Diagnostics Pack**; las funciones de SQL Tuning, del **Tuning Pack**. Usarlas en reportes sin licencia es un incumplimiento. Alternativa sin licencia: Statspack o recolección propia a partir de `V$` (con un consumo y un detalle diferentes).

### 5.3 Semáforos y umbrales

| Indicador | Verde | Ámbar | Rojo |
|---|---|---|---|
| Antigüedad del último backup correcto | < 26 h | 26–48 h | > 48 h o sin backup |
| Espacio usado (tablespace / sistema de archivos) | < 75 % | 75–90 % | > 90 % |
| Días hasta el llenado | > 90 | 30–90 | < 30 |
| Lag de réplica | < 30 s | 30 s–5 min | > 5 min o sin replicar |
| Última prueba de restauración (tier 0) | < 35 días | 35–60 días | > 60 días |

Los umbrales deben estar **en configuración** (no incrustados en el código) y documentados en el reporte.

### 5.4 Seguridad y privacidad

- Los reportes pueden contener información sensible (nombres de servidores, usuarios, vulnerabilidades): controlar su **difusión** y su **almacenamiento**.
- No incluir **datos de negocio** (contenido de tablas) en reportes de administración.
- Escapar los valores en HTML (Jinja2 con `autoescape`).
- Los archivos generados deben tener permisos restringidos y una política de **retención** (los reportes de cumplimiento se conservan como evidencia).

---

## 6. Ejemplos ilustrativos

### 6.1 Recolector de tamaños (PostgreSQL y Oracle al repositorio)

```python
# recolector_tamanos.py
from datetime import datetime, timezone
from dbatools import pg, ora
from dbatools.config import cargar_inventario

SQL_PG = "SELECT datname, pg_database_size(datname) FROM pg_database WHERE datallowconn AND NOT datistemplate"
SQL_ORA = "SELECT tablespace_name, used_space * :bs, tablespace_size * :bs FROM dba_tablespace_usage_metrics"

def guardar(repo, instancia, objeto, usado, maximo, ts):
    repo.execute("""INSERT INTO dba.metricas_tamano (instancia, objeto, fecha, usado_bytes, max_bytes)
                    VALUES (%s, %s, %s, %s, %s)
                    ON CONFLICT (instancia, objeto, fecha) DO UPDATE
                    SET usado_bytes = EXCLUDED.usado_bytes, max_bytes = EXCLUDED.max_bytes""",
                 (instancia, objeto, ts.date(), usado, maximo))

def main():
    inv = cargar_inventario("/opt/dba/config/inventario.yaml")
    ts = datetime.now(timezone.utc)
    with pg.conectar("service=repo_dba", app="recolector_tamanos", solo_lectura=False) as repo:
        for i in inv.postgresql:
            try:
                with pg.conectar(i.conninfo, app="recolector_tamanos") as c:
                    for r in c.execute(SQL_PG):
                        guardar(repo, i.nombre, r["datname"], r["pg_database_size"], None, ts)
            except Exception as e:
                repo.execute("INSERT INTO dba.recoleccion_errores (instancia, fecha, error) VALUES (%s, %s, %s)",
                             (i.nombre, ts, str(e)[:500]))
        for i in inv.oracle:
            try:
                with ora.conectar(i.dsn, "dba_mon", modulo="recolector_tamanos") as c:
                    cur = c.cursor()
                    cur.execute(SQL_ORA, bs=i.block_size)
                    for ts_name, usado, maximo in cur:
                        guardar(repo, i.nombre, ts_name, usado, maximo, ts)
            except Exception as e:
                repo.execute("INSERT INTO dba.recoleccion_errores (instancia, fecha, error) VALUES (%s, %s, %s)",
                             (i.nombre, ts, str(e)[:500]))
```

**Qué representa:** un recolector que reúne datos de ambos motores en el repositorio, de forma idempotente (una fila por instancia, objeto y día) y registrando los fallos en lugar de detenerse. (Simplificación: en `DBA_TABLESPACE_USAGE_METRICS` el tamaño está en bloques; el tamaño de bloque puede variar por tablespace y debería obtenerse de `DBA_TABLESPACES`.)

### 6.2 Proyección de llenado en SQL (repositorio PostgreSQL)

```sql
WITH hist AS (
  SELECT instancia, objeto, fecha, usado_bytes, max_bytes
  FROM   dba.metricas_tamano
  WHERE  fecha >= current_date - 90 AND max_bytes IS NOT NULL
),
tendencia AS (
  SELECT instancia, objeto,
         regr_slope(usado_bytes, fecha - DATE '2000-01-01')   AS bytes_por_dia,
         (array_agg(usado_bytes ORDER BY fecha DESC))[1]       AS usado_actual,
         (array_agg(max_bytes   ORDER BY fecha DESC))[1]       AS maximo
  FROM   hist
  GROUP  BY instancia, objeto
  HAVING count(*) >= 14
)
SELECT instancia, objeto,
       round(usado_actual * 100.0 / maximo, 1)                          AS pct_usado,
       pg_size_pretty(bytes_por_dia::bigint)                            AS crecimiento_diario,
       CASE WHEN bytes_por_dia > 0
            THEN floor((maximo - usado_actual) / bytes_por_dia) END     AS dias_hasta_lleno
FROM   tendencia
ORDER  BY dias_hasta_lleno NULLS LAST;
```

**Qué representa:** la regresión lineal sobre 90 días estima el crecimiento diario y los días que quedan hasta el llenado; se exige un mínimo de 14 observaciones para que la estimación tenga sentido.

### 6.3 Plantilla HTML con Jinja2

```html
{# templates/backups.html.j2 #}
<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>{{ titulo }}</title>
<style>
  body { font-family: sans-serif; font-size: 14px; }
  table { border-collapse: collapse; } td, th { border: 1px solid #ccc; padding: 4px 8px; }
  .VERDE { background: #d4edda; } .AMBAR { background: #fff3cd; } .ROJO { background: #f8d7da; }
</style></head>
<body>
<h1>{{ titulo }}</h1>
<p>Datos recogidos: {{ generado.strftime('%Y-%m-%d %H:%M %Z') }} · Instancias: {{ filas|length }}
   · <strong>{{ resumen.ROJO }}</strong> en rojo · {{ resumen.AMBAR }} en ámbar</p>
{% if sin_datos %}<p class="ROJO">Sin datos de: {{ sin_datos|join(', ') }}</p>{% endif %}
<table>
  <tr><th>Instancia</th><th>Motor</th><th>Último backup correcto</th><th>Horas</th><th>Tipo</th><th>Estado</th></tr>
  {% for f in filas %}
  <tr class="{{ f.semaforo }}">
    <td>{{ f.instancia }}</td><td>{{ f.motor }}</td>
    <td>{{ f.ultimo or '—' }}</td><td>{{ f.horas if f.horas is not none else '—' }}</td>
    <td>{{ f.tipo or '—' }}</td><td>{{ f.semaforo }}</td>
  </tr>
  {% endfor %}
</table>
<p>Criterios: VERDE &lt; {{ umbrales.ambar }} h · ÁMBAR &lt; {{ umbrales.rojo }} h · ROJO en otro caso o sin backup.</p>
</body></html>
```

```python
from collections import Counter
from jinja2 import Environment, FileSystemLoader, select_autoescape

env = Environment(loader=FileSystemLoader("/opt/dba/templates"), autoescape=select_autoescape(["html", "j2"]))

def semaforo(horas, umbrales):
    if horas is None or horas >= umbrales["rojo"]:
        return "ROJO"
    return "AMBAR" if horas >= umbrales["ambar"] else "VERDE"

def generar_html(filas, sin_datos, umbrales, generado) -> str:
    for f in filas:
        f["semaforo"] = semaforo(f["horas"], umbrales)
    filas.sort(key=lambda f: ["ROJO", "AMBAR", "VERDE"].index(f["semaforo"]))
    return env.get_template("backups.html.j2").render(
        titulo="Estado de backups", filas=filas, sin_datos=sin_datos, umbrales=umbrales,
        resumen=Counter(f["semaforo"] for f in filas), generado=generado)
```

**Qué representa:** los datos se clasifican con umbrales configurables y se ordenan con las excepciones primero; la plantilla indica el momento de los datos, las instancias sin datos y los criterios aplicados.

### 6.4 Gráfico de crecimiento con matplotlib

```python
import io
import matplotlib
matplotlib.use("Agg")                      # sin entorno gráfico (servidores)
import matplotlib.pyplot as plt

def grafico_crecimiento(serie: list[tuple], titulo: str) -> bytes:
    fechas, gb = zip(*serie)
    fig, ax = plt.subplots(figsize=(8, 3))
    ax.plot(fechas, gb)
    ax.set_title(titulo)
    ax.set_ylabel("GB")
    ax.grid(True, alpha=0.3)
    fig.autofmt_xdate()
    buf = io.BytesIO()
    fig.savefig(buf, format="png", dpi=100, bbox_inches="tight")
    plt.close(fig)                         # liberar memoria en procesos largos
    return buf.getvalue()
```

**Qué representa:** generación de gráficos en servidores sin pantalla (backend `Agg`), devueltos como bytes para incrustarlos en el HTML o el correo.

### 6.5 Excel con formato

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill
from openpyxl.utils import get_column_letter

COLORES = {"VERDE": "D4EDDA", "AMBAR": "FFF3CD", "ROJO": "F8D7DA"}

def generar_excel(filas: list[dict], ruta: str) -> None:
    wb = Workbook()
    ws = wb.active
    ws.title = "Backups"
    cabecera = ["instancia", "motor", "ultimo", "horas", "tipo", "semaforo"]
    ws.append(cabecera)
    for c in ws[1]:
        c.font = Font(bold=True)
    for f in filas:
        ws.append([f.get(k) for k in cabecera])
        color = COLORES[f["semaforo"]]
        for c in ws[ws.max_row]:
            c.fill = PatternFill("solid", start_color=color)
    for i, _ in enumerate(cabecera, 1):
        ws.column_dimensions[get_column_letter(i)].width = 22
    ws.freeze_panes = "A2"
    ws.auto_filter.ref = ws.dimensions
    wb.save(ruta)
```

**Qué representa:** un anexo en Excel para quienes necesitan filtrar o reutilizar los datos; las fechas deben escribirse sin zona horaria (Excel no la admite), convirtiéndolas antes a la zona local o a UTC de forma explícita.

### 6.6 Envío por correo

```python
import os
import smtplib
from email.message import EmailMessage

def enviar(html: str, grafico: bytes, adjunto: str, destinatarios: list[str]) -> None:
    msg = EmailMessage()
    msg["Subject"] = "[DBA] Estado de backups — 2026-12-15"
    msg["From"] = "dba-reportes@example.com"
    msg["To"] = ", ".join(destinatarios)
    msg.set_content("Reporte de backups. Abra la versión HTML o el adjunto.")
    msg.add_alternative(html.replace("{{GRAFICO}}", '<img src="cid:grafico1">'), subtype="html")
    msg.get_payload()[1].add_related(grafico, "image", "png", cid="<grafico1>")
    with open(adjunto, "rb") as f:
        msg.add_attachment(f.read(), maintype="application",
                           subtype="vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                           filename=os.path.basename(adjunto))
    with smtplib.SMTP("smtp.interno.example.com", 587, timeout=30) as s:
        s.starttls()
        s.login(os.environ["SMTP_USER"], os.environ["SMTP_PASSWORD"])
        s.send_message(msg)
```

**Qué representa:** un mensaje con texto alternativo, HTML con imagen incrustada (`cid:`) y adjunto Excel, enviado con TLS y credenciales inyectadas por el entorno (no en el código).

---

## 7. Comparación entre motores (fuentes para reportes)

| Reporte | PostgreSQL | Oracle |
|---|---|---|
| Historial de rendimiento | No hay repositorio integrado: `pg_stat_statements` + instantáneas propias (o extensiones/herramientas externas) | AWR (`DBA_HIST_*`, Diagnostics Pack) o Statspack |
| Historial de backups | Herramienta externa (pgBackRest/Barman) | `V$RMAN_*`, catálogo RMAN |
| Historial de tamaños | Recolección propia | Recolección propia; `DBA_HIST_TBSPC_SPACE_USAGE` (AWR, con licencia) |
| Informes integrados | — | Informes AWR/ASH/ADDM (con licencia) |
| Seguridad | `pg_roles`, `pg_hba_file_rules` | `DBA_USERS`, `DBA_*_PRIVS`, auditoría unificada |

---

## 8. Enfoque profesional DBA

- **Diseñar cada reporte para su audiencia**, con las excepciones primero y criterios explícitos.
- **Separar recolección, almacenamiento, análisis, presentación y distribución**; mantener un **repositorio DBA** con historia.
- **No ocultar lo que falta**: instancias sin datos visibles en el reporte.
- **Mostrar tendencias y proyecciones**, no solo fotografías.
- **Configurar umbrales** fuera del código y documentarlos.
- **Proteger la información** del reporte (difusión, permisos, retención) y no incluir datos de negocio.
- **Respetar las licencias** de Oracle (AWR/ASH).
- **Automatizar** la generación y distribución (S53D5) y **archivar** los reportes de cumplimiento.

---

## 9. Consideraciones técnicas

- **Las vistas de sistema** cambian entre versiones; las consultas deben contemplarlo.
- **Los tamaños en Oracle** pueden expresarse en bloques; el tamaño de bloque puede variar por tablespace.
- **Las proyecciones lineales** fallan ante cambios bruscos (cargas puntuales, purgas): revisarlas con criterio.
- **matplotlib** requiere el backend `Agg` en servidores y liberar las figuras.
- **El correo** tiene límites de tamaño y no es un canal adecuado para información sensible.
- **Excel** no admite fechas con zona horaria.
- **Las zonas horarias** deben ser coherentes en todo el proceso (recolectar en UTC, presentar en local, indicándolo).

---

## 10. Resumen conceptual

- Un **reporte DBA** presenta estado, evolución o cumplimiento del servicio para una audiencia concreta.
- Tipos: **inventario**, **capacidad**, **backups**, **pruebas de restauración/DR**, **replicación**, **rendimiento**, **seguridad**, **salud diaria**.
- Flujo: **recolección** → **repositorio DBA** (historia) → **análisis** (umbrales, tendencias, proyecciones) → **presentación** (Jinja2, openpyxl, matplotlib) → **distribución** (correo, portal).
- Buen reporte: **accionable**, **comparativo**, con **semáforos** y **criterios explícitos**, **completo** (muestra lo que falta), **fiable**.
- Cuidados: **licencias** de Oracle, **seguridad** de la información, **zonas horarias**, **compatibilidad** entre versiones.

---

## 11. Referencias y documentación

- [Jinja2 — Template Designer Documentation](https://jinja.palletsprojects.com/)
- [openpyxl — Documentación](https://openpyxl.readthedocs.io/)
- [matplotlib — Documentación](https://matplotlib.org/stable/)
- [Python — email: Examples](https://docs.python.org/3/library/email.examples.html)
- [Python — smtplib](https://docs.python.org/3/library/smtplib.html)
- [PostgreSQL — Aggregate Functions (regr_slope)](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [PostgreSQL — The Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [Oracle Database Reference — V$RMAN_BACKUP_JOB_DETAILS, DBA_TABLESPACE_USAGE_METRICS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
