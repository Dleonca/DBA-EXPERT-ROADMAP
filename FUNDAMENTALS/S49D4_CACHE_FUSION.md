# Semana 49 · Día 4 — Alta disponibilidad empresarial: Cache Fusion

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Cache Fusion
> **Motor:** Oracle Database RAC (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Cache Fusion** es el mecanismo de Oracle RAC que mantiene la **coherencia** de los buffer caches de todas las instancias, permitiendo que un bloque de datos que está en la memoria de una instancia sea **transferido directamente** a otra instancia a través del **interconnect** privado, en lugar de escribirse en disco y volver a leerse. Las instancias del clúster se comportan, en la práctica, como si compartieran una única caché global.

### 1.2 Propósito

- Garantizar que todas las instancias vean una **imagen consistente** de los datos (lecturas consistentes y modificaciones coordinadas).
- **Evitar E/S a disco** para compartir bloques entre instancias (transferencias de memoria a memoria).
- Coordinar el **acceso concurrente** a los mismos bloques desde varias instancias.
- Permitir la **recuperación** rápida tras el fallo de una instancia.

### 1.3 Importancia y contexto

Cache Fusion es lo que hace posible RAC (día 1) y, a la vez, lo que determina su rendimiento: cada vez que una instancia necesita un bloque que otra tiene, se paga el coste de una transferencia por la red. Entender sus modos, sus mensajes y sus eventos de espera (`gc ...`) es imprescindible para diagnosticar problemas de rendimiento en RAC y para diseñar aplicaciones que escalen.

---

## 2. Fundamentos y conceptos

### 2.1 El problema de la coherencia

Cada instancia tiene su propio buffer cache. Si dos instancias pudieran modificar independientemente su copia del mismo bloque, los datos se corromperían. Cache Fusion establece reglas:

- En un momento dado, solo **una** instancia puede tener un bloque en modo **exclusivo actual** (para modificarlo).
- Varias instancias pueden tener copias para **lectura consistente** o en modo **compartido**.
- Las transferencias y cambios de modo se coordinan a través del **Global Cache Service (GCS)**.

### 2.2 Servicios y directorio

| Componente | Función |
|---|---|
| **GCS** (*Global Cache Service*) | Coordina el acceso a los bloques de datos entre instancias; procesos **LMS** |
| **GES** (*Global Enqueue Service*) | Coordina los bloqueos (enqueues) globales y otros recursos (library cache, diccionario); procesos **LMD**, **LCK0** |
| **GRD** (*Global Resource Directory*) | Estructura distribuida en la SGA de todas las instancias que registra, para cada recurso (bloque o enqueue), qué instancias lo tienen y en qué modo |
| **Instancia maestra** | Para cada recurso, una instancia (determinada por un hash, y modificable por *remastering*) mantiene su información completa en el GRD |

### 2.3 Tipos de imagen de un bloque

| Imagen | Descripción |
|---|---|
| **Current** (actual) | La versión más reciente del bloque; necesaria para modificarlo |
| **CR** (*Consistent Read*) | Versión reconstruida del bloque tal como era en un SCN anterior (con undo), para lecturas consistentes |
| **PI** (*Past Image*) | Copia de un bloque modificado que una instancia **conserva** tras enviar la versión actual a otra instancia; sirve para recuperar sin tener que escribir el bloque a disco en cada transferencia, y se descarta cuando el bloque actual se escribe a disco |

### 2.4 Modos de un recurso de bloque

| Modo | Significado |
|---|---|
| **Null (N)** | La instancia no tiene derechos sobre el bloque |
| **Shared (S)** | Puede leer (varias instancias a la vez) |
| **Exclusive (X)** | Puede modificar (una sola instancia) |

Y un rol: **local** (solo esta instancia ha tenido el bloque modificado) o **global** (ha habido modificaciones en varias instancias y existen *past images*).

### 2.5 Transferencias de 2 y 3 vías

Cuando una instancia necesita un bloque:

| Caso | Mensajes | Descripción |
|---|---|---|
| **2 vías** (*2-way*) | Solicitante → maestro (que es quien tiene el bloque) → envía el bloque | El maestro del recurso es también quien lo tiene en caché |
| **3 vías** (*3-way*) | Solicitante → maestro → (redirige) → instancia que tiene el bloque → envía el bloque al solicitante | El maestro y el poseedor del bloque son instancias distintas |
| **Grant** (concesión) | Solicitante → maestro → "léelo del disco" | Ninguna instancia tiene el bloque: el GCS concede permiso para leerlo de disco |

En un clúster de **dos nodos**, las transferencias son como máximo de **2 vías**; a partir de tres nodos pueden aparecer las de **3 vías**, algo más costosas. El número máximo de saltos por transferencia es **tres**, independientemente del número de nodos: por eso RAC escala en número de nodos sin que cada acceso se encarezca indefinidamente.

---

## 3. Arquitectura y componentes

### 3.1 Flujo de una solicitud de bloque actual

```text
Instancia 1 (solicitante)      Instancia 3 (maestra del recurso)      Instancia 2 (tiene el bloque en X)
        │ 1. solicitud (X) ───────────────►│                                        │
        │                                  │ 2. reenvía la solicitud ──────────────►│
        │                                  │                                        │ 3. guarda PI,
        │◄─────────────────────────── 4. envía el bloque current por el interconnect┤    cede el modo
        │ 5. confirma al maestro ─────────►│ (actualiza el GRD)                     │
        │ modifica el bloque (X)           │                                        │
```

Proceso implicado: **LMS** en las instancias que envían bloques y procesan solicitudes; el solicitante espera en un evento `gc current ...`.

### 3.2 Lectura consistente (CR)

Si una sesión necesita leer el bloque tal como era en su SCN de consulta:

- La instancia que tiene el bloque puede **construir** la versión CR (aplicando undo) y enviarla.
- Si construirla es costoso o el bloque está muy disputado, el GCS puede indicar al solicitante que lo construya él mismo (*grant*), o enviar el bloque actual para que lo construya.
- El servidor de bloques CR tiene mecanismos de protección (*light works rule*) para no saturarse construyendo versiones.

### 3.3 Interconnect

| Requisito | Motivo |
|---|---|
| **Red privada dedicada** | Aislar el tráfico de Cache Fusion y de latidos |
| **Baja latencia** | Cada transferencia la paga; MAA recomienda latencias de microsegundos a pocos cientos de microsegundos |
| **Alto ancho de banda** (10/25/40/100 GbE, InfiniBand en Exadata) | Bloques de 8 KB a gran ritmo |
| **Jumbo frames** (MTU 9000), configurados de extremo a extremo | Un bloque de 8 KB en una sola trama |
| **Redundancia** (HAIP, bonding) | Un fallo de red provocaría expulsiones de nodos |
| **Protocolo** | UDP (habitual) o RDS sobre InfiniBand (Exadata) |
| Procesos LMS con **prioridad de tiempo real** | Responder a las solicitudes con mínima latencia aunque el nodo esté cargado |

### 3.4 Remastering dinámico

- Inicialmente, la instancia maestra de cada recurso se asigna por hash.
- Si un objeto (o un rango de bloques) se accede **mayoritariamente** desde una instancia, el GCS puede **remasterizar** ese objeto hacia ella (*dynamic resource remastering*), de modo que sus accesos sean locales (sin mensajes al maestro remoto).
- El remastering también ocurre durante la **reconfiguración** tras la entrada o salida de instancias.

---

## 4. Funcionamiento interno

### 4.1 Eventos de espera `gc`

| Evento | Significado |
|---|---|
| **`gc cr block 2-way`** / **`3-way`** | Se recibió un bloque CR de otra instancia en 2 o 3 saltos |
| **`gc current block 2-way`** / **`3-way`** | Se recibió un bloque actual de otra instancia |
| **`gc cr grant 2-way`** / **`gc current grant 2-way`** | Concesión para leer el bloque del disco (ninguna instancia lo tenía) |
| **`gc cr block busy`** / **`gc current block busy`** | El bloque se recibió, pero la instancia remota tardó en enviarlo (estaba ocupado: por ejemplo, tuvo que escribir redo antes — *log flush*) |
| **`gc buffer busy acquire`** | Otra sesión de **la misma instancia** ya está solicitando ese bloque; esta sesión espera |
| **`gc buffer busy release`** | Una sesión de **otra instancia** ha solicitado el bloque y esta instancia espera a liberarlo |
| **`gc cr block congested`** / **`gc current block congested`** | El LMS remoto estaba saturado (congestión de CPU o colas) |
| **`gc cr request`** / **`gc current request`** | Espera en curso (eventos *placeholder* que, al terminar, se contabilizan como alguno de los anteriores) |
| **`gc cr block lost`** / **`gc current block lost`** | Se perdió un bloque en el interconnect y hubo que reenviarlo: indica **problemas de red** |
| **`gc cr multi block request`** | Lecturas multibloque en RAC |

En AWR, la clase de espera **Cluster** agrupa estos eventos.

### 4.2 Bloque ocupado y escritura de redo

Antes de enviar un bloque **modificado** a otra instancia, la instancia que lo tiene debe garantizar que el **redo** de esos cambios está escrito (para poder recuperarlo). Si el redo aún no se ha escrito, el LMS pide a LGWR que lo escriba (*log flush*) y espera: el solicitante ve `gc current block busy`. Por eso una E/S lenta del redo en una instancia penaliza a las **demás** instancias del RAC.

### 4.3 Recuperación tras el fallo de una instancia

1. LMON detecta la salida de la instancia; el GRD se **congela**.
2. Los recursos cuyo maestro era la instancia caída se **remasterizan** en las supervivientes.
3. Se identifican los bloques que la instancia caída tenía modificados (gracias a las *past images* y al GRD) y que requieren recuperación.
4. Una instancia superviviente lee el **thread de redo** de la caída y **recupera solo esos bloques** (roll forward); el resto de la base de datos sigue disponible.
5. Las transacciones no confirmadas se deshacen (rollback) después.

Las *past images* y el GRD permiten que la recuperación se limite a los bloques afectados y que comience rápidamente.

### 4.4 Patrones que generan contención global

| Patrón | Efecto | Mitigación |
|---|---|---|
| **Índice sobre una clave monótonamente creciente** (secuencia, fecha) con inserciones desde todas las instancias | Todas las inserciones van al **último bloque hoja**: el bloque viaja constantemente entre instancias (`gc buffer busy`, `enq: TX - index contention`) | Particionado hash del índice, índice de clave inversa (con contrapartidas en consultas por rango), claves que incluyan el número de instancia, servicios que concentren las inserciones en una instancia |
| **Secuencias sin caché o con `ORDER`** | Cada `NEXTVAL` requiere coordinación global (`enq: SQ`, `row cache lock`) | `CACHE` grande (por ejemplo, 1000+) y `NOORDER`; en 18c+, **secuencias escalables** (`SCALE`) que incorporan el número de instancia |
| **Tablas pequeñas muy actualizadas** (contadores, colas, tablas de control) | Bloques calientes compartidos | Rediseño, particionado, afinidad por servicio |
| **Bloques de cabecera de segmento** con inserciones masivas | Contención en la gestión de espacio | ASSM (gestión automática de espacio en segmentos), particionado |
| **Cargas que acceden a los mismos datos desde todas las instancias** | Mucha transferencia | Servicios con afinidad: dirigir cada carga a ciertas instancias |

---

## 5. Conceptos técnicos importantes

### 5.1 Métricas de salud de Cache Fusion

| Métrica | Valor orientativo | Fuente |
|---|---|---|
| Tiempo medio de recepción de un bloque CR o current | Del orden de **cientos de microsegundos a ~1 ms** en redes modernas; valores de varios ms indican problemas | AWR (sección *Global Cache and Enqueue Services - Workload Characteristics*), `GV$SYSSTAT` |
| Bloques perdidos (`gc blocks lost`) | **0** (cualquier valor sostenido es anómalo) | `GV$SYSSTAT` |
| Proporción de esperas de clase Cluster en DB time | Baja; si domina, investigar | AWR, ASH |
| Tiempo de proceso en el LMS (construcción y envío) | Bajo | AWR |

### 5.2 Diagnóstico

1. **ASH/AWR global** (`awrgrpt.sql`, ASH con `INST_ID`): qué sentencias y objetos generan esperas `gc`.
2. **Objeto y bloque**: `CURRENT_OBJ#`, `CURRENT_FILE#`, `CURRENT_BLOCK#` en ASH para los eventos `gc`.
3. **Distinguir causas**:
   - Esperas `gc ... block 2-way/3-way` con tiempos normales pero muy numerosas → **diseño de la aplicación** (mucho compartido entre instancias).
   - Tiempos medios altos, `lost`, `congested` → **red** o **carga** en el LMS/nodo remoto.
   - `gc ... busy` → bloques calientes o **redo lento** en la instancia remota.
4. **Interconnect**: estadísticas de red del sistema operativo (errores, descartes, reensamblado de paquetes UDP), MTU, configuración de NICs.

### 5.3 Servicios como herramienta de rendimiento

Dirigir una carga a un subconjunto de instancias mediante **servicios** (día 5) reduce las transferencias de bloques: si toda la contabilidad se ejecuta en la instancia 1 y todo el comercio electrónico en la 2, los bloques de cada aplicación se quedan mayoritariamente en "su" instancia (y el remastering dinámico ayuda a que el acceso sea local). Es la técnica principal para que RAC escale con aplicaciones que no fueron diseñadas para él.

### 5.4 Cache Fusion y lecturas en paralelo

- La ejecución en paralelo puede repartir esclavos entre instancias (`PARALLEL_FORCE_LOCAL` controla si se limitan a la instancia local).
- Las lecturas directas (*direct path reads*) no pasan por el buffer cache y, por tanto, no generan tráfico de Cache Fusion por los bloques leídos (pero requieren puntos de control de los objetos implicados).

---

## 6. Ejemplos ilustrativos

### 6.1 Esperas de clase Cluster en ASH

```sql
SELECT inst_id, event, COUNT(*) AS muestras
FROM   gv$active_session_history
WHERE  wait_class = 'Cluster'
  AND  sample_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
GROUP  BY inst_id, event
ORDER  BY muestras DESC
FETCH  FIRST 10 ROWS ONLY;
```

```text
INST_ID EVENT                        MUESTRAS
------- ---------------------------- --------
      1 gc buffer busy acquire           1842
      2 gc buffer busy release           1610
      1 gc current block busy             722
      2 gc current block 2-way            401
```

**Interpretación:** sesiones de ambas instancias compiten por los mismos bloques (`buffer busy acquire/release`), y los bloques llegan "ocupados": patrón típico de un **bloque caliente** modificado desde las dos instancias. Requiere Diagnostics Pack.

### 6.2 Identificar el objeto caliente

```sql
SELECT o.owner, o.object_name, o.object_type, COUNT(*) AS muestras
FROM   gv$active_session_history a
JOIN   dba_objects o ON o.object_id = a.current_obj#
WHERE  a.event LIKE 'gc%busy%'
  AND  a.sample_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
GROUP  BY o.owner, o.object_name, o.object_type
ORDER  BY muestras DESC
FETCH  FIRST 5 ROWS ONLY;
```

```text
OWNER  OBJECT_NAME       OBJECT_TYPE  MUESTRAS
------ ----------------- ------------ --------
VENTAS PEDIDOS_PK        INDEX            3011
VENTAS PEDIDOS           TABLE             640
```

**Interpretación:** el índice de clave primaria de `PEDIDOS`, cuya clave procede de una secuencia, es el punto caliente: todas las inserciones desde ambas instancias van a su último bloque hoja.

### 6.3 Mitigación: secuencia escalable e índice particionado

```sql
-- 18c+: la secuencia antepone un prefijo con el número de instancia y de sesión
ALTER SEQUENCE ventas.pedidos_seq CACHE 1000 NOORDER;
-- o recrear como secuencia escalable:
CREATE SEQUENCE ventas.pedidos_seq2 SCALE EXTEND CACHE 1000;

-- Alternativa: índice de clave primaria particionado por hash (reparte las inserciones)
-- (sustituir el índice de una PK en producción requiere una ventana y un plan de cambio)
CREATE UNIQUE INDEX ventas.pedidos_pk_h ON ventas.pedidos (id)
  GLOBAL PARTITION BY HASH (id) PARTITIONS 16 ONLINE;
ALTER TABLE ventas.pedidos DROP CONSTRAINT pedidos_pk;
ALTER TABLE ventas.pedidos ADD CONSTRAINT pedidos_pk PRIMARY KEY (id) USING INDEX ventas.pedidos_pk_h;
```

**Qué representa:** dos técnicas habituales para eliminar el bloque hoja caliente: valores de clave que no son consecutivos entre instancias (secuencia escalable) o un índice repartido en 16 particiones (16 "últimos bloques" en lugar de uno). Ambas tienen efectos en consultas por rango y en el tamaño de las claves que deben evaluarse; el cambio de índices en producción requiere planificación.

### 6.4 Rendimiento del interconnect

```sql
SELECT inst_id, name, value
FROM   gv$sysstat
WHERE  name IN ('gc cr blocks received', 'gc cr block receive time',
                'gc current blocks received', 'gc current block receive time',
                'gc blocks lost', 'gc blocks corrupt')
ORDER  BY inst_id, name;
```

```sql
-- Tiempo medio de recepción (ms); "receive time" se expresa en centésimas de segundo
SELECT r.inst_id,
       ROUND(10 * t.value / NULLIF(r.value, 0), 3) AS ms_medio_cr
FROM   gv$sysstat r
JOIN   gv$sysstat t ON t.inst_id = r.inst_id
WHERE  r.name = 'gc cr blocks received'
  AND  t.name = 'gc cr block receive time';
```

**Interpretación:** tiempos medios del orden de décimas de milisegundo y cero bloques perdidos indican un interconnect sano. Valores de varios milisegundos o bloques perdidos apuntan a la red (MTU, errores, saturación) o a nodos sobrecargados. (Las estadísticas son acumuladas desde el arranque; para análisis se usan diferencias o AWR.)

### 6.5 Afinidad mediante servicios (adelanto del día 5)

```bash
srvctl add service -db ORCL -service contab  -preferred ORCL1 -available ORCL2
srvctl add service -db ORCL -service ecommerce -preferred ORCL2 -available ORCL1
```

**Qué representa:** cada carga se ejecuta normalmente en una instancia; sus bloques permanecen mayoritariamente en esa caché y se reducen las transferencias entre instancias. Si una instancia cae, su servicio se reubica en la otra (con más transferencias, pero con disponibilidad).

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Cache Fusion (RAC) | PostgreSQL |
|---|---|---|
| Coherencia de caché entre nodos | Necesaria: varias instancias escriben en la misma base de datos | No aplicable: un único primario escribe; las réplicas aplican WAL |
| Transferencia de bloques entre nodos | Por el interconnect, memoria a memoria | No existe |
| Contención por bloques calientes | Agravada entre instancias (`gc buffer busy`) | Solo local (LWLocks, `buffer_content`) |
| Lecturas consistentes | Construcción de bloques CR, posiblemente remota | MVCC local en cada servidor |
| Escalado de escrituras | Varias instancias (con diseño adecuado) | Un solo nodo de escritura (o sharding externo) |

---

## 8. Enfoque profesional DBA

- **Dimensionar y proteger el interconnect**: baja latencia, jumbo frames de extremo a extremo, redundancia, red dedicada.
- **Supervisar** la clase de espera Cluster, los tiempos medios de recepción y los bloques perdidos.
- **Diagnosticar con ASH/AWR global**: objetos y sentencias que generan esperas `gc`.
- **Corregir patrones de contención**: secuencias con caché grande y `NOORDER` o escalables, índices sobre claves crecientes, tablas pequeñas muy actualizadas.
- **Usar servicios con afinidad** para particionar las cargas entre instancias.
- **Cuidar la E/S del redo** en todas las instancias: el redo lento de una penaliza a las demás (`gc ... busy`).
- **Evaluar la escalabilidad** de las aplicaciones antes de llevarlas a RAC (pruebas de carga con varias instancias).

---

## 9. Consideraciones técnicas

- **RAC no escala automáticamente**: aplicaciones con mucha contención pueden rendir peor que en instancia única.
- **Bloques perdidos** en el interconnect son siempre un problema de red/configuración que debe resolverse.
- **Las transferencias de 3 vías** aparecen con tres o más nodos.
- **Las *past images*** consumen buffer cache hasta que el bloque se escribe a disco.
- **Los índices de clave inversa** resuelven la contención de inserción pero impiden el uso eficiente del índice en rangos.
- **Las métricas y nombres de eventos** pueden variar ligeramente entre versiones.

---

## 10. Resumen conceptual

- **Cache Fusion** mantiene la coherencia de las cachés de las instancias RAC transfiriendo bloques **por el interconnect**, de memoria a memoria.
- Se apoya en **GCS** (bloques, procesos **LMS**), **GES** (enqueues, **LMD**) y el **GRD** distribuido, con una **instancia maestra** por recurso.
- Imágenes de bloque: **current**, **CR** y **past image**; modos **N, S, X**.
- Transferencias de **2 vías**, **3 vías** o **grant** (leer de disco); como máximo tres saltos, independientemente del número de nodos.
- Eventos **`gc ...`** (clase *Cluster*) revelan el coste: transferencias normales, bloques ocupados (*busy*), congestión y pérdidas.
- La contención típica proviene de **bloques calientes** (índices sobre claves crecientes, secuencias, tablas pequeñas): se mitiga con diseño y **servicios con afinidad**.
- El **remastering** y las *past images* agilizan el acceso local y la recuperación tras fallos.

---

## 11. Referencias y documentación

- [Oracle Real Application Clusters Administration and Deployment Guide 19c — Overview of Cache Fusion / Global Resources](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Database Performance Tuning Guide 19c — RAC wait events y estadísticas](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c Reference — Wait Events (clase Cluster)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
- [Oracle Database SQL Language Reference — CREATE SEQUENCE (SCALE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-SEQUENCE.html)
- [Oracle Database High Availability Overview and Best Practices — RAC best practices](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Real Application Clusters Administration and Deployment Guide 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/racad/)
