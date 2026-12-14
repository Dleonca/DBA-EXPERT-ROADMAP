# Semana 45 · Día 5 — Replicación y alta disponibilidad: Conflictos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Conflictos en la replicación lógica
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **conflicto** en la replicación lógica es una situación en la que un cambio recibido del publicador **no puede aplicarse** en el suscriptor tal como se esperaba, porque el estado de los datos del suscriptor **no coincide** con el del publicador o viola alguna regla local. Ejemplos: un `INSERT` cuya clave ya existe en el suscriptor, un `UPDATE` de una fila que no existe, una restricción que el dato no cumple o un permiso insuficiente.

### 1.2 Propósito

- Entender **por qué** surgen los conflictos y cómo se manifiestan.
- Conocer el **comportamiento** de PostgreSQL ante cada tipo (detenerse, ignorar, registrar).
- **Resolverlos** sin pérdida ni corrupción de datos.
- **Prevenirlos** con un buen diseño de la topología y de los permisos.

### 1.3 Importancia y contexto

En la replicación física (semana 44) no hay conflictos de datos: el standby es de solo lectura y una copia exacta. En la replicación lógica, el suscriptor es una base de datos **independiente y escribible**, con sus propias restricciones y permisos: los conflictos son posibles y, cuando aparecen, **detienen toda la suscripción** hasta resolverse, haciendo crecer el retraso y la retención de WAL en el publicador. Saber diagnosticarlos y resolverlos con rapidez es una competencia operativa esencial.

---

## 2. Fundamentos y conceptos

### 2.1 Causas de los conflictos

| Causa | Ejemplo |
|---|---|
| **Escrituras locales** en tablas suscritas | Un usuario inserta en el suscriptor una fila con un `id` que después llega del publicador |
| **Sincronización inicial incoherente** | `copy_data = false` con datos que no corresponden al punto de inicio del slot |
| **Divergencia por errores saltados** | Se omitió una transacción (`SKIP`) y las siguientes dependen de ella |
| **Restricciones distintas** en el suscriptor | Un `CHECK` o una clave única que no existe en el publicador |
| **Esquema desincronizado** | Columna ausente, tipo no convertible, `NOT NULL` sin defecto (día 4) |
| **Permisos** | El propietario de la suscripción (o de la tabla) no puede escribir en la tabla destino; políticas RLS |
| **Topologías multiorigen** | Dos publicadores escriben la misma fila (bidireccional o consolidación con claves solapadas) |
| **Triggers** configurados para ejecutarse en réplica | Un trigger `ENABLE ALWAYS` que falla o modifica datos |

### 2.2 Tipos de conflicto y comportamiento

| Situación | Nombre (PG 18) | Comportamiento |
|---|---|---|
| `INSERT` cuya clave (PK o única) ya existe | `insert_exists` | **Error**: la replicación se detiene |
| `UPDATE` cuyo nuevo valor viola una restricción única | `update_exists` | **Error** |
| `UPDATE` de una fila que **no existe** en el suscriptor | `update_missing` | **Se omite** el cambio (y desde PG 18 se registra en el log) |
| `DELETE` de una fila que **no existe** | `delete_missing` | **Se omite** (registrado desde PG 18) |
| `UPDATE`/`DELETE` de una fila modificada localmente por otro origen | `update_origin_differ`, `delete_origin_differ` | **Se aplica** el cambio remoto (el último en llegar gana); desde PG 18 se **detecta y registra** si `track_commit_timestamp = on` |
| `INSERT`/`UPDATE` que viola varias restricciones únicas | `multiple_unique_conflicts` (PG 18) | **Error** |
| Violación de `CHECK`, `NOT NULL`, tipo no convertible, permisos, RLS | — (errores generales) | **Error** |

Antes de PG 18, los casos "missing" y "origin differ" pasaban **silenciosamente** (sin registro), lo que permitía divergencias inadvertidas. PG 18 añade detección, registro detallado en el log y **contadores por tipo** en `pg_stat_subscription_stats` (`confl_insert_exists`, `confl_update_missing`, etc.). Los nombres exactos deben comprobarse en la documentación de la versión.

### 2.3 Qué significa "la replicación se detiene"

Cuando un cambio produce un **error**:

1. El apply worker aborta la transacción remota en curso (ningún cambio de esa transacción queda aplicado).
2. El worker termina con error y se registra en el log del suscriptor el detalle, incluyendo la **transacción remota** y su **LSN de fin** (`finished at`).
3. El launcher **reinicia** el worker tras un intervalo (`wal_retrieve_retry_interval`), que vuelve a recibir y a intentar la **misma transacción**: el error se repite en bucle hasta que se resuelva la causa.
4. Mientras tanto, **ninguna** transacción posterior de esa suscripción se aplica (por respetar el orden de commit): el retraso crece y el slot del publicador retiene WAL.
5. Con `disable_on_error = true` (PG 15+), en lugar de reintentar en bucle, la suscripción se **deshabilita**.

