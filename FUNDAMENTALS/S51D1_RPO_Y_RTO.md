# Semana 51 · Día 1 — Alta disponibilidad empresarial y recuperación: RPO y RTO

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** RPO y RTO (objetivos de recuperación)
> **Motores:** PostgreSQL (16/17/18) y Oracle Database (19c/23ai). Los conceptos son generales; los mecanismos se indican por motor.

---

## 1. Introducción

### 1.1 Definición

- **RPO** (*Recovery Point Objective*, objetivo de punto de recuperación): la **cantidad máxima de datos**, medida en **tiempo**, que el negocio acepta perder ante un incidente. Un RPO de 5 minutos significa que, tras recuperar, pueden faltar como máximo las transacciones de los últimos 5 minutos anteriores al incidente.
- **RTO** (*Recovery Time Objective*, objetivo de tiempo de recuperación): el **tiempo máximo** que el servicio puede estar **indisponible** desde que ocurre (o se declara) el incidente hasta que se restablece con un nivel aceptable.

```text
                     incidente
  último punto           │                         servicio
  recuperable            │                         restablecido
       │◄──── RPO ──────►│◄──────────── RTO ──────────►│
  ─────●─────────────────●──────────────────────────────●──────► tiempo
       datos perdidos      tiempo sin servicio
```

### 1.2 Propósito

Convertir las necesidades del negocio en **objetivos medibles** que guíen las decisiones técnicas: qué tipo de replicación, qué frecuencia de backups, dónde se guardan, qué automatización, qué arquitectura y cuánto presupuesto. Sin RPO/RTO acordados, no hay forma de saber si una arquitectura es suficiente, excesiva o insuficiente.

### 1.3 Importancia y contexto

A lo largo de las semanas 40–50 se estudiaron los **mecanismos** (backups, WAL/redo, PITR, replicación, Data Guard, RAC, Patroni). Esta semana trata la **gestión** de la recuperación ante desastres: objetivos (hoy), planes (día 2), backups externos (día 3), inmutabilidad (día 4) y pruebas (día 5). Es el puente entre la técnica del DBA y los requisitos de continuidad del negocio.

---

## 2. Fundamentos y conceptos

### 2.1 Términos relacionados

| Término | Significado |
|---|---|
| **RPO** | Pérdida de datos máxima aceptable (en tiempo) |
| **RTO** | Tiempo máximo hasta restablecer el servicio |
| **MTD / MTPD** (*Maximum Tolerable (Period of) Downtime*) | Tiempo máximo de interrupción antes de que el daño al negocio sea inaceptable; el RTO debe ser menor |
| **WRT** (*Work Recovery Time*) | Tiempo adicional tras recuperar la infraestructura para que el servicio funcione de verdad (validaciones, reconciliación de datos, reprocesos) |
| **RTA / RPA** (*Recovery Time/Point Actual*) | Valores **reales** medidos en pruebas o incidentes |
| **MTTR** (*Mean Time To Repair/Recover*) | Tiempo medio de reparación observado |
| **MTBF** (*Mean Time Between Failures*) | Tiempo medio entre fallos |
| **Disponibilidad** | ≈ MTBF / (MTBF + MTTR) |
| **SLA / SLO** | Compromisos y objetivos de servicio que incorporan disponibilidad, RPO y RTO |

Relación: `RTO + WRT ≤ MTD`.

### 2.2 RPO y RTO no son únicos: dependen del escenario

| Escenario | RPO alcanzable típico | RTO típico | Mecanismo |
|---|---|---|---|
| Caída del servidor primario | 0 (síncrono) / segundos | Segundos–minutos | Failover a réplica (Patroni, Data Guard FSFO), RAC |
| Pérdida del almacenamiento | 0 / segundos | Minutos | Réplica con almacenamiento independiente |
| Corrupción de bloques | 0 | Minutos | Block media recovery (Oracle), réplica, restauración parcial |
| Pérdida del centro de datos | Segundos–minutos | Minutos–horas | Réplica remota, procedimiento de DR |
| **Error lógico** (borrado, despliegue erróneo) | Hasta el instante previo al error | Minutos–horas | PITR, Flashback (Oracle), réplica con retraso |
| **Ransomware / compromiso** | Último backup limpio | Horas–días | Backups inmutables, entorno de recuperación aislado |

