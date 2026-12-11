# Auditoría en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los archivos de auditoría del sistema operativo (`AUDIT_FILE_DEST`) se mencionaron en [S18D4](S18D4_ARCHIVOS_FISICOS.md) (sección 2.5); los usuarios, roles, privilegios y perfiles cuya actividad se audita, en [S21D1](S21D1_USUARIOS.md)–[S21D4](S21D4_PROFILES.md). Este documento estudia la **auditoría de bases de datos Oracle**: sus objetivos; la **auditoría unificada** (12c+) frente a la **tradicional** (desaconsejada en 21c y retirada en 23ai); los modos **mixto** y **puro**; las **políticas de auditoría** (`CREATE AUDIT POLICY`: privilegios, acciones, roles, condiciones, evaluación) y su activación (`AUDIT POLICY ... BY / EXCEPT / WHENEVER SUCCESSFUL`); las **políticas predefinidas**; la **auditoría obligatoria**; la auditoría de **usuarios administrativos**; la **auditoría de grano fino** (`DBMS_FGA`); el **almacenamiento** del registro (esquema `AUDSYS`, tablespace, archivos de desbordamiento, *syslog*); la **gestión del ciclo de vida** con `DBMS_AUDIT_MGMT` (archivado, purga, trabajos); el **impacto en el rendimiento**; la **protección** del registro (Audit Vault and Database Firewall, SIEM); y el diseño de una estrategia de auditoría. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La **auditoría** registra **quién hizo qué, cuándo, desde dónde y con qué resultado** en la base de datos. Responde a varias necesidades:

| Objetivo | Ejemplos |
| --- | --- |
| **Rendición de cuentas** | Saber quién modificó un dato o un privilegio |
| **Detección** | Intentos de acceso fallidos, uso de privilegios administrativos, accesos fuera de horario |
| **Investigación** de incidentes | Reconstruir lo ocurrido tras una sospecha de abuso o de intrusión |
| **Cumplimiento** | Requisitos regulatorios (PCI DSS, SOX, RGPD, normativa sectorial) y *benchmarks* (CIS, STIG) |
| **Disuasión** | Los usuarios saben que sus acciones quedan registradas |

Una auditoría mal diseñada es tan problemática como su ausencia: auditar **todo** genera volúmenes inmanejables, consume recursos y oculta lo importante; auditar **poco** deja sin evidencias justo cuando hacen falta. Además, el registro de auditoría debe estar **protegido** frente a quienes son auditados (incluidos los DBA).

---

## 2. Fundamentos y conceptos

### 2.1. Auditoría unificada y tradicional

| Aspecto | Auditoría **tradicional** | Auditoría **unificada** (12c+) |
| --- | --- | --- |
| Configuración | `AUDIT_TRAIL`, sentencias `AUDIT` por sentencia/privilegio/objeto | **Políticas** con nombre (`CREATE AUDIT POLICY`) |
| Destinos | `SYS.AUD$`, `SYS.FGA_LOG$`, archivos del SO, XML, *syslog* | **Un único registro**: `AUDSYS.AUD$UNIFIED`, vista **`UNIFIED_AUDIT_TRAIL`** |
| Fuentes | Base de datos, FGA, SYS (en archivos) | Base de datos, FGA, RMAN, Data Pump, SQL*Loader, Database Vault, Label Security, RAS... |
| Administración | Privilegio `AUDIT SYSTEM` | Roles **`AUDIT_ADMIN`** y **`AUDIT_VIEWER`** (separación de funciones) |
| Situación | **Desaconsejada** en 21c; **retirada** en 23ai | La estándar |

### 2.2. Modo mixto y modo puro

| Modo | Funcionamiento | Cómo se identifica |
| --- | --- | --- |
| **Mixto** (por defecto en bases creadas o actualizadas en 12c–19c) | Ambas auditorías funcionan: la tradicional según `AUDIT_TRAIL` y la unificada con las políticas activas | `V$OPTION WHERE parameter = 'Unified Auditing'` = `FALSE` |
| **Puro** | Solo la unificada; `AUDIT_TRAIL` y las sentencias tradicionales no tienen efecto | `V$OPTION ... = 'TRUE'`; en 19c se activa reenlazando el binario (`make -f ins_rdbms.mk uniaud_on ioracle`) con la base parada; en 23ai es el único modo |

