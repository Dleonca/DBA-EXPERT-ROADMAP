# Semana 76 · Día 2 — Proyecto final: Alta disponibilidad de Oracle

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de integración (HA PostgreSQL → **HA Oracle** → Backups → Recuperación → Monitoreo → hito de Integración)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Completa lo pendiente según S75D6: **Fast-Start Failover de TAR con tres sitios**, servicios por rol, conexión de clientes, Data Guard del ERP y procedimientos. Las pruebas formales de fallos se ejecutan en **S77D2**.

---

## 1. Objetivo de la fase

Dejar la alta disponibilidad de las bases de datos Oracle **operativa y verificada** frente a la matriz de resiliencia de S74D2:

| Sistema | Fallo de nodo/servidor | Pérdida de CPD | Pérdida de región (Madrid) |
|---|---|---|---|
| **TAR** | Failover automático a CPD2 (FSFO), RPO 0 | Ídem (CPD2 a 25 km, SYNC), RTO ≤ 30 min (objetivo: minutos) | Failover manual a Barcelona (ASYNC), RPO ≤ 1 min, RTO ≤ 4 h |
| **ERP** | Failover a CPD2 (manual, runbook) | Ídem, RTO ≤ 2 h | Restauración en Barcelona desde backups (S76D3–D4), RTO ≤ 8 h |
| **DWH** | Reinicio / restauración | Restauración (RTO ≤ 8 h CPD, ≤ 24 h región) | Restauración en Barcelona |

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E2.1 | **Configuración del Broker de TAR** | Tres bases de datos, rutas de redo, modo de protección, propiedades de FSFO |
| E2.2 | **Observadores** | Observador principal en un tercer emplazamiento y observadores de respaldo |
| E2.3 | **Servicios por rol y conexión de clientes** | Servicios que siguen al primario, FAN, descriptores de conexión con varios sitios |
| E2.4 | **Data Guard del ERP** | Configuración del Broker, servicios por rol, procedimiento de failover manual |
| E2.5 | **Runbooks** | Switchover, verificación tras FSFO, *reinstate*, failover a Barcelona, failback |
| E2.6 | **Verificación funcional** | Switchovers entre los tres sitios con tiempos medidos |

---

## 3. Método paso a paso

### Paso 1 — Revisar la configuración de Data Guard de TAR

- Modo **Maximum Availability** con transporte SYNC entre CPD1 y CPD2 y ASYNC hacia Barcelona (S75D2 §6.2).
- *Flashback Database* activado en las tres bases de datos (necesario para reincorporar automáticamente el antiguo primario tras un failover, *reinstate*).
- *Standby redo logs* en todas las bases de datos (mismo tamaño que los redo logs online, un grupo más por hilo).

### Paso 2 — Configurar Fast-Start Failover

| Propiedad | Valor en TAR | Motivo |
|---|---|---|
| `FastStartFailoverTarget` | CPD1 → `tar_cpd2`; CPD2 → `tar_cpd1` | El failover automático solo entre los sitios síncronos (sin pérdida de datos); Barcelona queda para la decisión manual |
| `FastStartFailoverThreshold` | 30 s | Equilibrio entre rapidez y falsos positivos (cortes breves de red) |
| `FastStartFailoverPmyShutdown` | TRUE | El primario aislado del observador y de la standby objetivo se detiene (S68D4) |
| `FastStartFailoverAutoReinstate` | TRUE | Reincorporación automática del antiguo primario como standby |
| `ObserverOverride` | FALSE | Failover solo si la standby objetivo también pierde contacto con el primario |
| Condiciones definidas por el usuario | Por ejemplo, errores de E/S irrecuperables o corrupción detectada | Failover ante condiciones de salud además de la pérdida de contacto |

### Paso 3 — Desplegar los observadores

- **Observador principal** en un tercer emplazamiento independiente de CPD1 y CPD2: máquina en la región UE-1 de la nube (S74D2), conectada por los enlaces dedicados.
- **Observadores de respaldo** (hasta tres en total): uno en Barcelona y otro en una segunda zona de UE-1; si el principal cae, otro toma el relevo.
- Credenciales del observador en un *wallet* (sin contraseñas en scripts); servicio supervisado (arranque automático) y monitorizado (S76D5).

### Paso 4 — Servicios por rol y conexión de clientes