---

## 3. Arquitectura: mecanismos de diagnóstico y resolución

### 3.1 Fuentes de diagnóstico

| Fuente | Información |
|---|---|
| **Log del suscriptor** | Mensaje de error, tabla, operación, **origen** (`pg_<oid>`), **XID remoto** y **LSN de fin** de la transacción |
| `pg_stat_subscription_stats` | `apply_error_count`, `sync_error_count`; contadores de conflictos por tipo (PG 18) |
| `pg_subscription.subenabled` | Si se deshabilitó por error (`disable_on_error`) |
| `pg_stat_subscription` | Si el worker está activo, últimas posiciones |
| Publicador: `pg_replication_slots` | Retraso y WAL retenido por el slot de la suscripción |

### 3.2 Herramientas de resolución

| Herramienta | Uso | Riesgo |
|---|---|---|
| **Corregir los datos del suscriptor** | Eliminar o modificar la fila local que causa el conflicto para que el cambio remoto pueda aplicarse | Requiere entender cuál es el dato correcto |
| **Corregir el esquema o permisos** | Añadir la columna, ajustar la restricción, conceder permisos | Bajo, si se hace coherentemente |
| **`ALTER SUBSCRIPTION ... SKIP (lsn = 'X')`** (PG 15+) | Saltar **la transacción remota completa** que termina en el LSN X | Se pierden **todos** los cambios de esa transacción en el suscriptor: divergencia |
| `pg_replication_origin_advance()` | Avanzar manualmente el origen (método anterior a PG 15) | Puede saltar más de lo deseado; mayor riesgo |
| **Resincronizar la tabla** (día 4) | Volver a copiar la tabla desde el publicador | Periodo de datos incompletos |
| **Recrear la suscripción** | Cuando la divergencia es amplia | Nueva copia inicial completa |

### 3.3 Prioridad de las opciones

```text
1. ¿El error se debe al esquema o a permisos?          → corregirlos (no hay divergencia)
2. ¿Hay una fila local que no debería existir o difiere?  → corregir el dato local y dejar que el
                                                            cambio remoto se aplique
3. ¿La transacción remota no debe aplicarse (y se acepta
    la divergencia, documentada)?                        → SKIP y, si procede, resincronizar
4. ¿La divergencia es amplia o desconocida?             → resincronizar tabla o suscripción
```

---

## 4. Funcionamiento interno

### 4.1 Cómo se localiza la fila en un UPDATE/DELETE

El apply worker usa los valores de la **identidad de réplica** recibidos para buscar la fila:

- Con clave primaria o índice de identidad: búsqueda por índice.
- Con `REPLICA IDENTITY FULL`: búsqueda comparando todas las columnas (por índice si existe uno adecuado en el suscriptor, PG 16+; si no, recorrido secuencial).
- Si **no la encuentra**: `update_missing` / `delete_missing` → se omite el cambio.

Esto significa que, si el suscriptor ha perdido una fila (borrada localmente, o no copiada), los `UPDATE` posteriores **no la recrean**: la divergencia persiste sin error. Es una fuente frecuente de inconsistencias "silenciosas" (visibles en PG 18 en el log y en los contadores).

### 4.2 Bucles y orígenes en topologías bidireccionales

En una configuración bidireccional (A publica a B y B publica a A):

```text
INSERT en A ──► replicado a B ──► (B lo publica) ──► replicado a A ──► duplicado / bucle
```

- PostgreSQL marca los cambios aplicados por replicación con su **origen**. Con **`origin = none`** (PG 16+) en las suscripciones, cada nodo solo recibe los cambios **originados localmente** en el otro, evitando el bucle.
- Esto **no resuelve los conflictos** de escritura concurrente sobre la misma fila en ambos nodos: si A y B actualizan la misma fila a la vez, cada uno aplica el cambio del otro, y los dos nodos pueden quedar con valores distintos (cada uno con el último que le llegó).
- La replicación lógica nativa **no ofrece resolución automática** configurable (como "última escritura gana por marca de tiempo" de forma global) en las versiones estudiadas; PG 18 detecta y registra estos casos. Las soluciones multimaestro robustas son productos o extensiones específicos.

