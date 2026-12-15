# Semana 57 · Día 1 — Contenedores, orquestación y monitoreo: Docker

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Docker y los contenedores: fundamentos y consideraciones para bases de datos
> **Tecnologías:** Docker Engine 24+ (con containerd y runc), Docker Desktop, Podman 4+ como alternativa compatible; imagen oficial `postgres` (Docker Hub) e imágenes de Oracle Database (Oracle Container Registry). El soporte del fabricante para ejecutar bases de datos en contenedores depende de la versión y la plataforma.

---

## 1. Introducción

### 1.1 Definición

Un **contenedor** es un **proceso** (o grupo de procesos) del sistema operativo que se ejecuta **aislado** del resto del sistema mediante funciones del núcleo de Linux (**namespaces** y **cgroups**), con su propio sistema de archivos construido a partir de una **imagen**. **Docker** es la plataforma que popularizó los contenedores: proporciona el formato de imágenes, las herramientas para construirlas y distribuirlas, y el motor que las ejecuta.

A diferencia de una **máquina virtual**, un contenedor **no** tiene su propio núcleo: comparte el del anfitrión. Por eso arranca en segundos y consume pocos recursos adicionales.

### 1.2 Propósito

Para el DBA, los contenedores son útiles para:

- **Entornos de desarrollo y pruebas** reproducibles (una base de datos PostgreSQL u Oracle en segundos).
- **Integración continua**: bases de datos efímeras para probar migraciones y scripts (S55D3).
- **Laboratorios** de alta disponibilidad, replicación, backups y recuperación.
- **Herramientas** empaquetadas (pgBackRest, exporters de monitorización, PgBouncer, utilidades).
- **Producción** en plataformas orquestadas (Kubernetes con operadores, semanas 58–59), con las precauciones adecuadas.

### 1.3 Importancia y contexto

El Mes 14 trata contenedores (esta semana), Kubernetes (58), operadores de PostgreSQL (59) y observabilidad (60). Las bases de datos son el caso **más delicado** de los contenedores: son **con estado**, sensibles al almacenamiento, a la memoria compartida, a las señales de parada y a la red. Esta semana cubre Docker (hoy), imágenes (día 2), volúmenes (día 3), redes (día 4) y Compose (día 5), siempre desde el punto de vista de la base de datos.

---

## 2. Fundamentos y conceptos

### 2.1 Contenedor frente a máquina virtual

| Aspecto | Máquina virtual | Contenedor |
|---|---|---|
| Aislamiento | Hipervisor; núcleo propio | Namespaces y cgroups; núcleo compartido |
| Arranque | Minutos | Segundos |
| Sobrecarga | Sistema operativo completo | Casi nula (un proceso) |
| Imagen | GB (SO completo) | MB a pocos GB |
| Seguridad | Aislamiento fuerte | Más débil (núcleo compartido); se refuerza con usuarios no root, seccomp, SELinux/AppArmor, *rootless* |
| Sistema operativo | Cualquiera | Mismo núcleo (contenedores Linux en Linux; en Windows/macOS, Docker Desktop usa una VM Linux) |

### 2.2 Bloques de construcción del núcleo

| Mecanismo | Función |
|---|---|
| **Namespaces** | Aíslan lo que el proceso **ve**: `pid` (procesos), `net` (red), `mnt` (montajes), `uts` (nombre de host), `ipc` (memoria compartida System V, semáforos), `user` (usuarios), `cgroup` |
| **cgroups** | Limitan y contabilizan lo que el proceso **usa**: CPU, memoria, E/S, número de procesos |
| **Sistema de archivos por capas** (overlay2) | Imagen de solo lectura + capa de escritura propia del contenedor (día 2) |
| **Capabilities, seccomp, SELinux/AppArmor** | Restringen privilegios y llamadas al sistema |

### 2.3 Componentes de Docker

```text
 docker (CLI) ──API REST──► dockerd (Docker Engine)
                               │  imágenes, redes, volúmenes, construcción
                               ▼
                           containerd (ciclo de vida de contenedores)
                               ▼
                           runc (crea el contenedor: namespaces + cgroups; estándar OCI)
```

