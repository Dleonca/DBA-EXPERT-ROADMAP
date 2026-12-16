# Actividad práctica — Semana 34, Día 2: Extents

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S34D2_EXTENTS.md`).

## 1. `AUTOALLOCATE` o `UNIFORM`

Elige la gestión de extensiones para cada tablespace y justifica:

a) Esquema de una aplicación con 3.000 tablas pequeñas de configuración.
b) Tablespace dedicado a cinco tablas de hechos de varios TB, homogéneas.
c) Tablespace que recibe cargas directas paralelas con grado 16.
d) Tablespace temporal.

Para el caso c), explica qué es el recorte de extensiones y qué ocurre en cada alternativa.

## 2. Asignación de una extensión

Describe paso a paso cómo se asigna una nueva extensión a un segmento en un tablespace gestionado localmente: dónde se busca el espacio libre (mapas de bits en los archivos), qué ocurre si no hay hueco suficiente y qué error aparece si el archivo no puede crecer. Explica por qué la gestión local evita la contención del diccionario.

## 3. "El temporal está lleno"

El monitoreo alerta de que el tablespace temporal está al 100 % desde hace semanas, aunque nadie reporta errores. Explica por qué es normal que el temporal "siempre esté lleno", qué vistas usarías para conocer el uso real y cuándo sí sería un problema.

## 4. Liberar espacio

Para cada objetivo, elige la operación adecuada y explica su efecto sobre las extensiones:

a) Vaciar una tabla de staging y liberar todas sus extensiones salvo la inicial.
b) Liberar las extensiones por encima de la HWM que nunca se usaron.
c) Reducir un archivo de datos de 200 GB del que solo se usa el 20 %, pero con un segmento ocupando el final.
d) Recuperar el espacio de tablas borradas que siguen ocupando espacio.

Compara al final cómo crece una relación en PostgreSQL frente a un segmento en Oracle.
