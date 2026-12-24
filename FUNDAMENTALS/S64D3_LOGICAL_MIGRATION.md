# Semana 64 · Día 3 — Cloud, migraciones y seguridad empresarial: Logical migration

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Migraciones con replicación lógica en PostgreSQL: cambio de versión mayor y de plataforma con parada mínima
> **Tecnologías:** Replicación lógica nativa de PostgreSQL (origen 10+; funciones de versiones recientes: filtros de filas y columnas desde 15, `pg_createsubscriber` desde 17, slots lógicos en standbys y *failover slots* desde 16/17), pgcopydb, pglogical, AWS DMS, RDS Blue/Green, Azure DMS.

---

## 1. Introducción

### 1.1 Definición

Una **migración lógica** traslada una base de datos replicando sus **cambios a nivel de filas** (decodificados del WAL) desde el origen hacia un destino que puede tener **otra versión mayor, otra plataforma, otra arquitectura, otro sistema operativo o otra configuración física**. Consta de una **carga inicial** (copia de los datos existentes) y una **replicación continua** (*CDC*, *change data capture*) que mantiene el destino al día mientras el origen sigue en servicio, de modo que el **corte** solo requiere detener las escrituras unos minutos (o segundos) para aplicar los últimos cambios y redirigir las aplicaciones.

### 1.2 Propósito

- **Minimizar la parada** en actualizaciones mayores y migraciones de plataforma de bases de datos grandes.
- **Cambiar de plataforma** cuando la replicación física no es posible (otra versión, nube gestionada, otra arquitectura, otro glibc).
- **Reorganizar** durante la migración (cambiar codificación, collation, particionamiento, consolidar o separar bases de datos).
- **Disponer de vuelta atrás** mediante replicación inversa tras el corte.

### 1.3 Importancia y contexto

La replicación lógica se estudió en S45 (publicaciones, suscripciones, DDL, conflictos). Aquí se aplica como **herramienta de migración**: el día 1 la situó entre los métodos y el día 2 mostró `pg_upgrade`, más rápido de preparar pero ligado al mismo servidor y con parada de minutos. La migración lógica es la base de RDS Blue/Green, de DMS y de muchas migraciones a la nube y a Kubernetes.

---

## 2. Fundamentos y conceptos

### 2.1 Componentes

| Componente | Lado | Función |
|---|---|---|
| **`wal_level = logical`** | Origen | El WAL incluye la información necesaria para decodificar cambios |
| **Publicación** (`CREATE PUBLICATION`) | Origen | Conjunto de tablas (y operaciones) cuyos cambios se publican |
| **Slot de replicación lógica** | Origen | Retiene el WAL necesario y registra hasta dónde ha confirmado el suscriptor |
| **Suscripción** (`CREATE SUBSCRIPTION`) | Destino | Se conecta al origen, hace la carga inicial y aplica los cambios |
| **Trabajadores** | Destino | *apply worker* (cambios continuos) y *tablesync workers* (copia inicial en paralelo por tablas) |
| **Identidad de réplica** | Origen | Cómo se identifican las filas en UPDATE/DELETE: clave primaria (por defecto), índice único, o `FULL` (toda la fila, costoso) |

### 2.2 Qué se replica y qué no

| Se replica | **No** se replica |
|---|---|
| INSERT, UPDATE, DELETE, TRUNCATE de las tablas publicadas | **DDL** (cambios de esquema): crear el esquema en el destino y congelar cambios durante la migración |
| — | **Secuencias** (sus valores): sincronizarlas en el corte |
| — | **Objetos grandes** (`pg_largeobject`) |
| — | Vistas materializadas (se refrescan en el destino) |
| — | Tablas `UNLOGGED` y temporales |
| — | Roles, privilegios, configuración (`pg_dumpall --globals-only`, IaC) |

### 2.3 Fases de una migración lógica

