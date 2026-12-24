# Semana 69 · Día 4 — Arquitectura avanzada y sistemas distribuidos: Foreign Data Wrappers (FDW)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Foreign Data Wrappers de PostgreSQL (estándar SQL/MED): componentes, `postgres_fdw` en profundidad (delegación de operaciones, estimaciones, lotes, ejecución asíncrona, transacciones, conexiones), otros wrappers (`oracle_fdw`, `mysql_fdw`, `tds_fdw`, `file_fdw`), seguridad y rendimiento; comparación con los *database links* y los Database Gateways de Oracle
> **Tecnologías:** PostgreSQL 14–18 (`batch_size`, `async_capable`, `keep_connections` y `TRUNCATE` de tablas externas desde 14; `parallel_commit` desde 15; `parallel_abort` desde 16; `use_scram_passthrough` desde 18), `oracle_fdw` 2.x, Oracle Database 19c/23ai (database links, Heterogeneous Services, Database Gateways, `DBMS_HS_PASSTHROUGH`).

---

## 1. Introducción

### 1.1 Definición

Un **Foreign Data Wrapper (FDW)** es un componente de PostgreSQL que permite **consultar (y en muchos casos modificar) datos que residen fuera de la base de datos** —otra instancia PostgreSQL, Oracle, MySQL, SQL Server, archivos, servicios— como si fueran tablas locales, mediante **tablas externas** (*foreign tables*). Implementa la parte de gestión de datos externos del estándar **SQL/MED** (*Management of External Data*).

### 1.2 Propósito

| Uso | Ejemplo |
|---|---|
| **Federación de consultas** | Unir datos de la base de datos de pedidos con los de facturación en otra instancia |
| **Migraciones** | Leer directamente de Oracle o MySQL para cargar en PostgreSQL (S64) |
| **Integración ligera** | Consultar una tabla de referencia de otro sistema sin replicarla |
| **Archivado** | Particiones antiguas en otro servidor, accesibles desde la tabla particionada |
| **Sharding básico** | Particiones como tablas externas en varios servidores (S67D5) |
| **Acceso a archivos** | CSV o logs del servidor como tablas (`file_fdw`, día 5) |

### 1.3 Importancia y contexto

Los FDW aparecieron en las migraciones (S64) y en el sharding (S67D5). Hoy se estudia su funcionamiento: qué se ejecuta en el servidor remoto y qué en el local, cómo se estiman los costes, qué garantías transaccionales ofrecen y cómo se aseguran. Son una herramienta potente que, mal utilizada, genera consultas extremadamente lentas o dependencias frágiles entre sistemas. El día 5 amplía a otras formas de acceder a **datos externos** (archivos, almacenamiento de objetos, lagos de datos).

---

## 2. Fundamentos y conceptos

### 2.1 Objetos de SQL/MED en PostgreSQL

```text
 FOREIGN DATA WRAPPER  (el "controlador": postgres_fdw, oracle_fdw...; lo crea CREATE EXTENSION)
   └── SERVER          (un destino concreto: host, puerto, base de datos; opciones del wrapper)
         ├── USER MAPPING  (correspondencia usuario local → credenciales remotas)
         └── FOREIGN TABLE (tabla local cuyo contenido está en el servidor remoto; columnas y opciones)
```

| Objeto | Sentencia | Contenido |
|---|---|---|
| Wrapper | `CREATE EXTENSION postgres_fdw` (crea el FDW) | Funciones *handler* (ejecución) y *validator* (opciones) |
| Servidor | `CREATE SERVER ... FOREIGN DATA WRAPPER ... OPTIONS (...)` | Conexión y opciones por defecto |
| Mapeo de usuario | `CREATE USER MAPPING FOR rol SERVER s OPTIONS (user, password)` | Credenciales remotas por rol local (o `PUBLIC`) |
| Tabla externa | `CREATE FOREIGN TABLE ... SERVER s OPTIONS (schema_name, table_name)` | Definición local de columnas |
| Importación | `IMPORT FOREIGN SCHEMA remoto [LIMIT TO (...)] FROM SERVER s INTO local` | Crea tablas externas a partir del catálogo remoto |

### 2.2 FDW disponibles

