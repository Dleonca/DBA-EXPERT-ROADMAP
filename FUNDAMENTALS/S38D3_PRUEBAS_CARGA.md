# Pruebas de carga

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** `pgbench` como generador de carga programable, en [S38D1](S38D1_PGBENCH.md); la metodología experimental (control del entorno, repeticiones, métricas, análisis), en [S38D2](S38D2_BENCHMARKING.md); los conjuntos de ajuste SQL de Oracle, en [S37D4](S37D4_SQL_TUNING_ADVISOR.md); `pg_stat_statements` y AWR como fuentes de la carga, en [S13D1](S13D1_SQL_TUNING_BASICO.md) y [S23D3](S23D3_AWR.md). Este documento estudia las **pruebas de carga** orientadas a responder si un sistema **soportará** una carga real: los **tipos** de prueba (carga nominal, pico, resistencia, escalonada, ráfaga, estrés); la **caracterización** de la carga de producción (qué transacciones, con qué frecuencia, qué mezcla, qué distribución de datos); los **modelos de carga** abierta y cerrada, el ritmo de llegada y los tiempos de reflexión; la **construcción** de la carga sintética (scripts, parametrización, datos de prueba realistas y **enmascarados**); la **captura y reproducción** de cargas reales (Oracle Database Replay y SQL Performance Analyzer; reproductores de registros en PostgreSQL); las **herramientas** de nivel aplicación y de base de datos; la **monitorización** durante la prueba; los **criterios de aceptación** basados en objetivos de nivel de servicio; y el **análisis** y el informe. Las pruebas de estrés hasta el fallo son objeto del Día 6. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c/23ai**.

---

## 1. Introducción

Un *benchmark* responde "¿cuánto rinde esto?". Una prueba de carga responde "**¿aguantará el lunes de cierre?**". Es decir, si con la carga esperada (o un margen sobre ella) el sistema cumple sus **objetivos de servicio**:

- latencia de las transacciones críticas;
- errores;
- tiempos de los procesos por lotes;
- recursos con margen suficiente.

Su valor depende de lo **realista** que sea la carga: qué transacciones se ejecutan, en qué proporción, con qué datos, a qué ritmo y con qué picos. Una prueba con una única consulta repetida, siempre con los mismos parámetros, mide la caché y no la aplicación. El trabajo del DBA en estas pruebas es doble:

- **modelar** la carga de la base de datos a partir de la producción;
- **interpretar** el comportamiento del motor bajo esa carga.

---

## 2. Fundamentos y conceptos

### 2.1. Tipos de prueba

| Tipo | Perfil de carga | Pregunta |
| --- | --- | --- |
| **Carga nominal** | La carga esperada en hora punta, sostenida | ¿Cumple los objetivos en condiciones normales? |
| **Pico** | Carga punta prevista (cierre, campaña) con margen | ¿Cumple en el peor momento previsto? |
| **Escalonada** (*step*) | Incrementos sucesivos de carga | ¿Dónde empieza a degradarse? ¿Cuál es la capacidad? |
| **Resistencia** (*soak*) | Carga nominal durante horas o días | ¿Hay fugas, crecimiento, hinchazón, degradación con el tiempo? |
| **Ráfaga** (*spike*) | Saltos bruscos de carga | ¿Cómo responde a picos repentinos (conexiones, pools)? ¿Se recupera? |
| **Estrés** | Más allá de la capacidad hasta el fallo | ¿Cómo falla? ¿Falla de forma controlada? (Día 6) |
| **Volumen** | Datos de tamaño futuro | ¿Cómo rinde con el volumen de dentro de dos años? |

### 2.2. Caracterización de la carga real

