# Semana 70 · Día 5 — DBA Senior: Postmortem

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** El postmortem como cierre del ciclo de gestión de incidentes: criterios de activación, roles, reconstrucción de la cronología a partir de datos, análisis sistémico (más allá de la "causa raíz"), cuantificación del impacto, facilitación de la reunión, acciones y su seguimiento, revisión y publicación, y aprendizaje agregado entre incidentes
> **Tecnologías:** Prácticas SRE y de ingeniería de la resiliencia; herramientas de tickets y documentación (Jira, ServiceNow, Confluence/wiki); fuentes de evidencias de PostgreSQL 14–18 y Oracle Database 19c/23ai (logs, `pg_stat_*`, ASH/AWR, ADR). Complementa S52D5 (lecciones aprendidas: cultura sin culpa, 5 porqués, Ishikawa, plantilla de informe).

---

## 1. Introducción

### 1.1 Definición

Un **postmortem** (o revisión post-incidente) es un análisis estructurado y documentado de un incidente, realizado después de su resolución, cuyo objetivo es **entender cómo y por qué ocurrió, cómo se respondió y qué cambiar** para reducir la probabilidad de que se repita o su impacto si se repite. No busca culpables: busca mejorar el sistema (tecnología, procesos y organización).

### 1.2 Propósito

- **Comprender** el incidente en profundidad: desencadenantes, factores contribuyentes, condiciones latentes.
- **Evaluar la respuesta**: detección, clasificación, diagnóstico, escalamiento, comunicación (días 1–4).
- **Definir acciones** concretas, priorizadas y con responsable.
- **Compartir el aprendizaje** con la organización.
- **Detectar tendencias** entre incidentes.

### 1.3 Importancia y contexto

La semana 52 (S52D5) introdujo las lecciones aprendidas en el contexto de backups, DR y alta disponibilidad: cultura sin culpa, técnicas de análisis (5 porqués, Ishikawa) y plantilla de informe. Esta lección sitúa el postmortem **dentro del proceso de gestión de incidentes** y profundiza en lo que distingue un postmortem de nivel senior: cronología basada en evidencias, análisis sistémico, cuantificación rigurosa del impacto, facilitación, calidad y seguimiento de las acciones, y aprendizaje a escala de la organización.

---

## 2. Fundamentos y conceptos

### 2.1 Cuándo hacer un postmortem

| Criterio | Ejemplo |
|---|---|
| Severidad | Todo SEV1; SEV2 según política (día 2) |
| Pérdida o corrupción de datos | Cualquier cantidad confirmada |
| Incumplimiento de SLA/SLO | Consumo relevante del presupuesto de errores (S67D3) |
| Intervención manual extraordinaria | Restauración, failover manual, rollback de emergencia |
| Detección por clientes antes que por monitorización | Fallo de la observabilidad |
| Incidentes repetidos | Misma causa que uno anterior |
| Cuasi incidentes (*near misses*) | Un disco llegó al 99 % y se salvó por casualidad |
| Solicitud de un interesado | Dirección, equipo afectado |

Los **cuasi incidentes** son especialmente valiosos: enseñan sin el coste de un incidente real.

### 2.2 Más allá de la "causa raíz"

En sistemas complejos rara vez hay una única causa. Un enfoque sistémico distingue:

| Concepto | Descripción | Ejemplo |
|---|---|---|
| **Desencadenante** | Lo que inició el incidente | Despliegue que abría transacciones sin cerrarlas |
| **Factores contribuyentes** | Condiciones que permitieron o agravaron el impacto | Sin `idle_in_transaction_session_timeout`; pool sin límite por servicio; prueba de carga sin ese caso |
| **Condiciones latentes** | Debilidades presentes desde hace tiempo | Alertas de conexiones con umbral al 98 % (sin margen) |
| **Factores de mitigación** | Lo que limitó el impacto | Reversión rápida gracias a despliegues automatizados |
| **Factores organizativos** | Presión de plazos, conocimiento concentrado, responsabilidades difusas | El único revisor de cambios de base de datos estaba de vacaciones |

