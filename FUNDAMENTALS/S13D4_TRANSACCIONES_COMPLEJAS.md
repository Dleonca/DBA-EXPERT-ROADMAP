# Transacciones complejas

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** las transacciones se estudiaron en profundidad en la Semana 11: ciclo de vida, rendimiento del `COMMIT`, ambigüedad del resultado, pools, XA, sagas y *outbox* ([S11D1](S11D1_TRANSACCIONES.md)); propiedades ACID ([S11D2](S11D2_ACID.md)); MVCC ([S11D3](S11D3_MVCC.md)); aislamiento y anomalías ([S11D4](S11D4_AISLAMIENTO.md)); bloqueos y deadlocks ([S11D5](S11D5_LOCKS_DEADLOCKS.md)). Este documento, situado en la semana de optimización, aborda las **transacciones complejas** (varias sentencias, varias tablas, lógica procedural, decisiones intermedias, varios recursos) desde el punto de vista del **diseño y del rendimiento**: la **anatomía** de una transacción compleja (lectura, decisión, escritura) y sus invariantes; el **tiempo de respuesta** de una transacción compuesta y la reducción de viajes de red; el **orden de las sentencias** para minimizar el tiempo de retención de bloqueos y prevenir deadlocks; los patrones seguros frente a carreras (comprobar-y-actuar, reservas, máquinas de estado, claves de idempotencia); el trabajo **oculto** (disparadores, cascadas); el coste de los **savepoints** y el desbordamiento de la caché de subtransacciones de PostgreSQL; las **transacciones distribuidas entre bases** (enlaces de base de datos de Oracle con confirmación en dos fases automática y transacciones dudosas; `postgres_fdw` y `dblink` en PostgreSQL y sus límites de atomicidad); y la **prueba bajo concurrencia** y el monitoreo. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Una transacción simple (un `UPDATE` de una fila) rara vez causa problemas. Las dificultades aparecen con las **transacciones complejas**, que son las que implementan la lógica de negocio real:

- **Emitir una factura**: leer el pedido y sus líneas, validar el cliente y su crédito, calcular impuestos, numerar la factura, insertar cabecera y líneas, actualizar existencias, generar asientos contables, registrar un evento.
- **Transferir fondos**: validar ambas cuentas, comprobar el saldo, debitar, acreditar, registrar movimientos, aplicar comisiones, actualizar límites diarios.
- **Reservar una plaza**: comprobar disponibilidad, bloquear, crear la reserva, cobrar, confirmar.

Estas transacciones combinan **lecturas y decisiones** con **escrituras en varias tablas**, se ejecutan **concurrentemente** cientos de veces por minuto y deben mantener **invariantes** de negocio (el saldo nunca es negativo, la numeración de facturas no tiene huecos ni duplicados, no se vende más de lo que hay). En ellas confluyen todos los temas de la Semana 11 y de esta semana:

| Aspecto | Problema típico |
| --- | --- |
| Concurrencia | Carreras entre la comprobación y la acción, anomalías de aislamiento |
| Bloqueos | Bloqueos retenidos durante toda la transacción, deadlocks por orden de acceso |
| Rendimiento | Decenas de viajes de red, sentencias ineficientes, `COMMIT` lento |
| Tamaño | Disparadores y cascadas que multiplican el trabajo |
| Distribución | Varias bases de datos implicadas sin atomicidad real |
| Fallos | Reintentos que duplican operaciones |

El DBA participa en el **diseño** de estas transacciones, diagnostica sus problemas en producción y propone cambios que suelen tener más impacto que cualquier ajuste del servidor.

---

## 2. Fundamentos y conceptos

### 2.1. Anatomía de una transacción compleja

```text
 ┌─ Fase de lectura ───── leer y validar los datos necesarios (cliente, saldos, existencias)
 │
 ├─ Fase de decisión ──── lógica de negocio: ¿se puede hacer? ¿qué hay que escribir?
 │
 ├─ Fase de escritura ─── INSERT / UPDATE / DELETE en varias tablas
 │
 └─ Confirmación ──────── COMMIT (o ROLLBACK si algo falla)
```

El riesgo de concurrencia está en el **hueco entre la lectura y la escritura**: lo leído puede cambiar antes de escribir (otra transacción vendió la última unidad, otra transferencia redujo el saldo). Hay tres formas de cerrar ese hueco:

| Estrategia | Funcionamiento | Coste |
| --- | --- | --- |
| **Bloquear al leer** (pesimista) | `SELECT ... FOR UPDATE` de lo que se va a modificar | Esperas entre transacciones que tocan los mismos datos |
| **Escritura condicional** (atómica) | La condición se comprueba **en la propia escritura**: `UPDATE ... SET existencias = existencias - 1 WHERE producto_id = :p AND existencias >= 1` | Ninguno adicional; requiere comprobar las filas afectadas |
| **Detectar el conflicto** (optimista) | Versión de fila, o aislamiento `REPEATABLE READ`/`SERIALIZABLE` con reintento ([S11D4](S11D4_AISLAMIENTO.md)) | Reintentos cuando hay conflicto |

### 2.2. Invariantes y dónde protegerlos

| Invariante | Mejor protección |
| --- | --- |
| Unicidad (número de factura, una reserva por plaza y fecha) | Restricción `UNIQUE` / `EXCLUDE` (la base la garantiza sin carreras) |
| Valor dentro de límites (saldo ≥ 0, existencias ≥ 0) | Restricción `CHECK` + escritura condicional |
| Integridad referencial | Claves foráneas |
| Reglas entre filas (máximo de reservas por cliente, al menos un responsable de guardia) | `SERIALIZABLE` (PostgreSQL), materializar el conflicto, bloqueos de asesoramiento ([S11D4](S11D4_AISLAMIENTO.md), sección 5.1) |
| Reglas entre sistemas | Patrones de compensación ([S11D1](S11D1_TRANSACCIONES.md), sección 5.3) |

