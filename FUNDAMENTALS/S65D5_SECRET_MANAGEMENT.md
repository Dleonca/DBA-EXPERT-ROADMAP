# Semana 65 · Día 5 — Cloud, migraciones y seguridad empresarial: Secret management

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Gestión de secretos para bases de datos: inventario, almacenamiento, distribución, rotación, credenciales dinámicas, eliminación de secretos mediante identidad y detección de fugas
> **Tecnologías:** HashiCorp Vault (KV, *database secrets engine*, PKI, Transit, Vault Agent), AWS Secrets Manager, Azure Key Vault, OCI Vault, External Secrets Operator y Secrets Store CSI (Kubernetes), Oracle wallets (Secure External Password Store), `.pgpass`/`PGPASSFILE`, gitleaks/escáneres de secretos. Funciones concretas dependen de la versión y del proveedor.

---

## 1. Introducción

### 1.1 Definición

La **gestión de secretos** (*secret management*) es la disciplina que controla el **ciclo de vida completo** de las credenciales y material sensible que permiten acceder a sistemas: **creación**, **almacenamiento** seguro, **distribución** a quien lo necesita en el momento en que lo necesita, **uso** auditado, **rotación** periódica o ante incidentes, y **revocación**. En el ámbito de bases de datos, los secretos incluyen contraseñas de usuarios administrativos, de aplicaciones, de replicación y de monitorización, claves de cifrado de backups, claves privadas de certificados, wallets, tokens y credenciales de almacenamiento.

### 1.2 Propósito

- Evitar que los secretos estén **dispersos** (código, archivos de configuración, scripts, hojas de cálculo, mensajes de chat, variables de entorno visibles).
- Garantizar que solo las **identidades autorizadas** acceden a cada secreto y que cada acceso queda **registrado**.
- **Rotar** sin interrumpir el servicio, y **revocar** con rapidez ante una fuga.
- **Reducir** el número de secretos de larga duración, sustituyéndolos por **identidades** y **credenciales temporales**.

### 1.3 Importancia y contexto

Muchos incidentes graves comienzan con una credencial filtrada: una contraseña en un repositorio, un archivo de configuración copiado, un script con la contraseña del superusuario. Esta lección cierra la semana de seguridad y la Etapa V reuniendo lo visto en S53 (credenciales en scripts), S54 (aplicaciones Python), S56 (Ansible Vault), S58 (Secrets de Kubernetes), S61–S62 (Secrets Manager, IAM) y S63 (Terraform y el estado), con una visión de conjunto centrada en las bases de datos.

---

## 2. Fundamentos y conceptos

### 2.1 Inventario de secretos de una plataforma de bases de datos

| Secreto | Uso | Riesgo si se filtra |
|---|---|---|
| Superusuario / SYS / usuario maestro | Administración | Control total de la base de datos |
| Usuarios de aplicación | Acceso de las aplicaciones | Acceso a los datos de la aplicación |
| Usuario de replicación | Réplicas, replicación lógica | Copia completa de los datos (streaming) |
| Usuario de monitorización | Exporters | Lectura de estadísticas y configuración (y potencialmente consultas) |
| Usuario de backup / herramientas | pgBackRest, RMAN, Data Pump | Acceso a los datos y a los backups |
| Clave de cifrado del repositorio de backups | pgBackRest (`repo-cipher-pass`), RMAN | Descifrar todos los backups (y su pérdida los hace irrecuperables) |
| Contraseña del keystore TDE / wallet | Oracle TDE, TLS | Acceso a datos cifrados / suplantación TLS |
| Claves privadas de certificados | TLS servidor y cliente | Suplantación, interceptación |
| Credenciales de almacenamiento | S3/Blob/Object Storage para backups | Lectura o borrado de backups |
| Credenciales de la API cloud / Terraform | Gestión de la infraestructura | Borrado o exfiltración de bases de datos y backups (S62D4) |
| Tokens de API de Patroni, operadores, monitorización | Operaciones de HA | Switchovers no autorizados |

### 2.2 Antipatrones

