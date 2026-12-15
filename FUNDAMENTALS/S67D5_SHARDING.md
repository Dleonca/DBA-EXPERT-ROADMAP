# Semana 67 · Día 5 — Arquitectura avanzada y sistemas distribuidos: Sharding

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Sharding: distribución horizontal de datos entre servidores, elección de la clave, estrategias, coubicación, consultas y transacciones entre shards, reequilibrado, operación, y sus implementaciones en PostgreSQL (Citus, sharding en la aplicación) y Oracle (Globally Distributed Database)
> **Tecnologías:** Citus 12/13 (extensión de PostgreSQL, código abierto; también como servicio gestionado en Azure), sharding en la aplicación con PostgreSQL, Oracle Globally Distributed Database (antes Oracle Sharding) 19c/23ai (replicación Raft en 23ai), bases de datos SQL distribuidas como referencia. Funciones, licencias y sintaxis dependen de la versión.

---

## 1. Introducción

### 1.1 Definición

El **sharding** es el particionamiento horizontal de los datos **entre varios servidores de bases de datos** independientes (los **shards**), de modo que cada shard almacena un subconjunto de las filas y procesa la carga asociada. Una **clave de sharding** determina en qué shard está cada fila. El conjunto se presenta a las aplicaciones como una base de datos lógica, ya sea mediante una capa de **enrutamiento** (coordinador, proxy, controlador) o mediante lógica en la propia aplicación.

### 1.2 Propósito

- **Escalar las escrituras** y el volumen de datos más allá de un único servidor.
- **Escalar el procesamiento** (consultas paralelas en todos los shards).
- **Aislar fallos**: la caída de un shard afecta solo a una parte de los datos/clientes.
- **Ubicar los datos geográficamente** (residencia de datos, latencia local).
- **Aislar inquilinos** grandes en aplicaciones multitenant (SaaS).

### 1.3 Importancia y contexto

El día 4 trató el particionamiento local y las estrategias de reparto entre nodos; el sharding las aplica a bases de datos completas. Es la opción de escalado más potente y también la más **compleja**: cambia el modelo de transacciones, las consultas, los backups, las migraciones de esquema y la operación diaria. Esta lección cierra la semana y prepara el día 6 del calendario ("Arquitectura distribuida").

---

## 2. Fundamentos y conceptos

### 2.1 Elementos de una arquitectura con sharding

| Elemento | Función |
|---|---|
| **Shard** | Servidor (o clúster con réplicas) que almacena una parte de los datos |
| **Clave de sharding** | Columna(s) que determina(n) el shard de cada fila (por ejemplo, `cliente_id`, `tenant_id`) |
| **Función de distribución** | Hash, rango, lista/geográfica o directorio (día 4) |
| **Enrutador / coordinador** | Dirige cada consulta al shard o shards adecuados y combina resultados |
| **Catálogo / metadatos** | Correspondencia entre claves (o particiones lógicas) y shards |
| **Tablas distribuidas** | Repartidas por la clave de sharding |
| **Tablas de referencia / duplicadas** | Pequeñas y compartidas (países, monedas, catálogos), replicadas en todos los shards para uniones locales |
| **Réplicas de cada shard** | Alta disponibilidad por shard (cada shard es un clúster HA) |

### 2.2 Elección de la clave de sharding

Es la decisión más importante y la más difícil de cambiar:

| Criterio | Pregunta |
|---|---|
| **Localidad de las consultas** | ¿La mayoría de las consultas y transacciones afectan a una sola clave (un cliente, un inquilino)? |
| **Coubicación** | ¿Las tablas relacionadas pueden compartir la clave (pedidos, líneas, pagos por `cliente_id`)? |
| **Distribución** | ¿Hay suficientes valores distintos y bien repartidos? ¿Hay valores gigantes (*skew*)? |
| **Estabilidad** | ¿El valor cambia? (mover filas entre shards es muy costoso) |
| **Crecimiento** | ¿Seguirá repartiendo bien dentro de años? |
| **Requisitos geográficos** | ¿Debe determinar la región? |

