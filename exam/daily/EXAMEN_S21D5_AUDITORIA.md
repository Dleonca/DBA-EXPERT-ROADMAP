# Examen diario — Semana 21, Día 5: Auditoría

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 21, Día 5: *Auditoría*), `FUNDAMENTALS/S21D5_AUDITORIA.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño, operación y protección):**
  - Auditoría unificada frente a tradicional; modo mixto y puro.
  - Políticas unificadas (`PRIVILEGES`, `ACTIONS`, `ROLES`, `COMPONENT`, `WHEN ... EVALUATE`, `ONLY TOPLEVEL`) y su activación (`BY`, `EXCEPT`, `WITH GRANTED ROLES`, `WHENEVER`).
  - Políticas predefinidas (`ORA_SECURECONFIG`, `ORA_LOGON_FAILURES`...).
  - Auditoría obligatoria y de usuarios administrativos; auditoría de grano fino (`DBMS_FGA`).
  - Información registrada en `UNIFIED_AUDIT_TRAIL`.
  - Almacenamiento (`AUD$UNIFIED`, desbordamiento, *syslog*, CDB); ciclo de vida con `DBMS_AUDIT_MGMT`; protección del registro.
  - Evaluación de una sentencia auditada; impacto en el rendimiento.
  - Estrategia de auditoría; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Monitoreo con vistas de catálogo y diccionario → Semanas 22 y 23.
  - Auditoría comparada entre motores en producción → Semana 26.
  - Data Pump → Semana 64; Database Vault, Audit Vault and Database Firewall, SIEM y cumplimiento → Semanas 65 y 72.
  - Observabilidad centralizada → Semana 60.

---

## Sección teórica

1. Compara la auditoría tradicional y la unificada en configuración, destinos, fuentes, administración y situación actual.

2. Explica el modo mixto y el modo puro. ¿Cómo se identifica cada uno y qué implica migrar al modo puro?

3. Explica los componentes de una política (`PRIVILEGES`, `ACTIONS`, `ROLES`, `ACTIONS COMPONENT`, `WHEN ... EVALUATE`, `ONLY TOPLEVEL`).

4. Explica las formas de activación de una política (`BY`, `EXCEPT`, `BY USERS WITH GRANTED ROLES`, `WHENEVER [NOT] SUCCESSFUL`).

5. ¿Qué contienen `ORA_SECURECONFIG` y `ORA_LOGON_FAILURES` y cuáles están activas por defecto?

6. ¿Qué registra la auditoría obligatoria sin configuración? ¿Cómo se audita a `SYS` en la auditoría unificada?

7. Explica la auditoría de grano fino: para qué sirve, cómo se define y qué es el manejador.

8. ¿Dónde se almacena el registro unificado, qué son los archivos de desbordamiento y cómo se gestiona su ciclo de vida?

9. ¿Cómo se protege el registro frente a un DBA y por qué conviene enviarlo fuera de la base?

---

## Sección práctica

**Ejercicio 1. Estrategia de auditoría.** Diseña la auditoría de una base de producción con datos personales y financieros.

a) Enumera las políticas que activarías y qué cubre cada una.
b) ¿Cómo auditarías a los DBA y a `SYS`?
c) ¿Cómo auditarías el acceso a la tabla de salarios solo cuando se consultan salarios altos?
d) ¿Cómo detectarías conexiones de la cuenta de aplicación desde programas distintos del servidor de aplicaciones?
e) ¿Qué no auditarías por volumen y por qué?
f) ¿Cómo auditarías las exportaciones con Data Pump?

**Ejercicio 2. Gestión del registro.** El registro unificado está en `SYSAUX` y crece 20 GB al mes.

a) ¿Qué riesgos tiene la situación actual?
b) ¿Cómo moverías el registro a un tablespace propio?
c) Describe el flujo de archivado y purga.
d) ¿Cómo configurarías una purga periódica?
e) Tras abrir la *standby* en solo lectura, aparecen archivos `.bin`. ¿Qué son y qué harías?
f) ¿Cómo enviarías un resumen a *syslog*?

**Ejercicio 3. Consultas forenses.** Usando `UNIFIED_AUDIT_TRAIL`:

a) ¿Cómo encontrarías los intentos de conexión fallidos de la última semana y qué valor de `RETURN_CODE` indica credenciales incorrectas?
b) ¿Qué columnas te dicen quién, desde dónde, qué y por qué política?
c) ¿Cómo sabrías qué persona usó una sesión *proxy*?
d) ¿Cómo verías el texto SQL y las variables de enlace de un acceso auditado por FGA?
e) ¿Cómo consultarías el registro de todas las PDB desde la raíz?

**Ejercicio 4. Rendimiento y protección.** Analiza:

a) Tras activar una política de `SELECT` sobre una tabla muy concurrida, el rendimiento cae. ¿Por qué y qué harías?
b) ¿Qué efecto tiene auditar sentencias ejecutadas dentro de PL/SQL y cómo se reduce?
c) Un DBA desactivó una política. ¿Queda constancia?
d) ¿Puede un DBA borrar registros con `DELETE`? ¿Cómo se purga y queda registrado?
e) ¿Cómo separarías las funciones de configurar y consultar la auditoría?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Mecanismo nativo de auditoría.
b) Auditoría por objeto y condicional.
c) Destino y ciclo de vida.
d) Separación de funciones.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tradicional: AUDIT_TRAIL y sentencias AUDIT, AUD$/FGA_LOG$/SO, privilegio AUDIT SYSTEM, desaconsejada en 21c y retirada en 23ai. Unificada: políticas, un registro (UNIFIED_AUDIT_TRAIL), más fuentes (RMAN, Data Pump…), AUDIT_ADMIN/AUDIT_VIEWER. |
| T2 | Mixto: ambas activas (por defecto 12c–19c); puro: solo unificada. V$OPTION 'Unified Auditing'. Migrar: traducir a políticas, comprobar volúmenes y reenlazar (uniaud_on). |
| T3 | Uso de privilegios; acciones globales o sobre objetos; privilegios recibidos por roles; Data Pump, cargas, DV, OLS, RAS; condición con SYS_CONTEXT por sentencia/sesión/instancia; excluir lo ejecutado dentro de PL/SQL. |
| T4 | Para todos, solo para usuarios concretos, todos salvo unos, usuarios con un rol, solo éxitos o fallos. |
| T5 | SECURECONFIG: acciones y privilegios de seguridad; LOGON_FAILURES: logins fallidos. Ambas activas en bases nuevas. |
| T6 | Cambios de la configuración de auditoría, purgas, etc.; arranques y conexiones administrativas con la base cerrada en el SO. SYS con políticas (AUDIT POLICY … BY SYS). |
| T7 | Acceso a datos concretos con condición y columnas (DBMS_FGA.ADD_POLICY); registro con SQL y binds; manejador: procedimiento que se ejecuta al cumplirse (alerta). Incluido en EE. |
| T8 | AUDSYS.AUD$UNIFIED particionada en SYSAUX (mejor tablespace propio); .bin si la tabla no es escribible (cargar con LOAD_UNIFIED_AUDIT_FILES); DBMS_AUDIT_MGMT para mover, archivar y purgar. |
| T9 | Tabla de solo lectura (solo DBMS_AUDIT_MGMT purga, auditado); la configuración se audita obligatoriamente; un SYSDBA puede manipular la base: enviar los registros fuera (syslog, Audit Vault); separación de funciones. |
| P1 | a) ORA_LOGON_FAILURES, ORA_SECURECONFIG, ORA_ACCOUNT_MGMT, ORA_DATABASE_PARAMETER, privilegios ANY, acciones sobre objetos sensibles, DDL, Data Pump. b) Política de todas las sentencias de nivel superior BY SYS y las cuentas DBA. c) FGA con audit_condition salario > X. d) Política con WHEN sobre CLIENT_PROGRAM_NAME/MODULE. e) Todas las acciones de las cuentas de aplicación (volumen). f) ACTIONS COMPONENT = DATAPUMP. |
| P2 | a) SYSAUX lleno y crecimiento sin control. b) DBMS_AUDIT_MGMT.SET_AUDIT_TRAIL_LOCATION. c) Exportar/enviar a SIEM → SET_LAST_ARCHIVE_TIMESTAMP → CLEAN_AUDIT_TRAIL con use_last_arch_timestamp. d) CREATE_PURGE_JOB. e) Desbordamiento (tabla no escribible): cargar con LOAD_UNIFIED_AUDIT_FILES cuando sea posible. f) UNIFIED_AUDIT_SYSTEMLOG. |
| P3 | a) ACTION_NAME = 'LOGON' y RETURN_CODE ≠ 0 en EVENT_TIMESTAMP de la semana; 1017. b) DBUSERNAME/OS_USERNAME, USERHOST/CLIENT_PROGRAM_NAME/AUTHENTICATION_TYPE, ACTION_NAME/OBJECT_*, UNIFIED_AUDIT_POLICIES. c) DBPROXY_USERNAME. d) SQL_TEXT y SQL_BINDS con AUDIT_TYPE='FineGrainedAudit'. e) CDB_UNIFIED_AUDIT_TRAIL. |
| P4 | a) Cada registro es una inserción: restringir con condiciones, objetos o usuarios, o FGA. b) Multiplica los registros: ONLY TOPLEVEL. c) Sí, auditoría obligatoria. d) No: solo DBMS_AUDIT_MGMT y la purga queda auditada. e) AUDIT_ADMIN a seguridad y AUDIT_VIEWER a auditores. |
| P5 | a) Políticas unificadas frente a parámetros de registro. b) Políticas y FGA con WHEN frente a pgAudit limitado. c) Tabla, archivos y syslog con DBMS_AUDIT_MGMT frente al registro del servidor con rotación. d) AUDIT_ADMIN/VIEWER frente a acceso a archivos del servidor. |
