# Semana 67 · Día 3 — Arquitectura avanzada y sistemas distribuidos: Disponibilidad

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Disponibilidad de sistemas de bases de datos: métricas (SLI/SLO/SLA, nueves, MTBF/MTTR), cálculo de disponibilidad compuesta, teoremas CAP y PACELC, dominios de fallo, redundancia, quórum y diseño de arquitecturas altamente disponibles
> **Tecnologías:** PostgreSQL con Patroni/operadores, Oracle RAC y Data Guard (FSFO), servicios gestionados (RDS/Aurora, Azure, OCI) como ejemplos; principios independientes de la versión.

---

## 1. Introducción

### 1.1 Definición

La **disponibilidad** es la proporción del tiempo durante la cual un sistema **presta su servicio correctamente** a los usuarios: acepta conexiones, responde a consultas y transacciones con la latencia esperada y devuelve resultados correctos. Se expresa como porcentaje sobre un periodo (`disponibilidad = tiempo disponible / tiempo total`) y se diseña mediante **redundancia**, **detección y recuperación rápida de fallos** y **eliminación de puntos únicos de fallo**.

### 1.2 Propósito

- **Cumplir** los compromisos de servicio con el negocio y los clientes (SLA).
- **Cuantificar** el riesgo y priorizar inversiones (cuántos "nueves" se necesitan y cuánto cuestan).
- **Diseñar** arquitecturas coherentes con los objetivos (no sobredimensionar ni quedarse corto).
- **Razonar** sobre los compromisos con la consistencia (día 2) y la latencia.

### 1.3 Importancia y contexto

La Etapa IV construyó la alta disponibilidad con herramientas concretas (Patroni, Data Guard, RAC, failover automatizado, DR). Esta lección da el **marco cuantitativo y teórico** para diseñarla: cómo medirla, cómo calcularla para arquitecturas compuestas, qué límites impone la teoría (CAP/PACELC) y cómo se relaciona con RPO/RTO (S51D1). Es la base del diseño de arquitecturas distribuidas de la semana.

---

## 2. Fundamentos y conceptos

### 2.1 Indicadores, objetivos y acuerdos

| Término | Definición | Ejemplo |
|---|---|---|
| **SLI** (*Service Level Indicator*) | Medida de un aspecto del servicio | % de transacciones correctas con latencia < 200 ms; % de minutos con el primario aceptando escrituras |
| **SLO** (*Service Level Objective*) | Objetivo interno para un SLI | 99,95 % mensual |
| **SLA** (*Service Level Agreement*) | Compromiso contractual (con consecuencias) | 99,9 % mensual con penalizaciones; normalmente menos exigente que el SLO |
| **Presupuesto de errores** (*error budget*) | 1 − SLO: indisponibilidad tolerable en el periodo | 0,05 % ≈ 21,9 min/mes |

El SLI debe reflejar la **experiencia del usuario** (consultas correctas y a tiempo), no solo si el proceso está arrancado.

### 2.2 Los "nueves"

| Disponibilidad | Indisponibilidad anual | Mensual (30 días) | Semanal |
|---|---|---|---|
| 99 % | 3,65 días | 7,2 h | 1,68 h |
| 99,9 % | 8,76 h | 43,2 min | 10,1 min |
| 99,95 % | 4,38 h | 21,6 min | 5 min |
| 99,99 % | 52,6 min | 4,32 min | 1 min |
| 99,999 % | 5,26 min | 25,9 s | 6 s |

Cada nueve adicional multiplica aproximadamente por diez la exigencia y, en general, el coste y la complejidad.

### 2.3 MTBF, MTTR y disponibilidad

```text
 Disponibilidad = MTBF / (MTBF + MTTR)

 MTBF (Mean Time Between Failures): tiempo medio entre fallos
 MTTR (Mean Time To Recover/Repair): tiempo medio de recuperación
   = detección (MTTD) + diagnóstico + decisión + recuperación + verificación
```