La migración a la auditoría unificada (pura) es una tarea habitual: consiste en traducir la configuración tradicional a políticas, comprobar los volúmenes y reenlazar.

### 2.3. Políticas de auditoría unificada

```sql
CREATE AUDIT POLICY nombre
  [PRIVILEGES privilegio, ...]
  [ACTIONS accion [ON objeto], ...  |  ACTIONS ALL ON objeto]
  [ACTIONS COMPONENT = DATAPUMP | DIRECT_LOAD | OLS | DV | XS ...]
  [ROLES rol, ...]
  [WHEN 'condición' EVALUATE PER STATEMENT | SESSION | INSTANCE]
  [ONLY TOPLEVEL]                       -- 19c+: solo sentencias de nivel superior
  [CONTAINER = ALL | CURRENT];
```

| Componente | Audita |
| --- | --- |
| `PRIVILEGES` | El **uso** de privilegios de sistema (`SELECT ANY TABLE`, `ALTER SYSTEM`...) |
| `ACTIONS` | Acciones (sentencias) de forma global (`CREATE TABLE`, `LOGON`, `ALTER USER`) o sobre objetos concretos (`SELECT ON hr.empleados`) |
| `ROLES` | El uso de los privilegios recibidos mediante esos roles |
| `ACTIONS COMPONENT` | Operaciones de Data Pump, cargas directas, Database Vault, Label Security, Real Application Security |
| **`WHEN ... EVALUATE`** | Condición (con `SYS_CONTEXT`) que decide si se audita, evaluada por sentencia, sesión o instancia |
| **`ONLY TOPLEVEL`** | Excluye las sentencias ejecutadas dentro de PL/SQL (reduce el volumen) |
| Columnas (23ai) | Políticas sobre columnas concretas de una tabla (confirmar en la versión) |

| Activación | Efecto |
| --- | --- |
| `AUDIT POLICY p` | Para todos los usuarios |
| `AUDIT POLICY p BY u1, u2` | Solo para esos usuarios |
| `AUDIT POLICY p EXCEPT u1` | Para todos salvo esos |
| `AUDIT POLICY p BY USERS WITH GRANTED ROLES r` | Para los usuarios que tienen el rol (directa o indirectamente) |
| `WHENEVER [NOT] SUCCESSFUL` | Solo éxitos o solo fallos |
| `NOAUDIT POLICY p` | Desactivar |

### 2.4. Políticas predefinidas

| Política | Contenido | Activa por defecto |
| --- | --- | --- |
| **`ORA_SECURECONFIG`** | Acciones y privilegios relevantes para la seguridad (gestión de usuarios y roles, `ALTER SYSTEM`, `CREATE ANY`, `DROP ANY`...) | Sí, en bases nuevas (desde 12.2) |
| **`ORA_LOGON_FAILURES`** | Inicios de sesión **fallidos** | Sí, en bases nuevas |
| `ORA_ACCOUNT_MGMT` | Gestión de cuentas | No |
| `ORA_DATABASE_PARAMETER` | Cambios de parámetros | No |
| `ORA_CIS_RECOMMENDATIONS` | Recomendaciones CIS | No |
| `ORA_STIG_RECOMMENDATIONS` (versiones recientes) | Recomendaciones STIG | No |
| `ORA_DV_*`, `ORA_RAS_*` | Database Vault y Real Application Security | No |
| `ORA_LOGIN_LOGOUT` (23ai) / `ORA_LOGON_LOGOFF` (versiones recientes) | Inicios y finales de sesión | Confirmar en la versión |

`AUDIT_UNIFIED_ENABLED_POLICIES` muestra las activas; `AUDIT_UNIFIED_POLICIES`, el contenido de cada una.

### 2.5. Auditoría obligatoria y de usuarios administrativos

