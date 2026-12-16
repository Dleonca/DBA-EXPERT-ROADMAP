# Actividad práctica — Semana 3, Día 4: Procesos y memoria

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S3D4_PROCESOS_MEMORIA.md`).

1. **Presupuesto de memoria de un servidor.** Un servidor Linux con 64 GB de RAM alojará una instancia de base de datos con hasta 200 sesiones activas en hora pico; cada sesión puede necesitar áreas de trabajo para ordenar y unir filas. Propón un reparto de la memoria en tres bloques: memoria compartida del motor, memoria privada de las sesiones y memoria que dejarías al sistema operativo (incluida su caché de archivos). Justifica cada valor con los principios del material y explica qué pasaría si asignaras casi toda la RAM a la memoria compartida. Indica qué parámetros concretos ajustarías en PostgreSQL y en Oracle Database para cada bloque.

2. **Proceso dedicado o compartido.** Para cada escenario, decide qué modelo de ejecución usarías (proceso dedicado por conexión, Shared Server de Oracle o PostgreSQL con un *pooler* externo) y justifica tu decisión considerando el consumo de recursos y dónde vive la capacidad de multiplexado.
   - a) Una aplicación web con 3 000 conexiones abiertas, de las que solo 80 trabajan a la vez.
   - b) Un proceso nocturno que ejecuta 4 cargas masivas en paralelo.
   - c) Un sistema de reservas en PostgreSQL que necesita atender un pico de miles de conexiones cortas.

3. **Interpretar el sistema operativo.** Un compañero se alarma porque `free -h` muestra solo 2 GB de memoria "libre" en el servidor de base de datos, aunque la memoria "disponible" es de 30 GB. Explica qué está viendo realmente y si debería actuar. Después, describe qué buscarías al listar los procesos del sistema operativo para distinguir los procesos de PostgreSQL de los de Oracle, y qué te indicaría el número de procesos backend o servidor respecto al número de conexiones.

4. **Preparar el sistema operativo para un despliegue.** Vas a desplegar una instancia con una memoria compartida grande en un servidor de dos sockets. Elabora una lista de comprobación de cuatro puntos sobre la configuración del sistema operativo (HugePages, parámetros de kernel de memoria compartida e IPC, afinidad NUMA y límites de procesos y descriptores), indicando para cada uno qué verificarías, qué problema evitas y qué síntoma aparecería si lo olvidas.
