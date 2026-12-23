# Examen diario — Semana 21, Día 3: Privilegios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 21, Día 3: *Privilegios*), `FUNDAMENTALS/S21D3_PRIVILEGIOS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño, revisión y diagnóstico):**
  - Privilegios de sistema (sesión, objetos propios, `ANY`, administración, diccionario) y riesgos de escalada.
  - Privilegios de objeto (`READ` frente a `SELECT`, por columna); privilegios de esquema (23ai).
  - `WITH ADMIN OPTION` frente a `WITH GRANT OPTION` y su revocación (cascada).
  - `PUBLIC`; acceso al diccionario (`SELECT ANY DICTIONARY`, `SELECT_CATALOG_ROLE`).
  - Privilegios y PL/SQL (definidor, invocador, `INHERIT PRIVILEGES`, inyección).
  - Directorios y ACL de red; vistas de privilegios.
  - Análisis de privilegios (`DBMS_PRIVILEGE_CAPTURE`); controles complementarios (mención).
  - Comprobación de privilegios (`ORA-00942`/`ORA-01031`); revocación y dependencias.
  - Mínimo privilegio; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Perfiles → Semana 21, Día 4; auditoría → Día 5.
  - VPD, Label Security, Data Redaction, Database Vault y RAS en detalle → Semanas 65 y 72.
  - Data Pump y tablas externas → Semana 64.
  - LogMiner → Semana 67.

---

## Sección teórica

1. Clasifica los privilegios de sistema con ejemplos. ¿Por qué los privilegios `ANY` son peligrosos? Da dos ejemplos de escalada.

2. Explica la diferencia entre `READ` y `SELECT` y por qué `READ` es preferible para cuentas de solo lectura. ¿Qué privilegios pueden concederse por columna?

3. ¿Qué aportan los privilegios de esquema de 23ai frente a los `ANY` y a las concesiones objeto a objeto?

4. Compara `WITH ADMIN OPTION` y `WITH GRANT OPTION`: a qué se aplican, qué permiten y cómo se comportan al revocar.

5. ¿Por qué hay que revisar lo concedido a `PUBLIC`? ¿Qué tipo de paquetes recomiendan revocar las guías de seguridad?

6. Compara `SELECT ANY TABLE`, `SELECT ANY DICTIONARY` y `SELECT_CATALOG_ROLE` en cuanto al acceso al diccionario.

7. Explica los derechos del definidor e invocador y `INHERIT PRIVILEGES`. ¿Por qué el SQL dinámico en código del definidor es un riesgo?

8. ¿Cómo se controla el acceso a los directorios del servidor y a la red desde PL/SQL? ¿Por qué `CREATE ANY DIRECTORY` es peligroso?

9. ¿Por qué Oracle suele devolver `ORA-00942` en lugar de `ORA-01031`? ¿Qué ocurre con los objetos dependientes al revocar un privilegio?

---

## Sección práctica

**Ejercicio 1. Revisión de una cuenta de aplicación.** `APP_USER` tiene: `SELECT ANY TABLE`, `EXECUTE ANY PROCEDURE`, `UNLIMITED TABLESPACE`, el rol `DBA` y `SELECT` con `GRANT OPTION` sobre varias tablas de `APP_OWNER`.

a) Identifica los riesgos de cada privilegio.
b) Propón el conjunto de privilegios mínimo con una API PL/SQL.
c) ¿Cómo comprobarías antes de revocar qué privilegios se usan realmente?
d) ¿Qué ocurre con las concesiones que `APP_USER` hizo a otros si revocas el `SELECT` con `GRANT OPTION`?
e) ¿Usarías `READ` o `SELECT` para la cuenta de informes? Justifica.

**Ejercicio 2. Análisis de privilegios.** Describe la captura de privilegios en una base de producción.

a) ¿Qué tipo de captura elegirías para analizar solo la aplicación?
b) ¿Cuánto tiempo la mantendrías activa y por qué?
c) ¿Qué vistas consultarías al terminar?
d) ¿Qué rol se necesita y qué licencia?
e) ¿Qué precauciones tomarías antes de revocar?

**Ejercicio 3. Diagnóstico.** Indica la causa y la solución:

a) Un usuario recibe `ORA-00942` al consultar una tabla que sí existe.
b) Tras revocar un privilegio, una vista de otro esquema queda inválida.
c) No se puede revocar `REFERENCES` sobre una tabla.
d) Un administrador concedió `CREATE USER` con `ADMIN OPTION` a A, A lo concedió a B, y se revocó a A; B sigue teniéndolo.
e) Una llamada a `UTL_HTTP` falla con un error de ACL.
f) Un procedimiento del invocador no puede ejecutarse con los privilegios del llamante tras actualizar a 12c.