Un sistema con RPO 0 frente a la caída del servidor puede tener un RPO de **24 horas** frente a ransomware si sus únicos backups limpios son diarios. Los objetivos deben definirse **por escenario**.

### 2.3 Análisis de impacto en el negocio (BIA)

Los objetivos se obtienen del **BIA** (*Business Impact Analysis*):

1. Identificar los **procesos de negocio** y los **sistemas** que los soportan.
2. Estimar el **impacto** de su interrupción en el tiempo: financiero, operativo, legal/regulatorio, reputacional, seguridad de las personas.
3. Determinar el **MTD** y, de él, el **RTO**.
4. Determinar cuánta **pérdida de datos** es tolerable (reintroducción manual posible, pérdida de transacciones de clientes, obligaciones legales) → **RPO**.
5. Identificar **dependencias** (bases de datos, aplicaciones, red, identidad, terceros).
6. Clasificar los sistemas en **niveles** (*tiers*).

### 2.4 Niveles de servicio (tiers)

| Tier | Ejemplo | RPO | RTO | Arquitectura de base de datos típica |
|---|---|---|---|---|
| **0 — Misión crítica** | Pagos, núcleo transaccional | 0 | < 1–5 min | Réplica síncrona + failover automático + réplica remota + backups inmutables |
| **1 — Crítico** | Pedidos, CRM principal | < 1–5 min | < 1 h | Réplica asíncrona/síncrona local + DR remoto |
| **2 — Importante** | Informes, intranet | < 1–4 h | < 4–24 h | Backups + archivado continuo; restauración |
| **3 — No crítico** | Desarrollo, pruebas | 24 h | Días | Backups diarios |

Los valores concretos los decide el negocio; la tabla es orientativa.

### 2.5 La curva de coste

```text
Coste de la solución                    Coste de la interrupción/pérdida
      ▲                                        ▲
      │\                                       │              /
      │ \                                      │            /
      │  \__                                   │         _/
      │     \___                               │     __/
      │         \_______                       │ ___/
      └────────────────────► RPO/RTO           └────────────────────► RPO/RTO
     (más exigente = más caro)                 (más laxo = más impacto)
```

El objetivo adecuado está donde la suma de ambos costes es razonable para el negocio. Pasar de RPO de minutos a RPO 0, o de RTO de una hora a segundos, multiplica la complejidad (replicación síncrona, automatización, redundancia de todos los componentes, licencias).

---

## 3. Arquitectura: de los objetivos a la tecnología

### 3.1 Qué determina el RPO

| Mecanismo | RPO resultante |
|---|---|
| Backups completos diarios, sin archivado | Hasta 24 h |
| Backups + **archivado continuo de WAL/redo** | Hasta el último segmento/log archivado: minutos (`archive_timeout`, `ARCHIVE_LAG_TARGET`) |
| Archivado por **streaming** (`pg_receivewal`) / destinos de redo remotos | Segundos |
| **Replicación asíncrona** | Retraso de transporte (segundos; mayor en picos) |
| **Replicación síncrona** (PostgreSQL `synchronous_commit`, Oracle Maximum Availability/Protection) | 0 frente a la pérdida del primario |
| **Errores lógicos** | Depende de la capacidad de volver a un punto previo: PITR (WAL/redo + backup), Flashback (Oracle), réplicas con retraso |

### 3.2 Qué determina el RTO

| Componente | Influencia |
|---|---|
| **Detección** | Supervisión, umbrales (`ttl` de Patroni, `FastStartFailoverThreshold`) |
| **Decisión** | Automática (segundos) o humana (minutos a horas: localizar al responsable, evaluar, autorizar) |
| **Recuperación técnica** | Failover (segundos), restauración (proporcional al tamaño y a la velocidad del repositorio), aplicación de WAL/redo (proporcional al volumen desde el backup) |
| **Redirección** | Enrutamiento (HAProxy, servicios por rol, DNS) |
| **Validación (WRT)** | Comprobaciones de integridad, conciliaciones, pruebas funcionales |
| **Dependencias** | La base de datos no sirve si la aplicación, la red o la identidad no están disponibles |

