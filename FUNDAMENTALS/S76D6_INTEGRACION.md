# Semana 76 · Día 6 — Proyecto final: Integración (hito de integración)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** guía del **hito de integración de la semana 76**. No introduce teoría nueva: verifica que la alta disponibilidad (S76D1–D2), los backups (S76D3), la recuperación (S76D4) y la monitorización (S76D5) **funcionan juntos y con las aplicaciones y los flujos de datos**, y decide la **puesta en servicio** de los sistemas de la oleada 2 (condición del hito de Implementación, S75D6).
> **Caso:** Grupo Veltara (empresa ficticia, S74D1).

---

## 1. Objetivo del hito

Demostrar, con **pruebas de extremo a extremo**, que la plataforma se comporta como un sistema único cuando ocurre un evento:

- tras un **failover o switchover**, las aplicaciones reconectan, los **backups** continúan desde el nuevo primario, el **DR** sigue sincronizado, el **CDC** hacia el DW no pierde cambios y la **monitorización** refleja el nuevo estado y avisa a quien debe;
- tras una **restauración**, el sistema recuperado se reintegra (réplicas, backups, monitorización, integraciones);
- las **integraciones** (catálogo → web, TPV → inventario y fidelización, CDC → DW, lotes → ERP) funcionan con los niveles de servicio previstos;

y, con ello, autorizar la **puesta en servicio** de catálogo, fidelización e ingesta TPV.

---

## 2. Entregables del hito

| ID | Entregable | Contenido |
|---|---|---|
| E6.1 | **Plan de pruebas de integración** | Escenarios de extremo a extremo, criterios, participantes |
| E6.2 | **Resultados de las pruebas** | Por escenario: comportamiento de cada componente, tiempos, incidencias |
| E6.3 | **Integraciones de datos verificadas** | CDC al DW, eventos TPV, réplicas de lectura del catálogo, lotes al ERP |
| E6.4 | **Estado de preparación operativa** | Runbooks, guardias, alertas, documentación, formación |
| E6.5 | **Registro de desviaciones y riesgos actualizado** | Incluidas las surgidas en la semana (por ejemplo, DV-06) |
| E6.6 | **Acta del hito y decisión de puesta en servicio** | Decisión, condiciones, fecha |

---

## 3. Método

### 3.1 Pasos

```text
 1. Definir escenarios de extremo a extremo a partir de la matriz de resiliencia (S74D2) y de los flujos de integración
 2. Preparar el entorno (preproducción con topología completa) y la carga representativa (aplicaciones + generadores)
 3. Ejecutar cada escenario con todos los equipos observando su parte (aplicación, DBA, integración, monitorización)
 4. Registrar el comportamiento de cada componente y los tiempos; abrir incidencias
 5. Corregir y repetir hasta cumplir los criterios
 6. Revisar la preparación operativa
 7. Revisión del hito → acta con decisión de puesta en servicio
```

### 3.2 Qué se observa en cada escenario

| Componente | Pregunta |
|---|---|
| Aplicación | ¿Errores visibles para el usuario? ¿Cuánto tiempo? ¿Reconexión automática? |
| Base de datos | ¿Nuevo primario correcto? ¿Pérdida de datos? ¿Réplicas reincorporadas? |
| Endpoints / pooler | ¿Redirección y tiempo? |
| DR regional | ¿El standby cluster / la standby de Barcelona siguen al nuevo primario? |
| Backups | ¿El siguiente backup y el archivado continúan desde el nuevo primario/réplica? |
| CDC / integraciones | ¿Se reanudan sin pérdida ni duplicados no gestionados? |
| Monitorización | ¿Alertas correctas (y solo las correctas) a la guardia correcta? ¿Paneles reflejan el estado? |
| SLO | ¿Cuánto presupuesto de errores consumió el evento? |

---

## 4. Plantillas

### 4.1 Ficha de escenario de integración

```text
Escenario:        [ID] — [descripción]
Precondiciones:   [carga, estado inicial]
Acción:           [qué se provoca y cómo]
Criterios:        aplicación [..] · BD [..] · DR [..] · backups [..] · CDC [..] · monitorización [..]
Resultado:        [por componente, tiempos]
Incidencias:      [IDs]
Estado:           Superado / No superado / Superado con observaciones
```

---

## 5. Ejemplo resuelto: integración de la plataforma de Grupo Veltara

### 5.1 Escenarios de extremo a extremo (E6.1)

