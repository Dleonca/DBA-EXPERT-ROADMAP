# Actividad práctica — Semana 41, Día 5: Recuperación ante fallos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S41D5_RECUPERACION_ANTE_FALLOS.md`).

## 1. Clasificar y elegir la opción

Clasifica cada fallo y elige la opción de recuperación más adecuada según el material, indicando el impacto en RPO y RTO:

a) Corte eléctrico del servidor; el almacenamiento respeta `fsync`.
b) El OOM killer terminó un backend.
c) `pg_wal` lleno porque el archivado falla desde ayer.
d) Advertencias de riesgo de *wraparound* de XID.
e) Pérdida completa del volumen de datos, conservando el volumen de `pg_wal`.
f) Errores de página inválida al leer una tabla.
g) Un `UPDATE` sin `WHERE` ejecutado hace 20 minutos.

## 2. Preservar antes de actuar

Para el caso e) del punto anterior, describe el procedimiento de recuperación completa: qué preservarías primero, por qué el WAL no archivado del servidor dañado es tan valioso, cómo restaurarías y hasta dónde podrías recuperar. Indica qué ocurre con las réplicas existentes tras la recuperación.

## 3. Herramientas de último recurso

Un compañero propone, ante un servidor que no arranca, ejecutar `pg_resetwal`, activar `zero_damaged_pages` y borrar archivos de `pg_xact` "para que arranque". Explica las consecuencias de cada acción, en qué circunstancias excepcionales y con qué precauciones podrían usarse, y qué alternativa seguirías primero. Explica también por qué reiniciar repetidamente puede empeorar la situación.

## 4. Runbook y post-mortem

a) Diseña la estructura de un runbook para el escenario "`pg_wal` lleno": detección, diagnóstico, acciones permitidas y prohibidas, comunicación y verificación final. Indica dónde lo guardarías para que esté accesible con el sistema caído.
b) Diseña la estructura de un post-mortem tras ese incidente y qué cambios de monitorización y configuración esperarías que generara.
c) Explica por qué las réplicas no sustituyen a los backups frente a errores lógicos.