```text
 1. Preparación del origen    wal_level=logical (reinicio), slots/senders suficientes, PK en todas las tablas
 2. Esquema en el destino     pg_dump --schema-only (sin índices secundarios opcionalmente) + roles
 3. Publicación y suscripción CREATE PUBLICATION ... ; CREATE SUBSCRIPTION ... (copy_data = true)
 4. Carga inicial             tablesync workers copian cada tabla (COPY) en paralelo
 5. Puesta al día             el apply worker aplica los cambios acumulados; el lag baja a segundos
 6. Validación continua       recuentos, sumas de control, pruebas de lectura de las aplicaciones en el destino
 7. Corte                     detener escrituras → lag 0 → sincronizar secuencias → redirigir aplicaciones
 8. Vuelta atrás preparada    replicación inversa destino → origen durante un periodo
 9. Limpieza                  eliminar suscripción/publicación/slots; retirar el origen
```

---

## 3. Arquitectura

### 3.1 Topología de migración con vuelta atrás

```text
 ANTES DEL CORTE
   Aplicaciones ──► ORIGEN (PG 13, servidor)  ──publicación pub_migra──► DESTINO (PG 17, nube)
                                              slot lógico "migra"          suscripción sub_migra
                                                                           (solo lectura para pruebas)
 DESPUÉS DEL CORTE (con vuelta atrás)
   Aplicaciones ──► DESTINO (PG 17) ──publicación pub_retorno──► ORIGEN (PG 13)
                                                                  suscripción sub_retorno (copy_data = false)
   Si hay que volver: detener escrituras en el destino, lag 0, secuencias, redirigir al origen.
```

La replicación inversa debe prepararse **antes** del corte (con `copy_data = false`, ya que ambos tienen los mismos datos en ese momento) y activarse justo después de redirigir las aplicaciones, para que el origen reciba todos los cambios hechos en el destino.

### 3.2 Carga inicial de bases de datos muy grandes

| Técnica | Descripción |
|---|---|
| Paralelismo de sincronización | `max_sync_workers_per_subscription` (y `max_logical_replication_workers`, `max_worker_processes`) en el destino |
| Crear índices secundarios **después** de la carga | Esquema sin índices secundarios → carga más rápida → crear índices (en paralelo) antes de la puesta al día final |
| Varias publicaciones/suscripciones | Repartir tablas grandes entre varias suscripciones para más paralelismo (cada una con su slot) |
| **`pg_createsubscriber`** (PG 17+) | Convierte una **réplica física** (misma versión) en suscriptor lógico sin copiar los datos de nuevo: útil para cambiar luego de versión con `pg_upgrade` en el destino o para dividir bases de datos |
| **pgcopydb** | Copia en paralelo (incluso de tablas grandes por partes), crea índices concurrentemente y sigue con CDC |
| Herramientas de proveedores | DMS con carga completa en paralelo + CDC |

### 3.3 Requisitos y limitaciones

| Requisito / limitación | Impacto |
|---|---|
| **Clave primaria** (o identidad de réplica) en las tablas con UPDATE/DELETE | Sin ella, UPDATE/DELETE fallan en el origen tras publicar la tabla, o se usa `REPLICA IDENTITY FULL` (costoso) |
| **`wal_level = logical`** | Requiere reinicio del origen; aumenta ligeramente el volumen de WAL |
| **Slots** retienen WAL | Un suscriptor parado o lento llena el disco del origen (`max_slot_wal_keep_size` como límite, S44D3) |
| **DDL congelado** | Cambios de esquema durante la migración deben aplicarse manualmente en ambos lados en el orden correcto |
| **Secuencias** | Sincronización explícita en el corte |
| **Conflictos** en el destino (filas existentes, restricciones) | Detienen la aplicación de cambios: el destino debe ser de solo lectura para las aplicaciones hasta el corte |
| **Transacciones grandes** | Se transmiten al confirmar (salvo *streaming* de transacciones en curso: opción `streaming` de la suscripción) |
| Origen en servicio gestionado | Parámetro específico (`rds.logical_replication`, `azure.replication_support`/`wal_level` en Flexible Server) y roles (`rds_replication`) |

