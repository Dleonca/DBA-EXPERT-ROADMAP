# Semana 78 · Día 1 — Evaluación final: Examen PostgreSQL (guía de preparación)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** **guía de preparación**. Reúne el temario de PostgreSQL de todo el itinerario con referencias a las semanas donde se estudió, los puntos clave de repaso, los errores conceptuales frecuentes y los criterios con los que se valora el dominio. No contiene preguntas ni ejercicios.
> **Versiones de referencia:** PostgreSQL 14–18 (indicando las diferencias relevantes por versión).

---

## 1. Qué se evalúa

El examen comprueba el dominio de PostgreSQL como **DBA profesional**: no solo conocer comandos, sino **entender el funcionamiento interno**, **elegir la solución adecuada** a un problema operativo y **justificarla** con criterios de rendimiento, disponibilidad, seguridad y coste.

| Dimensión | Qué se espera demostrar |
|---|---|
| Comprensión interna | Explicar por qué ocurre un comportamiento (MVCC, WAL, vacuum, planificador) |
| Administración | Configurar, asegurar, mantener y operar un clúster de producción |
| Rendimiento | Diagnosticar y corregir consultas y configuraciones |
| Continuidad | Diseñar y operar backups, PITR, replicación y alta disponibilidad |
| Criterio profesional | Elegir entre alternativas con argumentos y conocer sus límites y versiones |

---

## 2. Criterios de valoración

| Nivel | Descripción |
|---|---|
| **Insuficiente** | Respuestas memorísticas sin explicación; confunde conceptos (por ejemplo, réplica con backup) |
| **Suficiente** | Conoce los mecanismos y comandos principales; explica el qué pero no siempre el porqué |
| **Notable** | Explica el funcionamiento interno y aplica el conocimiento a situaciones concretas con comandos y vistas correctos |
| **Excelente** | Además, compara alternativas, conoce los límites y dependencias de versión, prioriza riesgos y propone verificaciones |

En las respuestas se valora: precisión técnica, razonamiento causal, uso correcto de vistas y comandos, atención a la seguridad de los datos y conciencia de las versiones.

---

## 3. Temario con referencias

| Bloque | Contenidos | Semanas |
|---|---|---|
| Fundamentos | Rol del DBA, arquitectura cliente-servidor, modelo relacional, normalización, tipos de datos, integridad, DDL/DML | S1–S4 |
| Arquitectura de PostgreSQL | Postmaster y backends, procesos auxiliares, memoria compartida y local, clúster vs. base de datos | S3, S27 |
| SQL avanzado | JOIN, subconsultas, CTE (recursivas), funciones de ventana, vistas y vistas materializadas | S5–S6 |
| Programación | Funciones, PL/pgSQL, procedimientos, disparadores, excepciones, cursores, SQL dinámico | S7, S12 |
| Concurrencia | Transacciones, ACID, MVCC, niveles de aislamiento, bloqueos, interbloqueos | S11, S28 |
| Instalación y configuración | Instalación, `initdb`, `pg_ctl`/systemd, directorios, `postgresql.conf`, memoria, conexiones, logs | S14–S15 |
| Seguridad | Roles, privilegios, `pg_hba.conf`, SCRAM, TLS, RLS, pgaudit, hardening, secretos | S16, S65, S72 |
| Almacenamiento interno | Tablespaces, páginas y tuplas, TOAST, mapa de visibilidad, XID y wraparound | S17, S27–S28 |
| WAL y recuperación | WAL, checkpoints, bgwriter, archivado, recuperación | S29 |
| Mantenimiento | Vacuum, autovacuum, freeze, bloat, reindex, estadísticas | S17, S24, S30 |
| Monitorización | Catálogos, vistas `pg_stat_*`, sesiones, bloqueos, `pg_stat_statements`, Prometheus | S22, S60 |
| Índices y planificador | B-tree, parciales, GIN/GiST/BRIN, diseño de índices, `EXPLAIN ANALYZE`, estrategias de join, cardinalidad, estadísticas | S35–S36 |
| Rendimiento y capacidad | pgbench, benchmarking, latencia, IOPS, planificación de capacidad, CPU/RAM/E/S | S38–S39 |
| Backup y recuperación | `pg_dump`/`pg_restore`, backups físicos, `pg_basebackup`, archivado, PITR, objetivos de recuperación | S40–S41 |
| Replicación | Streaming, slots, síncrona/asíncrona, retraso; replicación lógica, publicaciones, suscripciones, conflictos | S44–S45 |
| Alta disponibilidad | Patroni, etcd, HAProxy, PgBouncer, failover, split-brain, replicación geográfica | S46, S50, S68 |
| Automatización y plataforma | Bash, Python (psycopg), Git, Ansible, contenedores, Kubernetes, operadores (CloudNativePG), Terraform | S53–S59, S63 |
| Cloud | RDS/Aurora, Azure, servicios gestionados, IAM, redes | S61–S62 |
| Migraciones | Migraciones, `pg_upgrade`, migración lógica, migraciones críticas | S64, S73 |
| Arquitectura avanzada | Particionado, sharding (Citus), JSONB, texto completo, extensiones, FDW, datos externos | S67, S69 |
| Proyecto | Implantación, HA, backups, monitorización y pruebas en el caso Grupo Veltara | S74–S77 |