- Servicios gestionados por Clusterware/Oracle Restart con **rol** (`-role PRIMARY` para el servicio de escritura; `PHYSICAL_STANDBY` solo si existiera Active Data Guard, que Veltara no tiene).
- **FAN** (notificaciones de eventos) para que los pools de conexiones de la aplicación descarten conexiones al antiguo primario de inmediato.
- Descriptores de conexión con los tres sitios (`ADDRESS_LIST` con `FAILOVER=ON`, `CONNECT_TIMEOUT`, `RETRY_COUNT`), de modo que el cliente encuentra el servicio donde esté activo.
- Application Continuity / TAC: solo si el fabricante del paquete lo soporta (evaluado con el fabricante; no se asume).

### Paso 5 — Data Guard del ERP

- Broker en Maximum Performance (ASYNC a CPD2); failover **manual** por decisión del coordinador, con runbook (RTO 2 h permite verificar antes de actuar).
- Servicios por rol y descriptores de conexión como en TAR.

### Paso 6 — Verificar y documentar

Switchovers TAR CPD1 → CPD2 → CPD1, TAR CPD1 → Barcelona → CPD1 (en ventana), ERP CPD1 → CPD2 → CPD1; tiempos, impacto en clientes y estado del Broker tras cada operación.

---

## 4. Plantillas

### 4.1 Hoja de resiliencia de una configuración Data Guard

```text
Configuración:          [nombre] — bases de datos [primario, standbys con sitio]
Protección:             [Maximum Availability / Performance / Protection]
Transporte:             [rutas: SYNC/ASYNC por destino]
FSFO:                   [activo sí/no] objetivo [x] umbral [s] observadores [principal / respaldo]
Servicios:              [nombre → rol]
Clientes:               [descriptor, FAN, AC/TAC]
Tiempos medidos:        switchover [s] · failover automático [s] · reinstate [min]
Failover manual regional: runbook [RB-xx] · RTO medido [h] · RPO = retraso de Barcelona
Última verificación:    [fecha, resultado]
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión |
|---|---|
| Objetivo de FSFO | Solo entre CPD1 y CPD2 (sin pérdida de datos); Barcelona nunca es objetivo automático (evita un failover automático con pérdida de datos y fuera de Madrid) |
| Observadores | Principal en UE-1 (nube), respaldo en Barcelona y en otra zona de UE-1 |
| Clientes de TAR | Pools del servidor de aplicaciones del fabricante con FAN; descriptores de los tres sitios; AC/TAC no habilitado hasta confirmación del fabricante |
| ERP | Sin FSFO (RTO de 2 h y riesgo de failovers innecesarios con transporte ASYNC); failover manual con runbook |
| Barcelona | Servidor de 16 núcleos (S74D3): tras un failover regional, funcionamiento degradado aceptado y documentado |
| Aplicación de parches | Standby-First (S75D2) con switchover para el primario |

---

## 6. Ejemplo resuelto

### 6.1 Configuración de FSFO en TAR

```text
DGMGRL> CONNECT /@tar_cpd1_dgmgrl
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability;
DGMGRL> EDIT DATABASE tar_cpd1 SET PROPERTY FastStartFailoverTarget = 'tar_cpd2';
DGMGRL> EDIT DATABASE tar_cpd2 SET PROPERTY FastStartFailoverTarget = 'tar_cpd1';
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverThreshold = 30;
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverPmyShutdown = TRUE;
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverAutoReinstate = TRUE;
DGMGRL> ENABLE FAST_START FAILOVER CONDITION "Corrupted Controlfile";
DGMGRL> ENABLE FAST_START FAILOVER CONDITION "Inaccessible Logfile";
DGMGRL> ENABLE FAST_START FAILOVER;
DGMGRL> SHOW FAST_START FAILOVER;
```

```text
Fast-Start Failover: Enabled in Zero Data Loss Mode
  Protection Mode:    MaxAvailability
  Lag Limit:          0 seconds
  Threshold:          30 seconds
  Active Target:      tar_cpd2
  Potential Targets:  "tar_cpd2"
  Observer:           obs-ue1-a (master)
  Shutdown Primary:   TRUE
  Auto-reinstate:     TRUE
