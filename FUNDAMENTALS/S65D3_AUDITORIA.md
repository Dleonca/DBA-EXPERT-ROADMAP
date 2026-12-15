# Semana 65 · Día 3 — Cloud, migraciones y seguridad empresarial: Auditoría

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Auditoría de bases de datos: qué auditar, mecanismos en PostgreSQL (logging, pgAudit) y Oracle (Unified Auditing, Fine-Grained Auditing), protección, retención, centralización y cumplimiento
> **Tecnologías:** PostgreSQL 14–18 con pgAudit, Oracle Database 19c/23ai (Unified Auditing —modo puro obligatorio en 23ai—, `DBMS_FGA`, `DBMS_AUDIT_MGMT`), Oracle Audit Vault and Database Firewall, Oracle Data Safe, SIEM (Splunk, Microsoft Sentinel, Elastic), auditoría de servicios gestionados (RDS, Azure). Las opciones dependen de la versión.

---

## 1. Introducción

### 1.1 Definición

La **auditoría de bases de datos** es el registro sistemático, fiable y protegido de **quién** hizo **qué**, **cuándo**, **desde dónde** y **con qué resultado** sobre la base de datos: conexiones, cambios de privilegios y estructuras, accesos a datos sensibles y acciones administrativas. Se diferencia del *logging* operativo (S60D5) en su propósito: no es para diagnosticar rendimiento o errores, sino para **rendir cuentas**, **detectar abusos** y **aportar evidencias**.

### 1.2 Propósito

- **Detección** de accesos indebidos, abuso de privilegios, exfiltración y ataques (fuerza bruta, inyección SQL).
- **Investigación forense** tras un incidente de seguridad.
- **Cumplimiento** normativo (RGPD, PCI DSS, SOX, ENS, normativa sectorial) con evidencias de control.
- **Disuasión**: la conciencia de que las acciones quedan registradas.
- **Responsabilidad** de los usuarios privilegiados (incluidos los DBA).

### 1.3 Importancia y contexto

Las semanas 52 (auditoría de backups) y 60 (logs) trataron otros tipos de "auditoría". Aquí se trata de la **auditoría de seguridad** del motor. Su diseño exige equilibrio: auditar demasiado degrada el rendimiento y genera volúmenes inmanejables; auditar poco deja puntos ciegos. Además, la auditoría debe estar **protegida** frente a quienes se audita (los propios administradores). Esta lección se apoya en el cifrado y los certificados (días 1–2) y prepara el *hardening* (día 4).

---

## 2. Fundamentos y conceptos

### 2.1 Qué auditar

| Categoría | Eventos | Prioridad |
|---|---|---|
| **Autenticación** | Conexiones correctas y **fallidas**, desconexiones, origen (IP, programa, usuario del SO) | Alta |
| **Gestión de identidades y privilegios** | `CREATE/ALTER/DROP USER/ROLE`, `GRANT`, `REVOKE`, cambios de contraseña | **Muy alta** |
| **Acciones privilegiadas** | Uso de superusuario/SYSDBA, `ALTER SYSTEM`, cambios de parámetros, arranque/parada | **Muy alta** |
| **Cambios de estructura** (DDL) | Crear/modificar/borrar tablas, vistas, funciones, disparadores | Alta |
| **Acceso a datos sensibles** | `SELECT`/`UPDATE`/`DELETE` sobre tablas con datos personales, financieros, de salud | Alta (selectiva) |
| **Cambios de la propia auditoría** | Desactivar políticas, borrar registros de auditoría, cambiar parámetros de auditoría | **Muy alta** |
| **Exportaciones masivas** | Data Pump, `COPY ... TO`, `pg_dump` | Media/alta |
| **Actividad fuera de lo normal** | Acceso en horarios inusuales, desde orígenes inusuales, volúmenes anómalos | Detección en el SIEM |

### 2.2 Principios

