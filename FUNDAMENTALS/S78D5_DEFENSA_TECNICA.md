# Semana 78 · Día 5 — Evaluación final: Defensa técnica (guía de preparación)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** **guía de preparación** de la defensa técnica del proyecto final: "diseñar, implementar, probar y defender una infraestructura empresarial con PostgreSQL y Oracle, justificando por qué elegirías cada motor para diferentes necesidades". Reúne la estructura de la presentación, las decisiones que hay que defender con sus evidencias, los temas que suelen explorarse, la forma de argumentar y los criterios de valoración. No contiene preguntas ni ejercicios.
> **Caso:** Grupo Veltara (empresa ficticia, S74D1); material base: dossier del proyecto (S77D5 §5.6) y entregables de las semanas 74–77.

---

## 1. Qué se evalúa

| Dimensión | Qué se espera demostrar |
|---|---|
| Coherencia | Que el recorrido requisitos → diseño → implementación → pruebas es consistente y trazable |
| Justificación | Que cada decisión importante tiene criterios, alternativas consideradas y evidencias |
| Elección de motores | Por qué PostgreSQL o Oracle en cada sistema, y qué haría cambiar la decisión |
| Resultados demostrados | Rendimiento, resiliencia, seguridad y coste **medidos**, no supuestos |
| Honestidad técnica | Reconocimiento de limitaciones, desviaciones, riesgos y objetivos no alcanzados |
| Dominio | Capacidad de profundizar en cualquier componente cuando el tribunal lo pide |
| Comunicación | Claridad, estructura, gestión del tiempo, respuestas precisas |

---

## 2. Criterios de valoración

| Nivel | Descripción |
|---|---|
| **Insuficiente** | Describe lo que se hizo sin justificarlo; no aporta evidencias; evita las limitaciones |
| **Suficiente** | Justifica las decisiones principales; aporta algunos resultados; responde a lo esencial |
| **Notable** | Decisiones trazadas a requisitos con alternativas; resultados medidos; desviaciones explicadas |
| **Excelente** | Además, discute compromisos con profundidad, conoce los límites de cada decisión, defiende con datos los puntos débiles y propone la evolución |

---

## 3. Estructura recomendada de la presentación (30–40 minutos)

| Bloque | Tiempo | Contenido | Fuente |
|---|---|---|---|
| 1. Contexto y problema | 3 min | Grupo Veltara, situación actual, motivaciones (M1–M6) | S74D1 |
| 2. Requisitos clave | 3 min | SLO, RPO/RTO por escenario, volúmenes, normas, restricciones | S74D1 |
| 3. Arquitectura | 6 min | Plataforma híbrida, propiedad regional, resiliencia por escenario, integración | S74D2, ADR |
| 4. Elección de motores | 6 min | Matriz por sistema, principios de uso, sensibilidad | S74D4 |
| 5. Seguridad y cumplimiento | 3 min | Controles clave, matriz de cumplimiento, auditoría interna | S74D5, S77D3 |
| 6. Implementación | 3 min | Lo construido, automatización, desviaciones | S75 |
| 7. Resultados demostrados | 6 min | Carga, fallos, recuperación, simulacro | S76, S77 |
| 8. Coste y caso de negocio | 3 min | TCO, licencias, consumo real, objetivo −25 % | S74D4, S75D6, S77D4 |
| 9. Lecciones, riesgos y siguientes pasos | 3 min | Oleadas 3–5, Black Friday, reevaluación del DW | S77D5–D6 |

Una idea principal por diapositiva, con la evidencia que la respalda; el detalle queda en los anexos y en el dossier para cuando el tribunal profundice.

---

## 4. Decisiones que hay que saber defender

| Decisión | Argumentos principales | Evidencias |
|---|---|---|
| **Oracle para ERP y tarjetas** | Certificación de los fabricantes (eliminatorio); licencias existentes; Data Guard con FSFO para RPO 0 ante pérdida de CPD; DORA | S74D4 §5.2; S76D2; S77D2 F-07, F-09 |
| **PostgreSQL para pedidos, clientes, inventario, catálogo, fidelización y TPV** | Mejor puntuación ponderada (coste, licencias en la nube, portabilidad, control de la HA); capacidades suficientes (JSONB, texto completo, particionado, replicación lógica) | S74D4 §5.3–5.4; S77D1 |
| **PostgreSQL autogestionado (Patroni) frente a servicio gestionado** | Control del quórum y del DR regional; portabilidad; empate con el gestionado si pesa más la operación → condición de revisión | S74D4 §5.3 (sensibilidad) |
| **DW en Oracle a corto plazo** | Urgencia del fin de soporte de 12.2; actualización homogénea; reevaluación en el año 2 por coste | S74D4 §5.5; S75D2 |
| **Propiedad regional de los datos** | Latencia en LATAM; sin conflictos multilíder; residencia de datos | ADR-002; S77D1 |
| **Quórum síncrono `ANY 1` en tres zonas** | RPO 0 zonal sin bloquear por la caída de una réplica; mejor latencia de cola | ADR-003; S77D2 F-03, F-05 |
| **Failover regional manual** | Evitar el split-brain ante particiones de la WAN; RTO de 1 h compatible con la decisión humana | S76D1 §6.4; S77D2 F-06 |
| **Backups inmutables en cuenta separada** | Ransomware; separación de credenciales | S76D3; S76D4 RC-04 |
| **Seguridad: TDE en tarjetas, PAM/JIT, auditoría al SIEM** | PCI DSS, DORA, RGPD; impacto de TDE medido | S74D5; S75D4 §6.5; S77D3 |
| **Coste** | Objetivo −25 % no alcanzado sin migrar el DW: análisis honesto y medidas propuestas | S74D4 §5.7; S75D6 DV-05; S77D4 §5.5 |

