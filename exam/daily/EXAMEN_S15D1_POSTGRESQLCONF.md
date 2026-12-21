# Examen diario — Semana 15, Día 1: postgresql.conf

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 15, Día 1: *postgresql.conf*), `FUNDAMENTALS/S15D1_POSTGRESQL_CONF.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Sintaxis de `postgresql.conf` (repeticiones, líneas comentadas, comillas).
  - Tipos de parámetros y unidades (unidad base, valores sin unidad).
  - Directivas `include`, `include_if_exists`, `include_dir`.
  - Fuentes y precedencia (archivo, `postgresql.auto.conf`, línea de comandos, base, rol, cliente, `SET`, `SET LOCAL`, función); `RESET` y `reset_val`.
  - `ALTER SYSTEM`, `postgresql.auto.conf` y `allow_alter_system`.
  - Privilegios sobre parámetros (`GRANT SET`/`ALTER SYSTEM ON PARAMETER`); parámetros propios.
  - `pg_settings`, `pg_file_settings`, `pg_db_role_setting`, `postgres -C`; funcionamiento del sistema GUC.
  - Qué ocurre al editar y recargar; diagnóstico del origen de un valor.
  - Categorías; organización profesional de la configuración; parámetros por rol, base y función; errores frecuentes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Valores de memoria → Semana 15, Día 2; conexiones → Semana 15, Día 3; registros → Semana 15, Día 4; parámetros de WAL, planificador y autovacuum → Semana 15, Día 5.
  - Roles, privilegios generales y `pg_hba.conf` → Semana 16.
  - Monitoreo con vistas de estadísticas → Semana 22.
  - Patroni y gestión de configuración en alta disponibilidad → Semana 46.
  - Ansible y automatización → Semana 56.

---

## Sección teórica

1. Explica las reglas de sintaxis de `postgresql.conf`: repeticiones de un parámetro, líneas comentadas y uso de comillas.

2. ¿Por qué conviene escribir siempre la unidad? Explica qué significa `shared_buffers = 1000`, `statement_timeout = 1000` y `checkpoint_timeout = 1000`.

3. Compara `include`, `include_if_exists` e `include_dir`. ¿Qué determina la precedencia entre los archivos de un directorio incluido?

4. Ordena las fuentes de un parámetro de menor a mayor prioridad. ¿Qué limita a los niveles de base, rol y sesión?

5. ¿A qué valor devuelve `RESET` un parámetro de sesión? ¿Cuándo se aplican los valores fijados con `ALTER ROLE ... SET`?

6. Explica `ALTER SYSTEM`: dónde escribe, cuándo tiene efecto, ventajas frente a editar a mano y riesgo de confusión. ¿Para qué sirve `allow_alter_system`?

7. Explica los privilegios sobre parámetros de PostgreSQL 15 y para qué sirven. ¿Qué son los parámetros con un punto en el nombre?

8. Compara `pg_settings` y `pg_file_settings`. ¿Qué columnas de `pg_settings` son clave para el diagnóstico?

9. ¿Qué ocurre al recargar con un error de sintaxis, con un valor inválido, con un parámetro `postmaster` cambiado y con un parámetro comentado? ¿Y al reiniciar con un error de sintaxis?

---

## Sección práctica

**Ejercicio 1. Precedencia.** En un servidor:
- `postgresql.conf`: `work_mem = 16MB`
- `conf.d/20-memoria.conf`: `work_mem = 32MB`
- `postgresql.auto.conf`: `work_mem = 64MB`
- `ALTER DATABASE dw SET work_mem = '128MB'`
- `ALTER ROLE etl IN DATABASE dw SET work_mem = '512MB'`

a) ¿Qué valor tiene una sesión del rol `app` en la base `erp`? Justifica.
b) ¿Y una sesión de `analista` en `dw`?
c) ¿Y una sesión de `etl` en `dw`?
d) `etl` ejecuta `SET work_mem = '1GB'` y luego `RESET work_mem`. ¿Qué valor queda?
e) Un DBA cambia `postgresql.conf` a `work_mem = 24MB`, recarga y no ve el cambio en `erp`. ¿Por qué?
f) ¿Qué consultas usarías para demostrar el origen de cada valor?

**Ejercicio 2. Errores de configuración.** Indica la causa y la corrección:

a) Tras escribir `shared_buffers = 1000` y reiniciar, el rendimiento cae drásticamente.
b) `ALTER ROLE app SET shared_buffers = '4GB'` no tiene ningún efecto.
c) Un parámetro aparece en dos fragmentos de `conf.d` y nadie sabe cuál se aplica.
d) Se copió el `postgresql.conf` de un servidor de 256 GB a otro de 32 GB.
e) Tras editar el archivo y reiniciar, el servidor no arranca.
f) Se recarga tras cambiar `max_connections` y el valor no cambia.

**Ejercicio 3. Diagnóstico paso a paso.** Un desarrollador informa de que `statement_timeout` vale 15 minutos en su sesión, aunque `postgresql.conf` dice 0.

a) Describe los pasos del material para averiguar el origen.
b) Indica qué fuentes podrían explicarlo (`database`, `user`, `client`, `session`) y dónde comprobarías cada una.
c) ¿Qué comando de `psql` muestra los valores por base y rol?
d) ¿Cómo comprobarías el valor que tomaría un parámetro con el servidor detenido?

**Ejercicio 4. Organización profesional.** Diseña la configuración de una flota de 40 servidores.

a) Propón la estructura del archivo principal y de los fragmentos, y explica cómo se resuelve la precedencia.
b) ¿Qué política adoptarías sobre `ALTER SYSTEM` si la configuración la gestiona Ansible? Justifica.
c) ¿Qué debe incluir el registro de cambios y qué deben explicar los comentarios?
d) ¿Cómo delegarías en el equipo de soporte el cambio de `log_min_duration_statement` sin concederle superusuario?
e) ¿Por qué los valores por rol y base deben documentarse como parte de la configuración?

**Ejercicio 5. Parámetros por ámbito.** Indica el mecanismo más adecuado y justifícalo:

a) Limitar a 15 minutos las consultas del rol de informes.
b) Dar más memoria de trabajo a un proceso ETL solo durante una transacción.
c) Fijar el `search_path` de una función `SECURITY DEFINER`.
d) Registrar todas las sentencias de un usuario concreto bajo investigación.
e) Fijar el objetivo de estadísticas por defecto de una base analítica.
f) Guardar el identificador del inquilino de la aplicación durante la sesión.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Gana la última aparición (incluidas las inclusiones); un parámetro comentado vuelve al valor por defecto al recargar; comillas para valores con espacios o especiales; nombres sin distinguir mayúsculas. |
| T2 | El valor sin unidad usa la unidad base: shared_buffers = 1000 páginas de 8 kB ≈ 7,8 MB; statement_timeout = 1000 ms = 1 s; checkpoint_timeout = 1000 s. |
| T3 | include da error si no existe; include_if_exists no; include_dir incluye los .conf en orden alfabético, y el último gana. |
| T4 | default → entorno → postgresql.conf → auto.conf → línea de comandos → database → user → database user → client → SET → SET LOCAL → SET de la función. Solo si el contexto lo permite. |
| T5 | Al reset_val (valor de inicio de sesión), no al compilado. Al iniciar la sesión: afectan a las sesiones nuevas. |
| T6 | Escribe en auto.conf, que prevalece; requiere recarga o reinicio; valida los valores. Confusión si el mismo parámetro está en ambos archivos. allow_alter_system = off cuando la configuración la gestiona una herramienta (no es un control de seguridad). |
| T7 | `GRANT SET`/`ALTER SYSTEM ON PARAMETER`, registrados en pg_parameter_acl: delegar sin superusuario. Con punto: parámetros de extensiones o de aplicación (placeholder hasta cargar la extensión). |
| T8 | pg_settings: valor efectivo y metadatos; pg_file_settings: lo leído de los archivos, applied y error. Columnas clave: context, source, sourcefile/line, reset_val, boot_val, pending_restart. |
| T9 | Error de sintaxis: se ignora el archivo y se registra; valor inválido: conserva el anterior; postmaster: pending_restart; comentado: vuelve al defecto. Reinicio con error: no arranca. |
| P1 | a) 64MB (auto.conf prevalece sobre conf.d y conf). b) 128MB (base). c) 512MB (rol en la base). d) 512MB (reset_val). e) auto.conf tiene 64MB y prevalece. f) `pg_settings` (source, sourcefile), `pg_file_settings`, `pg_db_role_setting`/`\drds`. |
| P2 | a) 1000 páginas ≈ 7,8 MB: escribir la unidad. b) Contexto postmaster: va en el archivo con reinicio. c) Gana el último leído: revisar pg_file_settings. d) Memoria inadecuada: adaptarla al hardware. e) Error de sintaxis: validar con pg_file_settings / postgres -C antes. f) Requiere reinicio (pending_restart). |
| P3 | a) SHOW → pg_settings.source/sourcefile → pg_file_settings → pg_db_role_setting → sesión o cadena de conexión. b) database/user: pg_db_role_setting; client: options/PGOPTIONS de la aplicación; session: un SET de la aplicación. c) `\drds`. d) `postgres -C statement_timeout -D PGDATA`. |
| P4 | a) postgresql.conf mínimo con `include_dir 'conf.d'` al final y fragmentos numerados 10-base, 20-memoria…; precedencia alfabética. b) Desactivarlo con allow_alter_system = off para que no contradiga a Ansible. c) Fecha, motivo, valor anterior y efecto medido; el porqué de cada valor no por defecto. d) `GRANT SET ON PARAMETER log_min_duration_statement`. e) Forman parte del comportamiento efectivo y si no se documentan confunden. |
| P5 | a) ALTER ROLE informes SET statement_timeout. b) SET LOCAL work_mem. c) Cláusula SET de la función. d) ALTER ROLE … SET log_statement='all' (con privilegio). e) ALTER DATABASE dw SET default_statistics_target. f) Parámetro propio `app.tenant_id` con set_config/current_setting. |
