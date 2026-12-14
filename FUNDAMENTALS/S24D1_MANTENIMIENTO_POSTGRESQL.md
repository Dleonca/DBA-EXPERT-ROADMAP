# Mantenimiento de PostgreSQL: programa y tareas

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las operaciones concretas de mantenimiento se estudian por separado: `VACUUM` y autovacuum en [S17D4](S17D4_VACUUM.md) y [S17D5](S17D5_AUTOVACUUM.md), con su ampliación en [S24D3](S24D3_VACUUM_AVANZADO.md); la reconstrucción de índices en [S24D2](S24D2_REINDEX.md); la hinchazón en [S24D4](S24D4_BLOAT.md); los registros en [S15D4](S15D4_LOGS.md) y [S24D5](S24D5_LOGS.md); la programación de trabajos en [S22D5](S22D5_JOBS.md). Este documento estudia el **mantenimiento como programa**: qué necesita un clúster de PostgreSQL para funcionar a largo plazo; la **clasificación** de las tareas (automáticas, periódicas, por evento); las tareas que no cubren `VACUUM` ni autovacuum (**estadísticas** tras cargas, **secuencias** y tipos que se agotan, **edad de XID y MultiXact**, **integridad** con `amcheck` y sumas de verificación, **versiones de intercalación** tras cambios de `glibc`/ICU, **extensiones**, **actualizaciones menores**, **particiones**, **espacio** y **configuración**); el **calendario** y las **ventanas**; la **preparación** y el control del impacto de una intervención; la **verificación** posterior; y la **documentación** (procedimientos, registro de intervenciones, comprobaciones de salud). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL automatiza una parte importante de su mantenimiento: autovacuum limpia versiones muertas, congela tuplas y recopila estadísticas; el *checkpointer* y el *background writer* gestionan la escritura; el WAL se recicla solo. Esto lleva a veces a pensar que "no necesita mantenimiento". La experiencia de producción demuestra lo contrario:

- Autovacuum con la configuración por defecto **no da abasto** en tablas grandes o muy modificadas.
- Las estadísticas quedan **desactualizadas** tras cargas masivas hasta que autovacuum las recoge.
- Una columna `integer` usada como clave **se agota** a los 2 147 483 647 valores.
- Una actualización del sistema operativo cambia las reglas de **intercalación** y deja índices inconsistentes.
- Las réplicas, los *slots* y las transacciones olvidadas **retienen** la limpieza.
- Los parches menores con correcciones de seguridad y de corrupción se acumulan sin aplicar.

El **mantenimiento** es un **programa** continuo: un conjunto de tareas con su frecuencia, su responsable, su procedimiento, su verificación y su registro. El DBA lo diseña, lo automatiza donde puede y lo revisa.

---

## 2. Fundamentos y conceptos

### 2.1. Clasificación de las tareas

| Tipo | Ejemplos | Quién las ejecuta |
| --- | --- | --- |
| **Automáticas** | Autovacuum, autoanalyze, *checkpoints*, reciclado de WAL | El servidor (con configuración y vigilancia del DBA) |
| **Periódicas** | `VACUUM`/`ANALYZE` adicionales, `REINDEX` de índices hinchados, verificación de integridad, revisión de secuencias, gestión de particiones, limpieza de archivos, revisión de cuentas | Trabajos programados ([S22D5](S22D5_JOBS.md)) |
| **Por evento** | `ANALYZE` tras una carga, `VACUUM (FREEZE)` tras una carga inicial, `REINDEX` tras un cambio de intercalación, actualización de extensiones tras un cambio de versión, revisión tras un incidente | Procedimientos del DBA o integrados en los procesos de carga y despliegue |
| **De ciclo de vida** | Actualizaciones menores (trimestrales), actualizaciones mayores (anuales o según soporte), renovación de certificados, revisión de capacidad | Planificación |

### 2.2. Tareas que van más allá de autovacuum

