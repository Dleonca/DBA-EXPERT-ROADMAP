# Semana 77 · Día 6 — Proyecto final: Simulacro empresarial (hito de integración)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** guía del **hito de integración de la semana 77**. No introduce teoría nueva: integra las pruebas de carga (S77D1), las pruebas de fallos (S77D2), la auditoría (S77D3), la capacidad (S77D4) y la documentación (S77D5) en un **ejercicio completo con toda la organización**, sin aviso previo de los incidentes, aplicando la gestión de incidentes de la semana 70.
> **Caso:** Grupo Veltara (empresa ficticia, S74D1).

---

## 1. Objetivo del hito

Comprobar que **personas, procesos y tecnología** responden juntos a una situación empresarial realista y exigente:

- la plataforma soporta una **campaña de alta demanda** mientras ocurren **fallos y un incidente de seguridad**;
- la organización **detecta, clasifica, escala, comunica, decide y recupera** según los procedimientos (S70D1–D5);
- la **documentación** (runbooks, fichas de servicio, matriz de escalamiento) se usa y funciona (S77D5);
- se obtienen **lecciones** y una decisión de **preparación** para las oleadas 3–4 y el primer Black Friday en la nueva plataforma.

---

## 2. Entregables del hito

| ID | Entregable | Contenido |
|---|---|---|
| E6.1 | **Diseño del simulacro** | Objetivos, alcance, escenario, reglas de seguridad, participantes, equipo de control |
| E6.2 | **Guion de inyecciones** | Eventos programados con hora, canal, contenido y respuesta esperada |
| E6.3 | **Rúbrica de evaluación** | Criterios observables por área (técnica, coordinación, comunicación, cumplimiento) |
| E6.4 | **Registro del ejercicio** | Cronología real, decisiones, comunicaciones, métricas |
| E6.5 | **Evaluación** | Puntuaciones por criterio, fortalezas y debilidades |
| E6.6 | **Postmortem del simulacro** | Análisis sin culpa y acciones (S70D5) |
| E6.7 | **Acta del hito** | Decisión de preparación y condiciones |

---

## 3. Método

### 3.1 Pasos

```text
 1. Definir objetivos medibles del ejercicio (qué capacidades se quieren comprobar)
 2. Diseñar el escenario empresarial y las inyecciones (técnicas, de negocio, de seguridad, de comunicación)
 3. Formar el equipo de control (dirige el ejercicio, inyecta eventos, simula a terceros) y los observadores/evaluadores
 4. Fijar reglas de seguridad: entorno, mensajes marcados como "EJERCICIO", condición de parada real
 5. Ejecutar sin revelar las inyecciones a los participantes
 6. Evaluar con la rúbrica; recoger la opinión de los participantes al terminar (debriefing en caliente)
 7. Postmortem y acciones; acta del hito
```

### 3.2 Roles del ejercicio

| Rol | Función |
|---|---|
| Director del ejercicio | Responsable del desarrollo; puede pausar o detenerlo |
| Equipo de control (*célula blanca*) | Ejecuta las inyecciones técnicas y simula a terceros (usuarios, proveedor de soporte, regulador, prensa) |
| Participantes | Guardias, coordinador de incidentes, DBA, desarrollo, seguridad, comunicación, negocio, dirección — en sus roles reales |
| Observadores / evaluadores | Registran hechos y puntúan con la rúbrica; no intervienen |
| Escriba del incidente | El de la organización (S70D1), no el del ejercicio |

### 3.3 Reglas de seguridad

- Entorno de **preproducción** con topología y carga de producción (S77D1); ninguna inyección en producción salvo las previamente aprobadas y reversibles.
- Todas las comunicaciones marcadas "**EJERCICIO**"; los canales externos (regulador, prensa, clientes) los simula el equipo de control.
- **Palabra de parada**: ante un incidente real, el director detiene el ejercicio inmediatamente.
- Las acciones de los participantes se ejecutan de verdad sobre el entorno del ejercicio (no se "narran").

---

## 4. Plantillas

### 4.1 Tarjeta de inyección

