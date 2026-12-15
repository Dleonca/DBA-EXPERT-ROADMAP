# Semana 65 · Día 4 — Cloud, migraciones y seguridad empresarial: Hardening

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Bastionado (*hardening*) de servidores y bases de datos PostgreSQL y Oracle: referencias (CIS, STIG), sistema operativo, red, autenticación, privilegios mínimos, configuración segura, parches y verificación continua
> **Tecnologías:** CIS Benchmarks para PostgreSQL, Oracle Database y Linux; DISA STIGs; PostgreSQL 14–18; Oracle Database 19c/23ai (perfiles, `DBMS_PRIVILEGE_CAPTURE`, cuentas solo de esquema, DBSAT, Database Vault); OpenSCAP, InSpec, Ansible. Recomendaciones concretas dependen de la versión y del contexto.

---

## 1. Introducción

### 1.1 Definición

El **bastionado** o *hardening* es el proceso de **reducir la superficie de ataque** de un sistema eliminando lo innecesario (servicios, cuentas, privilegios, funciones, puertos) y configurando de forma segura lo necesario, siguiendo **referencias reconocidas** y verificándolo de forma **continua**. En bases de datos abarca el sistema operativo y la red donde se ejecutan, el propio motor (autenticación, privilegios, parámetros, funciones peligrosas) y las prácticas de operación (parches, cuentas, accesos administrativos).

### 1.2 Propósito

- **Prevenir** ataques: menos componentes expuestos, menos privilegios que abusar, configuraciones por defecto inseguras corregidas.
- **Limitar el impacto** de un compromiso (mínimo privilegio, segmentación).
- **Cumplir** requisitos (CIS, STIG, ENS, PCI DSS, ISO 27001) con evidencias verificables.
- **Mantener** la seguridad en el tiempo frente a la deriva de configuración.

### 1.3 Importancia y contexto

El cifrado (día 1), los certificados (día 2) y la auditoría (día 3) son piezas del bastionado; hoy se integran con el resto de controles en una **línea base de seguridad** aplicable a toda la flota. El bastionado se implementa como código (Ansible S56, Terraform S63, operadores S59) y se verifica automáticamente, igual que cualquier otro estándar de la plataforma (S62D3).

---

## 2. Fundamentos y conceptos

### 2.1 Referencias de bastionado

| Referencia | Descripción |
|---|---|
| **CIS Benchmarks** (Center for Internet Security) | Guías de configuración consensuadas por producto y versión: PostgreSQL, Oracle Database, distribuciones Linux, Kubernetes, nubes; niveles 1 (básico, bajo impacto) y 2 (defensa en profundidad) |
| **DISA STIGs** | Guías técnicas del Departamento de Defensa de EE. UU., muy detalladas (existen para PostgreSQL y Oracle) |
| **Guías de los fabricantes** | Oracle Database Security Guide (lista de verificación de seguridad), documentación de seguridad de PostgreSQL |
| **ENS / guías CCN-STIC** (España) | Guías de configuración segura para sistemas del sector público |
| **Herramientas del fabricante** | **DBSAT** (Database Security Assessment Tool, Oracle), Data Safe (evaluación de seguridad) |

### 2.2 Capas del bastionado

```text
 Plataforma / nube   : cuentas, IAM, barreras organizativas, cifrado, red privada (S62)
 Red                 : segmentación, cortafuegos, sin exposición pública, TLS (S62D5, S65D2)
 Sistema operativo   : mínimo software, parches, SELinux, cortafuegos local, SSH, usuarios, sysctl
 Motor               : autenticación, cuentas, privilegios, parámetros, funciones/paquetes peligrosos,
                       extensiones, auditoría, cifrado
 Datos               : clasificación, enmascaramiento, RLS/VPD, cifrado de columna
 Operación           : parches del motor, gestión de secretos (día 5), acceso privilegiado,
                       revisión periódica, respuesta a incidentes
```

### 2.3 Principios

