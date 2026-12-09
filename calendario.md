# **Calendario académico: las 78 semanas**

**Nota sobre el Día 6 de cada semana:** en todas las semanas, el Día 6 es un día de integración práctica (laboratorio, taller, simulación o evaluación) que aplica de forma práctica los temas vistos en los Días 1 a 5 de esa misma semana. No introduce teoría nueva; su objetivo es consolidar lo aprendido mediante ejercicios, comparación entre motores o repaso integrador, según corresponda a cada semana.

## **ETAPA I. Fundamentos profesionales**

Meses 1-3 · Semanas 1-13

**Objetivo:** construir bases sólidas antes de comenzar con la administración avanzada.

### **Mes 1 — Fundamentos de bases de datos y arquitectura**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Rol del DBA | Tipos de DBMS | Arquitectura cliente-servidor | OLTP y OLAP | Ciclo de vida de datos | Laboratorio de arquitectura |
| 2 | Modelo ER | Entidades y atributos | Cardinalidad y relaciones | Claves y restricciones | Normalización 1FN-BCNF | Laboratorio: diseño de esquema empresarial |
| 3 | PostgreSQL arquitectura | Oracle arquitectura | Instancia vs. base de datos | Procesos y memoria | Comparación de motores | Laboratorio: instalación de PostgreSQL y Oracle |
| 4 | Tipos de datos | Integridad | DDL y DML | Restricciones | Transacciones básicas | Laboratorio: diseño e implementación de esquema |

**Examen semanal:** teoría, modelado, SQL y arquitectura.

**Proyecto del mes:** diseñar la base de datos de una empresa comercial ficticia, cubriendo el ciclo completo de modelado visto en el mes: levantamiento de entidades y atributos, definición de cardinalidad y relaciones, identificación de claves y restricciones, y normalización hasta 3FN o BCNF según corresponda. El entregable debe incluir el modelo entidad-relación (nivel conceptual y lógico), el diccionario de datos, el script DDL ejecutable tanto en PostgreSQL como en Oracle Database (ajustando tipos de datos y restricciones propias de cada motor), y un documento breve que justifique las decisiones de modelado y normalización tomadas.

### **Mes 2 — SQL avanzado y programación de bases de datos**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | JOIN avanzados | Subconsultas | EXISTS y operadores | CTE | Consultas complejas | Laboratorio: ejercicios integradores de SQL |
| 6 | Window Functions | Funciones analíticas | Consultas recursivas | Vistas | Vistas materializadas | Laboratorio analítico |
| 7 | Funciones PostgreSQL | PL/pgSQL | Procedimientos | Triggers | Manejo de excepciones | Laboratorio: rutinas PL/pgSQL integradas |
| 8 | PL/SQL Oracle | Bloques anónimos | Procedures y Functions | Packages | Triggers y excepciones | Laboratorio: rutinas PL/SQL integradas |

**Examen semanal:** consultas avanzadas y programación en ambos motores.

**Proyecto del mes:** implementar, sobre el esquema diseñado en el Mes 1, un módulo funcional de gestión comercial (por ejemplo, registro de pedidos, clientes y facturación) que demuestre dominio de SQL avanzado y programación en ambos motores. El entregable debe incluir un conjunto de consultas avanzadas (JOIN, subconsultas, CTE y funciones de ventana) que respondan preguntas de negocio concretas; al menos dos vistas o vistas materializadas de uso frecuente; procedimientos, funciones y triggers equivalentes implementados tanto en PL/pgSQL como en PL/SQL, con manejo explícito de excepciones; y una comparación técnica breve de las diferencias de sintaxis encontradas entre ambos lenguajes procedurales.

### **Mes 3 — Sistemas operativos, redes y SQL profesional**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 9 | Linux y kernel | Procesos y servicios | Usuarios y permisos | Archivos y filesystem | Memoria y CPU | Servidor Linux para DBA |
| 10 | TCP/IP | DNS | Puertos y sockets | SSH y firewall | TLS y certificados | Diagnóstico de conexiones |
| 11 | Transacciones | ACID | MVCC | Aislamiento | Locks y deadlocks | Simulación de concurrencia |
| 12 | PL/pgSQL avanzado | Cursores | SQL dinámico | PL/SQL avanzado | Bulk processing | Laboratorio: PL/pgSQL vs. PL/SQL avanzado |
| 13 | SQL tuning básico | Estadísticas | Planes de ejecución | Transacciones complejas | Repaso general | Laboratorio integrador |

