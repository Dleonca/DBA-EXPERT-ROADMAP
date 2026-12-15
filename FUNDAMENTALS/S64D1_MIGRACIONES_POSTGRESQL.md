# Semana 64 · Día 1 — Cloud, migraciones y seguridad empresarial: Migraciones PostgreSQL

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Migraciones de bases de datos PostgreSQL: tipos, métodos, planificación, ejecución, validación y vuelta atrás
> **Tecnologías:** PostgreSQL 13–18 (algunas funciones dependen de la versión: `pg_createsubscriber` desde 17, conservación de slots lógicos en `pg_upgrade` desde 17, conservación de estadísticas en `pg_upgrade` desde 18), `pg_dump`/`pg_restore`, `pg_upgrade`, replicación física y lógica, pgcopydb, AWS DMS, Azure Database Migration Service, RDS Blue/Green.

---

## 1. Introducción

### 1.1 Definición

Una **migración** de base de datos es el traslado de una base de datos (estructura, datos, código, usuarios, configuración) desde una situación de origen a una de destino distinta: **otra versión mayor** del motor, **otro servidor o plataforma** (on-premise → nube, VM → Kubernetes, un proveedor → otro), **otro sistema operativo o biblioteca de ordenación**, **otra codificación**, o incluso **otro motor** (Oracle → PostgreSQL). Incluye la **preparación**, el **movimiento de datos**, el **corte** (*cutover*) de las aplicaciones, la **validación** y un plan de **vuelta atrás**.

### 1.2 Propósito

- Mantener las bases de datos en **versiones soportadas** (S55D5).
- Trasladarlas a **nuevas plataformas** (nube, Kubernetes, hardware nuevo).
- **Consolidar** o **separar** bases de datos.
- Cambiar de **motor** por razones técnicas o económicas.

Todo ello con un **tiempo de parada** y un **riesgo** aceptables para el negocio.

### 1.3 Importancia y contexto

Las migraciones son de los cambios más arriesgados que realiza un DBA: afectan a todos los datos, implican parada y su fracaso puede ser costoso. Esta semana cubre las migraciones de PostgreSQL (hoy), `pg_upgrade` (día 2), la migración lógica (día 3), las migraciones de Oracle (día 4) y Data Pump (día 5). Se apoya en lo estudiado sobre backups (S40), replicación física y lógica (S44–S45), servicios cloud (S61–S62) e infraestructura como código (S63).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de migración en PostgreSQL

| Tipo | Ejemplo | Dificultad principal |
|---|---|---|
| **Versión menor** (17.1 → 17.2) | Cambiar binarios y reiniciar | Mínima (leer notas de versión por pasos adicionales) |
| **Versión mayor** (13 → 17) | Formato de almacenamiento y catálogo distintos | No basta con cambiar binarios: `pg_upgrade`, dump/restore o replicación lógica |
| **Plataforma** (servidor → nube, VM → Kubernetes) | On-premise → RDS/Aurora, servidor → CloudNativePG | Conectividad, tiempo de transferencia, restricciones del destino (extensiones, superusuario) |
| **Sistema operativo / glibc** | RHEL 7 → RHEL 9 | **Cambio de ordenación** (collation) de texto → índices inconsistentes (S57D2) |
| **Arquitectura** (x86_64 → ARM) | Instancias Graviton | Formato físico incompatible entre arquitecturas en algunos casos → migración lógica |
| **Codificación** (`LATIN1` → `UTF8`) | Normalizar a UTF-8 | Requiere migración lógica y conversión de datos |
| **Consolidación/separación** | Varias bases de datos en un clúster nuevo; extraer un esquema | Selección de objetos, dependencias |
| **Entre motores** | Oracle → PostgreSQL | Conversión de esquema, código (PL/SQL → PL/pgSQL), tipos, semántica (semana 64, día 6) |

### 2.2 Métodos

