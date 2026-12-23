# Examen diario — Semana 21, Día 2: Roles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 21, Día 2: *Roles*), `FUNDAMENTALS/S21D2_ROLES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño y administración):**
  - Qué contiene un rol y qué no puede contener.
  - Roles predefinidos (`CONNECT`, `RESOURCE`, `DBA`, `SELECT_CATALOG_ROLE`, Data Pump, `AUDIT_ADMIN`/`AUDIT_VIEWER`, `PDB_DBA`, `DB_DEVELOPER_ROLE`, `PUBLIC`).
  - Roles por defecto y activación (`DEFAULT ROLE`, `SET ROLE`, `SESSION_ROLES`).
  - Roles protegidos (contraseña, aplicación seguro, externos, globales).
  - Roles y PL/SQL (derechos del definidor e invocador, vistas, CBAC).
  - Roles comunes y locales en una CDB; vistas de roles; `ADMIN OPTION`.
  - Cálculo de los privilegios de una sesión; funcionamiento del rol de aplicación seguro.
  - Diseño de roles; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Privilegios de sistema y de objeto en detalle y análisis de privilegios → Semana 21, Día 3.
  - Perfiles → Semana 21, Día 4; auditoría unificada → Día 5.
  - Data Pump → Semana 64.
  - Seguridad avanzada (Database Vault, RAS, VPD) → Semanas 65 y 72.

---

## Sección teórica

1. ¿Qué puede contener un rol y qué no? ¿Por qué no se conceden privilegios de objeto con `GRANT OPTION` a un rol?

2. Describe `CONNECT`, `RESOURCE` y `DBA`. ¿Qué cambió en `RESOURCE` en 12c y por qué no deben usarse estos roles para aplicaciones?

3. ¿Por qué son delicados los roles `DATAPUMP_EXP_FULL_DATABASE`/`IMP` y lo concedido a `PUBLIC`?

4. Explica los roles por defecto, `ALTER USER ... DEFAULT ROLE` y `SET ROLE`. ¿Para qué sirve un rol no predeterminado?

5. Compara los roles protegidos por contraseña, de aplicación seguros, externos y globales. ¿Por qué el rol de aplicación seguro es más robusto que el protegido por contraseña?

6. ¿Por qué los roles no se tienen en cuenta en un procedimiento con derechos del definidor? ¿Qué cambia con `AUTHID CURRENT_USER`?

7. ¿Qué requisito tiene el propietario de una vista sobre tablas de otro esquema?

8. Explica el control de acceso basado en código (CBAC).

9. Distingue roles comunes y locales y las concesiones con `CONTAINER = ALL` y `CURRENT`.

---

## Sección práctica

**Ejercicio 1. Diseño.** Diseña los roles de la aplicación ERP cuyo propietario es `APP_OWNER`.

a) Propón los roles funcionales y su jerarquía.
b) ¿Cómo darías acceso a la aplicación mediante una API PL/SQL en lugar de sobre las tablas?
c) ¿Qué roles asignarías al equipo de monitoreo en lugar de `DBA`?
d) ¿Cómo harías que un rol de mantenimiento solo esté activo cuando el usuario lo habilita?
e) ¿Cómo limitarías los privilegios de la aplicación a conexiones desde sus servidores y con su módulo?
f) ¿Qué revisarías en `PUBLIC`?

**Ejercicio 2. Diagnóstico.** Indica la causa y la solución:

a) Un procedimiento de `APP_OWNER` falla al compilar con `ORA-00942`, aunque `APP_OWNER` consulta la tabla sin problemas en SQL\*Plus.
b) Un usuario recibió un rol nuevo pero su sesión abierta no tiene los privilegios.
c) Se revocó un privilegio a un rol y las sesiones lo pierden de inmediato. ¿Es correcto?
d) Un usuario no puede crear una vista sobre una tabla de otro esquema aunque tiene `SELECT` a través de un rol.
e) Un rol protegido por contraseña está configurado como rol por defecto y no funciona.
f) Un usuario con `ADMIN OPTION` eliminó un rol crítico.

**Ejercicio 3. CBAC y roles de aplicación.** Analiza:

a) Un paquete con derechos del invocador necesita leer una tabla sensible que los usuarios no deben consultar directamente. ¿Cómo lo resolverías con CBAC?
b) Describe el funcionamiento del rol de aplicación seguro del material: qué comprueba y quién lo habilita.
c) ¿Qué limitación tienen las condiciones basadas en la dirección IP o el módulo y cómo se refuerzan?
d) ¿Cómo verías los roles concedidos a unidades PL/SQL?

