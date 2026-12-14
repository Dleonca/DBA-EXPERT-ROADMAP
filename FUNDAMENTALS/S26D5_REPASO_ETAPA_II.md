# Repaso de la Etapa II: administración profunda de PostgreSQL y Oracle

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** síntesis integradora de la **Etapa II — Administración profunda de PostgreSQL y Oracle** (Semanas 14 a 26), que precede a la evaluación integral de cierre de etapa. Como el repaso de la Etapa I ([S13D5](S13D5_REPASO_GENERAL.md)), no introduce temas nuevos ni repite el contenido de cada día: organiza lo estudiado en un **mapa** por meses; recorre el **ciclo de vida** de un servidor de base de datos en producción conectando todos los temas; identifica los **hilos transversales** de la etapa (configuración, seguridad, almacenamiento, mantenimiento, observabilidad, operación); consolida las **equivalencias** entre motores; reúne los **principios** que se repiten; y muestra con **escenarios** cómo se combinan los conocimientos. Cada apartado remite a los documentos de origen. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c y 23ai/26ai**.

---

## 1. Introducción

La Etapa I construyó los fundamentos: arquitectura, SQL, programación, sistema operativo, redes, transacciones y optimización básica. La Etapa II ha pasado de **saber cómo funciona** una base de datos a **saber administrarla**: instalarla, configurarla, asegurarla, gestionar su almacenamiento, mantenerla, observarla y operarla con procedimientos.

El **proyecto de etapa** resume el objetivo: *administrar dos servidores de bases de datos, implementar políticas de usuarios, mantenimiento, monitoreo y documentación operativa*. Este repaso conecta los 65 documentos de la etapa alrededor de ese objetivo.

---

## 2. Fundamentos y conceptos: mapa de la etapa

### 2.1. Mes 4 — Administración avanzada de PostgreSQL (Semanas 14–17)

| Semana | Tema | Documentos | Idea central |
| --- | --- | --- | --- |
| 14 | Instalación y estructura | [S14D1](S14D1_INSTALACION_AVANZADA.md) · [S14D2](S14D2_CLUSTERS.md) · [S14D3](S14D3_INITDB.md) · [S14D4](S14D4_PG_CTL_SYSTEMD.md) · [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) | Un clúster es un directorio de datos servido por un *postmaster*; `initdb` fija decisiones difíciles de cambiar (codificación, intercalación, sumas de verificación) |
| 15 | Configuración | [S15D1](S15D1_POSTGRESQL_CONF.md) · [S15D2](S15D2_MEMORIA.md) · [S15D3](S15D3_CONEXIONES.md) · [S15D4](S15D4_LOGS.md) · [S15D5](S15D5_PARAMETROS_SERVIDOR.md) | Los parámetros tienen contextos; la memoria se reparte entre `shared_buffers`, la caché del SO y `work_mem` por operación; las conexiones son procesos |
| 16 | Seguridad | [S16D1](S16D1_ROLES.md) · [S16D2](S16D2_USUARIOS.md) · [S16D3](S16D3_GRANT_REVOKE.md) · [S16D4](S16D4_PG_HBA_CONF.md) · [S16D5](S16D5_AUTENTICACION_SSL.md) | Todo es rol; los privilegios por defecto y `PUBLIC` importan; `pg_hba.conf` se evalúa por la primera coincidencia; SCRAM y TLS |
| 17 | Almacenamiento y limpieza | [S17D1](S17D1_TABLESPACES.md) · [S17D2](S17D2_ALMACENAMIENTO_FISICO.md) · [S17D3](S17D3_PAGINAS_TUPLAS.md) · [S17D4](S17D4_VACUUM.md) · [S17D5](S17D5_AUTOVACUUM.md) | Páginas de 8 KB con tuplas versionadas; `VACUUM` y autovacuum son imprescindibles para el espacio y el congelamiento |

### 2.2. Mes 5 — Administración avanzada de Oracle (Semanas 18–21)