| Concepto | Descripción |
|---|---|
| **Imagen** | Plantilla inmutable por capas (día 2) |
| **Contenedor** | Instancia en ejecución (o detenida) de una imagen, con su capa de escritura |
| **Registro** | Almacén de imágenes (Docker Hub, Oracle Container Registry, registros privados) |
| **Volumen** | Almacenamiento persistente gestionado fuera del contenedor (día 3) |
| **Red** | Conectividad entre contenedores y con el exterior (día 4) |
| **OCI** (*Open Container Initiative*) | Estándares de formato de imagen y de ejecución: las imágenes funcionan con Docker, Podman, containerd, Kubernetes |

### 2.4 Comandos fundamentales

| Comando | Función |
|---|---|
| `docker run [opciones] imagen` | Crear y arrancar un contenedor |
| `docker ps [-a]` | Contenedores en ejecución (o todos) |
| `docker logs [-f] <c>` | Salida estándar y de error del contenedor |
| `docker exec -it <c> <cmd>` | Ejecutar un comando dentro de un contenedor en marcha |
| `docker stop <c>` / `docker start <c>` | Detener / arrancar |
| `docker rm <c>` | Eliminar el contenedor (no sus volúmenes con nombre) |
| `docker inspect <c>` | Configuración completa en JSON |
| `docker stats` | Consumo de CPU, memoria, red y E/S |
| `docker top <c>` | Procesos del contenedor |
| `docker cp` | Copiar archivos entre contenedor y anfitrión |

---

## 3. Arquitectura: la base de datos dentro de un contenedor

### 3.1 Qué hay que tener en cuenta

```text
 Contenedor "pg"
 ┌───────────────────────────────────────────────┐
 │ PID 1: postgres (postmaster)  ← recibe señales │  señal de parada, tiempo de gracia (4.1)
 │  ├── checkpointer, walwriter, autovacuum...    │
 │  └── backends                                  │
 │ /var/lib/postgresql/data ──► VOLUMEN (día 3)   │  persistencia, rendimiento, fsync
 │ /dev/shm (64 MB por defecto)                   │  memoria compartida dinámica (4.3)
 │ Límite de memoria (cgroup)                     │  OOM killer (4.2)
 │ Puerto 5432 ──► publicación / red (día 4)      │  exposición
 └───────────────────────────────────────────────┘
```

| Aspecto | Riesgo si se ignora |
|---|---|
| **Datos en un volumen** | Los datos en la capa de escritura del contenedor se pierden al eliminarlo y rinden peor |
| **Señal y tiempo de parada** | Parada brusca (SIGKILL) → recuperación de caída al arrancar; con tiempos ajustados, apagados no limpios repetidos |
| **Límite de memoria** | El OOM killer mata procesos; PostgreSQL reinicia todos los backends |
| **Memoria compartida** (`/dev/shm`) | Fallos en consultas paralelas en PostgreSQL |
| **Red y puertos** | Exposición accidental de la base de datos |
| **Configuración y secretos** | Contraseñas en variables de entorno visibles con `inspect` |
| **Versión de la imagen** | Cambios inesperados al usar etiquetas flotantes (`latest`) |

### 3.2 Imágenes de bases de datos

| Motor | Imagen | Notas |
|---|---|---|
| PostgreSQL | `postgres:<versión>` (oficial, Docker Hub), variantes Debian y Alpine | Inicialización por variables (`POSTGRES_PASSWORD`, `POSTGRES_USER`, `POSTGRES_DB`) y scripts en `/docker-entrypoint-initdb.d/` |
| Oracle | Oracle Container Registry (`container-registry.oracle.com/database/enterprise`, `.../database/free`); imágenes construidas con los Dockerfiles oficiales de Oracle (GitHub `oracle/docker-images`); imágenes de la comunidad de Oracle Database Free | Requieren aceptar licencias; tamaño y recursos mayores; el soporte de Oracle en contenedores tiene condiciones (versión, Oracle Linux, Docker/Podman) que deben verificarse en My Oracle Support |