**Modelo del queso suizo** (Reason): las defensas son capas con agujeros; el incidente ocurre cuando los agujeros se alinean. Las acciones deben reforzar **varias capas**, no solo tapar el agujero del desencadenante.

### 2.3 Enfoques de análisis

| Enfoque | Idea | Cuándo |
|---|---|---|
| 5 porqués / Ishikawa (S52D5) | Cadena causal / categorías de causas | Incidentes sencillos; punto de partida |
| **Análisis de la cronología** | Reconstruir qué se sabía y qué se decidió en cada momento | Siempre |
| **"Segunda historia"** | Entender por qué las acciones tenían sentido para quien las hizo con la información disponible, en lugar de juzgar con lo que se sabe después | Errores humanos aparentes |
| **Análisis sistémico (p. ej. CAST/STAMP)** | Controles y bucles de realimentación que fallaron en el sistema sociotécnico | Incidentes complejos o recurrentes |
| **Safety-II** | Estudiar también por qué las cosas suelen salir bien (adaptaciones de las personas) | Mejora de la resiliencia |

### 2.4 Sesgos a evitar

| Sesgo | Manifestación | Contramedida |
|---|---|---|
| **Retrospectiva** (*hindsight bias*) | "Era obvio que el parámetro estaba mal" | Reconstruir lo que se sabía en cada momento |
| **Resultado** (*outcome bias*) | Juzgar una decisión por su resultado y no por su razonabilidad | Valorar las decisiones con la información disponible |
| **Atribución a la persona** | "Error humano" como conclusión | El error humano es el punto de partida del análisis, no su final |
| **Contrafactuales** | "Si hubiera revisado X..." | Preguntar qué hacía difícil revisarlo |
| **Causa única** | Detener el análisis en la primera causa | Buscar factores contribuyentes y latentes |

---

## 3. Arquitectura del proceso de postmortem

### 3.1 Fases y plazos

```text
 Incidente cerrado
   │ D+0      Decisión de postmortem; se asigna responsable (autor) y facilitador; se preservan evidencias
   │ D+1..3   Recopilación: cronología con fuentes, datos de impacto, entrevistas breves a participantes
   │ D+3..5   Borrador del informe (hechos y análisis preliminar)
   │ D+5..10  Reunión de revisión (facilitada); acuerdo sobre factores y acciones
   │ D+10     Informe aprobado y publicado; acciones registradas en el sistema de seguimiento
   │ D+30..90 Seguimiento de acciones; verificación de eficacia; cierre del postmortem
```

Plazos orientativos: el análisis pierde calidad si se retrasa (la memoria se desvanece, los logs rotan, las métricas se agregan).

### 3.2 Roles

| Rol | Responsabilidad |
|---|---|
| **Autor / responsable del postmortem** | Recopila datos, redacta el borrador, coordina las acciones (a menudo el coordinador del incidente o un especialista implicado) |
| **Facilitador** | Conduce la reunión de forma neutral; protege la cultura sin culpa; no tiene por qué haber participado en el incidente |
| **Participantes** | Quienes intervinieron en el incidente y en los sistemas afectados |
| **Revisor / aprobador** | Valida la calidad del análisis y de las acciones (responsable técnico, comité de fiabilidad) |
| **Propietarios de acciones** | Ejecutan las acciones en el plazo acordado |
| **Patrocinador** | Dirección que asegura los recursos para las acciones relevantes |

### 3.3 Estructura del informe (ampliación de S52D5)

