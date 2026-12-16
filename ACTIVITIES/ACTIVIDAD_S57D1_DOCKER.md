# Actividad práctica — Semana 57, Día 1: Docker

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S57D1_DOCKER.md`).

## 1. Contenedor o máquina virtual

Explica la diferencia entre contenedor y máquina virtual y qué bloques del núcleo hacen posible el aislamiento de un contenedor. Decide si usarías contenedores en cada caso y justifica:

a) Probar la restauración de un dump en una versión nueva de PostgreSQL.
b) Una base de datos efímera para las pruebas de CI.
c) Un laboratorio de Oracle Database Free para aprender.
d) La base de producción del ERP sin orquestador ni operador.

## 2. Configurar un contenedor de base de datos

Diseña la ejecución de un contenedor PostgreSQL de larga duración para un entorno de desarrollo compartido: volumen para los datos, tiempo de gracia de parada, límites de memoria y CPU coherentes con los parámetros del motor, tamaño de `/dev/shm`, política de reinicio, registro y publicación de puertos. Explica por qué el tiempo de parada por defecto es insuficiente y qué ocurre con `/dev/shm` de 64 MB.

## 3. Diagnóstico

Un contenedor de PostgreSQL se reinicia varias veces al día. Describe cómo lo diagnosticarías (`logs`, `inspect`, `stats`, estado OOM) y explica por qué `free` dentro del contenedor no muestra el límite real de memoria. Indica qué cambiarías si la causa es el límite de memoria.

## 4. Seguridad, licencias y entorno

a) Enumera las medidas de seguridad de un contenedor de base de datos (usuario, exposición, secretos).
b) Explica por qué pertenecer al grupo `docker` equivale a privilegios de root en el anfitrión.
c) Explica por qué no pasarías la contraseña como variable de entorno visible y qué alternativa usarías.
d) Explica qué debes verificar sobre soporte y licencia antes de ejecutar Oracle en contenedores.
e) Explica qué diferencias de rendimiento y montajes hay en Docker Desktop frente a Linux nativo, y qué aporta Podman.