```

**Qué representa:** el failover automático sin pérdida de datos entre los dos CPD de Madrid (el modo síncrono garantiza que la standby objetivo tiene todo lo confirmado), con apagado del primario aislado y reincorporación automática; Barcelona queda fuera de los objetivos automáticos. La salida es ilustrativa: su formato exacto depende de la versión.

### 6.2 Observadores con *wallet* y respaldo

```bash
# En la máquina del observador (UE-1): wallet con las credenciales del usuario de Data Guard
mkstore -wrl /u01/dg/wallet -create
mkstore -wrl /u01/dg/wallet -createCredential tar_cpd1_dgmgrl sysdg_obs
# sqlnet.ora: WALLET_LOCATION=(SOURCE=(METHOD=FILE)(METHOD_DATA=(DIRECTORY=/u01/dg/wallet))) y SQLNET.WALLET_OVERRIDE=TRUE

dgmgrl /@tar_cpd1_dgmgrl "START OBSERVER obs-ue1-a IN BACKGROUND FILE IS '/u01/dg/fsfo_tar.dat' LOGFILE IS '/u01/dg/obs_tar.log' CONNECT IDENTIFIER IS tar_cpd1_dgmgrl"
# Repetir en Barcelona (obs-bcn) y en la segunda zona de UE-1 (obs-ue1-b); uno de ellos es el maestro
```

```text
DGMGRL> SHOW OBSERVER;
  Observer "obs-ue1-a" - Master          Host Name: obs-ue1-a   Last Ping to Primary: 1 second ago
  Observer "obs-bcn"   - Backup          Host Name: obs-bcn     Last Ping to Primary: 1 second ago
  Observer "obs-ue1-b" - Backup          Host Name: obs-ue1-b   Last Ping to Primary: 2 seconds ago
DGMGRL> SET MASTEROBSERVER TO obs-bcn;     -- cambio manual del maestro si fuera necesario
```

**Qué representa:** el árbitro del failover (S68D4) es redundante y está fuera de los dos CPD que arbitra; las credenciales se guardan en un *wallet* y no en scripts. La sintaxis de `START OBSERVER` varía entre versiones (S68D4 §6.4).

### 6.3 Servicios por rol y descriptor de conexión

```bash
# En cada sitio (Oracle Restart / Clusterware): el servicio de escritura solo arranca donde la base de datos es PRIMARY
srvctl add service -db tar_cpd1 -service tar_rw -role PRIMARY -notification TRUE -failovertype NONE
srvctl add service -db tar_cpd2 -service tar_rw -role PRIMARY -notification TRUE -failovertype NONE
srvctl add service -db tar_bcn  -service tar_rw -role PRIMARY -notification TRUE -failovertype NONE
srvctl start service -db tar_cpd1 -service tar_rw
```

```text
TAR_RW =
  (DESCRIPTION =
    (CONNECT_TIMEOUT = 5)(TRANSPORT_CONNECT_TIMEOUT = 3)(RETRY_COUNT = 3)(RETRY_DELAY = 2)
    (FAILOVER = ON)(LOAD_BALANCE = OFF)
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCPS)(HOST = tar-cpd1.veltara.internal)(PORT = 2484))
      (ADDRESS = (PROTOCOL = TCPS)(HOST = tar-cpd2.veltara.internal)(PORT = 2484))
      (ADDRESS = (PROTOCOL = TCPS)(HOST = tar-bcn.veltara.internal)(PORT = 2484)))
    (CONNECT_DATA = (SERVICE_NAME = tar_rw)))
```

**Qué representa:** los clientes no apuntan a un servidor sino a un **servicio** que solo existe en el primario; el descriptor recorre los tres sitios con tiempos de espera cortos y TCPS (S74D5), y FAN avisa a los pools para que descarten las conexiones antiguas tras un cambio de rol. `-failovertype NONE` refleja que Application Continuity no está habilitado hasta que el fabricante lo confirme.

### 6.4 Runbook: failover manual de TAR a Barcelona (extracto)

```text
 RB-ORA-04 — Failover de TAR a Barcelona (pérdida de CPD1 y CPD2)
 Autorización: coordinador del incidente + CEO de Veltara Finanzas (o delegado); registrar hora y nombres
 1. Confirmar la indisponibilidad de CPD1 y CPD2 (red, proveedores, sondas desde la nube y Barcelona)
 2. Estimar la pérdida de datos:
      DGMGRL> SHOW DATABASE tar_bcn;                       -- Transport Lag / Apply Lag
      SQL> SELECT name, value FROM v$dataguard_stats;      -- en tar_bcn
 3. Asegurar que ningún primario de Madrid puede volver a abrir sin control (FSFO deshabilitado si el observador
    conserva conectividad con algún sitio de Madrid: DGMGRL> DISABLE FAST_START FAILOVER FORCE;)
 4. DGMGRL> FAILOVER TO tar_bcn;                           -- completa la aplicación del redo recibido
 5. Verificar: servicio tar_rw activo en Barcelona; transacción de autorización de prueba con el procesador de tarjetas
 6. Avisar a TI de Veltara Finanzas: capacidad reducida (16 núcleos); desactivar procesos no esenciales (informes, lotes)
 7. Comunicación regulatoria si procede (incidente grave de TIC, DORA; S70D2)
 Recuperación posterior: reinstate o reconstrucción de tar_cpd1/tar_cpd2 como standbys → switchover planificado de vuelta
