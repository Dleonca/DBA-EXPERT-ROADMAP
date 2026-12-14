# Metodología de *benchmarking*

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** `pgbench` como herramienta, en [S38D1](S38D1_PGBENCH.md); el método de diagnóstico basado en el tiempo, en [S26D3](S26D3_DIAGNOSTICO.md); las herramientas de observación del sistema operativo (CPU, memoria, E/S), en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md) y [S9D5](S9D5_MEMORIA_CPU.md). Este documento estudia el ***benchmarking*** como **disciplina experimental**: los **tipos** de prueba (micro y macro, sintéticas y de aplicación, de componente y de sistema); la **pregunta** y la **hipótesis** como punto de partida; los ***benchmarks* estándar** y sus derivados libres (familia TPC, YCSB, sysbench, HammerDB, Swingbench, SLOB); el **control del entorno** (hardware, SO, configuración, datos, caché, calentamiento, ruido); el **diseño del experimento** (una variable a la vez, repeticiones, aleatorización, duración); las **métricas** (rendimiento, latencia en percentiles, utilización, eficiencia); el **análisis estadístico** (dispersión, intervalos, comparaciones); los **modelos de escalabilidad** (Amdahl, ley universal de escalabilidad); la **presentación** honesta de resultados; los **errores clásicos**; y las **restricciones legales** de publicación. Las pruebas de carga orientadas a aplicaciones se estudian en [S38D3](S38D3_PRUEBAS_CARGA.md). Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c/23ai**.

---

## 1. Introducción

Un *benchmark* es un **experimento**. Responde a una pregunta concreta mediante una medición controlada, por ejemplo:

- ¿el nuevo almacenamiento reduce la latencia de `COMMIT`?
- ¿la versión 18 mejora esta carga?
- ¿cuántas conexiones activas soporta el servidor antes de degradarse?

Como todo experimento, puede estar mal diseñado. Cambiar dos cosas a la vez, medir el cliente en lugar del servidor, ejecutar una sola vez o comparar con la caché en estados distintos produce números precisos y conclusiones falsas.

El DBA necesita *benchmarks* para:

- dimensionar hardware;
- validar cambios de configuración y de versión;
- comparar opciones de almacenamiento;
- establecer líneas base de rendimiento.

La herramienta importa menos que el **método**.

---

## 2. Fundamentos y conceptos

### 2.1. Tipos de prueba

| Tipo | Qué mide | Ejemplo |
| --- | --- | --- |
| **Micro*benchmark*** | Un componente aislado | `fio` sobre un volumen ([S38D5](S38D5_IOPS.md)), `pg_test_fsync`, `pg_test_timing`, una función |
| ***Benchmark* de sistema (macro)** | La base de datos completa con una carga | `pgbench`, HammerDB, Swingbench |
| Sintético estándar | Carga definida públicamente, comparable | TPC-C, TPC-B, TPC-H, YCSB |
| De aplicación | Las transacciones reales de una aplicación | Scripts propios, captura y reproducción ([S38D3](S38D3_PRUEBAS_CARGA.md)) |
| Comparativo (A/B) | Diferencia entre dos configuraciones | Antes y después de un cambio |
| De capacidad | Máximo sostenible con un objetivo de latencia | Curva de carga hasta el límite |

### 2.2. La pregunta y la hipótesis

| Elemento | Ejemplo |
| --- | --- |
| Pregunta | ¿El volumen NVMe local reduce la latencia p99 de las transacciones de pedidos frente a la cabina actual? |
| Hipótesis | La latencia p99 de `COMMIT` baja de 4 ms a menos de 1 ms y el tps sostenible con p99 < 20 ms sube al menos un 30 % |
| Variable independiente | El almacenamiento |
| Variables controladas | Hardware de CPU y memoria, SO, versión, configuración, datos, carga, cliente, red |
| Métricas | tps con objetivo de latencia, latencias p50/p95/p99, `WAL sync time`, utilización de CPU y E/S |
| Criterio de decisión | Definido **antes** de medir |

### 2.3. *Benchmarks* estándar y derivados

