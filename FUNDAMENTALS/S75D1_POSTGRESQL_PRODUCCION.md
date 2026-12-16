# Semana 75 · Día 1 — Proyecto final: PostgreSQL en producción

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de implementación (PostgreSQL producción → Oracle producción → Usuarios y datos → Rendimiento → Automatización → hito de Implementación)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1), conforme al **documento de diseño técnico aprobado** (S74D6). La alta disponibilidad detallada y sus pruebas se tratan en **S76D1**; los backups en **S76D3**; la monitorización en **S76D5**.

---

## 1. Objetivo de la fase

Construir la **plataforma PostgreSQL de producción** según los estándares del diseño técnico (S74D6 §5.3): servidores preparados, PostgreSQL 18 instalado e inicializado correctamente, clúster de tres nodos gestionado por Patroni, configuración base, seguridad de conexión, pooling, extensiones aprobadas y registro, con una **revisión de preparación para producción** superada. El primer clúster de referencia es `pg-catalogo-eu` (oleada 2, S74D6 §5.4), que sirve de plantilla para el resto.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E1.1 | **Servidores preparados** | SO, almacenamiento, parámetros del kernel, usuarios, cortafuegos, sincronización horaria |
| E1.2 | **PostgreSQL instalado e inicializado** | Paquetes oficiales, clúster con checksums, directorios y volúmenes separados |
| E1.3 | **Clúster Patroni operativo** | 3 nodos en 3 zonas, DCS de consenso, quórum síncrono, endpoints |
| E1.4 | **Configuración base aplicada** | Parámetros del estándar, ajustados al tamaño del nodo |
| E1.5 | **Seguridad de conexión** | TLS con certificados de la CA interna, `pg_hba.conf`, SCRAM |
| E1.6 | **Pooling** | PgBouncer redundante en modo transacción |
| E1.7 | **Extensiones y registro** | Extensiones del catálogo aprobado; logging y auditoría hacia el SIEM |
| E1.8 | **Lista de preparación para producción** | Verificada y firmada por plataforma, seguridad y operaciones |

---

## 3. Método paso a paso

### Paso 1 — Preparar los servidores

| Elemento | Práctica |
|---|---|
| Sistema operativo | Distribución corporativa soportada, mínima, con parches al día |
| Almacenamiento | Volúmenes separados para datos (`/pgdata`) y WAL (`/pgwal`); sistema de archivos XFS; montaje con `noatime`; IOPS según S74D3 |
| Memoria | *Huge pages* para `shared_buffers`; *Transparent Huge Pages* desactivadas; `vm.overcommit_memory = 2` con ratio adecuado; `vm.swappiness` bajo |
| Red | Solo subred de datos; cortafuegos que permita 5432 (PostgreSQL), 8008 (API de Patroni) y el puerto del DCS únicamente desde orígenes autorizados (S74D5) |
| Tiempo | Sincronización NTP/chrony (logs, auditoría, *leases* del DCS) |
| Usuario | Cuenta `postgres` sin acceso interactivo directo (acceso vía PAM, S74D5) |
| Watchdog | Dispositivo de watchdog disponible para Patroni (S68D4) |

### Paso 2 — Instalar PostgreSQL

- Paquetes del repositorio oficial de la comunidad (PGDG) firmados, versión mayor del estándar (18) y última menor.
- Mismas versiones de PostgreSQL, extensiones y Patroni en **todos** los nodos (incluida la región DR).
- PostgreSQL 18 inicializa los clústeres con **checksums de datos activados por defecto**; mantenerlos (estándar del DDT).

### Paso 3 — Desplegar el DCS y Patroni

- DCS de consenso de 3 miembros, uno por zona, con TLS y discos de baja latencia (S68D5).
- Patroni inicializa el primario (bootstrap) y crea las réplicas; la configuración de PostgreSQL se gestiona **a través de Patroni** (configuración dinámica en el DCS) para que todos los nodos sean coherentes.
- `synchronous_mode: quorum` y watchdog obligatorio (S68D4, ADR-003).

### Paso 4 — Aplicar la configuración base

Valores del estándar (S74D6 §5.3) adaptados al tamaño del nodo (S74D3), aplicados mediante la configuración dinámica de Patroni; registrar el valor y su motivo.

### Paso 5 — Configurar la seguridad de conexión

- Certificados de servidor emitidos por la CA interna (con nombres de los endpoints), clave protegida, rotación automatizada (S65D2).
- `pg_hba.conf` restrictivo: `hostssl` con `scram-sha-256` desde las subredes de aplicación (vía pooler) y administración; replicación solo entre nodos del clúster y hacia la región DR; sin `trust` remoto.

### Paso 6 — Configurar el pooling

