# Examen diario — Semana 39, Día 1: Capacity Planning

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 39, Día 1: *Capacity Planning*), `FUNDAMENTALS/S39D1_CAPACITY_PLANNING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y planificación):**
  - Vocabulario de capacidad; SLI, SLO y SLA.
  - Degradación no lineal y leyes operacionales.
  - Tipos de capacidad y recursos que se planifican.
  - Ciclo de planificación: línea base, impulsores de negocio, pronóstico y disparadores.
  - Margen, diseño para fallo, conjunto de trabajo y capacidad efectiva.
  - Puntos de atención propios de cada motor; licenciamiento como recurso.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - CPU en detalle → Semana 39, Día 2; RAM → Día 3; E/S → Día 4; cuellos de botella → Día 5.
  - RAC → Semana 49; alta disponibilidad → Semanas 46 y 50; monitorización → Semana 60; nube → Semanas 61 y 62; particionamiento → Semana 68.
  - Colas y ley de Little (Semana 38, Día 4) y AWR se dan por conocidos.

---

## Sección teórica

1. Diferencia SLI, SLO y SLA. ¿Por qué no se puede afirmar que un sistema "tiene capacidad suficiente" sin un SLO?

2. ¿Por qué un recurso al 90 % no dispone realmente de un 10 % útil?

3. Compara los tipos de capacidad: almacenamiento, procesamiento, concurrencia y límites lógicos. ¿Cómo se pronostica cada uno?

4. ¿Qué es un impulsor de negocio y por qué mejora la extrapolación de una curva técnica?

5. ¿Cuándo usarías un modelo lineal, uno compuesto y uno estacional?

6. ¿Qué es el *lead time* y cómo determina el momento de actuar?

7. ¿Por qué se planifica con percentiles de ventanas sostenidas y no con la media ni con el máximo absoluto?

8. ¿Qué es el conjunto de trabajo y por qué provoca un escalón y no una rampa?

9. Da tres ejemplos de capacidad nominal que no coincide con la efectiva.

---

## Sección práctica

**Ejercicio 1. Proyectar almacenamiento.** Un volumen de 3.000 GB tiene 2.100 GB ocupados. El umbral operativo es el 80 %. La ampliación tarda 4 meses y se exigen 2 de margen de seguridad.

a) Con un crecimiento lineal de 50 GB al mes, ¿cuándo se alcanza el umbral?
b) ¿Y con un crecimiento compuesto del 2,5 % mensual?
c) ¿Hay que actuar ya? Aplica la regla a ambos modelos.
d) Negocio anuncia una migración que añadirá 150 GB dentro de dos meses. Recalcula a).
e) ¿Qué consumos, además de tablas e índices, comprobarías antes de dar por buena la cifra?

**Ejercicio 2. Proyectar CPU.** En el pico hay 900 transacciones por segundo, cada una con 16 ms de CPU, en un servidor de 32 núcleos. Negocio prevé un 60 % más en un año. El umbral de diseño es el 70 %.

a) Calcula la utilización actual y la futura.
b) ¿Se supera el umbral?
c) Un trabajo de ajuste reduce el coste a 12 ms. Recalcula el futuro.
d) Si fueran dos nodos activos, cada uno con la utilización actual, ¿qué ocurriría al fallar uno?
e) En Oracle, ¿por qué el ajuste puede ser económicamente preferible a añadir núcleos?

**Ejercicio 3. Concurrencia y recurso limitante.**

a) Con 1.440 transacciones por segundo y 25 ms de respuesta, ¿cuántas sesiones activas hay de media?
b) ¿Y si la respuesta sube a 100 ms por contención? ¿Qué puede encadenarse?
c) Cada transacción usa 12 ms de CPU (16 núcleos) y 1,5 ms del dispositivo de log, que atiende una petición a la vez. Calcula el máximo teórico de cada recurso.
d) ¿Cuál limita? ¿Sirve de algo duplicar los núcleos?
e) ¿Qué simplificación hay en este modelo respecto al log?

**Ejercicio 4. Detectar pronósticos equivocados.** Explica el error y qué comprobarías:

a) "La tabla crece un 8 % al mes, así que el negocio crece un 8 %." El número de filas no cambia (PostgreSQL).
b) "La CPU está al 40 % de media diaria: sobra."
c) "El tablespace tiene `AUTOEXTEND`: el espacio no es un problema."
d) "`pg_wal` pasó de 20 a 400 GB en un día: hay que ampliar el disco."
e) "La base ocupa 2 TB, luego necesitamos 2 TB de RAM."
f) "Tenemos `max_connections = 1000`, luego soportamos 1.000 sesiones activas."

**Ejercicio 5. Elaborar el plan.** Una empresa prevé duplicar los pedidos en 18 meses y tiene una campaña anual que triplica el tráfico durante tres días.

a) Enumera los datos que recogerías, con granularidad y retención.
b) ¿Cómo separarías la carga en clases? ¿Se duplicarán todas?
c) Relaciona pedidos con CPU y con espacio mediante fórmulas.
d) Propón cuatro palancas, ordenadas de menor a mayor coste.
e) ¿Cómo validas el pronóstico antes y después de la campaña?
f) Redacta el resumen del plan para dirección en cinco líneas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Medida, objetivo interno y compromiso contractual. Sin objetivo no hay umbral de suficiencia. |
| T2 | El tiempo de respuesta ya se ha multiplicado y crece de forma explosiva. |
| T3 | Acumulativa, por tendencia; instantánea, por picos; por demanda simultánea; límites internos, por ritmo de consumo. |
| T4 | Magnitud de negocio que explica el consumo; permite aplicar previsiones comerciales. |
| T5 | Incremento absoluto estable; porcentual; patrones recurrentes con un ciclo completo de historia. |
| T6 | Tiempo de aprovisionamiento: se actúa cuando el agotamiento cae dentro de ese plazo más el margen. |
| T7 | La media oculta los picos y el máximo puede ser una anomalía. |
| T8 | Datos accedidos con frecuencia: al dejar de caber, aparecen lecturas físicas de golpe. |
| T9 | Disco con reservas, vCPU con SMT o *steal*, IOPS limitadas por la instancia, conexiones. |
| P1 | a) (2.400 − 2.100) / 50 = 6 meses. b) ln(1,143) / ln(1,025) ≈ 5,4 meses. c) Sí: 6 y 5,4 no superan los 6 exigidos. d) 3 meses: ya se llega tarde. e) WAL o *redo* archivado, temporales, undo, hinchazón, copias locales. |
| P2 | a) 14,4 / 32 = 45 %; 23,04 / 32 = 72 %. b) Sí, por poco. c) 17,28 / 32 = 54 %. d) El otro pasaría al 90 %: degradación severa. e) Las licencias por núcleo superan el coste del hardware. |
| P3 | a) 36. b) 144: agotamiento del pool, más memoria y más contención. c) CPU: 16 / 0,012 ≈ 1.333; log: 1 / 0,0015 ≈ 667 por segundo. d) El log; no. e) Las confirmaciones se agrupan: el coste por transacción baja con la concurrencia. |
| P4 | a) Hinchazón: `VACUUM`, transacciones largas. b) Mirar los picos sostenidos. c) Limitado por `MAXSIZE` y por el espacio real del sistema de archivos o grupo de discos. d) Slot huérfano o archivado fallido, no crecimiento. e) Importa el conjunto de trabajo. f) Las limitan CPU y memoria. |
| P5 | a) Minutos para picos y 12–24 meses de retención; sistema, motor y negocio. b) OLTP, lotes, informes y mantenimiento; no todas dependen de los pedidos. c) CPU = pedidos por hora × coste unitario; espacio = pedidos × bytes con índices. d) Ajuste, archivado, redistribución, réplicas o ampliación. e) Prueba de carga previa y comparación con lo real para recalibrar. f) Situación, previsión, riesgo, acción con fecha y coste. |
