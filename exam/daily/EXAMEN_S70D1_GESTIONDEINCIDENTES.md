# Examen diario — Semana 70, Día 1: Gestión de incidentes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 70, Día 1: *Gestión de incidentes*), `FUNDAMENTALS/S70D1_GESTION_DE_INCIDENTES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de organización y respuesta):**
  - Evento, alerta, incidente y problema.
  - Fases de un incidente.
  - Mitigar y resolver.
  - Roles, canales y guardias.
  - Evidencias y cronología.
  - Comunicación, cierre y métricas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Clasificación → Semana 70, Día 2; diagnóstico → Día 3; escalamiento → Día 4; postmortem → Día 5.
  - Gestión de cambios, SLA y capacidad → Semana 71.
  - Bloqueos, backups, DR (Semana 51), runbooks (Semana 52), monitoreo y alertas (Semana 60) y disponibilidad (Semana 67) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre evento, alerta e incidente?

2. ¿Qué diferencia hay entre incidente y problema?

3. ¿Por qué se mitiga antes de buscar la causa de fondo?

4. ¿Qué hace el coordinador y qué debería evitar hacer?

5. ¿Por qué se hace un solo cambio cada vez?

6. ¿Por qué se guardan evidencias antes de reiniciar?

7. ¿Qué cuatro cosas debe contener una comunicación?

8. ¿Para qué sirve el periodo de observación antes de cerrar?

9. ¿Qué es un aviso accionable?

---

## Sección práctica

**Ejercicio 1. Distinguir.** Indica si es evento, alerta, incidente, problema, solicitud o cambio:

a) Un usuario pide una cuenta nueva
b) Los clientes no pueden pagar
c) Una consulta sin índice satura el disco cada fin de mes
d) Una réplica se desconecta y vuelve en dos segundos
e) Se avisa de que el retraso supera 60 segundos desde hace 5 minutos

**Ejercicio 2. Dirigir los primeros minutos.** A las 10:00 fallan muchas ventas. Hay un DBA, una desarrolladora y una responsable de atención.

a) Reparte los roles.
b) Escribe las acciones de los primeros 15 minutos, en orden.
c) ¿Qué dos preguntas haces primero al equipo?
d) Escribe el primer mensaje para el negocio, sin palabras técnicas.
e) El DBA quiere reiniciar y la desarrolladora quiere revertir a la vez. ¿Qué decides?

**Ejercicio 3. Guardar evidencias.** Hay que reiniciar una base bloqueada.

a) Nombra cuatro evidencias en PostgreSQL y de dónde se obtienen.
b) Nombra tres en Oracle. ¿Cuál necesita licencia adicional?
c) ¿Qué guardas del sistema operativo?
d) La base no acepta más conexiones. ¿Qué debías tener preparado?
e) El script de evidencias tarda 10 minutos y nadie puede vender. ¿Qué haces?

**Ejercicio 4. Medir.** Impacto desde las 10:00; alerta a las 10:06; reconocida a las 10:10; mitigado a las 10:31; servicio normal a las 10:50.

a) Calcula detección, reconocimiento, mitigación y recuperación.
b) ¿Qué tiempo atacarías primero y cómo?
c) Los usuarios avisaron a las 10:02. ¿Qué indica?
d) La media de recuperación es 40 minutos y un incidente duró 9 horas. ¿Qué otra medida muestras?
e) Hubo 60 avisos en un turno y 52 no necesitaron acción. Propón mejoras.

**Ejercicio 5. Corregir la respuesta.**

a) Alguien borra archivos de `pg_wal` para liberar espacio. ¿Qué riesgo tiene y qué debía hacer?
b) Una réplica puede promoverse, pero se perderían 30 segundos de datos. ¿Quién decide y qué necesita saber?
c) Se comunicó «ha sido la red» y era falso. ¿Cómo debió escribirse?
d) Se cerró a las 11:00 y volvió a fallar a las 11:10. ¿Qué faltó?
e) Tras el incidente queda un parámetro cambiado que nadie recuerda. ¿Cómo se evita?
f) Una sola persona resuelve siempre todo. Explica el riesgo y propón un plan.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambio observado; aviso por umbral; servicio afectado o en riesgo. |
| T2 | Daño que hay que parar; causa que hay que eliminar. |
| T3 | El usuario necesita servicio cuanto antes. |
| T4 | Decide y reparte; no concentrarse en diagnosticar. |
| T5 | Saber qué funcionó y no empeorar. |
| T6 | El reinicio borra información necesaria. |
| T7 | Qué pasa, a quién afecta, qué se hace y próxima noticia. |
| T8 | Comprobar que no vuelve. |
| T9 | Exige una acción concreta de quien lo recibe. |
| P1 | a) Solicitud. b) Incidente. c) Problema. d) Evento. e) Alerta. |
| P2 | a) Coordinación separada si es posible; técnica y comunicación asignadas. b) Reconocer, declarar, abrir registro, medir alcance, comunicar, guardar y mitigar. c) Qué cambió y a quién afecta. d) Impacto, acción y hora siguiente. e) Una acción, la más segura y reversible, y medir. |
| P3 | a) Sesiones, bloqueos, replicación y registros. b) Sesiones, bloqueadores, alert log o ASH; ASH y AWR necesitan licencia. c) CPU, memoria, disco y mensajes. d) Conexiones reservadas. e) Limitarlo a lo esencial y mitigar. |
| P4 | a) 6, 4, 31 y 50 minutos. b) Mitigación, la mayor parte: runbook y reversión rápida. c) La monitorización llegó tarde. d) Mediana, percentiles y caso extremo. e) Cambiar umbrales, agrupar o eliminar avisos. |
| P5 | a) Puede dejarla sin arrancar: buscar slot o archivado y ampliar disco. b) Coordinación y negocio, con pérdida y espera estimadas. c) Hecho e hipótesis separados. d) Observación y datos de servicio normal. e) Registrar cambios temporales con responsable. f) Dependencia y cansancio: rotar, documentar y practicar. |