| Semana | Tema | Documentos | Idea central |
| --- | --- | --- | --- |
| 18 | Instalación y arquitectura | [S18D1](S18D1_INSTALACION_INSTANCIAS.md) · [S18D2](S18D2_SGA_PGA.md) · [S18D3](S18D3_PROCESOS_BACKGROUND.md) · [S18D4](S18D4_ARCHIVOS_FISICOS.md) · [S18D5](S18D5_CDB_PDB.md) | Instancia (SGA, PGA, procesos) y base (archivos) separadas; *homes*, parcheo, CDB/PDB |
| 19 | Instancia | [S19D1](S19D1_SQLPLUS.md) · [S19D2](S19D2_PARAMETROS.md) · [S19D3](S19D3_SPFILE_PFILE.md) · [S19D4](S19D4_STARTUP_SHUTDOWN.md) · [S19D5](S19D5_ALERT_LOG.md) | Parámetros con alcance, SPFILE, arranque por fases, el registro de alertas como diario |
| 20 | Almacenamiento | [S20D1](S20D1_TABLESPACES_ORACLE.md) · [S20D2](S20D2_DATAFILES.md) · [S20D3](S20D3_CONTROL_FILES.md) · [S20D4](S20D4_REDO_LOGS.md) · [S20D5](S20D5_UNDO.md) | Tablespaces con archivos y gestión interna del espacio; archivos de control y *redo* multiplexados; *undo* con retención |
| 21 | Seguridad | [S21D1](S21D1_USUARIOS.md) · [S21D2](S21D2_ROLES.md) · [S21D3](S21D3_PRIVILEGIOS.md) · [S21D4](S21D4_PROFILES.md) · [S21D5](S21D5_AUDITORIA.md) | Usuario = esquema; roles, privilegios de sistema y de objeto; perfiles; auditoría unificada |

### 2.3. Mes 6 — Administración operativa y mantenimiento (Semanas 22–26)

| Semana | Tema | Documentos | Idea central |
| --- | --- | --- | --- |
| 22 | Observación de PostgreSQL | [S22D1](S22D1_CATALOGOS_POSTGRESQL.md) · [S22D2](S22D2_VISTAS_ESTADISTICAS.md) · [S22D3](S22D3_SESIONES.md) · [S22D4](S22D4_CONEXIONES.md) · [S22D5](S22D5_JOBS.md) | Catálogos, estadísticas acumuladas (diferencias, no valores), sesiones y esperas, conexiones como recurso, trabajos sin planificador nativo |
| 23 | Observación de Oracle | [S23D1](S23D1_DICCIONARIO_ORACLE.md) · [S23D2](S23D2_VISTAS_DINAMICAS.md) · [S23D3](S23D3_AWR.md) · [S23D4](S23D4_ASH.md) · [S23D5](S23D5_SCHEDULER.md) | Diccionario y `V$`, modelo de esperas y de tiempo, AWR y ASH (con licencia), Scheduler integrado |
| 24 | Mantenimiento de PostgreSQL | [S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md) · [S24D2](S24D2_REINDEX.md) · [S24D3](S24D3_VACUUM_AVANZADO.md) · [S24D4](S24D4_BLOAT.md) · [S24D5](S24D5_LOGS.md) | El mantenimiento como programa; índices, limpieza avanzada, hinchazón, registros en la operación |
| 25 | Mantenimiento de Oracle | [S25D1](S25D1_MANTENIMIENTO_ORACLE.md) · [S25D2](S25D2_SEGMENTOS.md) · [S25D3](S25D3_TABLESPACE_MANAGEMENT.md) · [S25D4](S25D4_ESTADISTICAS_ORACLE.md) · [S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md) | Parcheo, segmentos y espacio, capacidad, estadísticas, tareas automáticas |
| 26 | Integración | [S26D1](S26D1_COMPARACION_PRODUCCION.md) · [S26D2](S26D2_AUDITORIA.md) · [S26D3](S26D3_DIAGNOSTICO.md) · [S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md) | Comparación operativa, auditoría y evidencias, método de diagnóstico, procedimientos |

---

## 3. Arquitectura y componentes: el ciclo de vida de un servidor en producción