Para cada decisión, preparar la **condición de cambio**: qué tendría que ocurrir para elegir de otra forma (por ejemplo, certificación de PostgreSQL por el fabricante del ERP, saturación de la capacidad operativa del equipo, coste de la nube por encima de un umbral).

---

## 5. Temas que el tribunal suele explorar

| Tema | Qué preparar |
|---|---|
| Alternativas descartadas | Por qué no Oracle para todo, por qué no todo en PostgreSQL, por qué no SQL distribuido, por qué no activo–activo multilíder |
| Límites de la solución | Qué ocurre por encima del 185 % del pico; qué no cubre `failsafe_mode`; RTO del DW con margen reducido |
| Consistencia y latencia | Lecturas en réplicas, consistencia eventual del catálogo en LATAM, RPO regional asíncrono |
| Licencias | Reglas de Oracle en la nube, packs, reasignación de licencias, riesgo de auditoría (hallazgo H-03) |
| Seguridad y datos personales | Transferencias internacionales del DR (C-01), texto libre en preproducción (H-04), acceso de los DBA a los datos (RR-01) |
| Operación | Carga del equipo de 6–7 DBA, guardias, automatización, formación en PostgreSQL |
| Evidencias | Cómo se midió el RPO en las pruebas de fallos; cómo se validaron las cargas de datos; independencia de la auditoría |
| Evolución | Migración del DW, Oracle 23ai en tarjetas, consolidaciones, servicio gestionado para bases de datos menos críticas |

---

## 6. Cómo argumentar

### 6.1 Estructura de una respuesta sólida

```text
 1. Decisión          lo que se decidió, en una frase
 2. Requisito         qué requisito o restricción la motiva (ID del requerimiento)
 3. Alternativas      cuáles se consideraron y por qué no
 4. Evidencia         dato medido o documento que la respalda
 5. Compromiso        qué se sacrifica (coste, latencia, complejidad) y por qué es aceptable
 6. Condición de cambio qué haría reconsiderarla
```

### 6.2 Buenas prácticas

| Práctica | Motivo |
|---|---|
| Responder con datos del proyecto (cifras, IDs de pruebas y hallazgos) | Credibilidad |
| Reconocer lo que no se sabe y cómo se averiguaría | Honestidad técnica valorada |
| Distinguir hechos medidos de supuestos | Rigor (S74D3 §5.1) |
| Ser breve y luego ofrecer profundizar | Gestión del tiempo |
| No defender lo indefendible: presentar el plan de corrección | Madurez profesional |
| Usar el vocabulario preciso (RPO frente a RTO, quórum de liderazgo frente a de durabilidad) | Dominio |

### 6.3 Puntos débiles del proyecto y cómo presentarlos

| Punto débil | Presentación recomendada |
|---|---|
| Ahorro de licencias inferior al objetivo | Análisis transparente desde el diseño (S74D4), confirmado en la implementación (DV-05); medidas propuestas y decisión del DW en el año 2 |
| Margen reducido del RTO del DW | Detectado en el dimensionamiento, verificado (C-02), con alternativa preparada (standby del DW) |
| Hallazgos de auditoría altos | Detectados por el propio proceso, corregidos y verificados; causa corregida en el proceso (controles automáticos) |
| Dependencia de la experiencia en PostgreSQL | Formación, incorporación, soporte comercial, simulacros; riesgo rebajado con evidencias |
| Migración de VELCORE pendiente (oleadas 3–4) | Prueba de concepto con esfuerzo medido; plan y criterios de corte (S73) |

---

## 7. Material de apoyo

| Material | Uso |
|---|---|
| Dossier del proyecto (S77D5 §5.6) | Documento principal entregado al tribunal |
| Diagrama de despliegue y matriz de resiliencia | Diapositivas centrales |
| Tablas de evaluación de motores | Anexo para profundizar |
| Resultados de pruebas (carga, fallos, recuperación, simulacro) | Evidencias |
| Informe de auditoría interna y plan de acción | Seguridad y cumplimiento |
| Índice de ADR y registro de desviaciones | Trazabilidad de decisiones |
| Demostración (opcional) | Switchover en preproducción, panel de SLO, consulta de evidencias: preparada, ensayada y con vídeo de respaldo |

---

## 8. Ensayo de la defensa

| Ensayo | Objetivo |
|---|---|
| Lectura completa cronometrada | Ajustar a 30–40 minutos |
| Ensayo con un compañero que actúe como tribunal técnico | Detectar lagunas y explicaciones confusas |
| Ensayo con perfil de negocio | Comprobar que el resumen ejecutivo y el coste se entienden sin jerga |
| Revisión de la demostración | Funciona en el entorno previsto; plan alternativo si falla |

---

## 9. Errores frecuentes en la defensa

| Error | Consecuencia |
|---|---|
| Contar lo que se hizo en orden cronológico sin justificar | Parece una lista de tareas |
| Diapositivas con demasiado texto | El tribunal lee y no escucha |
| Afirmaciones sin evidencia ("es altamente disponible") | Pérdida de credibilidad |
| Ocultar los puntos débiles | El tribunal los encuentra y la confianza cae |
| Respuestas largas y vagas | Falta de dominio percibida |
| Demostración no ensayada | Riesgo innecesario |
| Olvidar el enunciado: "por qué cada motor para diferentes necesidades" | Se omite lo que se evalúa principalmente |

---

## 10. Referencias

- Proyecto completo: S74D1–S74D6, S75D1–S75D6, S76D1–S76D6, S77D1–S77D6
- Dossier del proyecto: S77D5 · Decisiones de motores: S74D4 · Riesgos: S72D5
- [arc42 — Architecture documentation](https://arc42.org/)
- [Architecture Decision Records](https://adr.github.io/)
