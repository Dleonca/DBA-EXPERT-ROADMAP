# Semana 50 · Día 2 — Alta disponibilidad empresarial: Balanceo

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Balanceo de carga en arquitecturas PostgreSQL
> **Tecnologías:** PostgreSQL 16/17/18, libpq, HAProxy, Pgpool-II, PgBouncer, balanceadores de plataforma. Las herramientas externas deben contrastarse con su documentación.

---

## 1. Introducción

### 1.1 Definición

El **balanceo de carga** en una arquitectura PostgreSQL es el conjunto de mecanismos que **distribuyen las conexiones o las consultas** entre varios servidores (normalmente un primario y varias réplicas de solo lectura) para **aumentar la capacidad**, **aislar cargas** y **mantener el servicio** ante el fallo de un nodo.

Como PostgreSQL tiene un **único primario** que acepta escrituras, el balanceo consiste esencialmente en:

1. **Enrutar las escrituras** (y lecturas que deben ver datos al instante) al primario.
2. **Repartir las lecturas** que toleran cierto retraso entre las réplicas (y opcionalmente el primario).

### 1.2 Propósito

- **Escalar las lecturas** añadiendo réplicas.
- **Descargar** al primario de consultas analíticas, informes y búsquedas.
- **Aislar** cargas con distinto perfil (OLTP en el primario, informes en una réplica dedicada).
- **Tolerar fallos**: dejar de enviar tráfico a nodos caídos o degradados.

### 1.3 Importancia y contexto

En S46D3 se estudió HAProxy como punto de acceso al clúster Patroni. Hoy se amplía la visión: **dónde** puede hacerse el balanceo (cliente, proxy, aplicación), **a qué nivel** (conexión o consulta), qué **problemas de coherencia** introduce el uso de réplicas y qué herramientas existen. El balanceo es inseparable del **pooling** (día 3): ambos se diseñan juntos.

---

## 2. Fundamentos y conceptos

### 2.1 Balanceo por conexión frente a balanceo por consulta

| Nivel | Funcionamiento | Herramientas | Ventajas | Inconvenientes |
|---|---|---|---|---|
| **Por conexión** | Cada **conexión** se asigna a un servidor; todas sus consultas van a él | HAProxy (TCP), libpq multi-host, DNS, balanceadores de red | Simple, transparente, sin interpretar SQL | La aplicación debe usar conexiones distintas para lectura y escritura; reparto desigual con conexiones de larga vida |
| **Por consulta** | Un proxy **analiza cada sentencia** y decide dónde ejecutarla (escrituras al primario, lecturas a réplicas) | Pgpool-II, algunos proxies comerciales | La aplicación usa una sola conexión | Complejidad, sobrecarga, riesgos de coherencia, funciones con efectos secundarios, transacciones |
| **En la aplicación** | El código o el framework elige la conexión (fuente de datos de escritura o de lectura) | ORMs y frameworks (*routing datasource*), lógica propia | Máximo control y conocimiento del contexto | Requiere desarrollo y disciplina |

### 2.2 Separación lectura/escritura (*read/write splitting*)

| Tipo de operación | Destino |
|---|---|
| Escrituras (`INSERT`, `UPDATE`, `DELETE`, DDL) | Primario |
| Lecturas dentro de una transacción que también escribe | Primario |
| Lecturas que deben ver una escritura recién hecha | Primario (o réplica con garantías, ver 2.3) |
| Lecturas que toleran segundos de retraso (listados, búsquedas, informes) | Réplicas |
| Consultas analíticas pesadas | Réplica dedicada |
| `SELECT` con efectos secundarios (funciones que escriben, `nextval()`, `FOR UPDATE`) | Primario |

### 2.3 Coherencia de lecturas en réplicas

Las réplicas asíncronas van ligeramente por detrás del primario (S44D5). Problemas típicos:

| Problema | Ejemplo | Soluciones |
|---|---|---|
| **Read-your-writes** | El usuario guarda un cambio y la siguiente página (leída de una réplica) no lo muestra | Leer del primario durante un tiempo tras escribir; `synchronous_commit = remote_apply` con réplica síncrona; esperar a que la réplica alcance el LSN de la escritura |
| **Lecturas monotónicas** | Dos lecturas sucesivas van a réplicas distintas y la segunda muestra datos más antiguos | Afinidad de sesión a una réplica (*sticky*) |
| **Retraso excesivo** | Una réplica con minutos de retraso sirve datos obsoletos | Excluir réplicas por retraso (chequeos con `?lag=` en Patroni) |
| **Consultas canceladas** | Conflictos de recuperación en hot standby (S44D2) | Réplica dedicada con tolerancia a conflictos para informes |