| Aspecto | Fuente PostgreSQL | Fuente Oracle |
| --- | --- | --- |
| Sentencias y su peso | `pg_stat_statements` (`calls`, `total_exec_time`, `rows`) | AWR (`DBA_HIST_SQLSTAT`), `V$SQLSTATS` |
| Transacciones de negocio | Registros de la aplicación, `application_name`, comentarios en el SQL | `MODULE`, `ACTION`, `CLIENT_IDENTIFIER` |
| Ritmo y su variación en el día | Instantáneas periódicas de `pg_stat_database` (`xact_commit`) | AWR (`DBA_HIST_SYSMETRIC_SUMMARY`: *User Transaction Per Sec*) |
| Concurrencia | Sesiones activas (`pg_stat_activity` muestreada) | Sesiones activas medias (ASH) |
| Distribución de los parámetros | Registros con parámetros, análisis de datos (claves calientes) | Valores de enlace capturados (`V$SQL_BIND_CAPTURE`, STS) |
| Lectura frente a escritura | `pg_stat_user_tables` (`n_tup_*`, `seq_scan`, `idx_scan`) | `DBA_HIST_SEG_STAT` |
| Procesos por lotes | Planificador de tareas, registros | Scheduler, AWR |

Resultado: un **modelo de carga**. Por ejemplo: 62 % consultas de catálogo, 18 % alta de pedidos, 12 % consultas de estado, 5 % pagos, 3 % informes cortos; 1 800 transacciones por segundo en hora punta; picos de ×2,5 en el cierre; el 80 % de los pedidos concentrado en el 5 % de los productos.

### 2.3. Modelos de carga

| Modelo | Funcionamiento | Uso |
| --- | --- | --- |
| **Cerrado** | N usuarios; cada uno espera la respuesta (más el tiempo de reflexión) antes de la siguiente petición | Sistemas con un número fijo de usuarios o conexiones |
| **Abierto** | Las peticiones **llegan** a un ritmo independiente de las respuestas (Poisson) | Servicios web con usuarios independientes: la carga no baja cuando el sistema se ralentiza |
| Consecuencia | En el cerrado, si el sistema se ralentiza, llegan menos peticiones: **oculta** la saturación; en el abierto, la cola crece y se ve la latencia real | Usar abierto para objetivos de latencia ([S38D4](S38D4_LATENCIA.md)) |
| **Tiempo de reflexión** | Pausa entre peticiones de un usuario | Sin él, 100 usuarios virtuales generan mucha más carga que 100 usuarios reales |

Relación (ley de Little aplicada a usuarios): `usuarios = ritmo × (tiempo de respuesta + tiempo de reflexión)`.

---

## 3. Arquitectura y componentes

### 3.1. Construcción de la carga sintética

| Elemento | Práctica |
| --- | --- |
| Transacciones | Scripts de las transacciones del modelo, con su lógica (consultas encadenadas, `COMMIT`) |
| Mezcla | Pesos según el modelo |
| **Parametrización** | Valores tomados de distribuciones realistas (claves calientes, Zipf) o de listas extraídas de producción; nunca siempre el mismo valor (mediría solo la caché) |
| Datos | Volumen y distribución equivalentes a producción (o al volumen futuro); estadísticas e índices iguales |
| **Enmascaramiento** | Datos personales sustituidos de forma irreversible manteniendo la distribución (Oracle Data Masking and Subsetting; herramientas o extensiones de anonimización en PostgreSQL) |
| Estado | Mismo estado físico inicial en cada prueba (copia restaurada) |
| Conexiones | Igual que en producción: mismo pool, mismo número de conexiones, mismo modo de sentencias |
| Tareas de fondo | Incluir las de producción (autovacuum, estadísticas, copias, réplicas) si coinciden con el periodo |

### 3.2. Captura y reproducción de cargas reales

| Herramienta | Funcionamiento | Notas |
| --- | --- | --- |
| **Oracle Database Replay** | **Captura** todas las llamadas de los clientes en producción (`DBMS_WORKLOAD_CAPTURE`), **procesa** la captura y la **reproduce** en un entorno de prueba con clientes de reproducción (`wrc`) respetando el ritmo y la concurrencia, con sincronización de dependencias | Real Application Testing (licencia); restaurar la base al punto de inicio de la captura |
| **SQL Performance Analyzer** (SPA) | Ejecuta un conjunto de ajuste SQL **antes y después** de un cambio (versión, parámetros, estadísticas, índices) y compara plan y rendimiento sentencia a sentencia | Real Application Testing; aísla regresiones de planes |
| Reproducción desde registros en PostgreSQL | Herramientas externas (por ejemplo, `pgreplay`, `pgreplay-go`) que leen los registros de sentencias (`log_statement = 'all'` o `log_min_duration_statement = 0` con formato adecuado) y las reproducen con el mismo ritmo | Registrar todo tiene un coste notable; capturas cortas y representativas |
| Captura de tráfico | Proxies o capturas de red (complejas por el protocolo y TLS) | Raro |

