# Semana 70 · Día 2 — DBA Senior: Clasificación de incidentes

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Clasificación y triaje de incidentes de bases de datos: impacto, urgencia, prioridad y severidad; niveles SEV con criterios objetivos; categorías técnicas; incidentes de integridad de datos y de seguridad (con obligaciones de notificación); reclasificación; clasificación automática de alertas y su relación con los SLO
> **Tecnologías:** Marcos ITIL 4 y prácticas SRE; Alertmanager, PagerDuty/Opsgenie, ServiceNow/Jira SM; PostgreSQL 14–18 y Oracle Database 19c/23ai como origen de los criterios técnicos. Los marcos normativos citados (RGPD, NIS2, DORA) deben interpretarse con los responsables legales y de seguridad de la organización.

---

## 1. Introducción

### 1.1 Definición

La **clasificación** de un incidente es la asignación de atributos que determinan **cómo se responde**: su **severidad** (gravedad del impacto), su **prioridad** (orden de atención), su **categoría** (tipo técnico y servicio afectado) y su **responsable**. El **triaje** es la decisión rápida, al comienzo del incidente, que asigna esos atributos con la información disponible, sabiendo que podrá revisarse.

### 1.2 Propósito

- **Movilizar la respuesta adecuada**: no despertar a diez personas por un aviso menor ni tratar un incidente crítico como un ticket rutinario.
- **Ordenar** la atención cuando hay varios incidentes simultáneos.
- **Activar** procedimientos especiales (comunicación ejecutiva, DR, seguridad, notificación regulatoria).
- **Medir** de forma comparable (incidentes por severidad, cumplimiento de SLA de respuesta).
- **Aprender**: las categorías permiten detectar patrones y problemas recurrentes.

### 1.3 Importancia y contexto

El día 1 describió el proceso de gestión; la clasificación es su **primera decisión** y condiciona todo lo demás (escalamiento, día 4; postmortem, día 5). Una clasificación subjetiva o inconsistente provoca respuestas desproporcionadas, fatiga de las guardias y métricas inútiles. El DBA senior contribuye con **criterios técnicos objetivos** para los incidentes de datos y bases de datos, que suelen tener un impacto transversal.

---

## 2. Fundamentos y conceptos

### 2.1 Impacto, urgencia, prioridad y severidad

| Atributo | Pregunta | Ejemplos de factores |
|---|---|---|
| **Impacto** | ¿Cuánto daño causa? | Usuarios afectados, servicios críticos, pérdida económica, datos en riesgo, cumplimiento, reputación |
| **Urgencia** | ¿Con qué rapidez empeorará o hay que actuar? | Disco que se llena en 20 min, cierre contable hoy, SLA a punto de incumplirse |
| **Prioridad** | ¿En qué orden se atiende? | Combinación de impacto y urgencia (matriz) |
| **Severidad** (SEV) | ¿Qué nivel de respuesta se activa? | Nivel organizativo (SEV1–SEV4) con criterios y procedimientos asociados |

En muchas organizaciones "severidad" y "prioridad" se usan casi como sinónimos; lo importante es que la escala esté **definida, documentada y asociada a acciones concretas**.

### 2.2 Matriz impacto × urgencia (ITIL)

| Impacto \ Urgencia | Alta | Media | Baja |
|---|---|---|---|
| **Alto** (servicio crítico caído, muchos usuarios, datos en riesgo) | P1 | P2 | P3 |
| **Medio** (degradación, un servicio no crítico, grupo de usuarios) | P2 | P3 | P4 |
| **Bajo** (usuario individual, funcionalidad menor, sin impacto visible aún) | P3 | P4 | P5 |

### 2.3 Niveles de severidad con criterios para bases de datos