| Buena clave | Mala clave |
|---|---|
| `tenant_id` en SaaS multitenant | Fecha de creación (punto caliente en el shard "actual") |
| `cliente_id` en comercio electrónico | País (pocos valores, muy desequilibrados) |
| `dispositivo_id` en IoT | Un booleano o un estado |

### 2.3 Estrategias de sharding

| Estrategia | Descripción | Uso |
|---|---|---|
| **Por hash** (con muchas particiones lógicas) | Reparto uniforme; reequilibrado moviendo particiones | Por defecto en Citus y en el sharding gestionado por el sistema de Oracle |
| **Por rango** | Intervalos de la clave en cada shard | Datos con consultas por rango sobre la clave |
| **Por lista / geográfico** | Valores concretos (regiones) en shards concretos | Residencia de datos, latencia por región |
| **Por directorio** | Tabla de búsqueda clave → shard | Mover clientes concretos (inquilinos grandes a shards dedicados) |
| **Por esquema / inquilino** | Cada inquilino en su esquema, esquemas repartidos | Multitenant con aislamiento (sharding basado en esquemas de Citus 12+) |
| **Compuesta** | Lista/geográfica en un nivel + hash en otro | Regiones con varios shards cada una |

### 2.4 Tipos de consultas en un sistema con sharding

| Tipo | Descripción | Coste |
|---|---|---|
| **De un solo shard** (*router*) | Filtra por la clave de sharding | Como una base de datos normal: el caso ideal |
| **Multishard paralela** (*scatter-gather*) | Sin filtro por la clave: se ejecuta en todos los shards y se combinan resultados | Mayor latencia y carga; útil para analítica |
| **Uniones coubicadas** | Tablas distribuidas por la misma clave unidas por ella | Locales en cada shard (eficientes) |
| **Uniones con tablas de referencia** | Tabla pequeña replicada en todos los shards | Locales |
| **Uniones no coubicadas** | Tablas distribuidas por claves distintas | Requieren mover datos entre nodos (*repartition*): costosas |

---

## 3. Arquitectura

### 3.1 Citus (PostgreSQL)

```text
 Aplicaciones ──► Coordinador (PostgreSQL + extensión Citus: metadatos, planificador distribuido)
                     │  consulta con cliente_id = 42 → enrutada a un shard
                     │  consulta sin clave → en paralelo a todos los workers + combinación
                     ▼
     Worker 1 (PostgreSQL)      Worker 2               Worker 3
     pedidos_102008             pedidos_102009         pedidos_102010     ← shards (tablas normales)
     lineas_102040              lineas_102041          lineas_102042      ← coubicadas con pedidos
     paises (referencia)        paises (referencia)    paises (referencia)
 Cada nodo (coordinador y workers) con su propia HA (Patroni, servicio gestionado)
```

| Concepto Citus | Descripción |
|---|---|
| `create_distributed_table('tabla', 'columna')` | Distribuye una tabla por hash de la columna en un número de shards (32 por defecto, configurable) |
| `colocate_with` / grupos de coubicación | Tablas distribuidas por la misma clave y tipo se coubican: uniones y claves ajenas locales |
| `create_reference_table('tabla')` | Replica la tabla en todos los nodos |
| Sharding basado en esquemas (Citus 12+) | Cada esquema (inquilino) se asigna a un nodo; útil para multitenant y microservicios |
| Transacciones | Locales a un shard (rápidas) o distribuidas con 2PC interno |
| Reequilibrado | `citus_rebalance_start()`: mueve shards en línea (replicación lógica) al añadir nodos |
| Consultas paralelas | Ejecución distribuida de agregaciones (analítica en tiempo real) |
| Disponibilidad | HA de cada nodo con réplicas en streaming (Patroni) o servicio gestionado (Azure Cosmos DB for PostgreSQL / *elastic clusters* de Azure Flexible Server) |

