# Semana 52 · Día 1 — Alta disponibilidad empresarial y recuperación: Auditoría de backups

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Auditoría de backups
> **Motores:** PostgreSQL (16/17/18) con pgBackRest/Barman, y Oracle Database (19c/23ai) con RMAN. Los conceptos son generales; las comprobaciones se indican por motor.

---

## 1. Introducción

### 1.1 Definición

Una **auditoría de backups** es una **revisión sistemática, independiente y documentada** del programa de copias de seguridad de una organización, que compara lo que **existe y funciona realmente** con lo que **establecen** la política de backups, los objetivos RPO/RTO, los requisitos de seguridad y la normativa aplicable, y que produce **hallazgos** y **acciones correctivas** respaldados por **evidencia**.

No se limita a comprobar que "los trabajos de backup terminan bien": verifica la **cobertura** (¿está todo protegido?), la **suficiencia** (¿permite cumplir RPO/RTO y retención?), la **seguridad** (cifrado, inmutabilidad, accesos), la **recuperabilidad** demostrada (pruebas) y la **gobernanza** (responsables, documentación, revisión).

### 1.2 Propósito

- Detectar **bases de datos sin protección** o con protección insuficiente antes de que se necesite restaurarlas.
- Verificar el **cumplimiento** de la política interna y de normas externas.
- Aportar **evidencia** a auditores, clientes y reguladores.
- Identificar **riesgos** (copias en el mismo sitio, credenciales compartidas, claves no custodiadas, pruebas inexistentes).
- Impulsar la **mejora continua** del programa de backups.

### 1.3 Importancia y contexto

