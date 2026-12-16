# Actividad práctica — Semana 34, Día 1: Segmentos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S34D1_SEGMENTOS.md`).

## 1. ¿Tiene segmento?

Indica si cada objeto tiene segmento propio (y cuántos), justificando según el material:

a) Una tabla particionada por rango con 24 particiones.
b) Una tabla recién creada sin filas con creación diferida de segmentos.
c) Una tabla con dos columnas CLOB.
d) Una vista.
e) Una tabla organizada por índice (IOT).
f) Una tabla temporal global.

Para el caso c), explica qué segmentos tendrías que sumar para conocer el espacio real de la tabla.

## 2. `OBJECT_ID` frente a `DATA_OBJECT_ID`

Un *script* de diagnóstico relaciona `V$BH.OBJD` con `DBA_OBJECTS.OBJECT_ID` para saber qué tablas ocupan la caché. Desde que se ejecutan `TRUNCATE` nocturnos, el *script* devuelve resultados vacíos para varias tablas. Explica la causa, qué identificador debe usarse y en qué otros casos cambia `DATA_OBJECT_ID`.

## 3. Por dentro de ASSM

Explica la jerarquía de bloques de mapa de bits L1, L2 y L3 y el papel del bloque de cabecera del segmento. Después, para cada observación en `V$WAITSTAT` o en las esperas por clase de bloque, indica qué estructura está en contención y qué acción tomarías:

a) `buffer busy waits` en clase `segment header` con asignaciones muy frecuentes.
b) Contención en bloques L1 durante inserciones masivas concurrentes.
c) Una tabla antigua en un tablespace con gestión manual (MSSM) que sufre contención en listas libres.

## 4. Ciclo de vida

Describe qué ocurre con el segmento, sus extensiones y la HWM en cada operación: `INSERT` masivo, `DELETE` de la mitad de las filas, `TRUNCATE`, `MOVE` y `DROP` (con papelera). Explica por qué `TRUNCATE` es inmediato aunque la tabla tenga 500 GB, y compara con lo que ocurre en PostgreSQL con `relfilenode`.
