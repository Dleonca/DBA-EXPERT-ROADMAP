# Semana 55 · Día 5 — Automatización e infraestructura como código: Versionado

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Versionado de herramientas, configuración y esquemas de base de datos; versiones de los propios motores
> **Tecnologías:** Git (etiquetas), Semantic Versioning 2.0.0, Conventional Commits, Keep a Changelog; Flyway/Liquibase (día 4); PostgreSQL y Oracle Database (políticas de versiones del fabricante).

---

## 1. Introducción

### 1.1 Definición

El **versionado** es la práctica de asignar **identificadores únicos y significativos** a los estados publicados de un producto (una herramienta, una configuración, un esquema de base de datos) para saber **qué** está desplegado **dónde**, **qué contiene** cada versión, **qué ha cambiado** entre versiones y si son **compatibles** entre sí. Se apoya en el control de versiones (Git) pero va más allá: una versión es un **compromiso** sobre un contenido concreto, inmutable, con un nombre, unas notas y un ciclo de vida.

### 1.2 Propósito

- **Reproducibilidad**: poder reconstruir y desplegar exactamente lo que estaba en producción en una fecha.
- **Trazabilidad**: relacionar un incidente con la versión desplegada (S52D5).
- **Comunicación**: el número de versión transmite el tipo de cambio (corrección, novedad, ruptura de compatibilidad).
- **Gestión de despliegues**: promover la **misma versión** por los entornos (desarrollo → pruebas → producción).
- **Vuelta atrás**: saber a qué versión volver.
- **Ciclo de vida de los motores**: conocer y planificar las versiones de PostgreSQL y Oracle en uso, su soporte y sus actualizaciones.

### 1.3 Importancia y contexto

Esta lección cierra la semana de control de versiones: los commits (día 1) y las ramas (día 2) registran la historia; los pull requests (día 3) controlan qué entra; las migraciones (día 4) versionan el esquema; el versionado da **nombre** a los estados publicados y los conecta con los despliegues. Para el DBA tiene además una dimensión propia: las **versiones de los motores** de base de datos, sus parches y su fin de soporte.

---

## 2. Fundamentos y conceptos

### 2.1 Versionado semántico (SemVer)

Formato **`MAYOR.MENOR.PARCHE`** (por ejemplo, `2.7.1`):

| Componente | Se incrementa cuando | Ejemplo en herramientas DBA |
|---|---|---|
| **MAYOR** | Hay cambios **incompatibles** | Cambian las opciones de un script o el formato de su salida; se elimina un endpoint de la API DBA |
| **MENOR** | Se añade funcionalidad **compatible** | Nuevo informe, nueva opción opcional, nuevo endpoint |
| **PARCHE** | Correcciones **compatibles** | Corrección de un error en `check_backups.py` |

- Versiones previas: `3.0.0-rc.1`, `3.0.0-beta.2`; metadatos de compilación: `3.0.0+20261215`.
- `0.y.z`: desarrollo inicial, sin garantía de estabilidad.
- La versión **mayor** comunica a los consumidores (otros scripts, pipelines, equipos) que deben revisar su integración.

### 2.2 Otros esquemas de versionado

| Esquema | Formato | Uso |
|---|---|---|
| **CalVer** (por fecha) | `2026.12`, `2026.12.15.1` | Configuración, migraciones, productos con publicación periódica |
| **Secuencial** | `V1`, `V2`, `V3` | Migraciones de esquema simples |
| **Por marca de tiempo** | `V20261215093000` | Migraciones con muchos autores en paralelo (reduce colisiones) |
| **Del fabricante** | PostgreSQL `17.2`; Oracle `19.25.0.0.0`, `23.6` | Motores de base de datos (sección 3.3) |

### 2.3 Etiquetas de Git

| Tipo | Creación | Características |
|---|---|---|
| **Ligera** | `git tag v2.7.1` | Solo un nombre para un commit |
| **Anotada** | `git tag -a v2.7.1 -m "..."` | Objeto propio con autor, fecha, mensaje; **recomendada para versiones** |
| **Firmada** | `git tag -s v2.7.1 -m "..."` | Anotada + firma criptográfica (verificable con `git tag -v`) |

- Las etiquetas no se envían con `git push` por defecto: `git push origin v2.7.1` o `--tags` / `--follow-tags`.
- Una etiqueta de versión **no se mueve** ni se reutiliza: si la versión tiene un error, se publica otra (`v2.7.2`).
- `git describe` produce identificadores como `v2.7.1-3-g9f2c1ab` (3 commits después de `v2.7.1`), útiles para versiones de desarrollo.

