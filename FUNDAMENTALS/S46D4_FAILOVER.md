# Semana 46 · Día 4 — Replicación y alta disponibilidad: Failover

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Failover en un clúster PostgreSQL con Patroni
> **Tecnologías:** PostgreSQL 16/17/18, Patroni 3.x/4.x, etcd, HAProxy. Los parámetros de Patroni deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

El **failover** es el proceso por el cual, ante el **fallo no planificado** del primario, una réplica **asume el rol de primario** para restablecer el servicio de escritura. Se distingue del **switchover**, que es un cambio de rol **planificado** con el primario operativo.

| | Switchover | Failover |
|---|---|---|
| Motivo | Mantenimiento, pruebas, rebalanceo | Fallo del primario |
| Estado del primario | Operativo; se degrada ordenadamente | Caído o inalcanzable |
| Pérdida de datos | Ninguna (se transfiere todo el WAL antes de promover) | Posible con replicación asíncrona |
| Reincorporación del antiguo primario | Directa como réplica | Requiere `pg_rewind` o reconstrucción si divergió |
| Iniciador | Operador (`patronictl switchover`) | Automático (Patroni) o manual (`patronictl failover`) |

### 1.2 Propósito

- Reducir el **RTO** ante fallos del primario a segundos o pocos minutos, sin intervención humana.
- Garantizar que el nuevo primario sea el **candidato más adecuado** (más datos, más sano, permitido).
- Mantener el **RPO** dentro de lo acordado.
- Reorganizar el resto del clúster (réplicas, slots, balanceadores) alrededor del nuevo primario.

### 1.3 Importancia y contexto

En los días anteriores se estudiaron las piezas (Patroni, etcd, HAProxy). Hoy se analiza **el proceso completo** de failover, sus tiempos, sus decisiones, sus riesgos y cómo probarlo. Es el momento de la verdad de una arquitectura de alta disponibilidad: un failover que pierde datos inesperadamente, que tarda demasiado o que deja la aplicación conectada al nodo equivocado invalida el diseño.

---

## 2. Fundamentos y conceptos

### 2.1 Fases de un failover

```text
1. Fallo           El primario deja de funcionar (o de ser alcanzable).
2. Detección       El sistema concluye que el primario no está disponible.
3. Decisión        Se elige el candidato a nuevo primario.
4. Promoción       El candidato termina la recuperación y acepta escrituras.
5. Reconfiguración Las demás réplicas siguen al nuevo primario; el tráfico se redirige.
6. Reincorporación El antiguo primario, al volver, se convierte en réplica.
7. Normalización   Se restablece la redundancia (réplica síncrona, número de réplicas, backups).
```

### 2.2 Tiempo de failover

```text
RTO de escritura ≈ tiempo de detección + decisión y promoción + redirección del tráfico
                 ≈ ttl de Patroni (expiración del liderazgo)
                   + loop_wait (siguiente ciclo de las réplicas)
                   + aplicación del WAL pendiente en el candidato
                   + tiempo de detección del balanceador (rise × inter)
                   + reconexión de la aplicación
```

Con valores por defecto de Patroni (`ttl` 30 s, `loop_wait` 10 s) y HAProxy (chequeo cada 3 s), un failover típico deja las escrituras sin servicio **entre 30 y 60 segundos**. Reducir `ttl` acelera la detección pero aumenta el riesgo de **failovers falsos** ante problemas transitorios de red o de etcd.

### 2.3 Pérdida de datos (RPO) en el failover

| Replicación | Datos perdidos al promover |
|---|---|
| Asíncrona | Transacciones confirmadas en el primario cuyo WAL no llegó al candidato |
| Síncrona (`synchronous_mode` de Patroni) | Ninguna transacción confirmada, si se promueve la réplica síncrona |
| Síncrona estricta (`synchronous_mode_strict`) | Ninguna, y además el primario nunca confirma sin réplica síncrona |

Patroni limita la pérdida en modo asíncrono con **`maximum_lag_on_failover`** (por defecto 1 MB): una réplica cuyo retraso supere ese valor **no es elegible**. Si ninguna lo es, **no hay failover automático** (se prefiere no promover a perder más datos de lo permitido).