| Fase | PostgreSQL | Oracle | Transversal |
| --- | --- | --- | --- |
| **1. Preparación** | SO, paquetes PGDG, usuario `postgres`, volúmenes separados (datos, WAL, registros) ([S14D1](S14D1_INSTALACION_AVANZADA.md)) | Requisitos del SO, grupos, HugePages, Grid/ASM, *home* ([S18D1](S18D1_INSTALACION_INSTANCIAS.md)) | Estándares de nomenclatura, inventario |
| **2. Creación** | `initdb` con codificación, intercalación y sumas de verificación ([S14D3](S14D3_INITDB.md)) | DBCA o *scripts*: CDB, PDB, juego de caracteres, multiplexación ([S18D5](S18D5_CDB_PDB.md), [S20D3](S20D3_CONTROL_FILES.md)) | Decisiones irreversibles documentadas |
| **3. Configuración** | Memoria, conexiones, WAL, *checkpoints*, registros, autovacuum ([S15D1](S15D1_POSTGRESQL_CONF.md)–[S15D5](S15D5_PARAMETROS_SERVIDOR.md)) | SGA/PGA, procesos, *redo*, archivado, *undo*, parámetros ([S19D2](S19D2_PARAMETROS.md), [S20D4](S20D4_REDO_LOGS.md), [S20D5](S20D5_UNDO.md)) | Configuración de referencia versionada |
| **4. Seguridad** | Roles, `pg_hba.conf`, SCRAM, TLS, pgAudit ([S16D1](S16D1_ROLES.md)–[S16D5](S16D5_AUTENTICACION_SSL.md)) | Usuarios, roles, privilegios, perfiles, auditoría unificada ([S21D1](S21D1_USUARIOS.md)–[S21D5](S21D5_AUDITORIA.md)) | Política de auditoría común ([S26D2](S26D2_AUDITORIA.md)) |
| **5. Almacenamiento** | Tablespaces (si hacen falta), particionado ([S17D1](S17D1_TABLESPACES.md)) | Tablespaces por aplicación, cuotas, ASM ([S20D1](S20D1_TABLESPACES_ORACLE.md)) | Previsión de capacidad |
| **6. Puesta en producción** | Copias, réplicas, monitoreo, `pg_cron` | RMAN, Data Guard, monitoreo, Scheduler | Lista "listo para producción" ([S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md)) |
| **7. Operación diaria** | Sesiones, conexiones, registros ([S22D3](S22D3_SESIONES.md), [S22D4](S22D4_CONEXIONES.md), [S24D5](S24D5_LOGS.md)) | `V$`, registro de alertas, AWR/ASH ([S23D2](S23D2_VISTAS_DINAMICAS.md)–[S23D4](S23D4_ASH.md), [S19D5](S19D5_ALERT_LOG.md)) | Método de diagnóstico ([S26D3](S26D3_DIAGNOSTICO.md)) |
| **8. Mantenimiento** | Autovacuum, congelamiento, índices, hinchazón, versiones menores ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md)–[S24D4](S24D4_BLOAT.md)) | RU, estadísticas, segmentos, espacio, tareas automáticas ([S25D1](S25D1_MANTENIMIENTO_ORACLE.md)–[S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) | Programa con calendario |
| **9. Cambios e incidentes** | Procedimientos específicos | Procedimientos específicos | Gestión de cambios, incidentes y problemas ([S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md)) |
| **10. Evolución** | Actualización mayor anual | Actualización según soporte | Planificación del ciclo de vida |

---

## 4. Funcionamiento interno: hilos transversales de la etapa

### 4.1. Configuración

| Idea | PostgreSQL | Oracle |
| --- | --- | --- |
| Dónde vive | `postgresql.conf` + `postgresql.auto.conf` | SPFILE (+ PFILE) |
| Cuándo se aplica | Contextos (`postmaster`, `sighup`, `user`...) | Estático, inmediato, diferido, por sesión, por PDB |
| Cómo se verifica | `pg_settings`, `pg_file_settings` | `V$PARAMETER`, `V$SPPARAMETER` |
| Principio común | Cambiar lo mínimo, documentar, probar antes, poder volver atrás | Igual |

### 4.2. Seguridad

| Idea | Se materializa en |
| --- | --- |
| Identidad individual y trazable | Cuentas personales, *proxy*, `SET ROLE` |
| Mínimo privilegio | Roles funcionales, sin `SUPERUSER`/`DBA`/`ANY` para aplicaciones, `PUBLIC` revisado |
| Autenticación fuerte | SCRAM / verificadores 12C, TLS, autenticación centralizada |
| Defensa en profundidad | Red (`pg_hba.conf`, *listener*, cortafuegos), base (privilegios), auditoría |
| Detectar y demostrar | Auditoría protegida y revisada, evidencias ([S26D2](S26D2_AUDITORIA.md)) |

### 4.3. Almacenamiento y espacio

| Idea | PostgreSQL | Oracle |
| --- | --- | --- |
| Unidad física | Archivos por relación (segmentos de 1 GB) | Archivos de datos de un tablespace |
| Espacio no usado | Tuplas muertas y espacio libre (hinchazón) | Espacio bajo la HWM |
| Registro de transacciones | WAL en `pg_wal` + archivado | *Redo* en línea multiplexado + archivados en la FRA |
| Versiones anteriores | En la tabla (MVCC) | En el *undo* |
| Riesgo típico | `pg_wal` lleno, hinchazón | FRA llena, tablespace lleno |

### 4.4. Mantenimiento

| Idea | Detalle |
| --- | --- |
| Lo automático se **vigila** | Autovacuum; tareas automáticas en ventanas |
| Lo que no es automático se **programa** | Programas de mantenimiento con calendario ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md), [S25D1](S25D1_MANTENIMIENTO_ORACLE.md)) |
| Medir antes de actuar | Hinchazón, densidad de índices, asesor de segmentos |
| En línea siempre que sea posible | `CONCURRENTLY`, `ONLINE`, `SHRINK`, `pg_repack`, `lock_timeout` |
| Atacar causas | Transacciones largas, actualizaciones masivas, diseño (particionado, HOT, `PCTFREE`) |

