# Actividad práctica — Semana 61, Día 3: Backups

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S61D3_BACKUPS.md`).

## 1. Tipos de backup en AWS

Compara los backups automáticos (con PITR), las instantáneas manuales, AWS Backup y los backups lógicos en RDS/Aurora en: retención máxima, comportamiento al eliminar la instancia, posibilidad de copiar a otra región o cuenta y uso típico. Explica por qué la retención de PITR no sirve para conservar backups un año.

## 2. Riesgos específicos

Explica qué ocurriría en cada caso y cómo lo evitarías:

a) Se elimina la instancia sin instantánea final y sin conservar los backups automáticos.
b) Se programa la eliminación de la clave KMS con la que están cifrados los backups.
c) Se intenta compartir con la cuenta de backups una instantánea cifrada con la clave gestionada por AWS.
d) Un atacante con credenciales de administrador de la cuenta de producción borra instantáneas y copias.
e) Se configura un Vault Lock en modo cumplimiento con una retención equivocada.

## 3. Estrategia por capas

Diseña la estrategia de backups de una base RDS crítica: backups automáticos, instantáneas antes de cambios, copia a otra región, copia a una cuenta aislada con AWS Backup y Vault Lock, backups lógicos complementarios y protección de las claves KMS. Justifica cada capa frente a un riesgo concreto.

## 4. Restaurar y medir

a) Describe una restauración PITR y explica por qué siempre crea una instancia nueva con un endpoint nuevo y qué implica para la aplicación.
b) Explica cómo medirías el RTA real, incluido el calentamiento de bloques de la instancia restaurada.
c) Diseña una prueba de restauración automatizada.
d) Define los indicadores del informe de backups y las alertas sobre desviaciones.
e) Explica las particularidades de los backups de Oracle en RDS.
