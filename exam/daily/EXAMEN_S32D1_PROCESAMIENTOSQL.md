# Examen diario — Semana 32, Día 1: Procesamiento SQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 32, Día 1: *Procesamiento SQL*), `FUNDAMENTALS/S32D1_PROCESAMIENTO_SQL.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Llamadas del cliente, viajes de red y obtención por lotes.
  - Etapas en el servidor; árbol de operaciones, en tubería y bloqueantes.
  - Ejecución de una consulta y de un DML; lecturas consistentes y actuales.
  - Coherencia de escritura y reinicio de la sentencia; atomicidad de sentencia.
  - SQL recursivo y cambios de contexto con PL/SQL.
  - Modelo de tiempo y lectura de una traza con `tkprof`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Análisis en detalle → Semana 32, Día 2; optimizador → Día 3; compartición de cursores → Día 4; planes complejos → Día 5.
  - *Undo*, *redo*, bloqueos y esperas internos → Semana 33.
  - Diseño de índices → Semana 35.
  - `BULK COLLECT` y `FORALL` (Semana 12, Día 5) y lectura básica de planes (Semana 13, Día 3) se dan por conocidos.

---

## Sección teórica

1. Describe las llamadas que intercambian cliente y servidor para una consulta. ¿Cuáles suelen dominar en número y por qué?

2. ¿Qué indica `SQL*Net message from client` y por qué no forma parte del tiempo de base de datos?

3. Ordena las etapas de una sentencia en el servidor y señala cuáles se evitan en un análisis blando.

4. Distingue operaciones en tubería y bloqueantes. ¿Cómo influyen en la obtención de las primeras filas?

5. ¿Por qué todas las filas de una consulta larga corresponden al mismo instante, aunque se obtengan durante horas?

6. ¿Por qué un `UPDATE` localiza las filas con lecturas consistentes y las modifica en modo actual?

7. ¿Qué es el reinicio de una sentencia por coherencia de escritura y qué implica para los disparadores?

8. ¿Qué ocurre con la transacción cuando una sentencia falla a mitad en Oracle? Compáralo con PostgreSQL.

9. ¿Qué es el SQL recursivo? Da tres orígenes y explica cómo se reconoce en una traza.

---

## Sección práctica

**Ejercicio 1. Calcular viajes de red.** Una aplicación lee 1.000.000 de filas. Cada viaje cuesta 0,5 ms de red.

a) Calcula los viajes y el tiempo de red con lotes de 10, 100 y 1.000 filas.
b) ¿Por qué pasar de 1.000 a 10.000 apenas mejora?
c) ¿Qué coste tiene un lote muy grande en el cliente?
d) ¿Cambiaría el resultado si se añadiera CPU al servidor de base de datos?
e) ¿Con qué estadística verificarías la mejora?

**Ejercicio 2. Leer un `tkprof`.**

```text
call     count       cpu    elapsed       disk      query    current        rows
Parse    20000      1.60       1.72          0          0          0           0
Execute  20000      0.90       1.01          0          0          0           0
Fetch    40000      6.10       7.40         35    1640000          0       20000
total    80000      8.60      10.13         35    1640000          0       20000

Misses in library cache during parse: 1
SQL*Net message from client     40000 veces     total 318.40 s
```

a) ¿Hay un problema de análisis duros? ¿Y de análisis en general?
b) Calcula las lecturas lógicas por ejecución y por fila. Valóralas.
c) ¿Dónde está la mayor parte del tiempo que percibe el usuario?
d) ¿Qué patrón de aplicación sugiere una fila por ejecución repetida 20.000 veces?
e) Propón tres mejoras, ordenadas por impacto.

**Ejercicio 3. Seguir un `UPDATE`.** `UPDATE cuentas SET saldo = saldo - 100 WHERE sucursal = 5 AND saldo >= 100` recorre muchas filas. Mientras se ejecuta, otra sesión confirma un cambio que deja el saldo de una de ellas en 40.

a) ¿Qué ve la lectura consistente de esa fila? ¿Y la lectura actual?
b) ¿Qué hace Oracle al detectarlo?
c) ¿Quedará esa cuenta con saldo negativo? Justifícalo.
d) Un disparador por fila envía un correo con un paquete no transaccional. ¿Qué puede ocurrir?
e) ¿Cómo lo resolvería PostgreSQL en su nivel por defecto, en términos generales?

