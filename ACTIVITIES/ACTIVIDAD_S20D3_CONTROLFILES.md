# Actividad práctica — Semana 20, Día 3: Control files

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S20D3_CONTROL_FILES.md`).

1. **Qué guarda el archivo de control.** Enumera la información que contiene el archivo de control según el material (identidad de la base, archivos de datos y de *redo*, SCN de los puntos de control, *redo* archivado, registros de copias de RMAN) y explica para cada elemento qué operación dejaría de funcionar si se perdiera. Explica la diferencia entre secciones de registros reutilizables y no reutilizables, y qué controla `CONTROL_FILE_RECORD_KEEP_TIME`.

2. **Multiplexar y proteger.** Diseña la protección del archivo de control de una base de producción: cuántas copias, en qué discos o grupos de ASM, copia automática con RMAN y retención. Describe el procedimiento para añadir una tercera copia a una base en marcha (qué parámetro se cambia, por qué hace falta parar y qué archivo se copia). Explica qué contiene la traza de recreación (`BACKUP CONTROLFILE TO TRACE`) y en qué situación la usarías.

3. **Perder una copia o todas.** Analiza y describe el procedimiento:
   - a) Se pierde una de las tres copias multiplexadas: qué ocurre con la instancia, qué mensaje aparece en el registro de alertas y cómo lo resolverías.
   - b) Se pierden todas las copias, pero hay copia automática de RMAN: describe los pasos de restauración y por qué al final hay que abrir con `RESETLOGS`.
   - c) Se pierden todas las copias y no hay copia de seguridad, pero sí la traza de recreación: explica qué riesgo tiene recrearlo.

4. **Monitoreo y comparación.** Describe qué consultarías para ver las copias en uso, el tipo de archivo de control y la ocupación de sus secciones. Explica qué archivos de control especiales menciona el material (por ejemplo, para *standby*) y para qué sirven. Compara el archivo de control de Oracle con `pg_control` de PostgreSQL en cuanto a contenido, tamaño, multiplexación y papel en la recuperación.
