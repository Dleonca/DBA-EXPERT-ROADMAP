# Actividad práctica — Semana 67, Día 3: Disponibilidad

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S67D3_DISPONIBILIDAD.md`).

## 1. Calcular disponibilidad

Una aplicación depende en serie de: balanceador (99,99 %), pooler (99,95 %), clúster de base de datos (99,95 %) y DNS interno (99,99 %). Calcula la disponibilidad compuesta aproximada, traduce el resultado a minutos de indisponibilidad al año e identifica el eslabón débil. Después, explica cómo cambia el cálculo si el pooler se duplica con redundancia independiente y qué condición debe cumplirse para que la redundancia sea efectiva.

## 2. SLI, SLO y presupuesto de errores

Define un SLI orientado al usuario y un SLO para la base de datos de un sistema de pedidos, explica cómo se mide y qué es el presupuesto de errores. Explica la relación entre MTBF, MTTR y disponibilidad, y qué componentes del tiempo de indisponibilidad de un failover (detección, decisión, promoción, reconexión de clientes, DNS) atacarías primero para reducir el MTTR.

## 3. CAP y PACELC

Un clúster Patroni se reparte entre dos centros de datos sin testigo. Explica qué debe elegir durante una partición según CAP (consistencia o disponibilidad) y qué implica cada opción. Aplica PACELC para explicar qué se sacrifica en funcionamiento normal con replicación síncrona entre centros. Propón un diseño con dominios de fallo y testigo.

## 4. Diseño y errores frecuentes

a) Diseña el modo de degradación a solo lectura de una aplicación cuando el primario no está disponible.
b) Explica la diferencia entre indisponibilidad planificada y no planificada, y cómo minimizarías la planificada.
c) Explica por qué las réplicas no corrigen errores de software, datos o humanos.
d) Explica por qué la disponibilidad media puede ocultar problemas de latencia y cómo influyen los percentiles.
e) Enumera errores frecuentes del material.