| Antipatrón | Problema |
|---|---|
| Contraseñas en el código fuente o en Git | Permanecen en la historia; visibles para todo el que tenga acceso al repositorio (S55D1) |
| Contraseñas en scripts, crontabs, unidades systemd o en la línea de comandos | Visibles en archivos, en `ps`, en el historial del shell |
| Variables de entorno con secretos | Visibles en `/proc/<pid>/environ`, `docker inspect`, volcados, registros de CI |
| Credenciales compartidas entre personas o aplicaciones | Sin trazabilidad; rotación imposible sin afectar a todos |
| Secretos que nunca caducan ni se rotan | Ventana de exposición ilimitada |
| Secretos en hojas de cálculo, wikis, tickets o chats | Fuera de cualquier control |
| Secretos en el estado de Terraform o en logs | Exposición indirecta (S63D4) |
| La misma contraseña en todos los entornos | Un compromiso en desarrollo afecta a producción |

### 2.3 Ciclo de vida

```text
 CREACIÓN      generación aleatoria y robusta (por el gestor o por el servicio), nunca por personas
     ▼
 ALMACENAMIENTO cifrado, en un gestor de secretos (Vault, Secrets Manager, Key Vault, OCI Vault)
     ▼
 DISTRIBUCIÓN   a la identidad autorizada, en tiempo de ejecución (API, agente, CSI, ESO, wallet),
                preferentemente como archivo con permisos restrictivos o en memoria
     ▼
 USO            auditado (quién leyó qué secreto y cuándo)
     ▼
 ROTACIÓN       periódica y ante incidentes; sin interrupción (estrategias de doble credencial)
     ▼
 REVOCACIÓN     inmediata ante fuga o baja; caducidad automática en credenciales dinámicas
```

### 2.4 Jerarquía de preferencia

```text
 1. SIN SECRETO: identidad de la carga de trabajo + autenticación integrada
    (IAM auth en RDS, Entra ID en Azure, IAM DB auth en OCI, Kerberos, certificados de corta duración)
 2. SECRETO DINÁMICO: credenciales generadas bajo demanda con caducidad (Vault database secrets engine)
 3. SECRETO ESTÁTICO GESTIONADO CON ROTACIÓN AUTOMÁTICA (Secrets Manager, Key Vault, Vault con rotación)
 4. SECRETO ESTÁTICO GESTIONADO SIN ROTACIÓN (al menos centralizado, cifrado, auditado)
 5. Secreto en archivo local protegido (.pgpass, wallet SEPS) — aceptable para casos concretos
 ✘  Secreto en código, scripts, variables de entorno o documentos
```

---

## 3. Arquitectura

### 3.1 Gestores de secretos

| Gestor | Características relevantes para bases de datos |
|---|---|
| **HashiCorp Vault** (o OpenBao) | Almacén KV versionado; **database secrets engine** (credenciales dinámicas y rotación de cuentas estáticas para PostgreSQL, Oracle y otros); PKI (certificados, S65D2); Transit (cifrado como servicio); políticas, auditoría, múltiples métodos de autenticación (Kubernetes, AWS/Azure/OCI, OIDC, AppRole) |
| **AWS Secrets Manager** | Secretos con **rotación automática** (funciones Lambda proporcionadas para RDS/Aurora, o gestionada directamente por RDS para el usuario maestro); políticas de recursos; replicación entre regiones; integración con RDS Proxy |
| **Azure Key Vault** | Secretos, claves y certificados; RBAC; identidades administradas; rotación mediante eventos/automatización; integración con AKS (CSI) |
| **OCI Vault** | Secretos, claves (HSM); políticas de IAM; integración con bases de datos de OCI (contraseñas administrativas, TDE) |
| **Kubernetes** | Secrets (con cifrado en etcd) alimentados por **External Secrets Operator** o montados con **Secrets Store CSI** desde los gestores anteriores (S58D5) |
| **Ansible Vault** | Cifrado de variables en repositorios de configuración (S56D4) |
| **Oracle wallets / SEPS** | Credenciales de conexión en un wallet cifrado para scripts sin contraseña en claro (S53D1) |

