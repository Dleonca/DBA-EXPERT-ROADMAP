# Semana 70 · Día 1 — DBA Senior: Gestión de incidentes

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** El proceso de gestión de incidentes aplicado a plataformas de bases de datos: conceptos (evento, alerta, incidente, problema), ciclo de vida, roles (coordinador, especialistas, comunicación), mitigación frente a resolución, comunicación, preservación de evidencias, herramientas, guardias y métricas
> **Tecnologías:** Marcos de referencia (ITIL 4, prácticas SRE), herramientas de alertas y guardias (Alertmanager, PagerDuty, Opsgenie, ServiceNow, Jira Service Management), PostgreSQL 14–18 y Oracle Database 19c/23ai como objeto de los incidentes. Los principios son independientes de la herramienta.

---

## 1. Introducción

### 1.1 Definición

La **gestión de incidentes** es el proceso que tiene por objetivo **restablecer el servicio normal lo antes posible** y minimizar el impacto en el negocio cuando ocurre una interrupción o degradación no planificada. Un **incidente** es cualquier evento no planificado que interrumpe un servicio, reduce su calidad o amenaza con hacerlo (por ejemplo, un disco que se llena y que se llenará en 30 minutos ya es un incidente, aunque todavía no haya impacto).

### 1.2 Propósito

- **Restablecer** el servicio con rapidez (minimizar el MTTR).
- **Coordinar** a las personas y equipos implicados con roles claros.
- **Comunicar** el estado a usuarios, negocio y dirección.
- **Proteger** los datos y las evidencias durante la respuesta.
- **Aprender**: alimentar la gestión de problemas y la mejora continua (postmortem, día 5).

### 1.3 Importancia y contexto