---

## 4. Puntos clave de repaso

### 4.1 Arquitectura y memoria

- Un **proceso por conexión** (backend): por eso el coste de conexión y la necesidad de un pooler (PgBouncer, S50) con muchos clientes.
- Memoria compartida (`shared_buffers`, WAL buffers) frente a memoria por proceso (`work_mem` por operación de ordenación/hash, `maintenance_work_mem`); la caché del SO complementa a `shared_buffers` (`effective_cache_size` solo informa al planificador).
- Procesos auxiliares: checkpointer, background writer, walwriter, autovacuum launcher/workers, archiver, WAL sender/receiver, logical replication workers.

### 4.2 MVCC, vacuum y wraparound

- Cada `UPDATE` crea una nueva versión de la tupla; las versiones muertas las recupera **vacuum** (no `DELETE` ni `UPDATE`).
- **HOT**: actualización sin tocar índices si no cambian columnas indexadas y hay espacio en la página (`fillfactor`, S75D4).
- **Wraparound**: XID de 32 bits; `VACUUM FREEZE` marca tuplas como congeladas; vigilar `age(datfrozenxid)`; transacciones largas, slots y réplicas con `hot_standby_feedback` retienen el horizonte de limpieza.
- Bloat: causas (vacuum insuficiente, transacciones largas), detección (`pgstattuple`, estimaciones) y corrección (`VACUUM FULL` con bloqueo, `pg_repack`).

### 4.3 WAL, checkpoints y durabilidad

- Todo cambio se registra en el WAL antes que en los datos; el commit es durable cuando el WAL llega a disco (`synchronous_commit`).
- Checkpoints: `checkpoint_timeout`, `max_wal_size`; escrituras de página completa tras cada checkpoint (`full_page_writes`); `wal_compression`.
- Niveles de `synchronous_commit` (`off`, `local`, `remote_write`, `on`, `remote_apply`) y su relación con la latencia y el RPO (S67D2, S68D3).

### 4.4 Seguridad

- `pg_hba.conf` se evalúa de arriba abajo (primera coincidencia); métodos `scram-sha-256`, `cert`, `gss`, `ldap`; evitar `trust` y `md5` (este último en desuso en las versiones recientes).
- Roles con y sin `LOGIN`, herencia, privilegios por defecto (`ALTER DEFAULT PRIVILEGES`), `REVOKE` sobre `public` (sin `CREATE` en el esquema `public` por defecto desde PG 15).
- RLS: no se aplica a superusuarios ni a `BYPASSRLS`, ni al propietario sin `FORCE ROW LEVEL SECURITY` (S72D4).
- Roles predefinidos (`pg_monitor`, `pg_read_all_data`, `pg_write_all_data`, `pg_maintain` en 17+).

### 4.5 Planificador e índices

- Lectura de `EXPLAIN (ANALYZE, BUFFERS)`: filas estimadas frente a reales, bucles, tiempo por nodo, lecturas de buffers.
- Estrategias de join (nested loop, hash, merge) y cuándo elige cada una; errores de cardinalidad como causa principal de malos planes.
- Estadísticas: `ANALYZE`, `default_statistics_target`, estadísticas extendidas (`CREATE STATISTICS`, también sobre expresiones desde PG 14).
- Tipos de índice y operadores soportados (B-tree, GIN para JSONB/texto completo/arrays, GiST, SP-GiST, BRIN para datos correlacionados con el orden físico); índices parciales, de expresión, cubrientes (`INCLUDE`).

### 4.6 Backup, PITR y replicación

- Backup lógico (`pg_dump`) frente a físico (`pg_basebackup`, pgBackRest); solo el físico con archivado de WAL permite **PITR**.
- Objetivos de recuperación (`recovery_target_time`, `_lsn`, `_xid`, `_name`), `recovery_target_action`, líneas de tiempo.
- Slots: evitan perder WAL necesario para una réplica pero pueden llenar el disco (`max_slot_wal_keep_size`).
- Replicación lógica: no replica DDL ni secuencias; requiere identidad de réplica para `UPDATE/DELETE`; `origin = none` (PG 16+) para topologías bidireccionales; sincronización de slots lógicos para failover (PG 17+); `pg_createsubscriber` (PG 17+).

