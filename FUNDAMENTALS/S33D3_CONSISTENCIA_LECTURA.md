# Consistencia de lectura en Oracle por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** el concepto de lectura consistente (instantánea por SCN, bloques CR, ITL, limpieza diferida, `ORA-01555`, Flashback Query) y su comparación con PostgreSQL se estudiaron en [S11D3](S11D3_MVCC.md); los niveles de aislamiento, en [S11D4](S11D4_AISLAMIENTO.md); los clones CR en la *buffer cache*, en [S31D2](S31D2_BUFFER_CACHE.md) (sección 2.5); la estructura del *undo* (tabla de transacciones, XID, UBA, ITL, limpieza diferida), en [S33D1](S33D1_UNDO_INTERNALS.md). Este documento estudia el **algoritmo** de la lectura consistente: el **SCN** como reloj y cómo se fija el de la consulta; el examen de la **ITL** de cada bloque; la **consulta de la tabla de transacciones** para conocer el estado de una transacción y el caso del *slot* reutilizado (**cota superior** del SCN y lectura consistente de la propia tabla de transacciones); la **reconstrucción** del bloque aplicando la cadena de *undo* (clones CR); la interacción con la **limpieza diferida**; las **variantes de `ORA-01555`** y sus causas internas; el **modo actual** frente al **consistente**; la lectura consistente en **RAC**; las **estadísticas** que la miden y su **coste**; y el aislamiento **serializable** (`ORA-08177`). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Oracle garantiza que cada sentencia (o transacción, en serializable) ve los datos **tal como estaban** en un instante, sin bloquear a nadie. Lo consigue reconstruyendo, cuando hace falta, versiones anteriores de los bloques a partir del *undo*. El mecanismo es elegante pero tiene costes:

- CPU y lecturas de *undo* para construir los clones CR;
- más búferes ocupados por versiones antiguas;
- el riesgo de **`ORA-01555`** cuando el *undo* necesario ya no existe;
- lecturas que **escriben** (limpieza diferida).

Para diagnosticar consultas lentas sobre datos muy modificados, `ORA-01555` "imposibles" o contención en bloques calientes, hay que conocer el algoritmo paso a paso.

---

## 2. Fundamentos y conceptos

### 2.1. El SCN como reloj

| Aspecto | Detalle |
| --- | --- |
| Qué es | Número de 48 bits que crece con el tiempo lógico de la base; se asigna a cada **confirmación** y a otros eventos |
| SCN de la consulta | Se fija al **iniciar la ejecución** de la sentencia (lectura confirmada) o al iniciar la **transacción** (`SERIALIZABLE`, `READ ONLY`, Flashback Query con `AS OF`) |
| Regla de visibilidad | Un cambio es visible si su transacción **confirmó con un SCN menor o igual** que el de la consulta (o es de la propia transacción) |
| En RAC | El SCN se sincroniza entre instancias (algoritmo de propagación, *Lamport*) |

### 2.2. El algoritmo para cada bloque

```text
Lectura consistente del bloque B al SCN S:
 1. Obtener la versión actual del bloque (o un clon CR ya existente con SCN adecuado) de la buffer cache
 2. Examinar la ITL del bloque:
      para cada entrada con transacción no limpiada o con SCN > S:
        a. Consultar el estado de la transacción en la tabla de transacciones de su segmento de undo (XID)
             - activa                          → sus cambios NO son visibles
             - confirmada con SCN ≤ S          → visibles (y se puede limpiar el bloque: limpieza diferida)
             - confirmada con SCN > S          → NO visibles
             - slot reutilizado (secuencia mayor) → la transacción confirmó, pero ¿cuándo? → §2.3
 3. Si algún cambio no es visible:
      clonar el búfer (clon CR) y aplicar el undo siguiendo la cadena desde la UBA de la ITL,
      restaurando también la ITL anterior, hasta que todos los cambios del clon sean visibles al SCN S
 4. Leer las filas del clon (o del bloque si no hizo falta clonar)
```