Principio: **lo que se puede declarar, se declara**. Una restricción en la base no tiene carreras, no depende de que todo el código la respete y sirve de última línea de defensa aunque la lógica de la aplicación tenga errores.

### 2.3. Unidad de trabajo y límites de la transacción

| Regla de diseño | Motivo |
| --- | --- |
| Una transacción = **una unidad de trabajo de negocio** | Atomicidad con sentido: todo o nada de la operación |
| **Quien llama** controla la transacción; los subprogramas internos no confirman | Composición: varias operaciones pueden formar una transacción mayor ([S7D3](S7D3_PROCEDIMIENTOS.md), [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)) |
| Sin esperas externas dentro de la transacción (usuarios, servicios web, colas lentas) | Bloqueos y horizontes retenidos ([S11D1](S11D1_TRANSACCIONES.md), sección 5.1) |
| Validaciones costosas **antes** de abrir la transacción (o antes de los bloqueos) | Menos tiempo con recursos retenidos |
| Efectos externos **después** del `COMMIT` (o mediante *outbox*) | No repetirlos en reintentos, no producirlos si se revierte |

### 2.4. Idempotencia

Una transacción compleja puede **reintentarse**: por un error de serialización, un deadlock, un fallo de red durante el `COMMIT` ([S11D1](S11D1_TRANSACCIONES.md), sección 4.3), o porque el cliente pulsó dos veces. Si no es **idempotente**, el reintento duplica la operación (dos cobros, dos facturas).

La técnica estándar es la **clave de idempotencia**: el cliente genera un identificador único por operación lógica (por ejemplo, un UUID por intento de pago) que la transacción guarda con una restricción `UNIQUE`. Un reintento de una operación ya confirmada choca con la restricción, y la transacción devuelve el resultado original en lugar de repetirla.

### 2.5. Trabajo oculto en las transacciones

Una sentencia aparentemente simple puede desencadenar mucho trabajo dentro de la transacción:

| Fuente | Efecto |
| --- | --- |
| **Disparadores** | Sentencias adicionales por fila o por sentencia, en otras tablas (auditoría, agregados, historial) |
| **Claves foráneas con `ON DELETE CASCADE`** | Borrados en cadena en tablas hijas (y nietas), con sus bloqueos y su undo/WAL |
| Comprobación de claves foráneas | Bloqueos de fila en las tablas padre (`FOR KEY SHARE` en PostgreSQL) y búsquedas en las hijas al borrar (sin índice, recorridos completos; [S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 3.4) |
| Mantenimiento de índices | Proporcional al número de índices de cada tabla modificada |
| Vistas materializadas *on commit* (Oracle) | Trabajo de refresco en el `COMMIT` |
| Replicación lógica / CDC | Volumen de cambios a decodificar |

Al analizar una transacción lenta o con muchos bloqueos, hay que inventariar este trabajo implícito: a menudo es la causa principal.

---

## 3. Arquitectura y componentes

### 3.1. Dónde reside la lógica de la transacción

| Ubicación | Viajes de red | Ventajas | Inconvenientes |
| --- | --- | --- | --- |
| **Aplicación** (una sentencia por llamada) | Uno por sentencia (+ `BEGIN`/`COMMIT`) | Lógica en el lenguaje de la aplicación, pruebas y despliegue habituales | Latencia multiplicada; la transacción (y sus bloqueos) dura lo que todos los viajes |
| **Aplicación con lotes o canalización** | Pocos | Menos latencia sin mover la lógica | No siempre posible si cada paso depende del resultado del anterior |
| **Procedimiento almacenado** | Uno por transacción | Mínima latencia y duración de los bloqueos; lógica cerca de los datos | Código en PL/pgSQL o PL/SQL, despliegue y pruebas específicos ([S12D1](S12D1_PLPGSQL_AVANZADO.md), [S12D4](S12D4_PLSQL_AVANZADO.md)) |
| **Sentencias SQL compuestas** (CTE con modificación de datos en PostgreSQL, `MERGE`, `INSERT ALL`) | Uno | Varias operaciones en una sentencia atómica | Legibilidad; no toda la lógica es expresable |

Con una latencia de red de 1 ms y 20 sentencias, una transacción en la aplicación tarda al menos 22 ms solo en esperas de red, y **retiene sus bloqueos** durante todo ese tiempo; en un procedimiento, la misma lógica puede tardar 2 ms. En transacciones con mucha contención (filas calientes), esta diferencia determina el rendimiento máximo del sistema ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 5.5).

### 3.2. Savepoints y subtransacciones

| Uso legítimo | Ejemplo |
| --- | --- |
| Paso **opcional** cuyo fallo no debe abortar la transacción | Intentar asignar un cupón; si falla, continuar sin él |
| Tratar un error **esperado** de forma local | Insertar y, si existe, actualizar (aunque `ON CONFLICT`/`MERGE` es preferible) |
| Bloques de excepción en PL/pgSQL y PL/SQL | Implícitos en los manejadores de excepciones |

Coste por motor:

| Motor | Coste de un savepoint |
| --- | --- |
| **Oracle** | Ligero: marca en el undo; la reversión a un savepoint deshace con undo |
| **PostgreSQL** | Cada savepoint (y cada bloque `BEGIN ... EXCEPTION` de PL/pgSQL que se ejecuta) crea una **subtransacción**; si escribe, recibe su propio XID ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.4) |

