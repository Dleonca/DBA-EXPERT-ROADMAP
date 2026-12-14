# Semana 49 · Día 2 — Alta disponibilidad empresarial: Clusterware

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Oracle Clusterware
> **Motor:** Oracle Grid Infrastructure / Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Oracle Clusterware** es el software de gestión de clúster de Oracle. Convierte un conjunto de servidores independientes en un **clúster**: mantiene la **pertenencia** de los nodos, detecta fallos mediante **latidos**, resuelve las **particiones** del clúster expulsando nodos (*fencing*), y gestiona el ciclo de vida de los **recursos** (instancias de base de datos, ASM, listeners, VIPs, servicios, aplicaciones) arrancándolos, supervisándolos, reiniciándolos y reubicándolos.

Junto con **ASM** forma **Oracle Grid Infrastructure**, la base sobre la que se ejecuta Oracle RAC (y también Oracle Restart en instancia única).

### 1.2 Propósito

- Proporcionar a RAC una **visión única y coherente** de qué nodos forman el clúster.
- **Detectar fallos** de nodos e interconnect y **proteger los datos** expulsando nodos que podrían corromperlos.
- **Gestionar la alta disponibilidad de los recursos**: reinicio automático, reubicación (*failover*) de VIPs y servicios.
- Ofrecer una **infraestructura común** (OCR, red, almacenamiento de configuración) para bases de datos y aplicaciones.

### 1.3 Importancia y contexto

En la semana 46 se vio que, en PostgreSQL, la coordinación de la alta disponibilidad depende de un componente externo con consenso (Patroni + etcd). En Oracle, **Clusterware** cumple ese papel de forma integrada y es, además, **requisito** de RAC. Muchos incidentes de RAC (reinicios de nodos, expulsiones, recursos que no arrancan) son en realidad problemas de Clusterware, por lo que el DBA debe conocer su arquitectura, sus herramientas y su diagnóstico.

---

## 2. Fundamentos y conceptos

### 2.1 Pertenencia y latidos

Clusterware necesita saber, en todo momento, **qué nodos están vivos y comunicados**. Usa dos tipos de latido:

| Latido | Canal | Detecta |
|---|---|---|
| **Latido de red** (*network heartbeat*) | Interconnect privado | Nodos que no responden por la red |
| **Latido de disco** (*disk heartbeat*) | **Voting files** en almacenamiento compartido | Nodos vivos aunque la red privada falle; base de la resolución de particiones |

Parámetros clave del servicio de sincronización (CSS):

| Parámetro | Valor por defecto (Linux) | Significado |
|---|---|---|
| **`misscount`** | 30 s | Tiempo máximo sin latido de red antes de considerar al nodo fuera del clúster |
| **`disktimeout`** | 200 s | Tiempo máximo sin acceso a la mayoría de los voting files |
| `reboottime` | 3 s | Tiempo que se concede a un nodo para reiniciarse tras ser expulsado |

### 2.2 Voting files (voting disks)

- Archivos en almacenamiento compartido donde cada nodo escribe su latido y que se usan para decidir **qué parte del clúster sobrevive** ante una partición.
- Se configuran en número **impar** (1, 3 o 5); un nodo debe poder acceder a **más de la mitad** para seguir en el clúster.
- En ASM, el número depende de la redundancia del grupo de discos: externa → 1, normal → 3, alta → 5 (cada uno en un *failure group* distinto; día 3).

### 2.3 Resolución de particiones (split-brain)

Si el interconnect se divide y los nodos forman grupos que no se ven entre sí:

1. Cada subclúster sigue escribiendo latidos en los voting files.
2. Clusterware determina qué subclúster sobrevive: normalmente el **de más nodos**; con igual número de nodos, el que contiene el **número de nodo más bajo** (en versiones recientes pueden influir otros criterios, como la carga o servicios críticos — *node weighting*).
3. Los nodos del subclúster perdedor son **expulsados** (*evicted*): se les indica que se reinicien o detengan su stack.

Así se garantiza que nunca haya dos grupos de instancias escribiendo en la base de datos sin coordinación, el equivalente de la prevención de split-brain de Patroni (S46D5).

### 2.4 Fencing