### 4.5. Observabilidad

| Idea | PostgreSQL | Oracle |
| --- | --- | --- |
| Estado actual | `pg_stat_activity`, `pg_locks` | `V$SESSION`, `V$LOCK` |
| Contadores acumulados | `pg_stat_*` (diferencias) | `V$SYSSTAT`, `V$SYSTEM_EVENT` (diferencias) |
| Tiempo y esperas | Eventos de espera instantáneos (muestreo) | Modelo de tiempo y esperas acumuladas |
| Sentencias | `pg_stat_statements` | `V$SQLSTATS` |
| Historial | Externo (herramientas, muestreo propio) | AWR/ASH (licencia), Statspack |
| Eventos | Registro del servidor | Registro de alertas, trazas, incidentes |

### 4.6. Operación

| Idea | Detalle |
| --- | --- |
| Procedimientos escritos y probados | *Runbooks* con verificación y vuelta atrás |
| Cambios gestionados | Registro, aprobación, ventanas |
| Incidentes con método | Delimitar, medir, mitigar, resolver, documentar ([S26D3](S26D3_DIAGNOSTICO.md)) |
| Ensayos | Restauraciones y conmutaciones periódicas |
| Mejora continua | Análisis posteriores sin culpables, indicadores |

---

## 5. Conceptos técnicos importantes

### 5.1. Las equivalencias que más se usan

| Concepto | PostgreSQL | Oracle |
| --- | --- | --- |
| Unidad de administración | Clúster (instancia + directorio de datos) | Instancia + base (CDB) |
| Base consolidada | Base de datos del clúster | PDB |
| Proceso principal | *postmaster* | PMON y procesos de fondo |
| Memoria compartida | `shared_buffers` | SGA |
| Memoria de trabajo | `work_mem`, `maintenance_work_mem` | PGA |
| Configuración | `postgresql.conf` | SPFILE |
| Arranque | `pg_ctl`/`systemctl` | `STARTUP`/`srvctl` |
| Registro principal | Registro del servidor | Registro de alertas |
| Identidad | Rol con `LOGIN` | Usuario (= esquema) |
| Control de acceso por red | `pg_hba.conf` | *Listener*, `sqlnet.ora` |
| Políticas de contraseña | Externas / extensiones | Perfiles |
| Registro de transacciones | WAL | *Redo* |
| Versiones anteriores | Tuplas en la tabla | *Undo* |
| Limpieza | `VACUUM`/autovacuum | No aplica |
| Espacio no usado | Hinchazón | HWM, segmentos |
| Catálogo | `pg_catalog` | Diccionario (`DBA_*`) |
| Estado dinámico | `pg_stat_*` | `V$` |
| Historial de rendimiento | Externo | AWR/ASH |
| Trabajos | `pg_cron`/externos | Scheduler |
| Auditoría | pgAudit | Auditoría unificada |
| Parcheo | Versión menor | RU + `datapatch` |