| Nivel | Definición | Criterios de base de datos (ejemplos) | Respuesta |
|---|---|---|---|
| **SEV1 — Crítico** | Servicio crítico caído o gravemente degradado para la mayoría; riesgo de pérdida o exposición de datos | Primario de producción inaccesible sin failover; corrupción de datos confirmada; pérdida de datos confirmada; exposición de datos personales; caída de la región principal | Aviso inmediato 24×7, coordinador, comunicación ejecutiva, actualizaciones cada 30 min, postmortem obligatorio |
| **SEV2 — Alto** | Degradación significativa o pérdida de redundancia con riesgo inmediato | Latencia p99 > 5× el SLO; failover realizado y sin réplica disponible; replicación detenida en un clúster crítico; backups fallidos > 24 h; disco > 95 % y creciendo | Aviso 24×7 al especialista, coordinador si se prolonga, postmortem habitual |
| **SEV3 — Medio** | Impacto limitado o sin impacto actual con riesgo a medio plazo | Réplica de lectura caída con otras disponibles; retraso de replicación elevado en un sistema no crítico; un trabajo por lotes fallido reintentable | Horario laboral (o siguiente turno), ticket |
| **SEV4 — Bajo** | Sin impacto en el servicio | Aviso informativo, degradación en entorno no productivo, tarea de mantenimiento pendiente | Cola de trabajo normal |

Criterios **observables** (porcentaje de errores, latencia, número de usuarios, estado de la redundancia, datos afectados) permiten clasificar rápido y de forma consistente; términos vagos ("grave", "importante") no.

### 2.4 Categorías técnicas para incidentes de bases de datos

| Categoría | Ejemplos |
|---|---|
| **Disponibilidad** | Instancia caída, no acepta conexiones, failover |
| **Rendimiento** | Latencia, saturación de CPU/E/S, bloqueos, regresión de planes |
| **Capacidad** | Disco lleno (datos, WAL/archivados), conexiones agotadas, memoria (ORA-04031), wraparound de XID |
| **Integridad de datos** | Corrupción física (checksums, ORA-01578), corrupción lógica, datos borrados o modificados por error |
| **Replicación y DR** | Retraso, réplica detenida, slot inactivo, Data Guard con huecos, standby no sincronizada |
| **Backup y recuperación** | Backups fallidos, archivado detenido (ORA-00257), restauración imposible |
| **Seguridad** | Acceso no autorizado, credenciales expuestas, exfiltración, cambios de privilegios no autorizados |
| **Configuración y cambios** | Incidente provocado por un despliegue, parche o cambio de parámetros |
| **Dependencias** | Red, almacenamiento, DNS, DCS (etcd), servicio cloud |

La categoría orienta el diagnóstico (día 3) y el escalamiento (día 4), y permite agregar estadísticas para la gestión de problemas.

---

## 3. Arquitectura del proceso de clasificación

### 3.1 Quién clasifica y cuándo

```text
 Alerta automática ──► severidad inicial por regla (etiquetas)          ┐
 Aviso de usuario/servicio de atención ──► triaje por la mesa de servicio ├─► Coordinador/especialista confirma o ajusta
 Detección por el equipo ──► clasificación al declarar                   ┘        (en los primeros minutos)
                                                                                 └─► Reclasificación durante el incidente
```

| Momento | Responsable | Base de la decisión |
|---|---|---|
| Alerta automática | Reglas de monitorización | Umbrales y servicio afectado |
| Aviso de usuario | Mesa de servicio (L1) | Guía de triaje (preguntas guiadas) |
| Declaración | Guardia/coordinador | Impacto observado |
| Durante el incidente | Coordinador | Nueva información (alcance real, datos afectados) |
| Cierre | Coordinador / gestor del proceso | Impacto final (para métricas y postmortem) |

### 3.2 Principios de clasificación