Esta última semana de la Etapa IV cierra el ciclo: tras aprender a hacer backups (semanas 40–43), a replicar (44–50) y a planificar la recuperación (51), se aprende a **comprobar de forma rigurosa** que todo ello está realmente en su sitio. Hoy la auditoría de backups; después las pruebas de restauración (día 2) y de failover (día 3), los runbooks (día 4) y las lecciones aprendidas (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Auditoría frente a supervisión frente a pruebas

| Actividad | Pregunta | Frecuencia | Quién |
|---|---|---|---|
| **Supervisión** | ¿Han terminado bien los backups de hoy? | Continua | Operación (DBA) |
| **Pruebas de restauración** | ¿Se puede restaurar este backup dentro del RTO? | Periódica | DBA / equipo de DR |
| **Auditoría** | ¿El programa de backups, en su conjunto, cumple la política y protege lo que debe, con evidencia? | Periódica (por ejemplo, anual o semestral) y tras cambios importantes | Auditoría interna, seguridad, o un DBA independiente del sistema auditado, con apoyo del equipo |

La auditoría **usa** la supervisión y las pruebas como **evidencia**, pero añade la verificación de cobertura, configuración, seguridad y gobernanza.

### 2.2 Marco de referencia: la política de backups

La auditoría necesita **criterios**. Normalmente provienen de una **política de backups** que define, por tier de sistema (S51D1):

| Elemento de la política | Ejemplo |
|---|---|
| Alcance | Todas las bases de datos de producción y las de preproducción con datos reales |
| Frecuencia | Completo semanal + incremental diario + archivado continuo de WAL/redo |
| RPO/RTO | Por tier y escenario |
| Retención | 35 días operativa; mensuales 13 meses; anuales 7 años (según normativa) |
| Ubicación | Copia local + copia externa en otra región/cuenta (3-2-1-1-0) |
| Seguridad | Cifrado AES-256; claves en KMS; copia inmutable 35 días |
| Pruebas | Restauración automática mensual; DR anual |
| Supervisión | Alertas ante fallos y ante backups no ejecutados |
| Responsables | Propietario de la política, operadores, aprobadores de excepciones |
| Excepciones | Procedimiento de aprobación y caducidad |

Las normas y marcos externos aportan criterios adicionales. Algunos ejemplos habituales: **ISO/IEC 27001:2022** (control del Anexo A sobre copias de seguridad de la información), **NIST SP 800-53** (controles de contingencia relacionados con el backup y la recuperación del sistema), los **CIS Controls** (recuperación de datos) y la normativa sectorial aplicable.

### 2.3 Dimensiones de la auditoría

| Dimensión | Qué se verifica |
|---|---|
| **Inventario y cobertura** | Todas las bases de datos existentes están identificadas y tienen backup configurado |
| **Ejecución** | Los backups se ejecutan según la frecuencia y terminan correctamente |
| **Completitud** | Backups + WAL/redo continuos + metadatos (control file, catálogo, manifiestos) |
| **Retención** | La retención real coincide con la política; la ventana de PITR es la esperada |
| **Ubicación y aislamiento** | Copias externas, separación administrativa, inmutabilidad |
| **Seguridad** | Cifrado, gestión de claves, accesos con mínimo privilegio, auditoría de accesos |
| **Recuperabilidad** | Evidencia de restauraciones probadas y RTA/RPA medidos |
| **Supervisión y alertas** | Existen, funcionan y alguien las atiende |
| **Documentación y gobernanza** | Política aprobada, responsables, runbooks, excepciones gestionadas |

### 2.4 Evidencia

| Tipo | Ejemplos |
|---|---|
| **Configuración** | Archivos de configuración de pgBackRest, `SHOW ALL` de RMAN, políticas de bloqueo de objetos |
| **Registros** | Historial de trabajos (`pgbackrest info`, `V$RMAN_BACKUP_JOB_DETAILS`, catálogo `RC_*`) |
| **Consultas** | Estado del archivado, ventanas de recuperación, informes `REPORT NEED BACKUP` |
| **Pruebas** | Informes de restauración y DR con tiempos y resultados |
| **Accesos** | Políticas IAM, roles, listas de usuarios con acceso al repositorio |
| **Documentos** | Política, inventario, runbooks, aprobaciones de excepciones |

La evidencia debe ser **verificable**, **fechada** y, cuando sea posible, **obtenida directamente** por el auditor (no solo declarada).

---

## 3. Arquitectura: el proceso de auditoría

### 3.1 Fases

```text
1. PLANIFICACIÓN
   · Alcance (sistemas, entornos, periodo), criterios (política, normas), equipo, calendario.
   · Solicitud de información y accesos de lectura.

2. INVENTARIO Y CONCILIACIÓN
   · Lista de bases de datos según la CMDB / inventario oficial.
   · Lista real obtenida por descubrimiento (servidores, instancias, clústeres, bases de datos).
   · Lista de bases de datos protegidas según las herramientas de backup.
   · Conciliación de las tres listas.

3. REVISIÓN TÉCNICA
   · Configuración, ejecución, completitud, retención, ubicación, seguridad, supervisión.

4. REVISIÓN DE EVIDENCIA DE RECUPERABILIDAD
   · Pruebas realizadas en el periodo; muestreo y, si procede, prueba de restauración presenciada.

5. HALLAZGOS
   · Clasificación por gravedad; validación con los responsables.

6. INFORME
   · Resumen ejecutivo, alcance, metodología, hallazgos, recomendaciones, plan de acción.

7. SEGUIMIENTO
   · Verificación del cierre de las acciones.
```

### 3.2 Conciliación del inventario

```text
          Inventario oficial (CMDB)        Descubrimiento real        Herramientas de backup
               ERP, CRM, FACT                ERP, CRM, FACT,             ERP, FACT, LEGACY
               BI                            BI, ANALYTICS_TMP
                                                    │
Resultado:
  · CRM: existe y está en la CMDB, pero NO tiene backup              → hallazgo crítico
  · ANALYTICS_TMP: existe, no está en la CMDB ni tiene backup         → hallazgo (¿datos reales?)
  · LEGACY: tiene backup, pero no existe → backups huérfanos           → hallazgo (coste, retención, datos)
  · BI: en CMDB y real, backup configurado pero sin éxito en 12 días   → hallazgo alto (ver ejecución)
```

La conciliación suele ser la fase que descubre los riesgos más graves: **bases de datos nuevas que nadie añadió al backup**.

### 3.3 Clasificación de hallazgos

| Gravedad | Criterio | Ejemplo |
|---|---|---|
| **Crítica** | Riesgo de pérdida irreversible de datos importantes | Base de datos de producción sin backup; claves de cifrado sin custodia |
| **Alta** | Incumplimiento de RPO/RTO o de controles esenciales | Archivado de WAL/redo interrumpido; sin copia externa; sin pruebas en 12 meses |
| **Media** | Debilidad que reduce la protección | Copia externa sin inmutabilidad; credenciales con permisos excesivos |
| **Baja** | Mejora de documentación o eficiencia | Runbook desactualizado; nomenclatura inconsistente |

---

## 4. Funcionamiento interno: comprobaciones técnicas

### 4.1 Lista de comprobación (extracto)

| Nº | Comprobación | PostgreSQL | Oracle |
|---|---|---|---|
| 1 | La base de datos tiene backup configurado | Stanza en pgBackRest / servidor en Barman | Trabajos RMAN / registro en el catálogo |
| 2 | Último backup completo dentro de la frecuencia | `pgbackrest info` | `V$RMAN_BACKUP_JOB_DETAILS`, `RC_RMAN_BACKUP_JOB_DETAILS` |
| 3 | Archivado continuo sin fallos | `pg_stat_archiver`, `pgbackrest check` | `V$ARCHIVE_DEST_STATUS`, backups de archived logs |
| 4 | Ventana de PITR ≥ la política | Rango de WAL y backups en `info` | `RECOVERY WINDOW`, `REPORT NEED BACKUP` |
| 5 | Copia externa existente y al día | Segundo repositorio (`repo2`) | Backups en SBT/nube, duplexing |
| 6 | Copia inmutable | Bloqueo de objetos en el repositorio | Retención bloqueada en el destino, ZDLRA |
| 7 | Cifrado | `repoN-cipher-type` | `CONFIGURE ENCRYPTION`, columna `ENCRYPTED` de los backups |
| 8 | Claves custodiadas y recuperables | Clave del repositorio en KMS/bóveda | Backup del keystore TDE, contraseñas de cifrado |
| 9 | Metadatos protegidos | Información del repositorio en todas las copias | Autobackup de control file/spfile; catálogo respaldado |
| 10 | Operaciones no recuperables detectadas | Tablas `UNLOGGED` (no respaldadas) | `REPORT UNRECOVERABLE`, `FORCE LOGGING` |
| 11 | Retención del repositorio de metadatos | — | `CONTROL_FILE_RECORD_KEEP_TIME` > ventana (sin catálogo) |
| 12 | Integridad verificada | `pgbackrest verify`, checksums | `RESTORE ... VALIDATE`, `VALIDATE BACKUPSET` |
| 13 | Pruebas de restauración en el periodo | Informes de pruebas | Informes de pruebas |
| 14 | Alertas configuradas y atendidas | Monitorización de trabajos y archivado | Ídem |
| 15 | Accesos con mínimo privilegio | Usuarios/roles del repositorio, IAM | Usuarios con `SYSBACKUP`, acceso al catálogo y al destino |

### 4.2 Muestreo

En entornos con cientos de bases de datos, algunas comprobaciones (por ejemplo, presenciar restauraciones) se hacen por **muestreo**:

- Incluir siempre los sistemas **tier 0–1**.
- Muestra aleatoria del resto.
- Incluir casos de riesgo (sistemas recién creados, migrados, con excepciones aprobadas).

Las comprobaciones automatizables (cobertura, antigüedad, archivado) se aplican al **100 %**.

### 4.3 Indicadores del programa (KPI)

| Indicador | Objetivo orientativo |
|---|---|
| % de bases de datos de producción con backup configurado | 100 % |
| % de backups correctos en el periodo | ≥ 99 % |
| % de bases de datos con copia externa e inmutable (tier 0–1) | 100 % |
| Bases de datos con huecos de archivado en el periodo | 0 |
| % de sistemas tier 0–1 con prueba de restauración en los últimos N meses | 100 % |
| RTA/RPA medidos frente a objetivos | Dentro de objetivos |
| Excepciones vigentes y caducadas | Ninguna caducada |
| Antigüedad media de hallazgos abiertos | Decreciente |

### 4.4 Auditoría continua

Muchas comprobaciones pueden ejecutarse **automáticamente** a diario (*continuous compliance*): un proceso recorre el inventario, consulta las herramientas de backup y genera un informe o alertas. La auditoría periódica entonces se centra en lo que no se automatiza (gobernanza, accesos, documentación, muestreo de pruebas) y en verificar que el control automático funciona.

---

## 5. Conceptos técnicos importantes

### 5.1 Puntos ciegos frecuentes

| Punto ciego | Ejemplo |
|---|---|
| Bases de datos nuevas | Creadas por un proyecto sin pasar por el alta en backups |
| Bases de datos adicionales dentro de un clúster/CDB | PostgreSQL respalda el clúster completo (bien), pero un `pg_dump` selectivo no incluye bases nuevas; en Oracle, PDBs enchufadas con particularidades |
| Tablas `UNLOGGED` / operaciones `NOLOGGING` | Datos que no se recuperan desde WAL/redo |
| Configuración y secretos | Backups de datos sin `pg_hba.conf`, wallets, keystores, configuración de Patroni |
| Repositorios externos "olvidados" | Copia externa configurada que dejó de recibir datos tras un cambio de credenciales |
| Retención real distinta de la declarada | Políticas de ciclo de vida que borran antes |
| Entornos no productivos con datos reales | Sin backup ni protección equivalente |
| Bases de datos en servicios gestionados o en Kubernetes | Responsabilidades compartidas no verificadas |

### 5.2 Independencia y objetividad

- El auditor no debería auditar sistemas que administra directamente; si es un DBA, que sea de otro equipo o con revisión de un tercero.
- Las conclusiones se basan en evidencia, no en declaraciones.
- Los hallazgos se comunican sin culpabilizar personas (el objetivo es mejorar el sistema, día 5).

### 5.3 Auditoría de accesos

| Pregunta | Riesgo |
|---|---|
| ¿Quién puede **borrar** backups? | Borrado malicioso o accidental |
| ¿Quién puede **cambiar** retenciones y políticas de inmutabilidad? | Desactivación de protecciones |
| ¿Quién puede **restaurar** (y por tanto leer todos los datos)? | Exfiltración |
| ¿Se usan credenciales personales o compartidas? | Falta de trazabilidad |
| ¿Hay credenciales estáticas en servidores? | Robo y reutilización |
| ¿Se registran y revisan los accesos? | Ataques no detectados |

---

## 6. Ejemplos ilustrativos

### 6.1 Cobertura y antigüedad en PostgreSQL (pgBackRest)

```bash
# Salida JSON de todas las stanzas del repositorio
pgbackrest info --output=json > /tmp/pgbackrest_info.json

# Resumen: última copia completa y último backup de cada stanza (ejemplo con jq)
jq -r '.[] | [.name,
              (.backup | map(select(.type=="full")) | last | .timestamp.stop | todate),
              (.backup | last | .timestamp.stop | todate),
              (.archive | last | .max)] | @tsv' /tmp/pgbackrest_info.json
```

```text
pg-erp    2026-12-13T02:41:10Z  2026-12-15T02:12:55Z  000000080000000A0000003F
pg-crm    2026-11-29T02:30:02Z  2026-12-01T02:11:40Z  000000030000000400000012
```

**Interpretación:** `pg-crm` no tiene backups desde el 1 de diciembre y el último WAL archivado es antiguo: hallazgo **alto** (o **crítico** si es tier 0–1). La estructura exacta del JSON depende de la versión de pgBackRest.

### 6.2 Estado del archivado en cada clúster

```sql
SELECT now() - last_archived_time AS antiguedad_ultimo_archivado,
       failed_count, last_failed_wal, last_failed_time
FROM   pg_stat_archiver;
```

**Qué representa:** evidencia de que el archivado continuo funciona (o no) en el momento de la auditoría; combinada con el histórico de la monitorización, demuestra la continuidad en el periodo.

### 6.3 Cobertura en Oracle desde el catálogo de recuperación

```sql
-- Último backup de base de datos y de archived logs por base de datos registrada
SELECT d.name,
       MAX(CASE WHEN j.input_type IN ('DB FULL','DB INCR') AND j.status = 'COMPLETED' THEN j.end_time END) AS ultimo_backup_bd,
       MAX(CASE WHEN j.input_type = 'ARCHIVELOG' AND j.status = 'COMPLETED' THEN j.end_time END)          AS ultimo_backup_arch,
       SUM(CASE WHEN j.status LIKE 'FAILED%' AND j.start_time > SYSDATE - 30 THEN 1 ELSE 0 END)          AS fallos_30d
FROM   rc_database d
LEFT   JOIN rc_rman_backup_job_details j ON j.db_key = d.db_key
GROUP  BY d.name
ORDER  BY ultimo_backup_bd NULLS FIRST;
```

**Qué representa:** una vista consolidada para todas las bases de datos registradas en el catálogo; las que aparecen primero (sin backup o con el más antiguo) son las prioritarias. Las bases de datos no registradas en el catálogo **no aparecen**: por eso se concilia con el inventario.

### 6.4 Comprobaciones RMAN por base de datos

```text
RMAN> SHOW RETENTION POLICY;
RMAN> SHOW CONTROLFILE AUTOBACKUP;
RMAN> SHOW ENCRYPTION FOR DATABASE;
RMAN> REPORT NEED BACKUP;
RMAN> REPORT UNRECOVERABLE;
RMAN> RESTORE DATABASE PREVIEW SUMMARY;
```

```sql
SELECT force_logging, log_mode, flashback_on FROM v$database;
SELECT name, value FROM v$parameter WHERE name = 'control_file_record_keep_time';
SELECT COUNT(*) AS backup_sets_cifrados FROM v$backup_piece WHERE encrypted = 'YES' AND completion_time > SYSDATE - 7;
```

**Qué representa:** evidencia de la configuración (retención, autobackup, cifrado), de la suficiencia de los backups según la política y de la ausencia de operaciones no recuperables.

### 6.5 Hallazgo documentado

```text
HALLAZGO H-07 — Gravedad: ALTA
Criterio:  Política de backups §4.2: "Toda base de datos tier 1 dispondrá de una copia externa
           inmutable con retención mínima de 35 días."
Condición: La base de datos FACT (Oracle 19c, tier 1) envía backups a SBT (nube), pero el bucket
           no tiene regla de retención bloqueada. Las credenciales del servidor de base de datos
           pueden borrar objetos (política IAM revisada el 2026-12-12).
Evidencia: Captura de la configuración del bucket; política IAM; prueba de borrado de un objeto
           de prueba con éxito (2026-12-12 10:41).
Riesgo:    Un atacante con acceso al servidor podría borrar las copias externas.
Recomendación: Activar retención bloqueada de 35 días; retirar el permiso de borrado a las
           credenciales del servidor; alinear RMAN RETENTION POLICY.
Responsable / fecha: Equipo DBA Oracle + Seguridad Cloud / 2027-01-31.
```

**Qué representa:** un hallazgo bien formulado: criterio, condición observada, evidencia, riesgo, recomendación, responsable y fecha.

---

## 7. Comparación entre motores

| Aspecto auditado | PostgreSQL | Oracle |
|---|---|---|
| Fuente de historial | pgBackRest/Barman (`info`), monitorización | Control file (`V$`), catálogo (`RC_*`) |
| Vista consolidada multi-base de datos | Repositorio común / monitorización | Catálogo de recuperación |
| Continuidad de logs | `pg_stat_archiver`, `pgbackrest check` | `V$ARCHIVE_DEST_STATUS`, `V$ARCHIVED_LOG`, backups de archived logs |
| Suficiencia según política | Rango de backups y WAL frente a la política | `REPORT NEED BACKUP`, `REPORT OBSOLETE` |
| Datos no recuperables | Tablas `UNLOGGED` | `REPORT UNRECOVERABLE`, `NOLOGGING` |
| Integridad | `pgbackrest verify`, `pg_verifybackup` | `RESTORE ... VALIDATE`, `VALIDATE` |
| Metadatos críticos | Información del repositorio | Autobackup, catálogo, DBID |

---

## 8. Enfoque profesional DBA

- **Mantener una política de backups** clara y aprobada, que sirva de criterio de auditoría.
- **Conciliar inventarios** de forma automática y periódica (oficial, real, protegido).
- **Automatizar las comprobaciones técnicas** (cobertura, antigüedad, archivado, cifrado) como auditoría continua.
- **Conservar la evidencia** de backups, pruebas y configuraciones con fechas.
- **Revisar accesos** al repositorio y a las herramientas de backup.
- **Formular hallazgos** con criterio, condición, evidencia, riesgo y recomendación, y hacer **seguimiento** hasta su cierre.
- **Colaborar** con auditoría interna y seguridad con transparencia y sin ocultar debilidades.

---

## 9. Consideraciones técnicas

- **Una auditoría basada solo en "el trabajo terminó OK"** no detecta bases de datos ausentes, huecos de archivado ni copias inservibles.
- **Las herramientas solo muestran lo que conocen**: la conciliación con el inventario es imprescindible.
- **La evidencia declarada** (sin verificación) tiene poco valor.
- **Los periodos auditados** deben cubrir la continuidad (no solo el estado del día de la auditoría).
- **El acceso del auditor** debe ser de solo lectura y no introducir riesgos.
- **Las consultas y salidas** dependen de las versiones de las herramientas.

---

## 10. Resumen conceptual

- La **auditoría de backups** verifica de forma independiente y con evidencia que el programa de backups cumple la **política**, los **RPO/RTO** y la normativa.
- Dimensiones: **inventario y cobertura**, **ejecución**, **completitud**, **retención**, **ubicación y aislamiento**, **seguridad**, **recuperabilidad**, **supervisión** y **gobernanza**.
- Fases: planificación, **conciliación de inventarios**, revisión técnica, revisión de pruebas, hallazgos, informe y seguimiento.
- Los hallazgos se clasifican por gravedad y se formulan con criterio, condición, evidencia, riesgo y recomendación.
- Las comprobaciones repetibles se automatizan (**auditoría continua**); la auditoría periódica se centra en lo demás.
- Fuentes: pgBackRest/Barman y `pg_stat_archiver` (PostgreSQL); `V$`, catálogo `RC_*` y comandos `REPORT`/`VALIDATE` de RMAN (Oracle).

---

## 11. Referencias y documentación

- ISO/IEC 27001:2022 — Anexo A, control de copias de seguridad de la información
- [NIST SP 800-53 Rev. 5 — Contingency Planning (CP) controls](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [CIS Critical Security Controls — Data Recovery](https://www.cisecurity.org/controls)
- [pgBackRest — Command Reference (info, check, verify)](https://pgbackrest.org/command.html)
- [PostgreSQL — pg_stat_archiver](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ARCHIVER-VIEW)
- [Oracle Database Backup and Recovery Reference — REPORT, VALIDATE, SHOW](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [Oracle Database Backup and Recovery Reference — Recovery Catalog Views (RC_*)](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
