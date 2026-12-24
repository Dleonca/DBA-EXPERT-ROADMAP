# Examen diario — Semana 36, Día 4: Cardinalidad

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 36, Día 4: *Cardinalidad*), `FUNDAMENTALS/S36D4_CARDINALIDAD.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de cálculo y diagnóstico):**
  - Filas de una relación base.
  - Selectividad por tipo de predicado y valores por defecto.
  - Combinación de condiciones y supuesto de independencia.
  - Selectividad de uniones y agrupaciones.
  - Funciones, CTE y tablas temporales.
  - Propagación del error y método de corrección.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Muestreo, estimador de distintos e interior de las estadísticas extendidas → Semana 36, Día 5.
  - Mecanismos adaptativos de Oracle → Semana 37.
  - Particionamiento → Semana 68.
  - Métodos de unión (Semana 36, Día 3) y contenido básico de `pg_stats` (Semana 13) se dan por conocidos.

---

## Sección teórica

1. ¿Cómo calcula el planificador las filas de una tabla que ha crecido desde el último `ANALYZE`? ¿Qué parte sigue desactualizada?

2. ¿Cómo se estima una igualdad si el valor está entre los más frecuentes? ¿Y si no?

3. ¿Cómo se estima un rango? ¿Por qué `BETWEEN` no multiplica sus dos límites?

4. ¿Qué es el supuesto de independencia y cuándo falla?

5. ¿Qué te sugiere una estimación de exactamente el 0,5 % o el 33 % de la tabla?

6. ¿Cómo se estima una unión sin valores frecuentes? ¿Qué supone sobre los filtros previos?

7. ¿Por qué `GROUP BY` con varias columnas suele sobreestimarse?

8. ¿Por qué se busca el error en el nodo más profundo del plan?

9. ¿Qué problemas de estimación causan las funciones PL/pgSQL y las tablas temporales?

---

## Sección práctica

**Ejercicio 1. Calcular estimaciones.** `reltuples` = 10.000.000, `relpages` = 100.000 y el archivo tiene ahora 120.000 páginas. `estado = 'ABIERTO'` está en los MCV con 0,05. `ciudad` tiene 500 valores distintos, 100 MCV que suman 0,6 y ningún `NULL`. Calcula las filas de:

a) La tabla completa.
b) `estado = 'ABIERTO'`.
c) `ciudad = 'X'`, que no está en los MCV.
d) Las condiciones b) y c) con `AND`, y con `OR`.
e) `ciudad IN ('X', 'Y', 'Z')`, ninguna en los MCV.
f) `importe < k`, sin MCV, con 100 cubetas: `k` supera 30 cubetas completas y el 40 % de la siguiente.

**Ejercicio 2. Reconocer valores por defecto.** Con la misma tabla de 12 millones de filas, explica la estimación y propón la corrección:

a) `lower(email) = 'ana@x'` → 60.000 filas.
b) `importe + impuesto > 100` → 4.000.000 filas.
c) `JOIN calcular_ids() f ON …`, con `f` estimada en 1.000 filas y 2 millones reales.
d) Una tabla temporal recién cargada con 500.000 filas interviene en una unión que elige un plan pésimo.
e) `date_trunc('month', fecha) = '2026-11-01'`. Reescríbela.

**Ejercicio 3. Columnas correlacionadas.** `municipio = 'Cali'` tiene selectividad 0,02 y `departamento = 'Valle'`, 0,10. Todos los registros de Cali son del Valle. La tabla tiene 12 millones de filas.

a) ¿Cuántas filas estima el planificador y cuántas hay?
b) ¿Cuál es el factor de error?
c) Escribe la sentencia que lo corrige y el paso que no debe olvidarse.
d) ¿Qué tipo de estadística elegirías para igualdades? ¿Y si se combinan con `OR` o desigualdades?
e) ¿Qué ocurre si alguien consulta `municipio = 'Cali' AND departamento = 'Antioquia'`?

**Ejercicio 4. Uniones y agrupaciones.** `pedido` tiene 12 millones de filas y `cliente`, 200.000, con `cliente.id` único.

a) Estima las filas de la unión sin filtros. Usa `n_distinct` = 200.000 en ambos lados.
b) El 3 % de los clientes son `PREMIUM`. ¿Cuántos pedidos estima para ellos?
c) En realidad suponen el 45 % de los pedidos. ¿Cuántas filas son y cuál es el error?
d) ¿Lo corrigen las estadísticas extendidas? ¿Qué opciones quedan?
e) `GROUP BY tienda, mes, dia_anio`, con 500, 12 y 365 valores distintos: ¿qué estima? ¿Cuál es el máximo real de combinaciones, aproximadamente?

**Ejercicio 5. Diagnóstico completo.** Un plan muestra, de abajo arriba: `pedido` (estimadas 40, reales 9.000), unión con `linea` (estimadas 200, reales 47.000), unión con `producto` (estimadas 200, reales 47.000) y `Sort` a disco.

a) ¿Por qué nodo empiezas?
b) Calcula el factor de error en cada nivel. ¿Aporta la segunda unión un error nuevo?
c) Enumera los pasos para averiguar el tipo de error en `pedido`.
d) Un compañero propone subir `work_mem`. Valóralo.
e) ¿Cómo confirmarías que la corrección funciona?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Densidad por páginas actuales. Las distribuciones de valores. |
| T2 | Su frecuencia; si no, la fracción restante repartida entre los demás distintos. |
| T3 | MCV que cumplen más interpolación en el histograma. Reconoce un rango sobre la misma columna y resta. |
| T4 | Multiplicar selectividades de columnas distintas; falla cuando una depende de la otra. |
| T5 | Valores por defecto: no hay estadísticas aplicables. |
| T6 | Producto de filas entre el mayor número de distintos. Que no alteran la distribución de la clave. |
| T7 | Multiplica los distintos de cada columna aunque muchas combinaciones no existan. |
| T8 | Los errores se multiplican hacia arriba: corregir el primero corrige muchos. |
| T9 | Caja negra con 1.000 filas supuestas; sin `ANALYZE` no hay estadísticas. |
| P1 | a) 12.000.000. b) 600.000. c) 0,4 / 400 = 0,001: 12.000. d) 600; 0,05095: 611.400. e) 0,003: 36.000. f) 0,304: 3.648.000. |
| P2 | a) 0,5 % por defecto: índice o estadísticas de expresión. b) Un tercio por defecto: `CREATE STATISTICS` sobre la expresión. c) Declarar `ROWS`, o usar una función SQL integrable. d) `ANALYZE` tras cargarla. e) `fecha >= '2026-11-01' AND fecha < '2026-12-01'`. |
| P3 | a) 24.000 frente a 240.000. b) ×10. c) `CREATE STATISTICS … (dependencies, mcv) ON municipio, departamento FROM …` y `ANALYZE`. d) `dependencies`; `mcv`. e) No existe ninguna fila, pero `dependencies` supone valores compatibles y sobreestima; `mcv` lo trata mejor. |
| P4 | a) 12 millones. b) 360.000. c) 5.400.000: ×15. d) No: son de una sola tabla. Plan robusto, desnormalizar el segmento o consulta separada. e) 2.190.000; unas 500 × 365 = 182.500 (algo más con años bisiestos), porque el día determina casi por completo el mes. |
| P5 | a) `pedido`. b) ×225, ×235 y ×235: no. c) Condición del nodo, `pg_stats` de sus columnas, presencia en MCV, histograma y fecha del último análisis, correlación. d) Alivia la ordenación, no el origen. e) Estimación cercana a la real, cambio de plan y menor tiempo medido. |
