# Semana 71 · Día 4 — DBA Senior: Gestión de costos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Costes de las plataformas de bases de datos: coste total de propiedad (TCO), componentes de coste on-premises y en la nube, licencias (Oracle y PostgreSQL), optimización (dimensionamiento, compromisos de uso, almacenamiento, entornos no productivos), FinOps (visibilidad, asignación, *showback/chargeback*, economía unitaria) y comunicación de costes
> **Tecnologías:** Práctica FinOps; herramientas de costes de AWS (Cost Explorer, Budgets, Compute Optimizer), Azure (Cost Management, Advisor), OCI (Cost Analysis, Budgets); etiquetado de recursos; modelos de licencia de Oracle Database (Processor, Named User Plus, Standard Edition 2, opciones y packs, entornos cloud autorizados, BYOL/License Included) y modelos de soporte de PostgreSQL. **Las condiciones de licencia y los precios cambian: toda decisión debe validarse con los documentos vigentes y con el área de licencias/compras.**

---

## 1. Introducción

### 1.1 Definición

La **gestión de costes** de una plataforma de bases de datos consiste en **conocer, asignar, optimizar y prever** lo que cuesta proporcionar cada servicio de datos con los niveles de servicio acordados. No se trata de gastar menos a cualquier precio, sino de **maximizar el valor** de cada unidad monetaria: el coste adecuado para la fiabilidad, el rendimiento y la seguridad que necesita cada servicio.

### 1.2 Propósito

- **Visibilidad**: saber cuánto cuesta cada base de datos, servicio y equipo.
- **Responsabilidad**: que los equipos que generan el gasto lo conozcan y lo gestionen.
- **Optimización**: eliminar el despilfarro y elegir modelos de compra adecuados.
- **Previsión**: presupuestar el crecimiento (día 3) y los proyectos.
- **Decisión**: comparar alternativas de arquitectura (on-premises frente a nube, motor comercial frente a abierto, gestionado frente a autogestionado).

### 1.3 Importancia y contexto

Las bases de datos suelen estar entre las partidas más caras de la infraestructura: licencias comerciales, almacenamiento de alto rendimiento, redundancia y personal especializado. En la nube, el gasto es variable y crece silenciosamente. El DBA senior es quien mejor entiende la relación entre **decisiones técnicas** (clase de instancia, IOPS, réplicas, retención de backups, opciones de Oracle) y **coste**, y debe participar en la gestión económica junto a finanzas, compras y arquitectura. Conecta con los SLO (día 2: cada nueve tiene un coste) y la capacidad (día 3).

---

## 2. Fundamentos y conceptos

### 2.1 Coste total de propiedad (TCO)

| Categoría | On-premises | Nube (IaaS/gestionado) |
|---|---|---|
| Cómputo | Servidores (amortización), mantenimiento de hardware | Instancias (por hora/segundo), reservas |
| Almacenamiento | Cabinas, discos, ampliaciones | Volúmenes (GB-mes), IOPS/rendimiento aprovisionados, E/S facturada (según servicio) |
| Backups | Bibliotecas, almacenamiento secundario, software de backup | Almacenamiento de instantáneas y backups, retención, copias entre regiones |
| Red | Equipos, enlaces, CPD | Transferencia entre zonas, regiones e Internet; enlaces dedicados |
| Licencias de software | Base de datos, opciones, SO, herramientas | Incluidas en el precio (License Included) o propias (BYOL) |
| Soporte | Soporte del fabricante (anual) | Plan de soporte del proveedor cloud + soporte del motor |
| Centro de datos | Espacio, energía, refrigeración, seguridad física | Incluido en el precio |
| Personal | Administración de hardware, SO, base de datos | Menos operación de infraestructura (en gestionados), más gestión de costes y arquitectura |
| Riesgo y continuidad | DR propio (otro CPD) | Réplicas en otra región |
| Salida / migración | — | Coste y esfuerzo de cambiar de proveedor (S62D3) |

Comparar alternativas exige un **TCO a varios años** con los mismos niveles de servicio, no comparar solo el precio de una instancia con el de un servidor.

### 2.2 Factores de coste en la nube para bases de datos