| Mecanismo | Descripción |
|---|---|
| **Reinicio del nodo** (tradicional) | El nodo expulsado se reinicia, garantizando que no queda ningún proceso escribiendo |
| **Rebootless fencing** (11.2.0.2+) | Clusterware intenta primero detener limpiamente los procesos que acceden al almacenamiento compartido y reiniciar solo el stack de Clusterware, sin reiniciar el sistema operativo; si no lo logra, reinicia el nodo |
| **IPMI** (opcional) | Clusterware puede apagar o reiniciar un nodo a través de su controlador de gestión de hardware, útil si el nodo está colgado y no puede autoexpulsarse |

### 2.5 Recursos

Un **recurso** es cualquier entidad que Clusterware gestiona:

| Tipo | Ejemplos (nombres `ora.*`) |
|---|---|
| Base de datos e instancias | `ora.orcl.db` |
| Servicios | `ora.orcl.erp_rw.svc` |
| ASM y grupos de discos | `ora.asm`, `ora.DATA.dg` |
| Listeners | `ora.LISTENER.lsnr`, `ora.LISTENER_SCAN1.lsnr` |
| VIPs | `ora.racnode1.vip`, `ora.scan1.vip` |
| Red | `ora.net1.network` |
| ONS (notificaciones FAN) | `ora.ons` |
| Recursos propios | Aplicaciones personalizadas con scripts de acción |

Cada recurso tiene **atributos**: dependencias (arranque/parada), política de reinicio, nodos en los que puede ejecutarse, comprobación periódica (*check interval*), etc.

---

## 3. Arquitectura y componentes

### 3.1 Pila de Clusterware

