# Actividad práctica — Semana 25, Día 2: Segmentos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S25D2_SEGMENTOS.md`).

## 1. ¿Por qué no se reduce?

Tras borrar el 70 % de las filas de `MOVIMIENTOS_2019`, `DBA_SEGMENTS` sigue mostrando el mismo tamaño y los recorridos completos tardan lo mismo. Explica la causa con el concepto de marca de agua alta (HWM) y describe cómo medirías el espacio realmente ocupado y el libre dentro del segmento (vistas, paquetes o asesor).

## 2. Elegir la técnica

Elige la técnica de recuperación de espacio o mantenimiento más adecuada y justifica, indicando la condición previa que comprobarías:

a) Tabla en ASSM con mucho espacio libre tras una purga, con DML continuo; la aplicación no guarda `ROWID`.
b) Tabla que debe pasar a otro tablespace y comprimirse, sin parar la aplicación.
c) Tabla con muchas filas migradas tras actualizaciones que alargan las filas.
d) Purga mensual por fecha de una tabla de 2.000 millones de filas.
e) Índices `UNUSABLE` tras una operación de mantenimiento de particiones.
f) Un tablespace lleno de tablas en la papelera de reciclaje.

## 3. `SHRINK` en dos fases

Explica qué hace cada una de las dos fases de `SHRINK SPACE`, cuál de ellas necesita un bloqueo breve y por qué conviene separarlas en el tiempo. Indica qué requisito debe habilitarse en la tabla antes y qué riesgo implica para aplicaciones que guardan `ROWID`.

## 4. Diagnóstico de errores

Analiza cada situación, explica qué salió mal y qué se debió hacer:

a) Un `MOVE` sin `ONLINE` ni `UPDATE INDEXES` en hora laboral dejó la aplicación con errores.
b) Se activó compresión básica en una tabla OLTP con actualizaciones frecuentes y ahora tiene muchas filas migradas.
c) Tras `DBMS_STATS`, un DBA busca filas encadenadas en `CHAIN_CNT` y siempre encuentra cero.
d) Una reorganización masiva saturó el archivado y la *standby* acumuló retraso.
e) Se reconstruyen todos los índices cada mes "por rutina".
