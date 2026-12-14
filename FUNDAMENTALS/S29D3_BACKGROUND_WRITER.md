# El *background writer* y el *walwriter*

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** las tres vías de escritura de búferes (*checkpointer*, *background writer*, procesos cliente), sus parámetros, sus métricas en `pg_stat_io` y un ejemplo de ajuste se presentaron en [S27D3](S27D3_BUFFER_MANAGER.md) (sección 2.5 y ejemplos 6.1 y 6.2); el barrido del reloj, en la misma sección 2.3; el *walwriter* y la confirmación asíncrona, en [S29D1](S29D1_WAL.md). Este documento estudia los dos escritores en segundo plano **como algoritmos**: el **objetivo** del *background writer* y por qué existe junto al *checkpointer*; su **algoritmo** (`BgBufferSync`): estimación de las asignaciones futuras con media suavizada, recorrido **por delante del reloj**, criterio de qué búferes escribe, límites por ciclo, **hibernación**; su relación con el **punto de estrategia** del barrido; sus tareas secundarias (instantáneas para réplicas); la **efectividad** y el riesgo de escrituras inútiles; cuándo ajustarlo y cuándo desactivarlo; y el ***walwriter***: ciclo, papel con `synchronous_commit = off`, interacción con las confirmaciones y parámetros. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Cuando un proceso servidor necesita un búfer libre y la víctima que elige el reloj está **sucia**, debe escribirla él mismo antes de reutilizarla (y, antes, asegurar el WAL hasta su `pd_lsn`). Esa escritura síncrona aumenta la latencia de la consulta, a veces mucho.

El ***background writer*** (*bgwriter*) existe para evitarlo: va **por delante** del barrido del reloj escribiendo búferes sucios que pronto serán víctimas, de modo que cuando un proceso los necesite estén **limpios**. No sustituye al *checkpointer* (que garantiza la recuperación), sino que reduce el trabajo de escritura que cae sobre las sesiones.

El ***walwriter*** cumple una función análoga para el WAL: escribe y sincroniza periódicamente los búferes de WAL, de modo que las transacciones con confirmación asíncrona queden en disco en un plazo acotado y las sesiones encuentren búferes de WAL libres.

---

## 2. Fundamentos y conceptos

### 2.1. *Background writer* frente a *checkpointer*

| Aspecto | *Checkpointer* | *Background writer* |
| --- | --- | --- |
| Objetivo | Recuperabilidad: todas las páginas sucias hasta el *redo* en disco | Latencia: que haya búferes **limpios** para reutilizar |
| Qué escribe | **Todas** las páginas sucias al inicio del *checkpoint* | Solo páginas sucias que el reloj va a **reutilizar pronto** (contador de uso 0, sin fijar) |
| Cuándo | Periódicamente (tiempo o WAL) | Continuamente, cada `bgwriter_delay` |
| `fsync` | Sí (fase de sincronización) | No: solo `write` (y *writeback* con `bgwriter_flush_after`); el `fsync` lo hace el siguiente *checkpoint* |
| Efecto en la recuperación | Directo | Indirecto (páginas ya escritas que el *checkpoint* no tiene que escribir, salvo si se vuelven a ensuciar) |

### 2.2. Algoritmo (`BgBufferSync`)

```text
Cada ciclo (bgwriter_delay, 200 ms por defecto):
 1. Consultar la estrategia: posición actual del reloj (strategy point) y búferes asignados desde el último ciclo
 2. Actualizar la media suavizada de asignaciones por ciclo (smoothed_alloc), dando más peso a los picos
 3. Estimar los búferes que se necesitarán:  upcoming = smoothed_alloc × bgwriter_lru_multiplier
 4. Estimar cuántos búferes "reutilizables" hay ya por delante del reloj (escaneados en ciclos anteriores)
 5. Recorrer búferes por delante del punto del reloj hasta cubrir la estimación:
      - si el búfer está fijado o tiene usage_count > 0 → no es reutilizable pronto: saltar
      - si está limpio con usage_count = 0          → cuenta como reutilizable
      - si está sucio con usage_count = 0           → ESCRIBIRLO (SyncOneBuffer) y contarlo
    hasta escribir como máximo bgwriter_lru_maxpages (100) búferes
 6. Si se alcanzó el máximo antes de cubrir la estimación → maxwritten_clean++
 7. Si no hubo actividad, hibernar (§2.3)
```

| Detalle | Consecuencia |
| --- | --- |
| Solo escribe búferes con contador de uso 0 | No desperdicia escrituras en páginas "calientes" que se volverán a modificar |
| No modifica los contadores de uso | No interfiere con el reemplazo (solo el reloj los decrementa) |
| Va por delante del **punto del reloj** | Si el reloj avanza más deprisa que el *bgwriter*, este se reposiciona |
| La estimación se basa en el pasado reciente | Picos repentinos de demanda pueden adelantarse al *bgwriter* |

