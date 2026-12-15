# Semana 52 · Día 3 — Alta disponibilidad empresarial y recuperación: Pruebas de failover

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Pruebas de failover
> **Motores:** PostgreSQL (16/17/18) con Patroni/etcd/HAProxy/PgBouncer, y Oracle Database (19c/23ai) con Data Guard, Broker/FSFO y RAC.

---

## 1. Introducción

### 1.1 Definición

Una **prueba de failover** es un ejercicio controlado que provoca o simula el **fallo de un componente** de una arquitectura de alta disponibilidad (servidor, instancia, red, almacenamiento, árbitro, balanceador) o ejecuta una **transición de rol planificada**, para verificar que el sistema **reacciona como está diseñado**: que el servicio se restablece en el tiempo esperado, sin más pérdida de datos de la prevista, sin dos primarios simultáneos y con las aplicaciones recuperándose correctamente.

### 1.2 Propósito

- **Verificar** el comportamiento real de los mecanismos de HA (Patroni, Data Guard FSFO, RAC, balanceadores, poolers).
- **Medir** el RTO y el RPO de cada escenario de fallo.
- **Detectar** dependencias, configuraciones incorrectas y comportamientos inesperados de las aplicaciones.
- **Validar** procedimientos manuales (failover manual, reincorporación, failback).
- **Entrenar** a los equipos y generar confianza en la automatización.

### 1.3 Importancia y contexto

Las semanas 46–50 estudiaron cómo funcionan el failover automático, el split-brain y su prevención en ambos motores. Esta lección se centra en **cómo probarlos**: qué escenarios, con qué diseño experimental, con qué métricas, con qué medidas de seguridad y cómo tratar los resultados. Las pruebas de restauración (día 2) verifican la recuperación desde backups; las de failover, la **alta disponibilidad** basada en réplicas y clústeres.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de prueba de failover

| Tipo | Descripción | Riesgo |
|---|---|---|
| **Switchover planificado** | Cambio de rol ordenado (Patroni `switchover`, Broker `SWITCHOVER`, reubicación de servicios RAC) | Bajo |
| **Failover manual** | El operador fuerza la promoción (Patroni `failover`, Broker `FAILOVER`) | Medio |
| **Fallo provocado** | Se induce un fallo real: apagado abrupto, `kill -9`, corte de red, desconexión de almacenamiento | Medio–alto |
| **Fallo del mecanismo de HA** | Caída del DCS, del observer, de un HAProxy, del watchdog | Medio |
| **Prueba de caos continua** | Fallos aleatorios automatizados en entornos maduros | Variable |
| **Prueba de resiliencia de la aplicación** | Medir errores, reintentos y latencia vistos por la aplicación durante los anteriores | Depende del escenario |

### 2.2 Diseño como experimento

Cada prueba se plantea como un **experimento** con una **hipótesis verificable**:

```text
Hipótesis: "Si el servidor primario de pg-erp se apaga de forma abrupta durante una carga
           de 500 TPS, la réplica síncrona pg2 será promovida y las escrituras se
           restablecerán a través de HAProxy en menos de 60 s, sin pérdida de transacciones
           confirmadas y sin que en ningún momento haya dos nodos respondiendo 200 en /primary."

Variables medidas: tiempo hasta la promoción, tiempo hasta la primera escritura correcta del
           cliente de prueba, transacciones confirmadas perdidas, nodos con rol primario a lo
           largo del tiempo, errores de la aplicación.
Criterio de éxito: todas las condiciones de la hipótesis se cumplen.
Criterio de parada: si a los 5 min no hay primario, ejecutar el procedimiento de recuperación
           manual RB-HA-03.
```

### 2.3 Matriz de escenarios

