# Actividad práctica — Semana 34, Día 5: ASM fundamentos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S34D5_ASM_FUNDAMENTOS.md`).

## 1. Diseño de grupos de discos

Diseña los grupos de discos de ASM para dos entornos y justifica redundancia, grupos de fallo, tamaño de AU, número de grupos y tipo de discos:

a) Base de 20 TB sobre una cabina empresarial con RAID y alta fiabilidad.
b) Base de 8 TB sobre discos locales de dos servidores de almacenamiento, sin RAID por hardware.

## 2. Espacio en ASM

Un grupo `+DATA` con redundancia normal muestra `FREE_MB` de 4 TB, pero `USABLE_FILE_MB` negativo. Explica qué significa cada valor, qué representa `REQUIRED_MIRROR_FREE_MB` y qué riesgo corre el grupo si falla un disco en esta situación. Indica qué harías.

## 3. Operaciones en línea

a) Describe el procedimiento para añadir cuatro discos a `+DATA` en producción: qué comprobarías antes en los discos (estado de la cabecera), cómo controlarías la potencia del reequilibrado y cómo seguirías su avance.
b) Un disco queda fuera de línea por una incidencia de la controladora que se resuelve en 40 minutos. Explica la resincronización rápida y qué papel juega `DISK_REPAIR_TIME`, y qué ocurriría si ese valor fuera de 10 minutos.

## 4. Riesgos y comparación

Clasifica cada situación como **aceptable** o **riesgo** y justifica:

a) Redundancia externa sobre discos sin RAID.
b) Discos de tamaños diferentes en el mismo grupo.
c) Subir `compatible.asm` sin revisar las bases conectadas.
d) Usar `kfed` para "reparar" una cabecera sin Soporte.
e) Reutilizar un disco con `HEADER_STATUS = FORMER`.

Explica también cómo lee una base un bloque en ASM (qué hace la instancia ASM y qué no) y compara ASM con el almacenamiento habitual de PostgreSQL.