Dos formas de aumentar la disponibilidad: **fallar menos** (MTBF: calidad, redundancia, mantenimiento) o **recuperarse antes** (MTTR: detección automática, failover automatizado, runbooks, S52D4). En bases de datos, reducir el MTTR (failover en segundos en lugar de restaurar en horas) suele ser lo más eficaz.

### 2.4 Disponibilidad compuesta

| Configuración | Fórmula | Ejemplo |
|---|---|---|
| **En serie** (todos los componentes necesarios) | A = A₁ × A₂ × ... × Aₙ | Aplicación (99,95 %) × pooler (99,95 %) × base de datos (99,95 %) ≈ **99,85 %** |
| **En paralelo** (basta uno de N redundantes, fallos independientes) | A = 1 − (1 − A₁) × (1 − A₂) × ... | Dos nodos de base de datos de 99,5 % con failover perfecto: 1 − 0,005² = **99,9975 %** |

Matices:

- La redundancia solo ayuda si los fallos son **independientes** (distinta zona, alimentación, red, versión de software en algunos casos) y si el **failover funciona** (y es rápido).
- Los componentes de **coordinación** (DCS, balanceador, DNS, red) entran en serie: un balanceador único anula la redundancia de los nodos.
- Los errores **humanos**, de **software** (un error que afecta a todas las réplicas) y de **datos** (borrado replicado) no se corrigen con redundancia: necesitan backups, PITR y procesos (S51).

### 2.5 Indisponibilidad planificada y no planificada

| Tipo | Causas | Medidas |
|---|---|---|
| **No planificada** | Fallos de hardware, software, red, zona; errores humanos; ataques | Redundancia, failover automático, DR, pruebas |
| **Planificada** | Parches, actualizaciones de versión, cambios de esquema, mantenimiento | Actualizaciones *rolling* con switchover (S56D3), Blue/Green (S61D4), migraciones en línea (S55D4, S64D3), ventanas acordadas |

Los SLO suelen contar ambas (lo que percibe el usuario), aunque algunos SLA excluyen el mantenimiento anunciado.

---

## 3. Arquitectura

### 3.1 Teorema CAP

Ante una **partición de red** (P), un sistema distribuido debe elegir entre:

| Elección | Comportamiento durante la partición | Ejemplos |
|---|---|---|
| **Consistencia (CP)** | Rechaza operaciones en la parte que no puede garantizar la consistencia (la minoría sin quórum) | Patroni + etcd (la minoría no tiene primario), bases de datos con consenso, Data Guard en Maximum Protection |
| **Disponibilidad (AP)** | Todos los nodos siguen respondiendo, aceptando divergencias que se resolverán después | Sistemas sin líder (Cassandra), multilíder con resolución de conflictos |

Precisiones habituales:

- CAP solo trata la situación **durante una partición**; sin partición se pueden tener ambas.
- "Consistencia" en CAP significa **linealizabilidad**, y "disponibilidad" que **todo nodo no caído responda**: definiciones más estrictas que el uso cotidiano.
- Los sistemas reales eligen de forma matizada y configurable (por operación, por tabla).

### 3.2 PACELC

**PACELC** amplía CAP: si hay **P**artición, elegir entre **A**vailability y **C**onsistency; **E**lse (sin partición), elegir entre **L**atency y **C**onsistency.

| Sistema / configuración | Con partición | Sin partición |
|---|---|---|
| PostgreSQL con réplica síncrona y failover con quórum | PC (la minoría no escribe) | EC (cada commit espera a la réplica: más latencia) |
| PostgreSQL con réplica asíncrona | PA/PC según la política de failover (promover con pérdida de datos o no) | EL (commit rápido, lecturas en réplicas eventuales) |
| Data Guard Maximum Availability | Degradación a asíncrono si la standby no responde (prioriza disponibilidad) | EC (SYNC) |
| Data Guard Maximum Protection | PC (el primario se detiene) | EC |
| Spanner / CockroachDB | PC | EC (latencia de consenso) |
| Sistemas sin líder (DynamoDB por defecto, Cassandra) | PA | EL (configurable por operación) |

PACELC refleja mejor la decisión cotidiana del DBA: **latencia frente a consistencia/durabilidad** en funcionamiento normal (S66D1, S67D2).