### 3.2 Distribución a las cargas de trabajo

```text
 Carga de trabajo (aplicación, script, operador, pipeline)
   │ 1. Se autentica ante el gestor con su IDENTIDAD (rol IAM, identidad administrada, ServiceAccount de
   │    Kubernetes, AppRole, certificado) — sin un secreto inicial almacenado
   ▼
 Gestor de secretos ── política: esta identidad puede leer SOLO estos secretos ── auditoría del acceso
   │ 2. Entrega el secreto (o credenciales dinámicas con caducidad)
   ▼
 Entrega: API (SDK), Vault Agent/CSI (archivo en tmpfs), External Secrets (Secret de K8s), plantilla de config
   │ 3. La aplicación lee el archivo / la API; renueva antes de caducar
   ▼
 Base de datos
```

El "problema del secreto cero" (cómo se autentica la aplicación ante el gestor) se resuelve con **identidades de la plataforma** (S62D4), no con otra contraseña.

### 3.3 Credenciales dinámicas para bases de datos

```text
 Aplicación ──(identidad)──► Vault: "credenciales para el rol erp-lectura"
                               │ Vault se conecta a PostgreSQL con una cuenta de gestión y ejecuta:
                               │   CREATE ROLE "v-app-erp-lectura-x8f2..." LOGIN PASSWORD '...' VALID UNTIL '...';
                               │   GRANT erp_lectura TO "v-app-erp-lectura-x8f2...";
                               ▼
 Aplicación recibe usuario + contraseña con TTL (por ejemplo, 1 h, renovable hasta un máximo)
 Al caducar / revocar: Vault ejecuta DROP ROLE (o REVOKE + bloqueo)
```

| Ventajas | Consideraciones |
|---|---|
| Cada instancia de aplicación tiene sus propias credenciales: trazabilidad | Muchos roles creados y eliminados: los objetos no deben pertenecer a ellos (propietario fijo, roles de grupo) |
| Caducidad automática: una fuga tiene ventana limitada | Pools de conexiones deben renovar credenciales (recrear conexiones antes del TTL) |
| Revocación inmediata por lote (*lease*) | Disponibilidad de Vault como dependencia crítica |
| Sin rotaciones manuales | La cuenta de gestión de Vault es muy privilegiada: protegerla (y rotarla con Vault) |

Alternativa intermedia: **cuentas estáticas gestionadas** (*static roles*) en las que Vault **rota periódicamente** la contraseña de un usuario existente.

---

## 4. Funcionamiento interno

### 4.1 Estrategias de rotación sin interrupción

| Estrategia | Funcionamiento | Motores |
|---|---|---|
| **Usuarios alternos (A/B)** | Dos usuarios con los mismos privilegios; se rota el que no está en uso y se cambia la aplicación | PostgreSQL, Oracle (S58D5) |
| **Rollover gradual de contraseñas** | La contraseña antigua y la nueva son válidas durante un periodo (`PASSWORD_ROLLOVER_TIME`) | Oracle (21c y 19c con RU recientes) |
| **Credenciales dinámicas** | Nuevas credenciales por instancia/periodo; las antiguas caducan | PostgreSQL, Oracle (Vault) |
| **Rotación gestionada por el servicio** | RDS/Secrets Manager rota la contraseña del usuario maestro y actualiza el secreto | RDS/Aurora |
| **Autenticación sin contraseña** | No hay nada que rotar (tokens, certificados de corta duración) | Todos (según soporte) |

Las aplicaciones deben **releer** el secreto (o reconectar) al detectar un fallo de autenticación o periódicamente; los **pools de conexiones** deben recrear conexiones con la credencial nueva.

### 4.2 Secretos en las herramientas DBA

