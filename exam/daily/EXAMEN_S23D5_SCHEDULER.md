# Examen diario — Semana 23, Día 5: Scheduler

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 23, Día 5: *Scheduler*), `FUNDAMENTALS/S23D5_SCHEDULER.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño, operación y diagnóstico):**
  - Arquitectura (CJQ0, esclavos Jnnn, `JOB_QUEUE_PROCESSES`, agentes).
  - Objetos (trabajo, programa, calendario, clase, ventana, cadena, credencial, observador de archivos) y tipos de trabajo.
  - Sintaxis de calendario y zona horaria; atributos de un trabajo; privilegios.
  - Vistas, historial y su purga.
  - Ventanas y Resource Manager; tareas automáticas de mantenimiento (introducción).
  - Comportamiento en RAC, Data Guard, CDB y clones; `DBMS_JOB`.
  - Ciclo de ejecución; detener y deshabilitar trabajos.
  - Buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Ajuste de ventanas y tareas automáticas de mantenimiento → Semana 25.
  - Resource Manager en profundidad → Semana 34.
  - *Scripts* de RMAN → Semana 42; Data Guard → Semana 47; RAC y servicios → Semana 49.
  - Automatización externa (Bash, cron, *timers*) → Semana 53.

---

## Sección teórica

1. Describe la función del coordinador CJQ0, los esclavos Jnnn y `JOB_QUEUE_PROCESSES`. ¿Qué efecto tiene ponerlo a `0`?

2. Distingue trabajo, programa, calendario y clase de trabajo. ¿Qué ventaja tiene separar programa y calendario del trabajo?

3. ¿Qué es una ventana y qué ocurre con el plan de recursos al abrirse y al cerrarse?

4. ¿Qué es una cadena y en qué se diferencia de varios trabajos programados a horas consecutivas?

5. Compara los tipos `PLSQL_BLOCK`, `STORED_PROCEDURE`, `EXECUTABLE` y `CHAIN`. ¿Qué exige un trabajo del sistema operativo?

6. Explica `AUTO_DROP`, `MAX_FAILURES`, `MAX_RUN_DURATION`, `RAISE_EVENTS` y `STORE_OUTPUT`.

7. ¿Por qué importa la zona horaria en `START_DATE`? ¿Cómo se comprueba una expresión de calendario antes de usarla?

8. ¿Por qué `CREATE ANY JOB` y `CREATE EXTERNAL JOB` son privilegios peligrosos?

9. ¿Qué diferencia transaccional hay entre `DBMS_JOB.SUBMIT` y `DBMS_SCHEDULER.CREATE_JOB`, y qué recomendación hay sobre `DBMS_JOB`?

---

## Sección práctica

**Ejercicio 1. Calendarios.** Escribe la expresión de calendario para:

a) Todos los días a las 03:15.
b) Cada 10 minutos.
c) De lunes a viernes a las 07:00.
d) El último día de cada mes a las 22:30.
e) El primer domingo de cada mes a las 04:00.
f) ¿Con qué procedimiento verificarías las próximas fechas?

**Ejercicio 2. Diseño.** Cada noche se debe: cargar un archivo, validar los datos, y solo si la validación es correcta, refrescar los resúmenes; si falla, avisar.

a) ¿Qué objetos del Scheduler usarías y por qué?
b) ¿Cómo lanzarías el proceso a la llegada del archivo en lugar de a una hora fija?
c) ¿Cómo limitarías los recursos que consume frente a la carga OLTP?
d) ¿Cómo detectarías que tarda más de lo normal?
e) ¿Cómo gestionarías las credenciales si un paso ejecuta un *script* del sistema operativo?
f) ¿Qué harías en el código para identificarlo en `V$SESSION`?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) Un trabajo recién creado no se ejecuta nunca y su estado es `DISABLED`.
b) Un trabajo de una sola ejecución ha desaparecido tras ejecutarse.
c) Un trabajo está en estado `BROKEN`.
d) Ningún trabajo de la instancia se ejecuta desde el mantenimiento del domingo.
e) Un trabajo previsto cada 15 minutos se ejecutó una sola vez entre las 02:00 y las 03:00.
f) El historial de hace dos meses no aparece en `DBA_SCHEDULER_JOB_RUN_DETAILS`.

**Ejercicio 4. Entornos.** Analiza:

a) Se clona producción a un entorno de pruebas y los usuarios reciben correos reales. ¿Qué faltó?
b) En Data Guard, ¿qué atributo decide dónde se ejecuta un trabajo y qué ocurre en una *standby* física?
c) En RAC, ¿cómo harías que los trabajos de carga se ejecuten solo en ciertas instancias?
d) ¿Cómo se gestionan los trabajos y `JOB_QUEUE_PROCESSES` en una CDB?
e) Un trabajo en curso debe detenerse y no volver a lanzarse. ¿Qué operaciones usarías?

**Ejercicio 5. Monitoreo y comparación.** Analiza:

a) ¿Qué vistas usarías para ver trabajos en ejecución, historial de fallos y ventanas?
b) ¿Cómo detectarías trabajos que han dejado de ejecutarse sin generar errores?
c) ¿Cómo cambiarías la retención del historial?
d) Compara el Scheduler de Oracle con las opciones de PostgreSQL en integración, trabajos del SO, cadenas, eventos, ventanas y recursos, y mantenimiento automático.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | CJQ0 revisa qué trabajos tocan y asigna esclavos Jnnn, que los ejecutan; el parámetro limita los simultáneos. `0`: no se lanzan nuevos (los que están en curso terminan). |
| T2 | Qué y cuándo; qué ejecutar, reutilizable; cuándo, reutilizable; agrupación con grupo de consumidores, servicio, registro y retención. Reutilización y cambios en un solo lugar. |
| T3 | Intervalo recurrente que activa un plan de Resource Manager; al cerrarse se restaura el anterior y se detienen los trabajos con `STOP_ON_WINDOW_CLOSE`. |
| T4 | Pasos con reglas según el resultado de los anteriores; las horas consecutivas no garantizan que el paso previo haya terminado ni que fuera correcto. |
| T5 | Bloque anónimo; procedimiento con argumentos; ejecutable del SO; cadena. Credencial y privilegio `CREATE EXTERNAL JOB`. |
| T6 | Se elimina tras la última ejecución (`TRUE` por defecto); se deshabilita tras N fallos; genera un evento al superar la duración; emite eventos; guarda la salida en el historial. |
| T7 | Determina el comportamiento en los cambios de horario. `EVALUATE_CALENDAR_STRING`. |
| T8 | Ejecuta código como el propietario de cualquier esquema (escalada); ejecuta programas en el sistema operativo. |
| T9 | `SUBMIT` es transaccional (solo existe si se confirma); `CREATE_JOB` hace `COMMIT` implícito. `DBMS_JOB` está desaconsejado: migrar. |
| P1 | a) `FREQ=DAILY; BYHOUR=3; BYMINUTE=15; BYSECOND=0`. b) `FREQ=MINUTELY; INTERVAL=10`. c) `FREQ=WEEKLY; BYDAY=MON,TUE,WED,THU,FRI; BYHOUR=7; BYMINUTE=0`. d) `FREQ=MONTHLY; BYMONTHDAY=-1; BYHOUR=22; BYMINUTE=30`. e) `FREQ=MONTHLY; BYDAY=1SUN; BYHOUR=4; BYMINUTE=0`. f) `DBMS_SCHEDULER.EVALUATE_CALENDAR_STRING`. |
| P2 | a) Programas y una cadena con reglas condicionales, con un paso de aviso. b) Observador de archivos (*file watcher*). c) Clase de trabajo con su grupo de consumidores (y ventana). d) `MAX_RUN_DURATION` con `RAISE_EVENTS`. e) `DBMS_CREDENTIAL`, nunca en el código. f) `DBMS_APPLICATION_INFO.SET_MODULE`. |
| P3 | a) Se crea deshabilitado salvo `enabled => TRUE`: habilitarlo. b) `AUTO_DROP`: ponerlo a `FALSE` si debe conservarse. c) Superó `MAX_FAILURES`: revisar el error en el historial, corregir y habilitar. d) `JOB_QUEUE_PROCESSES = 0` olvidado: restaurarlo. e) La ejecución anterior seguía en curso y no se acumulan: revisar la duración. f) `LOG_HISTORY` (30 días) y purga automática. |
| P4 | a) `JOB_QUEUE_PROCESSES = 0` antes de abrir el clon y revisar los trabajos. b) `DATABASE_ROLE`; la *standby* física no ejecuta trabajos que escriban. c) Clase asociada a un servicio (o `INSTANCE_ID`). d) Cada PDB tiene los suyos; el parámetro se fija en la raíz y puede limitarse por PDB. e) `STOP_JOB` (con `force` si hace falta) y `DISABLE`. |
| P5 | a) `DBA_SCHEDULER_RUNNING_JOBS`, `DBA_SCHEDULER_JOB_RUN_DETAILS`, `DBA_SCHEDULER_WINDOWS`/`WINDOW_LOG`. b) Comparar `LAST_START_DATE`/última ejecución correcta con la periodicidad; revisar deshabilitados y rotos. c) Atributo global `LOG_HISTORY` o por clase. d) Nativo frente a extensiones; con credenciales frente a `cron`/`systemd`; cadenas frente a pg_timetable u orquestadores; eventos frente a no; ventanas con Resource Manager frente a no; tareas en ventanas frente a autovacuum. |
