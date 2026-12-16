# Actividad práctica — Semana 23, Día 3: AWR conceptos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S23D3_AWR.md`).

## 1. ¿Podemos usar AWR?

Tres bases distintas de la empresa:

- Base A: Enterprise Edition con Diagnostics Pack contratado.
- Base B: Enterprise Edition sin ningún paquete de gestión.
- Base C: Standard Edition.

Para cada una, decide qué herramienta de historial de rendimiento usarías, qué valor de `CONTROL_MANAGEMENT_PACK_ACCESS` esperarías y qué consecuencias tiene consultar `DBA_HIST_*` donde no corresponde (incluida la vista que registra ese uso).

## 2. Configuración

El cierre contable de fin de mes provoca picos de 10–15 minutos. AWR tiene la configuración por defecto (retención de 8 días, intervalo de una hora) y el negocio quiere comparar el cierre de este mes con el del mes anterior.

Propón la configuración de retención e intervalo, qué línea base crearías, cuándo tomarías instantáneas manuales y qué vigilarías en el tablespace donde se guarda AWR. Justifica cada decisión.

## 3. Elegir el intervalo del informe

Indica si cada informe tiene sentido y, si no, cómo lo plantearías:

a) Un informe de 24 horas para analizar una lentitud que duró 20 minutos.
b) Un informe entre dos instantáneas con un reinicio de la instancia entre ellas.
c) Un informe de la hora exacta del incidente comparado con la misma hora de la línea base.
d) Un informe que concluye "todo está bien porque el *buffer cache hit ratio* es del 99 %".

## 4. Leer un informe y ADDM

Describe el orden en que leerías un informe AWR para encontrar la causa de un problema (qué secciones y qué buscas en cada una), y explica cómo tratarías los hallazgos de ADDM: qué harías antes de aplicar una recomendación y por qué no se aplican "a ciegas". Compara en dos o tres líneas qué tendrías en PostgreSQL para cubrir la misma necesidad.