**Diseño recomendado** para bidireccional: **particionar las escrituras** (cada nodo es dueño de un subconjunto de filas o tablas: por región, por rango de claves, por tipo de dato) y usar claves que no colisionen (UUID, secuencias con rangos o incrementos distintos por nodo).

### 4.3 Saltar una transacción con `SKIP`

1. Localizar en el log del suscriptor el **LSN de fin** de la transacción que falla (`finished at X`).
2. `ALTER SUBSCRIPTION s SKIP (lsn = 'X');`
3. El apply worker, al reintentar, omite esa transacción completa y continúa con la siguiente.
4. El valor de `SKIP` se reinicia automáticamente tras usarse.

La transacción omitida puede contener **muchos cambios** en varias tablas, no solo el que falló: todos se pierden en el suscriptor. Debe documentarse y, en general, seguirse de una verificación o resincronización de las tablas afectadas.

### 4.4 Triggers y conflictos

- Los triggers ordinarios del suscriptor **no se disparan** con los cambios replicados (modo réplica).
- Un trigger con `ENABLE REPLICA TRIGGER` o `ENABLE ALWAYS TRIGGER` sí se dispara: si falla, provoca un error de aplicación; si modifica datos, puede causar divergencias.
- Las **claves foráneas** del suscriptor no se validan en los cambios replicados (sus triggers internos no se disparan en modo réplica): el orden de aplicación por transacción mantiene la coherencia si el publicador la tenía, pero datos locales incoherentes no se detectan.

---

## 5. Conceptos técnicos importantes

### 5.1 Prevención

| Medida | Efecto |
|---|---|
| **Revocar escrituras** de los usuarios de aplicación sobre tablas suscritas | Elimina la principal fuente de conflictos |
| **Coordinar el esquema** (día 4) | Evita errores por columnas, tipos o restricciones |
| **Restricciones iguales o más laxas** en el suscriptor | Un `CHECK` más estricto en el suscriptor puede rechazar datos válidos del publicador |
| **Claves no solapadas** en consolidación y bidireccional | Evita `insert_exists` entre orígenes |
| **Particionar las escrituras** en bidireccional | Evita conflictos de actualización concurrente |
| **`origin = none`** en bidireccional (PG 16+) | Evita bucles |
| **Permisos correctos** del propietario de la suscripción y de las tablas | Evita errores de privilegios |
| **`track_commit_timestamp = on`** en el suscriptor (PG 18) | Permite detectar conflictos `*_origin_differ` |

### 5.2 Monitorización y alertas

| Señal | Acción |
|---|---|
| `apply_error_count` creciente | Revisar el log del suscriptor inmediatamente |
| Suscripción deshabilitada (`subenabled = false`) | Error con `disable_on_error`: diagnosticar y resolver |
| Retraso creciente del slot en el publicador | Posible bucle de errores en el suscriptor |
| Contadores de conflictos `*_missing`/`*_origin_differ` (PG 18) | Divergencia silenciosa: investigar |
| Mensajes de error repetidos con el mismo LSN | La misma transacción falla en bucle |

### 5.3 Verificación tras resolver

Después de cualquier `SKIP`, corrección manual o incidente:

- Comparar recuentos y huellas de las tablas afectadas (día 4).
- Si hay diferencias, resincronizar las tablas.
- Documentar la causa, la acción y los datos afectados.

### 5.4 Errores en la sincronización inicial

Un error durante la copia inicial (por ejemplo, una restricción del suscriptor que los datos existentes no cumplen) se contabiliza en `sync_error_count`; el tablesync worker reintenta la copia de esa tabla. Las causas son las mismas (esquema, restricciones, permisos) y se resuelven antes de que la tabla pase a `r`.

---

## 6. Ejemplos ilustrativos

### 6.1 Conflicto por clave duplicada

```text
-- Log del suscriptor (formato aproximado, PG 18)
ERROR:  conflict detected on relation "ventas.clientes": conflict=insert_exists
DETAIL:  Key already exists in unique index "clientes_pkey", modified locally in transaction 55120 at 2026-12-21 09:12:03.211+00.
         Key (id)=(48211); existing local tuple (48211, Ana Torres, Bogotá); remote tuple (48211, Ana Torres, Medellín).
CONTEXT:  processing remote data for replication origin "pg_16420" during message type "INSERT" for replication
          target relation "ventas.clientes" in transaction 913004, finished at B/9D2210A8
```

**Interpretación:** alguien insertó localmente en el suscriptor el cliente 48211 (transacción local 55120); el publicador también lo creó y ahora el `INSERT` replicado choca. En versiones anteriores a PG 18, el mensaje es un error genérico de clave duplicada con el mismo contexto (`finished at`).

### 6.2 Resolución corrigiendo el dato local

