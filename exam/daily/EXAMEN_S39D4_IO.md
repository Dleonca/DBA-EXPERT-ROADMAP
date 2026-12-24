# Examen diario — Semana 39, Día 4: I/O

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 39, Día 4: *I/O*), `FUNDAMENTALS/S39D4_IO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis profesional):**
  - Patrones de acceso y pila de E/S en Linux.
  - E/S con caché y directa; síncrona y asíncrona.
  - Durabilidad y cachés de escritura.
  - Procesos que hacen E/S en cada motor.
  - WAL, confirmación y *checkpoints* en PostgreSQL; E/S asíncrona en la 18.
  - Eventos de espera y *redo logs* en Oracle.
  - Amplificación de escritura, RAID, `%util` y límites de nube.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Método general de diagnóstico → Semana 39, Día 5.
  - Réplicas y Data Guard → Semanas 44 y 47; RMAN → Semana 42; servicios de nube → Semanas 61 y 62.
  - Cálculo de IOPS y `fio` (Semana 38, Día 5), WAL (Semana 29) y ASM (Semana 34) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué el log de transacciones tiene requisitos de E/S distintos de los datos?

2. ¿Qué única E/S debe esperar una sesión al confirmar? ¿Por qué las demás pueden diferirse?

3. Compara la E/S con caché del sistema y la directa. ¿Cuál es habitual en cada motor?

4. ¿Qué problema resuelve la E/S asíncrona? ¿Qué cubre en PostgreSQL 18 y qué no?

5. ¿Por qué una caché de escritura volátil rompe la durabilidad?

6. ¿Qué es la amplificación de escritura? Enumera cinco contribuciones.

7. ¿Por qué aumenta el WAL justo después de cada *checkpoint*?

8. Diferencia `db file sequential read`, `db file scattered read` y `direct path read`.

9. ¿Por qué `%util` al 100 % no demuestra saturación? ¿Qué métricas sí?

---

## Sección práctica

**Ejercicio 1. Interpretar `iostat`.**

| Dispositivo | r/s | r_await | aqu-sz | %util |
| --- | --- | --- | --- | --- |
| nvme0n1 (local) | 9.000 | 0,15 ms | 1,4 | 99 |
| vdb (nube) | 6.000 | 18 ms | 108 | 100 |

El volumen `vdb` tiene 6.000 IOPS aprovisionadas.

a) Comprueba la ley de Little en ambas filas.
b) ¿Cuál está saturado?
c) ¿Qué ocurre exactamente en `vdb`?
d) ¿Qué métrica del proveedor consultarías y qué otro límite podría existir?
e) Propón una acción antes de contratar más IOPS.

**Ejercicio 2. *Checkpoints*.** PostgreSQL: `num_timed` = 40, `num_requested` = 260, `max_wal_size = 1GB`, `checkpoint_timeout = 15min`. Además, `wal_fpi` es muy alto y la latencia sube a ráfagas.

a) Calcula el porcentaje de *checkpoints* solicitados.
b) Explica la relación con `max_wal_size` y con las imágenes completas de página.
c) Propón los cambios y su efecto secundario sobre la recuperación.
d) ¿Qué función cumple `checkpoint_completion_target`?
e) `pg_stat_io` muestra muchas escrituras de `client backend` en contexto normal. ¿Qué significa?

**Ejercicio 3. Confirmaciones lentas en Oracle.** `log file sync` promedia 14 ms; `log file parallel write`, 0,8 ms.

a) ¿Es el almacenamiento la causa principal?
b) Enumera tres causas posibles.
c) ¿Qué harías si el código confirma una vez por fila?
d) ¿Qué cambiaría en tu diagnóstico si `log file parallel write` fuera de 12 ms?
e) Un compañero propone `COMMIT NOWAIT` en toda la aplicación. ¿Qué riesgo tiene? ¿Cuál es su equivalente en PostgreSQL?

**Ejercicio 4. Dimensionar *redo* y RAID.**

a) Una base genera 60 GB de *redo* por hora en el pico, con grupos de 1 GB. ¿Cuántos cambios de log hay por hora?
b) ¿Qué tamaño daría cuatro cambios por hora?
c) ¿Qué esperas aparecen si no se archiva o no termina el *checkpoint* a tiempo?
d) La carga es de 4.000 lecturas y 2.000 escrituras pequeñas por segundo. Con una penalización de escritura de 2 en RAID 10 y de 4 en RAID 5, calcula las operaciones reales en los discos.
e) ¿Cuál elegirías para datos con muchas escrituras y para el log?

**Ejercicio 5. Seguir la evidencia.** Interpreta y propón una acción:

a) Un plan tarda 2.900 ms, con `read=180000` e `I/O Timings: shared read=2520`. Calcula el tiempo por bloque. ¿Vienen del disco?
b) `V$EVENT_HISTOGRAM`: el 92 % de `db file sequential read` cae por debajo de 1 ms y el 5 %, entre 32 y 64 ms.
c) `free buffer waits` y `db file parallel write` altos.
d) `direct path write temp` domina el tiempo de un informe.
e) La latencia de confirmación se triplica todas las noches a la 01:00.
f) Describe la línea base de E/S que tomarías antes de poner un servidor en producción.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Escritura pequeña, secuencial y síncrona: sensible a la latencia. |
| T2 | La del log hasta su confirmación. La recuperación puede rehacer los datos. |
| T3 | El sistema guarda copia y difiere la escritura; se evita esa caché. PostgreSQL, con caché; Oracle, directa. |
| T4 | Mantener varias operaciones en vuelo desde un proceso. Lecturas como recorridos secuenciales, *bitmap* y `VACUUM`; no escrituras. |
| T5 | Confirma antes de que los datos persistan: un corte los pierde. |
| T6 | Log, imágenes de página, bloque de datos, índices, undo, archivado, réplicas, paridad o copias. |
| T7 | La primera modificación de cada página escribe su imagen completa. |
| T8 | Un bloque a la caché, varios a la caché y lectura directa a la PGA. |
| T9 | Indica que hay alguna operación en curso, y estos dispositivos atienden muchas. Latencia y cola. |
| P1 | a) 9.000 × 0,00015 ≈ 1,35; 6.000 × 0,018 = 108. b) `vdb`. c) Alcanzó el límite aprovisionado y el proveedor frena las peticiones. d) Porcentaje de límite y cola; el de la instancia. e) Revisar las sentencias con más lecturas y la caché. |
| P2 | a) 86,7 %. b) Se alcanza antes del tiempo: más *checkpoints*, más imágenes y más WAL. c) Subir `max_wal_size` y quizá `wal_compression`; recuperación más larga. d) Reparte las escrituras en el intervalo. e) Las sesiones escriben páginas sucias: el escritor de fondo y el *checkpointer* no dan abasto. |
| P3 | a) No: la escritura es una fracción pequeña. b) LGWR sin CPU, exceso de confirmaciones, coordinación. c) Confirmar por lotes o por unidad de negocio. d) Investigar el almacenamiento del *redo*. e) Perder transacciones ya confirmadas al cliente; `synchronous_commit = off`, solo donde sea tolerable. |
| P4 | a) 60. b) 15 GB. c) `log file switch (archiving needed)` y `(checkpoint incomplete)`. d) 8.000 y 12.000. e) RAID 10 en ambos casos. |
| P5 | a) ≈ 0,014 ms: en su mayoría, caché del sistema. Reducir los bloques leídos. b) Cola intermitente: saturación o problema puntual del almacenamiento. c) DBWn no da abasto: E/S de escritura o caché pequeña. d) Desborda la PGA: memoria o consulta. e) Coincide con copia o lote: separar el log, limitar o mover la tarea. f) IOPS, caudal, percentiles y sincronización, con patrones de lectura, escritura y log, repetidos y archivados. |
