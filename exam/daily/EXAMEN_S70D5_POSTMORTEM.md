# Examen diario — Semana 70, Día 5: Postmortem

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 70, Día 5: *Postmortem*), `FUNDAMENTALS/S70D5_POSTMORTEM.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y mejora):**
  - Cuándo hacer un postmortem.
  - Desencadenante y factores contribuyentes.
  - Cultura sin culpa y sesgos.
  - Cronología e impacto.
  - Acciones verificables.
  - Reunión, seguimiento y tendencias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Simulación de incidentes → Semana 70, Día 6 (no se evalúa).
  - Gestión de cambios, SLA y documentación → Semana 71; auditorías y riesgos → Semana 72.
  - Pools (Semana 50), documentación de incidentes (Semana 52), presupuesto de errores (Semana 67) y gestión, clasificación, diagnóstico y escalamiento (Semana 70, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Para qué sirve un postmortem?

2. ¿Qué diferencia hay entre desencadenante y factor contribuyente?

3. ¿Por qué «error humano» no es una buena conclusión?

4. ¿Qué enseña el modelo del queso suizo?

5. ¿Qué es el sesgo retrospectivo?

6. ¿Qué es un cuasi incidente y por qué se analiza?

7. ¿Por qué cada dato de la cronología necesita hora y fuente?

8. ¿Qué debe tener una acción para ser útil?

9. ¿Por qué se revisa también la respuesta y no solo la causa?

---

## Sección práctica

**Ejercicio 1. Decidir.** Indica si harías un postmortem completo, ligero o ninguno:

a) SEV1 de 12 minutos sin pérdida de datos
b) El disco llegó al 99 % y alguien lo vio por casualidad
c) Tercer incidente igual en dos meses
d) Un entorno de pruebas se reinició una vez
e) Se perdieron 30 filas en una conmutación

**Ejercicio 2. Reconstruir y medir.** Despliegue a las 14:00; sesiones abiertas crecen desde las 14:02; primeros errores a las 14:10; alerta a las 14:22; mitigado a las 14:40; normal a las 14:55.

a) Calcula detección, mitigación y recuperación desde los primeros errores.
b) ¿Qué señal habría permitido actuar antes?
c) ¿De qué fuentes sale cada hora?
d) El servicio estuvo caído 18 minutos y el objetivo es 99,9 % en 30 días. ¿Qué porcentaje del presupuesto se consumió?
e) En otro incidente falló el 25 % de las peticiones durante 40 minutos. Con carga constante, ¿a cuántos minutos completos equivale?

**Ejercicio 3. Analizar factores.** Una aplicación dejó transacciones abiertas y agotó las conexiones de PostgreSQL. No había límite de tiempo ni por servicio, la alerta avisaba al 98 % y nadie probó ese caso.

a) Indica desencadenante, factores contribuyentes y condición latente.
b) Asocia cada fallo a una capa de defensa.
c) Escribe el ajuste de PostgreSQL que limita ese tipo de sesión a 5 minutos para el rol `ventas_api`.
d) ¿Qué límite pondrías en el pool?
e) ¿Qué factor redujo el daño si la versión se revirtió en 4 minutos?

**Ejercicio 4. Mejorar acciones.** Reescribe con tipo, responsable, fecha y verificación:

a) «Mejorar la monitorización»
b) «Tener más cuidado con los cambios»
c) «Formar a la gente»
d) «Revisar los backups»
e) Hay 18 acciones para un equipo de tres personas. ¿Qué haces?

**Ejercicio 5. Dirigir el proceso.**

a) Alguien pregunta «¿por qué borraste la tabla?». Reformula la pregunta sin culpar.
b) Prepara el orden de una reunión de 60 minutos.
c) El informe se escribe seis semanas después. ¿Qué se pierde?
d) Escribe un resumen de cuatro líneas para la dirección sobre el caso del Ejercicio 3.
e) El 40 % de las acciones está vencido. ¿Qué haces?
f) En un trimestre, 5 de 9 incidentes empezaron por cambios sin revisar. ¿Qué propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Aprender y evitar o reducir otro daño. |
| T2 | Inicia el fallo; permite o agrava el impacto. |
| T3 | No explica qué parte del sistema lo permitió. |
| T4 | Varias defensas fallan a la vez: reforzar varias. |
| T5 | Creer que era evidente porque ya se conoce el final. |
| T6 | Casi hubo daño; se aprende sin pagarlo. |
| T7 | Se analizan hechos y no recuerdos. |
| T8 | Responsable, fecha y prueba de que funciona. |
| T9 | Detectar o decidir tarde también aumenta el daño. |
| P1 | a) Completo. b) Ligero. c) Completo. d) Ninguno. e) Completo, por pérdida de datos. |
| P2 | a) 12, 30 y 45 minutos. b) Crecimiento de transacciones abiertas desde 14:02. c) Despliegues, métricas, registros, alertas y sondas. d) Cerca del 42 %: 18 de 43,2. e) 10. |
| P3 | a) Cambio de aplicación; falta de límites y pruebas; alerta tardía o ajuste ausente. b) Diseño, prueba, base, pool y alertas. c) `ALTER ROLE ... SET idle_in_transaction_session_timeout = '5min'`. d) Conexiones máximas por servicio, con margen. e) Reversión rápida. |
| P4 | a) Alerta concreta y prueba de disparo. b) Revisión o control automático obligatorio. c) Simulacro con resultado medido. d) Restauración periódica con RTO medido. e) Elegir pocas, de mayor efecto, y registrar el resto. |
| P5 | a) Qué información tenía y qué hizo posible la acción. b) Normas, hechos, factores, aciertos, acciones y cierre. c) Recuerdos, registros y detalle de métricas. d) Hecho, impacto, causa principal y medidas. e) Revisar prioridad, recursos y escalar. f) Revisión de base integrada en los cambios. |
