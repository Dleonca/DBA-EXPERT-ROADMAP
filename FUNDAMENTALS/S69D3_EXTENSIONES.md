# Semana 69 · Día 3 — Arquitectura avanzada y sistemas distribuidos: Extensiones de PostgreSQL

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** El sistema de extensiones de PostgreSQL: arquitectura (archivos de control, scripts, bibliotecas compartidas, *hooks*, *background workers*), ciclo de vida (instalación, actualización, eliminación), seguridad, extensiones de confianza, gestión en servicios cloud y en actualizaciones de versión, extensiones más relevantes y comparación con los mecanismos de extensibilidad de Oracle
> **Tecnologías:** PostgreSQL 14–18 (extensiones *trusted* desde 13; `extension_control_path` en 18), módulos `contrib`, extensiones de terceros (PostGIS, pgvector, TimescaleDB, Citus, pg_partman, pg_cron, pgaudit, pg_repack, HypoPG), servicios gestionados (RDS/Aurora, Azure Flexible Server, Cloud SQL). Oracle: opciones, *Data Cartridges*/ODCI, Java en la base de datos.

---

## 1. Introducción

### 1.1 Definición

Una **extensión** de PostgreSQL es un paquete que añade funcionalidad al servidor —tipos de datos, funciones, operadores, métodos de acceso de índices, lenguajes procedimentales, wrappers de datos externos, procesos en segundo plano— y que se instala, versiona, actualiza y elimina **como una unidad** con `CREATE EXTENSION`, `ALTER EXTENSION` y `DROP EXTENSION`. La base de datos registra qué objetos pertenecen a cada extensión, lo que permite gestionarlos juntos y excluirlos de los volcados lógicos (se recrean con `CREATE EXTENSION`).

### 1.2 Propósito

- **Ampliar el motor** sin modificar su código fuente: datos geoespaciales (PostGIS), vectores (pgvector), series temporales (TimescaleDB), distribución (Citus).
- **Añadir herramientas operativas**: estadísticas de consultas (`pg_stat_statements`), auditoría (`pgaudit`), programación de trabajos (`pg_cron`), particionado (`pg_partman`), reorganización en línea (`pg_repack`).
- **Gestionar** esa funcionalidad con control de versiones y dependencias.

### 1.3 Importancia y contexto

La extensibilidad es una de las características que definen PostgreSQL y explica buena parte de su ecosistema. A lo largo del curso se han usado muchas extensiones (pg_stat_statements, pgaudit, pg_cron, pg_partman, pgcrypto, postgres_fdw, Citus, `unaccent`, `pg_trgm`…). Hoy se estudia el **mecanismo** y su **gestión profesional**: qué riesgos introduce una extensión (seguridad, estabilidad, actualizaciones, disponibilidad en la nube) y cómo gobernarlas.

---

## 2. Fundamentos y conceptos

### 2.1 Componentes de una extensión

| Componente | Ubicación típica | Contenido |
|---|---|---|
| **Archivo de control** `nombre.control` | `$(pg_config --sharedir)/extension/` | Versión por defecto, esquema, si es reubicable, dependencias (`requires`), si es *trusted*, si requiere superusuario |
| **Scripts SQL** `nombre--1.0.sql`, `nombre--1.0--1.1.sql` | Mismo directorio | Creación de objetos y scripts de actualización entre versiones |
| **Biblioteca compartida** `nombre.so` (opcional) | `$(pg_config --pkglibdir)` | Código C: funciones, tipos, métodos de acceso, *hooks* |
| **Catálogos** | `pg_extension`, `pg_depend` | Extensiones instaladas en cada base de datos y objetos que les pertenecen |

### 2.2 Disponible, instalada y cargada

| Estado | Significado | Cómo se ve |
|---|---|---|
| **Disponible** | Los archivos están en el servidor (paquete del SO instalado) | `pg_available_extensions`, `pg_available_extension_versions` |
| **Instalada** | `CREATE EXTENSION` ejecutado **en una base de datos concreta** | `pg_extension`, `\dx` |
| **Precargada** | Su biblioteca se carga al arrancar el servidor (necesario para *hooks*, memoria compartida, *workers*) | `shared_preload_libraries` (requiere reinicio) |

