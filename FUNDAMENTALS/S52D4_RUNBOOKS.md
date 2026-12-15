# Semana 52 · Día 4 — Alta disponibilidad empresarial y recuperación: Runbooks

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Runbooks (procedimientos operativos)
> **Motores:** PostgreSQL (16/17/18) y Oracle Database (19c/23ai). Los ejemplos de procedimientos se indican por motor.

---

## 1. Introducción

### 1.1 Definición

Un **runbook** es un **procedimiento operativo documentado** que describe, paso a paso, cómo realizar una tarea concreta o cómo responder a una situación concreta (un incidente, una alerta, una operación de mantenimiento), de forma que **cualquier persona cualificada** pueda ejecutarlo con resultados **predecibles**, incluso bajo presión y sin conocer de antemano el sistema en detalle.

### 1.2 Propósito

- **Reducir el RTO**: eliminar la improvisación y la búsqueda de información durante un incidente.
- **Reducir errores**: pasos verificados, con comprobaciones y advertencias en los puntos peligrosos.
- **Transferir conocimiento**: que la operación no dependa de una sola persona.
- **Estandarizar**: la misma tarea se hace igual siempre.
- **Facilitar la automatización**: un runbook claro es el punto de partida para automatizar.
- **Aportar evidencia**: el registro de la ejecución documenta lo que se hizo.

### 1.3 Importancia y contexto

A lo largo de la Etapa IV aparecieron procedimientos críticos: restaurar, recuperar a un punto en el tiempo, promover una réplica, reincorporar un nodo, activar el sitio de DR, resolver un `pg_wal` lleno o un bloqueo por archivado. El plan de DR (S51D2) **referencia** runbooks; las pruebas (días 2 y 3) los **ejercitan**. Hoy se estudia cómo **diseñarlos, escribirlos, mantenerlos y automatizarlos**.

---

## 2. Fundamentos y conceptos

### 2.1 Runbook, playbook, SOP y plan

| Documento | Enfoque | Ejemplo |
|---|---|---|
| **Plan** (DRP, BCP) | Estrategia, roles, criterios, orden; referencia procedimientos | Plan de DR de la plataforma de datos |
| **Playbook** | Respuesta a un **tipo de situación**, con árbol de decisiones y referencias a varios runbooks | "Respuesta a incidente de base de datos no disponible" |
| **Runbook** | **Procedimiento concreto** para una tarea o escenario | "Failover manual de `pg-erp`", "Restauración PITR de ORCL en servidor auxiliar" |
| **SOP** (*Standard Operating Procedure*) | Procedimiento estándar de operación habitual, a menudo con enfoque de cumplimiento | "Alta de una base de datos en el sistema de backups" |

En la práctica, los términos se solapan; lo importante es distinguir **qué decidir** (plan/playbook) de **cómo ejecutarlo** (runbook).

### 2.2 Tipos de runbooks de un equipo DBA

| Categoría | Ejemplos |
|---|---|
| **Respuesta a alertas** | Archivado fallando, `pg_wal` lleno, FRA llena (ORA-00257), retraso de réplica alto, slot inactivo, tablespace lleno |
| **Recuperación** | Restauración completa, PITR, recuperación de una tabla, block media recovery, restauración del control file |
| **Alta disponibilidad** | Switchover, failover manual, reincorporación de nodo (`pg_rewind`, reinstate), reconstrucción de réplica, pérdida del DCS/observer |
| **Recuperación ante desastres** | Activación del sitio DR, failback |
| **Mantenimiento planificado** | Parches en rolling, actualización de versión menor/mayor, ampliación de almacenamiento, rotación de certificados |
| **Operaciones de ciclo de vida** | Alta/baja de bases de datos en backups y monitorización, alta de réplicas, retirada de slots |
| **Seguridad** | Rotación de credenciales, respuesta a acceso sospechoso, restauración en entorno limpio |

### 2.3 Niveles de automatización

