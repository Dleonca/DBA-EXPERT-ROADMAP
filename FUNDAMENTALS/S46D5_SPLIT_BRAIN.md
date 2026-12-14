# Semana 46 · Día 5 — Replicación y alta disponibilidad: Split-brain

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Split-brain (cerebro dividido)
> **Tecnologías:** PostgreSQL 16/17/18, Patroni 3.x/4.x, etcd, HAProxy. Los parámetros de Patroni deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

El **split-brain** (cerebro dividido) es la situación en la que **dos o más nodos de un clúster se comportan simultáneamente como primario**, aceptando escrituras de forma independiente. Cada uno desarrolla su propia historia de datos a partir del punto en que se separaron, y esas historias **no pueden fusionarse automáticamente**.

### 1.2 Propósito del tema

- Comprender **cómo** puede producirse un split-brain en un clúster PostgreSQL con alta disponibilidad.
- Conocer los **mecanismos** que lo previenen (consenso, liderazgo con TTL, degradación, watchdog, cercado).
- Saber **detectarlo** y **recuperarse** de él minimizando la pérdida de datos.

### 1.3 Importancia y contexto

El split-brain es el **peor fallo** de una arquitectura de alta disponibilidad, peor que la indisponibilidad: una base de datos caída no pierde datos, pero dos primarios divergentes generan **datos contradictorios** (pedidos duplicados, saldos inconsistentes, identificadores repetidos) que alguien tendrá que conciliar manualmente, a menudo con impacto en clientes, contabilidad o cumplimiento normativo. Por eso todas las decisiones de diseño de los días anteriores (DCS con quórum, clave de líder con TTL, degradación automática, watchdog, chequeos de HAProxy contra la API de Patroni) giran en torno a **evitarlo**.

---

## 2. Fundamentos y conceptos

### 2.1 Cómo se produce

| Causa | Mecanismo |
|---|---|
| **Partición de red** | El primario queda aislado de los demás; otro nodo se promueve, pero el antiguo primario sigue aceptando escrituras de los clientes que aún lo alcanzan |
| **Pausa del primario** | La máquina virtual se congela (migración en vivo, snapshot, sobrecarga), una pausa larga del sistema o del agente; el liderazgo expira y otro nodo se promueve; al "despertar", el antiguo primario sigue creyéndose primario durante un instante |
| **Agente de HA colgado** | Patroni deja de funcionar pero PostgreSQL sigue aceptando escrituras; nadie lo degrada |
| **Promoción manual fuera del gestor** | Un operador ejecuta `pg_ctl promote` o `SELECT pg_promote()` en una réplica mientras el primario funciona |
| **DCS inconsistente o mal configurado** | Varios clústeres de etcd independientes, quórum mal calculado, DCS sin consenso real |
| **Gestor de HA mal configurado** | Tiempos incoherentes (`ttl` menor que el tiempo necesario para degradarse), watchdog desactivado |
| **Clientes con rutas directas** | Aplicaciones que se conectan directamente a una IP de nodo, sin pasar por el mecanismo de enrutamiento |
| **Restauración de un nodo antiguo** | Un nodo restaurado desde un snapshot o backup arranca como primario |

### 2.2 El problema fundamental: "¿está caído o solo no lo veo?"

En un sistema distribuido, **no es posible distinguir** con certeza entre un nodo caído y un nodo lento o inalcanzable. Por eso la prevención no se basa en "detectar que el primario está muerto", sino en:

1. **Consenso:** solo el grupo que tiene la **mayoría** puede decidir quién es líder.
2. **Liderazgo con caducidad (lease):** el liderazgo es un **permiso temporal** que debe renovarse; quien no puede renovarlo debe **dejar de actuar** antes de que caduque.
3. **Cercado (*fencing*):** garantizar físicamente que el antiguo primario **no puede** seguir aceptando escrituras (reiniciarlo, apagarlo, aislarlo), sin depender de su cooperación.

### 2.3 Cercado: STONITH y watchdog

| Técnica | Funcionamiento |
|---|---|
| **STONITH** (*Shoot The Other Node In The Head*) | Un componente externo apaga o reinicia el nodo sospechoso (por ejemplo, a través de la gestión de energía, el hipervisor o la API de la nube) antes de promover a otro |
| **Watchdog** (autocercado) | Un temporizador del hardware o del kernel que **reinicia el propio nodo** si el software no lo "alimenta" a tiempo. Patroni lo alimenta mientras es líder y funciona correctamente; si el agente se cuelga, el watchdog reinicia el servidor antes de que expire el liderazgo |
| **Cercado de red/almacenamiento** | Bloquear el acceso del nodo sospechoso a la red de clientes o al almacenamiento compartido |
| **Cercado lógico** | Retirar el nodo de los balanceadores (HAProxy), revocar su VIP |

