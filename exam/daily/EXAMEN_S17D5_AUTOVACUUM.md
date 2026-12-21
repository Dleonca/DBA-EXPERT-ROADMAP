# Examen diario — Semana 17, Día 5: Autovacuum

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 17, Día 5: *Autovacuum*), `FUNDAMENTALS/S17D5_AUTOVACUUM.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y ajuste):**
  - Arquitectura (lanzador, trabajadores, prioridad de las bases, requisitos `autovacuum` y `track_counts`).
  - Fórmulas de activación (filas muertas, inserciones, `ANALYZE`, prevención del reinicio circular).
  - Control de coste y su reparto entre trabajadores; capacidad teórica con los valores por defecto.
  - Parámetros por tabla (incluidos los `toast.`).
  - Cancelación por conflictos de bloqueo; vacío para prevenir el reinicio circular no cancelable.
  - Tablas particionadas, temporales y TOAST.
  - Decisión del lanzador; trabajo del trabajador en una base; parámetros globales y su contexto.
  - Ejemplo de cálculo; por qué autovacuum "no da abasto"; interacción con la carga.
  - Metodología de ajuste; patrones de carga y ajustes; antipatrones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Monitoreo con vistas de estadísticas en profundidad → Semana 22.
  - Mantenimiento, bloat y reindex en producción → Semana 24.
  - MVCC profundo y *wraparound* → Semana 28; autovacuum interno y *freeze troubleshooting* → Semana 30.
  - Pruebas de carga → Semana 38.
  - Particionamiento → Semana 68.

---

## Sección teórica

1. Describe la arquitectura de autovacuum: lanzador y trabajadores. ¿Cómo reparte el lanzador las visitas entre las bases y cuáles tienen prioridad?

2. Escribe las fórmulas de activación del VACUUM por filas muertas, del VACUUM por inserciones y del `ANALYZE`, con sus valores por defecto.

3. ¿Por qué es importante el vacío por inserciones (13+) para las tablas de solo inserción?

4. ¿Cuándo se lanza un vacío para prevenir el reinicio circular? ¿Qué particularidad tiene respecto a la desactivación de autovacuum y a los conflictos de bloqueo?

5. Explica cómo se reparte `autovacuum_vacuum_cost_limit` entre los trabajadores. ¿Por qué aumentar los trabajadores sin subir el límite no acelera la limpieza total?

6. ¿Qué parámetros de autovacuum pueden fijarse por tabla y cómo se aplican a la tabla TOAST?

7. ¿Cuándo se cancela un trabajador de autovacuum y qué consecuencia tiene en tablas con DDL frecuente?

8. ¿Cómo trata autovacuum las particiones, la tabla particionada, las tablas temporales y las TOAST?

9. ¿Por qué una tabla enorme puede bloquear el trabajo de autovacuum en las demás? ¿Qué se ajusta en consecuencia?

---

## Sección práctica

**Ejercicio 1. Cálculo.** La tabla `ventas.pedido` tiene 50 millones de filas y recibe 2 millones de actualizaciones diarias, con los valores por defecto.

a) Calcula el umbral de VACUUM y de `ANALYZE`.
b) ¿Cada cuánto actuaría autovacuum y con cuántas versiones muertas?
c) ¿Qué efectos tendría entretanto?
d) Propón parámetros por tabla y calcula el nuevo umbral.
e) ¿Qué ajuste de `ANALYZE` aplicarías si la tabla tiene una clave de fecha creciente?

**Ejercicio 2. Diagnóstico.** Indica la causa probable y el ajuste:

a) `n_dead_tup` crece sin parar y `last_autovacuum` es de hace una semana.
b) Autovacuum trabaja horas en una tabla sin terminar.
c) Autovacuum termina, pero `n_dead_tup` apenas baja.
d) El registro muestra `canceling autovacuum task` en la misma tabla cada noche.
e) Los tres trabajadores están siempre ocupados con tablas grandes.
f) Una tabla de solo inserción recibe periódicamente un vacío "to prevent wraparound" muy largo.

**Ejercicio 3. Patrones.** Propón el ajuste para cada patrón y justifícalo:

a) Una tabla de cola con inserciones y borrados constantes de pocas filas.
b) Una tabla de 2 TB muy actualizada.
c) Una tabla de eventos de solo inserción.
d) Particiones mensuales en las que solo la actual recibe cambios.
e) Un clúster con 300 bases de inquilinos pequeñas.
f) Una tabla de contadores pequeña y muy actualizada.

**Ejercicio 4. Capacidad y control de coste.** Analiza:

a) ¿Cuál es la capacidad teórica de autovacuum con los valores por defecto para páginas en caché, leídas y ensuciadas?
b) ¿Por qué esos valores suelen ser bajos en almacenamiento moderno?
c) ¿Cómo aumentarías la capacidad sin afectar a la carga en horas punta?
d) ¿Cómo darías más capacidad solo a una tabla crítica?
e) ¿Qué contexto tienen `autovacuum_max_workers` y `autovacuum_freeze_max_age`, y qué cambió en la versión 18?

**Ejercicio 5. Metodología y antipatrones.** Analiza:

a) Describe los ocho pasos de la metodología de ajuste.
b) ¿Por qué el segundo paso es eliminar retenciones del horizonte?
c) Explica por qué cada uno de estos es un antipatrón: desactivar autovacuum por rendimiento; sustituirlo por un VACUUM nocturno; subir trabajadores sin subir el límite; ajustar solo globalmente.
d) ¿Cómo coordinarías una carga por lotes con `TRUNCATE` para que no cancele autovacuum?
e) ¿Qué verificarías para confirmar que el ajuste funciona?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El lanzador visita cada base una vez por naptime (repartido entre las bases) y arranca trabajadores (máx. max_workers en el clúster) que procesan las tablas. Prioridad para las bases con riesgo de wraparound. |
| T2 | n_dead_tup > 50 + 0,2×reltuples; n_ins_since_vacuum > 1000 + 0,2×reltuples; n_mod_since_analyze > 50 + 0,1×reltuples. |
| T3 | Sin él nunca acumularían muertas: no se marcarían visibles (sin index-only scans) ni se congelarían hasta el vacío de wraparound. |
| T4 | age(relfrozenxid) > freeze_max_age (200 M) o mxid > 400 M; se lanza aunque autovacuum esté desactivado y no se cancela por conflictos. |
| T5 | El límite se reparte entre los trabajadores activos con valores globales: más trabajadores = cada uno más lento. |
| T6 | Umbrales, inserciones, analyze, coste, freeze, log, truncate, index_cleanup, enabled; con el prefijo toast. |
| T7 | Cuando otra sesión espera un bloqueo incompatible más de deadlock_timeout; la tabla puede no limpiarse nunca y llegar al vacío de wraparound. |
| T8 | Particiones individuales; el padre no se analiza (ANALYZE manual); temporales inaccesibles (manual); TOAST con la principal o por sus propios umbrales. |
| T9 | Un trabajador ocupado horas; varias tablas así ocupan todos los huecos: más trabajadores (con límite) y umbrales y coste por tabla. |
| P1 | a) 10.000.050 y 5.000.050. b) Cada ~5 días con ~10 M muertas (analyze cada ~2,5 días). c) Hinchazón y planes peores. d) scale_factor 0,01 → 500.050 (~6 h). e) analyze_scale_factor bajo por tabla o ANALYZE programado. |
| P2 | a) Umbral alto o trabajadores ocupados: umbral por tabla. b) Coste bajo, índices, memoria de TID: subir el límite y la memoria. c) Horizonte retenido. d) Conflictos con DDL o LOCK: reprogramar, VACUUM manual. e) Más trabajadores y límite, umbrales por tabla. f) Umbral de inserciones o congelamiento anticipado, particionamiento. |
| P3 | a) scale 0 con threshold fijo y límite alto. b) Escala 0,005–0,02, coste propio, más memoria. c) Umbral de inserciones, freeze anticipado, particiones. d) VACUUM FREEZE de las antiguas una vez y ANALYZE del padre. e) Menor naptime y más trabajadores. f) Umbral fijo bajo y fillfactor para HOT. |
| P4 | a) ~800 MB/s en caché, ~400 MB/s leídas, ~40 MB/s ensuciadas. b) SSD/NVMe soportan mucho más. c) Subir el límite (1000–2000) observando la latencia. d) autovacuum_vacuum_cost_limit por tabla (fuera del reparto). e) Ambos postmaster; en la 18 max_workers se recarga dentro de autovacuum_worker_slots. |
| P5 | a) Medir → eliminar retenciones → umbrales por tabla → límite de coste → trabajadores → memoria → revisar cancelaciones → verificar. b) Sin eso el VACUUM no puede eliminar versiones aunque se ajuste. c) Hinchazón y wraparound inevitable; hinchazón diurna y carga concentrada; sin ganancia total; las grandes siguen mal servidas. d) Coordinar horarios y VACUUM manual tras la carga. e) Evolución de n_dead_tup, tamaño de las tablas y edades de congelamiento. |
