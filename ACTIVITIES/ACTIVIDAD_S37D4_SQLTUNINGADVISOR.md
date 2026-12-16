# Actividad práctica — Semana 37, Día 4: SQL Tuning Advisor

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S37D4_SQL_TUNING_ADVISOR.md`).

## 1. Modo de ajuste

Explica en qué se diferencia el optimizador en modo normal del optimizador de ajuste automático (tiempo disponible, verificación de estimaciones, comparación con planes históricos) y qué tipos de análisis realiza el asesor, con el tipo de recomendación que produce cada uno.

## 2. Evaluar recomendaciones

El asesor devuelve para una consulta crítica estas recomendaciones. Para cada una, escribe las preguntas que harías antes de aplicarla y tu decisión razonada:

a) Recopilar estadísticas de `FACTURAS`.
b) Aceptar un perfil SQL con un beneficio estimado del 92 %.
c) Crear un índice compuesto de cuatro columnas en una tabla con 15.000 inserciones por segundo.
d) Reescribir `UNION` como `UNION ALL`.
e) Aceptar un plan alternativo encontrado en AWR mediante línea base.
f) Usar paralelismo de grado 16 en una consulta OLTP.

## 3. Orígenes y tarea automática

Diseña cómo usarías la API `DBMS_SQLTUNE` para tres orígenes: una sentencia de la caché, sentencias de AWR y un conjunto de ajuste SQL. Indica qué límite de tiempo y en qué ventana. Después, explica cómo configurarías la tarea automática de ajuste SQL respecto a la aceptación automática de perfiles y por qué.

## 4. Licencias y alternativas

a) Explica qué paquetes de licencia necesita el asesor y cómo controlarías su uso con `CONTROL_MANAGEMENT_PACK_ACCESS`.
b) Una base no tiene Tuning Pack. Describe cómo abordarías el mismo problema con herramientas no licenciadas vistas en el material.
c) Compara lo que ofrece Oracle con las alternativas en PostgreSQL para recomendar índices y corregir estimaciones.
