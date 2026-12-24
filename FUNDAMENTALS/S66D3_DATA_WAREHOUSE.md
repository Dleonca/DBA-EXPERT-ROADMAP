# Semana 66 · Día 3 — Arquitectura avanzada y sistemas distribuidos: Data Warehouse

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Data Warehouse: arquitecturas (Inmon, Kimball, Data Vault, lakehouse), capas, integración (ETL/ELT, CDC), cargas, calidad de datos y operación del DW por el DBA
> **Tecnologías:** PostgreSQL 15–18 (`COPY`, particionado, `MERGE`, replicación lógica, Citus), Oracle Database 19c/23ai (carga directa, tablas externas, `EXCHANGE PARTITION`, compresión, Autonomous Data Warehouse), herramientas de integración (Debezium, GoldenGate, AWS DMS, Airflow, dbt). Funciones y licencias varían por producto y versión.

---

## 1. Introducción

### 1.1 Definición

Un **Data Warehouse** (DW, almacén de datos) es un repositorio de datos **integrados** procedentes de múltiples sistemas de origen, **orientado a temas** (ventas, clientes, finanzas), **histórico** (conserva la evolución en el tiempo) y **no volátil** (los datos se cargan y se consultan, no se modifican como en un OLTP), diseñado para dar soporte al **análisis** y la **toma de decisiones**. La definición clásica de Bill Inmon resume esas cuatro propiedades: *subject-oriented, integrated, time-variant, non-volatile*.

### 1.2 Propósito

- **Integrar** datos de sistemas heterogéneos (ERP, CRM, comercio electrónico, ficheros, APIs) con definiciones comunes.
- **Conservar la historia** que los sistemas operacionales no guardan (o sobrescriben).
- **Separar** la analítica de los sistemas transaccionales (día 1).
- Proporcionar una **"única versión de la verdad"** para informes, cuadros de mando, análisis y modelos.
- Aplicar **calidad**, **gobierno** y **seguridad** a los datos analíticos.

### 1.3 Importancia y contexto

El día 2 trató las técnicas analíticas del motor; hoy se trata la **arquitectura** que alimenta y organiza los datos analíticos. Para el DBA, el DW es un sistema con requisitos muy distintos del OLTP: cargas masivas, volúmenes grandes, consultas pesadas, historia larga, backups y recuperación de otro tipo. Los Data Marts (día 4) y el modelado dimensional (día 5) completan el diseño.

---

## 2. Fundamentos y conceptos

### 2.1 Enfoques de arquitectura

| Enfoque | Idea central | Estructura |
|---|---|---|
| **Inmon (Corporate Information Factory)** | DW corporativo **normalizado** (3FN) como núcleo integrado; Data Marts dimensionales derivados | Fuentes → staging → **EDW normalizado** → Data Marts |
| **Kimball (bus dimensional)** | El DW es el conjunto de **Data Marts dimensionales** integrados mediante **dimensiones conformadas** | Fuentes → staging → **modelos en estrella** conformados (bus matrix) |
| **Data Vault 2.0** | Capa de integración modelada con **hubs** (claves de negocio), **links** (relaciones) y **satellites** (atributos con historia); auditable, adaptable a cambios de fuentes | Fuentes → staging → **Raw/Business Vault** → Data Marts dimensionales |
| **Lakehouse** | Almacenamiento de objetos con formatos de tabla abiertos (Parquet + Iceberg/Delta/Hudi) y motores de consulta; capas por madurez (bronce, plata, oro) | Ingesta → bronce (crudo) → plata (limpio/integrado) → oro (modelos de consumo) |

En la práctica, las arquitecturas modernas combinan: zona de datos crudos (lago o staging), capa integrada (3FN o Data Vault) y capa de presentación dimensional (Kimball).

### 2.2 Capas de un DW

| Capa | Contenido | Características |
|---|---|---|
| **Fuentes** | Sistemas operacionales, ficheros, APIs, eventos | Fuera del DW |
| **Staging / aterrizaje** | Copias de los datos de origen tal como llegan | Temporal o histórica (zona cruda); sin transformaciones |
| **Integración** | Datos limpios, integrados, con claves comunes y historia | Normalizada o Data Vault |
| **Presentación** | Modelos dimensionales (hechos y dimensiones), agregados | Optimizada para consulta (día 5) |
| **Capa semántica** | Definiciones de métricas y relaciones para las herramientas de BI | Herramientas de BI, modelos semánticos, *metrics layer* |
| **Consumo** | Informes, cuadros de mando, análisis, ciencia de datos, exportaciones | Usuarios y aplicaciones |