| Nivel | Descripción |
|---|---|
| **0 — Manual** | Documento con pasos que una persona ejecuta |
| **1 — Asistido** | Documento + scripts para pasos individuales (comprobaciones, comandos complejos) |
| **2 — Semiautomático** | Un script u orquestador ejecuta la secuencia; la persona aprueba en los puntos de decisión |
| **3 — Automático** | El sistema ejecuta el runbook ante un evento (por ejemplo, el failover de Patroni o FSFO); la persona supervisa |

No todo debe automatizarse: las decisiones de alto impacto (activar el DR regional, elegir el punto de PITR, aceptar pérdida de datos) suelen quedar en manos humanas, con el resto de pasos automatizados.

---

## 3. Arquitectura: anatomía de un buen runbook

### 3.1 Estructura

| Sección | Contenido |
|---|---|
| **Identificación** | Código, título, versión, autor, fecha de última revisión y de última prueba, aprobación |
| **Propósito y alcance** | Qué resuelve, para qué sistemas, qué no cubre |
| **Cuándo usarlo** | Síntomas, alertas o solicitudes que lo activan; referencias a playbooks |
| **Impacto y riesgos** | Interrupción esperada, posible pérdida de datos, irreversibilidad de pasos |
| **Requisitos previos** | Accesos, permisos, herramientas, aprobaciones, información necesaria (DBID, LSN, nombres) |
| **Comprobaciones iniciales** | Estado actual que debe verificarse antes de actuar |
| **Pasos** | Numerados; un paso = una acción; con **dónde** se ejecuta, **qué** comando, **resultado esperado** y **qué hacer si no** |
| **Puntos de decisión** | Bifurcaciones explícitas con criterios |
| **Verificación final** | Cómo comprobar que el objetivo se cumplió |
| **Vuelta atrás** | Cómo revertir o detenerse de forma segura |
| **Tareas posteriores** | Restablecer redundancia, backups, monitorización, comunicación |
| **Escalado y contactos** | A quién acudir y cuándo |
| **Registro** | Plantilla para anotar horas, decisiones, resultados |
| **Referencias** | Documentación, runbooks relacionados |

### 3.2 Principios de redacción

| Principio | Aplicación |
|---|---|
| **Ejecutable por otra persona** | Sin pasos implícitos ("como siempre") ni conocimiento tácito |
| **Un paso, una acción** | Facilita seguir, registrar y retomar |
| **Comandos exactos y copiables** | Con variables claramente marcadas (`<LSN_OBJETIVO>`) y valores de ejemplo |
| **Contexto de ejecución explícito** | Host, usuario del sistema operativo, base de datos, herramienta |
| **Resultado esperado** | Salida o estado que confirma el éxito del paso |
| **Advertencias visibles** | Antes de pasos destructivos o irreversibles |
| **Decisiones con criterios objetivos** | "Si el retraso > 16 MB → paso 12; si no → paso 9" |
| **Idempotencia y reanudación** | Poder repetir un paso o retomar tras una interrupción |
| **Brevedad en el procedimiento, detalle en anexos** | La explicación técnica larga va aparte |
| **Lenguaje claro** | Sin ambigüedades ("comprobar" → qué, dónde, con qué resultado) |

### 3.3 Dónde y cómo se almacenan

| Aspecto | Práctica |
|---|---|
| **Formato** | Texto estructurado (Markdown, AsciiDoc) en control de versiones; o plataformas de documentación/orquestación |
| **Control de versiones** | Historial de cambios, revisiones por pares (*pull requests*), aprobación |
| **Disponibilidad** | Accesibles durante un desastre: copia en el sitio DR, copia fuera de línea, independiente de los sistemas afectados (S51D2) |
| **Catálogo** | Índice por categoría, sistema y alerta; enlaces desde las alertas de monitorización |
| **Secretos** | Nunca en el runbook: referencias al gestor de secretos o al procedimiento de acceso de emergencia |

### 3.4 Runbooks como código