PgBouncer en al menos dos instancias por base de datos, modo transacción, autenticación SCRAM contra PostgreSQL, TLS en ambos extremos, límites de conexiones por usuario (lección de S70D5).

### Paso 7 — Extensiones, registro y auditoría

Solo extensiones del catálogo aprobado (S74D6 §5.3); `pg_stat_statements` y `pgaudit` precargadas; formato de log adecuado para el SIEM; parámetros de registro de S74D5.

### Paso 8 — Revisión de preparación para producción

Lista de comprobación (§6.6) verificada antes de admitir tráfico real.

---

## 4. Plantillas

### 4.1 Registro de construcción de un clúster

```text
Clúster:            pg-<dominio>-<región>
Nodos:              <nombre> / zona / IP / tamaño (vCPU, RAM) / volúmenes
Versiones:          PostgreSQL 18.x · Patroni x.y · PgBouncer x.y · extensiones (lista con versión)
DCS:                miembros y versión
Endpoints:          lectura-escritura / solo lectura
Certificados:       emisor, caducidad, rotación
Parámetros:         referencia a la configuración dinámica (versión en el repositorio)
Desviaciones del estándar: (lista con justificación y aprobación)
Verificación:       lista de preparación (fecha, responsables)
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión | Referencia |
|---|---|---|
| Orden de construcción | `pg-catalogo-eu` (plantilla) → `pg-fidelizacion-{eu,latam}` → `pg-tpv-{eu,latam}` → (oleadas 3–4) clientes, inventario y pedidos | S74D6 §5.4 |
| Despliegue | Máquinas virtuales en tres zonas por región, construidas con IaC y configuradas con Ansible (S75D5) | ADR-SEL de S74D4 |
| Gestión de la configuración | Configuración dinámica de Patroni versionada en el repositorio; ningún cambio manual con `ALTER SYSTEM` en producción | S71D1 |
| Endpoint de escritura | Servicio interno que apunta al primario según el estado de Patroni (comprobación de salud de la API de Patroni) | S74D2 §5.5 |
| DR | Standby cluster en UE-2 configurado en S76D1 | S74D2 |

---

## 6. Ejemplo resuelto: construcción de `pg-catalogo-eu`

### 6.1 Preparación del sistema operativo

```bash
# /etc/sysctl.d/90-postgresql.conf (valores para un nodo de 64 GB de RAM; shared_buffers = 16 GB)
vm.overcommit_memory = 2
vm.overcommit_ratio = 90
vm.swappiness = 1
vm.nr_hugepages = 8400              # 16 GB / 2 MB + margen (ajustar con el valor real que requiere el servidor)
vm.dirty_background_bytes = 268435456
vm.dirty_bytes = 1073741824
```

```bash
# Desactivar Transparent Huge Pages (por ejemplo, con un perfil de tuned o parámetro de arranque)
grubby --update-kernel=ALL --args="transparent_hugepage=never"

# Volúmenes de datos y WAL
mkfs.xfs /dev/nvme1n1 && mkfs.xfs /dev/nvme2n1
echo '/dev/nvme1n1 /pgdata xfs noatime 0 0' >> /etc/fstab
echo '/dev/nvme2n1 /pgwal  xfs noatime 0 0' >> /etc/fstab
mount -a && chown postgres:postgres /pgdata /pgwal && chmod 700 /pgdata /pgwal
```

**Qué representa:** la base del servidor alineada con el dimensionamiento (S74D3): memoria reservada para `shared_buffers` en *huge pages*, sin THP, *overcommit* controlado para evitar el OOM killer (S70D3) y WAL en un volumen separado. La cantidad exacta de *huge pages* se calcula con el tamaño que PostgreSQL solicita (`postgres -C shared_memory_size_in_huge_pages` con el servidor detenido).

### 6.2 Configuración de Patroni (fragmento de `/etc/patroni/patroni.yml` del nodo a)

```yaml
scope: pg-catalogo-eu
name: pg-catalogo-eu-a
restapi:
  listen: 0.0.0.0:8008
  connect_address: 10.10.1.11:8008
  certfile: /etc/patroni/tls/server.crt
  keyfile: /etc/patroni/tls/server.key