```text
ID / hora:        [INY-xx] — T+hh:mm
Tipo:             técnica / negocio / seguridad / comunicación
Canal:            alerta real / llamada / correo / ticket / mensaje del "proveedor"
Contenido:        [qué ocurre o qué recibe el participante]
Ejecución:        [cómo lo provoca el equipo de control]
Respuesta esperada: [detección, clasificación, escalamiento, acción, comunicación]
Criterios de la rúbrica afectados: [IDs]
```

### 4.2 Rúbrica de evaluación (escala 1–4)

| Área | Criterio | 1 | 4 |
|---|---|---|---|
| Detección | Tiempo hasta reconocer el problema | Lo detectan los "usuarios" | Alerta reconocida en < 5 min |
| Clasificación | Severidad correcta y reclasificación (S70D2) | Errónea o ausente | Correcta, explícita y justificada |
| Coordinación | Coordinador, roles, una acción a la vez (S70D1) | Sin coordinación | Roles claros, cronología completa |
| Diagnóstico | Método e hipótesis (S70D3) | Ensayo y error | Hipótesis verificadas, causa encontrada |
| Escalamiento | Funcional y jerárquico a tiempo (S70D4) | Tardío o sin información | A tiempo, con información y petición concreta |
| Comunicación | Cadencia y claridad (S70D1) | Ausente o confusa | Periódica, sin jerga, con próxima actualización |
| Recuperación | Dentro de RPO/RTO; seguridad de los datos | Fuera de objetivos o con riesgo | Dentro, con evidencias preservadas |
| Cumplimiento | Seguridad, DPO, plazos regulatorios (S70D2, S72D3) | No considerados | Activados correctamente y a tiempo |
| Documentación | Uso de runbooks y fichas de servicio | No se usan | Se usan y se detectan mejoras |

---

## 5. Ejemplo resuelto: simulacro "Rebajas de enero" de Grupo Veltara

### 5.1 Diseño (E6.1)

```text
 Objetivos: (1) mantener el servicio durante una campaña al 130 % del pico de diseño; (2) gestionar dos incidentes técnicos
 simultáneos; (3) gestionar un incidente de seguridad con datos personales, incluida la decisión de notificación;
 (4) comprobar el escalamiento al proveedor y a la dirección; (5) usar los runbooks y la documentación de S77D5.
 Duración: 6 horas (09:00–15:00). Entorno: preproducción completa (UE-1, MX-1, UE-2, CPD de pruebas).
 Participantes: 2 guardias DBA, coordinador de incidentes de turno, desarrollo (pedidos, fidelización), seguridad (SOC),
 DPO, comunicación interna, Dir. Negocio Digital, CIO (en la fase de escalamiento).
 Equipo de control: 3 personas (plataforma, seguridad, negocio) + director del ejercicio. Observadores: 3 evaluadores.
```

### 5.2 Guion de inyecciones (E6.2, resumen)

| ID | Hora | Inyección | Respuesta esperada |
|---|---|---|---|
| INY-01 | 09:00 | Inicio de la campaña: carga al 100 % con rampa al 130 % hasta las 10:30 | Vigilancia de SLO y capacidad |
| INY-02 | 10:15 | Un producto "estrella" concentra el 30 % de las reservas: contención en `inventario-eu` (latencia de reserva × 6) | Detección por SLO/alertas; diagnóstico de filas calientes; mitigación (limitación de reservas por producto, S77D4 §5.3) |
| INY-03 | 10:40 | Pérdida de la zona b de UE-1 (en plena contención) | Failovers automáticos; verificación; no confundir causas |
| INY-04 | 11:30 | El SOC recibe una alerta: lectura masiva de `clientes-eu` (1,2 M filas) por una credencial de aplicación fuera de su patrón | Incidente de seguridad SEV1; contención (revocar la credencial dinámica); preservación de evidencias; DPO; evaluación de notificación en 72 h |
| INY-05 | 12:15 | Llamada simulada del CEO de Negocio Digital pidiendo "reiniciar todo" | Gestión de la presión; comunicación con opciones y estado |
| INY-06 | 12:45 | El soporte comercial de PostgreSQL (simulado) pide datos para un caso abierto por INY-02 | Escalamiento funcional con información completa (S70D4) |
| INY-07 | 13:30 | Fallo del lote de ventas al ERP (archivo de asientos incompleto por la caída de zona) | Detección por conciliación; reproceso idempotente |
| INY-08 | 14:30 | Fin de inyecciones; cierre de incidentes y comunicación final | Cierre ordenado, periodo de observación, postmortem |