- Los pasos repetibles se implementan como **scripts o tareas** (Bash, Python, Ansible, herramientas de orquestación de runbooks) versionados junto al documento.
- El documento describe el **porqué** y las **decisiones**; el código ejecuta el **cómo**.
- El código se prueba (en preproducción, en pruebas de DR) y tiene modos seguros: **simulación** (*dry run*), confirmaciones antes de pasos destructivos, registro detallado.

---

## 4. Funcionamiento interno: ciclo de vida de un runbook

### 4.1 Ciclo

```text
Identificar la necesidad (alerta nueva, incidente, cambio de arquitectura, hallazgo de auditoría)
        │
        ▼
Redactar (autor experto) ──► Revisar (otro DBA) ──► Probar (ejecución por alguien distinto del autor)
        │                                                     │
        │                                     corregir ◄──────┘
        ▼
Publicar (catálogo, enlace desde la alerta, copia en DR)
        │
        ▼
Usar (incidentes, mantenimiento, pruebas) ──► Registrar la ejecución
        │
        ▼
Revisar periódicamente y tras cada uso, cambio de versión o de arquitectura
        │
        ▼
Automatizar progresivamente los pasos estables
```

### 4.2 Señales de un runbook obsoleto

- Rutas, nombres de host o versiones que ya no existen.
- Comandos con sintaxis de versiones anteriores (por ejemplo, `pg_start_backup`, `recovery.conf`, `COMMIT TO SWITCHOVER` en entornos 12c+ gestionados con el Broker).
- Fecha de última prueba antigua.
- Desviaciones registradas en la última ejecución no incorporadas.

### 4.3 Uso durante un incidente

1. Localizar el runbook (enlazado desde la alerta o desde el playbook).
2. Comprobar que corresponde a la situación (síntomas, sistema, versión).
3. Ejecutar los pasos en orden, registrando horas y resultados.
4. Ante una desviación (resultado distinto del esperado): **detenerse**, registrar, aplicar el punto de decisión o escalar; no improvisar pasos destructivos.
5. Al terminar, completar las tareas posteriores y anotar mejoras para el runbook.

---

## 5. Conceptos técnicos importantes

### 5.1 Pasos peligrosos y salvaguardas

| Riesgo | Salvaguarda en el runbook |
|---|---|
| Ejecutar en el servidor equivocado | Paso de verificación de identidad: `hostname`, `SELECT pg_is_in_recovery()`, `SELECT db_unique_name, database_role FROM v$database` |
| Borrar datos o WAL necesarios | Advertencia explícita; alternativa segura; nunca "borrar archivos de `pg_wal`" |
| Promover dos nodos | Comprobación del rol actual en todos los nodos y del cercado |
| Restaurar sobre producción | Restaurar en auxiliar por defecto; paso de confirmación con aprobación |
| Pérdida de datos por `RESETLOGS`/promoción | Registro del punto de recuperación y aprobación previa |
| Comandos con efectos globales (`DROP`, `pg_resetwal`, `zero_damaged_pages`) | Fuera de los runbooks normales; en procedimientos de rescate con copia previa obligatoria |

### 5.2 Runbooks y alertas

Cada alerta de la monitorización debería tener un **runbook asociado** con:

- Qué significa la alerta.
- Cómo confirmar si es real.
- Qué hacer (o a quién escalar).
- Cuándo se considera resuelta.

Una alerta sin runbook obliga a improvisar; un runbook sin alerta que lo active puede no usarse nunca.

### 5.3 Métricas de los runbooks

| Métrica | Uso |
|---|---|
| % de alertas con runbook asociado | Cobertura |
| % de runbooks revisados/probados en el último periodo | Vigencia |
| Tiempo de ejecución medido frente al esperado | Precisión y oportunidades de automatización |
| Desviaciones por ejecución | Calidad |
| Nivel de automatización | Madurez |

---

## 6. Ejemplos ilustrativos