### 2.3. Hibernación

Si en varios ciclos no hay asignaciones de búferes (servidor inactivo), el *bgwriter* **hiberna**: duerme un tiempo mucho mayor (unas 50 × `bgwriter_delay`) para no consumir CPU ni despertar el sistema; un proceso que asigna búferes lo despierta mediante su *latch*.

### 2.4. Tareas secundarias del *bgwriter*

| Tarea | Detalle |
| --- | --- |
| **Registro de instantáneas para réplicas** | Escribe periódicamente (cada 15 s si ha habido actividad) un registro `Standby/RUNNING_XACTS` en el WAL con las transacciones en curso, para que las réplicas puedan alcanzar el estado consistente y mantener `KnownAssignedXids` ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 3.2); también es útil para la decodificación lógica |
| *Writeback* | Con `bgwriter_flush_after` (512 KB), pide al SO que envíe sus escrituras al disco para que no se acumulen ([S27D3](S27D3_BUFFER_MANAGER.md), sección 2.6) |

### 2.5. Parámetros

| Parámetro | Por defecto | Efecto |
| --- | --- | --- |
| `bgwriter_delay` | 200 ms | Intervalo entre ciclos (resolución práctica ~10 ms) |
| **`bgwriter_lru_maxpages`** | 100 | Máximo de búferes escritos por ciclo; **0 desactiva** la escritura del *bgwriter* (pero sigue con sus tareas secundarias) |
| **`bgwriter_lru_multiplier`** | 2.0 | Múltiplo de la demanda estimada que intenta dejar limpia |
| `bgwriter_flush_after` | 512 KB (Linux) | *Writeback* |

Capacidad máxima por defecto: 100 búferes × 5 ciclos/s × 8 KB = **4 MB/s**, insuficiente para servidores con mucha escritura; con `bgwriter_delay = 50ms` y `bgwriter_lru_maxpages = 1000`, la capacidad sube a 160 MB/s.

---

## 3. Arquitectura y componentes

### 3.1. Métricas de efectividad

| Métrica | Fuente | Interpretación |
| --- | --- | --- |
| Escrituras del *bgwriter* | `pg_stat_io` (`background writer`, `normal`, `writes`) / `pg_stat_bgwriter.buffers_clean` | Trabajo realizado |
| Escrituras de los procesos cliente | `pg_stat_io` (`client backend`, `normal`, `writes`) | Lo que el *bgwriter* **no** cubrió: debería ser bajo |
| **`maxwritten_clean`** | `pg_stat_bgwriter` | Ciclos interrumpidos por `bgwriter_lru_maxpages`: aumentar el límite |
| `buffers_alloc` | `pg_stat_bgwriter` | Asignaciones (demanda de búferes) |
| Desalojos y reutilizaciones | `pg_stat_io.evictions` | Presión sobre la caché |
| Escrituras del *checkpointer* | `pg_stat_checkpointer.buffers_written` | Comparación con las del *bgwriter* |

| Proporción | Diagnóstico |
| --- | --- |
| Escrituras de clientes altas, `maxwritten_clean` creciendo | *Bgwriter* limitado: aumentar `lru_maxpages` (y quizá reducir `delay`) |
| Escrituras de clientes altas, `maxwritten_clean` estable | Demanda subestimada o picos: aumentar `lru_multiplier` |
| Escrituras del *bgwriter* muy altas y del *checkpointer* también | Posibles **escrituras duplicadas**: páginas escritas por el *bgwriter* que se vuelven a ensuciar antes del *checkpoint* |
| Casi sin desalojos | La caché no está presionada: el *bgwriter* apenas importa |

### 3.2. El riesgo de escribir de más

Una página escrita por el *bgwriter* que vuelve a modificarse antes del siguiente *checkpoint* se escribirá **otra vez**: el *bgwriter* agresivo puede aumentar la E/S total. Por eso solo escribe páginas con contador de uso 0 (poco probables de reutilizar), pero en cargas con muchas modificaciones dispersas el efecto existe. El ajuste busca el equilibrio: lo justo para que los procesos cliente no escriban.

### 3.3. El *walwriter*