| Elemento | Comportamiento |
| --- | --- |
| **Auditoría obligatoria** | Se registra **siempre**, sin configuración: cambios en la configuración de la auditoría (`CREATE/ALTER/DROP AUDIT POLICY`, `AUDIT`, `NOAUDIT`), operaciones de `DBMS_FGA` y `DBMS_AUDIT_MGMT`, `ALTER TABLE` sobre las tablas de auditoría |
| Arranque y parada, conexiones `SYSDBA`/`SYSOPER` con la base cerrada | Se registran en archivos del SO (`AUDIT_FILE_DEST`) |
| **Usuarios administrativos** (`SYS` y conexiones `SYSDBA`...) | En la auditoría unificada se auditan con **políticas** como cualquier otro usuario (por ejemplo, `AUDIT POLICY p BY SYS`); se recomienda auditar las **sentencias de nivel superior** de los usuarios administrativos (`ONLY TOPLEVEL`) |
| Tradicional | `AUDIT_SYS_OPERATIONS = TRUE` (por defecto `TRUE` desde 12c) registraba las acciones de `SYS` en archivos del SO |

### 2.6. Auditoría de grano fino (`DBMS_FGA`)

| Aspecto | Detalle |
| --- | --- |
| Función | Auditar el acceso a **datos concretos**: por ejemplo, consultas que devuelven filas con `salario > 100000` o que acceden a la columna `numero_tarjeta` |
| Definición | `DBMS_FGA.ADD_POLICY(object_schema, object_name, policy_name, audit_condition, audit_column, statement_types, handler_module, audit_column_opts)` |
| Resultado | En la auditoría unificada, registros en `UNIFIED_AUDIT_TRAIL` (`AUDIT_TYPE = 'FineGrainedAudit'`), con el texto SQL y las variables de enlace |
| Manejador | Procedimiento opcional que se ejecuta al cumplirse la condición (alerta en tiempo real) |
| Licencia | Incluida en Enterprise Edition |

### 2.7. Información registrada

Columnas principales de **`UNIFIED_AUDIT_TRAIL`**:

| Grupo | Columnas |
| --- | --- |
| Cuándo | `EVENT_TIMESTAMP` (y `EVENT_TIMESTAMP_UTC` en versiones recientes) |
| Quién | `DBUSERNAME`, `DBPROXY_USERNAME`, `OS_USERNAME`, `EXTERNAL_USERID`, `GLOBAL_USERID`, `CURRENT_USER` |
| Desde dónde | `USERHOST`, `TERMINAL`, `CLIENT_PROGRAM_NAME`, `AUTHENTICATION_TYPE` (incluye la dirección IP del cliente) |
| Qué | `ACTION_NAME`, `OBJECT_SCHEMA`, `OBJECT_NAME`, `SQL_TEXT`, `SQL_BINDS`, `SYSTEM_PRIVILEGE_USED` |
| Resultado | **`RETURN_CODE`** (0 = éxito; si no, el número de error, como 1017 para credenciales incorrectas) |
| Por qué | `UNIFIED_AUDIT_POLICIES` (políticas que generaron el registro) |
| Contexto | `SESSIONID`, `CON_ID`, `INSTANCE_ID`, `DBID`, `TRANSACTION_ID`, `SCN` |

---

## 3. Arquitectura y componentes

### 3.1. Almacenamiento del registro unificado

| Elemento | Detalle |
| --- | --- |
| Tabla | `AUDSYS.AUD$UNIFIED` (particionada por intervalo de tiempo), en `SYSAUX` por defecto |
| Ubicación | `DBMS_AUDIT_MGMT.SET_AUDIT_TRAIL_LOCATION` para moverla a un **tablespace propio** (recomendado) |
| Escritura | Desde 12.2, los registros se escriben **directamente** en la tabla (en 12.1 había una cola en la SGA con modo *queued* o *immediate*) |
| **Archivos de desbordamiento** | Si la tabla no es escribible (base en solo lectura, tablespace lleno, *standby*), los registros se escriben en archivos `.bin` en `$ORACLE_BASE/audit/<SID>/`; se cargan con `DBMS_AUDIT_MGMT.LOAD_UNIFIED_AUDIT_FILES` |
| *Syslog* / registro de eventos | `UNIFIED_AUDIT_SYSTEMLOG` (19c, Unix) envía un resumen de los registros a *syslog*; `UNIFIED_AUDIT_COMMON_SYSTEMLOG` para los registros de políticas comunes en CDB |
| CDB | Cada PDB tiene su registro; las políticas comunes se definen en la raíz; `CDB_UNIFIED_AUDIT_TRAIL` desde la raíz |