---

## 4. Funcionamiento interno

### 4.1 Decodificación lógica

1. El origen escribe el WAL normalmente (con información adicional por `wal_level = logical`).
2. El **walsender** del slot lógico **decodifica** el WAL con el plugin de salida (`pgoutput` para la replicación nativa), reconstruye las transacciones y envía las **confirmadas**, en orden de confirmación.
3. El **apply worker** del destino aplica los cambios como operaciones normales (con los disparadores en modo réplica).
4. El destino confirma la posición aplicada; el slot avanza y el WAL anterior puede reciclarse.

### 4.2 Carga inicial y consistencia

- Para cada tabla, un *tablesync worker* crea un slot temporal (o una instantánea exportada), copia la tabla con `COPY` y después aplica los cambios ocurridos durante la copia hasta alcanzar al apply worker.
- La consistencia entre tablas se alcanza cuando todas las tablas están en estado `r` (*ready*) en `pg_subscription_rel` y el lag es cero.

### 4.3 Medición del retraso

| Vista / función | Lado | Información |
|---|---|---|
| `pg_replication_slots` (`confirmed_flush_lsn`) | Origen | Hasta dónde confirmó el suscriptor; WAL retenido |
| `pg_stat_replication` (walsender lógico) | Origen | Estado del envío, lag |
| `pg_stat_subscription` | Destino | Último LSN recibido/aplicado, tiempos |
| `pg_subscription_rel` | Destino | Estado de cada tabla (`i` inicializando, `d` copiando datos, `s`/`r` sincronizada/lista) |
| `pg_stat_subscription_stats` (PG 15+) | Destino | Errores de aplicación y de sincronización |

### 4.4 Sincronización de secuencias en el corte

Con las escrituras detenidas y el lag a cero, se leen los valores actuales de las secuencias en el origen y se fijan en el destino (`setval`), con un margen opcional. Las columnas `IDENTITY` también se basan en secuencias.

---

## 5. Conceptos técnicos importantes

### 5.1 Ventajas y costes

| Ventajas | Costes / riesgos |
|---|---|
| Parada de segundos o minutos | Preparación más laboriosa que `pg_upgrade` |
| Cualquier versión de destino ≥ origen (y destinos gestionados) | Requisitos (PK, `wal_level`, DDL congelado, secuencias, objetos grandes) |
| Cambios de plataforma, arquitectura, glibc, codificación, particionamiento | Carga adicional en el origen (decodificación) y WAL retenido |
| Pruebas de lectura en el destino antes del corte | Volúmenes de escritura muy altos pueden superar la capacidad de aplicación |
| Vuelta atrás con replicación inversa | Complejidad del corte (secuencias, conflictos, orden) |
| Índices reconstruidos (sin *bloat* ni problemas de collation heredados) | Duración de la carga inicial |

### 5.2 Herramientas

| Herramienta | Uso |
|---|---|
| **Replicación lógica nativa** | Control total, sin dependencias |
| **pgcopydb** | Copia inicial muy rápida y CDC, ideal para bases de datos grandes homogéneas |
| **pglogical** | Orígenes antiguos (anteriores a 10) o funciones de filtrado avanzadas |
| **AWS DMS** | Hacia RDS/Aurora (y heterogéneas), con validación de datos y gestión de tareas |
| **RDS/Aurora Blue/Green** | Actualizaciones mayores dentro de RDS con switchover gestionado (S61D4) |
| **Azure DMS / servicio de migración** | Hacia Flexible Server en modo *online* |
| **Operadores** (CloudNativePG: suscripciones declarativas, importación) | Hacia Kubernetes (S59D2) |

### 5.3 Rendimiento de la aplicación de cambios

- El apply worker aplica las transacciones **en serie** (con paralelismo para transacciones grandes en streaming en versiones recientes, `streaming = parallel`): una carga de escritura muy alta y repartida en muchas transacciones pequeñas puede generar lag creciente.
- Medidas: dividir tablas en varias suscripciones, índices adecuados en el destino (las búsquedas por clave primaria para UPDATE/DELETE deben ser eficientes), recursos suficientes en el destino, `synchronous_commit = off` en la suscripción durante la puesta al día (con su compromiso de durabilidad).