| Principio | Aplicación |
|---|---|
| **Basada en riesgo** | Auditar en profundidad lo crítico (privilegios, datos sensibles), no "todo" |
| **Identidad individual** | Sin cuentas compartidas: cada acción atribuible a una persona o servicio (S62D4) |
| **Protección e integridad** | Los registros se envían fuera de la base de datos, a un sistema que los administradores de la base de datos no pueden modificar |
| **Segregación de funciones** | Quien administra la base de datos no administra la auditoría |
| **Retención** | Según normativa y necesidades forenses |
| **Revisión** | Los registros se analizan (alertas, informes), no solo se guardan |
| **Rendimiento** | Medir y limitar el impacto |
| **Privacidad** | Los propios registros pueden contener datos personales (valores en sentencias): minimizar |

### 2.3 Contenido de un registro de auditoría

| Campo | Ejemplo |
|---|---|
| Marca de tiempo (con zona) | `2026-12-15T10:42:01.123+01:00` |
| Identidad en la base de datos | `dba_lopez`, `app_erp` |
| Identidad externa | Usuario del SO, usuario de Entra/IAM, CN del certificado |
| Origen | IP del cliente, nombre de host, programa (`application_name`, `MODULE`) |
| Sesión | Identificador de sesión/proceso |
| Acción | `GRANT`, `SELECT`, `ALTER SYSTEM` |
| Objeto | `erp.facturas` |
| Sentencia (si procede) | Texto (posiblemente con parámetros omitidos) |
| Resultado | Éxito / error y código |
| Base de datos / contenedor | `erp`, PDB |

---

## 3. Arquitectura

### 3.1 PostgreSQL: logging y pgAudit

| Mecanismo | Alcance | Limitaciones |
|---|---|---|
| **Parámetros de log** (`log_connections`, `log_disconnections`, `log_statement = 'ddl'`/`'mod'`/`'all'`, `log_line_prefix`) | Conexiones y sentencias por tipo | No detalla objetos accedidos; `log_statement` registra el texto tal cual (no ve SQL dinámico dentro de funciones); `all` es muy voluminoso |
| **pgAudit** (extensión) | **Auditoría de sesión** por clases de sentencias y **auditoría de objetos** (por tabla y privilegio) con formato estructurado; captura sentencias dentro de funciones | Escribe en el log del servidor (protección y transporte a cargo del pipeline de logs) |

**Clases de pgAudit** (`pgaudit.log`):

| Clase | Incluye |
|---|---|
| `READ` | `SELECT`, `COPY` desde tablas |
| `WRITE` | `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `COPY` hacia tablas |
| `FUNCTION` | Llamadas a funciones y bloques `DO` |
| `ROLE` | `GRANT`, `REVOKE`, `CREATE/ALTER/DROP ROLE` |
| `DDL` | DDL no incluida en `ROLE` |
| `MISC` | `DISCARD`, `FETCH`, `CHECKPOINT`, `VACUUM`, `SET` |
| `MISC_SET` | `SET` y variantes |
| `ALL` | Todas |

**Auditoría de objetos**: se define un rol auditor (`pgaudit.role = 'auditor'`) y se le conceden privilegios sobre las tablas a auditar (`GRANT SELECT ON clientes.datos_sensibles TO auditor`); pgAudit registra los accesos que coinciden con esos privilegios, para cualquier usuario. Permite auditar en detalle solo las tablas sensibles.

### 3.2 Oracle: Unified Auditing

```text
 Políticas de auditoría unificada (CREATE AUDIT POLICY ... ; AUDIT POLICY ...)
   ├── Acciones de sistema y privilegios (ALTER SYSTEM, CREATE USER, GRANT ANY ...)
   ├── Acciones sobre objetos (SELECT, UPDATE ON fact.facturas)
   ├── Roles (uso de los privilegios de un rol)
   ├── Componentes (Data Pump, RMAN, Database Vault, Label Security, SQL*Loader)
   └── Condiciones (WHEN 'SYS_CONTEXT(''USERENV'',''IP_ADDRESS'') NOT IN (...)' EVALUATE PER SESSION)
        │
        ▼
 Registros en el AUDIT TRAIL unificado (esquema AUDSYS, vista UNIFIED_AUDIT_TRAIL)
   + auditoría obligatoria (mandatory): acciones de SYS en arranque/parada, cambios de la propia configuración de auditoría
   + opción de escribir en syslog / registro de eventos (según versión y parámetros)
        │
        ▼
 Gestión con DBMS_AUDIT_MGMT: purga, marcas de archivado, trabajos de limpieza
