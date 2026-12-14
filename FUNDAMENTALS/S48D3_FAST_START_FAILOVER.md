# Semana 48 · Día 3 — Alta disponibilidad empresarial: Fast-start failover

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Fast-Start Failover (FSFO)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Fast-Start Failover** (FSFO) es la capacidad del **Data Guard Broker** de realizar un **failover automático** a una standby predeterminada (la **standby objetivo**) cuando la primaria deja de estar disponible, sin intervención humana. La decisión la toma un proceso externo, el **Observer**, en colaboración con la primaria y la standby objetivo, siguiendo reglas que garantizan que **nunca haya dos primarias** y que la pérdida de datos no supere un límite configurado.

### 1.2 Propósito

- Reducir el **RTO** ante la pérdida de la primaria a **segundos o pocos minutos**, sin depender de que una persona esté disponible y decida.
- Garantizar el **RPO** configurado (cero en modo síncrono; acotado en asíncrono).
- **Reincorporar automáticamente** la antigua primaria cuando vuelve (*auto-reinstate*).
- Evitar el **split-brain** mediante un árbitro (el Observer) y el autocierre de la primaria aislada.

### 1.3 Importancia y contexto

En PostgreSQL, Patroni toma la decisión de failover con el consenso de un DCS (S46D4). En Oracle Data Guard, el equivalente es FSFO: el Broker gestiona la configuración (día 2) y el Observer actúa como **tercer voto**. FSFO es un componente clave de las arquitecturas MAA Gold y Platinum. Su diseño, en particular dónde se ubica el Observer y cómo se configuran los umbrales, determina si el failover automático es fiable o fuente de incidentes.

---

## 2. Fundamentos y conceptos

### 2.1 Participantes

| Participante | Papel |
|---|---|
| **Primaria** | Base de datos de producción; mantiene contacto con el Observer y con la standby objetivo |
| **Standby objetivo** (*FSFO target*) | Standby que será promovida automáticamente; mantiene contacto con el Observer |
| **Observer** | Proceso cliente DGMGRL, ejecutado en un **host independiente**, que supervisa a ambas mediante conexiones periódicas (*ping*) y desencadena el failover |
| **Broker** (DMON en cada miembro) | Ejecuta el failover y el reinstate |

### 2.2 La regla de los dos de tres

El failover automático requiere que **dos de los tres participantes** estén de acuerdo en que la primaria no está disponible:

```text
                     Observer
                    /        \
                   /          \
             Primaria ──────── Standby objetivo
```

| Situación | ¿Failover? | Motivo |
|---|---|---|
| Observer y standby pierden contacto con la primaria durante el umbral | **Sí** | Dos participantes (observer + standby) coinciden |
| Solo el observer pierde contacto con la primaria (la standby sí la ve) | No | La standby confirma que la primaria está viva |
| Solo la standby pierde contacto con la primaria | No | El observer ve la primaria |
| La primaria pierde contacto con observer **y** standby | La primaria se **bloquea** y, por defecto, **se detiene** | Está aislada: no puede confirmar que no se ha producido un failover |
| El observer cae | No hay failover automático (no hay árbitro); la configuración sigue funcionando | Avisos en el Broker |

Esta regla es la que impide el split-brain: una primaria aislada no sigue aceptando transacciones indefinidamente mientras la standby se promueve.

### 2.3 Condiciones para habilitar FSFO

| Requisito | Detalle |
|---|---|
| Broker | Configuración gestionada por el Broker |
| Standby objetivo | Definida (`FastStartFailoverTarget`); puede haber varias candidatas en versiones recientes |
| Modo de protección | **Maximum Availability** (con `SYNC` o `FASTSYNC`) para pérdida cero, o **Maximum Performance** (`ASYNC`) con un límite de pérdida (`FastStartFailoverLagLimit`); no se usa con Maximum Protection en la mayoría de los casos (consultar versión) |
| Flashback Database | En primaria y standby objetivo, para el **reinstate** automático |
| Standby redo logs | En ambas |
| Observer | En ejecución, con conectividad a ambas |

### 2.4 Pérdida cero frente a pérdida acotada

| Modo de FSFO | Configuración | Pérdida en el failover |
|---|---|---|
| **Pérdida cero** | Maximum Availability + transporte síncrono a la standby objetivo | Ninguna (si la standby estaba sincronizada en el momento del fallo) |
| **Pérdida acotada** | Maximum Performance + `FastStartFailoverLagLimit = N` segundos | Hasta N segundos de redo; si la standby va más atrasada que N, **no** se hace failover automático |

---

## 3. Arquitectura y componentes