### 2.4 Changelog y notas de versión

Un **changelog** (registro de cambios) resume, por versión, lo que cambia para quien la usa:

```markdown
## [2.8.0] - 2026-12-15
### Añadido
- `check_backups.py`: soporte para RMAN mediante V$RMAN_BACKUP_JOB_DETAILS.
### Cambiado
- Umbral de alerta de antigüedad configurable por tier.
### Corregido
- `check_lag.py`: el lag NULL de réplicas desconectadas ya no se informa como 0.
```

**Conventional Commits** (`feat:`, `fix:`, `feat!:` / `BREAKING CHANGE:`) permite generar el changelog y calcular la siguiente versión automáticamente a partir de los mensajes de commit.

---

## 3. Arquitectura

### 3.1 Qué versiona el DBA

| Producto | Esquema de versión recomendado | Dónde se registra |
|---|---|---|
| **Herramientas y bibliotecas** (Bash, Python, API DBA) | SemVer | Etiquetas de Git, `pyproject.toml`, `--version` del programa |
| **Configuración de la plataforma** (perfiles de PostgreSQL, Patroni, pgBackRest, parámetros de Oracle) | CalVer o SemVer | Etiquetas de Git; registro de despliegue |
| **Esquema de una aplicación** | Versión de cada migración (día 4) + versión de la aplicación | Tabla de control de la herramienta (`flyway_schema_history`, `DATABASECHANGELOG`) |
| **Runbooks y documentación** | Versión y fecha de revisión en el propio documento | Git (S52D4) |
| **Imágenes y artefactos** (contenedores, paquetes) | SemVer + identificador de commit | Registro de contenedores / repositorio de artefactos |
| **Motores de base de datos** | Versión del fabricante | Inventario (CMDB), informes (S54D4) |

### 3.2 De la versión al despliegue

```text
 main ──●──●──●──●──●──●──►
              │        │
           v2.7.0    v2.8.0          ← etiquetas anotadas (versiones inmutables)
              │        │
              ▼        ▼
 Artefacto: dba-tools-2.8.0 (paquete Python / imagen / tarball) + checksum
              │
              ▼  Promoción de la MISMA versión
 Desarrollo (2.8.0) ──► Pruebas (2.8.0) ──► Producción (2.8.0)
              │
              ▼
 Registro de despliegue: versión, entorno, fecha, quién, cambio (CHG)
```

Principio clave: **construir una vez, desplegar muchas**. Lo que se probó es exactamente lo que llega a producción; no se reconstruye desde una rama distinta para cada entorno.

### 3.3 Versiones de los motores de base de datos

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Formato (actual) | `MAYOR.MENOR` (`17.2`); desde PG 10 el primer número es la versión mayor | `19.25.0.0.0` (19c con Release Update 25), `23.6` (23ai) |
| Versión mayor | Una al año (septiembre/octubre); nuevas funciones; **cambia el formato de almacenamiento** | Versiones de soporte prolongado (*Long Term Release*: 19c, 23ai) y de innovación |
| Versión menor / parche | Trimestral (y extraordinarias); **solo correcciones** y seguridad; mismo formato de datos | **Release Updates (RU)** trimestrales; antes existían además las *Release Update Revisions* (RUR), ya retiradas; *Monthly Recommended Patches* (MRP) con correcciones adicionales sobre los RU recientes |
| Actualización menor | Reemplazar binarios y reiniciar (leer las notas: a veces requieren pasos adicionales, como reindexar) | Aplicar con OPatch / imágenes *gold*, `datapatch` para el componente SQL |
| Actualización mayor | `pg_upgrade`, dump/restore o replicación lógica | AutoUpgrade (herramienta recomendada), DBUA, exportación/importación, GoldenGate |
| Soporte | 5 años por versión mayor | Según la política de soporte de Oracle (Premier, Extended, Sustaining) por versión |
| Comprobación | `SELECT version();`, `SHOW server_version_num;` | `V$INSTANCE.VERSION_FULL`, `DBA_REGISTRY_SQLPATCH`, `opatch lspatches` |

El DBA mantiene en el **inventario** la versión exacta de cada instancia y planifica:

- Aplicar las **versiones menores / RU** con regularidad (seguridad y correcciones).
- Actualizar las **versiones mayores** antes del **fin de soporte**.
- Registrar las versiones de las **extensiones** (PostgreSQL: `pg_extension.extversion`; actualizarlas con `ALTER EXTENSION ... UPDATE`) y de las **herramientas** asociadas (Patroni, pgBackRest, OPatch, clientes).