| Factor | Observación |
|---|---|
| Clase y tamaño de instancia | Principal partida; el sobredimensionamiento es frecuente |
| Multi-AZ / alta disponibilidad | Normalmente duplica (o más) el coste de cómputo y almacenamiento |
| Réplicas de lectura | Cada réplica es una instancia más |
| Almacenamiento aprovisionado | Se paga lo aprovisionado, no lo usado; no siempre se puede reducir |
| IOPS / rendimiento aprovisionados | Volúmenes de alto rendimiento caros si no se necesitan |
| E/S facturada | Algunos servicios cobran por operación de E/S (por ejemplo, Aurora en su modo estándar; existen configuraciones con E/S incluida) |
| Backups | Retención larga, instantáneas manuales olvidadas, copias entre regiones |
| Transferencia de datos | Entre zonas (replicación, aplicaciones en otra zona), entre regiones, salida a Internet |
| Monitorización avanzada | Métricas detalladas, retención de logs |
| Soporte extendido | Versiones fuera de soporte estándar con recargo en algunos servicios gestionados (por ejemplo, RDS Extended Support) |
| Entornos no productivos | Desarrollo y pruebas encendidos 24×7 |

### 2.3 Licencias de Oracle Database (visión general)

| Concepto | Descripción general |
|---|---|
| **Ediciones** | Enterprise Edition (EE), Standard Edition 2 (SE2, con límites de sockets/hilos), Express Edition (gratuita, limitada) |
| **Métricas** | **Processor** (núcleos × factor de núcleo del procesador según la tabla de Oracle) y **Named User Plus** (usuarios nominales, con mínimos por procesador) |
| **Opciones y packs** (solo EE) | Partitioning, Advanced Compression, Advanced Security, Active Data Guard, RAC, Multitenant (más de las PDB incluidas), In-Memory, Diagnostics Pack, Tuning Pack, entre otros: cada uno con licencia adicional |
| **Virtualización** | Las reglas de particionamiento (*hard/soft partitioning*) determinan qué núcleos hay que licenciar; en algunas plataformas de virtualización puede ser necesario licenciar todo el clúster físico |
| **Entornos cloud autorizados** | Política específica para AWS, Azure y Google Cloud: equivalencias entre vCPU y licencias de procesador; en OCI, equivalencias por OCPU |
| **BYOL frente a License Included** | Usar licencias propias o pagar la licencia en el precio del servicio (no disponible para todas las ediciones/servicios) |
| **Soporte** | Porcentaje anual sobre el precio de la licencia; necesario para parches y actualizaciones |
| **Uso de funciones** | Usar una opción o pack (aunque sea accidentalmente, por ejemplo consultar ASH/AWR) puede requerir licenciarlo: `DBA_FEATURE_USAGE_STATISTICS` registra el uso |

Las licencias de Oracle son a menudo el **mayor coste** de la plataforma y un **riesgo de cumplimiento** (auditorías del fabricante). La gestión de activos de software (SAM) y el área de compras deben participar en cualquier decisión.

### 2.4 Costes de PostgreSQL

| Componente | Observación |
|---|---|
| Licencia del motor | Ninguna (licencia PostgreSQL, permisiva) |
| Soporte comercial (opcional) | Suscripciones de proveedores (por servidor, núcleo o nodo) |
| Distribuciones y extensiones comerciales | Algunas extensiones o distribuciones tienen licencias de pago o restricciones (S69D3) |
| Herramientas | Monitorización, backup, gestión (libres o comerciales) |
| Servicio gestionado | Precio del proveedor (incluye operación de infraestructura) |
| Personal | Conocimiento interno necesario (o externalizado) |

"Gratis" no significa coste cero: el TCO incluye personas, soporte, herramientas e infraestructura.

---

## 3. Arquitectura: FinOps aplicado a bases de datos

### 3.1 Fases de FinOps

```text
 INFORMAR    Visibilidad y asignación: etiquetas, informes por servicio/equipo, economía unitaria
     ↓
 OPTIMIZAR   Dimensionamiento, compromisos de uso, eliminación de despilfarro, arquitectura eficiente
     ↓
 OPERAR      Gobierno continuo: presupuestos, alertas, políticas, revisiones periódicas, responsabilidad
     └──────────────────────────────── (ciclo continuo)
```

FinOps es una práctica **colaborativa**: ingeniería (incluido el DBA), finanzas, compras y negocio comparten datos y decisiones.

### 3.2 Asignación de costes

| Mecanismo | Descripción |
|---|---|
| **Etiquetado** obligatorio | `servicio`, `equipo`, `entorno`, `centro-de-coste`, `criticidad` en instancias, volúmenes, backups, réplicas |
| Cuentas/suscripciones/compartimentos por equipo o entorno | Separación natural de costes |
| **Costes compartidos** | Plataformas consolidadas (clúster compartido, licencias Oracle de un servidor con varias PDB): reparto por uso (CPU, almacenamiento, sesiones) o proporcional |
| **Showback** | Informar a cada equipo de su coste (sin cargo interno) |
| **Chargeback** | Repercutir el coste en el presupuesto de cada equipo |

