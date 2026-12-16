# Semana 78 · Día 3 — Evaluación final: Troubleshooting (guía de preparación)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** **guía de preparación** para la evaluación de resolución de problemas en PostgreSQL y Oracle. Reúne el método, los patrones de problemas por área con referencias a las semanas, las herramientas que hay que dominar, la forma de presentar un diagnóstico y los criterios de valoración. No contiene casos para resolver ni preguntas.

---

## 1. Qué se evalúa

La capacidad de **diagnosticar y resolver problemas** de bases de datos de forma **metódica, segura y explicable**, como lo haría un DBA senior durante un incidente (S70). Se valora tanto el **resultado** (encontrar la causa y mitigar) como el **proceso** (método, evidencias, seguridad de los datos, comunicación).

| Dimensión | Qué se espera demostrar |
|---|---|
| Método | Recorrido por capas, hipótesis falsables, pruebas discriminantes, "¿qué ha cambiado?" (S70D3) |
| Conocimiento de patrones | Reconocer rápidamente los síntomas de los problemas frecuentes de cada motor |
| Herramientas | Usar las vistas, logs y utilidades adecuadas, conforme a las licencias |
| Seguridad | Mitigar sin empeorar: preservar evidencias, no perder datos, acciones reversibles |
| Comunicación | Explicar el diagnóstico, el nivel de confianza, las opciones y la recomendación |

---

## 2. Criterios de valoración

| Nivel | Descripción |
|---|---|
| **Insuficiente** | Acciones al azar (reiniciar, cambiar parámetros) sin evidencias; riesgo para los datos |
| **Suficiente** | Encuentra la causa en problemas habituales con las herramientas básicas |
| **Notable** | Método explícito, hipótesis verificadas, mitigación segura y causa raíz identificada |
| **Excelente** | Además, distingue síntoma de causa, considera efectos secundarios (replicación, backups, aplicaciones), propone prevención y comunica con claridad |

---

## 3. Método que se espera aplicar

```text
 1. Entender el síntoma y el impacto (quién, qué, desde cuándo, cuánto)          → clasificación (S70D2)
 2. Barrido rápido por capas (aplicación → red → pooler → instancia → sesiones → SQL → SO → almacenamiento → dependencias)
 3. ¿Qué ha cambiado? (despliegues, parámetros, estadísticas, volumen, infraestructura)
 4. Hipótesis ordenadas por probabilidad y facilidad de verificación
 5. Prueba discriminante para cada hipótesis (dato que la confirma o la refuta)
 6. Preservar evidencias antes de acciones destructivas (S70D1 §4.3)
 7. Mitigación segura y reversible → verificación del efecto
 8. Causa raíz y prevención (postmortem, S70D5)
 9. Comunicación del diagnóstico, la confianza, las opciones y la recomendación
```

---

## 4. Patrones por área (temario con referencias)

### 4.1 Conectividad y conexiones

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| No se puede conectar | `pg_hba.conf` (orden de reglas), `listen_addresses`, TLS/certificados, DNS, cortafuegos | Listener, servicio no registrado/no iniciado (ORA-12514), ORA-12541, TNS, TCPS | S10, S16, S19, S65 |
| Conexiones agotadas | `too many clients`; sesiones `idle in transaction`; pooler mal dimensionado | ORA-00018/ORA-00020 (sesiones/procesos), ORA-12516/12520 | S15, S50, S70D3 |
| Conexión al nodo equivocado tras un failover | Endpoint/DNS cacheado, cadena sin `target_session_attrs` | Servicio sin rol, cliente sin FAN | S76D1–D2 |

### 4.2 Bloqueos y concurrencia

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Sesiones esperando | `pg_locks`, `pg_blocking_pids()`, cadena hasta el bloqueador raíz | `V$SESSION.BLOCKING_SESSION`, `enq: TX - row lock contention`, `DBA_WAITERS` | S11, S33, S70D3 |
| Aplicación parada tras un DDL | Cola de bloqueos detrás de un `ACCESS EXCLUSIVE` (falta de `lock_timeout`) | `DDL_LOCK_TIMEOUT`, `library cache lock` | S71D1 |
| Interbloqueos | `deadlock detected` en el log | ORA-00060 y archivo de traza | S11 |