| Wrapper | Origen | Lectura | Escritura | Delegación |
|---|---|---|---|---|
| `postgres_fdw` | Núcleo (contrib) | Sí | Sí | Amplia (filtros, uniones, agregados, orden, `LIMIT`) |
| `file_fdw` | Núcleo (contrib) | Sí | No | — |
| `oracle_fdw` | Comunidad | Sí | Sí | Filtros, uniones simples, `ORDER BY`, `LIMIT` (según versión) |
| `mysql_fdw` | Comunidad (EDB) | Sí | Sí | Filtros, uniones, agregados (según versión) |
| `tds_fdw` | Comunidad | Sí | Limitada | Filtros (opcional) |
| `mongo_fdw`, `redis_fdw`, `parquet_fdw`, etc. | Comunidad | Variable | Variable | Variable |
| `dblink` (no es un FDW) | Núcleo (contrib) | Consultas SQL arbitrarias al remoto | Sí | Todo lo que se envíe en el texto SQL |

### 2.3 Delegación (*pushdown*)

La clave del rendimiento: **cuánto trabajo se envía al servidor remoto** en lugar de traer filas y procesarlas localmente.

| Operación | Sin delegación | Con delegación |
|---|---|---|
| Filtro `WHERE` | Trae toda la tabla y filtra en local | El remoto devuelve solo las filas que cumplen |
| Unión entre dos tablas del mismo servidor | Trae ambas y las une en local | Una sola consulta remota con el `JOIN` |
| Agregación `GROUP BY` | Trae todas las filas | El remoto devuelve los grupos |
| `ORDER BY ... LIMIT` | Trae todo y ordena | El remoto ordena y limita |

`postgres_fdw` solo delega expresiones que considera **seguras**: operadores y funciones integrados (o de extensiones declaradas en la opción `extensions` del servidor), colaciones compatibles y tipos conocidos. Una función definida por el usuario en el `WHERE` impide delegar ese filtro.

---

## 3. Arquitectura

### 3.1 Flujo de una consulta sobre una tabla externa

```text
 Consulta local → planificador
   → llama al FDW: GetForeignRelSize / GetForeignPaths (estimaciones: locales o consultando al remoto con EXPLAIN)
   → GetForeignUpperPaths / GetForeignJoinPaths (¿se pueden delegar uniones y agregados?)
   → plan con nodo "Foreign Scan" que contiene la consulta SQL remota (Remote SQL)
 Ejecución → abre (o reutiliza) conexión remota con las credenciales del USER MAPPING
   → inicia transacción remota → DECLARE CURSOR / FETCH en lotes (fetch_size) → devuelve filas al ejecutor local
 Commit local → commit remoto (sin 2PC)
```

### 3.2 Opciones principales de `postgres_fdw`

| Opción (servidor o tabla) | Efecto |
|---|---|
| `host`, `port`, `dbname`, opciones de libpq (`sslmode`, `sslrootcert`…) | Conexión |
| `use_remote_estimate` | Consultar al remoto (`EXPLAIN`) para estimar costes: mejores planes, más latencia de planificación |
| `fdw_startup_cost`, `fdw_tuple_cost` | Coste asignado a la conexión y a cada fila transferida (influyen en la delegación) |
| `fetch_size` (por defecto 100) | Filas por `FETCH`: aumentar para lecturas masivas |
| `batch_size` (PG 14+) | Filas por `INSERT` remoto en lotes |
| `async_capable` (PG 14+) | Ejecución asíncrona de exploraciones externas bajo un `Append` (consultas en paralelo a varios servidores, por ejemplo particiones remotas) |
| `extensions` | Extensiones instaladas en ambos lados cuyas funciones pueden delegarse |
| `updatable`, `truncatable` | Permitir modificaciones y `TRUNCATE` |
| `keep_connections` (PG 14+) | Mantener la conexión remota abierta entre transacciones (por defecto sí) |
| `parallel_commit` (PG 15+), `parallel_abort` (PG 16+) | Confirmar/abortar en paralelo en varios servidores remotos |
| `analyze_sampling` (PG 16+) | Muestreo remoto para `ANALYZE` de tablas externas |

### 3.3 Semántica transaccional

| Aspecto | Comportamiento de `postgres_fdw` |
|---|---|
| Transacción remota | Se abre con la primera operación en ese servidor dentro de la transacción local |
| Aislamiento remoto | `REPEATABLE READ` si la local es `READ COMMITTED` o `REPEATABLE READ`; `SERIALIZABLE` si la local lo es (consistencia dentro de la transacción) |
| Commit | Se confirma cada transacción remota y después la local: **no es atómico** (no usa 2PC); un fallo entre commits puede dejar estados inconsistentes |
| Varios servidores | Cada uno con su transacción; sin garantía de atomicidad global |
| Visibilidad | La instantánea remota es independiente de la local |