| Método | Funcionamiento | Parada | Restricciones |
|---|---|---|---|
| **Dump / restore** (`pg_dump` + `pg_restore`, o `pg_dumpall`) | Exportación lógica y carga en el destino | **Proporcional al tamaño** (horas para cientos de GB) | Universal (cualquier versión/plataforma de destino superior); paralelismo con formato directorio |
| **`pg_upgrade`** (día 2) | Reutiliza los archivos de datos y reconstruye el catálogo en la versión nueva | Minutos (modo `--link`/`--clone`), independiente del tamaño | Mismo servidor/almacenamiento (o acceso a ambos clústeres); misma arquitectura; extensiones disponibles en la nueva versión |
| **Replicación física** (standby + promoción) | Copia binaria y streaming de WAL hacia el destino; corte por promoción | Minutos | **Misma versión mayor** y plataforma compatible (arquitectura, glibc): para cambiar de servidor o de centro de datos, no de versión |
| **Replicación lógica** (día 3) | Copia inicial + replicación continua de cambios; corte cuando el destino está al día | **Minutos o segundos** | Origen PostgreSQL 10+; no replica DDL ni secuencias; tablas con identidad de réplica; extensiones/objetos a revisar |
| **Herramientas** (pgcopydb, AWS DMS, Azure DMS, RDS Blue/Green) | Automatizan copia + CDC (lógica) | Mínima | Limitaciones propias de cada herramienta |
| **Backup físico + restauración** (pgBackRest, Barman) | Restaurar en el destino y aplicar WAL | Según tamaño y WAL | Misma versión mayor; útil para traslados de plataforma o DR |

### 2.3 Factores de decisión

| Factor | Influye en |
|---|---|
| **Tamaño** de la base de datos | Viabilidad de dump/restore dentro de la ventana |
| **Ventana de parada** aceptable | Lógica/`pg_upgrade --link` frente a dump/restore |
| **Versión de origen y destino** | Física solo misma versión; lógica desde 10+ |
| **Plataforma de destino** | Los servicios gestionados no admiten restauraciones físicas ni `pg_upgrade` manual: dump/restore, lógica, herramientas del proveedor |
| **Cambio de glibc/collation, arquitectura o codificación** | Obliga a migración lógica (o reindexación tras la física) |
| **Extensiones** | Disponibilidad en el destino; versiones compatibles |
| **Necesidad de vuelta atrás** | Lógica bidireccional/inversa, mantener el origen intacto |
| **Volumen de cambios (escrituras/s)** | Capacidad de la replicación lógica de mantener el ritmo |

---

## 3. Arquitectura: el proceso de migración

### 3.1 Fases

```text
 1. EVALUACIÓN        inventario de objetos, tamaño, versión, extensiones, características usadas,
                      dependencias de aplicaciones, requisitos de parada, riesgos
 2. DISEÑO            método, arquitectura de destino, conectividad, plan de corte y de vuelta atrás,
                      criterios de éxito y de abandono (go/no-go)
 3. PREPARACIÓN       destino creado (IaC, S63), configuración, roles, extensiones, red, monitorización
 4. ENSAYOS           migración completa en un entorno de pruebas con datos reales/representativos;
                      medición de tiempos; pruebas funcionales y de rendimiento de las aplicaciones
 5. EJECUCIÓN         copia de datos (y sincronización continua si es lógica)
 6. CORTE             parada de escrituras, sincronización final, validación rápida, cambio de las
                      aplicaciones al destino
 7. VALIDACIÓN        recuentos, sumas de control, pruebas funcionales, rendimiento
 8. POSTMIGRACIÓN     ANALYZE, monitorización reforzada, backups del destino, retirada del origen
                      tras el periodo de seguridad, actualización de documentación/inventario
```

### 3.2 Evaluación: qué inventariar

