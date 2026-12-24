# Examen diario — Semana 36, Día 5: Estadísticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 36, Día 5: *Estadísticas*), `FUNDAMENTALS/S36D5_ESTADISTICAS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y gestión):**
  - Muestreo de `ANALYZE`.
  - Estimación de valores distintos.
  - Construcción de MCV, histograma y correlación.
  - Estadísticas de arreglos y rangos (visión general).
  - Tablas particionadas y herencia.
  - Estadísticas extendidas: tipos y límites.
  - Visibilidad y seguridad; diferencia con las estadísticas acumuladas.
  - Gestión en producción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estadísticas y asesores de Oracle → Semana 37.
  - Actualizaciones de versión → Semana 64; seguridad de filas → Semana 65; particionamiento → Semana 68.
  - Uso de las estadísticas para estimar (Semana 36, Día 4) y conceptos básicos (Semana 13, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Cuántas filas muestrea `ANALYZE` y de qué depende? ¿Influye el tamaño de la tabla?

2. ¿Por qué es difícil estimar los valores distintos a partir de una muestra? ¿En qué casos es fácil?

3. ¿Qué significa un `n_distinct` negativo y qué ventaja tiene?

4. ¿Qué criterio decide si un valor entra en los MCV? ¿Es un error que la lista esté vacía?

5. ¿Qué es un histograma equiprofundo y qué valores excluye?

6. ¿Qué limitación tiene la correlación como medida global?

7. Compara `ndistinct`, `dependencies` y `mcv`. ¿Qué límite comparten?

8. Diferencia las estadísticas del planificador de las acumuladas. ¿Qué borra `pg_stat_reset()`?

9. ¿Por qué `pg_stats` puede ser un problema de confidencialidad?

---

## Sección práctica

**Ejercicio 1. Tamaño de la muestra.** Una tabla tiene 600 millones de filas.

a) ¿Cuántas filas se muestrean con el objetivo por defecto? ¿Qué porcentaje son?
b) ¿Y si una sola columna tiene objetivo 500?
c) ¿Qué costes aumentan al subir el objetivo?
d) ¿Por qué es preferible hacerlo por columna?
e) Dos `ANALYZE` seguidos dan estadísticas algo distintas. ¿Es normal? ¿Qué consecuencia puede tener?

**Ejercicio 2. Valores distintos.** En esa tabla, `cliente_id` tiene 30 millones de valores reales. En la muestra de 30.000 filas hay 20.000 distintos, de los que 15.000 aparecen una sola vez.

a) Aplica el estimador `n × d / (n − f1 + f1 × n / N)`.
b) ¿Cuántas veces se subestima el valor real?
c) ¿Cuántas filas estimará, aproximadamente, para un cliente cualquiera, si se ignoran los MCV? ¿Cuál es la media real?
d) Escribe la corrección y calcula el valor. ¿Cuándo tiene efecto?
e) ¿Por qué no basta con subir el objetivo a 1.000?

**Ejercicio 3. Valor frecuente ausente.** `codigo` tiene 20.000 valores distintos. Los 100 MCV suman el 25 % de las filas. El código `K-7` supone el 0,05 % y no está en la lista.

a) ¿Cuántas veces aparece, de media, en la muestra por defecto?
b) ¿Qué selectividad se le asigna?
c) ¿Cuál es el factor de error?
d) ¿Qué harías y cuántas apariciones esperarías con objetivo 500?
e) ¿Cómo comprobarías que ha entrado en la lista?

**Ejercicio 4. Particiones y estadísticas extendidas.** Una tabla particionada por mes recibe datos continuamente. Las consultas sobre un mes se estiman bien, pero los informes anuales y las uniones sobre toda la tabla, muy mal.

a) Explica la causa.
b) ¿Qué tarea programarías?
c) Las consultas agrupan por `tienda, region` y la estimación es 40 veces mayor que la real. ¿Qué crearías?
d) ¿Servirían esas estadísticas para mejorar la unión con `cliente`?
e) Tras actualizar a la versión 18 con `pg_upgrade`, ¿qué estadísticas hay que recopilar de nuevo?

**Ejercicio 5. Plan de gestión.** Recibes una base de 4 TB con estos problemas: una tabla de 600 millones de filas cuyos datos de hoy se estiman en 1 fila; cargas nocturnas seguidas de informes lentos; un plan crítico que cambia tras algunos análisis; `default_statistics_target = 5000` global.

a) Con el factor por defecto (0,1), ¿cuántos cambios dispara el *autoanalyze* de esa tabla? Propón otro valor y calcúlalo.
b) ¿Qué añades al final de la carga?
c) ¿Cómo estabilizas el plan crítico?
d) ¿Qué haces con el objetivo global?
e) Escribe una consulta que detecte tablas nunca analizadas o con muchos cambios desde el último análisis.
f) Un analista pide acceso a `pg_statistic`. ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | 300 × el mayor objetivo de las columnas. No. |
| T2 | Los valores raros apenas aparecen. Es fácil si todos se repiten en la muestra o si todos son distintos. |
| T3 | Fracción de las filas: escala con el crecimiento. |
| T4 | Frecuencia significativamente mayor que la del resto, hasta el objetivo. No, en distribuciones uniformes. |
| T5 | Cubetas con igual número de valores; excluye los MCV. |
| T6 | Un solo número no refleja zonas ordenadas y desordenadas. |
| T7 | Distintos por combinación (`GROUP BY`); dependencia entre columnas (igualdades); combinaciones frecuentes (igualdades, rangos, `OR`). Una sola tabla: no sirven para uniones. |
| T8 | Distribución de los datos frente a actividad. Solo las acumuladas, lo que puede retrasar el *autoanalyze*. |
| T9 | MCV e histogramas contienen valores reales. |
| P1 | a) 30.000; 0,005 %. b) 150.000 para toda la tabla. c) Lecturas, CPU, catálogo y planificación. d) Se paga solo donde hace falta. e) Sí: muestra aleatoria; un plan en el límite puede cambiar. |
| P2 | a) 600.000.000 / 15.000,75 ≈ 40.000. b) ≈ 750. c) 15.000 frente a 20. d) `ALTER TABLE … ALTER COLUMN cliente_id SET (n_distinct = -0.05)`; tras el siguiente `ANALYZE`. e) La muestra sigue siendo una fracción mínima (0,05 %). |
| P3 | a) 15. b) 0,75 / 19.900 ≈ 0,0038 %. c) ≈ 13. d) `ALTER COLUMN codigo SET STATISTICS 500` y `ANALYZE`; ≈ 75. e) Buscarlo en `most_common_vals` de `pg_stats`. |
| P4 | a) Autovacuum no analiza la tabla padre: faltan o son antiguas las estadísticas de la jerarquía. b) `ANALYZE` periódico del padre. c) `CREATE STATISTICS … (ndistinct) ON tienda, region` y `ANALYZE`. d) No. e) Las extendidas. |
| P5 | a) ≈ 60 millones; con 0,01, ≈ 6 millones (o un umbral absoluto menor). b) `ANALYZE` explícito. c) Mayor objetivo en las columnas implicadas, `n_distinct` fijo o consulta más robusta. d) Volver a un valor moderado y subirlo solo en columnas concretas. e) `pg_stat_user_tables` con `last_analyze`, `last_autoanalyze` nulos y `n_mod_since_analyze` respecto a `n_live_tup`. f) No: `pg_stats` muestra solo lo que ya puede leer. |
