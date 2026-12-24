# Examen diario — Semana 73, Día 5: Cutover

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 73, Día 5: *Cutover*), `FUNDAMENTALS/S73D5_CUTOVER.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de dirección y ejecución):**
  - Runbook, fases y roles.
  - Elección del momento y preparación.
  - Congelación de escrituras y procesos.
  - Cambio de conexiones y comprobaciones.
  - Desviaciones y puntos de decisión.
  - Comunicación, hipercuidado y cierre.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Migración simulada → Semana 73, Día 6 (no se evalúa).
  - Proyecto final → Semana 74 en adelante.
  - Runbooks (Semana 52), gestión de incidentes y comunicación (Semana 70), gestión de cambios (Semana 71) y estrategia, sincronización, validación y rollback (Semana 73, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es el cutover?

2. ¿Qué debe tener cada paso del runbook?

3. ¿Por qué se congela una versión del runbook?

4. ¿Qué diferencia hay entre pedir que no se escriba y comprobar que no se escribe?

5. ¿Por qué se paran los trabajos programados?

6. ¿Por qué la ventana debe incluir la vuelta atrás?

7. ¿Qué hace el escriba?

8. ¿Por qué se prueba el sistema antes de abrirlo a los usuarios?

9. ¿Cuánto debería durar el hipercuidado?

---

## Sección práctica

**Ejercicio 1. Ordenar el cambio.** Ordena estos pasos y añade dos puntos de decisión:

- Redirigir las conexiones
- Esperar a que el retraso sea cero
- Avisar del inicio
- Bloquear las escrituras del origen
- Hacer pruebas de negocio
- Parar trabajos e integraciones
- Validar datos críticos
- Ajustar secuencias
- Abrir a los usuarios
- Activar trabajos en el destino

**Ejercicio 2. Escribir tres pasos.** Completa hora relativa, acción exacta, responsable, comprobación, duración y qué hacer si falla:

a) Bloquear escrituras en un origen PostgreSQL
b) Comprobar que no queda retraso en el slot
c) Redirigir PgBouncer al destino

**Ejercicio 3. Verificar.**

a) Escribe una consulta de PostgreSQL para encontrar sesiones de clientes con una transacción de escritura o una transacción abierta.
b) ¿Qué valor miras dos veces para confirmar que no hay actividad de escritura?
c) ¿Qué vista usarías en Oracle para ver las sesiones?
d) Escribe cuatro pruebas rápidas de negocio para una tienda.
e) Tras el cambio aparece una conexión nueva en el origen. ¿Qué haces?

**Ejercicio 4. Controlar el tiempo.** Las escrituras se bloquean a las 02:05 y los usuarios vuelven a escribir a las 02:48.

a) ¿Cuánto duró la interrupción de escrituras para ellos?
b) Un paso previsto para 10 minutos lleva 18. El límite es un 50 % más. ¿Se ha superado?
c) ¿Qué decide el responsable y con qué datos?
d) Aparece un error sin solución conocida. ¿Cómo limitas el diagnóstico?
e) Una persona clave no contesta. ¿Qué debía estar previsto?

**Ejercicio 5. Comunicar y cerrar.**

a) Escribe el aviso de una semana antes.
b) Escribe el mensaje final.
c) Nombra seis indicadores del panel de hipercuidado.
d) Un trabajo de facturación se ejecutó en los dos sistemas. Explica qué faltó y cómo respondes.
e) A los tres días todo va bien y quieren apagar el origen. El cierre mensual es dentro de dos semanas. ¿Qué respondes?
f) Escribe un informe de cierre de seis líneas con tiempos previstos y reales.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Paso controlado del servicio al sistema nuevo. |
| T2 | Hora, acción, responsable, resultado esperado y duración. |
| T3 | Todos ejecutan lo mismo que se ensayó. |
| T4 | La primera es una intención; la segunda, una prueba. |
| T5 | Podrían escribir, duplicarse o perderse. |
| T6 | Si no, puede faltar tiempo para volver. |
| T7 | Anota horas reales y decisiones. |
| T8 | Descubrir fallos antes que ellos. |
| T9 | Hasta superar un ciclo importante del negocio. |
| P1 | Avisar, parar trabajos, bloquear, retraso cero, secuencias, validar, decidir, redirigir, activar trabajos, probar, decidir y abrir. Se acepta activar los trabajos después de probar, si se justifica. |
| P2 | Pasos ejecutables y completos: a) sin sesiones de escritura; b) LSN confirmado igual al actual, con un límite de tiempo; c) `SHOW SERVERS` apunta al destino. Cada fallo lleva a esperar, corregir o volver. |
| P3 | a) `backend_xid` no nulo o `idle in transaction`. b) LSN del origen. c) `V$SESSION`. d) Alta, pago, cambio y consulta, por ejemplo. e) Bloquear, identificar, revisar escrituras y corregir su configuración. |
| P4 | a) 43 minutos. b) Sí: el límite era 15. c) Esperar, corregir o volver, según tiempo restante y riesgo. d) Plazo fijo y vuelta atrás al terminar. e) Suplente con accesos probados. |
| P5 | a) Fecha, duración, impacto, acción y contacto. b) Disponible, hora y cómo avisar de fallos. c) Latencia, errores, planes, réplicas, backup, vuelta atrás o incidencias. d) Parada comprobada en origen: contener, identificar duplicados y corregir con negocio. e) Esperar al cierre y a la decisión formal. f) Tiempos, desviaciones, decisiones, datos, resultado y lecciones. |
