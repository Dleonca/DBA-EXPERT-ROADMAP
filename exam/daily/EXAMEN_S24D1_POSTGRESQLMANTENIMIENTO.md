# Examen diario — Semana 24, Día 1: PostgreSQL mantenimiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 24, Día 1: *PostgreSQL mantenimiento*), `FUNDAMENTALS/S24D1_MANTENIMIENTO_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de planificación y operación):**
  - Clasificación de las tareas (automáticas, periódicas, por evento, de ciclo de vida).
  - Tareas que van más allá de autovacuum (estadísticas, secuencias, XID/MultiXact, horizonte, integridad, extensiones, versiones, particiones, copias).
  - Intercalaciones y cambios de `glibc`; agotamiento de secuencias y tipos.
  - Calendario de mantenimiento; componentes de un programa (inventario, *runbooks*, ventanas, indicadores).
  - Preparación de una intervención con impacto; `lock_timeout` en el mantenimiento.
  - Comprobación de salud y umbrales orientativos; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `REINDEX` en detalle → Semana 24, Día 2; vacuum avanzado → Día 3; bloat → Día 4; logs → Día 5.
  - Mantenimiento de Oracle → Semana 25; procedimientos operativos comparados → Semana 26.
  - *Wraparound* en profundidad → Semana 28.
  - Copias y pruebas de restauración → Semanas 40, 41 y 52; actualización mayor con `pg_upgrade` → Semana 64.
  - Particionamiento → Semana 68.

---

## Sección teórica

1. Clasifica las tareas de mantenimiento en cuatro tipos, con un ejemplo de cada uno y quién la ejecuta.

2. ¿Por qué autovacuum no basta como programa de mantenimiento? Menciona cinco tareas que quedan fuera de su alcance y el riesgo de omitirlas.

3. Explica el riesgo de una actualización de `glibc` para los índices sobre texto. ¿Cómo lo detecta PostgreSQL y en qué orden se corrige?

4. ¿Por qué puede fallar una inserción por agotamiento aunque la secuencia sea `bigint`? ¿Por qué hay que planificar la corrección con meses de antelación?

5. ¿Por qué instalar el paquete nuevo de una extensión no basta para actualizarla?

6. ¿Qué elementos retienen el horizonte de limpieza y deben revisarse en el mantenimiento?

7. Explica por qué `lock_timeout` es imprescindible en una operación de mantenimiento que necesita un bloqueo fuerte.

8. ¿Qué debe contener un *runbook* y qué otros componentes forman un programa de mantenimiento?

9. ¿Por qué deben ejecutarse las comprobaciones de integridad (`amcheck`, sumas de verificación) con más frecuencia que la caducidad de las copias?

---

## Sección práctica

**Ejercicio 1. Calendario.** Asigna una frecuencia razonable a cada tarea y justifícala:

a) Revisar secuencias próximas al máximo.
b) `ANALYZE` tras la carga nocturna.
c) Verificación de integridad con `amcheck`.
d) Aplicar la última versión menor.
e) Prueba completa de restauración.
f) Vigilar la edad de XID y los *slots* inactivos.
g) Planificar la actualización mayor.

**Ejercicio 2. Comprobación de salud.** Una revisión devuelve estos datos. Interpreta cada uno e indica la acción y su prioridad:

a) `age(datfrozenxid)` = 910 millones.
b) Un *slot* de replicación con `active = false` desde hace nueve días.
c) Dos filas en `pg_index` con `indisvalid = false`.
d) `last_value` de una secuencia = 1.610.000.000, que alimenta una columna `integer`.
e) Aviso de *collation version mismatch* al conectar.
f) Una transacción preparada de hace tres semanas en `pg_prepared_xacts`.

**Ejercicio 3. Preparar una intervención.** Se va a reconstruir una tabla de 300 GB en un servidor con dos réplicas.

a) ¿Qué estimarías antes y cómo?
b) Enumera las comprobaciones previas.
c) ¿Cómo limitarías el impacto durante la ejecución?
d) ¿Qué verificarías al terminar?
e) La operación queda esperando un bloqueo y la aplicación deja de responder. Explica qué ha ocurrido y cómo debió evitarse.

