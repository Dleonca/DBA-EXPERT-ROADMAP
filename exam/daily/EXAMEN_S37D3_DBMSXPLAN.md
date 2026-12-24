# Examen diario — Semana 37, Día 3: DBMS_XPLAN

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 37, Día 3: *DBMS_XPLAN*), `FUNDAMENTALS/S37D3_DBMS_XPLAN.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de análisis profesional):**
  - Funciones del paquete y su fuente de datos.
  - Formatos y modificadores.
  - Obtención de estadísticas de ejecución por operación.
  - Secciones de la salida y qué responden.
  - Columnas de ejecución: filas, tiempo, lecturas y memoria.
  - Privilegios y errores habituales.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SQL Tuning Advisor y conjuntos de ajuste → Semana 37, Día 4; perfiles SQL → Día 5.
  - Pruebas de carga → Semana 38; particionamiento → Semana 68.
  - `EXPLAIN PLAN` (Semana 37, Día 2), cursores hijos (Semana 32, Día 4) y PGA (Semana 31, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre `DISPLAY`, `DISPLAY_CURSOR` y `DISPLAY_WORKLOAD_REPOSITORY`?

2. ¿Qué muestra `DISPLAY_CURSOR` sin argumentos? ¿Por qué a veces muestra una sentencia inesperada?

3. ¿Qué diferencia hay entre `ALLSTATS` y `ALLSTATS LAST`?

4. ¿Cómo se obtienen `A-Rows` y `A-Time`? ¿Qué coste tiene?

5. ¿Por qué hay que comparar `E-Rows × Starts` con `A-Rows`?

6. ¿Qué diferencia hay entre un predicado `access` y uno `filter`?

7. ¿Qué indican los valores `(0)`, `(1)` y `(5)` junto a `Used-Mem`?

8. ¿Para qué sirven `+OUTLINE`, `+PEEKED_BINDS` y `+ALIAS`?

9. ¿Qué información puede aparecer en `Note` que cambie tu interpretación del plan?

---

## Sección práctica

**Ejercicio 1. Interpretar una salida.**

```text
------------------------------------------------------------------------------------------------------------
| Id | Operation                    | Name             | Starts | E-Rows | A-Rows |   A-Time    | Buffers | Reads |
------------------------------------------------------------------------------------------------------------
|  0 | SELECT STATEMENT             |                  |      1 |        |    120 | 00:05:05.40 |   950K  |  610K |
|  1 |  HASH GROUP BY               |                  |      1 |     12 |    120 | 00:05:05.40 |   950K  |  610K |
|  2 |   NESTED LOOPS               |                  |      1 |     60 |   240K | 00:05:05.20 |   950K  |  610K |
|* 3 |    TABLE ACCESS FULL         | TIENDAS          |      1 |      2 |    400 | 00:00:00.02 |   300   |     0 |
|* 4 |    TABLE ACCESS BY INDEX ROWID| VENTAS          |    400 |     30 |   240K | 00:05:05.00 |   949K  |  610K |
|* 5 |     INDEX RANGE SCAN         | VENTAS_TIENDA_IX |    400 |   5000 |  2000K | 00:00:01.10 |     6K  |    2K |
------------------------------------------------------------------------------------------------------------
Peeked Binds: 1 - :ZONA: 'ISLAS'    2 - :DESDE: 2026-12-01
Predicate Information:
   3 - filter("T"."ZONA"=:ZONA)
   4 - filter("V"."FECHA">=:DESDE)
   5 - access("V"."TIENDA_ID"="T"."ID")