| Escenario | PostgreSQL (Patroni) | Oracle (Data Guard / RAC) | Resultado esperado |
|---|---|---|---|
| Switchover planificado | `patronictl switchover` | `DGMGRL SWITCHOVER`; `srvctl relocate service` | Interrupción de segundos, RPO 0 |
| Caída abrupta del servidor primario | Apagado de la VM / `kill -9` de Patroni y PostgreSQL | `SHUTDOWN ABORT` / apagado del host primario | Failover automático (Patroni / FSFO) |
| Caída de una instancia RAC | — | `kill -9` de un proceso de fondo crítico / apagado de un nodo | Servicios reubicados; recuperación del thread; sesiones con FAN/AC |
| Aislamiento de red del primario | Reglas de cortafuegos | Corte de la red pública/privada del primario | Primario aislado se degrada/detiene; promoción en el lado con quórum |
| Corte del interconnect RAC | — | Desconexión de la red privada de un nodo | Expulsión del nodo minoritario |
| Pérdida de la réplica síncrona | Detener pg2 | Detener la standby SYNC | Escrituras continúan (no estricto) o se bloquean (estricto/Max Protection) según diseño |
| Pérdida del árbitro | Detener la mayoría de etcd | Detener el observer | Patroni: primario degradado (salvo failsafe); FSFO: sin failover automático, configuración sigue |
| Pérdida de un componente de enrutamiento | Detener un HAProxy / PgBouncer | Detener un SCAN listener / nodo | Continuidad vía redundancia (VIP, otros listeners) |
| Agente de HA colgado | `kill -STOP` de Patroni | — | Watchdog reinicia el nodo |
| Retraso alto de la réplica | Carga intensa + réplica limitada | Lag por encima de `FastStartFailoverLagLimit` | Sin failover automático (protección de RPO) |
| Reincorporación del antiguo primario | Arranque del nodo antiguo | Arranque de la antigua primaria | `pg_rewind` / reinstate automáticos |
| Failback | Switchover al nodo original | Switchover a la primaria original | Retorno sin pérdida |

### 2.4 Métricas

| Métrica | Cómo se obtiene |
|---|---|
| **Tiempo hasta la detección** | Logs de Patroni/Broker/Clusterware |
| **Tiempo hasta la promoción** | Historial (`patronictl history`, alert log, log del observer) |
| **Tiempo hasta la primera escritura correcta** | Cliente de prueba (S50D4) |
| **Interrupción vista por la aplicación** | Errores y latencias de la aplicación, métricas del pool |
| **RPO** | Transacciones confirmadas por el cliente de prueba que no existen tras el failover |
| **Unicidad del primario** | Muestreo del rol de cada nodo durante la prueba (nunca dos primarios) |
| **Tiempo de reincorporación** | Desde el regreso del nodo hasta que vuelve a ser réplica sincronizada |
| **Recuperación completa de la redundancia** | Réplica síncrona disponible, backups funcionando |

---

## 3. Arquitectura: herramientas para las pruebas

### 3.1 Instrumentación

| Herramienta | Uso |
|---|---|
| **Cliente de prueba de escritura** | Inserta una marca por intervalo a través de la ruta real de la aplicación (pooler → balanceador → base de datos) y registra éxitos y fallos |
| **Generador de carga** | `pgbench` (PostgreSQL), Swingbench/HammerDB (Oracle) o la carga de prueba de la aplicación |
| **Muestreo de roles** | Script que consulta cada pocos segundos el rol de cada nodo (`pg_is_in_recovery()`, API de Patroni, `V$DATABASE.DATABASE_ROLE`) |
| **Recolección de logs** | Centralizada, con horas sincronizadas (NTP) |
| **Inyección de fallos** | Apagado de VMs (API del hipervisor/nube), cortafuegos (`iptables`/`nft`), `kill`, desconexión de interfaces, herramientas de caos |

### 3.2 Entornos

| Entorno | Pruebas |
|---|---|
| **Preproducción idéntica** | Todos los escenarios, incluidos los destructivos |
| **Producción** | Switchovers planificados, reubicaciones de servicios; fallos provocados solo con madurez, aprobación y ventanas |
| **Entorno de caos** dedicado | Experimentación continua |

La preproducción debe reproducir la **topología real** (número de nodos, DCS, observer, red, balanceadores, aplicación) para que los resultados sean válidos.

### 3.3 Seguridad de las pruebas

| Medida | Motivo |
|---|---|
| **Aprobación** y **ventana** acordadas | Impacto controlado |
| **Comunicación** previa a los equipos y usuarios afectados | Evitar falsas alarmas y escaladas |
| **Criterios de parada** y procedimiento de **vuelta atrás** | Limitar el daño si algo no sale como se esperaba |
| **Backups recientes verificados** antes de la prueba | Red de seguridad |
| **Radio de impacto limitado** | Un clúster cada vez; no probar a la vez sistemas dependientes |
| **Observadores** dedicados a cronometrar y registrar | Calidad de los datos de la prueba |

---

## 4. Funcionamiento interno: ejecución de una prueba

### 4.1 Procedimiento tipo