### 2.4 Algoritmos de reparto

| Algoritmo | Uso |
|---|---|
| **Round-robin** (con pesos) | Conexiones de duración similar |
| **Least connections** | Conexiones de duración variable (recomendado para bases de datos) |
| **Aleatorio** | `load_balance_hosts=random` en libpq; reparto estadístico entre muchos clientes |
| **Por afinidad** (hash de origen, sesión) | Lecturas monotónicas, cachés locales |
| **Ponderado por capacidad** | Réplicas con distintos recursos |

Con **conexiones persistentes** (pools de aplicación), el balanceo por conexión reparte en el momento de abrir la conexión; si el pool mantiene conexiones durante horas, el reparto puede quedar descompensado tras añadir o recuperar una réplica. Se mitiga con tiempos de vida máximos de conexión en el pool (`maxLifetime`, `server_lifetime`).

---

## 3. Arquitectura y componentes

### 3.1 Opciones de arquitectura

```text
A) Balanceo en el cliente (libpq multi-host)
   App ──(host=pg1,pg2,pg3 target_session_attrs=read-write)──► primario
   App ──(host=pg1,pg2,pg3 target_session_attrs=prefer-standby load_balance_hosts=random)──► réplicas

B) Proxy TCP con chequeos de rol (HAProxy + Patroni)
   App ──:5000──► HAProxy ──/primary──► primario
   App ──:5001──► HAProxy ──/replica──► réplicas (leastconn)

C) Proxy que entiende SQL (Pgpool-II)
   App ──una conexión──► Pgpool-II ──escrituras──► primario
                                    └─lecturas────► réplicas

D) Balanceo en la aplicación
   App (datasource RW → endpoint de escritura; datasource RO → endpoint de lectura)
```

### 3.2 libpq: conexiones multi-host

| Parámetro | Versión | Función |
|---|---|---|
| `host=a,b,c` / `port=...` | PG 10+ | Lista de servidores que el cliente prueba en orden |
| **`target_session_attrs`** | `read-write` (PG 10+); `read-only`, `primary`, `standby`, `prefer-standby`, `any` (PG 14+) | Condición que debe cumplir el servidor para aceptar la conexión |
| **`load_balance_hosts=random`** | PG 16+ | Probar los hosts en orden aleatorio para repartir conexiones |
| `connect_timeout` | — | Tiempo máximo por intento |

Requiere drivers basados en libpq (psql, psycopg, la mayoría en C, Python, Ruby, PHP...). Otros drivers tienen opciones equivalentes (por ejemplo, el driver JDBC de PostgreSQL con `targetServerType` y `loadBalanceHosts`). Limitación: el cliente comprueba el estado del servidor (si acepta escrituras), **no** el liderazgo del DCS.

### 3.3 HAProxy (recordatorio)

- Modo TCP, chequeos HTTP a la API de Patroni (`/primary`, `/replica`, `/replica?lag=...`, `/read-only`), `leastconn` para lecturas, `on-marked-down shutdown-sessions` (S46D3).
- Ventaja principal: decisión basada en el **DCS**, transparente para cualquier cliente.

### 3.4 Pgpool-II

**Pgpool-II** es un middleware que se sitúa entre los clientes y PostgreSQL y que ofrece, entre otras funciones:

| Función | Descripción |
|---|---|
| **Balanceo de lecturas** | Analiza cada consulta y envía los `SELECT` elegibles a réplicas, según pesos |
| **Pooling de conexiones** | Reutilización de conexiones (por proceso hijo) |
| **Watchdog** | Alta disponibilidad del propio Pgpool-II (varias instancias, VIP) |
| **Failover** | Puede gestionar la promoción de réplicas mediante scripts (no se recomienda combinarlo con otro gestor como Patroni: dos gestores decidiendo provocan conflictos) |
| **Caché de consultas** | Opcional, en memoria |

Consideraciones:

