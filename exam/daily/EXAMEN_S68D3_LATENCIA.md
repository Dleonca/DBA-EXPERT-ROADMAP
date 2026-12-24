# Examen diario — Semana 68, Día 3: Latencia

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 68, Día 3: *Latencia*), `FUNDAMENTALS/S68D3_LATENCIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y diagnóstico):**
  - Límite físico y componentes de la latencia.
  - Viajes de ida y vuelta.
  - Ley de Little y percentiles.
  - Coste de la confirmación.
  - Ventana de red y ancho de banda.
  - Medición y técnicas de reducción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Quorum → Semana 68, Día 4; consenso → Día 5.
  - Extensiones → Semana 69; SLO en gestión y capacidad → Semana 71.
  - Esperas y tuning, pools (Semana 50), monitoreo (Semana 60), OLTP (Semana 66), consistencia (Semana 67) y arquitecturas multirregión (Semana 68, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué ningún ajuste de software elimina la latencia entre regiones?

2. ¿Qué dos caminos hay para reducir el tiempo de red?

3. ¿Por qué la media engaña?

4. ¿Qué dice la ley de Little?

5. ¿Qué espera la confirmación con una réplica síncrona?

6. ¿Por qué una transacción lenta en la red perjudica a otras?

7. ¿Qué mide `pg_stat_statements` y qué deja fuera?

8. ¿Qué indica una sesión con transacción abierta y espera `ClientRead`?

9. ¿Por qué la aplicación debe estar cerca del primario?

---

## Sección práctica

**Ejercicio 1. Calcular viajes.** Una operación hace 8 sentencias, una por viaje.

a) Calcula el tiempo de red con ida y vuelta de 0,4 ms, 1,5 ms y 80 ms.
b) Se agrupan en 2 viajes. Calcula el caso de 80 ms.
c) Dos centros están unidos por 1.200 km de fibra. ¿Cuál es el tiempo mínimo teórico de ida y vuelta?
d) ¿Por qué el valor medido será mayor?
e) Propón dos formas de reducir viajes en la aplicación.

**Ejercicio 2. Calcular concurrencia y lotes.**

a) Hay 500 transacciones por segundo de 4 ms. ¿Cuántas están en curso de media?
b) La latencia sube a 40 ms. ¿Cuántas ahora?
c) El pool tiene 15 conexiones. ¿Qué ocurre?
d) Un proceso confirma 100.000 filas una a una, a 5 ms cada confirmación. ¿Cuánto tarda solo en confirmar?
e) ¿Y si confirma cada 1.000 filas? ¿Qué precio tiene agrupar?

**Ejercicio 3. Analizar percentiles.** p50 = 4 ms, p95 = 20 ms, p99 = 600 ms y media = 12 ms.

a) ¿Qué viven la mayoría y el 1 % más lento?
b) Una página hace 20 llamadas independientes. ¿Qué probabilidad tiene de sufrir al menos una llamada del 1 % más lento?
c) Da cuatro causas posibles de esa cola.
d) ¿Qué objetivo propondrías en vez de «media menor de 20 ms»?
e) El servidor mide 3 ms y la aplicación 90 ms. ¿Dónde buscas?

**Ejercicio 4. Reducir la latencia.**

a) Escribe en PostgreSQL una sola sentencia que inserte muchas filas desde dos arrays.
b) ¿Qué técnica usarías en Oracle desde Python?
c) ¿Qué hace el modo *pipeline* y cuándo conviene?
d) Una consulta de 50.000 filas las trae de 10 en 10. Calcula los viajes y los que habría de 1.000 en 1.000.
e) ¿Qué dato admitiría `synchronous_commit = off` y cuál no?

**Ejercicio 5. Diagnosticar y decidir.**

a) Tras una conmutación entre zonas, todo va más lento sin cambiar los planes. Explica y corrige.
b) En Oracle domina `log file sync`. ¿Qué revisas?
c) Un enlace de 1 Gbit/s tiene 40 ms de ida y vuelta. ¿Cuántos MB hay en tránsito al llenarlo?
d) La ventana es de 1 MB. ¿Qué velocidad máxima da una conexión? Propón dos mejoras.
e) El objetivo es 200 ms. Red 50, aplicación 60, pagos 70 y base 10. Se propone una confirmación entre regiones de 80 ms. Responde.
f) Escribe el orden de tus mediciones cuando un usuario dice «va lento».

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La luz tarda en recorrer la distancia. |
| T2 | Menos viajes o datos más cerca. |
| T3 | Oculta a los usuarios más lentos. |
| T4 | Operaciones en curso son ritmo por duración. |
| T5 | Viaje a la réplica y su escritura, según el nivel. |
| T6 | Mantiene bloqueos y conexiones más tiempo. |
| T7 | Tiempo del servidor; no red ni espera del pool. |
| T8 | La base espera a la aplicación o a la red. |
| T9 | Cada sentencia paga el viaje. |
| P1 | a) 3,2, 12 y 640 ms. b) 160 ms. c) 12 ms. d) Rutas largas y equipos. e) Lotes, funciones o canalización. |
| P2 | a) 2. b) 20. c) Se forma cola y baja el ritmo. d) 500 segundos. e) Medio segundo; repetir más trabajo si falla. |
| P3 | a) Cerca de 4 ms; 600 ms o más. b) Cerca del 18 %. c) Bloqueos, disco, checkpoint, pool o red. d) Percentil con límite, como p99 menor de 100 ms. e) Red, pool y número de llamadas. |
| P4 | a) `INSERT ... SELECT` con `unnest`. b) `executemany`. c) Envía sin esperar cada respuesta; muchas sentencias sin dependencia. d) 5.000 y 50. e) Visitas sí; pagos no. |
| P5 | a) Aplicación y primario en zonas distintas: acercarlos. b) Disco de redo, confirmaciones por fila y transporte síncrono. c) 5 MB. d) 25 MB/s; ampliar ventana o usar varias conexiones. e) Ya suma 190: no cabe. f) Aplicación, pool, red, servidor, esperas y plan. |