### 3.3 Economía unitaria

Relacionar el coste con una unidad de negocio permite evaluar la eficiencia independientemente del crecimiento:

| Métrica unitaria | Ejemplo |
|---|---|
| Coste de base de datos por 1 000 pedidos | 0,42 € / 1 000 pedidos |
| Coste por cliente activo | — |
| Coste por TB gestionado | — |
| Coste por base de datos de la plataforma interna (DBaaS) | Precio interno de cada "talla" |

Si el coste total sube un 30 % pero los pedidos un 60 %, la plataforma es **más eficiente**; si el coste unitario sube, hay que investigar.

### 3.4 Modelos de compra en la nube

| Modelo | Descuento orientativo frente a bajo demanda | Riesgo |
|---|---|---|
| Bajo demanda | — | Coste más alto |
| **Instancias reservadas** / planes de ahorro (1 o 3 años) | Significativo | Compromiso: pagar aunque no se use; menos flexibilidad de familia/región según el tipo |
| Compromisos de gasto (acuerdos empresariales) | Negociado | Compromiso global |
| Serverless / pago por uso | Variable | Eficiente para cargas variables; caro para cargas constantes altas |

Regla práctica: reservar la **base estable** de la carga (instancias de producción con uso continuo), dejar bajo demanda la parte variable y revisar la cobertura y utilización de las reservas.

---

## 4. Funcionamiento interno: palancas de optimización

### 4.1 Optimización técnica

| Palanca | Acción | Precaución |
|---|---|---|
| **Dimensionamiento** (*rightsizing*) | Reducir instancias infrautilizadas según métricas (CPU, memoria, E/S en pico) | Considerar picos, margen para fallos (día 3) y caché (memoria) |
| Generación de instancia | Migrar a familias más recientes (mejor precio/rendimiento, incluidos procesadores ARM) | Compatibilidad, pruebas de rendimiento; en Oracle, implicaciones de licencia por tipo de procesador |
| Almacenamiento | Tipo de volumen adecuado (por ejemplo, gp3 en lugar de io1 cuando las IOPS lo permiten), eliminar volúmenes y snapshots huérfanos | No reducir IOPS por debajo de lo que exige el pico |
| Retención de backups | Ajustar a la política (S41, S51), eliminar instantáneas manuales antiguas, *tiering* a almacenamiento frío | Requisitos legales y de recuperación |
| Ciclo de vida de los datos | Archivado y compresión (S67D4, S69D5) | Accesibilidad de los datos archivados |
| Optimización de consultas | Menos CPU/E/S → instancias más pequeñas | — |
| Réplicas | Eliminar réplicas sin uso; consolidar | Lecturas y DR que dependan de ellas |
| Transferencia de datos | Aplicaciones en la misma zona que el primario; compresión de la replicación | Disponibilidad (no sacrificar Multi-AZ por ahorro sin decisión explícita) |
| Entornos no productivos | Apagado programado fuera de horario, instancias más pequeñas, datos reducidos/anonimizados, entornos efímeros | Disponibilidad para pruebas acordadas |
| Consolidación | Varias bases de datos por instancia/servidor (día 3) | Aislamiento, radio de impacto |

### 4.2 Optimización de licencias Oracle

| Palanca | Descripción |
|---|---|
| Inventario de uso de opciones y packs | `DBA_FEATURE_USAGE_STATISTICS`; desactivar o controlar el acceso a funciones no licenciadas (por ejemplo, `CONTROL_MANAGEMENT_PACK_ACCESS`) |
| Edición adecuada | SE2 para cargas que caben en sus límites y no necesitan opciones de EE |
| Consolidación con Multitenant | Menos servidores/núcleos licenciados (con la licencia Multitenant si se superan las PDB incluidas) |
| Particionamiento de hardware reconocido | Limitar los núcleos que hay que licenciar según las políticas del fabricante |
| Núcleos frente a rendimiento | Procesadores con mayor rendimiento por núcleo reducen núcleos licenciados |
| BYOL frente a License Included en la nube | Comparar según licencias disponibles y duración |
| Retirada de bases de datos | Bases de datos sin uso que mantienen licencias y soporte |
| Migración a PostgreSQL | Elimina licencias del motor, con coste de migración (S64) y de capacidades equivalentes |

