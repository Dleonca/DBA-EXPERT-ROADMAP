# Actividad práctica — Semana 20, Día 2: Datafiles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S20D2_DATAFILES.md`).

1. **Crecimiento y reducción.** Un tablespace de 800 GB tiene 4 archivos de datos con crecimiento automático sin límite máximo y el sistema de archivos está al 92 %. Decide qué cambiarías en el crecimiento automático (incremento, tamaño máximo), cómo calcularías cuánto puede reducirse cada archivo sin mover segmentos y por qué a veces un archivo no puede reducirse aunque tenga mucho espacio libre (la posición de la última extensión ocupada). Explica los límites de tamaño de un archivo según el tamaño de bloque y el tipo de tablespace.

2. **Mover y renombrar.** Hay que mover los archivos de datos de un tablespace de aplicación de un disco lento a uno rápido, sin parada. Describe cómo lo harías con el movimiento en línea, qué ocurre con las sesiones mientras se mueve y qué espacio adicional necesitas. Explica qué cambiaría si el archivo perteneciera a `SYSTEM` o si la base estuviera en una versión sin movimiento en línea. Indica qué aportan OMF y ASM a la ubicación y el nombre de los archivos.

3. **Pérdida y corrupción.** Analiza cada situación según el material:
   - a) Se pierde un archivo de datos de un tablespace de aplicación con la base abierta: explica qué ocurre, cómo verías que necesita recuperación y los pasos generales para recuperarlo.
   - b) Una consulta devuelve un error de bloque corrupto: explica cómo validarías la base y consultarías la lista de bloques corruptos.
   - c) Quieres comprobar la integridad de un archivo sin que la base lo use: explica qué hace `DBVERIFY`.
   - d) Explica qué parámetros de protección contra la corrupción de bloques revisarías y qué costo tienen.

4. **E/S, temporales y comparación.** Describe cómo identificarías los archivos de datos con peor tiempo de lectura y qué conclusiones podrías sacar sobre el almacenamiento. Explica qué diferencias tienen los archivos temporales (*tempfiles*) frente a los de datos (copias, recuperación, recreación) y cómo recrearías uno perdido. Por último, compara la gestión de archivos de datos de Oracle con la de PostgreSQL (segmentos de 1 GB, `relfilenode`, crecimiento).