Patroni se basa en el **autocercado** (degradarse al perder el liderazgo + watchdog), complementado por el **cercado lógico** (HAProxy solo enruta al líder del DCS).

### 2.4 Disponibilidad frente a consistencia

Ante una partición de red, un sistema distribuido debe elegir (teorema CAP):

- **Consistencia:** solo el lado con mayoría sigue aceptando escrituras; el lado minoritario se detiene. Puede haber indisponibilidad, pero nunca dos primarios.
- **Disponibilidad:** ambos lados siguen aceptando escrituras. No hay indisponibilidad, pero las historias divergen.

Patroni con etcd está diseñado para **priorizar la consistencia**: ante la duda, prefiere **no tener primario** antes que tener dos.

---

## 3. Arquitectura: mecanismos de prevención en Patroni

### 3.1 Capas de protección

```text
Capa 1  Consenso del DCS (etcd, quórum)        → solo un nodo puede tener la clave de líder
Capa 2  Clave de líder con TTL                 → el liderazgo caduca si no se renueva
Capa 3  Degradación del primario               → quien no renueva se degrada antes de que caduque
Capa 4  Watchdog                               → si el agente se cuelga, el nodo se reinicia
Capa 5  Enrutamiento basado en el DCS          → HAProxy solo envía tráfico a /primary (líder real)
Capa 6  Replicación síncrona (opcional)        → ningún commit se confirma sin una réplica que lo tenga
Capa 7  Procedimientos operativos              → nunca promover fuera de Patroni; control de accesos
```

### 3.2 Tiempos que deben cumplirse

```text
loop_wait + 2 × retry_timeout ≤ ttl
```

- Un líder sano necesita, en el peor caso, completar un ciclo y reintentar sus operaciones antes de que caduque su clave.
- Un líder que **no puede** renovar debe degradarse **antes** de que otro nodo pueda adquirir la clave (que ocurrirá al expirar `ttl`).
- El **watchdog** se configura para disparar **antes** de que expire `ttl` (Patroni lo ajusta con `safety_margin`), de modo que un agente colgado provoca el reinicio del nodo antes de que exista otro líder.

### 3.3 Watchdog en Patroni

| Parámetro (`watchdog`) | Efecto |
|---|---|
| `mode: off` | Sin watchdog |
| `mode: automatic` | Usar el watchdog si está disponible; si no, continuar sin él |
| `mode: required` | No convertirse en líder si el watchdog no está disponible |
| `device` | Dispositivo (normalmente `/dev/watchdog`, con el módulo `softdog` o un watchdog hardware) |
| `safety_margin` | Margen (segundos) entre el disparo del watchdog y la expiración del liderazgo |

`softdog` es un watchdog **software** del kernel: protege frente a un Patroni colgado, pero no frente a un kernel completamente bloqueado (para eso, watchdog **hardware** o del hipervisor).

### 3.4 Modo *failsafe* (Patroni 3.0+)

Por defecto, si el DCS **no está disponible** (por ejemplo, etcd pierde el quórum), el primario se degrada: seguro, pero provoca indisponibilidad aunque todos los nodos PostgreSQL estén sanos y conectados entre sí.

Con **`failsafe_mode: true`**:

- Si el líder no puede acceder al DCS, intenta contactar **por la API REST con todos los miembros** conocidos del clúster.
- Si **todos** le confirman que lo aceptan como líder, **sigue siendo primario** aunque el DCS esté caído.
- Si no puede contactar con alguno, se degrada como de costumbre.

Reduce la indisponibilidad por fallos del DCS sin abrir la puerta al split-brain, porque exige el acuerdo de **todos** los miembros (no solo de una mayoría). Su comportamiento detallado debe consultarse en la documentación de la versión.

### 3.5 Replicación síncrona como barrera

Con `synchronous_mode_strict`, un primario aislado **no puede confirmar** ninguna transacción (no tiene réplica síncrona que la reconozca): aunque siguiera aceptando conexiones, las escrituras quedarían bloqueadas esperando confirmación. Es una protección adicional contra los efectos del split-brain (no contra el split-brain en sí), a costa de disponibilidad.

