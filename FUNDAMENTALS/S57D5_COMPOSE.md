# Semana 57 · Día 5 — Contenedores, orquestación y monitoreo: Compose

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Docker Compose para definir entornos de bases de datos multicontenedor
> **Tecnologías:** Docker Compose v2 (plugin `docker compose`, especificación Compose); compatible en gran parte con `podman compose`/`podman-compose`. Imágenes `postgres`, PgBouncer, postgres_exporter, Flyway y Oracle Database Free. Las opciones disponibles dependen de la versión de Compose.

---

## 1. Introducción

### 1.1 Definición

**Docker Compose** es la herramienta para **definir y ejecutar aplicaciones multicontenedor** mediante un archivo **declarativo** (`compose.yaml`) que describe los **servicios** (contenedores), sus **imágenes**, **configuración**, **volúmenes**, **redes**, **secretos**, **dependencias** y **comprobaciones de salud**. Con un único comando (`docker compose up`) se crea y arranca todo el entorno, y con otro (`docker compose down`) se detiene y elimina.

### 1.2 Propósito

Para el DBA, Compose es la forma práctica de:

- Levantar **entornos de desarrollo y laboratorio** completos y reproducibles: base de datos + réplica + PgBouncer + monitorización + herramientas.
- **Versionar** la definición del entorno en Git (semana 55), revisarla por PR y compartirla con el equipo.
- Ejecutar **pruebas de integración** en CI (migraciones, scripts, restauraciones) contra pilas realistas.
- Practicar **replicación, failover, backups y recuperación** sin servidores dedicados.

### 1.3 Importancia y contexto

Compose integra todo lo visto esta semana: contenedores (día 1), imágenes (día 2), volúmenes (día 3) y redes (día 4), expresados en un único archivo. Es el paso previo a Kubernetes (semana 58), que lleva el mismo enfoque declarativo a un clúster de varios nodos con autorreparación. Compose está pensado para un **único anfitrión**: ideal para desarrollo, pruebas y laboratorios; para producción de bases de datos, la orquestación con Kubernetes y operadores (semana 59) es lo habitual.

---

## 2. Fundamentos y conceptos

### 2.1 Estructura del archivo

```yaml
name: lab-erp                      # nombre del proyecto (prefijo de contenedores, redes, volúmenes)

services:                          # contenedores
  pg-primary:
    image: postgres:17.2
    ...

volumes:                           # volúmenes con nombre
  pgdata_primary:

networks:                          # redes
  backend:
    internal: true

secrets:                           # secretos (archivos)
  pg_password:
    file: ./secretos/pg_password.txt

configs:                           # configuraciones (archivos montados)
  pgbouncer_ini:
    file: ./pgbouncer/pgbouncer.ini
```

- El archivo por defecto es `compose.yaml` (también se aceptan `compose.yml`, `docker-compose.yml`).
- La clave `version:` está **obsoleta** en la especificación actual y se ignora.
- Varios archivos se combinan (`-f compose.yaml -f compose.ci.yaml`) o con `compose.override.yaml` (se aplica automáticamente): base común + ajustes por entorno.

### 2.2 Elementos de un servicio

| Clave | Función |
|---|---|
| `image` / `build` | Imagen a usar / construir desde un Dockerfile |
| `command`, `entrypoint` | Sobrescribir argumentos / programa de arranque |
| `environment`, `env_file` | Variables de entorno |
| `secrets`, `configs` | Archivos montados (secretos en `/run/secrets/<nombre>`) |
| `volumes` | Montajes (volúmenes con nombre, bind mounts, tmpfs) |
| `networks` | Redes a las que se conecta (con alias opcionales) |
| `ports` | Puertos publicados (`"127.0.0.1:5432:5432"`) |
| `depends_on` | Dependencias de arranque (con condiciones) |
| `healthcheck` | Comprobación de salud |
| `restart` | Política de reinicio |
| `stop_grace_period`, `stop_signal` | Parada controlada (día 1) |
| `shm_size`, `mem_limit`, `cpus`, `deploy.resources` | Recursos |
| `user` | Usuario de ejecución |
| `profiles` | Servicios opcionales que solo se activan si se pide su perfil |
| `labels` | Metadatos |

### 2.3 Dependencias y salud