### 4.3 Coste de la fiabilidad

| Decisión | Efecto aproximado en el coste |
|---|---|
| Multi-AZ / standby síncrona | ×2 en cómputo y almacenamiento de base de datos |
| Réplica en otra región (DR) | +1 entorno completo + transferencia entre regiones |
| Activo–activo multirregión (S68D2) | Varias regiones con capacidad completa + complejidad |
| Oracle Active Data Guard / RAC | Licencias de opciones + núcleos de las standbys/nodos |
| Retención de backups larga | Almacenamiento proporcional |

Los **SLO** (día 2) justifican estos costes: cada servicio debe tener la fiabilidad que su impacto de negocio requiere, ni más ni menos. Un entorno de desarrollo no necesita Multi-AZ; un sistema de pagos probablemente sí necesita DR regional.

### 4.4 Gobierno continuo

| Elemento | Práctica |
|---|---|
| Presupuestos y alertas | Por cuenta/servicio; alertas al 80/100 % y por desviación de la previsión |
| Detección de anomalías | Servicios de detección de anomalías de coste del proveedor |
| Políticas | Etiquetas obligatorias, tipos de instancia permitidos, retención máxima de snapshots (políticas como código, S63) |
| Revisión mensual | Principales partidas, variaciones, recomendaciones, estado de las acciones de optimización |
| Coste en el diseño | Estimación de coste en las revisiones de arquitectura y en los cambios relevantes (día 1) |

---

## 5. Conceptos técnicos importantes

### 5.1 Indicadores de costes

| Indicador | Uso |
|---|---|
| Coste total y por servicio/equipo/entorno | Visibilidad |
| % de coste etiquetado/asignado | Calidad de la asignación |
| Coste unitario (por pedido, por TB, por cliente) | Eficiencia |
| Cobertura y utilización de reservas | Eficacia de los compromisos |
| Utilización media de instancias | Oportunidades de dimensionamiento |
| Recursos huérfanos (volúmenes, snapshots, réplicas sin uso) | Despilfarro |
| Coste no productivo / productivo | Proporción razonable según la organización |
| Desviación frente a presupuesto | Control |

### 5.2 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Comparar precios de instancias en lugar de TCO | Decisiones erróneas de migración |
| Sin etiquetas | Costes imposibles de asignar |
| Reservas compradas sin análisis | Compromisos sin uso o con la familia equivocada |
| Reducir instancias según la media de CPU | Saturación en picos; memoria insuficiente para la caché |
| Ignorar la transferencia de datos | Facturas inesperadas (replicación entre regiones, aplicaciones en otra zona) |
| Snapshots y backups manuales sin caducidad | Coste acumulativo |
| Usar opciones/packs de Oracle sin licencia | Riesgo de auditoría y costes retroactivos |
| Recortar redundancia para ahorrar sin decisión de negocio | Incumplimiento de SLO, incidentes |
| Entornos de pruebas 24×7 | Coste innecesario |
| Optimizar una vez y no gobernar | El despilfarro vuelve |

### 5.3 Comunicación de costes

- A **finanzas**: previsión, desviaciones, compromisos de reservas, vencimientos de contratos de soporte y licencias.
- A **dirección**: coste por servicio y por unidad de negocio, coste de la fiabilidad (por qué los sistemas críticos cuestan más), retorno de las inversiones de optimización.
- A **equipos de producto**: su coste (showback), recomendaciones concretas, efecto de sus decisiones (nuevas réplicas, retención, consultas costosas).

### 5.4 Coste en las decisiones de arquitectura

| Decisión | Preguntas de coste |
|---|---|
| Autogestionado frente a gestionado | ¿Coste del servicio frente a personas y herramientas? ¿Restricciones (extensiones, versiones)? |
| Oracle frente a PostgreSQL | ¿Licencias y soporte frente a coste de migración y de capacidades equivalentes? |
| Multirregión | ¿El impacto evitado justifica duplicar la plataforma? |
| Sharding / SQL distribuido | ¿Coste de nodos y complejidad frente a escalado vertical? |
| Retención de datos | ¿Requisito legal o costumbre? |

---

## 6. Ejemplos ilustrativos

### 6.1 Política de etiquetado y consulta de costes por servicio