```text
┌───────────────────────────── Nodo ─────────────────────────────┐
│ init/systemd → OHASD (Oracle High Availability Services Daemon)│
│                  │                                             │
│   Pila de "bajo nivel" (OHASD):                                │
│     cssdagent / cssdmonitor ─► OCSSD (CSS: pertenencia,        │
│                                 latidos, voting files)         │
│     orarootagent, oraagent                                     │
│     GPNPD (perfil plug-and-play), GIPCD (comunicación entre    │
│     procesos de clúster), MDNSD (resolución), CTSSD (hora)     │
│     ASM (para OCR/voting files en ASM)                         │
│                  │                                             │
│   Pila CRS:                                                    │
│     CRSD (gestión de recursos, OCR)                            │
│       └─ agentes: oraagent, orarootagent, scriptagent...       │
│     EVMD (eventos)                                             │
│     ONS (notificaciones FAN)                                   │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 Procesos principales

| Proceso | Función |
|---|---|
| **OHASD** | Arranca y supervisa la pila de Grid Infrastructure en el nodo |
| **OCSSD** (*Cluster Synchronization Services*) | Pertenencia al clúster, latidos de red y disco, gestión de voting files, decisiones de expulsión |
| **cssdagent / cssdmonitor** | Supervisan OCSSD; si este se cuelga, pueden reiniciar el nodo (protección contra corrupción) |
| **CRSD** (*Cluster Ready Services*) | Gestiona los recursos registrados en el OCR: arranque, parada, supervisión, reubicación |
| **Agentes** (`oraagent`, `orarootagent`, `scriptagent`) | Ejecutan las acciones sobre los recursos con el usuario adecuado |
| **EVMD** (*Event Manager*) | Publica eventos del clúster |
| **ONS** (*Oracle Notification Service*) | Distribuye eventos **FAN** a los clientes |
| **CTSSD** (*Cluster Time Synchronization*) | Sincroniza la hora entre nodos si no hay NTP/chrony configurado (modo observador si lo hay) |
| **GPNPD**, **GIPCD**, **MDNSD** | Perfil del clúster, comunicación interna, resolución de nombres |

### 3.3 Repositorios de configuración

| Repositorio | Contenido | Ubicación |
|---|---|---|
| **OCR** (*Oracle Cluster Registry*) | Configuración del clúster y de los recursos (bases de datos, servicios, VIPs...) | Almacenamiento compartido (habitualmente ASM), con copias de respaldo automáticas |
| **OLR** (*Oracle Local Registry*) | Configuración local del nodo necesaria para arrancar la pila antes de acceder al OCR | Disco local de cada nodo |
| **Voting files** | Latidos de disco y quórum | Almacenamiento compartido (ASM o, en versiones antiguas, dispositivos) |
| **Perfil GPnP** | Perfil del clúster (red, ubicación del spfile de ASM, discos) | Local, firmado |

Clusterware realiza **copias automáticas del OCR** (cada 4 horas, diarias y semanales) y permite copias manuales (`ocrconfig -manualbackup`).

### 3.4 Redes

| Red | Uso | Gestión |
|---|---|---|
| **Pública** | Clientes, VIPs, SCAN | Recursos de red y VIP de Clusterware |
| **Privada (interconnect)** | Latidos y Cache Fusion | **HAIP** (*Highly Available IP*, 11.2.0.2+): hasta cuatro interfaces privadas con IPs de enlace local gestionadas por Clusterware, con balanceo y conmutación (o *bonding* del sistema operativo) |
| **ASM** (opcional, Flex ASM) | Comunicación con instancias ASM remotas | Puede compartir la privada |

`oifcfg` define qué interfaces son públicas y cuáles de interconnect.

---

## 4. Funcionamiento interno

### 4.1 Arranque de un nodo

1. El sistema operativo arranca **OHASD** (systemd/init).
2. OHASD arranca la pila de bajo nivel: GPNPD, MDNSD, GIPCD, CTSSD y, con cssdagent, **OCSSD**.
3. OCSSD localiza los **voting files** (mediante el perfil GPnP) y se une al clúster (latidos con los demás nodos).
4. Se arranca la instancia **ASM** local (necesaria si el OCR está en ASM).
5. Arranca **CRSD**, que lee el **OCR** y arranca los recursos según sus dependencias y políticas: red, VIPs, listeners, SCAN listeners, grupos de discos, bases de datos, servicios.

### 4.2 Supervisión y reinicio de recursos

- Los agentes comprueban periódicamente cada recurso (*check*).
- Si un recurso falla, Clusterware intenta **reiniciarlo** en el mismo nodo hasta `RESTART_ATTEMPTS`.
- Si no lo consigue, o si el nodo falla, los recursos **reubicables** (VIPs, SCAN VIPs, servicios, RAC One Node) se **reubican** en otro nodo según su configuración.
- Los recursos de instancia (por ejemplo, la instancia `ORCL2`) no se reubican: están ligados a su nodo.

### 4.3 Expulsión de un nodo paso a paso

```text
1. racnode2 deja de enviar latidos por el interconnect (fallo de red privada o nodo colgado).
2. OCSSD de los demás nodos detecta la ausencia durante misscount (30 s).
3. Comprueban los latidos de disco: si racnode2 sigue escribiendo en los voting files,
   hay una partición de red (no un nodo caído).
4. Se decide el subclúster superviviente (más nodos o nodo con número menor).
5. Se escribe en los voting files la orden de expulsión ("kill block") para racnode2.
6. racnode2 lee la orden y se autoexpulsa: rebootless fencing (detiene procesos de E/S y reinicia
   la pila) o reinicio del nodo; con IPMI, los demás pueden forzar su reinicio.
7. Los supervivientes reconfiguran el clúster; las instancias RAC supervivientes recuperan el
   thread de redo de ORCL2; VIPs y servicios se reubican.