---

## 4. Funcionamiento interno: escenarios

### 4.1 Partición de red con Patroni correctamente configurado

```text
Antes:   [pg1 primario + etcd1]  ─╳─  [pg2, pg3 réplicas + etcd2, etcd3]

Lado A (minoría): pg1 no puede renovar la clave (etcd1 sin quórum)
                  → tras retry_timeout, Patroni de pg1 se DEGRADA (PostgreSQL de solo lectura)
                  → /primary de pg1 devuelve 503 → HAProxy deja de enviar escrituras

Lado B (mayoría): la clave expira tras ttl → pg2 la adquiere y se promueve
                  → /primary de pg2 devuelve 200 → HAProxy envía escrituras a pg2

Resultado: en ningún momento hay dos nodos aceptando escrituras con liderazgo válido.
Ventana de riesgo: clientes que estén conectados a pg1 por rutas que no pasan por HAProxy,
hasta que pg1 se degrade (antes de que pg2 se promueva, si los tiempos son correctos).
```

### 4.2 Pausa de la máquina virtual del primario

```text
t=0     La VM de pg1 se congela (por ejemplo, 60 s).
t≈30    La clave expira; pg2 se promueve.
t=60    La VM de pg1 se reanuda. Su PostgreSQL sigue siendo primario y tiene conexiones abiertas.
        Patroni de pg1 se reanuda, intenta renovar la clave → descubre que el líder es pg2.
        → se degrada inmediatamente.
Riesgo: entre la reanudación de la VM y la degradación (fracción de segundo a pocos segundos),
        pg1 podría aceptar escrituras de conexiones ya abiertas.
Mitigación: watchdog (el temporizador también se congela con la VM en muchos hipervisores,
        por lo que conviene un watchdog del hipervisor o deshabilitar pausas no controladas),
        replicación síncrona (las escrituras de pg1 no se confirman sin réplica síncrona),
        HAProxy con shutdown-sessions.
```

### 4.3 Patroni colgado en el primario

- Sin watchdog: PostgreSQL de pg1 sigue aceptando escrituras; la clave expira; pg2 se promueve; **split-brain** mientras los clientes sigan llegando a pg1 (por ejemplo, conexiones persistentes no cerradas por HAProxy, o conexiones directas).
- Con watchdog: Patroni deja de alimentarlo; el watchdog **reinicia el servidor** antes de que expire `ttl`; cuando pg2 se promueve, pg1 ya no acepta escrituras.

### 4.4 Promoción manual fuera de Patroni

Un operador ejecuta `SELECT pg_promote();` en pg3 "para probar". pg3 empieza a aceptar escrituras en una nueva timeline, pero Patroni del primario pg1 sigue siendo líder en el DCS: **dos primarios**. HAProxy (si chequea `/primary`) seguirá enviando tráfico solo a pg1, pero cualquier cliente conectado directamente a pg3 escribirá allí. Patroni detectará la anomalía en pg3 (un nodo que se cree primario sin tener la clave) y lo degradará en su ciclo, pero las escrituras hechas en ese intervalo divergen.

**Regla operativa:** en un clúster gestionado por Patroni, toda acción sobre roles se hace con `patronictl`.

### 4.5 Detección

| Señal | Fuente |
|---|---|
| Más de un nodo con `pg_is_in_recovery() = false` | Consulta directa a cada nodo |
| Nodos en **timelines distintas** con escrituras recientes | `pg_control_checkpoint()`, `patronictl list` |
| Más de un servidor UP en el backend de escritura de HAProxy | Estadísticas de HAProxy |
| Mensajes de Patroni sobre nodos que se creen primario sin tener la clave | Logs de Patroni |
| Errores de la aplicación por claves duplicadas o datos inconsistentes | Aplicación |

La detección debe estar **automatizada** con alertas, porque cada segundo de split-brain aumenta la divergencia.

---

## 5. Conceptos técnicos importantes

### 5.1 Recuperación de un split-brain

