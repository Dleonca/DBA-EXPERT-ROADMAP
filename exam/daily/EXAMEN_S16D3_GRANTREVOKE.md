# Examen diario — Semana 16, Día 3: GRANT y REVOKE

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 16, Día 3: *GRANT y REVOKE*), `FUNDAMENTALS/S16D3_GRANT_REVOKE.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Privilegios por tipo de objeto y sus abreviaturas en las ACL.
  - Lo que hace falta para acceder a una tabla (`CONNECT`, `USAGE`, `SELECT`, secuencias, RLS).
  - Propiedad y privilegios implícitos; privilegios por defecto de `PUBLIC`.
  - `GRANT`/`REVOKE` (`ON ALL ... IN SCHEMA`, `WITH GRANT OPTION`, concedente, `CASCADE`/`RESTRICT`, columnas).
  - `ALTER DEFAULT PRIVILEGES` y la cláusula `FOR ROLE`.
  - Vistas y seguridad (`security_invoker`, `security_barrier`); introducción a la seguridad por filas.
  - ACL (formato, ACL nula, `aclexplode`, `acldefault`) y vistas para consultar privilegios.
  - Comprobación de un privilegio; por qué un `REVOKE` "no funciona"; dependencias en las bajas.
  - Endurecimiento de los privilegios por defecto; patrones de privilegios; columna frente a vista frente a RLS; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `pg_hba.conf` → Semana 16, Día 4; TLS → Semana 16, Día 5.
  - Privilegios de Oracle → Semana 21.
  - Diseño avanzado de RLS, enmascaramiento y auditoría → Semanas 65 y 72.
  - Extensiones y JSON → Semana 69.
  - No se pide escribir políticas RLS completas.

---

## Sección teórica

1. Explica los privilegios `SELECT`, `UPDATE`, `REFERENCES`, `MAINTAIN`, `CREATE`, `USAGE` y `EXECUTE` y a qué objetos se aplican. ¿Por qué hace falta `UPDATE` para `SELECT ... FOR UPDATE`?

2. ¿Qué privilegios hacen falta para leer una tabla y para insertar en una tabla con columna `serial`? ¿Por qué olvidar `USAGE` en el esquema es la causa más habitual de errores?

3. Explica los privilegios implícitos del propietario. ¿Qué operaciones no pueden concederse con `GRANT`?

4. ¿Qué privilegios tiene `PUBLIC` por defecto sobre bases, funciones, lenguajes, tipos y tablas? ¿Por qué es relevante el caso de las funciones?

5. Explica `WITH GRANT OPTION`, el concedente y la diferencia entre `REVOKE ... CASCADE` y `RESTRICT`.

6. Explica `ALTER DEFAULT PRIVILEGES` y la cláusula `FOR ROLE`. ¿Qué ocurre si los objetos los crea un rol distinto del indicado?

7. Compara las vistas por defecto, con `security_invoker` y con `security_barrier`.

8. Explica el formato de una ACL (`erp_rw=arwd/erp_owner`, `soporte=r*/erp_owner`, `=r/erp_owner`). ¿Qué significa una ACL nula?

9. ¿Qué es la seguridad por filas? Explica `USING`, `WITH CHECK`, las políticas permisivas y restrictivas y el comportamiento con RLS activada sin políticas.

---

## Sección práctica

**Ejercicio 1. Diagnóstico de permisos.** Indica la causa probable y la corrección:

a) Tras `GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO erp_ro`, el usuario recibe `permission denied for schema ventas`.
b) Un usuario de `erp_rw` inserta en una tabla con columna `serial` y recibe `permission denied for sequence`.
c) Una tabla creada la semana pasada no es accesible para `erp_ro`, aunque el resto sí.
d) `REVOKE EXECUTE ON FUNCTION cerrar_mes() FROM ana` y `ana` sigue ejecutándola.
e) Se revocó `SELECT` a `ana` sobre `cliente`, pero sigue leyendo la tabla.
f) Un analista con privilegios de columna recibe un error al ejecutar `SELECT * FROM cliente`.

**Ejercicio 2. Privilegios por defecto.** El propietario de la aplicación es `erp_owner`; los desarrolladores despliegan cambios.

a) Escribe (en lenguaje natural o con la sintaxis) los privilegios por defecto para que `erp_ro` lea, `erp_rw` escriba y use secuencias, y las funciones nuevas no sean ejecutables por `PUBLIC`.
b) Un desarrollador crea una tabla sin `SET ROLE erp_owner`. ¿Qué pasa con los privilegios por defecto y la propiedad?
c) ¿Cómo garantizarías que todo objeto nuevo reciba los privilegios correctos?
d) ¿Cómo consultarías los privilegios por defecto definidos?
e) ¿Qué diferencia hay entre `GRANT ... ON ALL TABLES IN SCHEMA` y `ALTER DEFAULT PRIVILEGES`?

**Ejercicio 3. Endurecimiento.** Para una base nueva `erp` en un clúster compartido:

a) Enumera las acciones de endurecimiento sobre `PUBLIC`.
b) ¿Qué harías con el esquema `public` en una base creada en la versión 13?
c) ¿Cómo protegerías una función `SECURITY DEFINER` que cierra el mes?
d) Define los privilegios de los roles `erp_ro`, `erp_rw` y `erp_exec`.
e) ¿Qué rol predefinido usarías para un auditor que debe leer todos los datos?

**Ejercicio 4. Ocultar información.** Elige el mecanismo y justifícalo:

a) Ocultar las columnas `salario` y `documento` a soporte.
b) Que cada inquilino de un SaaS solo vea sus filas.
c) Mostrar los números de tarjeta parcialmente enmascarados.
d) Permitir aprobar pedidos solo mediante una operación controlada.
e) Una vista que filtra por región, consultada por usuarios que pueden crear funciones.
f) Una vista que debe respetar las políticas RLS del usuario que la consulta.

**Ejercicio 5. Inventario y comparación.** Analiza:

a) ¿Qué comandos de `psql` y vistas usarías para inventariar los privilegios de tablas, esquemas, funciones y valores por defecto?
b) ¿Por qué las vistas de `information_schema` no sirven para un inventario completo?
c) ¿Cómo confirmarías el privilegio efectivo de un rol, incluida la herencia?
d) ¿Por qué `DROP ROLE` falla si el rol concedió privilegios a otros?
e) Compara PostgreSQL y Oracle en: acceso a objetos de un esquema, privilegios para objetos futuros, funciones ejecutables por todos y seguridad por filas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | SELECT leer (y currval); UPDATE modificar (y nextval/setval); REFERENCES crear FK; MAINTAIN VACUUM/ANALYZE/REINDEX… (17+); CREATE en base, esquema o tablespace; USAGE en esquemas, secuencias y tipos; EXECUTE en funciones. FOR UPDATE bloquea filas para modificarlas. |
| T2 | CONNECT + USAGE en el esquema + SELECT; con serial, además INSERT y USAGE en la secuencia (IDENTITY no lo requiere). Se conceden las tablas y se olvida el esquema. |
| T3 | Tiene todos los privilegios sin concesión; ALTER, DROP, COMMENT y cambiar el propietario son exclusivos del propietario o sus miembros. |
| T4 | CONNECT/TEMPORARY, EXECUTE, USAGE, USAGE; tablas ninguno. Cualquiera puede ejecutar funciones nuevas (incluidas DEFINER). |
| T5 | Permite reconceder; cada concesión registra quién la hizo; CASCADE revoca también las dependientes; RESTRICT (por defecto) falla si existen. |
| T6 | Privilegios para los objetos futuros que cree el rol indicado (por defecto, quien ejecuta). Si los crea otro rol, no se aplican. |
| T7 | Por defecto se accede con el propietario de la vista; invoker con el usuario (y su RLS); barrier impide que funciones con efectos secundarios se evalúen antes que el filtro (fugas). |
| T8 | destinatario=privilegios/concedente; * = GRANT OPTION; vacío = PUBLIC. Nula = valores por defecto (propietario + PUBLIC según el tipo). |
| T9 | Políticas por tabla que filtran filas por rol: USING (filas existentes), WITH CHECK (filas nuevas); permisivas OR, restrictivas AND; sin políticas nadie ve filas (salvo propietario sin FORCE y BYPASSRLS). |
| P1 | a) Falta USAGE en el esquema. b) USAGE en la secuencia (o usar IDENTITY). c) Faltan privilegios por defecto (o la creó otro rol). d) Llega por PUBLIC: revocar a PUBLIC. e) Por pertenencia, por otro concedente o por ser propietario/superusuario: has_table_privilege. f) SELECT * exige todas las columnas: vista. |
| P2 | a) `ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA … GRANT SELECT ON TABLES TO erp_ro`; INSERT/UPDATE/DELETE y USAGE ON SEQUENCES a erp_rw; REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC. b) Pertenece al desarrollador y no recibe los privilegios. c) Desplegar con SET ROLE erp_owner + defaults FOR ROLE erp_owner. d) `\ddp` / pg_default_acl. e) ON ALL afecta a los existentes; DEFAULT a los futuros. |
| P3 | a) REVOKE CONNECT y TEMPORARY FROM PUBLIC y GRANT CONNECT a los roles de la aplicación; defaults sin EXECUTE. b) REVOKE CREATE (o ALL) ON SCHEMA public FROM PUBLIC. c) REVOKE EXECUTE FROM PUBLIC, GRANT solo al rol que corresponde y search_path fijo. d) ro: CONNECT, USAGE, SELECT; rw: ro + DML + USAGE en secuencias; exec: EXECUTE en la API. e) pg_read_all_data. |
| P4 | a) Privilegios de columna o vista. b) RLS por tenant_id con current_setting. c) Vista con expresiones o extensión de enmascaramiento. d) Función SECURITY DEFINER. e) Vista con security_barrier (o RLS). f) security_invoker = true. |
| P5 | a) `\dp`/`\z`, `\dn+`, `\df+`, `\l+`, `\ddp`; catálogos con aclexplode. b) Solo muestran lo relacionado con el usuario actual y sus roles. c) has_*_privilege. d) Sus concesiones son dependencias en pg_shdepend: DROP OWNED. e) PG: USAGE + objeto, ALTER DEFAULT PRIVILEGES, EXECUTE para PUBLIC, RLS; Oracle: privilegio en el objeto, privilegios de esquema (23ai), no por defecto, VPD/OLS/RAS. |
