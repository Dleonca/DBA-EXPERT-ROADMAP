# Examen diario — Semana 27, Día 5: Backend processes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 27, Día 5: *Backend processes*), `FUNDAMENTALS/S27D5_BACKEND_PROCESSES.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y operación):**
  - El *postmaster*: responsabilidades y diseño defensivo.
  - Gestión de caídas y secuencia de recuperación.
  - Ciclo de vida de un proceso servidor; protocolo simple y extendido; cancelación.
  - Procesos auxiliares; trabajadores en segundo plano y paralelos, con sus límites.
  - PGPROC y ProcArray (visión funcional).
  - Señales y su efecto; título del proceso; herramientas de observación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Instantáneas y visibilidad → Semana 28.
  - WAL, *checkpoints* y recuperación en detalle → Semana 29; autovacuum interno → Semana 30.
  - Procesos de Oracle en profundidad → Semana 31.
  - Consultas paralelas desde el punto de vista del plan → Semana 36.
  - Replicación (`walsender`, `walreceiver`, *slots*) → Semanas 44 y 45; Patroni → Semana 46.
  - Los procesos de replicación se piden solo por su función.

---

## Sección teórica

1. ¿Cuáles son las responsabilidades del *postmaster* y por qué evita acceder a las estructuras compartidas?

2. ¿Por qué la muerte anormal de un solo proceso servidor reinicia todas las sesiones?

3. Describe el ciclo de vida de un proceso servidor desde la conexión hasta su salida. ¿Quién ejecuta la autenticación?

4. Compara el protocolo simple y el extendido en seguridad, reutilización y número de mensajes.

5. ¿Cómo viaja una petición de cancelación del cliente y qué implicación de red tiene?

6. Explica la función de `checkpointer`, `background writer`, `walwriter`, `archiver` y `startup`.

7. ¿Cómo se relacionan `max_worker_processes`, `max_parallel_workers` y `max_parallel_workers_per_gather`? ¿Cuál exige reinicio?

8. ¿Qué contiene la entrada PGPROC de un proceso y para qué sirve el conjunto ProcArray?

9. Compara las señales `SIGHUP`, `SIGINT`, `SIGTERM`, `SIGQUIT` y `SIGKILL` sobre un proceso servidor.

---

## Sección práctica

**Ejercicio 1. Leer la lista de procesos.** Interpreta esta salida de `ps`:

```text
postgres: 17/main: checkpointer
postgres: 17/main: app_user erp 10.0.2.40(51234) idle
postgres: 17/main: informes erp 10.0.2.55(33210) idle in transaction
postgres: 17/main: app_user erp 10.0.2.41(40112) SELECT
postgres: 17/main: autovacuum worker erp
postgres: 17/main: walsender replicador 10.0.3.11(41002) streaming 4A/1B2C3D40
```

a) Clasifica cada proceso (cliente, auxiliar, trabajador o replicación).
b) ¿Cuál merece atención y por qué?
c) ¿Qué significa `17/main` y de qué parámetro procede?
d) ¿Cómo relacionarías uno de ellos con el consumo de CPU de `top` y con su consulta completa?
e) ¿Qué proceso falta que existiría en una réplica?

**Ejercicio 2. Reconstruir una caída.** El registro muestra, desordenado:

1. `database system is ready to accept connections`
2. `server process (PID 48211) was terminated by signal 9: Killed`
3. `redo starts at 4A/10000028`
4. `terminating any other active server processes`
5. `all server processes terminated; reinitializing`
6. `database system was interrupted; last known up at …`

a) Ordena los mensajes y explica cada paso.
b) ¿Qué mensaje reciben las demás sesiones?
c) ¿Cuáles son las dos causas más probables de la señal 9 y cómo las distinguirías?
d) ¿De qué depende la duración del punto 3?
e) ¿Se han perdido transacciones confirmadas? ¿Y las que estaban en curso?
f) ¿Qué ocurrirá en los segundos posteriores al último mensaje y cómo lo mitigarías?

**Ejercicio 3. Terminar procesos.** Indica la acción correcta y razona:

a) Una consulta de informes lleva dos horas y hay que detenerla sin cerrar la sesión.
b) Una sesión `idle in transaction` bloquea a otras veinte.
c) Un administrador propone `kill -9` porque "la sesión no responde".
d) Alguien mató con `kill -9` el *postmaster* y ahora el servidor no arranca.
e) Se cambió `log_min_duration_statement` en la configuración y debe aplicarse sin cortar sesiones.