### 2.3 ETL frente a ELT

| Enfoque | Flujo | Uso |
|---|---|---|
| **ETL** (*Extract, Transform, Load*) | Extraer → transformar en un motor externo (herramienta ETL) → cargar el resultado | Herramientas clásicas (Informatica, ODI, SSIS), transformaciones complejas fuera de la base de datos |
| **ELT** (*Extract, Load, Transform*) | Extraer → cargar en bruto en el DW → transformar con SQL dentro del DW | DW modernos con gran capacidad de cómputo; herramientas como **dbt** (transformaciones SQL versionadas y probadas) |

### 2.4 Mecanismos de extracción

| Mecanismo | Descripción | Impacto en el origen |
|---|---|---|
| **Extracción completa** | Copia total periódica | Alto; solo para tablas pequeñas |
| **Incremental por marca de tiempo** | Filas con `fecha_modificacion > última carga` | Bajo, pero no detecta borrados y depende de que la marca sea fiable |
| **CDC basado en logs** | Lectura del WAL/redo: replicación lógica / Debezium (PostgreSQL), GoldenGate / LogMiner / Debezium (Oracle), AWS DMS | Mínimo; captura inserciones, actualizaciones y borrados en orden |
| **Disparadores** | Tablas de cambios alimentadas por disparadores | Añade carga a cada transacción |
| **Eventos de la aplicación / outbox** (día 1) | Los sistemas publican eventos | Diseño de la aplicación |

El **CDC basado en logs** es la opción preferida para alimentar el DW desde sistemas OLTP críticos.

---

## 3. Arquitectura

### 3.1 Arquitectura de referencia

```text
 FUENTES                       INGESTA                     DW / PLATAFORMA ANALÍTICA                    CONSUMO
 ERP (Oracle)  ──CDC (GoldenGate/Debezium)──┐
 Tienda (PostgreSQL) ──CDC (replicación lógica/Debezium)──┤
 CRM (SaaS) ──API (lotes)──┤               ▼
 Ficheros ──SFTP/objetos──┤   Zona de aterrizaje (staging / lago: crudo, histórico, inmutable)
                           │               ▼  transformación (SQL/dbt, orquestada con Airflow)
                           │   Capa de integración (3FN / Data Vault): claves de negocio, historia
                           │               ▼
                           │   Capa de presentación: modelos en estrella, agregados, Data Marts  ──► BI, informes
                           │               ▼                                                       ──► análisis ad hoc
                           │   Capa semántica / métricas                                        ──► ciencia de datos
 Transversal: orquestación, calidad de datos, metadatos y linaje, seguridad, observabilidad, backups
```

### 3.2 Tipos de carga

| Tipo | Descripción | Técnica en el DW |
|---|---|---|
| **Carga inicial** | Historia completa | Carga masiva (sin índices, en paralelo, sin registro cuando sea seguro) |
| **Incremental por lotes** | Cambios desde la última carga (diaria, horaria) | Tablas de staging + `MERGE` hacia dimensiones y hechos |
| **Micro-lotes / casi en tiempo real** | Cada pocos minutos o continuo desde CDC | Aplicación continua de cambios a staging + transformaciones frecuentes |
| **Recarga de particiones** | Reconstruir un periodo (correcciones) | Construir la partición aparte e **intercambiarla** |

### 3.3 Plataformas para el DW

| Plataforma | Características |
|---|---|
| **Oracle Database / Exadata** | Funciones DW maduras (Partitioning, PX, compresión, MV con reescritura, In-Memory); Exadata con descarga al almacenamiento |
| **Oracle Autonomous Data Warehouse** | Autogestionado, columnar (HCC), escalado; carga desde almacenamiento de objetos |
| **PostgreSQL** | Adecuado para DW pequeños y medianos; Citus para escalar horizontalmente; extensiones columnares |
| **DW en la nube** | Redshift, BigQuery, Snowflake, Microsoft Fabric/Synapse: columnares, MPP, separación de cómputo y almacenamiento |
| **Lakehouse** | Iceberg/Delta + Spark/Trino/Databricks; muy grandes volúmenes y datos semiestructurados |

### 3.4 Calidad de datos y gobierno