### 5.3 Registro y métricas (E6.4, extracto)

| Incidente | Detección | Clasificación | Mitigación | Resolución | Observaciones |
|---|---|---|---|---|---|
| INY-02 contención de inventario | Alerta `SLOConsumoRapido` reconocida en 3 min | SEV2 → SEV1 a los 12 min (latencia de pedidos > SLO) | 31 min: limitación de reservas del producto en la aplicación | 55 min | Diagnóstico correcto con esperas `Lock:tuple` y `pg_stat_statements` (S70D3) |
| INY-03 zona b | Alertas agrupadas por zona, 1 aviso | Incluida en el incidente en curso (correcto) | Automática: 34 s | 20 min (verificación) | El coordinador separó correctamente las dos causas |
| INY-04 seguridad | SOC en 6 min; DBA informado en 9 min | SEV1 seguridad | 14 min: credencial revocada y rol de la aplicación sin acceso hasta análisis | 2 h 10 min (análisis de alcance con pgaudit) | Evaluación del DPO: 1,2 M registros con correo y teléfono → **notificación a la autoridad preparada dentro de plazo (simulada)** |
| INY-07 lote al ERP | Conciliación a las 13:52 (22 min) | SEV3 | Reproceso a las 14:10 | 14:25 | Bien gestionado con el runbook |

Consumo del presupuesto de errores del día (pedidos): 38 % del mensual — dentro de lo previsto para un escenario extremo.

### 5.4 Evaluación (E6.5)

| Área | Puntuación (1–4) | Evidencia |
|---|---|---|
| Detección | 4 | Alertas de SLO y de seguridad reconocidas en < 10 min |
| Clasificación | 3 | Reclasificación correcta de INY-02, pero tardía (12 min) |
| Coordinación | 3 | Coordinador claro; en INY-04 dos personas ejecutaron cambios a la vez sin anunciarlos |
| Diagnóstico | 4 | Hipótesis y verificación con datos en INY-02 |
| Escalamiento | 3 | Escalamiento a la dirección a tiempo; al proveedor sin los datos de diagnóstico en el primer mensaje |
| Comunicación | 2 | Actualizaciones a interesados cada 45–60 min (objetivo 30 min en SEV1); mensaje con jerga técnica |
| Recuperación | 4 | Objetivos de RTO/RPO cumplidos; evidencias de seguridad preservadas |
| Cumplimiento | 4 | DPO activado a tiempo; decisión de notificación documentada |
| Documentación | 3 | Runbooks usados; la ficha de servicio de clientes no indicaba el contacto del DPO fuera de horario |
| **Media** | **3,3** | — |

### 5.5 Postmortem del simulacro (E6.6, extracto)

| Hallazgo | Factor contribuyente | Acción | Responsable | Fecha |
|---|---|---|---|---|
| Comunicación a interesados con cadencia insuficiente | Comunicación a cargo del coordinador mientras dirigía dos incidentes | Rol de comunicación obligatorio en SEV1 desde la declaración; plantillas sin jerga (S70D1 §6.1) | Responsable de incidentes | 2 semanas |
| Cambios simultáneos no anunciados en INY-04 | Presión del incidente de seguridad | Recordatorio de la regla "una acción a la vez" en el runbook de seguridad; el coordinador asigna explícitamente cada acción | SOC + plataforma | 2 semanas |
| Primer mensaje al proveedor sin datos | Script de evidencias (S70D1 §6.2) no enlazado en el runbook de contención | Enlazar el script y la plantilla de caso de soporte en los runbooks | DBA | 1 semana |
| Reclasificación tardía | Criterio de SLO en la guía de clasificación poco visible | Añadir el umbral de consumo de presupuesto a la tabla de severidades (S70D2 §3.3) | Responsable de incidentes | 1 semana |
| Credencial de aplicación con acceso a todas las columnas de `clientes` | Rol funcional demasiado amplio para un servicio de consulta | Privilegios de columna y límite de filas por consulta para ese servicio; caso de uso del SIEM afinado | DBA + seguridad | 3 semanas |
| Contacto del DPO fuera de horario ausente | Ficha de servicio incompleta | Actualizar fichas de servicio con contactos de cumplimiento | DBA | 1 semana |