### 3.1 Propiedades de FSFO

| Propiedad | Por defecto | Función |
|---|---|---|
| **`FastStartFailoverThreshold`** | 30 s | Tiempo que el observer y la standby deben perder contacto con la primaria antes de iniciar el failover |
| **`FastStartFailoverLagLimit`** | 30 s | En Maximum Performance: retraso máximo de la standby objetivo para permitir el failover |
| **`FastStartFailoverPmyShutdown`** | `TRUE` | La primaria se **detiene** si queda aislada (sin contacto con observer ni standby) durante el umbral |
| **`FastStartFailoverAutoReinstate`** | `TRUE` | Reincorporar automáticamente la antigua primaria como standby cuando vuelva |
| **`FastStartFailoverTarget`** | — | Standby(s) objetivo |
| **`ObserverOverride`** | `FALSE` | Si `TRUE`, el failover se produce si el observer pierde contacto con la primaria aunque la standby siga viéndola |
| **`ObserverReconnect`** | 0 | Frecuencia con la que el observer abre nuevas conexiones con la primaria (detección de fallos en la capa de conexión) |
| `ObserverPingInterval`, `ObserverPingRetry` (versiones recientes) | — | Frecuencia y reintentos de comprobación |

### 3.2 Condiciones de failover configurables

Además de la pérdida de contacto, FSFO puede iniciar un failover cuando la **propia primaria** detecta condiciones graves, aunque siga accesible:

| Condición (ejemplos) | Significado |
|---|---|
| `Corrupted Controlfile` | Control file corrupto |
| `Corrupted Dictionary` | Diccionario de datos corrupto |
| `Inaccessible Logfile` | No se puede escribir en los online redo logs |
| `Stuck Archiver` | El archivado está bloqueado |
| `Datafile Write Errors` (versiones recientes) | Errores de escritura en datafiles |
| Errores ORA específicos | Configurables (`ENABLE FAST_START FAILOVER CONDITION <ORA-nnnnn>`) |

Además, una aplicación puede solicitar el failover con **`DBMS_DG.INITIATE_FS_FAILOVER`** (por ejemplo, un sistema de supervisión que detecta un problema crítico).

### 3.3 Observer

| Aspecto | Recomendación |
|---|---|
| **Ubicación** | En un **tercer sitio**, independiente de primaria y standby (otro CPD, la nube); si está en el sitio de la primaria y ese sitio cae, no hay failover; si está en el de la standby, una partición entre sitios provocaría un failover con la primaria quizá viva (que se detendría por aislamiento) |
| **Alta disponibilidad** | Desde 12.2, hasta **tres observers** por configuración: uno es el **maestro** (*master*) y los demás de respaldo, que asumen si el maestro falla |
| **Credenciales** | Wallet con las credenciales para conectar sin contraseñas en claro |
| **Ejecución** | Como servicio supervisado (systemd, scripts), con `START OBSERVER ... IN BACKGROUND` y archivo de log y de estado (*observer file*) |
| **Recursos** | Ligero: un host pequeño es suficiente, pero con red fiable hacia ambos sitios |

### 3.4 Modo solo observación

Versiones recientes ofrecen un modo **observe-only** de FSFO: el observer evalúa las condiciones y **registra** cuándo habría hecho failover, sin hacerlo. Útil para validar umbrales y la estabilidad de la red antes de activar el failover real. Consultar disponibilidad según versión.

---

## 4. Funcionamiento interno

### 4.1 Secuencia de un failover automático

```text
t = 0     La primaria ORCL_MAD cae (o su sitio queda incomunicado).
t = 0..30 El observer hace ping a la primaria sin respuesta; la standby objetivo ORCL_BCN también
          pierde el contacto (no recibe redo ni latidos).
t ≈ 30    Se cumple FastStartFailoverThreshold.
          El observer consulta a la standby: ¿has perdido contacto con la primaria? ¿estás
          sincronizada (o dentro de LagLimit)? → Sí.
          El observer ordena el failover a ORCL_BCN.
t ≈ 30+   El Broker en ORCL_BCN: aplica el redo recibido pendiente, convierte la standby en
          primaria (nueva incarnation), la abre; los servicios por rol se inician.
          La configuración pasa a estar "pendiente de reinstate" de ORCL_MAD.
Clientes  FAN/descriptores con varias direcciones → reconexión a ORCL_BCN.
Después   ORCL_MAD vuelve: el observer lo detecta; si AutoReinstate = TRUE, el Broker hace
          flashback de ORCL_MAD al SCN de la transición, la convierte en standby y reanuda
          la aplicación. La configuración vuelve a estar protegida.
```

