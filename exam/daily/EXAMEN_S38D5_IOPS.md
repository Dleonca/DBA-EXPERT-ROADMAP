# Examen diario — Semana 38, Día 5: IOPS

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 38, Día 5: *IOPS*), `FUNDAMENTALS/S38D5_IOPS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y medición):**
  - IOPS, caudal, tamaño, latencia y profundidad de cola.
  - Patrones de E/S de las bases de datos.
  - Tipos de dispositivo y particularidades de la nube.
  - `fio`: parámetros, interpretación y precauciones.
  - Herramientas y métricas de E/S de cada motor.
  - Estimación de IOPS a partir de la carga.
  - Errores de medición y reducción de la E/S.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Pruebas de estrés → Semana 38, Día 6 (no se evalúa).
  - Planificación completa de capacidad y E/S → Semana 39.
  - RMAN → Semana 42; servicios concretos de nube → Semanas 61 y 62.
  - Sistemas de archivos (Semana 9), WAL (Semana 29) y ASM (Semana 34) se dan por conocidos.

---

## Sección teórica

1. Relaciona IOPS, tamaño de E/S y caudal. ¿Por qué una cifra de IOPS sin tamaño dice poco?

2. ¿Qué es la profundidad de cola y cómo se relaciona con la latencia?

3. ¿Por qué un proceso con E/S síncrona no aprovecha las IOPS máximas de un dispositivo?

4. Clasifica por patrón y sensibilidad: lectura por índice, recorrido completo, confirmación y escritura de datos.

5. ¿Por qué las cifras de catálogo no predicen el comportamiento de una base de datos?

6. ¿Qué dos límites de la nube pueden invalidar una prueba o un diseño?

7. ¿Qué efecto tienen `--direct=1` y `--fdatasync=1` en `fio`?

8. ¿Qué mide `CALIBRATE_IO` y qué precauciones exige?

9. ¿Por qué `%util` puede engañar en NVMe o en una cabina?

---

## Sección práctica

**Ejercicio 1. Calcular magnitudes.**

a) Caudal de 25.000 IOPS de 8 KB y de 1.500 IOPS de 1 MB.
b) IOPS máximas de un proceso síncrono con 0,5 ms de latencia.
c) IOPS de 40 sesiones con una operación pendiente cada una y 0,8 ms.
d) Una consulta hace 200.000 lecturas aleatorias en serie a 0,5 ms. ¿Cuánto tarda? ¿Ayuda contratar el doble de IOPS?
e) Una sesión confirma en serie. ¿Cuántos `COMMIT` por segundo logra con sincronización de 4 ms y de 0,25 ms?

**Ejercicio 2. Leer un barrido.** `fio`, `randread`, 8 KB, `direct=1`:

| Profundidad | IOPS | Latencia media |
| --- | --- | --- |
| 1 | 8.000 | 0,125 ms |
| 8 | 55.000 | 0,145 ms |
| 32 | 140.000 | 0,23 ms |
| 64 | 150.000 | 0,43 ms |
| 128 | 151.000 | 0,85 ms |

a) Comprueba la ley de Little en dos filas.
b) ¿Dónde está el codo? ¿Qué capacidad útil declararías?
c) ¿Qué ocurre a partir de ahí?
d) ¿Qué dato falta para una carga OLTP?
e) ¿Sirve este resultado para predecir la latencia de `COMMIT`?

**Ejercicio 3. Diseñar pruebas con `fio`.** Escribe los parámetros principales para imitar:

a) Lecturas por índice con 16 sesiones.
b) Escritura del WAL en un `COMMIT`.
c) Un recorrido completo o una copia.
d) Carga mixta con 70 % de lecturas.
e) ¿Qué tamaño de archivo y duración usarías en un volumen de nube con ráfagas?
f) ¿Qué precaución evita destruir datos?

**Ejercicio 4. Estimar el requisito.** En hora punta hay 6.000 lecturas físicas y 2.500 escrituras por segundo, de 8 KB. Se espera un crecimiento de ×1,5 en transacciones y un factor adicional de 1,2 en lecturas por menor acierto de caché.

a) Calcula las IOPS futuras.
b) Añade un margen del 40 %.
c) El volumen permite 30.000 IOPS y la instancia 16.000. ¿Es suficiente?
d) ¿De dónde obtienes los datos de partida en cada motor?
e) ¿Qué otros requisitos, además de las IOPS, incluirías?
f) ¿Cómo validas la estimación?

**Ejercicio 5. Cuestionar conclusiones.** Argumenta:

a) "`fio` da 900.000 IOPS con un archivo de 2 GB y sin `direct`."
b) "El `COMMIT` es lento: contratemos más IOPS."
c) "`pg_test_fsync` da 0,002 ms por sincronización en un disco de consumo: excelente."
d) "La prueba de 5 minutos en la nube fue perfecta; a la media hora la base va lenta."
e) "Necesitamos el doble de IOPS" en una base con recorridos completos por falta de un índice. Propón tres acciones previas a la compra.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Caudal = IOPS × tamaño: las mismas IOPS pueden suponer caudales muy distintos. |
| T2 | Operaciones pendientes; IOPS ≈ profundidad / latencia. |
| T3 | Solo tiene una operación pendiente: el límite es la inversa de la latencia. |
| T4 | Aleatoria pequeña y latencia; secuencial grande y caudal; sincronizada y latencia; aleatoria, asíncrona y en ráfagas. |
| T5 | Usan 4 KB, solo lectura y mucha profundidad. |
| T6 | Créditos de ráfaga y límite de la instancia. |
| T7 | Evita la caché del SO; sincroniza tras cada escritura, como el WAL. |
| T8 | IOPS, caudal y latencia de lectura a través de Oracle. Genera carga: ventana controlada y una sola calibración. |
| T9 | Atienden muchas operaciones en paralelo: 100 % ocupado no significa saturado. |
| P1 | a) ≈ 200 MB/s; ≈ 1,5 GB/s. b) 2.000. c) 50.000. d) 100 s; no: hay que bajar la latencia, paralelizar o reducir lecturas. e) 250 y 4.000. |
| P2 | a) 1 / 0,000125 = 8.000; 32 / 0,00023 ≈ 139.000. b) En 32: unas 140.000. c) Solo aumenta la latencia. d) Escrituras mezcladas y percentiles. e) No: falta la escritura sincronizada. |
| P3 | a) `rw=randread bs=8k direct=1 numjobs=16`, con poca profundidad. b) `rw=write bs=8k ioengine=psync fdatasync=1 numjobs=1`. c) `rw=read bs=1m`, con profundidad media. d) `rw=randrw rwmixread=70 bs=8k`. e) Mayor que las cachés; más larga que el agotamiento de los créditos. f) Archivo nuevo en un sistema de archivos de pruebas, nunca un dispositivo en uso. |
| P4 | a) 10.800 + 3.750 = 14.550. b) ≈ 20.400. c) No: manda la instancia y no cubre el margen. d) `pg_stat_io`, `pg_stat_wal` e `iostat`; `V$IOSTAT_FUNCTION`, AWR. e) Latencia p99, sincronización del WAL y caudal secuencial. f) `fio` con el patrón y prueba de carga. |
| P5 | a) Mide la RAM. b) Importa la latencia de sincronización, no las IOPS: medirla y separar el WAL. c) Imposible: caché volátil sin protección; riesgo de pérdida o corrupción ante un corte. d) Créditos agotados: repetir con más duración o usar IOPS aprovisionadas. e) Índice y planes, caché, *checkpoints* o hinchazón; medir de nuevo antes de comprar. |