| Detalle | Consecuencia |
| --- | --- |
| La reconstrucción es **por bloque** | Una consulta larga sobre una tabla muy modificada reconstruye muchos bloques, cada uno con varias lecturas de *undo* |
| La cadena de *undo* puede ser larga | Un bloque modificado miles de veces desde S necesita aplicar miles de registros |
| Clones reutilizables | Otro lector con un SCN compatible puede reutilizar el clon CR |
| Límite de clones por bloque | Al superarlo, se reciclan los más antiguos ([S31D2](S31D2_BUFFER_CACHE.md)) |

### 2.3. *Slot* reutilizado: la cota superior del SCN

| Situación | Tratamiento |
| --- | --- |
| La ITL apunta a un XID cuyo *slot* ya tiene una secuencia mayor | La transacción **confirmó** (el *slot* no se reutiliza mientras esté activa), pero el SCN exacto de confirmación se ha perdido |
| Necesidad | Saber si confirmó **antes** de S |
| Solución | Hacer una **lectura consistente de la propia tabla de transacciones** (la cabecera del segmento de *undo* también tiene *undo*): retroceder sus cambios hasta el SCN S para ver si el *slot* ya había confirmado entonces |
| Si basta con una **cota superior** | Oracle puede establecer que la confirmación fue anterior a cierto SCN (el más antiguo registrado en la tabla de transacciones o en su historial) y, si ese SCN ≤ S, el cambio es visible; la ITL se marca con indicador `U` (*upper bound*) |
| Fallo | Si el *undo* de la tabla de transacciones necesario ya se sobrescribió: **`ORA-01555`** aunque la consulta "no toque" datos modificados recientemente |

### 2.4. Variantes de `ORA-01555`

| Variante | Causa interna | Prevención |
| --- | --- | --- |
| **Clásica**: falta el *undo* de los datos | La consulta necesita reconstruir un bloque, pero los registros de *undo* de la cadena se sobrescribieron (retención insuficiente o extensiones no expiradas robadas) | Retención/tamaño del *undo*; consultas más cortas ([S20D5](S20D5_UNDO.md), sección 4.2) |
| **Por limpieza diferida** | Bloques **no limpiados** tras una gran modificación confirmada hace tiempo; la consulta necesita saber el SCN de confirmación, el *slot* se reutilizó y el *undo* de la tabla de transacciones ya no permite averiguarlo | Recorrer las tablas tras grandes cargas (para limpiarlas) mientras el *undo* existe; retención suficiente |
| **_Fetch across commit_** | Un proceso abre un cursor sobre una tabla y, en el bucle, modifica y confirma sobre la misma tabla: sus propias confirmaciones liberan el *undo* que su cursor necesita | Cambiar el patrón ([S12D2](S12D2_CURSORES.md)) |
| **LOB** | Versiones de LOB (`RETENTION`/`PCTVERSION` del segmento LOB) insuficientes | Configuración del LOB |
| Mensaje | `ORA-01555: snapshot too old: rollback segment number N with name "_SYSSMU5_...$" too small` | El "too small" es histórico: rara vez se resuelve con un segmento mayor; la causa es la retención |

El registro de alertas indica la consulta (`SQL ID`), su duración y el SCN ([S19D5](S19D5_ALERT_LOG.md)).

### 2.5. Modo consistente frente a modo actual

| Modo | Uso | Estadística |
| --- | --- | --- |
| **Consistente** (*consistent get*) | Lecturas de consultas y la fase de búsqueda de los DML | `consistent gets` |
| **Actual** (*current get* / *db block get*) | Obtener la versión **actual** para modificarla, leer cabeceras de segmento, diccionario | `db block gets` |
| Combinación en DML | Se busca en modo consistente y se modifica en modo actual; si difieren de forma relevante, **reinicio** de la sentencia ([S32D1](S32D1_PROCESAMIENTO_SQL.md), sección 3.3) |

---