| *Benchmark* | Carga | Notas |
| --- | --- | --- |
| **TPC-C** | OLTP de pedidos y almacén (5 transacciones) | Resultados oficiales auditados; los derivados libres (HammerDB **TPROC-C**) no son comparables con resultados oficiales |
| TPC-B | OLTP bancario simple | Obsoleto como estándar; base de `pgbench` |
| **TPC-H** / TPC-DS | Consultas analíticas sobre un esquema en estrella | HammerDB **TPROC-H** |
| **YCSB** | Clave-valor (lecturas, actualizaciones, recorridos) con distribuciones | Origen NoSQL; útil para cargas de clave |
| **sysbench** | OLTP genérico, CPU, memoria, E/S | Muy usado en MySQL; soporta PostgreSQL |
| **HammerDB** | TPROC-C y TPROC-H para Oracle, PostgreSQL y otros | Comparaciones entre motores con la misma carga |
| **Swingbench** | Oracle: *Order Entry*, *Sales History*, *Stress Test*, *Calling Circle* | Generador de carga y visualización |
| **SLOB** | Oracle: E/S lógica y física controlada | Probar almacenamiento "a través de" Oracle |

### 2.4. Métricas

| Métrica | Detalle |
| --- | --- |
| **Rendimiento** (tps, consultas/s, filas/s) | Trabajo por unidad de tiempo |
| **Latencia** | Distribución completa: **p50, p95, p99, p99,9, máximo** ([S38D4](S38D4_LATENCIA.md)) |
| Rendimiento **con objetivo de latencia** | El máximo tps con p99 por debajo de un umbral: la métrica útil para capacidad |
| Utilización de recursos | CPU (usuario, sistema, espera de E/S), memoria, E/S (IOPS, MB/s, latencia), red |
| Eficiencia | tps por núcleo, por euro, por vatio |
| Errores | Transacciones fallidas, reintentos, tiempos de espera |
| Estabilidad | Variación del tps y la latencia a lo largo de la prueba (progreso por intervalo) |
| Métricas internas | Esperas, *checkpoints*, autovacuum, AWR/ASH, `pg_stat_*` |

---

## 3. Arquitectura y componentes

### 3.1. Control del entorno

| Factor | Control |
| --- | --- |
| Hardware | Mismo servidor o idéntico; firmware, BIOS (perfil de energía de rendimiento), NUMA |
| SO | Versión, parámetros del kernel (`vm.*`, THP, planificador de E/S, `swappiness`), sistema de archivos y opciones de montaje |
| Virtualización y nube | Vecinos ruidosos, créditos de ráfaga de CPU y E/S, instancias "con rendimiento variable": usar tipos dedicados y repetir en momentos distintos |
| Base de datos | Versión, parámetros (registrar todos: `pg_settings`, `V$PARAMETER`), estadísticas, índices |
| Datos | Mismo volumen y distribución; mismo estado físico (hinchazón, fragmentación, HWM) |
| Caché | Estado conocido: **en frío** (tras reiniciar y vaciar la caché del SO) o **en caliente** (tras un calentamiento); nunca mezclados |
| Cliente | Máquina separada, sin saturar (CPU, red); misma para todas las pruebas |
| Red | Latencia y ancho de banda constantes; el cliente en la misma red que en producción si importa la latencia |
| Tareas de fondo | Copias, autovacuum, estadísticas, tareas programadas: controladas o incluidas deliberadamente |

### 3.2. Diseño del experimento

| Principio | Detalle |
| --- | --- |
| **Una variable a la vez** | Cambiar dos cosas impide atribuir el efecto |
| **Calentamiento** | Descartar los primeros minutos (llenado de cachés, compilación, conexiones) |
| **Duración suficiente** | Incluir varios ciclos de *checkpoint*, autovacuum, crecimiento de tablas; minutos para micro, decenas de minutos u horas para sistema |
| **Repeticiones** | Al menos 3–5 ejecuciones por configuración para estimar la variabilidad |
| Orden alternado | A, B, A, B... (no A, A, A, B, B, B) para no confundir el efecto con una deriva del entorno |
| Restauración del estado | Partir de los mismos datos (instantánea, restauración, reinicialización) |
| Barrido de carga | Medir a varios niveles de concurrencia o de ritmo para obtener la **curva**, no un punto |
| Registro | Toda la configuración, versiones, comandos, salidas y monitorización, para reproducir |

### 3.3. Análisis estadístico

| Concepto | Uso |
| --- | --- |
| Media y **mediana** de las repeticiones | La mediana resiste valores atípicos |
| Desviación típica / coeficiente de variación | Variabilidad entre ejecuciones; un CV > 5–10 % indica un entorno poco controlado |
| **Intervalo de confianza** | Rango plausible de la media; si los intervalos de A y B se solapan mucho, la diferencia puede no ser real |
| Diferencia significativa | Pruebas como *t* de Student o no paramétricas (Mann–Whitney) sobre las repeticiones |
| Percentiles de latencia | Calculados sobre **todas** las transacciones (registros), no promediando percentiles de intervalos |
| Tamaño del efecto | Una diferencia "significativa" del 1 % puede no importar operativamente |

