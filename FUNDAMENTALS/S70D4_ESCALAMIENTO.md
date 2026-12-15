# Semana 70 · Día 4 — DBA Senior: Escalamiento de incidentes

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Escalamiento funcional y jerárquico en incidentes de bases de datos: niveles de soporte, disparadores, matrices y políticas de escalamiento, guardias, traspasos, escalamiento a proveedores (Oracle Support, proveedores de PostgreSQL, soporte cloud) y a la dirección, y antipatrones
> **Tecnologías:** PagerDuty/Opsgenie/Grafana OnCall, Alertmanager, ServiceNow/Jira SM; My Oracle Support (solicitudes de servicio, severidades, AHF/TFA, IPS); soporte comercial de PostgreSQL y planes de soporte de AWS, Azure y OCI. Los niveles y plazos de los proveedores dependen del contrato vigente.

---

## 1. Introducción

### 1.1 Definición

El **escalamiento** es la acción de **involucrar a recursos adicionales** —más conocimiento, más autoridad o más capacidad— cuando el responsable actual de un incidente no puede resolverlo dentro del tiempo o del alcance esperados, o cuando el impacto exige decisiones de mayor nivel. Hay dos tipos:

| Tipo | Qué se añade | Ejemplo |
|---|---|---|
| **Funcional** (horizontal/técnico) | Conocimiento especializado | La guardia de sistemas llama al DBA; el DBA abre una solicitud a Oracle Support |
| **Jerárquico** (vertical) | Autoridad, recursos, decisiones de negocio | Informar al responsable de operaciones; pedir a la dirección autorización para un failover con pérdida de datos |

### 1.2 Propósito

- **Reducir el tiempo de resolución** llevando el problema a quien puede resolverlo.
- **Tomar decisiones** que exceden la autoridad del equipo técnico (pérdida de datos, comunicación externa, gasto extraordinario).
- **Garantizar** que ningún incidente queda sin dueño ni sin atención.
- **Informar** a tiempo a quienes deben saberlo.

### 1.3 Importancia y contexto

Tras clasificar (día 2) y empezar el diagnóstico (día 3), el escalamiento determina **quién más debe intervenir y cuándo**. Escalar tarde prolonga los incidentes; escalar sin información desperdicia el tiempo de los especialistas. El DBA senior escala (a proveedores, a la dirección) y también es destinatario del escalamiento (desde la mesa de servicio, operaciones y desarrollo).

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de soporte

| Nivel | Quién | Funciones en incidentes de base de datos |
|---|---|---|
| **L0** — autoservicio/automatización | Portales, autorremediación | Reinicio automático, failover automático, ampliación automática de almacenamiento |
| **L1** — mesa de servicio / NOC | Operadores | Registrar, triar con guía (día 2), ejecutar runbooks básicos, escalar |
| **L2** — operaciones especializadas | DBA de guardia, sistemas, redes | Diagnóstico y mitigación habituales |
| **L3** — expertos / ingeniería | DBA senior/arquitecto, desarrollo de la aplicación | Problemas complejos, cambios de emergencia, decisiones técnicas de alto riesgo |
| **L4** — proveedores | Oracle Support, proveedor de PostgreSQL, soporte cloud, fabricantes de hardware/almacenamiento | Fallos del producto, errores internos, parches |

### 2.2 Disparadores de escalamiento

| Disparador | Ejemplo de criterio |
|---|---|
| **Tiempo** | Sin reconocimiento en 5 min (SEV1) → segunda guardia; sin mitigación en 30 min → L3 y responsable de operaciones |
| **Severidad** | Todo SEV1 notifica al responsable de operaciones; SEV1 > 1 h notifica a dirección |
| **Conocimiento** | Error interno del motor (ORA-00600), comportamiento no documentado → proveedor |
| **Autoridad** | Acción con pérdida de datos, comunicación externa, activación de DR, gasto extraordinario |
| **Alcance** | El incidente afecta a varios equipos o servicios → coordinación superior |
| **Seguridad/legal** | Indicios de incidente de seguridad o datos personales → CSIRT, DPO, legal (día 2) |
| **Capacidad** | El equipo está saturado (incidentes simultáneos, fatiga) → refuerzos |

