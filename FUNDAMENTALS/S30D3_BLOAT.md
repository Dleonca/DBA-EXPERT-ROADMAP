# Hinchazón: mecánica interna y dinámica

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la definición operativa de hinchazón, sus causas y efectos, los métodos de medición (`pgstattuple`, `pgstattuple_approx`, estimaciones, FSM) y de eliminación (`VACUUM`, `VACUUM FULL`, `pg_repack`, `REINDEX CONCURRENTLY`, particionado) y la prevención se estudiaron en [S24D4](S24D4_BLOAT.md); la degradación de los índices B-tree y su reconstrucción, en [S24D2](S24D2_REINDEX.md); `VACUUM` por dentro, en [S30D1](S30D1_VACUUM_INTERNO.md). Este documento estudia la hinchazón **como fenómeno dinámico**: el **modelo de equilibrio** entre generación y limpieza de versiones muertas; la **mecánica de la reutilización** del espacio (búsqueda de página en `RelationGetBufferForTuple`, el **mapa de espacio libre** y su precisión, ampliación de la relación en bloque); por qué las tablas **crecen a saltos** y nunca "encogen"; la mecánica de la hinchazón de **índices** (divisiones, páginas semivacías, cuándo una página se recicla) y de **TOAST**; cómo calculan los **estimadores** y dónde fallan; la **medición en el tiempo** para distinguir hinchazón estable de creciente; y escenarios de dinámica típica. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

La hinchazón no es un estado fijo, sino el resultado de un **proceso**: en cada instante se generan versiones muertas (actualizaciones y borrados) y en ciertos instantes se limpian (`VACUUM`, poda). El espacio que la limpieza libera se **reutiliza** para las nuevas versiones, pero solo si la información de dónde está ese espacio llega a tiempo a los procesos que insertan.

Entender esa dinámica explica preguntas que la medición puntual no responde:

- ¿Por qué una tabla de tamaño estable de datos crece hasta cierto punto y se queda ahí?
- ¿Por qué una pausa de autovacuum de unas horas deja una hinchazón **permanente**?
- ¿Por qué después de un `VACUUM` el tamaño no baja, pero la tabla deja de crecer?
- ¿Por qué un índice crece mucho más que su tabla?
- ¿Por qué dos estimadores de hinchazón dan cifras tan diferentes?

---

## 2. Fundamentos y conceptos

### 2.1. Modelo de equilibrio

Sea una tabla con un volumen de datos vivos estable (por ejemplo, 10 GB) que recibe actualizaciones a un ritmo constante.

| Magnitud | Significado |
| --- | --- |
| *G* | Ritmo de generación de versiones muertas (GB/hora) |
| *T* | Tiempo entre limpiezas efectivas (horas) |
| Espacio muerto acumulado antes de cada limpieza | ≈ *G* × *T* |
| Tamaño en equilibrio | ≈ datos vivos + *G* × *T* (+ relleno de `fillfactor` y fragmentación) |

| Escenario | Resultado |
| --- | --- |
| Limpieza frecuente (*T* pequeño) | El espacio liberado se reutiliza continuamente: la tabla se **estabiliza** en un tamaño algo mayor que sus datos |
| Limpieza que se retrasa una vez (pausa, horizonte retenido) | La tabla **crece** para alojar las versiones nuevas; tras la limpieza, ese espacio queda libre **dentro** de la tabla: no vuelve al SO |
| Limpieza que nunca alcanza el ritmo (*T* creciente) | Crecimiento **continuo** |
| Horizonte retenido durante horas | `VACUUM` se ejecuta pero no elimina nada (*T* efectivo = duración de la retención) |

Consecuencia clave: el **pico** histórico de espacio muerto determina el tamaño de la tabla, porque el espacio libre interno no se devuelve. Una sola transacción olvidada un fin de semana puede dejar una tabla con el doble de tamaño **para siempre** (hasta una reescritura).

### 2.2. Dónde se insertan las versiones nuevas

`RelationGetBufferForTuple` decide la página de cada tupla nueva:

| Orden | Opción |
| --- | --- |
| 1 | **Actualización**: la **misma página** que la versión antigua si cabe (requisito de HOT) ([S28D2](S28D2_TUPLAS.md)) |
| 2 | La **última página** usada por esta sesión para esa relación (caché local) |
| 3 | Una página con espacio según el **FSM** |
| 4 | **Ampliar** la relación con páginas nuevas (en bloque cuando hay contención, varias a la vez) |