### 5.4 Seguridad

- Usuario de replicación dedicado con el atributo `REPLICATION` (o el rol equivalente del servicio) y `SELECT` sobre las tablas publicadas.
- Conexión con **TLS** (`sslmode=verify-full`) entre origen y destino; la cadena de conexión de la suscripción (con la contraseña) se guarda en `pg_subscription` (visible solo para roles privilegiados): usar un usuario específico y rotar la contraseña al terminar.
- `pg_hba.conf` del origen con una regla específica para la IP del destino.
- Retirar publicaciones, slots y permisos al finalizar.

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación del origen (PostgreSQL 13 autogestionado)

```sql
-- postgresql.conf (requiere reinicio): wal_level = logical; max_replication_slots >= 10; max_wal_senders >= 10
-- Limitar el WAL retenido por slots para no llenar el disco si el destino se detiene (PG 13+)
ALTER SYSTEM SET max_slot_wal_keep_size = '200GB';
SELECT pg_reload_conf();

-- Usuario de replicación
CREATE ROLE migra_repl WITH LOGIN REPLICATION PASSWORD '...';
GRANT USAGE ON SCHEMA erp TO migra_repl;
GRANT SELECT ON ALL TABLES IN SCHEMA erp TO migra_repl;

-- Tablas sin clave primaria: añadir PK o definir una identidad de réplica
ALTER TABLE erp.log_eventos REPLICA IDENTITY USING INDEX log_eventos_uk;   -- índice único sobre columnas NOT NULL

-- Publicación
CREATE PUBLICATION pub_migra FOR TABLES IN SCHEMA erp;                    -- PG 15+; en PG 13: FOR ALL TABLES o lista de tablas
```

**Qué representa:** el origen preparado: decodificación lógica activada, un límite de WAL retenido (protege al origen a costa de invalidar el slot si se supera), usuario con privilegios mínimos, identidad de réplica para las tablas sin clave primaria y la publicación. La sintaxis `FOR TABLES IN SCHEMA` requiere PostgreSQL 15 en el origen; en versiones anteriores se usa `FOR ALL TABLES` o la lista de tablas.

### 6.2 Destino: esquema, suscripción y seguimiento

```bash
pg_dumpall -h origen -U postgres --globals-only --no-role-passwords > globales.sql   # destino gestionado: sin contraseñas
pg_dump -h origen -U postgres -d erp --schema-only --no-owner -f esquema.sql
psql -h destino -U dba_admin -d postgres -f globales.sql
psql -h destino -U dba_admin -d erp -f esquema.sql
```

```sql
-- En el destino (PostgreSQL 17)
CREATE SUBSCRIPTION sub_migra
  CONNECTION 'host=origen.interno.example.com port=5432 dbname=erp user=migra_repl password=... sslmode=verify-full'
  PUBLICATION pub_migra
  WITH (copy_data = true, streaming = on, binary = true);

-- Estado de la carga inicial por tabla
SELECT srrelid::regclass AS tabla, srsubstate FROM pg_subscription_rel ORDER BY srsubstate, tabla;

-- Retraso y errores
SELECT subname, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;
SELECT subname, apply_error_count, sync_error_count FROM pg_stat_subscription_stats;
```

```sql
-- En el origen: WAL retenido por el slot de la suscripción
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS pendiente
FROM   pg_replication_slots WHERE slot_type = 'logical';
```

**Qué representa:** el esquema se crea antes (la replicación no trasmite DDL), la suscripción hace la carga inicial y después aplica los cambios continuamente; el seguimiento combina el estado por tabla, el retraso, los errores y el WAL retenido en el origen. `binary = true` acelera la transferencia cuando los tipos son compatibles entre versiones.

### 6.3 Sincronización de secuencias en el corte