1. **Detener la divergencia:** aislar inmediatamente uno de los primarios (normalmente el que **no** tiene la clave de líder en el DCS): detener su PostgreSQL o cortar su acceso de red. No reiniciar ni rebobinar todavía.
2. **Preservar evidencia:** copia del directorio de datos y del WAL del nodo aislado (contiene las transacciones divergentes).
3. **Determinar el punto de bifurcación:** timeline y LSN en que se separaron (archivos `.history`, `patronictl history`, `pg_controldata`).
4. **Identificar las transacciones divergentes** del nodo perdedor: con `pg_waldump` sobre su WAL desde el punto de bifurcación, o arrancando la copia en un entorno aislado y comparando datos con el ganador (por ejemplo, filas con fechas de modificación posteriores al punto de bifurcación).
5. **Decidir el ganador:** normalmente el que tiene el liderazgo válido y más tráfico; es una decisión de negocio cuando ambos recibieron escrituras importantes.
6. **Conciliar:** reintroducir en el ganador, de forma controlada, las transacciones del perdedor que deban conservarse (con validación de negocio: duplicados, secuencias, dependencias).
7. **Reincorporar** el perdedor como réplica (`pg_rewind` o reconstrucción).
8. **Análisis de causa raíz** y medidas correctoras.

La conciliación es manual y costosa: la verdadera solución es la **prevención**.

### 5.2 Errores de diseño que favorecen el split-brain

| Error | Consecuencia |
|---|---|
| DCS de 2 miembros, o etcd en un solo nodo | Sin consenso real o punto único de fallo |
| etcd repartido 2+1 entre dos CPDs sin tercera ubicación | Comportamiento correcto (sin split-brain), pero sin failover automático si cae el CPD mayoritario; tentación de "forzar" manualmente |
| Watchdog desactivado | Agente colgado = primario sin control |
| `ttl` demasiado bajo respecto a `loop_wait`/`retry_timeout` | El primario no llega a degradarse antes de que otro se promueva |
| Aplicaciones conectando directamente a IPs de nodos | Escriben en un primario degradado o aislado |
| Chequeos de balanceador solo TCP | Envían escrituras a cualquier nodo que acepte conexiones |
| Herramientas de HA superpuestas (Patroni + scripts propios de promoción) | Decisiones contradictorias |
| VIP gestionada por un mecanismo distinto del DCS | La VIP puede quedar en el nodo equivocado |

### 5.3 Clústeres en dos centros de datos

| Situación | Comportamiento correcto |
|---|---|
| Se pierde el enlace entre CPDs; cada CPD tiene nodos PostgreSQL | Solo el CPD con mayoría de etcd puede tener primario; el otro **no** debe promover |
| Cae el CPD con la mayoría de etcd | Sin tercera ubicación, **no hay failover automático**: es correcto. El failover al CPD superviviente debe ser una **decisión humana** con un procedimiento que garantice que el otro CPD está realmente caído o aislado (cercado) |
| Se añade una tercera ubicación (testigo de etcd) | El CPD que conserva contacto con el testigo tiene mayoría y puede hacer failover automático |

### 5.4 Pruebas

| Prueba | Resultado esperado |
|---|---|
| Aislar el primario por red (iptables) | Se degrada antes de que otro se promueva; nunca hay dos con `/primary` = 200 |
| Congelar el proceso Patroni del primario (`kill -STOP`) | El watchdog reinicia el nodo |
| Pausar la VM del primario más de `ttl` | Al reanudarse, se degrada de inmediato; verificar si aceptó alguna escritura |
| Detener la mayoría de etcd | Primario degradado (o mantenido en `failsafe_mode` si todos los miembros se ven) |
| Promoción manual de una réplica (en pruebas) | Patroni la detecta y la degrada; medir la ventana |

---

## 6. Ejemplos ilustrativos

### 6.1 Activar el watchdog del kernel

```bash
# Cargar el módulo softdog y dar acceso al usuario de Patroni
modprobe softdog
echo softdog > /etc/modules-load.d/softdog.conf
chown postgres /dev/watchdog
```

```yaml
# patroni.yml
watchdog:
  mode: required
  device: /dev/watchdog
  safety_margin: 5
```

```text
# Log de Patroni al convertirse en líder
INFO: Software Watchdog activated with 25 second timeout, timing slack 5 seconds
```

**Qué representa:** el nodo líder alimenta el watchdog en cada ciclo; si el agente se bloquea, el kernel reinicia el servidor en 25 s, antes de que la clave de líder (ttl 30 s) expire. Con `mode: required`, un nodo sin watchdog funcional no se convertirá en líder. (El permiso sobre `/dev/watchdog` debe persistirse con una regla udev o similar.)

### 6.2 Comprobación de que solo hay un primario

