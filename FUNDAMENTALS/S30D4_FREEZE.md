# Congelamiento (*freeze*) por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** los parámetros de congelamiento y el concepto de vacío agresivo se estudiaron en [S17D4](S17D4_VACUUM.md) (sección 2.4); la estrategia a escala, en [S24D3](S24D3_VACUUM_AVANZADO.md) (sección 2.2); la representación de una tupla congelada, en [S28D2](S28D2_TUPLAS.md) (sección 3.2); el reinicio circular, sus límites y su emergencia, en [S28D5](S28D5_WRAPAROUND.md); los límites que calcula `VACUUM` al inicio, en [S30D1](S30D1_VACUUM_INTERNO.md) (sección 2.1). Este documento estudia el **algoritmo** de congelamiento: cómo se calculan **`FreezeLimit`** y **`MultiXactCutoff`** y cómo se acotan; la decisión **tupla a tupla** (`heap_prepare_freeze_tuple`) y el **plan de congelamiento** de la página; la decisión **por página** (congelar todo lo posible o nada) desde la 16; el congelamiento de los **MultiXact** (eliminación, sustitución por un XID, creación de uno nuevo); el cálculo del **nuevo `relfrozenxid`** a partir del XID más antiguo que permanece (mejora de la 15); el **congelamiento anticipado** de la 18; el **coste en WAL** y en escrituras; y cómo ajustar los parámetros según el patrón de carga. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Congelar una tupla es una operación pequeña (poner unos bits), pero su coste real está en lo que implica: **leer** la página, **ensuciarla**, registrar el cambio en el **WAL** (a menudo con una imagen completa) y **escribirla**. En una base de varios TB, congelar todo una vez puede costar horas de E/S; hacerlo demasiado pronto desperdicia trabajo en filas que se van a modificar; hacerlo demasiado tarde provoca vacíos agresivos masivos.

El algoritmo de congelamiento ha evolucionado mucho:

| Versión | Avance |
| --- | --- |
| 9.4 | Congelar sin sobrescribir `xmin` (bits) |
| 9.6 | Mapa *all-frozen*: no volver a leer lo congelado |
| 15 | `relfrozenxid` avanza hasta el XID más antiguo **realmente** presente, no solo hasta `FreezeLimit` |
| 16 | Decisión **por página**: congelar oportunistamente si ya se escribe la página |
| 17 | Poda y congelamiento en un único registro de WAL |
| 18 | **Congelamiento anticipado** de páginas *all-visible* en vacíos normales |

---

## 2. Fundamentos y conceptos

### 2.1. Cálculo de los límites

| Límite | Cálculo | Acotación |
| --- | --- | --- |
| **`FreezeLimit`** | `OldestXmin − vacuum_freeze_min_age` | `vacuum_freeze_min_age` se limita a la mitad de `autovacuum_freeze_max_age` (para que haya margen entre congelar y el vacío forzoso) |
| **`MultiXactCutoff`** | `OldestMxact − vacuum_multixact_freeze_min_age` | Se reduce automáticamente si el **espacio de miembros** de MultiXact está muy ocupado ([S28D5](S28D5_WRAPAROUND.md), sección 2.4) |
| Límite agresivo | `vacuum_freeze_table_age` (limitado al 95 % de `autovacuum_freeze_max_age`) | Determina si el vacío es agresivo |
| `OldestXmin` | Horizonte de limpieza | Nada posterior a él puede congelarse (no es visible para todos) |

Consecuencia: con un **horizonte retenido**, `OldestXmin` queda atrás y el congelamiento no puede avanzar aunque las tuplas sean muy antiguas respecto al XID actual.

### 2.2. Decisión tupla a tupla (`heap_prepare_freeze_tuple`)

| Parte de la tupla | Decisión |
| --- | --- |
| **`xmin`** | Si es anterior a `FreezeLimit` (y está confirmado): **debe** congelarse; si es anterior a `OldestXmin` pero posterior a `FreezeLimit`: **puede** congelarse (elegible para el congelamiento oportunista) |
| **`xmax`** normal (borrado/bloqueo de una transacción) | Si la transacción abortó o era solo un bloqueo ya terminado y anterior al límite: se **elimina** (`xmax` inválido); si es un borrado confirmado: la tupla es eliminable (no se congela, se poda) |
| **`xmax` MultiXact** | §2.4 |
| `xvac` (formato antiguo de `VACUUM FULL` anterior a la 9.0) | Se limpia |
| Resultado | Un **plan** de congelamiento por tupla (qué bits poner y quitar), aún sin aplicar |

### 2.3. Decisión por página (16+)