### 4.2 La primaria aislada

Si la primaria pierde contacto **a la vez** con el observer y con la standby objetivo:

1. En Maximum Availability, la primaria **bloquea** los commits (*stall*): no puede confirmar transacciones sin saber si la standby ya fue promovida.
2. Si la situación dura más que `FastStartFailoverThreshold` y `FastStartFailoverPmyShutdown = TRUE`, **la primaria se detiene** (`shutdown abort`).
3. Mientras tanto, si el observer y la standby se ven entre sí, la standby es promovida.

Este autocierre es el equivalente funcional de la degradación de Patroni cuando no puede renovar su clave de líder (S46D5).

### 4.3 Reinstate automático

Requisitos para que el reinstate funcione:

- **Flashback Database** activado en la antigua primaria y con flashback logs suficientes para volver al SCN de la transición.
- La antigua primaria arranca (por Clusterware, por un operador o automáticamente) y su DMON contacta con la configuración; el Broker detecta que ya no es primaria y la reincorpora.
- Si el flashback no es posible (logs insuficientes, Flashback desactivado), la antigua primaria debe **recrearse** como standby.

### 4.4 Eventos que no provocan failover

| Evento | Comportamiento |
|---|---|
| `SHUTDOWN NORMAL/IMMEDIATE/TRANSACTIONAL` de la primaria | **No** provoca failover (el Broker sabe que es una parada ordenada) |
| `SHUTDOWN ABORT` de la primaria | Sí, como un fallo (salvo en ciertas configuraciones) |
| Caída del observer | No (la configuración informa de que el observer no está presente) |
| Retraso de la standby por encima de `LagLimit` (Max Performance) | No (protección del RPO) |
| Standby objetivo no sincronizada en Max Availability | No |

---

## 5. Conceptos técnicos importantes

### 5.1 Elección del umbral

| `FastStartFailoverThreshold` | Efecto |
|---|---|
| Bajo (por ejemplo, 6–15 s) | Failover rápido; más riesgo de failovers innecesarios por problemas transitorios de red |
| Alto (por ejemplo, 60–120 s) | Menos falsos positivos; mayor RTO |

Debe calibrarse con la estabilidad real de la red y la tolerancia del negocio; el modo solo observación ayuda a medir.

### 5.2 Interacción con RAC

Con una primaria en RAC, la caída de **una** instancia no provoca failover (las demás instancias siguen sirviendo); FSFO actúa si toda la base de datos primaria deja de estar disponible. Las condiciones configurables pueden ampliar este comportamiento.

### 5.3 Varias standbys

- Se pueden designar varias standbys como objetivos candidatos (lista en `FastStartFailoverTarget`); el Broker elige según disponibilidad y prioridad.
- Tras un failover, las demás standbys pasan a recibir redo de la nueva primaria (si la configuración y las rutas de redo lo contemplan).

### 5.4 Pruebas

| Prueba | Resultado esperado |
|---|---|
| `SHUTDOWN ABORT` de la primaria | Failover automático tras el umbral; reinstate al arrancarla |
| Corte de red entre la primaria y el resto | La primaria se bloquea y se detiene; la standby se promueve |
| Corte de red entre observer y primaria (la standby la sigue viendo) | Sin failover |
| Caída del observer maestro | Un observer de respaldo asume el rol |
| Standby objetivo con retraso superior a `LagLimit` (Max Performance) | Sin failover automático |
| Condición configurable (por ejemplo, `Inaccessible Logfile`) | Failover iniciado por la primaria |

### 5.5 Operación diaria

- Comprobar `SHOW FAST_START FAILOVER` y `SHOW CONFIGURATION` (estado del observer, objetivo, "ready for failover").
- Alertar si FSFO no está **listo** (*not ready*) por retraso, observer ausente o standby no sincronizada.
- Para mantenimiento planificado de la standby o de la red, **deshabilitar FSFO** temporalmente (`DISABLE FAST_START FAILOVER`) y volver a habilitarlo después.

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación

```text
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability;
DGMGRL> EDIT DATABASE ORCL_MAD SET PROPERTY LogXptMode = 'FASTSYNC';
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY LogXptMode = 'FASTSYNC';
DGMGRL> EDIT DATABASE ORCL_MAD SET PROPERTY FastStartFailoverTarget = 'ORCL_BCN';
DGMGRL> EDIT DATABASE ORCL_BCN SET PROPERTY FastStartFailoverTarget = 'ORCL_MAD';
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverThreshold = 30;
```