| Área | Tarea | Por qué |
| --- | --- | --- |
| **Estadísticas** | `ANALYZE` explícito tras cargas o cambios masivos; estadísticas extendidas para columnas correlacionadas ([S13D2](S13D2_ESTADISTICAS.md)) | Autoanalyze se dispara por umbral y puede llegar tarde; las tablas particionadas **padre** no se analizan automáticamente |
| **Secuencias y claves** | Vigilar el porcentaje usado de las secuencias y de las columnas `integer`/`smallint` usadas como identificadores | Agotamiento: `nextval: reached maximum value of sequence` o desbordamiento del tipo |
| **Edad de XID y MultiXact** | Vigilar `age(datfrozenxid)` y `mxid_age(datminmxid)`; congelamientos planificados | Reinicio circular ([S17D4](S17D4_VACUUM.md), sección 2.4) |
| **Horizonte de limpieza** | Revisar *slots* de replicación inactivos, transacciones preparadas, sesiones `idle in transaction` | Bloquean `VACUUM` ([S22D3](S22D3_SESIONES.md)) |
| **Integridad** | `amcheck` (`bt_index_check`, `verify_heapam`), sumas de verificación de datos, `pg_amcheck` | Detectar corrupción antes de que se propague a las copias |
| **Intercalación** | Detectar cambios de versión de la intercalación (`glibc`, ICU) y reconstruir los índices afectados | Índices sobre texto con un orden distinto del que se usó al crearlos: resultados incorrectos y duplicados en claves únicas ([S24D2](S24D2_REINDEX.md)) |
| **Extensiones** | `ALTER EXTENSION ... UPDATE` tras instalar nuevas versiones de los paquetes | El paquete nuevo no actualiza los objetos SQL de la extensión en cada base |
| **Versiones** | Aplicar versiones menores | Correcciones de errores, de seguridad y de corrupción; no cambian el formato de los datos ([S14D1](S14D1_INSTALACION_AVANZADA.md)) |
| **Particiones** | Crear las futuras, desconectar y archivar o eliminar las antiguas | Evitar inserciones fallidas o en la partición por defecto; aplicar la retención |
| **Espacio** | Vigilar volúmenes de datos, WAL, registros, temporales; tendencias de crecimiento | Evitar llenados ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), sección 5.2) |
| **Configuración** | Revisar parámetros tras cambios de carga o de hardware; revisar `pg_hba.conf` | Deriva de la configuración |
| **Seguridad** | Revisar roles, privilegios, contraseñas (MD5 → SCRAM), certificados ([S16D5](S16D5_AUTENTICACION_SSL.md)) | Higiene de seguridad |
| **Copias** | Verificar copias y pruebas de restauración periódicas | Una copia no probada no es una copia |
| **Registros** | Revisión periódica y rotación ([S24D5](S24D5_LOGS.md)) | Detección temprana |

### 2.3. Intercalaciones: un riesgo de mantenimiento específico

| Aspecto | Detalle |
| --- | --- |
| Problema | Las intercalaciones del proveedor `libc` dependen de la biblioteca `glibc` del sistema; una actualización mayor de `glibc` (el caso conocido es la 2.28) cambió el orden de muchos caracteres |
| Efecto | Los índices B-tree sobre columnas de texto quedan ordenados según las reglas antiguas: búsquedas que no encuentran filas existentes, restricciones únicas que admiten duplicados |
| Detección | PostgreSQL registra la versión de la intercalación (`pg_collation.collversion`, `pg_database.datcollversion` en 15+) y advierte al conectar si no coincide (`WARNING: database "x" has a collation version mismatch`) |
| Corrección | `REINDEX` de los índices afectados y, después, `ALTER DATABASE ... REFRESH COLLATION VERSION` (15+) o `ALTER COLLATION ... REFRESH VERSION` |
| Prevención | Mantener la misma versión de `glibc` en primario y réplicas; planificar las actualizaciones del SO como cambios de base de datos; considerar intercalaciones ICU o el proveedor `builtin` (17+) ([S14D3](S14D3_INITDB.md)) |

### 2.4. Agotamiento de secuencias y tipos

| Tipo | Máximo |
| --- | --- |
| `smallint` | 32 767 |
| `integer` | 2 147 483 647 |
| `bigint` | 9 223 372 036 854 775 807 |

Una secuencia es `bigint` por defecto, pero la **columna** puede ser `integer` (o la secuencia puede crearse `AS integer`): el error llega al insertar. Cambiar el tipo de una columna grande a `bigint` reescribe la tabla y sus índices: debe planificarse **con mucha antelación** (meses), con técnicas en línea si la tabla es grande (columna nueva, rellenado por lotes, cambio en una ventana breve).

---

## 3. Arquitectura y componentes

### 3.1. Calendario de mantenimiento orientativo