| Hecho | Consecuencia |
| --- | --- |
| El espacio liberado por `VACUUM` solo es visible a través del **FSM** | Hasta que `VACUUM` lo registra, las inserciones no lo encuentran y la relación **crece** |
| La poda libera espacio en la página pero **no** actualiza el FSM | El espacio podado lo aprovechan sobre todo las actualizaciones HOT de esa misma página |
| Ampliar la relación es barato y rápido | Ante la duda, PostgreSQL crece |

### 2.3. El mapa de espacio libre (FSM)

| Aspecto | Detalle |
| --- | --- |
| Granularidad | **1 byte por página**: el espacio libre en 256 categorías de 32 bytes (aproximado) |
| Estructura | Árbol de tres niveles de páginas, cada una con un árbol binario de máximos: encontrar "una página con al menos N bytes" es rápido |
| Actualización | `VACUUM` (y algunas operaciones de inserción que encuentran una página llena, que corrigen su valor) |
| Precisión | **No** es exacto ni transaccional: puede indicar espacio que ya se ocupó (el proceso lo comprueba y busca otra) o no indicar espacio liberado |
| Búsqueda | Distribuida (no siempre devuelve la misma página) para reducir la contención entre sesiones que insertan |
| Índices | Tienen su propio FSM para páginas reciclables (sin categorías de espacio: página entera libre o no) |
| Inspección | `pg_freespace(rel)` de `pg_freespacemap` ([S24D4](S24D4_BLOAT.md), ejemplo 6.3) |

### 2.4. Por qué la tabla no encoge

| Mecanismo de reducción | Alcance |
| --- | --- |
| Truncado de `VACUUM` | Solo las páginas **vacías del final**, y solo si consigue un bloqueo exclusivo breve ([S30D1](S30D1_VACUUM_INTERNO.md), sección 4.1) |
| Desfragmentación de página | Dentro de cada página, no entre páginas |
| Reescritura | `VACUUM FULL`, `CLUSTER`, `pg_repack`, `pg_squeeze` |

Como las inserciones prefieren páginas con espacio en cualquier parte de la tabla (por el FSM) y las páginas del final suelen contener alguna tupla viva, el truncado rara vez libera mucho en tablas activas.

---

## 3. Arquitectura y componentes

### 3.1. Mecánica de la hinchazón de índices B-tree

| Paso | Efecto |
| --- | --- |
| Inserción en una hoja llena | **División**: dos páginas medio llenas; con claves aleatorias, ocupación media ~70 % |
| Actualización no HOT | Nueva entrada (la antigua sigue hasta que se limpia) → más divisiones |
| Borrado de entradas | Por `VACUUM` (desde el almacén de TID), por **limpieza oportunista** (entradas marcadas *LP_DEAD* por recorridos) o por **eliminación *bottom-up*** antes de dividir (14+) |
| Página con pocas entradas | **Permanece** (no hay fusión con vecinas): el espacio solo sirve para claves de su rango |
| Página **vacía** | Se borra en dos fases y se recicla en un `VACUUM` posterior si el horizonte lo permite ([S30D1](S30D1_VACUUM_INTERNO.md), sección 3.2) |
| Patrón "cola" (insertar por la derecha, borrar por la izquierda) | Muchas páginas casi vacías a la izquierda que solo se reciclan al quedar **totalmente** vacías |
| Claves monótonas con actualizaciones | Las nuevas versiones van a la derecha; la parte izquierda se vacía lentamente |

Por eso un índice puede llegar a ser varias veces mayor que un índice recién creado sobre los mismos datos, incluso con `VACUUM` al día ([S24D2](S24D2_REINDEX.md), sección 2.1).

### 3.2. Hinchazón de TOAST

| Mecanismo | Detalle |
| --- | --- |
| Valores grandes | Almacenados en la tabla TOAST en trozos (~2 KB) |
| Actualización del valor | Se escriben **todos** los trozos nuevos; los antiguos quedan muertos |
| Actualización de otra columna | El valor TOAST no se reescribe (se reutiliza el puntero) |
| Limpieza | Autovacuum de la tabla TOAST (con sus propios umbrales `toast.*`) |
| Riesgo | Tablas con documentos `jsonb`/`text` grandes que se modifican completos: la tabla TOAST crece mucho más que la principal y con frecuencia pasa desapercibida (se mide aparte: `pg_relation_size(reltoastrelid)`) |

### 3.3. Cómo calculan los estimadores

| Paso del estimador estadístico | Fuente de error |
| --- | --- |
| Filas vivas = `reltuples` | Estimación del último `VACUUM`/`ANALYZE` |
| Ancho medio de fila = suma de `pg_stats.avg_width` + cabecera (24) + mapa de nulos | `avg_width` de los valores **antes** de comprimir/TOAST; columnas sin estadísticas; tipos especiales |
| Filas por página = (8192 − cabecera de página) / (ancho + puntero de 4 bytes), ajustado por `fillfactor` y alineación | Alineación y relleno aproximados |
| Páginas esperadas = filas / filas por página | — |
| Hinchazón = páginas reales − esperadas | Acumula todos los errores anteriores |