```text
ANTES
 1. Confirmar estado sano: clúster sin retraso, réplicas sincronizadas, árbitro presente,
    backups recientes, sin alarmas abiertas.
 2. Iniciar instrumentación: cliente de prueba, muestreo de roles, carga (si aplica).
 3. Registrar hora de inicio (T0).

DURANTE
 4. Inyectar el fallo (o ejecutar el switchover) en T1.
 5. Observar sin intervenir (salvo criterio de parada).
 6. Registrar hitos: detección, promoción, primera escritura correcta, normalización.

DESPUÉS
 7. Verificar: un solo primario, nueva topología, réplicas siguiendo al nuevo primario,
    servicios/endpoint correctos, datos (RPO).
 8. Restaurar el componente fallido y verificar su reincorporación.
 9. (Opcional) failback.
10. Detener instrumentación, recopilar logs y métricas.
11. Analizar frente a la hipótesis; registrar hallazgos y acciones.
```

### 4.2 Verificación del RPO con el cliente de prueba

1. El cliente registra en un archivo local cada marca que la base de datos **confirmó**.
2. Tras el failover, se consultan en el nuevo primario las marcas presentes.
3. Las marcas confirmadas al cliente y ausentes en la base de datos son **transacciones perdidas**.
4. Con replicación síncrona, el resultado esperado es **cero**; con asíncrona, se mide la pérdida real (y se compara con el retraso supervisado antes del fallo).

### 4.3 Verificación de la unicidad del primario

Un muestreo continuo (por ejemplo, cada segundo) del rol de todos los nodos permite demostrar que **en ningún instante** hubo dos nodos aceptando escrituras con rol de primario. Es la evidencia principal de que la prevención del split-brain funciona (S46D5).

---

## 5. Conceptos técnicos importantes

### 5.1 Comportamientos que suelen descubrirse

| Descubrimiento | Causa habitual |
|---|---|
| Failover más lento de lo esperado | `ttl`/umbrales mayores que los documentados; réplica con retraso de aplicación; chequeos del balanceador lentos |
| La aplicación no se recupera sola | Pool sin validación de conexiones; sin reintentos; DNS en caché |
| Conexiones persistentes al antiguo primario | Balanceador sin cierre de sesiones; pooler sin `RECONNECT` |
| Escrituras bloqueadas al perder la réplica síncrona | Modo estricto o una sola réplica candidata (puede ser lo deseado, pero debe saberse) |
| Failover que no ocurre | Réplica por encima del límite de retraso; observer en el mismo sitio que la primaria; quórum perdido |
| Reincorporación fallida | Falta de checksums/`wal_log_hints`; Flashback Database desactivado |
| Alertas que no saltan o saltan a destiempo | Monitorización basada en nombres de host y no en roles |
| Trabajos programados ejecutándose en el nodo equivocado | Trabajos ligados al host en lugar de al rol |

### 5.2 Pruebas en RAC

| Prueba | Expectativa |
|---|---|
| Caída de una instancia (`kill -9` de PMON o `shutdown abort` de la instancia) | Servicios reubicados en sus instancias disponibles; recuperación del thread por una superviviente; sesiones con AC continúan |
| Caída de un nodo completo | Igual, más migración de la VIP del nodo |
| Corte del interconnect de un nodo | Expulsión del nodo; el resto continúa |
| Drenaje de servicios para mantenimiento | Sin errores en la aplicación (FAN + pools + `drain_timeout`) |
| Pérdida de un disco/failure group de ASM | La base de datos continúa con redundancia normal/alta; resincronización al volver |

### 5.3 Pruebas en Data Guard

| Prueba | Expectativa |
|---|---|
| Switchover con el Broker | Roles intercambiados, servicios por rol, sin pérdida |
| FSFO ante `SHUTDOWN ABORT` de la primaria | Failover tras el umbral; reinstate automático al volver |
| Aislamiento de la primaria | La primaria se detiene (`FastStartFailoverPmyShutdown`); la standby se promueve |
| Observer caído | Sin failover automático; aviso en el Broker; observer de respaldo asume |
| Standby síncrona caída en Maximum Availability | La primaria continúa; `PROTECTION_LEVEL` degradado; resincronización al volver |

### 5.4 Pruebas en PostgreSQL con Patroni

| Prueba | Expectativa |
|---|---|
| `patronictl switchover` con PgBouncer en pausa | Pausa breve sin errores |
| Apagado abrupto del primario | Promoción del candidato en ~`ttl` + ciclo; HAProxy redirige |
| Aislamiento del primario | Degradación del primario aislado antes de la promoción |
| `kill -STOP` de Patroni en el primario | Reinicio por watchdog antes de la expiración del liderazgo |
| Pérdida de la mayoría de etcd | Primario degradado (o mantenido con `failsafe_mode` si todos los miembros se ven) |
| Retorno del antiguo primario | `pg_rewind` y reincorporación |

