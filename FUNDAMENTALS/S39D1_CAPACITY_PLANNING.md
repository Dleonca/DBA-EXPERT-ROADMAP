# Semana 39 · Día 1 — Performance Engineering: Capacity Planning

> **Módulo:** Performance Engineering
> **Tema:** Capacity Planning (Planificación de capacidad)
> **Motores de referencia:** PostgreSQL 16/17/18 y Oracle Database 19c / 23ai (las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **planificación de capacidad** (*capacity planning*) es la disciplina que determina **qué recursos necesita un sistema de base de datos para atender la carga de trabajo actual y futura, cumpliendo los niveles de servicio acordados, al menor coste razonable y con anticipación suficiente** para que la infraestructura esté disponible antes de que la demanda la necesite.

Responde a cuatro preguntas:

1. **¿Cuánto consumo hoy?** (línea base)
2. **¿Cuánto consumiré mañana?** (pronóstico)
3. **¿Cuándo se agotará cada recurso?** (tiempo hasta el agotamiento)
4. **¿Qué debo hacer y cuándo?** (plan de acción: ampliar, optimizar, rediseñar o redistribuir)

### 1.2 Propósito e importancia

- **Evitar incidentes previsibles:** un tablespace lleno, un disco sin espacio para WAL, el agotamiento de conexiones o una CPU saturada en el cierre mensual no son "fallos": son **fallos de planificación**.
- **Proteger el rendimiento:** el tiempo de respuesta no se degrada linealmente con la carga; se dispara cuando un recurso se acerca a la saturación. Planificar capacidad es mantener los recursos **lejos de esa zona**.
- **Controlar costes:** sobredimensionar desperdicia hardware, licencias (crítico en Oracle, licenciado por núcleo) y gasto en la nube. Infradimensionar provoca incumplimientos de SLA.
- **Dar tiempo a la organización:** comprar almacenamiento, migrar a un servidor mayor o aprobar licencias puede tardar semanas o meses. La planificación convierte urgencias en tareas programadas.

### 1.3 Contexto dentro de la administración de bases de datos

La planificación de capacidad se apoya en lo que el DBA ya domina: monitorización, métricas de rendimiento, arquitectura de memoria y almacenamiento, gestión de espacio, backups y replicación. Se diferencia del **tuning** en su horizonte temporal:

| Disciplina | Pregunta principal | Horizonte |
|---|---|---|
| Tuning de rendimiento | ¿Por qué esto va lento ahora? | Inmediato |
| Monitorización | ¿Qué está pasando ahora? | Tiempo real |
| **Capacity planning** | **¿Seguirá funcionando bien con la carga de dentro de 6, 12 o 24 meses?** | **Medio y largo plazo** |

Ambas se retroalimentan: una optimización (un índice, la eliminación de una consulta ineficiente) puede liberar más capacidad que cualquier compra de hardware, y por eso el tuning es una de las **palancas** del plan de capacidad.

---

## 2. Fundamentos y conceptos

### 2.1 Vocabulario básico

| Término | Significado |
|---|---|
| **Recurso** | Componente finito que el sistema consume: CPU, memoria, almacenamiento, ancho de banda de E/S, red, conexiones, estructuras internas del motor. |
| **Capacidad** | Cantidad máxima de trabajo que un recurso puede realizar por unidad de tiempo, o cantidad máxima que puede almacenar. |
| **Carga de trabajo** (*workload*) | El conjunto de peticiones que llegan al sistema: transacciones, consultas, lotes, con su frecuencia, mezcla y coste. |
| **Demanda** | Cantidad de recurso que la carga de trabajo requiere. |
| **Utilización (U)** | Fracción del tiempo que un recurso está ocupado (0–100 %). |
| **Throughput (X)** | Trabajo completado por unidad de tiempo (transacciones/s, consultas/s, MB/s). |
| **Tiempo de servicio (S)** | Tiempo que un recurso dedica a atender una petición, sin contar esperas. |
| **Tiempo de espera / cola (W<sub>q</sub>)** | Tiempo que una petición espera porque el recurso está ocupado. |
| **Tiempo de respuesta (R)** | `R = S + Wq`. Es lo que percibe el usuario. |
| **Saturación** | Situación en la que hay más trabajo del que el recurso puede atender: se forman colas. |
| **Cuello de botella** | El recurso que primero se satura y limita el throughput del sistema completo. |
| **Headroom (margen)** | Capacidad libre reservada para absorber picos, fallos y crecimiento inesperado. |
| **Línea base** (*baseline*) | Registro del comportamiento "normal" del sistema en un periodo representativo, usado como referencia. |

### 2.2 Niveles de servicio: SLA, SLO y SLI

La capacidad "suficiente" solo se puede definir respecto a un objetivo:

- **SLI** (*Service Level Indicator*): la métrica medida. Ejemplo: percentil 95 del tiempo de respuesta de la transacción "registrar pedido".
- **SLO** (*Service Level Objective*): el valor objetivo interno. Ejemplo: p95 < 200 ms durante el 99,9 % del mes.
- **SLA** (*Service Level Agreement*): el compromiso contractual con el cliente, normalmente más laxo que el SLO.

Sin SLO, la planificación de capacidad se reduce a "que no se llene el disco". Con SLO, se puede calcular **cuánta carga admite el sistema antes de incumplir**.

### 2.3 Por qué el rendimiento se degrada de forma no lineal: teoría de colas

Este es el concepto más importante del tema. Un recurso compartido (una CPU, un disco, un latch) se comporta como una **cola**: si llega una petición mientras está ocupado, la petición espera.

En el modelo de cola más simple (**M/M/1**: llegadas aleatorias, tiempos de servicio aleatorios, un servidor), el tiempo de respuesta es:

```text
R = S / (1 - U)
```

| Utilización (U) | Tiempo de respuesta (R) | Interpretación |
|---|---|---|
| 10 % | 1,11 × S | Casi sin espera |
| 50 % | 2 × S | La espera iguala al servicio |
| 70 % | 3,3 × S | Comienza la "rodilla" de la curva |
| 80 % | 5 × S | Degradación visible |
| 90 % | 10 × S | Degradación severa |
| 95 % | 20 × S | El sistema se percibe "colgado" |

**Consecuencias prácticas:**

- Un recurso al 90 % **no tiene un 10 % de capacidad libre útil**: está en la zona donde pequeños aumentos de carga multiplican el tiempo de respuesta.
- Por eso los umbrales de planificación se fijan muy por debajo del 100 % (típicamente 60–75 % de CPU sostenida en sistemas OLTP).
- Con **varios servidores** (p. ej., 32 núcleos, modelo M/M/c), la curva se mantiene plana hasta utilizaciones más altas, pero el codo es más abrupto. Más núcleos permiten operar con más utilización, pero el colapso, cuando llega, es más repentino.

> El modelo M/M/1 es una simplificación. Los sistemas reales tienen llegadas en ráfagas y servicios con alta variabilidad, lo que **empeora** la curva. Se usa como orientación, no como predicción exacta.

### 2.4 Leyes operacionales

Son relaciones que se cumplen siempre que el sistema esté en equilibrio (lo que entra, sale), sin suposiciones estadísticas. Son la herramienta de cálculo cotidiana del capacity planner.

**Ley de utilización:**

```text
U = X × S
```

Si un núcleo de CPU procesa 400 consultas/s y cada una consume 2 ms de CPU: `U = 400 × 0,002 = 0,8` → 80 % de ese núcleo.

**Ley de Little:**

```text
N = X × R
```

`N` = número medio de peticiones dentro del sistema, `X` = throughput, `R` = tiempo de respuesta medio. Si una base de datos completa 1.500 transacciones/s con un tiempo medio de 20 ms: `N = 1.500 × 0,020 = 30` sesiones activas simultáneamente en promedio.

La ley de Little conecta directamente con **Average Active Sessions (AAS)** de Oracle y con el recuento de sesiones `active` en `pg_stat_activity` de PostgreSQL: el número de sesiones activas medio es el producto del ritmo de llamadas por su duración.

**Ley de demanda de servicio:**

```text
D = S × V     (V = visitas al recurso por transacción)
U = X × D
```

El recurso con mayor demanda `D` es el **cuello de botella**, y fija el throughput máximo teórico: `Xmax = 1 / Dmax`.

### 2.5 Escalabilidad: por qué duplicar recursos no duplica la capacidad

- **Ley de Amdahl:** si una fracción `s` del trabajo es serial (no paralelizable), la aceleración máxima con `N` procesadores es `1 / (s + (1 - s)/N)`. Con un 5 % serial, el límite teórico es 20×, sin importar cuántos núcleos se añadan.
- **Ley Universal de Escalabilidad (USL, Neil Gunther):** añade un término de **coherencia** (coste de coordinar recursos compartidos: locks, latches, invalidación de cachés, sincronización entre nodos). Con coherencia, el throughput **puede disminuir** al añadir más concurrencia.

En bases de datos, la contención en bloqueos de filas calientes, la serialización en la escritura de WAL/redo, los latches del buffer cache o la comunicación entre instancias (Oracle RAC) son ejemplos de fracciones seriales y costes de coherencia. Por eso **la capacidad de un servidor de base de datos no se mide solo en hardware**: depende del diseño de la aplicación.

### 2.6 Tipos de capacidad

| Tipo | Naturaleza | Ejemplo |
|---|---|---|
| **Capacidad de almacenamiento** | Acumulativa: crece con el tiempo y rara vez decrece | GB de datos, índices, WAL, archivados, backups |
| **Capacidad de procesamiento** | Instantánea: se consume y se libera | CPU, IOPS, MB/s, ancho de banda de red |
| **Capacidad de concurrencia** | Límites de estructuras | Conexiones, procesos, sesiones, locks |
| **Capacidad lógica del motor** | Límites internos | Horizonte de XID en PostgreSQL, tamaño máximo de datafile en Oracle, número de archivos |

Cada tipo requiere un modelo de pronóstico distinto: el almacenamiento se proyecta por **tendencia**, el procesamiento por **picos** y la concurrencia por **demanda simultánea**.

---

## 3. Arquitectura y componentes

### 3.1 Recursos a planificar

#### CPU

- Métricas: utilización (usuario/sistema/iowait/steal), **run queue** (procesos listos esperando CPU), tiempo de CPU por transacción.
- En virtualización y nube, el **steal time** indica CPU que el hipervisor no entregó: capacidad que "se tiene" en papel pero no en la práctica.
- Importa también la **velocidad por núcleo**: un proceso de base de datos individual (una consulta sin paralelismo) solo puede usar un núcleo; más núcleos no aceleran una consulta serial.

#### Memoria

- Determina **cuánto del conjunto de trabajo** (*working set*: los datos que se acceden con frecuencia) cabe en caché.
- Si el working set excede la caché, el sistema pasa de leer de memoria a leer de disco: el coste por operación se multiplica en órdenes de magnitud. Este es un **escalón** de capacidad, no una rampa.
- Incluye la memoria compartida del motor, la memoria privada por sesión y la caché de páginas del sistema operativo.

#### Almacenamiento: espacio

Todo lo que ocupa disco, no solo las tablas:

- Datos e índices.
- **Espacio muerto/fragmentado** (bloat en PostgreSQL, espacio bajo el HWM en Oracle).
- Logs de transacciones (WAL / redo) y sus archivados.
- Espacio temporal (ordenamientos, hashes).
- Espacio de undo (Oracle).
- Backups, copias locales, snapshots.
- Réplicas (cada réplica física duplica el espacio de datos).

#### Almacenamiento: rendimiento

El espacio libre no sirve si el disco no puede atender las peticiones:

- **IOPS** (operaciones de E/S por segundo): relevante para cargas OLTP de lecturas aleatorias pequeñas.
- **Throughput** (MB/s): relevante para lecturas secuenciales, cargas analíticas, backups.
- **Latencia** (ms por operación): el indicador más directo de saturación del subsistema de almacenamiento.
- En la nube, IOPS y throughput suelen estar **limitados por volumen y por tipo de instancia**, a veces con créditos de ráfaga (*burst*) que se agotan.

#### Red

- Ancho de banda entre aplicación y base de datos, y entre primario y réplicas (replicación síncrona sensible a la latencia).
- Tráfico de backups hacia almacenamiento remoto.
- La latencia de red multiplicada por el número de idas y vueltas (*round trips*) por transacción puede ser la verdadera limitación de throughput de la aplicación.

#### Concurrencia y estructuras del motor

- Conexiones/sesiones/procesos máximos.
- Contención de bloqueos y latches.
- Velocidad de generación de WAL/redo frente a capacidad de escritura y archivado.
- Límites lógicos propios de cada motor (ver secciones específicas).

### 3.2 Componentes del proceso de capacity planning

```text
┌──────────────────────┐
│ Requisitos de negocio│  crecimiento de usuarios, nuevos productos, SLO
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Recolección de datos │  métricas del SO, del motor, histórico (AWR, pg_stat_*)
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Línea base y         │  qué es "normal", patrones diarios/semanales/estacionales
│ caracterización      │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Pronóstico / modelo  │  tendencias, colas, simulaciones, pruebas de carga
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Plan de acción       │  ampliar, optimizar, archivar, particionar, escalar
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Validación y revisión│  comparar pronóstico vs realidad, recalibrar
└──────────┬───────────┘
           └──────► (ciclo continuo)
```

### 3.3 Fuentes de datos

| Fuente | Qué aporta |
|---|---|
| Sistema operativo (`sar`, `vmstat`, `iostat`, métricas del hipervisor o del proveedor cloud) | Utilización física de CPU, memoria, disco y red |
| Diccionario/catálogo del motor | Tamaños de objetos, tablespaces, bases de datos |
| Estadísticas acumulativas del motor | Throughput, tiempo de base de datos, E/S lógica y física, esperas |
| Repositorio histórico (AWR en Oracle; sistemas externos en PostgreSQL) | Series temporales largas para tendencia y estacionalidad |
| Negocio | Previsión de usuarios, clientes, transacciones, campañas, cierres contables, migraciones de datos |

---

## 4. Funcionamiento interno: el ciclo de planificación paso a paso

### Paso 1 — Definir objetivos y restricciones

Se establecen los SLO, los umbrales de utilización aceptables, el horizonte de planificación (p. ej., 18 meses) y el **lead time** de aprovisionamiento: cuánto tarda la organización en tener disponible un recurso nuevo (compra de cabina, aprobación presupuestaria, ventana de migración).

### Paso 2 — Recolectar datos con granularidad adecuada

- Los **promedios ocultan los picos**. Una CPU al 40 % de media diaria puede estar al 98 % durante 15 minutos del cierre de lote.
- Se necesitan dos niveles: granularidad fina (1–15 minutos) para detectar picos, y retención larga (12–24 meses) para observar estacionalidad anual.
- Se registran **percentiles** (p95, p99) además de medias y máximos.

### Paso 3 — Establecer la línea base y caracterizar la carga

**Caracterizar la carga** significa descomponerla en clases con comportamiento homogéneo:

- OLTP interactivo (muchas transacciones cortas).
- Procesos batch nocturnos.
- Informes y consultas analíticas.
- Mantenimiento (vacuum, estadísticas, rebuilds, backups).

Para cada clase se identifica su **intensidad** (cuántas por segundo), su **coste unitario** (CPU, lecturas, escrituras por ejecución) y su **ventana temporal**. Esto permite responder a preguntas como "si el número de pedidos se duplica, ¿qué parte de la carga se duplica y cuál no?".

### Paso 4 — Relacionar métricas técnicas con impulsores de negocio

El paso que separa a un DBA operativo de un planificador de capacidad. Se busca un **impulsor de negocio** (*business driver*) que explique el consumo técnico:

```text
CPU consumida por hora  ≈  pedidos por hora × CPU por pedido
Crecimiento de la tabla ≈  pedidos por día × bytes por pedido (fila + índices)
```

Si negocio prevé un 40 % más de pedidos, se proyecta la demanda técnica con estas relaciones en vez de extrapolar ciegamente la curva de CPU.

### Paso 5 — Pronosticar

Métodos habituales, de menor a mayor sofisticación:

| Método | Cuándo usarlo | Limitación |
|---|---|---|
| **Tendencia lineal** (regresión) | Crecimiento estable en volumen absoluto (p. ej., +20 GB/mes) | No captura aceleraciones |
| **Crecimiento compuesto** | Crecimiento porcentual (p. ej., +3 %/mes) | Sobreestima si el crecimiento se estabiliza |
| **Estacional** | Patrones recurrentes (cierres, campañas, temporada alta) | Requiere al menos un ciclo completo de historia |
| **Basado en impulsores de negocio** | Cuando hay planes de negocio cuantificados | Depende de la calidad de la previsión de negocio |
| **Modelos analíticos de colas** | Estimar tiempos de respuesta a mayor carga | Simplificaciones |
| **Pruebas de carga / replay** | Cambios importantes (nuevo hardware, versión, migración) | Coste y complejidad de reproducir carga real |

### Paso 6 — Calcular el tiempo hasta el agotamiento y los disparadores

Para cada recurso:

```text
Tiempo hasta umbral = (Umbral − Consumo actual) / Ritmo de crecimiento
```

Y la regla de acción:

```text
Si Tiempo hasta umbral  ≤  Lead time de aprovisionamiento + Margen de seguridad
   → iniciar la acción ahora
```

### Paso 7 — Decidir la acción

| Palanca | Ejemplos |
|---|---|
| **Reducir la demanda** | Tuning SQL, índices adecuados, eliminar consultas redundantes, caché en la aplicación |
| **Reducir el volumen** | Purgado y archivado según política de retención, compresión, particionamiento con eliminación de particiones antiguas |
| **Escalar verticalmente** | Más CPU/RAM, almacenamiento más rápido |
| **Escalar horizontalmente** | Réplicas de lectura, pooling de conexiones, sharding, Oracle RAC |
| **Redistribuir la carga en el tiempo** | Mover batch fuera de la ventana de pico |
| **Priorizar** | Resource Manager (Oracle), límites por rol/usuario, colas en la aplicación |

### Paso 8 — Validar y recalibrar

Se compara periódicamente lo pronosticado con lo ocurrido. Una desviación sistemática indica un modelo mal calibrado o un cambio en la carga (nueva funcionalidad, cambio de comportamiento de usuarios, regresión de un plan de ejecución).

---

## 5. Conceptos técnicos importantes

### 5.1 Picos, percentiles y ventanas críticas

- Se planifica para el **pico relevante**, no para la media. La "hora pico del día pico del mes pico".
- Los máximos absolutos pueden deberse a anomalías (un backup lanzado por error); por eso se usan **percentiles altos** sobre ventanas sostenidas (p. ej., p95 de los promedios de 5 minutos).
- Ventanas críticas típicas: cierre contable, nómina, Black Friday, matriculaciones, fin de trimestre fiscal.

### 5.2 Headroom y diseño para fallo

El margen no solo absorbe crecimiento. También cubre:

- **Fallo de un componente:** en un clúster de dos nodos activos, cada uno debe poder soportar el 100 % de la carga si el otro falla; en la práctica, cada nodo no debería superar el ~50 % de utilización en operación normal.
- **Failover a réplica:** la réplica que asume el rol de primario debe tener la misma capacidad.
- **Operaciones de mantenimiento:** reindexaciones, backups completos, recolección de estadísticas, vacuum agresivo.
- **Regresiones de planes de ejecución:** un cambio de plan puede multiplicar el consumo de una consulta frecuente.

### 5.3 Working set y la "pared" de la caché

La relación `ratio de aciertos en caché` vs `tamaño de caché` no es lineal: mientras el working set cabe en memoria, el rendimiento es estable; cuando lo excede, la E/S física crece bruscamente. Proyectar el crecimiento del **working set** (no solo del tamaño total de la base de datos) es esencial: una tabla de 2 TB donde solo se consulta el último mes puede tener un working set de 50 GB.

### 5.4 Amplificación de escritura

Cada cambio lógico genera varias escrituras físicas: el bloque de datos, los índices afectados, el registro en WAL/redo, la copia archivada, el envío a réplicas. Para planificar E/S y almacenamiento de logs se mide la **generación de WAL/redo por unidad de tiempo**, que suele crecer más que el volumen de datos.

### 5.5 Capacidad efectiva vs nominal

| Nominal | Efectiva |
|---|---|
| Disco de 2 TB | ~1,6 TB tras reservar margen operativo, espacio para crecimiento de WAL en incidentes y espacio temporal |
| 64 vCPU | Menos si hay steal time, hyperthreading (un hilo lógico no equivale a un núcleo físico) o límites de licencia |
| 20.000 IOPS aprovisionados | Lo que permite la instancia (límite de ancho de banda hacia el almacenamiento) |
| `max_connections = 1000` | Lo que la memoria y la CPU soportan con esas conexiones activas |

### 5.6 Licenciamiento como recurso

En Oracle Database, el licenciamiento (por procesador/núcleo con factor de núcleo, o por usuario nominal) convierte la CPU en el recurso más caro. Añadir núcleos puede implicar un coste de licencias muy superior al del hardware. Esto motiva:

- Optimizar antes que escalar.
- Usar núcleos de mayor rendimiento por núcleo.
- Consolidar con criterio (multitenant, Resource Manager).
- Verificar qué opciones y packs están licenciados antes de usar herramientas como AWR (requiere **Diagnostics Pack** en Enterprise Edition).

En PostgreSQL no hay coste de licencia por núcleo, pero sí puede haberlo en el soporte comercial o en el servicio gestionado en la nube, normalmente proporcional al tamaño de la instancia.

---

## 6. Capacity planning en PostgreSQL

> Referencia: PostgreSQL 16/17/18. Algunas vistas han cambiado entre versiones; se indica cuando aplica.

### 6.1 Arquitectura relevante para la capacidad

- **Modelo de procesos:** cada conexión es un proceso del sistema operativo (backend). Muchas conexiones implican más memoria, más cambios de contexto y más coste en la toma de snapshots MVCC. Por eso el límite práctico de conexiones activas suele estar en múltiplos bajos del número de núcleos, y se recomienda un **pooler** (p. ej., PgBouncer) para muchas conexiones de aplicación.
- **Memoria compartida:** `shared_buffers` (caché de bloques del motor) más la **caché de páginas del SO**, de la que PostgreSQL depende en gran medida (doble caché). `effective_cache_size` no reserva memoria; informa al planificador del tamaño de caché total estimado.
- **Memoria por proceso:** `work_mem` se asigna **por operación** de ordenamiento o hash, no por sesión; una consulta compleja puede usar varias veces `work_mem`, multiplicado por `hash_mem_multiplier` (por defecto 2.0 desde PG 15) en operaciones hash, y por los workers paralelos. `maintenance_work_mem` aplica a VACUUM, CREATE INDEX y similares.
- **MVCC y bloat:** las actualizaciones y borrados dejan versiones muertas de filas que VACUUM recupera para reutilización, pero normalmente sin devolver espacio al sistema de archivos. El tamaño físico de una tabla incluye este espacio.
- **WAL:** el registro de escritura anticipada se recicla según `max_wal_size` y `min_wal_size`, pero puede acumularse si falla el archivado (`archive_command`/`archive_library`) o si un **slot de replicación** inactivo retiene segmentos. El parámetro `max_slot_wal_keep_size` (PG 13+) limita esa retención.
- **Límite de XID:** los identificadores de transacción son de 32 bits; el motor necesita "congelar" filas antiguas mediante VACUUM para evitar el **wraparound**. Si `age(datfrozenxid)` se acerca a ~2 mil millones, PostgreSQL deja de aceptar comandos que asignen nuevos XID para proteger los datos. El ritmo de consumo de XID es, por tanto, una métrica de capacidad.

### 6.2 Métricas y vistas útiles

| Necesidad | Vista / función |
|---|---|
| Tamaño de bases de datos y objetos | `pg_database_size()`, `pg_total_relation_size()`, `pg_relation_size()`, `pg_indexes_size()` |
| Throughput y aciertos de caché | `pg_stat_database` (`xact_commit`, `xact_rollback`, `blks_read`, `blks_hit`, `temp_bytes`) |
| Coste por consulta | Extensión `pg_stat_statements` (`calls`, `total_exec_time`, `shared_blks_*`, `wal_bytes`) |
| E/S por tipo de backend y contexto | `pg_stat_io` (PG 16+) |
| Generación de WAL | `pg_stat_wal` (PG 14+); `pg_current_wal_lsn()` y `pg_wal_lsn_diff()` |
| Checkpoints | `pg_stat_checkpointer` (PG 17+); en versiones anteriores, `pg_stat_bgwriter` |
| Concurrencia | `pg_stat_activity` (estado de sesiones), `max_connections` |
| Edad de XID | `age(datfrozenxid)` en `pg_database`, `age(relfrozenxid)` en `pg_class` |
| Retención por slots | `pg_replication_slots` (`restart_lsn`, `wal_status`, `safe_wal_size`) |
| Bloat estimado | Extensión `pgstattuple`, `n_dead_tup` en `pg_stat_user_tables` |

**Limitación importante:** las estadísticas acumulativas de PostgreSQL son **contadores desde el último reinicio de estadísticas**, no series temporales. PostgreSQL no incluye un repositorio histórico nativo equivalente a AWR. Para capacity planning es imprescindible **muestrear periódicamente** estos contadores y almacenarlos (en una tabla propia, en un sistema de monitorización como Prometheus con `postgres_exporter`, o con herramientas como pgwatch, pganalyze o el servicio de métricas del proveedor cloud) y calcular diferencias entre muestras.

### 6.3 Ejemplos ilustrativos (PostgreSQL)

#### Inventario de tamaño por base de datos

```sql
SELECT datname,
       pg_size_pretty(pg_database_size(datname)) AS tamano
FROM   pg_database
WHERE  datallowconn
ORDER  BY pg_database_size(datname) DESC;
```

**Qué representa:** el tamaño físico actual de cada base de datos (incluye bloat). Una sola ejecución es una foto; su valor para la planificación surge al registrarla diariamente y construir una serie temporal.

#### Tabla de histórico propia para tendencia de crecimiento

```sql
CREATE TABLE capacidad_historico (
    fecha          date        NOT NULL,
    objeto         text        NOT NULL,
    tamano_bytes   bigint      NOT NULL,
    PRIMARY KEY (fecha, objeto)
);

-- Muestreo diario (programado con cron, pg_cron o la herramienta de monitorización)
INSERT INTO capacidad_historico (fecha, objeto, tamano_bytes)
SELECT current_date,
       n.nspname || '.' || c.relname,
       pg_total_relation_size(c.oid)
FROM   pg_class c
JOIN   pg_namespace n ON n.oid = c.relnamespace
WHERE  c.relkind IN ('r', 'p', 'm')
  AND  n.nspname NOT IN ('pg_catalog', 'information_schema');
```

**Propósito:** guardar la evolución del tamaño por objeto. `pg_total_relation_size` incluye índices y TOAST. Para tablas particionadas conviene agregar a nivel de partición o de tabla padre según el análisis.

#### Ritmo de crecimiento mediante regresión lineal

```sql
SELECT objeto,
       regr_slope(tamano_bytes, extract(epoch FROM fecha::timestamp) / 86400)
           / 1024^3                                  AS gb_por_dia,
       regr_r2(tamano_bytes, extract(epoch FROM fecha::timestamp) / 86400)
                                                     AS r2
FROM   capacidad_historico
WHERE  fecha >= current_date - 180
GROUP  BY objeto
ORDER  BY gb_por_dia DESC
LIMIT  20;
```

**Qué representa:** la pendiente de la recta de regresión (crecimiento medio diario) de cada objeto en los últimos 180 días. `regr_r2` (coeficiente de determinación, entre 0 y 1) indica qué tan bien se ajusta una recta: valores bajos señalan crecimiento irregular (purgados, cargas masivas puntuales) donde el modelo lineal no es fiable.

#### Generación de WAL en un intervalo

```sql
-- Muestra 1
SELECT pg_current_wal_lsn() AS lsn_inicio, now() AS t_inicio;

-- Muestra 2 (minutos u horas después); la diferencia se calcula así:
SELECT pg_size_pretty(
         pg_wal_lsn_diff('3A/7F000000', '3A/12000000')
       ) AS wal_generado;
```

**Propósito:** medir los bytes de WAL generados entre dos posiciones (LSN, *Log Sequence Number*). Con este ritmo se dimensiona el almacenamiento de archivado, el ancho de banda de replicación y la cantidad de WAL que se acumularía si una réplica o el archivado se detuvieran durante X horas. En PG 14+ `pg_stat_wal.wal_bytes` ofrece el acumulado directamente.

#### Consumo de XID

```sql
SELECT datname,
       age(datfrozenxid)                              AS edad_xid,
       round(100.0 * age(datfrozenxid) / 2000000000, 1) AS pct_hacia_limite
FROM   pg_database
ORDER  BY age(datfrozenxid) DESC;
```

**Qué representa:** cuán lejos está cada base de datos del límite de wraparound. Muestreado en el tiempo, permite estimar cuántas transacciones por día se consumen y si autovacuum congela al ritmo necesario. Un sistema con decenas de millones de transacciones diarias puede convertir este límite en un riesgo real de capacidad.

#### Consultas con mayor consumo acumulado

```sql
SELECT queryid,
       calls,
       round(total_exec_time::numeric / 1000, 1)          AS seg_totales,
       round((total_exec_time / calls)::numeric, 2)        AS ms_por_llamada,
       shared_blks_hit + shared_blks_read                  AS bloques_logicos,
       pg_size_pretty(wal_bytes)                           AS wal
FROM   pg_stat_statements
ORDER  BY total_exec_time DESC
LIMIT  10;
```

**Propósito:** identificar las consultas que dominan la demanda de recursos (aplicación práctica de la ley de demanda de servicio). Si el 60 % del tiempo de base de datos proviene de tres consultas, optimizarlas puede posponer una ampliación de hardware. Columnas como `total_exec_time` existen desde PG 13 (antes, `total_time`).

#### Estimación de memoria en el peor caso razonable

```text
Memoria del servidor: 128 GB
shared_buffers:        32 GB
Reserva SO y otros:     8 GB
Disponible para backends y caché del SO: 88 GB

Conexiones activas concurrentes en pico (vía pooler): 80
work_mem: 64 MB, ~3 operaciones de sort/hash por consulta compleja
Peor caso aproximado: 80 × 3 × 64 MB = 15 GB  (+ hash_mem_multiplier en hashes)
```

**Interpretación:** con 80 sesiones activas el riesgo es acotado. Si la aplicación abriera 1.000 conexiones directas sin pooler y una fracción significativa ejecutara consultas complejas simultáneamente, la memoria de trabajo podría desplazar la caché del SO o provocar la intervención del OOM killer de Linux. Por eso en PostgreSQL la **capacidad de concurrencia** se planifica junto con la memoria.

### 6.4 Puntos de atención específicos de PostgreSQL

- **Bloat:** un crecimiento de tamaño sin crecimiento de filas indica vacuum insuficiente, no crecimiento de negocio. Proyectar sobre tamaño físico sin analizar el bloat lleva a decisiones equivocadas.
- **Archivos temporales:** `temp_bytes` en `pg_stat_database` y `log_temp_files` revelan consultas que no caben en `work_mem` y presionan el disco.
- **Slots de replicación:** un slot huérfano puede llenar el volumen de WAL en horas en un sistema con alta escritura.
- **Réplicas físicas:** reciben el mismo volumen de datos y WAL que el primario; su almacenamiento se planifica igual.
- **Límites de tamaño:** una tabla puede crecer hasta 32 TB con bloque de 8 kB, límite que en la práctica se evita con particionamiento mucho antes de alcanzarlo.

---

## 7. Capacity planning en Oracle Database

> Referencia: Oracle Database 19c y 23ai. AWR, ASH, ADDM y las vistas `DBA_HIST_*` requieren la licencia **Oracle Diagnostics Pack** en Enterprise Edition. Sin ella, la alternativa es **Statspack** (incluido sin coste adicional).

### 7.1 Arquitectura relevante para la capacidad

- **SGA** (*System Global Area*): memoria compartida (buffer cache, shared pool, redo log buffer, large pool, etc.). Gestión automática con `SGA_TARGET`/`MEMORY_TARGET`.
- **PGA** (*Program Global Area*): memoria privada de cada proceso servidor. `PGA_AGGREGATE_TARGET` es un objetivo; `PGA_AGGREGATE_LIMIT` (12c+) es un límite estricto a partir del cual Oracle termina llamadas o sesiones que más consumen.
- **Procesos y sesiones:** `PROCESSES` y `SESSIONS` limitan la concurrencia. En modo dedicated server cada sesión usa un proceso servidor; el modo shared server y el pooling (DRCP, pools de conexiones de la aplicación) reducen ese coste.
- **Tablespaces y datafiles:** la unidad de planificación de espacio. Un datafile en un tablespace smallfile tiene un máximo de ~4 millones de bloques (32 GB con bloques de 8 kB); un tablespace **bigfile** contiene un solo datafile de hasta ~4 mil millones de bloques (32 TB con 8 kB). Desde 23ai, el tipo bigfile es el predeterminado para los tablespaces de usuario creados en la base de datos.
- **AUTOEXTEND:** un datafile con `AUTOEXTEND ON` y `MAXSIZE` crece automáticamente; la capacidad real del tablespace es su `MAXSIZE` acumulado, **limitado por el espacio libre en el sistema de archivos o grupo de discos ASM**. Ambos niveles deben vigilarse.
- **Undo y temporal:** dimensionados según la duración de las consultas largas (`UNDO_RETENTION`) y las operaciones de ordenamiento.
- **Redo y archivado:** el ritmo de generación de redo define el tamaño de los grupos de redo log (objetivo habitual: pocos cambios de log por hora en el pico), el espacio en la **Fast Recovery Area** (FRA) y el ancho de banda para Data Guard.
- **Multitenant (CDB/PDB):** la capacidad se comparte entre PDB; Resource Manager permite limitar CPU, E/S y memoria por PDB.

### 7.2 Métricas centrales: DB Time y Average Active Sessions

- **DB time:** tiempo total que las sesiones de usuario pasan dentro de llamadas a la base de datos (CPU + esperas no inactivas), acumulado entre todas las sesiones.
- **Average Active Sessions (AAS):** `DB time / tiempo transcurrido`. Aplicación directa de la ley de Little: es el número medio de sesiones trabajando o esperando en la base de datos.
- Comparar **AAS con el número de CPU** (`CPU_COUNT`) es la evaluación de carga más rápida en Oracle: si AAS en CPU supera de forma sostenida el número de CPU disponibles, hay cola de CPU; si AAS es alto pero dominado por esperas de E/S, el cuello está en el almacenamiento.

### 7.3 AWR como repositorio de capacidad

AWR (*Automatic Workload Repository*) toma snapshots periódicos de estadísticas y los guarda en SYSAUX. Por defecto: intervalo de **60 minutos** y retención de **8 días**. Ocho días no sirven para análisis estacional; para capacity planning es habitual ampliar la retención considerando el espacio adicional que ocupará en SYSAUX.

```sql
-- Snapshots cada 30 minutos, retención de ~400 días (valores en minutos)
BEGIN
  DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS(
    interval  => 30,
    retention => 400 * 24 * 60
  );
END;
/
```

**Propósito:** conservar más de un año de historia para observar ciclos anuales. Alternativa habitual: mantener la retención moderada y extraer periódicamente métricas agregadas a un repositorio central de capacidad (por ejemplo, con Enterprise Manager o un esquema propio).

**Baselines de AWR:** permiten "congelar" rangos de snapshots representativos (p. ej., el cierre de diciembre) para que no se purguen y sirvan de comparación futura (`DBMS_WORKLOAD_REPOSITORY.CREATE_BASELINE`).

### 7.4 Vistas útiles

| Necesidad | Vista / paquete |
|---|---|
| Uso actual por tablespace (considerando autoextend) | `DBA_TABLESPACE_USAGE_METRICS` |
| Histórico de espacio por tablespace | `DBA_HIST_TBSPC_SPACE_USAGE` + `DBA_HIST_SNAPSHOT` |
| Crecimiento de segmentos | `DBA_HIST_SEG_STAT` (`SPACE_ALLOCATED_DELTA`), `DBMS_SPACE.OBJECT_GROWTH_TREND` |
| Métricas de sistema por snapshot | `DBA_HIST_SYSMETRIC_SUMMARY` (media y máximo por intervalo) |
| Modelo de tiempo | `DBA_HIST_SYS_TIME_MODEL` (DB time, DB CPU) |
| CPU del host | `DBA_HIST_OSSTAT` |
| Redo generado | `V$LOG_HISTORY`, `V$ARCHIVED_LOG`, métrica "Redo Generated Per Sec" |
| FRA | `V$RECOVERY_FILE_DEST`, `V$RECOVERY_AREA_USAGE` |
| Límites de recursos (procesos, sesiones) | `V$RESOURCE_LIMIT` (valor actual, máximo alcanzado, límite) |
| Memoria | `V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$PGASTAT` |

### 7.5 Ejemplos ilustrativos (Oracle)

#### Uso de tablespaces respecto a su capacidad máxima

```sql
SELECT m.tablespace_name,
       ROUND(m.used_space      * t.block_size / 1024 / 1024 / 1024, 1) AS usado_gb,
       ROUND(m.tablespace_size * t.block_size / 1024 / 1024 / 1024, 1) AS maximo_gb,
       ROUND(m.used_percent, 1)                                         AS pct_usado
FROM   dba_tablespace_usage_metrics m
JOIN   dba_tablespaces t ON t.tablespace_name = m.tablespace_name
ORDER  BY m.used_percent DESC;
```

**Qué representa:** `TABLESPACE_SIZE` considera el `MAXSIZE` de autoextend, por lo que el porcentaje refleja el uso respecto a la capacidad máxima configurada. Hay que contrastarlo con el espacio físico libre real en el filesystem o en el grupo de discos ASM (`V$ASM_DISKGROUP`), porque autoextend puede prometer más espacio del que existe.

#### Tendencia histórica de espacio por tablespace (AWR)

```sql
SELECT TRUNC(s.begin_interval_time)                                     AS dia,
       ts.name                                                          AS tablespace,
       ROUND(MAX(u.tablespace_usedsize) * p.value / 1024 / 1024 / 1024, 2) AS usado_gb
FROM   dba_hist_tbspc_space_usage u
JOIN   dba_hist_snapshot s
       ON s.snap_id = u.snap_id AND s.dbid = u.dbid
JOIN   v$tablespace ts
       ON ts.ts# = u.tablespace_id
CROSS  JOIN (SELECT value FROM v$parameter WHERE name = 'db_block_size') p
GROUP  BY TRUNC(s.begin_interval_time), ts.name, p.value
ORDER  BY tablespace, dia;
```

**Propósito:** obtener una serie diaria de uso por tablespace a partir de AWR. `TABLESPACE_USEDSIZE` está expresado en bloques; el ejemplo usa el tamaño de bloque por defecto, por lo que en tablespaces con tamaño de bloque distinto debe usarse `DBA_TABLESPACES.BLOCK_SIZE`. En entornos multitenant, el contexto (CDB o PDB) y las vistas `CDB_HIST_*`/`AWR_PDB_*` determinan qué datos se ven. Sobre esta serie se aplica regresión (`REGR_SLOPE`) igual que en PostgreSQL.

#### Proyección de crecimiento de un segmento

```sql
SELECT timepoint, space_usage, space_alloc, quality
FROM   TABLE(DBMS_SPACE.OBJECT_GROWTH_TREND(
               object_owner => 'VENTAS',
               object_name  => 'PEDIDOS',
               object_type  => 'TABLE'));
```

**Qué representa:** función que usa el histórico de AWR para devolver puntos pasados y **proyectados** del espacio usado y asignado. La columna `QUALITY` indica si el valor es `GOOD` (medido), `INTERPOLATED` o `PROJECTED`. Es útil como apoyo, pero las proyecciones lineales automáticas no conocen eventos de negocio futuros.

#### Carga de CPU y AAS por hora

```sql
SELECT TRUNC(begin_time, 'HH24')                                           AS hora,
       ROUND(MAX(CASE WHEN metric_name = 'Host CPU Utilization (%)'
                      THEN maxval END), 1)                                  AS cpu_host_max_pct,
       ROUND(MAX(CASE WHEN metric_name = 'Average Active Sessions'
                      THEN average END), 1)                                 AS aas_medio
FROM   dba_hist_sysmetric_summary
WHERE  metric_name IN ('Host CPU Utilization (%)', 'Average Active Sessions')
  AND  begin_time > SYSDATE - 30
GROUP  BY TRUNC(begin_time, 'HH24')
ORDER  BY hora;
```

**Propósito:** construir el perfil de carga horario de los últimos 30 días para identificar la hora pico, su tendencia y su relación con `CPU_COUNT`.

#### Límites de concurrencia alcanzados

```sql
SELECT resource_name, current_utilization, max_utilization, limit_value
FROM   v$resource_limit
WHERE  resource_name IN ('processes', 'sessions', 'parallel_max_servers');
```

**Qué representa:** `MAX_UTILIZATION` muestra el máximo alcanzado desde el arranque. Si se acerca al límite, la base de datos rechazará conexiones en el próximo pico (ORA-00020 para procesos).

#### Redo generado por día

```sql
SELECT TRUNC(completion_time)                                      AS dia,
       ROUND(SUM(blocks * block_size) / 1024 / 1024 / 1024, 1)      AS redo_archivado_gb
FROM   v$archived_log
WHERE  dest_id = 1
  AND  completion_time > SYSDATE - 30
GROUP  BY TRUNC(completion_time)
ORDER  BY dia;
```

**Propósito:** dimensionar la FRA (redo archivado × días de retención + backups), la red hacia Data Guard y los backups de archivados. Filtrar por un único `DEST_ID` evita contar varias veces el mismo log si existen varios destinos de archivado.

### 7.6 Herramientas de modelado en Oracle

- **Advisors de memoria** (`V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$DB_CACHE_ADVICE`): estiman cómo cambiarían el DB time o las lecturas físicas con más o menos memoria. Son un modelo "qué pasaría si" construido con la carga real.
- **Real Application Testing** (licencia aparte): **Database Replay** captura la carga de producción y la reproduce en otro entorno; **SQL Performance Analyzer** compara el rendimiento de un conjunto de SQL antes y después de un cambio. Son las herramientas más precisas para validar un cambio de capacidad (nuevo hardware, nueva versión, consolidación).
- **Oracle Enterprise Manager:** ofrece informes de capacidad, tendencias de almacenamiento y herramientas de consolidación.
- **Resource Manager:** no aumenta la capacidad, pero define **quién obtiene la capacidad disponible** cuando escasea (planes de recursos, límites por consumer group y por PDB).

---

## 8. Comparación entre motores

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Repositorio histórico nativo | No; las estadísticas son acumulativas y deben muestrearse externamente | AWR (con Diagnostics Pack) o Statspack |
| Métrica de carga integral | Sesiones activas en `pg_stat_activity`, tiempos en `pg_stat_statements` | DB time, AAS, modelo de tiempo |
| Unidad de planificación de espacio | Base de datos, tablespace (directorio), relación | Tablespace / datafile, segmento |
| Espacio no reutilizado | Bloat MVCC (filas muertas), recuperado por VACUUM para reutilización | Espacio bajo el High Water Mark tras borrados; recuperable con shrink/move |
| Log de transacciones | WAL; retención afectada por archivado y slots | Redo online + archivados en FRA |
| Estructura de versiones anteriores | En las propias tablas (tuplas muertas) | Tablespace UNDO separado |
| Límite lógico característico | Wraparound de XID (32 bits) | Límites de procesos/sesiones, tamaño de datafiles smallfile |
| Modelo de conexión | Un proceso por conexión; pooler externo recomendado | Dedicated/shared server, DRCP |
| Coste de escalar CPU | Hardware/nube | Hardware/nube **+ licencias por núcleo** |
| Herramientas "qué pasaría si" | Pruebas de carga externas (p. ej., pgbench, replay de logs con herramientas de terceros) | Advisors de memoria, Database Replay, SPA |

---

## 9. Ejemplos de razonamiento de capacidad

### 9.1 Proyección de almacenamiento

**Escenario:** volumen de datos de 1,2 TB con un uso actual de 800 GB. Umbral operativo: 80 % (960 GB). Lead time de ampliación: 3 meses.

**Modelo lineal** (crecimiento observado de 25 GB/mes):

```text
Tiempo hasta umbral = (960 − 800) / 25 = 6,4 meses
6,4 meses > 3 meses de lead time → no hay urgencia; programar la solicitud en ~2-3 meses
```

**Modelo compuesto** (crecimiento observado del 3 % mensual):

```text
800 × 1,03^t = 960   →   t = ln(1,2) / ln(1,03) ≈ 6,2 meses
```

Ambos modelos coinciden a corto plazo, pero divergen en el horizonte de 18 meses (lineal: 1.250 GB; compuesto: ~1.360 GB). Por eso se revisa cuál modelo explica mejor la historia y se recalibra periódicamente.

**Factores que el cálculo debe incluir:** índices, WAL/redo archivado retenido localmente, backups locales, espacio temporal en el pico, y crecimiento previsto por eventos de negocio (una migración de datos de otro sistema puede añadir de golpe lo que equivale a años de crecimiento orgánico).

### 9.2 Proyección de CPU con leyes operacionales

**Escenario:** el pico actual es de 1.200 transacciones/s. Cada transacción consume en promedio 10 ms de CPU. El servidor tiene 24 núcleos. Negocio prevé +50 % de transacciones en 12 meses.

```text
Demanda actual de CPU   = 1.200 × 0,010 = 12 núcleos ocupados   → U = 12 / 24 = 50 %
Demanda futura de CPU   = 1.800 × 0,010 = 18 núcleos ocupados   → U = 18 / 24 = 75 %
```

**Interpretación:** con un umbral de diseño del 70 % en pico, el sistema lo superará. Opciones: reducir el coste por transacción (tuning de las consultas dominantes según `pg_stat_statements` o AWR), mover carga de lectura a réplicas, o ampliar CPU (en Oracle, evaluando el impacto en licencias). Si además se exige soportar la pérdida de un nodo en una arquitectura activo-activo de dos nodos, el umbral efectivo por nodo es ~50 %, y la capacidad ya está al límite hoy.

### 9.3 Sesiones activas con la ley de Little

**Escenario:** tras la ampliación de carga se esperan 1.800 transacciones/s con 15 ms de tiempo de respuesta medio en la base de datos.

```text
N = X × R = 1.800 × 0,015 = 27 sesiones activas en promedio
```

Esto sugiere que un pool de conexiones de ~40–60 conexiones (para absorber variabilidad) es suficiente, aunque la aplicación tenga miles de usuarios conectados. Si el tiempo de respuesta empeorara a 60 ms por contención, las sesiones activas subirían a 108 con el mismo throughput: **la degradación del rendimiento aumenta la demanda de concurrencia**, lo que puede encadenar el agotamiento de conexiones.

---

## 10. Enfoque profesional DBA

### 10.1 Qué debe conocer y supervisar un DBA

- **Inventario de capacidad:** para cada base de datos, capacidad nominal y efectiva de CPU, memoria, almacenamiento (espacio y rendimiento), red y límites del motor.
- **Series temporales históricas:** con granularidad y retención suficientes. Sin datos históricos no hay planificación, solo reacción.
- **Umbrales de alerta escalonados:** por ejemplo, aviso al 70 %, crítico al 85 %, y alertas por **ritmo de cambio** (un tablespace que crece 50 GB en una hora es un incidente aunque esté al 40 %).
- **Alertas predictivas:** "este volumen se llenará en menos de N días al ritmo actual" es más útil que "este volumen está al 80 %".
- **Relación con los impulsores de negocio:** conocer qué métricas de negocio explican el consumo y mantener contacto con los equipos de producto para conocer cambios futuros (nuevas funcionalidades, migraciones, campañas).
- **Coste unitario:** CPU, lecturas y bytes por transacción de negocio. Si el coste unitario crece, la causa es técnica (regresiones, crecimiento de tablas sin índices adecuados, bloat), no de negocio.

### 10.2 Entregables habituales

- **Informe periódico de capacidad** (mensual o trimestral): estado actual, tendencias, tiempo estimado hasta el umbral por recurso, riesgos y acciones recomendadas con fecha.
- **Plan de capacidad anual:** alineado con el presupuesto y la hoja de ruta de negocio.
- **Evaluación de impacto de capacidad** para cada proyecto relevante: nuevo módulo, carga masiva, integración, cambio de versión.
- **Políticas de retención y archivado de datos**, acordadas con negocio y cumplimiento normativo; son la palanca más eficaz para contener el crecimiento de almacenamiento.

### 10.3 Entornos de nube

- La elasticidad reduce el lead time, pero no lo elimina: cambiar el tamaño de una instancia gestionada suele implicar un reinicio o failover, y algunos cambios de almacenamiento tienen restricciones (por ejemplo, ciertos servicios permiten aumentar pero no reducir el almacenamiento asignado, o imponen periodos de espera entre modificaciones).
- Los límites de IOPS y throughput dependen tanto del volumen como de la **clase de instancia**.
- Los créditos de ráfaga (CPU o E/S) pueden ocultar una falta de capacidad estructural hasta que se agotan.
- El capacity planning se vuelve también **planificación de costes** (*FinOps*): dimensionar correctamente, aprovechar instancias reservadas y eliminar recursos sobredimensionados.

### 10.4 Consolidación

Al consolidar varias bases de datos en un servidor (o varias PDB en una CDB), la capacidad necesaria no es la suma de los picos individuales, sino el **pico de la suma**: si los picos ocurren en momentos distintos, la consolidación es eficiente; si coinciden, la suma de picos es el requisito real. Analizar la superposición temporal de cargas es la base de un buen plan de consolidación.

---

## 11. Consideraciones técnicas

### 11.1 Errores y riesgos habituales

| Error | Consecuencia |
|---|---|
| Planificar con promedios | Saturación en los picos con "capacidad sobrante" aparente |
| Retención histórica corta (p. ej., AWR por defecto de 8 días) | Imposible detectar estacionalidad anual |
| Ignorar componentes no evidentes (WAL/redo archivado, backups locales, temp, réplicas) | Llenado inesperado de volúmenes |
| Confundir bloat o fragmentación con crecimiento de negocio | Compras innecesarias o diagnósticos incorrectos |
| Asumir escalabilidad lineal | Más hardware sin mejora por contención (Amdahl/USL) |
| Desconocer el lead time de la organización | Urgencias, compras de emergencia, incidentes |
| No considerar el escenario de fallo | Un failover deja al sistema superviviente saturado |
| Aumentar límites de conexiones sin aumentar recursos | Más concurrencia, más contención, peor tiempo de respuesta |
| Confiar en proyecciones automáticas sin contexto de negocio | Pronósticos que ignoran migraciones, purgas o campañas |
| Extrapolar demasiado lejos | Los errores crecen con el horizonte; recalibrar periódicamente |

### 11.2 Limitaciones de los modelos

- Todo pronóstico es una hipótesis; su valor está en ser **revisado periódicamente** y en mostrar rangos (escenario conservador, esperado y agresivo) en lugar de un único número.
- Los modelos de colas asumen equilibrio y patrones estadísticos simples; los sistemas reales tienen ráfagas, dependencias entre recursos y cambios de planes de ejecución.
- Las pruebas de carga sintéticas rara vez reproducen fielmente la distribución de datos, la concurrencia ni la mezcla de transacciones reales. El replay de carga real es más fiable, pero más costoso.

### 11.3 Dependencias

- La planificación depende de la **calidad de la monitorización**: métricas incompletas producen planes incorrectos.
- Depende de la **colaboración con negocio, desarrollo e infraestructura**: el DBA observa la demanda técnica, pero no controla por sí solo sus causas.
- Depende de las **políticas de retención de datos**: sin ellas, el crecimiento del almacenamiento es ilimitado por definición.

---

## 12. Resumen conceptual

- **Capacity planning** es asegurar, con anticipación y a un coste razonable, que los recursos de la base de datos cubran la demanda presente y futura cumpliendo los SLO.
- Se planifican recursos **acumulativos** (almacenamiento), **instantáneos** (CPU, E/S, red) y de **concurrencia/límites internos** (conexiones, XID, procesos), cada uno con su propio método de pronóstico.
- El rendimiento se degrada de forma **no lineal** al acercarse a la saturación (`R = S / (1 − U)`); por eso los umbrales operativos están muy por debajo del 100 %.
- Las **leyes operacionales** (`U = X × S`, `N = X × R`) permiten convertir previsiones de negocio en demanda técnica; AAS en Oracle es la ley de Little aplicada al tiempo de base de datos.
- Se planifica para el **pico relevante**, con datos históricos de larga retención y granularidad fina, considerando el **escenario de fallo** y el **lead time** de aprovisionamiento.
- La pregunta operativa clave es: **¿el tiempo hasta alcanzar el umbral es menor que el lead time más un margen?** Si lo es, se actúa ya.
- Las palancas son: reducir demanda (tuning), reducir volumen (purgado, archivado, compresión, particionamiento), escalar (vertical u horizontal), redistribuir en el tiempo y priorizar.
- **PostgreSQL:** no tiene repositorio histórico nativo; hay que muestrear `pg_stat_*`, `pg_stat_statements` y funciones de tamaño. Vigilar bloat, WAL y slots de replicación, consumo de XID, conexiones y memoria por proceso (`work_mem`).
- **Oracle:** AWR (con Diagnostics Pack) es el repositorio de capacidad; ampliar su retención. Vigilar tablespaces y autoextend frente al espacio físico, redo y FRA, PGA/SGA, `PROCESSES`/`SESSIONS`, y el coste de licencias al escalar CPU.
- Un plan de capacidad es un **proceso cíclico**: medir, modelar, actuar, validar y recalibrar.

---

## 13. Referencias y documentación

### PostgreSQL

- [The Cumulative Statistics System (monitoring-stats)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [Database Object Management Functions (tamaños de objetos)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-DBOBJECT)
- [Resource Consumption (shared_buffers, work_mem, etc.)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [Connections and Authentication (max_connections)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [Routine Vacuuming y prevención de XID wraparound](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html)
- [Replication Slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html)
- [Appendix K. PostgreSQL Limits](https://www.postgresql.org/docs/current/limits.html)

### Oracle Database

- [Oracle Database 19c Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 23ai Performance Tuning Guide (Database Performance Tuning Guide)](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)
- [Oracle Database 19c Reference (vistas DBA_HIST_* y V$)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [DBMS_WORKLOAD_REPOSITORY (PL/SQL Packages and Types Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_WORKLOAD_REPOSITORY.html)
- [DBMS_SPACE (PL/SQL Packages and Types Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SPACE.html)
- [Oracle Database 19c Administrator's Guide (tablespaces, datafiles, Resource Manager)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database Testing Guide (Database Replay, SQL Performance Analyzer)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/)
- [Oracle Database Licensing Information User Manual (Diagnostics Pack, Real Application Testing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle Database Physical Database Limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/physical-database-limits.html)

### Fundamentos de capacidad y rendimiento

- [Brendan Gregg — The USE Method (Utilization, Saturation, Errors)](https://www.brendangregg.com/usemethod.html)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- Neil J. Gunther, *Guerrilla Capacity Planning* (Springer) — Ley Universal de Escalabilidad.
- Edward D. Lazowska et al., *Quantitative System Performance* — leyes operacionales y modelos de colas.