### 5.2. Principios que se repiten en toda la etapa

| Principio | Ejemplos |
| --- | --- |
| **Las decisiones iniciales pesan** | Codificación e intercalación en `initdb`; juego de caracteres; tamaño de bloque; diseño de cuentas |
| **Mínimo privilegio** | Roles funcionales, cuentas solo esquema, `pg_signal_backend`, `SYSBACKUP` |
| **Medir antes de cambiar** | Diferencias de contadores, AWR, `pgstattuple`, asesor de segmentos |
| **Lo automático se vigila** | Autovacuum, tareas automáticas, purgas de AWR y ADR |
| **El tiempo es la métrica** | DB time, sesiones activas, esperas; no proporciones |
| **En línea y con red de seguridad** | `CONCURRENTLY`, `ONLINE`, `lock_timeout`, estadísticas pendientes, vuelta atrás |
| **Proteger lo crítico por duplicado** | Archivos de control y *redo* multiplexados, copias verificadas, réplicas |
| **Fuera del alcance del administrado** | Registros de auditoría enviados fuera |
| **Licencias (Oracle)** | AWR, ASH, compresión avanzada, TDE, Tuning Pack |
| **Documentar y repetir** | Procedimientos, registros de intervenciones, ensayos |

### 5.3. Errores frecuentes y su origen

| Error | Origen | Documento |
| --- | --- | --- |
| Autovacuum por defecto en tablas grandes | Desconocer su escala proporcional | [S17D5](S17D5_AUTOVACUUM.md), [S24D3](S24D3_VACUUM_AVANZADO.md) |
| Sesiones `idle in transaction` sin límite | Desconocer el horizonte de limpieza | [S22D3](S22D3_SESIONES.md) |
| Aumentar `max_connections` ante saturación | No entender el coste de las conexiones | [S22D4](S22D4_CONEXIONES.md) |
| `pg_hba.conf` con reglas en mal orden | Primera coincidencia | [S16D4](S16D4_PG_HBA_CONF.md) |
| Editar el SPFILE a mano | Formato binario | [S19D3](S19D3_SPFILE_PFILE.md) |
| `SHUTDOWN ABORT` como costumbre | Desconocer la recuperación de instancia | [S19D4](S19D4_STARTUP_SHUTDOWN.md) |
| Un solo miembro de *redo* | No multiplexar | [S20D4](S20D4_REDO_LOGS.md) |
| Cuentas de aplicación con `DBA` | Comodidad | [S21D2](S21D2_ROLES.md) |
| Cuentas de servicio que caducan | Perfil de personas aplicado a servicios | [S21D4](S21D4_PROFILES.md) |
| Consultar ASH/AWR sin licencia | Desconocimiento | [S23D3](S23D3_AWR.md) |
| Reconstruir todos los índices "por rutina" | Folclore | [S24D2](S24D2_REINDEX.md), [S25D2](S25D2_SEGMENTOS.md) |
| Reiniciar antes de diagnosticar | Presión | [S26D3](S26D3_DIAGNOSTICO.md) |

---

## 6. Ejemplos ilustrativos: razonamiento integrado

### 6.1. "El ERP en PostgreSQL va cada semana más lento y el disco crece"