### 4.7 Alta disponibilidad

- Patroni: DCS con consenso, *leader key* con TTL, watchdog, `synchronous_mode` (incluido el quórum en Patroni 4), `failsafe_mode`, standby cluster.
- Quórum de liderazgo frente a quórum de durabilidad (`synchronous_standby_names` con `FIRST`/`ANY`) (S68D4).
- Split-brain: prevención con quórum y fencing; por qué el failover entre regiones suele ser manual.

### 4.8 Novedades por versión que conviene conocer

| Versión | Novedades relevantes para el DBA |
|---|---|
| 14 | `DETACH PARTITION CONCURRENTLY`, subíndices JSONB, `batch_size` y ejecución asíncrona en `postgres_fdw`, compresión LZ4 de TOAST |
| 15 | `MERGE`, sin `CREATE` en `public` por defecto, filtros de filas y columnas en replicación lógica, `HEADER MATCH` en `COPY` |
| 16 | `pg_stat_io`, `origin` en suscripciones, `IS JSON` y constructores SQL/JSON, aplicación paralela de transacciones grandes |
| 17 | `JSON_TABLE` y funciones SQL/JSON, sincronización de slots lógicos para failover, `pg_createsubscriber`, backups incrementales con `pg_basebackup`, `ON_ERROR` en `COPY` |
| 18 | E/S asíncrona (`io_method`), checksums activados por defecto en `initdb`, `REJECT_LIMIT` en `COPY`, autenticación OAuth, avisos de desuso de `md5` |

---

## 5. Errores conceptuales frecuentes

| Confusión | Lo correcto |
|---|---|
| "Una réplica es un backup" | La réplica propaga los errores lógicos; se necesitan backups con PITR (S51) |
| "`VACUUM` libera espacio al sistema operativo" | Normalmente lo deja reutilizable en la tabla; solo `VACUUM FULL`/`pg_repack` compactan |
| "`effective_cache_size` reserva memoria" | Solo orienta al planificador |
| "Aumentar `work_mem` siempre mejora" | Se multiplica por operaciones y conexiones: riesgo de OOM |
| "El índice GIN sirve para `->>` con `=`" | Sirve para contención/existencia; para igualdad sobre una clave, índice de expresión (S69D1) |
| "La replicación síncrona significa que la réplica ya muestra el dato" | Solo con `remote_apply` (S67D2) |
| "Patroni hace failover entre regiones de forma segura sin más" | Requiere un DCS con quórum entre regiones o un procedimiento manual (S68D4, S76D1) |
| "`pg_dump` sirve para recuperar a cualquier instante" | Es una instantánea lógica; el PITR requiere backups físicos y WAL |

---

## 6. Plan de repaso sugerido

| Día | Bloques |
|---|---|
| 1 | Arquitectura, memoria, MVCC, vacuum, WAL (S27–S30) |
| 2 | Seguridad, configuración, mantenimiento, monitorización (S14–S17, S22, S24, S60) |
| 3 | Planificador, índices, rendimiento, capacidad (S35–S36, S38–S39) |
| 4 | Backup, PITR, replicación, HA (S40–S41, S44–S46, S50) |
| 5 | Avanzado y proyecto: particionado, JSONB, extensiones, FDW, migraciones, decisiones del caso Veltara (S64, S67, S69, S74–S77) |

Fuente principal de repaso: los apartados "Resumen conceptual" y "Enfoque profesional DBA" de cada día, y las guías del proyecto donde se aplicaron.

---

## 7. Relación con el proyecto final

| Tema del examen | Aplicación en Grupo Veltara |
|---|---|
| Configuración y seguridad | S75D1 (configuración base, `pg_hba`, TLS, PgBouncer) |
| Rendimiento | S75D4 (HOT, autovacuum por tabla, particionado, índices del catálogo), S77D1 |
| Backup y recuperación | S76D3 (pgBackRest, inmutabilidad), S76D4 (PITR, réplica retrasada) |
| HA y DR | S76D1 (quórum, standby cluster, slots lógicos), S77D2 (particiones, DCS) |
| Avanzado | S75D3 (JSONB, `oracle_fdw`, migración desde Oracle) |

---

## 8. Referencias

- [Documentación de PostgreSQL (versión actual)](https://www.postgresql.org/docs/current/)
- [PostgreSQL — Release Notes](https://www.postgresql.org/docs/release/)
- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- [Patroni — documentación](https://patroni.readthedocs.io/)
- [pgBackRest — User Guide](https://pgbackrest.org/user-guide.html)