| ID | Escenario | Sistemas |
|---|---|---|
| IT-01 | Switchover planificado de `pg-catalogo-eu` con carga de navegación y búsquedas | Catálogo, web, DR, backups, monitorización |
| IT-02 | Failover no planificado (apagado abrupto del líder) de `pg-fidelizacion-eu` con compras en curso | Fidelización, TPV, CDC, backups, monitorización |
| IT-03 | Pérdida de una zona completa de UE-1 (todas las máquinas de la zona b) | Todos los clústeres de UE-1, DCS, poolers |
| IT-04 | Corte de comunicaciones de 20 tiendas durante 2 h y recuperación | TPV, inventario (eventos), fidelización |
| IT-05 | Failover de TAR a CPD2 por FSFO con autorizaciones en curso; reinstate | TAR, procesador de tarjetas, backups RMAN, monitorización |
| IT-06 | Restauración completa de `pg-tpv-eu` (RC-03) y reintegración | TPV, Patroni, backups, CDC, monitorización |
| IT-07 | Promoción regional simulada de `pg-catalogo-eu-dr` (UE-2) y failback | Catálogo, endpoints, réplicas MX-1, backups |
| IT-08 | Flujo CDC al DW durante 48 h con un failover intermedio | Catálogo, fidelización, TPV → plataforma de eventos → DW |

### 5.2 Resultados (E6.2, extracto)

| ID | Aplicación | BD / HA | DR | Backups | CDC | Monitorización | Estado |
|---|---|---|---|---|---|---|---|
| IT-01 | 0 errores; escrituras pausadas 6 s | Switchover OK | Standby UE-2 reconectado en 9 s | Siguiente diferencial desde réplica OK | — | Sin alertas (silencio de mantenimiento) ✔ | Superado |
| IT-02 | 0,4 % de compras con reintento; 0 pérdidas | Failover en 27 s, RPO 0 | OK | Archivado continuo sin hueco | **Slot lógico disponible en el nuevo primario (sincronizado); conector reanudado sin pérdida** | `PgSinLider` no se disparó (< 1 min); aviso informativo de cambio de líder ✔ | Superado |
| IT-03 | Errores durante 35 s en 2 de 5 servicios | 3 failovers simultáneos; quórum mantenido con 2 zonas | OK | OK | OK | Alertas agrupadas por zona (1 aviso, no 15) ✔ | Superado con observaciones (ver OB-01) |
| IT-04 | Tiendas sin servicio de fidelización en línea (modo degradado previsto) | — | — | — | Eventos reenviados al recuperar: 41 300 tickets procesados en 9 min; duplicados descartados por idempotencia ✔ | Alerta de cola de reenvío ✔ | Superado |
| IT-05 | Autorizaciones reintentadas vía FAN; 0 rechazadas | FSFO en 41 s; reinstate en 6 min | Barcelona siguió al nuevo primario ✔ | RMAN siguiente desde la nueva standby (CPD1) **tras ajustar el script** (OB-02) | — | `OraDataGuardRetraso` breve ✔ | Superado con observaciones |
| IT-06 | Servicio TPV en modo reenvío de tiendas durante la restauración | Restauración 18 min; réplicas reconstruidas por Patroni | Standby UE-2 reconstruido desde `repo2` | Nueva línea de tiempo respaldada ✔ | Conector recreado y resincronizado desde el punto de restauración (procedimiento RB-CDC-02) | ✔ | Superado |
| IT-07 | Catálogo servido desde UE-2 tras 31 min (decisión simulada incluida) | Promoción OK | — | Backups desde UE-2 a `repo2` ✔ | — | ✔ | Superado |
| IT-08 | — | Failover a las 20 h | — | — | 0 eventos perdidos; 112 duplicados absorbidos por la carga idempotente del DW (S66D3) ✔; retraso máx. 6 min (objetivo ≤ 15 min) | ✔ | Superado |

Observaciones:

- **OB-01** — Dos servicios de aplicación tardaron 35 s en reconectar porque su pool no validaba las conexiones antes de usarlas: corregido en la configuración del pool (validación al préstamo y tiempo de vida máximo); repetido IT-03 con 8 s.
- **OB-02** — El script de backups de TAR apuntaba fijo a `tar_cpd2`: tras el failover, CPD2 era primario y el backup se ejecutó en él. Corregido: el script consulta el Broker y elige la standby síncrona.

### 5.3 Integraciones de datos verificadas (E6.3)

| Flujo | Verificación | Resultado |
|---|---|---|
| Catálogo → web (UE y LATAM, réplicas de lectura) | Retraso de las réplicas de MX-1 < 5 s; latencia de búsqueda desde México | p95 21 ms en servidor, retraso medio 0,8 s ✔ |
| TPV → inventario y fidelización (eventos) | 140 tickets/s durante 1 h; saldo de puntos visible en < 1 min (RF-FID-01) | Mediana 7 s, máximo 38 s ✔ |
| CDC → DW (catálogo, fidelización, TPV) | Retraso ≤ 15 min (RF-DWH-01); conciliación de recuentos diaria | Retraso máx. 6 min; conciliación sin diferencias ✔ |
| Ventas → ERP (lote diario) | Asientos agregados por centro y conciliación de totales | Totales conciliados ✔ (ventas online aún desde VELCORE hasta las oleadas 3–4) |