| Principio | Aplicación |
|---|---|
| **Mínima funcionalidad** | Solo los paquetes, servicios, extensiones y opciones necesarios |
| **Mínimo privilegio** | Cada cuenta con lo imprescindible; sin superusuario para aplicaciones |
| **Denegación por defecto** | Red y `pg_hba.conf`/ACL: todo cerrado salvo lo explícitamente permitido |
| **Defensa en profundidad** | Varias capas independientes |
| **Configuración segura por defecto en el código** | Plantillas, roles de Ansible, módulos de Terraform, imágenes |
| **Verificación continua** | Escaneos automáticos de cumplimiento y detección de desviaciones |
| **Excepciones documentadas** | Cuando un control no se aplica, justificación, compensación y caducidad |

---

## 3. Arquitectura

### 3.1 Sistema operativo del servidor de base de datos

| Control | Implementación |
|---|---|
| Instalación mínima | Sin entorno gráfico ni servicios innecesarios |
| Parches del SO | Ciclo regular coordinado con las ventanas de la base de datos (*rolling* en clústeres, S56D3) |
| SELinux/AppArmor | En modo *enforcing* con las políticas del motor (contextos para directorios de datos no estándar) |
| Cortafuegos local | Solo los puertos de la base de datos, SSH desde redes de administración, métricas desde monitorización |
| SSH | Sin acceso directo de `root`, autenticación por clave/certificado, acceso a través de bastión o PAM, MFA |
| Cuentas | Usuario del motor (`postgres`, `oracle`) sin inicio de sesión interactivo directo (acceso con `sudo` auditado) |
| Sistemas de archivos | Datos, WAL/redo, logs y backups en volúmenes separados; `noexec`/`nodev` donde proceda |
| Permisos | Directorio de datos `0700`, archivos de configuración y claves con permisos mínimos |
| Parámetros del núcleo | Según el motor (memoria compartida, huge pages) y endurecimiento general (sysctl de red) |
| Registro e integridad | auditd, envío de logs, control de integridad de archivos críticos (`pg_hba.conf`, `sqlnet.ora`, binarios) |
| Sincronización horaria | chrony/NTP (auditoría y correlación) |

### 3.2 PostgreSQL: áreas de bastionado

| Área | Controles |
|---|---|
| **Escucha y red** | `listen_addresses` limitado a las interfaces necesarias; puerto no expuesto públicamente |
| **Autenticación** | `pg_hba.conf` mínimo, ordenado de lo específico a lo general, **sin `trust`** salvo socket local estrictamente controlado (preferible `peer`); `hostssl` + `scram-sha-256` o `cert`; regla final `reject`; `password_encryption = scram-sha-256` |
| **Cuentas** | Superusuarios mínimos y nominativos; roles de aplicación sin `SUPERUSER`, `CREATEROLE`, `CREATEDB`, `REPLICATION`, `BYPASSRLS`; `CONNECTION LIMIT`; `VALID UNTIL` para cuentas temporales; políticas de contraseñas (extensiones como `passwordcheck`/`credcheck` o autenticación externa) |
| **Privilegios por defecto** | Esquema `public`: desde PostgreSQL 15, `PUBLIC` ya no tiene `CREATE` (en versiones anteriores, revocarlo); `REVOKE ALL ON DATABASE ... FROM PUBLIC` y conceder `CONNECT` explícitamente; revisar `EXECUTE` de `PUBLIC` sobre funciones sensibles |
| **Funciones `SECURITY DEFINER`** | Fijar `search_path` en la función (evitar suplantación de objetos); revocar `EXECUTE` de `PUBLIC` |
| **Lenguajes y extensiones** | Sin lenguajes no confiables (`plpython3u`, `plperlu`) salvo necesidad; extensiones mínimas y revisadas |
| **Acceso a archivos y programas** | Roles `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` (y `COPY ... PROGRAM`) solo para quien lo necesite (equivalen a acceso al SO) |
| **Seguridad a nivel de fila** | RLS para multitenencia o separación de datos dentro de tablas |
| **Parámetros** | `ssl = on`, `ssl_min_protocol_version`, `log_connections`, pgAudit, `log_line_prefix` completo, `allow_alter_system = off` (PG 17+) en entornos declarativos, `statement_timeout`/`idle_in_transaction_session_timeout` para roles de aplicación |
| **Archivos** | `pg_hba.conf`, `postgresql.conf`, claves TLS con permisos restrictivos y gestionados como código |

### 3.3 Oracle: áreas de bastionado