```

### 4.4 Pérdida de voting files u OCR

| Situación | Efecto | Acción |
|---|---|---|
| Un nodo pierde acceso a **la mayoría** de voting files durante `disktimeout` | El nodo se expulsa a sí mismo | Restablecer el acceso al almacenamiento |
| Un voting file se corrompe con redundancia | El clúster sigue con la mayoría | Reemplazar (`crsctl replace votedisk` / gestión en ASM) |
| OCR corrupto o perdido | CRSD no puede arrancar los recursos | Restaurar desde las copias automáticas (`ocrconfig -restore`) con el stack detenido en todos los nodos |

---

## 5. Conceptos técnicos importantes

### 5.1 `crsctl`: comandos frecuentes

| Comando | Función |
|---|---|
| `crsctl check cluster -all` | Estado de los servicios de clúster en todos los nodos |
| `crsctl stat res -t` | Estado tabular de todos los recursos |
| `crsctl stat res -t -init` | Recursos de la pila de bajo nivel (OHASD) |
| `crsctl stop crs` / `crsctl start crs` | Detener/arrancar la pila completa en el nodo local (como root) |
| `crsctl stop cluster -all` / `start cluster -all` | Detener/arrancar los servicios de clúster en todos los nodos |
| `crsctl query css votedisk` | Ubicación de los voting files |
| `crsctl get css misscount` / `disktimeout` | Parámetros de CSS |
| `crsctl query crs activeversion` / `softwareversion` | Versión del clúster |
| `crsctl config crs` | Si la pila arranca automáticamente |

Otras utilidades: `ocrcheck`, `ocrconfig -showbackup`, `olsnodes -n -s -t`, `oifcfg getif`, `cluvfy comp healthcheck`/`cluvfy stage`.

### 5.2 Diagnóstico

| Fuente | Contenido |
|---|---|
| **Alert log de Clusterware** (en el ADR de Grid Infrastructure, por ejemplo `$ORACLE_BASE/diag/crs/<nodo>/crs/trace/alert.log`) | Eventos principales: expulsiones, arranques, fallos de recursos |
| Trazas de `ocssd`, `crsd`, agentes | Detalle de latidos, decisiones de pertenencia, acciones sobre recursos |
| **TFA / AHF** (*Autonomous Health Framework*) | Recopilación de diagnósticos de todos los nodos, análisis (`tfactl diagcollect`), ORAchk/EXAchk |
| **Cluster Health Monitor** (CHM) | Métricas del sistema operativo de los nodos a lo largo del tiempo (útil para saber si un nodo estaba sobrecargado antes de una expulsión) |
| `/var/log/messages`, `dmesg` | Eventos del sistema operativo |

Causas frecuentes de expulsiones: problemas en el interconnect (pérdida de paquetes, configuración de MTU, NICs), saturación extrema del nodo (CPU, memoria, swapping) que impide a OCSSD responder, problemas de E/S en el acceso a voting files, desfase horario grave.

### 5.3 Oracle Restart

En servidores de **instancia única**, Grid Infrastructure puede instalarse en modo **Oracle Restart**: sin clúster, pero con la misma gestión de recursos (reinicio automático de la base de datos, listener y ASM tras fallos o al arrancar el servidor) y las mismas herramientas (`srvctl`, `crsctl`). Es la base para servicios por rol en Data Guard sin RAC (S47D5).

### 5.4 Políticas de gestión de bases de datos

| Política | Descripción | Estado |
|---|---|---|
| **Administrator-managed** | El DBA indica en qué nodos se ejecuta cada instancia | Modelo habitual |
| **Policy-managed** | Las instancias se asignan a **server pools** y Clusterware decide dónde se ejecutan | Desaprobado en versiones recientes; no recomendado para nuevas implantaciones |

---

## 6. Ejemplos ilustrativos

### 6.1 Estado del clúster

```bash
crsctl check cluster -all
```

```text
**************************************************************
racnode1:
CRS-4537: Cluster Ready Services is online
CRS-4529: Cluster Synchronization Services is online
CRS-4533: Event Manager is online
**************************************************************
racnode2:
CRS-4537: Cluster Ready Services is online
CRS-4529: Cluster Synchronization Services is online
CRS-4533: Event Manager is online
**************************************************************
```

**Qué representa:** CRS, CSS y EVM están activos en ambos nodos.

### 6.2 Estado de los recursos

```bash
crsctl stat res -t
```

```text
--------------------------------------------------------------------------------
Name           Target  State        Server                   State details
--------------------------------------------------------------------------------
Local Resources
--------------------------------------------------------------------------------
ora.LISTENER.lsnr
               ONLINE  ONLINE       racnode1                 STABLE
               ONLINE  ONLINE       racnode2                 STABLE
ora.DATA.dg
               ONLINE  ONLINE       racnode1                 STABLE
               ONLINE  ONLINE       racnode2                 STABLE
ora.net1.network
               ONLINE  ONLINE       racnode1                 STABLE
               ONLINE  ONLINE       racnode2                 STABLE
