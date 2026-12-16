# Actividad práctica — Semana 15, Día 5: Parámetros de servidor

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S15D5_PARAMETROS_SERVIDOR.md`).

1. **Puntos de partida para un servidor OLTP.** Propón valores iniciales para un servidor OLTP en almacenamiento NVMe, con 32 núcleos y 128 GB, para estos grupos de parámetros: WAL y durabilidad, puntos de control (`checkpoint_timeout`, `max_wal_size`, `checkpoint_completion_target`), archivado, replicación básica, paralelismo, *background writer*, costes del optimizador (`random_page_cost`, `effective_io_concurrency`) y autovacuum. Justifica cada valor e identifica cuáles requieren reinicio.

2. **¿Por tiempo o por volumen?** Un servidor muestra picos de E/S cada pocos minutos y el WAL contiene una proporción alta de imágenes completas de página. Explica cómo deciden los parámetros de punto de control el ritmo de escritura, cómo comprobarías si los puntos de control ocurren por tiempo o por volumen (con las vistas de la versión 17) y por qué puntos de control muy frecuentes aumentan el volumen de WAL. Propón el ajuste y cómo verificarías su efecto.

3. **Costes del optimizador y JIT.** Analiza cada situación y decide:
   - a) El servidor está en SSD, pero `random_page_cost` sigue en 4: explica cómo afecta a la elección entre recorridos por índice y completos y cómo probarías el cambio en una consulta.
   - b) Consultas OLTP de pocos milisegundos tardan más por la compilación JIT: explica cómo lo detectarías en el plan y qué ajustarías.
   - c) Un informe paralelo usa menos trabajadores de los esperados: indica qué parámetros de procesos y paralelismo limitan el número de trabajadores y cómo se relacionan entre sí.

4. **Autovacuum, relaciones entre parámetros y lo que no se toca.** Explica cómo se reparte el trabajo de autovacuum (trabajadores, límite de coste compartido) y cómo comprobarías si "da abasto". Describe dos relaciones entre parámetros que deben mantenerse coherentes (por ejemplo, entre `max_connections` y la memoria, o entre `max_wal_senders` y las ranuras de replicación). Por último, enumera los parámetros que el material indica que no deben tocarse en producción (como `fsync` o `full_page_writes`) y explica qué riesgo concreto introduce cada uno. Describe cómo revisarías todos los parámetros que difieren de los valores por defecto en un servidor heredado.
