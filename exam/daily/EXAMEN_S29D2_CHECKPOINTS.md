# Examen diario — Semana 29, Día 2: Checkpoints

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 29, Día 2: *Checkpoints*), `FUNDAMENTALS/S29D2_CHECKPOINTS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y ajuste):**
  - Punto de *redo*, registro de *checkpoint* y `pg_control`.
  - Fases y tipos de *checkpoint*; control del ritmo.
  - `max_wal_size` como límite blando, `min_wal_size`, `checkpoint_warning`.
  - Cola de sincronización; puntos de reinicio en réplicas (visión general).
  - Lectura de `log_checkpoints`.
  - Relación con el tiempo de recuperación y el volumen de WAL; metodología de ajuste.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Background writer* → Semana 29, Día 3; archivado → Día 4; reproducción del WAL → Día 5.
  - *Checkpoints* incrementales de Oracle → Semana 33.
  - Benchmarking para validar ajustes → Semana 38.
  - Réplicas en la práctica → Semana 44.

---

## Sección teórica

1. ¿Por qué el punto de *redo* y el registro de *checkpoint* están en posiciones distintas del WAL?

2. ¿Qué papel tiene `pg_control` al arrancar tras una caída?

3. Resume las fases de un *checkpoint*. ¿Por qué se ordenan las páginas antes de escribirlas?

4. Compara los *checkpoints* por tiempo, por WAL e inmediatos: origen y efecto en la E/S.

5. ¿Cómo decide el *checkpointer* si puede descansar entre escrituras?

6. ¿Por qué `pg_wal` puede ocupar más que `max_wal_size`?

7. ¿Por qué un error de `fsync` provoca una parada en lugar de un reintento?

8. Explica el compromiso entre *checkpoints* frecuentes y espaciados: WAL, E/S y recuperación.

9. ¿Por qué una réplica no puede hacer puntos de reinicio más frecuentes que los *checkpoints* del primario?

---

## Sección práctica

**Ejercicio 1. Leer el registro.** Servidor con `checkpoint_timeout = 15min` y `checkpoint_completion_target = 0.9`:

```text
checkpoint starting: time
checkpoint complete: wrote 412331 buffers (19.7%), wrote 12 SLRU buffers; 0 WAL file(s) added, 12 removed, 31 recycled;
write=809.112 s, sync=1.204 s, total=810.880 s; sync files=402, longest=0.211 s, average=0.003 s;
distance=3612331 kB, estimate=3702114 kB; lsn=4A/1B2C3D40, redo lsn=4A/0F00A1B8
```

a) ¿Es un *checkpoint* sano? Usa al menos tres campos.
b) ¿Por qué `write` dura casi 810 segundos? ¿Es un problema?
c) ¿Cuántos GB de datos se escribieron y qué tamaño aproximado tiene `shared_buffers`?
d) Calcula el ritmo medio de WAL.
e) Si el servidor cae justo después, ¿desde qué LSN empezará la recuperación?

**Ejercicio 2. Diagnosticar.** Otro servidor, con `max_wal_size = 1GB`, registra cada 40 segundos `checkpoint starting: wal`; en una hora de punta genera 72 GB de WAL.

a) ¿Qué está ocurriendo y por qué es perjudicial?
b) ¿Por qué el propio síntoma genera más WAL?
c) Con `checkpoint_timeout = 15min`, calcula un `max_wal_size` razonable con margen.
d) ¿Qué estadísticas confirmarían la mejora?
e) ¿Qué debes comprobar en el volumen de `pg_wal` antes del cambio?
f) ¿Requieren reinicio estos parámetros?

**Ejercicio 3. Cumplir un objetivo.** El negocio exige que la base esté disponible en menos de 5 minutos tras una caída. En una prueba, la reproducción avanzó a 150 MB/s.

a) Con `max_wal_size = 40GB`, estima el tiempo máximo aproximado de reproducción.
b) ¿Qué factores pueden empeorar esa estimación?
c) ¿Qué valor propondrías si se quiere un margen del 50 %?
d) ¿Existe un parámetro que fije directamente ese objetivo?
e) ¿Cómo validarías el resultado?

**Ejercicio 4. Casos.** Indica la causa y la acción:

a) `sync=38.4 s` y las consultas se detienen al final de cada *checkpoint*.
b) `WAL file(s) added` elevado en cada pico.
c) La parada planificada tarda 12 minutos.
d) `CREATE DATABASE` con la estrategia de copia de archivos provoca un pico de E/S.
e) `pg_wal` ocupa 300 GB con `max_wal_size = 32GB`.
f) Procesos cliente con `fsyncs` mayores que cero en `pg_stat_io`.

**Ejercicio 5. Valorar propuestas.** Argumenta si son correctas:

a) "Programemos un `CHECKPOINT` cada minuto para no perder datos."
b) "Con `checkpoint_completion_target = 0.1` el sistema descansa el resto del tiempo."
c) "Activemos `wal_compression`, que reduce las imágenes completas."
d) "Con *checkpoints* más espaciados, la recuperación siempre tarda más."
e) "Desactivemos `full_page_writes`, que es lo que hace crecer el WAL."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El primero se fija al inicio; el registro se escribe al terminar, minutos después. Lo anterior al *redo* está en disco; lo posterior puede no estarlo. |
| T2 | Indica el último *checkpoint* completado, de cuyo registro se obtiene el punto de *redo*. |
| T3 | Fijar *redo* → estructuras pequeñas → escribir sucias → `fsync` → registro → `pg_control` → reciclar WAL. Ordenarlas favorece la escritura secuencial y el reparto entre tablespaces. |
| T4 | Tiempo: repartido, lo deseable; WAL: `max_wal_size` insuficiente, más frecuente; inmediato: sin pausas, con pico de E/S. |
| T5 | Compara el progreso con el tiempo y con el WAL generados, corregidos por el objetivo de finalización: duerme solo si va por delante de ambos. |
| T6 | Es un umbral entre *checkpoints*: se suman el WAL del que está en curso, el pendiente de archivar, los *slots* y `wal_keep_size`. |
| T7 | Tras un error el SO puede haber descartado las páginas: reintentar daría un éxito falso. Se detiene y se recupera desde el WAL. |
| T8 | Frecuentes: más imágenes completas y escrituras repetidas, recuperación corta. Espaciados: menos WAL y E/S, más WAL que reproducir. |
| T9 | Solo pueden situarse en un registro de *checkpoint* del primario ya reproducido. |
| P1 | a) Sí: por tiempo, `sync` bajo, sin segmentos añadidos. b) 900 × 0,9 = 810 s: reparto deliberado. c) ≈ 3,15 GB; ≈ 16 GB. d) ≈ 3,4 GB en 900 s: unos 3,9 MB/s. e) `4A/0F00A1B8`. |
| P2 | a) `max_wal_size` insuficiente: *checkpoints* continuos, E/S constante. b) Cada uno obliga a registrar de nuevo imágenes completas. c) 18 GB en 15 minutos (aunque bajará): 24–32 GB con margen. d) `num_timed` frente a `num_requested`, `wal_fpi`, `log_checkpoints`. e) Espacio libre muy superior a ese valor. f) No: recarga. |
| P3 | a) 40.960 / 150 ≈ 273 s ≈ 4,6 min. b) Lecturas no cacheadas, WAL del *checkpoint* en curso, almacenamiento, tiempo de arranque. c) Para ≈ 150 s: unos 22 GB (≈ 20 GB). d) No: control indirecto. e) Prueba de caída controlada con carga real. |
| P4 | a) *Writeback* acumulada o almacenamiento lento: `checkpoint_flush_after`, parámetros del núcleo. b) Subir `min_wal_size`. c) *Checkpoint* de parada: lanzar `CHECKPOINT` antes. d) Es inmediato: usar la estrategia de WAL o una hora valle. e) Archivado fallido o *slot* retenido. f) Cola de sincronización llena: investigar el volumen de escrituras y `shared_buffers`. |
| P5 | a) Incorrecta: la durabilidad la da el WAL; solo añade E/S y WAL. b) Incorrecta: concentra la escritura en picos. c) Matiz: reduce su tamaño, no su número. d) En general sí en el peor caso, aunque depende del WAL pendiente y de la velocidad. e) Incorrecta: riesgo de páginas rotas. |