**Ejercicio 4. Atomicidad.** En una transacción se insertan 10 filas correctamente; después, un `INSERT … SELECT` de 100.000 filas falla en la 50.000 por una clave duplicada.

a) ¿Qué filas permanecen pendientes de confirmar?
b) ¿Qué ocurre si la aplicación ejecuta `COMMIT` a continuación?
c) ¿Qué riesgo tiene si la aplicación ignora el error?
d) ¿Cómo cargarías las filas válidas y registrarías las erróneas?
e) ¿Qué pasaría con el mismo código en PostgreSQL y qué habría que añadir?

**Ejercicio 5. Localizar la fase.** Indica la fase dominante y la acción:

a) `parse count (total)` igual a las ejecuciones, sin apenas análisis duros.
b) Una consulta llama a una función PL/SQL propia para 5 millones de filas.
c) `DB time` bajo, pero el usuario espera 40 segundos.
d) Un `INSERT` masivo en una tabla con 14 índices.
e) `recursive calls` muy alto en inserciones que usan una secuencia `NOCACHE`.
f) Una consulta con `ORDER BY` de 50 millones de filas tarda minutos en mostrar la primera.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | *Parse*, *bind*, *execute*, *fetch* y *close*. Los *fetch*, uno por lote de filas. |
| T2 | El servidor espera la siguiente petición: es tiempo de la aplicación, la red o el usuario. |
| T3 | Sintaxis, semántica, búsqueda, optimización, generación del árbol, ejecución y obtención. En el blando se evitan optimización y generación. |
| T4 | Devuelven filas según las producen, frente a consumir toda la entrada antes. Las segundas retrasan la primera fila. |
| T5 | El SCN se fija al empezar la ejecución; los bloques posteriores se reconstruyen con *undo*, o falla con `ORA-01555`. |
| T6 | La selección debe ser coherente en un instante; el cambio solo puede aplicarse a la versión más reciente. |
| T7 | Si una fila cambió en columnas de la condición, se revierte la sentencia y se repite con otro SCN. Los disparadores pueden ejecutarse dos veces. |
| T8 | Se deshace solo la sentencia y la transacción continúa. En PostgreSQL queda abortada salvo *savepoints*. |
| T9 | Sentencias que Oracle ejecuta por cuenta de otra: diccionario, espacio, secuencias, DDL, disparadores. `dep > 0`. |
| P1 | a) 100.000 / 50 s; 10.000 / 5 s; 1.000 / 0,5 s. b) Solo queda medio segundo de red por ahorrar. c) Memoria y retraso de la primera fila. d) No: el tiempo está en los viajes. e) `SQL*Net roundtrips to/from client`. |
| P2 | a) No hay duros (1); sí analiza en cada ejecución. b) 82 por ejecución y por fila: alto para obtener una sola fila; revisar el acceso. c) En el cliente y la red: 318 s frente a 10 s. d) Bucle fila a fila ("N+1"). e) Una sola consulta por conjuntos; mejorar el acceso; reutilizar la sentencia sin volver a analizar. |
| P3 | a) El saldo del SCN inicial; 40. b) Revierte lo hecho y reinicia con un SCN nuevo. c) No: en el reinicio ya no cumple la condición. d) Correos duplicados: el envío no se deshace. e) Reevalúa solo esa fila en su versión nueva y la descarta, sin reiniciar. |
| P4 | a) Las 10 primeras. b) Confirma solo esas 10. c) Carga incompleta dada por buena. d) `LOG ERRORS INTO … REJECT LIMIT` o `FORALL … SAVE EXCEPTIONS`. e) Toda la transacción abortada: *savepoint* antes de la carga. |
| P5 | a) Análisis blando: reutilizar cursores. b) Cambios de contexto: expresarlo en SQL, `PRAGMA UDF` o `WITH`. c) Cliente o red: lotes y revisión de la aplicación. d) Mantenimiento de índices con su *undo* y *redo*: eliminar los innecesarios. e) SQL recursivo sobre `SEQ$`: `CACHE`. f) Ordenación bloqueante: un orden ya disponible por índice o limitar filas. |