```yaml
depends_on:
  pg-primary:
    condition: service_healthy          # esperar a que el healthcheck sea "healthy"
  migraciones:
    condition: service_completed_successfully   # esperar a que un trabajo termine con código 0
```

| Condición | Significado |
|---|---|
| `service_started` | Basta con que el contenedor haya arrancado (por defecto; **no** garantiza que la base de datos acepte conexiones) |
| `service_healthy` | El `healthcheck` del servicio informa de estado sano |
| `service_completed_successfully` | El servicio terminó con éxito (trabajos de inicialización, migraciones) |

Sin `healthcheck` + `service_healthy`, una aplicación o una réplica pueden arrancar antes de que PostgreSQL esté listo y fallar.

### 2.4 Variables e interpolación

- `${VARIABLE}` en el archivo se sustituye con variables del **entorno del shell** o del archivo **`.env`** del directorio del proyecto (por ejemplo, `PG_VERSION=17.2`).
- Valores por defecto y obligatorios: `${PG_VERSION:-17.2}`, `${PG_VERSION:?Defina PG_VERSION}`.
- `env_file` carga variables **dentro del contenedor** (distinto de `.env`, que sirve para interpolar el archivo).
- `docker compose config` muestra el modelo final con todo interpolado (útil para revisar; cuidado: puede mostrar secretos pasados como variables).

---

## 3. Arquitectura

### 3.1 Laboratorio PostgreSQL con réplica, pooler, migraciones y monitorización

```text
 compose.yaml (proyecto "lab-erp")
 ┌─────────────────────────────── red backend (internal) ───────────────────────────────┐
 │  pg-primary  ◄── streaming ──  pg-replica                                            │
 │      ▲  ▲                                                                            │
 │      │  └──────── migraciones (Flyway, trabajo único) ── depends_on: healthy         │
 │      │                                                                               │
 │  pgbouncer ───────┐            exporter (postgres_exporter)                          │
 └───────────────────┼────────────────────────┼─────────────────────────────────────────┘
          red frontend│                        │ red monitor
                      ▼                        ▼
           127.0.0.1:6432 (anfitrión)   127.0.0.1:9187 (anfitrión)

 Volúmenes: pgdata_primary, pgdata_replica      Secretos: pg_password, replicador_password
 Perfil opcional "oracle": ora-free (127.0.0.1:1521)
```

### 3.2 Comandos principales

| Comando | Función |
|---|---|
| `docker compose up -d` | Crear y arrancar todo en segundo plano |
| `docker compose up -d --wait` | Ídem, esperando a que los servicios estén sanos |
| `docker compose ps` | Estado de los servicios (incluida la salud) |
| `docker compose logs -f [servicio]` | Logs |
| `docker compose exec <servicio> <cmd>` | Ejecutar un comando en un servicio en marcha |
| `docker compose run --rm <servicio> <cmd>` | Contenedor puntual de un servicio (tareas) |
| `docker compose stop` / `start` / `restart` | Control sin eliminar |
| `docker compose pull` | Descargar las imágenes definidas |
| `docker compose config` | Validar y mostrar el modelo resultante |
| `docker compose down` | Detener y **eliminar contenedores y redes** (los volúmenes con nombre se conservan) |
| `docker compose down -v` | Ídem **eliminando los volúmenes**: **se pierden los datos** |
| `docker compose --profile oracle up -d` | Activar servicios de un perfil |

### 3.3 Organización en el repositorio

```text
lab-erp/
├── compose.yaml
├── compose.ci.yaml              # ajustes para CI (sin puertos publicados, datos efímeros)
├── .env.ejemplo                 # variables de ejemplo (sin secretos); .env en .gitignore
├── secretos/                    # en .gitignore; se generan localmente
├── initdb/                      # scripts de inicialización del primario
├── sql/migraciones/             # migraciones Flyway (S55D4)
├── pgbouncer/                   # pgbouncer.ini, userlist (generado)
└── README.md                    # cómo levantar, probar y destruir el laboratorio
```

---

## 4. Funcionamiento interno

### 4.1 Recursos creados por Compose