## 3. Arquitectura y componentes

### 3.1. Estadísticas de la lectura consistente

| Estadística | Significado |
| --- | --- |
| `consistent gets` | Lecturas consistentes de bloques |
| `consistent gets - examination` | Lecturas rápidas bajo el *latch* (índices, *undo*) |
| **`consistent changes`** | Registros de *undo* aplicados en lecturas consistentes |
| **`CR blocks created`** | Clones CR construidos |
| **`data blocks consistent reads - undo records applied`** | Registros de *undo* aplicados a bloques de datos |
| `transaction tables consistent reads - undo records applied` | *Undo* aplicado a tablas de transacciones (§2.3) |
| `transaction tables consistent read rollbacks` | Lecturas consistentes de tablas de transacciones |
| `cleanouts only - consistent read gets`, `cleanouts and rollbacks - consistent read gets` | Limpiezas diferidas durante lecturas |
| `immediate (CR) block cleanout applications` | Limpiezas aplicadas |

| Indicador | Interpretación |
| --- | --- |
| `data blocks consistent reads - undo records applied` / `consistent gets` alto | Las consultas trabajan sobre datos muy modificados en paralelo: coste de reconstrucción |
| `transaction tables consistent reads - undo records applied` > 0 y creciente | Consultas sobre bloques con transacciones antiguas no limpiadas: riesgo de `ORA-01555` por limpieza diferida |

### 3.2. Lectura consistente en RAC

| Aspecto | Detalle |
| --- | --- |
| Clones CR remotos | Si la versión actual del bloque está en otra instancia, esa instancia **construye el clon CR** y lo envía (Cache Fusion) |
| Esperas | `gc cr request`, `gc cr block 2-way/3-way`, `gc cr block busy` (la instancia remota está construyendo el clon), `gc cr multi block request` |
| *Undo* remoto | La reconstrucción puede necesitar *undo* de otra instancia |
| Coste | Las cargas que leen bloques muy modificados en otras instancias generan mucho tráfico de interconexión |

### 3.3. Aislamiento serializable y lectura de solo lectura

| Nivel | Comportamiento |
| --- | --- |
| `READ COMMITTED` (por defecto) | SCN por sentencia |
| **`SERIALIZABLE`** | SCN fijo para toda la transacción; si intenta modificar una fila cambiada por otra transacción confirmada después de su SCN: **`ORA-08177: can't serialize access for this transaction`** |
| `READ ONLY` | SCN fijo para toda la transacción, sin modificaciones |
| Diferencia con PostgreSQL | El `SERIALIZABLE` de Oracle es aislamiento de instantánea (como `REPEATABLE READ` de PostgreSQL), sin detección de anomalías de escritura sesgada ([S11D4](S11D4_AISLAMIENTO.md)) |
| `ORA-08177` "inesperados" | Pueden producirse por ITL insuficiente en el bloque al usar serializable (falta de información para comprobar) |

---

## 4. Funcionamiento interno

### 4.1. Una consulta larga sobre una tabla en plena modificación

```text
10:00:00  Informe empieza: SCN S = 88100000; recorre la tabla PEDIDOS (2 M bloques)
10:00-10:40  Procesos OLTP actualizan pedidos continuamente
Para cada bloque leído por el informe:
  - si nadie lo modificó desde S → lectura directa
  - si lo modificaron 3 veces → clon CR + 3 registros de undo (lecturas de bloques de undo)
  - si lo modificaron 2 000 veces (bloque caliente) → clon CR + 2 000 registros de undo → muy lento
10:40  El informe necesita el undo de un cambio de 10:05 → ya sobrescrito → ORA-01555
Medidas: retención del undo ≥ duración del informe; ejecutar el informe en una standby (Active Data Guard)
         o fuera de la punta; reducir su duración
```

### 4.2. `ORA-01555` por limpieza diferida