Las extensiones se instalan **por base de datos**: instalar `pg_trgm` en `erp` no la instala en `crm`. Instalarla en `template1` hace que la tengan las bases de datos que se creen después.

### 2.3 Tipos de extensiones según lo que aportan

| Tipo | Ejemplos |
|---|---|
| Tipos de datos y operadores | `citext`, `hstore`, `ltree`, `isn`, PostGIS (`geometry`, `geography`), pgvector (`vector`) |
| Funciones | `pgcrypto`, `uuid-ossp`, `tablefunc`, `fuzzystrmatch` |
| Métodos de acceso e índices | `bloom`, `btree_gin`, `btree_gist`, índices HNSW/IVFFlat de pgvector, RUM |
| Búsqueda de texto | `unaccent`, `pg_trgm`, `dict_xsyn` |
| Datos externos | `postgres_fdw`, `file_fdw`, `oracle_fdw`, `mysql_fdw` (día 4) |
| Observabilidad y diagnóstico | `pg_stat_statements`, `pg_buffercache`, `pgstattuple`, `pg_visibility`, `pg_walinspect` (15+), `pg_prewarm` |
| Operación | `pg_cron`, `pg_partman`, `pg_repack`, `pg_squeeze`, `amcheck` |
| Seguridad y auditoría | `pgaudit`, `sslinfo`, `passwordcheck` (módulo), `credcheck` |
| Optimización | `hypopg` (índices hipotéticos), `pg_hint_plan` |
| Plataformas completas | Citus, TimescaleDB, PostGIS |
| Lenguajes | `plpython3u`, `plperl`, `plv8` |

Algunos componentes de `contrib` son **módulos cargables** sin `CREATE EXTENSION` (por ejemplo, `auto_explain`, `passwordcheck`): se activan con `shared_preload_libraries` o `LOAD`.

### 2.4 Mecanismos de extensibilidad del servidor

| Mecanismo | Qué permite |
|---|---|
| Funciones en C (interfaz `fmgr`) | Lógica nativa invocable desde SQL |
| Tipos, operadores, clases de operadores | Nuevos tipos indexables |
| Métodos de acceso de índices y tablas (*index/table AM*) | Nuevas estructuras de índice o de almacenamiento |
| ***Hooks*** | Interceptar el planificador, el ejecutor, la autenticación, las utilidades (`ProcessUtility`), etc.: así funcionan `pg_stat_statements`, `pgaudit`, `auto_explain`, `pg_hint_plan` |
| ***Background workers*** | Procesos propios gestionados por el postmaster (`pg_cron`, `pg_partman_bgw`, TimescaleDB) |
| Memoria compartida propia | Estadísticas o estado compartidos (requiere precarga) |
| *Custom scan providers*, FDW API | Nodos de ejecución propios, acceso a datos externos |
| Lenguajes procedimentales | Nuevos lenguajes para funciones |

---

## 3. Arquitectura

### 3.1 Ciclo de vida

```text
 1. Instalar el paquete en el SO (PGDG: postgresql18-contrib, postgis36_18, pgvector_18, ...) en TODOS los nodos (primario y réplicas)
 2. (Si procede) añadir a shared_preload_libraries y reiniciar
 3. CREATE EXTENSION nombre [SCHEMA s] [VERSION v] [CASCADE];   en cada base de datos que la necesite
 4. Uso
 5. Actualizar: paquete nuevo en el SO → (reinicio si cambia la biblioteca precargada) → ALTER EXTENSION nombre UPDATE [TO v];
 6. Eliminar: DROP EXTENSION nombre [CASCADE];   (CASCADE elimina también los objetos que dependen de ella: ¡columnas incluidas!)
```

