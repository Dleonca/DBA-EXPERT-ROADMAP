# Semana 75 · Día 4 — Proyecto final: Rendimiento

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de implementación (PostgreSQL producción → Oracle producción → Usuarios y datos → **Rendimiento** → Automatización → hito de Implementación)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica al proyecto lo estudiado en *performance engineering* (índices, planificador, benchmarking y capacidad, S35–S39) y en S69, S67D4 y S73D3. Las **pruebas de carga** formales se ejecutan en **S77D1**; esta fase deja la plataforma ajustada y con líneas base para que esas pruebas tengan sentido.

---

## 1. Objetivo de la fase

Asegurar que cada base de datos implantada **cumple sus objetivos de rendimiento** (S74D1 §6.3) con la carga prevista antes de las pruebas formales de la semana 77:

- establecer **líneas base** y objetivos medibles por sistema;
- **diseñar físicamente** las tablas de mayor carga (índices, particionado, *fillfactor*, autovacuum);
- **ajustar** la configuración al perfil de cada carga (OLTP de escritura intensa, búsquedas, analítica);
- **estabilizar los planes** de ejecución tras los cambios de versión (DWH 12.2 → 19c) y medir el coste de nuevas funciones (TDE en TAR);
- dejar **instrumentación** para diagnosticar (S70D3).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E4.1 | **Objetivos y líneas base de rendimiento** | Por sistema: consultas y transacciones críticas, percentiles, rendimiento |
| E4.2 | **Diseño físico de tablas críticas** | Índices, particionado, *fillfactor*, estadísticas, autovacuum por tabla |
| E4.3 | **Ajuste de configuración por carga** | Parámetros específicos y su justificación |
| E4.4 | **Informe de estabilización de planes (DWH)** | Regresiones detectadas tras la actualización y correcciones |
| E4.5 | **Medición del impacto de TDE (TAR)** | Antes/después en transacciones críticas |
| E4.6 | **Instrumentación de diagnóstico** | `pg_stat_statements`, `auto_explain`, muestreo de esperas, AWR/ASH donde esté licenciado |
| E4.7 | **Pruebas de rendimiento preliminares** | Resultados y acciones antes de S77D1 |

---

## 3. Método paso a paso

### Paso 1 — Definir objetivos medibles

A partir de S74D1 (p99 de alta de pedido < 300 ms en la aplicación, búsquedas p95 < 150 ms, reserva p99 < 100 ms, carga del DW antes de las 06:00…), derivar objetivos **de base de datos** (por ejemplo, tiempo de servidor p99 de la consulta de búsqueda < 40 ms) mediante el presupuesto de latencia (S68D3 §5.4).

### Paso 2 — Identificar las consultas y transacciones críticas

Las que representan la mayor parte del tiempo de base de datos o están en recorridos críticos: obtenerlas de las pruebas funcionales, de los prototipos y, para los sistemas existentes, de `pg_stat_statements` o AWR/ASH.

### Paso 3 — Diseño físico

| Técnica | Cuándo |
|---|---|
| Índices adecuados al patrón (B-tree compuesto, GIN para JSONB/texto, parciales) | Filtros y ordenaciones frecuentes (S69) |
| Particionado por fecha con retención | Tablas de eventos y movimientos (S67D4) |
| *Fillfactor* < 100 | Tablas con muchas actualizaciones para favorecer las actualizaciones HOT |
| Autovacuum por tabla | Tablas con alta tasa de cambio (umbral por número de filas, no por porcentaje) |
| Estadísticas extendidas | Columnas correlacionadas o expresiones en JSONB (S69D1) |
| Columnas y tipos ajustados | Evitar conversiones implícitas, tipos excesivos |

### Paso 4 — Ajustar la configuración por carga

Partiendo de la configuración base (S75D1), ajustar los parámetros que dependen de la carga (memoria de trabajo, autovacuum, checkpoints, paralelismo) y documentar cada desviación.

### Paso 5 — Estabilizar planes tras cambios de versión

Comparar los planes y tiempos capturados antes del cambio (S75D2) con los nuevos y corregir regresiones (estadísticas, índices, SQL Plan Management en Oracle).

### Paso 6 — Medir y repetir

Pruebas preliminares con cargas representativas (pgbench con scripts propios, pruebas de la aplicación) frente a los objetivos; cada cambio se mide antes y después (uno a la vez).

---

## 4. Plantillas

### 4.1 Ficha de consulta crítica