etcd3:
  hosts: [10.10.1.5:2379, 10.10.2.5:2379, 10.10.3.5:2379]
  protocol: https
  cacert: /etc/patroni/tls/ca.crt
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    synchronous_mode: quorum
    synchronous_node_count: 1
    failsafe_mode: true
    postgresql:
      use_pg_rewind: true
      parameters:
        shared_buffers: 16GB
        effective_cache_size: 45GB
        work_mem: 32MB
        maintenance_work_mem: 2GB
        max_connections: 300
        wal_level: logical
        max_wal_senders: 16
        max_replication_slots: 16
        max_slot_wal_keep_size: 100GB
        wal_compression: zstd
        checkpoint_timeout: 15min
        max_wal_size: 32GB
        password_encryption: scram-sha-256
        ssl: 'on'
        ssl_cert_file: /etc/patroni/tls/server.crt
        ssl_key_file: /etc/patroni/tls/server.key
        ssl_min_protocol_version: TLSv1.2
        shared_preload_libraries: pg_stat_statements,pgaudit
        pgaudit.log: role,ddl
        log_line_prefix: '%m [%p] %q%u@%d app=%a client=%h '
        log_connections: 'on'
        log_disconnections: 'on'
        log_min_duration_statement: 500ms
        log_lock_waits: 'on'
        log_checkpoints: 'on'
        log_autovacuum_min_duration: 10s
        log_temp_files: 64MB
        log_parameter_max_length: 64
        idle_in_transaction_session_timeout: 5min
postgresql:
  listen: 0.0.0.0:5432
  connect_address: 10.10.1.11:5432
  data_dir: /pgdata/18/data
  bin_dir: /usr/pgsql-18/bin
  authentication:
    superuser:   { username: postgres }
    replication: { username: replicador }
  # Contraseñas inyectadas desde el gestor de secretos (variables de entorno PATRONI_*), nunca en el archivo
  basebackup:
    waldir: /pgwal/18/pg_wal
  pg_hba:
    - local   all          postgres                       peer
    - hostssl replication  replicador  10.10.0.0/16        scram-sha-256
    - hostssl all          all         10.20.0.0/16        scram-sha-256   # subred de poolers
    - hostssl all          all         10.30.5.0/24        scram-sha-256   # bastiones/PAM
watchdog:
  mode: required
  device: /dev/watchdog
tags:
  nofailover: false
  noloadbalance: false
```

**Qué representa:** un único archivo por nodo (cambian nombre y direcciones) que materializa el estándar del DDT: quórum síncrono, `failsafe_mode`, watchdog, WAL en volumen separado, TLS, SCRAM, auditoría, registro orientado al diagnóstico (S70D3) y a la protección de datos (S74D5). La configuración bajo `bootstrap.dcs` solo se aplica al crear el clúster: después se modifica con `patronictl edit-config` (y se versiona en el repositorio). Las versiones de Patroni compatibles con PostgreSQL 18 deben verificarse en sus notas de versión. En PostgreSQL 18 `initdb` activa los checksums por defecto, por lo que no hace falta indicarlos.

### 6.3 Arranque y verificación del clúster

```bash
systemctl enable --now patroni           # en el nodo a; después en b y c
patronictl -c /etc/patroni/patroni.yml list
```

```text
Cluster: pg-catalogo-eu
 Member             Host          Role             State       TL   Lag in MB
 pg-catalogo-eu-a   10.10.1.11    Leader           running      1
 pg-catalogo-eu-b   10.10.2.11    Quorum Standby   streaming    1   0
 pg-catalogo-eu-c   10.10.3.11    Quorum Standby   streaming    1   0