| Paso | Razonamiento | Conocimientos |
| --- | --- | --- |
| 1 | El crecimiento del disco supera al de los datos: posible hinchazón | [S24D4](S24D4_BLOAT.md) |
| 2 | `n_dead_tup` alto y "dead but not yet removable" en el registro de autovacuum | [S24D5](S24D5_LOGS.md) |
| 3 | `backend_xmin` antiguo: una sesión `idle in transaction` de un proceso de integración | [S22D3](S22D3_SESIONES.md) |
| 4 | Mitigar: terminar la sesión; `VACUUM` de las tablas más afectadas | [S17D4](S17D4_VACUUM.md) |
| 5 | Resolver: corregir el proceso; `idle_in_transaction_session_timeout` por rol | [S22D3](S22D3_SESIONES.md) |
| 6 | Recuperar espacio: `pg_repack` y `REINDEX CONCURRENTLY` en las tablas que no volverán a crecer | [S24D2](S24D2_REINDEX.md) |
| 7 | Prevenir: alerta sobre la edad de `backend_xmin` y sobre la hinchazón estimada | [S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md) |

### 6.2. "La base Oracle se detuvo de madrugada"

| Paso | Razonamiento | Conocimientos |
| --- | --- | --- |
| 1 | Registro de alertas: `ORA-19809` y sesiones esperando `log file switch (archiving needed)` | [S19D5](S19D5_ALERT_LOG.md), [S20D4](S20D4_REDO_LOGS.md) |
| 2 | FRA al 100 %: la copia de archivados falló (credencial caducada) | [S25D1](S25D1_MANTENIMIENTO_ORACLE.md) |
| 3 | Mitigar: copiar y borrar archivados con RMAN o ampliar temporalmente la FRA | [S18D4](S18D4_ARCHIVOS_FISICOS.md) |
| 4 | Resolver: renovar la credencial; alerta sobre fallos de copia y ocupación de la FRA | [S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md) |
| 5 | Análisis posterior: inventario de credenciales con caducidad | [S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md) |

### 6.3. "La auditoría pide demostrar quién puede modificar los datos de nóminas"

| Paso | Razonamiento | Conocimientos |
| --- | --- | --- |
| 1 | Extraer privilegios efectivos (directos, por roles, `PUBLIC`, privilegios `ANY`/superusuario) sobre las tablas de nóminas en ambos motores | [S21D3](S21D3_PRIVILEGIOS.md), [S16D3](S16D3_GRANT_REVOKE.md) |
| 2 | Identificar cuentas privilegiadas y su método de autenticación | [S21D1](S21D1_USUARIOS.md), [S16D2](S16D2_USUARIOS.md) |
| 3 | Mostrar la política de auditoría sobre esas tablas y la actividad del último trimestre | [S21D5](S21D5_AUDITORIA.md), [S24D5](S24D5_LOGS.md) |
| 4 | Aportar las actas de revisión de accesos y los cambios aprobados | [S26D2](S26D2_AUDITORIA.md) |

### 6.4. "Tras la recopilación nocturna, un informe crítico de Oracle tarda diez veces más"

| Paso | Razonamiento | Conocimientos |
| --- | --- | --- |
| 1 | AWR: cambio de `PLAN_HASH_VALUE` del informe tras la ventana de mantenimiento | [S23D3](S23D3_AWR.md) |
| 2 | `DBA_OPTSTAT_OPERATION_TASKS`: estadísticas nuevas de una tabla particionada; la partición del mes, casi vacía al recopilar | [S25D4](S25D4_ESTADISTICAS_ORACLE.md) |
| 3 | Mitigar: restaurar las estadísticas anteriores | [S25D4](S25D4_ESTADISTICAS_ORACLE.md) |
| 4 | Resolver: copiar estadísticas a las particiones nuevas, incrementales, y valorar SPM para el informe | [S13D2](S13D2_ESTADISTICAS.md) |

### 6.5. "Hay que poner en producción un nuevo PostgreSQL para una aplicación crítica"

