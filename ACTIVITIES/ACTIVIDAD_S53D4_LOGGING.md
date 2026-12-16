# Actividad práctica — Semana 53, Día 4: Logging

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S53D4_LOGGING.md`).

## 1. Formato y contenido

Diseña el formato estándar de una línea de log para los scripts del equipo (campos y orden) y explica por qué usarías clave=valor o JSON. Después, clasifica qué registrarías y qué no:

a) Inicio y fin del script con duración.
b) Parámetros de ejecución.
c) Contraseña del rol de backup.
d) Número de filas purgadas por tabla.
e) Contenido de las filas purgadas.
f) Identificador de ejecución.

## 2. Destinos y arquitectura

Compara los destinos de log del material (archivo propio, journald, syslog con `logger`, tabla de resumen en una base de datos) y diseña una arquitectura que combine detalle local y centralización. Explica qué precauciones tendrías con la persistencia de journald, la redirección global con `tee` y el registro en una base de datos para que no se convierta en un punto de fallo.

## 3. Correlación

Un script de mantenimiento se ejecuta a la vez en 30 servidores y uno de ellos causa bloqueos en una base. Explica cómo un identificador de ejecución, la sincronización horaria y la identificación del script en la base (`application_name`, `MODULE`/`ACTION`) permitirían encontrar rápidamente la ejecución responsable.

## 4. Rotación, retención y alertas

a) Diseña la rotación y retención de los logs de los scripts y explica el riesgo de `copytruncate`.
b) Explica por qué la **ausencia** de logs es una señal y cómo la alertarías.
c) Diseña un registro de duración por paso que permita detectar degradaciones con el tiempo.
d) Indica cómo protegerías los archivos de log (permisos) y por qué.