- La decisión de enrutar por consulta requiere **interpretar el SQL** y conocer qué funciones son seguras (configuración de funciones de lectura/escritura); los errores de clasificación envían escrituras a réplicas (fallan) o lecturas que deberían ver datos recientes a réplicas retrasadas.
- Dentro de una transacción explícita que ha escrito, las lecturas posteriores deben ir al primario (Pgpool-II lo gestiona con opciones como `disable_load_balance_on_write`).
- Añade complejidad y una capa más que diagnosticar; su uso es habitual en algunos entornos, mientras que otros prefieren la separación en la aplicación con HAProxy/PgBouncer.

### 3.5 Balanceadores de plataforma y DNS

| Mecanismo | Uso | Consideraciones |
|---|---|---|
| **Balanceadores de red en la nube** (capa 4) | Endpoint estable delante de nodos o de HAProxy | Chequeos de salud: idealmente HTTP a Patroni, no solo TCP al 5432 |
| **DNS** (registros con varias IPs, Consul DNS) | Endpoints de lectura | Caché de DNS en clientes y TTL: cambios lentos |
| **Servicios de Kubernetes** | Operadores crean servicios `-rw`, `-ro`, `-r` | Gestionados por el operador según el rol |
| **Servicios gestionados en la nube** | Endpoints de escritor y de lectores | Implementación del proveedor |

---

## 4. Funcionamiento interno

### 4.1 Balanceo por conexión con libpq paso a paso

1. El cliente recibe la lista `host=pg1,pg2,pg3`.
2. Con `load_balance_hosts=random`, la baraja.
3. Para cada host: conecta (con `connect_timeout`), se autentica y comprueba el atributo pedido (por ejemplo, ejecuta internamente `SHOW transaction_read_only` o usa el estado informado por el servidor en PG 14+ para saber si está en recuperación).
4. Si cumple `target_session_attrs`, se queda con esa conexión; si no, prueba el siguiente.
5. Con `prefer-standby`, si ninguna réplica está disponible, acepta el primario.

### 4.2 Balanceo por consulta en Pgpool-II (simplificado)

1. El cliente envía una sentencia.
2. Pgpool-II la analiza: ¿es de solo lectura? ¿Hay una transacción abierta que ya ha escrito? ¿Llama a funciones marcadas como de escritura?
3. Si es elegible, elige un nodo de lectura según los pesos (y, opcionalmente, el retraso de replicación: `delay_threshold`).
4. Envía la sentencia a ese nodo; las escrituras, al primario.

### 4.3 Comportamiento ante fallos

| Mecanismo | Si cae una réplica | Si cae el primario |
|---|---|---|
| libpq multi-host | Las nuevas conexiones prueban otros hosts; las existentes fallan y deben reconectarse | Las conexiones de escritura fallan hasta que haya nuevo primario; al reconectar, encuentran el nuevo |
| HAProxy + Patroni | La réplica se marca DOWN; nuevas conexiones van a otras | Backend de escritura vacío durante el failover; después, apunta al nuevo primario |
| Pgpool-II | Se excluye del balanceo (tras detección) | Depende de quién gestione el failover y de su configuración |
| Aplicación | Según su lógica | Según su lógica |

En todos los casos, la **aplicación debe reintentar** conexiones y transacciones.

---

## 5. Conceptos técnicos importantes

### 5.1 ¿Cuánto escala la lectura?

- Añadir réplicas aumenta la **capacidad de lectura** casi linealmente, mientras las consultas no dependan de datos inmediatamente actualizados.
- La **escritura no escala** con réplicas: todas las réplicas aplican todo el WAL; una carga de escritura intensa también consume recursos en cada réplica.
- El primario soporta además el envío de WAL a cada réplica (la cascada lo alivia).

### 5.2 Réplicas dedicadas por perfil

| Réplica | Configuración | Uso |
|---|---|---|
| HA / síncrona | `hot_standby_feedback` según criterio, `max_standby_streaming_delay` bajo | Candidata a failover; lecturas ligeras |
| Lecturas de la aplicación | Retraso bajo; chequeo con `?lag=` | Listados, búsquedas |
| Informes / analítica | `max_standby_streaming_delay` alto; etiqueta `nofailover` | Consultas largas sin cancelaciones (tolerando retraso) |

### 5.3 Métricas para el balanceo

