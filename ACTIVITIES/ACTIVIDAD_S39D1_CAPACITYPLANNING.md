# Actividad práctica — Semana 39, Día 1: Capacity Planning

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S39D1_CAPACITY_PLANNING.md`).

## 1. Planificar para el pico correcto

Una tienda en línea registra estos datos de CPU del servidor de base de datos durante un año: media anual del 35 %, p95 de los promedios de 5 minutos del 62 %, un máximo puntual del 98 % causado por un backup lanzado por error, y un Black Friday con el 81 % sostenido durante 3 horas. Explica qué valor usarías para planificar, por qué descartas los demás y qué "ventanas críticas" incluirías en el análisis.

## 2. Margen y diseño para fallo

El clúster tiene dos nodos activos que reparten la carga y cada uno trabaja al 65 % de CPU en operación normal. Además, hay una réplica en otra región con la mitad de núcleos que el primario. Analiza el riesgo de esta configuración según el concepto de *headroom* y diseño para fallo, y enumera qué otros eventos (mantenimiento, regresiones de planes) debe absorber el margen.

## 3. El proceso completo

Siguiendo los ocho pasos del proceso del material, diseña un plan de capacidad para el almacenamiento de una base de 3 TB que crece por el número de pedidos. Para cada paso, indica qué harías concretamente: objetivos y restricciones, granularidad de los datos, línea base, impulsor de negocio, pronóstico, tiempo hasta el agotamiento y disparadores, acción y recalibración.

## 4. Lo que engaña

Explica por qué cada afirmación es incorrecta o incompleta y qué analizarías en su lugar:

a) "La base mide 2 TB y la RAM es de 256 GB, así que la caché nunca será suficiente." (*working set*)
b) "Los datos crecen un 10 % al año, así que el almacenamiento de WAL/redo también." (amplificación de escritura)
c) "Tenemos un disco de 2 TB, así que hay 2 TB disponibles." (capacidad efectiva)
d) "Para planificar en Oracle bastan los 8 días de AWR por defecto."
e) "Añadir 16 núcleos más en Oracle no tiene más impacto que el coste del hardware." (licenciamiento)