### 3.3 ¿Bases de datos en contenedores en producción?

| A favor | Precauciones |
|---|---|
| Despliegue uniforme y reproducible | Almacenamiento persistente fiable y con rendimiento predecible |
| Densidad y aprovechamiento | Límites de recursos bien dimensionados |
| Automatización con orquestadores y operadores (semana 59) | Gestión de HA, backups y actualizaciones (operadores maduros) |
| Mismos artefactos en todos los entornos | Conocimiento del equipo y soporte del fabricante |

Un **Docker aislado** (sin orquestador) es adecuado para **desarrollo, pruebas y laboratorio**; en producción, las bases de datos en contenedores suelen ejecutarse en **Kubernetes con operadores** que gestionan almacenamiento, HA y backups. La decisión depende de la organización, el soporte y la madurez de la plataforma.

### 3.4 Docker y Podman

| Aspecto | Docker | Podman |
|---|---|---|
| Arquitectura | Demonio (`dockerd`) | Sin demonio; cada contenedor es hijo del proceso que lo lanza |
| *Rootless* | Disponible | Diseñado para ello desde el principio |
| CLI | `docker` | Compatible (`podman`, alias `docker`) |
| Integración con systemd | Políticas de reinicio | Generación de unidades systemd / Quadlet |
| Distribuciones | Universal | Por defecto en RHEL / Oracle Linux 8+ |
| Pods | No (Compose) | Sí (concepto similar a Kubernetes) |

Para Oracle Database en Oracle Linux, Oracle documenta tanto Docker como Podman; en RHEL y derivados, Podman es la opción nativa.

---

## 4. Funcionamiento interno

### 4.1 Señales y parada

- `docker stop` envía la **señal de parada** de la imagen (por defecto `SIGTERM`) al **PID 1** del contenedor y, si no termina en el **tiempo de gracia** (10 s por defecto), envía `SIGKILL`.
- La imagen oficial de PostgreSQL define `STOPSIGNAL SIGINT`: **fast shutdown** (desconecta clientes, hace checkpoint y para limpiamente).
- Un checkpoint con mucho trabajo pendiente puede tardar más de 10 s: si se agota el tiempo, `SIGKILL` produce una parada equivalente a una caída (recuperación desde el WAL al arrancar). Aumentar el tiempo: `docker stop -t 120`, `--stop-timeout 120` al crear, `stop_grace_period` en Compose.
- Las bases de datos Oracle en contenedores usan un script de arranque como PID 1 que traduce la señal en un `SHUTDOWN IMMEDIATE`; también necesitan tiempo de gracia amplio.

### 4.2 Memoria y CPU

| Opción | Efecto |
|---|---|
| `--memory 8g` | Límite de memoria del cgroup; si se supera, el núcleo mata un proceso (OOM) |
| `--memory-swap` | Memoria + swap permitida |
| `--cpus 4` | Límite de CPU (cuota del cgroup) |
| `--cpuset-cpus 0-3` | CPUs concretas |
| `--shm-size 1g` | Tamaño de `/dev/shm` |
| `--ulimit` | Límites de recursos (archivos abiertos, etc.) |

Para PostgreSQL: dimensionar `shared_buffers`, `work_mem` × conexiones y `maintenance_work_mem` **por debajo** del límite del contenedor (S39D3). Las herramientas del interior (por ejemplo, `free`) pueden mostrar la memoria del **anfitrión**, no el límite del cgroup: consultar `/sys/fs/cgroup/memory.max` (cgroups v2).

### 4.3 Memoria compartida en PostgreSQL

- `shared_buffers` usa memoria compartida anónima (`mmap`) y no depende de `/dev/shm`.
- La **memoria compartida dinámica** (`dynamic_shared_memory_type = posix`, por defecto en Linux), usada por las **consultas paralelas**, se crea en `/dev/shm`, limitado a **64 MB** por defecto en Docker.
- Síntoma: `could not resize shared memory segment ... No space left on device` en consultas paralelas grandes.
- Solución: `--shm-size` (por ejemplo, 1 GB) o `shm_size` en Compose.

