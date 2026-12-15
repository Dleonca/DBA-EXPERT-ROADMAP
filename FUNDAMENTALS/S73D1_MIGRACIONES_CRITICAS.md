# Semana 73 · Día 1 — DBA Senior: Migraciones críticas

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Planificación y gobierno de migraciones de bases de datos críticas: tipos y motivaciones, evaluación y descubrimiento, elección de estrategia según el tiempo de parada tolerable, migraciones homogéneas y heterogéneas (Oracle → PostgreSQL), fases del programa, ensayos, gestión de riesgos, organización, comunicación y criterios de éxito
> **Tecnologías:** PostgreSQL 14–18 (pg_upgrade, replicación lógica, `pg_createsubscriber` en 17+), Oracle Database 19c/23ai (AutoUpgrade, Data Guard, XTTS, Data Pump, GoldenGate, Zero Downtime Migration), herramientas de migración heterogénea (Ora2Pg, AWS SCT/DMS, Azure Database Migration Service, Debezium). Las técnicas concretas se estudiaron en **S64** (migraciones PostgreSQL, pg_upgrade, migración lógica, migraciones Oracle, Data Pump); esta semana se centra en las migraciones **críticas** de principio a fin.

---

## 1. Introducción

### 1.1 Definición

Una **migración crítica** es el traslado de una base de datos que soporta procesos esenciales del negocio —a otra versión, plataforma, infraestructura, ubicación o motor— en la que un fallo tendría un **impacto grave**: pérdida de datos, interrupción prolongada, incumplimiento de obligaciones o daño reputacional. Se caracteriza por **restricciones estrictas de tiempo de parada**, **volúmenes grandes**, **muchas dependencias** y la necesidad de un **plan de vuelta atrás** fiable.

### 1.2 Propósito de esta semana

| Día | Tema | Pregunta |
|---|---|---|
| 1 | Migraciones críticas | ¿Cómo se planifica y gobierna? |
| 2 | Cero o mínima interrupción | ¿Qué arquitecturas reducen la parada? |
| 3 | Validación | ¿Cómo se demuestra que los datos y el sistema son correctos? |
| 4 | Rollback | ¿Cómo se vuelve atrás si algo sale mal? |
| 5 | Cutover | ¿Cómo se ejecuta el corte? |

### 1.3 Importancia y contexto

La semana 64 dotó al DBA de las técnicas (dump/restore, pg_upgrade, replicación lógica, AutoUpgrade, Data Guard, XTTS, Data Pump). Pero las migraciones críticas fracasan pocas veces por la herramienta y muchas por **planificación insuficiente**: dependencias desconocidas, rendimiento no probado, validación incompleta, vuelta atrás imposible o cortes improvisados. El DBA senior suele liderar técnicamente estos proyectos y debe combinar conocimiento técnico profundo con gestión de riesgos (S72D5), cambios (S71D1) y comunicación.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de migración

| Tipo | Ejemplos | Complejidad |
|---|---|---|
| **Actualización de versión** | PostgreSQL 13 → 17; Oracle 12.2 → 19c/23ai | Media (compatibilidad, planes de ejecución) |
| **Cambio de plataforma/infraestructura** | Servidores nuevos, cambio de SO, x86 ↔ ARM, cambio de *endianness* | Media–alta |
| **Traslado a la nube** | On-premises → RDS/Aurora, Azure, OCI, Autonomous | Media–alta (red, servicios gestionados, latencia) |
| **Cambio de ubicación** | Nuevo CPD, nueva región | Media (red, latencia, datos en tránsito) |
| **Consolidación** | Varias bases de datos → multitenant/clúster compartido | Media |
| **Cambio de arquitectura** | Instancia única → particionada, sharding, multirregión | Alta |
| **Heterogénea (cambio de motor)** | Oracle → PostgreSQL, SQL Server → PostgreSQL | **Muy alta** (esquema, código, tipos, semántica, aplicación) |
| **Cambio de juego de caracteres / collation** | WE8ISO8859P1 → AL32UTF8; cambio de glibc | Alta (reescritura de datos, índices) |