### 3.4. Modelos de escalabilidad

| Modelo | Expresión | Interpretación |
| --- | --- | --- |
| **Ley de Amdahl** | `S(N) = 1 / (σ + (1 − σ)/N)` | Una fracción σ serializada limita la aceleración máxima a 1/σ |
| **Ley universal de escalabilidad** (USL, Gunther) | `C(N) = N / (1 + σ(N − 1) + κN(N − 1))` | σ = **contención** (colas por recursos compartidos), κ = **coherencia** (coste de coordinación entre participantes): con κ > 0, el rendimiento **cae** a partir de cierto N |
| Uso | Ajustar σ y κ a las mediciones de la curva de concurrencia ([S38D1](S38D1_PGBENCH.md), sección 4.1) para predecir el máximo y el punto de caída |

---

## 4. Funcionamiento interno

### 4.1. Un *benchmark* A/B bien diseñado

```text
Pregunta: ¿wal_compression = lz4 mejora el rendimiento de la carga de pedidos?
Entorno: servidor de pruebas idéntico al de producción; cliente separado; base restaurada desde la misma copia
Carga: scripts propios de pgbench (mezcla real), ritmo fijo creciente, 20 min por punto, 5 min de calentamiento
Diseño: A (off) y B (lz4) alternados, 4 repeticiones de cada uno, restaurando los datos antes de cada ejecución
Métricas: tps sostenible con p99 < 25 ms; WAL generado (pg_stat_wal); CPU; latencia de COMMIT
Resultado:     tps sostenible (mediana)   WAL/min      CPU
  A off          14 200 (CV 2,1 %)        3,1 GB       61 %
  B lz4          14 900 (CV 2,4 %)        1,4 GB       66 %
Conclusión: +4,9 % de tps (intervalos no solapados), −55 % de WAL, +5 puntos de CPU; decisión: adoptar,
            sobre todo por el WAL (archivado y réplicas)
```

### 4.2. Errores que invalidan un resultado

| Error | Síntoma |
| --- | --- |
| Cliente saturado | CPU del cliente al 100 %; Ley de Little no cuadra |
| Caché distinta entre A y B | La segunda ejecución siempre "gana" |
| Datos distintos (hinchazón acumulada) | Degradación progresiva entre repeticiones |
| Prueba más corta que el ciclo de *checkpoint* | Resultados que no se repiten en producción |
| Créditos de ráfaga en la nube | Rendimiento alto los primeros minutos y caída después |
| Medir solo la media | Mejoras de la media que empeoran la cola |
| Configuración no registrada | Imposible reproducir |
| ***Benchmarketing*** | Configuraciones irreales (sin durabilidad, `fsync = off`) para obtener cifras altas |

---

## 5. Conceptos técnicos importantes

### 5.1. Presentación honesta de resultados

| Incluir | Detalle |
| --- | --- |
| Pregunta e hipótesis | Qué se quería saber |
| Entorno completo | Hardware, SO, versión, configuración relevante, datos |
| Carga | Herramienta, scripts, concurrencia, duración, calentamiento |
| Resultados con variabilidad | Medianas, dispersión, número de repeticiones |
| Latencias en percentiles | No solo medias |
| Curvas | Rendimiento y latencia frente a carga |
| Limitaciones | Qué no representa la prueba |
| Datos brutos | Disponibles para revisión |

### 5.2. Restricciones legales

| Aspecto | Detalle |
| --- | --- |
| Licencias comerciales | Los contratos de algunos fabricantes, incluido Oracle, **restringen la publicación** de resultados de *benchmarks* sin su autorización (cláusulas de divulgación) |
| Uso interno | Medir para decisiones internas suele estar permitido; publicarlo, no necesariamente |
| Nombres TPC | "TPC-C" y similares son marcas: los resultados no auditados no deben presentarse como resultados TPC |
| PostgreSQL | Licencia sin restricciones de publicación |

---

## 6. Ejemplos ilustrativos

### 6.1. Registrar el entorno antes de medir

```bash
uname -r; lscpu | head -20; free -g; lsblk -o NAME,SIZE,ROTA,MODEL
cat /sys/kernel/mm/transparent_hugepage/enabled; cpupower frequency-info --policy
psql -d erp_test -Atc "SELECT name, setting FROM pg_settings WHERE source <> 'default'" > config_A.txt
```

### 6.2. Barrido de concurrencia con repeticiones

