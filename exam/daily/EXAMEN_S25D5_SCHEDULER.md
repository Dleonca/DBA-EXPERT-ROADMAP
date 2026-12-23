# Examen diario — Semana 25, Día 5: Scheduler

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 25, Día 5: *Scheduler*), `FUNDAMENTALS/S25D5_SCHEDULER_MANTENIMIENTO.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de operación del mantenimiento programado):**
  - Clientes de las tareas automáticas (estadísticas, asesor de segmentos, asesor de SQL) y sus licencias.
  - Administración con `DBMS_AUTO_TASK_ADMIN` y vistas `DBA_AUTOTASK_*`.
  - Personalización de las ventanas de mantenimiento (hora, duración, plan de recursos).
  - Tareas automáticas en una CDB (`AUTOTASK_MAX_ACTIVE_PDBS`, ventanas escalonadas).
  - Trabajos de mantenimiento del DBA y su organización (esquema, clase, programas, cadenas, credenciales).
  - Notificaciones, eventos y alertas por ausencia.
  - Desarrollo de una noche de mantenimiento; desactivación de clientes sin licencia.
  - Buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Objetos, calendarios y atributos básicos del Scheduler (ya evaluados en la Semana 23, Día 5) se dan por conocidos.
  - Procedimientos operativos comparados → Semana 26.
  - Resource Manager en profundidad → Semana 34; SQL Tuning Advisor → Semana 37.
  - Validación de copias con RMAN en práctica → Semanas 42 y 43.
  - Automatización externa → Semana 53.

---

## Sección teórica

1. ¿Cuáles son los tres clientes de las tareas automáticas, qué hace cada uno y cuál requiere licencia adicional?

2. ¿Qué papel tiene el plan `DEFAULT_MAINTENANCE_PLAN` y qué protege?

3. ¿Qué ocurre con los trabajos automáticos que siguen en curso al cerrarse la ventana y con los objetos pendientes?

4. Describe la forma segura de cambiar la hora y la duración de una ventana.

5. ¿Qué diferencia hay entre `DBMS_AUTO_TASK_ADMIN.DISABLE` con y sin argumentos? ¿Qué riesgo tiene la segunda forma?

6. ¿Cómo se comportan las tareas automáticas en una CDB y qué problema resuelve `AUTOTASK_MAX_ACTIVE_PDBS`?

7. ¿Por qué los trabajos del DBA deben estar en un esquema propio y no en `SYS`?

8. ¿Por qué hay que desactivar el cliente `sql tuning advisor` en una base sin licencia, aunque nadie consulte sus resultados?

9. ¿Por qué una notificación por fallo no basta? ¿Qué otra alerta necesita cada trabajo crítico?

---

## Sección práctica

**Ejercicio 1. Ajustar las ventanas.** La base tiene un proceso nocturno de 22:00 a 00:30, copias a las 05:30 y carga de usuarios desde las 07:00. Los sábados hay ventas todo el día.

a) Propón hora de inicio y duración para los días laborables.
b) ¿Qué harías con las ventanas del fin de semana?
c) Describe la secuencia de operaciones para aplicar el cambio.
d) ¿Cómo comprobarías que quedó bien y que la noche siguiente funcionó?
e) ¿Qué revisarías si se cambia la zona horaria del servidor?

**Ejercicio 2. Diagnóstico.** Indica la causa probable y la acción:

a) `DBA_AUTOTASK_JOB_HISTORY` muestra el trabajo de estadísticas como `STOPPED` todas las noches.
b) `DBA_AUTOTASK_CLIENT` muestra los tres clientes como `DISABLED` en una base heredada.
c) En una CDB con 45 PDB, la CPU se satura a las 22:00 cada noche.
d) `DBA_FEATURE_USAGE_STATISTICS` registra uso del SQL Tuning Advisor en una base sin Tuning Pack.
e) Los usuarios del sábado se quejan de lentitud desde las 06:00.
f) La purga de papelera se ejecutó en un clon de producción y borró objetos que se iban a recuperar.

**Ejercicio 3. Diseñar los trabajos del DBA.** Para una base de producción sin Diagnostics Pack:

a) Propón seis trabajos con su frecuencia.
b) ¿Cómo los organizarías (esquema, clase, programas)?
c) ¿Cuáles serían trabajos externos y qué necesitan?
d) ¿Cómo implementarías la purga de auditoría sin perder registros no archivados?
e) ¿Qué trabajo usarías para tener historial de sesiones activas y qué precaución exige?

**Ejercicio 4. Cadena y notificaciones.** Diseña una secuencia semanal: validar las copias, comprobar la salud de la base y enviar un resumen; si la validación falla, alertar de inmediato.

a) ¿Por qué una cadena y no tres trabajos a horas distintas?
b) Describe los pasos y las reglas.
c) ¿Cómo configurarías las notificaciones por correo y qué requieren?
d) ¿Cómo detectarías que la cadena lleva tres semanas sin ejecutarse?
e) ¿Cómo evitarías que consuma recursos de la carga normal?

**Ejercicio 5. Análisis y comparación.** Analiza:

a) Describe la cronología de una noche de mantenimiento, desde la apertura de la ventana hasta el informe de la mañana.
b) ¿Qué revisarías cada semana sobre las tareas automáticas?
c) ¿Qué documentarías del calendario de trabajos?
d) Compara Oracle y PostgreSQL en tareas automáticas, ventanas con recursos, trabajos del DBA, notificaciones y varias bases.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Estadísticas del optimizador; asesor de segmentos; asesor de ajuste de SQL. El último: Tuning Pack (y Diagnostics Pack). |
| T2 | Limita la CPU de las tareas (`ORA$AUTOTASK`) frente a la carga de los usuarios. |
| T3 | Se detienen (`STOPPED`); los objetos pendientes quedan para la siguiente ventana; se restaura el plan anterior. |
| T4 | `DISABLE` → `SET_ATTRIBUTE` (`repeat_interval`, `duration`) → `ENABLE`. |
| T5 | Un cliente (global o por ventana) frente a todas las tareas automáticas: la base queda sin estadísticas automáticas. |
| T6 | Se ejecutan en la raíz y en cada PDB abierta con sus ventanas; limita cuántas PDB las ejecutan a la vez. |
| T7 | Mínimo privilegio, trazabilidad y separación de los objetos de Oracle. |
| T8 | Usa AWR y el asesor de forma automática y queda registrado como uso de opciones con licencia. |
| T9 | Un trabajo deshabilitado o que no se lanza no falla: alerta por ausencia de ejecución correcta en su periodo. |
| P1 | a) P. ej., 01:00–05:00 (tras el proceso y antes de las copias). b) Sábado: mover o acortar fuera de las ventas; domingo según uso. c) Deshabilitar, cambiar `repeat_interval` y `duration`, habilitar. d) `DBA_SCHEDULER_WINDOWS`/`DBA_AUTOTASK_SCHEDULE`; `WINDOW_LOG` y `DBA_AUTOTASK_JOB_HISTORY`. e) La zona del calendario de las ventanas. |
| P2 | a) La ventana es corta: ampliarla, `CONCURRENT` o revisar objetos lentos. b) Se desactivaron todas: habilitar las que correspondan (estadísticas y segmentos). c) Todas las PDB a la vez: limitar y escalonar ventanas. d) Cliente activo: desactivarlo y `CONTROL_MANAGEMENT_PACK_ACCESS = NONE`. e) `SATURDAY_WINDOW` (06:00, 20 horas): ajustarla. f) `JOB_QUEUE_PROCESSES = 0` al abrir clones. |
| P3 | a) P. ej.: auditoría, papelera, historial de espacio, salud, gestión de particiones, rotación de registros, validación de copias. b) Esquema propio con mínimos privilegios, clase de baja prioridad, programas reutilizables, idempotentes y registrados. c) Rotación de registros, `adrci`, RMAN: credenciales y `CREATE EXTERNAL JOB`. d) Archivar → `SET_LAST_ARCHIVE_TIMESTAMP` → purgar solo lo archivado. e) Muestreo de `V$SESSION` cada 10–15 s: ligero y con purga de su tabla. |
| P4 | a) Garantiza el orden y decide según el resultado. b) Validar → si falla, alertar; si es correcta, salud → resumen. c) `ADD_JOB_EMAIL_NOTIFICATION` con `email_server`/`email_sender`. d) Alerta por ausencia de `SUCCEEDED` en el periodo. e) Clase con grupo de consumidores de baja prioridad o en la ventana. |
| P5 | a) Abre la ventana y activa el plan → trabajos automáticos → trabajos del DBA → cierre, detención y restauración del plan → comprobación e informe. b) `DBA_AUTOTASK_JOB_HISTORY`: detenidos, fallidos y duración. c) Trabajos, ventanas, dependencias, responsables y coincidencia con copias y cargas. d) Clientes en ventanas frente a autovacuum continuo; sí frente a no; integrado frente a `pg_cron`/`cron`/`systemd`; correo y eventos frente a externas; por PDB con límites frente a por base. |
