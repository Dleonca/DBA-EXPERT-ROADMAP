# Actividad práctica — Semana 39, Día 3: RAM

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S39D3_RAM.md`).

## 1. Presupuesto de memoria

Diseña el presupuesto de memoria de un servidor dedicado PostgreSQL con 128 GB de RAM, 300 conexiones máximas, `work_mem` de 32 MB y procesos de mantenimiento nocturnos. Reparte la memoria entre: SO, `shared_buffers`, page cache, memoria privada de los backends, `work_mem` en el peor caso razonable, `maintenance_work_mem` y margen. Explica el efecto de la doble caché en tu reparto.

## 2. Presión de memoria

Para cada síntoma, explica qué indica y qué acción tomarías:

a) Uso de swap creciente y latencias impredecibles.
b) El OOM killer terminó un backend de PostgreSQL y el servidor reinició todas las sesiones.
c) Muchos archivos temporales en consultas con ordenaciones grandes.
d) Oracle redimensiona continuamente la *buffer cache* y la *shared pool*.
e) Un nodo NUMA agota su memoria local y aparece swap aunque haya memoria libre en el otro nodo.

## 3. Configuración del SO

Justifica la configuración recomendada por el material para cada elemento y el riesgo de no aplicarla:

a) Huge pages en PostgreSQL y en Oracle (incluido el valor `ONLY` de Oracle).
b) Transparent Huge Pages.
c) `vm.overcommit_memory = 2` en un servidor PostgreSQL dedicado.
d) `oom_score_adj` del postmaster.
e) `vm.zone_reclaim_mode`.

## 4. El ratio de aciertos

Un informe celebra un ratio de aciertos de caché del 99,5 % y concluye que "la memoria está perfectamente dimensionada". Explica por qué esa conclusión puede ser errónea, qué métricas absolutas lo complementan y cómo la curva de aciertos frente al *working set* ayuda a decidir si añadir memoria. Compara al final los modos de gestión de memoria de Oracle (manual, ASMM, AMM) y cuál elegirías con huge pages.
