# Auditoría de bases de datos en producción: PostgreSQL y Oracle

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** los mecanismos técnicos de auditoría se estudiaron por motor: la **auditoría unificada** de Oracle en [S21D5](S21D5_AUDITORIA.md), y el registro de PostgreSQL con **pgAudit** en [S24D5](S24D5_LOGS.md) (sección 5.2) y [S15D4](S15D4_LOGS.md) (sección 5.2). Este documento trata la auditoría como **función de la organización**, común a ambos motores, en dos sentidos: **auditar** la actividad de las bases (qué registrar, cómo proteger y revisar los registros) y **ser auditado** (qué controles revisan los auditores internos y externos y qué **evidencias** debe poder aportar el DBA). Incluye: objetivos y marcos de referencia (de forma general); el **mapa de controles** (gestión de accesos, accesos privilegiados, separación de funciones, cambios, configuración segura, parches, cifrado, copias, registro); el diseño de una **política de auditoría** común con su implementación en cada motor; la **protección** e integridad del registro; la **revisión** periódica de accesos y de eventos; las herramientas de **evaluación de la configuración** (*benchmarks* CIS, DBSAT); la **privacidad** de los propios registros; y la preparación de **evidencias**. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c y 23ai/26ai**.

---

## 1. Introducción

En una organización, las bases de datos contienen los activos de información más valiosos: datos de clientes, financieros, de salud, de propiedad intelectual. Por eso son objeto de **controles** y de **auditorías**:

- **Auditorías internas** del área de seguridad o de riesgos.
- **Auditorías externas** de cumplimiento (normativas sectoriales, certificaciones, auditoría financiera).
- **Investigaciones** de incidentes de seguridad.

En todas ellas se repiten dos preguntas: **"¿quién hizo qué?"** (lo que responde la auditoría técnica de la actividad) y **"¿cómo garantizáis que solo las personas autorizadas pueden hacerlo y que lo detectaríais si no fuera así?"** (lo que responden los **controles** y sus **evidencias**).

El DBA no es auditor, pero es quien implementa gran parte de los controles técnicos y quien aporta las evidencias. Una auditoría bien preparada se resuelve con informes generados de forma sistemática; una mal preparada consume semanas y suele terminar con hallazgos.

---

## 2. Fundamentos y conceptos

### 2.1. Registro, auditoría y monitoreo

| Concepto | Objetivo | Ejemplos |
| --- | --- | --- |
| **Registro operativo** | Diagnóstico y operación | Registro del servidor (PostgreSQL), registro de alertas (Oracle) |
| **Auditoría** | Rendición de cuentas, cumplimiento, investigación | pgAudit, auditoría unificada |
| **Monitoreo de seguridad** | Detección en tiempo (casi) real | Reglas en un SIEM sobre los registros de auditoría |
| **Controles** | Prevenir o detectar | Mínimo privilegio, autenticación fuerte, revisión de accesos |
| **Evidencias** | Demostrar que los controles funcionan | Informes, configuraciones, registros, actas de revisión |

### 2.2. Marcos de referencia (visión general)

| Tipo | Ejemplos | Qué suelen exigir a las bases |
| --- | --- | --- |
| Normativas de protección de datos | RGPD (UE) y leyes nacionales equivalentes | Minimización, control de accesos, registro de accesos a datos personales, notificación de brechas |
| Normas sectoriales | PCI DSS (tarjetas), normativa financiera y sanitaria | Registro de accesos a datos sensibles, cifrado, gestión de usuarios privilegiados, revisión de registros, retención |
| Control interno financiero | SOX (empresas cotizadas en EE. UU.) y equivalentes | Gestión de cambios, separación de funciones, accesos privilegiados a sistemas financieros |
| Sistemas de gestión de la seguridad | ISO/IEC 27001 | Controles documentados y evidenciados |
| *Benchmarks* técnicos | CIS Benchmarks, guías STIG | Configuración segura concreta por motor y versión |

El DBA debe conocer **qué marcos aplican** a cada base (lo determina el área de cumplimiento) y traducirlos en controles técnicos. Este documento no sustituye la interpretación legal o normativa.

### 2.3. Mapa de controles técnicos

