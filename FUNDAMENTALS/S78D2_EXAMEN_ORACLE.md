# Semana 78 · Día 2 — Evaluación final: Examen Oracle (guía de preparación)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** **guía de preparación**. Reúne el temario de Oracle Database de todo el itinerario con referencias a las semanas, los puntos clave de repaso, los errores conceptuales frecuentes y los criterios de valoración. No contiene preguntas ni ejercicios.
> **Versiones de referencia:** Oracle Database 19c (versión de soporte a largo plazo más extendida) y 23ai, indicando diferencias y **requisitos de licencia** (opciones y packs) cuando proceda.

---

## 1. Qué se evalúa

El examen comprueba el dominio de Oracle Database como **DBA profesional**: arquitectura e internals, administración de la instancia y del almacenamiento, seguridad, rendimiento, backup y recuperación con RMAN, alta disponibilidad (Data Guard, RAC) y migraciones, con **criterio sobre licencias** y sobre la elección entre alternativas.

| Dimensión | Qué se espera demostrar |
|---|---|
| Comprensión interna | SGA/PGA, procesos, redo/undo, consistencia de lectura, procesamiento SQL |
| Administración | Instancia, parámetros, almacenamiento, multitenant, usuarios y seguridad |
| Rendimiento | AWR/ASH (y sus licencias), planes, CBO, estadísticas, esperas |
| Continuidad | RMAN, recuperación, Flashback, Data Guard, FSFO, RAC |
| Criterio profesional | Licencias, versiones, alternativas y riesgos |

---

## 2. Criterios de valoración

| Nivel | Descripción |
|---|---|
| **Insuficiente** | Conoce nombres de componentes sin explicar su función; ignora las licencias |
| **Suficiente** | Explica los componentes y comandos principales; aplica procedimientos estándar |
| **Notable** | Relaciona internals con síntomas y decisiones (por ejemplo, undo con ORA-01555, redo con `log file sync`) |
| **Excelente** | Compara alternativas (Data Guard frente a RAC, Flashback frente a RMAN), conoce límites de versión y licencia, y propone verificaciones |

---

## 3. Temario con referencias

| Bloque | Contenidos | Semanas |
|---|---|---|
| Arquitectura | Instancia frente a base de datos, procesos y memoria, CDB/PDB | S3, S18 |
| Instancia | SQL*Plus, parámetros, SPFILE/PFILE, arranque y parada, alert log | S19 |
| Almacenamiento | Tablespaces, datafiles, control files, redo logs, undo, segmentos, extents, bloques, ASM | S20, S34 |
| Seguridad | Usuarios, roles, privilegios, perfiles, auditoría (Unified Auditing), TDE, Database Vault, hardening | S21, S65, S72 |
| Diccionario y monitorización | Diccionario de datos, vistas dinámicas `V$`, AWR, ASH, Scheduler | S23 |
| Mantenimiento | Segmentos, gestión de tablespaces, estadísticas, Scheduler | S25 |
| Programación | PL/SQL: bloques, procedimientos, funciones, paquetes, disparadores, excepciones, procesamiento masivo | S8, S12 |
| Internals de memoria | SGA (buffer cache, shared pool, redo buffer), PGA | S31 |
| Procesamiento SQL | Parsing, CBO, cursor sharing, planes de ejecución | S32 |
| Concurrencia | Undo y redo internals, consistencia de lectura, locks, latches y esperas | S33 |
| Rendimiento | Índices Oracle, CBO, `EXPLAIN PLAN`, `DBMS_XPLAN`, SQL Tuning Advisor, SQL Profiles, SPM | S35, S37 |
| Backup | RMAN, backup sets, image copies, archivelog, catálogo de recuperación | S42 |
| Recuperación | Restore, recover, PITR, recuperación de bloques, Flashback | S43 |
| Data Guard | Standby física, transporte de redo, servicios de aplicación, switchover, Broker, FSFO, modos de protección | S47–S48 |
| RAC | Clusterware, ASM avanzado, Cache Fusion, servicios y nodos | S49 |
| DR y pruebas | RPO/RTO, planes de DR, inmutabilidad, pruebas | S51–S52 |
| Migraciones | AutoUpgrade, Data Guard para migrar, XTTS, Data Pump, migraciones críticas | S64, S73 |
| Cloud y costes | OCI y servicios gestionados, licencias en la nube, costes | S62, S71D4 |
| Proyecto | DWH 19c, TAR con tres sitios y TDE, FSFO, RMAN, auditoría | S74–S77 |