| Área | Controles |
|---|---|
| **Cuentas predeterminadas** | Bloqueadas y caducadas salvo las necesarias; contraseñas por defecto cambiadas (`DBA_USERS_WITH_DEFPWD`); en versiones recientes muchas cuentas del sistema son **solo de esquema** (sin contraseña) |
| **Perfiles de contraseña** | `FAILED_LOGIN_ATTEMPTS`, `PASSWORD_LOCK_TIME`, `PASSWORD_LIFE_TIME`/`PASSWORD_GRACE_TIME` (según política), `PASSWORD_REUSE_*`, función de verificación (`ORA12C_STRONG_VERIFY_FUNCTION` o propia), `INACTIVE_ACCOUNT_TIME` |
| **Cuentas solo de esquema** (18c+) | Propietarios de esquemas de aplicación sin contraseña (`NO AUTHENTICATION`): nadie inicia sesión con ellos |
| **Privilegios** | Sin `DBA`/`ANY` para aplicaciones; **análisis de privilegios** (`DBMS_PRIVILEGE_CAPTURE`) para descubrir los realmente usados y retirar el resto; revocar de `PUBLIC` la ejecución de paquetes sensibles (`UTL_FILE`, `UTL_TCP`, `UTL_SMTP`, `UTL_HTTP`, `UTL_INADDR`, `DBMS_LOB` en ciertos contextos, `DBMS_ADVISOR`...) tras verificar dependencias |
| **Parámetros de seguridad** | `REMOTE_LOGIN_PASSWORDFILE` (EXCLUSIVE/NONE según necesidad), `AUDIT_SYS_OPERATIONS` (tradicional) / auditoría unificada, `SEC_MAX_FAILED_LOGIN_ATTEMPTS`, `SEC_PROTOCOL_ERROR_*`, `SEC_RETURN_SERVER_RELEASE_BANNER = FALSE`, `SQL92_SECURITY = TRUE`, `RESOURCE_LIMIT = TRUE` |
| **Red / Oracle Net** | `SQLNET.ALLOWED_LOGON_VERSION_SERVER = 12a` (o el máximo compatible), TLS (día 2), `TCP.VALIDNODE_CHECKING`/`TCP.INVITED_NODES`, listener sin administración remota (`ADMIN_RESTRICTIONS_LISTENER = ON`), registro de servicios restringido (`VALID_NODE_CHECKING_REGISTRATION`) |
| **Opciones** | Instalar/activar solo las opciones y componentes necesarios |
| **Controles avanzados** | **Database Vault** (dominios que impiden a los DBA acceder a datos de aplicación, reglas de comandos), **Virtual Private Database** / Real Application Security, Data Redaction |
| **Evaluación** | **DBSAT** (informe de configuración, usuarios, privilegios y datos sensibles), Data Safe |

---

## 4. Funcionamiento interno

### 4.1 Orden y evaluación de `pg_hba.conf`

- PostgreSQL evalúa las reglas **en orden** y usa la **primera** que coincide (tipo de conexión, base de datos, usuario, dirección); si el método de esa regla falla, no prueba las siguientes.
- Una regla amplia al principio (por ejemplo, `host all all 0.0.0.0/0 scram-sha-256`) anula las restricciones posteriores.
- La vista **`pg_hba_file_rules`** muestra las reglas cargadas y errores de sintaxis; `pg_ident_file_mappings` (PG 15+) los mapeos.
- Los cambios requieren recarga (`pg_reload_conf()`).

### 4.2 Superficie de ataque de las funciones y paquetes

| Riesgo | PostgreSQL | Oracle |
|---|---|---|
| Ejecución de comandos del SO | `COPY ... PROGRAM` (rol `pg_execute_server_program`), lenguajes no confiables, extensiones en C | `DBMS_SCHEDULER` con trabajos externos, Java, `EXTPROC` |
| Lectura/escritura de archivos | `pg_read_file`, `COPY` a archivos (roles `pg_*_server_files`) | `UTL_FILE`, directorios (`CREATE ANY DIRECTORY`), `DBMS_LOB.LOADFROMFILE` |
| Conexiones de red salientes | `dblink`, `postgres_fdw` | `UTL_TCP`, `UTL_HTTP`, `UTL_SMTP`, database links (controladas por ACL de red desde 11g) |
| Escalada por código definidor | `SECURITY DEFINER` sin `search_path` | Procedimientos con derechos del definidor y privilegios amplios; inyección en SQL dinámico |