### 2.4 Criterios de elección del candidato en Patroni

Una réplica intenta convertirse en líder solo si se considera **la más sana** (*healthiest node*):

1. No tiene la etiqueta **`nofailover`**.
2. Su PostgreSQL está en ejecución y en recuperación (réplica).
3. Su retraso respecto a la última posición conocida del líder (`optime` en el DCS) no supera **`maximum_lag_on_failover`**.
4. En modo síncrono, es (o era) una **réplica síncrona** registrada en la clave `sync`.
5. Consulta por la API REST a las **demás réplicas**: si alguna tiene **más WAL recibido** (o mayor prioridad, según configuración y versión), se abstiene para dejar que esa gane.
6. Si el antiguo primario **sigue accesible por la API** y afirma estar sano, no compite (evita promover mientras el primario aún funciona, por ejemplo, si solo falló su conexión con el DCS de forma transitoria).

Cumplidas las condiciones, intenta **adquirir la clave de líder** en el DCS de forma atómica; solo una réplica lo consigue.

### 2.5 Failover manual

- `patronictl failover --candidate pg3` fuerza un failover a un candidato concreto, útil cuando el automático no se produce (por ejemplo, porque ninguna réplica cumple `maximum_lag_on_failover`) y el responsable **acepta** la posible pérdida de datos.
- En modo mantenimiento (`pause`) no hay failover automático; un failover manual sigue siendo posible.

---

## 3. Arquitectura: actores en el failover

### 3.1 Qué hace cada componente

| Componente | Papel en el failover |
|---|---|
| **Patroni del antiguo primario** | Si sigue vivo pero no puede renovar la clave de líder, **se degrada** (reinicia PostgreSQL como solo lectura o lo detiene) |
| **etcd** | Expira la clave de líder; garantiza que solo una réplica la adquiera; requiere quórum |
| **Patroni de las réplicas** | Detecta la ausencia de líder, evalúa su aptitud, compite por la clave, promueve o se reconfigura |
| **PostgreSQL del candidato** | Aplica el WAL pendiente y se promueve (nueva timeline) |
| **Watchdog** | Si el Patroni del primario se cuelga, reinicia el nodo antes de que su PostgreSQL pueda seguir aceptando escrituras sin liderazgo |
| **HAProxy** | Deja de enviar tráfico al antiguo primario y lo envía al nuevo según `/primary` |
| **Aplicaciones** | Reintentan conexiones y transacciones |

### 3.2 Escenarios de fallo y comportamiento esperado

| Escenario | Comportamiento con Patroni |
|---|---|
| Caída del servidor primario | La clave expira tras `ttl`; una réplica se promueve |
| PostgreSQL del primario se detiene, Patroni sigue vivo | Patroni intenta **reiniciarlo** (si falla durante `primary_start_timeout`, libera el liderazgo para permitir failover) |
| Patroni del primario se cuelga, PostgreSQL sigue vivo | El watchdog reinicia el nodo; sin watchdog, PostgreSQL podría seguir aceptando escrituras mientras otra réplica se promueve (riesgo de split-brain, día 5) |
| El primario pierde la red con etcd y con las réplicas | No puede renovar → se degrada; en el lado con quórum, una réplica se promueve |
| etcd pierde el quórum | El primario no puede renovar → se degrada; **no hay primario** hasta que etcd vuelva (salvo `failsafe_mode`) |
| Disco del primario lleno | PostgreSQL se detiene (PANIC); Patroni intenta reiniciarlo; si no lo consigue, puede producirse failover (y el nuevo primario no tendrá ese problema si el disco era local) |
| Réplica caída | Sin failover; Patroni elimina la réplica del modo síncrono si era síncrona (salvo `strict`) |

### 3.3 Parámetros de Patroni relacionados

