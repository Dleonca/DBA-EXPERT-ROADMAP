# Examen diario — Semana 13, Día 2: Estadísticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 13, Día 2: *Estadísticas*), `FUNDAMENTALS/S13D2_ESTADISTICAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de funcionamiento y operación):**
  - Selectividad, cardinalidad y propagación de errores de estimación.
  - Qué describen las estadísticas (tabla, columna, índice, grupos de columnas, sistema).
  - Valores frecuentes e histogramas en cada motor; supuestos del optimizador (independencia, uniformidad, contención, valores por defecto).
  - Muestreo (`300 × statistics_target`, `AUTO_SAMPLE_SIZE` con NDV aproximado).
  - PostgreSQL: `pg_class`, `pg_stats`, `ANALYZE`, *autoanalyze*, `SET STATISTICS`, `n_distinct`, `--analyze-in-stages`, funciones de restauración (18), casos que autovacuum no cubre, `CREATE STATISTICS`.
  - Oracle: vistas de estadísticas, *clustering factor*, `DBMS_STATS` (preferencias, bloqueo, extendidas, uso de columnas, restauración, exportación), tarea automática, `STALE_PERCENT`, estadísticas en línea, incrementales, estadísticas dinámicas y mecanismos adaptativos.
  - Estimación de una igualdad en cada motor; claves crecientes; columnas correlacionadas; efecto de recopilar sobre los planes en uso.
  - Estrategia en producción; diagnóstico; objetivo de muestreo; estadísticas fijas y bloqueadas; comparación de motores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lectura detallada de planes → Semana 13, Día 3.
  - Configuración de autovacuum y VACUUM → Semanas 17 y 24.
  - Ventanas de mantenimiento y Scheduler → Semanas 23 y 25.
  - Internals del planificador de PostgreSQL → Semanas 27 a 30; CBO de Oracle por dentro → Semana 32.
  - Hints, SQL Plan Management y estabilidad de planes → Semanas 36 y 37.
  - Particionamiento → Semana 68.

---

## Sección teórica

1. Define selectividad y cardinalidad. ¿Por qué un error de estimación en el primer paso de un plan con varias uniones puede producir un plan desastroso?

2. ¿Qué información describen las estadísticas de tabla, de columna y de índice, y para qué estimación sirve cada una?

3. Explica por qué el supuesto de uniformidad falla con datos sesgados y qué estructuras usa cada motor para representar la distribución.

4. Explica el supuesto de independencia y su consecuencia con columnas correlacionadas. ¿Qué mecanismo corrige el problema en cada motor?

5. Compara el muestreo de `ANALYZE` en PostgreSQL y de `AUTO_SAMPLE_SIZE` en Oracle. ¿Cuál es el punto débil del muestreo en PostgreSQL y cómo se corrige?

6. ¿Cuándo lanza autovacuum un `ANALYZE`? Enumera los casos que no cubre y la acción en cada uno.

7. Explica el *clustering factor* de un índice en Oracle y la información equivalente en PostgreSQL.

8. Explica el problema de las claves crecientes y cómo se comporta cada motor con un valor más allá del máximo registrado.

9. ¿Qué ocurre con los planes en uso al recopilar estadísticas en cada motor? ¿Por qué una regresión puede aparecer horas después de la recopilación?

---

## Sección práctica

**Ejercicio 1. Estimaciones.** En PostgreSQL, la columna `estado` de una tabla de 1.000.000 de filas tiene `null_frac = 0`, `n_distinct = 6` y `most_common_vals = {CERRADO, ANULADO}` con `most_common_freqs = {0.90, 0.06}`.

a) Estima las filas para `estado = 'CERRADO'`.
b) Estima las filas para `estado = 'PENDIENTE'`, que no está en la lista, aplicando la fórmula del material.
c) En Oracle, sin histograma y con `NUM_DISTINCT = 6`, ¿cuál sería la estimación para `'CERRADO'`? ¿Qué consecuencia tendría en el plan?
d) ¿Qué opción de `METHOD_OPT` generaría el histograma adecuado y en qué condiciones?
e) Una consulta con un parámetro de plan genérico, ¿cómo se estima?

**Ejercicio 2. Correlación.** Una tabla `cliente` tiene 1.000.000 de filas; `ciudad = 'Medellín'` selecciona el 5 % y `pais = 'CO'` el 60 %; todos los de Medellín son de CO.

a) Calcula la estimación con independencia y la realidad.
b) ¿Qué tipo de estadística extendida crearías en PostgreSQL y qué corrige cada tipo (`ndistinct`, `dependencies`, `mcv`)?
c) ¿Cómo lo resolverías en Oracle y cómo decidirías qué grupos crear?
d) ¿Qué mecanismo de Oracle registra persistentemente estimaciones erróneas?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) Las consultas de "pedidos de hoy" estiman 1 fila y hacen bucles anidados sobre 250.000 filas.
b) Un proceso por lotes carga una tabla intermedia y la consulta enseguida con un plan malo.
c) Una cola de trabajo está vacía en la recopilación nocturna y tiene millones de filas durante el día.
d) Tras una restauración en PostgreSQL, todas las consultas van mal durante horas.
e) El plan de una consulta cambió tras la ventana de mantenimiento y es peor.
f) Una consulta sobre una tabla particionada en PostgreSQL estima mal aunque todas las particiones están analizadas.