### 3.3. Herramientas

| Nivel | Herramientas | Mide |
| --- | --- | --- |
| Aplicación (HTTP, API) | JMeter, Gatling, k6, Locust | Todo el sistema: aplicación, pools, base de datos, red |
| Base de datos (SQL) | `pgbench` con scripts, HammerDB, Swingbench, scripts propios en paralelo | La base de datos aislada |
| Reproducción | Database Replay, SPA, reproductores de registros | Carga real |
| Complemento | Monitorización durante la prueba (sección 3.4) | Causas |

Ambos niveles son complementarios. La prueba de aplicación revela cuellos de botella fuera de la base (pools, ORM, N+1). La de base de datos permite iterar rápido sobre el motor.

### 3.4. Monitorización durante la prueba

| Capa | PostgreSQL | Oracle |
| --- | --- | --- |
| Sentencias | `pg_stat_statements` (reiniciado al inicio) | AWR con instantáneas al inicio y al final; SQL Monitor |
| Sesiones y esperas | Muestreo de `pg_stat_activity` (`wait_event_type`, `wait_event`) o `pg_wait_sampling` | ASH |
| E/S | `pg_stat_io`, `pg_stat_wal`, `iostat` | `V$IOSTAT_*`, `iostat` |
| Mantenimiento | `pg_stat_progress_vacuum`, *checkpoints* (`log_checkpoints`) | Tareas automáticas, *log switches* |
| Bloqueos | `pg_locks`, `pg_blocking_pids` | `V$LOCK`, `V$SESSION.BLOCKING_SESSION` |
| SO | `vmstat`, `iostat`, `sar`, `pidstat` | Igual; OSWatcher |
| Cliente | CPU, errores, latencias por transacción | Igual |

### 3.5. Criterios de aceptación

| Criterio | Ejemplo |
| --- | --- |
| Latencia por transacción (percentiles) | Alta de pedido: p95 < 150 ms, p99 < 400 ms a 1,5 × la carga punta |
| Errores | < 0,1 % de transacciones fallidas; cero *deadlocks* no reintentados |
| Procesos por lotes | Cierre diario < 45 min con la carga en línea concurrente |
| Recursos | CPU < 70 % sostenida en carga punta (margen); latencia de E/S estable |
| Estabilidad | Sin degradación > 5 % en 8 h de resistencia; sin crecimiento anómalo (hinchazón, memoria) |
| Recuperación | Tras una ráfaga, vuelta a latencias normales en < 2 min |

---

## 4. Funcionamiento interno

### 4.1. De la producción a la prueba

```text
1. Caracterizar: 2 semanas de pg_stat_statements/AWR → 40 sentencias suponen el 92 % del tiempo;
   6 transacciones de negocio; ritmo punta 1 800 tps (cierre: 4 500)
2. Modelar: mezcla, distribuciones de claves (Zipf s≈1,1 en productos), tiempos de reflexión de 2–8 s
3. Preparar: copia de producción enmascarada; volumen +30 % (crecimiento de 1 año); mismas estadísticas
4. Construir: scripts pgbench (o HammerDB/Swingbench a medida); pool igual que producción
5. Ejecutar: nominal (1 h), escalonada (1 000 → 6 000 tps, 15 min por escalón), resistencia (12 h), ráfaga
6. Observar: en el escalón de 4 200 tps, p99 de alta de pedido pasa de 120 a 900 ms;
   esperas Lock:transactionid sobre catalogo.stock (productos populares)
7. Corregir y repetir: reducir la duración de la transacción que bloquea stock → p99 a 4 500 tps: 210 ms
8. Informe: capacidad con objetivos cumplidos ≈ 5 200 tps; margen sobre el cierre: 15 %
```