### 4.3 Análisis de privilegios (Oracle)

1. Crear una **captura** (`DBMS_PRIVILEGE_CAPTURE.CREATE_CAPTURE`) para la base de datos, un rol o un contexto (por ejemplo, el usuario de una aplicación).
2. Habilitarla durante un periodo representativo (incluidos cierres mensuales, procesos anuales).
3. Generar resultados y consultar los privilegios **usados** y **no usados** (`DBA_USED_PRIVS`, `DBA_UNUSED_PRIVS`).
4. Diseñar un rol con solo los privilegios usados y retirar los demás (tras pruebas).

(Incluido en Oracle Database Enterprise Edition desde finales de 2018 sin requerir Database Vault.)

### 4.4 Parches de seguridad

- **PostgreSQL**: versiones menores trimestrales (y extraordinarias) que incluyen correcciones de seguridad (CVE); aplicarlas regularmente (S55D5).
- **Oracle**: **Critical Patch Updates** trimestrales incluidos en los Release Updates; revisar el aviso de cada CPU y aplicar el RU correspondiente.
- Los parches del motor y del SO se planifican con ventanas, pruebas y procedimientos *rolling* (S56D3), y su cumplimiento se mide (porcentaje de la flota en el último nivel de parches).

---

## 5. Conceptos técnicos importantes

### 5.1 Verificación continua del cumplimiento

| Herramienta | Uso |
|---|---|
| **OpenSCAP** / perfiles SCAP | Escaneo del SO contra CIS/STIG |
| **InSpec / CINC Auditor** | Perfiles de cumplimiento como código (existen perfiles de la comunidad para PostgreSQL y Oracle basados en CIS/STIG) |
| **Ansible** en modo `--check` | Detección de desviaciones respecto a los roles de bastionado (S56) |
| **DBSAT / Data Safe** | Evaluación de seguridad de Oracle (configuración, usuarios, privilegios, datos sensibles) |
| **Consultas SQL propias** | Comprobaciones específicas en PostgreSQL (superusuarios, reglas `trust`, roles con atributos peligrosos) integradas en el repositorio DBA e informes (S54D4) |
| **Escáneres de la nube** (AWS Config/Security Hub, Defender for Cloud, Cloud Guard) | Configuración de servicios gestionados |
| **Escáneres de vulnerabilidades** | Versiones con CVE conocidos (SO, motor, imágenes de contenedor, S57D2) |

### 5.2 Excepciones

Algunos controles pueden ser incompatibles con una aplicación concreta (por ejemplo, revocar `EXECUTE` de `UTL_FILE` de `PUBLIC` si un producto lo necesita). Proceso: documentar la excepción, el riesgo, el control compensatorio (por ejemplo, conceder el privilegio solo al esquema que lo necesita), el responsable y la fecha de revisión.

### 5.3 Bastionado en servicios gestionados y contenedores

| Plataforma | Lo gestiona el proveedor/plataforma | Lo bastiona el DBA |
|---|---|---|
| RDS/Aurora/Flexible Server | SO, binarios, muchos parámetros | Red, cuentas y privilegios, `pg_hba` equivalente (parámetros/grupos), TLS obligatorio, auditoría, extensiones, cifrado con CMK, IAM (S62D4) |
| Autonomous Database | SO, parámetros, cifrado | Usuarios, roles, ACL de red, auditoría, Database Vault opcional |
| Kubernetes con operadores | Plantillas del operador | Imágenes, `securityContext`, NetworkPolicies, Secrets, RBAC, configuración del CR (S58–S59) |

### 5.4 Acceso privilegiado

- Cuentas de administración **nominativas** (no `postgres`/`SYS` compartidos en el día a día); uso de las cuentas de sistema solo en emergencias y auditado.
- **Acceso justo a tiempo** a privilegios elevados (S62D4) y sistemas **PAM** (gestión de accesos privilegiados) con grabación de sesiones.
- Separación entre administración de la base de datos, de la auditoría y de las claves (días 1 y 3).
- En Oracle, **Database Vault** permite impedir que incluso los DBA lean datos de aplicación (dominios) y restringir comandos.