---

## 4. Funcionamiento interno

### 4.1 Compatibilidad entre esquema y aplicación

Durante un despliegue conviven versiones: el esquema se migra **antes** que la aplicación (o la aplicación se despliega gradualmente). Por eso:

| Regla | Aplicación |
|---|---|
| **Esquema N** debe funcionar con **aplicación N-1 y N** | Las migraciones solo añaden (expand); las eliminaciones van en versiones posteriores (contract, día 4) |
| La versión de la aplicación declara la **versión mínima de esquema** que necesita | Comprobación al arrancar: consultar la tabla de control de migraciones |
| La vuelta atrás de la aplicación **no** requiere revertir el esquema | Gracias a la compatibilidad hacia atrás |

### 4.2 Fijación de dependencias

Una herramienta solo es reproducible si sus **dependencias** también lo son:

| Ámbito | Mecanismo |
|---|---|
| Python | `requirements.txt` con versiones exactas (`psycopg[binary]==3.2.3`) o archivos de bloqueo (`uv.lock`, `poetry.lock`) con hashes |
| Acciones de CI | Versiones o hashes fijos (`actions/checkout@<sha>`) |
| Imágenes de contenedor | Etiqueta de versión exacta (`postgres:17.2`) o *digest* (`@sha256:...`), no `latest` |
| Roles de Ansible / colecciones | Versiones fijadas en `requirements.yml` (semana 56) |
| Paquetes del sistema | Versiones en la gestión de configuración / repositorios internos |

Las actualizaciones de dependencias se hacen **deliberadamente**, mediante PR (herramientas como Dependabot o Renovate los proponen automáticamente).

### 4.3 La versión dentro del producto

```python
# dbatools/__init__.py
__version__ = "2.8.0"
```

```bash
check_backups.py --version     # → check_backups 2.8.0 (commit 9f2c1ab)
```

Incluir la versión en el **registro** de cada ejecución (S53D4) y en las **cabeceras** de la API (día 5 de la semana 54) permite saber qué versión produjo un resultado o un error. Herramientas como `setuptools-scm` derivan la versión de las etiquetas de Git automáticamente.

### 4.4 Registro de despliegues

| Campo | Ejemplo |
|---|---|
| Producto | `dba-tools`, `config-patroni-erp`, `erp-db` |
| Versión | `2.8.0` / `2026.12.15` / migración `2026.12.15.2` |
| Entorno / destino | `produccion` / `pg-erp` |
| Fecha y hora | `2026-12-16T01:05:11Z` |
| Responsable / pipeline | `pipeline #4521`, aprobado por `dba.ruiz` |
| Cambio | `CHG-2026-0431` |
| Resultado | `OK` |

Con este registro (en el repositorio DBA, la herramienta de CI/CD o la CMDB) se responde "¿qué había en producción el 12 de diciembre a las 03:00?" durante un análisis post-incidente.

---

## 5. Conceptos técnicos importantes

### 5.1 Inmutabilidad de las versiones

- Una versión publicada **no cambia**: ni la etiqueta, ni el artefacto, ni el contenido.
- Los artefactos se acompañan de un **checksum** (SHA-256) y, opcionalmente, de una **firma**, que permiten verificar que lo desplegado es lo publicado (cadena de suministro).
- Las migraciones aplicadas tampoco cambian (día 4): ambos principios son el mismo.

### 5.2 Versionado de la configuración

| Práctica | Motivo |
|---|---|
| Configuración como plantillas + variables por entorno | Una única fuente; diferencias explícitas |
| Versión de la configuración desplegada registrada en el servidor (por ejemplo, comentario de cabecera en `postgresql.conf` con la versión/commit) | Saber qué hay en cada servidor sin buscar |
| Detección de desviaciones entre lo desplegado y lo versionado | Cambios manuales no registrados (semana 56: Ansible en modo comprobación) |

### 5.3 Ciclo de vida de versiones de herramientas propias

| Fase | Descripción |
|---|---|
| **Activa** | Recibe novedades y correcciones |
| **Mantenimiento** | Solo correcciones (por ejemplo, la mayor anterior durante una migración) |
| **Obsoleta** (*deprecated*) | Aviso de retirada con fecha; los consumidores deben migrar |
| **Retirada** | Ya no se soporta ni despliega |

Comunicar las **rupturas de compatibilidad** (versión mayor) con antelación y una guía de migración.