**Ejercicio 4. Vistas y sesiones.** Analiza:

a) ¿Qué vista muestra qué roles tiene cada usuario y si son por defecto?
b) ¿Cómo verías los roles y privilegios efectivos de tu sesión?
c) ¿Cómo verías los privilegios de sistema y de objeto contenidos en un rol?
d) ¿Cómo distinguirías los roles mantenidos por Oracle?
e) Describe el cálculo de los privilegios de una sesión desde el inicio hasta la entrada en un procedimiento del definidor.

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Relación entre usuarios y roles.
b) Activación de roles.
c) Roles protegidos.
d) Comportamiento de los roles en código con derechos del definidor.
e) Roles predefinidos y ámbito.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Privilegios de sistema, de objeto y otros roles; no cuotas, privilegios administrativos ni GRANT OPTION (que solo se da a usuarios). |
| T2 | CONNECT: CREATE SESSION; RESOURCE: CREATE TABLE/PROCEDURE…; DBA: casi todo con ADMIN OPTION. Desde 12c RESOURCE no da UNLIMITED TABLESPACE. Contenido amplio y cambiante entre versiones. |
| T3 | Permiten leer y escribir cualquier dato; lo de PUBLIC lo tiene cualquiera. |
| T4 | Se habilitan al conectar (todos por defecto); DEFAULT ROLE los ajusta; SET ROLE habilita/deshabilita en la sesión. Privilegios que solo se usan cuando se activan explícitamente. |
| T5 | Contraseña (acaba en el código), aplicación (solo el paquete lo habilita tras comprobar condiciones), SO, directorio/AD. El seguro no depende de un secreto distribuido. |
| T6 | En DEFINER los roles están deshabilitados: solo cuentan los privilegios directos del propietario. CURRENT_USER usa los del invocador con sus roles. |
| T7 | Privilegios directos (no vía rol) sobre las tablas y WITH GRANT OPTION para concederla. |
| T8 | Roles concedidos a unidades PL/SQL que el código obtiene al ejecutarse, sin dárselos a los usuarios. |
| T9 | Común: en la raíz con C##, en todas las PDB; local: en una PDB. ALL: en todos los contenedores; CURRENT: solo en el actual. |
| P1 | a) APP_RO, APP_RW (incluye RO), APP_EXEC, APP_ADMIN. b) EXECUTE sobre paquetes del propietario sin privilegios sobre tablas. c) SELECT_CATALOG_ROLE y privilegios concretos. d) Rol no por defecto que se habilita con SET ROLE. e) Rol de aplicación seguro (IDENTIFIED USING). f) Privilegios peligrosos concedidos a PUBLIC. |
| P2 | a) Privilegio vía rol en un procedimiento DEFINER: GRANT directo. b) Los roles nuevos no se habilitan en sesiones existentes: SET ROLE o reconectar. c) Sí, se aplica de inmediato a los habilitados. d) Necesita privilegio directo. e) Los roles con contraseña no pueden ser por defecto. f) ADMIN OPTION permite eliminarlo: reservarlo a seguridad. |
| P3 | a) GRANT del rol con el privilegio al paquete (CBAC). b) Paquete AUTHID CURRENT_USER que comprueba IP y módulo y llama a DBMS_SESSION.SET_ROLE. c) Pueden falsificarse: reforzar con red, TLS y otras capas. d) DBA_CODE_ROLE_PRIVS. |
| P4 | a) DBA_ROLE_PRIVS (DEFAULT_ROLE). b) SESSION_ROLES, SESSION_PRIVS. c) ROLE_SYS_PRIVS/DBA_SYS_PRIVS, ROLE_TAB_PRIVS/DBA_TAB_PRIVS, ROLE_ROLE_PRIVS. d) DBA_ROLES.ORACLE_MAINTAINED. e) Directos → roles por defecto (recursivos, sin protegidos) → PUBLIC → SET ROLE → en DEFINER, el propietario sin roles más CBAC. |
| P5 | a) Distintos frente a todo rol. b) Por defecto/SET ROLE frente a INHERIT/SET ROLE. c) Varios tipos frente a ninguno. d) No se aplican (salvo CBAC) frente a todos los del propietario con herencia. e) DBA/CONNECT/RESOURCE… por base o PDB frente a pg_* por clúster. |
