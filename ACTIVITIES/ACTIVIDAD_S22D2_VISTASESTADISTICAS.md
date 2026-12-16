# Actividad práctica — Semana 22, Día 2: Views estadísticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S22D2_VISTAS_ESTADISTICAS.md`).

## 1. Pregunta → vista

Para cada pregunta del equipo de operaciones, indica la vista (y la columna o criterio) que consultarías:

a) ¿Se están generando archivos temporales por falta de memoria de trabajo?
b) ¿Está fallando el archivado de WAL desde anoche?
c) ¿Son los procesos cliente quienes escriben la mayoría de los bloques al disco?
d) ¿Qué consultas acumulan más tiempo de ejecución?
e) ¿Cuánto le falta al `CREATE INDEX CONCURRENTLY` que se lanzó hace una hora?

## 2. Valores acumulados

Un analista ve en `pg_stat_database` que `xact_commit` vale 4.800 millones y concluye que "la base procesa muchísimas transacciones ahora mismo". Otro propone ejecutar `pg_stat_reset()` cada lunes "para empezar la semana limpia".

Explica qué error comete cada uno, qué consecuencia tendría la segunda propuesta sobre autovacuum y cómo calcularías correctamente una tasa de transacciones. Indica también por qué no debes tomar las dos lecturas dentro de la misma transacción.

## 3. ¿Eliminamos estos índices?

Un informe muestra 14 índices con `idx_scan = 0` en el primario. El jefe de proyecto quiere eliminarlos todos hoy. Enumera las comprobaciones que harías antes de aceptar (al menos cuatro, según el material) y clasifica qué tipo de índices no deberían entrar nunca en esa lista.

## 4. Configuración del monitoreo

Diseña, en forma de tabla, la configuración mínima de estadísticas para un servidor nuevo de producción con mucho código PL/pgSQL y una aplicación que no usa variables de enlace. Para cada parámetro o extensión (`track_io_timing`, `track_functions`, `pg_stat_statements`, `pg_stat_statements.max`) indica: valor o decisión, motivo y qué vigilarías después (por ejemplo, el coste del reloj o el desalojo de entradas).