| Herramienta | Práctica |
|---|---|
| `psql`/libpq | `.pgpass` (permisos `0600`) o `PGPASSFILE` apuntando a un archivo generado por un agente en tmpfs; autenticación `peer` local; certificados; tokens IAM/Entra |
| `sqlplus`, RMAN, Data Pump | **Wallet SEPS** (`mkstore -createCredential`) y conexión con `/@alias`; autenticación del SO (`/ as sysdba`) localmente |
| Scripts Bash/Python | Leer de un archivo protegido o de la API del gestor (con la identidad de la máquina); nunca en el script ni en argumentos (S53–S54) |
| Ansible | Lookups al gestor (`community.hashi_vault`, `amazon.aws.aws_secret`...) o Ansible Vault; `no_log` (S56D4) |
| Terraform | Contraseñas gestionadas por el servicio, valores efímeros y de solo escritura; estado protegido (S63) |
| Kubernetes | ESO/CSI; Secrets montados como archivos; RBAC (S58D5) |
| Pipelines CI/CD | Federación OIDC con la nube; secretos del CI enmascarados y con alcance mínimo |

### 4.3 Detección de fugas

| Medida | Herramienta |
|---|---|
| Escaneo de repositorios (prevención y retrospectivo) | gitleaks, TruffleHog, detect-secrets, escaneo de secretos de la plataforma (GitHub/GitLab) con *push protection* |
| Escaneo de imágenes y artefactos | Trivy (secretos en capas de imágenes, S57D2) |
| Escaneo de logs | Reglas en el pipeline de logs para detectar patrones de credenciales (S60D5) |
| Alertas de uso anómalo | Accesos inusuales al gestor de secretos (auditoría), autenticaciones desde orígenes inesperados en la base de datos (S65D3) |

### 4.4 Respuesta ante una fuga

```text
 1. CONTENER   revocar/rotar el secreto inmediatamente (y los derivados); bloquear la cuenta si procede
 2. EVALUAR    qué permitía el secreto, desde cuándo estaba expuesto, quién pudo verlo
 3. INVESTIGAR auditoría de la base de datos y del gestor: ¿se usó la credencial? ¿desde dónde? ¿qué datos?
 4. ERRADICAR  eliminar el secreto del origen de la fuga (historia de Git, logs, imágenes)
 5. RECUPERAR  restablecer servicios con credenciales nuevas; verificar integridad de datos
 6. APRENDER   revisión post-incidente (S52D5): ¿por qué existía un secreto estático allí?
```

Rotar es lo único que neutraliza un secreto filtrado; borrarlo del repositorio sin rotarlo no sirve (S55D1).

---

## 5. Conceptos técnicos importantes

### 5.1 Políticas de acceso a secretos

| Principio | Aplicación |
|---|---|
| **Mínimo privilegio** | Cada identidad lee solo sus secretos (ruta/etiqueta por sistema y entorno) |
| **Separación por entorno** | Gestores, rutas o cuentas distintos para producción y no producción |
| **Separación de funciones** | Quien administra el gestor no es quien usa los secretos de producción; acceso humano a secretos de producción solo JIT y auditado |
| **Auditoría** | Todos los accesos registrados y enviados al SIEM |
| **Versionado** | Historial de versiones para recuperación (y para invalidar versiones antiguas) |

### 5.2 Secretos de emergencia (*break-glass*)

- Credenciales de superusuario/SYS o cuentas de emergencia de la nube guardadas en el gestor con **doble control** (dos personas), acceso **alertado** y rotación **tras cada uso**.
- Copia de las credenciales y claves críticas (keystore TDE, clave del repositorio de backups, acceso al gestor) disponible para el **plan de DR** incluso si el gestor principal no está disponible (gestor replicado en otra región, procedimiento de custodia física): sin ellas, los backups pueden ser inutilizables (S61D3, S65D1).

### 5.3 Disponibilidad del gestor de secretos

- El gestor se convierte en una **dependencia crítica**: si no está disponible, las aplicaciones no pueden obtener credenciales nuevas.
- Medidas: alta disponibilidad del gestor (Vault en clúster, servicios gestionados regionales con réplicas), **cachés** locales con renovación (Vault Agent), TTL razonables, y procedimientos de emergencia.

### 5.4 Métricas de madurez

