# Semana 74 · Día 2 — Proyecto final: Arquitectura

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** 2 de 5 de la semana de diseño (Requerimientos → **Arquitectura** → Dimensionamiento → Selección de motores → Diseño de seguridad)
> **Tipo de documento:** guía de proyecto. Entregables, método, plantillas y ejemplo resuelto aplicado al caso **Grupo Veltara** (empresa ficticia definida en S74D1).

---

## 1. Objetivo de la fase

Diseñar la **arquitectura de la plataforma de datos** que satisface los requerimientos de S74D1: qué bases de datos existen y con qué responsabilidad, **dónde** se despliegan, cómo se protegen frente a fallos de **nodo, CPD/zona y región**, cómo se **integran** entre sí y con las aplicaciones, y cómo se operan.

La arquitectura de esta fase es **lógica y de despliegue**: define patrones (líder único con réplica síncrona por quórum, standby asíncrona en otra región, propiedad regional de los datos, CDC hacia el DW...) y ubicaciones. El **motor concreto** de cada base de datos se decide en S74D4 con criterios explícitos; aquí solo se registran los sistemas ya condicionados por restricciones (RS-01: ERP y TAR certificados únicamente en Oracle).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido mínimo |
|---|---|---|
| E2.1 | **Diagrama de contexto** | Sistemas, usuarios, sistemas externos y flujos principales |
| E2.2 | **Arquitectura lógica de datos** | Bases de datos por dominio, propiedad de los datos, flujos de integración |
| E2.3 | **Arquitectura de despliegue** | Ubicaciones (CPD, regiones, zonas), topologías de alta disponibilidad y DR por sistema |
| E2.4 | **Matriz de resiliencia** | Por sistema y escenario de fallo: mecanismo, RPO y RTO esperados frente a los requeridos |
| E2.5 | **Arquitectura de integración** | Mecanismos (CDC, eventos, lotes, API), latencias, garantías de entrega |
| E2.6 | **Arquitectura de acceso** | Capa de conexión (poolers, servicios, endpoints), rutas de red |
| E2.7 | **Arquitectura operativa** | Backups, monitorización, automatización, entornos |
| E2.8 | **Registros de decisiones (ADR)** | Decisiones principales con alternativas y consecuencias |
| E2.9 | **Actualización de la matriz de trazabilidad** | Requerimiento → decisión de arquitectura |

---

## 3. Método paso a paso

### Paso 1 — Agrupar por dominios y definir la propiedad de los datos

- Cada dominio (pedidos, clientes, inventario...) tiene **una base de datos propietaria** de sus datos; los demás los obtienen por API, eventos o réplicas (evitar que varias aplicaciones escriban en las mismas tablas).
- Identificar datos **globales** (catálogo) y **regionales** (clientes y pedidos por país) (S68D2).

### Paso 2 — Elegir la ubicación de cada sistema

| Criterio | Preguntas |
|---|---|
| Latencia a los usuarios | ¿Dónde están los usuarios y las aplicaciones? (S68D3) |
| Restricciones | Certificaciones, licencias (la nube puede cambiar el cómputo de licencias Oracle, S71D4), normativa (DORA, residencia) |
| Dependencias | ¿Con qué sistemas tiene integraciones síncronas? |
| Estrategia | Nuevos desarrollos en la nube; paquetes en CPD propios (RS-05) |

### Paso 3 — Diseñar la resiliencia por escenario

Para cada sistema, cubrir los **tres escenarios** de RPO/RTO de S74D1 con el patrón adecuado (S67D3, S68D1–D4):

| Escenario | Patrones típicos |
|---|---|
| Fallo de nodo | Líder único + réplicas, failover automático con quórum |
| Fallo de CPD/zona | Réplicas en otra zona/CPD; síncrona (quórum) si RPO = 0 |
| Fallo de región | Standby asíncrona en otra región (RPO = retraso) o consenso multirregión (RPO 0 con latencia) |
| Error lógico / ransomware | Backups inmutables, PITR, réplica retrasada (S51D4) |

### Paso 4 — Diseñar las integraciones

| Mecanismo | Uso |
|---|---|
| API síncrona | Consultas puntuales entre dominios con baja latencia |
| Eventos (plataforma de mensajería) | Desacoplar dominios; tolerar indisponibilidades |
| CDC | Alimentar DW, búsquedas y cachés desde el log de la base de datos (S73D2) |
| Lotes | Integraciones diarias (asientos al ERP) |
| Replicación de lectura | Datos globales en varias regiones |

Evitar dependencias síncronas entre regiones o entre nube y CPD en el camino crítico (S68D3).