---

## 6. Ejemplos ilustrativos

### 6.1 Muestreo de roles (PostgreSQL)

```bash
#!/usr/bin/env bash
# Registra cada segundo qué nodos responden 200 en /primary
while true; do
  ts=$(date -u +%H:%M:%S.%3N)
  prim=""
  for n in pg1 pg2 pg3; do
    code=$(curl -s -o /dev/null -m 1 -w '%{http_code}' http://$n:8008/primary)
    [[ "$code" == "200" ]] && prim="$prim $n"
  done
  echo "$ts primarios:${prim:- NINGUNO}"
  sleep 1
done | tee /tmp/roles_prueba.log
```

```text
14:02:41.003 primarios: pg1
14:02:42.006 primarios: pg1
14:02:43.010 primarios: NINGUNO       ← fallo inyectado en pg1 a las 14:02:42.5
...
14:03:16.442 primarios: NINGUNO
14:03:17.446 primarios: pg2           ← promoción completada
```

**Qué representa:** evidencia de la interrupción del rol de primario (≈ 34 s) y de que nunca hubo dos primarios.

### 6.2 Inyección de fallos

```bash
# Apagado abrupto (simulación de caída de servidor) en un entorno de pruebas
sudo systemctl kill --signal=SIGKILL patroni     # mata Patroni (y, por la cadena, el control de PostgreSQL)
sudo pkill -9 -f "postgres: "                    # mata los procesos de PostgreSQL

# Aislamiento de red del primario (bloquear todo salvo la administración)
sudo nft add rule inet filter input ip saddr != 10.0.9.0/24 drop
sudo nft add rule inet filter output ip daddr != 10.0.9.0/24 drop

# Agente colgado
sudo pkill -STOP -f patroni
```

**Qué representa:** formas habituales de inducir fallos en pruebas; cada una ejercita un mecanismo distinto (detección por expiración, degradación por aislamiento, watchdog). Deben ejecutarse solo en entornos y ventanas aprobados, con su procedimiento de reversión (por ejemplo, eliminar las reglas o reanudar el proceso).

### 6.3 Prueba de FSFO (Oracle) con cliente de prueba

```text
1. DGMGRL> SHOW FAST_START FAILOVER;                    -- Ready, observer presente
2. Cliente de prueba: INSERT de una marca por segundo vía servicio 'erp_rw' (descriptor con ambos sitios).
3. T1: en la primaria → SHUTDOWN ABORT
4. Observar el log del observer y el cliente.
5. Tras el failover: SELECT MAX(ts) FROM dba.latido_failover;  -- en la nueva primaria
   Comparar con la última marca confirmada en el registro del cliente.
6. STARTUP MOUNT en la antigua primaria → verificar REINSTATE automático.
7. DGMGRL> SHOW CONFIGURATION;   -- SUCCESS, roles intercambiados
```

```text
Resultados:
  SHUTDOWN ABORT                    10:14:02
  Failover iniciado (observer)      10:14:33   (umbral 30 s)
  Nueva primaria abierta            10:14:41
  Primera escritura correcta        10:14:44   → interrupción 42 s
  Marcas confirmadas y ausentes     0          → RPO 0 (Max Availability, FASTSYNC)
  Reinstate completado              10:31:20
```

**Qué representa:** la ejecución y medición de un escenario de failover automático en Oracle, con verificación del RPO.

### 6.4 Prueba de caída de instancia RAC

```bash
# En racnode1 (entorno de pruebas): simular la caída de la instancia ORCL1
ps -ef | grep ora_pmon_ORCL1
sudo kill -9 <pid_pmon>
```

```bash
# Desde otro nodo: servicios y estado
srvctl status service -db ORCL
srvctl status database -db ORCL
```

```text
Service contab is running on instance(s) ORCL2
Instance ORCL1 is not running on node racnode1
Instance ORCL2 is running on node racnode2
```

**Qué representa:** el servicio `contab` (preferida ORCL1, disponible ORCL2) se reubicó; Clusterware reiniciará ORCL1 según su política. Se mide el impacto en la aplicación (errores, sesiones repetidas con Application Continuity) y el tiempo de recuperación del thread en el alert log de ORCL2.