### 3.2. Gestión del ciclo de vida (`DBMS_AUDIT_MGMT`)

| Operación | Procedimiento |
| --- | --- |
| Mover el registro a otro tablespace | `SET_AUDIT_TRAIL_LOCATION` |
| Cambiar el intervalo de partición | `ALTER_PARTITION_INTERVAL` |
| Marcar hasta dónde se ha **archivado** | `SET_LAST_ARCHIVE_TIMESTAMP` |
| **Purgar** | `CLEAN_AUDIT_TRAIL` (con `use_last_arch_timestamp => TRUE` para purgar solo lo archivado) |
| Purga periódica | `CREATE_PURGE_JOB` |
| Cargar archivos de desbordamiento | `LOAD_UNIFIED_AUDIT_FILES` |
| Configuración | `DBA_AUDIT_MGMT_CONFIG_PARAMS`, `DBA_AUDIT_MGMT_LAST_ARCH_TS`, `DBA_AUDIT_MGMT_CLEANUP_JOBS` |

El flujo habitual: **exportar o enviar** los registros a un repositorio externo (SIEM, Audit Vault) → **marcar** la fecha archivada → **purgar** lo archivado con un trabajo periódico.

### 3.3. Protección del registro

| Riesgo | Control |
| --- | --- |
| Un DBA borra o modifica registros | La tabla `AUD$UNIFIED` es de solo lectura (solo `DBMS_AUDIT_MGMT` puede purgar, y la purga queda auditada obligatoriamente) |
| Un DBA desactiva políticas | La configuración de la auditoría se audita obligatoriamente |
| Un `SYSDBA` puede, en último término, manipular la base | Enviar los registros **fuera** de la base en tiempo casi real: *syslog*, **Oracle Audit Vault and Database Firewall** (producto con licencia), SIEM |
| Separación de funciones | `AUDIT_ADMIN` a seguridad, `AUDIT_VIEWER` a auditores; los DBA operativos sin `AUDIT_ADMIN`; Database Vault para separar funciones de forma estricta |

---

## 4. Funcionamiento interno

### 4.1. Evaluación de una sentencia auditada

1. Al analizar o ejecutar una sentencia, Oracle determina qué **políticas activas** se aplican al usuario (por `BY`, `EXCEPT` o roles) y a la acción, privilegio u objeto.
2. Evalúa la condición `WHEN` según `EVALUATE PER` (por sentencia, por sesión —una vez por sesión— o por instancia).
3. Si corresponde, genera el registro con el resultado (`RETURN_CODE`), tenga éxito o falle, según `WHENEVER`.
4. Escribe el registro en `AUD$UNIFIED` (o en los archivos de desbordamiento).

Un único registro puede satisfacer varias políticas (la columna `UNIFIED_AUDIT_POLICIES` las lista todas).

### 4.2. Impacto en el rendimiento

| Factor | Efecto |
| --- | --- |
| Volumen de registros | Cada registro es una inserción: auditar `SELECT` en tablas de alta concurrencia o todas las acciones de las cuentas de aplicación puede añadir una carga apreciable |
| `SQL_TEXT` y `SQL_BINDS` | Aumentan el tamaño de los registros |
| Condiciones `EVALUATE PER STATEMENT` | Coste por sentencia |
| Sentencias dentro de PL/SQL | Multiplican los registros (`ONLY TOPLEVEL` lo evita) |
| Crecimiento de `SYSAUX` | Si no se mueve ni se purga ([S20D1](S20D1_TABLESPACES_ORACLE.md)) |

