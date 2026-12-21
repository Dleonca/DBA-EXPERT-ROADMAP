# Examen diario — Semana 16, Día 1: Roles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 16, Día 1: *Roles*), `FUNDAMENTALS/S16D1_ROLES.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de diseño y administración):**
  - El rol como entidad única (usuario, grupo, propietario); ámbito de clúster.
  - Atributos de rol (`LOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `REPLICATION`, `BYPASSRLS`, `INHERIT`, `CONNECTION LIMIT`, `VALID UNTIL`).
  - Pertenencia con opciones `INHERIT`, `SET` y `ADMIN` (16+); herencia transitiva.
  - `SET ROLE`, `session_user` y `current_user`.
  - Roles predefinidos (`pg_read_all_data`, `pg_monitor`, `pg_signal_backend`, `pg_maintain`, `pg_database_owner`, roles de archivos del servidor...).
  - Alcance de `CREATEROLE` desde la 16; pseudorrol `PUBLIC` y privilegios por defecto; propiedad de objetos.
  - Catálogos (`pg_roles`, `pg_authid`, `pg_auth_members`); comprobación de privilegios; `SECURITY DEFINER`.
  - Herencia paso a paso; eliminación de un rol con objetos (`REASSIGN OWNED`, `DROP OWNED`).
  - Patrón de roles recomendado; minimizar `SUPERUSER`; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Gestión del ciclo de vida de usuarios y contraseñas → Semana 16, Día 2.
  - `GRANT`/`REVOKE` sobre objetos y privilegios por defecto → Semana 16, Día 3.
  - `pg_hba.conf` → Semana 16, Día 4; TLS y certificados → Semana 16, Día 5.
  - Usuarios, roles y perfiles de Oracle → Semana 21.
  - Monitoreo de sesiones → Semana 22; replicación → Semana 44.
  - Seguridad por filas (RLS), auditoría avanzada y endurecimiento → Semanas 65 y 72.

---

## Sección teórica

1. ¿Por qué en PostgreSQL usuario y grupo son el mismo tipo de objeto? ¿Qué diferencia `CREATE USER` de `CREATE ROLE`? ¿Cuál es el ámbito de un rol?

2. Explica los atributos `SUPERUSER`, `CREATEROLE`, `REPLICATION` y `BYPASSRLS`. ¿Qué caduca exactamente con `VALID UNTIL`?

3. Explica las opciones `INHERIT`, `SET` y `ADMIN` de una pertenencia desde PostgreSQL 16. ¿Qué cambió respecto a versiones anteriores?

4. Distingue `session_user` y `current_user`. ¿Qué los modifica? ¿A quién pertenece una tabla creada tras `SET ROLE`?

5. Explica el patrón del rol propietario sin `LOGIN` asumido con `SET ROLE`. ¿Qué ventajas tiene?

6. Enumera cinco roles predefinidos y la capacidad que otorgan. ¿Por qué `pg_read_server_files`, `pg_write_server_files` y `pg_execute_server_program` son casi equivalentes a superusuario?

7. Compara el alcance de `CREATEROLE` hasta la versión 15 y desde la 16.

8. ¿Qué representa `PUBLIC` y qué privilegios tiene por defecto? ¿Qué cambió en el esquema `public` en la versión 15?

9. Describe el algoritmo de comprobación de privilegios. ¿Qué funciones permiten comprobarlos sin intentar la operación?

---

## Sección práctica

**Ejercicio 1. Herencia.** Se tienen estas pertenencias: `ana` es miembro de `ventas_rw` con `INHERIT`; `ventas_rw` es miembro de `ventas_ro` con `INHERIT`; `ventas_ro` tiene `SELECT` en todas las tablas de `ventas`; `ventas_rw` tiene `INSERT` y `UPDATE`; `ana` es miembro de `ventas_owner` con `SET TRUE, INHERIT FALSE`; `ventas_owner` es propietario de las tablas.

Indica si `ana` puede realizar cada acción y por qué:

a) `SELECT * FROM ventas.pedido`.
b) `DELETE FROM ventas.pedido WHERE id = 1`.
c) `ALTER TABLE ventas.pedido ADD COLUMN x int`.
d) `SET ROLE ventas_owner; ALTER TABLE ventas.pedido ADD COLUMN x int`.
e) Tras el paso d), ¿qué devuelven `session_user` y `current_user`?
f) Si `ana` crea una tabla después de `SET ROLE ventas_owner`, ¿a quién pertenece?

**Ejercicio 2. Diseño de roles.** Diseña los roles de una aplicación ERP con: el esquema de la aplicación, una aplicación web que lee y escribe, una aplicación de informes de solo lectura, dos desarrolladores que despliegan cambios, un analista, el equipo de DBA, una herramienta de monitoreo y un usuario de replicación.

a) Enumera los roles por capa con sus atributos.
b) Indica las pertenencias y sus opciones.
c) ¿Qué ocurre en este diseño cuando un analista deja la empresa o llega uno nuevo?
d) ¿Por qué nadie debe iniciar sesión como el propietario?
e) ¿Qué roles predefinidos asignarías al equipo DBA y a la herramienta de monitoreo?

**Ejercicio 3. Minimizar SUPERUSER.** Indica la alternativa a `SUPERUSER` para cada necesidad:

a) Una herramienta que lee todas las vistas `pg_stat_*`.
b) Un operador que debe cancelar consultas bloqueantes de otros usuarios.
c) Ejecutar `VACUUM` y `REINDEX` en todas las tablas.
d) Un equipo de soporte que da de alta usuarios.
e) Permitir cambiar `log_min_duration_statement`.
f) Una réplica física.

¿Qué operaciones siguen necesitando superusuario y cómo protegerías esa cuenta?

**Ejercicio 4. Baja de un rol.** El rol `jlopez` deja la organización; posee objetos en las bases `erp` e `informes` y tiene privilegios concedidos.

a) Describe el procedimiento completo.
b) ¿Por qué `DROP OWNED BY` va después de `REASSIGN OWNED BY`?
c) ¿Por qué hay que repetirlo en cada base?
d) ¿Qué ocurre si se intenta `DROP ROLE jlopez` sin estos pasos?
e) ¿Qué catálogo registra estas dependencias?

**Ejercicio 5. Comparación y seguridad.** Analiza:

a) Compara roles y esquemas en PostgreSQL y en Oracle.
b) Compara los privilegios de sistema de Oracle con los atributos y roles predefinidos de PostgreSQL.
c) ¿Cómo usarías una función `SECURITY DEFINER` para conceder una capacidad controlada y qué precaución exige?
d) ¿Qué endurecimiento aplicarías a los privilegios por defecto de `PUBLIC`?
e) ¿Por qué `CREATEROLE` hasta la 15 era un riesgo y cómo afecta a un clúster que se actualiza a la 16?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Ambos son roles: usuario = rol con LOGIN; grupo = rol del que otros son miembros. CREATE USER implica LOGIN. Global del clúster (los privilegios son por base). |
| T2 | SUPERUSER omite todas las comprobaciones; CREATEROLE crea y gestiona roles con ADMIN; REPLICATION permite conexiones de replicación y ranuras; BYPASSRLS omite RLS. Caduca la contraseña, no el rol. |
| T3 | INHERIT: privilegios automáticos; SET: asumir el rol con SET ROLE; ADMIN: gestionar la pertenencia. Antes la herencia era un atributo del miembro y SET era implícito. |
| T4 | session_user: autenticado (SET SESSION AUTHORIZATION); current_user: el que se comprueba (SET ROLE, DEFINER). Pertenece al rol asumido. |
| T5 | Los objetos pertenecen a un rol NOLOGIN que se asume temporalmente para desplegar: nadie inicia sesión como propietario, queda registrado y se evitan cambios accidentales. |
| T6 | pg_read_all_data, pg_write_all_data, pg_monitor, pg_signal_backend, pg_maintain, pg_checkpoint, pg_database_owner… Acceden a archivos o ejecutan programas como el usuario postgres del SO. |
| T7 | Hasta la 15: gestionaba cualquier rol no superusuario y podía concederse pertenencias (casi superusuario). Desde la 16: solo los roles sobre los que tiene ADMIN (que recibe al crearlos). |
| T8 | Todos los roles presentes y futuros: CONNECT/TEMPORARY en bases, EXECUTE en funciones, USAGE en lenguajes y tipos. En la 15 se quitó CREATE en public, que pertenece a pg_database_owner. |
| T9 | current_user → superusuario → propietario (o miembro con herencia) → concedido a él, a roles con INHERIT o a PUBLIC → si no, denegado. `has_*_privilege`, `pg_has_role`. |
| P1 | a) Sí (hereda de ventas_ro vía ventas_rw). b) No, salvo que se haya concedido DELETE. c) No: la propiedad no se hereda sin INHERIT. d) Sí: asume el rol propietario. e) ana / ventas_owner. f) A ventas_owner. |
| P2 | a) erp_owner NOLOGIN; erp_ro/erp_rw/erp_exec NOLOGIN; app_web y app_informes LOGIN; desarrolladores y analista LOGIN; grupo dba; monitoreo, replicador. b) app_web→erp_rw; app_informes y analista→erp_ro; desarrolladores→erp_owner con SET sin INHERIT; dba→roles predefinidos. c) Solo cambian pertenencias. d) Trabajo diario con todos los privilegios y sin trazabilidad. e) DBA: pg_monitor, pg_signal_backend, pg_maintain, CREATEROLE; monitoreo: pg_monitor. |
| P3 | a) pg_monitor / pg_read_all_stats. b) pg_signal_backend. c) pg_maintain o MAINTAIN. d) CREATEROLE (16+). e) GRANT SET ON PARAMETER. f) Atributo REPLICATION. Siguen necesitándolo las extensiones no confiables, cargar bibliotecas y algunos parámetros: cuenta protegida y de uso excepcional. |
| P4 | a) En cada base: REASSIGN OWNED BY jlopez TO nuevo; DROP OWNED BY jlopez; después DROP ROLE. b) DROP OWNED elimina los objetos que aún posea. c) Las dependencias son por base. d) Falla indicando las dependencias. e) pg_shdepend. |
| P5 | a) PG: rol y esquema independientes, global; Oracle: usuario = esquema, por base o CDB. b) Oracle: cientos de privilegios de sistema; PG: atributos y roles predefinidos. c) Función propiedad de un rol con el privilegio, con `SET search_path` fijo y EXECUTE solo a quien corresponda. d) REVOKE CONNECT en las bases y EXECUTE en las funciones sensibles. e) Casi superusuario: revisar quién lo tiene; tras la 16 su alcance se limita a los roles con ADMIN. |