```

| Elemento | Descripción |
|---|---|
| **Políticas predefinidas** | `ORA_SECURECONFIG` (configuración de seguridad recomendada), `ORA_LOGON_FAILURES`, `ORA_ACCOUNT_MGMT`, `ORA_DATABASE_PARAMETER`, `ORA_CIS_RECOMMENDATIONS` y otras según versión |
| `AUDIT POLICY p [BY usuarios | EXCEPT usuarios] [WHENEVER [NOT] SUCCESSFUL]` | Activación selectiva |
| `AUDIT_UNIFIED_ENABLED_POLICIES` | Vista de políticas activas |
| **Modo puro** | Solo auditoría unificada (sin la auditoría tradicional); en 23ai la auditoría tradicional está retirada |
| **Fine-Grained Auditing** (`DBMS_FGA`) | Auditoría por **condición sobre los datos** (por ejemplo, consultas que acceden a filas con `salario > 100000` o a ciertas columnas) |
| Roles | `AUDIT_ADMIN` (configurar), `AUDIT_VIEWER` (consultar): segregación de funciones |

### 3.3 Centralización y protección

```text
 Bases de datos (PostgreSQL / Oracle / servicios gestionados)
   │ pgAudit en el log → agente (Alloy, Fluent Bit) / exportación a CloudWatch, Log Analytics
   │ Unified audit trail → syslog / Audit Vault agent / Data Safe / consulta periódica
   ▼
 Almacén de auditoría central (inmutable, retención normativa, acceso restringido)
   ├── SIEM (correlación, alertas, casos)
   ├── Oracle Audit Vault and Database Firewall (AVDF) / Data Safe (informes, alertas)
   └── Informes de cumplimiento periódicos