**Desbordamiento de subtransacciones en PostgreSQL**: cada proceso guarda en memoria compartida los XID de sus subtransacciones, **hasta 64**. Si una transacción tiene más de 64 subtransacciones con XID activas a la vez (por ejemplo, un bucle con un bloque de excepción por fila que escribe), su caché **se desborda**: a partir de ese momento, **todas** las sesiones que toman instantáneas mientras dura esa transacción deben consultar `pg_subtrans` (en disco, a través de una caché SLRU) para resolver la visibilidad. En sistemas con mucha concurrencia, y especialmente en las **réplicas**, esto provoca contención visible como esperas `SubtransSLRU`/`SubtransBuffer` y una caída general del rendimiento. PostgreSQL 17 permite dimensionar esa caché (`subtransaction_buffers`), lo que mitiga pero no elimina el problema; la solución de fondo es evitar transacciones con cientos de subtransacciones.

### 3.3. Transacciones distribuidas entre bases en Oracle: enlaces de base de datos

Una transacción que modifica datos en la base local y, a través de un **enlace de base de datos** (*database link*), en una base remota, es una **transacción distribuida**: Oracle coordina automáticamente la **confirmación en dos fases**:

| Elemento | Descripción |
| --- | --- |
| **Coordinador global** | La base donde se ejecuta el `COMMIT` |
| **Sitio del punto de confirmación** (*commit point site*) | La base con mayor `COMMIT_POINT_STRENGTH`; no se prepara, confirma primero, y su decisión determina el resultado global |
| Fase de preparación | Las demás bases preparan la transacción (garantizan que podrán confirmar) |
| Fase de confirmación | El sitio del punto de confirmación confirma; después, el resto |
| **Transacciones dudosas** (*in-doubt*) | Si falla la red o una base entre la preparación y la confirmación, la transacción queda dudosa en alguna base: sus **bloqueos se mantienen**, y otras sesiones que intentan acceder a esos datos reciben **`ORA-01591: lock held by in-doubt distributed transaction`** |
| Proceso **RECO** | Resuelve automáticamente las transacciones dudosas cuando se restablece la comunicación |
| Resolución manual | `DBA_2PC_PENDING`, `DBA_2PC_NEIGHBORS`; `COMMIT FORCE 'id'` / `ROLLBACK FORCE 'id'` (tras averiguar la decisión del sitio del punto de confirmación); `DBMS_TRANSACTION.PURGE_LOST_DB_ENTRY` para limpiar entradas huérfanas |
| `DISTRIBUTED_LOCK_TIMEOUT` | Tiempo de espera de los bloqueos en transacciones distribuidas (60 s por defecto); al superarlo, `ORA-02049` |

Implicaciones: las transacciones distribuidas son **más lentas** (más viajes de red, dos fases), **más frágiles** (dependen de la red y de la disponibilidad de todas las bases) y pueden dejar **bloqueos dudosos** que el DBA debe resolver. Las **consultas** remotas también abren una transacción distribuida en la base local (con implicaciones como la necesidad de `COMMIT` o `ROLLBACK` para liberar recursos del enlace).

### 3.4. Transacciones entre bases en PostgreSQL: `postgres_fdw` y `dblink`

| Mecanismo | Comportamiento transaccional |
| --- | --- |
| **`postgres_fdw`** | Abre una transacción en el servidor remoto la primera vez que la transacción local lo usa; la transacción remota usa **`REPEATABLE READ`** (o `SERIALIZABLE` si la local lo es) para tener una instantánea estable entre las consultas remotas. Al confirmar la transacción local, `postgres_fdw` **confirma la remota justo antes** (en la fase previa a la confirmación local). **No** hay confirmación en dos fases: si la confirmación remota tiene éxito y después falla la local (o falla una de varias remotas), el resultado queda **inconsistente**. Las opciones `parallel_commit` (15+) y `parallel_abort` (16+) confirman o abortan en paralelo varias remotas para reducir la latencia |
| **`dblink`** | Conexiones independientes: cada sentencia remota se ejecuta en su propia transacción (en autocommit) salvo que se controle explícitamente con `BEGIN`/`COMMIT` remotos; no está ligada a la transacción local. Se usa a veces para emular transacciones autónomas |
| `PREPARE TRANSACTION` manual | Posible implementar una confirmación en dos fases controlada por la aplicación en ambas bases, con todos los problemas de las transacciones preparadas ([S11D1](S11D1_TRANSACCIONES.md), sección 3.5) |

Conclusión práctica: en PostgreSQL, las escrituras en varias bases **no son atómicas** con las herramientas estándar. Los diseños que requieren consistencia entre bases usan patrones asíncronos (*outbox*, colas, replicación lógica) o asumen y vigilan el riesgo de inconsistencia.

---

## 4. Funcionamiento interno

### 4.1. Orden de las sentencias y tiempo de bloqueo

Los bloqueos de fila se adquieren al escribir y se mantienen **hasta el final de la transacción**. Por tanto, el **orden** de las sentencias determina cuánto tiempo se retiene cada bloqueo:

```text
 Orden A (malo para la contención)            Orden B (mejor)
 1. UPDATE contador_global   ← fila caliente  1. Validaciones y lecturas (sin bloqueos)
 2. Validar cliente (consultas lentas)        2. INSERT factura, líneas (filas nuevas, sin contención)
 3. INSERT factura                            3. UPDATE existencias (filas de producto)
 4. INSERT líneas                             4. UPDATE contador_global   ← fila caliente, al final
 5. UPDATE existencias                        5. COMMIT
 6. COMMIT
 La fila caliente se retiene durante 2–6      La fila caliente se retiene solo durante 4–5
```