```text
Para cada página procesada en la primera pasada:
  1. Calcular los planes de las tuplas (§2.2)
  2. ¿Alguna tupla DEBE congelarse (xmin < FreezeLimit o MultiXact antiguo)?  → congelar la página
  3. Si no, ¿la página va a quedar all-visible Y congelarla la dejaría all-frozen?
       ¿o la poda ya va a generar una imagen completa en el WAL (primera modificación tras el checkpoint)?
         → congelar OPORTUNISTAMENTE todas las tuplas elegibles (coste marginal bajo)
  4. Si se congela: aplicar TODOS los planes de la página (no solo los obligatorios), marcar all-frozen si procede
  5. Si no: no tocar los xmin (ni ensuciar la página por congelar)
```

| Ventaja de la decisión por página | Detalle |
| --- | --- |
| Menos escrituras repetidas | Una página se congela entera de una vez, en lugar de tupla a tupla en vacíos sucesivos |
| Aprovecha el WAL ya pagado | Si la página se va a registrar con imagen completa de todas formas, congelar no añade casi nada |
| Más páginas *all-frozen* | Los vacíos agresivos futuros las omiten |

### 2.4. Congelamiento de MultiXact (`FreezeMultiXactId`)

| Situación del MultiXact en `xmax` | Acción |
| --- | --- |
| Todos los miembros terminaron y ninguno actualizó | Eliminar: `xmax` inválido |
| Anterior a `MultiXactCutoff` con un único miembro relevante (el actualizador confirmado o un bloqueador en curso) | **Sustituir** por el XID de ese miembro (sin MultiXact) |
| Varios miembros aún relevantes | **Crear un MultiXact nuevo** solo con los miembros vivos (operación costosa; se evita cuando es posible) |
| MultiXact posterior al límite | Se deja |

### 2.5. Nuevo `relfrozenxid`

| Versión | Cálculo |
| --- | --- |
| Hasta la 14 | Tras un vacío que recorre todas las páginas no *all-frozen*: `relfrozenxid = FreezeLimit` |
| **15+** | `VACUUM` lleva la cuenta del **XID más antiguo que permanece sin congelar** en todo lo recorrido (`NewRelfrozenXid`) y usa ese valor: suele ser **mucho más reciente** que `FreezeLimit` (por ejemplo, en tablas de solo inserción con todo congelado oportunistamente) |
| Condición | Solo si el vacío recorrió todas las páginas que no son *all-frozen* (agresivo, o normal que no omitió ninguna *all-visible* no congelada) |
| `relminmxid` | Análogo para MultiXact |

Por eso, en la 15+, la edad de `relfrozenxid` de muchas tablas baja mucho más tras un vacío que en versiones anteriores, y los vacíos agresivos se vuelven menos frecuentes.

### 2.6. Congelamiento anticipado (18)

| Aspecto | Detalle |
| --- | --- |
| Problema | Las páginas *all-visible* pero no *all-frozen* se omiten en los vacíos normales; se acumulan hasta el vacío agresivo, que las lee todas de golpe |
| Solución | Los vacíos normales recorren **también** una parte de esas páginas para congelarlas (**escaneo anticipado**) |
| Control | Se detiene en una tabla si la tasa de fracaso (páginas leídas que no se pudieron congelar) supera **`vacuum_max_eager_freeze_failure_rate`** (por defecto 3 %; 0 lo desactiva); también limita el número de éxitos por ejecución |
| Resultado | El trabajo del vacío agresivo se reparte en el tiempo |
| Configurable por tabla | Parámetro de almacenamiento del mismo nombre |

(Detalles exactos de los límites en las notas y la documentación de la 18.)

---

## 3. Arquitectura y componentes

### 3.1. Coste del congelamiento

| Componente | Coste |
| --- | --- |
| Lectura | Páginas que hay que recorrer (las *all-frozen* se omiten) |
| Página ensuciada | Escritura posterior (por el *checkpointer* o el *bgwriter*) |
| **WAL** | Registro de congelamiento por página (con la lista de desplazamientos y planes) + **imagen completa** si es la primera modificación tras el *checkpoint* (o si hay sumas de verificación y solo se ponen bits) |
| Réplicas y archivado | Todo ese WAL |
| Mapa de visibilidad | Bit *all-frozen* (WAL pequeño) |

| Patrón | Congelar pronto | Congelar tarde |
| --- | --- | --- |
| Filas que se modifican poco después de insertarse | Trabajo desperdiciado (se volverán a modificar y descongelar la página) | Mejor |
| Filas que, una vez insertadas, no cambian (registros, eventos, históricos) | **Mejor**: se congelan una vez, mientras la página aún está en caché y su imagen completa ya se pagó | Vacío agresivo masivo más tarde |