```

| Medida | Motivo |
|---|---|
| **Enviar fuera** de la base de datos y del servidor con rapidez | Un administrador o atacante con control del servidor no puede borrar lo ya enviado |
| **Almacén inmutable** (WORM, Object Lock, índices de solo anexado del SIEM) | Integridad de la evidencia |
| **Acceso restringido** y auditado al propio almacén | Los auditados no deben poder consultar ni alterar |
| **Sincronización horaria** | Correlación precisa |
| **Alertas** sobre eventos críticos | Detección en tiempo cercano al real |
| **Alertas por ausencia** de registros de auditoría | Detectar auditoría desactivada o rota |

### 3.4 Auditoría en servicios gestionados

| Servicio | Mecanismo |
|---|---|
| RDS/Aurora PostgreSQL | pgAudit (parámetro y extensión soportados) → logs a CloudWatch Logs; actividad de la API en CloudTrail; **Database Activity Streams** (Aurora y algunas versiones de RDS) envía la actividad a Kinesis, cifrada, fuera del control del DBA |
| Azure Flexible Server | pgAudit + diagnósticos a Log Analytics; Activity Log |
| RDS for Oracle | Auditoría unificada (o tradicional en versiones antiguas) exportable a CloudWatch Logs |
| OCI / Autonomous | Auditoría unificada, **Data Safe** (recopilación, informes, alertas) |
| Plano de control de la nube | CloudTrail / Activity Log / OCI Audit (S62D4) |

---

## 4. Funcionamiento interno

### 4.1 pgAudit: sesión frente a objeto

| Tipo | Configuración | Resultado |
|---|---|---|
| **Sesión** | `pgaudit.log = 'ddl, role'` (global, por base de datos o por rol con `ALTER ROLE ... SET`) | Registra todas las sentencias de esas clases |
| **Objeto** | `pgaudit.role = 'auditor'` + `GRANT` de privilegios sobre objetos al rol `auditor` | Registra los accesos a esos objetos (lectura/escritura según los privilegios concedidos al auditor) |

Formato de una línea de pgAudit (dentro del log de PostgreSQL):

```text
AUDIT: SESSION,12,1,ROLE,GRANT,,,GRANT app_erp_rw TO app_nueva;,<not logged>
AUDIT: OBJECT,45,1,READ,SELECT,TABLE,clientes.datos_sensibles,"SELECT iban_cifrado FROM clientes.datos_sensibles WHERE cliente_id = $1",<not logged>
```

Campos: tipo (SESSION/OBJECT), identificador de sentencia, subsentencia, clase, comando, tipo y nombre del objeto, sentencia, parámetros (`<not logged>` salvo `pgaudit.log_parameter = on`). El usuario, la base de datos y el origen vienen del `log_line_prefix`.

### 4.2 Unified Auditing: escritura y rendimiento

- Los registros se escriben de forma eficiente (en versiones recientes, directamente en tablas internas del esquema `AUDSYS`, con opciones de escritura en cola según versión).
- El impacto depende del **volumen de eventos auditados**: auditar todos los `SELECT` de una tabla muy consultada tiene coste; auditar cambios de privilegios es despreciable.
- Las **condiciones** (`WHEN ... EVALUATE PER SESSION/STATEMENT/INSTANCE`) permiten auditar solo, por ejemplo, accesos desde fuera de los servidores de aplicación.
- La auditoría de **SYS** y de las operaciones administrativas (arranque, parada, conexiones `AS SYSDBA`) es obligatoria y se registra también en archivos del sistema operativo cuando la base de datos no está abierta.

### 4.3 Purga y retención

| Motor | Gestión |
|---|---|
| Oracle | `DBMS_AUDIT_MGMT.SET_LAST_ARCHIVE_TIMESTAMP` (marca hasta dónde se ha archivado/enviado) + `CLEAN_AUDIT_TRAIL` o un trabajo de purga periódico (`CREATE_PURGE_JOB` con `use_last_arch_timestamp`): solo se purga lo ya enviado al almacén central |
| PostgreSQL | Rotación de logs (S60D5); la retención real está en el almacén central |
| Almacén central | Políticas de retención por normativa (por ejemplo, 1 año en línea + archivo) |

### 4.4 Evasión de la auditoría

| Técnica de evasión | Contramedida |
|---|---|
| Desactivar la auditoría (`ALTER SYSTEM`, `NOAUDIT`, cambiar `pgaudit.log`) | Auditar los cambios de la propia auditoría (Oracle: obligatorio; PostgreSQL: `pgaudit.log` incluye `MISC_SET`/`ROLE`/`DDL`, y alertas por cambios de configuración en `postgresql.auto.conf`) + alertas por ausencia de registros |
| Borrar registros locales | Envío inmediato fuera del servidor; almacén inmutable |
| Usar cuentas compartidas o técnicas | Identidad individual, prohibir el uso interactivo de cuentas de aplicación |
| Superusuario/SYSDBA con acceso al SO | Segregación de funciones, Database Vault (Oracle), PAM con grabación de sesiones, monitorización externa (Database Activity Streams, Database Firewall) |
| Acceso directo a archivos de datos o backups | Cifrado (día 1), control de acceso al SO y al almacenamiento |

---

## 5. Conceptos técnicos importantes

### 5.1 Política de auditoría mínima recomendada

| Evento | PostgreSQL | Oracle |
|---|---|---|
| Conexiones y fallos de autenticación | `log_connections = on` (y `log_disconnections`) | `ORA_LOGON_FAILURES`; política de inicios de sesión de usuarios privilegiados |
| Gestión de roles y privilegios | `pgaudit.log` incluye `role` | `ORA_ACCOUNT_MGMT`, auditoría de `GRANT`/`REVOKE` |
| DDL | `pgaudit.log` incluye `ddl` | Política de DDL sobre esquemas de aplicación |
| Configuración del sistema | `ALTER SYSTEM` (incluido en `ddl`/`misc`), cambios de `pg_hba.conf` (fuera de la BD: integridad de archivos) | `ORA_DATABASE_PARAMETER`, `ORA_SECURECONFIG` |
| Acciones de superusuario / SYSDBA | `pgaudit.log` completo para roles administradores (`ALTER ROLE dba_x SET pgaudit.log = 'all'`) | Auditoría obligatoria de SYS + política para usuarios con roles DBA |
| Datos sensibles | Auditoría de objetos (`pgaudit.role`) | Políticas de objeto y FGA |
| Exportaciones | `COPY` (clases READ/WRITE), uso de `pg_dump` (conexiones con `application_name`) | Componente Data Pump |

### 5.2 Volumen y rendimiento

- Estimar el volumen antes de activar: número de sentencias auditadas por segundo × tamaño medio del registro.
- Evitar `pgaudit.log = 'all'` o `log_statement = 'all'` para todos los usuarios en sistemas con mucha carga; reservarlo para roles administrativos o investigaciones puntuales.
- En Oracle, evitar políticas de `SELECT` sobre tablas muy consultadas sin condiciones; usar FGA con condiciones sobre columnas/filas sensibles.
- Medir el impacto en un entorno de pruebas con carga realista.

### 5.3 Privacidad en los registros de auditoría

- Los textos de sentencias pueden contener datos personales (literales en `WHERE`, valores en `INSERT`): las aplicaciones deberían usar **parámetros** (no aparecen salvo `pgaudit.log_parameter`), y el almacén de auditoría debe tratarse como datos sensibles.
- Minimizar (no registrar parámetros), proteger el acceso y aplicar retención definida.

### 5.4 Cumplimiento: ejemplos de requisitos

| Norma | Requisito relacionado |
|---|---|
| **PCI DSS** (requisito 10) | Registrar accesos individuales a datos de titulares, acciones de administradores, accesos a los registros de auditoría, intentos de acceso fallidos, cambios en mecanismos de autenticación; proteger y revisar los registros; retención de al menos un año (tres meses disponibles de inmediato) |
| **RGPD** | Capacidad de demostrar la seguridad del tratamiento y detectar brechas (art. 32–33) |
| **SOX** | Control de cambios y accesos a sistemas financieros |
| **ENS** | Registro de actividad de usuarios y protección de los registros según categoría del sistema |

---

## 6. Ejemplos ilustrativos

### 6.1 pgAudit: configuración base y auditoría de objetos

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,pgaudit'
pgaudit.log = 'role, ddl'
pgaudit.log_catalog = off              # no registrar consultas a catálogos del sistema (ruido)
pgaudit.log_parameter = off            # no registrar valores (privacidad)
pgaudit.log_relation = on              # una línea por relación en sentencias con varias tablas
pgaudit.role = 'auditor'
log_connections = on
log_disconnections = on
log_line_prefix = '%m [%p] user=%u db=%d app=%a client=%h '
```