Reglas:

| Regla | Motivo |
| --- | --- |
| Lecturas y validaciones **antes** de bloquear | No retener bloqueos mientras se calcula |
| Filas **calientes** (contadores, saldos muy usados) **al final** | Minimizar su tiempo de retención, que limita el rendimiento máximo |
| Bloquear en un **orden global consistente** (por tabla y por clave) | Prevenir deadlocks ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 5.4) |
| Escritura condicional en lugar de leer y después escribir | Un solo acceso y sin hueco de carrera |
| Detectar pronto la imposibilidad (sin saldo, sin existencias) | Abortar antes de hacer trabajo y adquirir bloqueos |

Estas reglas pueden entrar en conflicto (el orden global consistente frente a "lo caliente al final"); el diseño debe priorizar la **ausencia de deadlocks** y, dentro de esa restricción, minimizar la retención de las filas más disputadas.

### 4.2. Numeraciones sin huecos

Algunos requisitos legales exigen **numeraciones consecutivas sin huecos** (facturas). Las **secuencias** no sirven: no son transaccionales (un número obtenido en una transacción revertida se pierde, dejando un hueco) y en Oracle con caché, incluso un reinicio deja huecos.

La implementación habitual es una fila contador por serie, que se **bloquea y actualiza** dentro de la transacción de la factura:

```text
UPDATE serie_factura SET ultimo = ultimo + 1 WHERE serie = 'A' RETURNING ultimo   ← bloquea la fila hasta el COMMIT
```

Esto **serializa** todas las facturas de la serie: el rendimiento máximo es `1 / duración de la parte de la transacción posterior a ese UPDATE`. Por eso esta actualización debe ir **lo más tarde posible** en la transacción, justo antes del `COMMIT`, y la transacción debe ser corta. Si el volumen no lo permite, se discute con el negocio la alternativa (numerar en un proceso posterior, series por sucursal o caja).

### 4.3. Tiempo de respuesta de una transacción compuesta

```text
tiempo ≈ Σ (tiempo de cada sentencia) + Σ (viajes de red) + tiempo de espera de bloqueos + tiempo del COMMIT
```

| Componente | Diagnóstico | Reducción |
| --- | --- | --- |
| Sentencias individuales | `pg_stat_statements`, `V$SQLSTATS`, planes ([S13D3](S13D3_PLANES_EJECUCION.md)) | Optimización de SQL |
| Viajes de red | Número de sentencias por transacción; esperas `ClientRead` / `SQL*Net message from client` | Procedimientos, lotes, sentencias compuestas |
| Bloqueos | Esperas `Lock` / `enq: TX` | Orden de sentencias, transacciones más cortas |
| `COMMIT` | `WALSync` / `log file sync` | Almacenamiento del registro, agrupación ([S11D1](S11D1_TRANSACCIONES.md), sección 3.3) |

Instrumentar la transacción (etiquetas como `application_name` en PostgreSQL, `MODULE`/`ACTION` en Oracle) permite agrupar sus sentencias y medir su tiempo total en producción.

### 4.4. Transacciones complejas y aislamiento

| Nivel | Implicaciones para una transacción compleja |
| --- | --- |
| Lectura confirmada | Cada sentencia ve un estado distinto: las lecturas de la fase de lectura pueden ser inconsistentes entre sí (sesgo de lectura); hay que bloquear o usar escrituras condicionales |
| Lectura repetible / instantánea | Todas las lecturas ven el mismo estado; conflictos de escritura → error y reintento de **toda** la transacción |
| `SERIALIZABLE` (PostgreSQL) | Protege también las reglas entre filas; más reintentos posibles, especialmente con transacciones largas y que leen mucho |

Cuanto más larga y compleja la transacción, más probable el conflicto y más costoso el reintento: otra razón para mantenerlas cortas.

---

## 5. Conceptos técnicos importantes

### 5.1. Patrones seguros

| Problema | Patrón inseguro | Patrón seguro |
| --- | --- | --- |
| Descontar existencias | `SELECT existencias` → si hay, `UPDATE ... SET existencias = :nuevo` | `UPDATE ... SET existencias = existencias - :n WHERE producto_id = :p AND existencias >= :n` y comprobar filas afectadas |
| Crear si no existe | `SELECT` → si no hay, `INSERT` (dos sesiones insertan) | `INSERT ... ON CONFLICT DO NOTHING/UPDATE` (PostgreSQL), `MERGE` (con restricción única detrás), capturar la violación de unicidad |
| Transición de estado | `SELECT estado` → si es `PENDIENTE`, `UPDATE estado = 'APROBADO'` | `UPDATE ... SET estado = 'APROBADO' WHERE id = :id AND estado = 'PENDIENTE'` (la transición solo ocurre una vez) |
| Reserva de un recurso único (plaza, franja horaria) | Comprobar disponibilidad y después insertar | Restricción `UNIQUE` (plaza, fecha) o `EXCLUDE` (rangos solapados) e inserción directa |
| Operación repetible por el cliente | Insertar sin control | Clave de idempotencia con `UNIQUE` |
| Saldo entre dos cuentas | Bloquear en el orden de la petición | Bloquear ambas en orden de identificador |
| Paso opcional | Bloque de excepción alrededor de cada fila en un bucle | Validación previa; savepoint solo donde sea imprescindible |

### 5.2. Prueba bajo concurrencia

Las carreras y deadlocks no aparecen en pruebas con un solo usuario. Las transacciones complejas deben probarse:

| Técnica | Herramienta |
| --- | --- |
| Varias sesiones intercaladas manualmente | Dos terminales con `psql`/SQL*Plus, pasos alternados ([S11D4](S11D4_AISLAMIENTO.md), sección 6) |
| Carga concurrente con scripts propios | `pgbench -f script.sql -c 50` (PostgreSQL); Swingbench, JMeter o scripts en paralelo (ambos) |
| Inyección de retardos | `pg_sleep()` / `DBMS_SESSION.SLEEP` entre la lectura y la escritura para ampliar la ventana de carrera |
| Pruebas de aislamiento de PostgreSQL | El marco *isolation tester* del código fuente de PostgreSQL permite especificar permutaciones de pasos entre sesiones |
| Verificación de invariantes | Consultas tras la carga: saldos negativos, duplicados, sumas que no cuadran |

### 5.3. Monitoreo de transacciones complejas en producción

| Señal | PostgreSQL | Oracle |
| --- | --- | --- |
| Transacciones largas | `pg_stat_activity.xact_start` | `V$TRANSACTION.START_TIME` |
| Esperas de bloqueo | `wait_event_type = 'Lock'`, `log_lock_waits` | `enq: TX - row lock contention` |
| Deadlocks | `pg_stat_database.deadlocks`, log | `alert.log`, trazas |
| Errores de serialización | Log (SQLSTATE 40001), métricas de la aplicación | `ORA-08177` en la aplicación |
| Proporción de reversiones | `xact_rollback` / `xact_commit` | `user rollbacks` / `user commits` |
| Subtransacciones desbordadas | Esperas `SubtransSLRU`/`SubtransBuffer`; `pg_stat_slru` | — |
| Transacciones distribuidas dudosas | `pg_prepared_xacts` (si se usa 2PC manual) | `DBA_2PC_PENDING` |

### 5.4. Revisión de diseño de una transacción compleja: lista de comprobación

| Pregunta | Riesgo si la respuesta es mala |
| --- | --- |
| ¿Qué invariantes protege y cómo? ¿Están declarados en la base? | Datos inconsistentes bajo concurrencia |
| ¿Cuántos viajes de red hace? | Latencia y bloqueos prolongados |
| ¿En qué orden bloquea? ¿Es el mismo en todas las rutas de código? | Deadlocks |
| ¿Dónde están las filas calientes en la secuencia? | Rendimiento máximo limitado |
| ¿Contiene esperas externas? | Bloqueos y horizontes retenidos |
| ¿Es idempotente? ¿Cómo se reintenta? | Duplicados |
| ¿Qué trabajo oculto desencadena (disparadores, cascadas)? | Transacción mucho mayor de lo previsto |
| ¿Usa savepoints en bucles? | Subtransacciones desbordadas (PostgreSQL) |
| ¿Implica otras bases? ¿Con qué garantías? | Inconsistencias o transacciones dudosas |
| ¿Qué nivel de aislamiento necesita? | Anomalías o reintentos excesivos |
| ¿Se ha probado bajo concurrencia? | Errores que solo aparecen en producción |

---

## 6. Ejemplos ilustrativos

### 6.1. Transferencia: orden de bloqueo, validación e idempotencia (PostgreSQL)

```sql
CREATE TABLE banca.operacion (
    clave_idempotencia uuid PRIMARY KEY,
    tipo        text        NOT NULL,
    resultado   jsonb       NOT NULL,
    creada      timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION banca.transferir(p_clave uuid, p_origen bigint, p_destino bigint, p_importe numeric)
RETURNS jsonb
LANGUAGE plpgsql
SET search_path = banca, pg_temp
AS $$
DECLARE
    v_res jsonb;
    v_n   int;
BEGIN
    -- 1. Idempotencia: si la operación ya se hizo, devolver su resultado
    SELECT resultado INTO v_res FROM operacion WHERE clave_idempotencia = p_clave;
    IF FOUND THEN
        RETURN v_res;
    END IF;

    IF p_importe <= 0 OR p_origen = p_destino THEN
        RAISE EXCEPTION 'Transferencia no válida' USING ERRCODE = '22023';
    END IF;

    -- 2. Bloquear ambas cuentas en orden de identificador (evita deadlocks)
    PERFORM 1 FROM cuenta WHERE cuenta_id IN (p_origen, p_destino) ORDER BY cuenta_id FOR UPDATE;

    -- 3. Débito condicional: falla si no hay saldo (además de la restricción CHECK saldo >= 0)
    UPDATE cuenta SET saldo = saldo - p_importe
    WHERE  cuenta_id = p_origen AND saldo >= p_importe;
    GET DIAGNOSTICS v_n = ROW_COUNT;
    IF v_n = 0 THEN
        RAISE EXCEPTION 'Saldo insuficiente' USING ERRCODE = 'P0001';
    END IF;

    UPDATE cuenta SET saldo = saldo + p_importe WHERE cuenta_id = p_destino;

    INSERT INTO movimiento (cuenta_id, importe, clave_idempotencia)
    VALUES (p_origen, -p_importe, p_clave), (p_destino, p_importe, p_clave);

    v_res := jsonb_build_object('estado', 'OK', 'origen', p_origen, 'destino', p_destino, 'importe', p_importe);
    -- 4. Registrar la operación; si otra sesión con la misma clave se adelantó, la PK lo impide
    INSERT INTO operacion (clave_idempotencia, tipo, resultado) VALUES (p_clave, 'TRANSFERENCIA', v_res);
    RETURN v_res;
END;
$$;
```

