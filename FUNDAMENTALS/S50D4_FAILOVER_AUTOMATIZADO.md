# Semana 50 · Día 4 — Alta disponibilidad empresarial: Failover automatizado

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Failover automatizado de extremo a extremo en PostgreSQL
> **Tecnologías:** PostgreSQL 16/17/18, Patroni, etcd, HAProxy, PgBouncer, herramientas de automatización. Las herramientas externas deben contrastarse con su documentación.

---

## 1. Introducción

### 1.1 Definición

El **failover automatizado de extremo a extremo** es la capacidad de que, ante el fallo del primario, **todas las capas** de la arquitectura reaccionen sin intervención humana y de forma coordinada: detección del fallo, elección y promoción del nuevo primario, **cercado** del antiguo, **redirección** del tráfico (balanceadores, poolers, VIPs, DNS), **reconexión** de las aplicaciones, **reincorporación** del antiguo primario y **restablecimiento** de la redundancia y de las tareas periféricas (backups, archivado, supervisión).

### 1.2 Propósito

- Reducir el **RTO** a segundos o pocos minutos, sin depender de que alguien esté disponible y acierte bajo presión.
- Mantener el **RPO** acordado (cero con replicación síncrona).
- Hacer el comportamiento **predecible y repetible**, verificado con pruebas.
- Eliminar los **pasos manuales** posteriores que suelen olvidarse (reconfigurar backups, slots, monitorización).

### 1.3 Importancia y contexto

En S46D4 se estudió cómo Patroni decide y ejecuta el failover. Pero el failover del **gestor del clúster** es solo una parte: si PgBouncer sigue conectado al antiguo primario, si la VIP no se mueve, si los backups siguen apuntando al nodo caído o si la aplicación no reintenta, el servicio no se recupera realmente. Este tema trata la **automatización completa** y sus riesgos (failovers innecesarios, bucles, split-brain), con la perspectiva de las semanas anteriores.

---

## 2. Fundamentos y conceptos

### 2.1 Cadena de recuperación

```text
 1. Detección          Patroni/DCS: el líder no renueva su clave (ttl)
 2. Decisión           Candidato más apto (retraso, síncrono, etiquetas)
 3. Cercado            Antiguo primario degradado (no renueva) + watchdog
 4. Promoción          pg_promote en el candidato; nueva timeline
 5. Enrutamiento       HAProxy (/primary), VIP (vip-manager), DNS, servicios K8s
 6. Pooling            PgBouncer: cerrar conexiones obsoletas, reconectar
 7. Aplicación         Reconexión, reintentos idempotentes
 8. Reincorporación    pg_rewind o reconstrucción del antiguo primario
 9. Periféricos        Backups, archivado de WAL, slots permanentes, suscripciones lógicas,
                       trabajos programados, monitorización
10. Notificación       Alertas, registro del incidente, análisis posterior
```

El RTO percibido es el tiempo hasta completar el paso 7; los pasos 8–10 restablecen la **resiliencia**.

### 2.2 Herramientas de gestión de failover

| Herramienta | Detección y consenso | Cercado | Notas |
|---|---|---|---|
| **Patroni** | DCS con quórum (etcd/Consul/ZooKeeper/K8s) | Degradación + watchdog | Callbacks para integrar otras capas |
| **repmgr** (`repmgrd`) | Comprobaciones entre nodos; nodo **testigo** opcional | Scripts definidos por el usuario | Mayor riesgo de split-brain sin un consenso real; requiere diseño cuidadoso |
| **pg_auto_failover** | Nodo **monitor** que mantiene el estado | Máquina de estados coordinada por el monitor | El monitor es un componente crítico (debe protegerse) |
| **CloudNativePG** (Kubernetes) | API de Kubernetes | Gestión de pods y servicios | Actualiza los servicios `-rw`/`-ro` automáticamente |
| **Servicios gestionados** | Del proveedor | Del proveedor | Comportamiento según el servicio |

### 2.3 Integración de capas mediante callbacks

Patroni puede ejecutar **scripts** en eventos del ciclo de vida:

| Callback | Momento |
|---|---|
| `on_start` | Al arrancar PostgreSQL |
| `on_stop` | Al detenerlo |
| `on_restart` | Al reiniciarlo |
| `on_reload` | Al recargar la configuración |
| **`on_role_change`** | Al cambiar el rol (promoción a primario, degradación a réplica) |

El script recibe la acción, el nuevo rol y el nombre del clúster. Usos típicos: mover una VIP, actualizar un registro DNS, ordenar a PgBouncer que se reconecte, notificar al sistema de alertas, reconfigurar el agente de backups. Los callbacks deben ser **rápidos, idempotentes y tolerantes a fallos** (un callback que se cuelga no debe bloquear la HA).