Muchas migraciones combinan varios tipos (por ejemplo, Oracle 11g on-premises → PostgreSQL gestionado en la nube), lo que multiplica el riesgo: conviene **separar** cambios cuando sea posible (primero actualizar, luego trasladar).

### 2.2 Motivaciones y criterios de éxito

| Motivación | Criterio de éxito asociado |
|---|---|
| Fin de soporte (S72D5) | Versión soportada en producción antes de la fecha límite |
| Reducción de costes (S71D4) | Ahorro medido tras la migración (licencias, infraestructura) |
| Rendimiento o escalabilidad | SLO de latencia/rendimiento cumplidos con la carga prevista |
| Estrategia cloud / salida de CPD | Servicio operando en la nueva plataforma, CPD liberado |
| Funcionalidad nueva | Funciones disponibles y usadas |
| Cumplimiento | Controles exigidos implantados |

Los criterios de éxito deben definirse **antes** de empezar y ser medibles; "que funcione igual" no basta.

### 2.3 Tiempo de parada tolerable y estrategia

| Parada tolerable | Estrategias típicas |
|---|---|
| **Horas o fin de semana** | Dump/restore, Data Pump, `pg_upgrade` (copia), restauración de backups + aplicación de logs |
| **Minutos** | `pg_upgrade --link`/clonación con réplicas preparadas; Data Guard (switchover a la nueva plataforma); XTTS con incrementales; AutoUpgrade con preparación previa |
| **Segundos / casi cero** | Replicación lógica o CDC (replicación lógica nativa, GoldenGate, DMS, Debezium) con destino sincronizado y corte coordinado; Blue/Green gestionado |
| **Cero real** | Escrituras duales o arquitecturas activas–activas con la aplicación preparada (alto coste y complejidad, día 2) |

El **tiempo de parada efectivo** incluye: congelación de escrituras, sincronización final, validación crítica, cambio de conexiones, comprobaciones posteriores y reconexión de las aplicaciones (S67D3). Debe medirse en ensayos.

### 2.4 Factores de decisión

| Factor | Pregunta |
|---|---|
| Volumen | ¿Cuántos TB? ¿Cuánto tarda la carga inicial con el ancho de banda real? |
| Tasa de cambio | ¿Cuánto WAL/redo por hora? ¿Puede la replicación seguirla? |
| Compatibilidad | ¿Tipos, funciones, extensiones, código PL/SQL, características no soportadas en el destino? |
| Red | Ancho de banda, latencia, seguridad del enlace (S68D1) |
| Dependencias | Aplicaciones, integraciones, ETL, informes, enlaces de base de datos, trabajos programados |
| Vuelta atrás | ¿Es posible tras el corte? ¿Durante cuánto tiempo? (día 4) |
| Licencias y herramientas | GoldenGate, ZDM, servicios cloud, coste |
| Plazo | Fecha límite (fin de soporte, cierre de CPD, contrato) |
| Capacidad del equipo | Experiencia en el motor destino |

---

## 3. Arquitectura del programa de migración

### 3.1 Fases

```text
 1. Descubrimiento y evaluación   inventario, dependencias, compatibilidad, volumen, riesgos, criterios de éxito
 2. Diseño                        estrategia, arquitectura destino, plan de validación, plan de vuelta atrás, plan de corte
 3. Construcción                  destino, conversión de esquema/código (heterogéneas), replicación, herramientas, automatización
 4. Pruebas                       funcionales, de rendimiento, de validación de datos, de corte y vuelta atrás (ensayos)
 5. Ensayos generales             al menos uno o dos ensayos completos con volumen real y tiempos medidos
 6. Corte (cutover)               ejecución del runbook (día 5)
 7. Hipercuidado (*hypercare*)    vigilancia reforzada, soporte inmediato, vuelta atrás disponible
 8. Cierre                        retirada del origen, documentación, lecciones aprendidas, verificación de criterios de éxito
```

