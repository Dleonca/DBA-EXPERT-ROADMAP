# Examen diario — Semana 37, Día 4: SQL Tuning Advisor

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 37, Día 4: *SQL Tuning Advisor*), `FUNDAMENTALS/S37D4_SQL_TUNING_ADVISOR.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de uso crítico):**
  - Modo normal y modo de ajuste del optimizador.
  - Análisis que realiza el asesor y recomendaciones típicas.
  - Ámbito, límite de tiempo y ejecución de prueba.
  - Orígenes de las sentencias y conjuntos de ajuste SQL.
  - Ciclo de una tarea con `DBMS_SQLTUNE` y vistas.
  - Tarea automática de ajuste.
  - Licencias e interpretación con criterio.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Contenido y gobierno de los perfiles SQL → Semana 37, Día 5.
  - Pruebas de carga → Semana 38; Data Pump → Semana 64.
  - Coste (Semana 37, Día 1), `DBMS_XPLAN` (Día 3), líneas base (Semana 32, Día 5) y diseño de índices (Semana 35, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Qué puede hacer el optimizador en modo de ajuste que no puede hacer en modo normal? ¿Por qué?

2. Enumera los análisis del asesor y la recomendación típica de cada uno.

3. ¿Qué diferencia hay entre el ámbito `LIMITED` y `COMPREHENSIVE`?

4. ¿Qué aporta la ejecución de prueba y cómo trata las sentencias DML?

5. ¿Qué es un conjunto de ajuste SQL y qué guarda que no guarda el simple texto?

6. ¿Cambia algo en la base al ejecutar una tarea de ajuste?

7. ¿Cómo elige sentencias la tarea automática y qué hace por defecto con los perfiles que encuentra?

8. ¿Por qué el asesor no aplica las reescrituras que recomienda?

9. ¿Qué licencias exige y qué parámetro controla el acceso?

---

## Sección práctica

**Ejercicio 1. Crear y ejecutar una tarea.** Debes analizar la sentencia `7abc9x2k1m3np`, presente en la caché, con un máximo de 10 minutos.

a) Escribe el bloque que crea y ejecuta la tarea.
b) Escribe cómo obtener el informe y el script de acciones.
c) ¿Dónde consultas el estado y el progreso?
d) ¿Qué cambia si la sentencia solo está en AWR?
e) La tarea termina por límite de tiempo sin recomendaciones. ¿Qué concluyes y qué haces?

**Ejercicio 2. Decidir sobre un índice.** El asesor recomienda un índice con beneficio del 96 %. La sentencia se ejecuta 6 veces al día y tarda 42 s; con el índice tardaría 2 s. La tabla recibe 2.000 inserciones por segundo durante todo el día y cada índice añade 0,03 ms por inserción.

a) Calcula el tiempo ahorrado al día.
b) Calcula el coste añadido al día en inserciones.
c) ¿Lo crearías?
d) ¿Qué información no tuvo en cuenta el asesor? ¿Qué herramienta considera la carga completa?
e) Propón dos alternativas para la sentencia.

**Ejercicio 3. Valorar recomendaciones.** Indica qué comprobarías antes de aplicar cada una:

a) "Recopilar estadísticas de `PEDIDOS`", recomendación que reaparece todas las semanas.
b) "Sustituir `UNION` por `UNION ALL`."
c) "Aceptar un perfil SQL con beneficio estimado del 78 %", sin ejecución de prueba.
d) "Usar ejecución paralela con grado 16" en una consulta que ejecutan 200 usuarios.
e) "Crear una línea base con un plan histórico mejor."
f) "Reescribir `NOT IN` como `NOT EXISTS`."

**Ejercicio 4. Conjuntos de ajuste.** Se quiere analizar la carga del cierre mensual (tres horas, unas 1.500 sentencias).

a) ¿Cómo la capturarías si muchas sentencias salen pronto de la caché?
b) ¿Qué filtros aplicarías?
c) ¿Lanzarías el asesor sobre las 1.500? Justifícalo.
d) ¿Qué otros usos tiene el mismo conjunto?
e) ¿Cómo lo llevarías a una base de pruebas?

**Ejercicio 5. Tarea automática y gobierno.** En una base con Tuning Pack nadie ha revisado nunca `SYS_AUTO_SQL_TUNING_TASK`. Un gerente propone activar la aceptación automática de perfiles.

a) ¿Cuándo se ejecuta y cómo verías su informe?
b) ¿Qué condición de beneficio exige la aceptación automática?
c) Da un argumento a favor y dos en contra.
d) Propón un proceso semanal de revisión.
e) En otra base no hay licencia. ¿Qué debes comprobar y configurar? ¿Qué alternativas quedan?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Verificar estimaciones con muestreo y ejecuciones parciales, porque dispone de minutos y no de fracciones de segundo. |
| T2 | Estadísticas (recopilar), perfilado (perfil), acceso (índice), estructura (reescribir), planes alternativos (línea base), paralelismo. |
| T3 | Sin perfilado, rápido; todos los análisis. |
| T4 | Mide el beneficio real de ambos planes; en DML solo ejecuta la parte de consulta. |
| T5 | Texto con valores de enlace, entorno, estadísticas de ejecución y planes. |
| T6 | No hasta aceptar una recomendación; sí consume recursos. |
| T7 | Las de mayor impacto en AWR; las prueba y las deja como recomendación. |
| T8 | La equivalencia depende de los datos y del significado, que debe confirmar una persona. |
| T9 | Tuning Pack y Diagnostics Pack; `CONTROL_MANAGEMENT_PACK_ACCESS`. |
| P1 | a) `CREATE_TUNING_TASK(sql_id => …, scope => 'COMPREHENSIVE', time_limit => 600, task_name => …)` y `EXECUTE_TUNING_TASK`. b) `REPORT_TUNING_TASK` y `SCRIPT_TUNING_TASK`. c) `DBA_ADVISOR_LOG` y `V$ADVISOR_PROGRESS`. d) Indicar el rango de instantáneas. e) No demuestra que no haya mejora: ampliar el límite o analizar a mano. |
| P2 | a) 240 s. b) 172,8 millones × 0,03 ms ≈ 5.184 s. c) No. d) Escrituras y demás sentencias; SQL Access Advisor. e) Perfil, reescritura, réplica o resumen precalculado. |
| P3 | a) Por qué se degradan: ajustar la estrategia o las preferencias. b) Que no haya duplicados o no importen. c) Medirlo con ejecución de prueba o en una categoría aislada. d) Recursos: con esa concurrencia es inviable. e) Por qué se perdió el plan y si sigue siendo válido con los datos actuales. f) Tratamiento de los nulos: los resultados pueden cambiar. |
| P4 | a) Captura incremental de la caché durante el cierre. b) Esquema, tiempo total y número de ejecuciones; excluir recursivas. c) No: las que concentran la mayor parte del tiempo. d) SQL Access Advisor, SQL Performance Analyzer y carga de líneas base. e) Tabla de transporte, empaquetar, mover y desempaquetar. |
| P5 | a) En las ventanas de mantenimiento; `REPORT_AUTO_TUNING_TASK`. b) Beneficio verificado de al menos 3 veces. c) A favor: corrección sin intervención. En contra: cambios no gobernados y factores que envejecen ocultando la causa. d) Informe, decisión razonada, prueba, registro y revisión posterior. e) `CONTROL_MANAGEMENT_PACK_ACCESS = NONE` y registro de uso de características; análisis manual del plan, estadísticas y líneas base según edición. |