### Paso 5 — Diseñar acceso, operación y entornos

- Capa de conexión por sistema (pooler, servicios, endpoints que siguen al primario).
- Backups (repositorios, inmutabilidad, copias fuera de la ubicación), monitorización centralizada, automatización (IaC).
- Entornos: producción, preproducción (topología equivalente reducida), pruebas, desarrollo.

### Paso 6 — Documentar decisiones y validar contra requerimientos

- ADR para cada decisión relevante (S71D5).
- Matriz de resiliencia: RPO/RTO esperados **≤** requeridos; si no, cambiar el diseño o documentar la excepción con el propietario (S72D5).

---

## 4. Plantillas

### 4.1 Ficha de arquitectura de un sistema

```text
Sistema:                    [código]
Ubicación:                  [CPD / región / zonas]
Patrón de datos:            [líder único / regional (home region) / global replicado / ...]
Topología:                  [nodos, roles, réplicas, standby, observador/DCS]
Replicación:                [síncrona/asíncrona, quórum, destinos]
Resiliencia:                nodo → [mecanismo, RPO, RTO] | CPD/zona → [...] | región → [...] | lógico → [...]
Acceso:                     [pooler / servicio / endpoint, failover de conexiones]
Integraciones:              [entradas y salidas, mecanismo]
Backups:                    [herramienta, repositorio, inmutable, retención]
Motor:                      [condicionado por restricción / pendiente S74D4]
Requerimientos cubiertos:   [IDs]
```

### 4.2 Plantilla de ADR

```markdown
# ADR-NNN: [título]
- Estado: Propuesta | Aceptada | Sustituida
- Fecha / responsables
## Contexto (requerimientos y restricciones que motivan la decisión)
## Decisión
## Alternativas consideradas (y por qué no)
## Consecuencias (+/−, costes, riesgos, impacto en otras fases)
```

---

## 5. Ejemplo resuelto: arquitectura de Grupo Veltara

### 5.1 Diagrama de contexto (E2.1)

```text
            Clientes (web/app) ES·PT·MX·CO            Tiendas (420 TPV)          Empleados (back office)
                     │                                       │                           │
                     ▼                                       ▼                           ▼
        ┌──────────────── Nube pública ────────────────┐                ┌──────── CPD1 / CPD2 Madrid ────────┐
        │ Región UE-1 (3 zonas)   Región MX-1 (3 zonas) │ ◄─enlaces───► │ ERP financiero (paquete)           │
        │  Servicios: pedidos, clientes, inventario,    │   dedicados   │ Core de tarjeta TAR (paquete)      │
        │  fidelización, catálogo, ingesta TPV          │               │ Data warehouse corporativo         │
        │  Plataforma de eventos (mensajería)           │               └────────────────────────────────────┘
        │ Región UE-2 (DR)                              │                  Barcelona: DR de TAR, backups
        └───────────────────────────────────────────────┘
 Externos: pasarela de pago (tokenización), procesador de tarjetas, transportistas, SIEM/SOC, proveedor de identidad
```

### 5.2 Arquitectura lógica de datos (E2.2)

| Base de datos | Dominio | Patrón | Propietaria de | Consumidores |
|---|---|---|---|---|
| `pedidos-{eu,latam}` | PED | **Regional** (*home region* por país: ES/PT → UE-1; MX/CO → MX-1) | Pedidos, líneas, pagos tokenizados, envíos | API de pedidos; DW (CDC); ERP (lote diario) |
| `clientes-{eu,latam}` | CLI | Regional | Clientes, direcciones, consentimientos | Pedidos, fidelización (API); DW seudonimizado (CDC) |
| `inventario-{eu,latam}` | INV | Regional | Existencias y reservas por ubicación de su región | Pedidos (API síncrona en la misma región); TPV (eventos); DW |
| `fidelizacion-{eu,latam}` | FID | Regional | Saldos y movimientos de puntos | Apps, TPV; DW |
| `catalogo` | CAT | **Global**: primario en UE-1 + réplicas de lectura en MX-1 | Productos, atributos variables, precios por país | Web/app (lectura local), pedidos |
| `tpv-ingesta-{eu,latam}` | TPV | Regional, buffer de entrada | Tickets recibidos (retención 30 días) | Eventos → INV, FID, DW |
| `erp` | ERP | Líder único en CPD | Contabilidad, compras, tesorería | DW (lote), informes |
| `tar` | TAR | Líder único en CPD, segmentado | Tarjetas, movimientos, créditos | Procesador de tarjetas, DW (lote seudonimizado) |
| `dwh` | DWH | Líder único en CPD | Modelo dimensional corporativo (S66) | Herramientas de BI |