| Aspecto | Prácticas |
|---|---|
| **Calidad** | Pruebas en las transformaciones (unicidad, no nulos, integridad referencial, rangos, recuentos frente al origen) con dbt tests, Great Expectations o SQL; cuarentena de registros inválidos |
| **Metadatos y linaje** | De dónde viene cada dato y qué transformaciones sufrió (catálogos de datos, OpenLineage) |
| **Definiciones de negocio** | Glosario de métricas ("cliente activo", "ventas netas") |
| **Seguridad** | Clasificación de datos, enmascaramiento, RLS/VPD, acceso por roles (día 4) |
| **Retención y privacidad** | Plazos de conservación, derecho de supresión (RGPD) en datos históricos |

---

## 4. Funcionamiento interno

### 4.1 Carga masiva eficiente

| Técnica | PostgreSQL | Oracle |
|---|---|---|
| Carga masiva | **`COPY`** (cliente: `\copy`), carga en paralelo por particiones | **Carga directa**: `INSERT /*+ APPEND */`, SQL*Loader *direct path*, **tablas externas** (`ORACLE_LOADER`, `ORACLE_DATAPUMP`, `ORACLE_BIGDATA` para objetos/Parquet en versiones recientes) |
| Reducir registro | Tablas `UNLOGGED` para staging (no sobreviven a caídas ni se replican) | `NOLOGGING` (incompatible con `FORCE LOGGING`, obligatorio con Data Guard) |
| Índices | Crear después de cargar o en particiones nuevas antes de adjuntarlas | Índices locales; reconstrucción por partición; `UNUSABLE` + `REBUILD` |
| Intercambio | Cargar en una tabla y **`ATTACH PARTITION`** (con `CHECK` previo para evitar el escaneo de validación) | **`ALTER TABLE ... EXCHANGE PARTITION`** (instantáneo, metadatos) |
| Paralelismo | Varias sesiones `COPY` | DML paralelo (`ENABLE PARALLEL DML`), PX en `INSERT ... SELECT` |
| Estadísticas | `ANALYZE` de la partición cargada | Estadísticas incrementales en tablas particionadas (`INCREMENTAL = TRUE`) |

### 4.2 `MERGE` para cargas incrementales

- `MERGE` (Oracle desde hace años; PostgreSQL desde la 15) combina inserciones y actualizaciones de una tabla de staging en la tabla de destino en una sola sentencia.
- Para dimensiones con historia (tipo 2, día 5) se combinan `MERGE`/`UPDATE` (cerrar la versión vigente) e `INSERT` (nueva versión).
- En PostgreSQL, `INSERT ... ON CONFLICT` es la alternativa para "upsert" simple.

### 4.3 Orquestación

- Los procesos de carga se organizan como **grafos de dependencias** (DAG): extraer A y B, transformar C cuando A y B terminan, actualizar agregados, ejecutar pruebas de calidad, publicar.
- Herramientas: **Apache Airflow**, Dagster, Prefect, orquestadores cloud; planificadores de bases de datos para tareas internas (`DBMS_SCHEDULER`, `pg_cron`, S53D5).
- Requisitos: idempotencia (reintentar un paso no duplica datos), reanudación, registro de ejecuciones, alertas y SLAs de disponibilidad de datos ("los datos de ayer están listos a las 07:00").

### 4.4 Backups y recuperación de un DW

| Aspecto | Consideración |
|---|---|
| Volumen | Muy grande: backups incrementales, compresión, particiones antiguas en **tablespaces de solo lectura** (Oracle: se respaldan una vez) |
| Cargas sin registro | `NOLOGGING`/`UNLOGGED` invalidan la recuperación de esos datos desde el WAL/redo: hacer backup tras la carga o poder recargar desde el origen |
| Recuperación alternativa | Muchos datos del DW pueden **reconstruirse** desde la zona de aterrizaje histórica o las fuentes: el RPO/RTO del DW se define también por la capacidad de recarga |
| Zona cruda inmutable | Conservar los datos de origen tal como llegaron permite reprocesar ante errores de transformación |
| DR | Réplica/standby (si el volumen y el presupuesto lo justifican) o reconstrucción planificada |

---

## 5. Conceptos técnicos importantes

### 5.1 Historia: cómo conserva el DW la evolución

| Técnica | Uso |
|---|---|
| **Dimensiones de cambio lento (SCD)** | Historia de atributos de dimensiones (día 5) |
| **Hechos con marca temporal** | Cada hecho con su fecha |
| **Instantáneas periódicas** | Estado de una magnitud en cada periodo (saldos, existencias) |
| **Tablas de historia en la capa de integración** | Versiones con validez (`valido_desde`, `valido_hasta`) o satélites de Data Vault |
| **Zona cruda append-only** | Todas las versiones recibidas de las fuentes |

