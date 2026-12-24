# Examen diario — Semana 48, Día 5: Lag

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 48, Día 5: *Lag*), `FUNDAMENTALS/S48D5_LAG.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de medición y diagnóstico):**
  - `transport lag`, `apply lag` y `apply finish time`.
  - Validez de los datos: `TIME_COMPUTED` y `DATUM_TIME`.
  - Relación con la pérdida de datos y la duración del cambio.
  - Causas y acciones.
  - Histogramas, tasas y tabla de latido.
  - Umbrales del Broker, FSFO y topologías complejas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Laboratorio de recuperación → Semana 48, Día 6 (no se evalúa).
  - RAC en detalle → Semana 49; objetivos RPO y RTO formales → Semana 51; paneles de supervisión → Semana 60.
  - Transporte y aplicación (Semana 47, Días 3 y 4) y modos de protección (Semana 48, Día 4) se dan por conocidos.

---

## Sección teórica

1. Diferencia `transport lag` y `apply lag`. ¿Cuál se relaciona con la pérdida de datos?

2. ¿Por qué un retraso de 0 puede ser engañoso si `DATUM_TIME` no avanza?

3. ¿Por qué `apply finish time` puede ser menor que `apply lag`?

4. ¿Qué indica un `transport lag` sostenido en una *standby* síncrona?

5. ¿Qué aporta `V$STANDBY_EVENT_HISTOGRAM` frente a una lectura puntual?

6. ¿Qué mide una tabla de latido que no miden las vistas? ¿Qué necesita?

7. ¿Cómo influye un hueco en ambos retrasos?

8. ¿Qué umbral usarías en una *standby* con retraso intencionado?

9. ¿Por qué el retraso es también un indicador de capacidad?

---

## Sección práctica

**Ejercicio 1. Interpretar lecturas.** Son las 02:41:10 en todos los casos. Indica el riesgo y la primera acción:

| Caso | transport lag | apply lag | apply finish time | DATUM_TIME |
|---|---|---|---|---|
| a | 0 s | 0 s | 0 s | 02:41:09 |
| b | 0 s | 6 min 12 s | 2 min 41 s | 02:41:09 |
| c | 4 min | 4 min | 1 s | 02:41:09 |
| d | 0 s | 0 s | 0 s | 02:12:30 |
| e | 0 s | 2 h | 9 min | 02:41:09, con `DelayMins = 120` |

**Ejercicio 2. Calcular un episodio nocturno.** Durante 40 minutos la primaria genera 68 MB/s y la *standby* aplica 32 MB/s. El transporte no se retrasa. Después, la primaria genera 8 MB/s.

a) ¿Cuánto redo queda pendiente a los 40 minutos?
b) ¿Cuánto tardaría en aplicarse si la primaria cayera en ese momento?
c) ¿Se perderían datos?
d) ¿Cuánto tarda en ponerse al día si la primaria sigue activa?
e) El objetivo es recuperar el servicio en 15 minutos. ¿Se cumple? Propón dos medidas.

**Ejercicio 3. Encontrar la causa.** Indica la causa probable y cómo la confirmas:

a) `transport lag` creciente solo durante las cargas nocturnas.
b) `apply lag` creciente; MRP0 no aparece entre los procesos.
c) `apply lag` creciente cada día a las 09:00, con informes en la *standby*.
d) Ambos retrasos crecen desde un corte de red ya resuelto y faltan secuencias.
e) `apply lag` creciente desde que Desarrollo pidió una base para pruebas con escritura.

**Ejercicio 4. Vigilar.** `ORCL_BCN` es asíncrona, tiene FSFO con límite de 30 s y atiende informes que admiten 60 s de antigüedad.

a) Escribe la consulta principal, con las columnas de validez.
b) Escribe los tres umbrales del Broker.
c) ¿Qué ocurre si la primaria cae con un `transport lag` de 48 s?
d) Escribe el latido: actualización y consulta.
e) Define tres alertas con su gravedad.

**Ejercicio 5. Analizar un histograma.** Resumen de lecturas de `apply lag`:

```text
0 s: 812.301    1 s: 41.022    2 s: 3.110    5 s: 902    6 min: 71
```

a) ¿Qué porcentaje de lecturas está en 0 o 1 segundo?
b) ¿Puede el equipo decir que la *standby* «va siempre al día»?
c) ¿Qué columna ayuda a situar los episodios de 6 minutos?
d) En una cascada, la primera *standby* tiene 2 s y la segunda, 5 s respecto a la primera. ¿Qué retraso total esperas?
e) Redacta la conclusión para el responsable del servicio en tres frases.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Redo no recibido; redo no aplicado. El primero. |
| T2 | No llega información nueva: el cálculo está desactualizado. |
| T3 | Uno mide antigüedad; el otro, el tiempo de trabajo para aplicar lo pendiente. |
| T4 | Que la protección está degradada. |
| T5 | La distribución y los episodios pasados. |
| T6 | Lo que ven las consultas; relojes sincronizados y Active Data Guard. |
| T7 | Falta redo y no se puede aplicar lo posterior. |
| T8 | El retraso configurado más un margen; transporte con umbral bajo. |
| T9 | Muestra que la *standby* no soporta los picos. |
| P1 | a) Ninguno. b) Cambio más lento, sin pérdida: revisar la aplicación. c) Pérdida de unos 4 min: revisar red y destino. d) Datos desactualizados: revisar la conexión. e) Esperado: solo confirmar el retraso configurado. |
| P2 | a) 36 × 2.400 = 86.400 MB ≈ 86 GB. b) 86.400 / 32 = 2.700 s = 45 min. c) No: todo se ha recibido. d) 86.400 / 24 = 3.600 s = 1 h. e) No; más capacidad en la *standby* o menos redo en la carga. |
| P3 | a) Ancho de banda: comparar redo y enlace. b) Aplicación detenida: *alert log* y estado. c) Competencia de consultas: E/S y CPU. d) Hueco: `V$ARCHIVE_GAP`. e) Es *snapshot standby*: `DATABASE_ROLE`. |
| P4 | a) `V$DATAGUARD_STATS` con `TIME_COMPUTED` y `DATUM_TIME`. b) `TransportLagThreshold`, `ApplyLagThreshold` y `TransportDisconnectedThreshold`, coherentes con 30 y 60 s. c) No hay cambio automático. d) `UPDATE` periódico y diferencia con `SYSTIMESTAMP` en la *standby*. e) Transporte, aplicación y datos sin avanzar o FSFO no preparado. |
| P5 | a) 853.323 / 857.406 ≈ 99,5 %. b) No: hay episodios de minutos. c) `LAST_TIME_UPDATED`, que indica el último. d) Unos 7 s. e) Normalidad, episodio nocturno y su efecto, y medida propuesta. |
