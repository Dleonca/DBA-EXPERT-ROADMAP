# Examen diario — Semana 28, Día 2: Tuplas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 28, Día 2: *Tuplas*), `FUNDAMENTALS/S28D2_TUPLAS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diseño):**
  - Inserción, actualización y borrado a nivel de tupla.
  - Decisión HOT frente a no HOT; cadenas de versiones y poda.
  - Modos de bloqueo de fila y su compatibilidad; bloquear como escritura.
  - MultiXact: necesidad, coste y origen.
  - Deformación de tuplas y orden de columnas.
  - Representación del congelamiento; inspección de banderas.
  - `SKIP LOCKED` y colas de trabajo; medidas para favorecer HOT.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Mapa de visibilidad en detalle → Semana 28, Día 3; XID y MultiXactId como contadores → Día 4; agotamiento → Día 5.
  - Congelamiento y *vacuum* interno → Semana 30.
  - ITL y *undo* de Oracle → Semana 33; índices en profundidad → Semana 35.
  - Estructura de la página (Semana 17, Día 3) y reglas de visibilidad (Semana 28, Día 1) se dan por conocidas.

---

## Sección teórica

1. Describe qué hace una inserción desde que se forma la tupla hasta que queda registrada. ¿Cómo se elige la página?

2. ¿Qué dos condiciones permiten una actualización HOT y qué tres trabajos ahorra?

3. ¿Qué ocurre con las entradas de índice cuando se borra una fila?

4. Explica qué hace la poda y por qué puede eliminar versiones HOT sin tocar los índices.

5. ¿Por qué actualizar una columna pequeña de una fila con un `jsonb` enorme no reescribe el `jsonb`?

6. Compara los cuatro modos de bloqueo de fila. ¿Qué par hace posible que las claves foráneas no bloqueen las actualizaciones habituales del padre?

7. ¿Por qué se dice que en PostgreSQL "bloquear es escribir"?

8. ¿Qué problema resuelven los MultiXact y qué carga los genera en exceso?

9. ¿Cómo influye el orden de las columnas en el coste de lectura de una tabla?

---

## Sección práctica

**Ejercicio 1. ¿HOT o no?** La tabla `pedidos(id PK, cliente_id, estado, total, nota)` tiene índices en `id` y `cliente_id`. Indica si cada actualización puede ser HOT y cuántas entradas de índice nuevas genera:

a) Cambiar `estado`, con espacio en la página.
b) Cambiar `cliente_id`, con espacio en la página.
c) Cambiar `estado`, con la página llena.
d) `SET cliente_id = cliente_id, total = 50`, con espacio en la página.
e) Se añade un índice sobre `estado`. ¿Cómo cambia el caso a?
f) ¿Y si el índice añadido sobre `estado` fuese BRIN en la versión 16?

**Ejercicio 2. Leer una página.** `heap_page_items` muestra:

| lp | lp_flags | xmin | xmax | t_ctid | Banderas |
| --- | --- | --- | --- | --- | --- |
| 1 | `LP_REDIRECT` → 4 | | | | |
| 2 | normal | 500 | 0 | (0,2) | `HEAP_XMIN_FROZEN` |
| 3 | `LP_UNUSED` | | | | |
| 4 | normal | 910 | 0 | (0,4) | `HEAP_ONLY_TUPLE` |
| 5 | normal | 905 | 920 | (0,5) | `HEAP_XMAX_LOCK_ONLY` |
| 6 | normal | 700 | 930 | (3,8) | |

a) ¿Qué ha ocurrido con la fila de los punteros 1, 3 y 4?
b) ¿Cómo llega un índice a la versión del puntero 4?
c) ¿Depende la tupla 2 del estado de la transacción 500?
d) ¿Está borrada la tupla 5?
e) ¿Qué pasó con la tupla 6 y qué tipo de actualización fue?
f) ¿Con qué función traducirías las máscaras a nombres?

**Ejercicio 3. Bloqueos y claves foráneas.** `clientes` es padre de `pedidos`. Indica si cada operación espera a la anterior aún no confirmada:

a) S1 inserta un pedido del cliente 10; S2 cambia el teléfono del cliente 10.
b) S1 inserta un pedido del cliente 10; S2 borra el cliente 10.
c) S1 cambia el teléfono del cliente 10; S2 inserta un pedido del cliente 10.
d) S1 ejecuta `SELECT … FOR UPDATE` sobre el cliente 10; S2 inserta un pedido del cliente 10.
e) 300 sesiones insertan pedidos del mismo cliente a la vez. ¿Qué estructura aparece y qué espera puede verse?

