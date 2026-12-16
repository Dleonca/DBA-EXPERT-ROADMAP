# Actividad práctica — Semana 32, Día 5: Execution plans

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S32D5_EXECUTION_PLANS.md`).

## 1. Leer un plan real

Describe, en orden, el método que seguirías para leer un plan real complejo de 40 líneas: cómo lo obtienes, qué revisas en `Note`, cómo localizas dónde salta el tiempo, cómo comparas estimado y real (y por qué multiplicas por `Starts`), qué buscas en los filtros de índice, en las particiones, en el paralelismo y en el uso de memoria y temporal.

## 2. Interpretar hallazgos

Explica qué indica cada hallazgo y qué harías:

a) Una subconsulta escalar con `Starts = 3.000.000`.
b) Una operación `PARTITION RANGE ALL` sobre una tabla particionada por fecha cuando la consulta filtra por un día.
c) Un `BROADCAST` de una tabla grande en un plan paralelo, con sesgo en la distribución.
d) `Used-Tmp` de 40 GB en una unión por *hash*.
e) El valor *hash* del plan de una consulta crítica cambió anoche.

## 3. Regresión de plan

Una consulta crítica pasó de 1 segundo a 10 minutos tras un cambio de plan. Describe el procedimiento del material: cómo confirmas el cambio, cómo comparas los dos planes, cómo restauras rápido el plan bueno y cómo diagnosticas después la causa. Explica cómo aplica el optimizador una línea base y cómo evolucionarías los planes nuevos no aceptados.

## 4. Elegir el mecanismo

Para cada situación, elige entre línea base, parche SQL, perfil SQL o indicación en el código, y justifica considerando también la licencia:

a) Se necesita fijar un plan conocido de una consulta de una aplicación de terceros.
b) Se quiere añadir una indicación concreta a una sentencia sin cambiar el código.
c) La empresa no tiene Tuning Pack.
d) Existen *stored outlines* heredados de versiones antiguas.

Compara al final la gestión de planes de Oracle con lo disponible en PostgreSQL.