| Comparación | `pgstattuple` | `pgstattuple_approx` | Estimador estadístico |
| --- | --- | --- | --- |
| Lee | Toda la tabla | Solo páginas no *all-visible* (el resto, del FSM) | Solo catálogos |
| Distingue tuplas muertas de espacio libre | Sí | Parcialmente | No |
| Precisión | Exacta | Buena con el FSM al día | Orientativa (±20–30 % es habitual) |
| Uso | Confirmar | Confirmar barato | Detectar candidatos |

---

## 4. Funcionamiento interno

### 4.1. Dinámica de un fin de semana con una transacción olvidada

```text
Viernes 18:00  Tabla pedidos: 10 GB (datos vivos 9 GB, libre 1 GB); actualizaciones a 1 GB/hora de versiones nuevas
Viernes 18:05  Una sesión de informes queda "idle in transaction" (backend_xmin fijo)
Viernes-Lunes  Autovacuum se ejecuta cada hora, pero no puede eliminar nada posterior al xmin retenido
               El espacio libre (1 GB) se agota en 1 hora → la tabla crece ~1 GB/hora
Lunes 08:00    Tabla: 72 GB (9 GB vivos + 63 GB de versiones muertas)
Lunes 08:10    Se termina la sesión; autovacuum elimina las versiones muertas → 63 GB LIBRES dentro de la tabla
Lunes en adelante  La tabla deja de crecer (reutiliza su espacio libre) pero sigue ocupando 72 GB:
               recorridos secuenciales 8 veces más lentos, copias 8 veces mayores, caché menos eficaz
Solución:      reescritura en línea (pg_repack) + idle_in_transaction_session_timeout
```

### 4.2. Dinámica de una tabla de colas

| Fase | Comportamiento |
| --- | --- |
| Inserción continua de tareas, actualización de estado, borrado tras procesarlas | Muchas versiones muertas por fila |
| Autovacuum con umbral proporcional | La tabla es pequeña en filas vivas, pero las muertas se acumulan hasta el 20 %... de una tabla que ya está hinchada |
| Índices sobre el estado y la fecha | Patrón cola en los índices |
| Resultado típico | Tabla de pocos MB de datos que ocupa GB, con recorridos lentos |
| Diseño adecuado | Umbrales absolutos muy bajos, `fillfactor` bajo, índices mínimos, `vacuum_truncate` según réplicas, o particionado con eliminación de particiones procesadas |

---

## 5. Conceptos técnicos importantes

### 5.1. Medir la dinámica

| Medida en el tiempo | Interpretación |
| --- | --- |
| Tamaño de la relación frente a `n_live_tup` | Si el tamaño crece y las filas no: hinchazón en aumento |
| Tamaño estable con hinchazón alta | Hinchazón **heredada** de un episodio pasado: reescritura puntual si importa |
| Tamaño en dientes de sierra (sube y baja ligeramente) | Equilibrio sano |
| `n_dead_tup` tras cada autovacuum | Si no baja: horizonte retenido |
| Tamaño de TOAST frente a la tabla | Hinchazón oculta |
| Tamaño de índices frente a la tabla | Hinchazón de índices ([S24D2](S24D2_REINDEX.md)) |

### 5.2. Hinchazón en PostgreSQL frente a espacio no usado en Oracle

| Aspecto | PostgreSQL | Oracle ([S25D2](S25D2_SEGMENTOS.md)) |
| --- | --- | --- |
| Origen dinámico | Versiones muertas que esperan limpieza | Espacio liberado por borrados (las actualizaciones son en el lugar) |
| Episodios de retención | Una transacción larga provoca crecimiento permanente | Una transacción larga provoca crecimiento del *undo*, no de la tabla |
| Reutilización | FSM aproximado, actualizado por `VACUUM` | ASSM con mapas de bits actualizados en cada operación |
| Índices | Sin fusión de páginas | Reutilización de bloques y `COALESCE` |

---

## 6. Ejemplos ilustrativos

### 6.1. Tamaño frente a filas vivas en el tiempo

```sql
SELECT fecha, tabla, pg_size_pretty(tamano) AS tamano, filas_estimadas,
       ROUND(tamano::numeric / NULLIF(filas_estimadas, 0)) AS bytes_por_fila
FROM   dba_mon.historico_tamanos
WHERE  tabla = 'app.pedidos' AND fecha > now() - interval '60 days'
ORDER  BY fecha;
```

