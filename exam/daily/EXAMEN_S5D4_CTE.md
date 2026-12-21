# Examen diario — Semana 5, Día 4: CTE (Common Table Expressions)

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 5, Día 4: *CTE*), `FUNDAMENTALS/S5D4_CTE.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y estrategia de evaluación):**
  - Sintaxis general y reglas de alcance; CTE frente a tabla derivada, vista, vista materializada y tabla temporal.
  - Integración frente a materialización.
  - PostgreSQL: barrera de optimización hasta la v11; reglas de integración desde la v12; `MATERIALIZED`/`NOT MATERIALIZED`; `CTE Scan`; tuplestore.
  - Oracle: subquery factoring; tabla temporal de duración de cursor; hints `MATERIALIZE`/`INLINE`; `TEMP TABLE TRANSFORMATION`.
  - Diferencias de sintaxis y capacidades entre motores.
  - Coste de materializar; inserción de predicados; funciones volátiles; orden de evaluación.
  - Estructura y evaluación iterativa de una CTE recursiva, solo como vista previa.
  - CTE que modifican datos (PostgreSQL); funciones PL/SQL en `WITH` (Oracle), a nivel de identificación.
  - Estimaciones con CTE materializadas; CTE en DML; legibilidad frente a rendimiento; CTE frente a tabla temporal.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Consultas complejas, agregación y paginación → Semana 5, Día 5.
  - Funciones de ventana → Semana 6, Día 1.
  - Consultas recursivas en detalle (ciclos, `SEARCH`/`CYCLE`, `CONNECT BY`) → Semana 6, Día 3.
  - Vistas y vistas materializadas → Semana 6, Días 4 y 5.
  - PL/pgSQL y PL/SQL (funciones, volatilidad en detalle, `BULK COLLECT`) → Semanas 7, 8 y 12.
  - Estadísticas y planes en profundidad (muestreo dinámico, statistics feedback) → Semana 13; Semanas 36 y 37.
  - Parámetros de memoria → Semana 15.
  - No se pide escribir consultas.

---

## Sección teórica

1. ¿Qué es una CTE y en qué se diferencia de una vista y de una tabla temporal en cuanto a vida, índices y estadísticas? ¿Qué tres problemas resuelve?

2. Explica las reglas de alcance de las CTE. ¿Qué riesgo existe al nombrar una CTE igual que una tabla real?

3. Compara la **integración** y la **materialización** de una CTE: cuántas veces se calcula, filtros externos, índices, estadísticas y memoria. ¿Cuándo conviene cada una?

4. Explica la evolución del comportamiento de las CTE en PostgreSQL entre las versiones 11 y 12. ¿Qué condiciones debe cumplir una CTE para integrarse automáticamente? ¿Por qué puede haber regresiones o mejoras al actualizar?

5. ¿Cómo decide Oracle si materializa una CTE y cómo aparece en el plan? ¿Qué particularidad tienen los hints `MATERIALIZE` e `INLINE`?

6. ¿Por qué PostgreSQL no integra una CTE con funciones volátiles? ¿Qué consecuencia tiene no declarar correctamente la volatilidad de una función de usuario?

7. ¿Por qué un `ORDER BY` dentro de una CTE no garantiza el orden del resultado? ¿Se ejecutan las CTE en el orden en que se escriben?

8. Explica las reglas de ejecución de las CTE que modifican datos en PostgreSQL: ejecución única, misma instantánea, comunicación con `RETURNING` y orden no definido. ¿Qué alternativas existen en Oracle?

9. ¿Por qué una CTE materializada puede desviar el plan de la consulta principal? ¿Qué alternativas propone el material?

---

## Sección práctica

**Ejercicio 1. Integración o materialización.** Para cada caso, indica qué haría por defecto PostgreSQL 16, qué haría PostgreSQL 11 y qué podría hacer Oracle, y justifica el impacto en rendimiento:

a) Una CTE de pedidos pagados (millones de filas) referenciada una vez y filtrada por `cliente_id = 4711`, con índice sobre `cliente_id`.
b) Una CTE que agrega pedidos por cliente, referenciada dos veces (en el `FROM` y en una subconsulta con `AVG`).
c) Una CTE con `random()` filtrada con `r < 0.01`.
d) Una CTE referenciada una vez que llama a una función de usuario declarada `VOLATILE` por omisión, aunque en realidad es inmutable.

**Ejercicio 2. Forzar la estrategia.** Analiza cada decisión:

a) Añadir `NOT MATERIALIZED` a la CTE del caso 1b). ¿Qué ocurre con el trabajo sobre `pedido`?
b) Añadir `MATERIALIZED` a la CTE del caso 1a). ¿Qué se pierde?
c) Un equipo usaba CTE en PostgreSQL 10 como barrera de optimización para controlar el plan. ¿Qué riesgo aparece al migrar a PostgreSQL 15 y cómo lo preservarían?
d) En Oracle, un desarrollador usa `/*+ MATERIALIZE */` en producción. ¿Qué debe documentarse?

**Ejercicio 3. Leer planes conceptualmente.** Explica qué indican estos elementos:

a) `CTE resumen` y dos nodos `CTE Scan on resumen` en PostgreSQL.
b) `TEMP TABLE TRANSFORMATION`, `LOAD AS SELECT (CURSOR DURATION MEMORY) SYS_TEMP_...` y `TABLE ACCESS FULL SYS_TEMP_...` en Oracle.
c) Una CTE de PostgreSQL que no aparece en el plan.
d) Archivos temporales generados durante la lectura de una CTE materializada en PostgreSQL.

**Ejercicio 4. CTE que modifican datos.** Considera en PostgreSQL:

```sql
WITH movidos AS (
  DELETE FROM pedido WHERE fecha < DATE '2020-01-01' RETURNING *
)
INSERT INTO pedido_historico SELECT * FROM movidos;
```

a) Explica por qué la operación es atómica.
b) Si la consulta principal fuera un `SELECT count(*)` que no lee `movidos`, ¿se ejecutaría el `DELETE`?
c) Si otra CTE de la misma sentencia hiciera `SELECT` sobre `pedido`, ¿vería las filas borradas?
d) ¿Qué ocurriría si dos CTE modificaran la misma fila?
e) Describe cómo resolverías el mismo archivado en Oracle.

**Ejercicio 5. Elegir la construcción adecuada.** Indica la construcción recomendada (CTE, tabla derivada, vista, vista materializada o tabla temporal) y justifícala:

a) Un informe de una sola sentencia con cinco pasos encadenados de transformación.
b) Un proceso ETL con tres sentencias que reutilizan un resultado intermedio de 20 millones de filas y necesita índices.
c) Una lógica de cálculo de márgenes reutilizada por muchas consultas y usuarios.
d) Una función de PostgreSQL que crea y borra una tabla temporal en cada llamada, miles de veces por hora.
e) Un resumen costoso consultado cientos de veces al día.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Consulta con nombre que vive una sentencia, sin diccionario ni espacio permanente. La vista es permanente sin datos propios; la tabla temporal vive la sesión y admite índices y estadísticas. Resuelve legibilidad, reutilización y recursión. |
| T2 | Visible para la consulta principal y para las CTE posteriores, no para las anteriores (salvo recursión). Una CTE homónima oculta la tabla real. |
| T3 | Integrada: calculada por referencia, recibe predicados y usa índices. Materializada: una vez, sin índices ni estadísticas propias, con coste de memoria o temporal. La integrada conviene con una referencia o filtros selectivos; la materializada, con varias referencias costosas. |
| T4 | Hasta la 11 era una barrera (siempre se materializaba). Desde la 12 se integra si no es recursiva, no tiene volátiles ni DML y se referencia una vez. El mismo código cambia de plan con la versión. |
| T5 | Una referencia: vista en línea. Varias: puede materializar en una tabla temporal de duración de cursor según costo. En el plan: `TEMP TABLE TRANSFORMATION`. Los hints no están documentados oficialmente. |
| T6 | Integrar cambiaría cuántas veces se evalúa la función. Una función mal declarada (`VOLATILE` por omisión) impide integrar y otras optimizaciones. |
| T7 | Solo el `ORDER BY` principal determina el orden. Las CTE se calculan cuando se necesitan, salvo las de DML en PG. |
| T8 | Se ejecutan siempre una vez, con la misma instantánea (no ven los cambios entre partes), se comunican solo con `RETURNING`, el orden no está definido y no deben modificar la misma fila. Oracle: varias sentencias en una transacción, `MERGE`, `INSERT ALL` o PL/SQL `RETURNING BULK COLLECT`. |
| T9 | Estima sin estadísticas propias y el error se propaga. Integrarla o usar una tabla temporal con estadísticas. Oracle mitiga con dynamic sampling; PG 17 con estadísticas de columna. |
| P1 | a) PG16 integra y usa el índice; PG11 materializa todo y escanea sin índice; Oracle integra. b) PG16 materializa una vez (dos `CTE Scan`); Oracle decide por costo. c) Materializa (volátil): un valor por fila. d) No se integra por la volatilidad declarada: declarar `IMMUTABLE`/`STABLE`. |
| P2 | a) El agregado se calcula dos veces sobre `pedido`. b) Se pierde la inserción del filtro y el uso del índice. c) Ahora se integran y el plan cambia: usar `MATERIALIZED` explícito. d) Que es un hint no documentado oficialmente. |
| P3 | a) Materializada y leída dos veces. b) Materializada en una tabla temporal interna, intentando mantenerla en memoria, leída con recorrido completo sin índices. c) Integrada o no referenciada. d) El tuplestore superó `work_mem`. |
| P4 | a) Una sola sentencia y una instantánea: se mueve todo o nada. b) Sí: las CTE de DML se ejecutan siempre. c) No: misma instantánea. d) Resultado impredecible. e) `INSERT` + `DELETE` en una transacción, o PL/SQL. |
| P5 | a) CTE. b) Tabla temporal. c) Vista. d) CTE o reutilizar: evitar hinchar los catálogos. e) Vista materializada. |