### 3.2 Oracle Globally Distributed Database (Oracle Sharding)

```text
 Aplicaciones (controladores con clave de sharding: UCP/JDBC/OCI) ──► Shard directors (GSM, enrutamiento)
                                                         │                        │
                                                         ▼                        ▼
                                         Catálogo de shards (metadatos, coordinador de consultas multishard)
                                                         │
                ┌────────────────────────────────────────┼──────────────────────────────────┐
                ▼                                        ▼                                  ▼
        Shard 1 (base de datos Oracle)          Shard 2                               Shard 3
        tablas fragmentadas (chunks)            chunks                                chunks
        tablas duplicadas                       tablas duplicadas                     tablas duplicadas
        réplicas: Data Guard / Raft (23ai)
```

| Concepto | Descripción |
|---|---|
| **Tabla fragmentada** (`CREATE SHARDED TABLE`) | Particionada por la clave de sharding y repartida en *chunks* entre shards |
| **Familia de tablas** | Tablas relacionadas (padre–hijo) fragmentadas por la misma clave y coubicadas |
| **Tabla duplicada** (`CREATE DUPLICATED TABLE`) | Copia en todos los shards (tablas de referencia), mantenida mediante vistas materializadas |
| **Métodos** | Gestionado por el sistema (hash consistente), definido por el usuario (rango/lista), compuesto, y sharding de directorio en versiones recientes |
| **Shard directors** (GSM) | Enrutan las conexiones al shard correcto según la clave proporcionada por el controlador |
| **Consultas multishard** | Mediante el coordinador (catálogo) |
| **Replicación** | Data Guard (o GoldenGate en versiones anteriores) por shard; **Raft** en 23ai (replicación con consenso entre shards) |
| **Herramienta** | `GDSCTL` para desplegar y gestionar |
| Licencia | Requiere Enterprise Edition y condiciones específicas de licenciamiento para sharding: verificar |

### 3.3 Sharding en la aplicación

| Aspecto | Descripción |
|---|---|
| Funcionamiento | La aplicación (o una biblioteca/proxy) calcula el shard a partir de la clave y se conecta a la base de datos correspondiente |
| Ventajas | Control total; bases de datos PostgreSQL/Oracle estándar; sin dependencias especiales |
| Inconvenientes | Lógica de enrutamiento, consultas multishard, reequilibrado, migraciones de esquema y transacciones entre shards a cargo del equipo |
| Uso | Multitenant (un inquilino = un shard o grupo), sistemas que ya particionan por dominio |

### 3.4 Alternativas al sharding

| Alternativa | Cuándo |
|---|---|
| Escalado vertical + optimización (S66D1) | Casi siempre primero |
| Réplicas de lectura y cachés | Carga dominada por lecturas |
| Particionado funcional (dominios en bases de datos distintas) | Microservicios / dominios independientes |
| Bases de datos SQL distribuidas (CockroachDB, YugabyteDB, Spanner) | Necesidad de escalar con transacciones globales y sharding automático (aceptando latencias y diferencias) |
| DW/MPP para analítica | Si el problema de escala es analítico, no transaccional |

---

## 4. Funcionamiento interno

### 4.1 Enrutamiento de consultas

1. El enrutador obtiene la **clave de sharding** (de la consulta o del controlador/conexión).
2. Calcula el shard (hash → partición lógica → shard, según los metadatos).
3. Envía la consulta a ese shard; si no hay clave, a todos (en paralelo) y combina (agregaciones parciales, ordenación final, `LIMIT`).
4. Las transacciones de un solo shard se confirman localmente; las que afectan a varios usan **2PC** (día 1), con más latencia.

### 4.2 Reequilibrado y movimiento de shards