### 3.2. Parámetros según la carga

| Carga | Ajuste orientativo |
| --- | --- |
| Tablas de solo inserción (eventos, auditoría, históricos) | `vacuum_freeze_min_age` bajo (o 0) **por tabla** (`autovacuum_freeze_min_age`), vacíos por inserción frecuentes; `COPY FREEZE` en cargas |
| Tablas OLTP muy actualizadas | Valores por defecto (no congelar lo que se va a modificar) |
| Bases con ritmo de XID muy alto | `autovacuum_freeze_max_age` mayor (por ejemplo, 400–800 M) para espaciar los vacíos forzosos, **con** vigilancia; vacíos manuales escalonados |
| Tablas enormes estables | Particionado: cada partición se congela una vez |
| Versión 18 | Congelamiento anticipado activado (por defecto) en tablas grandes con mucho *all-visible* |

---

## 4. Funcionamiento interno

### 4.1. Una página de una tabla de eventos a lo largo del tiempo

| Momento | Estado (16+) |
| --- | --- |
| Inserción de 100 filas (XID 1000–1100) | Página nueva, sin bits del mapa |
| Vacío por inserciones (XID actual 1500, `OldestXmin` 1450) | Todas visibles para todos; `xmin` < `FreezeLimit`? No (min_age 50 M). ¿Quedaría *all-frozen* si se congela? Sí → **congelamiento oportunista**: página *all-visible* + *all-frozen* en una sola escritura |
| Meses después, vacío agresivo | La página se **omite** (*all-frozen*) |
| Sin la decisión por página (≤ 15) | La página se habría marcado solo *all-visible* y, meses después, el vacío agresivo habría tenido que leerla, ensuciarla y registrarla de nuevo |

### 4.2. Una tabla OLTP donde congelar pronto desperdicia