**Examen de etapa:** evaluación acumulativa de las primeras 13 semanas.

**Proyecto de etapa:** infraestructura inicial con PostgreSQL y Oracle, conectividad, usuarios, esquemas y consultas empresariales.

## **ETAPA II. Administración profunda de PostgreSQL y Oracle**

Meses 4-6 · Semanas 14-26

**Objetivo:** aprender a administrar ambos motores de forma independiente y profesional.

### **Mes 4 — Administración avanzada de PostgreSQL**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 14 | Instalación avanzada | Clusters | initdb | pg_ctl y systemd | Directorios y archivos | Despliegue completo |
| 15 | postgresql.conf | Memoria | Conexiones | Logs | Parámetros de servidor | Tuning inicial |
| 16 | Roles | Usuarios | GRANT y REVOKE | pg_hba.conf | Autenticación SSL | Seguridad de accesos |
| 17 | Tablespaces PostgreSQL | Almacenamiento físico | Páginas y tuplas | Vacuum | Autovacuum | Mantenimiento preventivo |

### **Mes 5 — Administración avanzada de Oracle**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 18 | Instalación y creación de instancias | SGA y PGA | Procesos background | Archivos físicos | CDB y PDB | Laboratorio: instalación y arquitectura Oracle |
| 19 | SQL*Plus | Parámetros | SPFILE y PFILE | Startup y shutdown | Alert log | Administración de instancia |
| 20 | Tablespaces Oracle | Datafiles | Control files | Redo logs | Undo | Administración de almacenamiento |
| 21 | Usuarios | Roles | Privilegios | Profiles | Auditoría | Seguridad Oracle |

### **Mes 6 — Administración operativa y mantenimiento**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 22 | Catálogos PostgreSQL | Views estadísticas | Sesiones | Conexiones | Jobs | Monitoreo PostgreSQL |
| 23 | Diccionario Oracle | Dynamic Views | AWR conceptos | ASH conceptos | Scheduler | Monitoreo Oracle |
| 24 | PostgreSQL mantenimiento | Reindex | Vacuum avanzado | Bloat | Logs | Laboratorio: mantenimiento PostgreSQL |
| 25 | Oracle mantenimiento | Segmentos | Tablespace management | Estadísticas | Scheduler | Laboratorio: mantenimiento Oracle |
| 26 | Comparación de motores en producción | Auditoría | Diagnóstico | Procedimientos operativos | Repaso | Evaluación integral — cierre Etapa II |

**Proyecto de etapa:** administrar dos servidores de bases de datos, implementar políticas de usuarios, mantenimiento, monitoreo y documentación operativa.

## **ETAPA III. Rendimiento e internals**

Meses 7-9 · Semanas 27-39

**Objetivo:** pasar de ejecutar tareas administrativas a comprender y resolver problemas complejos de rendimiento.

### **Mes 7 — Internals de PostgreSQL**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 27 | Arquitectura interna | Shared buffers | Buffer manager | Memory contexts | Backend processes | Inspección interna |
| 28 | MVCC profundo | Tuplas | Visibility map | Transaction IDs | Wraparound | Simulación de problemas |
| 29 | WAL | Checkpoints | Background writer | Archiving | Recovery internals | Análisis de WAL |
| 30 | Vacuum interno | Autovacuum | Bloat | Freeze | Vacuum troubleshooting | Laboratorio de mantenimiento |

### **Mes 8 — Internals y rendimiento de Oracle**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 31 | SGA profunda | Buffer cache | Shared pool | Redo buffer | PGA | Diagnóstico de memoria |
| 32 | Procesamiento SQL | Parsing | CBO | Cursor sharing | Execution plans | Análisis de planes |
| 33 | Undo internals | Redo internals | Consistencia de lectura | Locks | Latches y waits | Diagnóstico |
| 34 | Segmentos | Extents | Bloques | Espacio | ASM fundamentos | Laboratorio de almacenamiento |