| Control | Qué se revisa | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| **Gestión de accesos** | Altas, bajas, cuentas personales, cuentas inactivas, contraseñas | Roles con `LOGIN`, `pg_hba.conf`, SCRAM, `VALID UNTIL` ([S16D2](S16D2_USUARIOS.md)) | Usuarios, perfiles, cuentas solo esquema ([S21D1](S21D1_USUARIOS.md), [S21D4](S21D4_PROFILES.md)) |
| **Accesos privilegiados** | Quién es superusuario/DBA; uso de cuentas genéricas; auditoría de su actividad | `SUPERUSER`, roles `pg_*`, `postgres` | `SYSDBA` y privilegios administrativos, rol `DBA`, privilegios `ANY` ([S21D3](S21D3_PRIVILEGIOS.md)) |
| **Mínimo privilegio** | Privilegios por función, revisión periódica | Roles de grupo, `GRANT` ([S16D3](S16D3_GRANT_REVOKE.md)) | Roles, análisis de privilegios ([S21D2](S21D2_ROLES.md)) |
| **Separación de funciones** | Desarrolladores sin acceso de escritura a producción; DBA sin capacidad de borrar la auditoría | Roles separados; registros fuera del servidor | `AUDIT_ADMIN`/`AUDIT_VIEWER`; Database Vault |
| **Autenticación** | Métodos fuertes, sin contraseñas en claro, sin `trust` | `pg_hba.conf` ([S16D4](S16D4_PG_HBA_CONF.md)) | Verificadores 12C, CMU, Kerberos |
| **Cifrado** | En tránsito y en reposo | TLS ([S16D5](S16D5_AUTENTICACION_SSL.md)); cifrado del almacenamiento | TLS/cifrado nativo de red; TDE |
| **Configuración segura** | Desviaciones respecto al *benchmark* | CIS PostgreSQL | CIS Oracle, DBSAT |
| **Parches** | Versión dentro de la política | Versión menor | RU ([S25D1](S25D1_MANTENIMIENTO_ORACLE.md)) |
| **Gestión de cambios** | Cambios aprobados, registrados y trazables | Registro de intervenciones, DDL auditado | Igual |
| **Copias y recuperación** | Copias realizadas, cifradas, probadas | Herramientas de copia | RMAN |
| **Registro y auditoría** | Qué se audita, protección, retención, revisión | pgAudit + registro | Auditoría unificada |

---

## 3. Arquitectura y componentes

### 3.1. Política de auditoría común

| Evento | Objetivo | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| Inicios de sesión **fallidos** | Detección de ataques | `log_connections` (fallos de autenticación siempre se registran como `FATAL`) | `ORA_LOGON_FAILURES` |
| Inicios y fines de sesión de cuentas **privilegiadas y personales** | Trazabilidad | `log_connections`/`log_disconnections` | Política de `LOGON`/`LOGOFF` por usuario |
| **Toda la actividad** de cuentas privilegiadas | Accesos privilegiados | pgAudit por rol (`pgaudit.log` en `ALTER ROLE ... SET`) | Política `ACTIONS ALL ONLY TOPLEVEL` para administradores |
| **Gestión de cuentas y privilegios** | Gestión de accesos | pgAudit clase `ROLE` | `ORA_ACCOUNT_MGMT`, `ORA_SECURECONFIG` |
| **DDL** en producción | Gestión de cambios | pgAudit clase `DDL` (o `log_statement = 'ddl'`) | Política de acciones DDL |
| **Cambios de configuración** | Configuración segura | `ALTER SYSTEM` (pgAudit `MISC`/registro), cambios de archivos (control externo) | `ORA_DATABASE_PARAMETER` |
| **Acceso a datos sensibles** | Protección de datos | pgAudit de objeto (rol de auditoría) | Políticas por objeto, FGA |
| **Exportaciones** | Exfiltración | Uso de `pg_dump` (conexiones de la herramienta, `COPY TO`) | `ACTIONS COMPONENT = DATAPUMP` |
| Cambios en la **propia auditoría** | Integridad | Cambios de parámetros de pgAudit y registro | Auditoría obligatoria |

Lo habitual es **no** auditar toda la actividad de las cuentas de aplicación (volumen), sino lo que sale de su patrón y el acceso a objetos sensibles desde fuera de la aplicación.

### 3.2. Protección del registro

| Riesgo | Control |
| --- | --- |
| Un administrador borra o altera registros | Envío en tiempo casi real a un **repositorio externo** (SIEM, Audit Vault, almacenamiento inmutable) al que los DBA no tienen acceso de escritura |
| Un administrador desactiva la auditoría | Alertas sobre los cambios de configuración de la auditoría y sobre la **ausencia** de eventos esperados |
| Marcas de tiempo incoherentes | Sincronización horaria (NTP/chrony) y zona horaria común en todos los servidores |
| Pérdida por espacio | Volumen propio, rotación, envío fiable con *buffer* |
| Lectura de datos sensibles en los registros | Acceso restringido; no registrar parámetros sensibles cuando no sea necesario (§5.2) |
| Integridad cuestionada | Cadena de custodia en el repositorio (firmas, almacenamiento WORM) según exigencia |