Para atomicidad entre servidores habría que usar 2PC explícito (`PREPARE TRANSACTION`, S67D1) o diseñar con sagas/idempotencia.

### 3.4 Oracle: database links y gateways (comparación)

| Mecanismo Oracle | Equivalente aproximado en PostgreSQL |
|---|---|
| **Database link** (`CREATE DATABASE LINK ... CONNECT TO ... USING`) y `tabla@enlace` | Servidor + mapeo de usuario + tabla externa de `postgres_fdw` |
| Optimización distribuida (consultas remotas, `DRIVING_SITE` hint) | Delegación de `postgres_fdw` |
| Transacciones distribuidas con **2PC automático** entre bases de datos Oracle (S67D1) | No (commit no atómico) |
| **Heterogeneous Services / Database Gateways** (ODBC genérico, gateways para SQL Server, DB2…) | `oracle_fdw`, `mysql_fdw`, `tds_fdw` (en la dirección contraria) |
| `DBMS_HS_PASSTHROUGH` | `dblink` (SQL arbitrario al remoto) |
| Enlaces públicos y privados, credenciales en el diccionario | Mapeos para `PUBLIC` o por rol |

En Oracle, los database links son también una conocida superficie de riesgo de seguridad (enlaces públicos con credenciales privilegiadas): en ambos motores se aplican los mismos principios de mínimo privilegio.

---

## 4. Funcionamiento interno

### 4.1 Estimaciones y planes

- Sin `use_remote_estimate`, el planificador estima con las **estadísticas locales** de la tabla externa (obtenidas con `ANALYZE` sobre la tabla externa, que muestrea el remoto) o con valores por defecto si nunca se analizó: planes muy malos (por ejemplo, traer millones de filas para un *nested loop*).
- Con `use_remote_estimate = true`, el FDW ejecuta `EXPLAIN` en el remoto para cada ruta candidata: estimaciones realistas a costa de viajes extra en la planificación.
- **`ANALYZE` de tablas externas** no lo hace autovacuum: debe programarse.

### 4.2 Uniones locales con tablas remotas

| Situación | Resultado típico |
|---|---|
| Unión de dos tablas externas del **mismo servidor** con condiciones delegables | Delegada: una sola consulta remota |
| Unión de tabla **local** con tabla **remota** | Se trae la parte remota (filtrada si es posible) y se une en local; con `nested loop` parametrizado, **una consulta remota por fila local** (costoso con latencia, día 3) |
| Unión de tablas de **servidores distintos** | Se traen ambas y se unen en local |

Diagnóstico con `EXPLAIN (VERBOSE)`: muestra el **Remote SQL** de cada `Foreign Scan`.

### 4.3 Modificaciones

| Operación | Mecanismo |
|---|---|
| `INSERT` | Una sentencia por fila o en lotes (`batch_size`) |
| `UPDATE`/`DELETE` | **Directa** (una sentencia remota si la condición es delegable: *direct modify*) o fila a fila (recupera filas con `ctid` remoto y actualiza cada una) |
| `TRUNCATE` (PG 14+) | Si la tabla es `truncatable` |
| `COPY` a tabla externa | Usa la ruta de inserción (en lotes si `batch_size`) |

### 4.4 Conexiones

- Cada sesión local mantiene **una conexión por combinación servidor + mapeo de usuario** usada (reutilizada entre transacciones si `keep_connections`).
- Muchas sesiones locales × varios servidores remotos → muchas conexiones en los remotos: usar poolers en el remoto (PgBouncer) y limitar.
- Funciones: `postgres_fdw_get_connections()`, `postgres_fdw_disconnect()`, `postgres_fdw_disconnect_all()` (PG 14+).

### 4.5 Seguridad

| Aspecto | Práctica |
|---|---|
| Credenciales | Se guardan en `pg_user_mapping` (las opciones solo las ven superusuarios y el propietario del mapeo); preferir certificados, `.pgpass` del servidor o, en PG 18, *SCRAM pass-through* (`use_scram_passthrough`) para no almacenar contraseñas |
| `password_required` | Por defecto, los no superusuarios deben autenticarse con contraseña en el remoto (evita usar la identidad del servidor local, por ejemplo con `trust` o peer) |
| Mínimo privilegio | Usuario remoto con permisos solo sobre las tablas necesarias (preferiblemente de solo lectura) |
| Quién puede crear servidores y mapeos | `USAGE` sobre el FDW solo para roles de administración |
| Cifrado | `sslmode=verify-full` en las opciones del servidor |
| Auditoría | Las consultas llegan al remoto con el usuario del mapeo: identificar el origen con `application_name` |

