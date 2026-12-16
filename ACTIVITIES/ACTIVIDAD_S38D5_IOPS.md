# Actividad práctica — Semana 38, Día 5: IOPS

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S38D5_IOPS.md`).

## 1. Requisitos de almacenamiento

Un proveedor ofrece "un volumen de 100.000 IOPS". Explica por qué ese dato solo no basta y qué cuatro magnitudes pedirías para evaluarlo. Relaciona IOPS, tamaño de E/S, caudal, latencia y profundidad de cola con un ejemplo numérico propio.

## 2. Patrones de E/S

Para cada operación de la base de datos, indica su patrón de E/S (aleatoria, secuencial, sincronizada; tamaño típico) y la métrica de almacenamiento más importante:

a) Lecturas por índice en OLTP.
b) Escritura del WAL o del *redo* en cada `COMMIT`.
c) Recorrido completo de una tabla grande.
d) Escrituras del *checkpoint* o de DBWn.
e) Copias de seguridad.

## 3. Medir con `fio`

Diseña tres pruebas `fio` (descritas en palabras: tipo de acceso, tamaño de bloque, profundidad de cola, opciones clave) para imitar: lecturas aleatorias de datos, escrituras sincronizadas tipo WAL y una mezcla de lectura y escritura. Después, explica qué error comete cada una de estas pruebas:

a) Sin E/S directa y con un archivo de 2 GB en un servidor de 128 GB de RAM.
b) Solo con profundidad de cola 64.
c) Bloques de 4 KB para una base con bloques de 8 KB.
d) Ejecutada sobre el volumen de datos de producción.

## 4. Reducir antes de comprar

Una base requiere, según el equipo de sistemas, triplicar las IOPS contratadas. Antes de aceptar, propone al menos cinco medidas del material para reducir la E/S y explica el efecto de cada una. Indica qué métricas de PostgreSQL y de Oracle usarías para dimensionar las IOPS reales necesarias y qué limitación de la nube podría hacer inútil un volumen más rápido.
