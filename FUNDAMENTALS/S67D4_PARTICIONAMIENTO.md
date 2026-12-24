# Semana 67 · Día 4 — Arquitectura avanzada y sistemas distribuidos: Particionamiento

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Particionamiento de datos: dentro de una base de datos (PostgreSQL declarativo, Oracle Partitioning) y entre nodos (estrategias de reparto, puntos calientes, reequilibrado), como base del sharding
> **Tecnologías:** PostgreSQL 14–18 (particionado declarativo; `DETACH PARTITION CONCURRENTLY` desde 14; pg_partman), Oracle Database 19c/23ai (opción Partitioning: rango, intervalo, lista, lista automática, hash, compuesto, referencia; operaciones en línea; índices parciales). Algunas funciones dependen de la versión y de la licencia.

---

## 1. Introducción

### 1.1 Definición

El **particionamiento** divide un conjunto de datos grande en **partes más pequeñas** (particiones) según una regla basada en el valor de una o varias columnas (la **clave de partición**). Puede hacerse:

- **Dentro de una base de datos**: una tabla lógica se almacena como varias particiones físicas; las aplicaciones siguen viendo una sola tabla.
- **Entre nodos**: los datos se reparten entre varios servidores (el **sharding**, día 5), y cada nodo almacena y procesa una parte.

También se distingue entre particionamiento **horizontal** (por filas: cada partición contiene filas completas) y **vertical** (por columnas: columnas en tablas o almacenes distintos).

### 1.2 Propósito

| Objetivo | Cómo ayuda el particionamiento |
|---|---|
| **Gestión del ciclo de vida** | Cargar, archivar o eliminar periodos completos con operaciones de metadatos (en lugar de `DELETE` masivos) |
| **Rendimiento de consultas** | **Poda**: solo se leen las particiones relevantes; operaciones por partición en paralelo |
| **Mantenimiento** | Vacuum, estadísticas, índices, compresión y backups por partición |
| **Disponibilidad** | Operaciones de mantenimiento sobre una partición sin afectar al resto |
| **Escalabilidad** | Repartir datos y carga entre nodos (sharding) |
| **Reducción de contención** | Repartir inserciones concurrentes (particionado hash, S66D1) |

### 1.3 Importancia y contexto

