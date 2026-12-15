# Semana 57 · Día 2 — Contenedores, orquestación y monitoreo: Imágenes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Imágenes de contenedor: estructura, construcción, distribución y seguridad, aplicadas a PostgreSQL y Oracle
> **Tecnologías:** Docker Engine 24+ con BuildKit, formato de imagen OCI, Docker Hub, Oracle Container Registry, registros privados; escáneres (Trivy, Grype), firmas (cosign). Las etiquetas y variantes de las imágenes cambian con el tiempo.

---

## 1. Introducción

### 1.1 Definición

Una **imagen** de contenedor es un **paquete inmutable** que contiene todo lo necesario para ejecutar un proceso: un sistema de archivos (binarios, bibliotecas, configuración) organizado en **capas**, más **metadatos** (comando de arranque, variables de entorno, usuario, puertos, señal de parada, volúmenes declarados). Se identifica por un **nombre y etiqueta** (`postgres:17.2`) y, de forma inequívoca, por un **digest** criptográfico (`postgres@sha256:...`). Las imágenes se construyen a partir de un **Dockerfile** y se distribuyen mediante **registros**.

### 1.2 Propósito

- **Empaquetar** una versión exacta de la base de datos o de una herramienta, con sus dependencias.
- **Reproducir** el mismo entorno en desarrollo, CI, pruebas y producción ("construir una vez, desplegar muchas", S55D5).
- **Extender** imágenes oficiales con lo que la organización necesita (extensiones de PostgreSQL, configuración, herramientas, certificados de la CA interna).
- **Controlar** qué software se ejecuta (origen, vulnerabilidades, firmas).

### 1.3 Importancia y contexto

