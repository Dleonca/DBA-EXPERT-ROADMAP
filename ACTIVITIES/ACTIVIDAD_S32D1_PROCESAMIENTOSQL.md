# Actividad práctica — Semana 32, Día 1: Procesamiento SQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S32D1_PROCESAMIENTO_SQL.md`).

## 1. ¿Dónde se va el tiempo?

Para cada traza resumida (en palabras), indica la fase dominante (red/cliente, análisis, optimización, ejecución con lecturas lógicas, E/S, DML, PL/SQL) y la acción del material:

a) Una extracción de 2 millones de filas tarda 40 minutos; casi todo el tiempo es `SQL*Net message from client` y hay un viaje de red por cada 10 filas.
b) `parse count` es casi igual al número de ejecuciones y hay muchos análisis duros.
c) Pocos análisis duros, pero `hard parse elapsed time` es muy alto en una consulta sobre una tabla con miles de particiones.
d) Una consulta devuelve 10 filas pero hace millones de lecturas lógicas.
e) Una función PL/SQL ejecuta una consulta por cada fila de un cursor de 5 millones de filas.

## 2. Un DML por dentro

Describe qué ocurre al ejecutar `UPDATE empleados SET salario = salario * 1.05 WHERE depto = 40`: lecturas en modo consistente y en modo actual, generación de *undo* y *redo*, mantenimiento de índices y comprobación de restricciones. Indica qué estadística o espera usarías para estimar el coste de cada parte.

## 3. Reinicio y atomicidad

a) Explica qué es el reinicio de una sentencia por coherencia de escritura y qué riesgo implica para un disparador que envía un correo o escribe un archivo. Propón cómo diseñar ese efecto externo.
b) Una sentencia de un lote falla por una restricción a mitad de una transacción. Explica qué se revierte en Oracle y qué ocurre en PostgreSQL con la misma situación.

## 4. Traza 10046

Un usuario se queja de que un proceso concreto "va lento". Diseña cómo usarías la traza 10046 y `tkprof` para ver sus fases: cómo la acotarías (sesión y tiempo), qué nivel elegirías y por qué tendrías cuidado con la captura de variables de enlace, y qué columnas del informe de `tkprof` mirarías para decidir dónde se va el tiempo.