### 3.3. Evaluación de la configuración

| Herramienta | Motor | Uso |
| --- | --- | --- |
| **CIS Benchmark** for PostgreSQL | PostgreSQL | Lista de comprobaciones de configuración segura por versión (parámetros, autenticación, registro, permisos de archivos) |
| **CIS Benchmark** for Oracle Database | Oracle | Igual para Oracle |
| **DBSAT** (*Database Security Assessment Tool*) | Oracle | Herramienta gratuita de Oracle que recopila la configuración de seguridad, usuarios, privilegios, auditoría, y localiza datos sensibles; genera un informe con hallazgos y riesgo |
| Guías STIG | Ambos | Requisitos de configuración de seguridad (entornos gubernamentales) |
| Consultas propias | Ambos | Comprobaciones específicas de la organización, automatizadas |

---

## 4. Funcionamiento interno

### 4.1. Revisión periódica de accesos

| Paso | Detalle |
| --- | --- |
| 1. Extraer | Lista de cuentas con sus roles y privilegios efectivos, último acceso, estado, método de autenticación (§6.1) |
| 2. Enviar | A los responsables de cada aplicación o área (propietarios de los datos) |
| 3. Validar | Cada responsable confirma o solicita retirar accesos |
| 4. Ejecutar | El DBA retira los accesos no confirmados (con registro de cambio) |
| 5. Evidenciar | Conservar la extracción, las respuestas y los cambios realizados |
| Frecuencia | Trimestral o semestral según el marco; las cuentas privilegiadas, con más frecuencia |

### 4.2. Revisión de eventos de auditoría

| Revisión | Contenido |
| --- | --- |
| **Automática** (continua) | Reglas en el SIEM: ráfagas de fallos de autenticación, actividad de cuentas privilegiadas fuera de horario o sin cambio asociado, acceso a datos sensibles desde orígenes no previstos, desactivación de la auditoría, creación de cuentas o concesión de privilegios elevados |
| **Manual** (periódica) | Informe de la actividad privilegiada contrastado con el registro de cambios aprobados: todo DDL o cambio de privilegios en producción debería corresponder a un cambio |
| Respuesta | Procedimiento para investigar las desviaciones y documentar la conclusión |

---

## 5. Conceptos técnicos importantes

### 5.1. Accesos privilegiados

| Práctica | PostgreSQL | Oracle |
| --- | --- | --- |
| Cuentas personales para los DBA | Roles personales con pertenencia a un rol administrativo; `SET ROLE` cuando se necesita | Cuentas personales con privilegios administrativos o *proxy* ([S21D1](S21D1_USUARIOS.md)) |
| Cuenta genérica (`postgres`, `SYS`) | Solo para emergencias y tareas que la exigen; acceso local controlado (`peer`) | Igual; conexiones `SYSDBA` auditadas |
| Privilegios separados | Roles predefinidos (`pg_monitor`, `pg_signal_backend`, `pg_read_all_data`...) en lugar de superusuario | `SYSBACKUP`, `SYSDG`, `SYSKM`, roles de catálogo |
| Acceso a los servidores | `sudo` con registro, bastiones, sin contraseñas compartidas | Igual |
| Gestión de accesos privilegiados (PAM) | Herramientas de la organización que custodian y rotan credenciales y graban sesiones | Igual |

### 5.2. Privacidad en los propios registros

| Riesgo | Mitigación |
| --- | --- |
| Valores de datos personales en los textos de sentencias y en las variables registradas | PostgreSQL: `log_parameter_max_length = 0`, pgAudit `log_parameter = off`; Oracle: valorar la captura de `SQL_BINDS` en las políticas |
| Contraseñas en sentencias `CREATE/ALTER USER/ROLE` registradas | PostgreSQL: usar `\password` o contraseñas ya cifradas ([S15D4](S15D4_LOGS.md), sección 6.8); Oracle: la auditoría no registra la contraseña |
| Acceso amplio a los registros | Acceso restringido y auditado al repositorio |
| Retención excesiva | Retención acorde con la norma, ni más ni menos |

### 5.3. Comparación de capacidades de auditoría

| Capacidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Mecanismo | Registro + pgAudit (extensión) | Auditoría unificada (nativa) |
| Políticas con condiciones | Limitadas (por rol y objeto) | `WHEN ... EVALUATE PER` |
| Grano fino por datos | No nativo | FGA |
| Almacenamiento | Archivos de registro | Tabla en la base + archivos de desbordamiento + *syslog* |
| Protección frente al administrador | Envío externo | Separación de funciones (`AUDIT_ADMIN`), auditoría obligatoria, envío externo; Database Vault |
| Herramienta de evaluación del proveedor | No (CIS) | DBSAT |
| Producto de recolección del proveedor | No | Audit Vault and Database Firewall (licencia) |

---

## 6. Ejemplos ilustrativos

### 6.1. Extracción para la revisión de accesos (PostgreSQL)

```sql
SELECT r.rolname, r.rolcanlogin, r.rolsuper, r.rolcreaterole, r.rolcreatedb, r.rolbypassrls, r.rolvaliduntil,
       ARRAY(SELECT b.rolname FROM pg_auth_members m JOIN pg_roles b ON b.oid = m.roleid
             WHERE m.member = r.oid ORDER BY 1) AS miembro_de
FROM   pg_roles r
WHERE  r.rolname NOT LIKE 'pg\_%'
ORDER  BY r.rolsuper DESC, r.rolname;
```

(El último acceso no se guarda en el catálogo de PostgreSQL: se obtiene del registro de conexiones centralizado.)

### 6.2. Extracción para la revisión de accesos (Oracle)

```sql
SELECT u.username, u.account_status, u.authentication_type, u.profile, TO_CHAR(u.last_login, 'YYYY-MM-DD') AS ultimo_acceso,
       (SELECT LISTAGG(granted_role, ', ') WITHIN GROUP (ORDER BY granted_role)
        FROM dba_role_privs p WHERE p.grantee = u.username)             AS roles,
       (SELECT COUNT(*) FROM dba_sys_privs s WHERE s.grantee = u.username AND s.privilege LIKE '%ANY%') AS privilegios_any
FROM   dba_users u
WHERE  u.oracle_maintained = 'N'
ORDER  BY u.username;
```

### 6.3. Actividad privilegiada frente a cambios aprobados

```sql
-- Oracle: DDL y cambios de privilegios en producción la última semana
SELECT event_timestamp, dbusername, dbproxy_username, action_name, object_schema, object_name
FROM   unified_audit_trail
WHERE  event_timestamp > SYSTIMESTAMP - INTERVAL '7' DAY
AND    action_name IN ('CREATE TABLE','ALTER TABLE','DROP TABLE','GRANT','REVOKE','CREATE USER','ALTER USER','DROP USER')
ORDER  BY event_timestamp;
```

```bash
# PostgreSQL con pgAudit y jsonlog: eventos DDL y ROLE de la última semana
jq -r 'select(.message | startswith("AUDIT: SESSION")) | select(.message | test(",(DDL|ROLE),")) |
       [.timestamp, .user, .message] | @tsv' /var/log/postgresql/postgresql-*.json
```

Cada evento se contrasta con el registro de cambios: los que no tienen cambio asociado se investigan.

### 6.4. Configuración de pgAudit para cuentas privilegiadas

```sql
ALTER ROLE dba_jperez SET pgaudit.log = 'all';
ALTER ROLE dba_jperez SET pgaudit.log_parameter = off;
ALTER SYSTEM SET pgaudit.log = 'ddl, role';          -- para todos los roles
SELECT pg_reload_conf();
```

### 6.5. Política equivalente en Oracle

```sql
CREATE AUDIT POLICY pol_admin_toplevel ACTIONS ALL ONLY TOPLEVEL;
AUDIT POLICY pol_admin_toplevel BY dba_jperez, dba_mgarcia, sys, system;
AUDIT POLICY ora_account_mgmt;
AUDIT POLICY ora_database_parameter;
```

### 6.6. DBSAT (Oracle)

```bash
dbsat collect -n system/@ERPPDB /tmp/dbsat_erppdb      # recopila (la contraseña se pide de forma interactiva)
dbsat report /tmp/dbsat_erppdb                           # genera el informe HTML/XLSX/JSON
dbsat discover -c dbsat.config /tmp/dbsat_erppdb_disc    # localiza columnas con posibles datos sensibles
```

### 6.7. Índice de evidencias para una auditoría

