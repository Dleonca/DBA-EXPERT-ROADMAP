# Examen diario — Semana 34, Día 4: Espacio

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 34, Día 4: *Espacio*), `FUNDAMENTALS/S34D4_ESPACIO.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Estados de un bloque en ASSM y función de `PCTFREE`.
  - Búsqueda de un bloque para una inserción; formateo y marca de agua baja.
  - Reutilización del espacio liberado.
  - Cargas directas frente a convencionales.
  - Espacio en índices B*-tree: divisiones y hojas dispersas.
  - Espacio en LOB SecureFiles; diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - ASM → Semana 34, Día 5.
  - Estructura y tipos de índices Oracle → Semana 35, Día 4; diseño de índices → Día 5.
  - Planificación de capacidad → Semana 39.
  - Diseño de particiones → Semana 68 (solo se menciona como alternativa).
  - Niveles de ASSM (Semana 34, Día 1) y `SHRINK`/`MOVE` (Semana 25, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué estados registra ASSM para un bloque y cuándo se actualizan?

2. ¿Qué papel tiene `PCTFREE` y por qué `PCTUSED` no se aplica?

3. Describe cómo encuentra una sesión un bloque para insertar. ¿Por qué dos sesiones suelen usar bloques distintos?

4. ¿Qué consecuencia tiene ese reparto en el orden físico de las filas?

5. ¿Por qué el espacio de una fila borrada y no confirmada no está disponible para otras sesiones?

6. Compara carga convencional y directa en ubicación, caché, bloqueo y *undo*.

7. Diferencia una división 50/50 de una 90/10. ¿Qué patrón de claves produce cada una?

8. ¿Por qué el espacio de una hoja de índice no se reutiliza tan libremente como el de una tabla?

9. ¿Por qué un segmento LOB puede crecer aunque se borre contenido?

---

## Sección práctica

**Ejercicio 1. Interpretar `SPACE_USAGE`.** `DBMS_SPACE.SPACE_USAGE` devuelve para `eventos` (bloques de 8 KB):

| Estado | Bloques |
| --- | --- |
| `unformatted_blocks` | 1.200 |
| `full_blocks` | 260.000 |
| `fs1_blocks` | 3.000 |
| `fs2_blocks` | 2.000 |
| `fs3_blocks` | 5.000 |
| `fs4_blocks` | 1.900.000 |

a) ¿Cuántos GB están casi vacíos y qué porcentaje del total suponen?
b) ¿Qué patrón de carga lo explicaría?
c) ¿Qué efecto tiene en un recorrido completo?
d) Si se reanudan las inserciones convencionales, ¿se aprovechará ese espacio?
e) ¿Reorganizarías ahora? ¿Qué corregirías antes?

**Ejercicio 2. La tabla que crece.** Cada noche se borra 1 millón de filas antiguas y se carga 1 millón con `INSERT /*+ APPEND */`. Caben 100 filas por bloque de 8 KB. Se conservan 30 días.

a) ¿Cuánto ocupa la parte útil?
b) ¿Cuánto crece la tabla al día y cuánto ocupará al cabo de un año?
c) Explica por qué no se reutiliza el espacio.
d) Propón dos soluciones y sus compromisos.
e) ¿Bastaría ejecutar un `SHRINK` cada domingo?

**Ejercicio 3. Índice disperso.** Un índice sobre una secuencia tiene hojas con capacidad para 400 entradas. Se insertan claves crecientes y se purga el 98 % de las antiguas. Hay 200 millones de claves históricas, de las que solo queda el 2 %.

a) ¿Qué tipo de división predomina al insertar y cómo quedan las hojas?
b) ¿Cuántas hojas ocupó aproximadamente el histórico y cuántas entradas quedan por hoja, si se reparten por igual?
c) ¿Por qué no se reutilizan esas hojas?
d) ¿Cuántas hojas harían falta si estuviera compacto?
e) Compara `COALESCE`, `SHRINK SPACE` y `REBUILD ONLINE` en este caso.
f) ¿Qué ocurriría si se borrara el 100 % en lugar del 98 %?

**Ejercicio 4. Concurrencia y carga directa.** Indica qué ocurre y por qué:

a) Dos sesiones ejecutan `INSERT /*+ APPEND */ … SELECT` a la vez sobre la misma tabla no particionada.
b) Tras una carga directa, la misma sesión consulta la tabla antes de confirmar.
c) Durante una carga directa, otra sesión ejecuta un `SELECT` y otra un `INSERT` convencional.
d) Una carga directa se cancela. ¿Qué ocurre con los bloques escritos?
e) ¿Qué condición de recuperación debes revisar si además se usa `NOLOGGING`?

**Ejercicio 5. Diagnosticar.** Indica la comprobación y la acción:

a) `buffer busy waits` en bloques `1st level bmb`.
b) `enq: HW - contention` en un segmento `LOBSEGMENT`.
c) `table fetch continued row` aumenta desde que un proceso completa tres columnas de texto en filas ya insertadas.
d) `enq: FB - contention` durante una carga con 100 sesiones.
e) Un compañero ejecuta `ANALYZE INDEX … VALIDATE STRUCTURE` en producción a mediodía.
f) Un índice se creó con `PCTFREE 40` y un año después tiene las hojas llenas. Explícalo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sin formatear, lleno y cuatro tramos de espacio libre. Al cruzar los umbrales, no con cada cambio. |
| T2 | Marca cuándo el bloque deja de admitir inserciones, reservando sitio para actualizaciones. Lo sustituye el estado del bloque. |
| T3 | L3 → L2 → L1 → bloque candidato → comprobar. La elección depende del proceso. |
| T4 | Las filas insertadas a la vez quedan dispersas: peor agrupamiento para los índices. |
| T5 | Podría necesitarse para revertir. |
| T6 | Huecos bajo la marca de agua, con caché, modo 3 y *undo* de filas; bloques nuevos por encima, sin caché, modo exclusivo y *undo* mínimo. |
| T7 | Dos hojas a medias, claves dispersas; hoja anterior casi llena, claves siempre mayores. |
| T8 | Cada clave debe ir a la hoja de su rango. |
| T9 | Las versiones antiguas se conservan según la retención para la lectura consistente. |
| P1 | a) 1.900.000 × 8 KB ≈ 14,5 GB; ≈ 87,5 %. b) Borrado con cargas directas posteriores, o un borrado masivo. c) Lee todos los bloques formateados, aunque estén vacíos. d) Sí. e) Primero, el patrón de carga; después, si no se va a reutilizar. |
| P2 | a) 300.000 bloques ≈ 2,3 GB. b) 10.000 bloques ≈ 78 MB al día; ≈ 28 GB más en un año (≈ 30 GB). c) La carga directa escribe por encima de la marca de agua. d) Inserción convencional (más *undo* y *redo*, sin orden) o particiones por fecha con eliminación (rediseño). e) Funciona como paliativo: cuesta *redo*, *undo* y tiempo, y no elimina la causa. |
| P3 | a) 90/10: casi llenas. b) ≈ 500.000 hojas; unas 8 entradas. c) Las claves nuevas van a la derecha y las hojas no están vacías. d) 4 millones / 400 = 10.000. e) `COALESCE`: en línea, une hojas y conserva el espacio en el segmento; `SHRINK`: además lo devuelve; `REBUILD ONLINE`: índice nuevo, con más espacio y bloqueos breves. f) Las hojas vacías se reutilizarían en cualquier posición. |
| P4 | a) La segunda espera: bloqueo exclusivo de tabla. b) `ORA-12838`. c) El `SELECT` funciona y no ve lo no confirmado; el `INSERT` espera. d) La marca de agua no avanza: los datos no quedan visibles, aunque pueden quedar extensiones asignadas por encima. e) Que no haya *standby* y que se haga una copia posterior. |
| P5 | a) `V$WAITSTAT` y segmento: extensiones mayores o particionado. b) Ampliación concurrente: extensiones mayores, SecureFiles, particionado. c) Filas migradas: `PCTFREE` mayor y reorganizar. d) Formateo concurrente: preasignar o menos sesiones, o carga directa. e) Bloquea las modificaciones de la tabla: usar una estimación (`CREATE_INDEX_COST`) u otra ventana. f) `PCTFREE` solo se aplica al crear o reconstruir. |
