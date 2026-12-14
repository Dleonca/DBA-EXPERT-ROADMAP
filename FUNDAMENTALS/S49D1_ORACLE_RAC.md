# Semana 49 · Día 1 — Alta disponibilidad empresarial: Oracle RAC

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Oracle Real Application Clusters (RAC)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Oracle Real Application Clusters (RAC)** es la opción de Oracle Database que permite que **varias instancias**, ejecutándose en **servidores distintos** (nodos), abran y trabajen **simultáneamente sobre una misma base de datos** almacenada en **almacenamiento compartido**. Todas las instancias pueden leer y escribir cualquier dato; un mecanismo de coherencia de caché distribuida (**Cache Fusion**, día 4) garantiza que todas vean una imagen consistente.

### 1.2 Propósito

- **Alta disponibilidad frente al fallo de un servidor:** si un nodo cae, las demás instancias siguen dando servicio; las sesiones afectadas pueden reconectarse (o continuar de forma transparente con Application Continuity).
- **Escalabilidad horizontal:** añadir nodos para aumentar la capacidad de CPU y memoria disponible para la base de datos.
- **Mantenimiento en rolling:** aplicar parches del sistema operativo, de Grid Infrastructure o de la base de datos nodo a nodo, sin detener el servicio.
- **Consolidación:** varias bases de datos y servicios repartidos en un clúster común.

### 1.3 Importancia y contexto

RAC es la tecnología de alta disponibilidad **local** de Oracle: protege frente al fallo de servidores dentro de un mismo sitio, mientras que **Data Guard** (semanas 47–48) protege frente a la pérdida del sitio, del almacenamiento o de los datos. En la arquitectura MAA Gold/Platinum se combinan: RAC en la primaria (y a menudo en la standby) + Data Guard.

PostgreSQL no tiene un equivalente nativo a RAC: su alta disponibilidad se basa en replicación con un único primario. Por eso RAC es uno de los rasgos más diferenciadores de Oracle, y también uno de los más complejos.

Esta semana cubre RAC (hoy), la infraestructura de clúster (Clusterware, día 2), el almacenamiento (ASM, día 3), la coherencia de caché (Cache Fusion, día 4) y la gestión de servicios y nodos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Base de datos frente a instancia

| Concepto | Descripción | En RAC |
|---|---|---|
| **Base de datos** | Conjunto de archivos físicos (datafiles, control files, redo logs) | **Una** base de datos, en almacenamiento compartido |
| **Instancia** | Estructuras de memoria (SGA) y procesos que acceden a la base de datos | **Varias** instancias, una por nodo (por ejemplo, `ORCL1`, `ORCL2`) |

En una base de datos de instancia única, la relación es 1:1; en RAC, **N instancias : 1 base de datos**.

### 2.2 Arquitectura *shared-everything*

| Modelo | Descripción | Ejemplos |
|---|---|---|
| **Shared-nothing** | Cada nodo tiene sus propios datos; los datos se reparten (sharding) | Muchas bases de datos distribuidas, Oracle Sharding |
| **Shared-disk / shared-everything** | Todos los nodos acceden a **todos** los datos en almacenamiento compartido | **Oracle RAC** |

En RAC, cualquier instancia puede acceder a cualquier bloque, lo que simplifica la aplicación (no hay que repartir datos), pero exige coordinar el acceso a cada bloque entre instancias.

### 2.3 Componentes de un clúster RAC

| Componente | Función |
|---|---|
| **Nodos** | Servidores que ejecutan Grid Infrastructure y una instancia de la base de datos |
| **Almacenamiento compartido** | Accesible por todos los nodos (SAN, NAS certificado, almacenamiento de Exadata), normalmente gestionado con **ASM** |
| **Red pública** | Conexiones de clientes |
| **Red privada (interconnect)** | Comunicación entre nodos: latidos de Clusterware y transferencia de bloques de Cache Fusion; baja latencia y alto ancho de banda, redundante |
| **Oracle Grid Infrastructure** | **Oracle Clusterware** (gestión del clúster) + **ASM** (almacenamiento) |
| **VIP de nodo** | Dirección IP virtual por nodo; si el nodo cae, su VIP migra a otro nodo para responder de inmediato con error a los clientes (en lugar de esperar timeouts TCP) |
| **SCAN** (*Single Client Access Name*) | Nombre único del clúster para los clientes, resuelto (DNS o GNS) a tres direcciones con sus **SCAN listeners**, que redirigen las conexiones a la instancia más adecuada |
| **Servicios de base de datos** | Nombres lógicos de carga de trabajo, asignados a instancias preferidas/disponibles (día 5) |