| Paso | Conocimientos |
| --- | --- |
| Instalación con volúmenes separados y `initdb` con sumas de verificación e intercalación adecuada | [S14D1](S14D1_INSTALACION_AVANZADA.md), [S14D3](S14D3_INITDB.md) |
| Configuración de memoria, WAL, registros y autovacuum | [S15D1](S15D1_POSTGRESQL_CONF.md)–[S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Modelo de roles, `pg_hba.conf` con SCRAM y TLS, pgAudit | [S16D1](S16D1_ROLES.md)–[S16D5](S16D5_AUTENTICACION_SSL.md), [S26D2](S26D2_AUDITORIA.md) |
| PgBouncer, `reserved_connections`, tiempos máximos por rol | [S22D3](S22D3_SESIONES.md), [S22D4](S22D4_CONEXIONES.md) |
| `pg_stat_statements`, monitoreo con historial, alertas de archivado, XID y espacio | [S22D2](S22D2_VISTAS_ESTADISTICAS.md), [S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md) |
| `pg_cron` para el mantenimiento complementario | [S22D5](S22D5_JOBS.md) |
| Copias verificadas, réplica y procedimientos; lista "listo para producción" | [S26D4](S26D4_PROCEDIMIENTOS_OPERATIVOS.md) |

---

## 7. Enfoque profesional DBA

Al cierre de la Etapa II, el perfil del DBA es el de un administrador capaz de:

- **Construir** servidores PostgreSQL y Oracle con decisiones de instalación y configuración justificadas.
- **Asegurar** el acceso con modelos de identidad, privilegios mínimos, autenticación fuerte y auditoría protegida.
- **Gestionar el almacenamiento** de cada motor según su modelo (archivos por relación y MVCC frente a tablespaces, segmentos y *undo*).
- **Mantener** las bases con programas que vigilan lo automático y cubren lo que no lo es.
- **Observar** el comportamiento con las herramientas de cada motor, razonando por tiempo y esperas.
- **Operar** con procedimientos, gestión de cambios e incidentes, ensayos y documentación.
- **Comparar** ambos motores sin trasladar hábitos de uno a otro.

La Etapa III (*Rendimiento e internals*) profundizará en el funcionamiento interno y la optimización sobre esta base operativa.

---

## 8. Consideraciones técnicas

| Aspecto | Consideración al cerrar la etapa |
| --- | --- |
| Versiones | Las notas sobre PostgreSQL 18 y Oracle 23ai/26ai deben contrastarse con la documentación de la versión que se administre |
| Licencias | Toda funcionalidad de Oracle usada en producción debe estar cubierta por la edición y las opciones contratadas |
| Herramientas del ecosistema | En PostgreSQL, cada herramienta adicional (PgBouncer, pgBackRest, Patroni, pg_cron, pgAudit) tiene su propio ciclo de versiones y su documentación |
| Laboratorios | Los conceptos de la etapa se consolidan con la práctica en entornos propios (actividades de los días 6) |
| Temas de etapas siguientes | Copias y recuperación en profundidad, alta disponibilidad, rendimiento e *internals* se desarrollan en las próximas etapas |

---

## 9. Resumen conceptual

- La Etapa II ha cubierto la **administración profunda** de PostgreSQL (Mes 4: instalación, configuración, seguridad, almacenamiento y limpieza) y de Oracle (Mes 5: instalación y arquitectura, instancia, almacenamiento, seguridad), y la **administración operativa** de ambos (Mes 6: observación, mantenimiento, auditoría, diagnóstico y procedimientos).
- El **ciclo de vida** de un servidor —preparación, creación, configuración, seguridad, almacenamiento, puesta en producción, operación, mantenimiento, cambios e incidentes, evolución— conecta todos los temas.
- Los **hilos transversales** son la configuración, la seguridad, el almacenamiento, el mantenimiento, la observabilidad y la operación, con implementaciones distintas en cada motor.
- Los **principios** comunes: las decisiones iniciales pesan, mínimo privilegio, medir antes de cambiar, vigilar lo automático, el tiempo como métrica, operar en línea con red de seguridad, proteger por duplicado, registros fuera del alcance del administrado, licencias, documentar y ensayar.
- Los **escenarios integrados** muestran que los problemas reales se resuelven combinando conocimientos de varias semanas con un método ordenado.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL 17 — Documentation](https://www.postgresql.org/docs/17/)
- [PostgreSQL 18 — Release Notes](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL 17 — Server Administration](https://www.postgresql.org/docs/17/admin.html)

### Oracle Database

- [Oracle Database 19c — Documentation Library](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle Database 19c — Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 23ai — New Features Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/nfcoa/)
- [Oracle Database 19c — Database Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