| Elemento | Consulta / herramienta |
|---|---|
| Tamaño por base de datos y tabla | `pg_database_size`, `pg_total_relation_size` |
| Extensiones y versiones | `pg_extension`; comparar con las disponibles en el destino (`SHOW rds.extensions`, `azure.extensions`) |
| Tablas sin clave primaria | Necesarias para replicación lógica con UPDATE/DELETE |
| Objetos grandes (`pg_largeobject`) | No se replican lógicamente |
| Tipos `reg*`, tipos de datos eliminados en la versión nueva | `pg_upgrade --check` los detecta |
| Funciones en lenguajes no confiables (`plpython3u`) | No disponibles en algunos servicios gestionados |
| Roles y privilegios, incluido superusuario | En servicios gestionados no hay superusuario |
| Codificación y collation | `pg_database.encoding`, `datcollate`, `datctype`, proveedor (`libc`/`icu`) |
| Parámetros personalizados | `pg_settings` con `source <> 'default'` |
| Tablespaces | Rutas en el destino / servicios gestionados (no admiten tablespaces personalizados) |
| Trabajos programados (`pg_cron`), FDW, replicación existente | Reconfigurar en el destino |
| Volumen de escrituras (WAL/s) | `pg_stat_wal`, tasa de `pg_current_wal_lsn()` |

### 3.3 Plan de corte y vuelta atrás

| Elemento | Contenido |
|---|---|
| **Runbook de corte** | Pasos con responsables, horas, comandos y comprobaciones (S52D4) |
| **Criterios go/no-go** | Condiciones para iniciar y para continuar en cada punto |
| **Punto de no retorno** | Momento a partir del cual volver atrás implica pérdida de datos o un procedimiento complejo |
| **Vuelta atrás** | Mantener el origen intacto y sin escrituras; replicación inversa (destino → origen) en migraciones lógicas; tiempo máximo para decidir |
| **Comunicación** | Ventana anunciada, contactos de aplicaciones, mensajes de estado |

---

## 4. Funcionamiento interno

### 4.1 Dump / restore eficiente

| Técnica | Efecto |
|---|---|
| Formato **directorio** (`-Fd`) con **`-j N`** en `pg_dump` y `pg_restore` | Exportación y carga en paralelo por tablas |
| Ejecutar `pg_dump` con el binario de la **versión de destino** | Recomendado: la versión más reciente sabe exportar desde versiones anteriores |
| `pg_dumpall --globals-only` | Roles y tablespaces (no incluidos en `pg_dump`) |
| Restauración con índices y restricciones al final | `pg_restore` ya crea índices y FK tras cargar datos; `-j` paraleliza la creación |
| Ajustes temporales en el destino durante la carga | `maintenance_work_mem` alto, `max_wal_size` alto, `checkpoint_timeout` mayor, `wal_level = minimal` + `max_wal_senders = 0` (sin réplicas ni archivado durante la carga) o `synchronous_commit = off`; restaurar después |
| `--no-owner`, `--no-privileges` / remapeo de roles | Destinos con roles distintos (servicios gestionados) |
| Tubería directa (`pg_dump | pg_restore`) | Evita almacenamiento intermedio (sin paralelismo de restauración) |
| Herramientas como **pgcopydb** | Copia en paralelo sin archivos intermedios, con índices concurrentes y CDC opcional |

### 4.2 Estadísticas tras migrar

- Tras dump/restore, las estadísticas del optimizador **no existen** en el destino hasta ejecutar `ANALYZE`: los planes pueden ser muy malos justo después del corte.
- `vacuumdb --all --analyze-in-stages` genera estadísticas rápidas (pocos objetivos) y luego completas.
- `pg_upgrade` conserva las estadísticas a partir de PostgreSQL 18; en versiones anteriores, también requiere `ANALYZE` (día 2).
- Incluir el `ANALYZE` en el runbook **antes** de abrir el tráfico o justo después, según el tiempo disponible.

### 4.3 Secuencias, identidad y objetos especiales

| Objeto | Cuidado |
|---|---|
| Secuencias | En migraciones lógicas, sincronizar sus valores al final (día 3) |
| Objetos grandes | Dump/restore los incluye; replicación lógica no |
| Tablas `UNLOGGED` | No se replican; no sobreviven a una caída |
| Vistas materializadas | Refrescar tras la migración |
| Extensiones con estado (`pg_cron`, `pg_partman`) | Reconfigurar trabajos y particiones |
| Disparadores y reglas | En replicación lógica, los disparadores del destino no se ejecutan por defecto para los cambios replicados (`ENABLE REPLICA`/`ALWAYS` si hace falta) |

