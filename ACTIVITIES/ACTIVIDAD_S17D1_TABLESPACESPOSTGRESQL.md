# Actividad práctica — Semana 17, Día 1: Tablespaces PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S17D1_TABLESPACES.md`).

1. **¿Usar o no un tablespace?** Para cada propuesta, decide si un tablespace es la herramienta adecuada según los criterios del material y justifica (beneficio real, riesgo operativo, alternativa):
   - a) Separar las particiones de ventas de más de 3 años en discos más baratos y lentos.
   - b) Crear un tablespace por cada aplicación "para organizar mejor".
   - c) Llevar los archivos temporales de las consultas a un volumen NVMe dedicado.
   - d) Usar un tablespace en un disco USB o en un sistema de archivos temporal para una tabla de staging.
   - e) Crear un tablespace para "limitar el espacio" que puede usar un usuario.

2. **Mover datos al tablespace histórico.** Diseña el plan para mover las particiones antiguas de la tabla `venta` a un tablespace histórico: creación del tablespace (directorio, propietario, permisos), privilegios, movimiento de cada partición y de sus índices, y qué bloqueo toma cada operación. Explica cómo reconstruirías un índice en el nuevo tablespace sin bloquear las escrituras (versión 14+) y cuándo necesitarías una ventana de mantenimiento para mover todo el contenido de un tablespace.

3. **Tablespaces, copias y replicación.** Explica cómo se representan los tablespaces dentro del directorio de datos (`pg_tblspc` y enlaces simbólicos) y qué implica para: (a) una copia física, que debe incluir las rutas externas; (b) restaurar esa copia en otro servidor con rutas distintas; (c) una réplica física, que debe tener las mismas rutas. Indica qué riesgo operativo hay si el volumen del tablespace no se monta al arrancar el servidor.

4. **Inventario y bajas.** Analiza y propone acción:
   - a) Describe la consulta que mostraría cada tablespace, su ubicación, su tamaño y qué objetos contiene en cada base.
   - b) `DROP TABLESPACE` falla diciendo que no está vacío, aunque en la base actual no aparece ningún objeto en él: explica la causa.
   - c) Explica dónde se crean los objetos cuando no se indica tablespace (`default_tablespace`, tablespace de la base) y qué ocurre con las tablas temporales (`temp_tablespaces`).
   - d) Compara el papel de los tablespaces en PostgreSQL con su papel central en Oracle.