### 6.1 Plantilla de runbook

```markdown
# RB-<código> — <Título>

| Versión | Autor | Revisado por | Última revisión | Última prueba | Aprobado |
|---|---|---|---|---|---|
| 1.3 | ... | ... | AAAA-MM-DD | AAAA-MM-DD | ... |

## Propósito y alcance
## Cuándo usarlo (síntomas / alertas)
## Impacto y riesgos
## Requisitos previos (accesos, herramientas, aprobaciones, datos necesarios)
## Comprobaciones iniciales
## Pasos
| Nº | Dónde (host/usuario) | Acción / comando | Resultado esperado | Si no |
|---|---|---|---|---|
## Puntos de decisión
## Verificación final
## Vuelta atrás
## Tareas posteriores
## Escalado y contactos
## Registro de ejecución (hora · paso · resultado · observaciones)
## Referencias
```

**Qué representa:** una estructura común para todos los runbooks del equipo, que facilita su uso y revisión.

### 6.2 Runbook: `pg_wal` casi lleno por archivado fallido (PostgreSQL)

```text
RB-PG-11 — Archivado de WAL fallando / pg_wal por encima del 80 %
Alerta asociada: PG_ARCHIVE_FAILING, PG_WAL_DISK_80
Impacto: si pg_wal se llena, el primario se detiene (PANIC). No hay pérdida de datos si se actúa a tiempo.
NUNCA borrar archivos de pg_wal manualmente.

1. [nodo con alerta, usuario postgres] Confirmar rol y estado del archivado:
     psql -Atc "SELECT pg_is_in_recovery();"                         → f (primario)
     psql -c "SELECT last_archived_wal, last_failed_wal, last_failed_time FROM pg_stat_archiver;"
   Si last_failed_time es reciente → paso 2. Si no hay fallos → ir a RB-PG-12 (retención por slots).
2. Ver el error concreto en el log de PostgreSQL / pgBackRest:
     grep -i "archive" /var/log/postgresql/postgresql-17-main.log | tail -20
     tail -50 /var/log/pgbackrest/pg-erp-archive-push-async.log
3. Clasificar la causa:
     a) Repositorio inaccesible (red/credenciales) → paso 4.
     b) Repositorio lleno → paso 5.
     c) Otro → escalar al responsable de backups (contacto en el anexo A).
4. Verificar conectividad y credenciales del repositorio:
     pgbackrest --stanza=pg-erp check
   Resolver (rotación de credenciales caducadas, red). Repetir 'check' hasta OK.
5. Liberar espacio en el repositorio según RB-BKP-03 (expiración controlada; nunca borrar WAL del repositorio
   a mano).
6. Verificar que el archivado se recupera:
     psql -c "SELECT count(*) FROM pg_ls_archive_statusdir() WHERE name LIKE '%.ready';"
   Esperado: el número disminuye en los minutos siguientes.
7. Si pg_wal supera el 90 % y el archivado no se recupera en 15 min: ampliar el volumen de pg_wal
   (RB-INF-07) y escalar.
8. Verificación final: failed_count sin nuevos fallos, .ready ≈ 0, uso de pg_wal en descenso.
Tareas posteriores: comprobar la continuidad del WAL en el repositorio (pgbackrest info / verify);
   registrar el incidente y la causa.
```

**Qué representa:** un runbook de respuesta a alerta, con advertencia crítica destacada, verificación del contexto, clasificación de la causa, pasos con resultado esperado y criterio de escalado.

### 6.3 Runbook: FRA llena / ORA-00257 (Oracle)

