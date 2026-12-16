# Actividad práctica — Semana 24, Día 3: Vacuum avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S24D3_VACUUM_AVANZADO.md`).

## 1. El autovacuum que no termina

La tabla `transacciones` (2 TB, millones de actualizaciones diarias) tiene un autovacuum en curso desde hace 30 horas. En el registro aparecen líneas con "dead but not yet removable" y, días atrás, varios "canceling autovacuum task". La consulta en `pg_stat_activity` termina en `(to prevent wraparound)`.

Diagnostica qué indica cada señal, enumera las posibles causas de que el vacío no termine (según el material) y propone un plan de acción ordenado.

## 2. Estrategia de congelamiento

Una carga histórica insertó 3.000 millones de filas en tablas que casi no se modifican después. Explica qué ocurrirá meses más tarde si no se hace nada, qué harías justo después de la carga y cómo escalonarías los congelamientos para evitar una "tormenta". Indica qué vigilarías además de la edad de XID.

## 3. Primario y réplicas

En la réplica de informes se ejecutan consultas de 3 horas que se cancelan con conflictos de recuperación. El equipo propone activar `hot_standby_feedback` sin más.

Analiza las consecuencias de esa propuesta en el primario, qué complemento añadirías y qué papel juega el truncado al final de `VACUUM` en estas cancelaciones (y cómo lo desactivarías por tabla).

## 4. Casos especiales

Para cada caso, explica el problema y la acción adecuada:

a) Una tabla particionada padre nunca tiene estadísticas y los planes sobre ella son malos.
b) La base usa objetos grandes y el espacio crece aunque la aplicación borra las filas que los referenciaban.
c) La edad de MultiXact crece rápidamente en una tabla con muchas claves foráneas y bloqueos compartidos.
d) Un servidor en la versión 15 con `autovacuum_work_mem` de 64 MB hace varias pasadas de índices en cada vacío de las tablas grandes.
e) Una tabla de 5.000 millones de filas usa el factor de escala proporcional por defecto.