### **Mes 9 — Performance Engineering**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 35 | B-tree avanzado | Índices parciales | GIN y GiST | Índices Oracle | Index design | Comparación de índices |
| 36 | Query Planner | EXPLAIN ANALYZE | Join strategies | Cardinalidad | Estadísticas | Optimización PostgreSQL |
| 37 | Oracle CBO | Explain Plan | DBMS_XPLAN | SQL Tuning Advisor | SQL Profiles | Optimización Oracle |
| 38 | pgbench | Benchmarking | Pruebas de carga | Latencia | IOPS | Pruebas de estrés |
| 39 | Capacity Planning | CPU | RAM | I/O | Bottlenecks | Proyecto de rendimiento |

**Proyecto de etapa:** diagnosticar una base de datos deliberadamente mal configurada, identificar sus cuellos de botella y demostrar las mejoras con mediciones antes y después.

## **ETAPA IV. Backups, recuperación y alta disponibilidad**

Meses 10-12 · Semanas 40-52

**Objetivo:** convertirte en alguien capaz de proteger información crítica y mantener servicios disponibles ante fallos.

### **Mes 10 — Backup y recuperación avanzada**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 40 | pg_dump | pg_restore | Backups selectivos | Backups físicos | pg_basebackup | Estrategia PostgreSQL |
| 41 | WAL archiving | PITR | Recovery targets | Restore validation | Recuperación ante fallos | Simulación PITR |
| 42 | Oracle RMAN | Backup sets | Image copies | Archivelog | Recovery catalog | Estrategia RMAN |
| 43 | Oracle recovery | Restore database | Recover database | Point-in-time recovery | Block media recovery | Simulación de desastre |

### **Mes 11 — Replicación y alta disponibilidad**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 44 | Streaming replication | Physical replication | Slots | Sync y async | Lag | Réplica PostgreSQL |
| 45 | Logical replication | Publications | Subscriptions | DDL y sincronización | Conflictos | Replicación lógica |
| 46 | Patroni | Etcd | HAProxy | Failover | Split-brain | Clúster PostgreSQL |
| 47 | Oracle Data Guard | Physical standby | Redo transport | Apply services | Switchover | Data Guard básico |

### **Mes 12 — Alta disponibilidad empresarial y recuperación**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 48 | Oracle Data Guard avanzado | Broker | Fast-start failover | Protection modes | Lag | Laboratorio DR |
| 49 | Oracle RAC | Clusterware | ASM avanzado | Cache Fusion | Servicios y nodos | Arquitectura RAC |
| 50 | PostgreSQL HA | Balanceo | PgBouncer | Failover automatizado | Replicación geográfica | Prueba de disponibilidad |
| 51 | RPO y RTO | DR plans | Backups externos | Inmutabilidad | Disaster recovery tests | Simulación empresarial |
| 52 | Auditoría de backups | Pruebas de restauración | Pruebas de failover | Runbooks | Lecciones aprendidas | Evaluación integral — cierre Etapa IV |

**Proyecto de etapa:** diseñar dos arquitecturas de alta disponibilidad:

1. PostgreSQL con replicación, Patroni, coordinación de clúster y balanceo.
2. Oracle con Data Guard y una propuesta de arquitectura RAC.

Además, prepararás un plan de recuperación ante desastres con objetivos de RPO y RTO medibles.

**Nota de alcance:** Oracle RAC requiere recursos considerables y una infraestructura compatible. Puedes comenzar con laboratorios conceptuales o entornos virtualizados; no es necesario comprar hardware empresarial.

## **ETAPA V. Automatización, cloud y administración empresarial**

Meses 13-15 · Semanas 53-65

**Objetivo:** aprender a administrar infraestructuras complejas, automatizar tareas y trabajar con servicios de bases de datos en la nube.

### **Mes 13 — Automatización e infraestructura como código**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 53 | Bash avanzado | Funciones | Manejo de errores | Logging | Cron y systemd timers | Automatización DBA |
| 54 | Python para DBA | psycopg | python-oracledb | Reportes | API de administración | Herramientas propias |
| 55 | Git | Ramas | Pull requests | Gestión de scripts SQL | Versionado | Repositorio DBA |
| 56 | Ansible | Inventarios | Playbooks | Variables | Roles | Automatización de servidores |