---

## 6. Ejemplos ilustrativos

### 6.1 `pg_hba.conf` bastionado

```text
# TYPE     DATABASE     USER            ADDRESS            METHOD
local      all          postgres                           peer
local      all          all                                reject
hostssl    replication  replicador      10.40.64.0/20      cert   map=replicacion
hostssl    erp          app_erp         10.40.16.0/20      scram-sha-256
hostssl    erp          +rol_lectura    10.40.32.0/24      scram-sha-256
hostssl    all          +dba_personas   10.50.0.0/24       scram-sha-256  clientcert=verify-full
host       all          all             0.0.0.0/0          reject
host       all          all             ::/0               reject
```

```sql
SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules;
```

**Qué representa:** acceso local solo para el usuario del sistema `postgres` (por `peer`), réplicas autenticadas con certificado, aplicaciones y lectores solo desde sus subredes con TLS y SCRAM, DBA con contraseña **y** certificado desde la red de administración, y rechazo explícito del resto; `pg_hba_file_rules` verifica que el archivo cargado es el esperado y sin errores.

### 6.2 Endurecimiento de privilegios por defecto en PostgreSQL

```sql
-- Base de datos: nadie se conecta salvo quien se autorice
REVOKE ALL ON DATABASE erp FROM PUBLIC;
GRANT CONNECT ON DATABASE erp TO app_erp, rol_lectura;

-- Esquema public (necesario en versiones anteriores a la 15)
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- Funciones SECURITY DEFINER: search_path fijo y sin EXECUTE público
ALTER FUNCTION erp.cerrar_mes(date) SET search_path = erp, pg_temp;
REVOKE EXECUTE ON FUNCTION erp.cerrar_mes(date) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION erp.cerrar_mes(date) TO rol_cierre;

-- Roles de aplicación sin atributos peligrosos y con límites
ALTER ROLE app_erp NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS CONNECTION LIMIT 200;
ALTER ROLE app_erp SET statement_timeout = '30s';
ALTER ROLE app_erp SET idle_in_transaction_session_timeout = '60s';

-- Comprobación: roles con atributos privilegiados
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb, rolreplication, rolbypassrls
FROM   pg_roles
WHERE  (rolsuper OR rolcreaterole OR rolcreatedb OR rolreplication OR rolbypassrls)
AND    rolname NOT LIKE 'pg\_%';
```

**Qué representa:** cierre de accesos por defecto, protección de funciones con derechos del definidor frente a la suplantación por `search_path`, roles de aplicación sin privilegios elevados y con límites, y una consulta de verificación periódica de roles privilegiados.

### 6.3 Oracle: perfil de contraseñas, cuentas y privilegios públicos

```sql
-- Perfil para usuarios nominativos
CREATE PROFILE perfil_personas LIMIT
  FAILED_LOGIN_ATTEMPTS 5
  PASSWORD_LOCK_TIME 1/24
  PASSWORD_LIFE_TIME 90
  PASSWORD_GRACE_TIME 7
  PASSWORD_REUSE_MAX 10
  PASSWORD_REUSE_TIME 365
  INACTIVE_ACCOUNT_TIME 90
  PASSWORD_VERIFY_FUNCTION ora12c_strong_verify_function;

-- Propietario de esquema sin inicio de sesión
CREATE USER fact_owner NO AUTHENTICATION;

-- Cuentas con contraseñas por defecto y cuentas abiertas innecesarias
SELECT username FROM dba_users_with_defpwd;
SELECT username, account_status, authentication_type FROM dba_users
WHERE  oracle_maintained = 'N' AND account_status = 'OPEN' ORDER BY username;

-- Paquetes sensibles ejecutables por PUBLIC (revisar dependencias antes de revocar)
SELECT table_name FROM dba_tab_privs
WHERE  grantee = 'PUBLIC' AND privilege = 'EXECUTE'
AND    table_name IN ('UTL_FILE', 'UTL_TCP', 'UTL_HTTP', 'UTL_SMTP', 'UTL_INADDR', 'DBMS_ADVISOR', 'DBMS_JAVA');
```

