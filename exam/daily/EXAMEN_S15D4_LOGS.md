# Examen diario — Semana 15, Día 4: Logs

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 15, Día 4: *Logs*), `FUNDAMENTALS/S15D4_LOGS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y operación):**
  - Niveles de severidad y parámetros `log_min_messages`, `log_min_error_statement` y `client_min_messages`.
  - Destinos (`stderr`, `csvlog`, `jsonlog`, `syslog`) y recolector (`logging_collector`, directorio, nombre, rotación, `log_truncate_on_rotation`).
  - `log_line_prefix` y sus códigos.
  - Registro de sentencias (`log_min_duration_statement`, muestreo, `log_statement`, `log_duration`, parámetros, `log_error_verbosity`).
  - Registro de eventos operativos (checkpoints, conexiones, esperas de bloqueo, temporales, autovacuum, conflictos de recuperación, `log_hostname`, `log_timezone`).
  - El recolector (sin pérdida, rotación, `current_logfiles`); formato `jsonlog`; retención y centralización; análisis con pgBadger.
  - De un mensaje al archivo; coste del registro.
  - Seguridad y privacidad; registro frente a auditoría; configuración base recomendada.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Parámetros de checkpoints, autovacuum y estadísticas → Semana 15, Día 5.
  - Roles y contraseñas → Semana 16; auditoría con pgAudit → Semanas 21 y 65.
  - Monitoreo con vistas de estadísticas → Semana 22; mantenimiento y análisis de logs en producción → Semana 24.
  - Logs centralizados y observabilidad (Prometheus, Grafana) → Semana 60.
  - Automatización de rotación con scripts y timers → Semana 53.

---

## Sección teórica

1. Ordena los niveles de severidad y explica `ERROR`, `FATAL` y `PANIC`. ¿Qué particularidad tiene el nivel `LOG` en la escala del servidor frente a la del cliente?

2. Explica la función de `log_min_messages`, `log_min_error_statement` y `client_min_messages`.

3. Compara las configuraciones de destino: `stderr` sin recolector, `stderr` con recolector, `jsonlog`/`csvlog` y `syslog`. ¿Qué riesgo tiene `syslog`?

4. ¿Para qué sirve `log_truncate_on_rotation`? ¿Cómo permite una retención circular?

5. Explica `log_line_prefix`. ¿Qué información mínima debe incluir en producción y qué hace `%q`?

6. Compara `log_min_duration_statement`, `log_statement` y `log_duration`. ¿Por qué el primero es el más útil en producción?

7. Explica el muestreo de sentencias (`log_min_duration_sample`, `log_statement_sample_rate`, `log_transaction_sample_rate`). ¿Cuándo es preferible a registrar todo?

8. ¿Por qué el recolector no pierde mensajes y qué consecuencia tiene bajo una avalancha de registros?

9. ¿Por qué `log_statement = 'all'` no sirve como auditoría? ¿Qué herramienta corresponde?

---

## Sección práctica

**Ejercicio 1. Configuración base.** Propón y justifica la configuración de registros para un servidor OLTP de producción:

a) Destino, recolector, directorio y rotación.
b) `log_line_prefix`.
c) Umbral de sentencias lentas.
d) Eventos operativos que activarías y umbrales (checkpoints, conexiones, bloqueos, temporales, autovacuum).
e) Zona horaria de las marcas de tiempo y nivel de detalle de los errores.
f) ¿Por qué mantener `log_hostname` desactivado?

**Ejercicio 2. Diagnóstico con los registros.** Indica qué parámetro de registro te ayudaría y qué buscarías:

a) Un informe se ralentiza a veces.
b) Las consultas generan muchos archivos temporales.
c) Hay contención entre transacciones.
d) Autovacuum parece no llegar a tiempo en una tabla grande.
e) Una aplicación recibe errores de autenticación intermitentes.
f) Los checkpoints parecen causar picos de E/S.

**Ejercicio 3. Coste del registro.** Analiza:

a) Un DBA activa `log_min_duration_statement = 0` en un sistema con 8.000 sentencias por segundo. ¿Qué ocurre?
b) ¿Qué alternativas propone el material para analizar toda la carga?
c) ¿Qué coste tiene `log_connections` sin pools y con conexiones cortas?
d) ¿Qué coste tiene `auto_explain.log_analyze` sin muestreo?
e) ¿Cómo activarías temporalmente un registro detallado solo para un rol?

**Ejercicio 4. Seguridad y privacidad.** Analiza:

a) ¿Cómo pueden acabar contraseñas en los registros y cómo se evita?
b) ¿Cómo pueden acabar datos personales en los registros? Da dos ejemplos y su mitigación.
c) ¿Qué permisos deben tener los archivos de registro?
d) ¿Por qué los registros deben clasificarse como datos sensibles?
e) ¿Qué alertas configurarías en una plataforma centralizada?

**Ejercicio 5. Retención y análisis.** Analiza:

a) Diseña la retención local de 7 días con un archivo por día de la semana.
b) ¿Cómo enviarías los registros a un sistema centralizado y qué formato facilita el análisis?
c) ¿Por qué colocar `log_directory` en un volumen propio?
d) ¿Qué ofrece pgBadger y qué requisito tiene el formato `stderr`?
e) ¿En qué se complementan pgBadger y `pg_stat_statements`?
f) ¿Cómo localizarías el archivo de registro actual?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | DEBUG5–1 < INFO < NOTICE < WARNING < LOG < ERROR < FATAL < PANIC. ERROR aborta la sentencia, FATAL termina la sesión y PANIC reinicia todos los procesos. LOG está por encima de ERROR para el registro del servidor y por debajo de NOTICE para el cliente. |
| T2 | Nivel mínimo que va al registro (warning); nivel desde el que se registra también la sentencia (error); nivel enviado al cliente (notice). |
| T3 | Sin recolector: journald. Con recolector: archivos propios, rotación y sin pérdidas. json/csv: estructurado. syslog: puede perder mensajes bajo carga y truncar líneas largas. |
| T4 | Sobrescribe cuando el nombre se repite: con `log_filename` por día de la semana (`%a`) se conservan 7 días cíclicos. |
| T5 | Prefijo de cada línea en stderr: tiempo, pid, usuario, base, aplicación, cliente. `%q` corta el prefijo en procesos que no son de sesión. |
| T6 | duration_statement: sentencias que superan el umbral, con texto y duración; statement: por tipo al iniciar, sin duración; duration: todas sin texto. El primero registra solo lo lento con contexto. |
| T7 | Una muestra por encima de un umbral menor o de una fracción de las transacciones; es preferible en cargas altas para analizar sin coste. |
| T8 | Si no da abasto, los procesos esperan: el registro puede ralentizar la base. |
| T9 | No muestra con claridad el acceso a través de funciones o vistas, genera volumen y mezcla datos. pgAudit (clasificación de sesión u objeto). |
| P1 | a) logging_collector on, jsonlog (o stderr+csvlog), volumen propio, 1 día / 1 GB. b) `'%m [%p] %q%u@%d app=%a client=%h '`. c) 500 ms–2 s. d) checkpoints on, connections/disconnections on, lock_waits on, temp_files 10–64 MB, autovacuum 1s. e) UTC; error_verbosity default. f) Resolución DNS inversa por conexión. |
| P2 | a) log_min_duration_statement (texto y duración). b) log_temp_files. c) log_lock_waits. d) log_autovacuum_min_duration. e) log_connections (fallos de autenticación). f) log_checkpoints (causa, búferes, duración). |
| P3 | a) Volumen enorme, E/S y contención en el recolector que ralentiza las sesiones. b) Muestreo o registro por rol o base durante un tiempo limitado; pg_stat_statements. c) Volumen alto. d) Sobrecarga en todas las sentencias. e) ALTER ROLE x SET log_min_duration_statement / log_statement durante un tiempo y revertirlo. |
| P4 | a) Sentencias ALTER ROLE … PASSWORD registradas: `\password` (verificador cifrado), evitar log_statement ddl/all. b) Valores en sentencias o parámetros y DETAIL de violaciones de clave: `log_parameter_max_length`, acceso restringido. c) 0600 y permisos del directorio. d) Normativa de protección de datos. e) PANIC, FATAL de autenticación repetidos. |
| P5 | a) `log_filename = 'postgresql-%a.log'`, rotation_age 1d, truncate_on_rotation on. b) Agentes (Fluent Bit, Vector, Filebeat, Promtail) con jsonlog. c) Que un exceso de registros no llene los datos. d) Informes de lentas, errores, conexiones, checkpoints, autovacuum, bloqueos y temporales; prefijo adecuado. e) pgBadger: lo registrado (con detalle); pgss: estadísticas agregadas de todas. f) `pg_current_logfile()` / `current_logfiles`. |
