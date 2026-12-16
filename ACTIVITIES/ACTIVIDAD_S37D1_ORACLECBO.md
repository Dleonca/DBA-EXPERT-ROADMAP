# Actividad práctica — Semana 37, Día 1: Oracle CBO

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S37D1_ORACLE_CBO.md`).

## 1. Índice o recorrido completo

La tabla `MOVIMIENTOS` ocupa 400.000 bloques y tiene 20 millones de filas. Un índice sobre `CUENTA_ID` tiene `BLEVEL` 3, 60.000 hojas y 25.000 valores distintos. Compara cualitativamente el coste de acceder por índice para una cuenta en dos escenarios:

a) *Clustering factor* de 450.000.
b) *Clustering factor* de 19.000.000.

Explica qué componentes intervienen en la fórmula del coste del índice, en qué escenario esperarías que el CBO elija el índice y por qué el *clustering factor* es decisivo. Indica qué ajuste del material corregiría un *clustering factor* distorsionado por ASSM.

## 2. Histogramas y selectividades

Para cada predicado, explica cómo estima el CBO la selectividad y qué riesgo tiene:

a) `ESTADO = 'ANULADO'` con histograma de frecuencia y valor poco frecuente.
b) `CIUDAD = :b1` con histograma híbrido y *bind peeking*.
c) `UPPER(NOMBRE) = 'ANA'` sin estadísticas de expresión.
d) `FECHA > :f` con la variable sin valor conocido.
e) `PAIS = 'CO' AND CIUDAD = 'MEDELLIN'` sin grupo de columnas.

## 3. Método ante un error de cardinalidad

Una consulta muestra `E-Rows = 12` y `A-Rows = 3.000.000` en una operación profunda. Siguiendo el método del material, describe los siete pasos, qué vistas consultarías y qué correcciones son posibles, en orden de preferencia.

## 4. Configuración heredada

Revisa esta configuración heredada y decide qué harías con cada parámetro, justificando:

- `OPTIMIZER_INDEX_COST_ADJ = 10`
- Estadísticas del sistema de carga recopiladas hace seis años en otro hardware.
- `OPTIMIZER_ADAPTIVE_STATISTICS = TRUE` sin motivo documentado.
- Estadísticas dinámicas de nivel 11 en una base OLTP intensa.

Compara al final la unidad de coste y las selectividades por defecto de Oracle con las de PostgreSQL.