**Ejercicio 4. Trabajadores.** Un servidor con 32 CPU mantiene `max_worker_processes = 8`, `max_parallel_workers = 8` y `max_parallel_workers_per_gather = 4`. También usa `pg_cron` y replicación lógica.

a) `EXPLAIN ANALYZE` muestra `Workers Planned: 4` y `Workers Launched: 1`. Explica la causa.
b) ¿Cuántas consultas con cuatro trabajadores pueden ejecutarse a la vez, como máximo, si no hubiera otros trabajadores?
c) Propón valores nuevos y justifícalos.
d) ¿Qué cambio exige reinicio y por qué?
e) ¿Qué riesgo de memoria tiene aumentar el paralelismo?

**Ejercicio 5. Razonar sobre el modelo.** Valora cada afirmación (correcta, incorrecta o depende) y argumenta:

a) "Con Patroni conviene valorar `restart_after_crash = off`."
b) "Abrir y cerrar una conexión por petición web no tiene coste, porque cada proceso es ligero."
c) "Las sentencias preparadas con nombre funcionan igual con cualquier modo de *pool*."
d) "La cancelación desde el cliente viaja por la misma conexión que ejecuta la consulta."
e) "En PostgreSQL y en Oracle, matar el proceso de un usuario tiene las mismas consecuencias."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Arranque, memoria compartida, escucha, creación y supervisión de procesos, señales. Al no tocar estructuras que pueden corromperse, sobrevive a la caída de un hijo y puede reiniciar el sistema. |
| T2 | Pudo morir con bloqueos ligeros tomados o a mitad de una modificación: la memoria compartida puede ser incoherente y se prefiere reinicializarla y recuperar. |
| T3 | Conexión → `fork` → paquete de inicio y TLS → autenticación (el propio hijo) → inicialización → bucle de mensajes → limpieza y salida. |
| T4 | Valores en el texto y análisis en cada ejecución, frente a parámetros separados, reutilización del análisis y quizá del plan, con más mensajes. |
| T5 | Una conexión nueva con PID y clave secreta: el cliente necesita llegar al servidor por la red. |
| T6 | Escribe todas las páginas sucias y ejecuta `fsync`; limpia por delante del reloj; escribe el WAL periódicamente; archiva segmentos; recupera tras una caída o aplica WAL en réplicas. |
| T7 | Total de trabajadores ⊇ paralelos ⊇ por nodo. El primero exige reinicio porque dimensiona memoria compartida. |
| T8 | PID, base, rol, XID y `xmin`, espera, bloqueos *fast-path*. Con ProcArray se construyen instantáneas y el horizonte de limpieza. |
| T9 | Recargar; cancelar la sentencia; terminar ordenadamente; salida inmediata sin limpieza; muerte no capturable, tratada como caída. |
| P1 | a) Auxiliar; cliente; cliente; cliente; trabajador (auxiliar); replicación. b) `idle in transaction`: retiene bloqueos y el horizonte. c) `cluster_name`. d) El PID en `top`/`ps` y `pg_stat_activity`. e) `walreceiver` (y `startup` aplicando WAL). |
| P2 | a) 2, 4, 5, 6, 3, 1. b) `terminating connection because of crash of another server process`. c) *OOM killer* (`dmesg`) o `kill -9` manual (historial, auditoría del SO). d) WAL desde el último *checkpoint*. e) Las confirmadas no (salvo `synchronous_commit = off`); las que estaban en curso, sí. f) Reconexión masiva: *pool* y reintentos con espera progresiva. |
| P3 | a) `pg_cancel_backend`. b) `pg_terminate_backend`: cancelar no actúa, porque no hay sentencia en curso. c) Rechazarlo: reiniciaría todas las sesiones. d) Hay hijos huérfanos usando la memoria: terminarlos de forma ordenada antes de arrancar; no borrar `postmaster.pid` a ciegas. e) `pg_reload_conf()`. |
| P4 | a) No había trabajadores libres: el límite total se comparte con extensiones y replicación. b) Dos (8/4). c) P. ej., 24–32 en total, 16 paralelos y 4 por nodo, dejando margen a los demás. d) `max_worker_processes`: dimensiona la memoria compartida. e) `work_mem` se multiplica por nodo y proceso. |
| P5 | a) Correcta: el gestor decide si conmutar o reiniciar. b) Incorrecta: `fork`, autenticación y cachés frías; usar *pool*. c) Incorrecta: en modo transacción el estado vive en la sesión del servidor (depende del soporte del *pool*). d) Incorrecta: conexión nueva. e) Incorrecta: reinicio general frente a limpieza por PMON. |