| Operación | Mecanismo típico |
|---|---|
| Añadir nodos | Mover particiones lógicas (shards de Citus, *chunks* de Oracle) a los nodos nuevos |
| Mover un shard en línea | Copia inicial + replicación lógica de cambios + breve bloqueo para el corte (Citus); movimiento de chunks con RMAN/transport y actualización del catálogo (Oracle) |
| Dividir particiones lógicas grandes | Separar un rango o un inquilino grande en un shard propio |
| Inquilino gigante (*whale*) | Aislarlo en un nodo dedicado (Citus `isolate_tenant_to_new_shard`, directorio) |

El reequilibrado consume recursos: se programa, se limita y se supervisa.

### 4.3 Unicidad, secuencias e integridad

| Problema | Solución |
|---|---|
| Claves únicas globales | Incluir la clave de sharding en las claves únicas (Citus lo exige para tablas distribuidas); identificadores globales (UUID v7, secuencias con rangos por shard, Snowflake IDs) |
| Claves ajenas | Solo entre tablas coubicadas o hacia tablas de referencia |
| Secuencias | Rangos distintos por shard o generadores globales; huecos inevitables |
| Restricciones entre shards | Validación en la aplicación o mediante procesos |

### 4.4 Operación de un sistema con sharding

| Área | Particularidad |
|---|---|
| **Migraciones de esquema** | Deben aplicarse a todos los shards (Citus propaga la DDL desde el coordinador; Oracle desde el catálogo); en sharding en la aplicación, herramientas que apliquen las migraciones a todos y controlen fallos parciales |
| **Backups** | Por shard; la **consistencia entre shards** en una restauración requiere un punto común (Citus: puntos de restauración distribuidos `citus_create_restore_point`; Oracle: backups coordinados) |
| **Monitorización** | Por shard y agregada; detección de desequilibrios (tamaño, carga, latencia) |
| **HA** | Cada shard con réplicas y failover; el coordinador/catálogo también es crítico |
| **Actualizaciones** | Coordinadas entre todos los nodos (versiones de la extensión y del motor) |
| **Pruebas** | Fallos de un shard, del coordinador, particiones de red, reequilibrado bajo carga |

---

## 5. Conceptos técnicos importantes

### 5.1 Costes y riesgos del sharding

| Coste/riesgo | Descripción |
|---|---|
| Complejidad de la aplicación | Clave de sharding presente en las consultas; transacciones acotadas a un shard |
| Consultas multishard | Latencia y carga; algunas no son eficientes (uniones no coubicadas) |
| Transacciones distribuidas | 2PC: latencia y transacciones en duda |
| Operación | Más servidores, más backups, más complejidad de monitorización y actualizaciones |
| Cambio de clave | Prácticamente una migración completa |
| Desequilibrios | Inquilinos o claves calientes |
| Coste | Infraestructura y, en Oracle, licencias |

### 5.2 Diseño para sharding

| Principio | Aplicación |
|---|---|
| **Modelo centrado en la clave** | Todas las tablas grandes con la clave de sharding (desnormalizar `tenant_id` en tablas hijas) |
| **Coubicación** | Tablas relacionadas distribuidas por la misma clave |
| **Tablas de referencia** | Catálogos pequeños replicados |
| **Transacciones de un solo shard** | Diseñar los casos de uso para que la mayoría afecte a una sola clave |
| **Identificadores globales** | Sin depender de secuencias locales |
| **Analítica separada** | Consultas multishard pesadas en un DW alimentado por CDC (S66D3) o con las capacidades paralelas del sistema, sin perjudicar el OLTP |

### 5.3 Señales de que se necesita sharding

- El primario está en el límite de CPU/E/S/memoria **tras** optimizar y escalar verticalmente.
- El volumen de datos hace inmanejables los backups, las restauraciones y el mantenimiento en un solo servidor.
- La carga de escritura no cabe en un nodo y no se puede separar por dominios.
- Requisitos de residencia de datos por región con una única aplicación.