```yaml
# Política de etiquetas obligatorias para recursos de bases de datos (conceptual)
etiquetas_obligatorias:
  servicio:      [pedidos, pagos, finanzas, catalogo, plataforma-datos]
  equipo:        "^[a-z-]+$"
  entorno:       [prod, preprod, test, dev]
  centro-coste:  "^CC-[0-9]{4}$"
  criticidad:    [alta, media, baja]
aplicacion: "denegar creación de instancias/volúmenes/snapshots sin estas etiquetas (política de organización / Terraform)"
```

```bash
# AWS Cost Explorer: coste mensual de RDS por servicio (etiqueta) — ilustrativo
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["Amazon Relational Database Service"]}}' \
  --group-by Type=TAG,Key=servicio
```

**Qué representa:** sin etiquetas consistentes no hay asignación de costes; la política se impone en la creación de recursos (preferiblemente como código, S63) y permite informes por servicio, equipo y entorno.

### 6.2 Detección de candidatos a dimensionamiento

```promql
# Instancias de BD con CPU p95 (14 días) < 25 % — candidatas a revisión (no a reducción automática)
quantile_over_time(0.95, (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle", rol="bd"}[5m])))[14d:1h]) < 0.25
```

```text
 Revisión manual antes de reducir:
   ¿Pico mensual/estacional (cierre, campaña) fuera de la ventana de 14 días?
   ¿Memoria necesaria para la caché (shared_buffers / SGA) y working set?
   ¿IOPS/rendimiento ligados al tamaño de la instancia?
   ¿Margen para absorber un failover (N+1)?
   ¿Licencias Oracle ligadas a los núcleos? (reducir núcleos puede reducir licencias necesarias)
```

**Qué representa:** las métricas identifican candidatos, pero la decisión de reducir considera picos, memoria, límites de E/S, redundancia y licencias; una reducción mal hecha genera incidentes que cuestan más que el ahorro.

### 6.3 Uso de opciones y packs de Oracle

```sql
-- Funciones usadas (algunas requieren licencias adicionales)
SELECT name, version, detected_usages, currently_used, first_usage_date, last_usage_date
FROM   dba_feature_usage_statistics
WHERE  detected_usages > 0
ORDER  BY last_usage_date DESC;

-- Acceso a los packs de gestión (NONE, DIAGNOSTIC, DIAGNOSTIC+TUNING)
SHOW PARAMETER control_management_pack_access
```

**Qué representa:** el registro de uso de funciones que el propio motor mantiene (y que se revisa en las auditorías de licencias); si no se ha licenciado Diagnostics/Tuning Pack, `CONTROL_MANAGEMENT_PACK_ACCESS = NONE` evita su uso accidental (por ejemplo, consultar ASH). La interpretación de qué funciones requieren licencia debe hacerse con la documentación de licencias vigente y el área de SAM.

### 6.4 Comparación de TCO a tres años (estructura)

```text
 Servicio: bd-pedidos (OLTP crítico, 99,95 %, RPO 0 ante fallo de nodo, DR regional)

 Concepto (3 años)                    A) Oracle EE on-prem (RAC 2 nodos + ADG)   B) PostgreSQL gestionado Multi-AZ + réplica DR
 Licencias base de datos + opciones   Processor × núcleos + RAC + ADG + packs     0
 Soporte del fabricante (anual)       % de licencias × 3                          Soporte del proveedor cloud (plan)
 Hardware / instancias                Servidores + cabina (amortización)          Instancias reservadas 3 años (prod + DR)
 Almacenamiento y backups             Cabina, biblioteca                          GB-mes + backups + copias entre regiones
 Red                                  Enlaces CPD–CPD DR                          Transferencia entre regiones
 Centro de datos                      Espacio, energía                            —
 Personal (FTE × coste)               DBA + sistemas + almacenamiento             DBA (menos infraestructura) + FinOps
 Migración (una vez)                  —                                           Proyecto de migración (S64): pruebas, cambios en aplicaciones
 Riesgos / no cuantificados           Auditoría de licencias                      Dependencia del proveedor, limitaciones del servicio
 TOTAL 3 AÑOS                         ...                                         ...
```

**Qué representa:** una comparación honesta incluye todas las categorías, el coste de migración y los riesgos no cuantificados, con niveles de servicio equivalentes; los importes dependen de precios y contratos concretos.

### 6.5 Entornos no productivos: apagado programado