La regla práctica: auditar con **precisión** (acciones sensibles, usuarios privilegiados, objetos críticos, fallos) en lugar de todo, y medir el volumen generado antes y después de activar una política.

---

## 5. Conceptos técnicos importantes

### 5.1. Estrategia de auditoría

| Qué auditar | Política orientativa |
| --- | --- |
| Inicios de sesión **fallidos** | `ORA_LOGON_FAILURES` |
| Cambios de seguridad (usuarios, roles, privilegios, perfiles) | `ORA_SECURECONFIG`, `ORA_ACCOUNT_MGMT` |
| Cambios de configuración (`ALTER SYSTEM`, `ALTER DATABASE`) | `ORA_DATABASE_PARAMETER` |
| **Usuarios administrativos** y cuentas personales de DBA | Todas las sentencias de nivel superior |
| Uso de privilegios `ANY` | Política de `PRIVILEGES` |
| Acceso a **datos sensibles** (tablas con datos personales, financieros) | Acciones sobre esos objetos, o FGA con condiciones |
| Cambios de estructura (DDL) en producción | Política de `ACTIONS` de DDL, excluyendo las ventanas de despliegue si procede |
| Exportaciones (Data Pump) | `ACTIONS COMPONENT = DATAPUMP` |
| Cuentas de aplicación | Normalmente **no** todas sus acciones (volumen); sí las que salen de su patrón (por ejemplo, conexiones desde programas distintos del servidor de aplicaciones, con condiciones `WHEN`) |
| Inicios y finales de sesión | Según el requisito (pueden generar mucho volumen con *pools*) |

### 5.2. Auditoría de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Mecanismo nativo | Auditoría unificada con políticas | Parámetros de registro (`log_statement`, `log_connections`...) ([S15D4](S15D4_LOGS.md)) |
| Auditoría por objeto | Sí (políticas, FGA) | Extensión **pgAudit** |
| Destino | Tabla en la base, archivos, *syslog* | Registro del servidor |
| Gestión del ciclo de vida | `DBMS_AUDIT_MGMT` | Rotación de los registros |
| Auditoría condicional | `WHEN`, FGA | Limitada (pgAudit por rol/objeto) |
| Separación de funciones | `AUDIT_ADMIN`/`AUDIT_VIEWER` | Acceso a los archivos del servidor |

---

## 6. Ejemplos ilustrativos

### 6.1. Modo de auditoría y políticas activas

```sql
SELECT value AS auditoria_unificada_pura FROM v$option WHERE parameter = 'Unified Auditing';
SHOW PARAMETER audit_trail
SELECT policy_name, enabled_option, entity_name, entity_type, success, failure
FROM   audit_unified_enabled_policies;
```

```text
POLICY_NAME          ENABLED_OPTION  ENTITY_NAME  ENTITY_TYPE  SUCCESS FAILURE
-------------------- --------------- ------------ ------------ ------- -------
ORA_SECURECONFIG     BY USER         ALL USERS    USER         YES     YES
ORA_LOGON_FAILURES   BY USER         ALL USERS    USER         NO      YES
```

### 6.2. Auditar las sentencias de los administradores

```sql
CREATE AUDIT POLICY pol_admin_toplevel ACTIONS ALL ONLY TOPLEVEL;
AUDIT POLICY pol_admin_toplevel BY sys, system, jperez, mgarcia;
```

### 6.3. Acceso a datos sensibles

```sql
CREATE AUDIT POLICY pol_datos_clientes
  ACTIONS SELECT, INSERT, UPDATE, DELETE ON app_owner.clientes,
          SELECT, UPDATE ON app_owner.medios_pago;
-- Solo cuando el acceso no viene del servidor de aplicaciones
AUDIT POLICY pol_datos_clientes EXCEPT app_user;
```

### 6.4. Condición: conexiones de la cuenta de aplicación desde otros programas