```text
ID:            Q-INV-01 — reserva de existencias
Sistema:       inventario-{eu,latam}
SQL:           UPDATE ... SET disponible = disponible - $1 WHERE sku = $2 AND ubicacion = $3 AND disponible >= $1
Frecuencia:    hasta 6 300/s (UE, pico de diseño)
Objetivo BD:   p99 < 10 ms en servidor
Línea base:    [p50/p95/p99 medidos, fecha, condiciones]
Plan:          [Index Scan using existencias_pkey ...]
Riesgos:       contención en filas calientes (productos estrella), bloat
Acciones:      [fillfactor, autovacuum, HOT, particionado del histórico]
```

### 4.2 Registro de ajustes

| Parámetro / cambio | Valor anterior | Nuevo | Motivo | Medición antes/después | Fecha |
|---|---|---|---|---|---|

---

## 5. Objetivos de rendimiento de Grupo Veltara (E4.1, extracto)

| Sistema | Consulta / transacción crítica | Objetivo (servidor de BD) | Fuente |
|---|---|---|---|
| inventario | Q-INV-01 reserva | p99 < 10 ms a 6 300/s (UE) | RF-INV-02, S74D3 |
| pedidos | Alta de pedido (transacción completa) | p99 < 25 ms | Presupuesto de latencia de la API (< 300 ms) |
| catálogo | Búsqueda de texto con filtros | p95 < 40 ms; 1 500 búsquedas/s repartidas en réplicas | RF-CAT-02 |
| fidelización | Consulta de saldo | p99 < 5 ms | RF-FID-01 |
| TPV | Inserción de ticket (cabecera + líneas) | p99 < 15 ms a 140 tickets/s | RF-TPV-01 |
| DWH | Carga nocturna completa | Fin antes de las 05:00 (margen de 1 h) | S74D1 |
| DWH | Informes principales | p95 < 10 s | S74D1 |
| TAR | Autorización | p99 < 200 ms (sin degradación > 5 % por TDE) | S74D1 |

---

## 6. Ejemplo resuelto

### 6.1 Diseño físico del inventario (PostgreSQL)

```sql
-- Existencias: actualizaciones muy frecuentes de pocas columnas
CREATE TABLE inventario.existencias (
  sku         text    NOT NULL,
  ubicacion   integer NOT NULL,
  disponible  integer NOT NULL CHECK (disponible >= 0),
  reservado   integer NOT NULL DEFAULT 0,
  actualizado timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (sku, ubicacion)
) WITH (fillfactor = 80,                          -- espacio libre en cada página para actualizaciones HOT
        autovacuum_vacuum_scale_factor = 0,
        autovacuum_vacuum_threshold = 50000,      -- umbral fijo: vacuum frecuente en una tabla de 45 M filas
        autovacuum_vacuum_cost_delay = 0,
        autovacuum_analyze_scale_factor = 0.02);

-- Movimientos: solo inserciones, particionado diario con retención de 90 días (pg_partman)
CREATE TABLE inventario.movimientos (
  movimiento_id bigint GENERATED ALWAYS AS IDENTITY,
  momento       timestamptz NOT NULL,
  sku           text NOT NULL,
  ubicacion     integer NOT NULL,
  cantidad      integer NOT NULL,
  tipo          text NOT NULL,
  PRIMARY KEY (movimiento_id, momento)
) PARTITION BY RANGE (momento);

SELECT partman.create_parent(p_parent_table => 'inventario.movimientos', p_control => 'momento',
                             p_interval => '1 day', p_premake => 7);
UPDATE partman.part_config SET retention = '90 days', retention_keep_table = false
WHERE  parent_table = 'inventario.movimientos';
```

```sql
-- Verificación tras la prueba preliminar: proporción de actualizaciones HOT y bloat
SELECT relname, n_tup_upd, n_tup_hot_upd, round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS pct_hot,
       n_dead_tup, last_autovacuum
FROM   pg_stat_user_tables WHERE relname = 'existencias';
```

**Qué representa:** la tabla más caliente de la plataforma diseñada para su patrón: sin índices sobre las columnas que se actualizan (`disponible`, `reservado`) y con espacio libre por página, la mayoría de las actualizaciones son HOT (sin tocar índices); el autovacuum se dispara por un número fijo de filas muertas y sin pausas de coste; el histórico de movimientos se particiona por día y se elimina por particiones (S67D4). En la prueba preliminar, el porcentaje de actualizaciones HOT pasó del 41 % (fillfactor 100) al 93 % (fillfactor 80) y el p99 de Q-INV-01 bajó de 14 ms a 4 ms. La firma de `create_parent` depende de la versión de pg_partman.

### 6.2 Índices del catálogo y verificación de planes