### 5.2 Rendimiento del DW: puntos clave para el DBA

- Particionado por fecha en hechos y en tablas de staging/integración grandes.
- Compresión (básica o avanzada) de particiones históricas.
- Estadísticas tras cada carga (incrementales en Oracle).
- Gestión de cargas concurrentes (cargas, transformaciones, consultas): ventanas, Resource Manager, colas de consultas, separación de cómputo.
- Espacio temporal y de undo/WAL dimensionado para transformaciones grandes.
- Supervisión de la duración de cada paso de carga (tendencias, S60).

### 5.3 CDC desde el OLTP sin perjudicarlo

| Riesgo | Mitigación |
|---|---|
| Slots lógicos que retienen WAL si el consumidor se detiene (PostgreSQL) | `max_slot_wal_keep_size`, alertas de WAL retenido (S60D4, S61D5) |
| Retención de redo/archivados para LogMiner/GoldenGate (Oracle) | Retención suficiente y supervisada |
| Carga adicional en el primario | CDC desde réplicas cuando el motor lo permite (slots lógicos en standbys en PostgreSQL 16+), capturas ligeras |
| Cambios de esquema en el origen | Coordinar DDL con el equipo del DW; herramientas que gestionan la evolución del esquema |
| Datos personales en el flujo | Filtrar columnas en la publicación (PostgreSQL 15+: listas de columnas), enmascarar |

### 5.4 Errores frecuentes en proyectos de DW

| Error | Consecuencia |
|---|---|
| Consultas analíticas directamente contra el OLTP de producción | Degradación del servicio transaccional |
| Sin capa de datos crudos | Imposible reprocesar tras errores |
| Transformaciones sin pruebas ni versionado | Resultados erróneos difíciles de detectar |
| Métricas definidas de forma distinta en cada informe | Pérdida de confianza en los datos |
| Ignorar la historia (sobrescribir atributos) | Análisis históricos incorrectos |
| Cargas no idempotentes | Duplicados al reintentar |
| `NOLOGGING` sin plan de backup | Datos irrecuperables tras un fallo del soporte |

---

## 6. Ejemplos ilustrativos

### 6.1 CDC de PostgreSQL hacia la zona de aterrizaje (publicación con filtro de columnas)

```sql
-- Origen OLTP (PostgreSQL 15+): publicar solo las columnas necesarias para el DW
CREATE PUBLICATION pub_dw
  FOR TABLE ventas.pedidos (id, cliente_id, fecha, estado, total, actualizado),
            ventas.lineas_pedido (id, pedido_id, producto_id, unidades, importe),
            ventas.clientes (id, segmento, provincia, fecha_alta);     -- sin nombre, email ni teléfono
```

```text
Debezium (conector PostgreSQL, plugin pgoutput, publicación pub_dw)
  → tópicos Kafka por tabla (inserciones, actualizaciones, borrados con LSN y marca de tiempo)
  → sink hacia la zona de aterrizaje (tablas append-only en el DW o archivos Parquet en el lago)
```

**Qué representa:** extracción de cambios por CDC con impacto mínimo en el OLTP y sin datos personales innecesarios (minimización, RGPD); la zona de aterrizaje conserva todos los cambios en orden para reprocesar. Supervisar el slot de replicación del conector (WAL retenido).

### 6.2 Carga de una partición diaria e intercambio (PostgreSQL)

```sql
-- 1. Tabla de carga con la misma estructura, cargada aparte
CREATE TABLE dw.hechos_ventas_20261215 (LIKE dw.hechos_ventas INCLUDING DEFAULTS);
COPY dw.hechos_ventas_20261215 FROM '/datos/carga/ventas_20261215.csv' WITH (FORMAT csv, HEADER true);

-- 2. Restricción que coincide con los límites de la partición (evita el escaneo de validación al adjuntar)
ALTER TABLE dw.hechos_ventas_20261215
  ADD CONSTRAINT chk_fecha CHECK (fecha >= DATE '2026-12-15' AND fecha < DATE '2026-12-16');
CREATE INDEX ON dw.hechos_ventas_20261215 (producto_id);
ANALYZE dw.hechos_ventas_20261215;

-- 3. Adjuntar como partición (operación rápida)
ALTER TABLE dw.hechos_ventas ATTACH PARTITION dw.hechos_ventas_20261215
  FOR VALUES FROM ('2026-12-15') TO ('2026-12-16');
```