### 3.2 Descubrimiento y evaluación

| Elemento | Cómo obtenerlo |
|---|---|
| Inventario de objetos | Catálogo: tablas, índices, vistas, funciones/paquetes, disparadores, secuencias, tipos, sinónimos, enlaces |
| Tamaño y crecimiento | `pg_total_relation_size`, `DBA_SEGMENTS`; tasa de WAL/redo (S68D1) |
| Uso real | `pg_stat_user_tables`, `pg_stat_statements`; AWR/ASH, `V$SQL`: qué se usa y qué no (objetos muertos que no migrar) |
| Conexiones y dependencias | Logs de conexión, `pg_stat_activity`, `V$SESSION`, auditoría: qué aplicaciones, usuarios, IP, enlaces de BD, FDW |
| Trabajos programados | pg_cron, cron del SO, `DBA_SCHEDULER_JOBS`, orquestadores ETL |
| Compatibilidad | `pg_upgrade --check`, AutoUpgrade `analyze`, CPAT; en heterogéneas: Ora2Pg (informe de migración con estimación de esfuerzo), AWS SCT |
| Requisitos no funcionales | SLO, RPO/RTO, seguridad, cumplimiento (S71D2, S72) |
| Rendimiento de referencia | Línea base de consultas críticas y tiempos de procesos por lotes en el origen |

### 3.3 Migraciones heterogéneas (Oracle → PostgreSQL)

| Área | Retos | Enfoque |
|---|---|---|
| Tipos de datos | `NUMBER` sin precisión, `DATE` con hora, `VARCHAR2` en bytes/caracteres, `CLOB/BLOB`, cadena vacía = `NULL` en Oracle | Mapeo explícito (por ejemplo, `NUMBER(10)` → `bigint`/`integer`, `DATE` → `timestamp(0)`), revisión de la semántica de `''` |
| Código | PL/SQL (paquetes, variables de paquete, `AUTONOMOUS_TRANSACTION`, `CONNECT BY`, `DECODE`, `ROWNUM`, *hints*) | Conversión asistida (Ora2Pg, SCT) + reescritura manual; extensión `orafce` para funciones compatibles |
| SQL | Sintaxis propietaria, uniones externas `(+)`, secuencias `.NEXTVAL` | Conversión y pruebas de regresión |
| Transacciones y concurrencia | DDL no transaccional en Oracle, diferencias de bloqueo y MVCC (vacuum en PostgreSQL) | Revisión de patrones de la aplicación |
| Rendimiento | Optimizadores distintos, sin *hints* nativos, particionado diferente (S67D4) | Pruebas de rendimiento con carga real, índices adaptados |
| Herramientas y operación | RMAN, Data Guard, AWR → pgBackRest, Patroni, pg_stat_statements | Formación del equipo, nueva operación |
| Aplicación | ORM/controladores, SQL incrustado, dependencias de comportamiento | Esfuerzo frecuentemente mayor que el de la base de datos |

La migración heterogénea es un **proyecto de desarrollo**, no solo de infraestructura: el esfuerzo de conversión y prueba del código suele dominar.

### 3.4 Organización y roles

| Rol | Responsabilidad |
|---|---|
| Patrocinador | Prioridad, presupuesto, decisiones de negocio (ventanas, riesgos aceptados) |
| Jefe de proyecto | Plan, coordinación, seguimiento, comunicación |
| Líder técnico de migración (DBA senior) | Estrategia técnica, diseño, runbooks, decisiones técnicas de ir/no ir |
| DBA del origen y del destino | Preparación, replicación, ejecución |
| Equipos de aplicación | Cambios en aplicaciones, pruebas funcionales, validación de negocio |
| Infraestructura, red y seguridad | Destino, conectividad, controles |
| Usuarios clave / negocio | Pruebas de aceptación, validación de datos de negocio, aprobación final |
| Soporte del fabricante/proveedor | Respaldo ante problemas del producto (S70D4) |