Una sola llamada desde la aplicación (un viaje de red), bloqueos en orden, condición de saldo en la escritura, y un reintento con la misma clave devuelve el resultado original. Si dos reintentos concurrentes llegan a la vez, el segundo espera los bloqueos de las cuentas y, al continuar, la clave primaria de `operacion` provoca un error de duplicado que la aplicación trata como "ya realizada".

### 6.2. La misma transferencia en Oracle

```sql
CREATE OR REPLACE PROCEDURE banca.transferir(
    p_clave   IN RAW, p_origen IN NUMBER, p_destino IN NUMBER, p_importe IN NUMBER,
    p_estado  OUT VARCHAR2) AS
    v_dummy  NUMBER;
BEGIN
    BEGIN
        SELECT 1 INTO v_dummy FROM banca.operacion WHERE clave_idempotencia = p_clave;
        p_estado := 'YA_REALIZADA';
        RETURN;
    EXCEPTION WHEN NO_DATA_FOUND THEN NULL;
    END;

    FOR r IN (SELECT cuenta_id FROM banca.cuenta
              WHERE cuenta_id IN (p_origen, p_destino)
              ORDER BY cuenta_id FOR UPDATE) LOOP
        NULL;                                   -- bloqueo en orden de identificador
    END LOOP;

    UPDATE banca.cuenta SET saldo = saldo - p_importe
    WHERE  cuenta_id = p_origen AND saldo >= p_importe;
    IF SQL%ROWCOUNT = 0 THEN
        RAISE_APPLICATION_ERROR(-20010, 'Saldo insuficiente');
    END IF;

    UPDATE banca.cuenta SET saldo = saldo + p_importe WHERE cuenta_id = p_destino;

    INSERT INTO banca.movimiento (cuenta_id, importe, clave_idempotencia)
    SELECT p_origen, -p_importe, p_clave FROM dual UNION ALL
    SELECT p_destino, p_importe, p_clave FROM dual;

    INSERT INTO banca.operacion (clave_idempotencia, tipo) VALUES (p_clave, 'TRANSFERENCIA');
    p_estado := 'OK';
    -- Sin COMMIT: lo decide quien llama
END;
/
```

Nota sobre Oracle: `SELECT ... FOR UPDATE` en un cursor con `ORDER BY` bloquea **todas** las filas al abrir el cursor ([S12D2](S12D2_CURSORES.md), sección 4.1), en el orden en que las encuentra; para garantizar el orden de bloqueo, una alternativa robusta es bloquear cada cuenta con un `SELECT ... FOR UPDATE` individual, primero la de menor identificador.

### 6.3. Reserva de existencias sin carreras

```sql
-- Reserva de varias líneas de un pedido: una sentencia, condición en la escritura (PostgreSQL)
WITH solicitado AS (
    SELECT producto_id, cantidad
    FROM   unnest($1::bigint[], $2::int[]) AS s(producto_id, cantidad)
    ORDER  BY producto_id                                    -- orden consistente de bloqueo
),
reservado AS (
    UPDATE inventario i
    SET    disponible = i.disponible - s.cantidad,
           reservado  = i.reservado  + s.cantidad
    FROM   solicitado s
    WHERE  i.producto_id = s.producto_id AND i.disponible >= s.cantidad
    RETURNING i.producto_id
)
SELECT (SELECT count(*) FROM solicitado) AS pedidas,
       (SELECT count(*) FROM reservado)  AS reservadas;
-- Si reservadas < pedidas: la aplicación (o la función que lo envuelve) hace ROLLBACK de la transacción
```

`ORDER BY` en la CTE no garantiza el orden en que el `UPDATE ... FROM` bloquea las filas (depende del plan); para un orden estricto, se bloquean primero las filas con `SELECT ... ORDER BY producto_id FOR UPDATE`. El ejemplo ilustra la escritura condicional; el orden de bloqueo debe garantizarse de forma explícita cuando el riesgo de deadlock es real.

### 6.4. Máquina de estados con transición condicional

```sql
-- Aprobar una solicitud solo si sigue pendiente (ambos motores)
UPDATE solicitud
SET    estado = 'APROBADA', aprobada_por = :usuario, aprobada_en = CURRENT_TIMESTAMP
WHERE  solicitud_id = :id AND estado = 'PENDIENTE';
-- 1 fila: transición realizada
-- 0 filas: ya no estaba pendiente (otra sesión la aprobó o rechazó): informar, sin efectos dobles
```

### 6.5. Numeración de facturas sin huecos, al final de la transacción

```sql
-- PostgreSQL (dentro de la función de emisión, tras insertar cabecera provisional y líneas)
UPDATE facturacion.serie SET ultimo = ultimo + 1 WHERE serie = p_serie
RETURNING ultimo INTO v_numero;                                 -- bloquea la fila de la serie hasta el COMMIT
UPDATE facturacion.factura SET numero = v_numero, serie = p_serie WHERE factura_id = v_factura_id;
-- inmediatamente después: COMMIT (en quien llama)
```

Cuanto más tarde se toma el número, menos tiempo se mantiene bloqueada la serie y mayor es el número de facturas por segundo que admite.

### 6.6. Subtransacciones en un bucle y su efecto (PostgreSQL)

```sql
-- Patrón problemático: un bloque de excepción por fila que escribe → una subtransacción con XID por fila
DO $$
DECLARE r record;
BEGIN
    FOR r IN SELECT * FROM staging.cliente_externo LOOP
        BEGIN
            INSERT INTO ventas.cliente (cliente_ext, nombre) VALUES (r.cliente_ext, r.nombre);
        EXCEPTION WHEN unique_violation THEN
            NULL;
        END;
    END LOOP;
END;
$$;
-- Con más de 64 subtransacciones activas, la caché se desborda mientras dure la transacción

-- Alternativa sin subtransacciones
INSERT INTO ventas.cliente (cliente_ext, nombre)
SELECT cliente_ext, nombre FROM staging.cliente_externo
ON CONFLICT (cliente_ext) DO NOTHING;
```