```sql
CREATE AUDIT POLICY pol_app_fuera_de_patron
  ACTIONS ALL
  WHEN q'[SYS_CONTEXT('USERENV', 'SESSION_USER') = 'APP_USER'
          AND SYS_CONTEXT('USERENV', 'HOST') NOT IN ('appsrv01', 'appsrv02')]'
  EVALUATE PER SESSION
  ONLY TOPLEVEL;
AUDIT POLICY pol_app_fuera_de_patron;
```

`HOST` lo informa el cliente, así que es un indicador, no una garantía: se complementa con controles de red (*listener*, *firewall*).

### 6.5. Auditoría de grano fino

```sql
BEGIN
  DBMS_FGA.ADD_POLICY(
    object_schema   => 'APP_OWNER',
    object_name     => 'EMPLEADOS',
    policy_name     => 'FGA_SALARIOS_ALTOS',
    audit_condition => 'SALARIO > 100000',
    audit_column    => 'SALARIO',
    statement_types => 'SELECT, UPDATE');
END;
/
```

### 6.6. Consultar el registro

```sql
-- Inicios de sesión fallidos de las últimas 24 horas
SELECT event_timestamp, dbusername, os_username, userhost, client_program_name, return_code
FROM   unified_audit_trail
WHERE  action_name = 'LOGON' AND return_code <> 0
AND    event_timestamp > SYSTIMESTAMP - INTERVAL '1' DAY
ORDER  BY event_timestamp DESC;

-- Cambios de privilegios y usuarios de la última semana
SELECT event_timestamp, dbusername, action_name, object_name, sql_text
FROM   unified_audit_trail
WHERE  action_name IN ('GRANT', 'REVOKE', 'CREATE USER', 'ALTER USER', 'DROP USER', 'CREATE ROLE')
AND    event_timestamp > SYSTIMESTAMP - INTERVAL '7' DAY;
```

Las consultas sobre `UNIFIED_AUDIT_TRAIL` deben filtrar siempre por `EVENT_TIMESTAMP` para aprovechar el particionado.

### 6.7. Tablespace propio, archivado y purga

```sql
BEGIN
  DBMS_AUDIT_MGMT.SET_AUDIT_TRAIL_LOCATION(
    audit_trail_type           => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    audit_trail_location_value => 'AUDIT_DATA');

  DBMS_AUDIT_MGMT.CREATE_PURGE_JOB(
    audit_trail_type           => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    audit_trail_purge_interval => 24,                       -- horas
    audit_trail_purge_name     => 'PURGA_AUDITORIA_DIARIA',
    use_last_arch_timestamp    => TRUE);                    -- solo lo ya archivado
END;
/
-- El proceso de exportación al SIEM, tras enviar los registros, marca la fecha archivada:
BEGIN
  DBMS_AUDIT_MGMT.SET_LAST_ARCHIVE_TIMESTAMP(
    audit_trail_type  => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    last_archive_time => SYSTIMESTAMP - INTERVAL '1' DAY);
END;
/
```

### 6.8. Volumen por política

```sql
SELECT unified_audit_policies, COUNT(*) AS registros
FROM   unified_audit_trail
WHERE  event_timestamp > SYSTIMESTAMP - INTERVAL '1' DAY
GROUP  BY unified_audit_policies ORDER BY registros DESC;
```

---

## 7. Enfoque profesional DBA

