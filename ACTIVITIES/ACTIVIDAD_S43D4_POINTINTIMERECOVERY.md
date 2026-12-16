# Actividad práctica — Semana 43, Día 4: Point-in-time recovery

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S43D4_POINT_IN_TIME_RECOVERY.md`).

## 1. Elegir la técnica de menor alcance

Elige la técnica para cada incidente (Flashback Query/Table, `RECOVER TABLE`, TSPITR, PDB PITR, Flashback Database, DBPITR) y justifica:

a) Un `DELETE` erróneo en una tabla hace 15 minutos; la información de *undo* sigue disponible.
b) Se truncó una tabla de facturación hace dos días.
c) Un proceso corrompió los datos de un tablespace autocontenido de una aplicación.
d) Una PDB de un cliente quedó dañada por un despliegue, el resto del CDB está bien.
e) Una actualización de aplicación falló a mitad y había un restore point garantizado.
f) Toda la base debe volver al estado de las 09:00.

## 2. Determinar el objetivo

Explica por qué el material prefiere SCN como objetivo y cómo localizarías el SCN de un `DELETE` erróneo (Flashback Version Query, Flashback Transaction Query, LogMiner). Indica qué cuidado tendrías con el formato de fecha si usas tiempo, y por qué `SET UNTIL` debe aplicarse tanto al `RESTORE` como al `RECOVER`.

## 3. DBPITR con verificación

Redacta el procedimiento de DBPITR con verificación en solo lectura antes de `RESETLOGS`. Explica qué se pierde, cómo lo comunicarías y qué harías después (backup, standbys, réplicas). Explica también cómo volverías a una *incarnation* anterior si el punto elegido fue erróneo.

## 4. Restore points y Flashback Database

a) Diseña el uso de un restore point garantizado antes de una actualización de aplicación y explica el riesgo de olvidar eliminarlo.
b) Explica qué necesita Flashback Database (licencia, FRA, retención) y qué no puede hacer.
c) Explica qué hace RMAN internamente en `RECOVER TABLE` y qué limitaciones tiene.
d) Indica los requisitos de TSPITR y en qué estado quedan los tablespaces al terminar.
