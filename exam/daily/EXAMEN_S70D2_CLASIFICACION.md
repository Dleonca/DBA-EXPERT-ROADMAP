# Examen diario — Semana 70, Día 2: Clasificación

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 70, Día 2: *Clasificación*), `FUNDAMENTALS/S70D2_CLASIFICACION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de aplicación y criterio):**
  - Impacto, urgencia, prioridad y severidad.
  - Criterios observables.
  - Categorías técnicas.
  - Incidentes de datos y de seguridad.
  - Reclasificación.
  - Severidad de las alertas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diagnóstico → Semana 70, Día 3; escalamiento → Día 4; postmortem → Día 5.
  - SLA → Semana 71; cumplimiento y protección de datos en detalle → Semana 72.
  - Data Guard (Semanas 47 y 48), alertas (Semana 60), seguridad (Semana 65), presupuesto de errores (Semana 67) y gestión de incidentes (Semana 70, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre impacto y urgencia?

2. ¿Por qué los criterios deben ser observables?

3. ¿Por qué, ante la duda, se elige más severidad?

4. ¿Por qué se clasifica por impacto y no por causa?

5. ¿Puede ser grave un incidente que aún no notan los usuarios? Pon un ejemplo.

6. ¿Por qué los incidentes de datos reciben un trato especial?

7. ¿Cuándo se reclasifica un incidente?

8. ¿Qué ocurre si todas las alertas son críticas?

9. ¿Qué cambia en un incidente de seguridad?

---

## Sección práctica

**Ejercicio 1. Asignar severidad.** Usa SEV1 a SEV4, indica la categoría y justifica:

a) `DELETE` sin `WHERE` en clientes de producción
b) Conmutación correcta en 20 segundos, pero sin réplica restante en un sistema crítico
c) Un informe lento para una persona
d) `ORA-00257` en producción, con las escrituras detenidas
e) Contraseña de la base publicada en un repositorio público
f) Una réplica de lectura caída, con otras tres disponibles

**Ejercicio 2. Usar la matriz.** Asigna impacto, urgencia y prioridad:

a) El cierre contable termina hoy y el proceso falla
b) Un entorno de pruebas no arranca
c) El disco está al 92 % y se llena en 40 minutos
d) La aplicación principal no responde
e) Hay varios incidentes y un solo DBA. Explica cómo ordenas los cuatro anteriores.

**Ejercicio 3. Definir niveles.** Tu empresa solo tiene «grave» y «leve».

a) Escribe criterios medibles para tres niveles.
b) Asocia a cada uno un tiempo de respuesta.
c) Escribe cinco preguntas para la mesa de servicio.
d) Un directivo pide SEV1 para un problema solo suyo. ¿Qué respondes?
e) Un guardia no declara un incidente «para no molestar». ¿Qué cambias?

**Ejercicio 4. Reclasificar.** Un informe lento se clasificó como SEV3. A las 10:12 falla el 35 % de los pedidos.

a) ¿Qué severidad asignas?
b) Escribe el anuncio.
c) ¿Qué acciones activa el cambio?
d) A las 10:40 el servicio vuelve, sin réplica disponible. ¿Qué haces con la severidad?
e) ¿Qué severidad se usa en las estadísticas?

**Ejercicio 5. Tratar casos especiales.**

a) Se descubre un bloque corrupto. ¿Qué acciones evitas y qué compruebas primero?
b) Un acceso no autorizado pudo leer datos personales. ¿A quién avisas, qué conservas y qué plazo general vigilas según el RGPD?
c) Cae el almacenamiento y fallan diez bases. ¿Cuántos incidentes abres?
d) Cae el primario y llegan 80 alertas. ¿Qué configuras?
e) El 45 % de los incidentes cambia de severidad. ¿Qué revisas?
f) ¿Qué etiquetas pones a una alerta para que llegue al equipo correcto?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tamaño del daño; rapidez necesaria. |
| T2 | Dos personas llegan a la misma decisión. |
| T3 | Rebajar cuesta menos que reaccionar tarde. |
| T4 | Una causa pequeña puede causar un gran daño. |
| T5 | Sí: disco casi lleno o sin réplica. |
| T6 | El daño puede ser permanente y extenderse. |
| T7 | Cambia el alcance, el riesgo o el estado. |
| T8 | Cansancio y avisos importantes ignorados. |
| T9 | Procedimiento propio, evidencias y acceso restringido. |
| P1 | a) SEV1, datos. b) SEV2, disponibilidad. c) SEV4, rendimiento. d) SEV1, capacidad o backup. e) SEV1, seguridad. f) SEV3, disponibilidad o replicación. |
| P2 | a) Impacto razonado y urgencia alta. b) Bajo y baja. c) Riesgo alto y urgencia alta. d) Alto y alta: P1. e) Aplicación, disco, cierre y pruebas, salvo que el negocio justifique otro orden. |
| P3 | a) Porcentajes, latencia, datos y redundancia. b) Tiempos menores al subir la severidad. c) Servicio, síntoma, alcance, inicio y datos. d) Se mide el impacto, no el cargo. e) Criterios claros y apoyo a declarar pronto. |
| P4 | a) SEV1. b) Hora, cambio, motivo y consecuencias. c) Coordinador, avisos y comunicación frecuente. d) SEV2 hasta recuperar redundancia. e) La máxima alcanzada. |
| P5 | a) No sobrescribir; alcance, réplicas y backups. b) Seguridad, protección de datos y legal; registros; 72 horas desde que se tiene constancia. c) Uno principal con vinculados. d) Agrupación e inhibición. e) Criterios, preguntas iniciales y formación. f) Severidad, equipo, servicio y entorno. |
