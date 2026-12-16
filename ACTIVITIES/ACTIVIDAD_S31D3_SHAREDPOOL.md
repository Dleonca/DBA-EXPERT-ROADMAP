# Actividad práctica — Semana 31, Día 3: Shared pool

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S31D3_SHARED_POOL.md`).

## 1. Inundación por literales

Una aplicación ejecuta `SELECT * FROM clientes WHERE id = 1234`, `... WHERE id = 1235`, etc., con miles de valores por minuto. `parse count (hard)` es de cientos por segundo y aparece `ORA-04031` de vez en cuando.

Explica qué ocurre en la *shared pool* (análisis duro, *heaps*, fragmentación), cómo lo demostrarías con `FORCE_MATCHING_SIGNATURE` y qué solución definitiva pedirías. Evalúa `CURSOR_SHARING = FORCE` como medida y en qué condiciones lo aceptarías.

## 2. Leer `ORA-04031`

Describe qué información del mensaje y de las vistas analizarías para diagnosticar un `ORA-04031` (nombre de la asignación, subpool, memoria libre por subpool, área reservada) y clasifica estas causas posibles con la acción de cada una: literales, *shared pool* pequeña, área reservada insuficiente, error conocido corregido por parche.

## 3. Esperas de la *library cache*

Para cada espera, explica la causa y la acción:

a) `cursor: pin S wait on X` masivo justo después de un despliegue en hora punta.
b) `library cache pin` al recompilar un paquete que usan cientos de sesiones.
c) `cursor: pin S` sobre una consulta que se ejecuta 50.000 veces por segundo.
d) `row cache lock` del tipo `dc_sequences`.
e) Un cursor con 900 hijos en `V$SQLAREA.VERSION_COUNT`.

## 4. Prácticas peligrosas y comparación

a) Evalúa: ejecutar `ALTER SYSTEM FLUSH SHARED_POOL` en producción para "liberar memoria"; consultar `X$KSMSP`; activar la *result cache* sobre una tabla de saldos muy modificada; dejar `SESSION_CACHED_CURSORS` bajo en una aplicación que reanaliza continuamente.
b) Compara la caché de planes y del diccionario de Oracle con la de PostgreSQL y qué riesgo característico tiene cada modelo.