Decisión de propiedad regional (ADR-002, más abajo): un cliente de México vive en `clientes-latam`; no hay escrituras de un mismo dato en dos regiones, por lo que no hay conflictos multilíder (S68D2, patrón 3).

### 5.3 Arquitectura de despliegue y resiliencia (E2.3, E2.4)

```text
 REGIÓN UE-1 (zonas a, b, c)                          REGIÓN UE-2 (DR)
 ┌────────────────────────────────────────┐           ┌─────────────────────────────┐
 │ pedidos-eu: primario(a) + réplica(b) + │──async───►│ standby cluster pedidos-eu  │
 │   réplica(c), síncrona por quórum ANY 1│           │ (y del resto de BD eu)      │
 │ clientes-eu, inventario-eu, fidel.-eu, │           └─────────────────────────────┘
 │ catalogo (primario): mismo patrón      │                       ▲
 │ DCS de consenso: 3 miembros (a,b,c)    │                       │ async (DR de LATAM, sujeto a validación legal)
 └────────────────────────────────────────┘                       │
                │ async (réplicas de lectura del catálogo)        │
                ▼                                                 │
 REGIÓN MX-1 (zonas a, b, c)                                      │
 ┌────────────────────────────────────────┐                       │
 │ pedidos-latam, clientes-latam,         │───────────────────────┘
 │ inventario-latam, fidelizacion-latam:  │
 │   3 nodos, síncrona ANY 1              │
 │ catalogo: réplicas de lectura          │
 └────────────────────────────────────────┘

 CPD1 (Madrid)                    CPD2 (Madrid, 25 km)                Barcelona
 tar: primario ───SYNC────────► tar: standby (zero data loss) ──► tar: standby async (región)
 erp: primario ───ASYNC───────► erp: standby
 dwh: primario                    (backups RMAN de dwh → Barcelona, inmutables)
 Observador de failover automático de tar: tercer emplazamiento (región UE-1 de la nube)
```

| Sistema | Nodo | CPD / zona | Región | Error lógico | ¿Cumple? |
|---|---|---|---|---|---|
| PED / CLI (UE y LATAM) | Failover automático ~30 s; RPO 0 (síncrona por quórum) | Ídem (réplicas en otras zonas) | Promoción del standby cluster en otra región: RPO = retraso (objetivo < 10 s), RTO ~30–45 min (runbook, decisión humana) | PITR desde backups inmutables; réplica retrasada 4 h en la región DR | Sí (requerido: 0/0/≤1 min; 5/15/60 min) |
| INV | Ídem | Ídem | Ídem | PITR | Sí |
| CAT | Ídem | Ídem | Promoción de réplica en MX-1 o reconstrucción desde DR | Reconstruible desde el maestro de productos | Sí |
| FID | Ídem | Ídem | Ídem | PITR | Sí |
| TPV | Las tiendas almacenan y reenvían | Ídem | Reenvío a la otra región | Reprocesamiento desde eventos | Sí |
| TAR | Failover automático con observador (FSFO) a CPD2 ~1–2 min; RPO 0 | **RPO 0** (SYNC a CPD2); RTO ~2–5 min | Failover manual a Barcelona: RPO = retraso async (objetivo < 30 s), RTO ~1–2 h | Flashback / RMAN PITR, backups inmutables | Sí (requerido 0/0/≤1 min; 5/30/240 min) |
| ERP | Failover a CPD2 (manual o automático) | RPO ≤ retraso async (segundos); RTO < 30 min | Restauración en Barcelona desde backups: RPO ≤ 5 min (archivado continuo), RTO ~6–8 h | RMAN PITR | Sí, ajustado en región (8 h requerido) → verificar en S77 |
| DWH | Reinicio / reemplazo de nodo | Restauración desde backups: RTO ≤ 24 h a verificar (26 TB, S74D3) | Ídem en Barcelona | Recarga desde fuentes | Pendiente de confirmar en dimensionamiento |

### 5.4 Arquitectura de integración (E2.5)

| Flujo | Mecanismo | Latencia objetivo | Garantía |
|---|---|---|---|
| Pedidos → inventario (reserva) | API síncrona **dentro de la misma región** | < 50 ms | Transacción de negocio con compensación (saga, S67D1) |
| Pedidos, clientes, inventario, fidelización → DW | **CDC** desde el log de cada base de datos → plataforma de eventos → carga en DW (CPD) | ≤ 15 min | Al menos una vez + idempotencia en la carga (S66D3) |
| TPV → inventario, fidelización | Eventos (cola regional) | < 1 min | Al menos una vez; tiendas almacenan y reenvían |
| Ventas → ERP | Lote diario de asientos agregados por centro | Diario 02:00 | Conciliación de totales |
| TAR → DW | Extracción diaria seudonimizada | Diario | Conciliación |
| Catálogo UE-1 → MX-1 | Replicación de lectura | < 5 s | Consistencia eventual (aceptable para precios con vigencia) |