### 3.3 Dominios de fallo

| Dominio | Ejemplo de fallo | Redundancia necesaria |
|---|---|---|
| Proceso | Caída de PostgreSQL/instancia | Reinicio automático (supervisor), failover |
| Nodo/servidor | Hardware, SO | Otro nodo |
| Rack / chasis | Alimentación, conmutador | Nodos en racks distintos (fault domains en OCI) |
| Zona de disponibilidad / CPD | Energía, refrigeración, red del CPD | Nodos en otra zona (Multi-AZ) |
| Región | Desastre, fallo regional del proveedor | Réplica/DR en otra región (S50D5, S51) |
| Proveedor | Incidente global, contrato | Multinube / estrategia de salida (S62D3) |
| Software / datos | Error del motor, borrado, corrupción lógica | Backups, PITR, versiones escalonadas, retardos de aplicación (standby con retraso) |
| Humano / proceso | Cambio erróneo | Revisión, automatización, PITR, Blue/Green |

### 3.4 Patrones de redundancia para bases de datos

| Patrón | Funcionamiento | Ejemplos |
|---|---|---|
| **Activo–pasivo** (*hot standby*) | Un primario; standby lista para promover | Patroni, Data Guard, Multi-AZ, Flexible Server HA |
| **Activo–pasivo con lecturas** | Standby legible | Réplicas en espera activa, Active Data Guard, Aurora Replicas |
| **Activo–activo con almacenamiento compartido** | Varias instancias sobre los mismos datos | Oracle RAC |
| **Activo–activo multilíder** | Escrituras en varios sitios con resolución de conflictos | GoldenGate activo-activo, replicación bidireccional |
| **Consenso por partición** | Cada partición con réplicas y líder elegido | SQL distribuido |
| **Componentes auxiliares redundantes** | Balanceadores, poolers, DCS, DNS, red | HAProxy ×2 + VIP, PgBouncer ×N, etcd ×3, endpoints gestionados |

---

## 4. Funcionamiento interno

### 4.1 Anatomía del tiempo de indisponibilidad en un failover

```text
 Fallo del primario
   │ detección (TTL del DCS / FastStartFailoverThreshold / comprobaciones de salud)    10–30 s
   │ decisión y promoción (elección, promoción de la standby)                          segundos
   │ redirección (actualización de etiquetas/Endpoints, VIP, DNS, HAProxy, servicios)   segundos–minutos (TTL de DNS)
   │ reconexión de los clientes (reintentos, pools, controladores)                      segundos–minutos
   ▼ servicio restablecido (para el usuario)
```

El tiempo que percibe el usuario incluye la **reconexión de las aplicaciones**: clientes sin reintentos, pools que no detectan conexiones muertas o DNS cacheados pueden convertir un failover de 15 segundos en minutos de errores (S50D4, S52D3).

### 4.2 Quórum y split-brain

- La disponibilidad automática exige **decidir** quién es el primario cuando hay fallos; sin quórum, dos nodos aislados podrían promoverse a la vez (**split-brain**, S46D5).
- Con **quórum** (mayoría de votantes: nodos de consenso, observer, discos de votación), la parte minoritaria **pierde disponibilidad** para preservar la consistencia (elección CP).
- Un **testigo** (observer de FSFO, tercer nodo de etcd, tercer sitio) es necesario para decidir entre dos sitios: sin él, una partición entre dos centros obliga a elegir entre parar o arriesgar el split-brain.

### 4.3 Degradación controlada

| Técnica | Ejemplo |
|---|---|
| **Modo solo lectura** | Si el primario no está disponible, servir lecturas desde réplicas y desactivar funciones de escritura |
| **Colas de escritura** | Aceptar peticiones y procesarlas cuando vuelva la base de datos (cuando la semántica lo permita) |
| **Funciones no esenciales desactivadas** | Informes pesados desactivados durante incidentes |
| **Disyuntores** (*circuit breakers*) | La aplicación deja de llamar a un componente que falla y responde de forma degradada |
| **Límites y prioridades** | Proteger las transacciones críticas frente a cargas secundarias (Resource Manager, pools separados) |