Escalar **no** es un fracaso ni una pérdida de control: es una decisión de gestión que el coordinador debe tomar sin demora y que debe estar normalizada en la cultura del equipo.

### 2.3 Matriz de escalamiento

| Severidad | Inmediato | A los 15 min sin mitigar | A los 30 min | A los 60 min |
|---|---|---|---|---|
| **SEV1** | Guardia DBA + coordinador + responsable de operaciones | L3 (DBA senior, desarrollo) | Proveedor (SR Sev 1) si hay indicios de fallo del producto; dirección de TI | Dirección de negocio; valoración de DR |
| **SEV2** | Guardia DBA | Coordinador | L3 | Responsable de operaciones; proveedor si procede |
| **SEV3** | Ticket a la cola DBA | — | — | Revisión al día siguiente |

La matriz debe incluir **nombres o rotaciones, canales y medios de contacto** (con alternativas si el principal falla) y mantenerse actualizada.

---

## 3. Arquitectura del escalamiento

### 3.1 Políticas de aviso automatizadas

```text
 Alerta SEV1 (producción)
   Nivel 1: guardia primaria DBA            → notificación push + SMS + llamada; reconocimiento en 5 min
   Nivel 2: guardia secundaria DBA          → si no hay reconocimiento a los 5 min
   Nivel 3: responsable del equipo DBA      → si no hay reconocimiento a los 10 min
   Repetir el ciclo hasta reconocimiento; notificación paralela al coordinador de incidentes de turno
```

| Elemento | Práctica |
|---|---|
| Reconocimiento (*acknowledge*) | Detiene el escalamiento automático; indica que alguien es dueño del aviso |
| Rotaciones | Por equipo, con calendario, excepciones y relevos |
| Canales redundantes | Aplicación, SMS, llamada: no depender solo del correo o del chat |
| Horario laboral frente a 24×7 | SEV3/SEV4 solo en horario laboral |
| Escalamiento por servicio | Las etiquetas de la alerta (`team`, `service`) eligen la política correcta (día 2) |

### 3.2 Traspasos (*handoffs*)

Los incidentes largos atraviesan cambios de turno, de zona horaria (*follow-the-sun*) o de coordinador.

| Elemento del traspaso | Contenido |
|---|---|
| Estado actual | Impacto, severidad, mitigaciones aplicadas |
| Hipótesis | Confirmadas, descartadas y pendientes |
| Acciones en curso | Quién hace qué y con qué plazo |
| Cambios temporales | Parámetros, desactivaciones, reglas que habrá que revertir |
| Riesgos y decisiones pendientes | Pendientes de proveedor, de negocio |
| Contactos | Proveedor (número de SR), interesados |

El traspaso se hace **de forma explícita** (verbal + por escrito en el canal/ticket) y el saliente permanece disponible un tiempo prudencial.

### 3.3 Escalamiento a proveedores

#### Oracle Support (My Oracle Support)