### 3.3 Correspondencia por motor

| Objetivo | PostgreSQL | Oracle |
|---|---|---|
| RPO ≈ 0 ante fallo del primario | Réplica síncrona (`synchronous_standby_names`, `synchronous_mode` de Patroni) | Data Guard Maximum Availability/Protection (SYNC, FASTSYNC) |
| RPO de segundos ante pérdida del sitio | Réplica asíncrona remota, `pg_receivewal` | Data Guard ASYNC remoto, Far Sync |
| RPO de minutos sin réplicas | Archivado de WAL + `archive_timeout` | ARCHIVELOG + `ARCHIVE_LAG_TARGET` + backups de archived logs |
| RTO de segundos ante fallo de servidor | Patroni + HAProxy/VIP | RAC; Data Guard + FSFO |
| RTO bajo ante error lógico | Réplica con retraso; PITR en servidor auxiliar | Flashback Query/Table/Database, `RECOVER TABLE` |
| RTO bajo ante pérdida de datafiles | Réplica | Image copies + `SWITCH`, block media recovery |
| Protección frente a ransomware | Backups inmutables, repositorios aislados | RMAN a almacenamiento inmutable, Recovery Appliance |

---

## 4. Funcionamiento interno: medir RPO y RTO reales

### 4.1 RPO real (RPA)

| Fuente | Medida |
|---|---|
| Retraso de replicación | PostgreSQL: `pg_current_wal_lsn() - flush_lsn`, latido; Oracle: `transport lag` en `V$DATAGUARD_STATS` |
| Antigüedad del último WAL/redo archivado fuera del servidor | PostgreSQL: `pg_stat_archiver.last_archived_time`; Oracle: `V$ARCHIVED_LOG` en el destino remoto / backups de archived logs |
| Antigüedad del último backup verificado | Catálogo de backups (pgBackRest `info`, RMAN `LIST BACKUP`, `V$RMAN_BACKUP_JOB_DETAILS`) |
| Para errores lógicos | Ventana de PITR disponible (retención de WAL/redo y backups), retención de Flashback |

El RPA es **variable en el tiempo**: debe supervisarse continuamente y compararse con el RPO.

### 4.2 RTO real (RTA)

Se mide en **pruebas** (día 5) y en **incidentes reales**, cronometrando cada fase:

```text
Fase                                         Duración medida
-------------------------------------------  ---------------
Detección (alerta)                            2 min
Escalado y decisión                          18 min
Restauración del backup (412 GB)             38 min
Aplicación de WAL/redo                        27 min
Validación técnica                            10 min
Redirección y verificación funcional          15 min
-------------------------------------------  ---------------
RTA total                                    1 h 50 min   (RTO acordado: 2 h)
```

En muchos casos, la fase dominante no es técnica sino **organizativa** (detección y decisión). Por eso los planes de DR (día 2) y la automatización reducen el RTO tanto como la tecnología.

### 4.3 Fórmulas útiles

```text
RTO (restauración) ≈ T_obtener_backup + T_restaurar + T_aplicar_logs + T_validar + T_redirigir

T_restaurar     ≈ tamaño_backup / throughput_restauración
T_aplicar_logs  ≈ volumen_WAL_o_redo_desde_backup / tasa_aplicación

Disponibilidad anual ≈ 1 − (nº de incidentes × RTA medio) / 525.600 min
```

Ejemplo: 2 TB a 500 MB/s ≈ 70 min de restauración; si además hay 6 días de WAL a 40 MB/s de aplicación y 200 GB generados, ≈ 85 min de aplicación: el RTO no baja de ~3 h aunque todo funcione perfectamente. Reducirlo exige backups base más recientes, incrementales, image copies (Oracle) o réplicas.

---

## 5. Conceptos técnicos importantes

### 5.1 Coherencia entre sistemas

