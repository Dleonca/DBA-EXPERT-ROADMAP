# Examen diario — Semana 37, Día 2: Explain Plan

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 37, Día 2: *Explain Plan*), `FUNDAMENTALS/S37D2_EXPLAIN_PLAN.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de uso crítico):**
  - Sintaxis y comportamiento de `EXPLAIN PLAN`.
  - `PLAN_TABLE`: implementación y columnas principales; `OTHER_XML`.
  - Causas de diferencia entre el plan explicado y el real.
  - Usos legítimos, incluida la estimación de índices.
  - AUTOTRACE y herramientas cliente.
  - Fuentes de planes reales.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Funciones y formatos de `DBMS_XPLAN` → Semana 37, Día 3.
  - SQL Tuning Advisor → Día 4; perfiles SQL → Día 5.
  - Particionamiento → Semana 68.
  - Coste y cardinalidad (Semana 37, Día 1) y espionaje de variables (Semana 32, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué hace exactamente `EXPLAIN PLAN` y qué no hace?

2. ¿Qué es `PLAN_TABLE` en versiones actuales? ¿Por qué otra sesión no ve tus planes?

3. ¿Para qué sirven `STATEMENT_ID` e `INTO`?

4. ¿Cómo se reconstruye el árbol de operaciones a partir de las columnas de la tabla?

5. ¿Qué contiene `OTHER_XML` y qué falta en él frente a `V$SQL_PLAN`?

6. ¿Cómo trata `EXPLAIN PLAN` las variables de enlace? Cita sus dos consecuencias.

7. ¿Por qué las características adaptativas reducen la fiabilidad del plan explicado?

8. ¿De dónde obtiene AUTOTRACE el plan y de dónde las estadísticas?

9. Menciona tres situaciones en las que `EXPLAIN PLAN` es la herramienta adecuada.

---

## Sección práctica

**Ejercicio 1. Hipótesis y realidad.** La aplicación ejecuta `SELECT * FROM envios WHERE situacion = :b1`. `ENTREGADO` supone el 94 % de las filas y hay histograma de frecuencia. `EXPLAIN PLAN` muestra `INDEX RANGE SCAN`; los usuarios se quejan de lentitud.

a) ¿Por qué el plan explicado usa el índice?
b) ¿Qué plan es probable en el cursor real si se optimizó con `ENTREGADO`?
c) ¿Dónde lo comprobarías?
d) ¿Obtendrías el plan real explicando la sentencia con el literal `'ENTREGADO'`? ¿Qué demuestra y qué no?
e) ¿Qué riesgo hay si el cursor se optimizó con un valor raro y se ejecuta con `ENTREGADO`?

**Ejercicio 2. Tipos de datos.** `codigo` es `VARCHAR2` y tiene un índice. La aplicación envía un `NUMBER`.

a) ¿Qué mostrará `EXPLAIN PLAN` para `codigo = :b1`?
b) ¿Qué ocurre en la ejecución real?
c) ¿Por qué es un caso especialmente engañoso?
d) ¿Y si la columna es `NUMBER` y la variable, texto? ¿Se pierde el índice?
e) Propón dos correcciones y di cuál prefieres.

**Ejercicio 3. Elegir la fuente.** Indica de dónde obtendrías el plan en cada caso y por qué:

a) Una sentencia que se está ejecutando ahora y lleva 20 minutos.
b) Una sentencia que fue lenta el martes y ya no está en memoria.
c) Un `DELETE` masivo que aún no se ha ejecutado en producción.
d) Una consulta nueva antes de desplegarla.
e) Una sentencia en la caché con tres cursores hijos.
f) ¿Cuáles de estas fuentes exigen licencia adicional?

**Ejercicio 4. AUTOTRACE en producción.** Un desarrollador quiere "ver solo el plan" de un `UPDATE` de 3 millones de filas y ejecuta `SET AUTOTRACE TRACEONLY EXPLAIN` seguido de la sentencia.

a) ¿Qué ocurrirá?
b) ¿Qué habría pasado con un `SELECT`?
c) ¿Qué debe hacer de inmediato?
d) Escribe la forma segura de obtener el plan previsto.
e) En otra consulta, AUTOTRACE muestra un plan por índice, pero `consistent gets` equivale a toda la tabla. Explica la contradicción.

**Ejercicio 5. Preparar un índice.** Se quiere crear un índice sobre una tabla de 900 millones de filas.

a) Escribe cómo obtener su tamaño estimado sin crearlo.
b) ¿Dónde aparece el dato y de qué depende su precisión?
c) ¿Qué otra información útil da el plan de esa sentencia?
d) ¿Demuestra esto que las consultas usarán el índice?
e) Redacta tres reglas para el equipo sobre cuándo se acepta `EXPLAIN PLAN` como evidencia en una revisión.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Analiza y optimiza con el entorno actual y escribe el plan; no ejecuta la sentencia. |
| T2 | Sinónimo de una tabla temporal global de `SYS`: cada sesión ve sus filas. |
| T3 | Distinguir planes y guardarlos en otra tabla, por ejemplo permanente. |
| T4 | Con `ID`, `PARENT_ID`, `DEPTH` y `POSITION`. |
| T5 | *Hash* del plan, *outline*, uso de indicaciones, notas. Faltan los valores espiados. |
| T6 | No espía valores: estimaciones por defecto o medias. Las trata como `VARCHAR2`: conversiones aparentes o ausentes. |
| T7 | Muestra el plan por defecto; el real puede cambiar en ejecución o reoptimizarse. |
| T8 | Plan de `EXPLAIN PLAN`; estadísticas reales de la sesión. |
| T9 | Sentencias nuevas, DDL y tamaño de índices, sentencias que no se pueden ejecutar, comparación de alternativas. |
| P1 | a) Sin valor espiado supone un valor no popular. b) Recorrido completo. c) `V$SQL_PLAN` del cursor hijo, con los valores espiados. d) Muestra el plan para ese valor, no el del cursor que usa la aplicación. e) Acceso por índice al 94 % de las filas: muy lento. |
| P2 | a) Recorrido del índice. b) `TO_NUMBER(codigo) = :b1`: el índice no se usa. c) El plan previsto parece correcto. d) No: la conversión se aplica a la variable. e) Enviar el tipo correcto (preferida) o convertir la variable con `TO_CHAR`; un índice de función como último recurso. |
| P3 | a) SQL Monitor o `V$SQL_PLAN`. b) `DBA_HIST_SQL_PLAN`. c) y d) `EXPLAIN PLAN`. e) `V$SQL_PLAN`, comprobando cada hijo. f) AWR (Diagnostics Pack) y SQL Monitor (Tuning Pack). |
| P4 | a) El `UPDATE` se ejecuta. b) Solo se explicaría. c) Interrumpirlo o hacer `ROLLBACK`, sin salir ni confirmar: una salida normal de SQL*Plus confirma por defecto. d) `EXPLAIN PLAN FOR UPDATE …` y consultar la tabla de planes. e) El plan es el explicado, no el ejecutado. |
| P5 | a) `EXPLAIN PLAN FOR CREATE INDEX …` y mostrar el plan. b) En la sección `Note`; de las estadísticas de la tabla. c) Lectura de la tabla, ordenación y espacio temporal estimado. d) No. e) Aceptable para sentencias nuevas, DDL y literales; si la sentencia ya se ejecutó, plan real; con variables e histogramas, siempre plan real con valores representativos. |
