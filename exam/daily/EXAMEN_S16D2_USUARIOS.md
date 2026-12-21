# Examen diario — Semana 16, Día 2: Usuarios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 16, Día 2: *Usuarios*), `FUNDAMENTALS/S16D2_USUARIOS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de gestión y política):**
  - Tipos de cuentas (personal, de aplicación, de servicio, administrativa, compartida) y convenciones de nombres.
  - Configuración por usuario (parámetros y límite de conexiones).
  - Contraseñas en PostgreSQL (verificador SCRAM, MD5 obsoleto, `VALID UNTIL`, `passwordcheck`, ausencia de historial y bloqueo).
  - Credenciales de las aplicaciones (`PGPASSWORD`, `.pgpass`, `pg_service.conf`, gestores de secretos, credenciales dinámicas).
  - Usuarios y esquemas; riesgos del `search_path`.
  - Ciclo de vida de un usuario; automatización (código, sincronización con el directorio, IAM); identificación de las sesiones.
  - Qué ocurre al fijar una contraseña (`\password`); autenticación SCRAM y *channel binding*; baja segura.
  - Políticas de cuentas y complementos; revisión periódica; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Privilegios sobre objetos → Semana 16, Día 3; reglas y métodos de `pg_hba.conf` (LDAP, Kerberos) → Semana 16, Día 4; TLS y certificados → Semana 16, Día 5.
  - Perfiles y usuarios de Oracle → Semana 21; auditoría con pgAudit → Semanas 21 y 65.
  - Python, scripts de automatización y Ansible → Semanas 54 y 56.
  - IAM en la nube → Semana 62; seguridad avanzada → Semanas 65 y 72.

---

## Sección teórica

1. Describe los tipos de cuentas y las características recomendadas de cada uno. ¿Por qué deben evitarse las cuentas compartidas?

2. Propón una convención de nombres para personas, aplicaciones, servicios y roles funcionales. ¿Por qué usar minúsculas?

3. ¿Cómo almacena PostgreSQL las contraseñas? ¿Qué limita `VALID UNTIL` y qué no hace?

4. ¿Qué políticas de contraseñas no están integradas en PostgreSQL? ¿Qué limitación tiene `passwordcheck`? ¿Por qué se recomienda autenticar las cuentas personales contra el directorio corporativo?

5. Compara los mecanismos para las credenciales de las aplicaciones: código, `PGPASSWORD`, `.pgpass`, `pg_service.conf`, gestor de secretos y credenciales dinámicas.

6. ¿Por qué usuarios y esquemas son independientes en PostgreSQL? Explica el riesgo del `search_path` y cómo se mitiga.

7. Explica qué ocurre al ejecutar `CREATE ROLE ... PASSWORD 'texto'` y por qué `\password` es más seguro.

8. Describe el intercambio de autenticación SCRAM. ¿Por qué es mutua y qué añade `SCRAM-SHA-256-PLUS`?

9. Describe el ciclo de vida de un usuario y quién interviene en cada fase.

---

## Sección práctica

**Ejercicio 1. Alta de cuentas.** Da de alta, describiendo atributos, pertenencias, parámetros y regla de acceso necesaria:

a) Una analista (`mgarcia`) que solo debe consultar el esquema de informes, con consultas limitadas a 10 minutos.
b) La aplicación web del portal en producción, que lee y escribe en el ERP.
c) La herramienta de monitoreo.
d) El usuario de copias de seguridad.
e) Un proceso ETL que necesita más memoria de trabajo.
f) ¿Dónde y cómo guardarías la credencial de la aplicación web?

**Ejercicio 2. Baja segura.** La persona `jlopez` deja la empresa hoy a las 15:00; tiene sesiones abiertas y objetos en dos bases.

a) Describe los pasos en orden y el motivo de cada uno.
b) ¿Por qué `NOLOGIN` es el primer paso?
c) ¿Basta con `NOLOGIN` para cortar las sesiones abiertas?
d) Si se autentica con LDAP, ¿basta con deshabilitarlo en el directorio?
e) ¿Qué debes registrar?

**Ejercicio 3. Requisitos de cumplimiento.** Una auditoría exige complejidad, caducidad a 90 días, bloqueo tras 5 intentos fallidos, MFA y detección de cuentas inactivas.

a) Indica qué aporta PostgreSQL de forma nativa para cada requisito.
b) Propón el complemento para cada requisito.
c) ¿Cómo detectarías las cuentas inactivas si PostgreSQL no registra el último acceso?
d) Compara con lo que ofrecen los perfiles de Oracle.
e) ¿Qué estrategia general recomendarías para cuentas personales y para cuentas de aplicación?

**Ejercicio 4. Riesgos.** Indica el riesgo y la corrección:

