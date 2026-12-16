# Actividad práctica — Semana 29, Día 3: Background writer

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S29D3_BACKGROUND_WRITER.md`).

## 1. Objetivos distintos

Explica la diferencia de objetivo entre el *background writer* y el *checkpointer*, y describe el algoritmo del *bgwriter* (demanda estimada, multiplicador, límite por ciclo, qué búferes escribe, hibernación). Indica qué tarea secundaria realiza el *bgwriter* relacionada con las réplicas.

## 2. ¿Ajustar o no?

Para cada situación, decide si ajustarías el *bgwriter* y cómo, o si el problema está en otro sitio:

a) `pg_stat_io` muestra escrituras apreciables de los procesos cliente en contexto `normal` y `maxwritten_clean` crece.
b) Las escrituras de los procesos cliente se concentran en los contextos `bulkwrite` y `vacuum`.
c) La caché tiene pocos desalojos y casi todas las escrituras las hace el *checkpointer*.
d) El almacenamiento ya está saturado y la latencia de E/S es alta.
e) Tras un ajuste agresivo, el número de escrituras totales aumentó notablemente.

## 3. Medir efectividad

Diseña cómo medirías la efectividad del *bgwriter* entre dos muestras: qué vistas y columnas tomarías, qué tasas calcularías y qué comparación te diría si está cumpliendo su función. Explica por qué `buffers_clean` aislado no basta.

## 4. *Walwriter* y confirmación asíncrona

Una aplicación usa confirmación asíncrona para registrar eventos de telemetría. Explica el papel del *walwriter*, qué determina la ventana de pérdida en caso de caída y qué parámetro ajustarías para reducirla. Por último, compara los escritores en segundo plano de PostgreSQL con los de Oracle (DBWn, LGWR) y por qué en Oracle los procesos de usuario rara vez escriben búferes.
