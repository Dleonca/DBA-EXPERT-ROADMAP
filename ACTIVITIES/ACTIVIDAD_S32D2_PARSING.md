# Actividad práctica — Semana 32, Día 2: Parsing

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S32D2_PARSING.md`).

## 1. Jerarquía de cachés

Ordena de más a menos costoso y explica qué evita cada nivel: análisis duro, análisis blando, análisis blando con caché de cursores de sesión, reutilización de un cursor ya abierto por la aplicación. Para cada nivel, indica qué debe hacer la aplicación (o la configuración) para alcanzarlo.

## 2. Patrones de aplicación

Para cada patrón, explica su efecto en el análisis y el remedio:

a) La aplicación concatena el identificador del cliente en el texto de la consulta.
b) Cada ejecución prepara la sentencia, la ejecuta y la cierra.
c) Listas `IN` con un número variable de elementos (de 1 a 500).
d) La aplicación comprueba si una tabla existe ejecutando un `SELECT` sobre ella y capturando el error.
e) Se crean y eliminan tablas de trabajo en cada ejecución.
f) Cada petición web abre y cierra su propia conexión.

## 3. `ORA-01000`

Una aplicación recibe `ORA-01000: maximum open cursors exceeded` cada pocas horas. El equipo pide subir `OPEN_CURSORS` a 10.000. Explica por qué no lo aceptarías sin investigar, qué vista usarías para detectar una fuga de cursores y qué diferencia hay entre los cursores abiertos y los de la caché de cursores de sesión. Indica un valor razonable de `SESSION_CACHED_CURSORS` según el material.

## 4. Medir y comparar

a) Describe cómo medirías la relación análisis/ejecución por sentencia y la composición del tiempo de análisis.
b) Explica cómo detectarías análisis fallidos y por qué tienen un coste oculto.
c) Compara el impacto de los literales en Oracle y en PostgreSQL, y qué fuente usarías en PostgreSQL para medir el tiempo de planificación.