### 5.4 Preparación operativa (E6.4)

| Elemento | Estado |
|---|---|
| Runbooks (HA, DR, backups, recuperación, CDC) | Publicados y usados en las pruebas; 4 correcciones incorporadas |
| Alertas críticas | Verificadas de extremo a extremo (S76D5 §6.6) |
| Guardias | Rotación PostgreSQL con 3 DBA formados + soporte comercial; guardia Oracle sin cambios |
| Fichas de servicio | Catálogo, fidelización, TPV publicadas (S71D5) |
| SLO | Medidos desde preproducción; paneles listos para producción |
| Formación | Simulacro de failover regional con el equipo de guardia completado |

### 5.5 Desviaciones y riesgos actualizados (E6.5)

| ID | Descripción | Estado |
|---|---|---|
| DV-06 | Espacio de *spool* de pgBackRest insuficiente en `tpv-latam` (fallo de un diferencial) | Corregido: volumen de WAL ampliado; alerta añadida |
| C-01 | DR de LATAM en UE-2 (DPO) | **Dictamen favorable con garantías contractuales** → standby clusters de LATAM en UE-2 creados para fidelización y TPV |
| RK-05 | RPO del ERP a Barcelona con poco margen (4 min 20 s frente a 5 min) | Nuevo riesgo **medio**: alerta específica; evaluar reducir `ARCHIVE_LAG_TARGET` a 180 s (impacto en el número de archivados) |
| RK-02 | Experiencia en PostgreSQL | Rebajado a **bajo-medio** tras las pruebas de integración |

### 5.6 Acta del hito (E6.6)

```text
 REVISIÓN DEL HITO DE INTEGRACIÓN — Plataforma de Datos Grupo Veltara
 Participantes: Plataforma de datos, Operaciones, Desarrollo (web, TPV, fidelización), Integración/DW, CISO, DPO,
                Dir. Comercial, Dir. Marketing, Dir. Operaciones
 Escenarios: 8/8 superados (2 con observaciones corregidas y repetidas)
 Integraciones: verificadas con los niveles de servicio previstos
 Preparación operativa: completa para catálogo, fidelización e ingesta TPV
 DECISIÓN: PUESTA EN SERVICIO APROBADA
   - Catálogo: semana 1 (lectura desde la web en UE y LATAM; el mantenimiento de productos pasa al catálogo nuevo)
   - Fidelización: semana 2 (migración final de saldos con conciliación de Marketing)
   - Ingesta TPV: semana 2–3, por oleadas de tiendas (40 → 150 → 420)
   - Periodo de hipercuidado de 2 semanas por sistema (S73D5)
 Condiciones: aplicar la corrección de OB-01 en todos los servicios de aplicación antes de la oleada 3;
              revisar RK-05 en las pruebas de fallos de S77D2
```

---

## 6. Criterios de calidad del hito

| Criterio | Comprobación |
|---|---|
| Extremo a extremo | Cada escenario observa aplicación, BD, DR, backups, CDC y monitorización |
| Basado en la matriz de resiliencia | Escenarios derivados de S74D2 y de los flujos de integración |
| Carga representativa | Pruebas con tráfico realista, no en vacío |
| Incidencias resueltas | Observaciones corregidas y escenarios repetidos |
| Preparación operativa | Runbooks, alertas, guardias, fichas de servicio y formación verificados |
| Decisión clara | Acta con puesta en servicio, calendario y condiciones |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Probar cada componente por separado y nunca juntos | Fallos de integración descubiertos en producción (scripts con nombres fijos, pools sin validación) |
| Olvidar el CDC en los failovers | Pérdida de cambios en el DW o resincronizaciones completas |
| No comprobar los backups tras un cambio de rol | Backups fallidos o en el primario sin que nadie lo note |
| Pruebas sin carga | Tiempos y comportamientos irreales |
| Validar las alertas solo por existencia | Alertas que no llegan o llegan a quien no debe |
| Poner en servicio todos los sistemas a la vez | Riesgo concentrado; diagnóstico difícil |

---

## 8. Conexión con el resto del proyecto

| Semana | Uso |
|---|---|
| S77 | Pruebas de carga y de fallos formales, auditoría, capacidad y documentación sobre la plataforma integrada |
| Oleadas 3–4 | Mismo marco de integración para pedidos, clientes e inventario |
| S78 | Evidencias de que la plataforma funciona como sistema para la defensa técnica |

---

## 9. Referencias

- Entregables de la semana: S76D1–S76D5 · Implementación: S75D6 · Diseño técnico: S74D6
- Cutover e hipercuidado: S73D5 · Pruebas de failover: S52D3 · Integración con el DW: S66D3
- [PostgreSQL — Logical Replication Failover](https://www.postgresql.org/docs/current/logical-replication-failover.html)
- [Oracle MAA — Application Continuity and client failover](https://www.oracle.com/database/technologies/high-availability/maa.html)
