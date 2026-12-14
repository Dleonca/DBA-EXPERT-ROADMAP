# El *redo log buffer* por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los *redo logs* como estructura administrada (registros, vectores de cambio, grupos, miembros, cambios de grupo, condiciones de escritura de LGWR, dimensionamiento, esperas `log file sync` y `log file parallel write`, `NOLOGGING`, ciclo de una confirmación) se estudiaron en [S20D4](S20D4_REDO_LOGS.md); LGWR y sus auxiliares, en [S18D3](S18D3_PROCESOS_BACKGROUND.md); la SGA, en [S31D1](S31D1_SGA_PROFUNDA.md). Este documento estudia el ***redo buffer*** y la **generación de *redo* en memoria**: su estructura (búfer circular, **hebras públicas** y **privadas**); el camino de una entrada de *redo* (asignación de espacio, copia, *latches* `redo allocation`, `redo copy`, `redo writing`); las **hebras privadas** y el ***In-Memory Undo*** (IMU) y cuándo se usan; la **escritura** por LGWR desde la perspectiva del búfer; el **LGWR escalable** (auxiliares LGnn) y la **sincronización adaptativa** de las confirmaciones (*post/wait* frente a sondeo); el **dimensionamiento** de `LOG_BUFFER` y la espera `log buffer space`; las **estadísticas** de *redo* (tamaño, entradas, desperdicio, escrituras); y la relación con el **modo de confirmación**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Cada modificación de un bloque en Oracle genera **vectores de cambio** que se agrupan en **registros de *redo*** y se depositan primero en memoria, en el ***redo log buffer***, antes de que LGWR los escriba en los grupos de *redo* en línea. Como **todas** las transacciones que modifican datos pasan por ahí, el *redo buffer* es un punto de concurrencia crítico: cientos de sesiones generando *redo* a la vez necesitan reservar espacio y copiar sus registros sin estorbarse.

Oracle ha refinado mucho este mecanismo:

| Versión | Avance |
| --- | --- |
| Clásico | Un búfer circular con `redo allocation latch` y *latches* `redo copy` |
| 9i/10g | **Hebras múltiples** (*public strands*) para repartir la asignación |
| 10g | **Hebras privadas** e ***In-Memory Undo***: las transacciones pequeñas generan su *redo* en una zona propia sin contención |
| 11g/12c | **Sincronización adaptativa** de las confirmaciones; **LGWR escalable** con auxiliares |

Entenderlo permite interpretar las esperas `log buffer space`, `latch: redo allocation`, `log file sync` y las estadísticas de *redo* de las sesiones.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura del *redo buffer*

| Elemento | Detalle |
| --- | --- |
| Búfer circular | Zona de la SGA (`Redo Buffers` en `V$SGA`), de tamaño fijo durante la vida de la instancia |
| **Hebras públicas** (*public redo strands*) | El búfer se divide en varias hebras (según el número de CPU), cada una con su propio *latch* de asignación: varias sesiones pueden reservar espacio en paralelo |
| **Hebras privadas** (*private redo strands*) | Zonas de la *shared pool* asignadas a transacciones concretas (§2.3) |
| Bloques de *redo* | Unidad de escritura (tamaño de bloque del archivo de *redo*: 512 bytes o 4 KB) |
| `LOG_BUFFER` | Parámetro de tamaño; el valor real se redondea a gránulos y suele ser mayor que el especificado (Oracle reserva el resto del gránulo con el *redo buffer* y la SGA fija) |
| `V$SGA` / `V$SGAINFO` | `Redo Buffers` |

### 2.2. Camino de una entrada de *redo* (hebra pública)

```text
Sesión modifica un bloque:
 1. Construir los vectores de cambio en su PGA (cambio en el bloque + cambio en el undo)
 2. Calcular el espacio necesario
 3. Tomar un latch "redo copy" (hay varios: se elige uno libre)            ← señala "estoy copiando"
 4. Tomar el latch "redo allocation" de la hebra → reservar espacio (avanzar la posición) → liberarlo
    - si no hay espacio libre en el búfer: pedir a LGWR que escriba y esperar "log buffer space"
    - si el grupo de redo está lleno: provocar un cambio de grupo (log file switch ...)
 5. Copiar los vectores al espacio reservado (sin latch de asignación: en paralelo con otras sesiones)
 6. Liberar el latch "redo copy"
 7. Aplicar los cambios a los bloques en la buffer cache (y marcar el SCN/RBA del cambio)
```