a) Un script de cron incluye `PGPASSWORD=secreto psql ...`.
b) Un desarrollador ejecuta `ALTER ROLE app PASSWORD 'Nueva2026'` con `log_statement = 'ddl'`.
c) Varias personas del área de soporte comparten la cuenta `soporte`.
d) Una base antigua permite crear objetos en `public` a todos los usuarios.
e) Una aplicación usa una sola cuenta para miles de usuarios finales y no se sabe quién hizo cada cambio.
f) Se encontraron contraseñas MD5 tras actualizar a la versión 18.

**Ejercicio 5. Revisión y automatización.** Analiza:

a) Enumera las preguntas de la revisión periódica de cuentas.
b) ¿Qué consultas o fuentes usarías para responderlas?
c) ¿Cómo automatizarías el alta y la baja con el directorio corporativo?
d) ¿Qué ventaja tienen las credenciales dinámicas frente a la rotación periódica?
e) ¿Qué información permite identificar quién, desde dónde y con qué aplicación está conectado?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Personal (una por persona, autenticación fuerte), aplicación (una por aplicación y entorno, secretos), servicio (capacidades mínimas, origen restringido), administrativa (local, excepcional y registrada). Las compartidas impiden la trazabilidad. |
| T2 | Identificador corporativo, `app_<sistema>`, `svc_<función>`, `<sistema>_ro/_rw/_owner`. Sin comillas se convierten a minúsculas; mezclar exige comillas siempre. |
| T3 | Verificador SCRAM-SHA-256 con sal e iteraciones. VALID UNTIL caduca la contraseña, no bloquea la cuenta; otros métodos siguen funcionando. |
| T4 | Complejidad, historial, bloqueo por intentos, MFA e inactividad. passwordcheck solo valida contraseñas enviadas en claro. El directorio aporta esas políticas. |
| T5 | Código: inaceptable; PGPASSWORD: visible para otros procesos; .pgpass 0600: scripts controlados; service: parámetros sin contraseñas; gestor: rotación y auditoría; dinámicas: usuarios temporales que reducen el impacto de una filtración. |
| T6 | Un rol puede poseer varios esquemas; search_path "$user", public. Quien puede crear objetos en un esquema anterior del path puede suplantar funciones: public restringido desde la 15 y search_path fijo. |
| T7 | La contraseña viaja en claro en la sentencia y puede quedar en logs o en el historial; \password calcula el verificador en el cliente. |
| T8 | Nonce → sal e iteraciones → prueba del cliente → el servidor verifica y envía su propia prueba: la contraseña no viaja y ambos se autentican. PLUS liga la autenticación al canal TLS (channel binding) frente a intermediarios. |
| T9 | Solicitud → aprobación → alta → uso → cambios → revisión → baja; DBA o gestor delegado con CREATEROLE, responsables de negocio y seguridad. |
| P1 | a) LOGIN, miembro de informes_ro, `ALTER ROLE … SET statement_timeout='10min'`, regla hostssl. b) app_portal LOGIN, miembro de erp_rw, search_path, CONNECTION LIMIT, origen restringido. c) svc_monitoreo con pg_monitor. d) svc_backup con REPLICATION u otras capacidades de la herramienta. e) work_mem por rol. f) Gestor de secretos (o credenciales dinámicas). |
| P2 | a) NOLOGIN → terminar sesiones → quitar pg_hba y secretos → REASSIGN/DROP OWNED en cada base → DROP ROLE → registrar. b) Impide nuevas conexiones de inmediato. c) No: pg_terminate_backend. d) Impide el acceso, pero hay que eliminar el rol para no dejar cuentas huérfanas. e) La baja (auditoría). |
| P3 | a) Solo VALID UNTIL para la caducidad. b) passwordcheck o extensiones o el directorio; rotación; LDAP/AD o fail2ban; Kerberos/PAM/OAuth (18); análisis de registros. c) log_connections analizados periódicamente. d) Los perfiles de Oracle integran complejidad, caducidad, historial, bloqueo e inactividad. e) Personales en el directorio corporativo; aplicaciones con gestor de secretos, certificados o IAM. |
| P4 | a) Visible para otros procesos: .pgpass 0600 o gestor. b) Contraseña en el log: \password y no registrar DDL. c) Sin trazabilidad: cuentas personales. d) Suplantación por search_path: REVOKE CREATE ON SCHEMA public FROM PUBLIC. e) set_config('app.usuario'), application_name, pgAudit. f) Volver a fijar las contraseñas con password_encryption=scram-sha-256. |
| P5 | a) Responsable de cada LOGIN, superusuarios mínimos, pertenencias vigentes, último uso, MD5 o sin caducidad, compartidas, reglas de pg_hba. b) pg_roles, pg_auth_members, registros de conexión, pg_authid (formato del verificador), pg_hba_file_rules. c) ldap2pg / pg-ldap-sync, Terraform o Ansible, IAM con recursos humanos. d) Una credencial filtrada caduca pronto. e) session_user/usename, application_name, client_addr, variables de sesión, log_line_prefix. |