| Parámetro | Efecto |
|---|---|
| `ttl`, `loop_wait`, `retry_timeout` | Tiempos de detección y tolerancia |
| `maximum_lag_on_failover` | Retraso máximo para ser candidato |
| `primary_start_timeout` (antes `master_start_timeout`) | Tiempo que Patroni intenta recuperar el PostgreSQL del primario antes de permitir el failover (0 = failover inmediato) |
| `synchronous_mode`, `synchronous_mode_strict`, `synchronous_node_count` | Garantías de RPO |
| `check_timeline` | Evita que una réplica con timeline antigua se promueva |
| `use_pg_rewind` | Reincorporación automática del antiguo primario |
| `nofailover`, `failover_priority` (etiquetas) | Exclusión y prioridad de candidatos |
| `failsafe_mode` (Patroni 3.0+) | Mantener el primario si el DCS cae pero todos los miembros se ven entre sí (día 5) |

---

## 4. Funcionamiento interno: secuencia detallada

### 4.1 Failover automático paso a paso

```text
t = 0 s    El servidor pg1 (primario) cae.
           Su clave de líder en etcd tiene un lease con ttl = 30 s, renovado por última vez
           unos segundos antes.

t ≈ 25 s   La clave de líder expira (ttl desde la última renovación).

t ≈ 25–35 s  En su siguiente ciclo (loop_wait = 10 s), pg2 y pg3 detectan que no hay líder.
           Cada uno:
             · Comprueba su propio estado y retraso (optime del último líder conocido).
             · Pregunta a la API REST de los demás miembros por su posición de WAL.
             · pg2 tiene más WAL recibido → pg3 se abstiene.
           pg2 adquiere la clave de líder en etcd (transacción atómica).

t ≈ 35 s   Patroni de pg2 promueve PostgreSQL (pg_ctl promote): termina la recuperación,
           nueva timeline, acepta escrituras.
           Actualiza la clave de miembros y el historial en etcd.

t ≈ 35–40 s  pg3, en su ciclo, ve el nuevo líder y actualiza primary_conninfo hacia pg2
           (sigue la nueva timeline). Patroni crea en pg2 el slot para pg3.

t ≈ 38–45 s  HAProxy: /primary de pg2 devuelve 200 → tras rise × inter, pg2 UP en el backend
           de escritura. Las aplicaciones reconectan.

Más tarde  pg1 vuelve. Su Patroni ve que hay otro líder y una timeline más nueva:
           ejecuta pg_rewind contra pg2 y arranca como réplica.
```

### 4.2 Promoción en PostgreSQL

Patroni ejecuta la promoción con `pg_ctl promote` (o la función equivalente). Internamente (S44D2):

1. El proceso startup termina de aplicar el WAL recibido.
2. Se selecciona una nueva timeline y se escribe el archivo `.history`.
3. Se eliminan los archivos de señal y se realiza un checkpoint.
4. El servidor acepta escrituras.

El tiempo de la promoción depende del **WAL recibido pero no aplicado** en el candidato: un candidato con mucho retraso de aplicación (por ejemplo, por conflictos con consultas largas) tardará más en estar disponible.

### 4.3 Degradación del antiguo primario

Si el antiguo primario sigue vivo pero aislado (no puede actualizar el DCS):

1. Su Patroni detecta que no puede renovar la clave tras `retry_timeout`.
2. **Se degrada**: reinicia PostgreSQL en modo solo lectura (o lo detiene), de forma que **deja de aceptar escrituras** antes de que expire su `ttl` (de ahí la regla `loop_wait + 2 × retry_timeout ≤ ttl`).
3. Su API REST deja de responder 200 en `/primary`: HAProxy lo saca del backend de escritura.

Esta degradación preventiva, combinada con el watchdog, es lo que impide dos primarios simultáneos.

### 4.4 Reincorporación del antiguo primario

| Situación | Acción de Patroni |
|---|---|
| No divergió (switchover, o failover sin WAL no replicado) | Arranca como réplica directamente |
| Divergió y `use_pg_rewind: true` (con checksums o `wal_log_hints`) | `pg_rewind` contra el nuevo líder y arranque como réplica |
| `pg_rewind` falla o no es aplicable | Según configuración: reconstrucción automática (`remove_data_directory_on_rewind_failure`) o intervención (`patronictl reinit`) |

Las transacciones que el antiguo primario confirmó y que no llegaron al nuevo primario se **pierden** al rebobinar. Si son importantes, deben extraerse **antes** (por ejemplo, conservando una copia del directorio de datos o analizando su WAL con `pg_waldump`).