| Aspecto | Detalle |
| --- | --- |
| Función | Escribir y sincronizar el WAL pendiente de forma periódica |
| Ciclo | Cada `wal_writer_delay` (200 ms): escribe los búferes de WAL completos; si ha pasado el tiempo o se ha acumulado `wal_writer_flush_after` (1 MB), **sincroniza** |
| Confirmación asíncrona | Las transacciones con `synchronous_commit = off` no esperan el `fsync`; el *walwriter* garantiza que queden en disco en **como mucho 3 × `wal_writer_delay`** (la ventana de pérdida posible ante una caída) |
| Despertar | Una confirmación asíncrona despierta al *walwriter* si estaba hibernando |
| Búferes de WAL libres | Al escribir los búferes antiguos, evita que las sesiones tengan que hacerlo (`wal_buffers_full`) |
| Confirmaciones síncronas | No dependen del *walwriter*: cada sesión llama a `XLogFlush` (con confirmación agrupada) |
| Hibernación | Como el *bgwriter*, si no hay actividad |

| Parámetro | Por defecto | Efecto |
| --- | --- | --- |
| `wal_writer_delay` | 200 ms | Intervalo |
| `wal_writer_flush_after` | 1 MB | Volumen que fuerza la sincronización |

---

## 4. Funcionamiento interno

### 4.1. Un pico de lecturas que no caben en la caché

```text
t0  Carga normal: 2 000 búferes asignados/s; el bgwriter mantiene ~4 000 limpios por delante del reloj
t1  Llega un informe que lee 20 GB de tablas no cacheadas (no secuenciales: sin anillo)
    → 200 000 asignaciones/s; el reloj avanza rápidamente
t2  El bgwriter, limitado a 100 búferes por ciclo (500/s), se queda atrás
    → las sesiones encuentran víctimas sucias y escriben ellas mismas (IO:DataFileWrite en sesiones OLTP)
t3  maxwritten_clean aumenta; la latencia de las escrituras OLTP se dispara
```

Con un *bgwriter* más capaz (`lru_maxpages` alto, `delay` menor), la carga de escritura se habría trasladado en parte al proceso auxiliar.

### 4.2. Confirmación asíncrona y *walwriter*

```text
Sesión: INSERT ...; COMMIT (synchronous_commit = off)
  → registro de COMMIT en wal_buffers; la sesión vuelve sin esperar
walwriter (≤ 200 ms después): XLogWrite + fsync
  → la transacción es duradera
Si el servidor cae entre ambos instantes: la transacción se pierde (pero la base es coherente)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Cuándo ajustar y cuándo no

| Situación | Acción |
| --- | --- |
| Procesos cliente con escrituras apreciables en contexto normal | Ajustar el *bgwriter* (`lru_maxpages`, `delay`, `multiplier`) |
| Escrituras de cliente concentradas en `bulkwrite`/`vacuum` | Es el comportamiento de los anillos ([S27D2](S27D2_SHARED_BUFFERS.md)): no lo resuelve el *bgwriter* |
| Caché holgada (pocos desalojos) | No tocar |
| Almacenamiento saturado | Un *bgwriter* más agresivo añade E/S: revisar primero el almacenamiento y los *checkpoints* |
| Escrituras duplicadas evidentes | Reducir `lru_multiplier` |
| Muchas confirmaciones asíncronas | `wal_writer_delay` menor reduce la ventana de pérdida |

### 5.2. Escritores en segundo plano: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 31) |
| --- | --- | --- |
| Escritor de búferes principal | *Checkpointer* (completo) + *bgwriter* (anticipado) | **DBWn** (varios procesos; escritura continua guiada por la cola de *checkpoint* y por la falta de búferes libres) |
| Escrituras por los procesos de usuario | Posibles (último recurso) | Raras (esperan `free buffer waits` mientras DBWn escribe) |
| Escritor del registro | Cualquier proceso + *walwriter* | **LGWR** (y LGnn) |
| Ajuste | Parámetros `bgwriter_*`, `wal_writer_*` | `DB_WRITER_PROCESSES`, E/S asíncrona, `FAST_START_MTTR_TARGET` |

---

## 6. Ejemplos ilustrativos

### 6.1. Efectividad del *bgwriter*

```sql
SELECT buffers_clean, maxwritten_clean, buffers_alloc, stats_reset FROM pg_stat_bgwriter;

SELECT backend_type, writes, write_time
FROM   pg_stat_io
WHERE  object = 'relation' AND context = 'normal'
AND    backend_type IN ('background writer', 'checkpointer', 'client backend');
```

### 6.2. Tasas entre dos muestras

```sql
CREATE TEMP TABLE m0 AS SELECT now() t, buffers_clean, maxwritten_clean, buffers_alloc FROM pg_stat_bgwriter;
-- ... 5 minutos después, en otra transacción ...
SELECT ROUND((b.buffers_clean - m.buffers_clean) / EXTRACT(EPOCH FROM now() - m.t)) AS limpiados_s,
       b.maxwritten_clean - m.maxwritten_clean AS ciclos_limitados,
       ROUND((b.buffers_alloc - m.buffers_alloc) / EXTRACT(EPOCH FROM now() - m.t)) AS asignados_s