| Sección | Contenido de nivel senior |
|---|---|
| Resumen ejecutivo | 4–6 líneas: qué pasó, impacto, causa principal, acciones clave |
| Impacto cuantificado | Duración por fase, usuarios/operaciones afectados, datos perdidos o corregidos, SLO/presupuesto de errores consumido, coste estimado, obligaciones regulatorias |
| Cronología con fuentes | Hora UTC, evento, fuente (log, métrica, chat), decisión y razonamiento |
| Métricas de respuesta | MTTD, MTTA, MTTM, MTTR (día 1); tiempos de escalamiento (día 4) |
| Análisis | Desencadenante, factores contribuyentes, condiciones latentes, factores de mitigación; diagrama si ayuda |
| Evaluación de la respuesta | Detección, clasificación, diagnóstico, escalamiento, comunicación: qué funcionó y qué no |
| Acciones | Tipo, prioridad, propietario, fecha, criterio de verificación |
| Lecciones y preguntas abiertas | Lo que aún no se entiende |
| Anexos | Gráficas, consultas, extractos de logs, enlaces a evidencias |

### 3.4 Clasificación de las acciones

| Tipo | Objetivo | Ejemplo de base de datos |
|---|---|---|
| **Prevenir** | Que no vuelva a ocurrir | `idle_in_transaction_session_timeout`; revisión de cambios de esquema |
| **Detectar** | Detectar antes | Alerta de sesiones `idle in transaction` > 2 min |
| **Mitigar** | Reducir impacto o tiempo | Runbook de terminación selectiva; reserva de conexiones administrativas |
| **Responder** | Mejorar el proceso de respuesta | Actualizar la matriz de escalamiento; formación en coordinación |
| **Aprender** | Investigar lo pendiente | Prueba de carga con transacciones abiertas |

Siguiendo la jerarquía de controles (S52D5): preferir **eliminación/automatización/diseño** frente a "formar" o "tener más cuidado".

---

## 4. Funcionamiento interno: construir un buen postmortem

### 4.1 Reconstrucción de la cronología a partir de datos

| Fuente | Aporta |
|---|---|
| Alertas y avisos (Alertmanager, PagerDuty) | Detección, reconocimiento, escalamientos |
| Canal del incidente y cronología del escriba | Decisiones y razonamientos |
| Métricas (Prometheus/Grafana, OEM, cloud) | Inicio real del impacto (a menudo antes de la alerta), evolución, recuperación |
| Logs de PostgreSQL | Errores, conexiones, bloqueos (`log_lock_waits`), consultas lentas, checkpoints, reinicios |
| Oracle: alert log, ADR, ASH/AWR | Errores, incidentes internos, actividad por segundo, cambios de plan |
| Logs de Patroni/operadores/Data Guard Broker | Failovers, cambios de rol |
| CI/CD y gestión de cambios | Despliegues y cambios previos |
| Auditoría (pgaudit, Unified Auditing) | Acciones realizadas durante la respuesta |
| Sistemas de tickets y correo | Avisos de usuarios, comunicación |

Normalizar todas las horas a **UTC** y anotar la **fuente** de cada entrada; distinguir entre el momento en que algo ocurrió y el momento en que alguien lo supo.

### 4.2 Cuantificación del impacto

| Dimensión | Cómo medirla |
|---|---|
| Duración | Inicio del impacto (métricas) → mitigación → resolución |
| Operaciones afectadas | Errores y timeouts de las aplicaciones; sondas sintéticas; `pg_stat_database` (`xact_rollback`), logs |
| Usuarios afectados | Analítica de la aplicación, sesiones |
| Datos | Transacciones perdidas (retraso de replicación en el failover, S67D2), filas corregidas, registros reconciliados |
| SLO | Minutos de indisponibilidad / presupuesto de errores consumido |
| Económico | Ventas no realizadas, penalizaciones, horas de trabajo |
| Regulatorio | Notificaciones realizadas (día 2) |

Un impacto cuantificado con rigor da credibilidad al postmortem y permite priorizar las acciones frente a otros trabajos.

### 4.3 La reunión de revisión