Un salto brusco de `bytes_por_fila` que no vuelve a bajar señala un episodio de retención.

### 6.2. Espacio libre interno según el FSM

```sql
SELECT COUNT(*) FILTER (WHERE avail > 4000) AS paginas_mas_de_media_vacias,
       COUNT(*) AS paginas,
       pg_size_pretty(SUM(avail)) AS libre_total
FROM   pg_freespace('app.pedidos');
```

### 6.3. TOAST oculto

```sql
SELECT c.oid::regclass AS tabla,
       pg_size_pretty(pg_relation_size(c.oid))           AS principal,
       pg_size_pretty(pg_relation_size(c.reltoastrelid)) AS toast,
       pg_size_pretty(pg_indexes_size(c.oid))             AS indices
FROM   pg_class c
WHERE  c.relkind = 'r' AND c.reltoastrelid <> 0
ORDER  BY pg_relation_size(c.reltoastrelid) DESC LIMIT 10;
```

### 6.4. Contraste entre medidas

```sql
SELECT 'exacta' AS metodo, ROUND(100 - tuple_percent, 1) AS pct_no_vivo FROM pgstattuple('app.pedidos')
UNION ALL
SELECT 'aproximada', ROUND(100 - approx_tuple_percent, 1) FROM pgstattuple_approx('app.pedidos');
```

### 6.5. Índice frente a su tamaño teórico

```sql
SELECT pg_size_pretty(pg_relation_size('app.pedidos_fecha_idx')) AS actual,
       avg_leaf_density
FROM   pgstatindex('app.pedidos_fecha_idx');
-- Tamaño tras reconstruir ≈ actual × (avg_leaf_density / 90)
```

---

## 7. Enfoque profesional DBA

- **Pensar en términos de equilibrio**: el tamaño de una tabla refleja el **pico** de espacio muerto, no la situación actual.
- **Entender la reutilización** (misma página, FSM, ampliación) y por qué el espacio liberado necesita a `VACUUM` para ser visible.
- **Vigilar la dinámica** (tamaño frente a filas vivas en el tiempo) para distinguir hinchazón heredada de creciente.
- **Considerar los índices y TOAST** como fuentes independientes de hinchazón.
- **Conocer cómo calculan los estimadores** y sus márgenes de error.
- **Prevenir los episodios** (horizonte, autovacuum, diseño de colas) más que corregirlos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Una retención puntual | Hinchazón permanente | Tiempos máximos; reescritura si importa |
| Interpretar el tamaño estable como sano | Hinchazón heredada inadvertida | Comparar con los datos vivos |
| Medir solo la tabla principal | TOAST e índices ignorados | Medir todo |
| Confiar en un estimador como cifra exacta | Decisiones erróneas | Confirmar |
| Tablas de colas con autovacuum por defecto | Hinchazón extrema | Diseño específico |
| Esperar que `VACUUM` reduzca el tamaño | Expectativa errónea | Reescritura para devolver espacio |

---

## 9. Resumen conceptual

- La hinchazón es un **equilibrio dinámico** entre generación (*G*) y limpieza (*T*) de versiones muertas: el tamaño refleja el **pico** de espacio muerto, porque el espacio libre interno no se devuelve.
- Las versiones nuevas se colocan en la **misma página** (HOT), en la **última página** usada, en una página del **FSM** o **ampliando** la relación; el espacio liberado solo es visible tras `VACUUM`.
- El **FSM** guarda el espacio libre aproximado (1 byte por página) en un árbol de máximos, y no es transaccional.
- Las tablas **no encogen** salvo por el truncado de páginas finales vacías o por una reescritura.
- Los **índices B-tree** se hinchan por divisiones, ausencia de fusión y reciclado tardío; **TOAST** se hincha al reescribir valores grandes.
- Los **estimadores** suman errores de `reltuples`, `avg_width` y alineación; la **medición en el tiempo** distingue hinchazón heredada de creciente.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Free Space Map](https://www.postgresql.org/docs/17/storage-fsm.html)
- [PostgreSQL 17 — Routine Vacuuming: Recovering Disk Space](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-SPACE-RECOVERY)
- [PostgreSQL 17 — TOAST](https://www.postgresql.org/docs/17/storage-toast.html)
- [PostgreSQL 17 — B-Tree Implementation](https://www.postgresql.org/docs/17/btree.html)
- [PostgreSQL — código fuente: `src/backend/access/heap/hio.c` (`RelationGetBufferForTuple`), `src/backend/storage/freespace/README`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)