| *Latch* | Protege | Contención indica |
| --- | --- | --- |
| **`redo allocation`** | La reserva de espacio en una hebra | Muchas sesiones generando *redo* en entradas pequeñas y frecuentes |
| **`redo copy`** | Señalar copias en curso (LGWR espera a que terminen antes de escribir ese tramo) | Raro; copias lentas por falta de CPU |
| `redo writing` | Coordinación de LGWR con las peticiones de escritura | Peticiones muy frecuentes |

### 2.3. Hebras privadas e *In-Memory Undo* (IMU)

| Aspecto | Detalle |
| --- | --- |
| Idea | Una transacción pequeña genera su *redo* (y su *undo*, en estructuras IMU) en una **zona privada** de la *shared pool*, **sin tomar *latches* de asignación** en cada cambio |
| Volcado | Al **confirmar** (o al llenarse la zona, o si otra sesión necesita el bloque), el contenido privado se copia de una vez a la hebra pública (*IMU flush*) |
| Ventaja | Menos contención y menos operaciones con *latch* en OLTP con transacciones cortas |
| Límites | Número de hebras privadas e IMU limitado (relacionado con `TRANSACTIONS` y la CPU); transacciones grandes o ciertas operaciones (por ejemplo, con *supplemental logging*, RAC en algunos casos, DDL) no las usan |
| Estadísticas | `IMU commits`, `IMU Flushes`, `IMU contention`, `IMU undo allocation size`, `IMU- failed to get a private strand` |

### 2.4. Escritura del *redo buffer* por LGWR

| Disparador | Detalle ([S20D4](S20D4_REDO_LOGS.md), sección 2.4) |
| --- | --- |
| Confirmación | Una sesión pide escribir hasta su registro de confirmación |
| Cada 3 segundos | Escritura periódica |
| Búfer lleno en un tercio o con 1 MB de *redo* pendiente | Para mantener espacio libre |
| Antes de que DBWn escriba un bloque | Protocolo de escritura anticipada |
| Cambio de grupo | Vaciado |

| Detalle interno | Efecto |
| --- | --- |
| LGWR escribe tramos **contiguos** del búfer | Agrupa el *redo* de muchas sesiones en una sola escritura (**confirmación agrupada**) |
| Espera a los `redo copy` en curso del tramo | No escribe espacio reservado aún no copiado |
| Tras escribir | El espacio del búfer queda libre para reutilizarse (circular) |

### 2.5. LGWR escalable y sincronización adaptativa

| Mecanismo | Detalle |
| --- | --- |
| **LGWR escalable** (12c+) | LGWR coordina procesos auxiliares **LGnn** que escriben en paralelo (sobre todo con varias hebras y miembros); se activa automáticamente según la carga y la CPU |
| ***Post/wait*** | La sesión que confirma espera a que LGWR la **despierte** al terminar la escritura: latencia mínima pero coste de CPU en LGWR con miles de confirmaciones por segundo |
| **Sondeo** (*polling*) | La sesión duerme brevemente y **comprueba** si su *redo* ya está escrito: menos trabajo para LGWR, algo más de latencia |
| **Sincronización adaptativa** (11.2+) | Oracle cambia entre ambos modos según la latencia de escritura y la carga; los cambios se registran en la traza de LGWR (`Log file sync switching to polling` / `to post/wait`) |
| Estadísticas | `redo synch writes`, `redo synch time`, `redo synch poll writes`, `redo synch polls` |

---

## 3. Arquitectura y componentes

### 3.1. Dimensionamiento de `LOG_BUFFER`

| Aspecto | Detalle |
| --- | --- |
| Valor por defecto | Calculado según la CPU y la SGA (decenas de MB en servidores actuales) |
| Señal de búfer pequeño | Esperas **`log buffer space`** y estadística `redo buffer allocation retries` |
| Pero antes de aumentarlo | `log buffer space` también aparece si **LGWR no escribe lo bastante rápido** (almacenamiento del *redo* lento): un búfer mayor solo amortigua picos |
| Búfer muy grande | No suele perjudicar, pero tampoco ayuda si el problema es la E/S |
| Cambio | `LOG_BUFFER` es estático (reinicio) |

### 3.2. Estadísticas de *redo*

| Estadística (`V$SYSSTAT`, `V$SESSTAT`) | Significado |
| --- | --- |
| **`redo size`** | Bytes de *redo* generados |
| `redo entries` | Número de entradas copiadas al búfer |
| `redo size for direct writes` | *Redo* de operaciones de escritura directa |
| `redo buffer allocation retries` | Reintentos por falta de espacio en el búfer |
| `redo log space requests`, `redo log space wait time` | Esperas por cambio de grupo |
| **`redo wastage`** | Bytes "desperdiciados" al escribir bloques de *redo* parcialmente llenos (muchas confirmaciones pequeñas) |
| `redo writes`, `redo blocks written`, `redo write time` | Escrituras de LGWR |
| **`redo synch writes`**, `redo synch time` | Confirmaciones que esperaron una escritura |
| `user commits` | Confirmaciones |
| `redo size` / `user commits` | *Redo* medio por transacción |