```text
 Duración: 45–90 min. Asistentes: participantes del incidente + propietarios de sistemas afectados + facilitador.
 1. Recordatorio de normas (sin culpa, centrado en sistemas)                         5 min
 2. Recorrido por la cronología (hechos), con aportaciones de cada participante      20–30 min
    "¿Qué sabías en ese momento? ¿Qué te llevó a decidir eso? ¿Qué te habría ayudado?"
 3. Factores contribuyentes y condiciones latentes                                   15–20 min
 4. Qué funcionó bien (para conservarlo)                                             5 min
 5. Acciones: propuesta, priorización, propietarios, fechas                          15 min
 6. Cierre: preguntas abiertas, siguientes pasos                                     5 min
```

El facilitador evita el lenguaje acusatorio ("¿por qué no hiciste...?") y lo sustituye por preguntas sobre el sistema ("¿qué hacía difícil detectar...?").

### 4.4 Seguimiento de acciones

| Práctica | Detalle |
|---|---|
| Registro en el sistema de trabajo del equipo | No en el documento del postmortem únicamente |
| Prioridad explícita y fecha | Acciones críticas con plazo corto (por ejemplo, 30 días) |
| Criterio de verificación | Cómo se comprobará que la acción es eficaz (prueba, simulacro, métrica) |
| Revisión periódica | Revisión de acciones abiertas en la reunión operativa semanal/mensual |
| Escalamiento de acciones vencidas | A la dirección si bloquean la fiabilidad |
| Cierre del postmortem | Solo cuando las acciones críticas están completadas y verificadas |

Indicador clave: **porcentaje de acciones completadas a tiempo**; un postmortem con acciones abandonadas genera cinismo y no evita repeticiones.

---

## 5. Conceptos técnicos importantes

### 5.1 Aprendizaje agregado

| Práctica | Descripción |
|---|---|
| Etiquetado de postmortems | Por categoría técnica (día 2), servicio, tipo de desencadenante (cambio, capacidad, dependencia), factor contribuyente |
| Revisión de tendencias | Trimestral: categorías más frecuentes, incidentes repetidos, tiempos de respuesta |
| Temas transversales | Acciones de mayor alcance cuando varios incidentes comparten factores (por ejemplo, "cambios de esquema sin revisión") |
| Biblioteca consultable | Postmortems accesibles y buscables; lectura recomendada para nuevas incorporaciones |
| Simulacros basados en incidentes reales | Ejercicios de respuesta (día 6 del calendario) |
| Postmortems de cuasi incidentes | Formato ligero |

### 5.2 Publicación y audiencia

| Audiencia | Formato |
|---|---|
| Equipo técnico | Informe completo con detalles técnicos |
| Organización de ingeniería | Informe completo o resumen; difusión en canales internos |
| Dirección | Resumen ejecutivo con impacto, causas y acciones clave |
| Clientes (si procede) | Informe externo revisado (sin datos sensibles ni detalles de seguridad), centrado en impacto y medidas |
| Reguladores | Según requisitos (contenido y plazos definidos por la norma) |

Los incidentes de **seguridad** se publican con restricciones (información sensible sobre vulnerabilidades).

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Postmortem tardío | Datos y memoria perdidos |
| Conclusión "error humano" | Ninguna mejora sistémica; miedo a reportar |
| Cronología sin fuentes | Debates sobre hechos en lugar de análisis |
| Impacto no cuantificado | Acciones mal priorizadas |
| Demasiadas acciones o acciones vagas | Ninguna se completa ("mejorar la monitorización") |
| Acciones sin propietario ni fecha | Abandono |
| No revisar la respuesta (solo la causa) | Se repiten problemas de detección, escalamiento o comunicación |
| No compartir | El mismo error ocurre en otro equipo |
| Postmortem como trámite | Documento sin aprendizaje real |

### 5.4 Indicadores del programa de postmortems