- Compose prefija los recursos con el **nombre del proyecto**: contenedores `lab-erp-pg-primary-1`, redes `lab-erp_backend`, volúmenes `lab-erp_pgdata_primary`.
- Crea por defecto una red para el proyecto (si no se definen otras), donde cada servicio es resoluble por su **nombre de servicio** (DNS interno, día 4).
- `up` es **idempotente**: si la definición no cambia, no recrea contenedores; si cambia la configuración de un servicio, lo **recrea** (conservando sus volúmenes con nombre).

### 4.2 Recreación y datos

| Cambio | Efecto en el servicio de base de datos |
|---|---|
| Cambiar variables `POSTGRES_*` | Se recrea el contenedor, pero **no** afecta a un directorio de datos existente (día 3) |
| Cambiar la etiqueta de imagen a otra **menor** | Recreación; arranca con los mismos datos |
| Cambiar a otra **versión mayor** | La base de datos **no arranca** con los datos existentes (S57D3) |
| `down` | Contenedores eliminados; volúmenes conservados |
| `down -v` | **Datos eliminados** |

### 4.3 Secretos en Compose

- Los secretos de Compose sin Swarm se implementan como **montajes de archivos** en `/run/secrets/<nombre>` (con los permisos del archivo del anfitrión).
- Muchas imágenes admiten variables `*_FILE` para leer valores de archivos: `POSTGRES_PASSWORD_FILE` en la imagen de PostgreSQL; `DATA_SOURCE_PASS_FILE` en postgres_exporter.
- Las variables de entorno con secretos son visibles con `docker inspect` y en `docker compose config`: preferir archivos.

### 4.4 Healthchecks para bases de datos

| Motor | Comprobación |
|---|---|
| PostgreSQL | `pg_isready -U postgres -d postgres` (acepta conexiones) |
| PostgreSQL (más estricta) | `psql -XAtc 'SELECT 1'` con un usuario de monitorización |
| Réplica PostgreSQL | `psql -XAtc "SELECT pg_is_in_recovery()"` = `t` y conexión al primario (`pg_stat_wal_receiver`) |
| Oracle | Script de comprobación de la imagen (por ejemplo, `healthcheck.sh`) o `sqlplus` con una consulta a `V$INSTANCE` |

`start_period` da margen al primer arranque (Oracle puede tardar varios minutos en crear la base de datos) sin contar como fallos.

---

## 5. Conceptos técnicos importantes

### 5.1 Buenas prácticas de Compose para bases de datos

| Práctica | Motivo |
|---|---|
| Versiones de imagen fijadas (por variable en `.env`) | Reproducibilidad (S57D2) |
| Volúmenes **con nombre** para los datos | Persistencia; nada de volúmenes anónimos |
| `healthcheck` + `depends_on: service_healthy` | Arranque ordenado |
| `stop_grace_period` amplio y `shm_size` | Parada limpia y consultas paralelas (día 1) |
| Puertos publicados en `127.0.0.1` | Sin exposición accidental (día 4) |
| Redes separadas, `internal: true` para datos | Segmentación |
| Secretos como archivos, fuera del repositorio | Seguridad |
| Límites de recursos | Evitar que el laboratorio agote el equipo |
| `README` con el ciclo de vida (crear, probar, destruir) | Uso correcto por el equipo |
| Archivo de anulación para CI | Mismo entorno, ajustado a pipelines |

### 5.2 Compose en CI

- Un pipeline puede levantar la pila (`docker compose -f compose.yaml -f compose.ci.yaml up -d --wait`), ejecutar pruebas (migraciones, scripts, restauraciones) y destruirla (`down -v`).
- En CI los datos son **efímeros**: `down -v` es correcto allí; nunca en un entorno con datos que se quieran conservar.
- Las plataformas de CI con servicios de contenedor (GitHub Actions `services`, GitLab `services`) son una alternativa más ligera para una sola base de datos (S55D3); Compose es útil cuando la prueba necesita varios componentes.

### 5.3 Límites de Compose

| Limitación | Consecuencia |
|---|---|
| Un único anfitrión | Sin tolerancia a fallos del anfitrión |
| Sin autorreparación avanzada ni planificación | Solo políticas de reinicio |
| Sin gestión de almacenamiento distribuido | Volúmenes locales |
| Sin actualizaciones *rolling* coordinadas con la HA de la base de datos | Se hacen manualmente |

Por eso Compose es la herramienta para **desarrollo, pruebas y laboratorio**; la producción con contenedores pasa a Kubernetes y operadores (semanas 58–59).

