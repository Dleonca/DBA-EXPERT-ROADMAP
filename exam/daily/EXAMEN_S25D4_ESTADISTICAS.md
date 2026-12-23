# Examen diario — Semana 25, Día 4: Estadísticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 25, Día 4: *Estadísticas*), `FUNDAMENTALS/S25D4_ESTADISTICAS_ORACLE.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de operación en producción):**
  - La tarea automática en detalle y lo que no cubre bien.
  - Estadísticas en los procesos de carga.
  - Tablas particionadas (incrementales, sinopsis, `COPY_TABLE_STATS`, intercambio).
  - Gestión del riesgo (pendientes, restauración, comparación, líneas base, `NO_INVALIDATE`).
  - Asesor de estadísticas; diccionario, objetos fijos y sistema.
  - Historial en `SYSAUX`; copia entre entornos.
  - Detección de estadísticas obsoletas; efecto en los cursores.
  - Guía de diagnóstico de una regresión; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Ventanas y administración de tareas automáticas → Semana 25, Día 5.
  - CBO y estimación interna → Semana 32; cardinalidad y estadísticas en PostgreSQL → Semana 36.
  - CBO, SQL Tuning Advisor, perfiles y líneas base en práctica → Semana 37.
  - Particionamiento → Semana 68.
  - Conceptos básicos de selectividad e histogramas (ya evaluados en la Semana 13, Día 2) se dan por conocidos.

---

## Sección teórica

1. Describe la tarea automática de estadísticas: cuándo se ejecuta, qué objetos procesa, en qué orden y qué ocurre con los pendientes al cerrarse la ventana.

2. Explica tres situaciones en las que la tarea automática deja estadísticas inadecuadas y su solución.

3. ¿Por qué deben recopilarse las estadísticas al final de una carga y no esperar a la noche? ¿Qué alcance limitarías en una tabla particionada?

4. Explica las estadísticas incrementales y el papel de las sinopsis.

5. ¿Qué problema resuelve `COPY_TABLE_STATS` en una partición nueva?

6. Explica las estadísticas pendientes: cómo se guardan, se prueban y se publican o descartan.

7. ¿Cómo sabe Oracle que las estadísticas de una tabla están obsoletas? ¿Por qué `DBA_TAB_MODIFICATIONS` puede no reflejar el estado actual?

8. ¿Qué hace `NO_INVALIDATE => AUTO_INVALIDATE`? ¿Por qué una regresión puede aparecer horas después de recopilar?

9. ¿Qué detecta el asesor de estadísticas del optimizador?

---

## Sección práctica

**Ejercicio 1. Elegir la solución.** Indica la medida adecuada y por qué:

a) Una tabla de trabajo está vacía cuando corre la tarea nocturna y tiene 8 millones de filas durante el día.
b) La partición de enero se crea en diciembre y las consultas del día 1 van mal.
c) Las consultas de "últimas dos horas" sobre una tabla de 500 millones de filas estiman una fila.
d) Doce tablas aparecen siempre como obsoletas tras el fin de semana.
e) Una tabla temporal global se llena con volúmenes muy distintos según la sesión.
f) Tras una actualización de versión, las consultas a `V$` son lentas.

**Ejercicio 2. Regresión.** A las 09:40 una consulta crítica pasa de 0,2 s a 45 s. La recopilación terminó a la 01:30.

a) Describe los pasos de diagnóstico y las vistas de cada uno.
b) ¿Por qué el problema no apareció a la 01:30?
c) ¿Cuál es la corrección inmediata de menor riesgo?
d) ¿Hasta cuándo es posible esa corrección por defecto?
e) ¿Qué harías para que no se repita?

**Ejercicio 3. Proceso de carga.** Cada noche se carga una partición diaria de 40 millones de filas que se consulta a las 06:00.

a) Diseña la recopilación dentro del proceso: qué, cuándo y con qué opciones.
b) ¿Qué preferencia activarías en la tabla y qué ahorra?
c) Si la carga usa `EXCHANGE PARTITION`, ¿cuándo recopilarías?
d) ¿Qué estadísticas tendrás si la carga es directa sobre una partición vacía y qué falta?
e) ¿Qué harías con las particiones de años cerrados?

**Ejercicio 4. Cambios controlados.** Se quiere cambiar `METHOD_OPT` en una tabla crítica.

