# Examen diario — Semana 72, Día 5: Gestión de riesgos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 72, Día 5: *Gestión de riesgos*), `FUNDAMENTALS/S72D5_GESTION_DE_RIESGOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de valoración y decisión):**
  - Amenaza, vulnerabilidad, probabilidad e impacto.
  - Riesgo inherente y residual.
  - Mitigar, transferir, evitar y aceptar.
  - Matriz y cálculo económico.
  - Registro, propietarios e indicadores.
  - Excepciones y comunicación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditoría integral → Semana 72, Día 6 (no se evalúa).
  - Validación, rollback y cutover de migraciones → Semana 73.
  - DR y backups inmutables (Semana 51), pruebas de recuperación (Semana 52), multirregión (Semana 68), postmortems (Semana 70), capacidad y costes (Semana 71) y seguridad, auditorías, cumplimiento y protección de datos (Semana 72, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre amenaza y vulnerabilidad?

2. ¿Qué diferencia hay entre riesgo inherente y residual?

3. ¿Qué es el apetito de riesgo?

4. ¿Cuáles son las cuatro formas de tratar un riesgo?

5. ¿Por qué contratar un seguro no elimina el riesgo?

6. ¿Quién debe aceptar un riesgo y por qué no lo hace el DBA solo?

7. ¿Qué ventaja y qué límite tiene una matriz de colores?

8. ¿Qué es un KRI y en qué se diferencia de contar incidentes?

9. ¿Por qué un control que existe puede no reducir el riesgo?

---

## Sección práctica

**Ejercicio 1. Redactar riesgos.** Convierte cada frase en «causa → evento → consecuencia» y elige un propietario:

a) «Los backups están en la misma red»
b) «Solo Marta sabe manejar Data Guard»
c) «La base usa una versión sin soporte»
d) «Hay una clave `integer` muy avanzada»
e) «Tenemos problemas de seguridad»

**Ejercicio 2. Elegir tratamiento.** Indica mitigar, transferir, evitar o aceptar, y justifica:

a) Se guardan números de tarjeta que ya no se necesitan
b) Una base de informes puede estar parada 6 horas sin daño importante
c) Un ransomware podría cifrar también los backups
d) El equipo no puede cubrir averías del hardware por la noche
e) Una sola persona conoce un sistema crítico

**Ejercicio 3. Calcular.** Un fallo grave ocurre una vez cada 5 años y cuesta 400.000 €. Un control cuesta 15.000 € al año y reduce la pérdida a 50.000 € por fallo.

a) Calcula la frecuencia anual.
b) Calcula la pérdida anual esperada actual.
c) Calcúlala con el control.
d) ¿Compensa? Muestra el ahorro neto anual.
e) ¿Por qué conviene usar rangos en lugar de un solo número?
f) ¿Qué efectos no aparecen en este cálculo?

**Ejercicio 4. Llevar el registro.** El DR existe desde hace dos años, pero nunca se ha probado.

a) Escribe una entrada completa del registro, con escenario, controles, nivel, propietario, plan y fecha.
b) ¿Qué valor das a ese DR como control?
c) Propón dos KRI con umbral.
d) La prueba tarda 5 horas y el objetivo era 1. ¿Qué cambia en el registro?
e) ¿Cuándo vuelves a revisarlo?

**Ejercicio 5. Decidir y comunicar.**

a) Escribe para la dirección un mensaje de cinco líneas sobre el riesgo de ransomware, con opciones y una decisión clara.
b) Redacta la aceptación del caso 2b, con caducidad.
c) Un riesgo se aceptó hace cuatro años y nadie lo revisó. ¿Qué haces?
d) Todos los riesgos están marcados como «altos». ¿Qué falla y cómo lo corriges?
e) Un riesgo es muy poco probable, pero podría cerrar la empresa. ¿Lo ignoras?
f) Dirección no aprueba el gasto. ¿Qué dejas registrado?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Lo que puede causar daño; la debilidad que lo permite. |
| T2 | Antes y después de los controles. |
| T3 | Riesgo que la organización está dispuesta a asumir. |
| T4 | Mitigar, transferir, evitar y aceptar. |
| T5 | Paga parte del daño, pero la parada y la reputación siguen. |
| T6 | El propietario con autoridad; el DBA informa y propone. |
| T7 | Fácil de entender; subjetiva y poco precisa. |
| T8 | Avisa antes del daño; los incidentes ya ocurrieron. |
| T9 | Puede fallar o no haberse probado. |
| P1 | Escenarios concretos con evento y consecuencia; propietario de negocio con autoridad. En e) se pide precisar qué debilidad, qué puede pasar y a quién afecta. |
| P2 | a) Evitar: borrar y dejar de guardar. b) Aceptar, documentado. c) Mitigar: copia aislada e inmutable. d) Transferir en parte: soporte o servicio gestionado. e) Mitigar: formar a otra persona y practicar. |
| P3 | a) 0,2. b) 80.000 €. c) 10.000 €. d) Sí: 70.000 menos 15.000, 55.000 € netos. e) Son estimaciones inciertas. f) Reputación, sanciones, clientes o personas. |
| P4 | a) Campos completos y escenario claro. b) Poco o sin demostrar hasta probarlo. c) Días desde la última prueba y tiempo medido, por ejemplo. d) Sube el riesgo residual y se crea un plan. e) Tras cambios o pruebas y en fecha fijada. |
| P5 | a) Impacto, situación, opciones, coste y petición. b) Riesgo, motivo, controles, aprobación, vigencia y revisión. c) Revalorar y pedir una nueva decisión. d) Faltan criterios: definir escalas y justificar. e) No: preparar respuesta y elevarlo. f) Decisión, responsable, riesgo restante, controles y revisión. |
