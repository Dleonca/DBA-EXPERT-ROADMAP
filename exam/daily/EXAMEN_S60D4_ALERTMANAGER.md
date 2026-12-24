# Examen diario — Semana 60, Día 4: Alertmanager

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 60, Día 4: *Alertmanager*), `FUNDAMENTALS/S60D4_ALERTMANAGER.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño de alertas):**
  - Recorrido desde la regla hasta el aviso.
  - Rutas, agrupación e intervalos.
  - Inhibición y silencios.
  - Severidad, acción y runbook.
  - Fatiga de alertas.
  - Vigilancia de la propia cadena y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Alertas basadas en logs → Semana 60, Día 5.
  - Clasificación y escalamiento de incidentes → Semana 70; SLO → Semana 71.
  - Prometheus, exporters y Grafana (Semana 60, Días 1 a 3), runbooks (Semana 52) y mantenimiento por nodos (Semana 56) se dan por conocidos.

---

## Sección teórica

1. ¿Qué hace Prometheus y qué hace Alertmanager?

2. ¿Qué diferencia hay entre etiquetas y anotaciones?

3. ¿Qué diferencia hay entre agrupación, inhibición y silencio?

4. ¿Qué hacen `group_wait`, `group_interval` y `repeat_interval`?

5. ¿Qué efecto tiene un `for` demasiado corto y uno demasiado largo?

6. ¿Qué cuatro condiciones debe cumplir una alerta que despierta a alguien?

7. ¿Por qué algunas alertas de datos no deben esperar a que haya síntomas?

8. ¿Qué detecta una alerta que siempre está activa?

9. ¿Por qué cada Prometheus envía sus alertas a todos los Alertmanager?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica severidad, canal y si es alerta o solo panel:

a) No hay primario en producción
b) CPU al 90 % durante tres minutos, sin efecto en los usuarios
c) El archivado de WAL falla desde hace 20 minutos
d) La última copia de una base diaria tiene 30 horas
e) Una instancia de pruebas está caída a las 03:00
f) Terminó un cambio de primario planificado

**Ejercicio 2. Escribir reglas.**

a) Instancia PostgreSQL caída durante dos minutos.
b) Conexiones por encima del 85 % durante 15 minutos.
c) Fallos de archivado recientes.
d) Copia con más de 26 horas.
e) El archivado está detenido, pero no produce errores. ¿Qué regla añades?
f) ¿Qué etiquetas y anotaciones llevan todas?

**Ejercicio 3. Calcular y enrutar.** PostgreSQL cae a las 03:00:00. La recolección y la evaluación son cada 30 segundos, `for` es de 2 minutos y `group_wait` es de 30 segundos.

a) Estima cuándo llega el primer aviso.
b) ¿Qué parámetro reducirías para avisar antes y qué coste tiene?
c) Escribe las rutas: críticas de producción a la guardia; avisos al chat en horario laboral.
d) Con esas rutas, ¿dónde va una alerta crítica de pruebas a las 03:00?
e) Una alerta nueva no tiene la etiqueta `equipo`. ¿Dónde acaba y cómo lo evitas?

**Ejercicio 4. Reducir el ruido.** Cae un servidor con tres instancias. La guardia recibe 14 mensajes. En un mes hubo 240 avisos y 36 requirieron acción.

a) ¿Qué agrupas y con qué etiquetas?
b) Escribe una inhibición por servidor caído.
c) La inhibición no funciona. ¿Qué etiqueta puede faltar?
d) Calcula el porcentaje de avisos útiles e interprétalo.
e) Diseña una revisión mensual en cuatro pasos.

**Ejercicio 5. Mantener y comprobar.**

a) Escribe un silencio de dos horas para actualizar `pg-erp`, solo con las alertas esperadas.
b) Un compañero silencia `cluster=pg-erp` durante 30 días. ¿Qué riesgo hay?
c) Durante el mantenimiento salta la alerta de disco. ¿Debe llegar?
d) Escribe la alerta siempre activa y describe su recorrido hasta el servicio externo.
e) Diseña la prueba automática de la regla de instancia caída, con dos momentos de comprobación.
f) ¿Dónde guardas las claves de los canales?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Evalúa condiciones; reúne, dirige y envía avisos. |
| T2 | Identidad y ruta; información para la persona. |
| T3 | Reúne; suprime por otra alerta; suprime durante un tiempo. |
| T4 | Primera espera; novedades del grupo; recordatorios. |
| T5 | Falsos avisos; aviso tardío. |
| T6 | Real, urgente, accionable y con runbook. |
| T7 | Cuando aparece el síntoma puede ser tarde. |
| T8 | Que la cadena de alertas se ha roto. |
| T9 | Forman un clúster y eliminan duplicados: evita un punto único. |
| P1 | a) Crítica, guardia. b) Panel. c) Crítica, guardia. d) Aviso, chat o ticket. e) Aviso en horario laboral. f) Información. |
| P2 | a) `pg_up == 0` y `for: 2m`. b) Proporción mayor de 0,85 y `for: 15m`. c) `increase` de fallos. d) Antigüedad mayor de 26 horas. e) Tiempo desde el último WAL archivado, con cuidado si no hay actividad. f) Severidad, equipo, resumen y runbook. |
| P3 | a) Entre 03:02:30 y 03:03:30, más el envío. b) `for` o `group_wait`; más falsos avisos o mensajes separados. c) Rutas por equipo, entorno y severidad, con intervalo de tiempo. d) Al chat, cuando empiece el horario; no a la guardia. e) Al receptor por defecto: exigirla en la revisión. |
| P4 | a) Por alerta y clúster o servidor. b) `NodoCaido` como origen e `equal` por nodo. c) El nodo común en ambas alertas. d) 15 %: hay demasiado ruido. e) Contar, buscar las sin acción, ajustar o eliminar y revisar incidentes sin alerta. |
| P5 | a) `amtool silence add` con clúster, alertas, duración, autor y motivo. b) Oculta fallos nuevos y graves. c) Sí: no era una alerta esperada. d) `vector(1)`; Prometheus, Alertmanager y un servicio que avisa si falta. e) Aún pendiente antes de dos minutos y activa después. f) En archivos o secretos, fuera de Git. |