```sql
-- En el suscriptor: el dato correcto es el del publicador (fuente de verdad)
DELETE FROM ventas.clientes WHERE id = 48211;
-- El apply worker reintenta y aplica el INSERT remoto
```

```sql
-- Prevenir: impedir escrituras locales en tablas replicadas
REVOKE INSERT, UPDATE, DELETE, TRUNCATE ON ALL TABLES IN SCHEMA ventas FROM app_informes;
```

**Qué representa:** se elimina la fila local conflictiva, la replicación se reanuda sola y se corrige la causa raíz (permisos). No hay divergencia.

### 6.3 Resolución saltando la transacción

```sql
-- Solo si se decide que la transacción remota no debe aplicarse en el suscriptor
ALTER SUBSCRIPTION sub_ventas SKIP (lsn = 'B/9D2210A8');
```

```text
LOG:  logical replication completed skipping transaction at LSN B/9D2210A8
```

**Qué representa:** toda la transacción remota 913004 se omite en el suscriptor, incluidos los demás cambios que pudiera contener. Debe seguirse de una verificación de las tablas afectadas y documentarse.

### 6.4 Estadísticas de errores y conflictos

```sql
SELECT subname, apply_error_count, sync_error_count,
       confl_insert_exists, confl_update_missing, confl_delete_missing,
       confl_update_origin_differ
FROM   pg_stat_subscription_stats;
```

```text
  subname   | apply_error_count | sync_error_count | confl_insert_exists | confl_update_missing | confl_delete_missing | confl_update_origin_differ
------------+-------------------+------------------+---------------------+----------------------+----------------------+----------------------------
 sub_ventas |                37 |                0 |                  37 |                  120 |                    4 |                          0
```

**Interpretación:** 37 errores de aplicación (los reintentos del mismo `insert_exists`) y, además, 120 `UPDATE` y 4 `DELETE` sobre filas inexistentes que se omitieron: hay **divergencia silenciosa** en el suscriptor. Las columnas `confl_*` existen desde PG 18; en versiones anteriores solo los contadores de errores.

### 6.5 Error de permisos

```text
ERROR:  permission denied for table pedidos
CONTEXT:  processing remote data for replication origin "pg_16420" during message type "UPDATE" for replication
          target relation "ventas.pedidos" in transaction 913120, finished at B/9D33A010
```

```sql
-- Corrección: el apply worker actúa como el propietario de la tabla (run_as_owner = false) o de la suscripción
ALTER TABLE ventas.pedidos OWNER TO replica_owner;
-- o conceder los privilegios necesarios según el modelo de seguridad elegido
```

**Qué representa:** un cambio de propietario o de permisos en el suscriptor rompió la aplicación. Se corrige el permiso y la replicación continúa sin divergencia.

### 6.6 Bidireccional con particionado de escrituras

```sql
-- Nodo A (región norte)
CREATE PUBLICATION pub_a FOR TABLE ventas.pedidos;
-- Nodo B (región sur)
CREATE PUBLICATION pub_b FOR TABLE ventas.pedidos;

-- En A
CREATE SUBSCRIPTION sub_desde_b CONNECTION 'host=nodo-b dbname=erp user=repl_logica'
  PUBLICATION pub_b WITH (origin = none, copy_data = false);
-- En B
CREATE SUBSCRIPTION sub_desde_a CONNECTION 'host=nodo-a dbname=erp user=repl_logica'
  PUBLICATION pub_a WITH (origin = none, copy_data = false);
```

```sql
-- Regla de la aplicación: cada nodo solo escribe sus pedidos
-- Claves sin solape: UUID, o secuencias con incrementos distintos
ALTER SEQUENCE ventas.pedidos_id_seq INCREMENT BY 2 RESTART WITH 1;   -- nodo A: impares
ALTER SEQUENCE ventas.pedidos_id_seq INCREMENT BY 2 RESTART WITH 2;   -- nodo B: pares
```

**Qué representa:** `origin = none` evita los bucles; el particionado de escrituras y las claves sin solape evitan los conflictos. Si la aplicación incumple la regla (ambos nodos actualizan el mismo pedido a la vez), los nodos pueden divergir: la replicación lógica nativa no lo impide. (En la práctica, los `RESTART` deben ajustarse por encima de los valores ya usados.)

### 6.7 Detección de divergencias periódica

```sql
-- En publicador y suscriptor, por rangos de clave (ejemplo con rangos de 100.000 ids)
SELECT id / 100000 AS bloque,
       count(*)    AS filas,
       md5(string_agg(md5(t::text), '' ORDER BY id)) AS huella
FROM   ventas.pedidos t
GROUP  BY id / 100000
ORDER  BY bloque;
```