### 4.2. Por qué una prueba "pasa" y producción falla

| Diferencia | Efecto |
| --- | --- |
| Siempre los mismos parámetros | Todo en caché; producción lee de disco |
| Sin tiempos de reflexión | Más carga por usuario; o, al revés, demasiados usuarios virtuales |
| Carga cerrada | La saturación no aparece como latencia |
| Datos pequeños | Planes distintos (recorridos completos baratos) |
| Sin procesos por lotes concurrentes | Contención no vista |
| Sin réplicas síncronas ni copias | Latencia de `COMMIT` menor |
| Prueba corta | Sin autovacuum de tablas grandes, sin crecimiento |
| Red local | Sin la latencia de red de los usuarios |

---

## 5. Conceptos técnicos importantes

### 5.1. Pruebas de carga en el ciclo de vida

| Momento | Prueba |
| --- | --- |
| Antes de un lanzamiento | Nominal y pico de la nueva funcionalidad |
| Antes de una actualización de versión | Reproducción (Database Replay/SPA) o scripts de las transacciones críticas |
| Antes de un cambio de hardware o de nube | Nominal, pico y resistencia |
| Antes de campañas o cierres | Pico |
| Periódicamente | Línea base para detectar regresiones |

### 5.2. Capacidades de Oracle y PostgreSQL

| Necesidad | Oracle | PostgreSQL |
| --- | --- | --- |
| Captura y reproducción completa | Database Replay (RAT) | Herramientas externas sobre registros |
| Comparación de sentencias antes y después | SQL Performance Analyzer (RAT) | Manual: `pg_stat_statements` antes y después, `EXPLAIN` comparados |
| Generadores de carga | Swingbench, HammerDB | `pgbench`, HammerDB, sysbench |
| Enmascaramiento | Data Masking and Subsetting (licencia) | Extensiones y herramientas de anonimización |
| Monitorización | AWR, ASH, SQL Monitor (packs) | Estadísticas acumuladas, extensiones |

---

## 6. Ejemplos ilustrativos

### 6.1. Mezcla de transacciones desde `pg_stat_statements`

```sql
SELECT queryid, calls, round(100.0 * calls / sum(calls) OVER (), 1) AS pct_llamadas,
       round(100.0 * total_exec_time / sum(total_exec_time) OVER (), 1) AS pct_tiempo,
       round(mean_exec_time::numeric, 2) AS ms_medio, LEFT(query, 70) AS consulta
FROM   pg_stat_statements WHERE dbid = (SELECT oid FROM pg_database WHERE datname = 'erp')
ORDER  BY total_exec_time DESC LIMIT 40;
```

### 6.2. Ritmo de transacciones por hora (Oracle, Diagnostics Pack)

```sql
SELECT TRUNC(begin_time, 'HH24') AS hora, ROUND(MAX(maxval)) AS tps_max, ROUND(AVG(average)) AS tps_medio
FROM   dba_hist_sysmetric_summary
WHERE  metric_name = 'User Transaction Per Sec' AND begin_time > SYSDATE - 14
GROUP  BY TRUNC(begin_time, 'HH24') ORDER BY tps_max DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.3. Carga escalonada con `pgbench`

```bash
for tasa in 1000 2000 3000 4000 5000 6000; do
  pgbench -n -M prepared -c 200 -j 16 -T 900 -R $tasa -L 400 -P 30 \
    -f alta_pedido.sql@18 -f consulta_catalogo.sql@62 -f estado_pedido.sql@12 -f pago.sql@5 -f informe.sql@3 \
    --log-prefix=escalon_$tasa --aggregate-interval=10 -l erp_carga
