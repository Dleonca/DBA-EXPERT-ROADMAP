# Examen diario — Semana 26, Día 1: Comparación de motores en producción

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 26, Día 1: *Comparación de motores en producción*), `FUNDAMENTALS/S26D1_COMPARACION_PRODUCCION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis operativo comparado):**
  - Filosofías de diseño (componer la plataforma frente a configurarla y licenciarla).
  - Comparación por áreas operativas (parcheo, arranque, memoria, conexiones, seguridad, almacenamiento, mantenimiento, diagnóstico, trabajos, copias, alta disponibilidad, licencias).
  - Pila operativa típica de cada motor y coste de cada pieza.
  - Modos de fallo característicos.
  - Una misma tarea en ambos motores (liberar espacio, aplicar el parche trimestral).
  - Competencias que exige cada motor; errores al trasladar hábitos.
  - Operación de ambos en una organización.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditoría y evidencias → Semana 26, Día 2; diagnóstico → Día 3; procedimientos operativos → Día 4.
  - Copias en detalle (pgBackRest, RMAN) → Semanas 40 a 43.
  - Replicación, Patroni y Data Guard en detalle → Semanas 44 a 48; RAC → Semana 49; PgBouncer en alta disponibilidad → Semana 50.
  - Migración entre motores → Semana 64.
  - Las herramientas de copias y alta disponibilidad se mencionan solo por su función en la plataforma.

---

## Sección teórica

1. Explica la frase "en PostgreSQL el DBA compone la plataforma; en Oracle la configura y la licencia". ¿Qué consecuencia operativa tiene cada modelo?

2. ¿Por qué cada componente adicional de una plataforma PostgreSQL tiene un coste operativo? Pon tres ejemplos de componentes y la función integrada equivalente en Oracle.

3. Compara el parcheo periódico de ambos motores. ¿Qué pasos de Oracle no tienen equivalente en PostgreSQL?

4. ¿Cómo se manifiesta en cada motor el efecto de una consulta muy larga? Relaciónalo con dónde se guardan las versiones anteriores.

5. ¿Qué situación detiene las escrituras en cada motor por el registro de transacciones?

6. ¿Qué modo de fallo de PostgreSQL no existe en Oracle por el tamaño del identificador, y qué riesgo de Oracle no existe en PostgreSQL por su modelo comercial?

7. ¿Por qué el uso de un *pool* es casi obligatorio en PostgreSQL y menos crítico en Oracle?

8. Compara las competencias críticas que exige cada motor a un DBA.

9. ¿Qué debe ser común y qué debe ser específico cuando una organización opera ambos motores?

---

## Sección práctica

**Ejercicio 1. Hábitos trasladados.** Explica qué problema causa cada hábito en el motor indicado y cuál es la práctica correcta:

a) Un DBA de Oracle no revisa autovacuum en PostgreSQL "porque la base se mantiene sola".
b) Un DBA de PostgreSQL programa la reconstrucción semanal de todos los índices en Oracle.
c) Un DBA de PostgreSQL crea un *script* sobre `DBA_HIST_ACTIVE_SESS_HISTORY` en una base sin licencia.
d) Un DBA de Oracle crea seis tablespaces en PostgreSQL para "repartir la E/S".
e) Un DBA de PostgreSQL edita el SPFILE con un editor de texto.
f) Un DBA de Oracle crea un rol y un esquema por cada módulo, con el mismo nombre, en PostgreSQL.

**Ejercicio 2. Una tarea, dos motores.** Se purgó el 70 % de una tabla de 400 GB que no volverá a crecer. Para cada motor describe:

a) El estado de la tabla tras el borrado.
b) Cómo medirías el espacio recuperable.
c) Cómo lo recuperarías en línea.
d) Qué ocurre con los índices.
e) Cuándo vuelve el espacio al almacenamiento.
f) Qué diseño habría evitado la operación.

**Ejercicio 3. Diseñar la pila operativa.** Una empresa abre un servicio crítico y duda entre PostgreSQL y Oracle.

a) Completa la pila para cada motor: *pool*, copias, alta disponibilidad, monitoreo, historial de rendimiento, trabajos y auditoría.
b) ¿Qué piezas de la pila PostgreSQL habría que versionar y parchear por separado?
c) ¿Qué elementos de la pila Oracle requieren verificar licencias?
d) ¿Qué riesgos de cada opción destacarías a la dirección?
e) ¿Qué preguntas harías antes de recomendar una?

**Ejercicio 4. Modos de fallo.** Identifica el motor más probable, la causa y la prevención:

a) El sistema se detiene porque el volumen del registro de transacciones está lleno y hay un *slot* inactivo.
b) Un informe de tres horas falla con un error de instantánea demasiado antigua.
c) Tras una actualización del sistema operativo, algunas búsquedas por apellido no devuelven filas existentes.
d) Una auditoría del proveedor reclama el uso de una opción que nadie contrató a propósito.
e) Tras un parche, los binarios y el diccionario están en niveles distintos.
f) Las tablas crecen sin parar desde que hay una sesión olvidada con una transacción abierta.

**Ejercicio 5. Organización.** Analiza:

a) ¿Qué estándares comunes definirías para 40 servidores de ambos motores?
b) ¿Qué procedimientos deben ser específicos?
c) ¿Qué contendría una matriz de equivalencias útil para las guardias? Da seis filas.
d) ¿Qué campos incluiría el inventario único?
e) ¿Por qué la formación cruzada debe incluir los errores típicos de traslado?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Núcleo compacto más extensiones y herramientas externas, frente a producto integrado con opciones de pago. Uno exige elegir, integrar y mantener piezas; el otro, dominar la configuración, las licencias y la dependencia del proveedor. |
| T2 | Versionarlo, parchearlo y vigilarlo. P. ej.: `pg_cron`/Scheduler, pgBackRest/RMAN, Patroni/Data Guard con *broker*, pgAudit/auditoría unificada. |
| T3 | Binarios y reinicio frente a RU con OPatch, comprobación de conflictos, `datapatch` y revisión de inválidos. |
| T4 | PostgreSQL: versiones en la tabla, la limpieza se retiene (hinchazón). Oracle: versiones en el *undo*, la consulta falla (`ORA-01555`). |
| T5 | `pg_wal` lleno (archivado fallido, *slots*) y FRA llena o archivado detenido. |
| T6 | Reinicio circular de XID/MultiXact (SCN de 48 bits en Oracle); uso inadvertido de opciones con licencia. |
| T7 | Un proceso por conexión, con coste de memoria y contención; Oracle ofrece servidor compartido y DRCP y tolera mejor muchas conexiones, con límites `PROCESSES`/`SESSIONS`. |
| T8 | PostgreSQL: MVCC y mantenimiento, SO, integración de herramientas. Oracle: licencias, parcheo procedimental, herramientas integradas, Clusterware. |
| T9 | Común: nomenclatura, monitoreo, alertas, gestión de cambios, inventario. Específico: procedimientos por motor. |
| P1 | a) Hinchazón y congelamientos de emergencia: ajustar y vigilar autovacuum. b) Coste sin beneficio: solo por motivos medidos. c) Uso no licenciado: Statspack o muestreo propio. d) Son directorios, añaden complejidad: un volumen adecuado. e) Lo corrompe: `ALTER SYSTEM` o PFILE. f) Usuario y esquema son independientes: roles propietarios y funcionales, con esquemas propios. |
| P2 | a) Espacio libre en el archivo / HWM sin cambios. b) `pgstattuple_approx` / `DBMS_SPACE.SPACE_USAGE` o asesor. c) `pg_repack` / `SHRINK SPACE` o `MOVE ONLINE`. d) Se reconstruyen con la tabla / `CASCADE` o mantenidos con `ONLINE`. e) Al reescribir (archivos nuevos) / al reducir los archivos de datos. f) Particionado y eliminación de particiones. |
| P3 | a) PgBouncer, pgBackRest, Patroni, Prometheus/pgwatch, `pg_stat_statements` con historial, `pg_cron`, pgAudit / DRCP, RMAN, Data Guard, EM u otros, AWR o Statspack, Scheduler, auditoría unificada. b) Todas las externas. c) Diagnostics y Tuning, Partitioning, Advanced Security/Compression, Active Data Guard. d) Integración y conocimiento interno frente a coste y dependencia. e) Requisitos, RPO/RTO, competencias, presupuesto, aplicaciones certificadas. |
| P4 | a) PostgreSQL: *slot* sin consumidor; alertas y límite de retención. b) Oracle: *undo* insuficiente; dimensionar. c) PostgreSQL: intercalación de `glibc`; reindexar. d) Oracle: controlar packs y revisar el uso. e) Oracle: `datapatch` olvidado. f) PostgreSQL: horizonte retenido; tiempos máximos. |
| P5 | a) Nomenclatura, monitoreo y registros centralizados, alertas, cambios, copias verificadas. b) Parcheo, arranque, espacio, mantenimiento, recuperación. c) P. ej.: `pg_stat_activity`/`V$SESSION`, WAL/*redo*, `pg_wal`/FRA, registro/alert log, `VACUUM`/*undo*, `pg_hba`/listener. d) Versión, parche, soporte, licencias, criticidad, responsables, ventana. e) Son la causa habitual de incidentes al cambiar de motor bajo presión. |