- Una aplicación que usa **varias bases de datos** (o una base de datos y colas, cachés, almacenamiento de archivos) necesita que todos sus componentes se recuperen a **puntos coherentes**. Recuperar cada base de datos a un instante distinto puede dejar datos inconsistentes entre ellas.
- Soluciones: puntos de restauración coordinados (*restore points* con nombre en ambos motores), recuperar a la misma marca de tiempo, procesos de **reconciliación** documentados en el WRT.

### 5.2 RPO 0 no significa "nada se pierde nunca"

- Con replicación síncrona, se protegen las transacciones **confirmadas al cliente**; las que estaban en curso se pierden (y la aplicación debe reintentarlas).
- Un error lógico se replica síncronamente: RPO 0 frente a fallos físicos, no frente a errores.
- Modos que degradan (Maximum Availability, `synchronous_mode` no estricto) pueden dejar de proteger temporalmente: el RPO real en ese intervalo no es 0.

### 5.3 RTO y la dependencia humana

| Factor | Mitigación |
|---|---|
| Tiempo hasta que alguien atiende la alerta | Guardias, escalado automático |
| Tiempo de decisión (¿failover o esperar?) | Criterios de activación predefinidos en el plan de DR |
| Conocimiento del procedimiento | Runbooks probados, formación, simulacros |
| Acceso a sistemas y credenciales durante el desastre | Acceso de emergencia (*break-glass*), documentación disponible fuera de los sistemas afectados |

### 5.4 Comunicación de los objetivos

Los RPO/RTO deben estar **documentados y aceptados** por los responsables de negocio, con:

- El escenario al que aplican.
- La arquitectura que los soporta y su coste.
- El RPA/RTA medido en la última prueba.
- Las excepciones conocidas (por ejemplo, RPO mayor durante el batch nocturno).

---

## 6. Ejemplos ilustrativos

### 6.1 Ficha de objetivos de un sistema

```text
Sistema: ERP – base de datos de pedidos (PostgreSQL 17, clúster Patroni pg-erp)
Tier: 1 – Crítico
Propietario de negocio: Dirección de Operaciones     Responsable técnico: Equipo DBA

Escenario                         RPO        RTO       Mecanismo                               RPA/RTA (última prueba)
--------------------------------  ---------  --------  --------------------------------------  ------------------------
Caída del primario                0          2 min     Réplica síncrona + Patroni + HAProxy    0 / 41 s (2026-11-14)
Pérdida del CPD principal         1 min      1 h       Standby cluster región B (asíncrono)    12 s / 22 min (2026-06-05)
Error lógico (borrado)            Instante   4 h       PITR en servidor auxiliar (pgBackRest)  — / 1 h 21 min (2026-12-10)
                                  previo
Ransomware                        24 h       24 h      Backups inmutables repo2 (región B)     — / pendiente de prueba
```

**Qué representa:** objetivos por escenario, con el mecanismo que los soporta y la evidencia de la última prueba; la fila de ransomware muestra una carencia (sin prueba) que debe planificarse.

### 6.2 RPO real en PostgreSQL

```sql
-- Retraso hacia la réplica remota (bytes y tiempo)
SELECT application_name,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), flush_lsn)) AS no_recibido,
       flush_lag
FROM   pg_stat_replication;

-- Antigüedad del último WAL archivado
SELECT last_archived_wal, now() - last_archived_time AS antiguedad_archivado
FROM   pg_stat_archiver;
```

**Qué representa:** el RPA frente a la pérdida del primario (lo no recibido por la réplica) y frente a la pérdida de todo el clúster (antigüedad del último WAL fuera del servidor).

### 6.3 RPO real en Oracle

```sql
-- En la standby
SELECT name, value, datum_time FROM v$dataguard_stats WHERE name IN ('transport lag', 'apply lag');

-- Antigüedad del último backup de archived logs
SELECT MAX(completion_time) AS ultimo_backup_archivelog,
       ROUND((SYSDATE - MAX(completion_time)) * 24 * 60) AS minutos
FROM   v$backup_set
WHERE  backup_type = 'L';
```

**Qué representa:** el transport lag es el RPA frente a la pérdida de la primaria; la antigüedad del último backup de archived logs (fuera de la base de datos) es el RPA si se perdieran primaria y standby.