Si ninguna se cumple, el sharding probablemente añade más complejidad que valor.

### 5.4 Sharding y multitenant

| Modelo | Aislamiento | Densidad | Encaje con sharding |
|---|---|---|---|
| Base de datos por inquilino | Máximo | Baja | Shard = conjunto de bases de datos |
| Esquema por inquilino | Alto | Media | Sharding basado en esquemas (Citus) |
| Tablas compartidas con `tenant_id` | Lógico (RLS, S66D4) | Máxima | Sharding por `tenant_id` (hash o directorio) |

---

## 6. Ejemplos ilustrativos

### 6.1 Distribución de tablas con Citus

```sql
-- En el coordinador
CREATE EXTENSION IF NOT EXISTS citus;
SELECT citus_add_node('worker1.example.com', 5432);
SELECT citus_add_node('worker2.example.com', 5432);
SELECT citus_add_node('worker3.example.com', 5432);

CREATE TABLE clientes (cliente_id bigint PRIMARY KEY, nombre text, pais char(2));
CREATE TABLE pedidos  (cliente_id bigint, pedido_id bigint, fecha date, total numeric(12,2),
                       PRIMARY KEY (cliente_id, pedido_id));
CREATE TABLE lineas   (cliente_id bigint, pedido_id bigint, linea int, producto_id int, importe numeric(12,2),
                       PRIMARY KEY (cliente_id, pedido_id, linea));
CREATE TABLE paises   (codigo char(2) PRIMARY KEY, nombre text);

SELECT create_distributed_table('clientes', 'cliente_id');
SELECT create_distributed_table('pedidos',  'cliente_id', colocate_with => 'clientes');
SELECT create_distributed_table('lineas',   'cliente_id', colocate_with => 'clientes');
SELECT create_reference_table('paises');

ALTER TABLE pedidos ADD FOREIGN KEY (cliente_id) REFERENCES clientes (cliente_id);
ALTER TABLE lineas  ADD FOREIGN KEY (cliente_id, pedido_id) REFERENCES pedidos (cliente_id, pedido_id);
```

**Qué representa:** las tablas del dominio "cliente" se distribuyen por `cliente_id` y se **coubican** (un cliente, sus pedidos y sus líneas en el mismo shard), con claves ajenas locales; la tabla de países se replica en todos los nodos. Observar que `cliente_id` forma parte de todas las claves primarias (requisito de unicidad en tablas distribuidas).

### 6.2 Consultas de un solo shard frente a multishard (Citus)

```sql
-- Enrutada a un único shard (incluye la clave de sharding): latencia de una base de datos normal
SELECT p.pedido_id, p.total, sum(l.importe)
FROM   pedidos p JOIN lineas l USING (cliente_id, pedido_id)
WHERE  p.cliente_id = 42
GROUP  BY p.pedido_id, p.total;

-- Multishard en paralelo (sin clave): agregación distribuida en todos los workers
SELECT c.pais, count(*), sum(p.total)
FROM   pedidos p JOIN clientes c USING (cliente_id)
WHERE  p.fecha >= DATE '2026-12-01'
GROUP  BY c.pais;

EXPLAIN SELECT * FROM pedidos WHERE cliente_id = 42;   -- "Task Count: 1" (router)
```

**Qué representa:** la diferencia fundamental de rendimiento: las consultas con la clave de sharding van a un único nodo; las demás se reparten en paralelo (útiles para analítica, costosas si son frecuentes en OLTP). Las uniones son locales en ambos casos gracias a la coubicación.

### 6.3 Reequilibrado al añadir un nodo y aislamiento de un inquilino grande