| Momento | Estado |
| --- | --- |
| Fila de un pedido insertada | — |
| Autovacuum congela oportunistamente su página (tiene imagen completa pendiente) | Página *all-frozen* |
| Minutos después, el pedido cambia de estado | La página pierde *all-visible*/*all-frozen*; la versión nueva tendrá un `xmin` reciente |
| Resultado | El congelamiento fue trabajo inútil, aunque su coste marginal fue pequeño porque se aprovechó la imagen completa |

---

## 5. Conceptos técnicos importantes

### 5.1. Indicadores del congelamiento

| Indicador | Fuente |
| --- | --- |
| Páginas congeladas por ejecución | `VACUUM VERBOSE` / registro: `frozen: N pages from table (X%) had M tuples frozen` |
| Avance de `relfrozenxid` | `new relfrozenxid: ..., which is N XIDs ahead of previous value` |
| Proporción *all-frozen* | `pg_visibility_map_summary` ([S28D3](S28D3_VISIBILITY_MAP.md)); `relallfrozen` (18) |
| Edad por tabla | `age(relfrozenxid)`, `mxid_age(relminmxid)` |
| WAL de congelamiento | `pg_walinspect` por tipo de registro (`Heap2/FREEZE_PAGE`, `Heap2/PRUNE_VACUUM_SCAN` en la 17) ([S29D1](S29D1_WAL.md)) |
| Vacíos agresivos | `automatic aggressive vacuum ...` en el registro |

### 5.2. Congelamiento frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Necesidad | Sí (XID de 32 bits) | No (SCN de 48 bits; la limpieza de bloques usa el *undo* y no requiere congelar) |
| Coste | Lectura, escritura y WAL de páginas | — |
| Estrategia | Parámetros por tabla, congelamiento oportunista y anticipado | — |

---

## 6. Ejemplos ilustrativos

### 6.1. Congelamiento en el registro de autovacuum

```text
LOG:  automatic vacuum of table "erp.app.eventos": index scans: 0
        pages: 0 removed, 2101331 remain, 210133 scanned (10.00% of total)
        frozen: 208221 pages from table (9.91% of total) had 20412331 tuples frozen
        new relfrozenxid: 412003311, which is 18022110 XIDs ahead of previous value
        visibility map: 210133 pages set all-visible, 208221 pages set all-frozen (0 were all-visible)
        WAL usage: 418221 records, 9022 full page images, 102331022 bytes
```

(Formato de versiones recientes: la línea `visibility map`, que indica cuántas páginas pasaron a *all-visible* y *all-frozen*, aparece en la 18; en versiones anteriores no existe y hay que fijarse en la línea `frozen`.)

### 6.2. Tabla de solo inserción con congelamiento inmediato

```sql
ALTER TABLE app.eventos SET (autovacuum_freeze_min_age = 0,
                             autovacuum_vacuum_insert_scale_factor = 0,
                             autovacuum_vacuum_insert_threshold = 1000000);
```

### 6.3. Edad tras un vacío completo (15+)

```sql
SELECT age(relfrozenxid) FROM pg_class WHERE oid = 'app.eventos'::regclass;   -- antes: 180 M
VACUUM (VERBOSE) app.eventos;
SELECT age(relfrozenxid) FROM pg_class WHERE oid = 'app.eventos'::regclass;   -- después: unos pocos miles (no 50 M)
```

### 6.4. WAL dedicado al congelamiento (17+)

```sql
SELECT "resource_manager/record_type" AS tipo, count, pg_size_pretty(combined_size::bigint) AS tamano
FROM   pg_get_wal_stats(:'lsn_inicio', :'lsn_fin', per_record => true)
WHERE  "resource_manager/record_type" LIKE 'Heap2/%'
ORDER  BY combined_size DESC;
```

### 6.5. Congelamiento anticipado (18)

```sql
SHOW vacuum_max_eager_freeze_failure_rate;     -- 0.03
ALTER TABLE app.historico SET (vacuum_max_eager_freeze_failure_rate = 0.1);   -- más agresivo en esta tabla
SELECT relallvisible, relallfrozen FROM pg_class WHERE oid = 'app.historico'::regclass;
```

---

## 7. Enfoque profesional DBA

- **Entender el cálculo** de `FreezeLimit` y `MultiXactCutoff`, y por qué el horizonte retenido los bloquea.
- **Conocer la decisión por página** (16+) y el congelamiento oportunista, y su relación con las imágenes completas del WAL.
- **Comprender el congelamiento de MultiXact** y su coste.
- **Aprovechar el cálculo exacto** de `relfrozenxid` (15+) y el **congelamiento anticipado** (18).
- **Ajustar por patrón de carga**: congelar pronto en tablas de solo inserción, mantener los valores por defecto en tablas muy actualizadas, espaciar los vacíos forzosos con vigilancia en bases con mucho consumo de XID.
- **Medir** el coste del congelamiento (páginas, WAL) y su eficacia (proporción *all-frozen*, edad).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `vacuum_freeze_min_age = 0` global | Trabajo inútil en tablas OLTP | Solo por tabla |
| `autovacuum_freeze_max_age` muy alto sin vigilancia | Vacíos forzosos gigantes y cercanos a los límites | Alertas y vacíos escalonados |
| Horizonte retenido | Ningún congelamiento avanza | Tiempos máximos |
| Sumas de verificación y bits de pista | Más imágenes completas | `VACUUM` tras cargas |
| Muchas filas bloqueadas por varias transacciones | Congelamiento costoso de MultiXact | Diseño de bloqueos |
| Esperar el congelamiento anticipado en versiones anteriores a la 18 | No existe | Vacíos manuales escalonados |

---

## 9. Resumen conceptual

- **`FreezeLimit`** = `OldestXmin − vacuum_freeze_min_age` (acotado) marca los `xmin` que deben congelarse; **`MultiXactCutoff`**, los MultiXact; un horizonte retenido los frena.
- Para cada tupla se prepara un **plan** (congelar `xmin`, limpiar `xmax`, tratar MultiXact); desde la 16, la decisión es **por página**: si algo debe congelarse o si congelar la dejaría *all-frozen* o ya se paga una imagen completa, se congela **todo** lo elegible.
- Los **MultiXact** antiguos se eliminan, se sustituyen por un XID o se recrean con los miembros vivos.
- Desde la 15, el nuevo **`relfrozenxid`** es el XID más antiguo que realmente permanece, no `FreezeLimit`.
- En la 18, el **congelamiento anticipado** reparte el trabajo de los vacíos agresivos, limitado por una tasa de fracaso.
- El coste del congelamiento es **lectura, escritura y WAL**: conviene congelar pronto lo que no cambiará y no lo que se modificará enseguida.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming: Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL 17 — Client Connection Defaults: Statement Behavior (`vacuum_freeze_*`)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- [PostgreSQL 16 — Release Notes (congelamiento oportunista por página)](https://www.postgresql.org/docs/16/release-16.html)
- [PostgreSQL 18 — Release Notes (congelamiento anticipado, `vacuum_max_eager_freeze_failure_rate`)](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL — código fuente: `src/backend/access/heap/heapam.c` (`heap_prepare_freeze_tuple`, `FreezeMultiXactId`), `vacuumlazy.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/access/heap)