**Qué representa:** pérdida cero (Maximum Availability con transporte síncrono sin espera de escritura en disco en la standby), objetivo mutuo (para que FSFO siga funcionando tras un cambio de rol) y umbral de 30 s. (El modo de transporte se configura en el miembro que recibe el redo según el rol; la forma exacta depende de la versión, y en versiones recientes también puede expresarse con `RedoRoutes`.)

### 6.2 Habilitar FSFO e iniciar el observer

```text
DGMGRL> ENABLE FAST_START FAILOVER;
Enabled in Zero Data Loss Mode.
```

```bash
# En el host del observer (tercer sitio), con un wallet que contiene las credenciales
dgmgrl /@ORCL_MAD "START OBSERVER obs_sitio3 IN BACKGROUND \
  FILE IS '/opt/observer/fsfo_dg_erp.dat' \
  LOGFILE IS '/opt/observer/observer_dg_erp.log' \
  CONNECT IDENTIFIER IS ORCL_MAD"
```

**Qué representa:** FSFO queda habilitado en modo de pérdida cero y el observer arranca en segundo plano en un tercer sitio, autenticándose con un wallet. El archivo de estado permite al observer reanudar tras un reinicio.

### 6.3 Estado de FSFO

```text
DGMGRL> SHOW FAST_START FAILOVER;

Fast-Start Failover: Enabled in Zero Data Loss Mode

  Protection Mode:    MaxAvailability
  Lag Limit:          0 seconds

  Threshold:          30 seconds
  Active Target:      ORCL_BCN
  Potential Targets:  "ORCL_BCN"
    ORCL_BCN   valid
  Observer:           obs_sitio3 (master)
  Shutdown Primary:   TRUE
  Auto-reinstate:     TRUE
  Observer Reconnect: (none)
  Observer Override:  FALSE

Configurable Failover Conditions
  Health Conditions:
    Corrupted Controlfile          YES
    Corrupted Dictionary           YES
    Inaccessible Logfile            NO
    Stuck Archiver                  NO
    Datafile Write Errors          YES
```

**Interpretación:** FSFO activo en pérdida cero, con un observer maestro y la standby objetivo válida. Las condiciones de salud indican qué situaciones de la primaria desencadenan el failover aunque siga accesible.

### 6.4 Failover automático observado en el log del observer

```text
[W000 2026-12-24T03:12:44.118+00:00] Primary database cannot be reached.
[W000 2026-12-24T03:12:44.118+00:00] Fast-Start Failover threshold has not exceeded. Retry for the next 30 seconds
...
[W000 2026-12-24T03:13:14.402+00:00] Fast-Start Failover threshold has expired.
[W000 2026-12-24T03:13:14.403+00:00] Try to connect to the standby.
[W000 2026-12-24T03:13:14.460+00:00] Check if the standby is ready for failover.
[S002 2026-12-24T03:13:14.481+00:00] Fast-Start Failover started...
03:13:14.481  Initiating Fast-Start Failover to database "ORCL_BCN"...
03:13:22.905  Failover succeeded, new primary is "ORCL_BCN"
...
[W000 2026-12-24T03:41:07.201+00:00] Successfully reconnected to former primary "ORCL_MAD".
[W000 2026-12-24T03:41:07.230+00:00] Initiating reinstatement for database "ORCL_MAD"...
03:42:51.112  Reinstatement of database "ORCL_MAD" succeeded
```

**Interpretación:** la primaria fue inaccesible durante 30 s; el observer confirmó con la standby y ordenó el failover (completado en ~8 s); casi media hora después, la antigua primaria volvió y fue reincorporada automáticamente. Formato de log ilustrativo.

### 6.5 FSFO con pérdida acotada (Maximum Performance)

```text
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxPerformance;
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverLagLimit = 30;
DGMGRL> ENABLE FAST_START FAILOVER;
Enabled in Potential Data Loss Mode.
```

**Qué representa:** para una standby remota con transporte asíncrono: el failover automático solo ocurre si la standby está como máximo 30 s por detrás, acotando la pérdida de datos a ese valor.

### 6.6 Failover iniciado por la aplicación

```sql
-- Desde un procedimiento de supervisión con privilegios adecuados, en la primaria
DECLARE
  l_status BINARY_INTEGER;
BEGIN
  l_status := DBMS_DG.INITIATE_FS_FAILOVER('Corrupción detectada por la monitorización de la aplicación');
  DBMS_OUTPUT.PUT_LINE('Estado: ' || l_status);
END;
/
```

**Qué representa:** una vía para que una condición detectada fuera de la base de datos (por la aplicación o la monitorización) desencadene el failover controlado por FSFO. Debe usarse con criterios muy estrictos.

