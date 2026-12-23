# Examen diario — Semana 30, Día 1: Vacuum interno

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 30, Día 1: *Vacuum interno*), `FUNDAMENTALS/S30D1_VACUUM_INTERNO.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Límites calculados al inicio y modos normal, agresivo y de emergencia.
  - Primera pasada del *heap*, bloqueo de limpieza, poda de la página.
  - Almacén de identificadores muertos y su evolución.
  - Limpieza de índices, borrado y reciclado de páginas B-tree, paralelismo.
  - Segunda pasada, truncado y tareas finales.
  - Control de coste; `VACUUM FULL` por dentro; fases de progreso.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lanzador y trabajadores de autovacuum → Semana 30, Día 2; dinámica de la hinchazón → Día 3; decisión de congelar → Día 4; diagnóstico → Día 5.
  - Estructura de los índices en profundidad → Semana 35.
  - Conflictos en réplicas en la práctica → Semana 44.
  - Uso básico y avanzado de `VACUUM` (Semanas 17 y 24) y mapa de visibilidad (Semana 28) se dan por conocidos.

---

## Sección teórica

1. ¿Qué se decide antes de leer la primera página? ¿Por qué las filas que mueren durante la ejecución no se eliminan en ella?

2. ¿Qué diferencia a un vacío agresivo de uno normal y qué permite?

3. ¿Qué es el bloqueo de limpieza y qué hace `VACUUM` si no lo consigue?

4. ¿Por qué el puntero de una tupla muerta no puede quedar libre directamente en la primera pasada?

5. Explica por qué son necesarias dos pasadas por el *heap* y una intermedia por los índices. ¿Cuándo se ahorra parte del trabajo?

6. ¿Qué cambió en la versión 17 en el almacén de identificadores muertos y qué efecto tiene en la duración?

7. ¿Por qué una página de índice vacía suele reutilizarse solo tras un `VACUUM` posterior?

8. ¿Por qué el truncado final necesita un bloqueo más fuerte y qué hace para no perjudicar a las demás sesiones?

9. Describe `VACUUM FULL` por dentro y explica por qué necesita tanto espacio.

---

## Sección práctica

**Ejercicio 1. Calcular pasadas.** Una tabla tiene 500 millones de tuplas muertas y seis índices. El servidor es la versión 16 (6 bytes por identificador).

a) Con `maintenance_work_mem = 256MB`, ¿cuántos identificadores caben y cuántas pasadas de índices harán falta?
b) ¿Y con 1 GB? ¿Mejoraría con 4 GB?
c) ¿Cuántos recorridos completos de índice supone cada caso?
d) ¿Qué columna del progreso lo confirmaría?
e) ¿Qué ocurriría en la versión 17?

**Ejercicio 2. Seguir una página.** Una página contiene: A, tupla viva y visible para todos; B, versión muerta no HOT (borrador anterior al horizonte); C, raíz HOT muerta con versión viva D en la misma página; E, borrada por una transacción posterior al horizonte.

a) Indica el estado de cada puntero tras la primera pasada.
b) ¿Qué identificadores van al almacén?
c) ¿Qué cambia tras la segunda pasada?
d) ¿Puede marcarse la página como visible para todos? ¿Por qué?
e) ¿Qué habría pasado si otra sesión mantuviera fijada la página?

**Ejercicio 3. Interpretar el progreso.** `pg_stat_progress_vacuum` muestra, a lo largo de una hora:

```text
10:00  scanning heap       heap_blks_scanned 40%   index_vacuum_count 0
10:15  vacuuming indexes   heap_blks_scanned 61%   index_vacuum_count 0
10:50  vacuuming heap      heap_blks_scanned 61%   index_vacuum_count 1
11:00  scanning heap       heap_blks_scanned 64%   index_vacuum_count 1
```

a) Explica qué ha ocurrido y por qué el recorrido se detuvo al 61 %.
b) ¿Qué fase consume más tiempo?
c) ¿Qué sucederá probablemente antes de terminar?
d) Propón dos mejoras.
e) ¿Es útil `VACUUM (PARALLEL 4)` aquí? ¿Qué paraleliza exactamente?

**Ejercicio 4. Control de coste.** Con `vacuum_cost_limit = 200` y espera de 2 ms:

a) ¿Cuántas unidades de coste puede consumir por segundo, aproximadamente?
b) Una tabla de 100 GB se lee fuera de caché (coste 2) y se ensucia el 40 % de las páginas (coste 20). ¿Cuánto coste supone y cuánto duraría como mínimo la parte del *heap*?
c) ¿Qué factor domina, leer o ensuciar?
d) ¿Se aplica este control a un `VACUUM` manual con la configuración por defecto?
e) ¿Qué ocurre con el control en modo de emergencia?

**Ejercicio 5. Explicar comportamientos.** Indica la causa:

a) Tras un `VACUUM`, el archivo no se reduce aunque se borró el 90 % de las filas.
b) El registro muestra `index scan bypassed`.
c) En una réplica se cancelan consultas cuando `VACUUM` termina en el primario.
d) `VACUUM VERBOSE` muestra 40.000 páginas de índice borradas y solo 300 reutilizables.
e) `VACUUM FULL` no reduce la tabla mientras un informe sigue abierto.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Horizonte, límites de congelamiento y modo. El horizonte se fija al inicio: lo que muere después no es anterior a él. |
| T2 | Recorre todas las páginas no *all-frozen*, no solo las que no son *all-visible*: permite avanzar `relfrozenxid`. |
| T3 | Exclusivo y sin otros *pins*. El normal procesa la página de forma reducida, sin podar; el agresivo espera si debe congelarla. |
| T4 | Los índices aún apuntan a él: si se reutilizara, llevarían a otra fila. Queda `LP_DEAD`. |
| T5 | Recoger muertos → quitar entradas de índice → liberar punteros. Se omiten índices si hay muy pocas páginas con punteros muertos (~2 %) o solo se podaron cadenas HOT. |
| T6 | Estructura compacta sin el tope de 1 GB: normalmente una sola pasada de índices. |
| T7 | Alguna transacción podría estar llegando a ella: se recicla cuando su XID de seguridad queda detrás del horizonte. |
| T8 | Cambia el final del archivo: `ACCESS EXCLUSIVE`, intentado durante poco tiempo, y se suspende si alguien espera. |
| T9 | Copia las tuplas visibles a un archivo nuevo, reconstruye los índices e intercambia; ambos juegos coexisten hasta la confirmación. |
| P1 | a) ≈ 44,7 millones; 12 pasadas. b) ≈ 179 millones; 3. No: máximo de 1 GB hasta la 16. c) 72 frente a 18. d) `index_vacuum_count`. e) Probablemente una pasada: 6 recorridos. |
| P2 | a) A normal; B `LP_DEAD`; C redirección a D; D normal; E normal (aún no eliminable). b) Solo B. c) B pasa a `LP_UNUSED`. d) No: E no es visible para todos. e) Procesado reducido, sin podar, en un vacío normal. |
| P3 | a) El almacén se llenó: hubo que limpiar índices y *heap* antes de continuar. b) La limpieza de índices (35 minutos). c) Al menos otra pasada de índices al terminar. d) Más memoria (hasta 1 GB) o la versión 17; eliminar índices sin uso; vacíos más frecuentes. e) Sí: reparte los índices entre trabajadores; el *heap* no se paraleliza. |
| P4 | a) ≈ 100.000. b) 13,1 millones de páginas × (2 + 0,4 × 20) ≈ 131 millones de unidades: ≈ 1.310 s ≈ 22 min, sin contar índices ni la segunda pasada. c) Ensuciar (8 de cada 10 unidades). d) No: `vacuum_cost_delay` es 0. e) Se desactiva. |
| P5 | a) Solo se truncan páginas vacías del final y si se consigue el bloqueo. b) Muy pocas páginas con punteros muertos. c) Limpieza de versiones o truncado reproducidos. d) Su XID de seguridad no ha quedado detrás del horizonte: retención. e) Las versiones aún visibles para el informe se copian. |