| Indicador | Objetivo orientativo |
|---|---|
| % de incidentes elegibles con postmortem | 100 % de SEV1 |
| Tiempo hasta la publicación | ≤ 10 días laborables |
| % de acciones completadas a tiempo | > 80 % |
| Incidentes repetidos (misma causa) | Tendencia descendente |
| MTTD/MTTR por trimestre | Tendencia descendente |
| Cuasi incidentes reportados | Tendencia ascendente (indica cultura de reporte sana) |

---

## 6. Ejemplos ilustrativos

### 6.1 Resumen ejecutivo y cuantificación del impacto

```text
 POSTMORTEM INC-2026-1215-01 — Agotamiento de conexiones en pg-erp (SEV1)
 Resumen: El 15/12/2026 entre las 09:35 y las 10:03 UTC (28 min), el 40 % de las operaciones de la aplicación de pedidos
 falló porque una nueva versión de pedidos-api dejaba transacciones abiertas tras un error de validación, agotando las
 conexiones de PostgreSQL. Se mitigó terminando las sesiones ociosas en transacción y revirtiendo el despliegue.
 No hubo pérdida de datos. Acciones clave: límites de tiempo para transacciones ociosas, límites de conexiones por servicio
 en el pooler y prueba automatizada del caso de error.

 Impacto:
   Duración del impacto ........ 28 min (detección 3 min, mitigación 25 min)
   Operaciones fallidas ........ ~18 400 peticiones de pedidos (sondas y logs de la API); ~2 300 pedidos no completados,
                                 de los cuales ~1 900 se reintentaron con éxito en las 2 h siguientes
   Datos ....................... sin pérdida ni corrupción (transacciones abiertas revertidas)
   SLO disponibilidad pedidos .. 99,95 % mensual → consumido el ~52 % del presupuesto de errores del mes (28 min × 40 % ≈ 11,2 de 21,6 min)
   Estimación económica ........ ~400 pedidos perdidos × ticket medio
```

**Qué representa:** un resumen comprensible para la dirección y una cuantificación con fuentes que justifica la prioridad de las acciones.

### 6.2 Reconstrucción del inicio real del impacto con datos

```sql
-- PostgreSQL: evolución de sesiones por estado (si se guardan instantáneas periódicas de pg_stat_activity)
SELECT date_trunc('minute', momento) AS minuto,
       count(*) FILTER (WHERE state = 'idle in transaction') AS idle_in_tx,
       count(*) AS total
FROM   dba.historico_actividad
WHERE  momento BETWEEN '2026-12-15 09:20+00' AND '2026-12-15 10:10+00'
GROUP  BY 1 ORDER BY 1;
```

```bash
# Errores de conexión en el log del servidor por minuto
grep -h "too many clients\|remaining connection slots" /var/lib/pgsql/17/data/log/postgresql-2026-12-15*.log \
  | cut -c1-16 | sort | uniq -c
```

```sql
-- Oracle (equivalente con ASH/AWR, Diagnostics Pack): sesiones por minuto durante el incidente
SELECT TRUNC(sample_time, 'MI') AS minuto, COUNT(*) / 6 AS sesiones_activas_medias, wait_class
FROM   dba_hist_active_sess_history
WHERE  sample_time BETWEEN TIMESTAMP '2026-12-15 09:20:00' AND TIMESTAMP '2026-12-15 10:10:00'
GROUP  BY TRUNC(sample_time, 'MI'), wait_class ORDER BY 1;
```

**Qué representa:** el inicio real del impacto suele ser anterior a la alerta: los datos muestran que las sesiones `idle in transaction` empezaron a crecer a las 09:31 (un minuto después del despliegue), los errores a las 09:35 y la alerta a las 09:38; ese intervalo es el MTTD real y fundamenta una acción de detección. (En `DBA_HIST_ACTIVE_SESS_HISTORY` hay una muestra cada 10 segundos, es decir, 6 por minuto: por eso se divide entre 6 para obtener la media de sesiones activas del minuto.)