**Ejercicio 4. Estrategia de producción.** Define la estrategia para cada caso en ambos motores:

a) Tablas grandes de crecimiento continuo.
b) Columnas sesgadas usadas en predicados.
c) Tablas particionadas con cargas diarias.
d) Probar nuevas estadísticas antes de publicarlas y volver atrás si empeoran.
e) Reproducir los planes de producción en un entorno de pruebas.
f) ¿Por qué no conviene subir mucho el objetivo global de estadísticas?

**Ejercicio 5. Comparación y mecanismos adaptativos.** Analiza:

a) Compara la recopilación automática en ambos motores (disparador y momento).
b) Explica las estadísticas dinámicas, la retroalimentación de estadísticas y los planes adaptativos de Oracle.
c) ¿Tiene PostgreSQL mecanismos equivalentes? ¿De qué depende su estimación?
d) ¿Por qué Oracle necesita estadísticas del diccionario y de objetos fijos?
e) ¿Qué riesgos tienen las estadísticas bloqueadas y cómo se mitigan?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Selectividad = fracción; cardinalidad = filas × selectividad. Los errores se multiplican en las uniones: bucles anidados en lugar de hash, orden equivocado. |
| T2 | Tabla: filas, páginas y longitud (coste del recorrido). Columna: NDV, nulos, mín/máx, MCV, histograma (selectividad). Índice: altura, hojas, claves, clustering (coste del índice). |
| T3 | Con uniformidad, cada valor recibe 1/NDV; con sesgo eso se equivoca mucho. PG: MCV + histogram_bounds de igual altura. Oracle: frecuencia, frecuencia superior e híbrido. |
| T4 | sel(A AND B) = sel(A)×sel(B): subestimación. PG: `CREATE STATISTICS`; Oracle: grupos de columnas (`CREATE_EXTENDED_STATS`). |
| T5 | PG: muestra fija de 300×target filas. Oracle: recorrido completo con NDV aproximado. PG subestima el NDV con distribuciones irregulares: `SET STATISTICS` o `n_distinct`. |
| T6 | Umbral 50 + 0,1 × filas modificadas. No cubre: tabla particionada padre (ANALYZE del padre), temporales (ANALYZE explícito), carga y consulta en el mismo proceso (ANALYZE tras cargar), tablas enormes (scale factor por tabla). |
| T7 | Cambios de bloque al recorrer el índice: cerca del nº de bloques = bien ordenado; cerca del nº de filas = disperso. PG: `correlation` en `pg_stats`. |
| T8 | Las filas nuevas superan el máximo registrado. Oracle reduce la selectividad linealmente fuera del rango (≈1 fila); PG consulta el mín/máx real en el índice si existe. |
| T9 | PG invalida los planes en caché y replanifica. Oracle con AUTO_INVALIDATE invalida de forma escalonada (horas), así que los planes cambian gradualmente. |
| P1 | a) 900.000. b) (1−0−0,96)/(6−2) = 0,01 → 10.000. c) 1/6 ≈ 166.667: subestima mucho y puede elegir índice o bucles. d) `FOR ALL COLUMNS SIZE AUTO`: columna sesgada y usada en predicados. e) Estimación media basada en n_distinct. |
| P2 | a) 30.000 frente a 50.000. b) `dependencies` o `mcv` sobre (ciudad, pais); ndistinct para GROUP BY, dependencies para dependencias funcionales, mcv para combinaciones sesgadas. c) Grupo de columnas guiado por `REPORT_COL_USAGE`/directivas. d) Directivas de plan SQL. |
| P3 | a) Clave creciente: recopilar más a menudo; Oracle: dinámicas, `SET_COLUMN_STATS`/`COPY_TABLE_STATS`. b) Autovacuum no llegó: ANALYZE explícito. c) Estadísticas representativas fijas y bloqueadas (o muestreo dinámico). d) Sin estadísticas: `vacuumdb --analyze-in-stages` (o conservarlas en la 18). e) Nuevas estadísticas: `RESTORE_TABLE_STATS`. f) El padre no está analizado: ANALYZE del padre. |
| P4 | a) scale factor por tabla / STALE_PERCENT y tras las cargas. b) SET STATISTICS por columna / SIZE AUTO. c) ANALYZE del padre / incrementales. d) Oracle: pendientes con `OPTIMIZER_USE_PENDING_STATISTICS` y restore; PG no lo tiene (18: exportar y restaurar). e) Exportar e importar estadísticas. f) ANALYZE más lento, catálogo mayor, planificación más cara: mejor ajustar por columna. |
| P5 | a) PG: autovacuum por umbral; Oracle: tarea en las ventanas por porcentaje obsoleto. b) Muestreo en el análisis; reoptimización con las cifras reales; cambio de método de unión en ejecución. c) No: solo estadísticas y reglas. d) Para que las consultas al diccionario y a V$ tengan buenos planes. e) Olvidarlas y que dejen de representar los datos: documentar y revisar. |