```

```sql
-- En el primario: quórum síncrono y checksums
SHOW synchronous_standby_names;            -- ANY 1 (pg-catalogo-eu-b, pg-catalogo-eu-c), gestionado por Patroni
SELECT application_name, sync_state FROM pg_stat_replication;   -- sync_state = 'quorum'
SHOW data_checksums;                       -- on
```

**Qué representa:** la verificación mínima de que el clúster cumple el diseño (líder y dos réplicas en quórum, sin retraso, checksums activos). La presentación exacta de los roles en `patronictl list` depende de la versión de Patroni.

### 6.4 PgBouncer (fragmento de `/etc/pgbouncer/pgbouncer.ini`)

```ini
[databases]
catalogo = host=pg-catalogo-eu-rw.datos.veltara.internal port=5432 dbname=catalogo

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_user = pgbouncer_auth
auth_query = SELECT usename, passwd FROM pgbouncer.get_auth($1)
pool_mode = transaction
max_client_conn = 4000
default_pool_size = 40
max_db_connections = 120
max_user_connections = 100
server_tls_sslmode = verify-full
server_tls_ca_file = /etc/pgbouncer/tls/ca.crt
client_tls_sslmode = require
client_tls_cert_file = /etc/pgbouncer/tls/server.crt
client_tls_key_file = /etc/pgbouncer/tls/server.key
server_reset_query = DISCARD ALL
ignore_startup_parameters = extra_float_digits
```

**Qué representa:** el pooler concentra miles de conexiones de aplicación en un número limitado de conexiones al servidor (S74D3 §5.7), con TLS en ambos lados, autenticación SCRAM mediante una función de consulta de credenciales con privilegios mínimos (en lugar de un archivo de contraseñas) y límites por usuario. En modo transacción, las aplicaciones no deben depender de estado de sesión (variables de sesión, `PREPARE` explícito fuera de la compatibilidad del pooler, bloqueos consultivos de sesión).

### 6.5 Extensiones del catálogo aprobado

```sql
-- En la base de datos catalogo (creada por la canalización de despliegue, S75D5)
CREATE SCHEMA IF NOT EXISTS extensiones;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements SCHEMA extensiones;
CREATE EXTENSION IF NOT EXISTS pgaudit;
CREATE EXTENSION IF NOT EXISTS pg_trgm  SCHEMA extensiones;
CREATE EXTENSION IF NOT EXISTS unaccent SCHEMA extensiones;
ALTER DATABASE catalogo SET search_path = "$user", public, extensiones;
SELECT extname, extversion FROM pg_extension ORDER BY 1;
```

**Qué representa:** solo las extensiones aprobadas (S69D3) y necesarias para el catálogo (búsqueda con acentos y errores tipográficos, S69D2), instaladas en un esquema dedicado; los paquetes están presentes en los tres nodos y en la región DR.

### 6.6 Lista de preparación para producción (E1.8)

| Área | Comprobación | Estado |
|---|---|---|
| Servidores | Tamaños según S74D3; volúmenes separados; THP desactivado; *huge pages* en uso | ☐ |
| Versiones | PostgreSQL 18.x, Patroni y extensiones idénticos en todos los nodos | ☐ |
| Integridad | `data_checksums = on` | ☐ |
| Alta disponibilidad | 3 nodos en 3 zonas; quórum síncrono; watchdog activo; DCS sano (S68D5) | ☐ |
| Failover básico | Switchover controlado ejecutado y endpoint redirigido (pruebas completas en S76D1/S77D2) | ☐ |
| Seguridad | Solo `hostssl` remoto; SCRAM; certificados válidos y rotación programada; sin superusuario para aplicaciones | ☐ |
| Pooling | 2 instancias de PgBouncer; límites configurados; TLS | ☐ |
| Auditoría y logs | pgaudit activo; logs llegando al SIEM | ☐ |
| Backups | Configurados y primera restauración probada (S76D3–D4) | ☐ |
| Monitorización | Métricas, alertas y paneles operativos (S76D5) | ☐ |
| DR | Standby cluster en UE-2 sincronizado (S76D1) | ☐ |
| Documentación | Ficha de servicio y runbooks básicos publicados (S71D5) | ☐ |
| Configuración | Configuración dinámica versionada; sin desviaciones no aprobadas | ☐ |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Conformidad con el DDT | Versiones, parámetros y topología según S74D6; desviaciones documentadas |
| Reproducibilidad | El clúster puede reconstruirse desde el repositorio (S75D5) |
| Seguridad desde el inicio | TLS, SCRAM, `pg_hba` restrictivo, auditoría antes de cargar datos |
| Homogeneidad | Todos los nodos y clústeres idénticos salvo lo documentado |
| Verificación | Lista de preparación completa y firmada |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Cambiar parámetros con `ALTER SYSTEM` en un nodo en lugar de en la configuración de Patroni | Nodos incoherentes; valores perdidos tras un failover |
| WAL en el mismo volumen que los datos sin dimensionarlo | Disco lleno y parada (S70D3) |
| THP activado | Latencias irregulares |
| Contraseñas en archivos de configuración | Secretos expuestos (S65D5) |
| Watchdog no disponible con `mode: required` | El nodo no puede ser líder (comportamiento esperado, pero bloquea el despliegue si no se prevé) |
| Pooler único | Punto único de fallo (S67D3) |
| Instalar extensiones solo en el primario | Fallos tras el failover |
| Admitir tráfico sin backups ni monitorización | Producción sin protección |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S75D3 Usuarios y datos | Roles, esquemas y cargas sobre la plataforma construida |
| S75D4 Rendimiento | Ajuste de parámetros por carga |
| S75D5 Automatización | Este procedimiento convertido en código |
| S76D1 HA PostgreSQL | DR regional, pruebas de failover, procedimientos |
| S76D3–D5 | Backups, recuperación y monitorización |

---

## 10. Referencias

- Alta disponibilidad con Patroni y standby cluster: Etapa IV (S50D5) · Ansible: S56 · Hardening y certificados: S65D2, S65D4 · Quórum y consenso: S68D4–D5
- [PostgreSQL 18 — Server Setup and Operation](https://www.postgresql.org/docs/18/runtime.html)
- [PostgreSQL — initdb (data checksums)](https://www.postgresql.org/docs/current/app-initdb.html)
- [Patroni — YAML Configuration Settings](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html)
- [PostgreSQL Yum Repository (PGDG)](https://yum.postgresql.org/)