### 2.4 Estructuras por instancia y compartidas

| Elemento | Por instancia | Compartido |
|---|---|---|
| SGA, PGA, procesos | ✔ | |
| **Thread de redo** (grupos de online redo logs propios) | ✔ (cada instancia escribe su propio redo) | Los archivos están en almacenamiento compartido (otras instancias los leen para recuperar) |
| **Tablespace de undo** | ✔ (uno por instancia) | En almacenamiento compartido |
| Datafiles, control files | | ✔ |
| spfile | | ✔ (uno, con parámetros comunes `*.` y específicos `ORCL1.`) |
| Password file | | ✔ (en ASM, en versiones recientes) |

### 2.5 Variantes

| Variante | Descripción |
|---|---|
| **RAC** | Varias instancias activas simultáneamente |
| **RAC One Node** | Una sola instancia activa en un clúster; si su nodo falla o para mantenimiento, la instancia se **reubica** en otro nodo (*online relocation*); alta disponibilidad con coste de licencia menor |
| **Extended (stretch) cluster** | Nodos y almacenamiento repartidos en dos sitios cercanos, con espejo de ASM entre sitios y un tercer sitio para el voto de quórum |

### 2.6 Licencias y ediciones

- RAC es una **opción con licencia** de Enterprise Edition (RAC One Node es otra opción, de menor coste).
- Standard Edition 2 incluía RAC hasta la versión 18c; desde **19c** ya no lo incluye.
- Las condiciones deben verificarse en el *Licensing Information User Manual*.

---

## 3. Arquitectura y componentes

### 3.1 Vista general

```text
                         Clientes
                            │  SCAN: erp-scan.example.local (3 IP)
                 ┌──────────┴──────────┐
                 ▼                     ▼
           SCAN listeners       (redirigen a listeners de nodo)
 Red pública ───────────────────────────────────────────────────────
     ┌────────── Nodo 1 ──────────┐        ┌────────── Nodo 2 ──────────┐
     │ VIP1 · listener local      │        │ VIP2 · listener local      │
     │ Instancia ORCL1            │        │ Instancia ORCL2            │
     │  SGA (buffer cache local)  │◄──────►│  SGA (buffer cache local)  │
     │  LMS, LMD, LMON, LCK0...   │ Inter- │  LMS, LMD, LMON, LCK0...   │
     │  redo thread 1, UNDOTBS1   │ connect│  redo thread 2, UNDOTBS2   │
     │ Grid Infrastructure        │(privada│ Grid Infrastructure        │
     │  (Clusterware + ASM)       │redund.)│  (Clusterware + ASM)       │
     └─────────────┬──────────────┘        └──────────────┬─────────────┘
                   └───────────── Almacenamiento compartido (ASM) ──────┘
                        datafiles · control files · redo logs · OCR · voting files
```

### 3.2 Procesos específicos de RAC

| Proceso | Función |
|---|---|
| **LMS** (*Global Cache Service Process*) | Transfiere bloques entre instancias (Cache Fusion); varios por instancia; prioridad de tiempo real |
| **LMD** (*Global Enqueue Service Daemon*) | Gestiona las solicitudes de bloqueos globales (enqueues) |
| **LMON** (*Global Enqueue Service Monitor*) | Supervisa la pertenencia al clúster, coordina la **reconfiguración** cuando una instancia entra o sale |
| **LCK0** | Gestiona bloqueos globales no relacionados con Cache Fusion (por ejemplo, de la library cache) |
| **DIAG** | Diagnóstico a nivel de clúster |
| **ACMS**, **RMSn**, **LMHB**... | Coherencia de la SGA entre instancias, gestión de recursos RAC, latidos de los procesos LM |

### 3.3 Servicios globales

| Servicio | Función |
|---|---|
| **GCS** (*Global Cache Service*) | Coordina el acceso a los **bloques de datos** en las cachés de todas las instancias (Cache Fusion) |
| **GES** (*Global Enqueue Service*) | Coordina los **bloqueos globales** (enqueues como TX, TM; library cache; diccionario) |
| **GRD** (*Global Resource Directory*) | Directorio distribuido entre las instancias con el estado de cada recurso (qué instancia tiene qué bloque, en qué modo); cada recurso tiene una **instancia maestra** |

