# PostgreSQL y Oracle en producción: comparación operativa

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** la comparación de **arquitecturas** se presentó en [S3D5](S3D5_COMPARACION_MOTORES.md), y las diferencias técnicas que más importan, en el repaso de la Etapa I ([S13D5](S13D5_REPASO_GENERAL.md), sección 5.1). A lo largo de la Etapa II, cada documento ha incluido comparaciones puntuales. Este documento compara los dos motores **desde la operación en producción**: qué implica administrar cada uno en el día a día, organizado por **áreas operativas** (instalación y parcheo, configuración, conexiones, seguridad y auditoría, almacenamiento y espacio, mantenimiento, monitoreo y diagnóstico, trabajos programados, copias y recuperación, alta disponibilidad, actualizaciones de versión, licencias y soporte); los **modos de fallo** típicos de cada motor; las **competencias** que exige cada uno al equipo; los criterios para **operar ambos** en una misma organización; y los **errores** de trasladar hábitos de un motor al otro. No es una recomendación de qué motor elegir. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c y 23ai/26ai**.

---

## 1. Introducción

En la mayoría de las organizaciones medianas y grandes conviven PostgreSQL y Oracle (y a menudo otros motores). Un DBA que administra ambos necesita algo más que conocer cada uno por separado: necesita saber **en qué se parecen y en qué difieren al operarlos**, porque de esas diferencias nacen los errores más frecuentes:

- Aplicar a PostgreSQL la idea de que "la base se mantiene sola" (en Oracle es más cierto) y olvidar autovacuum.
- Esperar en PostgreSQL un historial de rendimiento como AWR que no existe de forma nativa.
- Usar en Oracle funcionalidades sujetas a licencia sin saberlo.
- Parchear PostgreSQL como Oracle (o al revés) sin entender qué cambia en cada caso.
- Diseñar la alta disponibilidad con los conceptos del otro motor.

Este documento reúne, por áreas, las diferencias que afectan a la **operación**, con referencias a los documentos donde se estudió cada tema.

---

## 2. Fundamentos y conceptos

### 2.1. Filosofías de diseño que condicionan la operación

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Modelo de desarrollo | Proyecto abierto; núcleo compacto, extensible | Producto comercial integrado |
| Funcionalidad | Núcleo + **extensiones** y **herramientas externas** (PgBouncer, pgBackRest, Patroni, pg_cron, pgAudit) | Casi todo **integrado** (Scheduler, RMAN, Data Guard, AWR, auditoría, Resource Manager), parte con **licencia adicional** |
| Configuración | Archivos de texto + `ALTER SYSTEM` | SPFILE binario + `ALTER SYSTEM` con alcance |
| Instrumentación | Buena, pero sin historial nativo | Muy amplia, con historial (con licencia) |
| Consecuencia operativa | El DBA **compone** la plataforma (elige y mantiene herramientas) | El DBA **configura** y **licencia** la plataforma |

### 2.2. Comparación por áreas operativas

