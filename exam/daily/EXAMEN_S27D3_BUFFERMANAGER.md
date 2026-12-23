# Examen diario — Semana 27, Día 3: Buffer manager

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 27, Día 3: *Buffer manager*), `FUNDAMENTALS/S27D3_BUFFER_MANAGER.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - *Pins*, bloqueos de contenido y bloqueo de limpieza.
  - Lectura de una página paso a paso; barrido del reloj.
  - Regla de escritura anticipada y LSN de página.
  - Las tres vías de escritura (*checkpointer*, *background writer*, procesos cliente) y la *writeback* del SO.
  - Lecturas que escriben (bits de pista, poda).
  - Páginas rotas, imágenes de página completa y sumas de verificación.
  - Lecturas en flujo (17) y E/S asíncrona (18).
  - Eventos de espera y diagnóstico del gestor de búferes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Contextos de memoria → Semana 27, Día 4; procesos y señales → Día 5.
  - Visibilidad y XID en profundidad → Semana 28.
  - Ajuste de *checkpoints*, WAL y recuperación → Semana 29; *vacuum* interno → Semana 30.
  - Gestión de búferes de Oracle → Semana 31.
  - Estructura del *pool* y dimensionamiento (Semana 27, Día 2) se dan por conocidos.

---

## Sección teórica

1. Distingue *pin*, bloqueo de contenido y bloqueo de limpieza: qué protege cada uno y cuánto dura.

2. Describe qué ocurre al pedir una página que no está en caché, desde la búsqueda hasta su devolución.

3. ¿Qué sucede si dos sesiones piden a la vez la misma página no cacheada?

4. Explica el barrido del reloj. ¿Por qué puede ser largo en una caché grande y muy usada?

5. ¿Qué garantiza la regla de escritura anticipada y qué papel tiene el LSN de la página?

6. Compara las tres vías de escritura de páginas. ¿Por qué es mala señal que escriban los procesos cliente?

7. ¿Por qué un `SELECT` puede generar escrituras e incluso WAL?

8. ¿Qué es una página rota y cómo la resuelven las imágenes de página completa? ¿Las sumas de verificación resuelven lo mismo?

9. ¿Qué aportan las lecturas en flujo y la E/S asíncrona, y en qué operaciones se notan más?

---

## Sección práctica

**Ejercicio 1. Simular el reloj.** Un *pool* de cinco búferes tiene este estado (referencias / uso) y el puntero está en el búfer 1:

| Búfer | Referencias | Uso | Sucio |
| --- | --- | --- | --- |
| 1 | 0 | 2 | No |
| 2 | 1 | 1 | No |
| 3 | 0 | 1 | Sí |
| 4 | 0 | 3 | No |
| 5 | 0 | 1 | No |

a) Recorre el reloj hasta encontrar una víctima, mostrando los contadores tras cada vuelta.
b) ¿Qué búfer se elige y qué debe hacerse antes de reutilizarlo?
c) ¿Por qué nunca se elige el búfer 2?
d) ¿Qué habría cambiado si el *background writer* hubiese actuado antes?
e) ¿Qué ocurriría si todos los búferes estuvieran fijados?

**Ejercicio 2. Una actualización.** Una sesión ejecuta `UPDATE` sobre una fila y confirma.

a) Ordena: marcar sucio, *pin*, registro de WAL, bloqueo exclusivo, forzar el WAL de la confirmación, actualizar el LSN, escribir la página.
b) ¿Qué está garantizado en disco cuando el cliente recibe la confirmación (con `synchronous_commit = on`)?
c) El servidor cae un segundo después. ¿Por qué no se pierde el cambio?
d) ¿Por qué la primera modificación tras un *checkpoint* genera mucho más WAL?
e) ¿Qué pasaría si la página se escribiese antes que su WAL?

**Ejercicio 3. Interpretar métricas.** En una hora se observa en contexto `normal`: `checkpointer` 420.000 escrituras; `background writer` 36.000; `client backend` 510.000. Además, `maxwritten_clean` aumentó en 340.

a) ¿Qué porcentaje de las escrituras realizan los procesos cliente?
b) ¿Qué indica `maxwritten_clean`?
c) Con `bgwriter_delay = 200ms` y `bgwriter_lru_maxpages = 100`, calcula el máximo teórico de páginas por hora.
d) Propón ajustes y explica cómo comprobarías su efecto.
e) ¿Qué otra causa revisarías antes de tocar el *background writer*?

**Ejercicio 4. Diagnóstico por eventos.** Indica la causa probable y la actuación:

a) Muchas sesiones en `LWLock:BufferContent` durante inserciones con clave secuencial.
b) `VACUUM` esperando en `BufferPin`.
c) Picos de latencia cada pocos minutos, coincidiendo con el final de los *checkpoints*, con `sync` alto en el registro.
d) Tras cargar 200 millones de filas, la primera consulta tarda mucho y genera escrituras.
e) `page verification failed, calculated checksum …`.
f) Una fila de contador global actualizada por 300 sesiones.

**Ejercicio 5. Decisiones.** Valora cada propuesta y argumenta:

a) "Desactivemos `full_page_writes` para reducir el WAL."
b) "Activemos `ignore_checksum_failure` para que la aplicación deje de fallar."
c) "Tras cada carga masiva ejecutaremos `VACUUM`."
d) "Subamos `bgwriter_lru_maxpages` a 1000."
e) "Con PostgreSQL 18 y E/S asíncrona ya no hace falta ajustar `shared_buffers`."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Que no se desaloje, mientras se usa; el contenido, solo mientras se examina o modifica; exclusivo y siendo el único con *pin*, para eliminar tuplas o reorganizar. |
| T2 | Etiqueta y partición → búsqueda → víctima → escribirla si está sucia (con su WAL) → registrar la etiqueta → leer y verificar → marcar válida y devolver fijada. |
| T3 | Solo una la lee; la otra espera esa E/S y usa el mismo búfer. |
| T4 | Recorre en círculo: salta los fijados, decrementa el uso y elige el que tiene ambos a 0. Si casi todos tienen uso alto, necesita varias vueltas. |
| T5 | El WAL llega a disco antes que la página que describe; el LSN indica hasta dónde hay que forzarlo. |
| T6 | Todas las sucias de forma repartida; por delante del reloj; último recurso al desalojar. La sesión asume la latencia de escribir (y quizá de forzar el WAL). |
| T7 | Bits de pista, poda y entradas de índice muertas ensucian páginas; con sumas de verificación o `wal_log_hints` se registran imágenes completas. |
| T8 | Escritura parcial de 8 KB. La imagen en el WAL restaura la página entera en la recuperación. No: las sumas solo detectan. |
| T9 | Peticiones por adelantado y combinadas (17); lecturas sin bloquear al proceso (18). Recorridos secuenciales, `ANALYZE` y `VACUUM`, sobre todo con almacenamiento paralelo. |
| P1 | a) Vuelta 1: 1→1; 2 se salta; 3→0; 4→2; 5→0. Vuelta 2: 1→0; 2 se salta; 3 tiene 0/0. b) El 3; está sucio: forzar el WAL hasta su LSN y escribirlo. c) Está fijado. d) El 3 ya estaría limpio y la sesión no esperaría. e) Error por falta de búferes sin fijar. |
| P2 | a) *Pin* → bloqueo exclusivo → modificación → marcar sucio, WAL y LSN en la misma sección crítica → forzar WAL en la confirmación → escribir la página más tarde. b) El WAL hasta el registro de confirmación, no la página. c) Se rehace desde el WAL. d) Imágenes completas. e) Tras una caída habría cambios sin forma de rehacer ni de garantizar la coherencia. |
| P3 | a) 510.000 / 966.000 ≈ 52,8 %. b) Rondas detenidas por el límite de páginas. c) 5 rondas/s × 100 × 3.600 = 1.800.000. d) Subir `lru_maxpages` y el multiplicador, o bajar la espera; comparar diferencias de `pg_stat_io`. e) `shared_buffers` insuficiente o una carga que ensucia mucho. |
| P4 | a) Página caliente en el extremo derecho del índice: claves o diseño que repartan. b) Otra sesión mantiene fijada la página: cerrar cursores. c) *Writeback* acumulada: `checkpoint_completion_target`, `*_flush_after`, parámetros del núcleo. d) Bits de pista: `VACUUM` tras la carga. e) Corrupción: investigar el almacenamiento, no ocultarla. f) Fila y página calientes: contadores repartidos o agregados. |
| P5 | a) Incorrecta salvo escrituras atómicas de 8 KB garantizadas: espaciar *checkpoints* o comprimir. b) Incorrecta: solo para rescates. c) Correcta. d) Depende: útil si `maxwritten_clean` crece; medir. e) Incorrecta: mejora las lecturas, no sustituye a la caché. |
