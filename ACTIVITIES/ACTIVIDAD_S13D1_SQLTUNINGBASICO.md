# Actividad práctica — Semana 13, Día 1: SQL tuning básico

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S13D1_SQL_TUNING_BASICO.md`).

1. **Priorizar qué optimizar.** El informe de sentencias de un sistema muestra estos datos. Decide en qué orden las atacarías y justifica con la diferencia entre tiempo total y tiempo por ejecución, y con las métricas del material (lecturas lógicas, filas por ejecución, esperas):

   | Sentencia | Ejecuciones/día | Tiempo medio | Lecturas lógicas por ejecución | Filas devueltas |
   | --- | --- | --- | --- | --- |
   | A: búsqueda de cliente por documento | 2 000 000 | 15 ms | 4 000 | 1 |
   | B: informe mensual de ventas | 1 | 25 min | 80 000 000 | 300 |
   | C: detalle de pedido | 500 000 | 2 ms | 12 | 8 |
   | D: listado de pedidos pendientes | 50 000 | 900 ms | 150 000 | 20 |

   Indica qué fuente usarías en cada motor para obtener esta tabla (por ejemplo, `pg_stat_statements` o las vistas de SQL de Oracle).

2. **Predicados e índices.** Para cada predicado, explica por qué el índice existente no se usa y propone la corrección (reescribir el predicado, índice de expresión, índice compuesto con otro orden):
   - a) `WHERE UPPER(email) = 'ANA@EJEMPLO.COM'` con un índice sobre `email`.
   - b) `WHERE TRUNC(fecha) = DATE '2026-05-10'` en Oracle con un índice sobre `fecha`.
   - c) `WHERE documento = 12345678` donde `documento` es texto.
   - d) `WHERE estado = 'P' AND fecha > :f` con un índice sobre `(fecha, estado)` y un `estado = 'P'` muy selectivo.
   - e) En Oracle, `WHERE fecha_baja IS NULL` con un índice B-tree de una sola columna sobre `fecha_baja`.

3. **El patrón N+1.** Una pantalla muestra 50 pedidos y, por cada uno, la aplicación ejecuta una consulta para traer el nombre del cliente y otra para el número de líneas. Calcula cuántas sentencias se ejecutan por cada carga de la pantalla, explica por qué cada sentencia parece rápida en el monitoreo pero la pantalla es lenta, y describe cómo lo detectarías (número de ejecuciones frente a filas) y cómo lo corregirías.

4. **Método y herramientas.** Un usuario reporta que "el sistema va lento". Describe el método del material paso a paso: cómo delimitas el problema, cómo obtienes las sentencias responsables, cómo formulas y pruebas una hipótesis sin afectar a producción y cómo verificas la mejora. Explica qué herramientas usarías en cada motor para capturar automáticamente los planes de las sentencias lentas (`auto_explain`) o trazar una sesión (traza de Oracle). Indica también dos situaciones que el material considera que **no** son optimización de SQL y por qué.
