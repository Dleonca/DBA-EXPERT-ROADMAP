# Actividad práctica — Semana 5, Día 2: Subconsultas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S5D2_SUBCONSULTAS.md`).

**Esquema de la actividad:**

```text
empleado     (empleado_id PK, nombre, departamento_id FK, salario, fecha_ingreso)
departamento (departamento_id PK, nombre, sede)
proyecto     (proyecto_id PK, nombre, departamento_id FK, presupuesto)
asignacion   (empleado_id FK, proyecto_id FK, horas)
```

1. **Clasificar y escribir subconsultas.** Escribe una consulta con subconsulta para cada necesidad. Para cada una, indica su forma de resultado (escalar, de columna, de fila o de tabla), su ubicación (`SELECT`, `FROM`, `WHERE`, `HAVING`) y si es correlacionada o no:
   - a) Los empleados que ganan más que el salario medio de toda la empresa.
   - b) Los empleados que ganan más que el salario medio de su propio departamento.
   - c) Cada departamento con el número de proyectos que tiene, mostrado como una columna junto al nombre del departamento.
   - d) Los departamentos cuyo presupuesto total en proyectos supera 1 000 000.

2. **Subconsulta o join.** Para las consultas b) y c) del punto 1, escribe una versión equivalente con join o tabla derivada. Explica, según el material, cómo podría ejecutar cada motor la versión con subconsulta (por ejemplo, `InitPlan` o `SubPlan` en PostgreSQL, operación `FILTER` o caché de subconsultas en Oracle) y qué transformación podría aplicar el optimizador para convertirla en un join. Indica qué factores podrían impedir esa transformación.

3. **`UPDATE` correlacionado.** Hay que actualizar el salario de cada empleado con un 5 % más del salario medio de su departamento, solo para los departamentos de la sede "Norte". Un desarrollador escribe un `UPDATE` con una subconsulta en el `SET` pero sin limitar las filas en el `WHERE`. Explica qué les pasaría a los empleados de otras sedes, escribe una forma correcta y explica cómo resuelve el motor el nombre de una columna dentro de la subconsulta cuando esa columna no existe en la tabla interna (resolución de nombres hacia afuera) y por qué ese comportamiento puede ocultar un error.

4. **Diagnóstico de rendimiento.** Una consulta que lista los empleados con una subconsulta escalar correlacionada en el `SELECT` (para mostrar las horas totales asignadas) tarda minutos con 300 000 empleados. Explica por qué este patrón puede ser costoso, qué buscarías en el plan de ejecución de cada motor para confirmarlo y qué alternativa propondrías, justificando cuándo sería mejor cada forma según la sección "Cuándo usar cada forma" del material.