| Principio | Explicación |
|---|---|
| **Ante la duda, más severidad** | Es más barato rebajar un SEV1 que descubrir tarde que lo era |
| **Clasificar por impacto, no por causa** | Un fallo "pequeño" (un parámetro) puede tener un impacto enorme |
| **Considerar el riesgo inminente** | Pérdida de redundancia o tendencia (disco que se llena) eleva la severidad aunque aún no haya impacto |
| **Los datos son especiales** | Cualquier sospecha razonable de pérdida, corrupción o exposición de datos es al menos SEV2 hasta descartarla |
| **Reclasificar explícitamente** | Anunciar el cambio de severidad y su motivo en el canal y en el ticket |
| **Separar severidad del incidente y de la acción** | Un SEV1 puede requerir una acción pequeña; la severidad mide el impacto |

### 3.3 Relación con SLO y presupuesto de errores

- La severidad puede vincularse al **consumo del presupuesto de errores** (S67D3): un incidente que consume, por ejemplo, más del 20 % del presupuesto mensual en una hora es SEV1/SEV2.
- Las alertas por **tasa de consumo** (*burn rate*) ya llevan implícita una severidad: consumo rápido → aviso inmediato; consumo lento → ticket.

### 3.4 Clasificación automática de alertas

| Elemento | Práctica |
|---|---|
| Etiqueta `severity` en cada regla | `critical` (aviso 24×7), `warning` (ticket/horario laboral), `info` (panel) |
| Etiquetas de servicio y entorno | `service`, `env`: producción frente a no producción cambia la severidad |
| Inhibición | Si el primario está caído, inhibir las alertas derivadas (conexiones de aplicaciones, retraso de réplicas) para no multiplicar avisos |
| Agrupación | Agrupar alertas del mismo clúster/servicio en un solo aviso |
| Enriquecimiento | Enlace al runbook, panel, propietario del servicio |
| Revisión periódica | Avisos críticos que no requirieron acción → rebajar o eliminar |

---

## 4. Funcionamiento interno: casos especiales

### 4.1 Incidentes de integridad de datos

| Situación | Clasificación y particularidades |
|---|---|
| Corrupción física detectada (checksum fallido, ORA-01578, ORA-00600 recurrentes) | SEV1/SEV2 según alcance; **no** ejecutar acciones que sobrescriban evidencias o propaguen la corrupción; verificar réplicas y backups (S52) |
| Borrado o modificación masiva por error | SEV1 si afecta a datos críticos; decisión rápida sobre recuperación (PITR, réplica retrasada, Flashback) antes de que el tiempo complique la recuperación |
| Pérdida de datos confirmada tras failover | Cuantificar (lag en el momento del fallo), informar al negocio |
| Divergencia entre réplicas / sistemas | SEV2 hasta conocer el alcance |

En estos incidentes la **prioridad es no empeorar**: detener procesos que escriben datos erróneos, preservar el estado, elegir el método de recuperación con calma pero sin demora.

### 4.2 Incidentes de seguridad

| Aspecto | Consideración |
|---|---|
| Activación | Se notifica al equipo de seguridad (CSIRT/SOC) y se sigue su procedimiento: contención, erradicación, recuperación, análisis forense |
| Evidencias | Preservar logs de auditoría (S65D3), no reiniciar ni limpiar sin indicación |
| Confidencialidad | Canal restringido; información compartida según necesidad |
| Notificación regulatoria | **RGPD**: violación de seguridad de datos personales notificada a la autoridad de control en un máximo de 72 horas desde que se tiene constancia (salvo improbabilidad de riesgo), y a los afectados si el riesgo es alto. **NIS2** (entidades esenciales e importantes): alerta temprana en 24 horas, notificación en 72 horas e informe final en un mes. **DORA** (sector financiero): plazos propios para incidentes graves de TIC. La clasificación debe identificar pronto si se activan estas obligaciones |

### 4.3 Incidentes simultáneos y priorización

- Si varios incidentes compiten por las mismas personas, el **coordinador de guardia** o el responsable de operaciones prioriza por severidad e impacto de negocio.
- Varios síntomas con la misma causa (por ejemplo, una caída de almacenamiento que afecta a diez bases de datos) se gestionan como **un incidente principal** con incidentes vinculados.