- En las réplicas físicas, los catálogos llegan por WAL, pero **los archivos binarios no**: si el paquete falta en una réplica, fallará al usar la extensión (o al promoverse).
- `ALTER EXTENSION ... UPDATE` ejecuta la cadena de scripts de actualización (`1.0--1.1`, `1.1--1.2`…) en la base de datos actual.

### 3.2 Esquemas y reubicación

| Atributo de control | Efecto |
|---|---|
| `relocatable = true` | Los objetos pueden moverse con `ALTER EXTENSION ... SET SCHEMA` |
| `schema = x` | Esquema fijo |
| `superuser = true/false` | Si su instalación requiere superusuario |
| `trusted = true` (PG 13+) | Usuarios con `CREATE` en la base de datos pueden instalarla sin ser superusuarios |
| `requires = 'a, b'` | Dependencias (`CASCADE` las instala) |

Buena práctica: instalar las extensiones en un esquema dedicado (por ejemplo, `extensiones`) incluido en el `search_path` de los roles que las usen, en lugar de mezclarlas en `public`.

### 3.3 Extensiones en servicios gestionados

| Servicio | Gestión |
|---|---|
| Amazon RDS / Aurora PostgreSQL | Lista de extensiones soportadas por versión; parámetro `shared_preload_libraries` en el grupo de parámetros; `rds_superuser` puede crearlas; `rds.allowed_extensions` para restringir |
| Azure Database for PostgreSQL Flexible Server | Lista blanca obligatoria `azure.extensions` + `shared_preload_libraries` |
| Google Cloud SQL / AlloyDB | Lista de extensiones soportadas; *flags* para precarga |
| Operadores de Kubernetes (CloudNativePG, Crunchy) | Extensiones incluidas en la imagen del contenedor; imágenes propias para extensiones adicionales |

Implicación de arquitectura: **una extensión no soportada por el proveedor puede impedir migrar a ese servicio** (S61–S62, S64). Inventariar extensiones es parte de toda evaluación de migración.

### 3.4 Extensibilidad en Oracle (comparación)

| Mecanismo Oracle | Equivalencia aproximada |
|---|---|
| **Opciones y packs** (Partitioning, Spatial and Graph, Advanced Security, Diagnostics/Tuning Packs) | Funcionalidad que en PostgreSQL aportan extensiones; en Oracle se instala con el producto y se **licencia** |
| **Data Cartridges** / ODCI (*Oracle Data Cartridge Interface*) | Tipos, operadores e **indexación extensible** definidos por el usuario (así se implementan Oracle Text y Spatial) |
| Tipos de objeto (`CREATE TYPE`) y PL/SQL | Tipos y funciones definidos por el usuario |
| Java en la base de datos (OJVM), procedimientos externos (`EXTPROC`) | Código nativo o Java invocable desde SQL |
| Paquetes suministrados (`DBMS_*`) | Gran parte de lo que en PostgreSQL son extensiones operativas (`DBMS_SCHEDULER` ≈ pg_cron, `DBMS_REDEFINITION` ≈ pg_repack) |

Oracle no tiene un sistema de paquetes de terceros comparable a las extensiones: la funcionalidad viene del fabricante y se controla mediante licencias.

---

## 4. Funcionamiento interno

### 4.1 Qué ocurre en `CREATE EXTENSION`

1. Lee el archivo de control y determina versión, esquema y dependencias.
2. Comprueba privilegios (superusuario, o *trusted* + `CREATE` en la base de datos).
3. Ejecuta el script `nombre--versión.sql` (o una cadena de scripts) en una transacción; para extensiones *trusted*, el script se ejecuta con privilegios de superusuario pero los objetos pertenecen al usuario que la instala.
4. Registra en `pg_extension` la extensión y en `pg_depend` cada objeto creado como **miembro** de la extensión.
5. Si hay funciones en C, la biblioteca se carga al primer uso (o al arrancar, si está precargada).

### 4.2 Volcados, restauraciones y actualizaciones de versión