```bash
for c in 8 16 32 64 128 256; do
  for r in 1 2 3; do
    pgbench -n -M prepared -c $c -j 16 -T 300 -P 30 -f mezcla.sql erp_test > res_c${c}_r${r}.txt
  done
done
```

### 6.3. Instantáneas AWR alrededor de una prueba Oracle (Diagnostics Pack)

```sql
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
-- ejecutar la carga (Swingbench / HammerDB)
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
-- informe AWR entre ambas instantáneas: @?/rdbms/admin/awrrpt.sql
```

### 6.4. Estadísticas de PostgreSQL alrededor de una prueba

```sql
SELECT pg_stat_statements_reset();
SELECT pg_stat_reset_shared('io');   -- 16+; también 'wal', 'bgwriter', 'checkpointer'
-- ejecutar la carga
SELECT * FROM pg_stat_io WHERE reads + writes > 0;
SELECT queryid, calls, mean_exec_time, stddev_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
```

### 6.5. HammerDB en modo consola (esquema TPROC-C)

```text
hammerdbcli
dbset db pg
diset connection pg_host srv-pruebas
diset tpcc pg_count_ware 400
diset tpcc pg_num_vu 32
buildschema
diset tpcc pg_driver timed
diset tpcc pg_rampup 5
diset tpcc pg_duration 30
vuset vu 64
vurun
# Resultado: NOPM (nuevos pedidos por minuto) y TPM; comparables solo con la misma configuración de HammerDB
```

---

## 7. Enfoque profesional DBA

- **Partir de una pregunta** y de criterios de decisión definidos antes de medir.
- **Elegir el tipo de prueba** adecuado (micro, sistema, estándar, aplicación).
- **Controlar el entorno** y registrarlo todo.
- **Diseñar el experimento**: una variable, calentamiento, duración, repeticiones, orden alternado, barridos.
- **Analizar con estadística** y presentar percentiles y variabilidad.
- **Modelar la escalabilidad** (Amdahl, USL) para interpretar curvas.
- **Respetar las restricciones** de publicación y no hacer *benchmarketing*.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| *Benchmarks* en producción | Impacto en usuarios | Entornos dedicados |
| `fsync = off` o `synchronous_commit = off` "para la prueba" | Resultados irrelevantes para producción | Misma durabilidad que producción |
| Nube con créditos de ráfaga | Resultados no sostenibles | Pruebas largas, tipos sin ráfaga |
| Publicar resultados de software comercial | Incumplimiento de licencia | Revisar el contrato |
| Comparar motores con cargas no equivalentes | Conclusiones injustas | Misma carga, mismo hardware, configuración experta en ambos |
| Datos reales en entornos de prueba | Exposición de datos | Enmascaramiento ([S38D3](S38D3_PRUEBAS_CARGA.md)) |

---

## 9. Resumen conceptual

- Un *benchmark* es un **experimento**. Parte de una **pregunta**, una **hipótesis** y un **criterio de decisión** definidos de antemano.
- Los tipos son: **micro** (componentes), de **sistema**, **estándar** (familia TPC, YCSB; derivados como HammerDB y Swingbench) y de **aplicación**.
- Las métricas útiles son el **rendimiento con objetivo de latencia**, las **latencias en percentiles**, la utilización, la eficiencia y la estabilidad.
- El **entorno** se controla y se registra: hardware, SO, nube, configuración, datos, caché, cliente, red y tareas de fondo.
- El **diseño** cambia una variable a la vez, con calentamiento, duración suficiente, **repeticiones**, orden alternado y barridos. El **análisis** usa medianas, dispersión e intervalos.
- **Amdahl** y la **USL** (contención σ, coherencia κ) explican las curvas de escalabilidad.
- Los resultados se presentan con honestidad, y se respetan las **restricciones legales** de publicación.

---

## Referencias y documentación oficial

- [Transaction Processing Performance Council (TPC) — Benchmarks](https://www.tpc.org/information/benchmarks5.asp)
- [HammerDB — Documentation (TPROC-C, TPROC-H)](https://www.hammerdb.com/document.html)
- [Swingbench — Dominic Giles](https://www.dominicgiles.com/swingbench/)
- [SLOB — The Silly Little Oracle Benchmark (Kevin Closson)](https://kevinclosson.net/slob/)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html) y [Cumulative Statistics (`pg_stat_reset_shared`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [Oracle Database 19c — Performance Tuning Guide: Automatic Workload Repository](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- Neil J. Gunther, *Guerrilla Capacity Planning* (Springer, 2007): ley universal de escalabilidad
- Brendan Gregg, *Systems Performance*, 2.ª ed. (Addison-Wesley, 2020): metodología de *benchmarking*