---

## 4. Funcionamiento interno: gestión del riesgo de la migración

### 4.1 Riesgos típicos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Dependencias no descubiertas (un informe, un ETL, un enlace) | Descubrimiento basado en datos (conexiones reales durante semanas), lista de dependencias validada por los dueños |
| Regresiones de rendimiento | Pruebas con carga y volumen reales; captura y reproducción de carga; planes de ejecución estables (SPM en Oracle) |
| Diferencias de datos tras la migración | Validación exhaustiva automatizada (día 3) |
| Ventana insuficiente | Medición en ensayos; estrategias con replicación previa (día 2) |
| Vuelta atrás imposible | Plan de vuelta atrás probado, replicación inversa, punto de no retorno explícito (día 4) |
| Problemas de juego de caracteres/collation | Análisis previo (CSSCAN/DMU en Oracle, comprobación de collation en PostgreSQL) |
| Incompatibilidad de extensiones o funciones en el destino gestionado | Evaluación temprana (S69D3) |
| Seguridad durante la migración | Datos cifrados en tránsito, accesos temporales controlados y retirados después |
| Falta de experiencia en el destino | Formación, ensayos, soporte externo |
| Cambios en el origen durante el proyecto | Congelación de cambios de esquema o proceso para propagarlos al destino |

### 4.2 Ensayos (*dress rehearsals*)

| Ensayo | Objetivo |
|---|---|
| Prueba técnica de la herramienta | Confirmar que el método funciona con una muestra |
| Ensayo con volumen completo | Medir tiempos reales de carga, sincronización, validación |
| Ensayo de corte | Ejecutar el runbook completo en un entorno equivalente, con los participantes reales y el reloj |
| Ensayo de vuelta atrás | Demostrar que se puede volver y cuánto tarda (día 4) |
| Ensayo general | Corte completo en preproducción con datos de producción (enmascarados si procede, S72D4) |

Los tiempos del ensayo general son la base de la estimación de la ventana real (con margen); cada ensayo actualiza el runbook.

### 4.3 Congelaciones durante la migración

- **Congelación de esquema**: sin cambios de esquema en el origen desde una fecha (o proceso para aplicarlos en ambos).
- **Congelación de cambios** en las aplicaciones afectadas antes y durante el corte (S71D1).
- **Congelación operativa**: sin mantenimientos no relacionados en las ventanas de ensayo y de corte.

### 4.4 Criterios de ir/no ir

Definidos de antemano y revisados en puntos de control (antes del ensayo general, antes del corte, durante el corte):

| Criterio | Ejemplo |
|---|---|
| Pruebas funcionales | 100 % de casos críticos superados; defectos de severidad alta cerrados |
| Rendimiento | Procesos críticos dentro del ±10 % de la línea base o del SLO |
| Validación de datos | Sin diferencias no explicadas (día 3) |
| Ensayos | Ensayo general completado dentro de la ventana con margen ≥ 30 % |
| Vuelta atrás | Probada con éxito |
| Operación | Monitorización, backups y alta disponibilidad del destino operativos y probados |
| Organización | Personas disponibles, soporte del proveedor avisado, comunicación enviada |

---

## 5. Conceptos técnicos importantes

### 5.1 Separar y reducir el riesgo

| Táctica | Ejemplo |
|---|---|
| Separar cambios | Actualizar de versión en la plataforma actual; trasladar después |
| Migrar por partes | Por esquemas, módulos o servicios independientes (cuando las dependencias lo permiten) |
| Empezar por lo menos crítico | Entornos de pruebas, sistemas secundarios: aprendizaje antes del sistema crítico |
| Limpiar antes de migrar | Archivar datos históricos y eliminar objetos sin uso (menos volumen, menos riesgo) |
| Automatizar | Scripts y runbooks ejecutables, idempotentes, probados en los ensayos |