### 3.4 Vistas globales

Cada vista dinámica `V$` tiene su equivalente **`GV$`**, que incluye la columna **`INST_ID`** y devuelve datos de **todas** las instancias. Es la forma habitual de supervisar un RAC desde una sola sesión.

---

## 4. Funcionamiento interno

### 4.1 Acceso a un bloque (visión general)

1. Una sesión en la instancia 1 necesita un bloque.
2. Si el bloque está en su caché con el modo adecuado → acceso local.
3. Si no, la instancia consulta al **GCS** (a través de la instancia maestra del recurso):
   - Si otra instancia tiene el bloque en caché, ésta lo **envía por el interconnect** (Cache Fusion), sin pasar por disco.
   - Si ninguna lo tiene, se concede permiso para **leerlo del disco**.
4. El GRD se actualiza con el nuevo estado del bloque.

El detalle de modos, transferencias de 2 y 3 vías y eventos de espera se estudia en el día 4.

### 4.2 Fallo de una instancia

1. **Detección:** Clusterware (latidos de red y de disco) y LMON detectan que una instancia o nodo no responde.
2. **Expulsión** (*eviction*) del nodo si es necesario, para garantizar que no pueda seguir escribiendo (día 2).
3. **Reconfiguración** del clúster: las instancias supervivientes **congelan** brevemente el GRD, redistribuyen los recursos que dirigía la instancia caída (*remastering*) y reconstruyen su información.
4. **Recuperación de instancia** por una instancia superviviente (SMON): lee el **thread de redo** de la instancia caída (está en almacenamiento compartido) y aplica los cambios (roll forward) a los bloques afectados; las transacciones no confirmadas se deshacen después.
5. Durante la recuperación, solo los bloques que necesitan recuperarse están inaccesibles; el resto de la base de datos sigue disponible (*fast-start parallel rollback*, recuperación parcial).
6. **Servicios** que se ejecutaban en la instancia caída se reubican en instancias disponibles; **FAN** notifica a los clientes; las sesiones se reconectan (o continúan con Application Continuity).
7. Las **VIP** del nodo caído migran a otro nodo para rechazar rápidamente nuevas conexiones dirigidas a él.

La interrupción percibida suele ser de **segundos a decenas de segundos** para las sesiones del nodo caído; las del resto de nodos apenas se ven afectadas (más allá de la breve congelación de la reconfiguración).

### 4.3 Escalabilidad: cuándo funciona y cuándo no

| Escala bien | Escala mal |
|---|---|
| Cargas con poca contención sobre los mismos bloques entre instancias | Muchas instancias modificando los **mismos bloques** (bloques "calientes") |
| Cargas que se pueden **particionar por servicio** (cada servicio en ciertas instancias) | Secuencias con `ORDER` o sin caché, índices sobre claves monotónicas con inserciones desde todas las instancias |
| Lecturas mayoritarias | Aplicaciones con mucha serialización (tablas de contadores, colas en una tabla) |
| Interconnect de baja latencia | Interconnect lento o congestionado |

RAC aporta **disponibilidad** casi siempre; la **escalabilidad** depende del diseño de la aplicación (S39D5: ley de Amdahl, contención).

---

## 5. Conceptos técnicos importantes

### 5.1 Parámetros por instancia

En el spfile compartido, los parámetros pueden ser comunes (`*.parametro`) o específicos de una instancia (`ORCL1.parametro`):

| Parámetro | Por instancia |
|---|---|
| `INSTANCE_NUMBER` | Número único de la instancia |
| `THREAD` | Thread de redo que usa |
| `UNDO_TABLESPACE` | Tablespace de undo propio |
| `INSTANCE_NAME` | Nombre de la instancia |
| `CLUSTER_DATABASE` | `TRUE` en todas (indica base de datos RAC) |
| `CLUSTER_INTERCONNECTS` | Normalmente no se fija (Clusterware gestiona el interconnect con HAIP) |

### 5.2 Herramientas de administración

| Herramienta | Uso |
|---|---|
| **`srvctl`** | Gestión de recursos de la base de datos en Clusterware: bases de datos, instancias, servicios, listeners, VIPs, SCAN (día 5) |
| **`crsctl`** | Gestión de Clusterware: estado de recursos, arranque/parada del stack, voting files, OCR (día 2) |
| **`asmcmd`** | Gestión de ASM (día 3) |
| **`cluvfy`** | Verificación de requisitos y del estado del clúster |
| **`olsnodes`**, **`oifcfg`** | Listado de nodos, configuración de interfaces de red |
| **DBCA**, **`gridSetup.sh`** | Creación de bases de datos RAC, instalación/ampliación de Grid Infrastructure |
| **Enterprise Manager** | Gestión gráfica |
| **AWR / ASH** globales | Informes de rendimiento por instancia y globales (`awrgrpt.sql`) |

