# Examen diario — Semana 70, Día 4: Escalamiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 70, Día 4: *Escalamiento*), `FUNDAMENTALS/S70D4_ESCALAMIENTO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de decisión y comunicación):**
  - Niveles de soporte.
  - Escalamiento funcional y jerárquico.
  - Disparadores y matriz.
  - Guardias y relevos.
  - Oracle Support y soporte de PostgreSQL.
  - Desescalamiento y antipatrones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Postmortem → Semana 70, Día 5; simulación → Día 6 (no se evalúa).
  - SLA y documentación → Semana 71; cumplimiento → Semana 72.
  - RPO y RTO (Semana 51), runbooks (Semana 52), alertas (Semana 60), gestión, clasificación y diagnóstico de incidentes (Semana 70, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre pedir ayuda a un experto y pedir una decisión a un responsable?

2. ¿Por qué escalar pronto no es un fracaso?

3. ¿Qué hace cada nivel, de L1 a L4?

4. Nombra cuatro motivos para escalar.

5. ¿Qué ocurre cuando alguien reconoce un aviso?

6. ¿Qué exige al cliente una solicitud Sev 1 en Oracle Support?

7. ¿Por qué la comunidad de PostgreSQL no basta para un incidente crítico?

8. ¿Qué es desescalar?

9. ¿Qué debe quedar claro en un cambio de turno?

---

## Sección práctica

**Ejercicio 1. Decidir a quién avisar.** Indica a quién y qué le pides:

a) `ORA-00600` repetido que reinicia una instancia
b) Hay que perder 40 segundos de datos para recuperar el servicio ahora
c) La guardia primaria no responde en 5 minutos
d) Hay indicios de copia de datos personales
e) El disco de un servicio gestionado falla y su página de estado no informa
f) Dos equipos dicen «no es lo nuestro»

**Ejercicio 2. Escribir un escalamiento.** PostgreSQL reinicia cada 10 minutos por falta de memoria desde un despliegue a las 08:30. Falla el 50 % de los pedidos.

a) Escribe el mensaje a la DBA senior.
b) ¿Qué evidencias adjuntas?
c) Escribe el mensaje a la dirección, sin palabras técnicas.
d) ¿Qué plazo pones a cada petición?
e) Alguien envió solo «la base va mal, ayuda». ¿Qué problema causa?

**Ejercicio 3. Abrir una solicitud a Oracle.** Una instancia RAC 19c cayó tres veces.

a) Escribe el título y el impacto.
b) Nombra cinco datos o archivos que envías.
c) ¿Quién habla con soporte y por qué una sola persona?
d) No hay avance en dos horas y el impacto crece. ¿Qué haces?
e) Soporte recomienda un parámetro oculto. ¿Lo aplicas directamente?

**Ejercicio 4. Diseñar la política.**

a) Escribe una matriz para SEV1 y SEV2 a 0, 15, 30 y 60 minutos.
b) Escribe tres niveles de guardia y sus tiempos.
c) ¿Qué canales usas y por qué más de uno?
d) ¿Cómo compruebas que los contactos funcionan?
e) El 30 % de los avisos llega al tercer nivel sin respuesta. ¿Qué revisas?

**Ejercicio 5. Resolver situaciones.**

a) Un DBA lleva dos horas solo y dice «ya casi está». ¿Qué debió ocurrir?
b) Escribe un relevo para un incidente de 9 horas con un parámetro temporal y una solicitud abierta.
c) Presenta al negocio dos opciones: 15 minutos con 40 segundos de pérdida o 3 horas sin pérdida. ¿Qué más incluyes?
d) Se abre Sev 1, pero nadie estará localizable esta noche. ¿Qué puede ocurrir?
e) El servicio vuelve y 14 personas siguen en la llamada. ¿Qué haces?
f) Un guardia nuevo despertó a la senior por una falsa alarma razonable. ¿Cómo reaccionas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Conocimiento técnico; autoridad para decidir. |
| T2 | Reduce el daño y trae ayuda a tiempo. |
| T3 | Registro y guía; especialistas; expertos; proveedores. |
| T4 | Tiempo, severidad, conocimiento, autoridad u otros válidos. |
| T5 | Tiene responsable y se detiene la subida automática. |
| T6 | Contacto disponible todo el día. |
| T7 | No garantiza tiempos de respuesta. |
| T8 | Liberar personas y bajar el nivel cuando mejora. |
| T9 | Estado, acciones, cambios temporales y pendientes. |
| P1 | a) Experto y Oracle Support. b) Dueño del negocio, decisión. c) Guardia secundaria. d) Seguridad y protección de datos. e) Soporte de la nube, con caso abierto. f) Coordinador: ambos juntos y con datos. |
| P2 | a) Impacto, hora, cambio, hechos, acciones y petición. b) Mensajes del sistema, registros, memoria y cambio. c) Impacto, plan y decisión necesaria. d) Minutos concretos según impacto. e) La persona empieza de cero. |
| P3 | a) Versión, error y servicio afectado. b) Parches, alert log, ADR, TFA y AWR, por ejemplo. c) Evita mensajes contradictorios y pérdidas. d) Pedir escalamiento por teléfono o vía contractual. e) No: evaluar, aprobar y poder revertir. |
| P4 | a) Guardia, experto, proveedor y dirección con tiempos crecientes. b) Primaria, secundaria y responsable. c) Aplicación, SMS y llamada; uno puede fallar. d) Pruebas periódicas y simulacros. e) Turnos, teléfonos, carga y calendario. |
| P5 | a) Disparador por tiempo y coordinador. b) Impacto, hipótesis, acciones, parámetro, solicitud, contactos y próxima decisión. c) Riesgos, recomendación, plazo y registro de quien decide. d) La solicitud puede bajar de nivel. e) Liberar a quien no hace falta y comunicar estado. f) Agradecer y mejorar criterios. |