| Indicador | Objetivo |
|---|---|
| Secretos detectados en repositorios/imágenes | 0 (y tendencia descendente) |
| Porcentaje de aplicaciones con autenticación sin secreto o credenciales dinámicas | Creciente |
| Antigüedad máxima de secretos estáticos | Por debajo de la política (por ejemplo, 90 días) |
| Secretos sin propietario o sin uso | 0 (inventario depurado) |
| Tiempo de rotación ante una fuga (simulacro) | Minutos |
| Cuentas compartidas | 0 |

---

## 6. Ejemplos ilustrativos

### 6.1 Wallet SEPS para scripts de Oracle

```bash
mkstore -wrl /home/oracle/wallet_scripts -create                          # pide la contraseña del wallet
mkstore -wrl /home/oracle/wallet_scripts -createCredential FACT_MON monitor   # pide la contraseña de "monitor"
chmod 700 /home/oracle/wallet_scripts
```

```text
# sqlnet.ora (TNS_ADMIN de los scripts)
WALLET_LOCATION = (SOURCE = (METHOD = FILE)(METHOD_DATA = (DIRECTORY = /home/oracle/wallet_scripts)))
SQLNET.WALLET_OVERRIDE = TRUE
```

```bash
sqlplus -s /@FACT_MON <<'SQL'
SELECT name, open_mode FROM v$database;
SQL
```

**Qué representa:** los scripts de monitorización se conectan con `/@alias` sin contraseña en el script, en variables ni en argumentos; la credencial está cifrada en el wallet, accesible solo para el usuario del sistema operativo (S53D1, S54D3).

### 6.2 `PGPASSFILE` generado por un agente

```text
# Plantilla de Vault Agent (renderiza el archivo en tmpfs y lo actualiza al rotar)
{{ with secret "database/creds/erp-backup" -}}
pg-erp.example.com:5432:*:{{ .Data.username }}:{{ .Data.password }}
{{- end }}
```

```bash
# Unidad systemd de la herramienta (S53D5)
# Archivo 0600 en tmpfs, gestionado por Vault Agent (systemd no admite comentarios al final de una línea)
Environment=PGPASSFILE=/run/vault/pgpass_erp_backup
ExecStart=/opt/dba/bin/backup_logico.sh
```

**Qué representa:** el script lee credenciales dinámicas (renovadas por Vault Agent) desde un archivo `.pgpass` en memoria con permisos restrictivos, que libpq usa automáticamente; el script no conoce ni registra la contraseña.

### 6.3 Credenciales dinámicas de PostgreSQL con Vault

```bash
vault secrets enable database

vault write database/config/pg-erp \
  plugin_name=postgresql-database-plugin \
  connection_url="postgresql://{{username}}:{{password}}@pg-erp.example.com:5432/erp?sslmode=verify-full" \
  username="vault_gestion" password="<contraseña-inicial>" \
  allowed_roles="erp-lectura,erp-app"

vault write -force database/rotate-root/pg-erp        # Vault cambia la contraseña de vault_gestion: nadie más la conoce

vault write database/roles/erp-lectura db_name=pg-erp default_ttl=1h max_ttl=8h \
  creation_statements="CREATE ROLE \"{{name}}\" LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' IN ROLE erp_lectura;" \
  revocation_statements="REVOKE erp_lectura FROM \"{{name}}\"; DROP ROLE IF EXISTS \"{{name}}\";"

vault read database/creds/erp-lectura
# lease_id  database/creds/erp-lectura/AbC...   lease_duration 1h
# username  v-app-erp-lectura-x8f2...            password  ...
```

```sql
-- En PostgreSQL: rol de gestión de Vault con lo mínimo para crear y eliminar roles de la aplicación
CREATE ROLE vault_gestion LOGIN CREATEROLE PASSWORD '...';
GRANT erp_lectura, erp_app TO vault_gestion WITH ADMIN OPTION;   -- poder conceder estos roles (PG 16+: reglas de CREATEROLE más estrictas)
```