**Qué representa:** la carga y la indexación se hacen sobre una tabla independiente (sin afectar a las consultas sobre la tabla de hechos), y la publicación de los datos del día es un cambio de metadatos casi instantáneo; para recargar un día, se construye otra tabla y se sustituye la partición. `COPY` desde un archivo del servidor requiere privilegios (`pg_read_server_files`); desde el cliente se usa `\copy`.

### 6.3 Carga directa con tabla externa e intercambio de partición (Oracle)

```sql
CREATE TABLE ext_ventas_20261215 (
  fecha DATE, tienda_id NUMBER, producto_id NUMBER, cliente_id NUMBER, unidades NUMBER, importe NUMBER(12,2))
ORGANIZATION EXTERNAL (
  TYPE ORACLE_LOADER DEFAULT DIRECTORY dir_cargas
  ACCESS PARAMETERS (RECORDS DELIMITED BY NEWLINE SKIP 1 FIELDS CSV WITH EMBEDDED
                     (fecha CHAR(10) DATE_FORMAT DATE MASK "YYYY-MM-DD", tienda_id, producto_id, cliente_id, unidades, importe))
  LOCATION ('ventas_20261215.csv'))
REJECT LIMIT 100;

CREATE TABLE stg_ventas_20261215 COMPRESS FOR QUERY LOW NOLOGGING      -- HCC requiere Exadata/almacenamiento de Oracle
  AS SELECT * FROM ext_ventas_20261215;                                 -- en otros entornos: COMPRESS (básica)

CREATE BITMAP INDEX stg_v_prod_bix ON stg_ventas_20261215 (producto_id) NOLOGGING;

ALTER TABLE hechos_ventas EXCHANGE PARTITION p_20261215 WITH TABLE stg_ventas_20261215
  INCLUDING INDEXES WITHOUT VALIDATION;

EXEC DBMS_STATS.GATHER_TABLE_STATS(USER, 'HECHOS_VENTAS', partname => 'P_20261215', granularity => 'PARTITION');
```

**Qué representa:** lectura directa del archivo como tabla externa, creación de la tabla de staging comprimida sin generar redo (si la base de datos no está en `FORCE LOGGING`), índices locales equivalentes, e intercambio con la partición del día (metadatos). `NOLOGGING` obliga a respaldar tras la carga o a poder recargar desde el origen. Partitioning y algunos tipos de compresión requieren licencia; HCC solo está disponible en Exadata, almacenamiento de Oracle y Autonomous.

### 6.4 Transformación incremental con `MERGE` (PostgreSQL 15+ / Oracle)

```sql
MERGE INTO dw.pedidos_integrados d
USING (
  SELECT id, cliente_id, fecha, estado, total, actualizado
  FROM   staging.pedidos_cambios
  WHERE  lote_id = 20261215
) s
ON (d.pedido_id = s.id)
WHEN MATCHED AND s.actualizado > d.actualizado THEN
  UPDATE SET estado = s.estado, total = s.total, actualizado = s.actualizado
WHEN NOT MATCHED THEN
  INSERT (pedido_id, cliente_id, fecha, estado, total, actualizado)
  VALUES (s.id, s.cliente_id, s.fecha, s.estado, s.total, s.actualizado);
```

**Qué representa:** aplicación idempotente de un lote de cambios a la capa de integración (reintentar el lote no duplica ni retrocede datos gracias a la condición sobre `actualizado`). La sintaxis mostrada es la de PostgreSQL; en Oracle la condición adicional se escribe como cláusula `WHERE` de la actualización (`WHEN MATCHED THEN UPDATE SET ... WHERE s.actualizado > d.actualizado`), la condición `ON` va entre paréntesis y sus columnas no pueden actualizarse.

### 6.5 Modelo dbt con prueba de calidad (ELT)

```sql
-- models/presentacion/fct_ventas_diarias.sql
{{ config(materialized='incremental', unique_key=['fecha', 'producto_id', 'tienda_id']) }}
SELECT fecha, producto_id, tienda_id, SUM(unidades) AS unidades, SUM(importe) AS importe
FROM   {{ ref('int_lineas_pedido') }}
{% if is_incremental() %}
WHERE  fecha >= (SELECT max(fecha) - INTERVAL '3 days' FROM {{ this }})
{% endif %}
GROUP  BY 1, 2, 3
```