FROM   pg_stat_bgwriter b, m0 m;
```

### 6.3. Configuración para escritura intensa (orientativa)

```ini
bgwriter_delay = 20ms
bgwriter_lru_maxpages = 1000
bgwriter_lru_multiplier = 4.0
bgwriter_flush_after = 512kB
```

Tras aplicarla (recarga, sin reinicio), se comparan de nuevo las escrituras de los procesos cliente y la E/S total.

### 6.4. Desactivar la escritura del *bgwriter* (pruebas)

```sql
ALTER SYSTEM SET bgwriter_lru_maxpages = 0;
SELECT pg_reload_conf();
-- Útil para medir cuánto aporta en una prueba de carga; no recomendado en producción con presión de caché
```

### 6.5. Ventana de pérdida con confirmación asíncrona

```sql
SHOW wal_writer_delay;                    -- 200ms → pérdida máxima ≈ 600 ms de confirmaciones asíncronas
ALTER SYSTEM SET wal_writer_delay = '50ms';
SELECT pg_reload_conf();
```

### 6.6. Procesos en el SO

```bash
ps -o pid,pcpu,rss,cmd -u postgres | grep -E 'background writer|walwriter|checkpointer'
pidstat -d -p $(pgrep -f 'background writer') 5      # E/S del bgwriter cada 5 s
```

---

## 7. Enfoque profesional DBA

- **Entender el objetivo** del *bgwriter* (búferes limpios por delante del reloj) frente al del *checkpointer* (recuperabilidad).
- **Conocer su algoritmo** (demanda estimada, multiplicador, límite por ciclo, contador de uso 0, hibernación) para ajustar con criterio.
- **Medir su efectividad** con `pg_stat_io` y `pg_stat_bgwriter`: escrituras de los procesos cliente, `maxwritten_clean`, asignaciones.
- **Ajustar solo cuando hay presión** sobre la caché y escrituras de clientes, vigilando las escrituras duplicadas y la carga del almacenamiento.
- **Conocer el *walwriter*** y la ventana de pérdida de la confirmación asíncrona.
- **Recordar las tareas secundarias** del *bgwriter* (instantáneas para réplicas).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Valores por defecto en servidores de escritura intensa | *Bgwriter* insuficiente (4 MB/s) | Ajustar |
| *Bgwriter* muy agresivo | Escrituras duplicadas, más E/S | Medir antes y después |
| Ajustar el *bgwriter* para resolver lentitud de `COPY`/`VACUUM` | Sin efecto (anillos) | Otras medidas |
| `bgwriter_lru_maxpages = 0` en producción | Escrituras de los procesos cliente | Solo en pruebas |
| `wal_writer_delay` alto con confirmaciones asíncronas | Mayor ventana de pérdida | Valor bajo |
| Interpretar `buffers_clean` sin contexto | Conclusiones erróneas | Comparar con las escrituras de clientes |

---

## 9. Resumen conceptual

- El ***background writer*** escribe búferes sucios **por delante del reloj** para que los procesos encuentren víctimas limpias; el ***checkpointer*** escribe todo lo sucio para la recuperación.
- Su algoritmo estima la **demanda** con una media suavizada de asignaciones, la multiplica por **`bgwriter_lru_multiplier`**, recorre los búferes por delante del reloj y escribe los **sucios con contador de uso 0**, hasta **`bgwriter_lru_maxpages`** por ciclo de **`bgwriter_delay`**; **hiberna** sin actividad.
- También escribe periódicamente los registros de **transacciones en curso** para las réplicas.
- Su efectividad se mide por las **escrituras de los procesos cliente** y **`maxwritten_clean`**; un ajuste excesivo puede provocar **escrituras duplicadas**.
- El ***walwriter*** escribe y sincroniza el WAL cada `wal_writer_delay` y acota la **ventana de pérdida** de la confirmación asíncrona (≈ 3 × `wal_writer_delay`).

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Resource Consumption: Background Writer](https://www.postgresql.org/docs/17/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-BACKGROUND-WRITER)
- [PostgreSQL 17 — Write Ahead Log: Settings (`wal_writer_delay`, `wal_writer_flush_after`)](https://www.postgresql.org/docs/17/runtime-config-wal.html)
- [PostgreSQL 17 — Asynchronous Commit](https://www.postgresql.org/docs/17/wal-async-commit.html)
- [PostgreSQL 17 — `pg_stat_bgwriter` y `pg_stat_io`](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL — código fuente: `src/backend/postmaster/bgwriter.c`, `walwriter.c`, `src/backend/storage/buffer/bufmgr.c` (`BgBufferSync`)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)