---

## 5. Conceptos técnicos importantes

### 5.1 Failover falsos

Un **failover falso** es una promoción provocada por un problema transitorio (pausa de la red, latencia de etcd, pausa de la máquina virtual, saturación de CPU que impide al agente renovar a tiempo) cuando el primario en realidad seguía sano. Consecuencias: interrupción innecesaria, posible pérdida de datos (asíncrono) y necesidad de reincorporar el antiguo primario.

Mitigación:

- Valores de `ttl`/`retry_timeout` que toleren las pausas habituales del entorno.
- etcd con discos y red de baja latencia.
- Recursos suficientes para el agente Patroni (no estrangulado por la carga).
- Comprobación entre miembros vía API (Patroni no promueve si el primario sigue respondiendo como sano).

### 5.2 Efectos en la aplicación

| Efecto | Mitigación |
|---|---|
| Conexiones rotas | Pools con validación y reconexión |
| Transacciones en curso abortadas | Reintento idempotente en la aplicación |
| Errores "read-only transaction" si escribe en el antiguo primario degradado | `shutdown-sessions` en HAProxy, reconexión |
| Lecturas desactualizadas en réplicas | Tolerancia o lectura del primario |
| Transacciones confirmadas perdidas (asíncrono) | Modo síncrono para datos críticos; conciliación con sistemas externos |
| Secuencias que "saltan" | Normal (S44D2); no deben suponerse consecutivas |

### 5.3 Pruebas de failover

Un failover **no probado** no es fiable. Pruebas habituales en un entorno representativo:

| Prueba | Qué se valida |
|---|---|
| Switchover planificado | Procedimiento, tiempo de interrupción, reconexión de la aplicación |
| Apagado abrupto del servidor primario | Failover automático, RTO, RPO |
| Parada del servicio PostgreSQL del primario | Reinicio local frente a failover (`primary_start_timeout`) |
| Corte de red del primario | Degradación del aislado y promoción en el lado con quórum |
| Caída de un miembro de etcd | Sin impacto |
| Caída de la mayoría de etcd | Degradación del primario; comportamiento esperado documentado |
| Réplica síncrona caída | Comportamiento de las escrituras (síncrono vs estricto) |
| Reincorporación del antiguo primario | `pg_rewind` automático |
| Failover bajo carga | Datos perdidos (con herramientas que registren transacciones confirmadas), errores de la aplicación |

Cada prueba debe **medir** los tiempos y **verificar** los datos, y sus resultados alimentar los runbooks.

### 5.4 Después del failover

- Verificar el estado (`patronictl list`, HAProxy, aplicación).
- Restablecer la **redundancia** (antiguo primario reincorporado, réplica síncrona disponible).
- Verificar **backups** y **archivado de WAL** en el nuevo primario (la nueva timeline debe archivarse; el siguiente backup base es recomendable).
- Revisar **slots permanentes** y suscripciones lógicas (sincronización de slots, PG 17+).
- Analizar la **causa raíz** del fallo.
- Documentar el incidente (tiempos reales, datos afectados).

---

## 6. Ejemplos ilustrativos

### 6.1 Log de Patroni en la réplica que gana el liderazgo

```text
INFO: no action. I am (pg2), a secondary, and following a leader (pg1)
...
WARNING: Request failed to pg1: GET http://10.0.4.11:8008/patroni (... Connection refused)
INFO: Got response from pg3 http://10.0.4.13:8008/patroni: {"state": "running", "role": "replica", "xlog": {"received_location": 50331648, ...}}
INFO: Lock owner: None; I am pg2
INFO: Got response from pg3 ...
INFO: promoted self to leader by acquiring session lock
server promoting
INFO: cleared rewind state after becoming the leader
INFO: no action. I am (pg2), the leader with the lock
```

**Interpretación:** pg2 detectó que no había dueño de la clave de líder, comparó su posición con la de pg3, adquirió la clave (*session lock*) y se promovió. Los mensajes exactos varían según la versión de Patroni.

### 6.2 Estado tras el failover

```bash
patronictl -c /etc/patroni/patroni.yml list
```