| Operación | Comportamiento |
|---|---|
| `pg_dump` | Emite `CREATE EXTENSION`, no los objetos miembros (salvo los datos de tablas de configuración marcadas con `pg_extension_config_dump`) |
| Restauración | Requiere que la extensión esté **disponible** en el servidor destino (misma versión o compatible) |
| `pg_upgrade` (S64D2) | Comprueba que las bibliotecas existen en el nuevo clúster; las extensiones mantienen su versión de catálogo y luego se actualizan con `ALTER EXTENSION ... UPDATE` (pg_upgrade genera `update_extensions.sql` cuando procede) |
| Replicación lógica | Las extensiones deben existir en el suscriptor; tipos de extensiones deben ser compatibles |

Algunas extensiones con almacenamiento propio (PostGIS, TimescaleDB, Citus) tienen **procedimientos de actualización específicos** y matrices de compatibilidad con versiones de PostgreSQL: deben consultarse antes de cada actualización mayor.

### 4.3 Hooks y precarga

```text
 Postmaster arranca → carga shared_preload_libraries → cada biblioteca ejecuta _PG_init()
   → reserva memoria compartida (pg_stat_statements)
   → registra hooks (ExecutorStart_hook, ProcessUtility_hook...) → se encadenan con los de otras extensiones
   → registra background workers (pg_cron)
```

- El **orden** de `shared_preload_libraries` puede importar (algunas extensiones exigen ir primero, por ejemplo Citus).
- Un error en código C de una extensión puede provocar la **caída del backend y el reinicio de todos los procesos** (el postmaster reinicia ante un fallo que pueda haber corrompido la memoria compartida): las extensiones en C forman parte del "perímetro de confianza" del servidor.

### 4.4 Seguridad

| Riesgo | Medida |
|---|---|
| Código nativo con privilegios del servidor | Instalar solo extensiones de fuentes confiables (PGDG, proveedor) y revisadas |
| Ataques por `search_path` en scripts o funciones de extensiones | Versiones actualizadas (se han corregido vulnerabilidades de este tipo); esquema dedicado; no conceder `CREATE` en `public` (por defecto desde PG 15) |
| Lenguajes *untrusted* (`plpython3u`, `plperlu`) | Acceso al sistema de archivos y al SO: solo superusuarios crean funciones |
| Extensiones *trusted* instaladas por usuarios | Revisar qué extensiones están marcadas como *trusted* y quién tiene `CREATE` en la base de datos |
| Funciones peligrosas (`dblink`, `adminpack`, lectura de archivos) | Revocar `EXECUTE` a `PUBLIC` cuando proceda |
| Extensiones abandonadas | Riesgo de incompatibilidad y vulnerabilidades sin parche |

---

## 5. Conceptos técnicos importantes

### 5.1 Extensiones más relevantes para un DBA

| Extensión | Uso | Precarga |
|---|---|---|
| `pg_stat_statements` | Estadísticas de consultas (S40) | Sí |
| `auto_explain` (módulo) | Planes de consultas lentas en el log | Sí (o `LOAD`) |
| `pgaudit` | Auditoría detallada (S65D3) | Sí |
| `pg_cron` | Trabajos programados (S53D5) | Sí |
| `pg_partman` | Gestión de particiones (S67D4) | Opcional (bgw) |
| `pg_repack` / `pg_squeeze` | Eliminar bloat en línea | `pg_squeeze` sí |
| `amcheck` | Verificación de integridad de índices y tablas | No |
| `pgstattuple`, `pg_buffercache`, `pg_visibility`, `pg_walinspect` | Diagnóstico interno | No |
| `hypopg` | Índices hipotéticos | No |
| `pgcrypto` | Funciones criptográficas (S65D1) | No |
| `postgres_fdw` | Datos de otros PostgreSQL (día 4) | No |
| PostGIS | Datos geoespaciales | No |
| pgvector | Vectores y búsqueda por similitud (IA) | No |
| TimescaleDB | Series temporales (hipertablas, compresión) | Sí |
| Citus | Distribución/sharding (S67D5) | Sí (primero) |