### 4.3 Rendimiento de consultas

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Una consulta se volvió lenta | Cambio de plan (`auto_explain`, `pg_stat_statements`), estadísticas desactualizadas, error de cardinalidad, bloat | Cambio de `plan_hash_value` (AWR/`V$SQL`), estadísticas, *bind peeking*; SPM para fijar | S13, S36–S37, S75D4 |
| CPU alta | Consultas costosas, falta de índices, demasiada concurrencia | AAS en CPU, SQL principales (ASH) | S39, S70D3 |
| E/S alta | `IO:DataFileRead`, lecturas de buffers en `EXPLAIN (BUFFERS)`, `pg_stat_io` | `db file sequential/scattered read` | S39 |
| Latencia de commit | `IO:WALSync`, `SyncRep` (réplica síncrona lenta) | `log file sync`, transporte SYNC de Data Guard | S29, S33, S68D3 |
| Errores de memoria | `out of memory`, OOM killer, `work_mem` × sesiones | ORA-04031 (shared pool), ORA-04030 (PGA) | S15, S31 |

### 4.4 Espacio y mantenimiento

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Disco lleno / escrituras detenidas | `pg_wal` lleno (slot inactivo, archivado fallido); nunca borrar WAL a mano | ORA-00257 (FRA/archivado), ORA-01653/01654 (tablespace) | S29, S20, S70D3 |
| Crecimiento sin datos nuevos | Bloat (vacuum insuficiente, transacciones largas) | Fragmentación, segmentos sin reorganizar | S24, S30, S25 |
| Riesgo de wraparound | `age(datfrozenxid)`, avisos de vacuum, horizonte retenido | — | S28, S30 |
| Undo | — | ORA-01555, ORA-30036 | S33 |

### 4.5 Replicación y alta disponibilidad

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Retraso de réplica | Red, E/S de la réplica, conflictos de recuperación, consultas largas en la réplica | Transport lag frente a apply lag (`V$DATAGUARD_STATS`), huecos (`V$ARCHIVE_GAP`) | S44, S47–S48 |
| Replicación lógica detenida | Conflicto de clave, tabla sin identidad, DDL no aplicado en el suscriptor | GoldenGate (si aplica) | S45, S64D3 |
| Failover inesperado o que no se produce | DCS (latencia, quórum), TTL, watchdog, `failsafe_mode` | Observador, umbral, condiciones de FSFO | S46, S48, S68D4, S77D2 |
| Riesgo de dos primarios | Partición sin quórum, failover forzado | Failover sin observador ni apagado del primario | S46, S68D4 |

### 4.6 Backup y recuperación

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Backup fallido | Archivado (`pg_stat_archiver`), espacio del repositorio/spool, permisos | RMAN: espacio, catálogo, canales, archivados borrados | S40–S42, S76D3 |
| Restauración que no alcanza el objetivo | WAL ausente en el archivo, línea de tiempo equivocada | Archivados ausentes, incarnation, `RESETLOGS` | S41, S43 |
| Corrupción | Errores de checksum, `amcheck` | ORA-01578, `RMAN VALIDATE`, recuperación de bloques | S43, S73D3 |

### 4.7 Errores internos y plataforma

| Síntoma | PostgreSQL | Oracle | Semanas |
|---|---|---|---|
| Caída del proceso/instancia | Log del servidor, `dmesg` (OOM), *core dumps* | Alert log, ADR (`adrci`), ORA-00600/07445 → base de conocimiento y SR | S19, S70D3–D4 |
| Problemas del SO | `vmstat`, `iostat`, `pidstat`, THP, *huge pages*, límites | Ídem; parámetros del kernel del paquete de preinstalación | S9, S75D1–D2 |
| Contenedores / Kubernetes | Volúmenes, reinicios de pods, operador | — | S57–S59 |

---

