# Actividad práctica — Semana 30, Día 4: Freeze

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S30D4_FREEZE.md`).

## 1. Decisiones de congelamiento

Explica cómo se calculan `FreezeLimit` y `MultiXactCutoff`, y cómo decide `VACUUM` si congela una tupla y, desde la 16, una página completa (congelamiento oportunista). Indica qué relación tiene esa decisión con las imágenes completas del WAL y qué bloquea todo el congelamiento.

## 2. Ajuste según la carga

Decide la configuración de congelamiento (a nivel de tabla) para cada patrón y justifica:

a) Tabla de eventos de solo inserción que nunca se modifica.
b) Tabla OLTP de cuentas que se actualiza constantemente.
c) Base con un consumo de XID muy alto donde los vacíos forzosos llegan a menudo.
d) Un DBA propone `vacuum_freeze_min_age = 0` para todo el servidor.

## 3. Leer los indicadores

Interpreta estas líneas del registro de autovacuum y di qué concluyes:

a) `frozen: 120000 pages from table (85%) had 9000000 tuples frozen`.
b) `new relfrozenxid: ..., which is 0 XIDs ahead of previous value`.
c) `automatic aggressive vacuum of table ...` cada pocas horas en la misma tabla.

Indica qué fuentes adicionales usarías para medir la proporción *all-frozen* y el WAL dedicado al congelamiento.

## 4. Versiones y comparación

a) Explica qué aporta el cálculo exacto de `relfrozenxid` (15+) y el congelamiento anticipado (18), y qué harías en una versión anterior a la 18 para obtener un efecto parecido.
b) Explica por qué congelar las filas bloqueadas por varias transacciones (MultiXact) es costoso.
c) Explica por qué Oracle no necesita congelamiento.