### 5.2 Indicadores de seguimiento

| Indicador | Uso |
|---|---|
| % de objetos convertidos y probados (heterogéneas) | Avance real |
| Defectos abiertos por severidad | Calidad |
| Diferencias de validación pendientes | Preparación de los datos |
| Retraso de replicación en el periodo de convivencia | Viabilidad del corte |
| Tiempo de los ensayos frente a la ventana | Riesgo de exceder la ventana |
| Riesgos abiertos de nivel alto | Gobierno |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Subestimar la migración heterogénea como "solo datos" | Retrasos y sobrecostes grandes |
| No medir los tiempos con el volumen real | Ventana excedida |
| Validar solo recuentos de filas | Diferencias de contenido no detectadas |
| Sin vuelta atrás o no probada | Atrapados en un destino con problemas |
| Combinar demasiados cambios en un solo corte | Diagnóstico difícil si algo falla |
| Ignorar estadísticas y planes en el destino | Regresiones de rendimiento el primer día |
| Olvidar trabajos programados, usuarios, privilegios, enlaces | Procesos que fallan tras el corte |
| Retirar el origen demasiado pronto | Vuelta atrás imposible ante problemas tardíos |

### 5.4 Cierre y retirada del origen

- Mantener el origen (en solo lectura o detenido, con backups) durante un periodo acordado tras el corte.
- Verificar criterios de éxito (rendimiento, costes, estabilidad) tras el hipercuidado.
- Retirar de forma controlada: backup final archivado según la retención, revocación de accesos, limpieza de replicación y slots (S64D3), actualización del inventario (S71D5), liberación de licencias.
- Postmortem/lecciones aprendidas del proyecto (S70D5).

---

## 6. Ejemplos ilustrativos

### 6.1 Descubrimiento de dependencias por conexiones reales (PostgreSQL)

```sql
-- Muestreo periódico (por ejemplo, cada minuto durante 4–6 semanas) de quién se conecta
CREATE TABLE IF NOT EXISTS migracion.conexiones_observadas (
  momento timestamptz, datname text, usename text, application_name text, client_addr inet, backend_type text);

INSERT INTO migracion.conexiones_observadas
SELECT now(), datname, usename, application_name, client_addr, backend_type
FROM   pg_stat_activity WHERE backend_type = 'client backend';

-- Resumen para validar con los dueños de cada aplicación
SELECT datname, usename, application_name, client_addr,
       min(momento) AS primera_vez, max(momento) AS ultima_vez, count(*) AS muestras
FROM   migracion.conexiones_observadas
GROUP  BY 1, 2, 3, 4 ORDER BY muestras DESC;
```

**Qué representa:** el inventario de dependencias se construye con lo que **realmente** se conecta, durante un periodo que incluya cierres mensuales y procesos poco frecuentes; los logs de conexión (`log_connections`) o la auditoría complementan el muestreo para conexiones muy breves.

### 6.2 Dependencias y uso en Oracle

```sql
-- Origen de las sesiones en el histórico de ASH (Diagnostics Pack): programas, máquinas y usuarios
SELECT u.username, h.program, h.machine, COUNT(*) AS muestras, MIN(h.sample_time) AS desde, MAX(h.sample_time) AS hasta
FROM   dba_hist_active_sess_history h JOIN dba_users u ON u.user_id = h.user_id
WHERE  h.sample_time > SYSDATE - 30
GROUP  BY u.username, h.program, h.machine ORDER BY muestras DESC;

-- Enlaces de base de datos (dependencias salientes) y trabajos programados
SELECT owner, db_link, host FROM dba_db_links;
SELECT owner, job_name, enabled, repeat_interval, last_start_date FROM dba_scheduler_jobs WHERE owner NOT IN ('SYS', 'ORACLE_OCM');

-- Objetos sin uso aparente (candidatos a no migrar, a confirmar): tablas sin modificaciones registradas
SELECT table_owner, table_name, inserts, updates, deletes, timestamp
FROM   dba_tab_modifications WHERE table_owner = 'VENTAS' ORDER BY timestamp NULLS FIRST;
```

