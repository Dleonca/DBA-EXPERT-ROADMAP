# Examen diario — Semana 62, Día 3: Servicios administrados

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 62, Día 3: *Servicios administrados*), `FUNDAMENTALS/S62D3_SERVICIOS_ADMINISTRADOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y decisión):**
  - Modelos de servicio y responsabilidades.
  - Criterios técnicos y coste total.
  - Acuerdo de disponibilidad y realidad operativa.
  - Dependencia del proveedor y plan de salida.
  - Estándares y control de una flota.
  - Nuevo trabajo del DBA.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - IAM → Semana 62, Día 4; redes → Día 5; comparación cloud → Día 6 (no se evalúa).
  - SLO, capacidad y costes en la gestión → Semana 71; cumplimiento → Semana 72.
  - AWS (Semana 61), Azure y OCI (Semana 62, Días 1 y 2), Kubernetes con operadores (Semana 59), RPO y RTO se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una base en una máquina virtual y un servicio administrado?

2. ¿Qué responsabilidades nunca pasan al proveedor?

3. ¿Por qué más gestión significa menos control?

4. ¿Qué incluye el coste total que no aparece en la factura?

5. ¿Por qué un SLA no garantiza la disponibilidad de tu aplicación?

6. ¿Qué crea dependencia del proveedor?

7. ¿Para qué sirve probar un plan de salida?

8. ¿Qué cambia en el trabajo del DBA?

9. ¿Por qué un estándar debe comprobarse automáticamente?

---

## Sección práctica

**Ejercicio 1. Asignar responsabilidades.** Un servicio administrado tiene estos incidentes. ¿Quién responde y por qué?

a) Una consulta tarda 40 minutos
b) Falla el servidor físico
c) Se pierde una base sin copias configuradas
d) La versión llega a fin de soporte y se actualiza sola
e) Una cuenta de la aplicación puede borrar todas las tablas

**Ejercicio 2. Comparar con criterios.** Puntuación de 0 a 10:

| Criterio | Peso | Administrado | Kubernetes |
|---|---|---|---|
| Compatibilidad | 30 % | 9 | 10 |
| Recuperación | 30 % | 8 | 7 |
| Operación | 20 % | 9 | 5 |
| Coste | 20 % | 6 | 8 |

a) Calcula el total de cada opción.
b) ¿Qué recomiendas?
c) Descubres que falta una extensión imprescindible en el servicio administrado. ¿Sirve todavía el total?
d) ¿Quién debe acordar los pesos y cuándo?
e) Añade dos criterios que falten y justifícalos.

**Ejercicio 3. Calcular el coste de tres años.** La hora de trabajo cuesta 50 €.

| Concepto mensual | Administrado | Propio |
|---|---|---|
| Infraestructura | 3.000 € | 1.500 € |
| Trabajo | 10 horas | 60 horas |

a) Calcula ambos totales a 36 meses.
b) ¿Con cuántas horas mensuales en la opción propia se igualan los costes?
c) Añade tres costes que falten.
d) Un SLA promete 99,95 % al mes. Calcula los minutos de caída permitidos en 30 días.
e) La base cae 60 minutos y el proveedor devuelve el 10 % de la factura. ¿Cubre el daño? Explica.

**Ejercicio 4. Elegir una plataforma.** Decide y anota el riesgo principal:

a) ERP mediano, sin necesidades especiales, equipo de dos DBAs
b) PostgreSQL con extensión propia
c) Datos que deben permanecer en las instalaciones
d) 80 microservicios sobre Kubernetes, con equipo de plataforma maduro
e) Oracle con RAC en la nube
f) Análisis ocasional, con uso muy variable

**Ejercicio 5. Gobernar la flota.** Hay 45 bases en tres nubes. Algunas son públicas y nadie conoce al responsable de nueve.

a) Escribe un estándar de ocho puntos para bases críticas.
b) ¿Qué arreglas en la primera semana?
c) Describe cómo detectas y cómo impides una base pública.
d) Escribe un plan de salida para una base PostgreSQL de 300 GB.
e) La copia lógica de salida es semanal. ¿Qué pérdida máxima aceptas si es tu único recurso?
f) ¿Qué avisos del proveedor sigues y cómo entran en tu planificación?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El cliente opera sistema y motor; lo hace el proveedor. |
| T2 | Datos, accesos, diseño, consultas y coste. |
| T3 | El proveedor limita lo que podría romper su automatización. |
| T4 | Trabajo, riesgo, formación y migración. |
| T5 | Tiene exclusiones y no incluye red ni aplicación. |
| T6 | Funciones propias, formatos, integración, datos y conocimiento. |
| T7 | Confirma que funciona, cuánto tarda y qué falta. |
| T8 | Menos instalación; más diseño, seguridad, pruebas y coste. |
| T9 | Las configuraciones cambian y una revisión manual no basta. |
| P1 | a) Cliente. b) Proveedor. c) Cliente: debía configurarlas. d) Compartida: el cliente debía planificar. e) Cliente. |
| P2 | a) 8,1 y 7,7. b) Administrado, si cumple los requisitos. c) No: un requisito obligatorio elimina la opción. d) Técnicos y negocio, antes de puntuar. e) Por ejemplo, seguridad y portabilidad. |
| P3 | a) 126.000 € y 162.000 €. b) 40 horas. c) Licencias, tráfico, guardias, incidentes o formación. d) 21,6 minutos. e) No: es un crédito, no una compensación del negocio. |
| P4 | a) Administrado; límites y dependencia. b) Kubernetes o máquina virtual; más operación. c) Propio o Cloud@Customer; capacidad y coste. d) Operador; complejidad. e) Exadata o Base Database; coste y licencias. f) Serverless o autónomo; coste variable. |
| P5 | a) Disponibilidad, red privada, cifrado, copias, accesos, alertas, pruebas y etiquetas. b) Exposición pública, copias y responsables. c) Regla de detección; política que bloquea la creación. d) Destino probado, replicación lógica, corte, dependencias y coste. e) Hasta siete días. f) Versiones, mantenimiento y retiradas; calendario con pruebas. |