```sql
SELECT citus_add_node('worker4.example.com', 5432);
SELECT citus_rebalance_start();                     -- mueve shards en segundo plano (en línea)
SELECT * FROM citus_rebalance_status();

-- Un cliente muy grande en un shard propio, que después puede moverse a un nodo dedicado
SELECT isolate_tenant_to_new_shard('clientes', 1001, cascade_option => 'CASCADE');
```

**Qué representa:** el escalado horizontal en la práctica: añadir capacidad y reequilibrar sin parada, y tratar el desequilibrio de un inquilino "ballena". Las funciones y opciones dependen de la versión de Citus.

### 6.4 Oracle Globally Distributed Database: tablas fragmentadas y duplicadas

```sql
-- En el catálogo de shards (DDL que se propaga a todos los shards)
CREATE TABLESPACE SET ts_clientes;

CREATE SHARDED TABLE clientes (
  cliente_id  NUMBER NOT NULL,
  nombre      VARCHAR2(100),
  pais        CHAR(2),
  CONSTRAINT clientes_pk PRIMARY KEY (cliente_id))
PARTITION BY CONSISTENT HASH (cliente_id) PARTITIONS AUTO
TABLESPACE SET ts_clientes;

CREATE SHARDED TABLE pedidos (
  cliente_id  NUMBER NOT NULL,
  pedido_id   NUMBER NOT NULL,
  fecha       DATE,
  total       NUMBER(12,2),
  CONSTRAINT pedidos_pk PRIMARY KEY (cliente_id, pedido_id),
  CONSTRAINT pedidos_fk FOREIGN KEY (cliente_id) REFERENCES clientes (cliente_id))
PARTITION BY REFERENCE (pedidos_fk);                 -- misma familia: coubicado con su cliente

CREATE DUPLICATED TABLE paises (codigo CHAR(2) PRIMARY KEY, nombre VARCHAR2(60));
```

```text
-- Conexión de la aplicación con la clave de sharding (por ejemplo, JDBC/UCP):
--   el controlador obtiene el shard del director y se conecta directamente al shard de cliente_id = 42.
-- Consultas sin clave: a través del catálogo (coordinador de consultas multishard).
```

**Qué representa:** el equivalente en Oracle: tabla raíz fragmentada por hash consistente, tabla hija coubicada por referencia (familia de tablas) y tabla de referencia duplicada en todos los shards; las aplicaciones proporcionan la clave en la conexión para un enrutamiento directo. El despliegue (catálogo, directores, shards, replicación) se gestiona con `GDSCTL`; la sintaxis y los métodos disponibles dependen de la versión.

### 6.5 Sharding en la aplicación por inquilino (directorio)

```python
import psycopg_pool

# Directorio: inquilino → shard (en una base de datos de metadatos, con caché local)
DIRECTORIO = {"acme": "shard-01", "globex": "shard-02", "initech": "shard-01"}
POOLS = {
    "shard-01": psycopg_pool.ConnectionPool("host=pg-shard-01 dbname=saas", open=True),
    "shard-02": psycopg_pool.ConnectionPool("host=pg-shard-02 dbname=saas", open=True),
}

def conexion_inquilino(tenant: str):
    return POOLS[DIRECTORIO[tenant]].connection()

with conexion_inquilino("acme") as conn:
    conn.execute("SELECT * FROM facturas WHERE tenant_id = %s AND estado = 'PENDIENTE'", ("acme",))
```

**Qué representa:** el modelo más sencillo de sharding: cada inquilino vive en un shard según un directorio, lo que permite mover inquilinos concretos (actualizando el directorio tras copiar sus datos) y aislar los más grandes; las consultas entre inquilinos y las migraciones de esquema a todos los shards quedan a cargo del equipo.

---