## 5. Herramientas que hay que dominar

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Sesiones y esperas | `pg_stat_activity` | `V$SESSION`, `V$SESSION_WAIT` |
| Bloqueos | `pg_locks`, `pg_blocking_pids` | `V$LOCK`, `BLOCKING_SESSION` |
| SQL costoso | `pg_stat_statements` | `V$SQL`, `V$SQLSTATS`; AWR/ASH (Diagnostics Pack) o Statspack |
| Planes | `EXPLAIN (ANALYZE, BUFFERS)`, `auto_explain` | `DBMS_XPLAN.DISPLAY_CURSOR`, SQL Monitor (Tuning Pack) |
| Replicación | `pg_stat_replication`, `pg_replication_slots`, `pg_stat_subscription` | `V$DATAGUARD_STATS`, DGMGRL `SHOW CONFIGURATION/DATABASE` |
| HA | `patronictl list`, API de Patroni, `etcdctl` | DGMGRL `SHOW FAST_START FAILOVER`, `SHOW OBSERVER`, `srvctl` |
| Errores y trazas | Log del servidor | Alert log, `adrci`, IPS, AHF/TFA |
| Backups | `pgbackrest info/check/verify` | RMAN `LIST`, `REPORT`, `VALIDATE`, `V$RMAN_BACKUP_JOB_DETAILS` |
| Sistema operativo | `top`, `vmstat`, `iostat`, `pidstat`, `ss`, `dmesg`, `journalctl` | Ídem |

---

## 6. Cómo presentar un diagnóstico

```text
 Síntoma e impacto:   qué ocurre, a quién afecta, desde cuándo, severidad
 Evidencias:          datos observados (vistas, logs, métricas) con su fuente
 Hipótesis:           confirmadas y descartadas, con la prueba discriminante de cada una
 Causa inmediata:     lo que provoca el síntoma ahora
 Mitigación:          acción segura propuesta, su riesgo, su reversibilidad y cómo se verifica
 Causa raíz:          por qué fue posible (factores contribuyentes, S70D5)
 Prevención:          cambios de configuración, proceso, monitorización o diseño
 Confianza:           alta / media / baja, y qué la aumentaría
```

Esta estructura es la misma que se usa en la comunicación con el coordinador de un incidente y en el postmortem (S70D3 §5.4, S70D5).

---

## 7. Errores frecuentes en la resolución de problemas

| Error | Consecuencia |
|---|---|
| Reiniciar antes de capturar evidencias | Causa desconocida; repetición |
| Cambiar varias cosas a la vez | No se sabe qué funcionó |
| Confundir síntoma con causa (CPU alta, disco lleno) | Mitigación que no resuelve |
| Anclarse en la primera hipótesis | Tiempo perdido (S70D3 §4.4) |
| Acciones con riesgo para los datos sin decisión (borrar WAL, `pg_resetwal`, `RESETLOGS`) | Pérdida o corrupción de datos |
| Usar herramientas de Oracle no licenciadas | Problema de licencias añadido |
| No comprobar efectos secundarios (réplicas, backups, CDC) | Nuevos problemas tras la "solución" |

---

## 8. Plan de repaso sugerido

| Día | Contenido |
|---|---|
| 1 | Método y sesgos (S70D3); captura de evidencias (S70D1) |
| 2 | Patrones de PostgreSQL: conexiones, bloqueos, vacuum/wraparound, WAL/slots (S22, S24, S28–S30, S44) |
| 3 | Patrones de Oracle: esperas, undo/redo, FRA, ORA-04031, ADR (S23, S31–S33) |
| 4 | Rendimiento de consultas en ambos motores (S36–S37, S75D4) |
| 5 | HA, replicación y recuperación; casos reales del proyecto (S76, S77D2, S77D6) |

---

## 9. Referencias

- Diagnóstico de incidentes: S70D3 · Gestión de incidentes: S70D1 · Postmortem: S70D5
- [Google SRE Book — Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)
- [PostgreSQL — Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring.html)
- [Oracle Database Performance Tuning Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database Error Messages 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
