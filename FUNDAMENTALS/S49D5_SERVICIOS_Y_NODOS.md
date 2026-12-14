# Semana 49 · Día 5 — Alta disponibilidad empresarial: Servicios y nodos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Servicios de base de datos y gestión de nodos en Oracle RAC
> **Motor:** Oracle Database RAC / Grid Infrastructure (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

- Un **servicio de base de datos** es un **nombre lógico** que representa una **carga de trabajo** (una aplicación, un módulo, un tipo de uso) y que se asocia a un subconjunto de instancias del RAC. Los clientes se conectan **al servicio**, no a una instancia concreta; Oracle decide en qué instancias se ofrece el servicio y cómo se reparten y reubican las conexiones.
- La **gestión de nodos** abarca las operaciones de ciclo de vida del clúster: **añadir** y **eliminar** nodos, **detener** y **arrancar** la pila en un nodo para mantenimiento, y aplicar **parches en rolling**.

### 1.2 Propósito

- **Disponibilidad:** los servicios se reubican automáticamente si su instancia falla; los clientes reciben notificaciones (FAN) y pueden continuar (Application Continuity).
- **Rendimiento y escalabilidad:** asignar cargas a instancias concretas (afinidad) reduce el tráfico de Cache Fusion (día 4); el balanceo de carga reparte el trabajo.
- **Gestión de la carga:** priorizar servicios con Resource Manager, medir el consumo por servicio, controlar el paralelismo.
- **Mantenimiento sin interrupciones:** drenar y reubicar servicios antes de detener un nodo.
- **Crecimiento:** añadir nodos para aumentar la capacidad.

### 1.3 Importancia y contexto

Sin servicios, RAC se comporta como un conjunto de instancias a las que los clientes se conectan "a ciegas"; con servicios, RAC se convierte en una plataforma gestionable por cargas de trabajo. Los servicios son también la pieza que conecta RAC con Data Guard (servicios por rol, S47D5) y con la continuidad de las aplicaciones. Este tema cierra la semana de RAC con la perspectiva operativa.

---

## 2. Fundamentos y conceptos

### 2.1 Atributos de un servicio

| Atributo (`srvctl add service`) | Función |
|---|---|
| `-preferred` | Instancias en las que el servicio se ejecuta normalmente |
| `-available` | Instancias a las que se reubica si una preferida falla |
| `-role` | Rol de Data Guard en el que se inicia (`PRIMARY`, `PHYSICAL_STANDBY`, `SNAPSHOT_STANDBY`) |
| `-policy` | `AUTOMATIC` (arranca con la base de datos) o `MANUAL` |
| `-cardinality` | `UNIFORM` (todas las instancias) o `SINGLETON` (en bases de datos policy-managed, desaprobadas) |
| `-clbgoal` | Objetivo de balanceo de conexiones: `SHORT` (conexiones cortas, según carga) o `LONG` (conexiones largas, por número de sesiones) |
| `-rlbgoal` | Objetivo de balanceo en tiempo de ejecución (*Runtime Load Balancing*): `SERVICE_TIME`, `THROUGHPUT` o `NONE` |
| `-notification` | Habilita FAN para clientes OCI/ODP.NET |
| `-failovertype` | `NONE`, `SESSION`, `SELECT` (TAF), `TRANSACTION` (Application Continuity), `AUTO` (Transparent Application Continuity, 19c+) |
| `-commit_outcome` | Transaction Guard: conocer el resultado de un commit tras una interrupción |
| `-replay_init_time`, `-failoverretry`, `-failoverdelay` | Parámetros de reconexión y repetición |
| `-drain_timeout`, `-stopoption` | Drenaje de sesiones al detener o reubicar el servicio (12.2+) |
| `-pdb` | PDB a la que pertenece el servicio (multitenant) |

### 2.2 Balanceo de carga

| Nivel | Mecanismo |
|---|---|
| **Conexión (lado cliente)** | El descriptor de conexión con varias direcciones (o los tres SCAN) reparte los intentos de conexión (`LOAD_BALANCE=ON`) |
| **Conexión (lado servidor)** | Los **SCAN listeners** conocen la carga de cada instancia que ofrece el servicio y **redirigen** la conexión al listener local de la instancia más adecuada (según `-clbgoal`) |
| **Tiempo de ejecución** (*Runtime Load Balancing*) | El **Load Balancing Advisory** publica por FAN recomendaciones de reparto; los **pools de conexiones** (UCP, ODP.NET, OCI) asignan cada solicitud a la instancia con mejor tiempo de servicio o mayor capacidad |

### 2.3 FAN y continuidad de la aplicación

| Mecanismo | Función |
|---|---|
| **FAN** (*Fast Application Notification*) | Eventos publicados por Clusterware (ONS) cuando un servicio, instancia o nodo sube o baja; los pools de conexiones eliminan al instante las conexiones afectadas en lugar de esperar timeouts TCP |
| **TAF** (*Transparent Application Failover*) | Reconexión automática (OCI) y, opcionalmente, reanudación de consultas `SELECT` |
| **Transaction Guard** | Permite saber si la transacción en curso se confirmó o no tras una interrupción (evita duplicados) |
| **Application Continuity (AC)** | Repite de forma transparente las llamadas en curso en otra instancia tras una interrupción recuperable |
| **Transparent Application Continuity (TAC)** (18c/19c+) | AC con identificación automática de los límites de repetición |
| **Drenaje** (*draining*) | Antes de un mantenimiento, los pools cierran las conexiones de la instancia afectada en momentos seguros (al devolverse al pool), sin errores para la aplicación |

### 2.4 Modelos de gestión de bases de datos RAC

| Modelo | Descripción | Estado |
|---|---|---|
| **Administrator-managed** | El DBA define qué instancias existen en qué nodos y los servicios con preferidas/disponibles | Recomendado |
| **Policy-managed** | Las instancias se asignan a **server pools** y Clusterware decide dónde se ejecutan | Desaprobado en versiones recientes |

---

## 3. Arquitectura y componentes

### 3.1 Flujo de una conexión a un servicio

```text
Cliente: (DESCRIPTION=(ADDRESS=(HOST=erp-scan)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=contab)))
   │
   │ 1. DNS resuelve erp-scan a 3 IPs (SCAN VIPs); el cliente elige una
   ▼
SCAN listener
   │ 2. Conoce qué instancias ofrecen "contab" y su carga (registro dinámico, LBA)
   │ 3. Redirige al listener local (VIP) del nodo elegido
   ▼
Listener local del nodo 1 ── 4. crea la sesión en la instancia ORCL1
   │
   ▼
Sesión en ORCL1 (servicio "contab": preferida ORCL1, disponible ORCL2)

Si ORCL1 cae: Clusterware reubica "contab" en ORCL2 → evento FAN (DOWN/UP) →
el pool elimina conexiones a ORCL1 y abre nuevas a ORCL2 (con AC: repite las llamadas en curso).
```

### 3.2 Registro de servicios

- Las instancias registran dinámicamente sus servicios en los listeners locales y en los SCAN listeners (parámetros `LOCAL_LISTENER` y `REMOTE_LISTENER`, gestionados por Clusterware).
- Los servicios creados con `srvctl` son **recursos de Clusterware** (`ora.<db>.<servicio>.svc`), con estado, dependencias y reubicación automática.
- `SERVICE_NAMES` (parámetro) no debe usarse para servicios de RAC: se gestionan con `srvctl` (o `DBMS_SERVICE` en instancia única sin Restart).

### 3.3 Servicios y gestión de recursos

| Integración | Uso |
|---|---|
| **Resource Manager** | Asignar *consumer groups* según el servicio (`DBMS_RESOURCE_MANAGER.SET_CONSUMER_GROUP_MAPPING` por `SERVICE_NAME`) para priorizar cargas |
| **Estadísticas por servicio** | `GV$SERVICE_STATS`, `GV$SERVICEMETRIC`, AWR por servicio: consumo de CPU, DB time, llamadas |
| **Trazas por servicio/módulo/acción** | `DBMS_MONITOR.SERV_MOD_ACT_TRACE_ENABLE` |
| **Paralelismo** | `PARALLEL_INSTANCE_GROUP` / servicios para limitar en qué instancias se ejecutan los esclavos paralelos |
| **Programador** | *Job classes* asociadas a servicios: los trabajos se ejecutan donde está el servicio |

### 3.4 Operaciones sobre nodos

| Operación | Herramientas |
|---|---|
| **Detener la pila en un nodo** (mantenimiento) | `srvctl stop instance` / `crsctl stop crs` (root) |
| **Añadir un nodo** | Preparar el servidor (SO, red, almacenamiento, usuarios, SSH), `cluvfy stage -pre nodeadd`, ampliar Grid Infrastructure (`gridSetup.sh` en modo añadir nodo o `addnode.sh`), ampliar el Oracle Home de la base de datos, añadir la instancia (`dbca -addInstance` o `srvctl add instance` + creación de thread/undo) y ajustar los servicios |
| **Eliminar un nodo** | Reubicar servicios, eliminar la instancia (`dbca -deleteInstance`), eliminar el Oracle Home y la configuración de Grid del nodo (`deinstall`, `crsctl delete node`), verificar con `cluvfy` |
| **Parches en rolling** | `opatchauto` (Grid y base de datos) nodo a nodo; con **Fleet Patching and Provisioning** o *out-of-place patching* en homes nuevos |
| **Listar nodos** | `olsnodes -n -s -t` |

---

## 4. Funcionamiento interno

### 4.1 Fallo de una instancia con servicios

1. La instancia ORCL1 falla.
2. Clusterware detecta la caída; los servicios cuya instancia preferida era ORCL1 se **reubican** en sus instancias **disponibles**.
3. **ONS** publica eventos FAN: `service contab DOWN en ORCL1`, `service contab UP en ORCL2`.
4. Los **pools de conexiones** con FAN eliminan inmediatamente las conexiones a ORCL1.
5. Las solicitudes en curso:
   - Sin AC: la aplicación recibe un error y debe reintentar (posiblemente con Transaction Guard para saber si su commit se completó).
   - Con AC/TAC: el driver repite las llamadas en ORCL2 de forma transparente.
6. Las nuevas conexiones van a ORCL2.
7. Cuando ORCL1 vuelve, el servicio **no** regresa automáticamente a la preferida (salvo configuración o reubicación manual con `srvctl relocate service`), para evitar interrupciones innecesarias; se reubica en un momento controlado.

### 4.2 Mantenimiento planificado de un nodo sin interrupción

```text
1. srvctl relocate service / srvctl stop instance -drain_timeout ... -stopoption IMMEDIATE
   → Los servicios se inician en otras instancias.
   → FAN "planned DOWN" para la instancia: los pools drenan las conexiones a medida que
     se devuelven (sin errores para la aplicación).
   → Las sesiones que no terminan en drain_timeout se cierran (y con AC se repiten).
2. Detener la instancia y, si es necesario, la pila de Clusterware del nodo.
3. Realizar el mantenimiento (parche, hardware, sistema operativo).
4. Arrancar la pila y la instancia.
5. Reubicar los servicios de vuelta a su instancia preferida.
6. Repetir en el siguiente nodo.
```

Con un buen diseño (servicios, FAN, drenaje, AC), el mantenimiento de cada nodo es **invisible** para los usuarios.

### 4.3 Añadir una instancia: qué cambia en la base de datos

Una nueva instancia necesita:

- Un **thread de redo** propio (grupos de online redo logs) y **habilitarlo**.
- Un **tablespace de undo** propio.
- Entradas específicas en el spfile (`instance_number`, `thread`, `undo_tablespace`).
- Registro en Clusterware (`srvctl add instance`).
- Standby redo logs adicionales en las standbys de Data Guard (para el nuevo thread).

DBCA automatiza estos pasos con `-addInstance`.

---

## 5. Conceptos técnicos importantes

### 5.1 Diseño de servicios

| Recomendación | Motivo |
|---|---|
| **Un servicio por carga de trabajo** (no usar el servicio por defecto de la base de datos) | Gestión, medición y priorización independientes |
| **Preferidas y disponibles** alineadas con la afinidad de datos | Menos tráfico de Cache Fusion (día 4) |
| **`-role`** en entornos Data Guard | El servicio sigue a la primaria (o a la standby para consultas ADG) |
| **FAN + pool de conexiones compatible** | Detección inmediata de fallos |
| **AC/TAC + Transaction Guard** para aplicaciones críticas | Continuidad transparente y sin duplicados |
| **Drenaje** configurado (`-drain_timeout`, `-stopoption`) | Mantenimiento sin errores |
| **Resource Manager por servicio** | Proteger cargas críticas frente a cargas secundarias |

### 5.2 Cadena de conexión recomendada (MAA)

Las recomendaciones de MAA para clientes incluyen: usar el **SCAN**, especificar el **servicio**, tiempos de conexión y reintentos acotados (`CONNECT_TIMEOUT`, `RETRY_COUNT`, `RETRY_DELAY`, `TRANSPORT_CONNECT_TIMEOUT`) y, en entornos Data Guard, listas de direcciones de **ambos** sitios (S47D5).

### 5.3 Supervisión por servicio

| Fuente | Información |
|---|---|
| `srvctl status service -db ORCL` | Dónde se ejecuta cada servicio |
| `srvctl config service -db ORCL -service X` | Configuración |
| `GV$SERVICES`, `GV$ACTIVE_SERVICES` | Servicios activos por instancia |
| `GV$SERVICE_STATS`, `GV$SERVICEMETRIC` | Consumo y tiempos por servicio |
| AWR / ASH con `SERVICE_HASH` | Rendimiento por servicio |
| `GV$SESSION.SERVICE_NAME` | Sesiones por servicio e instancia |

### 5.4 Gestión de nodos: buenas prácticas

- **Homogeneidad**: mismo sistema operativo, parches, configuración de red y almacenamiento en todos los nodos.
- **`cluvfy`** antes y después de cada cambio (añadir nodo, parches).
- **Parches *out-of-place***: instalar el parche en un Oracle Home nuevo y conmutar nodo a nodo, reduciendo riesgos y facilitando la vuelta atrás.
- **Capacidad N-1**: los nodos restantes deben soportar la carga cuando uno está en mantenimiento o caído.
- **Documentar** los números de nodo, VIPs, SCAN y servicios.

---

## 6. Ejemplos ilustrativos

### 6.1 Crear servicios con afinidad y continuidad de aplicación

```bash
srvctl add service -db ORCL -service contab \
       -preferred ORCL1 -available ORCL2 \
       -role PRIMARY -policy AUTOMATIC \
       -clbgoal SHORT -rlbgoal SERVICE_TIME -notification TRUE \
       -failovertype TRANSACTION -commit_outcome TRUE \
       -failoverretry 30 -failoverdelay 10 -replay_init_time 600 \
       -drain_timeout 120 -stopoption IMMEDIATE

srvctl add service -db ORCL -service ecommerce \
       -preferred ORCL2 -available ORCL1 -role PRIMARY \
       -failovertype AUTO -commit_outcome TRUE -drain_timeout 60 -stopoption IMMEDIATE

srvctl start service -db ORCL -service contab
srvctl start service -db ORCL -service ecommerce
```

**Qué representa:** la contabilidad se ejecuta normalmente en ORCL1 y el comercio electrónico en ORCL2 (afinidad de datos); cada servicio puede reubicarse en la otra instancia, usa Application Continuity (`TRANSACTION`) o Transparent Application Continuity (`AUTO`), Transaction Guard, balanceo en tiempo de ejecución y drenaje de 120/60 segundos.

### 6.2 Estado de los servicios

```bash
srvctl status service -db ORCL
```

```text
Service contab is running on instance(s) ORCL1
Service ecommerce is running on instance(s) ORCL2
```

```sql
SELECT inst_id, service_name, COUNT(*) AS sesiones
FROM   gv$session
WHERE  type = 'USER'
GROUP  BY inst_id, service_name
ORDER  BY inst_id, service_name;
```

**Qué representa:** dónde se ofrece cada servicio y cómo se reparten las sesiones.

### 6.3 Mantenimiento de un nodo sin interrupción

```bash
# Drenar y detener la instancia de racnode1 (los servicios se reubican en ORCL2)
srvctl stop instance -db ORCL -node racnode1 -drain_timeout 120 -stopoption IMMEDIATE -failover

# Detener la pila de Clusterware para el mantenimiento del nodo (como root)
crsctl stop crs

# ... parche o mantenimiento ...

crsctl start crs
srvctl start instance -db ORCL -node racnode1

# Devolver el servicio a su instancia preferida
srvctl relocate service -db ORCL -service contab -oldinst ORCL2 -newinst ORCL1 -drain_timeout 60
```

**Qué representa:** el procedimiento de mantenimiento en rolling: drenaje, reubicación, intervención, arranque y reubicación de vuelta. La opción `-failover` indica que los servicios se inicien en instancias disponibles al detener la instancia (las opciones exactas dependen de la versión).

### 6.4 Descriptor de conexión del cliente (MAA)

```text
CONTAB =
  (DESCRIPTION =
    (CONNECT_TIMEOUT = 90)(RETRY_COUNT = 30)(RETRY_DELAY = 3)(TRANSPORT_CONNECT_TIMEOUT = 3)
    (ADDRESS_LIST =
      (LOAD_BALANCE = ON)
      (ADDRESS = (PROTOCOL = TCP)(HOST = erp-scan.mad.example.local)(PORT = 1521)))
    (ADDRESS_LIST =
      (LOAD_BALANCE = ON)
      (ADDRESS = (PROTOCOL = TCP)(HOST = erp-scan.lis.example.local)(PORT = 1521)))
    (CONNECT_DATA = (SERVICE_NAME = contab)))
```

**Qué representa:** el cliente usa el SCAN del sitio principal y, si el servicio no está disponible allí (por ejemplo, tras un switchover de Data Guard), el SCAN del sitio secundario; con reintentos acotados, la conexión encuentra el servicio donde esté activo.

### 6.5 Priorizar servicios con Resource Manager

```sql
BEGIN
  DBMS_RESOURCE_MANAGER.CREATE_PENDING_AREA;
  DBMS_RESOURCE_MANAGER.SET_CONSUMER_GROUP_MAPPING(
    attribute      => DBMS_RESOURCE_MANAGER.SERVICE_NAME,
    value          => 'ECOMMERCE',
    consumer_group => 'OLTP_CRITICO');
  DBMS_RESOURCE_MANAGER.SET_CONSUMER_GROUP_MAPPING(
    attribute      => DBMS_RESOURCE_MANAGER.SERVICE_NAME,
    value          => 'INFORMES',
    consumer_group => 'BATCH_BAJO');
  DBMS_RESOURCE_MANAGER.SUBMIT_PENDING_AREA;
END;
/
```

**Qué representa:** las sesiones del servicio `ECOMMERCE` se asignan al grupo de consumidores crítico y las de `INFORMES` a uno de baja prioridad; con un plan de recursos activo, ante escasez de CPU, el comercio electrónico tiene preferencia (S39D2). (Los grupos y el plan deben existir previamente.)

### 6.6 Añadir una instancia tras ampliar el clúster

```bash
# Tras extender Grid Infrastructure y el Oracle Home de la base de datos al nodo racnode3:
dbca -silent -addInstance -nodeName racnode3 -gdbName ORCL -instanceName ORCL3 \
     -sysDBAUserName sys -sysDBAPassword "********"

srvctl modify service -db ORCL -service ecommerce -modifyconfig -preferred "ORCL2,ORCL3" -available "ORCL1"
srvctl start service -db ORCL -service ecommerce -instance ORCL3
```

**Qué representa:** DBCA crea el thread de redo, el undo y la configuración de la nueva instancia; después, el servicio de comercio electrónico se amplía para usar ORCL3 como instancia preferida adicional. Las contraseñas no deberían pasarse en la línea de comandos en producción (usar archivos de respuesta protegidos o wallets).

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle RAC (servicios) | PostgreSQL |
|---|---|---|
| Nombre lógico de carga | Servicio de base de datos | No nativo (puertos/endpoints de HAProxy, bases de datos, roles) |
| Reubicación automática | Clusterware reubica servicios entre instancias | Patroni promueve un nuevo primario; HAProxy redirige |
| Notificación a clientes | FAN (ONS) | No nativo |
| Continuidad transparente | Application Continuity / TAC, Transaction Guard | No nativo (reintentos en la aplicación) |
| Balanceo | SCAN, Load Balancing Advisory, pools con RLB | HAProxy, libpq multi-host, PgBouncer |
| Priorización por carga | Resource Manager por servicio | No nativo (pools separados, límites por rol) |
| Añadir capacidad de escritura | Añadir nodos/instancias | No en un clúster nativo |

---

## 8. Enfoque profesional DBA

- **Definir servicios por carga de trabajo** con preferidas/disponibles basadas en la afinidad de datos.
- **Habilitar FAN** y exigir pools de conexiones compatibles; usar **AC/TAC** y **Transaction Guard** en aplicaciones críticas.
- **Configurar el drenaje** y seguir procedimientos de mantenimiento en rolling que reubiquen servicios antes de detener nodos.
- **Priorizar con Resource Manager** por servicio y medir el consumo por servicio en AWR.
- **Mantener capacidad N-1** y homogeneidad entre nodos.
- **Usar `cluvfy`**, DBCA y las herramientas de Grid para añadir y eliminar nodos de forma soportada.
- **Integrar los servicios con Data Guard** (`-role`) y con descriptores de conexión que incluyan ambos sitios.
- **Documentar** servicios, afinidades y procedimientos.

---

## 9. Consideraciones técnicas

- **El servicio por defecto** (nombre de la base de datos) no ofrece control: no debe usarse para aplicaciones.
- **Sin FAN**, los clientes pueden tardar en detectar la caída de una instancia (timeouts TCP).
- **Application Continuity** requiere drivers y pools compatibles y aplicaciones que respeten sus requisitos (estado de sesión, llamadas no repetibles).
- **Los servicios no vuelven solos** a la instancia preferida tras recuperarse: hay que reubicarlos.
- **Añadir una instancia** requiere thread de redo y undo propios (y SRLs en las standbys).
- **Policy-managed** y *server pools* están desaprobados en versiones recientes.
- **Las opciones de `srvctl`** cambian entre versiones; consultar la ayuda (`srvctl add service -help`) de la versión instalada.

---

## 10. Resumen conceptual

- Un **servicio** es un nombre lógico de carga de trabajo asociado a instancias **preferidas** y **disponibles**; los clientes se conectan al servicio, no a una instancia.
- **SCAN** y los listeners reparten las conexiones; el **Load Balancing Advisory** y los pools reparten el trabajo en tiempo de ejecución.
- **FAN** notifica a los clientes; **Transaction Guard**, **Application Continuity** y **TAC** ofrecen continuidad transparente; el **drenaje** permite mantenimiento sin errores.
- Los servicios se integran con **Resource Manager**, AWR, el programador y **Data Guard** (`-role`).
- La **gestión de nodos** incluye mantenimiento en rolling (reubicar, drenar, detener, parchear, reubicar de vuelta), **añadir** y **eliminar** nodos/instancias con las herramientas de Grid y DBCA.
- Un buen diseño de servicios es la clave para que RAC aporte **disponibilidad** y **escalabilidad** reales.

---

## 11. Referencias y documentación

- [Oracle Real Application Clusters Administration and Deployment Guide 19c — Workload Management with Dynamic Database Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Real Application Clusters Administration and Deployment Guide — SRVCTL Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Real Application Clusters Administration and Deployment Guide — Adding and Deleting Oracle RAC from Nodes](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Clusterware Administration and Deployment Guide — Adding and Deleting Cluster Nodes](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/)
- [Oracle Application Continuity](https://www.oracle.com/database/technologies/high-availability/app-continuity.html)
- [Oracle Database Development Guide — Using Transaction Guard / Application Continuity](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)
- [Oracle Database Administrator's Guide — Managing Resources with Oracle Database Resource Manager](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Real Application Clusters Administration and Deployment Guide 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/racad/)