ora.ons
               ONLINE  ONLINE       racnode1                 STABLE
               ONLINE  ONLINE       racnode2                 STABLE
--------------------------------------------------------------------------------
Cluster Resources
--------------------------------------------------------------------------------
ora.LISTENER_SCAN1.lsnr
      1        ONLINE  ONLINE       racnode2                 STABLE
ora.orcl.db
      1        ONLINE  ONLINE       racnode1                 Open,HOME=/u01/...,STABLE
      2        ONLINE  ONLINE       racnode2                 Open,HOME=/u01/...,STABLE
ora.orcl.erp_rw.svc
      1        ONLINE  ONLINE       racnode1                 STABLE
ora.racnode1.vip
      1        ONLINE  ONLINE       racnode1                 STABLE
ora.racnode2.vip
      1        ONLINE  ONLINE       racnode2                 STABLE
ora.scan1.vip
      1        ONLINE  ONLINE       racnode2                 STABLE
--------------------------------------------------------------------------------
```

**Interpretación:** `Target` es el estado deseado; `State`, el real. Cualquier recurso con `Target ONLINE` y `State OFFLINE` (o `INTERMEDIATE`) requiere atención. La lista real incluye más recursos (más SCAN listeners, ASM, etc.).

### 6.3 Voting files y OCR

```bash
crsctl query css votedisk
```

```text
##  STATE    File Universal Id                File Name Disk group
--  -----    -----------------                --------- ---------
 1. ONLINE   4e1f1c2a9b0c4f57bf1d2e3a4b5c6d7e (/dev/oracleasm/disks/OCR1) [OCRVOTE]
 2. ONLINE   5f2a2d3b0c1d5068c02e3f4b5c6d7e8f (/dev/oracleasm/disks/OCR2) [OCRVOTE]
 3. ONLINE   6a3b3e4c1d2e6179d13f405c6d7e8f90 (/dev/oracleasm/disks/OCR3) [OCRVOTE]