### 5.2 Gobierno de extensiones

| Práctica | Descripción |
|---|---|
| **Catálogo aprobado** | Lista de extensiones permitidas, con versión, propietario, motivo y fuente |
| **Inventario** | Por servidor y base de datos (versión instalada frente a disponible) |
| **Infraestructura como código** | Paquetes, `shared_preload_libraries` y `CREATE EXTENSION` en Ansible/Terraform/imágenes (S56, S63) |
| **Pruebas de actualización** | Matriz de compatibilidad extensión × versión de PostgreSQL antes de actualizaciones mayores |
| **Paridad entre nodos** | Mismos paquetes en primario, réplicas y entornos |
| **Evaluación de migración** | Disponibilidad de cada extensión en el servicio destino |
| **Licencias** | Algunas extensiones tienen licencias no libres o con restricciones (por ejemplo, partes de TimescaleDB con licencia TSL) |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Paquete instalado solo en el primario | Fallo al usar la extensión en réplicas o tras un failover |
| Olvidar `shared_preload_libraries` | Error al crear o usar la extensión (`must be loaded via shared_preload_libraries`) |
| `DROP EXTENSION ... CASCADE` sin revisar | Pérdida de columnas, índices o vistas dependientes |
| Actualizar el paquete y no ejecutar `ALTER EXTENSION UPDATE` | Biblioteca y catálogo con versiones distintas |
| Extensiones en `public` con usuarios que pueden crear objetos | Riesgo de suplantación de funciones |
| No comprobar compatibilidad antes de `pg_upgrade` | Actualización bloqueada o fallida |
| Adoptar extensiones poco mantenidas | Bloqueo de futuras actualizaciones |

### 5.4 Crear una extensión propia

Útil para empaquetar funciones, tipos o vistas de administración de la organización con control de versiones (incluso solo en SQL/PL/pgSQL, sin C). Se construye con **PGXS** (`Makefile` con `EXTENSION`, `DATA`, `MODULES`) y se distribuye como paquete del SO o en la imagen del contenedor.

---

## 6. Ejemplos ilustrativos

### 6.1 Inventario de extensiones

```sql
-- Instaladas en la base de datos actual, con versión disponible
SELECT e.extname, e.extversion AS instalada, a.default_version AS disponible, n.nspname AS esquema,
       CASE WHEN e.extversion <> a.default_version THEN 'ACTUALIZAR' ELSE 'ok' END AS estado
FROM   pg_extension e
JOIN   pg_namespace n ON n.oid = e.extnamespace
LEFT   JOIN pg_available_extensions a ON a.name = e.extname
ORDER  BY e.extname;

SHOW shared_preload_libraries;

-- Objetos que pertenecen a una extensión
SELECT pg_describe_object(classid, objid, objsubid) AS objeto
FROM   pg_depend
WHERE  refclassid = 'pg_extension'::regclass
  AND  refobjid = (SELECT oid FROM pg_extension WHERE extname = 'pg_trgm')
  AND  deptype = 'e';
```

**Qué representa:** el inventario básico (qué está instalado, en qué versión, si hay actualización pendiente y en qué esquema) y la relación de pertenencia entre la extensión y sus objetos, que el DBA debe repetir en cada base de datos de cada servidor.

### 6.2 Instalación con precarga y esquema dedicado

```bash
# En TODOS los nodos (primario y réplicas), paquetes PGDG para PostgreSQL 18 (nombres ilustrativos)
sudo dnf install -y postgresql18-contrib pg_cron_18 pgvector_18
```

```sql
-- Un literal por biblioteca: 'a, b' en una sola cadena se guarda como un único nombre y el servidor no arranca
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements', 'pg_cron';
ALTER SYSTEM SET cron.database_name = 'erp';
-- reiniciar el servidor (con Patroni: patronictl edit-config + restart controlado)

CREATE SCHEMA IF NOT EXISTS extensiones;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements SCHEMA extensiones;
CREATE EXTENSION IF NOT EXISTS vector SCHEMA extensiones;
CREATE EXTENSION IF NOT EXISTS pg_cron;                     -- pg_cron crea su propio esquema "cron"
ALTER DATABASE erp SET search_path = "$user", public, extensiones;
```