### 6.7 Mantenimiento planificado con FSFO

```text
DGMGRL> DISABLE FAST_START FAILOVER;
-- ... mantenimiento de la red o de la standby ...
DGMGRL> ENABLE FAST_START FAILOVER;
DGMGRL> SHOW FAST_START FAILOVER;
```

**Qué representa:** evitar failovers no deseados durante intervenciones que interrumpen la comunicación; equivalente al modo `pause` de Patroni. Olvidar habilitarlo de nuevo deja la configuración sin failover automático.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle FSFO | PostgreSQL + Patroni |
|---|---|---|
| Árbitro | **Observer** (tercer participante, regla de dos de tres) | **DCS** con quórum (etcd) |
| Umbral | `FastStartFailoverThreshold` (30 s por defecto) | `ttl` (30 s por defecto) |
| Límite de pérdida | `FastStartFailoverLagLimit` (Max Performance) o pérdida cero (Max Availability) | `maximum_lag_on_failover`, modo síncrono |
| Primaria aislada | Bloquea commits y se detiene (`FastStartFailoverPmyShutdown`) | Patroni se degrada si no renueva la clave; watchdog |
| Reincorporación | Reinstate automático con Flashback Database | `pg_rewind` automático |
| Árbitro redundante | Hasta tres observers (maestro + respaldo) | Clúster etcd de 3/5 miembros |
| Failover por condiciones de salud | Condiciones configurables, `DBMS_DG.INITIATE_FS_FAILOVER` | No nativo (solo disponibilidad) |
| Mantenimiento | `DISABLE FAST_START FAILOVER` | `patronictl pause` |

---

## 8. Enfoque profesional DBA

- **Ubicar el observer en un tercer sitio** independiente, con observers de respaldo.
- **Elegir el modo** (pérdida cero o acotada) según RPO y latencia; configurar `LagLimit` en consecuencia.
- **Calibrar el umbral** con la estabilidad real de la red (usar el modo solo observación si está disponible).
- **Garantizar Flashback Database** con retención suficiente para el reinstate automático.
- **Configurar servicios por rol, FAN y Application Continuity** para que los clientes sigan a la nueva primaria.
- **Supervisar** que FSFO esté habilitado y **listo** (observer presente, objetivo sincronizado).
- **Deshabilitar FSFO** durante mantenimientos que afecten a la comunicación, y volver a habilitarlo siempre.
- **Probar** periódicamente los escenarios (caída, aislamiento, observer caído, retraso).

---

## 9. Consideraciones técnicas

- **Sin observer, no hay failover automático.**
- **Un observer en el mismo sitio** que la primaria o la standby reduce o anula la protección frente a fallos de sitio.
- **`FastStartFailoverPmyShutdown`** detiene la primaria aislada: comportamiento seguro, pero que hay que conocer para no confundirlo con un fallo.
- **Sin Flashback Database**, la antigua primaria debe recrearse tras el failover.
- **En Maximum Performance**, un retraso superior a `LagLimit` impide el failover automático.
- **Umbrales bajos** aumentan los failovers innecesarios.
- **Las propiedades y opciones** (observers múltiples, modo solo observación, condiciones) varían entre versiones.

---

## 10. Resumen conceptual

- **Fast-Start Failover** automatiza el failover a una **standby objetivo** mediante el **Broker** y un **Observer** externo.
- Regla de **dos de tres**: el failover ocurre cuando el observer y la standby pierden contacto con la primaria durante **`FastStartFailoverThreshold`**.
- Una **primaria aislada** bloquea commits y se **detiene** (`FastStartFailoverPmyShutdown`), evitando el split-brain.
- **Pérdida cero** con Maximum Availability y transporte síncrono; **pérdida acotada** con Maximum Performance y **`FastStartFailoverLagLimit`**.
- **Reinstate automático** con Flashback Database (`FastStartFailoverAutoReinstate`).
- **Condiciones configurables** y `DBMS_DG.INITIATE_FS_FAILOVER` permiten failover por problemas de salud de la primaria.
- El **observer** debe estar en un **tercer sitio**, con observers de respaldo y credenciales en wallet.

---

## 11. Referencias y documentación

- [Oracle Data Guard Broker 19c — Using Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Broker — Fast-Start Failover Properties](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database PL/SQL Packages and Types Reference — DBMS_DG](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_DG.html)
- [Oracle Database High Availability Overview and Best Practices — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Data Guard Broker 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/dgbkr/)
- [Oracle MAA — Data Guard Fast-Start Failover best practices](https://www.oracle.com/database/technologies/high-availability/maa.html)