| Área | PostgreSQL | Oracle |
| --- | --- | --- |
| **Instalación** | Paquetes PGDG, `initdb`, clústeres ([S14D1](S14D1_INSTALACION_AVANZADA.md)–[S14D3](S14D3_INITDB.md)) | Instalador, DBCA, *homes*, Grid/ASM ([S18D1](S18D1_INSTALACION_INSTANCIAS.md)) |
| **Parcheo** | Versión menor: binarios nuevos y reinicio; sin cambios en los datos | RU trimestral: OPatch + `datapatch` + inválidos; fuera del sitio recomendado ([S25D1](S25D1_MANTENIMIENTO_ORACLE.md)) |
| **Actualización mayor** | `pg_upgrade` (enlaces o copia) o replicación lógica; anual | AutoUpgrade, Data Pump, transportables; ciclos más largos (19c de larga duración) |
| **Arranque/parada** | `pg_ctl`/`systemd`; modos *smart*, *fast*, *immediate* ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) | `STARTUP` por fases; `NORMAL`, `TRANSACTIONAL`, `IMMEDIATE`, `ABORT`; `srvctl` ([S19D4](S19D4_STARTUP_SHUTDOWN.md)) |
| **Configuración** | `postgresql.conf`, contextos, `pg_settings` ([S15D1](S15D1_POSTGRESQL_CONF.md)) | Parámetros con `SCOPE`, PDB, RAC ([S19D2](S19D2_PARAMETROS.md)) |
| **Memoria** | `shared_buffers` + caché del SO + `work_mem` por operación ([S15D2](S15D2_MEMORIA.md)) | SGA/PGA gestionadas (ASMM), HugePages ([S18D2](S18D2_SGA_PGA.md)) |
| **Conexiones** | Proceso por conexión; *pool* externo casi obligatorio ([S22D4](S22D4_CONEXIONES.md)) | Servidor dedicado/compartido, DRCP; `PROCESSES`/`SESSIONS` |
| **Seguridad de acceso** | Roles, `pg_hba.conf`, SCRAM, TLS ([S16D1](S16D1_ROLES.md)–[S16D5](S16D5_AUTENTICACION_SSL.md)) | Usuarios/esquemas, roles, perfiles, *listener*, privilegios administrativos ([S21D1](S21D1_USUARIOS.md)–[S21D4](S21D4_PROFILES.md)) |
| **Auditoría** | Registro + pgAudit ([S24D5](S24D5_LOGS.md)) | Auditoría unificada nativa ([S21D5](S21D5_AUDITORIA.md)) |
| **Almacenamiento** | Archivos por relación en el sistema de archivos; tablespaces = directorios ([S17D1](S17D1_TABLESPACES.md), [S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) | Tablespaces con archivos de datos, ASM, OMF ([S20D1](S20D1_TABLESPACES_ORACLE.md), [S20D2](S20D2_DATAFILES.md)) |
| **Espacio no usado** | Hinchazón por MVCC; `VACUUM`, `pg_repack` ([S24D4](S24D4_BLOAT.md)) | HWM; `SHRINK`, `MOVE ONLINE` ([S25D2](S25D2_SEGMENTOS.md)) |
| **Mantenimiento crítico** | **Autovacuum** y congelamiento (XID) ([S17D4](S17D4_VACUUM.md), [S24D3](S24D3_VACUUM_AVANZADO.md)) | Tareas automáticas en ventanas ([S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) |
| **Estadísticas** | Autoanalyze por umbral | Tarea automática; pendientes y restauración ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) |
| **Diagnóstico** | `pg_stat_*`, `pg_stat_statements`, registros; historial externo ([S22D2](S22D2_VISTAS_ESTADISTICAS.md), [S22D3](S22D3_SESIONES.md)) | `V$`, modelo de esperas y de tiempo, AWR/ASH (licencia), Statspack ([S23D2](S23D2_VISTAS_DINAMICAS.md)–[S23D4](S23D4_ASH.md)) |
| **Registro de eventos** | Registro del servidor ([S15D4](S15D4_LOGS.md)) | Registro de alertas, trazas, ADR ([S19D5](S19D5_ALERT_LOG.md)) |
| **Trabajos programados** | Externos o `pg_cron` ([S22D5](S22D5_JOBS.md)) | Scheduler integrado ([S23D5](S23D5_SCHEDULER.md)) |
| **Copias** | `pg_basebackup`, pgBackRest, Barman + archivado de WAL | RMAN integrado (catálogo, validación, incrementales) |
| **Alta disponibilidad** | Replicación física/lógica + gestor externo (Patroni, repmgr) | Data Guard (+ *broker*, *Fast-Start Failover*), RAC |
| **Consolidación** | Varias bases por clúster; varios clústeres por servidor ([S14D2](S14D2_CLUSTERS.md)) | CDB/PDB ([S18D5](S18D5_CDB_PDB.md)) |
| **Licencias** | Libre | Edición + opciones + paquetes (Diagnostics, Tuning, Advanced Security, Partitioning...) |
| **Soporte** | Comunidad y proveedores comerciales | Oracle Support (My Oracle Support) |

---

## 3. Arquitectura y componentes

### 3.1. Pila operativa típica de cada motor

| Función | PostgreSQL (componentes habituales) | Oracle |
| --- | --- | --- |
| Motor | PostgreSQL (paquetes PGDG) | Oracle Database (+ Grid Infrastructure) |
| *Pool* de conexiones | PgBouncer | DRCP / servidor dedicado + *pools* de la aplicación |
| Copias | pgBackRest / Barman / herramientas de la plataforma | RMAN (+ catálogo, + ZDLRA en grandes entornos) |
| Alta disponibilidad | Patroni + etcd/Consul + HAProxy/VIP | Data Guard + *broker* (+ Observer) |
| Monitoreo | Prometheus + exportador, pgwatch, PMM, Zabbix | Enterprise Manager, Zabbix, exportadores |
| Historial de rendimiento | `pg_stat_statements` + instantáneas externas (`pg_profile`, pgwatch) | AWR/ASH (licencia) o Statspack |
| Trabajos | `pg_cron`, `systemd`, orquestador | Scheduler |
| Auditoría | pgAudit + centralización | Auditoría unificada + Audit Vault/SIEM |
| Mantenimiento de espacio | Autovacuum ajustado, `pg_repack` | Segment Advisor, `SHRINK`, `MOVE ONLINE` |

En PostgreSQL, cada componente adicional es **una pieza más que versionar, parchear y vigilar**; en Oracle, la integración reduce piezas pero aumenta la dependencia de licencias y del proveedor.

### 3.2. Modos de fallo característicos

| Fallo | PostgreSQL | Oracle |
| --- | --- | --- |
| Agotamiento de identificadores | **Reinicio circular de XID/MultiXact** si el congelamiento no avanza | No (SCN de 48 bits) |
| Degradación progresiva por limpieza | **Hinchazón** por autovacuum insuficiente u horizonte retenido | Rara (el *undo* caduca) |
| Consultas largas | Retienen el horizonte (hinchazón) | **`ORA-01555`** si el *undo* no alcanza |
| Espacio del registro de transacciones | `pg_wal` lleno por archivado fallido o *slots* inactivos | FRA llena: base detenida por el archivado |
| Saturación de conexiones | Muy frecuente sin *pool* | Menos frecuente (pero `ORA-00020`) |
| Parches | Riesgo bajo (versiones menores) | `datapatch` olvidado, inválidos, conflictos de parches |
| Licencias | No aplica | Uso inadvertido de opciones o paquetes |
| Cambios del SO | Intercalaciones de `glibc` ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md)) | Requisitos del SO, HugePages, límites |
| Conmutación | Depende del gestor externo (*split-brain* si está mal configurado) | Data Guard/*broker*; reinstauración del antiguo primario con *flashback* |

---

## 4. Funcionamiento interno

### 4.1. Una misma tarea en ambos motores: "liberar espacio tras purgar el histórico"

| Paso | PostgreSQL | Oracle |
| --- | --- | --- |
| Situación tras `DELETE` masivo | Tuplas muertas; `VACUUM` las marca reutilizables; el archivo no se reduce | Espacio libre en los bloques; HWM sin cambios; el segmento no se reduce |
| Medir | `pgstattuple_approx`, estimaciones | `DBMS_SPACE.SPACE_USAGE`, asesor de segmentos |
| Recuperar en línea | `pg_repack` / `pg_squeeze` (extensiones) | `SHRINK SPACE` / `MOVE ONLINE` (nativo) |
| Índices | `REINDEX CONCURRENTLY` | Incluidos con `CASCADE` / mantenidos con `ONLINE` |
| Devolver al almacenamiento | Automático al reescribir (archivos nuevos) | Reducir los archivos de datos (`RESIZE`) tras mover segmentos |
| Prevención | Particionado + `DROP`/`DETACH` | Particionado + `DROP PARTITION` |

### 4.2. Una misma tarea: "aplicar el parche trimestral"

| Paso | PostgreSQL (17.x → 17.y) | Oracle (RU) |
| --- | --- | --- |
| Preparación | Leer las notas de la versión (pasos adicionales ocasionales, como reconstruir ciertos índices) | Descargar RU y OPatch; comprobar conflictos; *home* nuevo |
| Réplicas | Actualizar réplicas primero, conmutar, actualizar el antiguo primario | *Standby-first*, conmutar |
| Aplicación | Instalar paquetes y reiniciar | Cambiar de *home*, arrancar, `datapatch` |
| Verificación | `SELECT version()` | `opatch lspatches`, `DBA_REGISTRY_SQLPATCH`, inválidos |
| Tiempo de parada | Un reinicio (o una conmutación) | Similar con parcheo fuera del sitio y Data Guard; mayor en el sitio |

---

## 5. Conceptos técnicos importantes

### 5.1. Competencias que exige cada motor

| Competencia | PostgreSQL | Oracle |
| --- | --- | --- |
| Sistema operativo | **Alta**: el motor delega en el SO (caché, E/S, procesos) | Alta (requisitos, ASM, HugePages) |
| Integración de herramientas | **Alta**: elegir, configurar y mantener el ecosistema | Media |
| MVCC y mantenimiento | **Crítica** (autovacuum, congelamiento, hinchazón) | Media (*undo*) |
| Diagnóstico de rendimiento | Herramientas dispersas; mucho trabajo propio de historial | Herramientas ricas e integradas (si hay licencia) |
| Licencias | No aplica | **Crítica** |
| Parcheo | Sencillo | Procedimental (OPatch, `datapatch`, conflictos) |
| Alta disponibilidad | Gestores externos (Patroni) y consenso distribuido | Data Guard/RAC, Clusterware |

### 5.2. Errores al trasladar hábitos de un motor al otro

| Hábito | De → a | Problema |
| --- | --- | --- |
| "La base se mantiene sola" | Oracle → PostgreSQL | Autovacuum por defecto insuficiente, hinchazón, congelamientos de emergencia |
| Conexiones sin *pool* "porque el servidor aguanta" | Oracle → PostgreSQL | Saturación y consumo de memoria |
| Un usuario = un esquema | Oracle → PostgreSQL | Modelo de roles y esquemas mal diseñado ([S16D2](S16D2_USUARIOS.md)) |
| Esperar AWR/ASH | Oracle → PostgreSQL | No hay historial si no se implanta |
| Tablespaces para "repartir E/S" | Oracle → PostgreSQL | En PostgreSQL son directorios; rara vez aportan |
| `VACUUM FULL` periódico | Folclore → PostgreSQL | Bloqueos innecesarios |
| Reconstruir índices rutinariamente | PostgreSQL → Oracle | Coste sin beneficio en Oracle |
| Consultar cualquier vista de diagnóstico | PostgreSQL → Oracle | Uso no licenciado de `DBA_HIST_*` o ASH |
| Editar la configuración en archivos | PostgreSQL → Oracle | El SPFILE no se edita |
| `kill` de procesos | Ambos | En PostgreSQL, `kill -9` reinicia todas las sesiones; en Oracle, matar procesos de fondo detiene la instancia |

### 5.3. Operar ambos en una organización

| Práctica | Motivo |
| --- | --- |
| **Estándares comunes** donde tenga sentido (nomenclatura, monitoreo, alertas, registro de intervenciones, gestión de cambios) | Coherencia operativa |
| **Procedimientos específicos** por motor | Las diferencias son reales |
| Plataforma de monitoreo y registros **común** | Una sola consola de alertas |
| Matriz de **equivalencias** conocida por el equipo | Reducir errores de traslado |
| Formación cruzada con guardias que cubran ambos | Disponibilidad |
| Inventario único (versiones, soporte, licencias) | Planificación |

---

## 6. Ejemplos ilustrativos

### 6.1. Matriz de equivalencias de consultas frecuentes

| Pregunta | PostgreSQL | Oracle |
| --- | --- | --- |
| ¿Quién está conectado? | `pg_stat_activity` | `V$SESSION` |
| ¿Quién bloquea a quién? | `pg_blocking_pids(pid)` | `V$SESSION.BLOCKING_SESSION` |
| ¿Qué consultas consumen más? | `pg_stat_statements` | `V$SQLSTATS` / AWR |
| ¿Cuánto ocupa cada objeto? | `pg_total_relation_size` | `DBA_SEGMENTS` |
| ¿Cómo va una operación larga? | `pg_stat_progress_*` | `V$SESSION_LONGOPS` |
| ¿Qué parámetros no son por defecto? | `pg_settings WHERE source <> 'default'` | `V$SYSTEM_PARAMETER WHERE isdefault = 'FALSE'` |
| ¿Qué versión y parches? | `version()` | `V$VERSION`, `DBA_REGISTRY_SQLPATCH` |
| ¿Errores recientes? | Registro del servidor | `V$DIAG_ALERT_EXT` |
| ¿Riesgo de agotamiento? | `age(datfrozenxid)` | `V$RESOURCE_LIMIT` (procesos, sesiones) |
| Cancelar / terminar | `pg_cancel_backend` / `pg_terminate_backend` | `ALTER SYSTEM CANCEL SQL` / `KILL SESSION` |

### 6.2. Indicadores comunes de un panel de producción

| Indicador | PostgreSQL | Oracle |
| --- | --- | --- |
| Disponibilidad | Conexión y `SELECT 1` | Conexión y `SELECT 1 FROM dual` |
| Carga | Sesiones activas (`pg_stat_activity`) | AAS (`V$SYSMETRIC`) |
| Transacciones/s | Δ`xact_commit` | `User Transaction Per Sec` |
| Espacio | Volúmenes, tamaño de bases | Tablespaces respecto al máximo, ASM |
| Registro de transacciones | `pg_wal`, archivado | FRA, archivado |
| Réplicas | `pg_stat_replication` (retraso) | `V$DATAGUARD_STATS` |
| Mantenimiento | Edad de XID, autovacuum | Tareas automáticas |
| Copias | Última copia correcta | `V$RMAN_BACKUP_JOB_DETAILS` |

### 6.3. Escenario: "el almacenamiento del registro de transacciones se llena"

| Paso | PostgreSQL | Oracle |
| --- | --- | --- |
| Síntoma | `pg_wal` crece; si se llena, `PANIC` | FRA al 100 %: `ORA-19809`, las sesiones esperan `log file switch (archiving needed)` |
| Causas típicas | Archivado fallido, *slot* inactivo, `wal_keep_size` alto | Copias de archivados no realizadas, política de borrado que no libera, FRA pequeña |
| Diagnóstico | `pg_stat_archiver`, `pg_replication_slots` | `V$RECOVERY_AREA_USAGE`, registro de alertas |
| Acción inmediata | Corregir el archivado o eliminar el *slot* abandonado (con cuidado) | Copiar y borrar archivados con RMAN, ampliar `DB_RECOVERY_FILE_DEST_SIZE` |
| Prevención | Alertas sobre archivado y *slots* | Alertas sobre FRA; política de retención y borrado |

---

## 7. Enfoque profesional DBA

- **Conocer las diferencias operativas** por área y su origen en el diseño de cada motor.
- **Componer y mantener** el ecosistema de PostgreSQL con criterio; **configurar y vigilar las licencias** en Oracle.
- **Anticipar los modos de fallo** característicos de cada motor con monitoreo específico.
- **Evitar el traslado de hábitos**: cada motor tiene sus propias reglas.
- **Unificar** lo que conviene (monitoreo, cambios, registro de intervenciones) y **especializar** los procedimientos.
- **Mantener una matriz de equivalencias** para el equipo y las guardias.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Mismo procedimiento genérico para ambos motores | Pasos inadecuados o ausentes | Procedimientos específicos |
| Monitoreo de PostgreSQL sin edad de XID ni autovacuum | Problemas críticos invisibles | Indicadores propios del motor |
| Monitoreo de Oracle con vistas con licencia | Incumplimiento | Revisar el uso |
| Ecosistema de PostgreSQL sin inventario de versiones | Componentes sin parchear | Inventario y ciclo de actualización |
| Equipo especializado en un solo motor de guardia | Respuestas lentas o erróneas | Formación cruzada y guías |
| Comparar rendimiento entre motores con configuraciones por defecto | Conclusiones engañosas | Configuración profesional en ambos |
| Migrar entre motores trasladando el diseño | Problemas de concurrencia, seguridad o rendimiento | Rediseñar según el motor destino |

---

## 9. Resumen conceptual

- PostgreSQL es un **núcleo extensible** que el DBA **compone** con herramientas externas; Oracle es una **plataforma integrada** que el DBA **configura** y **licencia**.
- Las diferencias operativas abarcan parcheo, actualización, arranque, configuración, memoria, conexiones, seguridad, auditoría, almacenamiento, mantenimiento, diagnóstico, trabajos, copias, alta disponibilidad, consolidación, licencias y soporte.
- Cada motor tiene **modos de fallo** característicos: en PostgreSQL, reinicio circular de XID, hinchazón, `pg_wal` lleno y saturación de conexiones; en Oracle, `ORA-01555`, FRA llena, problemas de parcheo y de licencias.
- Trasladar hábitos de un motor al otro es una fuente frecuente de errores.
- Operar ambos exige **estándares comunes** donde convenga y **procedimientos específicos** donde las diferencias son reales, con una **matriz de equivalencias** compartida.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Documentation: Server Administration](https://www.postgresql.org/docs/17/admin.html)
- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- [Oracle Database 19c — Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Database Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle — Lifetime Support Policy (Oracle Database)](https://www.oracle.com/support/lifetime-support/)