**Qué representa:** el procedimiento completo: paquetes en todos los nodos, precarga (con reinicio), creación por base de datos en un esquema dedicado y `search_path` para que las aplicaciones encuentren los tipos y funciones. Con Patroni, `shared_preload_libraries` se gestiona en la configuración dinámica del clúster.

### 6.3 Actualización de una extensión

```sql
SELECT * FROM pg_available_extension_versions WHERE name = 'vector' ORDER BY version;

BEGIN;
ALTER EXTENSION vector UPDATE TO '0.8.0';   -- ejecuta los scripts de actualización intermedios
SELECT extversion FROM pg_extension WHERE extname = 'vector';
COMMIT;
```

**Qué representa:** tras instalar el paquete nuevo en el SO, la extensión se actualiza en el catálogo de cada base de datos; la operación es transaccional para las extensiones cuyos scripts lo permiten. La versión es ilustrativa: debe consultarse la nota de la versión (algunas actualizaciones requieren reconstruir índices).

### 6.4 Extensión propia de administración

```text
dba_tools/
├── dba_tools.control
├── dba_tools--1.0.sql
├── dba_tools--1.0--1.1.sql
└── Makefile
```

```ini
# dba_tools.control
comment = 'Vistas y funciones de administración de la organización'
default_version = '1.1'
schema = dba
relocatable = false
superuser = true
requires = 'pg_stat_statements'
```

```sql
-- dba_tools--1.0.sql
\echo Use "CREATE EXTENSION dba_tools" to load this file. \quit
CREATE VIEW @extschema@.consultas_top AS
SELECT queryid, calls, round(total_exec_time) AS ms_total, round(mean_exec_time::numeric, 2) AS ms_medio,
       left(query, 120) AS consulta
FROM   pg_stat_statements ORDER BY total_exec_time DESC LIMIT 50;

-- dba_tools--1.0--1.1.sql
CREATE VIEW @extschema@.bloqueos AS
SELECT bloqueado.pid AS pid_bloqueado, bloqueador.pid AS pid_bloqueador, left(bloqueado.query, 80) AS consulta
FROM   pg_stat_activity bloqueado
JOIN   pg_stat_activity bloqueador ON bloqueador.pid = ANY (pg_blocking_pids(bloqueado.pid));
```

```makefile
EXTENSION = dba_tools
DATA = dba_tools--1.0.sql dba_tools--1.0--1.1.sql
PG_CONFIG = pg_config
PGXS := $(shell $(PG_CONFIG) --pgxs)
include $(PGXS)
```

**Qué representa:** empaquetar las vistas de administración de la organización como extensión: se instalan igual en todos los servidores (`make install` o un paquete), se versionan y se actualizan con `ALTER EXTENSION dba_tools UPDATE`. `@extschema@` se sustituye por el esquema de la extensión.

### 6.5 Comprobación previa a una actualización mayor

```bash
# Extensiones instaladas en todas las bases de datos del clúster (para validar disponibilidad en la versión destino)
for db in $(psql -Atc "SELECT datname FROM pg_database WHERE datallowconn AND datname <> 'template0'"); do
  psql -d "$db" -Atc "SELECT current_database(), extname, extversion FROM pg_extension ORDER BY 2"
done

# pg_upgrade --check detecta bibliotecas ausentes en el nuevo clúster
/usr/pgsql-18/bin/pg_upgrade --check -b /usr/pgsql-17/bin -B /usr/pgsql-18/bin \
  -d /var/lib/pgsql/17/data -D /var/lib/pgsql/18/data
```

**Qué representa:** el inventario de extensiones por base de datos es la entrada de la matriz de compatibilidad para la versión destino; `pg_upgrade --check` falla si falta alguna biblioteca necesaria (S64D2).

---

