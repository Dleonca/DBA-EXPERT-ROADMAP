# Examen diario — Semana 32, Día 3: CBO

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 32, Día 3: *CBO*), `FUNDAMENTALS/S32D3_CBO.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Transformador, estimador y generador de planes; bloques de consulta.
  - Transformaciones principales.
  - Selectividad, cardinalidad y coste; fuentes de error.
  - Espacio de búsqueda y objetivo del optimizador.
  - Características adaptativas.
  - Parámetros, indicaciones y traza 10053 (visión general).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Bind peeking* y cursores adaptativos → Semana 32, Día 4.
  - Lectura de planes complejos y líneas base → Día 5.
  - Internals de índices → Semana 35; planificador de PostgreSQL → Semana 36.
  - Trabajo práctico con el CBO, SQL Tuning Advisor y perfiles → Semana 37.
  - Estadísticas e histogramas (Semana 13, Día 2, y Semana 25, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué función cumple cada uno de los tres componentes del optimizador?

2. ¿Qué es un bloque de consulta y por qué importa al escribir indicaciones?

3. Diferencia transformaciones heurísticas y costeadas, con un ejemplo de cada una.

4. Explica el desanidamiento de subconsultas y cuándo puede ser contraproducente.

5. ¿Cómo se encadenan selectividad, cardinalidad y coste? ¿Por qué los errores empeoran con más uniones?

6. ¿Por qué el coste no debe interpretarse como tiempo ni compararse entre sentencias distintas?

7. ¿Por qué el optimizador puede no encontrar el mejor plan con muchas tablas?

8. Compara planes adaptativos, retroalimentación de estadísticas y directivas: cuándo actúa cada uno.

9. ¿Por qué las estadísticas adaptativas están desactivadas por defecto en versiones actuales y los planes adaptativos no?

---

## Sección práctica

**Ejercicio 1. Calcular cardinalidades.** `clientes` tiene 1.000.000 de filas; `provincia` tiene 50 valores y `ciudad`, 1.000 (cada ciudad pertenece a una sola provincia). `pedidos` tiene 20.000.000 de filas y 800.000 valores distintos de `cliente_id`. Supón distribución uniforme y ausencia de estadísticas extendidas.

a) Estima las filas de `provincia = 'Sevilla' AND ciudad = 'Dos Hermanas'` como lo haría el optimizador.
b) ¿Cuántas filas habrá realmente? ¿Qué factor de error hay?
c) Estima las filas de la unión con `pedidos` partiendo de la cifra del apartado a) y de la real.
d) ¿Qué método de unión favorecería cada cifra y qué consecuencia tendría?
e) ¿Cómo corregirías la estimación?

**Ejercicio 2. Reconocer transformaciones.** Nombra la transformación probable y su beneficio:

a) Una consulta une `pedidos` con `clientes`, pero solo selecciona columnas de `pedidos`; en el plan no aparece `clientes`.
b) `WHERE email = :a OR telefono = :b` se ejecuta como dos accesos por índice combinados.
c) `EXISTS (SELECT …)` aparece como `HASH JOIN SEMI`.
d) Una condición sobre una vista con `GROUP BY` se aplica dentro de la vista.
e) `a.id = b.id AND a.id = 7` provoca un filtro `b.id = 7`.
f) Para el caso a), ¿qué debe existir en el esquema para que sea válida?

**Ejercicio 3. Analizar un plan adaptativo.** El optimizador estima 10 filas de A; el umbral de cambio es 120. En la primera ejecución A devuelve 40.000 filas.

a) ¿Con qué método empieza y con cuál acaba?
b) ¿Qué elemento toma la decisión y cuándo?
c) ¿Qué ocurrirá en la segunda ejecución del mismo hijo si A devuelve 5 filas?
d) ¿Cómo sabrías que el plan mostrado es adaptativo?
e) ¿Elimina este mecanismo la necesidad de corregir las estadísticas?

**Ejercicio 4. Indicaciones.** Un desarrollador añade `/*+ INDEX(pedidos idx_fecha) USE_NL(c) */` a una consulta cuyo `FROM` es `pedidos p JOIN clientes c`. El plan no cambia de acceso.

a) ¿Por qué se ignora la primera indicación?
b) ¿Avisa Oracle del error? ¿Cómo lo detectarías en 19c?
c) Escribe la indicación correcta y añade el orden de unión.
d) ¿Son las indicaciones simples sugerencias?
e) ¿Qué riesgo tiene dejarlas en producción durante años?

**Ejercicio 5. Valorar decisiones.** Argumenta:

a) "Bajemos `OPTIMIZER_INDEX_COST_ADJ` a 10 para que use más los índices."
b) "Tras actualizar, algunos planes han empeorado: `OPTIMIZER_FEATURES_ENABLE` a la versión anterior, para siempre."
c) "Este plan cuesta 500 y aquel otro informe 50.000: el segundo es cien veces más lento."
d) Una pantalla muestra los 20 últimos movimientos y el optimizador elige un `HASH JOIN` completo. ¿Qué ajustarías?
e) Una consulta filtra por `TRUNC(fecha) = :d` y estima muy mal. Explícalo y propón una solución.
f) ¿Cuándo recurrirías a la traza 10053 y qué necesitas para que se genere?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Reescribir la consulta de forma equivalente; calcular selectividad, cardinalidad y coste; explorar alternativas y elegir la de menor coste. |
| T2 | Cada `SELECT`, optimizado como unidad y con nombre propio. Una indicación puede necesitar `@bloque`. |
| T3 | Se aplican siempre que son válidas (eliminación de uniones) frente a comparar costes (expansión de `OR`). |
| T4 | Convierte la subconsulta en semi o anti-unión. Perjudica si hay pocas filas exteriores y un buen índice, o con estimaciones erróneas. |
| T5 | Filas × fracción = filas estimadas; con ellas se calcula el trabajo. El error de cada unión se multiplica en la siguiente. |
| T6 | Es una estimación de trabajo en unidades internas, útil solo entre planes de la misma sentencia. |
| T7 | Los órdenes crecen de forma factorial y se limita la búsqueda. |
| T8 | Durante la primera ejecución; en la siguiente tras un error; de forma persistente, para combinaciones de predicados. |
| T9 | Provocaban variaciones de plan y análisis costosos; los planes adaptativos corrigen un caso concreto con poco riesgo. |
| P1 | a) 1.000.000 / 50 / 1.000 = 20. b) 1.000: 50 veces más. c) Selectividad 1 / máx(1.000.000, 800.000): ≈ 400 y ≈ 20.000. d) Bucles anidados con 20 clientes; con más filas, puede convenir *hash*: demasiados accesos por índice. e) Grupo de columnas (`provincia`, `ciudad`) y volver a recopilar. |
| P2 | a) Eliminación de la unión: evita leer una tabla. b) Expansión de `OR`: cada rama con su índice. c) Desanidamiento: una pasada en lugar de una ejecución por fila. d) Empuje de predicados: agrega menos filas. e) Predicado transitivo: acceso selectivo en ambas. f) Clave foránea validada (y `cliente_id` no nulo, o un filtro `IS NOT NULL` añadido). |
| P3 | a) Bucles anidados; *hash*. b) El colector de estadísticas, en la primera ejecución. c) Conserva el *hash*: el plan ya quedó resuelto. d) Sección `Note` e `IS_RESOLVED_ADAPTIVE_PLAN`. e) No: solo cambia el método, no el orden de unión ni otras estimaciones. |
| P4 | a) Debe usar el alias `p`. b) No; `+HINT_REPORT`. c) `/*+ LEADING(p c) INDEX(p idx_fecha) USE_NL(c) */`. d) No: si son válidas y aplicables, se respetan. e) Fijan un plan que deja de convenir cuando cambian los datos. |
| P5 | a) Incorrecta: sesga todo el sistema; corregir estadísticas o el caso. b) Solo como medida temporal mientras se corrigen los planes. c) Incorrecta: costes de sentencias distintas. d) `FETCH FIRST 20 ROWS` u objetivo `FIRST_ROWS_n`, con índice que dé el orden. e) Función sobre la columna: selectividad por defecto; usar un rango, o estadísticas de la expresión. f) Cuando el plan y las estadísticas no explican la decisión; requiere un análisis duro o `DBMS_SQLDIAG.DUMP_TRACE`. |