```text
Lunes 02:00  Carga masiva: 5 M filas actualizadas en una transacción; COMMIT
             Muchos bloques quedan con la ITL sin limpiar (no estaban en la caché al confirmar)
Lunes-martes Mucha actividad: los slots de las tablas de transacciones se reutilizan miles de veces;
             el undo de esas tablas de transacciones del lunes se sobrescribe
Martes 18:00 Consulta larga que empieza con SCN S lee por primera vez esos bloques:
             ITL → XID del lunes → slot reutilizado → necesita saber si confirmó antes de S
             → lectura consistente de la tabla de transacciones → undo no disponible → ORA-01555
Prevención:  tras la carga, recorrer la tabla (por ejemplo, con la recopilación de estadísticas)
             para que la limpieza se haga mientras el undo aún existe
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| Consulta lenta solo cuando hay actividad de escritura | `consistent changes`, `undo records applied` en la sesión; `db file sequential read` sobre archivos de *undo* (ASH: `CURRENT_OBJ#` = segmentos de *undo*) | Ejecutarla en otro momento o en una réplica; reducir su duración |
| `ORA-01555` con `MAXQUERYLEN` > retención | `V$UNDOSTAT` | Retención y tamaño del *undo* |
| `ORA-01555` con retención aparentemente suficiente | Estadísticas de tablas de transacciones; cargas recientes no limpiadas | Limpieza tras cargas |
| `ORA-01555` en un proceso con bucle y `COMMIT` | Código | Cambiar el patrón |
| `ORA-08177` | Transacciones serializables en conflicto | Reintento o nivel de aislamiento |
| `gc cr block busy` en RAC | Bloques calientes leídos y modificados en instancias distintas | Afinidad de servicios |

### 5.2. Consistencia de lectura: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S28D1](S28D1_MVCC_PROFUNDO.md)) |
| --- | --- | --- |
| Instantánea | Un SCN | `xmin`, `xmax`, lista de XID en curso |
| Versiones antiguas | Reconstruidas **por bloque** desde el *undo* | Ya existen como **tuplas** en el *heap* |
| Coste de leer datos muy modificados | CPU y lecturas de *undo* (clones CR) | Recorrer tuplas muertas (hinchazón) |
| Fallo cuando falta la versión | `ORA-01555` (la consulta falla) | No (las versiones no se eliminan mientras alguien las necesite) |
| Precio de no fallar | — | Hinchazón mientras dure la consulta larga |
| Estado de la transacción | Tabla de transacciones del *undo* (con lectura consistente propia) | CLOG |
| Lecturas que escriben | Limpieza diferida | Bits de pista |

---

## 6. Ejemplos ilustrativos

### 6.1. Coste de lectura consistente de la sesión

```sql
SELECT n.name, s.value
FROM   v$sesstat s JOIN v$statname n USING (statistic#)
WHERE  s.sid = 412
AND    n.name IN ('consistent gets', 'consistent changes', 'CR blocks created',
                  'data blocks consistent reads - undo records applied',
                  'transaction tables consistent reads - undo records applied',
                  'cleanouts only - consistent read gets');
```

### 6.2. Lecturas de *undo* durante una consulta (ASH, con licencia)

```sql
SELECT o.object_name, o.object_type, COUNT(*) AS muestras
FROM   v$active_session_history a LEFT JOIN dba_objects o ON o.object_id = a.current_obj#
WHERE  a.sql_id = '8w3k2t9q1xvzn' AND a.event = 'db file sequential read'
GROUP  BY o.object_name, o.object_type ORDER BY muestras DESC;
-- Si aparecen segmentos _SYSSMU (o current_obj# = 0 con archivos del tablespace de undo), la consulta lee undo
```

### 6.3. Demostración de lectura consistente

```sql
-- Sesión 1
VARIABLE c REFCURSOR
EXEC OPEN :c FOR SELECT saldo FROM app.cuentas WHERE id = 7;      -- SCN fijado al abrir/ejecutar
-- Sesión 2
UPDATE app.cuentas SET saldo = saldo - 100 WHERE id = 7; COMMIT;
-- Sesión 1
PRINT c        -- muestra el saldo ANTERIOR: el bloque se reconstruyó con undo
```