| Frecuencia | Tareas |
| --- | --- |
| **Continua** (monitoreo) | Autovacuum en curso y retrasos, edad de XID, horizonte, espacio, errores en los registros, replicación, copias |
| **Diaria** | Revisión de alertas y de errores; verificación de la copia del día; `ANALYZE` tras las cargas nocturnas (integrado en el proceso de carga) |
| **Semanal** | Informe de pgBadger; revisión de tablas con más filas muertas y de autovacuum; secuencias por encima de un umbral; trabajos fallidos |
| **Mensual** | Estimación de hinchazón y `REINDEX CONCURRENTLY` donde proceda; verificación de integridad con `amcheck` (o por rotación de tablas); gestión de particiones; revisión de roles y privilegios; tendencias de capacidad |
| **Trimestral** | Actualización menor (tras pruebas); prueba de restauración completa; revisión de configuración; renovación de certificados próximos a caducar |
| **Anual / según soporte** | Planificación de la actualización mayor (cada versión tiene cinco años de soporte); revisión de la arquitectura y de la capacidad |

### 3.2. Componentes de un programa de mantenimiento

| Componente | Contenido |
| --- | --- |
| **Inventario** | Clústeres, bases, versiones, extensiones, tamaños, criticidad, responsables |
| **Procedimientos** (*runbooks*) | Paso a paso de cada tarea, con comprobaciones previas, órdenes, verificación y vuelta atrás |
| **Automatización** | Trabajos programados idempotentes con registro ([S22D5](S22D5_JOBS.md)) |
| **Ventanas** | Acordadas con el negocio para las tareas con impacto |
| **Registro de intervenciones** | Qué se hizo, cuándo, quién, con qué resultado (y el número de cambio) |
| **Comprobación de salud** | Conjunto de consultas que resumen el estado del clúster |
| **Indicadores** | Edad máxima de XID, hinchazón estimada, retraso de autovacuum, éxito de las copias, tiempo desde la última versión menor |

---

## 4. Funcionamiento interno

### 4.1. Preparación de una intervención con impacto

| Paso | Detalle |
| --- | --- |
| 1. Objetivo y alcance | Qué se va a hacer y por qué (por ejemplo, reconstruir los índices hinchados de tres tablas) |
| 2. Estimación | Duración (prueba en un entorno con datos reales), espacio adicional (reescrituras: el tamaño del objeto), WAL generado (impacto en réplicas y archivado) |
| 3. Bloqueos | Qué bloqueos toma cada operación y durante cuánto tiempo ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| 4. Comprobaciones previas | Copia reciente válida, espacio libre, replicación al día, sin transacciones largas, sin otros trabajos en la ventana |
| 5. Control del impacto | `lock_timeout` para no encolar a los usuarios detrás de un bloqueo; operaciones `CONCURRENTLY`; límites de coste o de E/S; ejecutar por partes |
| 6. Ejecución | Con registro (`\timing`, salida guardada, `application_name`) |
| 7. Verificación | Resultado esperado, sin objetos inválidos (índices `indisvalid = false`), replicación al día, rendimiento normal |
| 8. Registro | Intervención documentada |

### 4.2. Por qué `lock_timeout` es imprescindible en el mantenimiento

Una operación que necesita un bloqueo fuerte (por ejemplo, `ALTER TABLE` o el paso final de `REINDEX CONCURRENTLY`) espera en la cola de bloqueos si hay una transacción larga usando la tabla; mientras espera, **todas** las consultas posteriores sobre la tabla se encolan detrás de ella, aunque solo quieran leer. Con `lock_timeout`, la operación desiste a los pocos segundos y puede reintentarse, en lugar de bloquear la aplicación ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 3.2).

---

## 5. Conceptos técnicos importantes

### 5.1. Comprobación de salud (*health check*)

| Indicador | Consulta base | Umbral orientativo |
| --- | --- | --- |
| Edad de XID por base | `age(datfrozenxid)` en `pg_database` | Alerta por encima de 500–800 millones (según `autovacuum_freeze_max_age`) |
| Edad de MultiXact | `mxid_age(datminmxid)` | Igual criterio |
| Transacción más antigua | `min(xact_start)` en `pg_stat_activity` | Minutos (OLTP) |
| *Slots* inactivos | `pg_replication_slots WHERE NOT active` | Ninguno sin justificar |
| Transacciones preparadas | `pg_prepared_xacts` | Ninguna antigua |
| Tablas con más filas muertas | `pg_stat_user_tables` | Proporción y última limpieza |
| Índices inválidos | `pg_index WHERE NOT indisvalid` | Ninguno |
| Secuencias cerca del máximo | `pg_sequences` (`last_value` frente a `max_value`) y tipo de la columna | > 50–70 % |
| Desajuste de intercalación | `datcollversion` frente a `pg_database_collation_actual_version(oid)` (15+) | Ninguno |
| Extensiones desactualizadas | `pg_extension` frente a `pg_available_extensions.default_version` | Ninguna |
| Archivado | `pg_stat_archiver.failed_count` y `last_failed_time` | Sin fallos recientes |
| Espacio | Tamaños y volúmenes | Según capacidad |