```sql
CREATE EXTENSION IF NOT EXISTS pgaudit;

-- Auditoría de objetos: tablas sensibles
CREATE ROLE auditor NOLOGIN;
GRANT SELECT, UPDATE, DELETE ON clientes.datos_sensibles TO auditor;
GRANT SELECT ON rrhh.nominas TO auditor;

-- Auditoría completa para los administradores
ALTER ROLE dba_lopez SET pgaudit.log = 'all';
ALTER ROLE dba_ruiz  SET pgaudit.log = 'all';
```

**Qué representa:** auditoría de sesión de cambios de roles y DDL para todos, auditoría completa de las sesiones de los administradores y auditoría de objetos solo para las tablas sensibles (cualquier usuario que lea o modifique esas tablas queda registrado). Los registros van al log y de ahí al almacén central (S60D5). `ALTER ROLE ... SET` puede ser revertido por un superusuario: los cambios a la configuración de auditoría deben vigilarse.

### 6.2 Oracle: políticas de auditoría unificada

```sql
-- Políticas predefinidas
AUDIT POLICY ORA_SECURECONFIG;
AUDIT POLICY ORA_LOGON_FAILURES WHENEVER NOT SUCCESSFUL;
AUDIT POLICY ORA_ACCOUNT_MGMT;

-- Acciones de usuarios administradores
CREATE AUDIT POLICY pol_admin_dba
  ACTIONS ALL
  ONLY TOPLEVEL;
AUDIT POLICY pol_admin_dba BY dba_lopez, dba_ruiz;

-- Acceso a datos sensibles desde fuera de los servidores de aplicación
CREATE AUDIT POLICY pol_nominas_fuera_app
  ACTIONS SELECT, UPDATE, DELETE ON rrhh.nominas
  WHEN 'SYS_CONTEXT(''USERENV'', ''IP_ADDRESS'') NOT IN (''10.40.16.10'', ''10.40.16.11'')'
  EVALUATE PER SESSION;
AUDIT POLICY pol_nominas_fuera_app;

-- Exportaciones con Data Pump
CREATE AUDIT POLICY pol_datapump ACTIONS COMPONENT = DATAPUMP ALL;
AUDIT POLICY pol_datapump;

SELECT policy_name, enabled_option, entity_name, success, failure FROM audit_unified_enabled_policies;
```

