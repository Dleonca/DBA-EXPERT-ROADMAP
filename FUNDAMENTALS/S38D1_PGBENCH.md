# `pgbench`

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** `pgbench` apareció como herramienta auxiliar para medir el efecto de la concurrencia en [S11D1](S11D1_TRANSACCIONES.md) (ejemplo de inserciones con 1 y 32 clientes) y en [S13D4](S13D4_TRANSACCIONES_COMPLEJAS.md) (ejemplo 6.9, transferencias concurrentes). Este documento abre la semana de medición del rendimiento estudiando `pgbench` a fondo: su **arquitectura** (hilos, clientes, conexiones, protocolos de consulta); la **base de prueba** integrada (tablas, factor de escala, pasos de inicialización, particiones); los **escenarios integrados** (TPC-B simplificado, solo lectura, actualización simple) y sus pesos; el **lenguaje de scripts** (variables, expresiones, distribuciones aleatorias, metacomandos, condicionales, *pipeline*); las **opciones de ejecución** (duración, ritmo fijo, límite de latencia, reintentos, registro por transacción y agregado); la **interpretación** de su salida; y sus **trampas** (cliente saturado, contención artificial por escala pequeña, caché, efecto del autovacuum). La metodología general se estudia en [S38D2](S38D2_BENCHMARKING.md) y las pruebas de carga realistas en [S38D3](S38D3_PRUEBAS_CARGA.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`pgbench` es el programa de pruebas de rendimiento que se distribuye con PostgreSQL. Ejecuta repetidamente **scripts SQL** desde varias conexiones concurrentes y mide **transacciones por segundo** y **latencias**.

Tiene dos usos muy distintos:

1. **Prueba sintética estándar**. Su escenario por defecto, inspirado en TPC-B, sirve para comparar configuraciones, hardware o versiones con una carga conocida. No representa a ninguna aplicación real.
2. **Generador de carga programable**. Con scripts propios, distribuciones aleatorias, ritmo controlado y registro de latencias, reproduce las transacciones críticas de una aplicación sin necesidad de la aplicación.

El segundo uso es el más valioso para un DBA. Ambos exigen conocer bien la herramienta: un `pgbench` mal configurado mide los límites de `pgbench`, o una contención artificial, en lugar del rendimiento de la base de datos.

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura

| Elemento | Detalle |
| --- | --- |
| **Clientes** (`-c`) | Sesiones concurrentes; cada una ejecuta el script una y otra vez |
| **Hilos** (`-j`) | Hilos del propio `pgbench` que gestionan los clientes (cada hilo, varios clientes de forma asíncrona) |
| Conexiones | Una por cliente, abierta al inicio; con `-C`, una conexión **nueva por transacción** (mide el coste de conectar) |
| **Modo de consulta** (`-M`) | `simple` (texto completo cada vez), `extended` (protocolo extendido sin preparar), `prepared` (sentencias preparadas: sin análisis repetido) |
| Modelo | **Cerrado** por defecto: cada cliente envía la siguiente transacción en cuanto termina la anterior; con `-R`, **abierto** con ritmo fijo |
| Medición | Latencia de cada transacción vista desde el cliente (incluye red y protocolo) |

### 2.2. Base de prueba integrada

| Tabla | Filas por unidad de escala | Uso |
| --- | --- | --- |
| `pgbench_branches` | 1 | Actualizada en cada transacción TPC-B: **punto de contención** |
| `pgbench_tellers` | 10 | Actualizada en cada transacción |
| `pgbench_accounts` | 100 000 | Tabla grande (≈ 15 MB por unidad de escala con índices) |
| `pgbench_history` | 0 (crece) | Inserción por transacción |

| Opción de inicialización (`-i`) | Efecto |
| --- | --- |
| `-s N` | **Factor de escala**: escala 100 ≈ 1,5 GB; escala 1 000 ≈ 15 GB |
| `-I pasos` | Pasos: `d` borrar tablas, `t` crearlas, `g` generar datos en el cliente, `G` generarlos en el servidor, `v` `VACUUM`, `p` claves primarias, `f` claves foráneas |
| `--foreign-keys` | Crear claves foráneas |
| `--partitions=N`, `--partition-method=range\|hash` | Particionar `pgbench_accounts` |
| `-F fillfactor` | `fillfactor` de las tablas (por ejemplo, 90 para favorecer HOT) |
| `--unlogged-tables` | Tablas sin WAL (solo para pruebas de CPU y memoria) |
| `--tablespace`, `--index-tablespace` | Ubicación |

### 2.3. Escenarios integrados

| Escenario (`-b`) | Contenido | Mide |
| --- | --- | --- |
| **`tpcb-like`** (por defecto) | `UPDATE` de una cuenta, `SELECT` de su saldo, `UPDATE` de un cajero y de una sucursal, `INSERT` en el historial, en una transacción | Escritura OLTP con contención en sucursales |
| `simple-update` (`-N`) | Sin las actualizaciones de cajeros y sucursales | Escritura sin el punto de contención |
| `select-only` (`-S`) | `SELECT` de una cuenta por clave | Lectura por clave: CPU, caché, conexiones |
| Pesos | `-b tpcb-like@1 -b select-only@9`: mezcla 10 %/90 % | Mezclas |

### 2.4. Lenguaje de scripts

| Elemento | Ejemplo | Detalle |
| --- | --- | --- |
| Variables | `\set aid random(1, 100000 * :scale)` | `:scale`, `:client_id` predefinidas; `-D var=valor` desde la línea de órdenes |
| Distribuciones | `random(a, b)`, `random_exponential(a, b, p)`, `random_gaussian(a, b, p)`, `random_zipfian(a, b, s)` | **Sesgo** realista: unas pocas claves muy usadas (Zipf) |
| Permutación | `permute(i, n)` (14+) | Repartir los valores "calientes" de forma no consecutiva (evita que las claves calientes estén juntas físicamente) |
| Funciones | `abs`, `greatest`, `least`, `hash`, `int`, `sqrt`, `pi`... | Expresiones |
| SQL | Cualquier sentencia, con `:variable` | Parámetros sustituidos |
| Resultados | `\gset` (guarda columnas en variables), `\aset` (13+) | Encadenar sentencias |
| Control | `\if ... \elif ... \else ... \endif` | Ramas |
| Esperas | `\sleep 50 ms` | **Tiempo de reflexión** del usuario |
| Externo | `\setshell`, `\shell` | Comandos del sistema (raro) |
| *Pipeline* | `\startpipeline` ... `\endpipeline` (14+) | Modo *pipeline* del protocolo: varias sentencias sin esperar respuesta (con `-M extended` o `prepared`) |
| Peso por script | `-f script.sql@5` | Mezclas de transacciones |

---

## 3. Arquitectura y componentes

### 3.1. Opciones de ejecución

| Opción | Efecto |
| --- | --- |
| `-T segundos` / `-t transacciones` | Duración por tiempo o por número de transacciones por cliente |
| `-P segundos` | Progreso periódico (tps y latencia en el intervalo): detecta inestabilidad durante la prueba |
| **`-R tps`** | **Ritmo fijo** (carga abierta): las transacciones se programan según una distribución de Poisson; informa del **retraso de programación** (*schedule lag*) |
| **`-L ms`** (con `-R`) | **Límite de latencia**: cuenta las transacciones que lo superan y **omite** las que ya van tarde al empezar |
| `-r` | Latencia media **por sentencia** del script |
| **`-l`** | Registro de **cada transacción** (cliente, número, latencia, marca de tiempo, retraso) en archivos `pgbench_log.*` |
| `--sampling-rate` | Registrar solo una fracción |
| `--aggregate-interval=s` | Registro agregado por intervalo (número, suma, suma de cuadrados, mínimo, máximo) |
| `--max-tries=N` (15+) | **Reintentar** transacciones que fallan por serialización o *deadlock*; `--failures-detailed` y `--verbose-errors` |
| `-n` | No ejecutar `VACUUM` antes de la prueba (necesario con tablas propias) |
| `--random-seed` | Semilla: pruebas reproducibles |
| `--progress-timestamp` | Marcas de tiempo absolutas en el progreso (para correlacionar con la monitorización) |

### 3.2. Salida

```text
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 500
query mode: prepared
number of clients: 64
number of threads: 8
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 7421830
number of failed transactions: 0 (0.000%)
latency average = 5.172 ms
latency stddev = 3.904 ms
initial connection time = 48.120 ms
tps = 12370.511211 (without initial connection time)
```

| Dato | Interpretación |
| --- | --- |
| `tps` | Rendimiento medio de toda la prueba (sin el tiempo de conexión inicial) |
| `latency average`, `stddev` | Media y dispersión: una desviación grande indica colas y variabilidad; la media **no** muestra la cola ([S38D4](S38D4_LATENCIA.md)) |
| Ley de Little | Con carga cerrada: `clientes ≈ tps × latencia` (64 ≈ 12 370 × 0,005172 = 64): si no se cumple, hay tiempo fuera de la base (en `pgbench`) |
| `failed transactions` | Errores (con reintentos, también los reintentados) |
| Con `-R`: `rate limit schedule lag` | Retraso medio de programación: si crece, el sistema no sostiene el ritmo pedido |
| Con `-L`: `number of transactions skipped`, `above the latency limit` | Cumplimiento del objetivo de latencia |
| Con `-r`: latencia por sentencia | Qué sentencia del script domina |

### 3.3. Trampas habituales

| Trampa | Efecto | Prevención |
| --- | --- | --- |
| **Escala menor que el número de clientes** en `tpcb-like` | Todos los clientes actualizan las mismas pocas filas de `pgbench_branches`: se mide la **contención de bloqueos**, no la base | Escala ≥ clientes, o `-N` |
| `pgbench` en el mismo servidor | Compite por CPU con PostgreSQL | Máquina cliente separada, o vigilar su CPU |
| Pocos hilos (`-j`) | El cliente es el cuello de botella | `-j` cercano al número de núcleos del cliente |
| Datos que caben en memoria sin quererlo | Se mide la CPU, no la E/S | Escala según el objetivo (mayor que la RAM para pruebas de E/S) |
| Pruebas cortas | No incluyen *checkpoints*, autovacuum ni el crecimiento de `pgbench_history` | Duraciones ≥ varios ciclos de *checkpoint* |
| Modo `simple` sin querer | Coste de análisis en cada sentencia | `-M prepared` (o medir deliberadamente con `simple`) |
| Carga cerrada para medir latencia bajo saturación | Oculta la cola (omisión coordinada) | `-R` con `-L` ([S38D4](S38D4_LATENCIA.md)) |
| Una sola ejecución | Variabilidad desconocida | Repeticiones ([S38D2](S38D2_BENCHMARKING.md)) |
| Estado del sistema distinto entre pruebas | Hinchazón, caché, estadísticas | Reinicializar o controlar el estado |

---

## 4. Funcionamiento interno

### 4.1. Curva de concurrencia

```text
Escala 1000 (≈ 15 GB, cabe en RAM de 64 GB), -M prepared, -T 300, 3 repeticiones por punto
Clientes   tps (mediana)   latencia media
    1          1 950          0,51 ms
    8         13 400          0,60 ms
   32         38 100          0,84 ms
   64         47 900          1,34 ms     ← cerca del máximo (núcleos del servidor: 32)
  128         48 300          2,65 ms     ← más clientes: mismo tps, doble latencia (cola)
  256         45 200          5,66 ms     ← cae: contención (bloqueos ligeros, cambios de contexto)
Lectura: el punto de trabajo razonable está en 48–64 conexiones activas; un pool limitaría ahí
```

### 4.2. Script propio de una transacción de la aplicación

```text
-- pedido.sql
\set cliente random_zipfian(1, 2000000, 1.1)
\set producto random(1, 50000)
\set cantidad random(1, 5)
BEGIN;
SELECT saldo_credito FROM ventas.cliente WHERE id = :cliente \gset
INSERT INTO ventas.pedido (cliente_id, fecha, estado) VALUES (:cliente, now(), 'NUEVO') RETURNING id \gset
INSERT INTO ventas.linea (pedido_id, producto_id, cantidad) VALUES (:id, :producto, :cantidad);
UPDATE catalogo.stock SET disponible = disponible - :cantidad WHERE producto_id = :producto;
COMMIT;
\sleep 20 ms
```

---

## 5. Conceptos técnicos importantes

### 5.1. Qué puede y qué no puede medir `pgbench`

| Puede | No puede |
| --- | --- |
| Rendimiento y latencia de scripts SQL concurrentes | Lógica de la aplicación, pools de conexiones de la aplicación, ORM |
| Efecto de parámetros, versiones, hardware, índices | Distribución real de las consultas si no se modela |
| Carga abierta con ritmo y límite de latencia | Sesiones con estado complejo (cursores largos, transacciones interactivas largas) sin scripts elaborados |
| Reintentos de serialización | Red real de los usuarios |

### 5.2. Herramientas equivalentes

| Herramienta | Ámbito |
| --- | --- |
| `pgbench` | PostgreSQL (y compatibles) |
| **Swingbench** | Oracle (escenarios de pedidos, *Stress Test*, almacenes de datos) ([S38D2](S38D2_BENCHMARKING.md)) |
| **HammerDB** | Varios motores (incluidos PostgreSQL y Oracle): cargas derivadas de TPC-C y TPC-H |
| **sysbench** | Pruebas OLTP genéricas (con soporte de PostgreSQL), CPU, memoria, E/S |
| **SLOB** | Oracle: generador de E/S lógica y física |

---

## 6. Ejemplos ilustrativos

### 6.1. Inicializar una base de prueba

```bash
createdb bench
pgbench -i -s 1000 -F 90 --foreign-keys -I dtGvpf bench
psql -d bench -c "SELECT pg_size_pretty(pg_database_size('bench'))"
```

### 6.2. Prueba de lectura por clave con progreso

```bash
pgbench -S -M prepared -c 64 -j 16 -T 300 -P 10 --progress-timestamp bench
```

### 6.3. Escritura sin el punto de contención

```bash
pgbench -N -M prepared -c 64 -j 16 -T 900 -P 30 bench
```

### 6.4. Carga abierta con objetivo de latencia

```bash
pgbench -M prepared -c 128 -j 16 -T 600 -R 20000 -L 10 -P 10 bench
# latency average, rate limit schedule lag, number of transactions above the 10.0 ms latency limit
```

### 6.5. Mezcla de scripts propios con registro agregado

```bash
pgbench -n -M prepared -c 96 -j 16 -T 1800 \
  -f pedido.sql@3 -f consulta_saldo.sql@6 -f informe_corto.sql@1 \
  -D escala_clientes=2000000 --aggregate-interval=10 -l --log-prefix=prueba_a erp_test
```

### 6.6. Transacciones serializables con reintentos (15+)

```bash
pgbench -n -M prepared -c 32 -j 8 -T 300 --max-tries=10 --failures-detailed -f transferencia_serializable.sql banco
```

### 6.7. Latencia por sentencia

```bash
pgbench -n -M prepared -c 32 -j 8 -T 120 -r -f pedido.sql erp_test
# statement latencies in milliseconds and failures:
#   0.012  \set cliente ...
#   0.210  SELECT saldo_credito ...
#   0.355  INSERT INTO ventas.pedido ...
#   1.870  UPDATE catalogo.stock ...     ← contención en productos populares
```

---

## 7. Enfoque profesional DBA

- **Conocer la arquitectura** (clientes, hilos, modos de consulta, carga cerrada y abierta).
- **Dimensionar la base de prueba** (escala) según lo que se quiere medir (CPU o E/S) y evitar la contención artificial.
- **Escribir scripts propios** con distribuciones realistas, tiempos de reflexión y mezclas ponderadas.
- **Usar ritmo fijo y límite de latencia** para medir latencia bajo carga.
- **Registrar** por transacción o agregado para analizar percentiles y estabilidad.
- **Evitar las trampas** (cliente saturado, pruebas cortas, una sola ejecución).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `pgbench -i` contra una base existente | `DROP` de las tablas `pgbench_*` | Base dedicada |
| Ejecutar en producción | Carga y datos de prueba en producción | Nunca; entornos de prueba |
| Contraseñas en la línea de órdenes | Exposición en el historial y en `ps` | `.pgpass` o `PGPASSFILE` |
| Registros `-l` en pruebas largas con mucho tps | Archivos enormes, E/S del cliente | `--sampling-rate` o `--aggregate-interval` |
| `--unlogged-tables` | Resultados no comparables con producción | Solo para aislar CPU |
| Comparar resultados de máquinas cliente distintas | Variables no controladas | Mismo cliente y red |

---

## 9. Resumen conceptual

- `pgbench` ejecuta **scripts** desde varios **clientes** (`-c`) gestionados por **hilos** (`-j`), con protocolo `simple`, `extended` o `prepared`. Por defecto la carga es **cerrada**; con `-R`, **abierta**.
- La base integrada (`branches`, `tellers`, `accounts`, `history`) se dimensiona con la **escala**. Los escenarios son `tpcb-like`, `simple-update` y `select-only`, mezclables con pesos.
- El **lenguaje de scripts** ofrece variables, distribuciones (`zipfian`, `gaussian`, `exponential`, `permute`), `\gset`, condicionales, esperas y *pipeline*.
- Con `-P`, `-R`, `-L`, `-r`, `-l`, `--aggregate-interval` y `--max-tries` mide la estabilidad, la latencia bajo ritmo fijo, los objetivos de latencia, el coste por sentencia y los errores con reintentos.
- Hay que evitar la contención por **escala pequeña**, el **cliente saturado**, las pruebas **cortas** y únicas, y el uso de la carga cerrada para medir colas.

---

## Referencias y documentación oficial

- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [PostgreSQL — libpq: Pipeline Mode](https://www.postgresql.org/docs/current/libpq-pipeline-mode.html)
- [PostgreSQL — The Password File (`.pgpass`)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [PostgreSQL 15 — Release Notes (reintentos en `pgbench`)](https://www.postgresql.org/docs/15/release-15.html)
- [HammerDB — Documentation](https://www.hammerdb.com/document.html)