**Qué representa:** las fuentes de Oracle para descubrir quién usa la base de datos, qué enlaces y trabajos dependen de ella y qué objetos podrían no migrarse; sin Diagnostics Pack, la auditoría de conexiones (Unified Auditing) sustituye a ASH.

### 6.3 Evaluación de una migración heterogénea con Ora2Pg

```bash
# Informe de evaluación con estimación de esfuerzo (archivo de configuración con la conexión al origen)
ora2pg -c ora2pg.conf -t SHOW_REPORT --estimate_cost --dump_as_html > informe_migracion.html

# Exportación del esquema por tipos de objeto para su revisión y conversión
ora2pg -c ora2pg.conf -t TABLE    -o tablas.sql
ora2pg -c ora2pg.conf -t PACKAGE  -o paquetes.sql
ora2pg -c ora2pg.conf -t TRIGGER  -o disparadores.sql
```

**Qué representa:** la evaluación inicial de una migración Oracle → PostgreSQL: inventario de objetos, incompatibilidades y una estimación del esfuerzo (en unidades de tiempo según la complejidad del código), que alimenta el plan y el presupuesto; la conversión automática es un punto de partida que requiere revisión y pruebas.

### 6.4 Matriz de decisión de estrategia

```text
 Sistema: ERP (Oracle 12.2 EE on-premises, 6 TB, redo pico 25 MB/s) → Oracle 19c en OCI (Exadata Database Service)
 Parada tolerable acordada con el negocio: 30 min (domingo 02:00–06:00)

 Opción                                      Parada estimada   Vuelta atrás                       Coste/licencia        Decisión
 Data Pump completo                          ~20 h             Fácil (origen intacto)             Bajo                  Descartada (ventana)
 RMAN + Data Guard a 12.2 en destino,        ~20–40 min        Switchback a origen antes de        Incluido (sin ADG)    ELEGIDA
   después AutoUpgrade a 19c                                   actualizar; tras actualizar: punto
                                                               de restauración garantizado
 ZDM (Zero Downtime Migration) física        ~15–30 min        Según modo                          Herramienta gratuita  Alternativa evaluada
 GoldenGate (lógica)                         < 5 min           Replicación inversa                 Licencia GoldenGate   Descartada (coste) salvo
                                                                                                                         si la ventana se reduce
```

**Qué representa:** la decisión se toma con criterios explícitos (parada, vuelta atrás, coste) y con estimaciones que se confirmarán en los ensayos; el plan separa el traslado (Data Guard) de la actualización de versión para reducir el riesgo de cada paso.

### 6.5 Plan maestro (resumen)

```text
 PROYECTO MIG-ERP-2027 — Hitos
 S1–S4    Descubrimiento: inventario, dependencias (conexiones 6 semanas), línea base de rendimiento, riesgos
 S5–S6    Diseño: estrategia (Data Guard + AutoUpgrade), arquitectura OCI, planes de validación, vuelta atrás y corte
 S7–S10   Construcción: destino, red (FastConnect), standby, automatización de runbooks
 S11–S14  Pruebas: funcionales (negocio), rendimiento (SQL Performance Analyzer / Database Replay), seguridad
 S15      Ensayo 1 (preproducción, volumen completo) → tiempos reales y ajustes
 S17      Ensayo 2 = ensayo general con participantes reales; ensayo de vuelta atrás
 S18      Comité ir/no ir
 S19      CORTE (domingo 02:00–06:00) — hipercuidado 2 semanas
 S23      Retirada del origen (tras cierre mensual en el destino) y lecciones aprendidas
```

