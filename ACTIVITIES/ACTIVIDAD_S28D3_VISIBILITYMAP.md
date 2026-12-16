# Actividad práctica — Semana 28, Día 3: Visibility map

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S28D3_VISIBILITY_MAP.md`).

## 1. Quién pone y quién borra

Para cada operación, indica si **pone**, **borra** o **no afecta** a los bits *all-visible* y *all-frozen* del mapa de visibilidad:

a) `VACUUM` sobre una página sin tuplas muertas y con el horizonte despejado.
b) Un `INSERT` en la página.
c) Un `SELECT ... FOR SHARE` sobre una fila de la página.
d) `COPY FREEZE` en una tabla creada en la misma transacción.
e) Un `SELECT` normal.

Explica por qué el mapa de visibilidad debe ser exacto y el mapa de espacio libre puede ser aproximado.

## 2. `Heap Fetches`

Una consulta usa `Index Only Scan`, pero `EXPLAIN (ANALYZE)` muestra `Heap Fetches` casi igual al número de filas devueltas. La tabla es de solo inserción y está en la versión 12.

Explica la causa, qué consultarías para confirmarlo (`pg_visibility_map_summary`, `relallvisible`) y qué harías a corto plazo y a largo plazo.

## 3. Mantener el mapa al día

Diseña la estrategia para estas tres tablas y justifica:

a) Tabla de eventos de solo inserción con 50 millones de filas diarias.
b) Tabla cargada una vez al mes con un `COPY` masivo y luego solo leída.
c) Tabla con modificaciones repartidas por todas sus páginas a lo largo del día.

Indica qué papel juega el particionado por tiempo y qué ocurre si hay una transacción abierta durante horas.

## 4. Coherencia y comparación

a) Tras un incidente de almacenamiento, un recorrido solo de índice devuelve filas que ya no deberían verse. Explica por qué el mapa es sospechoso, cómo lo verificarías y qué harías si está corrupto.
b) Explica por qué el mapa puede ir por detrás en las réplicas de lectura.
c) Explica por qué Oracle no necesita una estructura equivalente.
