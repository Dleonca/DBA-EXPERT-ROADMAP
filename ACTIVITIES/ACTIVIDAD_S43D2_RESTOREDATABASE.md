# Actividad práctica — Semana 43, Día 2: Restore database

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S43D2_RESTORE_DATABASE.md`).

## 1. Verificar antes de restaurar

Antes de iniciar una restauración completa en producción, describe qué comprobarías con `RESTORE ... PREVIEW` y con `VALIDATE`, qué harías si aparece un hueco o un backup inaccesible, y cómo selecciona RMAN automáticamente los backups. Explica qué es la *restore optimization* y cuándo usarías `FORCE`.

## 2. Pérdida total

Se perdió todo el servidor: datafiles, control files, spfile y redo. Solo quedan los backups en un almacenamiento externo, incluidos los autobackups. Redacta el procedimiento de restauración en un servidor nuevo: qué necesitas saber de antemano (DBID, ubicación de autobackups, rutas), en qué orden restauras spfile, control file y datafiles, cómo cambias rutas con `SET NEWNAME`, cómo catalogas backups no registrados y por qué la apertura exigirá `RESETLOGS`.

## 3. Restaurar lo mínimo

Para cada caso, decide qué restaurarías y con la base en qué estado:

a) Un tablespace de aplicación dañado, con el resto de la base funcionando.
b) El tablespace de *undo* activo.
c) Un datafile dañado en un primario con un standby físico sano.
d) Una PDB concreta de un CDB.
e) Archived logs antiguos para analizarlos con otra herramienta.

## 4. Rendimiento y riesgos

a) La restauración completa tarda el triple de lo previsto en el RTO. Propón medidas para acelerarla.
b) Un DBA restaura una copia de producción en otro servidor conectado al mismo catálogo con el mismo DBID. Explica el riesgo y la alternativa.
c) Se ejecuta `RESTORE DATABASE` y se intenta abrir la base sin `RECOVER`. Explica qué ocurre.
d) Se pretende restaurar un backup en una versión o plataforma distinta. Indica qué dice el material.