| Aspecto | Descripción |
|---|---|
| Solicitud de servicio (SR) | Se abre en My Oracle Support con el identificador de soporte (CSI) del contrato |
| Severidades | **Sev 1**: pérdida completa de servicio o de funciones críticas en producción, sin solución temporal; trabajo 24×7 que **exige disponibilidad continua del cliente** (contacto técnico localizable). **Sev 2**: pérdida grave de funcionalidad. **Sev 3**: pérdida menor. **Sev 4**: consultas, documentación |
| Escalamiento dentro de Oracle | Solicitar el escalamiento de una SR (por ejemplo, por teléfono) cuando el impacto aumenta o el progreso es insuficiente; gestor de servicio en contratos avanzados |
| Datos que se suelen pedir | Versión y parches (`opatch lspatches`), alert log, trazas e incidentes de ADR (paquete **IPS**), recogida **AHF/TFA** (`tfactl diagcollect`), AWR/ASH del periodo, *hanganalyze*/*systemstate* en cuelgues, pasos para reproducir |
| Antes de abrir | Buscar el error en la base de conocimiento (notas, herramienta de búsqueda de ORA-00600/07445); comprobar parches conocidos |

#### PostgreSQL

| Vía | Características |
|---|---|
| **Proveedor comercial** (EDB, Crunchy Data, Percona, Cybertec, etc.) | SLA contractual 24×7, acceso a expertos y desarrolladores del núcleo; depende del contrato |
| **Proveedor cloud** (RDS/Aurora, Azure, Cloud SQL) | Plan de soporte del proveedor (niveles y tiempos de respuesta según el plan contratado); cubre la infraestructura y el servicio gestionado |
| **Comunidad** (listas de correo `pgsql-general`, `pgsql-bugs`, foros) | Sin SLA; útil para dudas y errores reproducibles, no para incidentes críticos |
| Proveedores de herramientas (Patroni, operadores) | Comunidad o soporte comercial del distribuidor |

#### Infraestructura y nube

| Proveedor | Escalamiento |
|---|---|
| AWS / Azure / OCI | Casos de soporte con severidad según el plan (Business, Enterprise...), página de estado del proveedor, gestor técnico de cuenta en planes superiores |
| Almacenamiento / hardware | Soporte del fabricante; número de serie y contrato |
| Red | Equipo de red interno, operador |

### 3.4 Escalamiento jerárquico

| Destinatario | Cuándo | Qué necesita |
|---|---|---|
| Responsable de operaciones/TI | SEV1 al declararlo; SEV2 prolongados | Impacto, estado, necesidades (personas, proveedores) |
| Dirección de TI / CIO | SEV1 prolongado, impacto en clientes, riesgo reputacional | Resumen ejecutivo, opciones y decisiones requeridas |
| Dueño de negocio del servicio | Decisiones de pérdida de datos, degradación aceptable, comunicación a clientes | Opciones con su impacto (RPO/RTO) |
| Seguridad / DPO / legal | Indicios de incidente de seguridad o de datos personales | Hechos, datos potencialmente afectados, cronología |
| Comunicación corporativa | Impacto público | Mensajes aprobados |

El escalamiento jerárquico debe **pedir decisiones concretas**, no solo informar: "Necesitamos autorización para promover la standby con una pérdida estimada de 40 segundos de transacciones, o esperar 2–4 horas a la reparación del almacenamiento".

---

## 4. Funcionamiento interno: cómo escalar bien

### 4.1 Contenido de un escalamiento

```text
 1. Quién soy y qué incidente (identificador, severidad)
 2. Impacto actual (usuarios, servicios, datos)
 3. Qué se sabe (hechos, no suposiciones) y qué se ha hecho
 4. Qué se necesita de ti, concretamente (diagnóstico de X, decisión sobre Y, recurso Z)
 5. Plazo (cuándo se necesita la respuesta)
 6. Dónde está la información (canal, ticket, evidencias)
```

### 4.2 Gestión de una SR crítica con un proveedor

| Práctica | Detalle |
|---|---|
| Abrir pronto, en paralelo al diagnóstico propio | El tiempo de respuesta del proveedor corre mientras el equipo sigue trabajando |
| Severidad realista | Sev 1 solo para impacto crítico real (y con disponibilidad 24×7 propia) |
| Datos completos desde el primer momento | Evita rondas de preguntas; tener preparados scripts de recogida |
| Una persona como enlace | Centraliza la comunicación con el proveedor y vuelca las novedades al canal del incidente |
| Registrar el número de SR en el ticket | Trazabilidad |
| Pedir escalamiento si no hay progreso | Por los canales previstos en el contrato |
| No aplicar sugerencias sin evaluar el riesgo | Las recomendaciones del proveedor pasan por el coordinador |

### 4.3 Escalamiento entre equipos internos

- Los incidentes de base de datos a menudo tienen su causa en otro equipo (aplicación, red, almacenamiento) o al revés.
- Acuerdos de colaboración internos (OLA, *Operational Level Agreements*) con tiempos de respuesta entre equipos.
- Evitar el "ping-pong" de tickets ("no es la base de datos" / "es la base de datos"): el coordinador convoca a todos los equipos implicados al mismo canal y exige datos.

### 4.4 Desescalamiento

- Cuando el incidente se mitiga, se **libera** explícitamente a quienes ya no son necesarios (especialistas, dirección) y se informa del cambio de severidad.
- Se mantiene el contacto con el proveedor hasta cerrar la SR o convertirla en un problema de seguimiento.

---

## 5. Conceptos técnicos importantes

### 5.1 Preparación

| Elemento | Contenido |
|---|---|
| Directorio de contactos | Guardias, responsables, proveedores (CSI, números de contrato, teléfonos de soporte), con alternativas |
| Matriz y políticas de escalamiento | Documentadas, configuradas en la herramienta de avisos y probadas |
| Acceso a portales de soporte | Cuentas activas en My Oracle Support (con permisos para abrir SR), consolas cloud de soporte |
| Scripts de recogida de diagnósticos | AHF/TFA instalado y actualizado; scripts PostgreSQL de evidencias (día 1) |
| Inventario de versiones y parches | Necesario para cualquier SR |
| Simulacros | Ejercicios de incidentes que incluyan escalamientos (día 6 del calendario) |

### 5.2 Métricas

| Métrica | Uso |
|---|---|
| Tiempo hasta el reconocimiento por nivel | Eficacia de las guardias y políticas |
| Incidentes escalados por nivel | Necesidades de formación de L1/L2, automatización |
| Tiempo desde la apertura hasta la primera respuesta del proveedor | Cumplimiento del contrato |
| Escalamientos tardíos detectados en postmortems | Calibrar disparadores |
| Avisos que llegan al nivel 3 por falta de reconocimiento | Problemas de cobertura de guardias |

### 5.3 Antipatrones

| Antipatrón | Consecuencia |
|---|---|
| **Héroe que no escala** ("ya casi lo tengo") | Incidente prolongado; agotamiento |
| **Escalamiento sin información** | El especialista empieza de cero |
| **Escalar por correo electrónico** en un SEV1 | Retrasos; mensajes no leídos |
| **Ping-pong entre equipos** | Nadie es dueño |
| **Proveedor como sustituto del diagnóstico propio** | Esperas pasivas |
| **Sev 1 en el proveedor sin disponibilidad 24×7 propia** | La SR se rebaja o pierde prioridad |
| **Dirección informada por terceros** antes que por el equipo | Pérdida de confianza |
| **Contactos desactualizados** | Escalamiento fallido en el peor momento |
| **No desescalar** | Personas retenidas innecesariamente |

### 5.4 Escalamiento y cultura

- Un equipo sano **celebra** el escalamiento temprano y no penaliza las falsas alarmas razonables.
- Los postmortems (día 5) revisan si el escalamiento fue oportuno, sin culpar a individuos.
- Las guardias junior deben saber que despertar a un senior por un SEV1 dudoso es lo correcto.

---

## 6. Ejemplos ilustrativos

### 6.1 Política de escalamiento como código (ejemplo conceptual de herramienta de guardias)

```yaml
politica: dba-produccion
servicio: bases-de-datos-prod
reglas:
  - nivel: 1
    destinatarios: [rotacion: dba-primaria]
    escalar_si_no_reconoce_en: 5m
  - nivel: 2
    destinatarios: [rotacion: dba-secundaria]
    escalar_si_no_reconoce_en: 5m
  - nivel: 3
    destinatarios: [usuario: responsable-dba, rotacion: coordinador-incidentes]
    escalar_si_no_reconoce_en: 10m
repetir: 3
notificaciones:
  urgencia_alta: [push, sms, llamada]
  urgencia_baja: [email]            # SEV3/SEV4: horario laboral
```

**Qué representa:** la política automatizada que garantiza que un aviso crítico siempre tiene dueño: si la guardia primaria no reconoce, sube a la secundaria y después al responsable y al coordinador de turno, por canales redundantes. La sintaxis es conceptual; cada herramienta (PagerDuty, Opsgenie, Grafana OnCall) tiene la suya, a menudo gestionable con Terraform (S63).

### 6.2 Mensaje de escalamiento funcional

```text
 @dba-senior — INC-2026-1215-04 SEV1 — Primario Oracle ERP (RAC, nodo 2) reiniciado 3 veces en 20 min
 Impacto: ~50 % de sesiones del ERP desconectadas en cada reinicio; servicios reubicados al nodo 1 (degradado).
 Hechos: alert log del nodo 2 muestra ORA-00600 [kcbz_check_objd_typ] antes de cada caída; incidentes ADR 48213, 48219.
         Sin cambios en las últimas 72 h. Parche de RU 19.25 aplicado hace 3 semanas.
 Hecho: servicio ERP_RW fijado al nodo 1; nodo 2 detenido para evitar más reinicios. IPS empaquetado (/tmp/IPSPKG_...).
 Necesito: tu evaluación sobre (a) mantener el nodo 2 fuera y (b) abrir SR Sev 1 ya. Respuesta en 10 min si es posible.
 Canal: #inc-20261215-erp — ticket INC-2026-1215-04
```

**Qué representa:** un escalamiento completo: incidente, impacto, hechos verificados, acciones realizadas, peticiones concretas con plazo y dónde está la información.

### 6.3 Contenido inicial de una SR Sev 1 para Oracle Support

```text
 Título: Sev 1 — ORA-00600 [kcbz_check_objd_typ] provoca reinicios repetidos de la instancia 2 (RAC 19c) en producción
 Producto/versión: Oracle Database EE 19.25.0.0 (RU), Grid Infrastructure 19.25, Oracle Linux 8.9, 2 nodos RAC
 Impacto: ERP de producción operando en un solo nodo; riesgo de pérdida total del servicio si falla el nodo 1
 Inicio: 2026-12-15 09:12 UTC; 3 caídas del nodo 2 (09:12, 09:21, 09:31)
 Cambios recientes: ninguno en 72 h; RU 19.25 aplicado el 2026-11-24
 Archivos adjuntos: paquete IPS de los incidentes 48213 y 48219; tfactl diagcollect -since 2h; informe AWR 09:00–09:40;
                    opatch lspatches de ambos nodos
 Solución temporal: nodo 2 detenido; servicios en el nodo 1
 Contacto 24×7: guardia DBA (teléfono y correo), relevo a las 18:00 UTC con traspaso documentado
```

**Qué representa:** una SR que el ingeniero de soporte puede trabajar desde el primer minuto: versión exacta, impacto de negocio, cronología, cambios, diagnósticos adjuntos, solución temporal y disponibilidad 24×7 (requisito de Sev 1).

### 6.4 Escalamiento jerárquico con decisión requerida

```text
 Para: Responsable de operaciones; dueño de negocio de Pedidos
 Asunto: [SEV1] Decisión necesaria antes de las 11:15 UTC — base de datos de pedidos

 Situación: el almacenamiento del primario (región A) presenta errores de E/S desde las 10:40; la base de datos de pedidos
 no acepta escrituras. El proveedor de almacenamiento estima 2–4 horas para la reparación.

 Opción 1: promover la réplica de la región B ahora. Servicio restablecido en ~15 min. Pérdida estimada: transacciones
           de los últimos ~40 s antes del fallo (retraso de replicación medido), que habrá que reconciliar con pagos.
 Opción 2: esperar a la reparación (2–4 h sin pedidos). Sin pérdida de datos esperada.

 Recomendación del equipo técnico: Opción 1, con reconciliación posterior desde los registros de la pasarela de pago.
 Necesitamos su decisión antes de las 11:15 UTC.
```

**Qué representa:** el escalamiento jerárquico bien hecho: la decisión de negocio (RPO frente a RTO, S51D1) se presenta con opciones cuantificadas, recomendación y plazo; la decisión y su autor quedan registrados.

### 6.5 Traspaso de turno durante un incidente largo

```text
 TRASPASO INC-2026-1215-04 — 18:00 UTC — de L. Gómez (EMEA) a R. Chen (APAC)
 Estado: SEV2 (rebajado desde SEV1 a las 14:20). ERP en nodo 1; nodo 2 fuera de servicio.
 Confirmado: ORA-00600 relacionado con un bloque de un índice de PEDIDOS_LINEAS (SR 3-12345678901, Sev 2 ahora).
 Descartado: hardware del nodo 2 (diagnóstico del fabricante sin errores).
 En curso: Oracle Support analiza el paquete IPS; esperan respuesta en 4 h. Índice reconstruido ONLINE a las 16:10.
 Temporales a revertir: servicio ERP_RW fijado al nodo 1 (srvctl modify service ... -preferred ERP1).
 Pendiente: decidir reincorporar el nodo 2 tras la respuesta de Oracle; no hacerlo antes sin acuerdo con L3.
 Contactos: SR por portal y teléfono de soporte; L3 de guardia: A. Ruiz.
```

**Qué representa:** un traspaso explícito que permite continuar sin perder contexto: estado, hipótesis, acciones del proveedor, cambios temporales que deberán revertirse y decisiones que no deben tomarse sin acuerdo.

---

## 7. Escalamiento en entornos PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Soporte del producto | Proveedores comerciales, soporte cloud, comunidad (sin SLA) | **My Oracle Support** con SR y severidades contractuales |
| Datos para el proveedor | Logs, versión (`SELECT version()`), extensiones, configuración, evidencias (día 1) | IPS (ADR), AHF/TFA, AWR/ASH, `opatch lspatches` |
| Errores del producto | Informe de error a la comunidad o al proveedor | ORA-00600/07445 → base de conocimiento, SR |
| Parches | Versiones menores de la comunidad; parches del proveedor comercial | RU/RUR, parches puntuales (*one-off*) de Oracle |
| Servicios gestionados | Soporte del proveedor cloud (infraestructura y motor gestionado) | Soporte OCI / Autonomous; RDS for Oracle vía AWS |

---

## 8. Enfoque profesional DBA

- **Escalar pronto y con información**, según disparadores de tiempo, severidad, conocimiento, autoridad y alcance.
- **Mantener matrices, políticas y contactos** actualizados y probados.
- **Preparar el escalamiento a proveedores**: accesos, CSI, scripts de recogida, inventario de versiones.
- **Gestionar las SR** con severidad realista, datos completos, un enlace único y seguimiento activo.
- **Pedir decisiones concretas** a la dirección y al negocio, con opciones cuantificadas.
- **Hacer traspasos explícitos** en incidentes largos.
- **Desescalar** y promover una cultura en la que escalar es lo normal.

---

## 9. Consideraciones técnicas

- **Una SR Sev 1 de Oracle** exige disponibilidad 24×7 del cliente.
- **Los niveles y plazos de soporte** dependen del contrato y del plan contratado.
- **La comunidad de PostgreSQL** no ofrece SLA.
- **Los contactos y rotaciones** desactualizados invalidan las políticas.
- **Las decisiones con pérdida de datos** corresponden al negocio, informado por el equipo técnico.
- **Los cambios temporales** deben figurar en los traspasos para revertirlos.

---

## 10. Resumen conceptual

- **Escalamiento** funcional (conocimiento) y jerárquico (autoridad/recursos).
- **Niveles** L0–L4; **disparadores** de tiempo, severidad, conocimiento, autoridad, alcance, seguridad y capacidad; **matriz** por severidad.
- **Políticas automatizadas** de aviso con reconocimiento, canales redundantes y rotaciones; **traspasos** explícitos.
- **Proveedores**: Oracle Support (SR, severidades, IPS, AHF/TFA), soporte comercial de PostgreSQL, soporte cloud.
- **Jerárquico**: pedir decisiones concretas con opciones y plazos.
- **Antipatrones**: héroes, ping-pong, escalamientos sin información, contactos obsoletos; **cultura** que normaliza escalar.

---

## 11. Referencias y documentación

- [Google SRE Book — Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [PagerDuty Incident Response — Escalation](https://response.pagerduty.com/)
- [PagerDuty — Escalation Policies](https://support.pagerduty.com/main/docs/escalation-policies)
- Oracle. *Oracle Support Policies / Technical Support Policies* (definiciones de severidad; disponible en oracle.com/support/policies)
- [Oracle Autonomous Health Framework User's Guide (TFA)](https://docs.oracle.com/en/engineered-systems/health-diagnostics/autonomous-health-framework/)
- [PostgreSQL — Bug Reporting Guidelines](https://www.postgresql.org/docs/current/bug-reporting.html)
- [AWS Support Plans](https://aws.amazon.com/premiumsupport/plans/)
- AXELOS. *ITIL 4: Incident Management Practice Guide* (escalamiento funcional y jerárquico)
