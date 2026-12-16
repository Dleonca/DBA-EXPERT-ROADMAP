# Actividad práctica — Semana 59, Día 5: Recuperación de pods

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S59D5_RECUPERACION_DE_PODS.md`).

## 1. Capas de recuperación

Clasifica cada fallo según la capa de recuperación (Pod, nodo, volumen, instancia de base de datos, error lógico, desastre) y describe la respuesta esperada del operador y la acción del DBA:

a) Se elimina por error el Pod primario.
b) El nodo del primario deja de responder y el Pod queda en `Terminating`.
c) El volumen de WAL de una réplica se llena.
d) Una réplica queda corrupta y debe reconstruirse.
e) Un `DELETE` masivo erróneo en producción.
f) Se pierde la región completa.

## 2. Nodo caído

Para el caso b) del punto 1, explica por qué el Pod se queda en `Terminating`, por qué no debes forzar su eliminación sin confirmar que el primario anterior está detenido, cómo usarías el aislamiento (fencing) y qué harías después para recuperar la redundancia. Explica qué cambia si el volumen era local.

## 3. Reincorporación y riesgos

a) Explica cómo se reincorpora un antiguo primario y qué requisito tiene `pg_rewind`.
b) Explica por qué una startup probe corta puede impedir una recuperación tras una caída larga.
c) Explica qué ocurre con la promoción automática si aíslas el primario para investigarlo.
d) Explica de qué depende el failover en CloudNativePG y en Patroni.

## 4. Runbooks y pruebas

a) Diseña la lista de runbooks específicos de Kubernetes para un clúster PostgreSQL (al menos seis).
b) Diseña una prueba controlada de eliminación del Pod primario: qué medirías (tiempo, pérdida de datos) y cómo.
c) Define las métricas de recuperación que seguirías.
d) Explica qué acciones podrían causar daño durante una recuperación y cómo evitarlas.
