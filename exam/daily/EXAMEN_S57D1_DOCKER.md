# Examen diario — Semana 57, Día 1: Docker

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 57, Día 1: *Docker*), `FUNDAMENTALS/S57D1_DOCKER.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de fundamentos y diagnóstico):**
  - Contenedores y máquinas virtuales.
  - Aislamiento, límites y componentes de Docker.
  - Señales y parada limpia.
  - Memoria, `/dev/shm`, reinicios y logs.
  - Contenedores efímeros y persistentes.
  - Seguridad, licencias y soporte.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Construcción de imágenes → Semana 57, Día 2; volúmenes en detalle → Día 3; redes → Día 4; Compose → Día 5.
  - Kubernetes → Semana 58; operadores → Semana 59.
  - Memoria de PostgreSQL, checkpoints y recuperación tras una caída se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia principal hay entre un contenedor y una máquina virtual?

2. ¿Qué hacen los *namespaces* y qué hacen los cgroups?

3. ¿Qué diferencia hay entre una imagen y un contenedor?

4. ¿Qué ocurre con los datos que se guardan solo en la capa de escritura?

5. ¿Qué hace `docker stop` y por qué importa el tiempo de gracia?

6. ¿Por qué una consulta paralela puede fallar por `/dev/shm`?

7. ¿Por qué `free` puede engañar dentro de un contenedor?

8. ¿Por qué pertenecer al grupo `docker` es un permiso muy alto?

9. ¿Cuándo usarías Docker sin orquestador para una base de datos y cuándo no?

---

## Sección práctica

**Ejercicio 1. Revisar un comando.**

```bash
docker run -d --name pg-erp --privileged \
  -e POSTGRES_PASSWORD=Erp2026 -p 5432:5432 postgres:latest
```

El equipo quiere conservar los datos de este laboratorio durante meses.

a) Encuentra seis problemas.
b) Reescribe el comando corregido.
c) ¿Quién puede leer la contraseña en la versión original y cómo?
d) ¿Qué ocurre si se elimina el contenedor original?
e) ¿Qué comando usas para comprobar que acepta conexiones?

**Ejercicio 2. Diagnosticar un reinicio.**

```text
Status: Restarting (137)
OOMKilled=true
Límite del contenedor: 4 GB
shared_buffers=3GB   max_connections=100   work_mem=64MB
```

a) Explica el código 137.
b) Calcula la memoria si cada una de las 100 conexiones usa una vez `work_mem`, además de `shared_buffers`.
c) ¿Es ese cálculo un máximo garantizado? Justifica.
d) Propón valores más prudentes para el mismo límite.
e) ¿Resuelve el problema la política `--restart always`?

**Ejercicio 3. Parar sin daños.**

a) PostgreSQL necesita 45 segundos para su último checkpoint y se usa `docker stop` sin opciones. Explica qué ocurre.
b) ¿Se pierden transacciones confirmadas? ¿Qué hace PostgreSQL al arrancar?
c) Escribe dos formas de dar 120 segundos.
d) ¿Qué señal define la imagen de PostgreSQL y qué tipo de parada produce?
e) ¿Qué debe hacer el proceso principal de un contenedor Oracle al recibir la señal?

**Ejercicio 4. Usar un contenedor efímero.** Quieres comprobar si `erp.dump` se restaura en PostgreSQL 18.

a) Escribe el comando que crea el contenedor, con el directorio de copias en solo lectura.
b) Escribe la espera hasta que acepte conexiones, con un límite de intentos.
c) Escribe la restauración, que se detenga con el primer error.
d) ¿Qué demuestra esta prueba y qué no demuestra?
e) ¿Cómo lo eliminas y qué ocurre con los datos?

**Ejercicio 5. Resolver situaciones.**

a) Aparece `could not resize shared memory segment`. ¿Causa y solución?
b) El disco del servidor se llena con los logs de un contenedor. ¿Qué configuras?
c) Un contenedor termina al arrancar. Ordena tus tres primeras comprobaciones.
d) La empresa quiere ejecutar Oracle Enterprise en contenedores de producción. ¿Qué confirmas antes?
e) Compara Docker y Podman en tres aspectos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El contenedor comparte el núcleo; la máquina virtual tiene el suyo. |
| T2 | Aíslan lo que se ve; limitan lo que se usa. |
| T3 | Plantilla inmutable; ejecución con capa propia. |
| T4 | Se pierden al eliminar el contenedor y rinden peor. |
| T5 | Envía una señal y, si se agota el tiempo, `SIGKILL`. |
| T6 | Usa memoria compartida dinámica; hay 64 MB por defecto. |
| T7 | Puede mostrar la memoria del servidor, no el límite. |
| T8 | Equivale en la práctica a ser `root`. |
| T9 | Laboratorio y pruebas; no como única base de una producción crítica. |
| P1 | a) `--privileged`, clave visible, puerto abierto, `latest`, sin volumen con nombre, sin límites, memoria compartida o tiempo de parada. b) Corrige lo anterior. c) Quien use `docker inspect` o el historial. d) Se pierde la referencia al volumen anónimo o se borra con `-v`. e) `docker exec ... pg_isready`. |
| P2 | a) 128 + 9: `SIGKILL`. b) 6.400 MB + 3.072 MB = 9.472 MB, unos 9,25 GB. c) No: puede haber varias operaciones por consulta y otra memoria. d) Por ejemplo, 1 GB de búferes, menos conexiones y `work_mem` menor. e) No: solo repite la caída. |
| P3 | a) A los 10 s recibe `SIGKILL`. b) No, con la durabilidad normal; recupera desde el WAL. c) `docker stop -t 120` o `--stop-timeout 120`. d) `SIGINT`, parada rápida. e) Una parada ordenada, `SHUTDOWN IMMEDIATE`. |
| P4 | a) `--rm`, versión 18, contraseña de prueba y montaje `:ro`. b) Bucle con `pg_isready` y contador. c) `createdb` y `pg_restore --exit-on-error`. d) Que se restaura; no rendimiento ni compatibilidad completa de la aplicación. e) `docker stop`; se eliminan. |
| P5 | a) `/dev/shm` pequeño: `--shm-size`. b) Tamaño y número máximo de archivos. c) Logs, `inspect` y montajes o permisos. d) Licencia, soporte, versión, almacenamiento y alta disponibilidad. e) Demonio, ejecución sin `root` e integración con systemd. |