| Métrica | Uso |
|---|---|
| Conexiones activas por nodo | Detectar desequilibrios |
| Retraso de cada réplica | Excluir réplicas atrasadas |
| CPU/E/S por nodo | Ajustar pesos |
| Errores de conexión y reintentos | Detectar problemas de enrutamiento |
| Proporción de consultas en réplicas | Verificar que la descarga funciona |

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Enviar todo el tráfico a réplicas sin control de retraso | Datos obsoletos y errores funcionales |
| Escrituras accidentales en la conexión de lectura | Errores `cannot execute ... in a read-only transaction` |
| Balanceo solo por TCP al puerto 5432 | Escrituras a nodos que no son primarios |
| Conexiones de vida ilimitada | Reparto desequilibrado tras cambios de topología |
| Dos gestores de failover (Pgpool-II y Patroni) | Decisiones contradictorias, riesgo de split-brain |
| Ignorar las cancelaciones por conflicto en réplicas | Informes que fallan aleatoriamente |

---

## 6. Ejemplos ilustrativos

### 6.1 Cadenas de conexión multi-host

```text
# Escrituras: el primer servidor que acepte escrituras
postgresql://app@pg1:5432,pg2:5432,pg3:5432/erp?target_session_attrs=read-write&connect_timeout=3

# Lecturas: preferir réplicas, repartiendo aleatoriamente (cliente PG 16+)
postgresql://app_ro@pg1:5432,pg2:5432,pg3:5432/erp?target_session_attrs=prefer-standby&load_balance_hosts=random&connect_timeout=3
```

**Qué representa:** balanceo y separación lectura/escritura sin componentes adicionales, apto para clientes basados en libpq.

### 6.2 Fuentes de datos de lectura y escritura en la aplicación (pseudocódigo)

```python
# Dos pools: escritura (HAProxy :5000) y lectura (HAProxy :5001)
pool_rw = create_pool("postgresql://app@haproxy-vip:5000/erp", max_size=20, max_lifetime=1800)
pool_ro = create_pool("postgresql://app_ro@haproxy-vip:5001/erp", max_size=40, max_lifetime=1800)

def guardar_pedido(pedido):
    with pool_rw.transaction() as tx:          # escritura: siempre al primario
        tx.execute("INSERT INTO ventas.pedidos ...", pedido)
    session["ultima_escritura"] = time.time()

def listar_pedidos(cliente_id):
    # read-your-writes: durante 5 s tras escribir, leer del primario
    pool = pool_rw if time.time() - session.get("ultima_escritura", 0) < 5 else pool_ro
    with pool.connection() as c:
        return c.fetch("SELECT ... FROM ventas.pedidos WHERE cliente_id = %s", cliente_id)
```

**Qué representa:** la aplicación decide el destino según el tipo de operación y aplica una regla simple de *read-your-writes*. El `max_lifetime` renueva periódicamente las conexiones para mantener el reparto.

### 6.3 Esperar a que una réplica alcance un LSN

```sql
-- En el primario, tras la escritura
SELECT pg_current_wal_insert_lsn();   -- p. ej. 1A/3F2B9C10 (la aplicación lo guarda)
```

```sql
-- En la réplica, antes de leer (bucle en la aplicación con límite de tiempo)
SELECT pg_last_wal_replay_lsn() >= '1A/3F2B9C10'::pg_lsn AS lista;
```

**Qué representa:** una garantía precisa de *read-your-writes* sin forzar todas las lecturas al primario: la aplicación espera (con un límite) a que la réplica haya aplicado su escritura; si no lo hace a tiempo, lee del primario.

### 6.4 HAProxy con exclusión por retraso y respaldo en el primario

```text
listen pg_replicas
    bind *:5001
    balance leastconn
    option httpchk
    http-check send meth GET uri /replica?lag=8MB
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg2 10.0.4.12:5432 check port 8008
    server pg3 10.0.4.13:5432 check port 8008
    server pg1_primary_backup 10.0.4.11:5432 check port 8008 backup
```

**Qué representa:** las lecturas se reparten entre réplicas con menos de 8 MB de retraso; si ninguna cumple, se usa el servidor marcado como `backup`. En un clúster con roles cambiantes, el respaldo es más robusto si se chequea con `/read-only` o se usa un segundo backend, porque el primario puede cambiar de nodo.

### 6.5 Pgpool-II: balanceo de lecturas (fragmento)