## 7. Extensibilidad en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Mecanismo | Extensiones (`CREATE EXTENSION`), ecosistema abierto | Opciones y packs del fabricante; Data Cartridges (ODCI) |
| Fuente de funcionalidad | Núcleo, `contrib`, terceros (PGDG, PGXN, proveedores) | Oracle |
| Versionado | Por extensión, scripts de actualización | Con la versión/parches de la base de datos |
| Código nativo | Bibliotecas en C con *hooks* | `EXTPROC`, Java (OJVM) |
| Indexación extensible | Clases de operadores, métodos de acceso (GIN, GiST, SP-GiST, BRIN, AM propios) | ODCI Index (*domain indexes*) |
| Licencias | Mayoritariamente libres (comprobar cada una) | Opciones con licencia |
| Cloud | Listas de extensiones soportadas por proveedor | Opciones incluidas según el servicio/edición |

---

## 8. Enfoque profesional DBA

- **Mantener un catálogo aprobado** de extensiones (fuente, versión, licencia, mantenimiento, responsable).
- **Instalar los paquetes en todos los nodos** y gestionar `shared_preload_libraries` como configuración versionada.
- **Instalar por base de datos** en esquemas dedicados, con privilegios mínimos.
- **Inventariar** versiones instaladas frente a disponibles y **actualizar** con `ALTER EXTENSION UPDATE` tras cada paquete nuevo.
- **Verificar la compatibilidad** antes de actualizaciones mayores y migraciones a servicios gestionados.
- **Evaluar los riesgos** de seguridad y estabilidad del código nativo; revisar extensiones *trusted* y lenguajes *untrusted*.
- **Empaquetar herramientas propias** como extensiones versionadas.

---

## 9. Consideraciones técnicas

- **Las extensiones son por base de datos**; los paquetes del SO, por servidor.
- **La precarga** requiere reinicio y su orden puede importar.
- **Un fallo en código C** puede reiniciar todos los procesos del servidor.
- **`DROP EXTENSION ... CASCADE`** elimina objetos dependientes.
- **La disponibilidad en servicios gestionados** varía por proveedor y versión.
- **Algunas extensiones** tienen licencias restrictivas o procedimientos de actualización propios.

---

## 10. Resumen conceptual

- Una **extensión** empaqueta objetos (tipos, funciones, operadores, índices, FDW, workers) gestionados como una unidad con versión.
- Componentes: **archivo de control**, **scripts SQL** (creación y actualización), **biblioteca compartida**; estados **disponible**, **instalada** (por base de datos) y **precargada**.
- Mecanismos: funciones en C, tipos y clases de operadores, métodos de acceso, **hooks**, **background workers**, FDW.
- Ciclo de vida: paquete en todos los nodos → precarga → `CREATE EXTENSION` → `ALTER EXTENSION UPDATE` → `DROP EXTENSION`.
- **Seguridad** (código nativo, `search_path`, *trusted*), **cloud** (listas soportadas), **actualizaciones** (`pg_upgrade`, compatibilidad) y **gobierno** (catálogo, inventario, IaC).
- Oracle ofrece extensibilidad mediante opciones, Data Cartridges y paquetes suministrados, con un modelo cerrado y licenciado.

---

## 11. Referencias y documentación

- [PostgreSQL — Packaging Related Objects into an Extension](https://www.postgresql.org/docs/current/extend-extensions.html)
- [PostgreSQL — CREATE EXTENSION](https://www.postgresql.org/docs/current/sql-createextension.html)
- [PostgreSQL — Additional Supplied Modules and Extensions (contrib)](https://www.postgresql.org/docs/current/contrib.html)
- [PostgreSQL — Extension Building Infrastructure (PGXS)](https://www.postgresql.org/docs/current/extend-pgxs.html)
- [Amazon RDS — Extensiones de PostgreSQL soportadas](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html)
- [Azure Database for PostgreSQL — Extensions](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-extensions)
- [Oracle Database Data Cartridge Developer's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/addci/)
