# Semana 46 · Día 1 — Replicación y alta disponibilidad: Patroni

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Patroni
> **Tecnologías:** Patroni (proyecto de código abierto, versiones 3.x/4.x) sobre PostgreSQL 16/17/18. Patroni no forma parte de PostgreSQL: sus parámetros y comandos deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

**Patroni** es un gestor de alta disponibilidad para PostgreSQL. Se ejecuta como un **agente** en cada servidor del clúster, controla el ciclo de vida de la instancia PostgreSQL local (arranque, parada, configuración, promoción, reincorporación como réplica) y se coordina con los demás agentes mediante un **almacén de configuración distribuido** (*Distributed Configuration Store*, **DCS**), como etcd, Consul, ZooKeeper o la API de Kubernetes.

Su función central es garantizar que en cada momento exista **como máximo un primario** y que, si este falla, una réplica adecuada sea **promovida automáticamente**.

### 1.2 Propósito

- **Failover automático** cuando el primario deja de estar disponible.
- **Switchover** controlado (cambio de rol planificado) con un comando.
- **Prevención del split-brain** mediante un bloqueo de líder en el DCS.
- **Gestión centralizada de la configuración** de PostgreSQL en todos los nodos.
- **Creación y reincorporación automática de réplicas** (`pg_basebackup`, `pg_rewind`).
- Exponer el **estado de cada nodo** por una API REST, para que balanceadores (HAProxy, día 3) y monitorización enruten y supervisen correctamente.

### 1.3 Importancia y contexto