### 4.4 Políticas de reinicio y registro

| Política (`--restart`) | Comportamiento |
|---|---|
| `no` | No reinicia (por defecto) |
| `on-failure[:n]` | Reinicia si termina con error |
| `unless-stopped` | Reinicia siempre salvo que se haya detenido manualmente |
| `always` | Reinicia siempre (también al arrancar el demonio) |

Los logs del contenedor (stdout/stderr) se gestionan con un *logging driver* (`json-file` por defecto, `journald`, `local`...); sin límites (`max-size`, `max-file`) pueden llenar el disco del anfitrión. La imagen de PostgreSQL envía el log del servidor a stderr salvo que se configure `logging_collector`.

---

## 5. Conceptos técnicos importantes

### 5.1 Seguridad de los contenedores de bases de datos

| Aspecto | Práctica |
|---|---|
| Usuario | El proceso de la base de datos se ejecuta como usuario sin privilegios (la imagen de PostgreSQL cambia a `postgres`; la de Oracle usa `oracle`) |
| `--privileged` | Nunca para bases de datos |
| Exposición de puertos | Solo lo necesario, preferiblemente en `127.0.0.1` o redes internas (día 4) |
| Secretos | Archivos (`POSTGRES_PASSWORD_FILE`, secretos de Compose/Kubernetes) en lugar de variables de entorno en claro |
| Imágenes | Oficiales o construidas internamente, versiones fijadas, escaneadas (día 2) |
| Acceso al demonio | Pertenecer al grupo `docker` equivale a ser root en el anfitrión |
| *Rootless* | Reduce el impacto de una evasión del contenedor |

### 5.2 Diagnóstico de un contenedor de base de datos

| Pregunta | Comando |
|---|---|
| ¿Por qué no arranca? | `docker logs <c>` (errores de initdb, permisos del volumen, contraseña ausente) |
| ¿Qué configuración tiene? | `docker inspect <c>` (variables, montajes, límites, red, política de reinicio) |
| ¿Consume demasiado? | `docker stats <c>` |
| ¿Murió por memoria? | `docker inspect -f '{{.State.OOMKilled}}' <c>`, `dmesg` en el anfitrión |
| Conectar con el cliente | `docker exec -it <c> psql -U postgres` / `docker exec -it <c> sqlplus / as sysdba` |
| Salud | `HEALTHCHECK` de la imagen o definido en Compose (`pg_isready`) |

### 5.3 Contenedores efímeros para pruebas

El patrón más valioso para el DBA es el contenedor **efímero**: se crea, se usa para una prueba (una migración, un script, una restauración de un dump, una prueba de versión) y se elimina (`--rm`). Es reproducible, rápido y no deja restos.

### 5.4 Licencias y soporte

- PostgreSQL: licencia libre; sin restricciones de uso en contenedores.
- Oracle: las imágenes requieren **aceptar la licencia**; la ejecución en contenedores está sujeta a las mismas reglas de licenciamiento (por procesador o usuario, *partitioning* de recursos) y a las condiciones de soporte publicadas por Oracle. Oracle Database Free tiene límites de recursos (CPU, memoria, datos de usuario) según la versión.

---

## 6. Ejemplos ilustrativos

### 6.1 PostgreSQL efímero para una prueba

```bash
docker run --rm -d --name pg-prueba \
  -e POSTGRES_PASSWORD=solo_pruebas \
  -p 127.0.0.1:55432:5432 \
  --shm-size=512m \
  postgres:17.2

docker exec -it pg-prueba pg_isready -U postgres
psql "host=127.0.0.1 port=55432 user=postgres password=solo_pruebas" -c "SELECT version()"

docker stop -t 60 pg-prueba          # --rm elimina el contenedor al detenerse (y su volumen anónimo)
```

**Qué representa:** una base de datos en segundos, publicada solo en la interfaz local, con memoria compartida suficiente y parada con tiempo de gracia. Sin volumen con nombre, los datos desaparecen al eliminarla: adecuado solo para pruebas. La contraseña es exclusiva de este contenedor de prueba.