- **Usar la auditoría unificada** y planificar la migración a modo puro (obligatoria en 23ai).
- **Diseñar la estrategia** con el área de seguridad y cumplimiento: qué auditar, con qué detalle, durante cuánto tiempo y quién lo revisa.
- **Auditar con precisión**: fallos de acceso, cambios de seguridad y configuración, usuarios administrativos, privilegios `ANY`, datos sensibles, exportaciones; usar condiciones y `ONLY TOPLEVEL`.
- **Gestionar el ciclo de vida**: tablespace propio, envío a un repositorio externo, marcado del archivado y purga periódica.
- **Proteger el registro** con separación de funciones (`AUDIT_ADMIN`, `AUDIT_VIEWER`) y envío fuera de la base.
- **Medir el impacto** de cada política (volumen y rendimiento) antes de activarla en producción.
- **Revisar** periódicamente los registros y generar informes y alertas sobre los eventos relevantes.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Auditar todas las acciones de las cuentas de aplicación | Volumen enorme, carga, `SYSAUX` lleno | Políticas precisas y condiciones |
| Registro en `SYSAUX` sin purga | Crecimiento sin límite | Tablespace propio y purga |
| Purgar sin archivar | Pérdida de evidencias | `use_last_arch_timestamp` |
| Seguir en modo mixto con `AUDIT_TRAIL=DB` y políticas unificadas | Doble registro y confusión | Migrar a unificada pura |
| Archivos de desbordamiento acumulados (*standby*, solo lectura) | Registros no visibles; espacio en disco | `LOAD_UNIFIED_AUDIT_FILES` |
| DBA con `AUDIT_ADMIN` | Pueden desactivar la auditoría que les afecta (aunque quede registrado) | Separación de funciones y envío externo |
| Condiciones basadas en datos que fija el cliente | Evasión | Combinar con controles de red |
| `SQL_BINDS` con datos sensibles en el registro | Exposición de datos en la propia auditoría | Proteger el acceso al registro |
| Consultas sin filtro de fecha | Lentitud | Filtrar por `EVENT_TIMESTAMP` |
| No revisar nunca los registros | Auditoría inútil | Alertas e informes periódicos |

---

## 9. Resumen conceptual

- La **auditoría** registra quién hizo qué, cuándo, desde dónde y con qué resultado; sirve para rendir cuentas, detectar, investigar y cumplir normativas.
- La **auditoría unificada** (12c+) reúne todas las fuentes en **`UNIFIED_AUDIT_TRAIL`** y se configura con **políticas**; la **tradicional** está desaconsejada en 21c y retirada en 23ai; el **modo puro** se activa en 19c reenlazando el binario.
- Las políticas (`CREATE AUDIT POLICY`) auditan **privilegios**, **acciones**, **roles** y **componentes**, con condiciones **`WHEN ... EVALUATE PER`** y **`ONLY TOPLEVEL`**, y se activan con **`AUDIT POLICY ... BY / EXCEPT / WHENEVER`**.
- **`ORA_SECURECONFIG`** y **`ORA_LOGON_FAILURES`** están activas por defecto en bases nuevas; la **auditoría obligatoria** registra siempre los cambios en la configuración de la auditoría.
- **`DBMS_FGA`** audita el acceso a datos concretos según condiciones.
- El registro se guarda en **`AUDSYS.AUD$UNIFIED`** (mejor en un tablespace propio), con **archivos de desbordamiento** y salida opcional a *syslog*; su ciclo de vida se gestiona con **`DBMS_AUDIT_MGMT`** (archivado, purga, trabajos).
- La **separación de funciones** (`AUDIT_ADMIN`, `AUDIT_VIEWER`), el envío **fuera de la base** y una estrategia **precisa** que equilibre cobertura y volumen son las claves de una auditoría útil.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Security Guide: Introduction to Auditing; Configuring Audit Policies](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/introduction-to-auditing.html)
- [Oracle Database 19c — Security Guide: Administering the Audit Trail (`DBMS_AUDIT_MGMT`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/administering-the-audit-trail.html)
- [Oracle Database 19c — SQL Language Reference: CREATE AUDIT POLICY (Unified Auditing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-AUDIT-POLICY-Unified-Auditing.html) y [AUDIT (Unified Auditing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/AUDIT-Unified-Auditing.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_FGA](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_FGA.html) y [DBMS_AUDIT_MGMT](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_AUDIT_MGMT.html)
- [Oracle Database 19c — Reference: `UNIFIED_AUDIT_TRAIL`, `AUDIT_UNIFIED_POLICIES`, `AUDIT_UNIFIED_ENABLED_POLICIES`, `UNIFIED_AUDIT_SYSTEMLOG`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 23ai — Upgrade Guide: Desupport of Traditional Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/23/upgrd/)
- [Oracle Audit Vault and Database Firewall — documentación](https://docs.oracle.com/en/database/oracle/audit-vault-database-firewall/)