La imagen determina **qué versión** del motor se ejecuta, **con qué bibliotecas** (incluida la de localización, que afecta a la ordenación de texto y a los índices) y **con qué superficie de ataque**. Para el DBA, elegir, construir y mantener imágenes es equivalente a gestionar la instalación del software de base de datos en servidores tradicionales. Esta lección se apoya en Docker (día 1) y prepara volúmenes (día 3), redes (día 4) y Compose (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Capas

```text
 Imagen postgres:17.2 (simplificado)
 ┌──────────────────────────────────────────┐
 │ Capa 6: docker-entrypoint.sh, metadatos  │
 │ Capa 5: paquetes postgresql-17           │   solo lectura
 │ Capa 4: locales, gosu, dependencias      │   compartidas entre imágenes
 │ Capa 1-3: imagen base debian:bookworm    │
 └──────────────────────────────────────────┘
          + capa de escritura del contenedor   ← cambios en tiempo de ejecución (efímera)
```

- Cada instrucción del Dockerfile que modifica el sistema de archivos crea una **capa**.
- Las capas son **inmutables** y se **comparten**: diez imágenes basadas en `debian:bookworm` almacenan esa base una sola vez.
- El contenedor añade una **capa de escritura** (copy-on-write, controlador `overlay2`). Escribir en ella es más lento y se pierde al eliminar el contenedor: los datos de la base de datos deben ir en **volúmenes** (día 3).

### 2.2 Nombres, etiquetas y digests

| Forma | Ejemplo | Característica |
|---|---|---|
| Etiqueta mayor | `postgres:17` | **Flotante**: apunta a la última 17.x; cambia con cada versión menor |
| Etiqueta menor | `postgres:17.2` | Apunta a la 17.2, pero puede reconstruirse (parches de la imagen base) |
| Etiqueta con variante | `postgres:17.2-bookworm`, `postgres:17.2-alpine` | Distribución base explícita |
| `latest` | `postgres:latest` | La más reciente: **cambia de versión mayor** sin aviso |
| **Digest** | `postgres@sha256:3f1e...` | **Inmutable**: identifica exactamente un contenido |

Para producción y CI reproducible: etiqueta precisa **y** digest (o etiqueta interna inmutable); nunca `latest`.

### 2.3 Registros

| Registro | Uso |
|---|---|
| **Docker Hub** | Imágenes oficiales (`postgres`, `debian`), de editores y de la comunidad; límites de descargas para usuarios anónimos |
| **Oracle Container Registry** (`container-registry.oracle.com`) | Imágenes de Oracle Database, Oracle Linux, Instant Client, ORDS, GoldenGate...; algunas requieren iniciar sesión y aceptar la licencia |
| **GitHub Container Registry, Quay, registros de las nubes** (ECR, ACR, Artifact Registry, OCIR) | Públicos o privados |
| **Registro privado** (Harbor, Nexus, Artifactory, GitLab) | Imágenes internas, réplica de imágenes externas, escaneo, políticas |

Buena práctica: **replicar** (*mirror*) las imágenes externas aprobadas en el registro interno, para no depender de la disponibilidad de terceros y aplicar controles.

### 2.4 Dockerfile: instrucciones principales

| Instrucción | Función |
|---|---|
| `FROM` | Imagen base |
| `RUN` | Ejecutar comandos durante la construcción (crea capa) |
| `COPY` / `ADD` | Copiar archivos a la imagen (`COPY` preferible; `ADD` también descomprime y descarga) |
| `ENV` | Variables de entorno |
| `ARG` | Variables solo de construcción |
| `USER` | Usuario de ejecución |
| `WORKDIR` | Directorio de trabajo |
| `EXPOSE` | Documenta puertos (no los publica) |
| `VOLUME` | Declara directorios de datos (se montan volúmenes anónimos si no se indica otro) |
| `ENTRYPOINT` / `CMD` | Programa de arranque y argumentos por defecto |
| `HEALTHCHECK` | Comprobación de salud |
| `STOPSIGNAL` | Señal de parada (PostgreSQL: `SIGINT`) |
| `LABEL` | Metadatos (versión, origen, responsable) |

---

## 3. Arquitectura

### 3.1 La imagen oficial de PostgreSQL

| Elemento | Comportamiento |
|---|---|
| Variantes | Debian (glibc) y Alpine (musl) |
| Usuario | `postgres` (UID 999 en Debian; 70 en Alpine) |
| `ENTRYPOINT` | `docker-entrypoint.sh`: si el directorio de datos está **vacío**, ejecuta `initdb`, aplica `POSTGRES_*` y los scripts de `/docker-entrypoint-initdb.d/` (`.sh`, `.sql`, `.sql.gz`); después arranca `postgres` como PID 1 |
| `CMD` | `postgres` (se pueden añadir `-c parametro=valor`) |
| Variables | `POSTGRES_PASSWORD` (o `_FILE`), `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_INITDB_ARGS` (por ejemplo, `--data-checksums`, `--locale`), `PGDATA` |
| `STOPSIGNAL` | `SIGINT` |
| Datos | `VOLUME` en el directorio de datos (la ruta cambia según la versión mayor de la imagen; consultar su documentación) |

Los scripts de inicialización **solo se ejecutan la primera vez** (directorio de datos vacío): no sirven para cambios posteriores.

### 3.2 Imágenes de Oracle Database

| Fuente | Características |
|---|---|
| **Oracle Container Registry** | Imágenes precompiladas de Enterprise (19c, 21c...) y Free (23ai); aceptación de licencia para Enterprise |
| **Dockerfiles oficiales** (`oracle/docker-images`) | Construcción propia a partir de los instaladores de Oracle; permite elegir versión, edición y parches |
| **Imágenes de la comunidad** para Oracle Database Free | Pensadas para desarrollo y CI (arranque más rápido, variantes reducidas) |

Particularidades: tamaño de varios GB, creación de la base de datos en el primer arranque (minutos) salvo imágenes con base de datos precreada, scripts de inicialización propios de cada imagen (directorios de *setup* y *startup*), y aplicación de parches (RU) mediante **reconstrucción** de la imagen, no dentro del contenedor.

### 3.3 Imágenes propias del equipo DBA

| Imagen | Contenido |
|---|---|
| `dba/postgres:17.2-ext` | Imagen oficial + extensiones aprobadas (pg_stat_statements está incluido; pgaudit, pg_partman, pgvector...), certificados de la CA interna, configuración base |
| `dba/pgbackrest` | Cliente pgBackRest para tareas de backup en contenedores |
| `dba/herramientas` | Python + psycopg + python-oracledb + scripts del equipo (S53–S54) |
| `dba/ci-migraciones` | Flyway/Liquibase + clientes para pipelines (S55D4) |

Se construyen en CI desde un repositorio, se etiquetan con la versión (S55D5), se escanean y se publican en el registro interno.

---

## 4. Funcionamiento interno

### 4.1 Construcción y caché

- BuildKit (motor de construcción actual) reutiliza **capas en caché** si la instrucción y sus entradas no han cambiado.
- **Orden de las instrucciones**: lo que cambia poco primero (paquetes del sistema), lo que cambia a menudo al final (scripts, configuración), para aprovechar la caché.
- `.dockerignore` excluye del contexto de construcción archivos innecesarios o sensibles (`.git`, dumps, secretos).
- **Construcciones multietapa** (*multi-stage*): una etapa con compiladores para construir (por ejemplo, una extensión de PostgreSQL desde el código fuente) y una etapa final que solo copia el resultado, sin herramientas de compilación.

### 4.2 La biblioteca de localización y la ordenación (collation)

PostgreSQL delega la ordenación de texto (con el proveedor `libc`) en la biblioteca C del sistema:

| Riesgo | Consecuencia |
|---|---|
| Cambiar de variante **Debian (glibc)** a **Alpine (musl)** | musl no implementa las ordenaciones locales de glibc: resultados de `ORDER BY` distintos; no apto para datos existentes con locales distintas de `C` |
| Cambiar la imagen base a una versión con **otra versión de glibc** (por ejemplo, glibc 2.28 cambió muchas reglas de ordenación) | Índices sobre texto **inconsistentes** (corrupción lógica de índices: búsquedas que no encuentran filas, restricciones únicas no garantizadas) |

Prevención:

- Mantener la **misma variante y versión de base** para un directorio de datos existente.
- Considerar el proveedor **ICU** o el proveedor integrado (`builtin`, PostgreSQL 17+, con `C.UTF-8`) al crear clústeres nuevos, y vigilar las advertencias de versión de collation (`pg_database.datcollversion`, `ALTER DATABASE ... REFRESH COLLATION VERSION` tras reindexar).
- Tras un cambio de imagen base que afecte a glibc: **reindexar** los índices sobre texto.

### 4.3 Imágenes y versiones de PostgreSQL

- Cambiar la **versión menor** (17.1 → 17.2) es cambiar la imagen y reiniciar: el formato de datos es compatible.
- Cambiar la **versión mayor** (16 → 17) **no** funciona apuntando la imagen nueva al directorio de datos antiguo: requiere `pg_upgrade` (con ambos binarios disponibles), dump/restore o replicación lógica (S55D5). Usar `postgres:latest` o una etiqueta mayor flotante puede provocar este error al recrear el contenedor.

### 4.4 Cadena de suministro

| Control | Herramienta / práctica |
|---|---|
| Origen de confianza | Imágenes oficiales, de editores verificados o internas; registro interno con réplica |
| Vulnerabilidades | Escaneo (Trivy, Grype, escáner del registro) en CI y periódicamente |
| Inventario de componentes | SBOM (*Software Bill of Materials*: `docker sbom`, Syft) |
| Integridad y autoría | Firmas (cosign / Sigstore, Notary) y verificación al desplegar |
| Inmutabilidad | Digests; etiquetas internas no reutilizables |
| Actualización | Reconstrucción periódica para incorporar parches de la base; reconstrucción con cada versión menor del motor |

---

## 5. Conceptos técnicos importantes

### 5.1 Buenas prácticas de Dockerfile para bases de datos

| Práctica | Motivo |
|---|---|
| Partir de la **imagen oficial** del motor | Mantenida, probada, con el entrypoint estándar |
| **Fijar** la etiqueta base (y opcionalmente el digest) | Reproducibilidad |
| Instalar extensiones de los **repositorios oficiales** (PGDG) con versión fijada | Compatibilidad con la versión del servidor |
| **No incluir secretos** en la imagen (ni en `ENV`, ni en `ARG`, ni en archivos copiados) | Las capas e historial de la imagen son legibles por quien tenga la imagen |
| **No incluir datos** en la imagen | Las imágenes no son un mecanismo de almacenamiento ni de backup |
| Mantener el **usuario sin privilegios** | Seguridad |
| `HEALTHCHECK` con `pg_isready` | Detección de estado (también configurable en Compose/Kubernetes) |
| Limpiar cachés de paquetes en la misma capa `RUN` | Tamaño |
| `LABEL` con versión, origen y propietario | Trazabilidad |

### 5.2 Configuración: en la imagen o en tiempo de ejecución

| Opción | Uso |
|---|---|
| Argumentos `-c parametro=valor` | Parámetros puntuales |
| Archivo de configuración montado (`-c config_file=/etc/postgresql/postgresql.conf`) | Configuración completa gestionada fuera de la imagen |
| Archivo de configuración incluido en la imagen | Valores base comunes a todos los despliegues |
| `ALTER SYSTEM` (persistido en `postgresql.auto.conf` del volumen) | Ajustes de la instancia |

Regla: la imagen contiene **software y valores base**; lo **específico de cada despliegue** (memoria, conexiones, secretos) se aplica al ejecutar.

### 5.3 Tamaño y superficie

| Variante | Tamaño | Consideraciones |
|---|---|---|
| Debian completa | Mayor | glibc, herramientas de diagnóstico |
| Debian *slim* | Menor | Menos utilidades |
| Alpine | Mucho menor | musl (problemas de collation), diferencias de comportamiento |
| *Distroless* / mínimas | Mínimo | Sin shell: más seguras, más difíciles de depurar |

Para bases de datos, la estabilidad y la compatibilidad (glibc, locales) pesan más que el tamaño.

---

## 6. Ejemplos ilustrativos

### 6.1 Imagen de PostgreSQL con extensiones

```dockerfile
# Dockerfile — dba/postgres:17.2-ext
FROM postgres:17.2-bookworm

LABEL org.opencontainers.image.title="postgres-ext" \
      org.opencontainers.image.version="17.2-ext.3" \
      org.opencontainers.image.vendor="Equipo DBA"

# Extensiones desde el repositorio PGDG (ya configurado en la imagen oficial basada en Debian)
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      postgresql-17-pgaudit \
      postgresql-17-partman \
      postgresql-17-pgvector \
 && rm -rf /var/lib/apt/lists/*

# CA interna para conexiones TLS salientes (sin claves privadas)
COPY ca-interna.crt /usr/local/share/ca-certificates/ca-interna.crt
RUN update-ca-certificates

# Configuración inicial: solo se aplica al crear el clúster (directorio de datos vacío)
COPY initdb/ /docker-entrypoint-initdb.d/

HEALTHCHECK --interval=10s --timeout=5s --retries=5 CMD pg_isready -U postgres -q || exit 1
```

```sql
-- initdb/01_extensiones.sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS pgaudit;
```

**Qué representa:** la imagen oficial extendida con extensiones aprobadas de los paquetes PGDG, la CA interna y scripts de inicialización. `shared_preload_libraries` (necesario para `pg_stat_statements` y `pgaudit`) se configura al ejecutar (`-c shared_preload_libraries=...`). Los nombres de los paquetes dependen de la versión de PostgreSQL y del repositorio.

### 6.2 Construcción, escaneo y publicación en CI

```bash
IMG=registro.interno.example.com/dba/postgres
VER=17.2-ext.3

docker build --pull -t "$IMG:$VER" .
trivy image --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed "$IMG:$VER"
docker push "$IMG:$VER"
docker buildx imagetools inspect "$IMG:$VER" --format '{{json .Manifest.Digest}}'   # digest publicado
cosign sign --key cosign.key "$IMG@sha256:<digest>"                              # firma (clave gestionada como secreto)
```

**Qué representa:** la imagen se construye con la base actualizada (`--pull`), se bloquea si tiene vulnerabilidades críticas o altas con corrección disponible, se publica en el registro interno y se firma por digest. (Las opciones exactas de cada herramienta dependen de su versión.)

### 6.3 Extensión compilada con construcción multietapa

```dockerfile
FROM postgres:17.2-bookworm AS build
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential postgresql-server-dev-17 git ca-certificates
RUN git clone --depth 1 --branch v1.2.0 https://github.com/ejemplo/mi_extension.git /src \
 && make -C /src && make -C /src install DESTDIR=/out

FROM postgres:17.2-bookworm
COPY --from=build /out/usr/share/postgresql/17/extension/ /usr/share/postgresql/17/extension/
COPY --from=build /out/usr/lib/postgresql/17/lib/        /usr/lib/postgresql/17/lib/
```

**Qué representa:** la extensión se compila en una etapa con herramientas de desarrollo y solo los archivos resultantes pasan a la imagen final, que no contiene compiladores. (El repositorio y la versión son ilustrativos; las rutas dependen de la versión de PostgreSQL de la imagen.)

### 6.4 Imagen de Oracle Database construida con los scripts oficiales

```bash
git clone https://github.com/oracle/docker-images.git
cd docker-images/OracleDatabase/SingleInstance/dockerfiles
# Copiar el instalador descargado de Oracle (con licencia) al directorio de la versión, por ejemplo 19.3.0/
./buildContainerImage.sh -v 19.3.0 -e          # -e: Enterprise Edition
docker images | grep oracle/database
```

**Qué representa:** la construcción de una imagen de Oracle a partir de los instaladores oficiales, útil cuando se necesita una versión o edición concreta; las opciones del script, las versiones soportadas y el proceso para incorporar parches (RU) se describen en el repositorio y cambian con el tiempo.

### 6.5 Detectar un problema de collation tras cambiar de imagen

```sql
-- Advertencias de versión de collation de las bases de datos (PostgreSQL 15+)
SELECT datname, datcollversion,
       pg_database_collation_actual_version(oid) AS version_actual
FROM   pg_database
WHERE  datcollversion IS DISTINCT FROM pg_database_collation_actual_version(oid);
```

```sql
-- Tras reindexar los índices afectados:
REINDEX DATABASE CONCURRENTLY erp;            -- PostgreSQL 12+ (no reindexa catálogos de forma concurrente)
ALTER DATABASE erp REFRESH COLLATION VERSION;
```

**Qué representa:** si la versión de la biblioteca de ordenación del contenedor difiere de la registrada cuando se creó la base de datos, PostgreSQL lo detecta; la corrección es reindexar los índices sobre texto y actualizar la versión registrada.

---

## 7. Imágenes de PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Origen oficial | Docker Hub (imagen "oficial" mantenida por Docker y la comunidad) | Oracle Container Registry; Dockerfiles en GitHub |
| Tamaño | ~150–450 MB según variante | Varios GB |
| Versionado | Etiquetas por versión mayor/menor y base | Etiquetas por versión (y RU, en algunas imágenes) |
| Extensiones / opciones | Paquetes PGDG añadidos en una imagen derivada | Opciones de la edición; parches con reconstrucción |
| Inicialización | `/docker-entrypoint-initdb.d/` | Directorios de scripts propios de la imagen (*setup*/*startup*) |
| Licencia | Libre | Aceptación de licencia; condiciones de uso y soporte |

---

## 8. Enfoque profesional DBA

- **Usar imágenes oficiales** como base y construir **imágenes internas** con lo necesario (extensiones, CA, herramientas).
- **Fijar etiquetas precisas y digests**; nunca `latest`; cuidado con las etiquetas mayores flotantes.
- **Mantener la variante y la base** de la imagen para directorios de datos existentes (collation); reindexar si cambia glibc.
- **Tratar el cambio de versión mayor** como una actualización (`pg_upgrade`, etc.), no como un cambio de etiqueta.
- **Sin secretos ni datos** en las imágenes.
- **Escanear, generar SBOM, firmar** y publicar en un registro interno.
- **Reconstruir periódicamente** para incorporar parches.

---

## 9. Consideraciones técnicas

- **Las capas e historial** de una imagen exponen todo lo que se copió o definió en ella.
- **Las etiquetas** pueden moverse; solo el digest garantiza el contenido.
- **Alpine (musl)** y los cambios de glibc afectan a la ordenación de texto y a los índices.
- **Los scripts de `/docker-entrypoint-initdb.d/`** solo se ejecutan con el directorio de datos vacío.
- **La ruta de datos y las variables** de la imagen oficial pueden cambiar entre versiones mayores de la imagen.
- **Las imágenes de Oracle** son grandes y su construcción requiere los instaladores con licencia.
- **Los límites de descarga** de Docker Hub pueden afectar a la CI sin un registro espejo.

---

## 10. Resumen conceptual

- Una **imagen** es un paquete **inmutable por capas** con metadatos; se identifica por **etiqueta** y por **digest**.
- Se construye con un **Dockerfile** (`FROM`, `RUN`, `COPY`, `ENV`, `USER`, `ENTRYPOINT`/`CMD`, `HEALTHCHECK`, `STOPSIGNAL`), con **caché**, **`.dockerignore`** y **multietapa**.
- **Imagen oficial de PostgreSQL**: entrypoint con inicialización (`POSTGRES_*`, `/docker-entrypoint-initdb.d/`), `STOPSIGNAL SIGINT`, variantes Debian/Alpine. **Oracle**: Oracle Container Registry y Dockerfiles oficiales.
- Riesgos DBA: **etiquetas flotantes** (cambios de versión mayor), **collation** (musl, versiones de glibc), **secretos** en capas.
- **Cadena de suministro**: registro interno, escaneo, SBOM, firmas, reconstrucción periódica.

---

## 11. Referencias y documentación

- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Hub — postgres (documentación de la imagen oficial)](https://hub.docker.com/_/postgres)
- [Oracle — docker-images: Oracle Database container images](https://github.com/oracle/docker-images/tree/main/OracleDatabase/SingleInstance)
- [PostgreSQL — Collation Support](https://www.postgresql.org/docs/current/collation.html)
- [PostgreSQL Wiki — Locale data changes (glibc 2.28)](https://wiki.postgresql.org/wiki/Locale_data_changes)
- [Trivy](https://trivy.dev/)
- [Sigstore — cosign](https://docs.sigstore.dev/)