Regla de arquitectura: ningún flujo síncrono cruza **región ↔ región** ni **nube ↔ CPD** en el camino crítico de un pedido o de una autorización de tarjeta (RI-03).

### 5.5 Arquitectura de acceso (E2.6)

| Sistema | Capa de conexión | Comportamiento ante failover |
|---|---|---|
| Bases de datos en la nube | Pooler (2+ instancias por base de datos) detrás de un endpoint interno que apunta al primario (gestionado por el sistema de alta disponibilidad) | El endpoint sigue al nuevo primario; aplicaciones con reintentos (S73D2) |
| Réplicas de lectura | Endpoint de solo lectura con varias réplicas | Retira las réplicas con retraso excesivo |
| Oracle (TAR, ERP, DWH) | **Servicios** de base de datos por rol (`tar_rw` solo en el primario), FAN, listas de direcciones con ambos CPD | El servicio arranca en el nuevo primario; clientes notificados por FAN |
| Red | Solo redes privadas; enlaces dedicados CPD1/CPD2 ↔ UE-1 (2 × 10 Gbps) + VPN de respaldo; sin acceso público a ninguna base de datos | — |

### 5.6 Arquitectura operativa (E2.7)

| Área | Diseño |
|---|---|
| Backups | Bases de datos en la nube: herramienta de backup con WAL continuo a almacenamiento de objetos con bloqueo de objetos (inmutable) en la región y copia en otra región. Oracle: RMAN a almacenamiento de backups en CPD2 + copia inmutable en Barcelona |
| Monitorización | Plataforma central de métricas y alertas para todos los motores; SLO por servicio (S71D2); logs y auditoría al SIEM |
| Automatización | Infraestructura como código para la nube y configuración automatizada para todas las bases de datos (S56, S63) |
| Entornos | Producción; preproducción con la misma topología (tamaños reducidos, multirregión simulada); pruebas; desarrollo con datos enmascarados (S72D4) |
| Gestión de cambios | Migraciones de esquema en CI/CD con revisión DBA (S71D1) |

### 5.7 Registros de decisiones (E2.8, extracto)

```markdown
# ADR-001: Sistemas condicionados por fabricante permanecen en los CPD propios
- Estado: Aceptada · Fecha: S74D2
## Contexto
ERP y TAR son paquetes certificados solo en Oracle (RS-01); existen licencias Oracle por procesador para los servidores
actuales (RS-02); TAR está sujeto a DORA (gestión de riesgo de terceros TIC) y tiene RPO 0 ante pérdida de CPD.
## Decisión
ERP, TAR y DWH se mantienen en CPD1/CPD2 (DR de TAR en Barcelona). Los nuevos sistemas y los que sustituyen a VELCORE
se despliegan en la nube pública.
## Alternativas
1. Todo a la nube: requiere relicenciar Oracle con las reglas de la nube y evaluación DORA del proveedor para TAR; mayor
   riesgo y plazo. Se reevaluará en el año 3.
2. Todo en CPD: no resuelve la latencia de LATAM (M3) ni la elasticidad de Black Friday (M2).
## Consecuencias
(+) Reutiliza licencias y conocimiento; (+) menor riesgo regulatorio para TAR.
(−) Arquitectura híbrida: enlaces dedicados y operación en dos entornos.
(−) Las integraciones nube ↔ CPD deben ser asíncronas (RI-03).
```

```markdown
# ADR-002: Propiedad regional (home region) de clientes, pedidos, inventario y fidelización
- Estado: Aceptada
## Contexto
RF-PED-04 y M3 (latencia en LATAM: RTT UE↔MX ~120–150 ms); RPO ≤ 1 min ante pérdida de región; sin necesidad de
transacciones entre países (un pedido pertenece a un país).
## Decisión
Bases de datos regionales UE-1 (ES, PT) y MX-1 (MX, CO), cada una propietaria de los datos de sus países; el catálogo es
global (primario en UE-1, réplicas de lectura en MX-1). Ninguna fila se escribe en dos regiones.
## Alternativas
1. Primario único en UE-1 con réplicas de lectura en MX-1: escrituras de LATAM con +120–150 ms por viaje → p99 > 300 ms.
2. Activo–activo multilíder: conflictos y complejidad injustificados (S68D2).
3. Base de datos con consenso multirregión: latencia de escritura entre regiones y nueva tecnología para el equipo.
## Consecuencias
(+) Escrituras locales, sin conflictos, residencia de datos por región.
(−) Clientes que cambian de país requieren un proceso de traslado; analítica global en el DW.
(−) DR de LATAM en UE-2 implica transferencia internacional de datos: validar con el DPO (S74D5).
```