---

## 5. Conceptos técnicos importantes

### 5.1 Cuándo usar FDW

| Adecuado | Inadecuado |
|---|---|
| Consultas ocasionales a otro sistema | Uniones frecuentes y masivas entre sistemas (OLTP crítico) |
| Migraciones y cargas puntuales | Dependencia en tiempo real para transacciones críticas (el remoto caído rompe la consulta local) |
| Tablas de referencia pequeñas | Necesidad de atomicidad entre sistemas |
| Archivado accesible ocasionalmente | Sustituir la replicación o el CDC (S64D3, S66D3) para datos muy consultados |
| Prototipos de integración | Analítica pesada sobre varios sistemas (mejor DW, S66) |

### 5.2 Alternativas

| Necesidad | Alternativa |
|---|---|
| Datos remotos consultados constantemente | Replicación lógica o CDC hacia una copia local |
| Copia periódica | Vista materializada sobre tabla externa con `REFRESH` programado |
| Integración entre servicios | API/eventos (no acceso directo a la base de datos de otro equipo) |
| Analítica entre sistemas | DW/lago de datos (día 5) |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Tablas externas sin `ANALYZE` ni `use_remote_estimate` | Planes desastrosos |
| Funciones no delegables en filtros | Se trae toda la tabla remota |
| Unión local × remota con *nested loop* | Miles de consultas remotas |
| `fetch_size` por defecto en extracciones masivas | Muchos viajes de red |
| Mapeo `PUBLIC` con usuario remoto privilegiado | Cualquier rol local accede con esos privilegios |
| Suponer atomicidad en escrituras a varios servidores | Inconsistencias tras fallos |
| Colaciones o tipos distintos entre servidores | Resultados distintos según dónde se evalúe el filtro |
| Dependencias ocultas entre bases de datos | Caídas en cascada; migraciones complicadas |

### 5.4 Supervisión

- Consultas con `Foreign Scan` en `pg_stat_statements` y su tiempo.
- Conexiones entrantes en el remoto por `application_name`.
- Esperas `Extension`/`IPC` o de red en `pg_stat_activity` del servidor local.
- Inventario de servidores, mapeos y tablas externas (`pg_foreign_server`, `pg_user_mappings`, `pg_foreign_table`).

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración completa de `postgres_fdw`

```sql
CREATE EXTENSION IF NOT EXISTS postgres_fdw;

CREATE SERVER facturacion
  FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'pg-fact.erp.example.com', port '5432', dbname 'facturacion',
           sslmode 'verify-full', sslrootcert '/etc/pki/ca-bd.crt',
           application_name 'erp_fdw', fetch_size '1000', use_remote_estimate 'true',
           extensions 'pg_trgm');

CREATE USER MAPPING FOR rol_informes SERVER facturacion
  OPTIONS (user 'lector_erp', password '********');      -- usuario remoto de solo lectura

CREATE SCHEMA IF NOT EXISTS ext_fact;
IMPORT FOREIGN SCHEMA public LIMIT TO (facturas, lineas_factura)
  FROM SERVER facturacion INTO ext_fact;

GRANT USAGE ON SCHEMA ext_fact TO rol_informes;
GRANT SELECT ON ALL TABLES IN SCHEMA ext_fact TO rol_informes;

ANALYZE ext_fact.facturas;
```

**Qué representa:** el ciclo completo: wrapper, servidor con TLS y opciones de rendimiento, mapeo solo para el rol que lo necesita con un usuario remoto de lectura, importación selectiva del esquema y estadísticas locales. La contraseña se muestra enmascarada; en producción se prefieren certificados o SCRAM pass-through (PG 18).

### 6.2 Verificar la delegación con `EXPLAIN VERBOSE`

```sql
EXPLAIN (VERBOSE, COSTS OFF)
SELECT f.cliente_id, count(*), sum(l.importe)
FROM   ext_fact.facturas f JOIN ext_fact.lineas_factura l ON l.factura_id = f.factura_id
WHERE  f.fecha >= DATE '2026-12-01'
GROUP  BY f.cliente_id;
```