### **Mes 14 — Contenedores, orquestación y monitoreo**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 57 | Docker | Imágenes | Volúmenes | Redes | Compose | PostgreSQL y Oracle en contenedores cuando sea compatible |
| 58 | Kubernetes | Pods | Services | Persistent Volumes | ConfigMaps y Secrets | Despliegue de laboratorio |
| 59 | Operadores PostgreSQL | CloudNativePG | Patroni en Kubernetes | Estado deseado | Recuperación de pods | Clúster de laboratorio |
| 60 | Prometheus | Exporters | Grafana | Alertmanager | Logs centralizados | Observabilidad integral |

### **Mes 15 — Cloud, migraciones y seguridad empresarial**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 61 | AWS RDS | Aurora PostgreSQL | Backups | Replicas | Monitoring | Arquitectura AWS |
| 62 | Azure Database | OCI Database | Servicios administrados | IAM | Redes cloud | Comparación cloud |
| 63 | Terraform | Providers | Variables | State | Modules | Infraestructura declarativa |
| 64 | Migraciones PostgreSQL | pg_upgrade | Logical migration | Migraciones Oracle | Data Pump | Migración entre motores |
| 65 | Cifrado | Certificados | Auditoría | Hardening | Secret management | Auditoría de infraestructura |

**Proyecto de etapa:** automatizar el despliegue de una infraestructura PostgreSQL, implementar monitoreo, configurar políticas de seguridad y elaborar una propuesta equivalente para Oracle.

No necesitas pagar por todas las plataformas cloud. Utilizaremos laboratorios locales, cuentas gratuitas cuando existan y simulaciones para los servicios que impliquen costos.

## **ETAPA VI. Arquitectura, especialización y experiencia simulada**

Meses 16-18 · Semanas 66-78

**Objetivo:** integrar todos los conocimientos para que puedas asumir responsabilidades de diseño, diagnóstico y administración avanzada.

### **Mes 16 — Arquitectura avanzada y sistemas distribuidos**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 66 | OLTP avanzado | OLAP | Data Warehouse | Data Marts | Modelado dimensional | Diseño analítico |
| 67 | Sistemas distribuidos | Consistencia | Disponibilidad | Particionamiento | Sharding | Arquitectura distribuida |
| 68 | Replicación geográfica | Multi-region | Latencia | Quorum | Consenso | Diseño de arquitectura |
| 69 | JSONB PostgreSQL | Full-text search | Extensiones | FDW | Datos externos | Soluciones avanzadas |

### **Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 70 | Gestión de incidentes | Clasificación | Diagnóstico | Escalamiento | Postmortem | Simulación de incidentes |
| 71 | Gestión de cambios | SLA y SLO | Capacidad | Costos | Documentación | Gestión operativa |
| 72 | Seguridad empresarial | Auditorías | Cumplimiento | Protección de datos | Gestión de riesgos | Auditoría integral |
| 73 | Migraciones críticas | Cero o mínima interrupción | Validación | Rollback | Cutover | Migración simulada |

### **Mes 18 — Proyecto final y evaluación profesional**

| Semana | Día 1 | Día 2 | Día 3 | Día 4 | Día 5 | Día 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 74 | Requerimientos | Arquitectura | Dimensionamiento | Selección de motores | Diseño de seguridad | Diseño técnico |
| 75 | PostgreSQL producción | Oracle producción | Usuarios y datos | Rendimiento | Automatización | Implementación |
| 76 | HA PostgreSQL | HA Oracle | Backups | Recuperación | Monitoreo | Integración |
| 77 | Pruebas de carga | Pruebas de fallos | Auditoría | Capacidad | Documentación | Simulacro empresarial |
| 78 | Examen PostgreSQL | Examen Oracle | Troubleshooting | Diseño de arquitectura | Defensa técnica | Evaluación final |

**Proyecto final:** diseñar, implementar, probar y defender una infraestructura empresarial con PostgreSQL y Oracle, justificando por qué elegirías cada motor para diferentes necesidades.