**Qué representa:** política de contraseñas para personas (las cuentas de servicio usan otros perfiles o autenticación sin contraseña), propietarios de esquema que no pueden iniciar sesión, y comprobaciones de contraseñas por defecto, cuentas abiertas y paquetes peligrosos accesibles a todos. Revocar privilegios de `PUBLIC` puede romper aplicaciones o componentes: probar antes.

### 6.4 Análisis de privilegios de una aplicación (Oracle)

```sql
BEGIN
  DBMS_PRIVILEGE_CAPTURE.CREATE_CAPTURE(
    name      => 'CAP_APP_FACT',
    type      => DBMS_PRIVILEGE_CAPTURE.G_CONTEXT,
    condition => 'SYS_CONTEXT(''USERENV'', ''SESSION_USER'') = ''APP_FACT''');
  DBMS_PRIVILEGE_CAPTURE.ENABLE_CAPTURE('CAP_APP_FACT');
END;
/
-- ... periodo representativo (incluido un cierre mensual) ...
BEGIN
  DBMS_PRIVILEGE_CAPTURE.DISABLE_CAPTURE('CAP_APP_FACT');
  DBMS_PRIVILEGE_CAPTURE.GENERATE_RESULT('CAP_APP_FACT');
END;
/
SELECT sys_priv, obj_priv, object_owner, object_name FROM dba_unused_privs WHERE capture = 'CAP_APP_FACT';
```

**Qué representa:** descubrir qué privilegios concedidos al usuario de la aplicación **no se usan** en la práctica, para retirarlos y acercarse al mínimo privilegio con datos, no con suposiciones.

### 6.5 Verificación automática con InSpec (PostgreSQL, extracto)

```ruby
# controls/postgresql_basico.rb
control 'pg-01-sin-trust' do
  impact 1.0
  title 'pg_hba.conf no contiene reglas trust en conexiones de red'
  describe command("psql -XAtc \"SELECT count(*) FROM pg_hba_file_rules WHERE auth_method = 'trust' AND type LIKE 'host%'\"") do
    its('stdout.strip') { should eq '0' }
  end
end

control 'pg-02-scram' do
  impact 1.0
  title 'Las contraseñas se almacenan con SCRAM-SHA-256'
  describe command("psql -XAtc 'SHOW password_encryption'") do
    its('stdout.strip') { should eq 'scram-sha-256' }
  end
end

control 'pg-03-ssl' do
  impact 1.0
  title 'TLS activado con versión mínima 1.2'
  describe command("psql -XAtc \"SELECT current_setting('ssl') || ',' || current_setting('ssl_min_protocol_version')\"") do
    its('stdout.strip') { should match(/^on,TLSv1\.[23]$/) }
  end
end
```

```bash
inspec exec perfil-postgresql-bd -t ssh://admin@db01.example.com --reporter cli json:resultados_db01.json
```

**Qué representa:** controles de bastionado como código, ejecutados periódicamente contra toda la flota (o en CI para imágenes y entornos nuevos), con resultados en JSON para informes de cumplimiento y alertas por desviaciones. Los perfiles de la comunidad basados en CIS/STIG cubren muchos más controles.

### 6.6 DBSAT (Oracle)

```bash
./dbsat collect -n sys@//dbora01:1521/factpdb resultados_fact
./dbsat report -a -n resultados_fact          # informe HTML/Excel con hallazgos por severidad
./dbsat discover -c dbsat.config resultados_fact_datos   # descubrimiento de datos sensibles
```

**Qué representa:** la herramienta gratuita de Oracle recoge la configuración, usuarios, privilegios, auditoría y cifrado y genera un informe priorizado de riesgos (con referencias a CIS/STIG en versiones recientes), además de localizar columnas con datos potencialmente sensibles. Las opciones dependen de la versión de DBSAT.

---