```text
 Foreign Scan
   Output: f.cliente_id, (count(*)), (sum(l.importe))
   Relations: Aggregate on ((ext_fact.facturas f) INNER JOIN (ext_fact.lineas_factura l))
   Remote SQL: SELECT r1.cliente_id, count(*), sum(r2.importe) FROM (public.facturas r1 INNER JOIN
               public.lineas_factura r2 ON (((r1.factura_id = r2.factura_id)))) WHERE ((r1.fecha >= '2026-12-01'::date))
               GROUP BY 1
```

**Qué representa:** el caso ideal: unión, filtro y agregación se ejecutan en el servidor de facturación y solo viajan los grupos resultantes. Si en el `WHERE` apareciera una función propia no delegable, el plan mostraría un `Filter` local y un `Remote SQL` sin esa condición.

### 6.3 Particiones remotas con ejecución asíncrona (PostgreSQL 14+)

```sql
CREATE TABLE ventas (fecha date NOT NULL, tienda int, importe numeric) PARTITION BY RANGE (fecha);

CREATE TABLE ventas_2026 PARTITION OF ventas FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');   -- local

CREATE SERVER archivo_2024 FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'pg-archivo-a', dbname 'archivo', async_capable 'true');
CREATE SERVER archivo_2025 FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'pg-archivo-b', dbname 'archivo', async_capable 'true');
-- (mapeos de usuario omitidos)

CREATE FOREIGN TABLE ventas_2024 PARTITION OF ventas FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')
  SERVER archivo_2024 OPTIONS (table_name 'ventas_2024');
CREATE FOREIGN TABLE ventas_2025 PARTITION OF ventas FOR VALUES FROM ('2025-01-01') TO ('2026-01-01')
  SERVER archivo_2025 OPTIONS (table_name 'ventas_2025');

SELECT tienda, sum(importe) FROM ventas WHERE fecha >= '2024-06-01' GROUP BY tienda;
-- Append con "Async Foreign Scan" sobre ambos servidores en paralelo; poda de particiones local
```

**Qué representa:** años antiguos archivados en otros servidores pero accesibles desde la misma tabla particionada; la poda evita consultar los servidores de archivo si no hace falta y `async_capable` consulta varios servidores en paralelo. Las particiones externas no admiten todas las operaciones de las locales (por ejemplo, índices o restricciones únicas globales).

### 6.4 Extracción desde Oracle con `oracle_fdw`

```sql
CREATE EXTENSION oracle_fdw;
CREATE SERVER ora_erp FOREIGN DATA WRAPPER oracle_fdw
  OPTIONS (dbserver '//ora-scan.erp.example.com:1521/ERPPDB', prefetch '500');
CREATE USER MAPPING FOR migrador SERVER ora_erp OPTIONS (user 'MIG_LECTOR', password '********');

CREATE SCHEMA ora;
IMPORT FOREIGN SCHEMA "VENTAS" LIMIT TO (clientes, pedidos) FROM SERVER ora_erp INTO ora;

-- Carga en PostgreSQL con filtro delegado a Oracle
INSERT INTO public.pedidos (pedido_id, cliente_id, fecha, total)
SELECT pedido_id, cliente_id, fecha, total FROM ora.pedidos WHERE fecha >= DATE '2026-01-01';
```

**Qué representa:** el uso clásico en migraciones (S64): PostgreSQL lee de Oracle a través del cliente de Oracle (Instant Client) que `oracle_fdw` necesita en el servidor; el filtro se envía a Oracle. En `IMPORT FOREIGN SCHEMA`, el esquema de Oracle se cita en mayúsculas, pero las tablas de `LIMIT TO` se escriben como quedarán en PostgreSQL (por defecto, en minúsculas). Las opciones exactas dependen de la versión de `oracle_fdw`.

### 6.5 Database link en Oracle (comparación)

```sql
CREATE DATABASE LINK fact_link
  CONNECT TO lector_erp IDENTIFIED BY "********"
  USING '//ora-fact.erp.example.com:1521/FACTPDB';

SELECT /*+ DRIVING_SITE(f) */ c.nombre, SUM(f.total)
FROM   clientes c JOIN facturas@fact_link f ON f.cliente_id = c.cliente_id
WHERE  f.fecha >= DATE '2026-12-01'
GROUP  BY c.nombre;
```