### 5.3 RAC y Data Guard

- Primaria RAC + standby RAC (o de instancia única) es una configuración habitual MAA.
- Cada instancia de la primaria genera su thread de redo; la standby recibe y aplica todos los threads.
- Multi-Instance Redo Apply (12.2+) usa varias instancias de una standby RAC para aplicar.

### 5.4 Coste y complejidad

| Aspecto | Consideración |
|---|---|
| Licencias | Opción RAC sobre EE, por todos los núcleos de todos los nodos |
| Infraestructura | Almacenamiento compartido, redes redundantes (pública e interconnect), DNS/GNS para SCAN |
| Competencias | Clusterware, ASM, redes, diagnóstico de esperas `gc` |
| Pruebas | Fallos de nodo, de red, de almacenamiento; parches en rolling |
| Aplicación | Diseño consciente de la contención entre instancias; uso de servicios, FAN y Application Continuity |

---

## 6. Ejemplos ilustrativos

### 6.1 Estado de la base de datos y sus instancias

```bash
srvctl status database -db ORCL -verbose
```

```text
Instance ORCL1 is running on node racnode1. Instance status: Open.
Instance ORCL2 is running on node racnode2. Instance status: Open.
```

```bash
srvctl config database -db ORCL
```

```text
Database unique name: ORCL
Database name: ORCL
Oracle home: /u01/app/oracle/product/19.0.0/dbhome_1
Spfile: +DATA/ORCL/PARAMETERFILE/spfile.272.1150000123
Password file: +DATA/ORCL/PASSWORD/pwdorcl.256.1150000001
Disk Groups: DATA,RECO
Database instances: ORCL1,ORCL2
Configured nodes: racnode1,racnode2
Type: RAC
Management policy: AUTOMATIC
...
```

**Qué representa:** una base de datos RAC de dos instancias gestionada por Clusterware, con spfile y password file compartidos en ASM.

### 6.2 Vistas globales

```sql
SELECT inst_id, instance_name, host_name, status, thread#, startup_time
FROM   gv$instance
ORDER  BY inst_id;
```

```text
INST_ID INSTANCE_NAME HOST_NAME STATUS THREAD# STARTUP_TIME
------- ------------- --------- ------ ------- ------------
      1 ORCL1         racnode1  OPEN         1 20-DEC-26
      2 ORCL2         racnode2  OPEN         2 20-DEC-26
```

```sql
SELECT inst_id, COUNT(*) AS sesiones
FROM   gv$session
WHERE  type = 'USER'
GROUP  BY inst_id;
```

**Qué representa:** desde una sola sesión se consulta el estado de todas las instancias; cada una usa su propio thread de redo.

### 6.3 Redo y undo por instancia

```sql
SELECT thread#, group#, sequence#, bytes/1024/1024 AS mb, status FROM v$log ORDER BY thread#, group#;

SELECT inst_id, name, value FROM gv$parameter WHERE name IN ('undo_tablespace', 'thread', 'instance_number');
```

```text
INST_ID NAME             VALUE
------- ---------------- ---------
      1 undo_tablespace  UNDOTBS1
      1 thread           1
      1 instance_number  1
      2 undo_tablespace  UNDOTBS2
      2 thread           2
      2 instance_number  2
```

**Qué representa:** cada instancia tiene su propio thread de redo (con sus grupos) y su propio tablespace de undo, ambos en almacenamiento compartido.

### 6.4 Parámetros específicos por instancia en el spfile

```sql
ALTER SYSTEM SET undo_tablespace = 'UNDOTBS2' SCOPE = SPFILE SID = 'ORCL2';
ALTER SYSTEM SET sga_target = 32G SCOPE = SPFILE SID = '*';
```

**Qué representa:** `SID = 'ORCL2'` afecta solo a la instancia 2; `SID = '*'` a todas. Así un único spfile gestiona la configuración de todo el RAC.

### 6.5 Simulación conceptual del fallo de un nodo