### 4.4 Disponibilidad y latencia: los percentiles

Un servicio que responde, pero en 30 segundos, está **indisponible** para el usuario. Los SLI de disponibilidad suelen combinarse con latencia ("% de peticiones correctas en menos de X ms"). Problemas como bloqueos, saturación de conexiones o vacuum atrasado son fallos de disponibilidad aunque la base de datos esté "arriba".

---

## 5. Conceptos técnicos importantes

### 5.1 Del objetivo a la arquitectura

| SLO mensual | Indisponibilidad tolerable | Arquitectura de base de datos orientativa |
|---|---|---|
| 99 % | ~7 h | Instancia única con backups y restauración probada |
| 99,9 % | ~43 min | Primario + standby con failover (manual o automático), en otra zona |
| 99,95 % | ~22 min | Failover **automático** probado, componentes auxiliares redundantes, mantenimiento *rolling* |
| 99,99 % | ~4 min | Failover automático rápido (< 1 min), clientes con reintentos, sin puntos únicos, cambios sin parada, observabilidad y respuesta 24×7 |
| 99,999 % | ~26 s | Arquitecturas activas en varios sitios (RAC + Data Guard, consenso multizona), aplicaciones diseñadas para tolerar fallos, procesos maduros: muy costoso |

El objetivo debe derivarse del **impacto en el negocio** (coste de la indisponibilidad) y del **resto de la cadena**: una base de datos de 99,99 % detrás de una aplicación de 99,9 % no cambia la experiencia del usuario.

### 5.2 Relación con RPO/RTO

| Concepto | Pregunta |
|---|---|
| **Disponibilidad / SLO** | ¿Qué proporción del tiempo está el servicio operativo? |
| **RTO** | ¿Cuánto se tarda en recuperar el servicio tras un incidente concreto? (contribuye al MTTR) |
| **RPO** | ¿Cuántos datos se pueden perder? (consistencia/durabilidad, día 2) |

Un failover asíncrono mejora la disponibilidad (RTO bajo) a costa de un posible RPO > 0; uno síncrono con quórum protege el RPO pero puede reducir la disponibilidad (si no hay réplica disponible, se detienen los commits, según configuración).

### 5.3 Medición de la disponibilidad

| Método | Descripción |
|---|---|
| Sondas sintéticas | Transacción de prueba periódica desde fuera (blackbox_exporter, S60D2), a través del mismo camino que las aplicaciones |
| Métricas de la aplicación | % de peticiones correctas y latencia (RED) |
| Eventos de la plataforma | Failovers, reinicios, mantenimiento |
| Registro de incidentes | Inicio, fin, impacto (S52D5) |

El **presupuesto de errores** consumido orienta las decisiones: si se agota, se priorizan las mejoras de fiabilidad sobre los cambios.

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Medir la disponibilidad como "proceso arrancado" | Incidentes reales no contabilizados |
| Redundancia en la misma zona/rack | Fallos correlacionados |
| Componentes auxiliares únicos (un HAProxy, un etcd) | Punto único de fallo |
| Failover nunca probado | Falla cuando se necesita |
| Clientes sin reintentos ni detección de conexiones muertas | Indisponibilidad prolongada tras failovers correctos |
| Ignorar el mantenimiento planificado | Paradas frecuentes que consumen el presupuesto de errores |
| Perseguir más nueves sin análisis de coste | Complejidad y gasto injustificados |

---

## 6. Ejemplos ilustrativos

### 6.1 Cálculo de disponibilidad de una arquitectura

