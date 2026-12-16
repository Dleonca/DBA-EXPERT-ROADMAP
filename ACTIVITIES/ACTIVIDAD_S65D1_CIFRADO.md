# Actividad práctica — Semana 65, Día 1: Cifrado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S65D1_CIFRADO.md`).

## 1. ¿Qué protege cada medida?

Para cada amenaza, indica qué capa de cifrado protege (volumen, servicio gestionado, TDE, columna o aplicación, TLS, backups cifrados) y cuál **no** protege:

a) Robo de un disco del centro de datos.
b) Un administrador del SO con acceso a los archivos de datos.
c) Un usuario de la base con permisos de lectura sobre la tabla de clientes.
d) Captura del tráfico entre la aplicación y la base.
e) Robo de los archivos de backup del repositorio.
f) Un DBA que consulta los números de tarjeta.

## 2. Oracle TDE y PostgreSQL

a) Diseña el cifrado en reposo de una base Oracle con TDE: keystore, cifrado de tablespaces, keystore de auto-login (y cómo protegerlo), rotación de la clave maestra y comportamiento con Data Guard. Indica las implicaciones de licencia.
b) Explica qué opciones de cifrado en reposo existen para PostgreSQL según el material y qué limitaciones tienen.
c) Diseña el cifrado de una columna con `pgcrypto` manteniendo la clave fuera de la base, y explica qué limita en índices, búsquedas y ordenaciones.

## 3. Gestión de claves

Diseña la arquitectura de claves en la nube para una plataforma de bases de datos: KMS o HSM, claves distintas para datos y backups, políticas de acceso con separación de funciones, rotación, auditoría y copias. Explica qué ocurre si se pierde una clave y por qué la disponibilidad del KMS condiciona la de la base. Incluye las claves en el plan de DR.

## 4. Tránsito, contraseñas y cumplimiento

a) Diseña la configuración de TLS obligatorio en PostgreSQL (también en replicación y backups) y las contraseñas con SCRAM-SHA-256.
b) Explica qué verificadores de contraseña usarías en Oracle.
c) Diseña el cifrado de los backups con pgBackRest.
d) Explica qué medidas complementan el cifrado (enmascaramiento, tokenización, minimización) y qué evidencias prepararías para una auditoría.
