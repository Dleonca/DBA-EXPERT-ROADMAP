# Actividad práctica — Semana 32, Día 3: CBO

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S32D3_CBO.md`).

## 1. ¿En qué componente se origina?

Para cada plan inesperado, indica si el origen está en el transformador, el estimador o el generador de planes, y qué herramienta usarías para confirmarlo:

a) Una subconsulta `EXISTS` aparece convertida en una semiunión.
b) La cardinalidad estimada de un filtro es 1 y la real 2 millones.
c) Una unión de 14 tablas elige un orden de unión claramente malo.
d) Una vista se fusiona con la consulta exterior y cambia el acceso.

## 2. ¿Por qué no usa el índice?

Un desarrollador insiste en que "Oracle ignora el índice" de `pedidos(fecha)`. Enumera las causas posibles del material (selectividad, *clustering factor*, tipo de datos, función sobre la columna, coste de las alternativas) y describe cómo comprobarías cada una. Indica qué sección del plan revisarías para saber si se usaron estadísticas dinámicas o directivas.

## 3. Indicaciones con prudencia

a) Se añadió una indicación con un alias incorrecto y no tuvo efecto. Explica cómo lo detectarías (19c+).
b) Un equipo propone añadir indicaciones en el código de 200 consultas. Evalúa la propuesta y su alternativa.
c) Tras actualizar la versión, alguien baja `OPTIMIZER_FEATURES_ENABLE` globalmente. Evalúa la decisión.
d) Otro propone cambiar `OPTIMIZER_INDEX_COST_ADJ` "para que use más índices". Evalúa la decisión.

## 4. Planes adaptativos y comparación

a) Explica qué es un plan adaptativo, cómo sabrías si un cursor usó uno o fue reoptimizado, y por qué no activarías `OPTIMIZER_ADAPTIVE_STATISTICS` sin pruebas.
b) Explica cuándo usarías la traza 10053 y qué precaución tendrías.
c) Compara el optimizador de Oracle con el de PostgreSQL en transformaciones, búsqueda del orden de unión, adaptación, indicaciones y traza de decisiones.
