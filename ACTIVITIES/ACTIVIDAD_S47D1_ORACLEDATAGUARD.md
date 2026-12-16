# Actividad práctica — Semana 47, Día 1: Oracle Data Guard

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S47D1_ORACLE_DATA_GUARD.md`).

## 1. Diseñar la configuración

Una base de producción Enterprise Edition tiene RPO de 0 frente a la caída del servidor y RPO de minutos frente a la pérdida del CPD, con un sitio remoto a 900 km. Diseña la configuración de Data Guard: número y ubicación de standbys, transporte hacia cada una, modo de protección (de forma cualitativa), uso de Far Sync y gestión con o sin Broker. Justifica cada decisión.

## 2. Preparar la primaria

Enumera lo que debe estar configurado en la primaria antes de crear una standby (modo de archivado, `FORCE LOGGING`, Flashback Database, standby redo logs, password file, `STANDBY_FILE_MANAGEMENT`, parámetros de transporte) y explica qué problema concreto aparecería en la standby si faltara cada uno.

## 3. Identidad, procesos y huecos

a) Explica qué comparten y en qué se diferencian primaria y standby en su identidad (`DBID`, `DB_NAME`, `DB_UNIQUE_NAME`).
b) Describe el flujo del redo desde la primaria hasta la aplicación en la standby, nombrando los procesos principales y el papel de los standby redo logs.
c) Explica cómo se detecta y se resuelve un hueco de redo.
d) Indica qué vistas consultarías para conocer el rol de cada base, los retrasos y los procesos de la standby.

## 4. Licencias y alternativas

Para cada uso, indica si está incluido en Enterprise Edition o requiere una opción adicional, y justifica:

a) Standby física montada aplicando redo.
b) Abrir la standby en solo lectura mientras aplica.
c) Comprimir el transporte de redo.
d) Usar Far Sync.

Compara además Data Guard con otras soluciones de Oracle descritas en el material y explica qué implica que la configuración sea del CDB completo en multitenant.