```text
+ Cluster: pg-erp (7449815220381234567) ---+-----------+----+-----------+
| Member | Host       | Role         | State     | TL | Lag in MB |
+--------+------------+--------------+-----------+----+-----------+
| pg1    | 10.0.4.11  | Replica      | stopped   |    |   unknown |
| pg2    | 10.0.4.12  | Leader       | running   |  6 |           |
| pg3    | 10.0.4.13  | Sync Standby | streaming |  6 |         0 |
+--------+------------+--------------+-----------+----+-----------+
```

```bash
patronictl -c /etc/patroni/patroni.yml history
```

```text
+----+-----------+------------------------------+----------------------------------+--------+
| TL |       LSN | Reason                       | Timestamp                        | New Leader |
+----+-----------+------------------------------+----------------------------------+--------+
|  4 | 805306528 | no recovery target specified | 2026-12-10T09:31:12.210+00:00    | pg1    |
|  5 | 822083744 | no recovery target specified | 2026-12-22T14:02:47.880+00:00    | pg2    |
+----+-----------+------------------------------+----------------------------------+--------+
```

**Interpretación:** pg2 es el nuevo líder en la timeline 6; pg3 ya es su réplica síncrona; pg1 sigue caído. El historial registra cada cambio de timeline y el LSN de bifurcación.

### 6.3 Ninguna réplica elegible

```text
INFO: Lock owner: None; I am pg3
INFO: Member pg3 exceeds maximum replication lag
WARNING: Not candidate for promotion: lag 12582912 > maximum_lag_on_failover 1048576
```

**Interpretación:** pg3 tiene 12 MB de retraso y el máximo permitido es 1 MB: no se promueve. Si ninguna réplica es elegible, el clúster queda **sin primario** hasta que el antiguo vuelva o un operador decida un failover manual aceptando la pérdida:

```bash
patronictl -c /etc/patroni/patroni.yml failover pg-erp --candidate pg3 --force
```

### 6.4 Medir la interrupción desde el cliente (prueba)

```bash
# Escribe un registro por segundo a través de HAProxy y anota los fallos
while true; do
  if psql "host=haproxy-vip port=5000 dbname=erp user=app_test connect_timeout=2" \
          -qAtc "INSERT INTO dba.prueba_failover(ts) VALUES (now()) RETURNING ts" 2>/dev/null; then
    :
  else
    echo "$(date +%T) ERROR"
  fi
  sleep 1
done
```

```sql
-- Tras la prueba, en el nuevo primario: detectar huecos y registros perdidos
SELECT ts, lead(ts) OVER (ORDER BY ts) - ts AS hueco
FROM   dba.prueba_failover
ORDER  BY hueco DESC NULLS LAST
LIMIT  3;
```

**Qué representa:** una prueba sencilla que mide la interrupción real de escrituras (el hueco máximo entre registros) y, comparando con los registros que el cliente creyó confirmados, la posible pérdida de datos en modo asíncrono.

### 6.5 Ajuste de tiempos (configuración dinámica)

```bash
patronictl -c /etc/patroni/patroni.yml edit-config pg-erp \
  --set ttl=20 --set loop_wait=5 --set retry_timeout=7 --force
```

**Qué representa:** un failover más rápido (detección en torno a 20 s), cumpliendo `loop_wait + 2 × retry_timeout ≤ ttl` (5 + 14 = 19 ≤ 20). Solo es recomendable si etcd y la red tienen latencias bajas y estables; de lo contrario aumentan los failovers falsos.

### 6.6 Conservar transacciones del antiguo primario antes de rebobinar

```bash
# Antes de que Patroni reincorpore pg1 (por ejemplo, con el clúster en pause o pg1 aislado):
cp -a /pgdata/17/main /pgdata/rescate_pg1_$(date +%F)
# Analizar el WAL posterior al punto de bifurcación (LSN del historial) para identificar
# transacciones confirmadas en pg1 que no llegaron a pg2
pg_waldump -p /pgdata/rescate_pg1_2026-12-22/pg_wal -s 0/31000000 | grep COMMIT | head
```

