# Actividad práctica — Semana 33, Día 5: Latches y waits

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S33D5_LATCHES_WAITS.md`).

## 1. *Latch* y *mutex*

Explica cómo se obtiene un *latch* (giro, sueño, lista de espera, padres e hijos) y en qué se diferencia un *mutex* (dónde reside y cómo espera). Indica por qué la proporción de fallos de un *latch* no es una buena métrica y cuál usarías en su lugar.

## 2. Priorizar esperas

Un informe de esperas de una hora muestra:

| Evento | Esperas | Tiempo total | Media |
| --- | --- | --- | --- |
| `latch: cache buffers chains` | 4.000.000 | 80 s | 0,02 ms |
| `db file sequential read` | 900.000 | 1.800 s | 2 ms |
| `log file sync` | 50.000 | 600 s | 12 ms |
| `SQL*Net message from client` | 2.000.000 | 40.000 s | 20 ms |

Ordena por prioridad y justifica según el método del material. Explica qué evento excluirías y por qué, y qué información adicional aportaría un histograma de latencias de `log file sync`.

## 3. Del evento al culpable

Para cada evento, describe la ruta para llegar al objeto o la sentencia responsable (parámetros `P1`–`P3`, vistas, ASH) y la corrección habitual:

a) `latch: cache buffers chains`
b) `library cache: mutex X`

Antes de actuar, ¿qué comprobarías sobre la CPU del servidor y por qué?

## 4. Prácticas y comparación

a) Evalúa: cambiar `_spin_count` para reducir las esperas de *latch*; ejecutar un *system state dump* en producción ante una lentitud; consultar `X$BH` cada minuto desde el monitoreo.
b) Ante un cuelgue total de la instancia, ¿qué herramientas usarías y con qué precauciones?
c) Compara la sincronización de memoria de Oracle con la de PostgreSQL en primitivas, espera visible, estadísticas acumuladas e historial.