## 7. Bastionado de PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Referencias | CIS PostgreSQL, STIG PostgreSQL | CIS Oracle Database, STIG Oracle, Security Guide (checklist) |
| Autenticación de red | `pg_hba.conf` (orden, `reject`, `hostssl`, SCRAM/cert) | Oracle Net (TLS, `INVITED_NODES`), perfiles, verificadores 12C |
| Cuentas | Superusuarios mínimos, atributos de roles, `VALID UNTIL` | Cuentas predeterminadas bloqueadas, **solo de esquema**, perfiles |
| Privilegios peligrosos | `pg_execute_server_program`, `pg_*_server_files`, lenguajes `u`, `SECURITY DEFINER` | `ANY`, `DBA`, paquetes `UTL_*` a `PUBLIC`, directorios, Java |
| Descubrir privilegios usados | Auditoría / análisis manual | **`DBMS_PRIVILEGE_CAPTURE`** |
| Controles avanzados | RLS | Database Vault, VPD/RAS, Data Redaction, Label Security |
| Evaluación | InSpec/consultas propias | **DBSAT**, Data Safe |
| Parches de seguridad | Versiones menores trimestrales | CPU trimestral en los RU |

---

## 8. Enfoque profesional DBA

- **Adoptar una referencia** (CIS/STIG/guía del fabricante) y convertirla en una **línea base** propia por motor y versión.
- **Aplicarla como código** (Ansible, Terraform, plantillas de operadores e imágenes) desde la creación de cada base de datos.
- **Mínima funcionalidad y mínimo privilegio**: cuentas, roles, extensiones, paquetes, red.
- **Autenticación fuerte** (SCRAM/certificados/identidad cloud, TLS verificado) y `pg_hba.conf`/Oracle Net con denegación por defecto.
- **Parchear** el motor y el SO de forma regular.
- **Verificar continuamente** (InSpec, OpenSCAP, DBSAT, escáneres cloud) y gestionar las **excepciones**.
- **Controlar el acceso privilegiado** (nominativo, JIT, PAM, segregación).

---

## 9. Consideraciones técnicas

- **El orden de `pg_hba.conf`** determina qué regla se aplica.
- **Revocar privilegios de `PUBLIC`** puede romper aplicaciones o componentes: probar.
- **Los superusuarios/SYSDBA** pueden saltarse la mayoría de controles internos.
- **Las referencias CIS/STIG** dependen de la versión del producto y requieren adaptación.
- **Algunas medidas** (Database Vault, Data Redaction, ciertas opciones) requieren licencias.
- **Los servicios gestionados** limitan qué controles aplica el cliente.
- **La deriva de configuración** reintroduce riesgos si no se verifica de forma continua.

---

## 10. Resumen conceptual

- El **bastionado** reduce la superficie de ataque con **mínima funcionalidad**, **mínimo privilegio**, **denegación por defecto** y **defensa en profundidad**, siguiendo referencias (**CIS**, **STIG**, fabricante).
- **Capas**: plataforma, red, **sistema operativo**, **motor**, datos y operación.
- **PostgreSQL**: `listen_addresses`, **`pg_hba.conf`** (sin `trust`, `hostssl`, SCRAM/cert, `reject`), roles sin atributos peligrosos, privilegios por defecto, `SECURITY DEFINER` con `search_path`, extensiones y lenguajes mínimos, roles de acceso al servidor, RLS.
- **Oracle**: cuentas predeterminadas bloqueadas, **solo de esquema**, **perfiles**, revocar paquetes sensibles a `PUBLIC`, **análisis de privilegios**, parámetros `SEC_*`, Oracle Net endurecido, **Database Vault**, **DBSAT**.
- **Verificación continua** (InSpec, OpenSCAP, DBSAT, escáneres cloud), **parches** regulares, **acceso privilegiado** controlado y **excepciones** documentadas.

---

## 11. Referencias y documentación

- [CIS Benchmarks (PostgreSQL, Oracle Database, Linux)](https://www.cisecurity.org/cis-benchmarks)
- [DISA STIGs](https://public.cyber.mil/stigs/)
- [PostgreSQL — Client Authentication (pg_hba.conf)](https://www.postgresql.org/docs/current/client-authentication.html)
- [PostgreSQL — Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — Writing SECURITY DEFINER Functions Safely](https://www.postgresql.org/docs/current/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Oracle Database Security Guide 19c (incluye Security Checklist y Privilege Analysis)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database Security Assessment Tool (DBSAT)](https://www.oracle.com/database/technologies/security/dbsat.html)
- [Oracle Database Vault Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/dvadm/)
- [Chef InSpec / CINC Auditor](https://docs.chef.io/inspec/)