El particionamiento ha aparecido a lo largo del curso (tablas de hechos, S66; WAL y almacenamiento, S58; migraciones, S55D4). Esta lección lo trata de forma sistemática y conecta el particionamiento **local** (una base de datos) con el **distribuido** (entre nodos), cuyas decisiones de clave, distribución y reequilibrado son la base del **sharding** (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Métodos de particionamiento

| Método | Regla | Uso típico | Riesgo |
|---|---|---|---|
| **Rango** | Intervalos de valores (fechas, números) | Datos temporales: hechos, eventos, logs | Partición "actual" caliente; particiones desequilibradas |
| **Intervalo** (Oracle) | Rango con creación **automática** de particiones al llegar datos | Igual que rango sin mantenimiento manual | Proliferación de particiones |
| **Lista** | Valores discretos (país, región, estado) | Datos por región, multiempresa | Valores nuevos sin partición (usar partición por defecto) |
| **Lista automática** (Oracle 12.2+) | Lista con creación automática por valor nuevo | Valores no conocidos de antemano | Muchas particiones si hay muchos valores |
| **Hash** | Función hash de la clave, N particiones | Reparto uniforme, reducir contención, uniones por partición | Sin poda por rangos; cambiar N reparte de nuevo |
| **Compuesto** | Combinación (rango–hash, rango–lista, lista–rango...) | Hechos por fecha y subpartición por cliente/región | Número total de particiones |
| **Referencia** (Oracle) | La tabla hija hereda el particionado de la padre a través de la clave ajena | Pedidos y líneas en la misma partición | Dependencia de la FK |

### 2.2 Elección de la clave de partición

| Criterio | Pregunta |
|---|---|
| **Patrones de consulta** | ¿Las consultas frecuentes filtran por esta columna? (poda) |
| **Ciclo de vida** | ¿Se archivan/eliminan los datos por esta columna (fecha)? |
| **Distribución** | ¿Reparte los datos y la carga de forma equilibrada? |
| **Estabilidad** | ¿El valor cambia? (mover filas entre particiones es costoso) |
| **Unicidad** | ¿Puede formar parte de la clave primaria? (requisito en PostgreSQL) |
| **Uniones** | ¿Las tablas relacionadas pueden particionarse igual (uniones por partición)? |

### 2.3 Poda de particiones

| Tipo | Cuándo | Ejemplo |
|---|---|---|
| **Estática** (en la planificación) | Valores constantes en el predicado | `WHERE fecha >= DATE '2026-12-01'` |
| **Dinámica** (en la ejecución) | Valores conocidos al ejecutar (parámetros, subconsultas, uniones) | Sentencias preparadas, `WHERE fecha = $1`, unión con una dimensión filtrada |

La poda falla si el predicado aplica funciones sobre la clave (`WHERE date_trunc('month', fecha) = ...`) o compara con tipos distintos: el diseño de las consultas debe tenerla en cuenta.

### 2.4 Índices en tablas particionadas

| Tipo | PostgreSQL | Oracle |
|---|---|---|
| **Local** (un índice por partición) | El único tipo: un índice definido en la tabla padre crea índices en cada partición | `LOCAL`: alineado con las particiones; mantenimiento por partición |
| **Global** (un índice sobre todas las particiones) | No existe | `GLOBAL` (particionado o no): búsquedas por columnas que no son la clave de partición; se invalida/mantiene en operaciones de partición (`UPDATE INDEXES`, mantenimiento asíncrono de índices globales en 12c+) |
| **Unicidad** | Las restricciones únicas/PK deben **incluir la clave de partición** | Únicos globales posibles sin incluir la clave |
| **Índices parciales por partición** | Crear índices solo en algunas particiones (sobre la partición directamente) | `INDEXING ON/OFF` por partición con índices parciales (12c) |

---

## 3. Arquitectura

### 3.1 PostgreSQL: particionado declarativo

```text
 Tabla particionada (sin datos propios)  ventas  PARTITION BY RANGE (fecha)
   ├── ventas_2026_11  FOR VALUES FROM ('2026-11-01') TO ('2026-12-01')
   ├── ventas_2026_12  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01')
   │      └── (opcional) subparticiones PARTITION BY HASH (cliente_id)
   └── ventas_default  DEFAULT   ← filas sin partición (vigilar: impide crear particiones que se solapen con su contenido)
```

| Operación | Comando | Notas |
|---|---|---|
| Crear partición | `CREATE TABLE ... PARTITION OF ... FOR VALUES ...` | Bloqueo breve de la tabla padre |
| Adjuntar tabla existente | `ALTER TABLE ... ATTACH PARTITION ... FOR VALUES ...` | Valida los datos salvo que exista un `CHECK` equivalente (S66D3) |
| Separar | `ALTER TABLE ... DETACH PARTITION ... [CONCURRENTLY]` | `CONCURRENTLY` (PG 14+) sin bloquear consultas; no se admite si existe una partición `DEFAULT` |
| Eliminar | `DROP TABLE particion` | Instantáneo |
| Dividir / fusionar | No hay comandos nativos (en las versiones actuales) | Crear nuevas particiones y mover datos |
| Automatizar | **pg_partman** (creación anticipada y retención), `pg_cron` | — |
| Ejecución | Poda, *partition-wise join/aggregate* (`enable_partitionwise_join`, `enable_partitionwise_aggregate`, desactivados por defecto) | — |

### 3.2 Oracle Partitioning

| Capacidad | Descripción |
|---|---|
| Métodos | Rango, **intervalo**, lista, **lista automática**, hash, **compuestos** (dos niveles), **referencia**, intervalo-referencia, particionado por sistema |
| Operaciones de mantenimiento | `ADD`, `DROP`, `TRUNCATE`, **`SPLIT`**, **`MERGE`**, **`EXCHANGE`**, **`MOVE`** (con `ONLINE` en versiones recientes), `COMPRESS` |
| Índices | Locales, globales, globales particionados; `UPDATE INDEXES` en operaciones; mantenimiento diferido de índices globales |
| Conversión en línea | `ALTER TABLE ... MODIFY PARTITION BY ... ONLINE` (12.2+) convierte una tabla no particionada en particionada sin parada |
| Gestión del ciclo de vida | Particiones antiguas comprimidas, en tablespaces de solo lectura o en almacenamiento más barato; ILM (Automatic Data Optimization, con Advanced Compression) |
| Estadísticas | Incrementales (sinopsis por partición) |
| Licencia | **Opción Partitioning** de Enterprise Edition (incluida en servicios como Autonomous y algunas ediciones cloud) |

### 3.3 Particionamiento entre nodos: estrategias de reparto

| Estrategia | Funcionamiento | Ventajas | Inconvenientes |
|---|---|---|---|
| **Por rango de clave** | Cada nodo tiene un intervalo de claves (A–F, G–M...) | Consultas por rango eficientes; división dinámica de rangos | Puntos calientes con claves secuenciales (todas las inserciones nuevas al último rango) |
| **Por hash de clave** | `hash(clave) mod N` → nodo | Reparto uniforme | Consultas por rango tocan todos los nodos; cambiar N mueve casi todos los datos |
| **Hashing consistente / particiones fijas** | Muchas particiones lógicas (más que nodos) asignadas a nodos; al añadir nodos se mueven particiones completas | Reequilibrado con movimiento mínimo | Gestión de la asignación |
| **Por directorio / búsqueda** | Una tabla de correspondencia clave → nodo | Flexibilidad total (mover clientes concretos) | El directorio es un componente crítico |
| **Geográfico** | Por región del dato o del usuario | Latencia local, residencia de datos | Usuarios que cambian de región, consultas globales |

### 3.4 Puntos calientes y desequilibrio

| Causa | Ejemplo | Mitigación |
|---|---|---|
| Clave monótona con rango | Inserciones por fecha/ID secuencial a la última partición/nodo | Hash, prefijos, claves no monótonas (UUID v7 + hash) |
| Valores muy frecuentes (*skew*) | Un cliente enorme, un país dominante | Subparticionar, sal (*salting*) de la clave, aislar el valor caliente |
| Carga desigual en el tiempo | Partición del mes actual recibe todo el tráfico | Aceptable en local (es la "partición activa"); en distribuido, combinar con hash |

---

## 4. Funcionamiento interno

### 4.1 Coste de las particiones

| Aspecto | Impacto de muchas particiones |
|---|---|
| Planificación (PostgreSQL) | El planificador considera las particiones; la poda temprana reduce el coste, pero miles de particiones aumentan tiempos de planificación y memoria por sesión (caché de relaciones) |
| Bloqueos | Consultas sin poda bloquean todas las particiones; muchas particiones = muchos bloqueos (límite de `max_locks_per_transaction`) |
| Archivos | Cada partición e índice son archivos (PG) o segmentos (Oracle) |
| Estadísticas | Por partición y globales |
| Mantenimiento | Más objetos que gestionar |

Regla práctica: tamaño de partición que equilibre poda y gestión (por ejemplo, mensual o diaria según el volumen), evitando decenas de miles de particiones en PostgreSQL.

### 4.2 Movimiento de filas entre particiones

- Actualizar la clave de partición de una fila la **mueve** a otra partición (en PostgreSQL, desde la versión 11, como borrado + inserción interna; en Oracle requiere `ENABLE ROW MOVEMENT`).
- Es costoso y puede tener efectos en disparadores y bloqueos: elegir claves de partición que no cambien.

### 4.3 Uniones y agregaciones por partición

- Si dos tablas están particionadas **igual** por la clave de unión, el motor puede unir partición a partición (en paralelo y con menos memoria) — *partition-wise join* — y agregar por partición.
- En PostgreSQL deben activarse (`enable_partitionwise_join`, `enable_partitionwise_aggregate`) por el coste de planificación; en Oracle forman parte de la ejecución paralela (*full/partial partition-wise joins*).
- En sistemas distribuidos, la misma idea es la **coubicación** (*co-location*) de datos relacionados en el mismo nodo (día 5).

### 4.4 Reequilibrado en sistemas distribuidos

| Enfoque | Cómo se reequilibra al añadir nodos |
|---|---|
| Hash mod N | Recalcular todas las asignaciones: mueve casi todo (evitar) |
| Particiones fijas (muchas más que nodos) | Mover particiones completas a los nodos nuevos (Citus *shards*, Cassandra *vnodes*) |
| Rangos dinámicos | Dividir rangos grandes y mover mitades (CockroachDB, HBase) |
| Directorio | Actualizar la correspondencia y mover los datos afectados |

El reequilibrado consume red, E/S y CPU: debe limitarse en ritmo y programarse.

---

## 5. Conceptos técnicos importantes

### 5.1 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Particionar tablas pequeñas o sin patrón claro | Más complejidad sin beneficio |
| Clave de partición que no aparece en las consultas | Sin poda: todas las particiones en cada consulta |
| Funciones sobre la clave en los predicados | Poda impedida |
| Demasiadas particiones | Planificación lenta, muchos bloqueos y objetos |
| Partición por defecto que acumula datos | Impide crear nuevas particiones; consultas lentas |
| No crear particiones futuras con antelación (PostgreSQL) | Inserciones fallidas o a la partición por defecto |
| Índices globales invalidados tras operaciones (Oracle) | Consultas lentas o errores hasta reconstruirlos |
| Esperar que el particionado acelere consultas OLTP por clave primaria | A menudo no mejora (o empeora levemente) |

### 5.2 Particionamiento vertical

| Técnica | Uso |
|---|---|
| Separar columnas grandes o poco usadas en otra tabla (1:1) | Filas más pequeñas en la tabla principal: más filas por página |
| TOAST (PostgreSQL) / LOB fuera de línea (Oracle) | El motor ya separa valores grandes automáticamente |
| Almacenamiento columnar | Particionamiento vertical extremo (S66D2) |
| Separación funcional | Dominios en bases de datos distintas (microservicios) |

### 5.3 Particionamiento y ciclo de vida de los datos

```text
 Partición actual (caliente)   → almacenamiento rápido, índices completos
 Particiones recientes (tibias)→ compresión ligera
 Particiones antiguas (frías)  → compresión alta, solo lectura, almacenamiento barato, backup único
 Fuera de retención            → archivar (exportar a objeto/Parquet) y DROP/DETACH
```

Se implementa con trabajos programados (pg_partman + `pg_cron`; `DBMS_SCHEDULER`/ADO en Oracle) y cumple a la vez requisitos de rendimiento, coste y retención/privacidad (RGPD: borrado de datos caducados).

### 5.4 Del particionamiento local al sharding

| Aspecto | Particionamiento local | Sharding (día 5) |
|---|---|---|
| Dónde están las particiones | Un servidor | Varios servidores |
| Transacciones entre particiones | Locales (ACID normal) | Distribuidas (más costosas) |
| Consultas sin la clave | Recorren todas las particiones (en local) | Recorren todos los nodos (red) |
| Escalado | Limitado por el servidor | Horizontal |
| Complejidad operativa | Baja | Alta |

Un buen diseño de particionamiento local (clave, coubicación, poda) suele ser el primer paso hacia un sharding exitoso.

---

## 6. Ejemplos ilustrativos

### 6.1 Particionado por rango con subparticiones hash (PostgreSQL)

```sql
CREATE TABLE eventos (
  id          bigint GENERATED ALWAYS AS IDENTITY,
  cliente_id  bigint      NOT NULL,
  momento     timestamptz NOT NULL,
  tipo        text        NOT NULL,
  datos       jsonb,
  PRIMARY KEY (id, momento, cliente_id)            -- debe incluir las claves de partición
) PARTITION BY RANGE (momento);

CREATE TABLE eventos_2026_12 PARTITION OF eventos
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01')
  PARTITION BY HASH (cliente_id);

CREATE TABLE eventos_2026_12_h0 PARTITION OF eventos_2026_12 FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE eventos_2026_12_h1 PARTITION OF eventos_2026_12 FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE eventos_2026_12_h2 PARTITION OF eventos_2026_12 FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE eventos_2026_12_h3 PARTITION OF eventos_2026_12 FOR VALUES WITH (MODULUS 4, REMAINDER 3);

CREATE TABLE eventos_default PARTITION OF eventos DEFAULT;
CREATE INDEX ON eventos (cliente_id, momento);

EXPLAIN (COSTS OFF)
SELECT count(*) FROM eventos WHERE momento >= '2026-12-10' AND momento < '2026-12-11' AND cliente_id = 42;
-- Solo se lee eventos_2026_12_hN (una subpartición)
```

**Qué representa:** particiones mensuales (ciclo de vida, poda por tiempo) subdivididas por hash del cliente (reparto de inserciones y poda adicional cuando se filtra por cliente); la clave primaria incluye ambas claves de partición, requisito de PostgreSQL.

### 6.2 Retención automática con pg_partman

```sql
CREATE EXTENSION IF NOT EXISTS pg_partman SCHEMA partman;

SELECT partman.create_parent(
  p_parent_table => 'public.logs_aplicacion',
  p_control      => 'momento',
  p_interval     => '1 day',
  p_premake      => 7);                                   -- crear 7 días por adelantado

UPDATE partman.part_config
SET    retention = '90 days', retention_keep_table = false
WHERE  parent_table = 'public.logs_aplicacion';

-- Programado (pg_cron, S53D5): crea particiones futuras y elimina las caducadas
SELECT cron.schedule('partman-mantenimiento', '15 * * * *', $$CALL partman.run_maintenance_proc()$$);
```

**Qué representa:** la creación anticipada de particiones y la eliminación de las que superan la retención se automatizan; los datos caducados desaparecen con un `DROP` de partición, sin `DELETE` masivo. La firma de `create_parent` cambia entre versiones de pg_partman (la tabla padre debe existir ya particionada en las versiones recientes).

### 6.3 Intervalo con referencia y operaciones en línea (Oracle)

```sql
CREATE TABLE pedidos (
  pedido_id   NUMBER PRIMARY KEY,
  cliente_id  NUMBER NOT NULL,
  fecha       DATE   NOT NULL)
PARTITION BY RANGE (fecha) INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
  (PARTITION p_inicial VALUES LESS THAN (DATE '2024-01-01'));

CREATE TABLE lineas_pedido (
  linea_id   NUMBER PRIMARY KEY,
  pedido_id  NUMBER NOT NULL,
  producto   NUMBER NOT NULL,
  importe    NUMBER(12,2),
  CONSTRAINT lp_pedido_fk FOREIGN KEY (pedido_id) REFERENCES pedidos (pedido_id))
PARTITION BY REFERENCE (lp_pedido_fk);           -- las líneas van a la misma partición que su pedido

-- Comprimir una partición antigua sin parada y manteniendo los índices
ALTER TABLE pedidos MOVE PARTITION FOR (DATE '2024-03-15') ROW STORE COMPRESS ADVANCED ONLINE UPDATE INDEXES;

-- Convertir en línea una tabla existente no particionada
ALTER TABLE facturas MODIFY PARTITION BY RANGE (fecha) INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
  (PARTITION p_inicial VALUES LESS THAN (DATE '2024-01-01')) ONLINE UPDATE INDEXES;
```

**Qué representa:** particiones mensuales creadas automáticamente, líneas coubicadas con sus pedidos por referencia (uniones por partición y mantenimiento conjunto), compresión en línea de particiones antiguas y conversión de una tabla grande a particionada sin parada. Requiere la opción Partitioning (y Advanced Compression para `COMPRESS ADVANCED`).

### 6.4 Separar una partición sin bloquear las consultas (PostgreSQL 14+)

```sql
-- Caso A: la tabla NO tiene partición DEFAULT
ALTER TABLE eventos DETACH PARTITION eventos_2025_12 CONCURRENTLY;   -- no puede ejecutarse dentro de una transacción

-- Caso B: la tabla tiene partición DEFAULT (como eventos_default en 6.1): CONCURRENTLY da error
SET lock_timeout = '3s';                                             -- no hacer cola indefinidamente: si falla, reintentar
ALTER TABLE eventos DETACH PARTITION eventos_2025_12;                -- bloqueo fuerte, pero muy breve

-- Exportar a almacenamiento de archivo (por ejemplo, COPY a Parquet mediante herramientas) y después:
DROP TABLE eventos_2025_12;
```

**Qué representa:** el archivado de datos antiguos sin bloqueos que afecten a las consultas sobre la tabla (el `DETACH` normal toma un bloqueo fuerte); si se interrumpe, la partición queda en estado "pendiente de separar" y se completa con `ALTER TABLE ... DETACH PARTITION ... FINALIZE`. Si existe una partición por defecto, PostgreSQL rechaza la opción (`cannot detach partitions concurrently when a default partition exists`): se usa el `DETACH` normal con `lock_timeout` en un momento de poca carga, o se diseña la tabla sin partición por defecto, creando las particiones futuras con antelación.

### 6.5 Diagnóstico de la poda

```sql
-- PostgreSQL: con y sin poda
EXPLAIN (COSTS OFF) SELECT * FROM eventos WHERE momento >= now() - interval '1 day';      -- poda dinámica (now() estable)
EXPLAIN (COSTS OFF) SELECT * FROM eventos WHERE date_trunc('day', momento) = '2026-12-14'; -- SIN poda: función sobre la clave

-- Oracle: columnas PSTART/PSTOP del plan muestran las particiones accedidas
EXPLAIN PLAN FOR SELECT SUM(importe) FROM lineas_pedido l JOIN pedidos p ON p.pedido_id = l.pedido_id
                  WHERE p.fecha >= DATE '2026-12-01';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(format => 'BASIC +PARTITION'));
```

**Qué representa:** verificar en el plan qué particiones se leen; reescribir los predicados para que comparen la columna directamente con rangos (`momento >= '2026-12-14' AND momento < '2026-12-15'`) permite la poda.

---

## 7. Particionamiento en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Disponibilidad | Nativo, sin coste | Opción **Partitioning** (EE) |
| Métodos | Rango, lista, hash, multinivel | Rango, **intervalo**, lista, **lista automática**, hash, compuesto, **referencia** |
| Creación automática | No (pg_partman) | Intervalo, lista automática |
| Índices | Solo locales; PK/únicos con la clave de partición | Locales, **globales**, parciales |
| Dividir/fusionar | No nativo | `SPLIT`, `MERGE` |
| Intercambio | `ATTACH`/`DETACH [CONCURRENTLY]` | `EXCHANGE PARTITION` |
| Conversión en línea | No (migración manual/lógica) | `MODIFY PARTITION BY ... ONLINE` |
| Movimiento de filas | Automático al actualizar la clave | `ENABLE ROW MOVEMENT` |
| Distribuido | Citus (día 5) | Globally Distributed Database (día 5) |

---

## 8. Enfoque profesional DBA

- **Particionar con un propósito** (ciclo de vida, poda, mantenimiento, contención), no por defecto.
- **Elegir la clave** según consultas, ciclo de vida, distribución y estabilidad; documentar la decisión.
- **Garantizar la poda** (predicados directos, tipos correctos) y verificarla en los planes.
- **Dimensionar el número de particiones** y automatizar su creación y retención.
- **Gestionar índices** (locales/globales, unicidad) y operaciones en línea.
- **Aplicar el ciclo de vida** de los datos (compresión, solo lectura, archivo, borrado).
- **Pensar en coubicación y reparto** desde el diseño local cuando se prevea el sharding.

---

## 9. Consideraciones técnicas

- **Las claves únicas en PostgreSQL** deben incluir la clave de partición.
- **Las funciones sobre la clave** impiden la poda.
- **Muchas particiones** aumentan la planificación y los bloqueos.
- **Los índices globales de Oracle** requieren mantenimiento en las operaciones de partición.
- **El hash mod N** obliga a mover casi todos los datos al cambiar N.
- **Las claves monótonas** generan puntos calientes en reparto por rangos.
- **Oracle Partitioning** y la compresión avanzada requieren licencia.

---

## 10. Resumen conceptual

- El **particionamiento** divide los datos por una **clave**; **horizontal** (filas) o **vertical** (columnas); **local** (una base de datos) o **distribuido** (entre nodos).
- Métodos: **rango**, **intervalo**, **lista** (automática), **hash**, **compuesto**, **referencia**.
- Beneficios: **ciclo de vida**, **poda** (estática/dinámica), mantenimiento por partición, uniones por partición, menos contención.
- **Índices**: locales (PostgreSQL, Oracle) y globales (Oracle); unicidad y clave de partición.
- **Distribuido**: reparto por rango, hash, hashing consistente/particiones fijas, directorio o geográfico; **puntos calientes** y **reequilibrado**.
- Base del **sharding**: clave bien elegida, coubicación, poda y número de particiones adecuado.

---

## 11. Referencias y documentación

- [PostgreSQL — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL — ALTER TABLE (ATTACH/DETACH PARTITION)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [pg_partman](https://github.com/pgpartman/pg_partman)
- [Oracle Database VLDB and Partitioning Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 23ai — VLDB and Partitioning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/vldbg/)
- Karger, D. et al. *Consistent Hashing and Random Trees* (STOC 1997)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulo 6 (particionamiento)