### 6.2 Restaurar un dump en una versión nueva para probar compatibilidad

```bash
docker run --rm -d --name pg18-compat -e POSTGRES_PASSWORD=solo_pruebas \
  -v "$PWD/dumps:/dumps:ro" postgres:18

until docker exec pg18-compat pg_isready -U postgres -q; do sleep 1; done

docker exec pg18-compat createdb -U postgres erp
docker exec pg18-compat pg_restore -U postgres -d erp --no-owner --exit-on-error /dumps/erp.dump \
  && echo "Restauración OK en PostgreSQL 18"
```

**Qué representa:** una prueba de compatibilidad de un dump lógico con una versión mayor nueva (antes de planificar una actualización, S55D5), sin instalar nada en el sistema y montando el directorio de dumps en solo lectura.

### 6.3 Contenedor de larga duración con límites y reinicio

```bash
docker volume create pgdata_lab

docker run -d --name pg-lab \
  --restart unless-stopped \
  --memory 4g --cpus 2 --shm-size 1g \
  --stop-timeout 120 \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  -v "$PWD/secretos/pg_password:/run/secrets/pg_password:ro" \
  -v pgdata_lab:/var/lib/postgresql/data \
  -p 127.0.0.1:5432:5432 \
  --log-opt max-size=50m --log-opt max-file=5 \
  postgres:17.2 \
  -c shared_buffers=1GB -c max_connections=100 -c log_min_duration_statement=500
```

**Qué representa:** un PostgreSQL de laboratorio persistente: volumen con nombre para los datos, límites de memoria y CPU coherentes con los parámetros, `/dev/shm` ampliado, tiempo de parada de 120 s, contraseña leída de un archivo y logs con rotación. Los parámetros de PostgreSQL se pasan como argumentos (`-c`). La ruta de datos dentro de la imagen puede cambiar entre versiones mayores de la imagen oficial (por ejemplo, a partir de la imagen de PostgreSQL 18): revisar su documentación.

### 6.4 Oracle Database Free en un contenedor

```bash
docker run -d --name ora-free \
  -p 127.0.0.1:1521:1521 \
  -v "$PWD/secretos/oracle_pwd:/run/secrets/oracle_pwd:ro" \
  -v oradata_free:/opt/oracle/oradata \
  --stop-timeout 300 \
  container-registry.oracle.com/database/free:latest

docker logs -f ora-free          # esperar "DATABASE IS READY TO USE!"
docker exec -it ora-free sqlplus / as sysdba
```

**Qué representa:** una base de datos Oracle para desarrollo y pruebas, con la contraseña administrativa leída de un archivo de secreto (las imágenes de Oracle admiten también la variable `ORACLE_PWD`, visible con `docker inspect`). Las variables de entorno disponibles (contraseña, juego de caracteres, nombre de la PDB), la ruta del archivo de secreto, el mensaje de "lista", la ruta de datos y las etiquetas dependen de la imagen concreta: consultar su documentación en el Oracle Container Registry. En un uso real se fija una etiqueta de versión concreta en lugar de `latest` (día 2), y la primera creación de la base de datos tarda varios minutos.

### 6.5 Diagnóstico de un contenedor que se reinicia

```bash
docker ps -a --filter name=pg-lab --format '{{.Names}} {{.Status}}'
# pg-lab Restarting (137) 5 seconds ago

docker inspect -f 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}' pg-lab
# OOMKilled=true ExitCode=137

docker logs --tail 20 pg-lab
docker stats --no-stream pg-lab
```

**Qué representa:** el código 137 (128 + 9, SIGKILL) y `OOMKilled=true` indican que el contenedor superó su límite de memoria; la solución es ajustar los parámetros de PostgreSQL al límite (o el límite a la carga), no simplemente reiniciar.

---