**Qué representa:** cada consumidor obtiene un usuario propio con caducidad de 1 hora (renovable hasta 8), miembro del rol de grupo con los privilegios; Vault elimina los usuarios caducados. La contraseña de la cuenta de gestión la rota Vault inmediatamente (nadie la conoce). La sintaxis y los privilegios necesarios dependen de las versiones de Vault y de PostgreSQL (en PostgreSQL 16+, `CREATEROLE` solo permite gestionar roles que el creador administra).

### 6.4 Rotación automática del usuario maestro de RDS y lectura en la aplicación

```bash
aws rds modify-db-instance --db-instance-identifier pg-erp-prod --manage-master-user-password --apply-immediately
aws secretsmanager describe-secret --secret-id "$(aws rds describe-db-instances --db-instance-identifier pg-erp-prod \
  --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)" --query 'RotationRules'
```

```python
import json, boto3, psycopg

def credenciales(secret_arn: str) -> dict:
    return json.loads(boto3.client("secretsmanager").get_secret_value(SecretId=secret_arn)["SecretString"])

def conectar(secret_arn: str, host: str) -> psycopg.Connection:
    c = credenciales(secret_arn)              # leer en cada conexión nueva (o caché con TTL corto)
    return psycopg.connect(host=host, dbname="erp", user=c["username"], password=c["password"],
                           sslmode="verify-full", sslrootcert="/etc/ssl/rds/global-bundle.pem")
```

**Qué representa:** RDS gestiona y rota la contraseña del usuario maestro en Secrets Manager; las herramientas leen el secreto con su identidad IAM en el momento de conectar (con caché breve), de modo que una rotación no requiere cambios de configuración. Para aplicaciones, preferible IAM auth (S62D4) o usuarios propios con rotación.

### 6.5 Rotación con rollover gradual en Oracle

```sql
-- Perfil con periodo de transición: la contraseña antigua sigue siendo válida 2 días tras el cambio
CREATE PROFILE perfil_app_rollover LIMIT PASSWORD_ROLLOVER_TIME 2;
ALTER USER app_fact PROFILE perfil_app_rollover;

ALTER USER app_fact IDENTIFIED BY "<nueva-contraseña>";     -- ambas contraseñas válidas durante 2 días
-- Actualizar el secreto en el gestor; las instancias de la aplicación toman la nueva al reconectar
-- Al terminar la transición (o antes, si todas migraron):
ALTER USER app_fact EXPIRE PASSWORD ROLLOVER PERIOD;
```

**Qué representa:** rotación de la contraseña de una aplicación sin cortar el servicio: durante el periodo de transición, las conexiones con la contraseña antigua y con la nueva funcionan; después se cierra el periodo. Disponible en 21c y en 19c con Release Updates recientes (verificar).

### 6.6 Prevención de fugas en el repositorio

```toml
# .gitleaks.toml (extracto): reglas adicionales para cadenas de conexión con contraseña
[[rules]]
id = "cadena-conexion-postgres"
description = "URI de PostgreSQL con contraseña"
regex = '''postgres(?:ql)?://[^:\s]+:[^@\s]+@'''
tags = ["bases-de-datos", "credenciales"]

[[rules]]
id = "oracle-identified-by"
description = "Contraseña en sentencias Oracle"
regex = '''(?i)identified\s+by\s+"?[^"\s;]{6,}'''
tags = ["bases-de-datos", "credenciales"]
```

```bash
gitleaks git --config .gitleaks.toml --redact -v .      # en pre-commit y en CI (S55D1, S55D3)
```

**Qué representa:** reglas específicas para los patrones de credenciales habituales en el trabajo del DBA (URI de conexión con contraseña, `IDENTIFIED BY` en scripts SQL), añadidas a las reglas genéricas, aplicadas antes de confirmar y en el pipeline. Los marcadores de posición en ejemplos (`<contraseña>`) deben quedar excluidos para evitar falsos positivos. La sintaxis de los comandos depende de la versión de gitleaks.

---