a) ¿Cómo probarías las nuevas estadísticas sin afectar a producción?
b) ¿Cómo compararías las nuevas con las vigentes?
c) ¿Cómo publicarías y cómo volverías atrás?
d) ¿Cómo reproducirías los planes de producción en pruebas, con pocos datos?
e) ¿Qué protección añadirías para dos sentencias que no pueden empeorar?

**Ejercicio 5. Operación y comparación.** Analiza:

a) ¿Dónde verías qué objetos procesó la tarea anoche, cuánto tardó cada uno y cuáles fallaron?
b) El historial de estadísticas ocupa 60 GB en `SYSAUX`. ¿Qué opciones tienes y qué pierdes?
c) ¿Cuándo recogerías estadísticas del sistema?
d) Compara Oracle y PostgreSQL en recopilación automática, prueba previa, vuelta atrás y copia entre entornos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | En las ventanas de mantenimiento; objetos sin estadísticas y obsoletos (`STALE_PERCENT`), los más necesitados primero; los pendientes quedan para la siguiente ventana. |
| T2 | P. ej.: cargas diurnas (recopilar al final), particiones nuevas (copiar), valores fuera de rango (recopilar más a menudo), volátiles (bloqueadas representativas), GTT (de sesión). |
| T3 | Las consultas posteriores usarían estadísticas antiguas. Solo la partición cargada, con incrementales. |
| T4 | Las globales se derivan de las sinopsis de cada partición sin releer toda la tabla. |
| T5 | Evita que el optimizador crea que está vacía: copia las de una partición representativa ajustando los límites de la clave. |
| T6 | `PUBLISH = FALSE`; se prueban con `OPTIMIZER_USE_PENDING_STATISTICS = TRUE` en una sesión; `PUBLISH_PENDING_STATS` o `DELETE_PENDING_STATS`. |
| T7 | Cuenta las modificaciones por tabla y las compara con `STALE_PERCENT`. Los contadores están en memoria y se vuelcan periódicamente (`FLUSH_DATABASE_MONITORING_INFO`). |
| T8 | Invalidación escalonada de los cursores (por defecto, hasta 5 horas) para evitar tormentas de análisis: cada cursor adopta el plan nuevo en momentos distintos. |
| T9 | Malas prácticas: preferencias no recomendadas, recopilaciones manuales que interfieren, bloqueos innecesarios, `ESTIMATE_PERCENT` fijo. |
| P1 | a) Estadísticas representativas y bloquearlas. b) `COPY_TABLE_STATS` antes de usarla. c) Valor fuera de rango: recopilar más a menudo, `STALE_PERCENT` menor o `SET_COLUMN_STATS`. d) Ventana insuficiente: ampliarla, `CONCURRENT` y revisar los objetos lentos. e) `GLOBAL_TEMP_TABLE_STATS = SESSION` o muestreo dinámico. f) `GATHER_FIXED_OBJECTS_STATS` con carga. |
| P2 | a) ¿Cambió el plan? (`V$SQL`, `DBA_HIST_SQLSTAT`) → ¿cambiaron las estadísticas? (`DBA_TAB_STATS_HISTORY`, `DBA_OPTSTAT_OPERATION_TASKS`) → ¿son representativas? → ¿faltan? b) Invalidación escalonada. c) Restaurar las estadísticas anteriores (o fijar el plan bueno). d) 31 días. e) Preferencias, histogramas adecuados, línea base para la sentencia. |
| P3 | a) Último paso de la carga, antes de las 06:00: `PARTNAME` y `GRANULARITY` de partición, `DEGREE` acorde, `AUTO_INVALIDATE`, tiempo registrado. b) `INCREMENTAL = TRUE`: no recalcular las globales leyendo la tabla. c) En la tabla antes del intercambio (`INCREMENTAL_LEVEL = TABLE`). d) Estadísticas en línea, sin histogramas. e) No recopilarlas; pueden bloquearse. |
| P4 | a) Pendientes y una sesión de prueba. b) `DIFF_TABLE_STATS_IN_PENDING`. c) Publicar; `RESTORE_TABLE_STATS`. d) `EXPORT/IMPORT_*_STATS` o `TRANSFER_STATS`. e) Líneas base de planes (SPM). |
| P5 | a) `DBA_OPTSTAT_OPERATIONS` y `DBA_OPTSTAT_OPERATION_TASKS`. b) Reducir la retención y `PURGE_STATS`: menos margen para restaurar. c) Solo con un motivo y pruebas; por defecto, no. d) Ventanas frente a umbral continuo; pendientes frente a no; `RESTORE` frente a no nativo; exportar/importar frente a limitado (18). |
