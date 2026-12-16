# Actividad práctica — Semana 34, Día 3: Bloques

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S34D3_BLOQUES.md`).

## 1. Las tres capas

Describe el contenido de cada capa del bloque (caché, transacción, datos) y la cola de 4 bytes. Para cada problema, indica qué parte del bloque está implicada:

a) Un bloque escrito a medias tras un corte de energía.
b) Esperas por falta de entradas para nuevas transacciones en un bloque muy concurrido.
c) Una fila nueva que no cabe en el espacio libre.
d) Un bloque de un segmento antiguo leído por error tras recrear la tabla.

## 2. Formato de fila y diseño

Una tabla de 300 columnas tiene las columnas opcionales (casi siempre nulas) al principio y las obligatorias al final. Explica con el formato de fila del material:

- Qué coste tiene en espacio el orden actual de las columnas respecto a los `NULL`.
- Qué ocurre al superar 255 columnas y qué estadística lo revela.
- Qué propondrías al diseñar una tabla nueva parecida.

## 3. `ROWID`

Explica las partes de un `ROWID` extendido y qué identifica cada una. Describe cómo usarías `ROWID` para averiguar en qué archivo y bloque está una fila concreta, y por qué el `ROWID` puede cambiar tras un `MOVE`.

## 4. Tamaño de bloque y protección

a) Un arquitecto propone un tablespace de 32 KB "para que los recorridos completos sean más rápidos". Evalúa la propuesta según el material.
b) Clasifica estos fenómenos y su protección: bloque fracturado, escritura perdida y corrupción lógica.
c) Un DBA hace copias en caliente copiando archivos sin RMAN ni `BEGIN BACKUP`. Explica el riesgo.
d) Compara el bloque de Oracle con la página de PostgreSQL: dónde se guarda la información de transacción y cómo se protegen las fracturas.