## 7. Gestión de secretos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Credenciales locales sin contraseña en scripts | `peer`, `.pgpass`/`PGPASSFILE`, certificados | Autenticación del SO (`/ as sysdba`), **wallet SEPS** |
| Autenticación sin secreto | Certificados (`cert`), IAM/Entra (servicios gestionados), Kerberos/GSSAPI | Certificados, Kerberos, Entra ID/OCI IAM (según versión), CMU con AD |
| Rotación sin interrupción | Usuarios alternos, credenciales dinámicas | **Rollover gradual**, usuarios alternos, credenciales dinámicas |
| Credenciales dinámicas (Vault) | Plugin de PostgreSQL | Plugin de Oracle |
| Secretos propios del motor | Clave de cifrado de backups (pgBackRest), claves TLS | Contraseña del keystore TDE, wallets TLS/SEPS |

---

## 8. Enfoque profesional DBA

- **Inventariar** todos los secretos de la plataforma de bases de datos, con propietario y uso.
- **Eliminar secretos** donde sea posible (identidad cloud, certificados de corta duración, `peer`, autenticación del SO).
- **Centralizar** los restantes en un gestor con políticas de mínimo privilegio, auditoría y separación por entorno.
- **Distribuir** en tiempo de ejecución con la identidad de la carga de trabajo; archivos protegidos en memoria, no variables de entorno.
- **Rotar** automáticamente y sin interrupción (credenciales dinámicas, rollover, usuarios alternos); **revocar** con rapidez.
- **Prevenir y detectar fugas** (escáneres, alertas) y tener un **procedimiento de respuesta**.
- **Proteger los secretos críticos para la recuperación** (claves de backups, keystores) en el plan de DR.

---

## 9. Consideraciones técnicas

- **Borrar un secreto filtrado** sin rotarlo no lo neutraliza.
- **El gestor de secretos** es una dependencia crítica: alta disponibilidad y cachés.
- **Las credenciales dinámicas** exigen que los pools de conexiones las renueven y que los objetos no pertenezcan a usuarios efímeros.
- **La cuenta de gestión** que usa el gestor en la base de datos es muy privilegiada.
- **Las variables de entorno** no son un almacén seguro.
- **Las claves de cifrado de backups** perdidas hacen irrecuperables los backups.
- **Las funciones** (rollover en Oracle, reglas de `CREATEROLE` en PostgreSQL 16, plugins de Vault) dependen de las versiones.

---

## 10. Resumen conceptual

- La **gestión de secretos** controla el ciclo de vida de las credenciales: **creación**, **almacenamiento**, **distribución**, **uso auditado**, **rotación** y **revocación**.
- **Antipatrones**: secretos en código, Git, scripts, argumentos, variables de entorno, documentos; credenciales compartidas o eternas.
- **Jerarquía**: sin secreto (identidad) > **dinámicos** > estáticos con **rotación automática** > estáticos centralizados > archivos protegidos locales.
- **Gestores**: **Vault** (KV, database secrets engine, PKI), **AWS Secrets Manager**, **Azure Key Vault**, **OCI Vault**; distribución con agentes, CSI, **External Secrets**; **wallets SEPS** y **`.pgpass`** para herramientas.
- **Rotación sin interrupción**: usuarios alternos, **rollover gradual** (Oracle), credenciales dinámicas, rotación gestionada por el servicio.
- **Prevención y respuesta**: escáneres de secretos, alertas, procedimiento de contención y rotación inmediata; secretos críticos incluidos en el plan de DR.

---

## 11. Referencias y documentación

- [HashiCorp Vault — Database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [HashiCorp Vault — PostgreSQL database plugin](https://developer.hashicorp.com/vault/docs/secrets/databases/postgresql)
- [HashiCorp Vault — Oracle database plugin](https://developer.hashicorp.com/vault/docs/secrets/databases/oracle)
- [AWS Secrets Manager — Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Amazon RDS — Password management with Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [Azure Key Vault — Documentación](https://learn.microsoft.com/azure/key-vault/)
- [OCI Vault](https://docs.oracle.com/en-us/iaas/Content/KeyManagement/home.htm)
- [Oracle Database Security Guide — Secure External Password Store y Gradual Database Password Rollover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [PostgreSQL — The Password File (.pgpass)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
