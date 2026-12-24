# Examen diario — Semana 37, Día 1: Oracle CBO

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 37, Día 1: *Oracle CBO*), `FUNDAMENTALS/S37D1_ORACLE_CBO.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de cálculo y diagnóstico):**
  - Unidad de coste y estadísticas del sistema.
  - Coste de un recorrido completo y de un acceso por índice.
  - Histogramas, densidad y selectividades por defecto.
  - Cardinalidad de uniones; grupos de columnas.
  - Estadísticas dinámicas, retroalimentación y directivas.
  - Parámetros heredados que distorsionan el coste.
  - Método para corregir errores de cardinalidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `EXPLAIN PLAN` → Semana 37, Día 2; `DBMS_XPLAN` → Día 3; SQL Tuning Advisor → Día 4; perfiles SQL → Día 5.
  - Actualizaciones de versión → Semana 64; particionamiento → Semana 68.
  - Arquitectura del CBO (Semana 32, Día 3), líneas base (Semana 32, Día 5) y *clustering factor* (Semana 35, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué significa, en tiempo, un coste de 500?

2. ¿Por qué el coste de un recorrido completo no depende de la selectividad ni de las filas que queden tras un `DELETE` masivo?

3. Explica los tres términos del coste de un acceso por índice. ¿Cuál suele dominar?

4. Compara los histogramas de frecuencia, *top-frequency* e híbrido.

5. ¿Cómo estima el CBO un valor que no aparece en un histograma de frecuencia? ¿Y uno fuera del rango conocido?

6. ¿Qué delata una estimación de exactamente el 1 % o el 5 % de la tabla?

7. ¿Qué corrige un grupo de columnas y qué no puede corregir?

8. Diferencia estadísticas dinámicas, retroalimentación de estadísticas y directivas de plan.

9. ¿Por qué no conviene bajar `OPTIMIZER_INDEX_COST_ADJ` para que "se usen los índices"?

---

## Sección práctica

**Ejercicio 1. Índice o recorrido completo.** Una tabla tiene 200.000 bloques bajo la HWM. Su índice tiene `BLEVEL` 2, `LEAF_BLOCKS` 40.000 y `CLUSTERING_FACTOR` 6.000.000. Usa las estadísticas del sistema por defecto e ignora la CPU.

a) Calcula `sreadtim` y `mreadtim` con bloques de 8 KB, y el coste del recorrido completo.
b) Calcula el coste por índice con selectividad 0,002. ¿Qué elige el CBO?
c) Repite con selectividad 0,01.
d) ¿A partir de qué selectividad, aproximadamente, deja de compensar el índice?
e) Con `TABLE_CACHED_BLOCKS`, el *clustering factor* baja a 300.000. Recalcula c). ¿Se ha movido alguna fila?

**Ejercicio 2. Calcular cardinalidades.** `ventas` tiene 20 millones de filas. `estado` tiene un histograma de frecuencia en el que `ABIERTO` supone el 0,5 %. `canal` tiene 4 valores y no tiene histograma. Calcula `E-Rows`:

a) `estado = 'ABIERTO'`.
b) `estado = 'ABIERTO' AND canal = 'WEB'`. En realidad hay 90.000 filas: ¿qué error hay y por qué?
c) `UPPER(cliente) = 'ANA'`, sin estadísticas de la expresión.
d) `fecha > :b`, sin valor espiado; y `fecha BETWEEN :b1 AND :b2`.
e) La unión de las filas de a) con `cliente` (400.000 filas, clave única), con 400.000 valores distintos en ambos lados y sin nulos.
f) Escribe las sentencias que corrigen b).

**Ejercicio 3. Asociar síntoma y mecanismo.** Explica qué ocurre:

a) La segunda ejecución de una sentencia usa otro plan sin que cambien las estadísticas; la nota indica *statistics feedback used*.
b) La nota indica *dynamic statistics used* en una tabla recién creada.
c) Una columna muy sesgada no tiene histograma pese a usar `SIZE AUTO`.
d) Un plan mejora al crear un índice compuesto que el plan no utiliza.
e) Las consultas sobre el día de hoy estiman cada vez menos filas según pasan los días sin recopilar estadísticas.

**Ejercicio 4. Herencia de parámetros.** Tras migrar un servidor encuentras: `optimizer_index_cost_adj = 10`, `optimizer_index_caching = 90`, `db_file_multiblock_read_count = 128`, `optimizer_mode = FIRST_ROWS` y estadísticas del sistema recopiladas hace ocho años.

a) Explica el efecto de cada uno sobre el coste.
b) ¿Qué tipo de consulta sale más perjudicada?
c) ¿Qué valores recomendarías?
d) ¿Por qué no cambiarlos todos en producción a la vez? Propón un procedimiento.
e) ¿Qué ocurrirá con el coste de los planes actuales? ¿Es comparable con el anterior?

**Ejercicio 5. Resolver un error de cardinalidad.** Una sentencia estima 40 filas en la primera tabla y obtiene 35.000; después encadena tres bucles anidados y tarda 12 minutos.

a) Enumera los pasos de diagnóstico, desde el plan hasta la causa.
b) ¿Qué columnas de las estadísticas revisarías?
c) ¿Qué aporta una traza 10053?
d) Ordena estas correcciones por preferencia: perfil SQL, grupo de columnas, `OPTIMIZER_INDEX_COST_ADJ`, indicación en el código. Justifícalo.
e) ¿Cómo demuestras que la corrección es estable?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El tiempo equivalente a 500 lecturas monobloque (unos 6 s con 12 ms), solo como estimación. |
| T2 | Lee todos los bloques hasta la HWM, que `DELETE` no baja. |
| T3 | Altura, hojas por selectividad y *clustering factor* por selectividad. El último. |
| T4 | Todos los valores con frecuencia exacta; solo los populares cuando cubren casi todo; cubetas con repeticiones del punto final para muchos distintos con sesgo. |
| T5 | La mitad de la frecuencia del menos frecuente; decrece linealmente con la distancia. |
| T6 | Selectividad por defecto: el CBO no tenía información aplicable. |
| T7 | Igualdades combinadas sobre columnas correlacionadas; no rangos ni combinaciones ausentes del histograma. |
| T8 | Muestreo durante el análisis; corrección tras la primera ejecución; registro persistente de estimaciones fallidas. |
| T9 | Abarata todos los accesos por índice sin distinguir y oculta la causa. |
| P1 | a) 12 ms y 26 ms; 200.000 / 8 × 26 / 12 ≈ 54.167. b) 2 + 80 + 12.000 = 12.082: índice. c) 2 + 400 + 60.000 = 60.402: recorrido completo. d) ≈ 0,9 %. e) 3.402: índice; no, solo cambia la medida. |
| P2 | a) 100.000. b) 25.000; ×3,6 por correlación entre estado y canal. c) 200.000. d) 1.000.000; 50.000. e) 100.000. f) `DBMS_STATS.CREATE_EXTENDED_STATS(…, '(ESTADO,CANAL)')` y recopilar con histograma en el grupo. |
| P3 | a) Las filas reales difirieron mucho y el cursor se reoptimizó. b) No había estadísticas: muestreo dinámico. c) La columna no figura en `COL_USAGE$`: aún no se ha usado en predicados. d) Su `DISTINCT_KEYS` corrige la estimación conjunta. e) Valores fuera del rango: decrecimiento lineal. |
| P4 | a) Divide por 10 el coste de los índices; supone bloques en caché; abarata recorridos completos; heurísticas antiguas; tiempos irreales. b) Informes y uniones grandes, empujados a bucles anidados. c) 100, 0, sin fijar, `ALL_ROWS` y *noworkload*. d) Cambian miles de planes: probar en copia, por sesión y con planes críticos protegidos, y desplegar por fases. e) Cambiará; no: la escala es distinta. |
| P5 | a) Plan real, operación más profunda con error, predicados y notas, estadísticas, cálculo y corrección. b) Distintos, densidad, histograma, mínimos y máximos, fecha. c) Las estimaciones y costes de las alternativas evaluadas. d) Grupo de columnas, perfil, indicación y, descartado, el parámetro global. e) `E-Rows` próximo a `A-Rows`, tiempo medido con varios valores y tras recopilar estadísticas. |