```

**Qué representa:** el escenario más grave para la filial financiera, con decisión de negocio explícita, cuantificación de la pérdida de datos (retraso ASYNC), protección contra dos primarios, verificación funcional con el procesador de tarjetas y las obligaciones regulatorias.

### 6.5 Verificación funcional (resultados en preproducción)

```text
 Operación                                       Tiempo        Impacto en clientes                    Estado Broker después
 Switchover TAR CPD1 → CPD2                      48 s          Autorizaciones reintentadas (FAN), 0 fallidas   SUCCESS
 Switchover TAR CPD2 → CPD1                      51 s          Ídem                                         SUCCESS
 FSFO: apagado abrupto del servidor de CPD1      Failover en 41 s (umbral 30 s + promoción); reinstate automático de CPD1 en 6 min  SUCCESS
 Switchover TAR CPD1 → Barcelona (ventana)       2 min 10 s    Rendimiento al 55 % en Barcelona (esperado)  SUCCESS
 Switchover ERP CPD1 → CPD2                      1 min 05 s    Sesiones del ERP reconectadas por el servidor de aplicaciones   SUCCESS
```

**Qué representa:** los tiempos medidos se comparan con la matriz de resiliencia (TAR: RTO de CPD ≤ 30 min → 41 s; ERP ≤ 2 h → manual con margen) y alimentan los runbooks y las pruebas formales de S77D2.

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| FSFO correcto | Modo sin pérdida de datos, objetivo síncrono, apagado del primario aislado, reinstate |
| Árbitro independiente y redundante | Observador fuera de CPD1/CPD2 con respaldo |
| Clientes preparados | Servicios por rol, FAN, descriptores con los tres sitios |
| Escenario regional cubierto | Runbook con autorización y estimación de pérdida |
| Verificado | Switchovers y FSFO medidos frente a la matriz de resiliencia |
| Licencias respetadas | Sin funciones de Active Data Guard (standbys no abiertas para consultas ni Far Sync) |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Observador en el mismo CPD que el primario o la standby | No arbitra ante la pérdida de ese CPD |
| Barcelona como objetivo automático | Failovers automáticos con pérdida de datos |
| Sin Flashback Database | Reinstate imposible; reconstrucción manual de la standby |
| Clientes conectados por dirección de servidor | Conexiones al antiguo primario tras un cambio de rol |
| Abrir las standbys para consultas sin Active Data Guard | Incumplimiento de licencias (S71D4) |
| Contraseñas del observador en scripts | Exposición de credenciales privilegiadas |
| No probar el reinstate | Configuración degradada tras el primer failover real |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S76D3 Backups | RMAN desde la standby; política de borrado de archivados con Data Guard |
| S76D4 Recuperación | Restauraciones del ERP y del DWH en Barcelona |
| S76D5 Monitoreo | Estado del Broker, retraso, observadores |
| S76D6 Integración | Cambios de rol con las aplicaciones y los flujos de datos (lotes hacia el DW) |
| S77D2 Pruebas de fallos | Pérdida de CPD, de red, del observador |

---

## 10. Referencias

- Data Guard y FSFO: Etapa IV · Quórum y observadores: S68D4 · Clasificación y escalamiento de incidentes: S70D2, S70D4
- [Oracle Data Guard Broker 19c — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Concepts and Administration 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Real Application Clusters Administration 19c — Fast Application Notification](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle MAA — Client failover best practices](https://www.oracle.com/database/technologies/high-availability/maa.html)