### 3.3. Modo de confirmación

| Opción | Efecto en el *redo buffer* y LGWR |
| --- | --- |
| `COMMIT_LOGGING = IMMEDIATE` (por defecto) | Cada confirmación provoca (o se une a) una escritura |
| `COMMIT_LOGGING = BATCH` | El *redo* de la confirmación se escribe con el siguiente lote |
| `COMMIT_WAIT = WAIT` (por defecto) | La sesión espera la escritura (`log file sync`) |
| `COMMIT_WAIT = NOWAIT` | La sesión no espera: riesgo de perder transacciones confirmadas ante una caída ([S20D4](S20D4_REDO_LOGS.md), sección 4.1) |
| `COMMIT WRITE BATCH NOWAIT` | Por sentencia |
| PL/SQL | Dentro de un bloque PL/SQL, las confirmaciones intermedias usan una optimización que solo espera en la **última** (antes de devolver el control al cliente) |

---

## 4. Funcionamiento interno

### 4.1. Una confirmación con sondeo adaptativo

```text
Sesión: COMMIT
 1. Generar el registro de confirmación (en su hebra privada → volcado a la pública, o directamente en la pública)
 2. Si el redo hasta ese punto aún no está escrito: avisar a LGWR (redo writing)
 3. Esperar "log file sync":
      modo post/wait → dormir hasta que LGWR la despierte
      modo polling   → dormir un intervalo, comprobar el último RBA escrito, repetir
 4. LGWR: esperar copias pendientes (redo copy) → escribir el tramo en todos los miembros (log file parallel write)
 5. Devolver "Commit complete"
```

### 4.2. Muchas transacciones pequeñas: dónde se va el tiempo

| Métrica | Valor ilustrativo | Interpretación |
| --- | --- | --- |
| `user commits` | 12 000/s | Confirmaciones fila a fila |
| `redo size` / `user commits` | 900 bytes | Transacciones mínimas |
| `redo wastage` / `redo size` | 35 % | Bloques de *redo* casi vacíos en cada escritura |
| `log file sync` medio | 1,8 ms | Latencia de confirmación |
| `log file parallel write` medio | 0,4 ms | La E/S es rápida: el resto es CPU y planificación |
| Corrección | Agrupar confirmaciones (lotes), revisar el diseño de la aplicación | — |

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico del *redo buffer*

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| `log buffer space` | `redo buffer allocation retries`; latencia de `log file parallel write` | Si LGWR es lento: almacenamiento del *redo*; si no: `LOG_BUFFER` mayor |
| `latch: redo allocation` | Generación intensiva con entradas pequeñas; IMU no usado | Lotes; comprobar IMU |
| `log file sync` alto con `log file parallel write` bajo | CPU, planificación, modo de sincronización, demasiadas confirmaciones | Lotes; revisar la traza de LGWR |
| `log file sync` alto con `log file parallel write` alto | E/S del *redo* | Almacenamiento de baja latencia, separación |
| *Redo* excesivo por transacción | `redo size` por sentencia (`V$SQL` no lo da; usar `V$SESSTAT` o `V$MYSTAT` en pruebas) | Índices innecesarios, actualizaciones que no cambian nada, `NOLOGGING` controlado |

### 5.2. *Redo buffer* de Oracle frente a `wal_buffers` de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S29D1](S29D1_WAL.md)) |
| --- | --- | --- |
| Concurrencia de inserción | Hebras públicas + privadas (IMU) + *latches* | 8 *insertion locks* + reserva por *spinlock* |
| Escritor | LGWR (+ LGnn) | Cualquier proceso + *walwriter* |
| Sincronización de la confirmación | *Post/wait* o sondeo adaptativo | Espera sobre `WALWriteLock` con confirmación agrupada natural |
| Espera por búfer lleno | `log buffer space` | `wal_buffers_full` (la sesión escribe ella misma) |
| Desperdicio | `redo wastage` | Páginas de WAL parcialmente llenas al sincronizar |

---

## 6. Ejemplos ilustrativos

### 6.1. Estadísticas de *redo* de la instancia

```sql
SELECT name, value FROM v$sysstat
WHERE  name IN ('redo size', 'redo entries', 'redo wastage', 'redo buffer allocation retries',
                'redo log space requests', 'redo writes', 'redo synch writes', 'redo synch time',
                'redo synch poll writes', 'user commits', 'IMU commits', 'IMU Flushes', 'IMU contention');
```