### 4.4 Reclasificación

| Disparador | Ejemplo |
|---|---|
| Alcance mayor del esperado | "Una aplicación lenta" resulta ser todo el clúster → SEV3 a SEV1 |
| Datos implicados | Se detecta que se perdieron transacciones en el failover → SEV2 a SEV1 |
| Mitigación eficaz | Servicio restablecido con redundancia reducida → SEV1 a SEV2 mientras se recupera la réplica |
| Falsa alarma | La alerta era un problema de la sonda → cerrar como no incidente (y corregir la sonda) |

La severidad **final** (máxima alcanzada) es la que se usa en métricas y en la decisión de postmortem.

---

## 5. Conceptos técnicos importantes

### 5.1 Guía de triaje para la mesa de servicio

```text
 1. ¿Qué servicio o aplicación está afectado? ¿Es de producción?
 2. ¿Qué ven los usuarios? (errores, lentitud, datos incorrectos)
 3. ¿Cuántos usuarios o qué porcentaje de operaciones están afectados?
 4. ¿Desde cuándo? ¿Coincide con algún cambio conocido?
 5. ¿Hay posibilidad de datos incorrectos, perdidos o expuestos?   → si sí: mínimo SEV2 y aviso a DBA (y seguridad)
 6. ¿Existe solución temporal para los usuarios?
```

### 5.2 Métricas de calidad de la clasificación

| Métrica | Indica |
|---|---|
| % de incidentes reclasificados | Criterios poco claros o información inicial insuficiente |
| SEV1 detectados tarde (clasificados inicialmente como menores) | Riesgo de infraclasificación |
| Avisos críticos sin acción necesaria | Sobreclasificación / fatiga |
| Distribución por categoría técnica | Áreas de mejora (capacidad, cambios, rendimiento) |
| Cumplimiento del tiempo de respuesta por severidad | Eficacia del proceso |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Definiciones vagas de severidad | Clasificación subjetiva e inconsistente |
| Clasificar por quién informa (un directivo) y no por impacto | Respuestas desproporcionadas |
| Infraclasificar para "no molestar" | Respuesta tardía en incidentes graves |
| No reclasificar al conocer el alcance | Recursos insuficientes o excesivos |
| Todas las alertas como `critical` | Fatiga de guardias; los avisos importantes se ignoran |
| No identificar a tiempo un incidente de seguridad/datos personales | Incumplimiento de plazos de notificación |
| Categorías demasiado numerosas o ambiguas | Estadísticas inútiles |

### 5.4 Clasificación y SLA de respuesta

| Severidad | Reconocimiento | Primera comunicación | Actualizaciones | Postmortem |
|---|---|---|---|---|
| SEV1 | 5 min | 15 min | 30 min | Obligatorio (borrador en 5 días laborables) |
| SEV2 | 15 min | 30 min | 60 min | Habitual |
| SEV3 | 4 h laborables | Al asignar | Diarias | Opcional |
| SEV4 | 2 días laborables | — | — | No |

Valores orientativos: cada organización los fija según sus SLA (semana 71).

---

## 6. Ejemplos ilustrativos

### 6.1 Árbol de decisión de severidad para incidentes de base de datos

```text
 ¿Hay sospecha de pérdida, corrupción o exposición de datos?
   ├─ Sí → ¿Confirmada o afecta a datos críticos/personales? ── Sí → SEV1 (+ seguridad/legal si exposición)
   │                                                        └─ No → SEV2 hasta descartarlo
   └─ No → ¿El servicio de producción está caído o > X % de operaciones fallan?
             ├─ Sí → SEV1
             └─ No → ¿Degradación severa (latencia > 5× SLO) o pérdida total de redundancia en sistema crítico?
                       ├─ Sí → SEV2
                       └─ No → ¿Riesgo de impacto en < 24 h (disco, backups, replicación)?
                                 ├─ Sí → SEV3 (SEV2 si el plazo es < 1 h)
                                 └─ No → SEV4
```