```ini
# pgpool.conf (ilustrativo)
backend_hostname0 = 'pg1'
backend_port0     = 5432
backend_weight0   = 0          # el primario no recibe lecturas balanceadas
backend_hostname1 = 'pg2'
backend_weight1   = 1
backend_hostname2 = 'pg3'
backend_weight2   = 1

load_balance_mode = on
disable_load_balance_on_write = 'transaction'   # tras escribir en la transacción, leer del primario
delay_threshold = 10000000                      # bytes de retraso máximo para balancear a una réplica
sr_check_period = 10
failover_command = ''                           # el failover lo gestiona Patroni, no Pgpool-II
```

**Qué representa:** Pgpool-II reparte las lecturas entre las réplicas con poco retraso y deja las escrituras y las lecturas posteriores a una escritura en el primario. El failover se deja en manos de Patroni para evitar dos gestores. Los nombres de parámetros dependen de la versión de Pgpool-II.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Escritura | Un primario | Un primario (Data Guard) o varias instancias (RAC) |
| Lecturas en réplicas | Hot standby (incluido) | Active Data Guard (licencia) |
| Enrutamiento | libpq multi-host, HAProxy, Pgpool-II, aplicación | SCAN + servicios por rol, Global Data Services |
| Balanceo en tiempo de ejecución | Pools de la aplicación | Load Balancing Advisory + FAN + pools (RLB) |
| Read-your-writes en réplicas | `remote_apply`, espera por LSN | `STANDBY_MAX_DATA_DELAY`, consistencia por sesión en ADG |
| Escrituras desde réplicas | No | DML Redirection (ADG) |

---

## 8. Enfoque profesional DBA

- **Acordar con desarrollo** qué operaciones pueden ir a réplicas y cómo se garantiza la coherencia.
- **Elegir el nivel de balanceo** (cliente, proxy, aplicación) según la plataforma y los tipos de cliente; preferir la decisión basada en el DCS para las escrituras.
- **Excluir réplicas atrasadas** del balanceo y dimensionar réplicas por perfil.
- **Limitar la vida de las conexiones** para mantener el reparto.
- **Evitar gestores de failover duplicados** (un solo responsable de la promoción).
- **Supervisar** el reparto, el retraso y los errores de conexión.
- **Probar** el comportamiento del balanceo durante failover, caída de réplicas y retrasos altos.

---

## 9. Consideraciones técnicas

- **Las escrituras no escalan** con réplicas.
- **Las réplicas asíncronas sirven datos ligeramente antiguos**: la aplicación debe tolerarlo o aplicar garantías.
- **El balanceo por consulta** requiere interpretar SQL y puede equivocarse con funciones o transacciones.
- **`target_session_attrs`** comprueba el estado del servidor, no el liderazgo del DCS.
- **Las conexiones persistentes** desequilibran el reparto con el tiempo.
- **Los conflictos de recuperación** pueden cancelar consultas en réplicas.
- **Las opciones de libpq** dependen de la versión del cliente (`load_balance_hosts` desde PG 16).

---

## 10. Resumen conceptual

- En PostgreSQL, balancear es **enrutar escrituras al primario** y **repartir lecturas** entre réplicas.
- Niveles: **por conexión** (HAProxy, libpq multi-host, DNS), **por consulta** (Pgpool-II) y **en la aplicación** (fuentes de datos separadas).
- La **coherencia** en réplicas (read-your-writes, lecturas monotónicas, retraso) debe resolverse explícitamente: primario tras escribir, `remote_apply`, espera por LSN, exclusión por retraso, afinidad.
- Algoritmos: round-robin, **least connections**, aleatorio, afinidad, pesos.
- **libpq**: `target_session_attrs` y `load_balance_hosts`; **HAProxy**: chequeos a Patroni; **Pgpool-II**: balanceo por consulta con sus riesgos.
- Las lecturas escalan con réplicas; las escrituras no.

---

## 11. Referencias y documentación

- [PostgreSQL — libpq Connection Strings: Specifying Multiple Hosts](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-MULTIPLE-HOSTS)
- [PostgreSQL — libpq Parameter Key Words (target_session_attrs, load_balance_hosts)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-PARAMKEYWORDS)
- [PostgreSQL — Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)
- [PostgreSQL JDBC Driver — Connection parameters (targetServerType, loadBalanceHosts)](https://jdbc.postgresql.org/documentation/use/)
- [Pgpool-II — Documentación](https://www.pgpool.net/docs/latest/en/html/)
- [HAProxy — Documentación](https://docs.haproxy.org/)
- [Patroni — REST API](https://patroni.readthedocs.io/en/latest/rest_api.html)
