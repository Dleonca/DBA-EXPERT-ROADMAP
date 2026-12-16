# Actividad práctica — Semana 9, Día 1: Linux y kernel

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S9D1_LINUX_KERNEL.md`).

1. **Espacio del kernel o espacio de usuario.** Para cada acción que ocurre mientras PostgreSQL u Oracle atienden una transacción, indica si se ejecuta en espacio de usuario o requiere una llamada al sistema, y en ese caso qué subsistema del kernel interviene (procesos, memoria, sistema de archivos, red):
   - a) El motor evalúa una condición `WHERE` sobre una fila que ya está en su memoria compartida.
   - b) El proceso de escritura del log fuerza a disco el registro de una transacción confirmada.
   - c) El servidor acepta una nueva conexión de un cliente.
   - d) Se crea un nuevo proceso servidor para atender esa conexión.
   - e) Un proceso lee un bloque de datos que no está en la memoria del motor.

   Para la b), explica por qué `fsync` es la frontera de la durabilidad y qué riesgo existe si el almacenamiento confirma la escritura sin haberla hecho persistente.

2. **Preparar el kernel para cada motor.** Te entregan dos servidores nuevos: uno para Oracle y otro dedicado a PostgreSQL. Elabora una lista de verificación de parámetros del kernel y límites de recursos que revisarías en cada uno (memoria compartida, semáforos, archivos abiertos, procesos, páginas enormes), explicando para qué necesita cada motor ese recurso. Indica qué papel tiene el paquete de preinstalación de Oracle y por qué PostgreSQL moderno depende menos de los parámetros clásicos de memoria compartida System V.

3. **La caché de páginas y el doble almacenamiento.** Explica con un diagrama de bloques cómo puede quedar una misma página de datos en la memoria del motor y en la caché de páginas del sistema operativo, y qué consecuencia tiene para el dimensionamiento de `shared_buffers` en PostgreSQL frente al uso de E/S directa en Oracle. Indica también por qué el material recomienda desactivar las páginas enormes transparentes en servidores de bases de datos y qué diferencia hay con las páginas enormes configuradas explícitamente.

4. **Diagnosticar una caída.** A las 03:10, el proceso principal de PostgreSQL en un servidor compartido con otras aplicaciones termina abruptamente y todas las sesiones se cortan. Describe qué evidencias buscarías en los registros del kernel para confirmar si fue el OOM killer, por qué el motor reinicia todos sus procesos aunque solo se mate uno, y qué medidas preventivas propondrías (ajuste de la sobreasignación de memoria, protección del proceso principal, grupos de control). Indica qué responsabilidades corresponden al DBA y cuáles al administrador del sistema según el material.