### 5.4 Política de actualizaciones de los motores

| Tipo | Frecuencia recomendada | Proceso |
|---|---|---|
| Menor PostgreSQL / RU Oracle | Trimestral (o según criticidad de seguridad) | Pruebas en no producción → réplicas/standby → switchover → primario antiguo (*rolling*, S47D5, S50) |
| Mayor PostgreSQL | Antes del fin de soporte; idealmente cada 1–2 versiones | Proyecto: compatibilidad, pruebas de rendimiento, `pg_upgrade` o replicación lógica, plan de vuelta atrás |
| Mayor Oracle | Hacia la siguiente versión de soporte prolongado | AutoUpgrade, pruebas (Real Application Testing con licencia), plan de vuelta atrás (Flashback/restore points) |

---

## 6. Ejemplos ilustrativos

### 6.1 Publicar una versión de las herramientas DBA

```bash
git switch main && git pull
# Actualizar CHANGELOG.md y la versión en pyproject.toml mediante un PR previo
git tag -a v2.8.0 -m "dba-tools 2.8.0: soporte RMAN en check_backups; umbrales por tier"
git push origin v2.8.0
```

```yaml
# .github/workflows/release.yml (extracto): se ejecuta al publicar una etiqueta v*
on:
  push:
    tags: ["v*.*.*"]
jobs:
  publicar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python -m pip install build && python -m build      # genera dist/*.whl y *.tar.gz
      - run: sha256sum dist/* > dist/SHA256SUMS
      # Publicar en el repositorio interno de paquetes y crear la release con las notas del CHANGELOG
```

**Qué representa:** la versión se declara con una etiqueta anotada; el pipeline construye el artefacto **una sola vez** a partir de ella, con checksums, para desplegarlo después en todos los entornos.

### 6.2 Versionado de configuración desplegada

```text
# postgresql.conf — perfil erp
# Gestionado por Ansible · config-plataforma v2026.12.15 (commit 41d07e3) · NO EDITAR A MANO
shared_buffers = 32GB
work_mem = 32MB
...
```

**Qué representa:** cualquier persona que abra el archivo en el servidor sabe qué versión de la configuración está aplicada y de dónde procede; un cambio manual se detectaría como desviación.

### 6.3 Comprobación de la versión mínima del esquema al arrancar

```python
import psycopg

ESQUEMA_MINIMO = (2026, 12, 15, 1)

def version_esquema(conn) -> tuple[int, ...]:
    v = conn.execute("""SELECT version FROM flyway_schema_history
                        WHERE success AND version IS NOT NULL
                        ORDER BY installed_rank DESC LIMIT 1""").fetchone()[0]
    return tuple(int(x) for x in v.split("."))

with psycopg.connect("service=erp") as conn:
    actual = version_esquema(conn)
    if actual < ESQUEMA_MINIMO:
        raise SystemExit(f"Esquema {actual} anterior al mínimo requerido {ESQUEMA_MINIMO}")
```

**Qué representa:** la aplicación (o una herramienta) se niega a funcionar sobre un esquema demasiado antiguo, en lugar de fallar más tarde con errores confusos. (Simplificación: se toma la última migración aplicada por orden de instalación.)

### 6.4 Inventario de versiones de los motores

```sql
-- PostgreSQL
SELECT current_setting('server_version')     AS version,
       current_setting('server_version_num') AS version_num,
       (SELECT string_agg(extname || ' ' || extversion, ', ' ORDER BY extname) FROM pg_extension) AS extensiones;
```

```sql
-- Oracle
SELECT instance_name, version_full FROM v$instance;

SELECT patch_id, action, status, description, action_time
FROM   dba_registry_sqlpatch
ORDER  BY action_time DESC
FETCH FIRST 5 ROWS ONLY;
```

```text
Instancia   Motor       Versión       Fin de soporte*   Estado
----------  ----------  ------------  ----------------  ------------------------------
pg-erp      PostgreSQL  17.2          2029-11           OK
pg-crm      PostgreSQL  13.18         2025-11           ROJO: fuera de soporte
pg-bi       PostgreSQL  16.4          2028-11           ÁMBAR: menor pendiente (16.6)
ORCL        Oracle      19.25.0.0.0   según política   ÁMBAR: RU de 2 trimestres atrás
* Según la política publicada por cada proyecto/fabricante; verificar las fechas vigentes.
```