```bash
# Detener instancias de desarrollo fuera de horario (por ejemplo, desde un programador o una función sin servidor)
for id in $(aws rds describe-db-instances \
             --query "DBInstances[?TagList[?Key=='entorno' && Value=='dev']].DBInstanceIdentifier" --output text); do
  aws rds stop-db-instance --db-instance-identifier "$id"
done
# Nota: algunos servicios reinician automáticamente las instancias detenidas tras un periodo (por ejemplo, 7 días en RDS)
```

**Qué representa:** un entorno de desarrollo usado 50 horas semanales encendido 168 horas paga más del triple de lo necesario en cómputo; el almacenamiento se sigue pagando mientras está detenido. Alternativas: entornos efímeros creados bajo demanda (S56, S63) o serverless con capacidad mínima baja.

---

## 7. Costes en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Licencia del motor | Sin coste | Por procesador o usuario; ediciones EE/SE2 |
| Funciones avanzadas | Núcleo y extensiones (mayoritariamente libres) | Opciones y packs con licencia (Partitioning, ADG, RAC, Diagnostics/Tuning…) |
| Soporte | Opcional (proveedores, cloud) | Anual sobre licencias, necesario para parches |
| Riesgo de cumplimiento | Bajo (revisar licencias de extensiones) | Alto (uso de funciones, virtualización, nube) |
| Nube | Servicios gestionados de todos los proveedores | License Included (limitado) o BYOL; políticas para nubes autorizadas; OCI con ventajas propias |
| Consolidación | Bases de datos por clúster, Kubernetes | Multitenant, Exadata, Resource Manager |
| Coste de personal | Requiere conocimiento propio o soporte | Conocimiento especializado y gestión de licencias |

---

## 8. Enfoque profesional DBA

- **Conocer los factores de coste** de cada decisión técnica y estimarlos en diseños y cambios.
- **Etiquetar y asignar** costes por servicio, equipo y entorno; promover showback/chargeback.
- **Medir costes unitarios** para evaluar la eficiencia frente al crecimiento.
- **Optimizar con criterio**: dimensionamiento con picos y redundancia, almacenamiento, backups, no productivos, consolidación.
- **Gestionar los compromisos** de uso con análisis de la carga estable.
- **Controlar las licencias Oracle**: inventario de uso de opciones, acceso a packs, virtualización y nube, con SAM y compras.
- **Alinear el coste con los SLO**: fiabilidad proporcional al impacto de negocio.
- **Gobernar continuamente**: presupuestos, alertas, políticas y revisiones.

---

## 9. Consideraciones técnicas

- **Las condiciones de licencia y los precios** cambian: validar siempre con documentos vigentes.
- **El uso accidental de opciones/packs de Oracle** puede generar obligaciones de licencia.
- **El almacenamiento aprovisionado** en la nube no siempre puede reducirse.
- **Las reservas** son compromisos financieros.
- **La transferencia de datos** entre zonas y regiones tiene coste.
- **Reducir redundancia** para ahorrar es una decisión de negocio, no solo técnica.

---

## 10. Resumen conceptual

- **Gestión de costes**: conocer, asignar, optimizar y prever el coste de cada servicio de datos con sus SLO.
- **TCO**: cómputo, almacenamiento, backups, red, licencias, soporte, CPD, personal, riesgos y salida.
- **Nube**: instancias, alta disponibilidad, réplicas, almacenamiento e IOPS, E/S, backups, transferencia, soporte extendido.
- **Licencias**: Oracle (ediciones, Processor/NUP, opciones y packs, virtualización, nube, uso de funciones); PostgreSQL sin licencia pero con soporte, herramientas y personal.
- **FinOps**: informar (etiquetas, showback/chargeback, economía unitaria), optimizar (dimensionamiento, reservas, almacenamiento, no productivos, consolidación, licencias), operar (presupuestos, políticas, revisiones).
- **Coste de la fiabilidad** justificado por los SLO; comunicación adaptada a finanzas, dirección y equipos.

---

## 11. Referencias y documentación

- [FinOps Foundation — FinOps Framework](https://www.finops.org/framework/)
- [AWS Well-Architected Framework — Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Microsoft Azure — Cost Management documentation](https://learn.microsoft.com/azure/cost-management-billing/)
- [OCI — Cost Management](https://docs.oracle.com/en-us/iaas/Content/Billing/home.htm)
- [Oracle Database Licensing Information User Manual 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- Oracle. *Licensing Oracle Software in the Cloud Computing Environment* y *Processor Core Factor Table* (documentos de políticas de licencia en oracle.com; consultar la versión vigente)
- [Amazon RDS Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html)
- [PostgreSQL — Licence](https://www.postgresql.org/about/licence/)
