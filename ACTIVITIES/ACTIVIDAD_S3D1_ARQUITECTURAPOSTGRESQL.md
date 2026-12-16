# Actividad práctica — Semana 3, Día 1: Arquitectura de PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S3D1_PostgreSQL_Arquitectura.md`).

1. **Diagrama del recorrido de una transacción.** Dibuja en Markdown (texto y flechas) la arquitectura de PostgreSQL con sus tres bloques: procesos, memoria y almacenamiento. Sobre ese diagrama, numera los pasos que sigue la transacción `UPDATE cuentas SET saldo = saldo - 50 WHERE id = 7; COMMIT;` desde que el cliente se conecta hasta que la confirmación es durable. En cada paso, indica qué proceso interviene y qué zona de memoria o archivo utiliza (por ejemplo, postmaster, backend, `shared_buffers`, WAL buffers, segmentos de WAL, archivos de datos).

2. **¿Qué proceso es el responsable?** Para cada situación, decide qué proceso auxiliar de PostgreSQL está involucrado y justifica en una línea por qué no es otro.
   - a) Tras un reinicio inesperado, el servidor debe reconstruir los cambios confirmados que aún no estaban en los archivos de datos.
   - b) Las páginas modificadas se van escribiendo a disco poco a poco para que no se acumulen todas en el siguiente checkpoint.
   - c) Una tabla con muchas actualizaciones empieza a crecer aunque el número de filas visibles no cambia.
   - d) Los segmentos de WAL completados deben copiarse a otro lugar para poder recuperar a un punto en el tiempo.

3. **Diagnóstico de conceptos mal entendidos.** Un compañero hace estas afirmaciones sobre un servidor PostgreSQL. Para cada una, explica qué parte es incorrecta o incompleta según el material y qué riesgo operativo tendría actuar con esa idea.
   - a) "Si subo `shared_buffers` al 90 % de la RAM, toda la caché queda en PostgreSQL."
   - b) "Con `work_mem` = 64 MB, cada sesión puede usar como máximo 64 MB."
   - c) "No necesitamos backups porque tenemos una réplica y además el WAL."
   - d) "Ejecuté `VACUUM` y el archivo de la tabla no se hizo más pequeño, así que no funcionó."

4. **Plan de supervisión.** Eres el DBA de un servidor PostgreSQL nuevo. Elige cuatro de las áreas que el material indica que se deben supervisar (por ejemplo, conexiones, memoria, WAL y checkpoints, autovacuum) y, para cada una, indica qué observarías, qué vista o parámetro del material usarías para obtener la evidencia y qué síntoma te haría actuar.