### 4.4 Validación

| Nivel | Técnica |
|---|---|
| Estructura | Comparar esquemas (`pg_dump --schema-only` normalizado, herramientas de diff) |
| Recuentos | `count(*)` por tabla en origen y destino (en el mismo instante lógico) |
| Contenido | Sumas de control por tabla o por rangos (`md5(string_agg(...))` ordenado, herramientas como `pg_comparator` o las de validación de DMS) |
| Integridad | Restricciones validadas, `amcheck` en índices (especialmente tras cambios de collation) |
| Funcional | Pruebas de las aplicaciones (lectura y escritura) |
| Rendimiento | Comparar tiempos de las consultas principales (`pg_stat_statements`) |

---

## 5. Conceptos técnicos importantes

### 5.1 Cambio de collation (glibc) en migraciones de plataforma

Migrar físicamente (pg_upgrade, standby, restauración de backup) a un sistema con **otra versión de glibc** puede dejar índices sobre texto **inconsistentes** (S57D2). Medidas:

- Comprobar `pg_database.datcollversion` frente a `pg_database_collation_actual_version()` (PostgreSQL 15+) tras la migración.
- **Reindexar** los índices sobre columnas de texto con collation dependiente de libc (o toda la base de datos).
- Considerar ICU o el proveedor `builtin` (PostgreSQL 17+) para independizarse de glibc en clústeres nuevos.
- Una migración **lógica** reconstruye los índices en el destino y evita el problema.

### 5.2 Migraciones a servicios gestionados

| Restricción del destino | Consecuencia |
|---|---|
| Sin acceso físico (no se puede copiar `PGDATA`, ni `pg_upgrade` manual) | Dump/restore, replicación lógica, herramientas del proveedor (DMS) |
| Sin superusuario | Objetos que requieren superusuario (ciertas extensiones, funciones en C, propietarios) deben adaptarse; `--no-owner` |
| Extensiones limitadas | Sustituir o eliminar las no soportadas |
| Sin tablespaces personalizados | Remapear a `pg_default` |
| Conectividad | VPN/enlace dedicado entre origen y nube (S62D5); ancho de banda para la carga inicial |

### 5.3 Herramientas de los proveedores

| Herramienta | Características |
|---|---|
| **AWS DMS** | Carga completa + CDC (usa replicación lógica en PostgreSQL de origen); homogénea y heterogénea; validación de datos; instancias de replicación gestionadas |
| **RDS/Aurora Blue/Green** | Actualizaciones mayores y cambios de configuración entre entornos RDS con replicación lógica y switchover gestionado (S61D4) |
| **Azure Database Migration Service / servicio de migración de Flexible Server** | Migraciones *offline* y *online* hacia Flexible Server |
| **pgcopydb** (código abierto) | Copia en paralelo + CDC; muy eficiente para homogéneas |
| **pglogical** (extensión) | Replicación lógica con funciones adicionales (versiones antiguas, filtrado) |

### 5.4 Riesgos frecuentes

| Riesgo | Mitigación |
|---|---|
| Estimar mal el tiempo de copia | Ensayos con datos reales; medir; margen |
| Planes de ejecución peores en el destino | `ANALYZE`; comparar consultas principales; revisar parámetros |
| Extensiones o funciones incompatibles | Evaluación previa; pruebas de la aplicación |
| Secuencias desincronizadas | Paso explícito en el runbook |
| Collation | Reindexar o migrar lógicamente |
| Aplicaciones apuntando al origen tras el corte | Cambiar la configuración/DNS; bloquear escrituras en el origen (`default_transaction_read_only`, revocar `CONNECT`) |
| Sin vuelta atrás real | Origen intacto, replicación inversa, decisión con plazo |

---

## 6. Ejemplos ilustrativos

### 6.1 Evaluación previa (consultas de inventario)