```bash
for n in pg1 pg2 pg3; do
  echo -n "$n: "
  psql -h $n -U monitor -d postgres -Atc \
    "SELECT CASE WHEN pg_is_in_recovery() THEN 'replica' ELSE 'PRIMARIO' END,
            (SELECT timeline_id FROM pg_control_checkpoint())"
done
```

```text
pg1: PRIMARIO|6
pg2: PRIMARIO|7
pg3: replica|7
```

**Interpretación:** **split-brain**: pg1 y pg2 aceptan escrituras, en timelines distintas (6 y 7). pg2 es el primario de la timeline más reciente (y presumiblemente el líder en el DCS); pg1 debe aislarse inmediatamente. Esta comprobación debe ejecutarse periódicamente como alerta.

### 6.3 Alerta en HAProxy: más de un servidor de escritura activo

```bash
echo "show stat" | socat stdio /run/haproxy/admin.sock \
  | awk -F, '$1=="pg_primary" && $2!="BACKEND" && $2!="FRONTEND" && $18=="UP" {n++} END {print n+0}'
```

**Qué representa:** número de servidores UP en el backend de escritura (columna de estado del CSV de estadísticas). Cualquier valor distinto de 1 es una alerta: 0 = sin primario; 2 o más = posible split-brain o chequeos mal configurados.

### 6.4 Aislar el primario sobrante

```bash
# En pg1 (el que no tiene la clave de líder):
patronictl -c /etc/patroni/patroni.yml list            # confirmar quién es el líder en el DCS
systemctl stop patroni                                 # detiene Patroni y su PostgreSQL
# Si PostgreSQL no se detiene (Patroni bloqueado):
pg_ctl -D /pgdata/17/main stop -m immediate
# Conservar los datos para conciliación antes de cualquier rewind
cp -a /pgdata/17/main /pgdata/split_brain_pg1_$(date +%F_%H%M)
```

**Qué representa:** primero se detiene la divergencia, después se preserva la evidencia. Solo cuando las transacciones divergentes se hayan analizado se reincorpora pg1 (`patronictl reinit` o `pg_rewind`).

### 6.5 Localizar transacciones divergentes

```bash
# Punto de bifurcación según el archivo de historia de la timeline 7 (en pg2)
cat /pgdata/17/main/pg_wal/00000007.history
#  6	0/3A0012F8	no recovery target specified

# WAL de pg1 (timeline 6) posterior al punto de bifurcación: commits divergentes
pg_waldump -p /pgdata/split_brain_pg1_2026-12-22_1410/pg_wal \
           -t 6 -s 0/3A0012F8 | grep -E 'COMMIT' | head
```

```text
rmgr: Transaction ... tx: 1188201, lsn: 0/3A0019A0, ... desc: COMMIT 2026-12-22 14:02:51.118 UTC
rmgr: Transaction ... tx: 1188203, lsn: 0/3A002210, ... desc: COMMIT 2026-12-22 14:02:51.402 UTC
...
```

**Interpretación:** todas las transacciones confirmadas en pg1 después del LSN `0/3A0012F8` en la timeline 6 no existen en pg2. Para conocer su contenido, lo más práctico suele ser arrancar la copia de pg1 en un entorno aislado y comparar las tablas afectadas con pg2 (por ejemplo, filas creadas o modificadas después de las 14:02:47).

### 6.6 Modo failsafe

```bash
patronictl -c /etc/patroni/patroni.yml edit-config pg-erp --set failsafe_mode=true --force
```

```text
# Con etcd caído y todos los miembros accesibles entre sí:
INFO: Got response from pg2 http://10.0.4.12:8008/failsafe: Accepted
INFO: Got response from pg3 http://10.0.4.13:8008/failsafe: Accepted
INFO: continue to run as a leader because failsafe mode is enabled and all members are accessible
```

**Qué representa:** el primario sigue funcionando durante la caída del DCS porque todos los miembros lo reconocen. Si alguno no respondiera, se degradaría. (Mensajes ilustrativos; dependen de la versión.)

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + Patroni | Oracle |
|---|---|---|
| Árbitro | DCS con quórum (etcd) | Data Guard: **Observer** de Fast-Start Failover; RAC: **voting disks** de Clusterware |
| Autocercado del primario aislado | Degradación al no renovar la clave + watchdog | FSFO: el primario aislado (sin contacto con observer ni standby) se **detiene** automáticamente; RAC: **node eviction** (reinicio del nodo excluido, con *IPMI* opcional) |
| Reincorporación del perdedor | `pg_rewind` (descartando lo divergente) | **Reinstate** con Flashback Database |
| Detección de "dos primarios" | Consultas a cada nodo, HAProxy, Patroni | El broker y el observer mantienen el estado; las bases de datos registran su rol en el control file |
| Escenario de dos CPDs | Tercera ubicación para el DCS | Observer en una tercera ubicación |