```markdown
# ADR-003: Replicación síncrona por quórum dentro de la región para PED, CLI, INV y FID
- Estado: Aceptada
## Contexto
RPO 0 ante la pérdida de un nodo o de una zona; latencia entre zonas ~1 ms (S68D3).
## Decisión
Tres nodos por base de datos en tres zonas; confirmación cuando al menos una réplica confirma (quórum ANY 1, S68D4);
failover automático con un sistema de consenso de 3 miembros en las 3 zonas.
## Consecuencias
(+) RPO 0 zonal y tolerancia a la caída de una réplica sin bloquear commits.
(−) +1–2 ms por commit; tres instancias por base de datos (coste, S74D3).
```

### 5.8 Trazabilidad (E2.9, extracto)

| Requerimiento | Decisión de arquitectura |
|---|---|
| RNF-PED-03 (99,95 %, RPO 0 nodo/zona) | ADR-003; endpoints que siguen al primario |
| RF-PED-04 (pedidos LATAM en MX-1) | ADR-002 |
| RPO región ≤ 1 min (PED/CLI) | Standby cluster asíncrono en UE-2 (retraso objetivo < 10 s) |
| TAR RPO 0 ante pérdida de CPD | SYNC CPD1 → CPD2 con failover automático y observador externo |
| RF-DWH-01 (retraso ≤ 15 min) | CDC → plataforma de eventos → carga incremental |
| RS-01 (certificación Oracle) | ADR-001 |

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Cobertura | Todos los sistemas de S74D1 tienen ficha de arquitectura |
| Resiliencia verificada | Matriz con RPO/RTO esperados ≤ requeridos en los tres escenarios (o excepción aprobada) |
| Sin puntos únicos de fallo | Incluidos DCS/observadores, poolers, enlaces, DNS (S67D3) |
| Integraciones desacopladas | Sin dependencias síncronas entre regiones o nube–CPD en caminos críticos |
| Propiedad de datos clara | Un único propietario por dato; datos globales y regionales identificados |
| Decisiones documentadas | ADR con alternativas y consecuencias |
| Operabilidad | Backups, monitorización, automatización y entornos definidos |
| Trazabilidad | Requerimientos enlazados con decisiones |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Diseñar alrededor del motor antes de entender los patrones | Arquitectura forzada por la tecnología |
| Ignorar la latencia entre regiones o entre nube y CPD | Requisitos de latencia incumplidos (S68D3) |
| Failover regional automático sin árbitro | Riesgo de split-brain (S68D4) |
| Base de datos compartida por varios dominios | Acoplamiento, cambios de esquema bloqueados |
| Matriz de resiliencia sin cifras | No se puede verificar contra los requerimientos |
| Olvidar los componentes auxiliares (DCS, poolers, observador) | Puntos únicos de fallo ocultos |
| DR sin capacidad ni cuotas en la región secundaria | DR inservible (S71D3) |
| Transferencias internacionales no evaluadas | Problemas de cumplimiento (S72D3) |

---

## 8. Conexión con las siguientes fases

| Fase | Qué toma de esta |
|---|---|
| S74D3 Dimensionamiento | Número de nodos, réplicas, regiones, standby, repositorios de backup |
| S74D4 Selección de motores | Patrones requeridos por sistema (quórum, regional, réplicas de lectura, CDC) |
| S74D5 Diseño de seguridad | Zonas de red, flujos, ubicaciones, transferencias internacionales |
| S75–S76 | Implementación de topologías, HA, backups y monitorización |
| S77 | Pruebas de fallos según la matriz de resiliencia |

---

## 9. Referencias del curso y documentación

- Alta disponibilidad y DR: S46–S52 · Sistemas distribuidos y disponibilidad: S67D1–S67D3
- Replicación geográfica, multirregión, latencia, quórum y consenso: S68D1–S68D5
- Integración y CDC: S66D3, S73D2 · Documentación y ADR: S71D5
- [The C4 model for visualising software architecture](https://c4model.com/)
- [AWS Well-Architected Framework — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Oracle Maximum Availability Architecture](https://www.oracle.com/database/technologies/high-availability/maa.html)
