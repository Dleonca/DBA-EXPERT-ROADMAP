# Actividad práctica — Semana 57, Día 3: Volúmenes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S57D3_VOLUMENES.md`).

## 1. Tipos de montaje

Compara volúmenes con nombre, volúmenes anónimos, *bind mounts* y `tmpfs`. Elige el tipo para cada dato y justifica:

a) Directorio de datos de PostgreSQL de un entorno de desarrollo.
b) WAL en un disco rápido dedicado del anfitrión.
c) Archivos temporales que no deben persistir.
d) Certificados TLS y archivo de secreto de la contraseña.
e) Datos de Oracle en Docker Desktop sobre Windows.

## 2. Pérdida accidental de datos

Describe cómo podría perderse la base de un entorno compartido en cada caso y cómo lo evitarías:

a) Los datos estaban en la capa de escritura del contenedor y se recreó el contenedor.
b) Se ejecutó `docker system prune` con volúmenes.
c) Se ejecutó `docker compose down -v`.
d) Se montó `-v /datos/pg:/var/lib/postgresql/data` con una ruta inexistente en el anfitrión.

## 3. Backups y durabilidad

Un compañero propone respaldar la base copiando el directorio del volumen con `tar` mientras el contenedor funciona. Explica por qué no es consistente, qué alternativas del material usarías (backup lógico, copia en frío, instantáneas coordinadas) y por qué un volumen no es un backup. Explica cómo comprobarías la durabilidad real del almacenamiento.

## 4. Permisos y trazabilidad

a) Explica los problemas de permisos con UID numérico, permisos `0700` y SELinux, y cómo los resolverías.
b) Explica por qué las variables `POSTGRES_*` no tienen efecto sobre un directorio de datos existente.
c) Diseña la separación de datos, WAL y backups en volúmenes distintos.
d) Diseña el etiquetado de volúmenes para la trazabilidad.
e) Explica qué cambia con los namespaces de usuario en modo rootless.