### 2.4 Componentes de enrutamiento que se actualizan solos

| Componente | Mecanismo |
|---|---|
| **HAProxy** con chequeos a la API de Patroni | Se adapta solo (chequeo `/primary`) |
| **vip-manager** | Observa la clave de líder en el DCS y asigna la VIP al nodo líder |
| **Servicios de Kubernetes** gestionados por el operador | Se actualizan con el rol |
| **libpq multi-host** con `target_session_attrs=read-write` | El cliente encuentra el nuevo primario al reconectar |
| **DNS** | Requiere actualización activa (callback o Consul) y está limitado por el TTL y las cachés |

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura automatizada de referencia

```text
                 Aplicación (pool con validación, reintentos, timeouts)
                                │
                    PgBouncer (en servidores de aplicación)
                                │  host = VIP de escritura (vip-manager) o HAProxy
                                ▼
   ┌──────────── etcd (3) ─────────────┐
   │ /service/pg-erp/leader = pg2      │◄── vip-manager (asigna VIP al líder)
   └───────────────────────────────────┘◄── Patroni (pg1, pg2, pg3)
                                              │ on_role_change → notificación,
                                              │   reconfiguración de pgBackRest,
                                              │   aviso a PgBouncer, registro
                                              ▼
                          PostgreSQL pg1 / pg2 / pg3 (sync + async)
                                              │
                          pgBackRest: archivado desde el primario actual,
                          backups desde una réplica designada
```

### 3.2 Elementos periféricos a automatizar

| Elemento | Qué debe ocurrir tras el failover |
|---|---|
| **Archivado de WAL** | El nuevo primario archiva (configuración común en todos los nodos; la nueva timeline y su `.history` llegan al repositorio) |
| **Backups** | Se ejecutan contra el nuevo primario o la réplica designada; tras la nueva timeline, se recomienda un backup completo |
| **Slots permanentes** | Patroni los recrea en el nuevo primario si están configurados como permanentes |
| **Suscripciones lógicas** | Con slots lógicos sincronizados (PG 17+) continúan; si no, requieren resincronización |
| **Trabajos programados** (`pg_cron`, cron del SO) | Deben ejecutarse solo en el primario (comprobar `pg_is_in_recovery()` o usar la VIP de escritura) |
| **Monitorización** | Debe seguir al rol, no al nombre del host |
| **Réplica síncrona** | Patroni elige una nueva; si no hay candidatas, aplica la política (degradar o bloquear) |
| **Antiguo primario** | `pg_rewind` automático o reconstrucción (`patronictl reinit`) |

### 3.3 Protección frente a automatismos peligrosos

| Riesgo | Protección |
|---|---|
| **Failover innecesario** por problemas transitorios | `ttl`/`retry_timeout` adecuados, red y DCS estables, comprobación entre miembros |
| **Failover con pérdida inaceptable** | `maximum_lag_on_failover`, modo síncrono |
| **Bucles de failover** (*flapping*: el nuevo primario también falla por la misma causa, p. ej. una carga que agota la memoria) | Análisis de la causa antes de reincorporar; límites operativos; pausar la automatización (`patronictl pause`) mientras se investiga |
| **Split-brain** | DCS con quórum, watchdog, enrutamiento basado en el DCS (S46D5) |
| **Callbacks que fallan** | Scripts idempotentes con tiempos límite y registro; la HA no debe depender de su éxito |
| **Automatización de DR entre regiones** sin control humano | Failover regional normalmente manual o con confirmación (día 5) |

---

## 4. Funcionamiento interno: secuencia completa

### 4.1 Cronología de un failover automatizado

```text
t=0 s     El servidor pg1 (primario) pierde la alimentación.
t=0–30 s  Escrituras fallan (timeouts). La clave de líder en etcd expira a los ~30 s (ttl).
          (Lecturas en réplicas siguen funcionando.)
t≈32 s    pg2 (réplica síncrona, sin retraso) adquiere la clave y se promueve (timeline 7).
          Patroni ejecuta on_role_change(master/primary) en pg2:
            · registra el evento y envía una alerta;
            · ejecuta la reconfiguración de backups (stanza en el nuevo primario).
t≈33 s    vip-manager en pg2 ve la clave de líder → asigna la VIP de escritura a pg2.
          (O HAProxy marca pg2 UP en /primary tras rise × inter.)
t≈33–36 s PgBouncer: las conexiones de servidor al antiguo destino fallan; abre nuevas a la VIP.
          Aplicación: reintenta las transacciones fallidas → éxito.
t≈36 s    pg3 sigue a pg2; Patroni crea el slot para pg3 en pg2; pg3 pasa a síncrona.
t+ horas  pg1 vuelve: Patroni ejecuta pg_rewind contra pg2 y lo incorpora como réplica.
          Se lanza un backup completo en la nueva timeline.
```