```sql
-- Señales de contención por subtransacciones
SELECT wait_event_type, wait_event, count(*)
FROM   pg_stat_activity
WHERE  wait_event IN ('SubtransSLRU', 'SubtransBuffer')
GROUP  BY 1, 2;

SELECT name, blks_hit, blks_read FROM pg_stat_slru WHERE name = 'subtransaction';
```

### 6.7. Transacción distribuida y transacciones dudosas (Oracle)

```sql
-- Transacción que modifica la base local y una remota
UPDATE ventas.pedido SET estado = 'FACTURADO' WHERE pedido_id = 991234;
INSERT INTO contab.asiento@CONTAB_LINK (origen, referencia, importe) VALUES ('VENTAS', 991234, 250);
COMMIT;      -- confirmación en dos fases automática
```

```sql
-- Tras un corte de red durante el COMMIT: transacciones dudosas
SELECT local_tran_id, global_tran_id, state, mixed, fail_time, retry_time
FROM   dba_2pc_pending;

SELECT local_tran_id, in_out, database, interface FROM dba_2pc_neighbors;

-- Si RECO no puede resolverla y se confirma (con el sitio del punto de confirmación) que se confirmó:
COMMIT FORCE '7.12.4482';
-- y, una vez resuelta en todas las bases, limpiar si queda la entrada
EXEC DBMS_TRANSACTION.PURGE_LOST_DB_ENTRY('7.12.4482');
```

La resolución manual debe tomar **la misma decisión** que el sitio del punto de confirmación; forzar lo contrario produce una inconsistencia entre bases (indicada por `MIXED = 'yes'`).

### 6.8. Escritura en dos bases con `postgres_fdw`: el riesgo

```sql
-- PostgreSQL local con una tabla foránea en el servidor de contabilidad
BEGIN;
UPDATE ventas.pedido SET estado = 'FACTURADO' WHERE pedido_id = 991234;
INSERT INTO contab_remoto.asiento (origen, referencia, importe) VALUES ('VENTAS', 991234, 250);
COMMIT;
-- postgres_fdw confirma la transacción remota justo antes de la local, sin confirmación en dos fases:
-- si la confirmación local fallase después, el asiento existiría sin el pedido facturado.
```

Para requisitos de consistencia estricta entre ambas bases, el diseño habitual es registrar el evento en la base local (tabla *outbox*) y que un proceso lo aplique en la remota de forma idempotente ([S11D1](S11D1_TRANSACCIONES.md), sección 5.4).

### 6.9. Prueba de concurrencia con `pgbench`

```text
-- transferencia.sql (script de pgbench)
\set origen  random(1, 1000)
\set destino random(1, 1000)
\set importe random(1, 50)
SELECT banca.transferir(gen_random_uuid(), :origen, :destino, :importe);
```

```bash
pgbench -n -f transferencia.sql -c 64 -j 8 -T 300 banco
```

```sql
-- Verificación de invariantes tras la prueba
SELECT count(*) AS saldos_negativos FROM banca.cuenta WHERE saldo < 0;
SELECT sum(saldo) AS total FROM banca.cuenta;                     -- debe coincidir con el total inicial
SELECT deadlocks, xact_rollback FROM pg_stat_database WHERE datname = 'banco';
```

Las transferencias entre las mismas cuentas en sentidos opuestos (origen y destino intercambiados) ejercitan exactamente el caso de deadlock que el orden de bloqueo previene; los errores por "saldo insuficiente" o por transferencias no válidas (origen igual a destino) son esperados y no indican fallos.

---

## 7. Enfoque profesional DBA