## 7. PostgreSQL y Oracle en contenedores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Imagen | Oficial, pequeña, mantenida por la comunidad de Docker | Oracle Container Registry / Dockerfiles oficiales; varios GB |
| Arranque inicial | Segundos (`initdb`) | Minutos (creación de la base de datos en la primera ejecución, salvo imágenes con base de datos precreada) |
| Inicialización | `POSTGRES_*`, `/docker-entrypoint-initdb.d/` | Variables propias (`ORACLE_PWD`, `ORACLE_SID`/PDB...), scripts de configuración/arranque de la imagen |
| Parada | `STOPSIGNAL SIGINT` (fast shutdown) | Script que ejecuta `SHUTDOWN IMMEDIATE` |
| Memoria compartida | `/dev/shm` para memoria dinámica (consultas paralelas) | SGA en memoria compartida; parámetros del núcleo del anfitrión |
| Recursos mínimos | Muy bajos | Elevados (memoria, disco) |
| Uso habitual en contenedores | Desarrollo, CI, laboratorio, producción con operadores | Desarrollo, CI, laboratorio; producción según soporte y licencia |

---

## 8. Enfoque profesional DBA

- **Usar contenedores** para entornos de desarrollo, CI y laboratorio de forma sistemática.
- **Datos siempre en volúmenes**, nunca en la capa del contenedor.
- **Configurar la parada** (tiempo de gracia amplio) y los **límites** (memoria, CPU, `/dev/shm`) coherentes con los parámetros del motor.
- **Fijar versiones de imagen** y usar imágenes oficiales o internas revisadas.
- **No exponer** bases de datos más allá de lo necesario; secretos en archivos.
- **Diagnosticar** con `logs`, `inspect`, `stats` y el estado OOM.
- **Valorar con criterio** el uso en producción: preferir orquestadores y operadores, y verificar el soporte y la licencia en Oracle.

---

## 9. Consideraciones técnicas

- **El tiempo de parada por defecto (10 s)** es insuficiente para bases de datos con mucha carga.
- **`/dev/shm` de 64 MB** provoca fallos en consultas paralelas de PostgreSQL.
- **El límite de memoria** no se refleja en herramientas como `free` dentro del contenedor.
- **Las variables de entorno** son visibles con `docker inspect`.
- **El grupo `docker`** concede privilegios de root en el anfitrión.
- **Docker Desktop** (Windows/macOS) ejecuta los contenedores en una VM: el rendimiento de E/S y la semántica de los montajes difieren de Linux nativo.
- **Las imágenes de Oracle** tienen variables, rutas y comportamientos propios de cada versión.

---

## 10. Resumen conceptual

- Un **contenedor** es un proceso aislado con **namespaces** y limitado con **cgroups**, con un sistema de archivos basado en una **imagen**; comparte el núcleo del anfitrión.
- **Docker**: CLI, `dockerd`, containerd, runc; imágenes, contenedores, registros, volúmenes, redes; estándar **OCI** (compatible con Podman y Kubernetes).
- Para bases de datos: **volúmenes** para los datos, **señal y tiempo de parada**, **límites de memoria** (OOM), **`/dev/shm`**, **red y puertos**, **secretos**, **versiones fijadas**.
- Usos principales: **desarrollo, CI, laboratorios y herramientas**; producción preferentemente con **Kubernetes y operadores**.
- **PostgreSQL** se adapta muy bien a contenedores; **Oracle** es posible con sus imágenes oficiales, con más recursos y condiciones de soporte y licencia.

---

## 11. Referencias y documentación

- [Docker — Documentación](https://docs.docker.com/)
- [Docker — docker container run (referencia)](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Hub — Imagen oficial de PostgreSQL](https://hub.docker.com/_/postgres)
- [Oracle Container Registry](https://container-registry.oracle.com/)
- [Oracle — docker-images (GitHub, Dockerfiles oficiales de Oracle Database)](https://github.com/oracle/docker-images)
- [Podman — Documentación](https://docs.podman.io/)
- [Open Container Initiative](https://opencontainers.org/)
- [PostgreSQL — Shutting Down the Server (modos de parada)](https://www.postgresql.org/docs/current/server-shutdown.html)
