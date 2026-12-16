# Actividad práctica — Semana 33, Día 4: Locks

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S33D4_LOCKS.md`).

## 1. Diagnóstico por *enqueue*

Para cada espera, escribe la primera pregunta que harías, qué vista usarías y la acción típica:

a) `enq: TX - row lock contention`
b) `enq: TX - index contention`
c) `enq: TM - contention` al borrar filas de una tabla padre.
d) `enq: HW - contention` en una tabla con LOB.
e) `enq: SQ - contention`

## 2. El DDL en la cola

A las 11:00, un desarrollador lanza `ALTER TABLE pedidos ADD (...)` mientras una transacción larga tiene filas modificadas en `pedidos`. En segundos, cientos de sesiones de la aplicación quedan bloqueadas. Explica el mecanismo (colas FIFO de *enqueues*, modos de `TM`, efecto cola), cómo lo detectarías con las vistas del material y qué medidas preventivas aplicarías.

## 3. Un deadlock

El registro de alertas muestra `ORA-00060` y la traza contiene un grafo donde dos sesiones esperan `TX` en modo exclusivo sobre filas de `inventario` y `pedidos` en orden inverso. Explica cómo leerías el grafo, qué revierte Oracle exactamente (y qué no), y qué cambios pedirías a la aplicación. Indica en qué se diferencia el tratamiento del deadlock en PostgreSQL.

## 4. Modos y comparación

a) Explica por qué las lecturas en Oracle no toman bloqueos `TM` y qué consecuencia tiene frente a PostgreSQL ante un `ACCESS EXCLUSIVE`.
b) Explica por qué ni Oracle ni PostgreSQL escalan los bloqueos de fila.
c) Indica qué vista usarías para ver cadenas de espera completas y cuál para identificar los segmentos con más esperas de ITL y de bloqueo de filas.