### 4.2 RTO desglosado

| Componente | Duración típica | Cómo reducirlo |
|---|---|---|
| Detección (`ttl`) | 20–30 s | Bajar `ttl` (con cuidado) |
| Promoción | 1–5 s | Réplica sin retraso de aplicación |
| Enrutamiento | 1–10 s | VIP inmediata; chequeos de HAProxy más frecuentes |
| Reconexión de PgBouncer y aplicación | 1–10 s | Validación de conexiones, timeouts cortos, reintentos rápidos |
| **Total** | **~30–60 s** | |

### 4.3 Switchover automatizado (mantenimiento)

Para operaciones planificadas, la automatización (por ejemplo, con Ansible) combina:

1. Comprobaciones previas (estado del clúster, retraso, backups recientes).
2. `PAUSE` en PgBouncer (S50D3).
3. `patronictl switchover`.
4. `RECONNECT` + `RESUME` en PgBouncer.
5. Comprobaciones posteriores y registro.

Resultado: pausa de pocos segundos sin errores para la aplicación.

---

## 5. Conceptos técnicos importantes

### 5.1 Resiliencia en la aplicación

El failover automatizado solo es invisible si la aplicación:

| Práctica | Detalle |
|---|---|
| **Valida conexiones** del pool | Detectar conexiones rotas antes de usarlas (o al fallar) |
| **Timeouts** acotados | `connect_timeout`, `statement_timeout`, timeouts del pool: no esperar indefinidamente a un nodo caído |
| **Reintentos con espera exponencial** | Ante errores de conexión o de transacción abortada |
| **Idempotencia** | Reintentar sin duplicar efectos (claves de idempotencia, `INSERT ... ON CONFLICT`) |
| **Distinguir errores** | Reintentar errores transitorios (conexión, `40001` serialización, `57P01` admin shutdown, `25006` read-only), no los lógicos |
| **Circuit breaker** | Evitar tormentas de reintentos que saturen al nuevo primario |

### 5.2 Códigos de error relevantes (SQLSTATE)

| Código | Significado | Acción típica |
|---|---|---|
| `08006`, `08001`, `08003` | Errores de conexión | Reconectar y reintentar |
| `57P01` | `admin_shutdown` (el servidor se detiene) | Reconectar y reintentar |
| `25006` | `read_only_sql_transaction` (se escribió en un nodo que ya es réplica) | Reconectar al endpoint de escritura y reintentar |
| `40001` | `serialization_failure` | Reintentar la transacción |
| `40P01` | `deadlock_detected` | Reintentar la transacción |

### 5.3 Pruebas automatizadas (ingeniería del caos)

| Prueba | Automatización |
|---|---|
| Apagar el primario | Script que detiene la VM o el servicio y mide la interrupción vista por un cliente de prueba |
| Aislar el primario por red | Reglas de cortafuegos temporales |
| Saturar el primario | Carga artificial para comprobar que no hay failovers falsos |
| Matar el agente Patroni | Verificar el watchdog |
| Caída de un miembro de etcd / de la mayoría | Verificar comportamiento |
| Failover durante una carga de escritura | Verificar RPO con un registro de transacciones confirmadas |

Ejecutar estas pruebas en entornos de preproducción idénticos y, con madurez suficiente, en producción en ventanas controladas.

### 5.4 Observabilidad del failover

- **Eventos**: historial de Patroni (`patronictl history`), logs de Patroni, PostgreSQL, HAProxy, PgBouncer.
- **Métricas**: rol por nodo, timeline, duración de la interrupción (cliente de prueba), conexiones por nodo.
- **Alertas**: cambio de líder, clúster sin líder, réplica síncrona ausente, antiguo primario no reincorporado, backup pendiente en la nueva timeline.
- **Informe post-incidente** automático con la cronología.

---

## 6. Ejemplos ilustrativos

### 6.1 Callback de cambio de rol

