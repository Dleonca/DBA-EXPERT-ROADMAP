# Actividad práctica — Semana 38, Día 1: pgbench

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S38D1_PGBENCH.md`).

## 1. Dimensionar la prueba

Quieres medir dos cosas en un servidor de 64 GB de RAM: (a) el rendimiento de CPU con lecturas por clave y (b) el comportamiento del almacenamiento. Explica qué factor de escala elegirías en cada caso y por qué, qué escenario integrado usarías y qué problema de contención artificial tiene el escenario por defecto con pocas filas en `pgbench_branches`. Indica cómo lo evitarías.

## 2. Revisar una prueba

Un compañero presenta este resultado: "ejecuté `pgbench -c 200 -j 1 -T 30` una vez, desde el mismo servidor de la base, con `--unlogged-tables`, y obtuve 45.000 tps, así que el nuevo servidor aguanta la carga de producción". Señala al menos cinco problemas de diseño de esta prueba según las trampas del material y propone cómo repetirla correctamente.

## 3. Script propio

Diseña (en palabras, sin escribir el script completo) un script de `pgbench` que represente el alta de un pedido de la aplicación: qué variables aleatorias usarías y con qué distribución, qué sentencias incluirías dentro de la transacción, cómo añadirías un tiempo de reflexión y cómo mezclarías este script con otro de consultas en una proporción 30/70. Indica qué opción usarías para obtener la latencia de cada sentencia.

## 4. Carga abierta y latencia

El negocio exige que el p99 del alta de pedido sea inferior a 50 ms a 2.000 transacciones por segundo. Explica la diferencia entre carga cerrada y carga abierta, qué opciones de `pgbench` usarías para fijar el ritmo y el límite de latencia, cómo registrarías los resultados en una prueba larga sin generar archivos enormes, y qué no puede medir `pgbench` aunque la prueba sea perfecta. Indica qué herramienta equivalente usarías para Oracle.