**Ejercicio 4. Actualización del sistema operativo.** Se va a pasar de una distribución con `glibc` 2.17 a otra con 2.34.

a) ¿Por qué debe tratarse como un cambio de base de datos?
b) ¿Qué síntomas aparecerían si no se hace nada?
c) Describe el procedimiento de corrección.
d) ¿Qué ocurre si el primario y las réplicas tienen versiones distintas de `glibc`?
e) ¿Qué elección de proveedor de intercalación reduciría este riesgo en clústeres nuevos?

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Limpieza de versiones de filas.
b) Estadísticas automáticas.
c) Riesgo de agotamiento de identificadores de transacción.
d) Reconstrucción de índices.
e) Aplicación de parches.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Automáticas (autovacuum, el servidor), periódicas (reindex, `amcheck`, trabajos programados), por evento (`ANALYZE` tras cargas, procedimientos del DBA), de ciclo de vida (versiones, certificados, planificación). |
| T2 | P. ej.: secuencias (inserciones fallidas), padres particionados sin `ANALYZE` (malos planes), intercalación (índices incorrectos), extensiones, versiones menores (errores y vulnerabilidades), particiones futuras, integridad, copias no probadas. |
| T3 | Cambia el orden del texto: índices ordenados con reglas antiguas, búsquedas que no encuentran filas y duplicados en claves únicas. Lo detecta por la versión registrada y avisa. Primero `REINDEX`, después `REFRESH COLLATION VERSION`. |
| T4 | El límite es el del tipo de la **columna** (`integer`). Pasar a `bigint` reescribe la tabla y sus índices. |
| T5 | El paquete instala archivos en el servidor; los objetos SQL de cada base se actualizan con `ALTER EXTENSION … UPDATE`. |
| T6 | Transacciones largas o `idle in transaction`, *slots* inactivos y transacciones preparadas. |
| T7 | Mientras espera, todas las consultas posteriores se encolan detrás. Con `lock_timeout` abandona y se reintenta. |
| T8 | Comprobaciones previas, órdenes, verificación y vuelta atrás. Además: inventario, automatización, ventanas, registro de intervenciones, comprobación de salud, indicadores. |
| T9 | Para detectar la corrupción mientras aún exista una copia sana y antes de que se propague a todas. |
| P1 | a) Semanal. b) Diaria, integrada en la carga. c) Mensual o por rotación de tablas. d) Trimestral, tras pruebas. e) Trimestral. f) Continua. g) Anual o según el soporte (5 años). Se acepta otra frecuencia bien justificada. |
| P2 | a) Alta: por encima de lo recomendado; buscar qué retiene el horizonte y vaciar las tablas más antiguas. b) Alta: retiene WAL (y horizonte); eliminarlo si no se justifica. c) Media: eliminar o reconstruir. d) Alta: ~75 % de 2.147 M; planificar el paso a `bigint`. e) Alta: `REINDEX` de los índices afectados y `REFRESH`. f) Alta: confirmarla o revertirla. |
| P3 | a) Duración (prueba con datos reales), espacio (tamaño del objeto) y WAL. b) Copia válida, espacio, réplicas al día, sin transacciones largas ni otros trabajos. c) `lock_timeout`, operaciones concurrentes, límites de coste, por partes. d) Resultado, sin índices inválidos, réplicas al día, rendimiento. e) Una transacción larga retenía la tabla y las demás consultas se encolaron: `lock_timeout` y comprobar transacciones antes. |
| P4 | a) Cambia el orden de los índices de texto. b) Filas que no se encuentran y duplicados en únicas. c) `REINDEX` de los índices de texto y `ALTER DATABASE … REFRESH COLLATION VERSION`. d) Los índices creados con un orden se leen con otro: resultados incorrectos en la réplica. e) `builtin` (17+) o ICU, con sus matices de versión. |
| P5 | a) `VACUUM` frente a *undo* que caduca. b) Por umbral frente a tarea en ventanas. c) XID y MultiXact de 32 bits frente a SCN de 48 bits. d) Más frecuente frente a rara. e) Menores acumulativas frente a RU con `datapatch`. |