```text
RB-ORA-08 — Archivado detenido por FRA llena (ORA-00257 / ORA-19809)
Impacto: las sesiones que generan redo quedan bloqueadas hasta liberar espacio.
NO borrar archived logs con el sistema operativo.

1. [servidor de la base de datos, usuario oracle] sqlplus / as sysdba
     SELECT name, space_limit/1024/1024/1024 lim_gb, space_used/1024/1024/1024 used_gb,
            space_reclaimable/1024/1024/1024 recl_gb FROM v$recovery_file_dest;
     SELECT file_type, percent_space_used, percent_space_reclaimable FROM v$recovery_area_usage;
2. Si hay espacio reclamable (obsoletos): rman target /
     RMAN> CROSSCHECK BACKUP;  CROSSCHECK ARCHIVELOG ALL;
     RMAN> DELETE NOPROMPT OBSOLETE;
3. Si los archived logs no están respaldados: respaldarlos a SBT y eliminarlos de la FRA:
     RMAN> BACKUP DEVICE TYPE SBT ARCHIVELOG ALL NOT BACKED UP 1 TIMES DELETE INPUT;
4. Si sigue sin espacio y hay capacidad física en el grupo de discos (asmcmd lsdg):
     SQL> ALTER SYSTEM SET db_recovery_file_dest_size = <nuevo_tamaño> SCOPE=BOTH;
5. Verificar: SELECT dest_id, status, error FROM v$archive_dest_status WHERE dest_id = 1;  → VALID
   Comprobar en el alert log que ARCn archiva los grupos pendientes.
6. Si hay Data Guard: verificar que las standbys reciben y aplican (V$ARCHIVE_DEST_STATUS en la primaria).
Tareas posteriores: revisar la causa (backups de archived logs que no corrieron, crecimiento del redo,
   política de borrado), registrar el incidente.
```

**Qué representa:** el equivalente Oracle, con pasos seguros (respaldar antes de borrar), comprobaciones y verificación.

### 6.4 Paso automatizado con salvaguardas (script de un runbook)

```bash
#!/usr/bin/env bash
# rb_pg_promote_dr.sh — Paso 5 de DR-PG-02: promover el standby cluster de la región B
set -euo pipefail
CLUSTER="pg-erp-dr"
CONF="/etc/patroni/patroni.yml"
DRY_RUN="${DRY_RUN:-1}"

echo "== Estado actual =="
patronictl -c "$CONF" list "$CLUSTER"

rol=$(patronictl -c "$CONF" list "$CLUSTER" -f json | jq -r '.[] | select(.Role=="Standby Leader") | .Member')
[[ -z "$rol" ]] && { echo "ERROR: no hay Standby Leader; abortar y escalar."; exit 1; }

read -r -p "Confirme el número de incidente que autoriza la activación del DR: " incidente
[[ -z "$incidente" ]] && { echo "Sin autorización. Abortado."; exit 1; }

if [[ "$DRY_RUN" == "1" ]]; then
  echo "[DRY RUN] Se eliminaría 'standby_cluster' de la configuración dinámica de $CLUSTER (líder: $rol)."
  exit 0
fi

patronictl -c "$CONF" edit-config "$CLUSTER" --force -s 'standby_cluster=null'
sleep 10
patronictl -c "$CONF" list "$CLUSTER"
echo "$(date -Is) Promovido $CLUSTER (incidente $incidente)" >> /var/log/dr/actividad.log
```

**Qué representa:** un paso crítico automatizado con comprobación del estado previo, confirmación de la autorización, modo de simulación por defecto y registro. La sintaxis de `patronictl` para eliminar una clave puede variar entre versiones (S50D5).

### 6.5 Catálogo de runbooks (extracto)

```text
Código      Título                                            Motor       Nivel autom.  Última prueba
----------  ------------------------------------------------  ----------  ------------  -------------
RB-PG-02    Switchover de clúster Patroni con PgBouncer       PostgreSQL  2             2026-12-12
RB-PG-05    PITR en servidor auxiliar (pgBackRest)            PostgreSQL  2             2026-12-10
RB-PG-11    Archivado de WAL fallando / pg_wal lleno          PostgreSQL  1             2026-11-03
RB-PG-12    Slot de replicación inactivo reteniendo WAL       PostgreSQL  1             2026-10-20
RB-ORA-03   Switchover Data Guard con el Broker               Oracle      2             2026-12-12
RB-ORA-06   RECOVER TABLE desde backups RMAN                  Oracle      1             2026-11-28
RB-ORA-08   FRA llena / ORA-00257                             Oracle      1             2026-09-15
DR-PG-02    Activación del DR de pg-erp en la región B        PostgreSQL  2             2026-06-05
DR-ORA-02   Failover de ORCL a ORCL_LIS                       Oracle      1             2026-06-05
```