**Qué representa:** las consultas que alimentan el informe de versiones (S54D4), con semáforos por soporte y por actualizaciones pendientes. Las fechas de fin de soporte deben tomarse de las páginas oficiales de cada proyecto o fabricante.

### 6.5 Mensajes de commit convencionales y versión resultante

```text
fix(check_lag): tratar lag NULL de réplicas desconectadas como crítico       → 2.7.1 (parche)
feat(check_backups): soporte para RMAN                                        → 2.8.0 (menor)
feat(api)!: renombrar /v1/backups a /v1/instancias/{id}/backups

BREAKING CHANGE: los clientes de la ruta antigua deben actualizarse.          → 3.0.0 (mayor)
```

**Qué representa:** el tipo de commit determina el incremento de versión y alimenta el changelog de forma automática (herramientas como semantic-release o release-please).

---

## 7. Comparación entre motores (versiones y parches)

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Identificación | `server_version` / `server_version_num` | `VERSION_FULL`, `DBA_REGISTRY_SQLPATCH`, OPatch |
| Parches de corrección | Versiones menores acumulativas | Release Updates trimestrales (+ parches individuales) |
| Aplicación de parches | Binarios nuevos + reinicio | OPatch / imágenes *gold* + `datapatch` |
| Actualización mayor | `pg_upgrade`, replicación lógica | AutoUpgrade, DBUA, Data Pump |
| Actualización con mínima parada | Réplicas + switchover (menores); replicación lógica (mayores) | Rolling en RAC (RU), Data Guard (transient logical standby / rolling upgrade), GoldenGate |
| Extensiones / componentes | `pg_extension.extversion` | `DBA_REGISTRY` (componentes) |

---

## 8. Enfoque profesional DBA

- **Versionar con SemVer** las herramientas y API; **CalVer** o similar para configuración; versiones de migración para esquemas.
- **Etiquetas anotadas inmutables** y **changelog** por versión.
- **Construir una vez y promover** la misma versión por todos los entornos.
- **Fijar dependencias** (paquetes, imágenes, acciones) y actualizarlas deliberadamente.
- **Exponer la versión** en los programas, los logs, la configuración desplegada y la API.
- **Registrar los despliegues** para la trazabilidad.
- **Mantener la compatibilidad** entre esquema y aplicación (N-1).
- **Gestionar el ciclo de vida de los motores**: inventario de versiones, parches trimestrales, actualizaciones mayores antes del fin de soporte.

---

## 9. Consideraciones técnicas

- **Mover o reutilizar una etiqueta** rompe la reproducibilidad y la confianza.
- **`latest`** en imágenes y dependencias sin fijar produce despliegues no reproducibles.
- **SemVer** depende de una definición clara de la "interfaz pública" de cada herramienta.
- **Las versiones menores de PostgreSQL** pueden incluir pasos posteriores (reindexar, etc.) indicados en sus notas.
- **Los RU de Oracle** requieren `datapatch` además de los binarios.
- **Las fechas de fin de soporte** cambian: consultarlas en fuentes oficiales.
- **Las extensiones** tienen su propio ciclo de versiones, ligado a la versión mayor del servidor.

---

## 10. Resumen conceptual

- El **versionado** da nombres **inmutables** y significativos a los estados publicados, para **reproducir**, **trazar**, **comunicar**, **desplegar** y **revertir**.
- **SemVer** (`MAYOR.MENOR.PARCHE`) comunica compatibilidad; **CalVer** y marcas de tiempo sirven para configuración y migraciones.
- **Etiquetas anotadas** de Git, **changelog**, **Conventional Commits**, **construir una vez y promover**, **fijar dependencias**, **registro de despliegues**.
- **Compatibilidad N-1** entre esquema y aplicación (expand/contract).
- **Versiones de los motores**: PostgreSQL (mayores anuales, menores trimestrales, 5 años de soporte) y Oracle (RU trimestrales, versiones de soporte prolongado); inventario, parches regulares y actualizaciones planificadas.
- La semana 55 completa la base de **infraestructura como código** del DBA: Git, ramas, pull requests, migraciones y versionado.

---

## 11. Referencias y documentación

- [Semantic Versioning 2.0.0](https://semver.org/lang/es/)
- [Calendar Versioning](https://calver.org/)
- [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
- [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/)
- [Git — git-tag](https://git-scm.com/docs/git-tag)
- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- [PostgreSQL — pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
- [Oracle — Database Upgrade Guide (AutoUpgrade)](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle — Release Schedule of Current Database Releases (My Oracle Support, Doc ID 742060.1)](https://support.oracle.com/)