**Qué representa:** criterios objetivos y ordenados (datos primero, luego disponibilidad, rendimiento y riesgo) que permiten a cualquier guardia clasificar en segundos y de forma consistente.

### 6.2 Severidad en las reglas de alerta y enrutamiento (Alertmanager)

```yaml
# Reglas (fragmento)
- alert: PgPrimarioNoDisponible
  expr: pg_up{role="primary", env="prod"} == 0
  for: 1m
  labels: { severity: critical, category: availability, team: dba }
- alert: PgReplicacionRetrasada
  expr: pg_replication_lag_seconds{env="prod"} > 300
  for: 10m
  labels: { severity: warning, category: replication, team: dba }
- alert: PgXidWraparoundRiesgo
  expr: pg_database_xid_age{env="prod"} > 1.2e9
  for: 15m
  labels: { severity: critical, category: capacity, team: dba }
```

```yaml
# alertmanager.yml (fragmento)
route:
  receiver: tickets
  group_by: [alertname, cluster, service]
  routes:
    - matchers: [ 'severity="critical"', 'env="prod"' ]
      receiver: pagerduty-dba
    - matchers: [ 'severity="warning"' ]
      receiver: tickets
inhibit_rules:
  - source_matchers: [ 'alertname="PgPrimarioNoDisponible"' ]
    target_matchers: [ 'category="replication"' ]
    equal: [ cluster ]
```

**Qué representa:** la severidad inicial la asigna la propia regla; el enrutamiento convierte `critical` de producción en aviso inmediato y `warning` en ticket; la inhibición evita que la caída del primario genere además avisos de replicación del mismo clúster. Nombres de métricas ilustrativos (dependen del exporter).

### 6.3 Clasificación de casos reales

| Caso | Severidad | Categoría | Justificación |
|---|---|---|---|
| Primario PostgreSQL caído, Patroni promueve réplica en 20 s, sin réplica restante | SEV2 | Disponibilidad | Servicio restablecido, pero sin redundancia en sistema crítico |
| `DELETE` sin `WHERE` en tabla de clientes en producción | SEV1 | Integridad de datos | Pérdida de datos críticos; recuperación urgente (PITR/Flashback) |
| ORA-00257 (archivador detenido) en producción: sesiones bloqueadas en commit | SEV1 | Capacidad / backup | Escrituras detenidas |
| Slot de replicación inactivo; `pg_wal` al 70 % y creciendo 5 %/h | SEV3 → SEV2 si se acelera | Capacidad / replicación | Riesgo de llenar el disco en horas |
| Consulta de informes lenta para un usuario | SEV4 | Rendimiento | Sin impacto general |
| Credenciales de la base de datos publicadas en un repositorio público | SEV1 | Seguridad | Posible acceso no autorizado; rotación y análisis inmediatos; evaluar notificación |
| Standby de Data Guard con 3 h de retraso en sistema crítico | SEV2 | Replicación y DR | RPO comprometido ante desastre |

**Qué representa:** la aplicación de los criterios: la severidad depende del impacto y del riesgo, no de lo "técnicamente interesante" del fallo.

### 6.4 Registro de reclasificación

```text
 [10:12 UTC] RECLASIFICACIÓN INC-2026-1215-03: SEV3 → SEV1
 Motivo: la lentitud inicialmente limitada a informes afecta a todo el clúster pg-erp; 35 % de transacciones de pedidos
         superan el timeout. Se nombra coordinador (A. Ruiz) y se inicia comunicación a interesados cada 30 min.
```

**Qué representa:** el cambio de severidad anunciado formalmente con su motivo y las acciones que activa.

---