En las etapas anteriores se construyeron las capacidades técnicas (monitorización, alta disponibilidad, backups, runbooks en S52D4, lecciones aprendidas en S52D5). El Mes 17 se centra en el **DBA senior** como responsable operativo: cuando la base de datos falla, todo el negocio lo nota y el DBA suele estar en el centro de la respuesta. Esta semana recorre el ciclo completo: gestión (día 1), clasificación (día 2), diagnóstico (día 3), escalamiento (día 4) y postmortem (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Términos relacionados

| Término | Definición | Ejemplo |
|---|---|---|
| **Evento** | Cambio de estado observable | Una réplica se desconecta y reconecta |
| **Alerta** | Evento que supera un umbral y notifica | Retraso de replicación > 60 s durante 5 min |
| **Incidente** | Interrupción o degradación (real o inminente) del servicio | Las aplicaciones no pueden escribir en el primario |
| **Problema** | Causa subyacente (conocida o no) de uno o varios incidentes | Consultas sin índice que saturan la E/S en los cierres mensuales |
| **Error conocido** | Problema con causa identificada y solución temporal documentada | Reinicio del pooler como solución temporal mientras se corrige un fallo |
| **Solicitud de servicio** | Petición estándar, no una interrupción | Crear un usuario, ampliar una cuota |
| **Cambio** | Modificación planificada (gestión de cambios, semana 71) | Aplicar un parche |

Distinguir **incidente** (restablecer ya) de **problema** (eliminar la causa después) es esencial: durante el incidente se prioriza la **mitigación**, no la causa raíz.

### 2.2 Ciclo de vida de un incidente

```text
 Detección → Registro → Clasificación/triaje → Respuesta y diagnóstico → Mitigación → Resolución → Cierre → Revisión (postmortem)
     │            │              │                       │                      │             │
  alertas,     ticket,     severidad, prioridad,   coordinador,          servicio      confirmación   aprendizaje y
  usuarios,    canal       equipo asignado (d2)    especialistas (d3)    restablecido  y comunicado   acciones (d5)
  sondas                                           escalamiento (d4)
```

| Fase | Objetivo | Salida |
|---|---|---|
| Detección | Saber que algo va mal lo antes posible (idealmente antes que los usuarios) | Alerta o aviso |
| Registro | Crear el registro único del incidente | Ticket, canal de coordinación |
| Clasificación | Determinar impacto, urgencia, severidad y responsable | Severidad y equipo |
| Respuesta | Movilizar a las personas adecuadas y diagnosticar | Hipótesis, acciones |
| Mitigación | Reducir o eliminar el impacto (aunque no se conozca la causa) | Servicio restablecido o degradado aceptablemente |
| Resolución | Corregir la causa inmediata y estabilizar | Servicio normal |
| Cierre | Confirmar con los usuarios, documentar, comunicar | Incidente cerrado |
| Revisión | Entender y prevenir | Postmortem y acciones |

### 2.3 Mitigar primero

| Mitigación (minutos) | Resolución (horas/días) |
|---|---|
| Terminar la sesión que bloquea | Corregir la aplicación que deja transacciones abiertas |
| Failover a la réplica | Reparar el nodo averiado |
| Desactivar la funcionalidad que lanza la consulta costosa | Reescribir la consulta y crear el índice |
| Liberar espacio de WAL/archivados | Corregir el archivado y dimensionar el almacenamiento |
| Revertir el cambio desplegado | Analizar y volver a desplegar corregido |
| Fijar el plan de ejecución anterior | Investigar la regresión del optimizador |

Las acciones de mitigación deben ser **seguras y reversibles**; las que pueden perder datos (failover con pérdida, `pg_resetwal`, abrir con `RESETLOGS`) requieren una decisión explícita del coordinador y, a menudo, del negocio.

---

## 3. Arquitectura: organización de la respuesta

### 3.1 Roles

Inspirados en el *Incident Command System* y adoptados por la práctica SRE:

| Rol | Responsabilidad | No hace |
|---|---|---|
| **Coordinador del incidente** (*Incident Commander*, IC) | Dirige la respuesta: asigna tareas, decide, mantiene el ritmo, declara cambios de severidad y el cierre | Diagnosticar él mismo (si es posible delegarlo) |
| **Responsable técnico / especialistas** (DBA, sistemas, red, aplicación) | Diagnostican y ejecutan las acciones acordadas | Ejecutar cambios sin informar al coordinador |
| **Responsable de comunicación** | Informa a usuarios, negocio y dirección con una cadencia acordada; gestiona la página de estado | Comunicar hipótesis no confirmadas como hechos |
| **Escriba** (*scribe*) | Registra la cronología: hechos, decisiones, acciones y su hora | — |
| **Enlace con terceros** | Proveedores, soporte de Oracle o de la nube (día 4) | — |
| **Responsable de negocio** | Decide sobre impacto aceptable, pérdida de datos, comunicación externa | — |

En incidentes pequeños una persona puede asumir varios roles; en los graves, **separar coordinación y diagnóstico** es crítico: quien está concentrado en `pg_locks` no puede a la vez gestionar llamadas de directivos.

### 3.2 Canales y espacios

| Elemento | Práctica |
|---|---|
| **Ticket único** | Registro oficial (ServiceNow, Jira SM); identificador referenciado en todo |
| **Canal de coordinación** | Canal dedicado por incidente (Slack/Teams) o puente de voz; solo participantes activos |
| **Canal de interesados** | Separado: actualizaciones para quienes no participan en la resolución |
| **Página de estado** | Comunicación a usuarios/clientes |
| **Cronología** | Documento vivo con hora (UTC), hecho, fuente, acción, responsable |

### 3.3 Herramientas

| Función | Ejemplos |
|---|---|
| Alertas | Prometheus + Alertmanager (S60D4), Oracle Enterprise Manager, monitorización cloud |
| Guardias y avisos (*paging*) | PagerDuty, Opsgenie, Grafana OnCall, xMatters |
| Gestión de tickets (ITSM) | ServiceNow, Jira Service Management |
| Coordinación | Slack/Teams con bots de incidentes (crear canal, asignar roles, registrar cronología) |
| Página de estado | Statuspage, páginas propias |
| Base de conocimiento | Runbooks (S52D4), errores conocidos, postmortems anteriores |

### 3.4 Guardias (*on-call*)

| Aspecto | Práctica recomendada |
|---|---|
| Rotación | Primaria y secundaria; turnos semanales; traspaso documentado |
| Carga | Límite de avisos por turno; los avisos deben ser **accionables** (si no, se eliminan o se convierten en tickets) |
| Preparación | Acceso verificado (VPN, bastión, credenciales de emergencia), runbooks, contactos |
| Tiempo de reconocimiento | Objetivo acordado (por ejemplo, 5 min para avisos críticos) |
| Sostenibilidad | Compensación, descanso tras noches con incidentes, revisión de la carga de avisos |
| Acceso de emergencia (*break-glass*) | Procedimiento auditado para privilegios elevados (S65D5) |

---

## 4. Funcionamiento interno: dinámica de la respuesta

### 4.1 Los primeros 15 minutos

```text
 0–5 min    Reconocer el aviso. ¿Es real? ¿Cuál es el impacto visible (sondas, errores de aplicación)?
            Declarar el incidente, abrir ticket y canal, asumir o nombrar coordinador.
 5–10 min   Clasificar (día 2). Convocar a los especialistas necesarios.
            Preguntas clave: ¿qué ha cambiado? (despliegues, parches, cargas, configuración)
                             ¿cuál es el alcance? (una base de datos, un clúster, una región)
 10–15 min  Primera comunicación a interesados (qué pasa, impacto, próxima actualización).
            Capturar evidencias volátiles antes de acciones destructivas (reinicios).
            Elegir la primera mitigación segura.
```

### 4.2 Ciclo de trabajo durante el incidente

```text
 Observar (métricas, logs, sesiones) → Formular hipótesis → Decidir acción (coordinador)
     ↑                                                             │
     └──────── Verificar el efecto ◄── Ejecutar (una acción a la vez, anunciada en el canal)
```

- **Una acción a la vez**, anunciada antes de ejecutarla y registrada: varias personas cambiando cosas en paralelo hacen imposible saber qué funcionó (y pueden empeorar la situación).
- **Plazos para las hipótesis**: si en 15–20 minutos una línea de investigación no avanza, el coordinador reconsidera (mitigación alternativa, escalamiento).
- **Actualizaciones periódicas** aunque no haya novedades ("seguimos investigando; próxima actualización a las 10:30").

### 4.3 Preservación de evidencias

Un reinicio puede restablecer el servicio y **destruir la información** necesaria para entender la causa. Antes de reiniciar (si el impacto lo permite, en uno o dos minutos):

| Motor | Evidencias volátiles |
|---|---|
| PostgreSQL | Instantánea de `pg_stat_activity`, `pg_locks` con `pg_blocking_pids`, `pg_stat_replication`, `pg_stat_statements` (contadores), `pg_stat_io`/`pg_stat_bgwriter`, uso de disco de `pg_wal`, salida de `top`/`vmstat`/`iostat`; logs del servidor |
| Oracle | ASH (`V$ACTIVE_SESSION_HISTORY`, se conserva en memoria y se vuelca parcialmente a AWR), `V$SESSION` con `BLOCKING_SESSION`, *hanganalyze* y *systemstate dump* en bloqueos generalizados, instantánea AWR manual, alert log y trazas en ADR |
| Sistema | `dmesg`, journal, métricas del hipervisor/nube, estado del almacenamiento y de la red |

Los datos de ASH/AWR requieren la licencia **Diagnostics Pack**.

### 4.4 Comunicación

| Destinatario | Contenido | Frecuencia típica (SEV1) |
|---|---|---|
| Equipo de respuesta | Hechos, hipótesis, acciones | Continua |
| Interesados internos | Impacto, acciones en curso, siguiente actualización, sin jerga | Cada 30 min |
| Dirección | Impacto de negocio, riesgo, decisiones necesarias | Al declarar, en cambios relevantes y al cerrar |
| Clientes/usuarios | Qué está afectado, solución temporal si existe, próxima actualización | Cada 30–60 min |
| Reguladores (si aplica) | Notificaciones obligatorias (incidentes de seguridad/datos, día 2) | Según la norma |

Plantilla mínima: **qué ocurre, a quién afecta, qué se está haciendo, cuándo será la próxima actualización**.

### 4.5 Cierre

- Confirmar el restablecimiento con datos (sondas, tasas de error, latencia) y con los usuarios.
- Mantener un **periodo de observación** antes de cerrar (el problema puede volver).
- Registrar la causa inmediata conocida, las acciones realizadas y los cambios pendientes de revertir (por ejemplo, parámetros cambiados durante la mitigación).
- Decidir si requiere **postmortem** (según severidad o criterios, día 5) y abrir el registro de problema.

---

## 5. Conceptos técnicos importantes

### 5.1 Métricas de gestión de incidentes

| Métrica | Definición | Uso |
|---|---|---|
| **MTTD** (*time to detect*) | Inicio del impacto → detección | Calidad de la monitorización |
| **MTTA** (*time to acknowledge*) | Alerta → reconocimiento por una persona | Eficacia de las guardias |
| **MTTM** (*time to mitigate*) | Inicio → impacto mitigado | Lo que perciben los usuarios |
| **MTTR** (*time to resolve/restore*) | Inicio → servicio normal | Recuperación global (S67D3) |
| Número de incidentes por severidad | — | Tendencia de fiabilidad |
| Incidentes repetidos | Misma causa | Eficacia de la gestión de problemas |
| % detectados por monitorización frente a usuarios | — | Cobertura de alertas |
| Avisos por turno / avisos no accionables | — | Fatiga de alertas |

Las medias ocultan la variabilidad: revisar también medianas, percentiles y los casos extremos.

### 5.2 Relación con otros procesos

| Proceso | Relación |
|---|---|
| Gestión de problemas | Toma los incidentes para eliminar la causa raíz |
| Gestión de cambios (semana 71) | Muchos incidentes se originan en cambios; los cambios de emergencia durante incidentes siguen un procedimiento abreviado |
| Continuidad / DR (S51) | Un incidente grave puede escalar a activación del plan de DR |
| Seguridad (S65) | Los incidentes de seguridad tienen su propio procedimiento (contención, forense, notificación) |
| Gestión de capacidad (semana 71) | Incidentes por saturación revelan déficits de capacidad |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| No declarar el incidente ("lo miro un momento") | Respuesta tardía, sin coordinación ni comunicación |
| Sin coordinador explícito | Acciones contradictorias, nadie decide |
| Buscar la causa raíz antes de mitigar | Impacto prolongado |
| Varios cambios simultáneos sin registrar | Imposible saber qué funcionó; riesgo de empeorar |
| Reiniciar sin capturar evidencias | Causa desconocida, repetición del incidente |
| Comunicar hipótesis como certezas | Pérdida de credibilidad |
| Cerrar sin periodo de observación ni seguimiento | Recaídas, acciones olvidadas |
| Héroes individuales que lo resuelven todo | Dependencia de personas, agotamiento, conocimiento no compartido |

### 5.4 El papel del DBA senior

- Especialista principal en incidentes de base de datos y, con frecuencia, **coordinador** cuando el incidente es de datos.
- Guardián de la **integridad de los datos**: veto a acciones que puedan perder o corromper datos sin decisión explícita.
- Traductor entre lo técnico y el negocio (impacto, RPO/RTO reales).
- Responsable de que existan **runbooks**, accesos de emergencia y evidencias.
- Mentor del equipo durante y después del incidente.

---

## 6. Ejemplos ilustrativos

### 6.1 Declaración y primera comunicación

```text
 [09:42 UTC] INCIDENTE DECLARADO — INC-2026-1215-01 — SEV1 (provisional)
 Servicio: ERP (base de datos pg-erp, PostgreSQL 17)
 Impacto: errores de "too many connections" en la aplicación de pedidos desde las 09:35; ~40 % de peticiones fallan
 Coordinador: A. Ruiz (DBA)   Técnico BD: L. Gómez   Aplicación: M. Pérez   Comunicación: S. Díaz
 Canal: #inc-20261215-erp     Puente: <enlace>
 Próxima actualización: 10:00 UTC
```

```text
 Para: interesados ERP
 Asunto: [SEV1] Errores intermitentes en la aplicación de pedidos — 09:50 UTC
 Desde las 09:35 UTC, aproximadamente 4 de cada 10 operaciones de pedidos fallan. El equipo de base de datos y
 de aplicación está trabajando en ello. Las consultas de catálogo no están afectadas.
 Próxima actualización: 10:00 UTC o antes si hay novedades.
```

**Qué representa:** la declaración formal con roles, alcance y cadencia, y una comunicación sin jerga técnica centrada en el impacto y en la próxima actualización.

### 6.2 Captura rápida de evidencias en PostgreSQL

```bash
#!/usr/bin/env bash
# evidencias_pg.sh — instantánea de diagnóstico antes de acciones destructivas
set -uo pipefail                       # sin -e: si una captura falla, las demás continúan
DIR=/var/tmp/incidente_$(date -u +%Y%m%dT%H%M%SZ); mkdir -p "$DIR" || exit 1
PGDATA=${PGDATA:-/var/lib/pgsql/17/data}
export PGCONNECT_TIMEOUT=5            # no esperar indefinidamente si la base de datos no responde
PSQL="psql -X -At"
exec 2> >(tee "$DIR/errores.txt" >&2)   # queda constancia de lo que no se pudo capturar

# Sistema en segundo plano: no depende de la base de datos
{ uptime; free -m; df -h; vmstat 1 5; iostat -x 1 3; } > "$DIR/sistema.txt" 2>&1 & SISTEMA=$!

$PSQL -c "COPY (SELECT now(), * FROM pg_stat_activity) TO STDOUT WITH CSV HEADER" > "$DIR/activity.csv"
$PSQL -c "COPY (SELECT l.*, pg_blocking_pids(l.pid) AS bloqueadores FROM pg_locks l) TO STDOUT WITH CSV HEADER" > "$DIR/locks.csv"
$PSQL -c "COPY (SELECT * FROM pg_stat_replication) TO STDOUT WITH CSV HEADER" > "$DIR/replication.csv"
$PSQL -c "COPY (SELECT * FROM pg_replication_slots) TO STDOUT WITH CSV HEADER" > "$DIR/slots.csv"
$PSQL -c "COPY (SELECT * FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 200) TO STDOUT WITH CSV HEADER" > "$DIR/statements.csv" || true
$PSQL -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state" > "$DIR/resumen_estados.txt"
du -sh "$PGDATA/pg_wal" > "$DIR/pg_wal_tam.txt" 2>&1 || true
cp "$PGDATA"/log/postgresql-*.log "$DIR/" 2>/dev/null || true
wait "$SISTEMA"
echo "Evidencias en $DIR"
```

**Qué representa:** un script preparado de antemano (parte del runbook) que en menos de un minuto conserva el estado de sesiones, bloqueos, replicación, consultas y sistema; las capturas son independientes, de modo que si la base de datos no acepta conexiones se guardan igualmente los datos del sistema y los logs; tras el reinicio o la mitigación, esa información permite el diagnóstico y el postmortem. Debe ejecutarse con un rol de monitorización (`pg_monitor`) y no debe depender de que la base de datos acepte muchas conexiones (reservar conexiones con `superuser_reserved_connections` o `reserved_connections` en PG 16+).

### 6.3 Captura de evidencias en Oracle

```sql
-- Instantánea AWR manual para delimitar el periodo (Diagnostics Pack)
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;

-- Sesiones activas y bloqueos en este momento
SELECT sid, serial#, username, status, sql_id, event, wait_class, seconds_in_wait, blocking_session
FROM   v$session WHERE type = 'USER' AND status = 'ACTIVE' ORDER BY seconds_in_wait DESC;

-- Bloqueo generalizado: análisis de cuelgue (como SYSDBA; en RAC, -prelim si no se puede conectar normalmente)
-- sqlplus -prelim / as sysdba
-- SQL> oradebug setmypid
-- SQL> oradebug unlimit
-- SQL> oradebug hanganalyze 3
-- SQL> oradebug dump systemstate 266      -- costoso: usar solo en cuelgues reales y bajo indicación
-- SQL> oradebug tracefile_name
```

**Qué representa:** las evidencias específicas de Oracle: instantánea AWR que marca el momento, sesiones y bloqueos actuales, y los volcados de análisis de cuelgues que Oracle Support suele pedir en incidentes de bloqueo total. Los volcados de estado del sistema son pesados y deben usarse con criterio.

### 6.4 Cronología (extracto)

```text
 Hora (UTC) | Fuente           | Hecho / decisión / acción                                         | Quién
 09:35      | Sonda sintética  | Primeros errores de conexión                                      | —
 09:38      | Alertmanager     | Alerta PgConnectionsHigh (98 % de max_connections)                 | —
 09:41      | Guardia          | Reconocida la alerta                                              | L. Gómez
 09:42      | Coordinador      | Incidente declarado SEV1                                          | A. Ruiz
 09:47      | pg_stat_activity | 412 sesiones "idle in transaction" del servicio pedidos-api        | L. Gómez
 09:49      | Aplicación       | Despliegue de pedidos-api v3.14 a las 09:30 (cambio CHG-8812)       | M. Pérez
 09:51      | Coordinador      | Decisión: revertir v3.14 y terminar sesiones idle in transaction  | A. Ruiz
 09:52      | Evidencias       | Ejecutado evidencias_pg.sh                                         | L. Gómez
 09:55      | Acción           | pg_terminate_backend de sesiones idle in transaction > 5 min (387) | L. Gómez
 09:58      | Acción           | Rollback de pedidos-api completado                                | M. Pérez
 10:03      | Sonda sintética  | Tasa de error < 0,1 %; mitigado                                   | —
 10:33      | Coordinador      | Fin del periodo de observación; incidente resuelto; postmortem SEV1 | A. Ruiz
```

**Qué representa:** la cronología con fuentes y responsables, base del postmortem: muestra la detección (3 minutos), el reconocimiento, el hallazgo del cambio desencadenante, la mitigación doble (terminar sesiones y revertir) y el periodo de observación.

### 6.5 Regla de aviso accionable (Prometheus/Alertmanager)

```yaml
groups:
- name: postgresql-incidentes
  rules:
  - alert: PgConexionesCasiAgotadas
    expr: sum by (instance) (pg_stat_activity_count) / on (instance) pg_settings_max_connections > 0.9
    for: 3m
    labels: { severity: critical, team: dba, service: erp }
    annotations:
      summary: "Conexiones al {{ $value | humanizePercentage }} en {{ $labels.instance }}"
      runbook_url: "https://wiki.example.com/runbooks/pg-conexiones-agotadas"
      impacto: "Las aplicaciones no podrán abrir nuevas conexiones"
```

**Qué representa:** un aviso diseñado para la respuesta: umbral con margen antes del impacto total, duración mínima para evitar falsos positivos, etiquetas que dirigen al equipo y servicio correctos (día 4) y enlace al runbook. Los nombres de métricas dependen del exporter utilizado.

---

## 7. Gestión de incidentes de bases de datos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Evidencias de sesiones | `pg_stat_activity`, `pg_locks`, `pg_blocking_pids` | `V$SESSION`, `V$LOCK`, `BLOCKING_SESSION` |
| Historial de actividad | No nativo (muestreo con `pg_wait_sampling`, `pg_stat_statements`, herramientas externas) | **ASH** y **AWR** (Diagnostics Pack) |
| Cuelgues | Pila de procesos (`gdb`, `pstack`), eventos de espera | `hanganalyze`, `systemstate dump` |
| Registro de errores | Log del servidor | Alert log y trazas en **ADR** (`adrci`), incidentes y paquetes IPS |
| Acceso con conexiones agotadas | `superuser_reserved_connections`, `reserved_connections` (16+) | Conexión `-prelim` como SYSDBA |
| Soporte | Comunidad y proveedores comerciales | Oracle Support (SR, día 4) |

---

## 8. Enfoque profesional DBA

- **Declarar pronto** y nombrar un coordinador; separar coordinación, diagnóstico y comunicación.
- **Mitigar primero** con acciones seguras y reversibles; proteger los datos.
- **Trabajar con disciplina**: una acción a la vez, anunciada y registrada.
- **Preservar evidencias** con scripts preparados antes de reiniciar.
- **Comunicar** con cadencia y sin jerga.
- **Mantener guardias sostenibles** con avisos accionables, runbooks y accesos de emergencia probados.
- **Medir** MTTD, MTTA, MTTM y MTTR, y alimentar la gestión de problemas y los postmortems.

---

## 9. Consideraciones técnicas

- **Las acciones con posible pérdida de datos** requieren decisión explícita.
- **Reiniciar destruye evidencias** volátiles.
- **Reservar conexiones administrativas** para poder diagnosticar con conexiones agotadas.
- **ASH/AWR** requieren Diagnostics Pack en Oracle.
- **Los cambios hechos durante la mitigación** deben registrarse y revisarse después.
- **Los incidentes de seguridad** siguen procedimientos y obligaciones propios.

---

## 10. Resumen conceptual

- **Incidente**: interrupción o degradación (real o inminente); **problema**: su causa; gestión de incidentes = restablecer rápido.
- **Ciclo**: detección → registro → clasificación → respuesta → mitigación → resolución → cierre → revisión.
- **Roles**: coordinador, especialistas, comunicación, escriba, enlace con terceros, negocio.
- **Dinámica**: primeros 15 minutos, ciclo observar–hipótesis–decidir–ejecutar–verificar, una acción a la vez, evidencias antes de reiniciar.
- **Comunicación** con cadencia; **cierre** con observación; **métricas** MTTD/MTTA/MTTM/MTTR.
- **Guardias** sostenibles y avisos accionables; el DBA senior como especialista, coordinador y guardián de los datos.

---

## 11. Referencias y documentación

- [Google SRE Book — Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Book — Being On-Call](https://sre.google/sre-book/being-on-call/)
- [PagerDuty Incident Response Documentation](https://response.pagerduty.com/)
- AXELOS. *ITIL 4: Incident Management Practice Guide*
- [PostgreSQL — Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring.html)
- [Oracle Database Administrator's Guide 19c — Diagnosing and Resolving Problems (ADR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database Performance Tuning Guide 19c (ASH, AWR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