**Qué representa:** en un failover asíncrono con datos críticos, la copia del antiguo primario permite investigar y, si es necesario, reconstruir manualmente las transacciones perdidas antes de que `pg_rewind` las descarte. Es un procedimiento excepcional; la prevención es el modo síncrono.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + Patroni | Oracle Data Guard |
|---|---|---|
| Failover automático | Patroni (consenso en etcd) | **Fast-Start Failover** (broker + observer) |
| Umbral de detección | `ttl` (por defecto 30 s) | `FastStartFailoverThreshold` (por defecto 30 s) |
| Límite de pérdida de datos | `maximum_lag_on_failover`, modo síncrono | `FastStartFailoverLagLimit` (modo Maximum Performance), modos de protección |
| Degradación del antiguo primario | Patroni se degrada si no renueva la clave | El primario aislado se detiene si pierde contacto con observer y standby (*shutdown* por FSFO) |
| Reincorporación | `pg_rewind` | **Reinstate** con Flashback Database |
| Redirección de clientes | HAProxy, multi-host | Servicios por rol, FAN, TAF/Application Continuity |

Se estudiará en la semana 48 (Fast-start failover).

---

## 8. Enfoque profesional DBA

- **Definir RTO y RPO** del clúster y elegir la configuración (síncrono, `maximum_lag_on_failover`, tiempos) que los cumpla.
- **Conocer cada fase** del failover y su duración en el entorno real.
- **Garantizar la degradación del antiguo primario**: tiempos coherentes y watchdog activo.
- **Probar periódicamente** switchover y failover, bajo carga, midiendo interrupción y pérdida de datos.
- **Preparar a la aplicación**: reconexión, reintentos idempotentes, separación lectura/escritura.
- **Supervisar** el estado del clúster, el retraso de las réplicas candidatas y el DCS.
- **Tras cada failover**: restablecer redundancia, verificar backups y archivado, analizar la causa y documentar.
- **Decidir de antemano** quién autoriza un failover manual con pérdida de datos cuando el automático no ocurre.

---

## 9. Consideraciones técnicas

- **Asíncrono implica posible pérdida** de las últimas transacciones confirmadas.
- **`maximum_lag_on_failover`** puede impedir el failover automático: es una protección, no un fallo.
- **Tiempos agresivos** aumentan los failovers falsos; tiempos conservadores alargan el RTO.
- **Sin watchdog**, un agente colgado puede dejar un primario aceptando escrituras sin liderazgo.
- **Sin quórum en etcd**, no hay failover posible (y el primario se degrada).
- **El retraso de aplicación** del candidato alarga la promoción.
- **`pg_rewind` descarta** las transacciones no replicadas del antiguo primario.
- **Slots, suscripciones lógicas y archivado** deben revisarse en el nuevo primario.

---

## 10. Resumen conceptual

- El **failover** promueve una réplica ante el fallo no planificado del primario; el **switchover** es un cambio de rol planificado sin pérdida de datos.
- Fases: **fallo, detección, decisión, promoción, reconfiguración, reincorporación y normalización**.
- En Patroni, la detección se basa en la **expiración de la clave de líder** (`ttl`); el candidato debe ser el **más sano** (retraso ≤ `maximum_lag_on_failover`, síncrono si aplica, sin `nofailover`, con más WAL que los demás).
- El antiguo primario **se degrada** si no puede renovar su liderazgo; el **watchdog** cubre el caso de un agente colgado.
- El RTO típico es de **30–60 s** con valores por defecto; el RPO depende del **modo de replicación**.
- La reincorporación usa **`pg_rewind`** (descartando lo no replicado).
- Un failover solo es fiable si se **prueba** periódicamente y la aplicación sabe **reconectar y reintentar**.

---

## 11. Referencias y documentación

- [Patroni — Replication modes y failover](https://patroni.readthedocs.io/en/latest/replication_modes.html)
- [Patroni — Dynamic Configuration Settings (ttl, loop_wait, maximum_lag_on_failover)](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [Patroni — patronictl switchover / failover](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [Patroni — Watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [Patroni — FAQ](https://patroni.readthedocs.io/en/latest/faq.html)
- [PostgreSQL — Failover](https://www.postgresql.org/docs/current/warm-standby-failover.html)
- [PostgreSQL — pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
- [Oracle Data Guard Broker — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/) (referencia comparativa)