La semana 44 mostró que PostgreSQL ofrece las piezas de la replicación física y la promoción, pero **no decide por sí mismo** cuándo promover ni impide que haya dos primarios. Patroni es la herramienta más extendida para automatizar esas decisiones, y es la base de muchas distribuciones y operadores de PostgreSQL en Kubernetes. Esta semana construye la arquitectura completa: Patroni (hoy), etcd como DCS (día 2), HAProxy como punto de acceso (día 3), y el análisis del failover (día 4) y del split-brain (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 El problema que resuelve

Para automatizar la alta disponibilidad hay que responder, de forma fiable y sin intervención humana:

1. ¿El primario está realmente caído, o solo hay un problema de red entre algunos nodos?
2. Si está caído, ¿qué réplica promover (la más actualizada, la síncrona)?
3. ¿Cómo garantizar que el antiguo primario no siga aceptando escrituras?
4. ¿Cómo se entera la aplicación de dónde está el nuevo primario?
5. ¿Cómo se reincorpora el antiguo primario como réplica?

Patroni delega la pregunta 1 y la garantía de unicidad (3) en el **consenso del DCS**, implementa 2 y 5, y facilita 4 mediante su API REST.

### 2.2 El líder y la clave de líder

- En el DCS existe una **clave de líder** (*leader key*) con un **tiempo de vida** (TTL).
- El agente del primario la **renueva** periódicamente. Mientras la tenga, es el único autorizado a ser primario.
- Si el primario no puede renovarla (caída del servidor, del agente, o pérdida de conexión con el DCS), la clave **expira** al cumplirse el TTL.
- Las réplicas detectan que no hay líder y compiten por **adquirir** la clave mediante una operación atómica del DCS (*compare-and-set* / creación exclusiva). Solo una puede conseguirla; esa se promueve.
- Un primario que **no logra renovar** su clave se **degrada** a sí mismo (deja de aceptar escrituras), para no coexistir con un nuevo líder.

Esta es la base de la prevención del split-brain (día 5).

### 2.3 Ciclo de alta disponibilidad (HA loop)

Cada agente ejecuta un ciclo cada **`loop_wait`** segundos (por defecto 10):

```text
1. Leer el estado del clúster en el DCS (líder, miembros, configuración).
2. Comprobar el estado de PostgreSQL local.
3. Decidir:
   - Si soy líder y PostgreSQL está sano → renovar la clave de líder.
   - Si soy líder y no puedo renovar → degradarme.
   - Si soy réplica y hay líder → asegurar que replico de él (primary_conninfo, slots).
   - Si soy réplica y NO hay líder → intentar ser el nuevo líder si soy el más apto.
   - Si PostgreSQL está detenido → arrancarlo en el rol correcto.
4. Publicar mi estado (rol, LSN, timeline, etiquetas) en el DCS.
```

### 2.4 Parámetros temporales clave

| Parámetro | Por defecto | Significado |
|---|---|---|
| **`ttl`** | 30 s | Tiempo de vida de la clave de líder; tras ese tiempo sin renovación, el clúster considera que no hay líder |
| **`loop_wait`** | 10 s | Intervalo del ciclo de HA |
| **`retry_timeout`** | 10 s | Tiempo de reintento de operaciones contra el DCS y PostgreSQL antes de considerarlas fallidas |

Deben cumplir aproximadamente `loop_wait + 2 × retry_timeout ≤ ttl`, para que un líder sano siempre tenga tiempo de renovar su clave aun con reintentos. Con los valores por defecto, un failover automático suele producirse en unos **30–40 segundos** tras la caída del primario.

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura típica

```text
                 ┌──────────────────────────────┐
                 │   Clúster DCS (etcd × 3)     │
                 │   /service/pg-erp/leader     │
                 │   /service/pg-erp/members/*  │
                 │   /service/pg-erp/config     │
                 └──────▲──────────▲──────────▲─┘
                        │          │          │
        ┌───────────────┴──┐ ┌─────┴────────┐ ┌┴───────────────┐
        │ Nodo pg1         │ │ Nodo pg2     │ │ Nodo pg3       │
        │ Patroni (líder)  │ │ Patroni      │ │ Patroni        │
        │ REST :8008       │ │ REST :8008   │ │ REST :8008     │
        │ PostgreSQL       │ │ PostgreSQL   │ │ PostgreSQL     │
        │ (primario)  ─────┼─► réplica      │ │ réplica        │
        └──────────────────┘ └──────────────┘ └────────────────┘
                        ▲          ▲          ▲
                        └──── HAProxy consulta /primary, /replica ────┐
                                                                      │
                                                           Aplicaciones
```

### 3.2 Componentes de Patroni

| Componente | Función |
|---|---|
| **Agente Patroni** | Proceso (Python) en cada nodo; es el **padre** de PostgreSQL: lo arranca y lo detiene. PostgreSQL **no** debe gestionarse con systemd/pg_ctl directamente |
| **DCS** | Almacena el estado del clúster y la clave de líder; proporciona el consenso |
| **API REST** | Expone el estado del nodo y permite operaciones; base de los chequeos de salud del balanceador |
| **`patronictl`** | Herramienta de línea de comandos para consultar y operar el clúster |
| **Archivo de configuración local** (`patroni.yml`) | Configuración del nodo: nombre, conexión al DCS, API REST, rutas, autenticación, parámetros de arranque |
| **Configuración dinámica** (en el DCS) | Parámetros comunes a todo el clúster (ttl, loop_wait, parámetros de PostgreSQL, modo síncrono...), modificables con `patronictl edit-config` |

### 3.3 Claves en el DCS

Bajo un espacio de nombres (por defecto `/service/<scope>/`, donde `scope` es el nombre del clúster):

| Clave | Contenido |
|---|---|
| `leader` | Nombre del nodo líder (con TTL) |
| `members/<nodo>` | Estado de cada nodo: rol, estado, URL de conexión y API, LSN, timeline, etiquetas (con TTL) |
| `config` | Configuración dinámica del clúster |
| `initialize` | Identificador del sistema; indica que el clúster ya fue inicializado |
| `history` | Historial de failovers/switchovers y timelines |
| `failover` | Solicitudes de switchover/failover manuales pendientes |
| `sync` | Nodo(s) síncrono(s) actual(es) en modo síncrono |
| `status` / `optime` | Última posición de WAL conocida del líder y estado de slots permanentes |
| `failsafe` | Estado del modo *failsafe* (si se usa) |

### 3.4 API REST

| Endpoint | Respuesta 200 si... | Uso |
|---|---|---|
| `GET /primary` (antes `/master`) | El nodo es el **primario** con la clave de líder | Chequeo de salud para el tráfico de escritura |
| `GET /replica` | El nodo es una **réplica** sana (en streaming y sin etiqueta `noloadbalance`) | Tráfico de lectura |
| `GET /replica?lag=10MB` | Réplica con retraso menor al indicado | Lecturas con frescura mínima |
| `GET /read-only` | Primario o réplica (puede atender lecturas) | Lecturas que también pueden ir al primario |
| `GET /sync`, `/async` | Réplica síncrona / asíncrona | Enrutar según el tipo de réplica |
| `GET /health` | PostgreSQL está en ejecución | Comprobación básica |
| `GET /leader` | El nodo tiene la clave de líder (incluido el líder de un *standby cluster*) | |
| `GET /patroni`, `/cluster`, `/history`, `/config` | Información detallada (JSON) | Monitorización |
| `POST /switchover`, `/failover`, `/restart`, `/reload`, `/reinitialize` | Operaciones (protegidas con autenticación) | Automatización |

El valor de la API es que **refleja la verdad del DCS**: un nodo solo responde 200 a `/primary` si **tiene la clave de líder**, no solo porque su PostgreSQL acepte escrituras.

### 3.5 Etiquetas (*tags*) de nodo

| Etiqueta | Efecto |
|---|---|
| `nofailover: true` | El nodo **nunca** será promovido automáticamente (por ejemplo, un nodo de DR o de informes) |
| `noloadbalance: true` | `/replica` devuelve error: no recibe tráfico de lectura |
| `clonefrom: true` | Preferido como origen para clonar nuevas réplicas |
| `replicatefrom: nodo` | Replica en cascada desde otro nodo |
| `nosync: true` | Nunca será elegido como réplica síncrona |
| `failover_priority` (versiones recientes) | Prioridad relativa en la elección de candidato |

---

## 4. Funcionamiento interno

### 4.1 Arranque (bootstrap) de un clúster nuevo

1. Los agentes arrancan y consultan el DCS: no existe la clave `initialize`.
2. Compiten por crear `initialize`; el ganador ejecuta el **bootstrap** (por defecto `initdb`, o un método personalizado, por ejemplo restaurar un backup).
3. Crea los usuarios definidos (superusuario, replicación), arranca PostgreSQL y toma la clave de líder.
4. Los demás agentes ven que hay líder y **clonan** su PostgreSQL con `pg_basebackup` (o un método configurado), arrancan como réplicas y se conectan al líder.

### 4.2 Gestión de PostgreSQL

- Patroni genera `postgresql.conf` a partir de su configuración (dejando la configuración original como `postgresql.base.conf` incluida), y gestiona `pg_hba.conf`, `primary_conninfo`, `primary_slot_name` y los archivos de señal (`standby.signal`).
- Los cambios de parámetros se hacen con **`patronictl edit-config`** (configuración dinámica para todo el clúster) o en `patroni.yml` (local). Patroni aplica recargas o indica que se necesita reinicio (`pending restart`).
- **`ALTER SYSTEM`** no debe usarse para parámetros gestionados por Patroni: escribiría en `postgresql.auto.conf`, que tiene prioridad, generando discrepancias entre nodos.

### 4.3 Slots de replicación

Con `use_slots: true` (por defecto), Patroni crea en el primario un **slot físico por cada réplica** y lo elimina cuando el miembro desaparece. También puede mantener **slots permanentes** (por ejemplo, para un receptor de WAL o un suscriptor lógico) que se recrean en el nuevo primario tras un failover. Los riesgos de retención estudiados en S44D3 siguen aplicando.

### 4.4 Modo síncrono

| Parámetro | Efecto |
|---|---|
| `synchronous_mode: true` | Patroni gestiona `synchronous_standby_names` eligiendo réplicas sanas; solo una réplica síncrona puede ser promovida automáticamente (garantiza no perder transacciones confirmadas) |
| `synchronous_mode_strict: true` | Si no hay ninguna réplica síncrona disponible, las escrituras se **bloquean** en lugar de degradar a asíncrono |
| `synchronous_node_count` | Número de réplicas síncronas |

Sin `strict`, si la réplica síncrona cae, Patroni **vacía** `synchronous_standby_names` para no bloquear las escrituras (degradación consciente, S44D4).

### 4.5 Reincorporación de nodos

- Si el antiguo primario vuelve tras un failover, Patroni detecta que su timeline diverge del líder y, con **`use_pg_rewind: true`**, ejecuta `pg_rewind` (S44D2) para reincorporarlo como réplica.
- Si `pg_rewind` no es posible o falla, puede **reconstruirlo** con `pg_basebackup` (`remove_data_directory_on_rewind_failure`, `remove_data_directory_on_diverged_timelines`), o el DBA ejecuta **`patronictl reinit`**.

### 4.6 Modo mantenimiento

**`patronictl pause`** pone el clúster en **modo mantenimiento**: Patroni deja de tomar decisiones automáticas (no hace failover, no reinicia PostgreSQL), aunque sigue informando del estado. Es necesario para intervenciones manuales (por ejemplo, actualizar binarios). **`patronictl resume`** reactiva la automatización. Olvidar reanudar deja el clúster **sin alta disponibilidad**.

---

## 5. Conceptos técnicos importantes

### 5.1 `patronictl`: comandos principales

| Comando | Función |
|---|---|
| `patronictl list` | Estado de los miembros: rol, estado, timeline, retraso |
| `patronictl switchover [--leader X] [--candidate Y] [--scheduled ...]` | Cambio de rol planificado |
| `patronictl failover [--candidate Y]` | Failover manual (cuando no hay líder sano o se fuerza) |
| `patronictl edit-config` / `show-config` | Ver y modificar la configuración dinámica |
| `patronictl restart <cluster> [nodo]` / `reload` | Reiniciar o recargar PostgreSQL de forma coordinada |
| `patronictl reinit <cluster> <nodo>` | Reconstruir una réplica desde cero |
| `patronictl pause` / `resume` | Modo mantenimiento |
| `patronictl history` | Historial de cambios de líder |
| `patronictl query` | Ejecutar SQL en un miembro |

### 5.2 Requisitos de diseño

| Elemento | Recomendación |
|---|---|
| Número de nodos PostgreSQL | Al menos 2 (primario + réplica); 3 para mantener una réplica durante un failover o mantenimiento |
| DCS | Clúster con **quórum** (3 o 5 miembros), preferiblemente en hosts distintos de los de PostgreSQL o al menos repartidos (día 2) |
| Watchdog | Activar el **watchdog** del kernel (softdog o hardware) para que un nodo con Patroni colgado se reinicie antes de que expire el TTL (día 5) |
| Red | Baja latencia entre nodos y DCS; redes redundantes |
| Acceso de la aplicación | HAProxy (día 3), cadenas de conexión multi-host o IP virtual gestionada |
| Backups | Patroni **no** hace backups: integrar pgBackRest/Barman/`pg_basebackup` + archivado de WAL |
| Supervisión | API REST, `patronictl list`, métricas de PostgreSQL y del DCS |

### 5.3 Qué no hace Patroni

- No es un balanceador de carga ni un pooler de conexiones (HAProxy, PgBouncer).
- No hace backups ni gestiona el archivado de WAL.
- No resuelve la pérdida de datos inherente a la replicación asíncrona (salvo con modo síncrono).
- No protege frente a errores lógicos.
- No sustituye al consenso: depende de un DCS sano.

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de un nodo (`patroni.yml`)

```yaml
scope: pg-erp                 # nombre del clúster (espacio de nombres en el DCS)
namespace: /service/
name: pg1                     # nombre único del nodo

restapi:
  listen: 0.0.0.0:8008
  connect_address: 10.0.4.11:8008
  authentication:
    username: patroni_api
    password: "********"

etcd3:
  hosts: 10.0.4.21:2379,10.0.4.22:2379,10.0.4.23:2379
  protocol: https
  cacert: /etc/patroni/ca.crt

bootstrap:
  dcs:                        # configuración dinámica inicial (luego vive en el DCS)
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576     # 1 MB
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"
        archive_mode: "on"
        archive_command: "pgbackrest --stanza=pg-erp archive-push %p"
  initdb:
    - encoding: UTF8
    - data-checksums

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 10.0.4.11:5432
  data_dir: /pgdata/17/main
  bin_dir: /usr/lib/postgresql/17/bin
  authentication:
    superuser:   { username: postgres,   password: "********" }
    replication: { username: replicador, password: "********" }
  pg_hba:
    - hostssl replication replicador 10.0.4.0/24 scram-sha-256
    - hostssl all         all        10.0.0.0/16 scram-sha-256

watchdog:
  mode: required              # no ser líder si no hay watchdog disponible
  device: /dev/watchdog

tags:
  nofailover: false
  noloadbalance: false
```

**Qué representa:** un nodo del clúster `pg-erp` que usa etcd (API v3) como DCS, expone su API REST autenticada, inicializa el clúster con checksums, gestiona el archivado con una herramienta de backup, usa slots, `pg_rewind` y modo síncrono, y exige el watchdog para ser líder. Las contraseñas deben gestionarse fuera del archivo (variables de entorno o un gestor de secretos) en producción.

### 6.2 Estado del clúster

```bash
patronictl -c /etc/patroni/patroni.yml list
```

```text
+ Cluster: pg-erp (7449815220381234567) ---+-----------+----+-----------+
| Member | Host       | Role         | State     | TL | Lag in MB |
+--------+------------+--------------+-----------+----+-----------+
| pg1    | 10.0.4.11  | Leader       | running   |  4 |           |
| pg2    | 10.0.4.12  | Sync Standby | streaming |  4 |         0 |
| pg3    | 10.0.4.13  | Replica      | streaming |  4 |         0 |
+--------+------------+--------------+-----------+----+-----------+
```

**Qué representa:** `pg1` es el líder, `pg2` la réplica síncrona y `pg3` una réplica asíncrona; todos en la timeline 4, sin retraso. El número entre paréntesis es el identificador del sistema PostgreSQL.

### 6.3 Consultar la API REST

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://10.0.4.11:8008/primary   # 200
curl -s -o /dev/null -w "%{http_code}\n" http://10.0.4.12:8008/primary   # 503
curl -s http://10.0.4.12:8008/patroni | jq '{role, state, timeline, "lag": .replication_state}'
```

**Qué representa:** solo el líder responde 200 en `/primary`. Este comportamiento es el que usa HAProxy para enviar las escrituras únicamente al primario legítimo.

### 6.4 Switchover planificado

```bash
patronictl -c /etc/patroni/patroni.yml switchover pg-erp --leader pg1 --candidate pg2 --force
```

```text
Successfully switched over to "pg2"
+ Cluster: pg-erp (7449815220381234567) ---+-----------+----+-----------+
| Member | Host       | Role         | State     | TL | Lag in MB |
+--------+------------+--------------+-----------+----+-----------+
| pg1    | 10.0.4.11  | Replica      | streaming |  5 |         0 |
| pg2    | 10.0.4.12  | Leader       | running   |  5 |           |
| pg3    | 10.0.4.13  | Sync Standby | streaming |  5 |         0 |
+--------+------------+--------------+-----------+----+-----------+
```

**Qué representa:** Patroni detiene limpiamente el primario, espera a que `pg2` reciba todo el WAL, lo promueve (timeline 5) y reconfigura `pg1` y `pg3` para replicar de él. Sin pérdida de datos y con una interrupción de escrituras de pocos segundos.

### 6.5 Cambiar un parámetro de PostgreSQL en todo el clúster

```bash
patronictl -c /etc/patroni/patroni.yml edit-config pg-erp \
  --set postgresql.parameters.work_mem=64MB --force
patronictl -c /etc/patroni/patroni.yml list     # columna "Pending restart" si el parámetro lo requiere
```

**Qué representa:** la configuración dinámica se guarda en el DCS y Patroni la aplica en todos los nodos (recarga). Para parámetros que exigen reinicio, se coordina con `patronictl restart`.

### 6.6 Modo mantenimiento

```bash
patronictl -c /etc/patroni/patroni.yml pause pg-erp --wait
# ... intervención manual ...
patronictl -c /etc/patroni/patroni.yml resume pg-erp --wait
```

**Qué representa:** durante la pausa, Patroni no hará failover ni reiniciará PostgreSQL. La salida de `list` muestra "Maintenance mode: on" como recordatorio.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + Patroni | Oracle Data Guard + Broker |
|---|---|---|
| Gestor de HA | Patroni (externo, código abierto) | **Data Guard Broker** (`DMON`, `DGMGRL`), integrado |
| Failover automático | Nativo en Patroni (consenso del DCS) | **Fast-Start Failover** con un **Observer** externo |
| Consenso / árbitro | DCS (etcd, Consul, ZooKeeper, Kubernetes) | Observer + primario + standby (requiere que dos de tres estén de acuerdo) |
| Switchover | `patronictl switchover` | `DGMGRL> SWITCHOVER TO ...` |
| Reincorporación del antiguo primario | `pg_rewind` automático | **Reinstate** automático con Flashback Database |
| Clúster activo-activo | No (un solo primario) | **RAC** (semana 49) |

Fast-Start Failover y el Observer se estudian en la semana 48.

---

## 8. Enfoque profesional DBA

- **Gestionar PostgreSQL siempre a través de Patroni** (no con `pg_ctl` ni systemd directamente) y configurar con `patronictl edit-config`, no con `ALTER SYSTEM`.
- **Diseñar el DCS** con quórum y en ubicaciones independientes (día 2).
- **Activar el watchdog** y entender su papel en la prevención del split-brain.
- **Elegir síncrono o asíncrono** según el RPO, con `maximum_lag_on_failover` coherente.
- **Integrar backups y archivado de WAL**; Patroni no los hace.
- **Proteger la API REST** (autenticación, TLS, red restringida).
- **Supervisar** el estado (`patronictl list`, API), el DCS, el retraso y el modo mantenimiento.
- **Practicar** switchover, failover y reincorporación periódicamente.
- **Documentar** la topología, las etiquetas y los procedimientos (runbooks).

---

## 9. Consideraciones técnicas

- **Patroni depende del DCS**: si el DCS pierde el quórum, el primario se degrada (salvo `failsafe_mode`, día 5).
- **`ttl`, `loop_wait`, `retry_timeout`** determinan la rapidez del failover y la tolerancia a fallos transitorios: valores bajos detectan antes pero provocan más failovers falsos.
- **`ALTER SYSTEM`** puede contradecir la configuración de Patroni.
- **El modo mantenimiento** desactiva la alta disponibilidad: debe reanudarse siempre.
- **`use_pg_rewind`** requiere checksums de datos o `wal_log_hints`.
- **La terminología** cambió (`master` → `primary`) en la API y la configuración en versiones recientes; los endpoints antiguos pueden estar desaprobados o eliminados.
- **Patroni es software externo**: su versión, la del DCS y la de PostgreSQL deben ser compatibles y mantenerse actualizadas.

---

## 10. Resumen conceptual

- **Patroni** es un agente por nodo que controla PostgreSQL y se coordina mediante un **DCS** para automatizar la alta disponibilidad.
- El líder mantiene una **clave de líder con TTL** en el DCS; si no puede renovarla, se **degrada**; si expira, las réplicas compiten por ella y **una sola** se promueve.
- El **ciclo de HA** (`loop_wait`) y los parámetros **`ttl`** y **`retry_timeout`** determinan los tiempos de detección y failover.
- La **API REST** (`/primary`, `/replica`, `/health`...) refleja el rol real según el DCS y alimenta a los balanceadores.
- **`patronictl`** permite listar, hacer switchover, failover, editar configuración, reiniciar, reconstruir réplicas y pausar.
- Gestiona **slots**, **modo síncrono**, **`pg_rewind`** y la **configuración** de PostgreSQL de forma centralizada.
- No hace backups, no es balanceador y no protege frente a errores lógicos.

---

## 11. Referencias y documentación

- [Patroni — Documentación oficial](https://patroni.readthedocs.io/en/latest/)
- [Patroni — YAML Configuration Settings](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [Patroni — Dynamic Configuration Settings](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [Patroni — REST API](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [Patroni — patronictl](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [Patroni — Replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html)
- [Patroni — Watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [Repositorio de Patroni (GitHub)](https://github.com/patroni/patroni)
- [PostgreSQL — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