### 6.2. *Redo* generado por una operación (prueba)

```sql
SELECT s.value AS redo_antes FROM v$mystat s JOIN v$statname n USING (statistic#) WHERE n.name = 'redo size';
UPDATE app.precios SET importe = importe * 1.02 WHERE categoria = 'A';
SELECT s.value AS redo_despues FROM v$mystat s JOIN v$statname n USING (statistic#) WHERE n.name = 'redo size';
ROLLBACK;
```

### 6.3. Esperas de *redo* con latencias

```sql
SELECT event, total_waits, ROUND(time_waited_micro / NULLIF(total_waits, 0) / 1000, 2) AS ms_media
FROM   v$system_event
WHERE  event IN ('log file sync', 'log file parallel write', 'log buffer space', 'latch: redo allocation');

SELECT * FROM v$event_histogram WHERE event = 'log file sync' ORDER BY wait_time_milli;
```

### 6.4. Cambios de modo de sincronización (traza de LGWR)

```bash
grep -i "switching to" $ORACLE_BASE/diag/rdbms/erp/ERP/trace/ERP_lgwr_*.trc | tail
# kcrfw_update_adaptive_sync_mode: post->poll long#=... sync#=... sync=... poll=...
# Log file sync switching to polling
```

### 6.5. *Latches* de *redo*

```sql
SELECT name, gets, misses, sleeps, immediate_gets, immediate_misses
FROM   v$latch WHERE name IN ('redo allocation', 'redo copy', 'redo writing');
```

### 6.6. Tamaño del búfer

```sql
SHOW PARAMETER log_buffer
SELECT name, bytes FROM v$sgainfo WHERE name = 'Redo Buffers';
```

---

## 7. Enfoque profesional DBA

- **Conocer el camino de una entrada de *redo*** (reserva con `redo allocation`, copia con `redo copy`, hebras públicas y privadas) para interpretar sus esperas.
- **Entender IMU y las hebras privadas** y por qué las transacciones pequeñas no compiten tanto como parece.
- **Diagnosticar `log file sync`** comparándolo con `log file parallel write` y revisando la sincronización adaptativa.
- **No aumentar `LOG_BUFFER` a ciegas**: comprobar antes la E/S del *redo*.
- **Medir el *redo* por transacción** y el desperdicio, y empujar a las aplicaciones hacia lotes.
- **Usar los modos de confirmación relajados** solo con aceptación explícita del riesgo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Confirmación por fila en procesos masivos | `log file sync`, desperdicio, CPU de LGWR | Lotes |
| `LOG_BUFFER` aumentado con E/S lenta | Picos amortiguados pero problema persistente | Almacenamiento |
| `COMMIT_WAIT = NOWAIT` global | Pérdida de transacciones | Solo por sesión y con aceptación |
| *Redo* en almacenamiento compartido con datos | Latencia de LGWR | Separación |
| Cambiar parámetros ocultos de sincronización adaptativa | Comportamiento imprevisto | Solo con Soporte |
| `supplemental logging` sin necesidad | Más *redo*, menos IMU | Activarlo solo si se usa |

---

## 9. Resumen conceptual

- El ***redo buffer*** es un búfer circular de la SGA dividido en **hebras públicas**; las sesiones reservan espacio con el *latch* **`redo allocation`** de una hebra, copian sus vectores señalándolo con **`redo copy`** y aplican después los cambios a los bloques.
- Las **hebras privadas** y el ***In-Memory Undo*** permiten a las transacciones pequeñas generar *redo* y *undo* sin *latches* y volcarlos de una vez al confirmar.
- **LGWR** escribe tramos contiguos (confirmación agrupada) cuando se le pide o periódicamente; el **LGWR escalable** usa auxiliares LGnn y la **sincronización adaptativa** alterna entre *post/wait* y **sondeo**.
- **`log buffer space`** indica búfer pequeño **o** LGWR lento; `log file sync` se interpreta comparándolo con `log file parallel write`.
- Las estadísticas **`redo size`**, `redo entries`, **`redo wastage`**, `redo synch writes` y `user commits` describen la generación de *redo* y su eficiencia.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Redo Log Buffer](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Configuring and Using the Redo Log Files; Sizing the Redo Log Buffer](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Reference: `LOG_BUFFER`, `COMMIT_LOGGING`, `COMMIT_WAIT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: Statistics Descriptions (`redo size`, `redo wastage`, `redo synch writes`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/statistics-descriptions-2.html)
- [Oracle Database 19c — Reference: Wait Events (`log file sync`, `log buffer space`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