**Qué representa:** comparando las huellas por bloque entre ambos lados (en un momento sin escrituras o tolerando las diferencias del último bloque), se localizan los rangos divergentes, que pueden resincronizarse selectivamente.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL replicación lógica | Oracle GoldenGate (referencia) |
|---|---|---|
| Detección de conflictos | Errores que detienen la aplicación; detección y registro por tipo en PG 18 | **CDR** (*Conflict Detection and Resolution*) configurable por tabla y columna |
| Resolución automática | No configurable de forma general (el cambio remoto se aplica o falla) | Reglas: *USEMAX*, *USEMIN*, *OVERWRITE*, *DISCARD*, por marca de tiempo, etc. |
| Saltar transacciones | `SKIP (lsn)` | `REPERROR`, `DISCARD`, manejo de excepciones con tablas de excepciones |
| Bidireccional | `origin = none` + diseño de la aplicación | Soporte nativo de topologías activa-activa con exclusión de bucles y CDR |

---

## 8. Enfoque profesional DBA

- **Prevenir antes que resolver**: suscriptores sin escrituras locales, esquemas coordinados, restricciones coherentes, claves sin solape.
- **Usar `disable_on_error`** y alertas para detectar los errores en cuanto ocurren.
- **Diagnosticar con el log** del suscriptor: tabla, operación, LSN de fin, tupla local y remota (PG 18).
- **Resolver por orden de preferencia**: corregir esquema/permisos → corregir el dato local → `SKIP` documentado → resincronizar.
- **Vigilar las divergencias silenciosas** (`*_missing`, `*_origin_differ` en PG 18) y verificar periódicamente con huellas.
- **Evitar el multimaestro** salvo con particionado estricto de escrituras y conocimiento claro de sus límites.
- **Documentar** cada conflicto resuelto: causa, acción, datos afectados y medidas preventivas.
- **Recordar el impacto en el publicador**: mientras el conflicto persiste, su slot retiene WAL.

---

## 9. Consideraciones técnicas

- **Un error detiene toda la suscripción** y se reintenta en bucle (salvo `disable_on_error`).
- **`update_missing` y `delete_missing` se omiten** sin error: generan divergencias silenciosas (registradas desde PG 18).
- **`SKIP` omite la transacción completa**, no solo el cambio problemático.
- **El último cambio en llegar gana** en actualizaciones concurrentes de la misma fila en topologías multiorigen.
- **Las claves foráneas del suscriptor** no se validan en cambios replicados; los triggers solo si se configuran para réplica.
- **La detección de conflictos `*_origin_differ`** requiere `track_commit_timestamp = on` en el suscriptor (PG 18).
- **Los nombres y contadores de conflictos** dependen de la versión; antes de PG 18 la información es mucho más limitada.

---

## 10. Resumen conceptual

- Un **conflicto** es un cambio replicado que no encaja con el estado o las reglas del suscriptor.
- Causas principales: **escrituras locales**, **esquemas desincronizados**, **restricciones distintas**, **permisos**, **sincronizaciones incoherentes** y **topologías multiorigen**.
- Los **errores** (`insert_exists`, `update_exists`, restricciones, permisos) **detienen** la suscripción; los casos **missing** se **omiten**; los **origin_differ** se aplican (último en llegar gana).
- PG 18 añade **detección, registro y contadores** de conflictos por tipo.
- Resolución: **corregir esquema/permisos**, **corregir el dato local**, **`ALTER SUBSCRIPTION ... SKIP`** o **resincronizar**.
- En bidireccional: **`origin = none`** evita bucles; el **particionado de escrituras** evita conflictos.
- Prevención, alertas y verificación periódica son la base de una replicación lógica fiable.

---

## 11. Referencias y documentación

- [Logical Replication — Conflicts](https://www.postgresql.org/docs/current/logical-replication-conflicts.html)
- [ALTER SUBSCRIPTION — SKIP](https://www.postgresql.org/docs/current/sql-altersubscription.html)
- [CREATE SUBSCRIPTION — origin, disable_on_error](https://www.postgresql.org/docs/current/sql-createsubscription.html)
- [pg_stat_subscription_stats](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION-STATS)
- [Replication Origin Functions (pg_replication_origin_advance)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-REPLICATION)
- [Logical Replication — Security (propietarios y permisos)](https://www.postgresql.org/docs/current/logical-replication-security.html)
- [Replication — track_commit_timestamp](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html)
- [Oracle GoldenGate — Conflict Detection and Resolution](https://docs.oracle.com/en/middleware/goldengate/) (referencia comparativa)