### 5.4 Podman y Compose

`podman compose` (que delega en un proveedor de Compose) y `podman-compose` interpretan la mayoría de los archivos Compose. Diferencias habituales: contenedores rootless (UID remapeados en volúmenes, día 3), redes y DNS (netavark/aardvark), y algunas opciones no soportadas. Para despliegues persistentes con Podman, **Quadlet** (unidades systemd) es la alternativa recomendada.

---

## 6. Ejemplos ilustrativos

### 6.1 `compose.yaml` del laboratorio

```yaml
name: lab-erp

x-pg-comun: &pg-comun                       # fragmento reutilizable (ancla YAML)
  image: postgres:${PG_VERSION:-17.2}
  shm_size: 1gb
  stop_grace_period: 2m
  restart: unless-stopped
  networks: [backend]

services:
  pg-primary:
    <<: *pg-comun
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
      POSTGRES_DB: erp
      POSTGRES_INITDB_ARGS: "--data-checksums"
    secrets: [pg_password, replicador_password]
    command: >
      postgres -c wal_level=replica -c max_wal_senders=10 -c max_replication_slots=10
               -c shared_preload_libraries=pg_stat_statements -c log_min_duration_statement=500
    volumes:
      - pgdata_primary:/var/lib/postgresql/data
      - ./initdb:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d erp"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 30s

  pg-replica:
    <<: *pg-comun
    user: postgres
    depends_on:
      pg-primary:
        condition: service_healthy
    secrets: [replicador_password]
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        set -euo pipefail
        if [ ! -s "$$PGDATA/PG_VERSION" ]; then
          export PGPASSWORD="$$(cat /run/secrets/replicador_password)"
          until pg_basebackup -h pg-primary -U replicador -D "$$PGDATA" -R -X stream -C -S replica1; do
            echo "Esperando al primario..."; sleep 3
          done
          unset PGPASSWORD
          chmod 0700 "$$PGDATA"
        fi
        exec postgres -c hot_standby=on
    volumes:
      - pgdata_replica:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "psql -XAtc 'SELECT pg_is_in_recovery()' | grep -q t"]
      interval: 10s
      timeout: 5s
      retries: 30

  migraciones:
    image: flyway/flyway:${FLYWAY_VERSION:-11}
    networks: [backend]
    depends_on:
      pg-primary:
        condition: service_healthy
    environment:
      FLYWAY_URL: jdbc:postgresql://pg-primary:5432/erp
      FLYWAY_USER: postgres
      FLYWAY_PASSWORD: ${LAB_PG_PASSWORD:?Defina LAB_PG_PASSWORD en .env}   # solo laboratorio
      FLYWAY_LOCATIONS: filesystem:/flyway/sql
    command: migrate
    volumes:
      - ./sql/migraciones:/flyway/sql:ro
    restart: "no"

  pgbouncer:
    image: registro.interno.example.com/dba/pgbouncer:${PGBOUNCER_VERSION:-1.23.1}
    networks: [backend, frontend]
    depends_on:
      migraciones:
        condition: service_completed_successfully
    ports:
      - "127.0.0.1:6432:6432"
    volumes:
      - ./pgbouncer:/etc/pgbouncer:ro

  exporter:
    image: quay.io/prometheuscommunity/postgres-exporter:${EXPORTER_VERSION:-v0.16.0}
    networks: [backend, monitor]
    depends_on:
      pg-primary:
        condition: service_healthy
    environment:
      DATA_SOURCE_URI: "pg-primary:5432/postgres?sslmode=disable"
      DATA_SOURCE_USER: postgres
      DATA_SOURCE_PASS_FILE: /run/secrets/pg_password
    secrets: [pg_password]
    ports:
      - "127.0.0.1:9187:9187"

  ora-free:
    profiles: ["oracle"]
    image: container-registry.oracle.com/database/free:${ORA_FREE_VERSION:-23.6.0.0}
    networks: [backend]
    ports:
      - "127.0.0.1:1521:1521"
    volumes:
      - oradata_free:/opt/oracle/oradata
    stop_grace_period: 5m

volumes:
  pgdata_primary:
  pgdata_replica:
  oradata_free:

networks:
  backend:
    internal: true
  frontend:
  monitor:

secrets:
  pg_password:
    file: ./secretos/pg_password.txt
  replicador_password:
    file: ./secretos/replicador_password.txt
```