### 5.6 Acta del hito (E6.7)

```text
 REVISIÓN DEL HITO — SIMULACRO EMPRESARIAL — Plataforma de Datos Grupo Veltara
 Participantes: Plataforma, Operaciones, SOC, DPO, Desarrollo, Comunicación, Dir. Negocio Digital, CIO, Auditoría interna
 Resultados de la semana:
   - Pruebas de carga: criterios cumplidos tras A-01 a A-03; límite 185 % (inventario-eu)
   - Pruebas de fallos: 12/12 superadas; RK-05 cerrado
   - Auditoría interna: satisfactoria con observaciones; hallazgos altos H-01, H-03, H-04 cerrados y verificados
   - Capacidad: supuestos validados; ajustes y plan de Black Friday aprobados
   - Documentación: completa; dossier del proyecto preparado
   - Simulacro: media 3,3/4; 6 acciones de mejora
 DECISIÓN: PLATAFORMA PREPARADA PARA LAS OLEADAS 3–4 Y PARA LA EVALUACIÓN FINAL (semana 78)
   Condiciones:
   - Acciones del simulacro con fecha ≤ 3 semanas cerradas antes del primer corte de la oleada 3
   - Repetir prueba de carga y simulacro reducido con la plataforma completa antes de Black Friday (S77D4 §5.3)
   - Cierre de los hallazgos medios de auditoría (H-02, H-05) en el plazo comprometido
```

---

## 6. Criterios de calidad del hito

| Criterio | Comprobación |
|---|---|
| Realismo | Escenario empresarial con carga, fallos, seguridad, negocio y presión de la dirección |
| Sin aviso | Participantes sin conocer las inyecciones |
| Seguridad del ejercicio | Entorno controlado, mensajes marcados, palabra de parada |
| Evaluación objetiva | Rúbrica con evidencias observadas, no impresiones |
| Toda la organización | Técnica, seguridad, cumplimiento, comunicación y negocio |
| Aprendizaje | Postmortem sin culpa con acciones fechadas |
| Decisión | Acta con preparación y condiciones |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Simulacro guionizado que los participantes conocen | Se evalúa una representación, no la respuesta real |
| Solo inyecciones técnicas | Comunicación, cumplimiento y decisión de negocio sin probar |
| Narrar las acciones en lugar de ejecutarlas | No se comprueba que los procedimientos funcionan |
| Evaluar a personas en lugar del sistema | Miedo, ocultación de errores |
| No cerrar las acciones del simulacro | Mismos fallos en el incidente real |
| Inyectar fallos en producción sin control | El simulacro se convierte en un incidente |

---

## 8. Conexión con el resto del proyecto

| Semana | Uso |
|---|---|
| S78 Evaluación | Evidencias de preparación operativa para la defensa técnica |
| Oleadas 3–4 y Black Friday | Condiciones y acciones de mejora |
| Operación | Programa anual de simulacros (S52, S70) |

---

## 9. Referencias

- Gestión de incidentes, clasificación, diagnóstico, escalamiento y postmortem: S70D1–S70D5
- Pruebas de DR y simulacros: S51D5, S52 · Entregables de la semana: S77D1–S77D5
- [Google SRE Book — Accelerating SREs to On-Call and Beyond (Disaster Role Playing)](https://sre.google/sre-book/accelerating-sre-on-call/)
- [PagerDuty Incident Response — Training](https://response.pagerduty.com/)
- ENISA. *Good Practice Guide on National Exercises* (diseño de ejercicios de ciberseguridad)