### 6.3 Análisis de factores (queso suizo)

```text
 Capa de defensa                  Agujero en este incidente                         Acción
 Diseño de la aplicación          Error de validación no cerraba la transacción      Corrección + patrón de gestión de transacciones (Prevenir)
 Pruebas                          Sin prueba del camino de error con BD real         Prueba de integración del caso (Prevenir)
 Revisión de cambios              Cambio clasificado como menor, sin revisión DBA    Criterios de revisión para cambios con acceso a BD (Prevenir)
 Configuración de la BD           Sin idle_in_transaction_session_timeout            Parámetro a 5 min para el rol de la API (Prevenir/Mitigar)
 Pooler                           Sin límite de conexiones por servicio              max_user_connections en PgBouncer (Mitigar)
 Monitorización                   Alerta al 98 % de conexiones; sin alerta de idle   Umbral 85 % + alerta idle in transaction (Detectar)
 Respuesta                        Evidencias capturadas tarde (09:52)               Script de evidencias en el runbook del aviso (Responder)
 Qué funcionó bien                Reversión del despliegue en 7 min; comunicación cada 15 min
```

**Qué representa:** en lugar de una única "causa raíz", el análisis identifica cada capa de defensa que falló y define acciones en varias de ellas; también registra lo que funcionó para conservarlo.

### 6.4 Registro de acciones con verificación

| ID | Tipo | Acción | Propietario | Fecha | Verificación |
|---|---|---|---|---|---|
| A1 | Prevenir | Corregir el manejo de transacciones en pedidos-api | Equipo Pedidos | 19/12 | Prueba de integración en CI que falla sin la corrección |
| A2 | Prevenir/Mitigar | `ALTER ROLE pedidos_api SET idle_in_transaction_session_timeout = '5min'` | DBA | 18/12 | Prueba en preproducción: sesión ociosa terminada a los 5 min |
| A3 | Mitigar | Límite de conexiones por usuario en PgBouncer | DBA | 08/01 | Prueba de carga: un servicio no puede consumir > 40 % de las conexiones |
| A4 | Detectar | Alerta `idle in transaction` > 2 min y conexiones > 85 % | DBA | 22/12 | Alerta disparada en simulacro |
| A5 | Responder | Script de evidencias enlazado en el runbook y ejecutable desde el aviso | DBA | 15/01 | Simulacro del 20/01 |
| A6 | Prevenir | Criterios de revisión DBA en la gestión de cambios (semana 71) | Responsable de cambios | 31/01 | Auditoría de cambios de febrero |

**Qué representa:** acciones específicas, de varios tipos, con propietario, fecha y un **criterio de verificación** objetivo; el postmortem se cierra cuando A1–A4 están verificadas.

### 6.5 Revisión trimestral de tendencias

```text
 Postmortems T4 2026 (plataforma de bases de datos): 9 (SEV1: 3, SEV2: 6)
 Por desencadenante:   cambios de aplicación 4 · capacidad 2 · dependencias (almacenamiento/red) 2 · producto (ORA-00600) 1
 Factor recurrente:    5 de 9 con "cambio sin revisión de impacto en BD"  → iniciativa transversal: revisión de cambios
 Detección:            3 de 9 detectados primero por usuarios            → revisar cobertura de sondas sintéticas
 MTTD mediano: 6 min (T3: 11 min) · MTTM mediano: 34 min (T3: 52 min)
 Acciones: 41 definidas, 33 completadas a tiempo (80 %), 3 vencidas (escaladas al comité de fiabilidad)
```

**Qué representa:** el valor de los postmortems se multiplica al agregarlos: los factores recurrentes justifican iniciativas transversales (en este caso, integrar la revisión de base de datos en la gestión de cambios) y las métricas muestran si la respuesta mejora.

---