### 5.2. Mantenimiento en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 25) |
| --- | --- | --- |
| Limpieza de versiones | `VACUUM`/autovacuum (imprescindible) | No existe (el *undo* caduca) |
| Estadísticas automáticas | Autoanalyze por umbral | Tarea automática en ventanas de mantenimiento |
| Riesgo de reinicio de identificadores | XID y MultiXact (32 bits) | SCN de 48 bits; sin congelamiento |
| Reconstrucción de índices | Necesaria con más frecuencia (sin fusión de páginas B-tree) | Raramente necesaria |
| Intercalaciones del SO | Riesgo con `libc` | Oracle usa sus propias reglas lingüísticas |
| Planificador | Externo | Scheduler integrado |
| Parches | Versiones menores acumulativas | RU trimestrales + `datapatch` ([S18D1](S18D1_INSTALACION_INSTANCIAS.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Edad de XID y MultiXact por base

```sql
SELECT datname, age(datfrozenxid) AS edad_xid, mxid_age(datminmxid) AS edad_mxid,
       ROUND(100.0 * age(datfrozenxid) / current_setting('autovacuum_freeze_max_age')::int, 1) AS pct_hasta_vacio_forzado
FROM   pg_database ORDER BY age(datfrozenxid) DESC;
```

### 6.2. Secuencias y columnas cerca de su máximo

```sql
SELECT s.schemaname, s.sequencename, s.data_type, s.last_value, s.max_value,
       ROUND(100.0 * s.last_value / s.max_value, 2) AS pct_secuencia,
       format_type(a.atttypid, a.atttypmod) AS tipo_columna,
       ROUND(100.0 * s.last_value / CASE format_type(a.atttypid, a.atttypmod)
                                      WHEN 'integer' THEN 2147483647 WHEN 'smallint' THEN 32767
                                      ELSE s.max_value END, 2) AS pct_columna
FROM   pg_sequences s
LEFT   JOIN pg_depend d ON d.objid = format('%I.%I', s.schemaname, s.sequencename)::regclass
                       AND d.classid = 'pg_class'::regclass AND d.refclassid = 'pg_class'::regclass AND d.deptype IN ('a', 'i')
LEFT   JOIN pg_attribute a ON a.attrelid = d.refobjid AND a.attnum = d.refobjsubid
WHERE  s.last_value IS NOT NULL
ORDER  BY pct_columna DESC NULLS LAST LIMIT 20;
```

### 6.3. Desajuste de intercalación (15+)

```sql
SELECT datname, datcollversion, pg_database_collation_actual_version(oid) AS version_actual
FROM   pg_database
WHERE  datcollversion IS DISTINCT FROM pg_database_collation_actual_version(oid);
```

```sql
-- En cada base afectada, tras reconstruir los índices sobre texto:
REINDEX DATABASE CONCURRENTLY erp;           -- o solo los índices afectados (ver S24D2)
ALTER DATABASE erp REFRESH COLLATION VERSION;
```

### 6.4. Extensiones con versión pendiente

```sql
SELECT e.extname, e.extversion AS instalada, a.default_version AS disponible
FROM   pg_extension e JOIN pg_available_extensions a ON a.name = e.extname
WHERE  e.extversion <> a.default_version;

ALTER EXTENSION pg_stat_statements UPDATE;    -- en cada base donde esté instalada
```

### 6.5. Verificación de integridad con `pg_amcheck`

```bash
pg_amcheck --database=erp --heapallindexed --jobs=4 --progress
# Verifica tablas (verify_heapam) e índices B-tree (bt_index_check con comprobación de que todas las tuplas están indexadas)
```

Consume E/S y CPU: se programa en horas de baja carga o en una réplica (las comprobaciones de índices y *heap* son de solo lectura).

### 6.6. `ANALYZE` integrado en una carga

```sql
BEGIN;
COPY staging.ventas_dia FROM '/u05/cargas/ventas_20261211.csv' WITH (FORMAT csv, HEADER);
INSERT INTO app.ventas SELECT ... FROM staging.ventas_dia;
COMMIT;
ANALYZE app.ventas;                -- estadísticas al día antes de que las consultas usen los datos nuevos
```

### 6.7. Plantilla de registro de intervención

```text
Fecha/hora:   2026-12-11 22:00–22:40 UTC          Cambio: CHG-5201
Clúster:      pg-erp-prod (17.6)                  Responsable: DBA de guardia
Objetivo:     REINDEX CONCURRENTLY de 3 índices hinchados de app.pedidos
Previos:      copia 21:00 OK; réplicas con retraso < 1 s; sin transacciones > 5 min; espacio libre 380 GB
Ejecución:    lock_timeout = 5s; 3 índices; 31 min; 18 GB de WAL
Verificación: indisvalid = true en los 3; tamaño 41 GB → 17 GB; réplicas al día a las 22:45
Incidencias:  ninguna
```

---

## 7. Enfoque profesional DBA

- **Diseñar el mantenimiento como un programa**: inventario, calendario, procedimientos, automatización, ventanas, registro e indicadores.
- **Cubrir lo que autovacuum no cubre**: estadísticas tras cargas, secuencias y tipos, edad de XID/MultiXact, horizonte, integridad, intercalaciones, extensiones, particiones, espacio.
- **Aplicar las versiones menores** con regularidad y planificar las mayores dentro del periodo de soporte.
- **Preparar cada intervención**: estimación de tiempo, espacio y WAL; bloqueos; comprobaciones previas; `lock_timeout`; operaciones `CONCURRENTLY`; verificación.
- **Mantener una comprobación de salud** periódica y unos indicadores con umbrales.
- **Tratar las actualizaciones del sistema operativo** como cambios de base de datos (intercalaciones).
- **Documentar** todas las intervenciones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Confiar solo en autovacuum por defecto | Hinchazón, estadísticas tardías, congelamientos de emergencia | Ajuste y tareas complementarias |
| Columna `integer` como clave de una tabla muy activa | Agotamiento con la aplicación caída | Vigilancia y migración a `bigint` con antelación |
| Actualizar `glibc` sin revisar las intercalaciones | Índices incoherentes, duplicados en claves únicas | Detectar y reconstruir |
| No actualizar extensiones tras cambiar los paquetes | Comportamiento antiguo o incompatibilidades | `ALTER EXTENSION ... UPDATE` |
| Versiones menores sin aplicar durante años | Errores corregidos que siguen afectando | Ciclo trimestral |
| Intervenciones sin `lock_timeout` | Colas de bloqueos que paralizan la aplicación | Siempre `lock_timeout` |
| Reescrituras sin comprobar el espacio | Volumen lleno a mitad de operación | Espacio para el tamaño del objeto |
| Operaciones que generan mucho WAL sin vigilar | Retraso de réplicas, archivado saturado | Por partes; vigilar |
| Particiones futuras no creadas | Inserciones fallidas o en la partición por defecto | Trabajo programado |
| Mantenimiento sin registro | Imposible relacionar cambios e incidencias | Registro de intervenciones |

---

## 9. Resumen conceptual

- PostgreSQL automatiza parte del mantenimiento (autovacuum, *checkpoints*, WAL), pero necesita un **programa de mantenimiento**: tareas automáticas vigiladas, **periódicas**, **por evento** y de **ciclo de vida**.
- Las tareas que van más allá de autovacuum incluyen **estadísticas** tras cargas y de tablas particionadas, **secuencias y tipos** que se agotan, **edad de XID y MultiXact**, **horizonte** de limpieza, **integridad** (`amcheck`, `pg_amcheck`), **intercalaciones** tras cambios de `glibc`/ICU, **extensiones**, **versiones menores**, **particiones**, **espacio**, **configuración**, **seguridad** y **copias**.
- Un calendario orientativo distribuye las tareas en continuas, diarias, semanales, mensuales, trimestrales y anuales.
- Cada intervención con impacto se **prepara** (tiempo, espacio, WAL, bloqueos, comprobaciones previas), se ejecuta con **`lock_timeout`** y operaciones en línea, se **verifica** y se **registra**.
- Una **comprobación de salud** periódica con indicadores y umbrales resume el estado del clúster.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Database Maintenance Tasks](https://www.postgresql.org/docs/17/maintenance.html)
- [PostgreSQL 17 — amcheck](https://www.postgresql.org/docs/17/amcheck.html) y [pg_amcheck](https://www.postgresql.org/docs/17/app-pgamcheck.html)
- [PostgreSQL 17 — Collation Support (versiones de intercalación)](https://www.postgresql.org/docs/17/collation.html) y [ALTER DATABASE (`REFRESH COLLATION VERSION`)](https://www.postgresql.org/docs/17/sql-alterdatabase.html)
- [PostgreSQL 17 — ALTER EXTENSION](https://www.postgresql.org/docs/17/sql-alterextension.html)
- [PostgreSQL — Versioning Policy (soporte de versiones)](https://www.postgresql.org/support/versioning/)
- [PostgreSQL Wiki — Locale data changes (glibc 2.28)](https://wiki.postgresql.org/wiki/Locale_data_changes)