**Qué representa:** la estructura temporal típica de una migración crítica: la mayor parte del tiempo se dedica a descubrir, diseñar, probar y ensayar; el corte es el resultado de esa preparación, no un evento improvisado.

---

## 7. Migraciones críticas en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Evaluación de compatibilidad | `pg_upgrade --check`, revisión de extensiones (S69D3) | AutoUpgrade `analyze`, CPAT, DMU (juego de caracteres) |
| Parada en minutos | `pg_upgrade --link`/clonación; Patroni con réplicas nuevas | Data Guard, XTTS incremental, AutoUpgrade |
| Casi cero | Replicación lógica nativa, `pg_createsubscriber` (17+), Blue/Green gestionado | GoldenGate, ZDM en modo lógico |
| Captura y reproducción de carga | Herramientas externas (pgreplay, registro de consultas) | Database Replay, SQL Performance Analyzer (Real Application Testing) |
| Estabilidad de planes | Estadísticas, ajustes, extensiones de *hints* | SQL Plan Management (S64D4) |
| Heterogéneas (origen Oracle) | Ora2Pg, SCT/DMS, Debezium, `orafce` | — |

---

## 8. Enfoque profesional DBA

- **Tratar la migración crítica como programa**: fases, roles, riesgos, criterios de éxito y de ir/no ir.
- **Descubrir con datos** dependencias, uso real y requisitos no funcionales.
- **Elegir la estrategia** según la parada tolerable, la vuelta atrás, el volumen, la tasa de cambio y el coste.
- **Separar cambios** y reducir el volumen antes de migrar.
- **Ensayar** con volumen real hasta que los tiempos y el runbook sean fiables.
- **Prever la vuelta atrás** desde el diseño (día 4).
- **No subestimar las heterogéneas**: código, semántica y aplicación dominan el esfuerzo.
- **Cerrar correctamente**: hipercuidado, verificación de objetivos, retirada controlada del origen.

---

## 9. Consideraciones técnicas

- **El tiempo de parada efectivo** incluye validación, cambio de conexiones y reconexión.
- **La carga inicial** de grandes volúmenes está limitada por el ancho de banda y la E/S.
- **Las herramientas de captura y reproducción de Oracle** requieren licencia (Real Application Testing).
- **GoldenGate** requiere licencia propia; ZDM es una herramienta gratuita de Oracle con métodos físicos y lógicos.
- **Las migraciones heterogéneas** requieren conversión y pruebas de código extensas.
- **Los servicios gestionados de destino** imponen restricciones (extensiones, privilegios, parámetros).

---

## 10. Resumen conceptual

- **Migración crítica**: traslado de una base de datos esencial con restricciones estrictas de parada, gran volumen, muchas dependencias y vuelta atrás necesaria.
- **Tipos**: versión, plataforma, nube, ubicación, consolidación, arquitectura, heterogénea, juego de caracteres.
- **Estrategia** según la parada tolerable (horas, minutos, segundos, cero) y factores (volumen, tasa de cambio, compatibilidad, red, dependencias, vuelta atrás, coste, plazo).
- **Programa**: descubrimiento → diseño → construcción → pruebas → ensayos → corte → hipercuidado → cierre.
- **Riesgos** y mitigaciones; **ensayos**; **congelaciones**; **criterios de ir/no ir**.
- **Heterogéneas** (Oracle → PostgreSQL): tipos, código, SQL, concurrencia, rendimiento, operación y aplicación.

---

## 11. Referencias y documentación

- [PostgreSQL — Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [PostgreSQL — Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [Oracle Database Upgrade Guide 19c (AutoUpgrade)](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Zero Downtime Migration — documentación](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/)
- [Ora2Pg — documentación](https://ora2pg.darold.net/documentation.html)
- [AWS Database Migration Service — User Guide](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [Azure Database Migration Service — documentación](https://learn.microsoft.com/azure/dms/)
- [Oracle Database Testing Guide 19c (Real Application Testing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/)