### 6.4 Estimación de RTO de restauración

```text
Base de datos: 2 TB (backup comprimido 600 GB)
Repositorio remoto (almacenamiento de objetos): 300 MB/s efectivos
Restauración local: 800 MB/s
WAL/redo desde el último backup completo (semanal): hasta 7 días × 30 GB = 210 GB
Tasa de aplicación: 40 MB/s

T_obtener (si se descarga primero)  ≈ 600 GB / 300 MB/s ≈ 34 min
T_restaurar                         ≈ 2 TB  / 800 MB/s ≈ 44 min
T_aplicar                           ≈ 210 GB / 40 MB/s ≈ 90 min
Total técnico (peor caso)           ≈ 2 h 50 min  (+ validación y redirección)
```

**Interpretación:** con backups completos semanales, el peor caso supera las 3 horas. Backups diarios (o incrementales diarios) reducirían la aplicación de WAL/redo a ~13 min, y el RTO técnico a ~1 h 30 min.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| RPO 0 frente a fallo del primario | Replicación síncrona | Data Guard SYNC (Max Availability/Protection) |
| Visibilidad del RPO real | `pg_stat_replication`, `pg_stat_archiver`, latidos | `V$DATAGUARD_STATS`, `PROTECTION_LEVEL`, RMAN |
| Reducir RTO de restauración | Backups incrementales (PG 17 / herramientas), réplicas | Incrementales nivel 1, image copies + `SWITCH`, block media recovery |
| RTO bajo ante errores lógicos | PITR en auxiliar, réplica con retraso | Flashback (Query, Table, Database), `RECOVER TABLE` |
| Puntos de restauración coordinados | `pg_create_restore_point()` | `CREATE RESTORE POINT` (garantizados con Flashback) |

---

## 8. Enfoque profesional DBA

- **Exigir RPO/RTO por escenario** a los responsables del negocio, derivados de un BIA.
- **Traducirlos** a arquitectura (replicación, backups, automatización) y **presupuestarlos**.
- **Medir continuamente el RPA** y **en pruebas el RTA**; informar de las diferencias.
- **Cubrir todos los escenarios**, incluidos errores lógicos y ransomware, no solo la caída del servidor.
- **Reducir la dependencia humana** del RTO con criterios de activación, runbooks y automatización.
- **Considerar la coherencia** entre sistemas dependientes y el WRT.
- **Revisar los objetivos** cuando cambien el negocio, el volumen de datos o la arquitectura.

---

## 9. Consideraciones técnicas

- **RPO/RTO sin escenario** son ambiguos.
- **El RPA varía** con la carga (picos de WAL/redo, retrasos de red).
- **El RTO de restauración crece** con el tamaño de la base de datos y la antigüedad del backup base.
- **RPO 0 no protege** frente a errores lógicos ni ransomware.
- **La parte humana** suele dominar el RTO real.
- **Los objetivos no probados** son suposiciones.

---

## 10. Resumen conceptual

- **RPO**: pérdida de datos máxima aceptable (en tiempo). **RTO**: tiempo máximo hasta restablecer el servicio. Relacionados con **MTD**, **WRT**, **RPA/RTA**, MTTR, disponibilidad.
- Se definen **por escenario** (fallo de servidor, pérdida del sitio, error lógico, ransomware) y por **tier** de sistema, a partir de un **BIA**.
- El **RPO** depende de backups, archivado de WAL/redo y replicación (síncrona/asíncrona); el **RTO**, de detección, decisión, recuperación técnica, redirección y validación.
- Existe una **curva de coste**: objetivos más exigentes cuestan más.
- Deben **medirse** (RPA continuo, RTA en pruebas), **documentarse** y **aceptarse** por el negocio.

---

## 11. Referencias y documentación

- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [ISO 22301 — Business continuity management systems](https://www.iso.org/standard/75106.html)
- [PostgreSQL — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [PostgreSQL — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [Oracle Database High Availability Overview and Best Practices (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Maximum Availability Architecture](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [AWS — Disaster Recovery of Workloads on AWS (RPO/RTO y estrategias, referencia general)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
