# Actividad práctica — Semana 27, Día 2: Shared buffers

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S27D2_SHARED_BUFFERS.md`).

## 1. ¿Subimos `shared_buffers`?

Un servidor con 128 GB de RAM tiene `shared_buffers = 32GB`. El equipo propone subirlo a 96 GB "porque la proporción de aciertos es solo del 92 %". Analiza la propuesta:

- ¿Qué significa realmente `blks_read` y por qué no equivale a lecturas de disco?
- ¿Qué efecto tendría sobre la caché del SO (doble caché)?
- ¿Qué medidas tomarías antes de decidir (contador de uso, desalojos, latencia de lectura, conjunto de trabajo)?
- ¿Qué parámetro del SO revisarías si finalmente se aumenta mucho?

## 2. Leer el *buffer pool*

Interpreta estos resultados (descritos en palabras) y di qué conclusión sacarías:

a) `pg_buffercache_summary()` muestra el *pool* lleno y la mayoría de búferes con contador de uso 5.
b) La mayoría de búferes tiene contador de uso 0 o 1 y `pg_stat_io` muestra muchos desalojos.
c) Una tabla de auditoría que casi nadie consulta ocupa el 30 % del *pool*.
d) Hay esperas frecuentes de `LWLock:BufferMapping`.

## 3. Estrategias de anillo

Un `VACUUM` de una tabla de 500 GB y un `COPY` masivo no expulsan del *pool* las páginas calientes de la aplicación. Explica qué mecanismo lo evita, cómo funciona y qué efecto secundario puede tener sobre las escrituras del propio proceso.

## 4. Reinicios, temporales y pruebas

Decide la acción para cada caso y justifica:

a) Tras cada conmutación, la aplicación va lenta durante 20 minutos.
b) Una aplicación de informes usa tablas temporales de varios GB por sesión y genera mucha E/S local.
c) Un desarrollador quiere medir una consulta "con caché fría" en el servidor de producción.
d) Compara cómo se redimensiona y cómo se protege frente a recorridos masivos la caché en PostgreSQL y en Oracle, según la tabla del material.
