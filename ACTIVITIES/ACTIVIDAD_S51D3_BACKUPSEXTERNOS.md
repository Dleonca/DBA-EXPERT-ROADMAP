# Actividad práctica — Semana 51, Día 3: Backups externos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S51D3_BACKUPS_EXTERNOS.md`).

## 1. Regla 3-2-1-1-0

Explica qué significa cada número de la regla 3-2-1-1-0 y evalúa esta estrategia: "backups de pgBackRest en un NAS del mismo CPD, replicado cada noche a otro NAS del mismo edificio, administrado con la misma cuenta de dominio que los servidores de base de datos". Propón los cambios necesarios, incluida la separación administrativa.

## 2. Qué debe incluir

Enumera todo lo que debe llegar al repositorio externo para poder restaurar una base PostgreSQL y una Oracle desde cero (backups, WAL o redo archivado, metadatos, configuración, autobackups, keystore TDE, documentación). Explica por qué las claves deben custodiarse aparte y qué ocurre si se pierden.

## 3. Restaurar desde el repositorio externo

Una base de 12 TB debe restaurarse desde un repositorio en la nube con un enlace de 2 Gbit/s. Estima el tiempo de transferencia, explica cómo afectan las clases de almacenamiento de archivo, el coste de salida de datos y los archivos pequeños (segmentos de WAL), y describe cómo medirías el throughput real de restauración. Indica qué harías si el RTO resultante supera el objetivo.

## 4. Operación del repositorio

a) Diseña la alineación entre la retención de la herramienta de backup y las políticas de ciclo de vida del almacenamiento.
b) Explica cómo supervisarías el archivado hacia el repositorio externo y por qué el WAL o redo pendiente es RPO en riesgo.
c) Diseña la verificación periódica (integridad y restauraciones reales).
d) Indica qué licencias o requisitos debes revisar en RMAN para cifrar y comprimir backups hacia la nube.
e) Enumera tres errores frecuentes del material con backups externos y cómo evitarlos.