```bash
#!/usr/bin/env bash
# /etc/patroni/callbacks/on_role_change.sh  <accion> <rol> <cluster>
set -u
ACCION="$1"; ROL="$2"; CLUSTER="$3"
LOG=/var/log/patroni/callbacks.log
echo "$(date -Is) $HOSTNAME $ACCION $ROL $CLUSTER" >> "$LOG"

if [[ "$ROL" == "primary" || "$ROL" == "master" ]]; then
  # Notificación (no bloqueante, con tiempo límite)
  timeout 5 curl -s -X POST -H 'Content-Type: application/json' \
    -d "{\"text\":\"[$CLUSTER] $HOSTNAME es el nuevo primario\"}" \
    "$ALERT_WEBHOOK_URL" >/dev/null 2>&1 &
  # Pedir a los PgBouncer que renueven sus conexiones de servidor
  for pgb in pgb-app1 pgb-app2; do
    timeout 5 psql -h "$pgb" -p 6432 -U pgbouncer_admin -d pgbouncer -c "RECONNECT erp;" >/dev/null 2>&1 &
  done
fi
exit 0
```

```yaml
# patroni.yml
postgresql:
  callbacks:
    on_role_change: /etc/patroni/callbacks/on_role_change.sh
```

**Qué representa:** un callback ligero, con tiempos límite y en segundo plano, que nunca falla (sale con 0) para no interferir con la HA. El nombre del rol (`primary` o `master`) depende de la versión de Patroni. La URL del webhook se toma de una variable de entorno, no del script.

### 6.2 VIP gestionada por el DCS

```yaml
# /etc/default/vip-manager.yml (vip-manager, herramienta de terceros)
ip: 10.0.4.100
netmask: 24
interface: eth0
trigger-key: "/service/pg-erp/leader"
trigger-value: "pg2"          # en cada nodo, su propio nombre
dcs-type: etcd
dcs-endpoints:
  - https://10.0.4.21:2379
  - https://10.0.4.22:2379
  - https://10.0.4.23:2379
```

**Qué representa:** en cada nodo, vip-manager asigna la VIP solo si la clave de líder contiene el nombre de ese nodo; así la VIP sigue al líder del DCS (no a quien "cree" ser primario). Los nombres de los parámetros dependen de la versión de la herramienta.

### 6.3 Reintentos en la aplicación (pseudocódigo)

```python
TRANSITORIOS = {"08006", "08001", "08003", "57P01", "25006", "40001", "40P01"}

def ejecutar_con_reintentos(operacion, max_intentos=6):
    espera = 0.5
    for intento in range(1, max_intentos + 1):
        try:
            with pool.transaction() as tx:
                return operacion(tx)          # la operación debe ser idempotente
        except DatabaseError as e:
            if e.sqlstate not in TRANSITORIOS or intento == max_intentos:
                raise
            time.sleep(espera + random.uniform(0, espera))   # espera exponencial con jitter
            espera = min(espera * 2, 8)
```

**Qué representa:** la pieza que convierte un failover de 30–60 s en una ralentización en lugar de un error para el usuario. La idempotencia de la operación es imprescindible para reintentar con seguridad.

### 6.4 Cliente de prueba para medir la interrupción

```bash
# Inserta una fila por segundo a través de la ruta de producción (PgBouncer → VIP)
while true; do
  ts=$(date +%s.%N)
  if psql "host=pgb-app1 port=6432 dbname=erp user=app_test connect_timeout=2" \
       -qAtc "INSERT INTO dba.latido_failover(ts_cliente) VALUES (to_timestamp($ts))" 2>/dev/null; then
    echo "$ts OK"
  else
    echo "$ts FALLO"
  fi
  sleep 1
done | tee /tmp/prueba_failover.log
```

**Qué representa:** durante una prueba de failover, el registro muestra la primera y la última línea con `FALLO` (interrupción real vista por un cliente) y, comparando con las filas de la tabla, si se perdió alguna escritura confirmada.

### 6.5 Switchover planificado automatizado (Ansible, esquema)

```yaml
- name: Switchover controlado del clúster pg-erp
  hosts: pg1
  tasks:
    - name: Comprobar que no hay retraso en la candidata
      command: patronictl -c /etc/patroni/patroni.yml list -f json
      register: estado
    - name: Pausar PgBouncer
      command: psql -h {{ item }} -p 6432 -U pgbouncer_admin -d pgbouncer -c "PAUSE erp;"
      loop: "{{ pgbouncers }}"
    - name: Switchover
      command: patronictl -c /etc/patroni/patroni.yml switchover pg-erp --leader pg1 --candidate pg2 --force
    - name: Renovar conexiones de servidor en PgBouncer
      command: psql -h {{ item }} -p 6432 -U pgbouncer_admin -d pgbouncer -c "RECONNECT erp;"
      loop: "{{ pgbouncers }}"
    - name: Reanudar PgBouncer
      command: psql -h {{ item }} -p 6432 -U pgbouncer_admin -d pgbouncer -c "RESUME erp;"
      loop: "{{ pgbouncers }}"
```