done
```

### 6.4. Captura con Database Replay (esquema del procedimiento, RAT)

```sql
-- En producción: directorio de captura y filtros
EXEC DBMS_WORKLOAD_CAPTURE.START_CAPTURE(name => 'CIERRE_DIC', dir => 'CAPTURA_DIR', duration => 3600);
-- ... (una hora de carga real) ...
-- En el entorno de prueba (base restaurada al SCN de inicio de la captura):
EXEC DBMS_WORKLOAD_REPLAY.PROCESS_CAPTURE(capture_dir => 'CAPTURA_DIR');
EXEC DBMS_WORKLOAD_REPLAY.INITIALIZE_REPLAY(replay_name => 'CIERRE_DIC_R1', replay_dir => 'CAPTURA_DIR');
EXEC DBMS_WORKLOAD_REPLAY.PREPARE_REPLAY(synchronization => 'TIME');
-- lanzar clientes: wrc mode=replay replaydir=/captura (con un usuario de reproducción configurado)
EXEC DBMS_WORKLOAD_REPLAY.START_REPLAY;
```

### 6.5. Muestreo de esperas durante una prueba (PostgreSQL)

```sql
SELECT now(), wait_event_type, wait_event, count(*)
FROM   pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend'
GROUP  BY 1, 2, 3 ORDER BY 4 DESC;
-- Repetir cada segundo (\watch 1 en psql) y guardar en una tabla para el análisis
```

---

## 7. Enfoque profesional DBA

- **Caracterizar la carga real** con las estadísticas del motor y traducirla en un modelo.
- **Elegir el tipo de prueba** según la pregunta (nominal, pico, escalonada, resistencia, ráfaga).
- **Usar el modelo de carga adecuado** (abierto para objetivos de latencia) y tiempos de reflexión.
- **Construir datos y parámetros realistas**, con enmascaramiento.
- **Aprovechar la captura y reproducción** cuando esté disponible.
- **Monitorizar** todas las capas durante la prueba y definir **criterios de aceptación** antes.
- **Explicar las diferencias** entre prueba y producción en el informe.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Datos de producción sin enmascarar en pruebas | Exposición de datos personales | Enmascaramiento irreversible |
| Pruebas contra sistemas compartidos | Impacto en otros entornos | Entornos aislados |
| `log_statement = 'all'` en producción para capturar | Sobrecarga y volumen de registros | Capturas cortas, en momentos representativos |
| Reproducción sin restaurar el estado inicial | Errores y divergencias | Restaurar al punto de captura |
| Llamadas externas reproducidas (correos, pagos) | Efectos reales | Aislar integraciones |
| Licencias de RAT o de enmascaramiento | Incumplimiento | Verificar |

---

## 9. Resumen conceptual

- Las pruebas de carga verifican si el sistema cumple sus **objetivos de servicio**. Los tipos son: nominal, pico, escalonada, resistencia, ráfaga, estrés y volumen.
- Empiezan por **caracterizar** la carga real (sentencias, transacciones, ritmo, concurrencia, distribuciones) con `pg_stat_statements`, AWR y ASH.
- El **modelo abierto** revela la saturación; el **cerrado** la oculta. Los **tiempos de reflexión** y la **parametrización** realista son imprescindibles.
- Los datos deben ser de volumen y distribución equivalentes y estar **enmascarados**.
- **Database Replay** y **SPA** (Oracle) reproducen cargas reales y comparan sentencias. En PostgreSQL se usan reproductores de registros externos.
- Se **monitoriza** cada capa durante la prueba, se aplican **criterios de aceptación** definidos de antemano y se analizan las diferencias con producción.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Testing Guide: Database Replay; SQL Performance Analyzer](https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_WORKLOAD_CAPTURE`, `DBMS_WORKLOAD_REPLAY`, `DBMS_SQLPA`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 19c — Licensing Information: Real Application Testing, Data Masking and Subsetting](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html) y [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PostgreSQL — Error Reporting and Logging (`log_min_duration_statement`, `log_statement`)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Apache JMeter](https://jmeter.apache.org/), [Grafana k6](https://grafana.com/docs/k6/latest/), [Gatling](https://docs.gatling.io/), [Locust](https://docs.locust.io/)