```text
 Cadena de una petición de la aplicación de pedidos:
   Balanceador gestionado de la nube ........ 99,99 %
   Aplicación (3 réplicas en 3 zonas)        cada réplica 99,5 % → 1 − 0,005³ ≈ 99,99999 %
   PgBouncer (2 instancias tras Service)      cada una 99,9 %   → 1 − 0,001² = 99,9999 %
   Base de datos (primario + standby síncrona con failover automático):
       disponibilidad de cada nodo 99,9 %; redundancia teórica 1 − 0,001² = 99,9999 %
       pero el failover tarda ~45 s y ocurren ~6 failovers/año → ~4,5 min/año de indisponibilidad
       + mantenimiento rolling: ~4 switchovers/año × 10 s ≈ 0,7 min/año
       ≈ 99,999 % (≈ 5,2 min/año)
   DCS etcd (3 nodos en 3 zonas, quórum) ..... ≈ 99,999 %

 Total en serie ≈ 0,9999 × 0,9999999 × 0,999999 × 0,99999 × 0,99999 ≈ 99,988 %  (~64 min/año)
 → el componente dominante es el balanceador gestionado: mejorar la base de datos no cambiaría el total.
```

**Qué representa:** un cálculo aproximado que identifica el **eslabón más débil** y cuantifica el efecto de los failovers y del mantenimiento planificado: la redundancia teórica de los nodos de base de datos es mucho mayor que su disponibilidad real, limitada por el tiempo de failover. Las cifras son ilustrativas.

### 6.2 Definición de SLI y SLO para una base de datos

```yaml
# Especificación de SLO (formato conceptual, por ejemplo para una herramienta de SLO sobre Prometheus)
servicio: bd-pedidos
slos:
  - nombre: transacciones-correctas
    descripcion: "Transacción de sonda (INSERT + SELECT) correcta en menos de 500 ms"
    sli:
      eventos_buenos: sum(rate(sonda_bd_exito_total{bd="pedidos", latencia_ok="true"}[5m]))
      eventos_totales: sum(rate(sonda_bd_total{bd="pedidos"}[5m]))
    objetivo: 99.95
    ventana: 30d
    alertas:
      - tasa_consumo_rapida: { factor: 14.4, ventana: 1h }     # agota el 2 % del presupuesto en 1 h
      - tasa_consumo_lenta:  { factor: 6,    ventana: 6h }
```

**Qué representa:** un SLI basado en la experiencia (transacción real, correcta y rápida a través del camino de las aplicaciones), un SLO del 99,95 % mensual y alertas por **tasa de consumo del presupuesto de errores** (patrón de Google SRE), en lugar de alertar por cada fallo aislado. Los nombres de métricas son ilustrativos.

### 6.3 Elección CP frente a AP en un clúster Patroni con dos centros

```text
 Despliegue A — 2 nodos PostgreSQL (CPD1, CPD2) + etcd 3 nodos (CPD1, CPD2, CPD3-testigo)
   Partición CPD1 | CPD2 + CPD3 → la mayoría (CPD2+CPD3) elige primario en CPD2;
   CPD1 (minoría) degrada su primario: sin split-brain (CP).

 Despliegue B — 2 nodos PostgreSQL + etcd 2 nodos (CPD1, CPD2), sin testigo
   Partición CPD1 | CPD2 → ninguna parte tiene quórum: ningún primario (sin disponibilidad de escritura),
   o, si se configura un failover "a la fuerza", riesgo de dos primarios.

 Patroni failsafe_mode (3.0+): si el DCS no está disponible pero el primario ve a todos los miembros,
   mantiene el liderazgo (mejora la disponibilidad ante caídas del DCS sin arriesgar split-brain).
```

**Qué representa:** CAP en la práctica: el **tercer sitio testigo** permite mantener la disponibilidad ante la pérdida de un centro sin sacrificar la consistencia; sin él, hay que elegir entre parar o arriesgar el split-brain.

### 6.4 Modo de degradación a solo lectura (aplicación)

```python
from psycopg import OperationalError

def crear_pedido(pedido, pool_rw, pool_ro):
    try:
        with pool_rw.connection(timeout=2) as conn:
            return guardar(conn, pedido)
    except OperationalError:
        # Primario no disponible (failover en curso): encolar y responder de forma degradada
        encolar_para_reintento(pedido)
        return {"estado": "aceptado_pendiente", "mensaje": "Su pedido se procesará en breve"}

def consultar_catalogo(pool_ro, pool_rw):
    try:
        with pool_ro.connection(timeout=1) as conn:            # réplicas (consistencia eventual aceptable)
            return listar_productos(conn)
    except OperationalError:
        with pool_rw.connection(timeout=2) as conn:
            return listar_productos(conn)
```

