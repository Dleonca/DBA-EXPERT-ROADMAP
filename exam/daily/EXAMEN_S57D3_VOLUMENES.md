# Examen diario — Semana 57, Día 3: Volúmenes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 57, Día 3: *Volúmenes*), `FUNDAMENTALS/S57D3_VOLUMENES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de protección y diagnóstico):**
  - Volúmenes con nombre y anónimos, *bind mounts* y tmpfs.
  - Permisos, UID y SELinux.
  - Primera inicialización y cambio de imagen.
  - Datos, WAL y copias en almacenamientos separados.
  - Copias válidas y pérdidas accidentales.
  - Rendimiento y durabilidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Redes → Semana 57, Día 4; Compose → Día 5.
  - Persistent Volumes → Semana 58, Día 4; `pg_upgrade` → Semana 64.
  - Docker e imágenes (Semana 57, Días 1 y 2), copias (Semanas 40 a 43) y E/S (Semana 39) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un volumen con nombre y un *bind mount*?

2. ¿Por qué se evitan los volúmenes anónimos para datos importantes?

3. ¿Por qué un volumen no es una copia de seguridad?

4. ¿Por qué cambiar `POSTGRES_PASSWORD` no cambia la clave de una base existente?

5. ¿Por qué importa el número de usuario y no su nombre en un *bind mount*?

6. ¿Qué ventaja tiene `--mount` si la ruta de origen no existe?

7. ¿Por qué no es válido copiar los archivos con `tar` mientras PostgreSQL escribe?

8. ¿Por qué son lentos los *bind mounts* de Windows en Docker Desktop?

9. ¿Cuándo aceptarías tmpfs para el directorio de datos?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** Indica si se conservan los datos:

a) Volumen con nombre y `docker rm`.
b) Volumen con nombre y `docker rm -v`.
c) `docker run --rm` sin indicar volumen, y después `docker stop`.
d) `docker volume rm pgdata_erp`, sin contenedores que lo usen.
e) Volumen con nombre, `docker rm` y un contenedor nuevo de la misma versión con ese volumen.
f) El mismo caso, con una versión mayor distinta.

**Ejercicio 2. Preparar un disco dedicado.** El servidor usa Oracle Linux con SELinux y tiene un disco en `/srv/pgdata`.

a) Escribe la creación del directorio, con propietario y permisos para la imagen Debian de PostgreSQL.
b) Escribe el `docker run` con ese directorio y una contraseña en archivo.
c) Aparece `Permission denied` aunque los permisos son correctos. ¿Qué revisas?
d) Se cambia a un contenedor sin `root` (*rootless*). ¿Por qué puede dejar de funcionar?
e) Escribe el comando que muestra los montajes reales del contenedor.

**Ejercicio 3. Resolver errores.** Indica causa y solución:

a) `data directory has wrong ownership`
b) `database files are incompatible with server`
c) El contenedor arranca, pero la base está vacía tras recrearlo.
d) El servidor no arranca con SSL porque rechaza la clave privada.
e) Una búsqueda de texto falla después de pasar de Debian a Alpine.

**Ejercicio 4. Diseñar el almacenamiento.** Un clúster tiene 400 GB de datos y mucho WAL.

a) Define los montajes: datos, WAL, copias, configuración y secretos.
b) Escribe la creación de dos volúmenes etiquetados.
c) ¿Qué se gana si los dos volúmenes están en el mismo disco físico?
d) ¿Qué variable usa la imagen para situar el WAL y cuándo se aplica?
e) Un compañero propone un recurso SMB para los datos. Responde.
f) ¿Cómo mides la sincronización real del volumen?

**Ejercicio 5. Copiar y proteger.**

a) Escribe una copia lógica de `erp`, guardada fuera del contenedor, y una comprobación básica.
b) ¿Qué demuestra `pg_restore -l` y qué no?
c) Escribe una copia en frío del volumen con un contenedor auxiliar.
d) Se hace una instantánea con los datos y el WAL en discos distintos. ¿Qué condición debe cumplir?
e) Alguien quiere limpiar volúmenes sin usar en un servidor con bases detenidas. ¿Qué le indicas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Lo gestiona Docker; es una ruta concreta del servidor. |
| T2 | Se pierde su referencia o se borran con el contenedor. |
| T3 | Comparte fallos y errores con los datos. |
| T4 | Solo se usa al inicializar. |
| T5 | El núcleo compara identificadores numéricos. |
| T6 | Falla en lugar de crear un directorio vacío. |
| T7 | Los archivos corresponden a momentos distintos. |
| T8 | Atraviesan una capa de compartición con la máquina Linux. |
| T9 | Solo para pruebas efímeras. |
| P1 | a) Sí. b) Sí: solo borra los anónimos. c) No. d) No. e) Sí. f) Se conservan, pero no arranca. |
| P2 | a) `chown 999:999` y `chmod 700`. b) Montaje con `:Z` y secreto en solo lectura. c) SELinux y directorios superiores. d) Los UID se traducen a otros. e) `docker inspect` con `.Mounts`. |
| P3 | a) UID o permisos: corregirlos. b) Versión mayor: volver a la anterior y migrar. c) Montaje distinto de `PGDATA` o volumen anónimo: localizar el original antes de borrar. d) Propietario y permisos restrictivos. e) Ordenación distinta: volver o reindexar. |
| P4 | a) Cada uno separado; copias en otro almacenamiento; configuración y secretos en lectura. b) `docker volume create --label`. c) Organización, no aislamiento de E/S ni protección. d) `POSTGRES_INITDB_WALDIR`, solo al crear. e) Desaconsejarlo por bloqueos y sincronización; mejor bloques. f) `pg_test_fsync`. |
| P5 | a) `docker exec` con `pg_dump -Fc` hacia fuera y `pg_restore -l`. b) Que se lee el índice del archivo; no una restauración completa. c) Parar, montar en lectura, archivar y arrancar. d) Un mismo instante para ambos o el modo de copia del motor. e) No limpiar sin listar y filtrar; verificar propietarios y copias. |