### 6.4. Flashback Query: el mismo mecanismo a petición

```sql
SELECT saldo FROM app.cuentas AS OF TIMESTAMP SYSTIMESTAMP - INTERVAL '10' MINUTE WHERE id = 7;
-- ORA-01555 si el undo de hace 10 minutos ya no está disponible
```

### 6.5. Limpieza tras una carga para evitar `ORA-01555` posteriores

```sql
-- Tras la carga masiva y el COMMIT, recorrer los bloques mientras el undo existe
EXEC DBMS_STATS.GATHER_TABLE_STATS('APP', 'CARGA_DIA', estimate_percent => 100);
-- o un recorrido completo:  SELECT /*+ FULL(t) */ COUNT(*) FROM app.carga_dia t;
```

### 6.6. Serializable

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT saldo FROM app.cuentas WHERE id = 7;
-- (otra sesión modifica y confirma la fila 7)
UPDATE app.cuentas SET saldo = saldo + 1 WHERE id = 7;
-- ORA-08177: can't serialize access for this transaction
```

---

## 7. Enfoque profesional DBA

- **Conocer el algoritmo**: SCN de la consulta, ITL, tabla de transacciones, reconstrucción con la cadena de *undo*, clones CR.
- **Entender la cota superior** y la lectura consistente de las tablas de transacciones, que explican los `ORA-01555` "imposibles".
- **Distinguir las variantes de `ORA-01555`** y aplicar la prevención adecuada (retención, limpieza tras cargas, patrón de la aplicación).
- **Medir el coste** de la lectura consistente con las estadísticas específicas y ASH.
- **Separar las consultas largas** de las zonas de escritura intensiva (otro momento, réplica de lectura).
- **Explicar las diferencias** con PostgreSQL: falla la consulta (Oracle) frente a crece la tabla (PostgreSQL).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Informes largos en horas de escritura intensa | Lentitud y `ORA-01555` | Otro horario, réplica |
| Cargas masivas no seguidas de un recorrido | `ORA-01555` posteriores por limpieza diferida | Recorrido o estadísticas tras la carga |
| Aumentar el tamaño del segmento "too small" | No resuelve | Retención y patrón |
| Serializable sin reintentos | Errores `ORA-08177` | Lógica de reintento |
| RAC con bloques calientes en varias instancias | Tráfico CR | Afinidad de servicios |

---

## 9. Resumen conceptual

- Cada consulta tiene un **SCN**; un cambio es visible si su transacción confirmó con un SCN menor o igual.
- Para cada bloque, Oracle examina la **ITL**, consulta la **tabla de transacciones** del *undo* y, si hay cambios no visibles, construye un **clon CR** aplicando la **cadena de *undo*** del bloque.
- Si el ***slot*** de una transacción se **reutilizó**, Oracle necesita una **cota superior** del SCN de confirmación, lo que puede exigir una lectura consistente de la propia **tabla de transacciones**.
- `ORA-01555` aparece cuando falta el *undo* necesario: de los **datos** (retención), de las **tablas de transacciones** (limpieza diferida tras cargas), por ***fetch across commit*** o en **LOB**.
- La lectura consistente se mide con `consistent changes`, `CR blocks created` y `undo records applied`; en RAC, las versiones CR viajan entre instancias.
- `SERIALIZABLE` fija el SCN para toda la transacción y produce `ORA-08177` ante conflictos de escritura.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (Read Consistency, Statement-Level and Transaction-Level)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Concepts: System Change Numbers](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Administrator's Guide: Managing Undo (Undo Retention)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html)
- [Oracle Database 19c — Error Messages: ORA-01555, ORA-08177](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
- [Oracle Database 19c — Reference: Statistics Descriptions (lecturas consistentes y limpiezas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/statistics-descriptions-2.html)
