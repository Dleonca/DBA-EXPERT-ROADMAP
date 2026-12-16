# Actividad práctica — Semana 37, Día 5: SQL Profiles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S37D5_SQL_PROFILES.md`).

## 1. Qué contiene y a qué se aplica

Explica qué puede contener un perfil SQL (factores de corrección, estadísticas, parámetros, *outline*) y cómo se asocia a una sentencia mediante su firma. Una aplicación de terceros genera la misma consulta con literales distintos en cada ejecución: explica qué opción usarías para que el perfil se aplique a todas las variantes y qué riesgo tiene si los literales tienen selectividades muy distintas.

## 2. Probar antes de activar

Diseña un procedimiento para aceptar un perfil recomendado sin afectar a todos los usuarios de inmediato: uso de categorías, cómo probarías el perfil en una sesión, cómo compararías el rendimiento con y sin él, y cuándo lo pasarías a `DEFAULT`.

## 3. El perfil que envejece

Un perfil de factores aceptado hace dos años mejoró una consulta, pero ahora la consulta es más lenta que sin el perfil. Explica por qué los perfiles de factores envejecen, cómo lo detectarías y qué harías. Indica también qué ocurre con un perfil manual basado en un *outline* si se elimina un índice que el plan usaba.

## 4. Elegir el mecanismo y gobernar

a) Para cada situación, elige entre perfil SQL, línea base de SPM o parche SQL y justifica: corregir una estimación de una consulta de terceros; fijar un plan conocido con evolución controlada; añadir una única indicación sin cambiar el código; base sin Tuning Pack.
b) Diseña el gobierno de los perfiles: inventario, nombres, documentación del motivo, revisión periódica, revalidación tras cambios y transporte a otra base.
c) Compara con lo que ofrece PostgreSQL para corregir estimaciones o fijar planes sin cambiar el código.
