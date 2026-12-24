# Examen diario — Semana 47, Día 3: Redo transport

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 47, Día 3: *Redo transport*), `FUNDAMENTALS/S47D3_REDO_TRANSPORT.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de configuración y dimensionamiento):**
  - Atributos de `LOG_ARCHIVE_DEST_n`.
  - `SYNC` y `ASYNC`; `AFFIRM` y `NOAFFIRM`.
  - Procesos de transporte y *standby redo logs*.
  - Interrupciones, huecos y FAL.
  - `VALID_FOR` y cambio de papel.
  - Red, latencia y tasa de redo.
  - Far Sync, cascada y supervisión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Aplicación del redo → Semana 47, Día 4; *switchover* → Día 5.
  - Modos de protección y análisis del retraso en detalle → Semana 48.
  - Arquitectura y creación de la *standby* (Semana 47, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué espera un `COMMIT` con `SYNC` y con `ASYNC`?

2. Diferencia `SYNC AFFIRM` y `SYNC NOAFFIRM`. ¿Qué fallo concreto deja descubierto el segundo?

3. ¿Por qué la red se dimensiona con el pico de redo y no con la media?

4. ¿Qué función tiene `NET_TIMEOUT`?

5. ¿Qué permite `VALID_FOR` cuando cambian los papeles?

6. ¿Cómo se resuelve un hueco automáticamente?

7. ¿Qué ocurre si no hay *standby redo logs* disponibles?

8. ¿Qué problema resuelve una instancia Far Sync?

9. ¿Qué diferencia hay entre `DELAY` y un retraso de transporte?

---

## Sección práctica

**Ejercicio 1. Escribir los destinos.** Primaria `ORCL_MAD`; *standby* cercana `ORCL_MAD2` y remota `ORCL_LIS`.

a) Declara los miembros de la configuración.
b) Escribe el destino síncrono con confirmación en disco y un límite de 10 segundos.
c) Escribe el destino asíncrono remoto.
d) Escribe el archivado local, válido en cualquier papel.
e) ¿Qué necesita `ORCL_MAD2` para enviar redo cuando sea primaria?

**Ejercicio 2. Calcular el retraso.** Durante dos horas la primaria genera 68 MB/s. El enlace transporta 50 MB/s útiles. Después, la primaria genera 10 MB/s. El transporte es asíncrono.

a) Expresa 68 MB/s en Mbit/s.
b) ¿Cuánto redo queda pendiente al terminar las dos horas?
c) Si la primaria se pierde en ese momento, ¿cuántos minutos de cambios se pierden?
d) ¿Cuánto tarda en ponerse al día después?
e) Propón tres soluciones e indica cuál exige otra licencia.

**Ejercicio 3. Valorar el modo síncrono.** La escritura local tarda 1 ms. El viaje de ida y vuelta es de 12 ms y la escritura remota, 1 ms.

a) Estima la espera de un `COMMIT` con `SYNC AFFIRM`. Recuerda que la escritura local y el envío ocurren en paralelo.
b) ¿Cuántos `COMMIT` por segundo puede hacer como máximo una sesión, antes y después?
c) ¿Cuánto ahorra `NOAFFIRM`? ¿Merece la pena en este enlace?
d) ¿Qué evento de espera aumentará?
e) ¿Qué arquitectura ofrece una protección similar sin esa latencia? Indica su requisito.

**Ejercicio 4. Diagnosticar.**

```text
DEST_ID STATUS SYNCHRONIZED GAP_STATUS       ERROR
      2 VALID  YES          NO GAP
      3 ERROR  NO           RESOLVABLE GAP   ORA-12541: TNS:no listener
```

a) ¿Cuál es el problema del destino 3?
b) ¿Se detiene la primaria?
c) ¿Qué ocurre al restablecer el servicio?
d) ¿Qué puede impedir esa recuperación si dura cuatro días?
e) Escribe la política RMAN que lo previene. ¿Qué efecto secundario tiene en la FRA?

**Ejercicio 5. Resolver un hueco.** En la *standby*, `V$ARCHIVE_GAP` muestra las secuencias 1501 a 1508 y FAL ha fallado.

a) ¿Qué comprobaciones haces, en orden?
b) Los logs existen en una copia RMAN. Escribe los pasos.
c) No existen en ninguna parte. ¿Hay que reconstruir la *standby*?
d) ¿Qué indica la vista mientras quedan logs posteriores sin aplicar?
e) Define dos alertas para detectarlo antes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La confirmación de la *standby* además del disco local; solo el disco local. |
| T2 | En disco; en memoria. Fallo simultáneo de ambas antes de guardar. |
| T3 | En el pico se acumula retraso o se frenan los `COMMIT`. |
| T4 | Limita la espera antes de dar por fallido un destino síncrono. |
| T5 | Activa cada destino solo en el papel adecuado, sin tocar parámetros. |
| T6 | La primaria lo detecta y envía los logs; la *standby* los pide con FAL. |
| T7 | Se reciben logs archivados y se pierde la aplicación en tiempo real. |
| T8 | Protección síncrona cercana con una *standby* lejana. |
| T9 | El primero retrasa la aplicación, con el redo ya recibido; el segundo implica posible pérdida. |
| P1 | a) `LOG_ARCHIVE_CONFIG='DG_CONFIG=(…)'` con los tres. b) `SYNC AFFIRM NET_TIMEOUT=10` y `VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE)`. c) `ASYNC NOAFFIRM`. d) `(ALL_LOGFILES,ALL_ROLES)`. e) Destinos propios hacia las otras bases y `FAL_SERVER`. |
| P2 | a) 544. b) 18 × 7.200 = 129.600 MB ≈ 130 GB. c) ≈ 32 min. d) 129.600 / 40 = 3.240 s = 54 min. e) Más ancho de banda, repartir la carga o comprimir; `COMPRESSION` exige Advanced Compression. |
| P3 | a) ≈ 13 ms. b) ≈ 1.000 y ≈ 77. c) ≈ 1 ms: poco, domina la red. d) `log file sync`. e) Far Sync cercana; Active Data Guard. |
| P4 | a) No hay *listener* disponible en el servidor remoto. b) No, al ser asíncrono. c) Se reanuda y se envían los logs pendientes. d) Que se hayan borrado los *archived logs*. e) `ARCHIVELOG DELETION POLICY TO APPLIED ON ALL STANDBY`; la FRA crecerá. |
| P5 | a) Red, contraseñas, `FAL_SERVER` y existencia de los logs. b) Restaurarlos, copiarlos y registrarlos con `REGISTER LOGFILE` o `CATALOG`. c) No necesariamente: incremental desde la primaria. d) Que la aplicación no puede saltar lo que falta. e) Destino con error, `GAP_STATUS` o `transport lag` sobre el umbral. |