**Qué representa:** el procedimiento de switchover sin errores para la aplicación, codificado y repetible. En la práctica se añaden validaciones del JSON de estado, gestión de errores (reanudar PgBouncer siempre, incluso si el switchover falla) y registro.

---

## 7. Comparación con Oracle Database

| Paso | PostgreSQL (composición) | Oracle (integrado) |
|---|---|---|
| Detección y decisión | Patroni + etcd | Data Guard Broker + Fast-Start Failover (Observer) |
| Cercado | Degradación + watchdog | Autocierre de la primaria aislada (FSFO); expulsión de nodos (RAC) |
| Enrutamiento | HAProxy / vip-manager / DNS | Servicios por rol (Clusterware/Restart) |
| Notificación a clientes | No nativa (cierre de conexiones) | FAN (ONS) |
| Continuidad de la aplicación | Reintentos programados en la aplicación | Application Continuity / TAC, Transaction Guard |
| Reincorporación | `pg_rewind` | Reinstate con Flashback Database |
| Integraciones periféricas | Callbacks y automatización propia | Broker, Clusterware, RMAN con catálogo |

---

## 8. Enfoque profesional DBA

- **Diseñar la cadena completa**, no solo el failover del gestor: enrutamiento, pooling, aplicación, periféricos.
- **Usar mecanismos que sigan al DCS** (chequeos de HAProxy, vip-manager) en lugar de suposiciones locales.
- **Escribir callbacks** ligeros, idempotentes y con tiempos límite.
- **Exigir resiliencia** en las aplicaciones (reintentos, idempotencia, timeouts) y verificarla en pruebas.
- **Automatizar switchovers** planificados con pausa de PgBouncer.
- **Protegerse de automatismos peligrosos**: tiempos adecuados, límites de retraso, watchdog, pausa de la automatización durante investigaciones.
- **Medir RTO y RPO reales** con clientes de prueba en simulacros periódicos.
- **Registrar y revisar** cada failover (cronología, causa, mejoras).

---

## 9. Consideraciones técnicas

- **Automatizar el failover no elimina la interrupción**: la reduce a decenas de segundos.
- **Sin reintentos en la aplicación**, cada failover se traduce en errores visibles.
- **Los callbacks** pueden fallar o tardar: no deben ser críticos para la HA.
- **El DNS** es lento para failovers por TTL y cachés.
- **Un failover asíncrono** puede perder transacciones: la automatización no lo evita.
- **Los bucles de failover** requieren intervención humana y análisis de la causa.
- **Herramientas distintas** (repmgr, pg_auto_failover, operadores) tienen modelos de consenso y cercado distintos: elegir conociendo sus garantías.

---

## 10. Resumen conceptual

- El **failover automatizado de extremo a extremo** coordina **detección, decisión, cercado, promoción, enrutamiento, pooling, reconexión, reincorporación y periféricos**.
- **Patroni** resuelve la decisión y la promoción; **callbacks** (`on_role_change`) y componentes que siguen al DCS (**HAProxy**, **vip-manager**, servicios de Kubernetes) integran el resto.
- **PgBouncer** debe renovar sus conexiones; las **aplicaciones** deben validar conexiones, usar timeouts y **reintentar operaciones idempotentes**.
- El RTO típico es de **30–60 s**; el RPO depende del modo de replicación.
- Tras el failover hay que restablecer **réplicas, backups, archivado, slots, suscripciones y supervisión**.
- Riesgos: failovers innecesarios, bucles, callbacks problemáticos y split-brain; se mitigan con diseño, límites y pruebas periódicas automatizadas.

---

## 11. Referencias y documentación

- [Patroni — Callbacks y configuración YAML](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [Patroni — Replication modes / failover](https://patroni.readthedocs.io/en/latest/replication_modes.html)
- [vip-manager](https://github.com/cybertec-postgresql/vip-manager)
- [repmgr — Automatic failover with repmgrd](https://www.repmgr.org/docs/current/)
- [pg_auto_failover — Architecture](https://pg-auto-failover.readthedocs.io/)
- [CloudNativePG — Failover](https://cloudnative-pg.io/documentation/current/)
- [PostgreSQL — Appendix A. PostgreSQL Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [PgBouncer — Usage (PAUSE, RECONNECT, RESUME)](https://www.pgbouncer.org/usage.html)
