# Actividad práctica — Semana 30, Día 5: Vacuum troubleshooting

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S30D5_VACUUM_TROUBLESHOOTING.md`).

## 1. Árbol de síntomas

Clasifica cada caso en una rama del árbol de síntomas (no se ejecuta, no da abasto, no elimina nada, se cancela, no termina, falla con errores, perjudica a la carga o a las réplicas) y escribe la primera comprobación que harías:

a) `n_dead_tup` no baja tras cada autovacuum.
b) Una tabla de 2 TB lleva 6 horas de autovacuum.
c) El registro muestra un `ERROR` cada vez que se vacía una tabla concreta.
d) `last_autovacuum` de una tabla muy activa es de hace 3 semanas.
e) Las consultas de la réplica se cancelan por conflictos cada vez que se vacía una tabla.

## 2. Caso: la tabla que empeora cada semana

"La tabla de pedidos crece y las consultas empeoran cada semana." Describe tu proceso de diagnóstico completo siguiendo los principios de actuación del material: qué miras primero, qué consultas del kit usas, qué hipótesis descartas y qué acciones propones. Explica por qué forzar más `VACUUM` no sería la respuesta.

## 3. Caso: advertencias de reinicio circular en una base pequeña

Una base de 20 GB empieza a mostrar advertencias de reinicio circular. Explica por qué el tamaño no es relevante, qué causas investigarías (sesiones, *slots*, transacciones preparadas, tablas temporales, errores de vacío) y en qué orden.

## 4. Alertas y prácticas

a) Diseña un conjunto mínimo de alertas de limpieza (al menos seis) con su fuente y un umbral orientativo.
b) Evalúa estas prácticas: desactivar autovacuum en una tabla "problemática"; usar `pg_surgery` sin experiencia; dejar `log_autovacuum_min_duration` en su valor por defecto; aumentar trabajadores sin tocar el coste.
c) Relaciona tres problemas de limpieza de PostgreSQL con su equivalente aproximado en Oracle (o la ausencia de equivalente).