```sql
-- Tamaños
SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database WHERE datallowconn ORDER BY pg_database_size(datname) DESC;

-- Extensiones instaladas
SELECT extname, extversion FROM pg_extension ORDER BY 1;

-- Tablas sin clave primaria (problema para replicación lógica)
SELECT n.nspname, c.relname
FROM   pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE  c.relkind IN ('r', 'p') AND n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    NOT EXISTS (SELECT 1 FROM pg_constraint k WHERE k.conrelid = c.oid AND k.contype = 'p');

-- Objetos grandes, codificación y collation
SELECT count(*) AS objetos_grandes FROM pg_largeobject_metadata;
SELECT datname, pg_encoding_to_char(encoding), datcollate, datctype, datlocprovider FROM pg_database;

-- Parámetros no por defecto
SELECT name, setting, source FROM pg_settings WHERE source NOT IN ('default', 'override') ORDER BY 1;

-- Ritmo de generación de WAL (muestras separadas en el tiempo)
SELECT pg_current_wal_lsn();
```

**Qué representa:** la información mínima para elegir el método y prever problemas (extensiones no soportadas en el destino, tablas sin clave primaria para replicación lógica, objetos grandes, collation y codificación, parámetros a trasladar, volumen de cambios). La columna `datlocprovider` existe desde PostgreSQL 15.

### 6.2 Dump/restore paralelo hacia una versión nueva

```bash
# Con los binarios de la versión de DESTINO (17) contra el origen (13)
/usr/pgsql-17/bin/pg_dumpall -h origen -U postgres --globals-only > globales.sql
/usr/pgsql-17/bin/pg_dump -h origen -U postgres -d erp -Fd -j 8 -f /migracion/erp.dir

# Destino: preparar roles, crear la base de datos y restaurar en paralelo
psql -h destino -U postgres -f globales.sql
createdb -h destino -U postgres -E UTF8 -T template0 erp
/usr/pgsql-17/bin/pg_restore -h destino -U postgres -d erp -j 8 --exit-on-error /migracion/erp.dir

# Estadísticas antes de abrir el tráfico
/usr/pgsql-17/bin/vacuumdb -h destino -U postgres --all --analyze-in-stages
```

**Qué representa:** el método más universal: exportación consistente en paralelo con la versión nueva de las herramientas, roles por separado y restauración en paralelo con parada ante errores, seguida de estadísticas por etapas. La parada abarca todo el proceso (las escrituras deben detenerse antes del `pg_dump` para no perder cambios).

### 6.3 Validación de recuentos y sumas de control

```sql
-- Ejecutar en origen y destino y comparar (tablas pequeñas/medianas o por rangos de PK)
SELECT 'facturas' AS tabla, count(*) AS filas,
       md5(string_agg(md5(f::text), '' ORDER BY f.id)) AS hash
FROM   erp.facturas f;
```

**Qué representa:** una comprobación de contenido además del número de filas; para tablas muy grandes se calcula por rangos de clave primaria (en paralelo) o se usan las funciones de validación de las herramientas (por ejemplo, DMS). Requiere que ambos lados se calculen sobre el mismo estado lógico (tras detener escrituras o en el mismo LSN).

### 6.4 Runbook de corte (resumen)

```text
CORTE pg-erp: PostgreSQL 13 (servidor) → RDS PostgreSQL 17 (replicación lógica) — CHG-2026-0480
T-24h  [ ] Lag de la suscripción < 10 s sostenido; validación de recuentos en réplica OK.
T-1h   [ ] Go/no-go con aplicaciones, DBA, plataforma.
T0     [ ] Aplicaciones en mantenimiento; ALTER DATABASE erp SET default_transaction_read_only = on (origen);
           terminar sesiones restantes.
T+5m   [ ] Lag = 0 (pg_stat_subscription / LSN); sincronizar secuencias (día 3).
T+10m  [ ] Validación rápida (recuentos de tablas críticas, sumas de control de muestra).
T+15m  [ ] Desactivar la suscripción; DNS/configuración de aplicaciones → destino.
T+20m  [ ] Pruebas funcionales de humo; abrir tráfico.     ← punto de no retorno (escrituras en destino)
T+30m  [ ] ANALYZE si no se hizo; monitorización reforzada (S61D5).
Vuelta atrás (antes de T+20m): reactivar escrituras en el origen y devolver el DNS; tras T+20m: replicación
inversa preconfigurada (destino → origen) durante 72 h.
```