---

## 4. Puntos clave de repaso

### 4.1 Arquitectura e instancia

- **Instancia** (SGA + procesos) frente a **base de datos** (archivos); en multitenant, la CDB contiene la raíz, la semilla y las PDB; operaciones a nivel de CDB frente a PDB.
- Procesos principales: DBWn, LGWR, CKPT, SMON, PMON, ARCn, MMON (AWR), y en Data Guard los procesos de transporte y aplicación.
- Arranque `NOMOUNT` → `MOUNT` → `OPEN` y qué se lee en cada fase (parámetros, control file, datafiles y redo); tipos de parada.
- SPFILE frente a PFILE; `SCOPE = MEMORY | SPFILE | BOTH`; parámetros estáticos y dinámicos.

### 4.2 Redo, undo y consistencia

- **Redo**: registra cambios para recuperación; LGWR escribe en el commit (`log file sync` como espera de los usuarios; `log file parallel write` en LGWR).
- **Undo**: imágenes anteriores para rollback y **consistencia de lectura**; `UNDO_RETENTION`; ORA-01555 (*snapshot too old*) por undo insuficiente o consultas muy largas.
- Grupos de redo y *standby redo logs*; `checkpoint not complete` por redo pequeño o E/S lenta.

### 4.3 Procesamiento SQL y rendimiento

- Parsing duro frente a blando; shared pool; variables de enlace; `CURSOR_SHARING` como mitigación, no como solución; ORA-04031.
- CBO: estadísticas (`DBMS_STATS`), histogramas, cardinalidad, *adaptive plans*; lectura de planes con `DBMS_XPLAN.DISPLAY_CURSOR` y estadísticas de ejecución.
- Estabilidad de planes: **SQL Plan Management** (incluido en Enterprise Edition), SQL Profiles (Tuning Pack), SQL Patch.
- **AWR, ASH y ADDM** requieren **Diagnostics Pack**; SQL Tuning Advisor y SQL Monitor requieren **Tuning Pack**; alternativa sin licencia: Statspack; `CONTROL_MANAGEMENT_PACK_ACCESS` y `DBA_FEATURE_USAGE_STATISTICS` (S71D4, S77D3).

### 4.4 Seguridad

- Usuarios, roles, privilegios de sistema y de objeto; peligro de los privilegios `ANY`; perfiles y verificación de contraseñas; cuentas solo de esquema (18c+); privilegios de esquema (23ai).
- Privilegios administrativos separados: `SYSDBA`, `SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC`.
- **Unified Auditing** (políticas, condiciones, modo puro); **TDE** (Advanced Security), keystore y `WALLET_ROOT`; Data Redaction (Advanced Security); VPD; Database Vault y Label Security (requisitos de licencia según versión).
- Análisis de privilegios (`DBMS_PRIVILEGE_CAPTURE`) y DBSAT.

### 4.5 RMAN y recuperación

- Backup sets frente a image copies; incrementales nivel 0/1 (diferenciales y acumulativos); *Block Change Tracking*; compresión (`BASIC` incluida; `LOW/MEDIUM/HIGH` con Advanced Compression).
- Catálogo de recuperación frente a control file; política de retención (ventana de recuperación); política de borrado de archivados con Data Guard.
- Recuperación completa e incompleta (`UNTIL TIME/SCN/SEQUENCE`), `RESETLOGS`, recuperación de bloques, `RECOVER TABLE` (12c+), validación (`RESTORE ... VALIDATE`).
- Flashback: Query, Version Query, Table (con *row movement*), Drop (papelera), Database (requiere logs de flashback o puntos de restauración garantizados).

### 4.6 Data Guard y RAC

- Standby física (aplicación de redo) y lógica; modos de protección **Maximum Performance / Availability / Protection** y su relación con SYNC/ASYNC y AFFIRM.
- **Broker** (DGMGRL): switchover (planificado, sin pérdida) frente a failover; **Fast-Start Failover** con observador (umbral, objetivo, apagado del primario aislado, reinstate con Flashback Database).
- **Active Data Guard** (licencia): standby abierta para consultas con aplicación de redo, Far Sync, DML redirigido.
- **RAC**: varias instancias sobre la misma base de datos (almacenamiento compartido), Cache Fusion, servicios, Clusterware, discos de votación; RAC protege frente a fallos de instancia/servidor, **no** frente a la pérdida del almacenamiento o del sitio (para eso, Data Guard) (S48–S49, MAA).