```

a) ¿En qué operación nace el error de cardinalidad y de cuánto es?
b) ¿Es errónea la estimación de la operación 5? Demuéstralo.
c) Calcula el tiempo y las lecturas propias de la operación 4.
d) ¿Cuántas filas se leen de la tabla para descartarlas? ¿Qué porcentaje?
e) ¿Qué sugieren los valores espiados?
f) Propón un índice y explica qué línea del plan mejora.

**Ejercicio 2. Elegir la llamada.** Escribe la llamada adecuada:

a) Plan de la última sentencia de la sesión con filas reales y memoria, solo de la última ejecución.
b) Todos los cursores hijos de un `SQL_ID`, con valores espiados.
c) Todos los planes históricos de un `SQL_ID` guardados en AWR.
d) Plan adaptativo con todas sus líneas.
e) Las indicaciones que reproducirían un plan.
f) ¿Qué función compara dos planes desde la versión 19c?

**Ejercicio 3. Resolver problemas de uso.** Explica la causa y la solución:

a) Aparece `Warning: basic plan statistics not available`.
b) Se muestra el plan de `BEGIN DBMS_OUTPUT.GET_LINES(…)`.
c) `A-Rows` es 400 veces mayor de lo esperado y `Starts` vale 812.000 en la operación raíz.
d) `cannot fetch plan for SQL_ID …, CHILD_NUMBER 0`.
e) En una consulta paralela de 2 minutos, `A-Time` indica 40 minutos.
f) Un usuario de desarrollo obtiene un error de privilegios al usar `DISPLAY_CURSOR`.

**Ejercicio 4. Memoria y temporales.** Una operación `HASH JOIN` muestra `OMem 420M`, `1Mem 28M`, `Used-Mem 31M (1)` y `Used-Tmp 440M`.

a) Interpreta cada valor.
b) ¿Es óptima la ejecución? ¿Qué coste adicional paga?
c) ¿Qué revisarías antes de aumentar la PGA?
d) ¿Qué significaría `(9)` en lugar de `(1)`?
e) ¿Por qué `E-Rows` del lado de construcción es relevante aquí?

**Ejercicio 5. Leer predicados y notas.** Interpreta cada fragmento y di qué harías:

a) `filter(TO_NUMBER("CODIGO")=:B1)` con recorrido completo.
b) `access("TIENDA"=:1 AND "FECHA">=:2)` y `filter("CANAL"=:3)` en la misma operación de índice.
c) `Hint Report: U - Unused` sobre `INDEX(v ventas_ix)`.
d) `Note: SQL plan baseline "…" used for this statement`, tras crear un índice que no se usa.
e) `Note: statistics feedback used for this statement`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Plan explicado, plan real en memoria y planes históricos de AWR. |
| T2 | La última sentencia de la sesión; con `SERVEROUTPUT ON`, es la llamada a `DBMS_OUTPUT`. |
| T3 | Acumulado de todas las ejecuciones frente a la última. |
| T4 | `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL = ALL`; medición por fila, cara con muchas filas. |
| T5 | La estimación es por ejecución y las filas reales, totales. |
| T6 | Acota lo que se lee; descarta después de leer. |
| T7 | Óptima en memoria, una pasada y varias pasadas a temporal. |
| T8 | Indicaciones que reproducen el plan, valores con que se optimizó, y alias y bloques para escribir indicaciones. |
| T9 | Línea base, perfil, parche, estadísticas dinámicas, retroalimentación o plan adaptativo. |
| P1 | a) Operación 3: 2 frente a 400, ×200. b) No: 5.000 × 400 = 2 millones. c) ≈ 304 s; ≈ 943.000 lecturas lógicas y 608.000 físicas. d) 1,76 millones; 88 %. e) Se optimizó para una zona con pocas tiendas y se ejecuta con otra. f) `(TIENDA_ID, FECHA)`: el filtro pasa al acceso del índice y cae el trabajo de la operación 4. |
| P2 | a) `DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST')`. b) `DISPLAY_CURSOR('…', NULL, 'TYPICAL +PEEKED_BINDS')`. c) `DISPLAY_WORKLOAD_REPOSITORY(sql_id => '…')`. d) `+ADAPTIVE`. e) `+OUTLINE`. f) `COMPARE_PLANS`. |
| P3 | a) Sin estadísticas de ejecución: activarlas y repetir. b) `SET SERVEROUTPUT OFF` o indicar el `SQL_ID`. c) Acumulado de muchas ejecuciones: añadir `LAST`. d) El cursor salió de la caché o ese hijo no existe: hijo `NULL` o AWR. e) Suma de los servidores paralelos: SQL Monitor. f) Conceder acceso a las vistas necesarias, no `DBA`. |
| P4 | a) Memoria para ejecución óptima, para una pasada, usada (con una pasada) y temporal consumido. b) No: escribe y relee particiones en disco. c) Estimación, lado de construcción, columnas innecesarias y filtros. d) Varias pasadas: memoria muy insuficiente. e) Decide el lado y el tamaño previsto del área. |
| P5 | a) Conversión implícita sobre la columna: corregir el tipo de la variable. b) Las dos primeras acotan; `CANAL` filtra dentro del índice: valorar `(TIENDA, CANAL, FECHA)`. c) No aplicable: revisar alias, nombre o validez. d) La línea base restringe el plan: evolucionarla tras verificar el nuevo. e) La primera ejecución estimó mal: corregir la causa, porque la mejora se pierde al salir el cursor de la caché. |