**Qué representa:** configuración de seguridad recomendada por Oracle, fallos de inicio de sesión, gestión de cuentas, todas las acciones de nivel superior de los DBA nominales, accesos a nóminas solo cuando no proceden de los servidores de aplicación (condición), y exportaciones de Data Pump. `ONLY TOPLEVEL` evita registrar las sentencias internas ejecutadas por código PL/SQL (reduce volumen). Los nombres de políticas predefinidas disponibles dependen de la versión.

### 6.3 Oracle: Fine-Grained Auditing sobre columnas sensibles

```sql
BEGIN
  DBMS_FGA.ADD_POLICY(
    object_schema   => 'RRHH',
    object_name     => 'EMPLEADOS',
    policy_name     => 'FGA_SALARIOS_ALTOS',
    audit_condition => 'SALARIO > 100000',
    audit_column    => 'SALARIO,IBAN',
    statement_types => 'SELECT,UPDATE',
    audit_column_opts => DBMS_FGA.ANY_COLUMNS);
END;
/
```

**Qué representa:** solo se auditan las consultas y actualizaciones que acceden a las columnas `SALARIO` o `IBAN` de filas con salario superior a 100 000: auditoría precisa y de bajo volumen sobre los datos más sensibles. Los registros aparecen en `UNIFIED_AUDIT_TRAIL` (con auditoría unificada).

### 6.4 Consulta y envío del audit trail de Oracle

```sql
-- Últimos fallos de inicio de sesión y cambios de privilegios
SELECT event_timestamp, dbusername, os_username, userhost, client_program_name,
       action_name, object_schema, object_name, return_code, unified_audit_policies
FROM   unified_audit_trail
WHERE  event_timestamp > SYSTIMESTAMP - INTERVAL '1' DAY
AND    (action_name IN ('LOGON') AND return_code <> 0
        OR action_name IN ('GRANT', 'REVOKE', 'CREATE USER', 'ALTER USER', 'DROP USER'))
ORDER  BY event_timestamp DESC;

-- Purga de lo ya enviado al almacén central (marca de archivado actualizada por el proceso de envío)
BEGIN
  DBMS_AUDIT_MGMT.SET_LAST_ARCHIVE_TIMESTAMP(
    audit_trail_type  => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    last_archive_time => SYSTIMESTAMP - INTERVAL '2' DAY);
  DBMS_AUDIT_MGMT.CLEAN_AUDIT_TRAIL(
    audit_trail_type        => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    use_last_arch_timestamp => TRUE);
END;
/
```

**Qué representa:** consulta de eventos críticos recientes (que normalmente se analizan en el SIEM, no a mano) y purga segura: solo se elimina de la base de datos lo que ya está en el almacén central (la marca de archivado la fija el proceso de envío). Debe ejecutarlo un usuario con `AUDIT_ADMIN`, distinto de los DBA operativos.

### 6.5 Reglas de alerta en el SIEM (ejemplos)

```text
R1  Más de 10 fallos de autenticación del mismo usuario o IP en 5 min            → alerta seguridad
R2  GRANT de roles administrativos (rds_superuser, DBA, pg_*_all_data)            → alerta inmediata
R3  Cambio de configuración de auditoría (pgaudit.*, NOAUDIT, CLEAN_AUDIT_TRAIL)  → alerta inmediata
R4  Acceso a tablas sensibles desde origen no autorizado (pgAudit OBJECT / FGA)   → alerta
R5  Conexión interactiva (psql, sqlplus, SQL Developer) con usuario de aplicación → alerta
R6  Volumen de lectura anómalo de una tabla sensible (frente a la línea base)    → investigación
R7  Ausencia de registros de auditoría de una base de datos durante > 15 min      → alerta (auditoría rota)
```