### 4.7 Migraciones y actualizaciones

- **AutoUpgrade** (analyze, deploy, punto de restauración garantizado), `COMPATIBLE` como punto de no retorno (S73D4).
- Data Guard para migrar a nuevo hardware con la misma *endianness*; XTTS con incrementales para distinta *endianness*; Data Pump (paralelo, `FLASHBACK_SCN`, importación por red); conversión a multitenant.
- Estabilidad de planes tras la actualización (SPM, STS).

### 4.8 Diferencias relevantes entre 19c y 23ai

| Área | 23ai (respecto a 19c) |
|---|---|
| Tipos y SQL | Tipo `BOOLEAN` en SQL, `SELECT` sin `FROM DUAL`, `IF [NOT] EXISTS` en DDL, `GROUP BY` por alias |
| JSON | Vistas de dualidad relacional–JSON, JSON Schema |
| Seguridad | Privilegios de esquema, desaparición de la auditoría tradicional (solo Unified Auditing) |
| IA y vectores | Tipo `VECTOR` y AI Vector Search |
| Distribución | Globally Distributed Database con replicación Raft |
| Metadatos | Anotaciones de esquema |

---

## 5. Errores conceptuales frecuentes

| Confusión | Lo correcto |
|---|---|
| "RAC es alta disponibilidad completa" | Protege instancias/servidores; no el almacenamiento ni el sitio: se combina con Data Guard |
| "Una standby se puede abrir para consultas sin coste" | Abrirla mientras aplica redo es Active Data Guard (licencia) |
| "AWR es gratuito porque viene instalado" | Usarlo requiere Diagnostics Pack |
| "Flashback Database sustituye a los backups" | Depende de los logs de flashback en la FRA; no protege frente a la pérdida de archivos o de la FRA |
| "Aumentar `COMPATIBLE` es inocuo" | Impide volver a la versión anterior con los mismos ficheros |
| "ORA-01555 se arregla con más redo" | Es un problema de undo (retención, tamaño) o de consultas excesivamente largas |
| "`CURSOR_SHARING = FORCE` arregla las aplicaciones sin binds" | Mitiga, con efectos en los planes; la solución es usar variables de enlace |
| "Maximum Protection es siempre la mejor opción" | Detiene el primario si no hay standby sincronizada: disponibilidad sacrificada |

---

## 6. Plan de repaso sugerido

| Día | Bloques |
|---|---|
| 1 | Arquitectura, instancia, almacenamiento, multitenant (S3, S18–S20, S34) |
| 2 | Internals: SGA/PGA, procesamiento SQL, undo/redo, esperas (S31–S33) |
| 3 | Rendimiento y licencias: CBO, planes, AWR/ASH, SPM, packs (S23, S35, S37, S71D4) |
| 4 | RMAN, recuperación, Flashback, Data Guard, FSFO, RAC (S42–S43, S47–S49) |
| 5 | Seguridad, migraciones y proyecto: Unified Auditing, TDE, AutoUpgrade, Data Pump; TAR y DWH en Veltara (S21, S64–S65, S74–S77) |

---

## 7. Relación con el proyecto final

| Tema del examen | Aplicación en Grupo Veltara |
|---|---|
| Actualización y estabilidad de planes | S75D2 (AutoUpgrade del DWH), S75D4 (SPM, STS) |
| Seguridad | S75D2 (TDE, Unified Auditing, DBSAT), S77D3 (packs y licencias) |
| Data Guard | S75D2 (standby de Barcelona), S76D2 (FSFO, observadores, servicios por rol), S77D2 (partición CPD1–CPD2) |
| RMAN y recuperación | S76D3 (backups desde la standby, catálogo), S76D4 (`RECOVER TABLE`, restauración en Barcelona) |
| Licencias | S74D4, S77D3 (H-03) |

---

## 8. Referencias

- [Oracle Database 19c — documentación](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle Database 23ai — documentación](https://docs.oracle.com/en/database/oracle/oracle-database/23/)
- [Oracle Database Licensing Information User Manual 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle Maximum Availability Architecture](https://www.oracle.com/database/technologies/high-availability/maa.html)