| Control | Evidencia | Origen |
| --- | --- | --- |
| Gestión de accesos | Extracción de cuentas y roles con fecha; actas de revisión trimestral | Consultas 6.1/6.2, correos/actas |
| Accesos privilegiados | Lista de cuentas privilegiadas; informe de su actividad; política de auditoría activa | `V$PWFILE_USERS`, `pg_roles`, informes del SIEM |
| Gestión de cambios | Muestra de cambios con su registro y su rastro en la auditoría | Herramienta de cambios + auditoría |
| Configuración segura | Informe CIS/DBSAT y plan de corrección | Herramientas de evaluación |
| Parches | Versión y fecha del último parche | `version()`, `DBA_REGISTRY_SQLPATCH` |
| Cifrado | Configuración TLS/TDE | `pg_stat_ssl`, `ssl` en la configuración, `V$ENCRYPTED_TABLESPACES` |
| Copias | Historial de copias y última prueba de restauración | Herramienta de copias, actas de pruebas |
| Auditoría | Configuración, retención, protección y ejemplos de revisión | Configuración, SIEM |

---

## 7. Enfoque profesional DBA

- **Conocer los marcos** que aplican a cada base (con el área de cumplimiento) y traducirlos en controles técnicos.
- **Diseñar una política de auditoría común** e implementarla en cada motor (pgAudit, auditoría unificada), centrada en accesos privilegiados, gestión de cuentas, cambios, configuración y datos sensibles.
- **Proteger el registro** enviándolo fuera del alcance de los administradores, con sincronización horaria y alertas de ausencia.
- **Gestionar los accesos privilegiados** con cuentas personales, privilegios separados y auditoría completa.
- **Revisar periódicamente** accesos y eventos, contrastando la actividad con los cambios aprobados.
- **Evaluar la configuración** con CIS y DBSAT y planificar las correcciones.
- **Cuidar la privacidad** de los propios registros.
- **Preparar las evidencias** de forma sistemática y reproducible.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Auditar todo | Volumen inmanejable, coste, ruido | Política centrada en riesgos |
| Registros solo en el servidor de base de datos | Manipulables por los administradores | Envío externo |
| Cuentas genéricas compartidas | Sin trazabilidad individual | Cuentas personales |
| Revisión de accesos sin respuesta de los responsables | Accesos que se perpetúan | Procedimiento con escalado |
| Datos personales en los registros de auditoría | Brecha a través del propio registro | Minimizar parámetros y restringir acceso |
| Evidencias preparadas a mano en cada auditoría | Esfuerzo y errores | Informes automatizados |
| Desviaciones de CIS sin justificar | Hallazgos | Corregir o documentar la excepción |
| Zona horaria distinta entre fuentes | Investigaciones confusas | NTP y zona común |
| Auditoría desactivada "temporalmente" | Huecos sin evidencias | Alertas de configuración |

---

## 9. Resumen conceptual

- La auditoría de bases de datos tiene dos caras: **auditar la actividad** (quién hizo qué) y **demostrar los controles** con **evidencias** ante auditorías internas y externas.
- Los marcos de referencia (protección de datos, normas sectoriales, control interno, ISO 27001, *benchmarks* CIS/STIG) se traducen en **controles técnicos**: gestión de accesos, accesos privilegiados, mínimo privilegio, separación de funciones, autenticación, cifrado, configuración segura, parches, cambios, copias y registro.
- Una **política de auditoría común** (fallos de acceso, actividad privilegiada, gestión de cuentas, DDL, configuración, datos sensibles, exportaciones) se implementa con **pgAudit** en PostgreSQL y con la **auditoría unificada** en Oracle.
- El registro se **protege** enviándolo fuera del alcance de los administradores, con sincronización horaria y alertas.
- La **revisión periódica** de accesos y de la actividad privilegiada frente a los cambios aprobados, las herramientas de evaluación (**CIS**, **DBSAT**) y el cuidado de la **privacidad** de los registros completan el programa.

---

## Referencias y documentación oficial

- [pgAudit — documentación](https://github.com/pgaudit/pgaudit)
- [PostgreSQL 17 — Error Reporting and Logging](https://www.postgresql.org/docs/17/runtime-config-logging.html)
- [Oracle Database 19c — Security Guide: Introduction to Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/introduction-to-auditing.html)
- [Oracle Database Security Assessment Tool (DBSAT) — documentación](https://docs.oracle.com/en/database/oracle/security-assessment-tool/)
- [CIS Benchmarks — PostgreSQL y Oracle Database](https://www.cisecurity.org/cis-benchmarks)
- [Oracle Audit Vault and Database Firewall — documentación](https://docs.oracle.com/en/database/oracle/audit-vault-database-firewall/)