## 7. Clasificación de incidentes en PostgreSQL y Oracle: señales técnicas

| Señal | PostgreSQL | Oracle | Severidad orientativa (producción) |
|---|---|---|---|
| Instancia caída / no acepta conexiones | `pg_up == 0`, `FATAL: the database system is ...` | Instancia caída, ORA-12514/12541 en clientes | SEV1 (si no hay failover) |
| Escrituras detenidas | Disco de `pg_wal` lleno (`PANIC: could not write`) | ORA-00257 archivador detenido | SEV1 |
| Corrupción | Errores de checksum, `invalid page in block` | ORA-01578, ORA-00600 recurrentes | SEV1/SEV2 |
| Riesgo de wraparound | `age(datfrozenxid)` cercano a 2.000 millones; avisos `WARNING: database must be vacuumed` | — (no aplica) | SEV2/SEV1 |
| Memoria compartida | `out of shared memory` (bloqueos) | ORA-04031 | SEV2 |
| Lecturas fallidas por *undo* | — | ORA-01555 | SEV3/SEV2 según proceso |
| Replicación | Retraso, slot inactivo | Huecos de Data Guard, `apply lag` | SEV2/SEV3 |

---

## 8. Enfoque profesional DBA

- **Definir criterios objetivos** de severidad para incidentes de bases de datos y acordarlos con operaciones y negocio.
- **Tratar los datos como especiales**: cualquier sospecha de pérdida, corrupción o exposición sube la severidad.
- **Clasificar por impacto y riesgo**, no por causa; ante la duda, más severidad.
- **Reclasificar** explícitamente al conocer el alcance real.
- **Etiquetar las alertas** con severidad y categoría, y revisar su calidad periódicamente.
- **Detectar pronto** los incidentes de seguridad y sus obligaciones de notificación.
- **Usar las categorías** para alimentar la gestión de problemas y la planificación de capacidad.

---

## 9. Consideraciones técnicas

- **Las escalas de severidad** solo funcionan si cada nivel tiene acciones asociadas.
- **La severidad final** (máxima) se usa en métricas y en la decisión de postmortem.
- **Los incidentes con datos personales** pueden tener plazos legales de notificación (RGPD 72 h; NIS2 24/72 h).
- **La inhibición y agrupación** de alertas evitan avisos duplicados.
- **Los SLA de respuesta** por severidad deben ser alcanzables con la organización de guardias real.

---

## 10. Resumen conceptual

- **Clasificar** = asignar severidad, prioridad, categoría y responsable; **triaje** = decisión inicial revisable.
- **Impacto × urgencia → prioridad**; **severidad** SEV1–SEV4 con criterios observables y respuesta asociada.
- **Categorías** técnicas (disponibilidad, rendimiento, capacidad, integridad, replicación, backup, seguridad, cambios, dependencias).
- **Principios**: ante la duda más severidad, por impacto no por causa, riesgo inminente cuenta, datos especiales, reclasificar explícitamente.
- **Casos especiales**: integridad de datos (no empeorar), seguridad (procedimiento y notificación regulatoria), incidentes simultáneos.
- **Automatización**: severidad en las alertas, enrutamiento, inhibición, agrupación; métricas de calidad de la clasificación.

---

## 11. Referencias y documentación

- [Google SRE Workbook — Incident Response](https://sre.google/workbook/incident-response/)
- [PagerDuty — Severity Levels](https://response.pagerduty.com/before/severity_levels/)
- [Prometheus Alertmanager — Configuration (routing, inhibition)](https://prometheus.io/docs/alerting/latest/configuration/)
- AXELOS. *ITIL 4: Incident Management Practice Guide*
- [Reglamento (UE) 2016/679 (RGPD), artículos 33 y 34](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Directiva (UE) 2022/2555 (NIS2), artículo 23](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- [PostgreSQL — Routine Vacuuming (prevención del wraparound)](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [Oracle Database Error Messages 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