```yaml
# models/presentacion/fct_ventas_diarias.yml
models:
  - name: fct_ventas_diarias
    columns:
      - name: importe
        tests: [not_null]
      - name: producto_id
        tests:
          - relationships: { to: ref('dim_producto'), field: producto_id }
```

**Qué representa:** transformaciones SQL versionadas en Git (S55), con cargas incrementales (reprocesando los últimos 3 días para absorber llegadas tardías) y pruebas de calidad automáticas (no nulos, integridad referencial con la dimensión) que fallan el proceso antes de publicar datos erróneos. La sintaxis de intervalos depende del motor.

---

## 7. Data Warehouse en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Tamaño adecuado | Pequeño/mediano (escala con Citus) | Pequeño a muy grande (Exadata, ADW) |
| Carga masiva | `COPY`, `UNLOGGED` para staging | Carga directa, tablas externas, `NOLOGGING`, SQL*Loader |
| Publicación de particiones | `ATTACH/DETACH PARTITION` | `EXCHANGE PARTITION` |
| CDC del origen | Replicación lógica, Debezium | GoldenGate, LogMiner, Debezium, DMS |
| `MERGE` | Desde 15 | Sí |
| Compresión/columnar | Extensiones | Avanzada, HCC, In-Memory |
| Estadísticas de particiones | `ANALYZE` por partición | Estadísticas incrementales |
| Servicio gestionado analítico | Integraciones con DW cloud | **Autonomous Data Warehouse** |

---

## 8. Enfoque profesional DBA

- **Elegir la arquitectura** (Inmon, Kimball, Data Vault, lakehouse o combinación) según el contexto y documentar las capas.
- **Extraer con CDC** sin perjudicar el OLTP (slots/retención vigilados, columnas mínimas).
- **Conservar una zona cruda inmutable** para reprocesar.
- **Cargar de forma masiva y segura** (paralelismo, intercambio/adjunción de particiones, registro mínimo con plan de backup).
- **Transformar con idempotencia**, versionado y pruebas de calidad (ELT/dbt).
- **Orquestar** con dependencias, reintentos, SLAs y alertas.
- **Diseñar backups y DR** del DW según su volumen y la posibilidad de recarga.
- **Gobernar**: metadatos, linaje, definiciones de métricas, seguridad y privacidad.

---

## 9. Consideraciones técnicas

- **`NOLOGGING`/`UNLOGGED`** comprometen la recuperación y la replicación de esos datos.
- **La extracción por marca de tiempo** no detecta borrados.
- **Los slots y la retención de redo** para CDC pueden afectar al origen.
- **Las cargas no idempotentes** generan duplicados al reintentar.
- **La historia** debe diseñarse desde el principio (SCD, instantáneas).
- **Las funciones** de carga y compresión de Oracle dependen de licencias y plataforma.
- **Los datos personales** en el DW están sujetos a las mismas obligaciones que en el origen.

---

## 10. Resumen conceptual

- Un **Data Warehouse** es un repositorio **integrado**, **orientado a temas**, **histórico** y **no volátil** para el análisis.
- Arquitecturas: **Inmon** (EDW normalizado), **Kimball** (bus dimensional con dimensiones conformadas), **Data Vault** (hubs, links, satellites), **lakehouse** (bronce/plata/oro).
- **Capas**: fuentes → **staging/zona cruda** → **integración** → **presentación** (dimensional) → semántica → consumo.
- **Integración**: **ETL/ELT**, extracción completa, incremental o **CDC basado en logs** (preferido).
- **Carga**: masiva y paralela, **intercambio/adjunción de particiones**, `MERGE` idempotente, estadísticas tras cada carga.
- **Operación**: orquestación, calidad de datos, metadatos y linaje, backups/DR adaptados (recarga), seguridad y privacidad.

---

## 11. Referencias y documentación

- [Oracle Database Data Warehousing Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/)
- [Oracle Database Utilities — External Tables y SQL*Loader](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Autonomous Data Warehouse](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/index.html)
- [PostgreSQL — COPY](https://www.postgresql.org/docs/current/sql-copy.html)
- [PostgreSQL — MERGE](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL — Table Partitioning (ATTACH PARTITION)](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Debezium — Documentación](https://debezium.io/documentation/)
- [dbt — Documentación](https://docs.getdbt.com/)
- Inmon, W. H. *Building the Data Warehouse* (Wiley); Kimball, R. y Ross, M. *The Data Warehouse Toolkit* (Wiley); Linstedt, D. y Olschimke, M. *Building a Scalable Data Warehouse with Data Vault 2.0* (Morgan Kaufmann)