```text
-- Alert log de ORCL1 tras la caída de racnode2
Reconfiguration started (old inc 4, new inc 6)
List of instances (total 1) :
 1
Dead instances (total 1) :
 2
...
Global Resource Directory frozen
...
 Submitted all GCS remote-cache requests
 Fix write in gcs resources
Reconfiguration complete (total time 0.3 secs)
...
Instance recovery: looking for dead threads
Beginning instance recovery of 1 threads
...
Completed instance recovery
```

**Interpretación:** ORCL1 detecta la salida de la instancia 2, reconfigura el GRD en fracciones de segundo y recupera el thread 2 aplicando su redo. Los servicios de ORCL2 pasan a ORCL1 (si así están definidos) y los clientes se reconectan. Formato del log ilustrativo.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle RAC | PostgreSQL |
|---|---|---|
| Arquitectura | Varias instancias activas sobre una base de datos compartida | Un primario por clúster; réplicas de solo lectura |
| Escalado de escrituras | Sí (con buen diseño) | No en un clúster nativo (sharding con extensiones o productos externos) |
| HA frente al fallo de servidor | Instancias supervivientes siguen sirviendo; recuperación del thread de la caída | Failover a una réplica (Patroni) |
| Almacenamiento | Compartido (ASM) | Local a cada nodo (cada réplica con su copia) |
| Coherencia | Cache Fusion por interconnect | No aplicable (un solo escritor) |
| Equivalente más cercano | — | Clúster Patroni (HA) + réplicas de lectura (escalado de lectura) |

---

## 8. Enfoque profesional DBA

- **Entender qué protege RAC** (fallo de servidor, mantenimiento en rolling) y qué no (pérdida del almacenamiento o del sitio, corrupción, errores lógicos): combinarlo con Data Guard, RMAN y Flashback.
- **Diseñar la red** (pública, interconnect redundante y de baja latencia) y el almacenamiento compartido con redundancia.
- **Usar servicios** para asignar cargas a instancias y reducir la contención entre ellas (día 5).
- **Supervisar con vistas `GV$`** y AWR global, prestando atención a las esperas `gc` (día 4).
- **Preparar a las aplicaciones**: SCAN, FAN, Application Continuity, reintentos.
- **Planificar parches en rolling** y probar fallos de nodo periódicamente.
- **Evaluar RAC One Node** cuando se necesite alta disponibilidad sin escalado horizontal.
- **Controlar las licencias** (opción RAC, todos los núcleos).

---

## 9. Consideraciones técnicas

- **RAC no sustituye a Data Guard**: una única copia de los datos en almacenamiento compartido.
- **La escalabilidad no es automática**: la contención entre instancias puede empeorar el rendimiento.
- **El interconnect** es crítico: su latencia y fiabilidad afectan a todo el clúster.
- **El almacenamiento compartido** es un punto común: debe ser redundante.
- **Más nodos** implican más complejidad operativa y de diagnóstico.
- **SE2 ya no incluye RAC** desde 19c.
- **Algunas funciones** (por ejemplo, bases de datos *policy-managed*, *Flex Cluster* con nodos hoja) han sido desaprobadas en versiones recientes.

---

## 10. Resumen conceptual

- **Oracle RAC**: varias **instancias** en varios **nodos** abren una **única base de datos** en **almacenamiento compartido** (*shared-everything*).
- Componentes: nodos, **almacenamiento compartido (ASM)**, **red pública**, **interconnect privado**, **Grid Infrastructure** (Clusterware + ASM), **VIPs**, **SCAN** y **servicios**.
- Cada instancia tiene su **thread de redo** y su **undo**; datafiles, control files y spfile son compartidos.
- **Cache Fusion** (GCS, GES, GRD; procesos LMS, LMD, LMON) mantiene la coherencia de las cachés.
- Ante el fallo de una instancia: **reconfiguración**, **remastering** y **recuperación del thread** por una superviviente, con impacto limitado.
- Aporta **alta disponibilidad local**, **escalabilidad** (dependiente del diseño) y **mantenimiento en rolling**; se combina con **Data Guard** en MAA.
- Variantes: **RAC One Node** y **extended clusters**; opción con licencia de EE.

---

## 11. Referencias y documentación

- [Oracle Real Application Clusters Administration and Deployment Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Real Application Clusters Administration and Deployment Guide 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/racad/)
- [Oracle Clusterware Administration and Deployment Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/)
- [Oracle Grid Infrastructure Installation and Upgrade Guide for Linux 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Database High Availability Overview and Best Practices (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