**Qué representa:** la disponibilidad percibida mejora si la aplicación **degrada** de forma controlada (acepta y encola escrituras, sirve lecturas de réplicas) durante el failover, en lugar de devolver errores; requiere idempotencia en el procesamiento posterior (S66D1).

---

## 7. Disponibilidad en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| HA en un sitio | Primario + standby con Patroni/operador (activo-pasivo) | **RAC** (activo-activo, almacenamiento compartido) + Data Guard |
| Failover automático | Patroni (DCS con quórum), operadores, servicios gestionados | **Fast-Start Failover** (observer), Clusterware para instancias RAC |
| Testigo / quórum | etcd en tercer sitio | Observer en tercer sitio; discos de votación |
| Mantenimiento sin parada | Rolling + switchover; Blue/Green; replicación lógica para versiones mayores | Rolling en RAC, Data Guard rolling upgrades, Edition-Based Redefinition |
| Continuidad de la aplicación | Reintentos en la aplicación, controladores | **Application Continuity / Transparent Application Continuity**, FAN |
| Degradación | Réplicas en espera activa | Active Data Guard (licencia) |

---

## 8. Enfoque profesional DBA

- **Definir SLI orientados al usuario** y **SLO** derivados del impacto en el negocio; gestionar el **presupuesto de errores**.
- **Calcular la disponibilidad compuesta** para identificar el eslabón débil antes de invertir.
- **Reducir el MTTR** (detección, failover automático probado, reconexión de clientes, runbooks).
- **Eliminar puntos únicos de fallo** en todos los componentes (balanceadores, poolers, DCS, DNS).
- **Distribuir por dominios de fallo** y usar **testigos/quórum** para evitar el split-brain.
- **Aplicar CAP/PACELC** conscientemente: qué se sacrifica durante una partición y en funcionamiento normal.
- **Minimizar la indisponibilidad planificada** (rolling, Blue/Green, migraciones en línea).
- **Diseñar con las aplicaciones** la degradación controlada y los reintentos.

---

## 9. Consideraciones técnicas

- **La redundancia** solo es efectiva con fallos independientes y failover que funciona.
- **Los componentes en serie** reducen la disponibilidad total.
- **Los errores de software, datos y humanos** no se corrigen con réplicas.
- **El tiempo de failover percibido** depende de los clientes y del DNS.
- **Los testigos** deben estar en un dominio de fallo distinto.
- **Los cálculos de disponibilidad** son aproximaciones: deben contrastarse con mediciones reales.

---

## 10. Resumen conceptual

- **Disponibilidad**: proporción del tiempo con servicio correcto; se gestiona con **SLI**, **SLO**, **SLA** y **presupuesto de errores**; los **nueves** cuantifican la exigencia.
- **A = MTBF / (MTBF + MTTR)**: fallar menos o recuperarse antes; **disponibilidad compuesta** en serie (producto) y en paralelo (1 − producto de indisponibilidades).
- **CAP**: ante una partición, consistencia o disponibilidad; **PACELC**: sin partición, latencia o consistencia.
- **Dominios de fallo** (proceso → nodo → zona → región → proveedor; software, datos, personas) y **patrones de redundancia** (activo-pasivo, RAC, multilíder, consenso).
- **Failover**: detección + promoción + redirección + reconexión; **quórum** y **testigos** contra el split-brain; **degradación controlada**.
- Objetivos realistas por nivel de servicio y coherentes con toda la cadena.

---

## 11. Referencias y documentación

- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Alerting on SLOs (burn rate)](https://sre.google/workbook/alerting-on-slos/)
- Brewer, E. *CAP Twelve Years Later: How the "Rules" Have Changed* (IEEE Computer, 2012)
- Abadi, D. *Consistency Tradeoffs in Modern Distributed Database System Design* (IEEE Computer, 2012) — PACELC
- [Oracle Maximum Availability Architecture (MAA)](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [Patroni — DCS failsafe mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html)
- [AWS Well-Architected Framework — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulos 8 y 9