**Ejercicio 4. Mínimo privilegio.** Diseña los privilegios de:

a) Una cuenta de monitoreo que debe leer las vistas del diccionario.
b) Una cuenta de informes de solo lectura sobre todos los objetos actuales y futuros de un esquema en 23ai.
c) Un proceso que escribe archivos en un directorio del servidor.
d) Un servicio que debe llamar solo a una API externa concreta.
e) ¿Por qué conviene conceder a roles y no a usuarios?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Granularidad de los privilegios de sistema.
b) Privilegios sobre todos los objetos de un esquema y sobre objetos futuros.
c) Privilegio para crear objetos en un esquema.
d) Revocación en cascada.
e) Análisis del uso de privilegios.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sesión, objetos propios, ANY, administración, diccionario, espacio, otros. ANY actúa sobre todos los esquemas: CREATE ANY PROCEDURE + EXECUTE ANY PROCEDURE, ALTER USER, GRANT ANY PRIVILEGE, BECOME USER… permiten llegar a DBA/SYS. |
| T2 | READ consulta sin FOR UPDATE ni LOCK TABLE (no bloquea filas). INSERT, UPDATE y REFERENCES por columna (SELECT con vistas). |
| T3 | Todos los objetos actuales y futuros de un esquema concreto, sin el alcance global de ANY ni la gestión objeto a objeto. |
| T4 | ADMIN: privilegios de sistema y roles, sin cascada. GRANT: objeto (solo a usuarios), en cascada. |
| T5 | Lo tiene cualquier usuario; paquetes de red (UTL_HTTP, UTL_TCP, UTL_SMTP) y de archivos (UTL_FILE). |
| T6 | ANY TABLE no llega a SYS; ANY DICTIONARY lee el diccionario salvo tablas sensibles (USER$, LINK$…); CATALOG_ROLE solo vistas. |
| T7 | DEFINER: privilegios directos del propietario (quien ejecuta hace lo que hace el código); CURRENT_USER: los del invocador; INHERIT PRIVILEGES: el propietario necesita permiso para usar los privilegios del invocador. La inyección corre con los privilegios del propietario. |
| T8 | Objetos directorio con READ/WRITE; ACL de red por usuario, host y puerto. CREATE ANY DIRECTORY permite mapear cualquier ruta del servidor. |
| T9 | Para no revelar la existencia del objeto. Los dependientes quedan inválidos y fallan al recompilar. |
| P1 | a) Lectura de todo; ejecución de todo (escalada); espacio ilimitado; DBA total; difusión del acceso. b) CREATE SESSION + EXECUTE sobre paquetes de la API (rol APP_EXEC), sin ANY ni DBA. c) DBMS_PRIVILEGE_CAPTURE. d) Se revocan en cascada. e) READ: no puede bloquear filas. |
| P2 | a) G_CONTEXT (módulo/usuario) o G_DATABASE. b) Periodo representativo incluido el cierre de mes. c) DBA_USED/UNUSED_PRIVS (SYSPRIVS, OBJPRIVS). d) CAPTURE_ADMIN; incluido en EE (confirmar). e) Probar en otro entorno y revocar gradualmente. |
| P3 | a) Sin privilegio (oculta la existencia) o nombre sin esquema. b) Dependía del privilegio: volver a concederlo o rediseñar. c) Hay FK: CASCADE CONSTRAINTS. d) ADMIN OPTION no revoca en cascada. e) Falta ACE en DBMS_NETWORK_ACL_ADMIN. f) Falta INHERIT PRIVILEGES. |
| P4 | a) SELECT_CATALOG_ROLE (o SELECT ANY DICTIONARY). b) GRANT READ ANY TABLE ON SCHEMA (23ai). c) READ/WRITE sobre el directorio concreto. d) ACE para ese host y puerto. e) Mantenimiento más simple. |
| P5 | a) Muy granulares frente a atributos de rol. b) Privilegios de esquema/ANY frente a ON ALL TABLES IN SCHEMA y ALTER DEFAULT PRIVILEGES. c) Solo el propietario (o CREATE ANY) frente a CREATE ON SCHEMA. d) ADMIN sin cascada y GRANT en cascada frente a CASCADE explícito. e) DBMS_PRIVILEGE_CAPTURE frente a no nativo. |
