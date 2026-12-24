# Examen diario — Semana 32, Día 5: Execution plans

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 32, Día 5: *Execution plans*), `FUNDAMENTALS/S32D5_EXECUTION_PLANS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de análisis avanzado):**
  - Orden de ejecución y sus excepciones.
  - Valor *hash* del plan y comparación de planes.
  - Planes paralelos: canales, distribución y sesgo.
  - Planes con particiones (solo lectura del plan) y planes adaptativos.
  - SQL Monitor.
  - Mecanismos de control de planes y ciclo de SQL Plan Management.
  - Procedimiento ante una regresión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Esperas y bloqueos → Semana 33; internals de índices → Semana 35.
  - Planes de PostgreSQL → Semana 36.
  - `DBMS_XPLAN` en profundidad, SQL Tuning Advisor y creación de perfiles → Semana 37.
  - Diseño de particiones → Semana 68.
  - Lectura básica de planes (Semana 13, Día 3), AWR (Semana 23, Día 3) y *bind peeking* (Semana 32, Día 4) se dan por conocidos.

---

## Sección teórica

1. Explica la regla general del orden de ejecución de un plan y dos excepciones.

2. ¿Qué diferencia hay entre la primera hija de un `NESTED LOOPS` y la de un `HASH JOIN`?

3. ¿Qué incluye y qué no incluye `PLAN_HASH_VALUE`? ¿Qué limitación supone?

4. Compara la distribución `HASH` y `BROADCAST` en un plan paralelo. ¿Cuándo conviene cada una?

5. ¿Qué diferencia hay entre un número y `KEY` en `Pstart`/`Pstop`?

6. ¿Qué ventajas ofrece SQL Monitor frente a `ALLSTATS LAST` y qué condición tiene su uso?

7. Compara línea base, perfil SQL y parche SQL: qué controla cada uno y qué licencia implica.

8. ¿Qué hace el optimizador cuando su plan preferido no está aceptado en la línea base?

9. ¿Por qué se recomienda restaurar el plan antes de buscar la causa de una regresión?

---

## Sección práctica

**Ejercicio 1. Leer un plan real.**

```text
| Id | Operation                     | Name       | Starts | E-Rows | A-Rows |   A-Time    | Buffers |
|  0 | SELECT STATEMENT              |            |      1 |        |     50 | 00:03:12.40 |  2410K  |
|  1 |  SORT ORDER BY                |            |      1 |     12 |     50 | 00:03:12.40 |  2410K  |
|  2 |   HASH GROUP BY               |            |      1 |     12 |     50 | 00:03:12.38 |  2410K  |
|  3 |    NESTED LOOPS               |            |      1 |     60 |  2300K | 00:03:09.10 |  2410K  |
|* 4 |     TABLE ACCESS FULL         | CLIENTES   |      1 |     12 |   460K | 00:00:01.90 |    30K  |
|  5 |     TABLE ACCESS BY INDEX ROWID BATCHED | PEDIDOS | 460K | 5 |  2300K | 00:03:05.70 |  2380K  |
|* 6 |      INDEX RANGE SCAN         | IX_PED_CLI |   460K |      5 |  2300K | 00:00:21.30 |  1080K  |
```

a) Indica el orden en que se ejecutan las operaciones.
b) ¿Dónde se concentra el tiempo?
c) ¿Dónde está el primer gran error de estimación y de qué magnitud es?
d) ¿Es correcta la estimación de la línea 6? Razónalo con `Starts`.
e) ¿Qué método de unión habría sido probablemente mejor y por qué no se eligió?
f) Propón la corrección de fondo.

**Ejercicio 2. Plan paralelo desequilibrado.** Una unión entre `ventas` (2.000 millones de filas) y `tiendas` (3.000 filas), con grado 8, usa distribución `HASH` por `tienda_id`. `V$PQ_TQSTAT` indica que un servidor recibe el 70 % de las filas.

a) Explica el desequilibrio.
b) ¿Qué efecto tiene en la duración total?
c) ¿Por qué convendría `BROADCAST` de `tiendas`? Calcula las filas que se enviarían en cada caso.
d) ¿Cuándo sería un error usar `BROADCAST`?
e) ¿Qué aportaría un filtro Bloom si `tiendas` estuviera filtrada a 40 filas?

**Ejercicio 3. Particiones y subconsultas.** Interpreta y corrige:

a) `PARTITION RANGE ALL` en una consulta con `TRUNC(fecha) = DATE '2026-03-10'` sobre una tabla particionada por `fecha`.
b) `Pstart = KEY`, `Pstop = KEY` con una variable de enlace. ¿Es un problema?
c) Una subconsulta escalar en la lista `SELECT` aparece al principio del plan con `Starts = 850K`.
d) `FILTER` con una segunda hija ejecutada 300.000 veces.
e) Las líneas marcadas con `-` en un plan mostrado con `+ADAPTIVE`.

**Ejercicio 4. Regresión en producción.** A las 9:00, `SQL_ID = 7gq2…` pasa de 0,2 s a 45 s. En `DBA_HIST_SQLSTAT`, `PLAN_HASH_VALUE` cambió de 1111 a 2222 tras la recopilación nocturna de estadísticas.

a) Escribe los pasos de tu actuación, en orden.
b) ¿De dónde puedes recuperar el plan 1111 y qué licencia puede hacer falta?
c) ¿Cómo confirmas que la sentencia ya usa el plan restaurado?
d) ¿Qué hipótesis comprobarías después sobre la causa?
e) ¿Qué ocurrirá si dentro de un mes el optimizador encuentra un plan mejor?
f) Alguien elimina el índice que usa el plan 1111. ¿Qué sucede?

**Ejercicio 5. Elegir el mecanismo.** Justifica la opción más adecuada:

a) Aplicación comercial cuya sentencia necesita una indicación concreta, sin poder cambiar el código.
b) Migración a una nueva versión: 200 sentencias críticas deben mantener su rendimiento.
c) Una sentencia con estimaciones sistemáticamente erróneas y licencia de Tuning Pack.
d) Una base que todavía usa *stored outlines*.
e) Una sentencia lleva 20 minutos ejecutándose y quieres saber en qué línea está. ¿Y si no hay licencia?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Las hojas producen filas para sus padres, empezando por la primera hija. Subconsultas escalares (arriba, pero una vez por fila) y `FILTER` con subconsultas por fila. |
| T2 | Conductora, cuyas filas provocan una ejecución de la segunda; construye la tabla *hash* y la segunda se recorre una vez. |
| T3 | Forma del plan (operaciones, objetos, orden); no predicados ni costes. Planes con igual valor pueden comportarse de forma distinta. |
| T4 | Reparte ambas entradas por clave, frente a copiar la pequeña a todos los servidores. Tablas grandes; una muy pequeña. |
| T5 | Particiones conocidas en el análisis, frente a poda resuelta en ejecución. |
| T6 | Muestra la sentencia mientras se ejecuta, con actividad por línea y sin preparación. Requiere Diagnostics y Tuning Pack. |
| T7 | Planes permitidos (incluida en EE); correcciones de estimación (Tuning Pack); indicaciones añadidas sin tocar el código (incluido). |
| T8 | Registra el nuevo como no aceptado y usa el mejor aceptado que pueda reproducir. |
| T9 | Devuelve el servicio en minutos; el diagnóstico puede llevar horas y las evidencias quedan en AWR. |
| P1 | a) 4 → 6 → 5 (por cada fila) → 3 → 2 → 1 → 0. b) Línea 5: accesos a la tabla por `ROWID` (≈ 184 s). c) Línea 4: 12 frente a 460.000 (≈ 38.000 veces). d) Sí: 5 × 460.000 ≈ 2.300.000. e) `HASH JOIN`: esperaba solo 12 clientes. f) Corregir la estimación de `CLIENTES`: estadísticas, histograma o grupo de columnas. |
| P2 | a) Pocos valores y uno o varios muy frecuentes: sus filas van al mismo servidor. b) Termina cuando acaba el más cargado. c) 3.000 × 8 = 24.000 filas frente a unos 2.000 millones redistribuidos. d) Con una entrada grande: se multiplica por el grado. e) Descarta filas de `ventas` antes de unirlas o redistribuirlas. |
| P3 | a) La función impide la poda: rango `>=` y `<`. b) No: la poda se decide en ejecución. c) Se ejecuta por fila (menos las cacheadas): reescribir como unión externa. d) Subconsulta no desanidada: revisar por qué y reescribir o `UNNEST`. e) Alternativas descartadas en la primera ejecución. |
| P4 | a) Confirmar el cambio → localizar el plan bueno → cargarlo como línea base → verificar → buscar la causa → corregirla → revisar la línea base. b) Caché de cursores si sigue en memoria, o AWR (Diagnostics Pack). c) `Note` con la línea base, `PLAN_HASH_VALUE` 1111 y tiempo. d) Estadísticas, histogramas nuevos o valor espiado. e) Se registra como no aceptado hasta evolucionarlo. f) No puede reproducirse: usa el plan calculado y queda `REPRODUCED = NO`. |
| P5 | a) Parche SQL. b) Líneas base cargadas antes del cambio y evolución posterior. c) Perfil SQL, revisando antes las estadísticas. d) Migrar a líneas base. e) SQL Monitor; sin licencia, `V$SESSION`, `V$SESSION_LONGOPS` y el plan del cursor. |