**Qué representa:** un laboratorio completo y versionable:

- **Primario** con salud comprobada. La **réplica** se inicializa con `pg_basebackup` cuando su volumen está vacío y crea su propio slot de replicación.
- Las **migraciones** se ejecutan como un trabajo único cuando el primario está sano, y **PgBouncer** solo arranca cuando han terminado bien.
- El **exporter** de métricas lee la contraseña de un archivo de secreto.
- Oracle Free queda como servicio **opcional** (perfil `oracle`).
- `$$` escapa el `$` para que lo interprete el shell del contenedor y no la interpolación de Compose.

Es un laboratorio: usuarios, contraseñas por variable y `sslmode=disable` no son adecuados fuera de él. Las versiones, imágenes y variables de cada herramienta deben verificarse en su documentación.

### 6.2 Script de inicialización del primario

```bash
#!/bin/bash
# initdb/01_replicacion.sh — se ejecuta solo en la primera inicialización del primario
set -euo pipefail
REPL_PWD="$(cat /run/secrets/replicador_password)"

psql -v ON_ERROR_STOP=1 -v pwd="$REPL_PWD" --username "$POSTGRES_USER" --dbname postgres <<'SQL'
CREATE ROLE replicador WITH REPLICATION LOGIN PASSWORD :'pwd';
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SQL

# La regla genérica de la imagen ("host all all all ...") no cubre las conexiones de replicación
echo "host replication replicador samenet scram-sha-256" >> "$PGDATA/pg_hba.conf"
```

**Qué representa:** la creación del usuario de replicación con la contraseña leída del secreto (pasada como variable de `psql`, no interpolada en el texto SQL) y la regla de `pg_hba.conf` para replicación, limitada a la red del contenedor (`samenet`). El script debe tener permisos de ejecución.

### 6.3 Ciclo de vida del laboratorio

```bash
cp .env.ejemplo .env                               # ajustar versiones y LAB_PG_PASSWORD
mkdir -p secretos && openssl rand -base64 24 > secretos/pg_password.txt
openssl rand -base64 24 > secretos/replicador_password.txt
chmod 600 secretos/*.txt

docker compose config --quiet && echo "compose.yaml válido"
docker compose up -d --wait
docker compose ps

docker compose exec pg-primary psql -U postgres -d erp \
  -c "SELECT application_name, state, sync_state FROM pg_stat_replication"
docker compose logs --tail 50 pg-replica

docker compose stop                                # detener conservando todo
docker compose down                                # eliminar contenedores y redes (datos conservados)
# docker compose down -v                           # SOLO si se quieren eliminar los datos
```

**Qué representa:** el ciclo completo con validación previa, arranque esperando a que todo esté sano, comprobación de la replicación y parada. Que el valor de `LAB_PG_PASSWORD` del `.env` coincida con el de `secretos/pg_password.txt` es responsabilidad del laboratorio.

### 6.4 Archivo de anulación para CI

```yaml
# compose.ci.yaml — se combina con compose.yaml en el pipeline
services:
  pg-primary:
    restart: "no"
    tmpfs:
      - /var/lib/postgresql/data:size=1g        # datos en memoria: rápido y efímero (solo CI)
  pg-replica:
    profiles: ["replica"]                       # desactivada salvo que se pida
  pgbouncer:
    ports: !reset []                            # sin puertos publicados en CI
  exporter:
    profiles: ["monitor"]
```

```bash
docker compose -f compose.yaml -f compose.ci.yaml up -d --wait pg-primary migraciones
docker compose -f compose.yaml -f compose.ci.yaml run --rm migraciones info
docker compose -f compose.yaml -f compose.ci.yaml down -v
```

**Qué representa:** el mismo entorno adaptado a CI: datos efímeros en tmpfs, solo los servicios necesarios para probar migraciones y destrucción completa al terminar. (La etiqueta `!reset` requiere una versión reciente de Compose; en tmpfs, el directorio montado debe permitir la escritura del usuario `postgres`.)

### 6.5 Práctica de failover manual en el laboratorio

