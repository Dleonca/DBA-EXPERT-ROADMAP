# Actividad práctica — Semana 9, Día 4: Archivos y filesystem

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S9D4_ARCHIVOS_FILESYSTEM.md`).

1. **Diseñar el almacenamiento de un servidor.** Para un nuevo servidor PostgreSQL con 2 TB de datos y alta carga de escritura, diseña la pila de almacenamiento: discos, nivel de RAID, grupos y volúmenes lógicos de LVM, sistema de archivos y opciones de montaje. Decide qué separarías en volúmenes distintos (datos, WAL, archivado de WAL, registros, copias) y justifica cada separación por rendimiento, por riesgo de llenado o por recuperación. Haz luego el mismo ejercicio para Oracle siguiendo OFA y explica qué cambiaría si se usara ASM con grupos de discos.

2. **La ruta de una escritura.** Dibuja la ruta que sigue una escritura confirmada desde el motor hasta el disco físico (memoria del motor, caché de páginas, planificador de E/S, controlador, caché del disco) en ambos motores. Señala en qué puntos podría perderse una escritura ante un corte de corriente y qué protecciones menciona el material (caché con batería, barreras de escritura). Explica por qué una instantánea del almacenamiento solo es una copia válida si se toma con ciertas condiciones.

3. **Cuando el disco se llena.** Analiza qué ocurre en cada caso y qué harías de inmediato y de forma preventiva:
   - a) Se llena el sistema de archivos del WAL de PostgreSQL. Indica las causas típicas de crecimiento de `pg_wal` que describe el material y cómo las diagnosticarías.
   - b) Se llena la FRA de Oracle y la base deja de aceptar transacciones.
   - c) `df` muestra el disco al 100 %, pero `du` suma mucho menos: alguien borró un archivo de registro enorme que un proceso sigue teniendo abierto.

4. **Ampliar en caliente y medir.** Describe el procedimiento para ampliar en caliente el volumen de datos de PostgreSQL usando LVM y XFS, indicando el orden de los pasos y qué comprobarías antes y después. Después explica qué herramientas usarías para monitorear la E/S (latencia, utilización, cola) y cómo medirías la latencia de sincronización del almacenamiento donde reside el WAL antes de poner el servidor en producción.