## 7. Evidencias para postmortems en PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Actividad histórica por segundo/minuto | Instantáneas propias de `pg_stat_activity`, muestreo de esperas (extensiones/herramientas) | ASH en memoria y `DBA_HIST_ACTIVE_SESS_HISTORY` (Diagnostics Pack) |
| Rendimiento por periodo | Instantáneas de `pg_stat_statements` | AWR, informes comparativos |
| Errores | Log del servidor (`log_line_prefix` con hora, pid, usuario, aplicación) | Alert log, ADR (incidentes) |
| Cambios de configuración | Log (`parameter ... changed`), control de versiones de la configuración | `DBA_HIST_PARAMETER`, alert log |
| Cambios de rol / failover | Logs de Patroni/operador | Logs del Broker, alert log |
| Acciones de usuarios | pgaudit, logs de conexión | Unified Auditing |
| Retención | Configurar rotación de logs suficiente | `DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS` (retención de AWR) |

La **retención** de estas fuentes debe superar el plazo del postmortem (por ejemplo, ≥ 30 días): si los logs rotan en 7 días, un postmortem a D+10 llega tarde.

---

## 8. Enfoque profesional DBA

- **Activar postmortems** según criterios claros, incluidos los cuasi incidentes.
- **Construir la cronología con datos** y fuentes; distinguir cuándo ocurrió algo y cuándo se supo.
- **Cuantificar el impacto** con rigor (operaciones, datos, SLO, coste).
- **Analizar de forma sistémica**: desencadenante, factores contribuyentes, condiciones latentes, factores organizativos; evitar sesgos.
- **Facilitar reuniones** sin culpa y centradas en el sistema.
- **Definir pocas acciones de calidad**, de varios tipos, con propietario, fecha y verificación; hacer el seguimiento hasta cerrarlas.
- **Agregar y compartir** el aprendizaje entre incidentes y equipos.
- **Asegurar la retención** de las evidencias necesarias.

---

## 9. Consideraciones técnicas

- **El retraso** degrada la calidad del postmortem (memoria, logs, métricas).
- **La retención de logs, ASH/AWR e instantáneas** debe cubrir el plazo del análisis.
- **ASH/AWR** requieren Diagnostics Pack en Oracle.
- **Los postmortems de seguridad** se publican con restricciones.
- **Las acciones sin verificación** no garantizan la mejora.
- **El "error humano"** es el inicio del análisis, no la conclusión.

---

## 10. Resumen conceptual

- **Postmortem**: análisis estructurado y sin culpa para entender un incidente, evaluar la respuesta y mejorar el sistema.
- **Activación**: SEV1/SEV2, pérdida de datos, incumplimiento de SLO, intervención extraordinaria, detección por clientes, repeticiones, **cuasi incidentes**.
- **Análisis sistémico**: desencadenante, factores contribuyentes, condiciones latentes, factores de mitigación y organizativos; **queso suizo**; "segunda historia"; control de sesgos.
- **Proceso**: plazos, roles (autor, facilitador, aprobador, propietarios), cronología con fuentes, impacto cuantificado, reunión facilitada.
- **Acciones**: prevenir, detectar, mitigar, responder, aprender; con propietario, fecha y verificación; seguimiento hasta el cierre.
- **Aprendizaje agregado**: etiquetado, tendencias, temas transversales, biblioteca y simulacros.

---

## 11. Referencias y documentación

- [Google SRE Book — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)
- [PagerDuty — Postmortem Documentation](https://postmortems.pagerduty.com/)
- Reason, J. *Managing the Risks of Organizational Accidents* (Ashgate, 1997) — modelo del queso suizo
- Dekker, S. *The Field Guide to Understanding 'Human Error'* (CRC Press, 3.ª ed., 2014)
- Leveson, N. *CAST Handbook: How to Learn More from Incidents and Accidents* (MIT, 2019)
- [PostgreSQL — Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Oracle Database Performance Tuning Guide 19c — AWR y ASH](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