**Qué representa:** un corte con pasos, horarios, comprobaciones, punto de no retorno y vuelta atrás explícitos (S52D4), ensayado previamente.

---

## 7. Migraciones PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Cambio de versión mayor | `pg_upgrade`, dump/restore, lógica | AutoUpgrade, Data Pump, TTS (día 4) |
| Migración lógica | `pg_dump`/`pg_restore`, replicación lógica nativa | Data Pump (día 5), GoldenGate |
| Física con poca parada | Standby + promoción (misma versión) | Data Guard + switchover (misma plataforma), RMAN |
| Herramientas cloud | DMS, Blue/Green, servicios de migración de Azure | ZDM, OCI Database Migration, DMS |
| Problemas típicos | Collation/glibc, extensiones, secuencias, estadísticas | Juego de caracteres, endianness, zona horaria, regresiones de planes |

---

## 8. Enfoque profesional DBA

- **Evaluar** a fondo origen, destino y aplicaciones antes de elegir el método.
- **Elegir el método** según tamaño, ventana, versiones, plataforma y necesidad de vuelta atrás.
- **Ensayar** la migración completa con datos representativos y medir tiempos.
- **Runbook de corte** con criterios go/no-go, punto de no retorno y vuelta atrás.
- **Validar** estructura, recuentos, contenido, integridad, funcionalidad y rendimiento.
- **Postmigración**: estadísticas, monitorización reforzada, backups del destino, retirada controlada del origen, inventario actualizado.
- **Atender a la collation** y a las restricciones de los servicios gestionados.

---

## 9. Consideraciones técnicas

- **El dump/restore** requiere detener las escrituras durante todo el proceso.
- **La replicación física** no sirve para cambiar de versión mayor.
- **Los cambios de glibc** pueden corromper lógicamente índices de texto.
- **Las estadísticas** no se migran con dump/restore (ni con `pg_upgrade` antes de la 18).
- **Los servicios gestionados** limitan métodos, extensiones y privilegios.
- **Las herramientas** (DMS, pgcopydb, Blue/Green) tienen limitaciones propias.
- **Las funciones** dependen de las versiones de origen y destino.

---

## 10. Resumen conceptual

- Tipos de migración: **versión mayor**, **plataforma**, **SO/glibc**, **arquitectura**, **codificación**, **consolidación**, **entre motores**.
- Métodos: **dump/restore** (universal, parada proporcional al tamaño), **`pg_upgrade`** (rápido, mismo servidor), **replicación física** (misma versión), **replicación lógica** (parada mínima), **herramientas** (DMS, Blue/Green, pgcopydb).
- Proceso: **evaluación → diseño → preparación → ensayos → ejecución → corte → validación → postmigración**, con **go/no-go**, **punto de no retorno** y **vuelta atrás**.
- Claves técnicas: paralelismo, binarios de la versión de destino, roles globales, **estadísticas**, **secuencias**, **collation**, objetos especiales, **validación** de contenido.

---

## 11. Referencias y documentación

- [PostgreSQL — Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [PostgreSQL — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
- [PostgreSQL — pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [PostgreSQL — Populating a Database (ajustes para cargas masivas)](https://www.postgresql.org/docs/current/populate.html)
- [PostgreSQL — Release notes](https://www.postgresql.org/docs/release/)
- [PostgreSQL Wiki — Locale data changes](https://wiki.postgresql.org/wiki/Locale_data_changes)
- [pgcopydb](https://pgcopydb.readthedocs.io/)
- [AWS DMS — Using PostgreSQL as a source](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.PostgreSQL.html)
- [Azure Database for PostgreSQL — Migration service](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/overview-migration-service-postgresql)