### 6.5 Informe de una jornada de pruebas (*game day*)

```text
Game day HA — 2026-12-12 (preproducción)
Escenario                            Hipótesis cumplida  Interrupción  RPO  Hallazgos
-----------------------------------  ------------------  ------------  ---  ----------------------------------
PG: switchover con PgBouncer PAUSE   Sí                  3 s (pausa)   0    —
PG: apagado abrupto del primario     Sí                  34 s          0    —
PG: aislamiento del primario         Sí                  38 s          0    —
PG: kill -STOP de Patroni            NO                  —             —    H1: watchdog no configurado en pg3
ORA: switchover Broker               Sí                  21 s          0    —
ORA: FSFO SHUTDOWN ABORT             Sí                  42 s          0    —
ORA: caída instancia RAC             Parcial             0 s / 8 s     0    H2: módulo de informes sin AC, errores 8 s
Acciones: H1 → activar watchdog 'required' en todos los nodos (DBA, 2026-12-19, repetir prueba).
          H2 → habilitar AC en el pool del módulo de informes (Equipo App, 2027-01-15).
```

**Qué representa:** un resumen orientado a decisiones: qué funciona, qué no y qué se hará al respecto, con repetición programada de las pruebas fallidas.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Switchover planificado | `patronictl switchover` | `DGMGRL SWITCHOVER`; `srvctl relocate service` (RAC) |
| Failover automático a probar | Patroni (DCS) | FSFO (observer); reubicación de servicios (RAC) |
| Fallo de "nodo" en clúster activo | No aplica (un primario) | Caída de instancia/nodo RAC |
| Verificación de unicidad del primario | API de Patroni / `pg_is_in_recovery()` | `V$DATABASE.DATABASE_ROLE`, estado del Broker |
| Reincorporación | `pg_rewind` | Reinstate (Flashback) |
| Continuidad de la aplicación | Reintentos de la aplicación, PgBouncer | FAN, Application Continuity, Transaction Guard |

---

## 8. Enfoque profesional DBA

- **Probar todos los escenarios** de la matriz, no solo el switchover.
- **Formular hipótesis medibles** y criterios de éxito y de parada antes de cada prueba.
- **Instrumentar** con clientes de prueba, muestreo de roles y logs con horas sincronizadas.
- **Medir RTO y RPO** reales y verificar la **unicidad del primario**.
- **Incluir la aplicación** en las pruebas: su comportamiento es parte del resultado.
- **Empezar en preproducción** idéntica y llevar a producción solo pruebas maduras y aprobadas.
- **Registrar hallazgos**, corregirlos y **repetir** las pruebas fallidas.
- **Programar *game days*** periódicos con todos los equipos implicados.

---

## 9. Consideraciones técnicas

- **Una preproducción distinta de producción** invalida parte de los resultados.
- **Los fallos inyectados** pueden tener efectos inesperados: criterios de parada y vuelta atrás siempre.
- **Los relojes desincronizados** falsean las mediciones.
- **Las pruebas en producción** requieren madurez, aprobación y comunicación.
- **Los resultados caducan** con los cambios de versión, configuración o topología.
- **Algunas pruebas** (watchdog, aislamiento) pueden reiniciar servidores: planificar en consecuencia.

---

## 10. Resumen conceptual

- Las **pruebas de failover** verifican que los mecanismos de HA reaccionan como están diseñados ante fallos y transiciones planificadas.
- Se diseñan como **experimentos** con hipótesis, métricas, criterios de éxito y de parada.
- **Matriz de escenarios**: switchover, caída abrupta, aislamiento de red, pérdida de réplica síncrona, pérdida del árbitro, fallo del enrutamiento, agente colgado, retraso alto, caída de instancia RAC, reincorporación y failback.
- **Métricas**: detección, promoción, primera escritura correcta, interrupción para la aplicación, **RPO** (cliente de prueba) y **unicidad del primario**.
- Se ejecutan con **instrumentación**, en entornos adecuados, con medidas de **seguridad**, y sus hallazgos se gestionan hasta su cierre.
- Incluyen a las **aplicaciones**, cuyo comportamiento determina la interrupción real.

---

## 11. Referencias y documentación

- [Patroni — patronictl (switchover, failover)](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [Patroni — Watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [Oracle Data Guard Broker — Switchover, Failover, Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Real Application Clusters Administration and Deployment Guide — High Availability](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Application Continuity](https://www.oracle.com/database/technologies/high-availability/app-continuity.html)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