```bash
# Con escrituras detenidas en el origen y lag = 0: generar setval para todas las secuencias
psql -h origen -U postgres -d erp -XAt <<'SQL' > secuencias.sql
SELECT format('SELECT setval(%L, %s, true);',
              quote_ident(schemaname) || '.' || quote_ident(sequencename),
              coalesce(last_value, 1) + 1000)                -- margen de seguridad
FROM   pg_sequences;
SQL
psql -h destino -U dba_admin -d erp -X -v ON_ERROR_STOP=1 -f secuencias.sql
```

**Qué representa:** el paso que más a menudo se olvida: sin él, las primeras inserciones en el destino fallarían por claves duplicadas. El margen evita colisiones si alguna escritura tardía llegó al origen. La vista `pg_sequences` existe desde PostgreSQL 10.

### 6.4 Corte con vuelta atrás preparada

```sql
-- 0. (Preparado antes) En el ORIGEN, suscripción inversa creada deshabilitada:
--    CREATE SUBSCRIPTION sub_retorno CONNECTION '...destino...' PUBLICATION pub_retorno
--      WITH (copy_data = false, enabled = false, create_slot = false, slot_name = 'retorno');
--    En el DESTINO: CREATE PUBLICATION pub_retorno FOR TABLES IN SCHEMA erp;
--                   SELECT pg_create_logical_replication_slot('retorno', 'pgoutput');   -- en el momento del corte

-- 1. ORIGEN: bloquear nuevas escrituras y cerrar sesiones de aplicación
ALTER DATABASE erp SET default_transaction_read_only = on;
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'erp' AND usename LIKE 'app_%';

-- 2. Comprobar lag 0: LSN actual del origen = confirmed_flush_lsn del slot
SELECT pg_current_wal_lsn(), confirmed_flush_lsn FROM pg_replication_slots WHERE slot_name = 'sub_migra';

-- 3. DESTINO: secuencias (6.3), desactivar la suscripción de migración
ALTER SUBSCRIPTION sub_migra DISABLE;

-- 4. DESTINO: crear el slot de retorno AHORA (antes de abrir escrituras) y, en el ORIGEN, habilitar la suscripción inversa
SET default_transaction_read_only = off;          -- en el origen: una sesión nueva hereda el solo lectura del paso 1
ALTER SUBSCRIPTION sub_retorno ENABLE;            -- ejecutado en el origen
-- (la suscripción aplica cambios aunque la base de datos siga en solo lectura para las sesiones nuevas)

-- 5. Redirigir las aplicaciones al destino (DNS/configuración) y pruebas de humo

-- 6. ORIGEN: retirar el solo lectura solo si hay que volver atrás, con las escrituras del destino ya detenidas
--    SET default_transaction_read_only = off;
--    ALTER DATABASE erp SET default_transaction_read_only = off;
```

**Qué representa:** el orden importa: el slot de retorno se crea en el destino **antes** de que reciba la primera escritura de las aplicaciones, de modo que la suscripción inversa (sin copia inicial) recibe todos los cambios posteriores; si hay que volver atrás, el origen está al día. Es un procedimiento delicado: ensayarlo completo, incluida la vuelta atrás. El parámetro `default_transaction_read_only` a nivel de base de datos afecta solo a las sesiones nuevas: por eso los pasos 4 y 6 empiezan con un `SET` en la propia sesión, sin el cual `ALTER SUBSCRIPTION` y `ALTER DATABASE` fallarían con `cannot execute ... in a read-only transaction`.

### 6.5 `pg_createsubscriber`: de réplica física a suscriptor lógico (PG 17+)

```bash
# Réplica física del primario (misma versión, por ejemplo 17), detenida
pg_createsubscriber -D /var/lib/pgsql/17/replica \
  -P "host=primario dbname=erp user=postgres" \
  -d erp --publication pub_div --subscription sub_div --dry-run
# Sin --dry-run: crea publicación, slot y suscripción y convierte la réplica en un servidor independiente
# que sigue recibiendo cambios por replicación lógica.
```