```sql
CREATE INDEX CONCURRENTLY productos_busqueda_gin ON catalogo.productos USING gin (busqueda);
CREATE INDEX CONCURRENTLY productos_atributos_gin ON catalogo.productos USING gin (atributos jsonb_path_ops);
CREATE INDEX CONCURRENTLY productos_nombre_trgm ON catalogo.productos USING gin (nombre gin_trgm_ops);
CREATE INDEX CONCURRENTLY productos_familia_activo ON catalogo.productos (familia) WHERE activo;
CREATE STATISTICS productos_marca_st ON (atributos->>'marca') FROM catalogo.productos;
ANALYZE catalogo.productos;

EXPLAIN (ANALYZE, BUFFERS)
SELECT producto_id, nombre, ts_rank_cd(busqueda, q) AS relevancia
FROM   catalogo.productos, websearch_to_tsquery('catalogo.es_sin_acentos', 'televisor oled 55') AS q
WHERE  busqueda @@ q AND activo AND familia = 'televisores' AND atributos @> '{"panel": "OLED"}'
ORDER  BY relevancia DESC LIMIT 24;
```

**Qué representa:** cada patrón de consulta del catálogo tiene su índice (texto completo, contención JSONB, similitud de nombres para errores tipográficos, filtro parcial de activos) y estadísticas sobre la clave JSONB más filtrada (S69D1–D2); el plan con `BUFFERS` confirma que no hay lecturas de disco con la base de datos en memoria (S74D3). En las pruebas preliminares, la búsqueda tipo obtuvo p95 de 18 ms en servidor.

### 6.3 Ajustes de configuración por carga

| Base de datos | Parámetro | Base (S75D1) | Ajustado | Motivo |
|---|---|---|---|---|
| inventario | `autovacuum_max_workers` | 3 | 6 | Muchas tablas y particiones con cambios continuos |
| inventario | `autovacuum_naptime` | 1min | 15s | Detectar antes las tablas que necesitan vacuum |
| inventario | `checkpoint_timeout` / `max_wal_size` | 15min / 32GB | 15min / 64GB | Evitar checkpoints por tamaño en picos de escritura |
| catálogo | `work_mem` | 32MB | 64MB | Ordenaciones por relevancia sin archivos temporales (verificado con `log_temp_files`) |
| catálogo | `random_page_cost` | 4 | 1.1 | Almacenamiento SSD y base de datos en memoria |
| tpv-ingesta | `synchronous_commit` (rol de carga) | on | `remote_write` | Menor latencia de commit manteniendo la copia en otra zona; las tiendas reenvían ante fallo (S67D2) |
| todas | `jit` | on | off | Consultas OLTP cortas donde la compilación JIT añade latencia |

**Qué representa:** desviaciones justificadas de la configuración base, aplicadas en la configuración dinámica de Patroni de cada clúster y medidas antes y después. El cambio de `synchronous_commit` en TPV es una decisión de durabilidad documentada (la confirmación espera a que la réplica reciba el WAL, no a su escritura en disco) aceptable porque las tiendas almacenan y reenvían (RF-TPV-01).

### 6.4 Estabilización de planes del DWH tras la actualización a 19c

```sql
-- Comparar el rendimiento de las sentencias del SQL Tuning Set capturado en 12.2 (S75D2) con su ejecución en 19c
SELECT sql_id, plan_hash_value, ROUND(elapsed_time / NULLIF(executions, 0) / 1e6, 2) AS seg_por_ejec
FROM   dba_sqlset_statements WHERE sqlset_name = 'STS_DWH_12C' ORDER BY elapsed_time DESC FETCH FIRST 20 ROWS ONLY;

-- Regresión detectada en el informe de márgenes por familia: cargar el plan de 12.2 como línea base aceptada
DECLARE n PLS_INTEGER;
BEGIN
  n := DBMS_SPM.LOAD_PLANS_FROM_SQLSET(sqlset_name => 'STS_DWH_12C',
         basic_filter => 'sql_id = ''7h2kqf4m9xz1c''', fixed => 'NO', enabled => 'YES');
END;
/
SELECT sql_handle, plan_name, enabled, accepted FROM dba_sql_plan_baselines WHERE origin LIKE '%STS%';
```

```text
 Informe de estabilización DWH (resumen)
 Sentencias comparadas: 250 (consultas de informes y pasos de carga)
 Mejoran > 10 %: 61 · Iguales (±10 %): 171 · Empeoran > 10 %: 18
 Correcciones: 11 con estadísticas de objetos (histogramas), 5 con línea base de plan de 12.2 (SPM), 2 con índice nuevo
 Carga nocturna: 12.2 → 05:25 · 19c tras correcciones → 04:40 (objetivo < 05:00) ✔
```