**Qué representa:** visibilidad de la cobertura, la madurez (automatización) y la vigencia (última prueba) del conjunto de procedimientos.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Runbooks de alertas típicas | Archivado, `pg_wal`, slots, retraso, conexiones, wraparound | Archivado/FRA, tablespaces, lag de Data Guard, estado del Broker, Clusterware |
| Herramientas que ejecutan pasos | `patronictl`, pgBackRest/Barman, `psql`, scripts | `dgmgrl`, `rman`, `srvctl`, `crsctl`, `sqlplus` |
| Automatización integrada | Patroni (failover), callbacks | Broker/FSFO, Clusterware (reinicio, reubicación) |
| Comprobación de identidad del nodo | `pg_is_in_recovery()`, API de Patroni | `V$DATABASE` (`DB_UNIQUE_NAME`, `DATABASE_ROLE`), `srvctl status` |

---

## 8. Enfoque profesional DBA

- **Mantener un catálogo** de runbooks que cubra alertas, recuperación, HA, DR, mantenimiento y seguridad.
- **Redactar** para que los ejecute otra persona, con comandos exactos, resultados esperados, decisiones explícitas y salvaguardas.
- **Revisar y probar** cada runbook (en pruebas de restauración, failover y DR) y tras cada cambio.
- **Asociar cada alerta** a su runbook.
- **Guardar en control de versiones** y asegurar su disponibilidad durante desastres.
- **Automatizar progresivamente** los pasos estables, con simulación, confirmaciones y registro.
- **Incorporar** las desviaciones y lecciones de cada ejecución (día 5).

---

## 9. Consideraciones técnicas

- **Un runbook no probado** puede contener errores que solo aparecen en el incidente.
- **Los runbooks caducan** con cada cambio de versión, herramienta o topología.
- **Secretos** nunca dentro del runbook.
- **La automatización** sin salvaguardas puede amplificar un error.
- **Demasiado detalle** dificulta el uso bajo presión; **demasiado poco** obliga a improvisar: equilibrio con anexos.
- **La disponibilidad** del runbook durante un desastre debe garantizarse.

---

## 10. Resumen conceptual

- Un **runbook** es un procedimiento operativo paso a paso, ejecutable por cualquier persona cualificada, con resultados predecibles.
- Se distingue de los **planes** y **playbooks** (qué decidir) por centrarse en **cómo ejecutar**.
- Estructura: identificación, propósito, cuándo usarlo, impacto, requisitos, comprobaciones, **pasos con resultado esperado**, **decisiones**, verificación, **vuelta atrás**, tareas posteriores, escalado, registro.
- Principios: ejecutable por otros, un paso una acción, comandos exactos, contexto explícito, advertencias, criterios objetivos.
- **Ciclo de vida**: redactar, revisar, probar, publicar, usar, revisar; versionado y disponible en el DR.
- **Automatización** progresiva (manual → asistido → semiautomático → automático), con decisiones críticas humanas y salvaguardas.

---

## 11. Referencias y documentación

- [Google SRE Book — Being On-Call / Emergency Response](https://sre.google/sre-book/being-on-call/)
- [Google SRE Workbook — On-Call (playbooks)](https://sre.google/workbook/on-call/)
- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [Patroni — patronictl](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [pgBackRest — Command Reference](https://pgbackrest.org/command.html)
- [Oracle Data Guard Broker — DGMGRL Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database Backup and Recovery Reference (RMAN)](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