**Qué representa:** el mecanismo equivalente en Oracle; el *hint* `DRIVING_SITE` pide ejecutar la consulta en el sitio remoto (enviando allí la tabla local más pequeña) cuando la remota es mucho mayor. A diferencia de `postgres_fdw`, las escrituras en varias bases de datos Oracle a través de enlaces usan 2PC automáticamente.

---

## 7. Acceso a datos remotos en PostgreSQL y Oracle

| Aspecto | PostgreSQL (FDW) | Oracle (DB links / gateways) |
|---|---|---|
| Estándar | SQL/MED | Propio |
| Objetos | Wrapper, servidor, mapeo de usuario, tabla externa | Database link (+ sinónimos/vistas) |
| Fuentes heterogéneas | Wrappers de la comunidad (Oracle, MySQL, SQL Server, archivos…) | Database Gateways / Heterogeneous Services (ODBC) |
| Delegación | Filtros, uniones, agregados, orden, `LIMIT` (postgres_fdw) | Optimizador distribuido, `DRIVING_SITE` |
| Atomicidad entre bases de datos | No (commit no atómico) | **2PC automático** |
| SQL arbitrario al remoto | `dblink` | `DBMS_HS_PASSTHROUGH` (gateways); llamadas a procedimientos remotos (`paquete.procedimiento@enlace`) |
| Paralelismo entre remotos | `async_capable` (14+) | Consultas paralelas distribuidas limitadas |

---

## 8. Enfoque profesional DBA

- **Usar FDW para lo que sirven**: integración puntual, migraciones, archivado, referencia; no como sustituto de la replicación ni del DW.
- **Verificar la delegación** con `EXPLAIN (VERBOSE)` y reescribir consultas para que el trabajo se haga en el remoto.
- **Proporcionar estadísticas** (`ANALYZE` programado o `use_remote_estimate`).
- **Ajustar** `fetch_size`, `batch_size` y `async_capable` según la carga.
- **Asegurar** credenciales (sin contraseñas cuando sea posible), TLS, mínimo privilegio y mapeos por rol.
- **Controlar conexiones** remotas y dependencias entre sistemas (inventario de servidores externos).
- **No asumir atomicidad** en escrituras a varios servidores.

---

## 9. Consideraciones técnicas

- **El commit con `postgres_fdw`** no es atómico entre servidores.
- **Las tablas externas** no se analizan automáticamente.
- **Solo se delegan** expresiones consideradas seguras (integradas o de extensiones declaradas).
- **Las uniones locales × remotas** pueden generar una consulta remota por fila.
- **Cada sesión** abre conexiones a cada servidor remoto usado.
- **Muchas opciones** dependen de la versión de PostgreSQL y del wrapper.

---

## 10. Resumen conceptual

- Los **FDW** (SQL/MED) presentan datos externos como **tablas externas**: wrapper → servidor → mapeo de usuario → tabla externa (`IMPORT FOREIGN SCHEMA`).
- **`postgres_fdw`** delega filtros, uniones, agregados, orden y `LIMIT`; opciones `use_remote_estimate`, `fetch_size`, `batch_size`, `async_capable`, `parallel_commit`.
- **Transacciones**: remota en `REPEATABLE READ`/`SERIALIZABLE`, commit **no atómico** entre servidores.
- Otros wrappers: `oracle_fdw`, `mysql_fdw`, `tds_fdw`, `file_fdw`; `dblink` para SQL arbitrario.
- **Seguridad** (credenciales, `password_required`, SCRAM pass-through, TLS, mínimo privilegio) y **rendimiento** (estadísticas, delegación, latencia).
- Oracle ofrece **database links** (con 2PC) y **Database Gateways** para fuentes heterogéneas.

---

## 11. Referencias y documentación

- [PostgreSQL — Foreign Data](https://www.postgresql.org/docs/current/ddl-foreign-data.html)
- [PostgreSQL — postgres_fdw](https://www.postgresql.org/docs/current/postgres-fdw.html)
- [PostgreSQL — Writing a Foreign Data Wrapper](https://www.postgresql.org/docs/current/fdwhandler.html)
- [PostgreSQL — IMPORT FOREIGN SCHEMA](https://www.postgresql.org/docs/current/sql-importforeignschema.html)
- [oracle_fdw (GitHub)](https://github.com/laurenz/oracle_fdw)
- [Oracle Database Administrator's Guide 19c — Distributed Database Management (database links)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database Heterogeneous Connectivity User's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/heter/)