**Qué representa:** la auditoría solo es útil si alguien la mira: reglas de detección en el SIEM sobre los eventos más relevantes, incluida la ausencia de eventos (posible desactivación). Los umbrales se ajustan a cada entorno.

---

## 7. Auditoría en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Mecanismo principal | **pgAudit** (extensión) + parámetros de log | **Unified Auditing** (integrado) |
| Auditoría por objeto | `pgaudit.role` + privilegios al rol auditor | Políticas `ACTIONS ... ON objeto` |
| Auditoría condicional/por datos | No nativa (vistas, disparadores, lógica propia) | Condiciones `WHEN`, **FGA** |
| Destino | Log del servidor → pipeline de logs | Tablas `AUDSYS` / syslog → AVDF, Data Safe, SIEM |
| Auditoría obligatoria de administradores | No (configurarla) | Sí (SYS, operaciones administrativas) |
| Segregación | Rol separado para la configuración; control de superusuarios | `AUDIT_ADMIN` / `AUDIT_VIEWER`, Database Vault |
| Herramientas del fabricante | — | Audit Vault and Database Firewall, Data Safe |

---

## 8. Enfoque profesional DBA

- **Definir una política de auditoría basada en riesgo**: autenticación, privilegios, DDL, acciones administrativas, datos sensibles, exportaciones y cambios de la propia auditoría.
- **Implementar** con pgAudit (sesión + objetos) y Unified Auditing (políticas predefinidas, propias, condicionales y FGA).
- **Identidades individuales**; nada de cuentas compartidas.
- **Enviar los registros fuera** inmediatamente, a un almacén **inmutable** con acceso restringido; purgar en origen solo lo enviado.
- **Segregación de funciones**: la auditoría no la controlan los auditados.
- **Alertar y revisar**, incluida la ausencia de registros.
- **Medir el impacto** y minimizar datos personales en los registros.

---

## 9. Consideraciones técnicas

- **`log_statement = 'all'` y `pgaudit.log = 'all'`** generan grandes volúmenes.
- **Los superusuarios/SYSDBA** pueden alterar la configuración: compensar con controles externos.
- **Los registros locales** pueden borrarse si no se envían rápido.
- **Las sentencias** pueden contener datos personales.
- **La auditoría tradicional de Oracle** está retirada en 23ai: migrar a auditoría unificada.
- **Los servicios gestionados** tienen sus propios mecanismos y limitaciones (parámetros, exportación de logs).
- **Las políticas predefinidas** y las opciones dependen de la versión.

---

## 10. Resumen conceptual

- La **auditoría** registra de forma fiable y protegida quién hizo qué, cuándo, desde dónde y con qué resultado, para **detectar**, **investigar**, **cumplir** y **disuadir**.
- **Qué auditar**: autenticación, privilegios, acciones privilegiadas, DDL, datos sensibles, exportaciones, cambios de la auditoría.
- **PostgreSQL**: parámetros de log + **pgAudit** (clases de sesión, auditoría de objetos con `pgaudit.role`). **Oracle**: **Unified Auditing** (políticas, condiciones, componentes, auditoría obligatoria), **FGA**, `DBMS_AUDIT_MGMT`.
- **Protección**: envío fuera del servidor, almacén **inmutable**, acceso restringido, **segregación de funciones**, alertas por cambios y ausencias.
- **Equilibrio**: basada en riesgo, impacto medido, privacidad en los registros, retención según normativa.

---

## 11. Referencias y documentación

- [pgAudit](https://github.com/pgaudit/pgaudit)
- [PostgreSQL — Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Oracle Database Security Guide 19c — Auditing Database Activity (Unified Auditing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database PL/SQL Packages — DBMS_FGA](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_FGA.html)
- [Oracle Database PL/SQL Packages — DBMS_AUDIT_MGMT](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_AUDIT_MGMT.html)
- [Oracle Audit Vault and Database Firewall](https://docs.oracle.com/en/database/oracle/audit-vault-database-firewall/)
- [Oracle Data Safe — Activity Auditing](https://docs.oracle.com/en-us/iaas/data-safe/index.html)
- [Amazon Aurora — Database Activity Streams](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/DBActivityStreams.html)
- [PCI Security Standards Council — PCI DSS v4.0](https://www.pcisecuritystandards.org/document_library/)
