# Actividad práctica — Semana 43, Día 3: Recover database

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S43D3_RECOVER_DATABASE.md`).

## 1. Secuencia de la recuperación

Describe la secuencia de `RECOVER DATABASE` en RMAN tras restaurar los datafiles: qué incrementales aplica, de dónde obtiene los archived logs, cuándo usa el online redo y qué ocurre con las transacciones en curso en el momento del fallo. Explica cómo los incrementales reducen el redo a aplicar y pueden actuar como "puente" ante un hueco.

## 2. Errores durante la recuperación

Para cada situación, indica si el error es esperado o real y qué harías:

a) Tras perder el online redo, RMAN informa de que no encuentra más redo.
b) Falta el archived log de la secuencia 4.812.
c) El datafile restaurado es demasiado reciente para el punto de recuperación pedido.
d) Durante la recuperación aparece un datafile creado después del backup.
e) Tras la recuperación, consultas sobre una tabla cargada con `NOLOGGING` devuelven errores de bloque.

## 3. Progreso y tiempo

La gerencia pregunta cada diez minutos "cuánto falta". Explica qué vista usarías para seguir el progreso de la recuperación, qué factores determinan su duración y cómo habrías medido en pruebas la tasa de aplicación de redo para estimar el RTO. Indica qué harías para no llenar el disco con archived logs restaurados.

## 4. Casos especiales

a) Explica qué limita la recuperación de una base en modo NOARCHIVELOG.
b) Compara la recuperación gestionada por RMAN con la *user-managed* en SQL*Plus.
c) Explica qué es una recuperación de prueba (*trial recovery*) y cuándo la usarías.
d) Indica qué necesitas en RAC y qué puedes hacer en multitenant con una PDB.
e) Enumera qué harías después de una recuperación que terminó con `RESETLOGS`.