Located 3 voting disk(s).
```

```bash
ocrcheck
ocrconfig -showbackup
```

**Qué representa:** tres voting files en un grupo de discos de redundancia normal (cada uno en un failure group distinto); `ocrcheck` verifica la integridad del OCR y `-showbackup` lista sus copias automáticas.

### 6.4 Parámetros de CSS

```bash
crsctl get css misscount
crsctl get css disktimeout
```

```text
CRS-4678: Successful get misscount 30 for Cluster Synchronization Services.
CRS-4678: Successful get disktimeout 200 for Cluster Synchronization Services.
```

**Qué representa:** los tiempos que rigen la detección de fallos. Modificarlos solo debe hacerse siguiendo indicaciones de soporte o de la documentación para configuraciones específicas.

### 6.5 Expulsión en el alert log de Clusterware

```text
2026-12-27 03:14:02.118 [OCSSD(4211)]CRS-1612: Network communication with node racnode2 (2) missing for 50% of timeout interval.  Removal of this node from cluster in 14.940 seconds
2026-12-27 03:14:09.120 [OCSSD(4211)]CRS-1611: Network communication with node racnode2 (2) missing for 75% of timeout interval.  Removal of this node from cluster in 7.940 seconds
2026-12-27 03:14:17.061 [OCSSD(4211)]CRS-1607: Node racnode2 is being evicted in cluster incarnation 512003811; details at (:CSSNM00007:) in ...
2026-12-27 03:14:19.304 [OCSSD(4211)]CRS-1601: CSSD Reconfiguration complete. Active nodes are racnode1 .
```

**Interpretación:** racnode2 dejó de comunicarse por el interconnect; tras el `misscount`, fue expulsado y el clúster quedó solo con racnode1. El siguiente paso es investigar la causa en racnode2 (alert log de Clusterware, CHM, logs del sistema operativo, estado de la red privada).

### 6.6 Interfaces de red del clúster

```bash
oifcfg getif
```

```text
eth0  10.0.10.0  global  public
eth1  192.168.10.0  global  cluster_interconnect,asm
eth2  192.168.11.0  global  cluster_interconnect,asm
```

**Qué representa:** una red pública y dos interfaces privadas para interconnect (y tráfico de ASM); con HAIP, Clusterware las usa de forma redundante y balanceada.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Clusterware | PostgreSQL (Patroni + etcd) |
|---|---|---|
| Pertenencia y consenso | OCSSD con latidos de red y disco; voting files | etcd (Raft) |
| Quórum | Mayoría de voting files; subclúster superviviente | Mayoría de miembros etcd |
| Fencing | Expulsión de nodo (rebootless o reinicio), IPMI | Degradación del primario + watchdog |
| Gestión de recursos | CRSD + agentes (base de datos, listeners, VIPs, servicios) | Patroni gestiona solo PostgreSQL; VIPs/balanceadores con otras herramientas |
| Registro de configuración | OCR / OLR | Configuración dinámica en etcd + `patroni.yml` |
| Notificación a clientes | ONS / FAN | No nativo |
| Herramientas | `crsctl`, `srvctl`, `ocrcheck`, `cluvfy`, AHF | `patronictl`, `etcdctl` |

---

## 8. Enfoque profesional DBA

- **Conocer la pila** de Clusterware y su orden de arranque para diagnosticar fallos.
- **Diseñar la red privada** redundante (HAIP o bonding), con MTU coherente y baja latencia.
- **Configurar voting files** en número impar y en almacenamiento redundante; verificar el OCR y sus copias.
- **Usar `crsctl stat res -t`** como comprobación básica y supervisar recursos con estado distinto del deseado.
- **Investigar cada expulsión**: alert log de Clusterware, CHM, sistema operativo, red; usar AHF/TFA para recopilar.
- **Mantener la hora sincronizada** (NTP/chrony) en todos los nodos.
- **Ejecutar `cluvfy`** antes de instalaciones, ampliaciones y parches.
- **Coordinar con sistemas y redes**: muchas causas de expulsión están fuera de la base de datos.

---

## 9. Consideraciones técnicas

- **Una red privada inestable** provoca expulsiones de nodos y reconfiguraciones frecuentes.
- **Un nodo saturado** (CPU, memoria, swap) puede ser expulsado por no responder a tiempo.
- **Perder la mayoría de voting files** expulsa al nodo.
- **Restaurar el OCR** requiere detener la pila en todos los nodos.
- **Modificar `misscount`/`disktimeout`** sin una razón documentada puede ocultar problemas o provocar expulsiones.
- **Bases de datos policy-managed** y **Flex Cluster con nodos hoja** están desaprobados en versiones recientes.
- **Los nombres de procesos, rutas de diagnóstico y herramientas** (TFA → AHF) evolucionan entre versiones.

---

## 10. Resumen conceptual

- **Oracle Clusterware** gestiona la **pertenencia**, la **detección de fallos**, el **fencing** y los **recursos** del clúster; con ASM forma **Grid Infrastructure**.
- Usa **latidos de red** (interconnect, `misscount` 30 s) y **de disco** (**voting files**, `disktimeout` 200 s); los voting files deciden el subclúster superviviente ante una partición.
- Los nodos perdedores se **expulsan** (rebootless fencing o reinicio; IPMI opcional), evitando el split-brain.
- Pila: **OHASD** → OCSSD, GPnP, GIPC, CTSS, ASM → **CRSD** + agentes, EVMD, **ONS** (FAN).
- Configuración en el **OCR** (compartido, con copias automáticas) y el **OLR** (local).
- Herramientas: **`crsctl`**, **`srvctl`**, **`ocrcheck`/`ocrconfig`**, **`olsnodes`**, **`oifcfg`**, **`cluvfy`**, **AHF**.
- **Oracle Restart** aporta la gestión de recursos a servidores de instancia única.

---

## 11. Referencias y documentación

- [Oracle Clusterware Administration and Deployment Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/)
- [Oracle Clusterware Administration and Deployment Guide 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/cwadd/)
- [Oracle Grid Infrastructure Installation and Upgrade Guide for Linux 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Autonomous Health Framework User's Guide](https://docs.oracle.com/en/engineered-systems/health-diagnostics/autonomous-health-framework/)
- [Oracle Database Administrator's Guide — Configuring Automatic Restart of an Oracle Database (Oracle Restart)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Real Application Clusters Administration and Deployment Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