**Ejercicio 4. Cola de trabajos.** Diseña una tabla de tareas consumida por 50 procesos.

a) Escribe la sentencia con la que un proceso toma una tarea sin esperar a los demás.
b) ¿Qué ocurriría con `FOR UPDATE` sin `SKIP LOCKED`?
c) ¿Qué `fillfactor` e índices propondrías y por qué?
d) ¿Cómo configurarías autovacuum en esa tabla?
e) ¿Qué ocurre con la tarea si el proceso muere antes de confirmar?
f) ¿Por qué un informe largo en la misma base degradaría la cola?

**Ejercicio 5. Medir y mejorar.** Una tabla muestra `n_tup_upd = 40.000.000` y `n_tup_hot_upd = 6.000.000`. Tiene nueve índices, uno sobre `ultimo_acceso`, que cambia en cada petición, y `fillfactor = 100`.

a) Calcula la proporción HOT y valórala.
b) Identifica las dos causas probables.
c) Propón los cambios y su orden.
d) ¿Se aplica el nuevo `fillfactor` a las páginas existentes?
e) ¿Cómo demostrarías la mejora y en qué otras métricas esperarías verla?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Formar la tupla (TOAST si es grande) → última página usada, FSM o ampliación → cabecera con `xmin` → borrar el bit de visibilidad → WAL → entradas de índices. |
| T2 | No cambia ninguna columna indexada (salvo índices de resumen, 16+) y la versión nueva cabe en la página. Ahorra entradas de índice, WAL y limpieza por `VACUUM`. |
| T3 | No se tocan: se eliminan después con `VACUUM` o limpieza oportunista. |
| T4 | Elimina versiones muertas y compacta la página; los índices apuntan a la raíz, que se convierte en una redirección. |
| T5 | El valor externo no modificado se reutiliza copiando su puntero. |
| T6 | `KEY SHARE`, `SHARE`, `NO KEY UPDATE`, `UPDATE`, de menos a más restrictivo. `KEY SHARE` es compatible con `NO KEY UPDATE`. |
| T7 | El bloqueo se guarda en la tupla (`xmax` y bits): ensucia páginas, genera WAL y consume XID. |
| T8 | `xmax` solo admite un XID y puede haber varios bloqueadores. Muchas filas hijas concurrentes del mismo padre; `FOR SHARE` masivo. |
| T9 | Se recorren los atributos desde el primero: fijas y no nulas primero permiten desplazamientos constantes; también reduce el relleno. |
| P1 | a) Sí; 0. b) No; 2. c) No; 2. d) Sí: se comparan los valores y no cambian; 0. e) Deja de ser HOT: 3. f) Puede seguir siendo HOT: solo se mantiene el índice de resumen si hace falta. |
| P2 | a) Se actualizó en HOT y se podó: la 1 redirige, la 3 quedó libre (posible versión intermedia) y la 4 es la vigente. b) Índice → 1 → 4. c) No: congelada, siempre visible. d) No: solo bloqueada. e) Actualizada por 930 a la página 3: no HOT (la versión nueva es definitiva si 930 confirmó). f) `heap_tuple_infomask_flags`. |
| P3 | a) No. b) Sí. c) No. d) Sí: `FOR UPDATE` es incompatible con `KEY SHARE`. e) MultiXact; `LWLock:MultiXact*SLRU`. |
| P4 | a) `UPDATE … WHERE id = (SELECT … ORDER BY … FOR UPDATE SKIP LOCKED LIMIT 1) RETURNING *`. b) Todos esperarían por la misma fila. c) `fillfactor` 70–80 y pocos índices (el de estado impide HOT: valorar índice parcial). d) Escala muy baja, umbral fijo y poco coste. e) Se revierte y vuelve a quedar disponible (si la transacción sigue abierta; con confirmación previa, hace falta un mecanismo de expiración). f) Retiene el horizonte y acumula versiones muertas. |
| P5 | a) 15 %: muy baja. b) Columna indexada que cambia siempre y páginas sin espacio. c) Revisar el uso del índice y eliminarlo si no se usa; reducir `fillfactor`. d) No: solo a las nuevas o tras reescribir. e) Diferencias de contadores; menos WAL, menos hinchazón de índices y menos trabajo de autovacuum. |
