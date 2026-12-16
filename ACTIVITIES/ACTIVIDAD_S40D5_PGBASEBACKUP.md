# Actividad práctica — Semana 40, Día 5: pg_basebackup

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S40D5_PG_BASEBACKUP.md`).

## 1. Preparar el servidor

Describe la preparación necesaria en el servidor para usar `pg_basebackup`: rol y atributo necesarios, método de autenticación, entrada en `pg_hba.conf` (qué base de datos especial se usa), parámetros relacionados con los walsenders y los slots. Explica por qué no usarías un superusuario genérico.

## 2. El método de WAL

Para cada escenario, elige `-X stream`, `-X fetch` o `-X none` y justifica:

a) Backup autosuficiente de una base con mucha escritura.
b) Servidor con un único walsender libre.
c) Entorno con archivado de WAL robusto y monitorizado, donde se quiere el backup más ligero.
d) Un backup con `-X fetch` que falló porque "el segmento de WAL ya había sido eliminado".

Explica qué significa que un backup sea "autosuficiente" y por qué, aun así, el archivado sigue siendo necesario para PITR.

## 3. Slots y réplicas

Un DBA creó una réplica con `pg_basebackup -R -C -S replica2`, pero la réplica nunca llegó a arrancar. Tres semanas después, el disco del primario está casi lleno. Explica la causa, cómo la detectarías, qué harías y qué parámetro habría limitado el daño. Explica también para qué sirve `-R` y qué ventaja tiene crear el slot al inicio del backup.

## 4. Incrementales, verificación e impacto

a) Diseña un esquema semanal con backups incrementales (17+): qué requisito debe estar activo en el servidor, cómo se combinan los backups para restaurar y qué riesgo tiene la cadena de incrementales.
b) Explica qué verifica `pg_verifybackup` y cuándo lo ejecutarías.
c) Un backup en horario laboral degrada la producción. Propón tres medidas para limitar su impacto.
d) Indica en qué casos valorarías una herramienta especializada en lugar de `pg_basebackup` y qué no gestiona `pg_basebackup` (retención, cifrado, almacenamiento).