## 7. Sharding en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Solución principal | **Citus** (extensión, código abierto); sharding en la aplicación; bases de datos compatibles (YugabyteDB, CockroachDB) | **Globally Distributed Database** (Oracle Sharding) |
| Enrutamiento | Coordinador (o cualquier nodo en configuraciones recientes) | Controladores con clave + **shard directors**; catálogo para multishard |
| Coubicación | Grupos de coubicación (`colocate_with`) | **Familias de tablas** (`PARTITION BY REFERENCE`) |
| Tablas de referencia | `create_reference_table` | `CREATE DUPLICATED TABLE` |
| Métodos | Hash (por fila), por esquema | Hash consistente, definido por el usuario (rango/lista), compuesto, directorio |
| Reequilibrado | `citus_rebalance_start` (en línea) | Movimiento de chunks gestionado |
| HA por shard | Réplicas en streaming / Patroni / servicio gestionado | Data Guard; **Raft** (23ai) |
| Servicio gestionado | Azure (Cosmos DB for PostgreSQL / elastic clusters) | OCI (Globally Distributed Autonomous Database) |

---

## 8. Enfoque profesional DBA

- **Agotar antes** la optimización, el escalado vertical, las réplicas y el particionado funcional.
- **Elegir la clave de sharding** con datos (patrones de consulta, distribución, crecimiento) y diseñar el modelo en torno a ella (**coubicación**, **tablas de referencia**).
- **Conseguir que la mayoría** de las transacciones y consultas OLTP afecten a **un solo shard**.
- **Planificar el reequilibrado**, los inquilinos grandes y el crecimiento.
- **Operar cada shard** con HA, backups coordinados (puntos de restauración consistentes), monitorización agregada y migraciones de esquema controladas.
- **Separar la analítica** multishard pesada cuando perjudique al OLTP.
- **Probar** fallos de shards, del coordinador/catálogo y el reequilibrado bajo carga.

---

## 9. Consideraciones técnicas

- **Cambiar la clave de sharding** equivale a una migración completa.
- **Las claves únicas** deben incluir la clave de sharding (o usar identificadores globales).
- **Las uniones no coubicadas** y las consultas sin clave son costosas.
- **Las transacciones multishard** usan 2PC (latencia, transacciones en duda).
- **Los backups** deben coordinarse para restaurar un estado consistente entre shards.
- **El coordinador/catálogo** es un componente crítico que necesita HA.
- **Las funciones** (Citus, Oracle Sharding, Raft) y las licencias dependen de la versión.

---

## 10. Resumen conceptual

- El **sharding** reparte los datos entre **servidores independientes** según una **clave de sharding**, para escalar escrituras, volumen y procesamiento, aislar fallos y ubicar datos por región.
- Elementos: **shards**, **clave**, **función de distribución** (hash, rango, lista/geográfica, directorio, esquema), **enrutador/coordinador**, **catálogo**, **tablas distribuidas** y **de referencia**, réplicas por shard.
- Consultas: **de un solo shard** (ideal), **multishard** (paralelas), **uniones coubicadas** frente a no coubicadas; transacciones locales frente a **2PC**.
- Operación: **reequilibrado**, inquilinos grandes, unicidad e identificadores globales, migraciones de esquema, **backups coordinados**, HA de cada shard y del coordinador.
- Implementaciones: **Citus** y sharding en la aplicación (PostgreSQL), **Oracle Globally Distributed Database**; alternativas: SQL distribuido, particionado funcional, escalado vertical.

---

## 11. Referencias y documentación

- [Citus — Documentación](https://docs.citusdata.com/)
- [Citus — Choosing the distribution column](https://docs.citusdata.com/en/stable/sharding/data_modeling.html)
- [Azure Cosmos DB for PostgreSQL / Elastic clusters en Azure Database for PostgreSQL](https://learn.microsoft.com/azure/cosmos-db/postgresql/introduction)
- [Oracle Globally Distributed Database Guide (23ai)](https://docs.oracle.com/en/database/oracle/oracle-database/23/shard/)
- [Oracle Sharding Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/shard/)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulo 6
- [Vitess (sharding para MySQL) — conceptos como referencia de arquitectura](https://vitess.io/docs/)