**Qué representa:** evita la carga inicial por `COPY` en bases de datos muy grandes: la réplica física ya tiene los datos; se transforma en suscriptor lógico. Útil para dividir una base de datos o como paso previo a una actualización (convertir y después actualizar el destino con `pg_upgrade`, conservando las suscripciones en versiones 17+). Opciones según versión.

---

## 7. Migración lógica en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Mecanismo nativo | Publicaciones/suscripciones (decodificación del WAL) | — (Streams retirado); **GoldenGate** (producto con licencia) |
| Herramientas | pgcopydb, pglogical, DMS, Blue/Green | GoldenGate, ZDM (modo lógico con GoldenGate + Data Pump), OCI Database Migration, DMS |
| Carga inicial | `COPY` por tablas / pgcopydb | Data Pump (con SCN de consistencia) |
| Requisitos | PK/identidad de réplica, `wal_level=logical` | Registro suplementario (*supplemental logging*), ARCHIVELOG |
| Heterogénea | DMS (PostgreSQL ↔ otros motores) | GoldenGate, DMS (Oracle → PostgreSQL) |

---

## 8. Enfoque profesional DBA

- **Usar la migración lógica** cuando la parada debe ser mínima o el destino no admite métodos físicos.
- **Preparar el origen**: `wal_level`, slots, límite de WAL retenido, identidad de réplica, usuario dedicado, TLS.
- **Congelar el DDL** durante la migración y crear el esquema en el destino con antelación (índices secundarios tras la carga si conviene).
- **Supervisar** estado por tabla, retraso, errores y WAL retenido; validar contenido antes del corte.
- **Corte ensayado**: escrituras detenidas, lag cero, **secuencias**, redirección, **replicación inversa** preparada.
- **Limpiar** slots, publicaciones, suscripciones y credenciales al terminar.

---

## 9. Consideraciones técnicas

- **No replica DDL, secuencias ni objetos grandes**.
- **Las tablas sin identidad de réplica** bloquean UPDATE/DELETE una vez publicadas.
- **Un slot abandonado** retiene WAL y puede llenar el disco del origen.
- **Los conflictos** en el destino detienen la replicación.
- **Las transacciones grandes** y cargas de escritura muy altas aumentan el retraso.
- **La replicación inversa** requiere crear el slot antes de las primeras escrituras en el destino.
- **Las funciones** (`FOR TABLES IN SCHEMA`, filtros, `pg_createsubscriber`, streaming paralelo) dependen de la versión.

---

## 10. Resumen conceptual

- La **migración lógica** combina **carga inicial** y **replicación continua de cambios** para cambiar de versión o plataforma con **parada mínima**.
- Componentes: **`wal_level=logical`**, **publicación**, **slot lógico**, **suscripción**, trabajadores de aplicación y sincronización, **identidad de réplica**.
- **No se replican**: DDL, **secuencias**, objetos grandes, vistas materializadas, roles/configuración.
- Fases: preparación → esquema → publicación/suscripción → carga → puesta al día → validación → **corte** (escrituras detenidas, lag 0, **secuencias**, redirección) → **replicación inversa** → limpieza.
- Herramientas: nativa, **`pg_createsubscriber`** (17+), **pgcopydb**, pglogical, **DMS**, **Blue/Green**, operadores.

---

## 11. Referencias y documentación

- [PostgreSQL — Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [PostgreSQL — CREATE PUBLICATION](https://www.postgresql.org/docs/current/sql-createpublication.html)
- [PostgreSQL — CREATE SUBSCRIPTION](https://www.postgresql.org/docs/current/sql-createsubscription.html)
- [PostgreSQL — Logical Replication: Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html)
- [PostgreSQL — pg_createsubscriber](https://www.postgresql.org/docs/current/app-pgcreatesubscriber.html)
- [PostgreSQL — Replication configuration (max_slot_wal_keep_size, logical replication workers)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [pgcopydb](https://pgcopydb.readthedocs.io/)
- [AWS — Amazon RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