**Qué representa:** las regresiones tras una actualización se tratan con datos: comparación con lo capturado antes, corrección de la causa (estadísticas, índices) y, cuando el plan antiguo era mejor, línea base de SQL Plan Management para fijarlo mientras se analiza (S64D4). El DWH no tiene licencias de Diagnostics/Tuning Pack (S75D2), por lo que se evita SQL Performance Analyzer y AWR: SQL Plan Management está incluido en Enterprise Edition, y los SQL Tuning Sets se gestionan con `DBMS_SQLSET` en 19c; para la captura en 12.2 debe verificarse en la documentación de licencias si el uso de STS requiere Tuning Pack (alternativa sin licencia: guardar texto, planes y tiempos desde `V$SQL` y `V$SQL_PLAN`).

### 6.5 Impacto de TDE en TAR

```text
 Medición en preproducción de TAR (misma carga de autorizaciones, 120/s, 30 min, antes y después de cifrar)
                               Sin TDE        Con TDE (AES256)   Variación
 Autorización p99 (BD)         38 ms          39,5 ms            +3,9 %   (objetivo < +5 %) ✔
 CPU media del servidor        41 %           43 %               +2 puntos
 Redo generado                 igual          igual
 Conclusión: impacto aceptable; los procesadores con instrucciones AES aceleran el cifrado
```

**Qué representa:** las funciones de seguridad tienen un coste que se mide antes de producción (S74D5 frente a S74D1); en este caso, el impacto de TDE es pequeño gracias a la aceleración por hardware y queda documentado como evidencia.

### 6.6 Instrumentación de diagnóstico

| Motor | Instrumentación activada | Uso |
|---|---|---|
| PostgreSQL | `pg_stat_statements` (`track = top`, `max = 10000`), `auto_explain` para consultas > 500 ms (con muestreo), `log_lock_waits`, `track_io_timing`, muestreo periódico de `pg_stat_activity` hacia la monitorización | Líneas base, regresiones, diagnóstico de incidentes (S70D3) |
| Oracle ERP/TAR | AWR (Diagnostics Pack licenciado) con instantáneas cada 30 min y retención de 45 días; ASH | Comparativas y diagnóstico |
| Oracle DWH | Statspack (sin packs de gestión), SQL Tuning Sets, `V$SQL` | Diagnóstico sin incumplir licencias |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Objetivos cuantificados | Cada sistema con consultas críticas y objetivos de servidor |
| Diseño físico justificado | Índices, particionado, fillfactor y autovacuum explicados por el patrón de carga |
| Ajustes medidos | Cada cambio con medición antes/después y registro |
| Planes estables | Informe de estabilización del DWH sin regresiones abiertas en procesos críticos |
| Funciones de seguridad medidas | Impacto de TDE documentado |
| Instrumentación conforme a licencias | Herramientas de diagnóstico disponibles sin usar packs no licenciados |
| Preparado para S77D1 | Resultados preliminares dentro de objetivos o con acciones planificadas |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Ajustar parámetros sin objetivos ni mediciones | Cambios sin efecto demostrable o contraproducentes |
| Varios cambios a la vez | No se sabe qué funcionó |
| Indexar columnas que se actualizan constantemente | Sin actualizaciones HOT, más escritura y bloat |
| Autovacuum por porcentaje en tablas enormes | Vacuum demasiado tardío |
| Probar con datos pequeños o caché vacía | Conclusiones erróneas |
| Fijar planes con SPM sin analizar la causa | Deuda técnica oculta |
| Usar AWR/ASH en bases de datos sin licencia de Diagnostics Pack | Incumplimiento de licencias (S71D4) |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S75D5 Automatización | Ajustes como código en la configuración de Patroni y de Oracle |
| S76D5 Monitoreo | Paneles y alertas basados en las líneas base |
| S77D1 Pruebas de carga | Validación formal frente al pico de diseño + 20 % |
| S77D4 Capacidad | Recalibración de los supuestos de dimensionamiento (S74D3) |

---

## 10. Referencias

- Índices, planificador, benchmarking y capacidad: S35–S39 · Particionado: S67D4 · JSONB, texto completo, extensiones: S69D1–D3 · Latencia: S68D3
- [PostgreSQL — Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
- [PostgreSQL — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL — Automatic Vacuuming (per-table settings)](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
- [pg_partman](https://github.com/pgpartman/pg_partman)
- [Oracle Database SQL Tuning Guide 19c — SQL Plan Management](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