En RAC, la protección frente al split-brain se basa en el **heartbeat de red** (interconexión) y el **heartbeat de disco** (voting disks): el subclúster con la mayoría de voting disks sobrevive y los demás nodos son **expulsados** (*evicted*). Se estudia en la semana 49.

---

## 8. Enfoque profesional DBA

- **Diseñar contra el split-brain desde el principio**: DCS con quórum real (3/5 miembros, tercera ubicación si hay dos CPDs), tiempos coherentes, watchdog `required`.
- **Toda la gestión de roles con `patronictl`**: prohibir promociones manuales fuera del gestor (procedimientos y permisos).
- **Enrutar solo a través del DCS**: HAProxy con chequeos a `/primary`, `shutdown-sessions`; sin conexiones directas a nodos.
- **Considerar el modo síncrono** (estricto si el negocio lo exige) para que un primario aislado no pueda confirmar escrituras.
- **Alertar** ante más de un primario, timelines divergentes y backends de escritura con más de un servidor.
- **Tener un runbook de split-brain**: aislar, preservar, determinar bifurcación, conciliar, reincorporar, analizar.
- **Probar** particiones, pausas y bloqueos del agente en un entorno representativo.
- **Documentar** que, ante la caída del CPD mayoritario sin testigo, el failover es una decisión humana con cercado previo.

---

## 9. Consideraciones técnicas

- **Ningún mecanismo elimina por completo el riesgo**: reduce la ventana y la probabilidad; por eso se combinan varias capas.
- **El watchdog software** no protege frente a un kernel bloqueado ni frente a pausas de la VM que también congelan el temporizador.
- **Las conexiones persistentes** al antiguo primario son el vector más habitual de escrituras divergentes.
- **El modo failsafe** requiere que todos los miembros sean accesibles; no es una forma de "saltarse" el quórum.
- **La conciliación** de datos divergentes es manual, lenta y con riesgo de errores: prevenir es mucho más barato.
- **Las secuencias** de ambos primarios generan identificadores solapados: conflicto seguro al conciliar.
- **Herramientas de HA superpuestas** (varios gestores actuando sobre los mismos nodos) son una fuente clásica de split-brain.

---

## 10. Resumen conceptual

- El **split-brain** es la existencia simultánea de **dos o más primarios** con historias divergentes; es peor que la indisponibilidad.
- Causas: **particiones de red**, **pausas** del primario, **agente de HA colgado**, **promociones manuales**, DCS o tiempos mal configurados y **conexiones directas** a nodos.
- La prevención se basa en **consenso con quórum**, **liderazgo con TTL**, **degradación** de quien no puede renovar, **watchdog/cercado** y **enrutamiento basado en el DCS**.
- Patroni prioriza la **consistencia**: prefiere no tener primario a tener dos; `failsafe_mode` mitiga la caída del DCS exigiendo el acuerdo de **todos** los miembros.
- Regla de tiempos: **`loop_wait + 2 × retry_timeout ≤ ttl`**, con el watchdog disparando antes de `ttl`.
- Recuperación: **aislar**, **preservar**, **localizar la bifurcación**, **conciliar** y **reincorporar**; siempre seguida de un análisis de causa raíz.
- Con dos CPDs, una **tercera ubicación** para el DCS es necesaria para el failover automático seguro.

---

## 11. Referencias y documentación

- [Patroni — Watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [Patroni — DCS Failsafe Mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html)
- [Patroni — Dynamic Configuration Settings](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [Patroni — FAQ](https://patroni.readthedocs.io/en/latest/faq.html)
- [etcd — Failure modes](https://etcd.io/docs/latest/op-guide/failures/)
- [Linux kernel documentation — Watchdog](https://docs.kernel.org/watchdog/index.html)
- [PostgreSQL — Failover (advertencia sobre STONITH)](https://www.postgresql.org/docs/current/warm-standby-failover.html)
- [PostgreSQL — pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
- [Oracle Clusterware Administration and Deployment Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/) (referencia comparativa)