```bash
docker compose stop pg-primary                                   # simular la caída del primario
docker compose exec pg-replica psql -XAtc "SELECT pg_promote()"  # promover la réplica
docker compose exec pg-replica psql -XAtc "SELECT pg_is_in_recovery()"   # f → ahora es primario
```

**Qué representa:** el laboratorio permite practicar procedimientos de S44–S46 (promoción, reconstrucción del antiguo primario con `pg_rewind`, slots) sin riesgo; para failover automático se añadiría Patroni y etcd a la pila.

---

## 7. Compose con PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Tiempo hasta "sano" | Segundos | Minutos en el primer arranque (`start_period` amplio) |
| Healthcheck | `pg_isready` | Script de la imagen o `sqlplus` |
| Inicialización | `/docker-entrypoint-initdb.d/` | Directorios de scripts de la imagen |
| Secretos | `POSTGRES_PASSWORD_FILE` | Archivo de secreto o variable según la imagen |
| Laboratorios típicos | Réplica, PgBouncer, Patroni + etcd + HAProxy, pgBackRest, exporters | Base de datos de desarrollo, pruebas de PL/SQL y migraciones; Data Guard en contenedores es posible pero complejo |
| Recursos | Bajos | Elevados (memoria y disco) |

---

## 8. Enfoque profesional DBA

- **Definir los laboratorios y entornos de desarrollo con Compose**, versionados y documentados.
- **Versiones de imagen fijadas** mediante `.env`; secretos como archivos fuera del repositorio.
- **Healthchecks** y **`depends_on` con condiciones** para un arranque ordenado; trabajos de migración como servicios de un solo uso.
- **Volúmenes con nombre**, `stop_grace_period`, `shm_size`, límites de recursos.
- **Redes segmentadas** y puertos publicados solo en `127.0.0.1`.
- **Archivos de anulación** por entorno (CI) y **perfiles** para servicios opcionales.
- **Cuidado con `down -v`**; reservarlo para entornos efímeros.
- **Usar Compose para desarrollo, CI y laboratorio**; Kubernetes y operadores para producción.

---

## 9. Consideraciones técnicas

- **`depends_on` sin condición** solo espera a que el contenedor arranque, no a que la base de datos esté lista.
- **`docker compose down -v`** elimina los volúmenes y los datos.
- **`docker compose config`** puede mostrar valores sensibles interpolados.
- **`$`** debe escaparse como `$$` en comandos para que no lo interpole Compose.
- **Las variables `POSTGRES_*`** no cambian una base de datos ya inicializada.
- **La especificación de Compose** evoluciona; algunas claves dependen de la versión instalada.
- **Compose** no ofrece alta disponibilidad entre anfitriones.

---

## 10. Resumen conceptual

- **Docker Compose** define y ejecuta entornos **multicontenedor** con un archivo declarativo: **servicios**, **volúmenes**, **redes**, **secretos**, **configs**.
- Claves para bases de datos: **`healthcheck`** + **`depends_on`** (`service_healthy`, `service_completed_successfully`), **volúmenes con nombre**, **`stop_grace_period`**, **`shm_size`**, **secretos como archivos**, **puertos en 127.0.0.1**, **redes internas**.
- Ciclo: `config` → `up -d --wait` → `ps`/`logs`/`exec` → `stop`/`down` (y `down -v` solo para datos efímeros).
- **Interpolación** con `.env`, **archivos de anulación** y **perfiles** adaptan la misma definición a desarrollo y CI.
- Ideal para **laboratorios** (replicación, PgBouncer, migraciones, monitorización, Oracle Free) y **pruebas**; la producción en contenedores pasa a **Kubernetes** (semanas 58–59).

---

## 11. Referencias y documentación

- [Docker Compose — Documentación](https://docs.docker.com/compose/)
- [Compose file reference (especificación)](https://docs.docker.com/reference/compose-file/)
- [Compose — Control startup order (depends_on, healthcheck)](https://docs.docker.com/compose/how-tos/startup-order/)
- [Compose — Secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Compose — Profiles](https://docs.docker.com/compose/how-tos/profiles/)
- [Compose — Merge and override files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
- [Docker Hub — postgres](https://hub.docker.com/_/postgres)
- [PostgreSQL — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [postgres_exporter (Prometheus Community)](https://github.com/prometheus-community/postgres_exporter)
- [Flyway — Docker](https://documentation.red-gate.com/fd)