- **Revisar el diseño** de las transacciones complejas con una lista de comprobación: invariantes, viajes de red, orden de bloqueo, filas calientes, esperas externas, idempotencia, trabajo oculto, savepoints, bases implicadas, aislamiento y pruebas de concurrencia.
- **Declarar los invariantes en la base** (restricciones únicas, de exclusión, de comprobación, claves foráneas) como última línea de defensa.
- **Promover patrones seguros**: escrituras condicionales, `ON CONFLICT`/`MERGE`, transiciones de estado condicionales, claves de idempotencia, bloqueo en orden consistente.
- **Reducir la duración** de las transacciones: lógica en procedimientos o sentencias compuestas donde aporte, validaciones antes de bloquear, filas calientes al final, efectos externos después del `COMMIT`.
- **Inventariar el trabajo oculto** (disparadores, cascadas, índices) al diagnosticar transacciones lentas o con contención.
- **Evitar savepoints en bucles** en PostgreSQL y vigilar las esperas por subtransacciones, sobre todo en las réplicas.
- **Gestionar las transacciones distribuidas**: en Oracle, vigilar y saber resolver las transacciones dudosas (`DBA_2PC_PENDING`, `ORA-01591`); en PostgreSQL, conocer los límites de atomicidad de `postgres_fdw`/`dblink` y preferir patrones asíncronos para la consistencia entre bases.
- **Exigir pruebas bajo concurrencia** con verificación de invariantes antes de llevar a producción transacciones complejas nuevas o modificadas.
- **Instrumentar y monitorear** las transacciones complejas en producción (duración, esperas, deadlocks, reintentos, reversiones).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Comprobar y después actuar en sentencias separadas | Carreras: sobreventa, duplicados | Escritura condicional, restricciones, `ON CONFLICT` |
| Invariantes solo en la aplicación | Violaciones por concurrencia o errores de código | Restricciones declarativas |
| Muchas sentencias desde la aplicación | Latencia y bloqueos prolongados | Procedimientos, lotes, sentencias compuestas |
| Filas calientes actualizadas al principio | Serialización de todas las transacciones | Al final de la transacción |
| Orden de bloqueo distinto entre rutas de código | Deadlocks | Orden global por tabla y clave |
| Esperas externas dentro de la transacción | Bloqueos y horizontes retenidos | Fuera de la transacción; *outbox* |
| Reintentos sin idempotencia | Operaciones duplicadas | Claves de idempotencia |
| Disparadores y cascadas no inventariados | Transacciones mucho más pesadas de lo previsto | Revisión del trabajo implícito |
| Bloques de excepción por fila en PostgreSQL | Desbordamiento de subtransacciones; contención en réplicas | Operaciones por conjuntos; validación previa |
| Numeración sin huecos con secuencias | Huecos | Fila contador bloqueada al final de la transacción |
| Fila contador bloqueada al principio | Rendimiento máximo muy bajo | Tomar el número justo antes del `COMMIT` |
| Transacciones distribuidas por enlaces de Oracle | Lentitud, transacciones dudosas, `ORA-01591`, `ORA-02049` | Minimizar; vigilar `DBA_2PC_PENDING`; procedimiento de resolución |
| Resolver manualmente una transacción dudosa con la decisión equivocada | Inconsistencia entre bases | Averiguar la decisión del sitio del punto de confirmación |
| Escrituras en varias bases con `postgres_fdw` | Inconsistencias si falla la confirmación local | Patrones asíncronos idempotentes |
| Transacciones complejas solo probadas con un usuario | Carreras y deadlocks en producción | Pruebas de concurrencia con verificación de invariantes |
| Aislamiento insuficiente para reglas entre filas | Anomalías | `SERIALIZABLE` o materialización del conflicto |

---

## 9. Resumen conceptual

- Una **transacción compleja** combina **lectura**, **decisión** y **escritura** en varias tablas; el riesgo de concurrencia está en el hueco entre lo leído y lo escrito, que se cierra **bloqueando al leer**, con **escrituras condicionales** o **detectando el conflicto** y reintentando.
- Los **invariantes** se protegen preferentemente con **restricciones declarativas**; las reglas entre filas, con aislamiento serializable o materialización del conflicto.
- Una transacción es **una unidad de trabajo** controlada por quien llama, sin esperas externas, con validaciones antes de bloquear y efectos externos después del `COMMIT`; debe ser **idempotente** (claves de idempotencia) porque puede reintentarse.
- Su tiempo es la suma de sentencias, **viajes de red**, esperas de bloqueo y `COMMIT`; mover la lógica a procedimientos o sentencias compuestas reduce la latencia y el tiempo de retención de los bloqueos.
- El **orden de las sentencias** importa: bloqueo en **orden consistente** para evitar deadlocks y **filas calientes al final** para minimizar su retención; las numeraciones sin huecos serializan las transacciones de su serie.
- El **trabajo oculto** (disparadores, cascadas, claves foráneas, índices) puede dominar el coste.
- Los **savepoints** son baratos en Oracle; en PostgreSQL crean **subtransacciones**, y más de 64 activas con XID **desbordan** la caché y provocan contención global (esperas `SubtransSLRU`), especialmente en réplicas.
- Las transacciones entre bases en **Oracle** usan **confirmación en dos fases automática** por enlaces, con riesgo de **transacciones dudosas** (`DBA_2PC_PENDING`, `ORA-01591`, RECO, `COMMIT FORCE`); en **PostgreSQL**, `postgres_fdw` confirma las remotas antes de la local **sin** dos fases, por lo que la consistencia entre bases se logra mejor con patrones asíncronos.
- Las transacciones complejas se **prueban bajo concurrencia** verificando los invariantes, y se **monitorean** en producción.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Transactions (tutorial) y SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
- [PostgreSQL — Subtransactions](https://www.postgresql.org/docs/current/subxacts.html)
- [PostgreSQL — Data-Modifying Statements in WITH](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)
- [PostgreSQL — INSERT ... ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT)
- [PostgreSQL — postgres_fdw: Transaction Management](https://www.postgresql.org/docs/current/postgres-fdw.html#POSTGRES-FDW-TRANSACTION-MANAGEMENT)
- [PostgreSQL — dblink](https://www.postgresql.org/docs/current/dblink.html)
- [PostgreSQL — Resource Consumption: SLRU buffers (`subtransaction_buffers`)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — `pg_stat_slru`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-SLRU-VIEW)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [PostgreSQL — Isolation tester (`src/test/isolation/README`)](https://github.com/postgres/postgres/blob/master/src/test/isolation/README)

### Oracle Database

- [Oracle Database 19c — Concepts: Transactions (savepoints, transacciones distribuidas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Administrator's Guide: Distributed Transactions Concepts (confirmación en dos fases, sitio del punto de confirmación)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/distributed-transactions-concepts.html)
- [Oracle Database 19c — Administrator's Guide: Managing Distributed Transactions (transacciones dudosas, `COMMIT FORCE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-distributed-transactions.html)
- [Oracle Database 19c — Reference: `DBA_2PC_PENDING`, `DBA_2PC_NEIGHBORS`, `COMMIT_POINT_STRENGTH`, `DISTRIBUTED_LOCK_TIMEOUT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_TRANSACTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_TRANSACTION.html)
- [Oracle Database 19c — SQL Language Reference: MERGE, SELECT ... FOR UPDATE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
