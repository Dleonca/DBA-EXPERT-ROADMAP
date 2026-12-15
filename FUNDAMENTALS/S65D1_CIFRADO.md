# Semana 65 · Día 1 — Cloud, migraciones y seguridad empresarial: Cifrado

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Cifrado de bases de datos: en reposo, en tránsito, de backups y a nivel de columna/aplicación; gestión de claves
> **Tecnologías:** PostgreSQL 14–18 (sin TDE en la versión comunitaria; opciones de terceros: Percona `pg_tde`, EDB, Cybertec), `pgcrypto`, pgBackRest; Oracle Database 19c/23ai (Transparent Data Encryption —opción Advanced Security—, keystores, Oracle Key Vault, `DBMS_CRYPTO`, cifrado de red nativo y TLS); KMS cloud (AWS KMS, Azure Key Vault, OCI Vault), LUKS. Las funciones con licencia y su disponibilidad deben verificarse.

---

## 1. Introducción

### 1.1 Definición

El **cifrado** transforma datos legibles (texto en claro) en datos ilegibles (texto cifrado) mediante un **algoritmo** y una **clave**, de modo que solo quien posee la clave adecuada puede recuperarlos. En bases de datos se aplica en varios puntos:

- **En reposo** (*at rest*): archivos de datos, WAL/redo, archivos temporales, backups.
- **En tránsito** (*in transit*): conexiones cliente–servidor, replicación, transferencias de backups.
- **A nivel de columna o de aplicación**: datos especialmente sensibles cifrados de forma selectiva, a veces antes de llegar a la base de datos.

### 1.2 Propósito

- Proteger la **confidencialidad** frente al robo o pérdida de soportes (discos, backups, instantáneas), el acceso indebido al almacenamiento y la interceptación de la red.
- Cumplir **normativas** (RGPD, PCI DSS, ENS, normas sectoriales) que exigen o recomiendan cifrado.
- Reducir el impacto de incidentes: datos cifrados robados sin las claves son inútiles.
- Permitir el **borrado criptográfico** (*crypto-shredding*): destruir la clave hace irrecuperables los datos.

### 1.3 Importancia y contexto

La semana 65 cierra la Etapa V con la **seguridad empresarial**: cifrado (hoy), certificados (día 2), auditoría (día 3), *hardening* (día 4) y gestión de secretos (día 5). El cifrado ya apareció en muchos puntos (KMS en la nube, TLS en conexiones, cifrado de backups); esta lección lo trata de forma sistemática, con especial atención a la **gestión de claves**, que es donde suelen estar los riesgos reales.

---

## 2. Fundamentos y conceptos

### 2.1 Conceptos criptográficos básicos

| Concepto | Descripción | Uso en bases de datos |
|---|---|---|
| **Cifrado simétrico** (AES) | La misma clave cifra y descifra; rápido | Datos en reposo, backups, TDE |
| **Cifrado asimétrico** (RSA, ECC) | Par de claves pública/privada; lento | Intercambio de claves en TLS, firmas, certificados (día 2) |
| **Hash** (SHA-256) | Función unidireccional | Integridad, sumas de control |
| **Hash de contraseñas con sal y coste** (SCRAM-SHA-256, PBKDF2) | Unidireccional y lento a propósito | Almacenamiento de contraseñas de usuarios de la base de datos |
| **Modo de operación** (GCM, XTS, CBC) | Cómo se aplica el cifrado por bloques | GCM (autenticado), XTS (discos) |
| **Cifrado de sobre** (*envelope encryption*) | Los datos se cifran con una **clave de datos (DEK)**; la DEK se cifra con una **clave maestra (KEK)** guardada en un KMS/HSM | TDE, KMS cloud, backups |

### 2.2 Capas de cifrado en reposo

| Capa | Mecanismo | Protege frente a | No protege frente a |
|---|---|---|---|
| **Disco / volumen** | LUKS/dm-crypt, cifrado de volúmenes cloud (EBS, discos gestionados con KMS), cifrado de la cabina | Robo de discos, acceso al almacenamiento físico, instantáneas copiadas sin la clave | Cualquiera con acceso al sistema operativo en marcha o a la base de datos |
| **Base de datos (TDE)** | Oracle TDE (tablespaces/columnas), TDE de terceros en PostgreSQL | Acceso a los archivos de datos y backups fuera de la base de datos (copias de archivos, robo de backups) | Usuarios con acceso a la base de datos (ven datos en claro) |
| **Columna** | `pgcrypto`, `DBMS_CRYPTO`, Oracle TDE de columna | Exposición de columnas concretas en volcados, a usuarios sin la clave (si la clave no está en la base de datos) | Si la clave está en la base de datos, a quien la controle |
| **Aplicación** (cifrado en el cliente) | La aplicación cifra antes de enviar | Al DBA, a la base de datos comprometida, a los backups | Pérdida de funcionalidad (búsquedas, índices, ordenaciones sobre datos cifrados) |

Cuanto más "arriba" se cifra, más se protege frente a atacantes con acceso interno, pero más limitaciones funcionales y más complejidad.

### 2.3 Cifrado en tránsito

| Motor | Mecanismo |
|---|---|
| PostgreSQL | **TLS** (`ssl = on`, certificados del servidor; `hostssl` en `pg_hba.conf`; cliente con `sslmode=verify-full`); replicación también sobre TLS |
| Oracle | **TLS** (TCPS, puerto típico 2484) o **cifrado de red nativo** (`SQLNET.ENCRYPTION_SERVER = REQUIRED`, AES; sin certificados). Oracle recomienda TLS y ha declarado obsoleto el cifrado nativo en versiones recientes (verificar en la versión utilizada) |
| Cloud | TLS a los endpoints de servicios gestionados (CA del proveedor), cifrado del tráfico entre zonas por el proveedor (según documentación) |

La configuración de certificados se detalla en el día 2.

### 2.4 Gestión de claves (KMS)

| Requisito | Descripción |
|---|---|
| **Almacenamiento seguro** | Claves maestras en un **HSM** o **KMS** (AWS KMS, Azure Key Vault/Managed HSM, OCI Vault, Oracle Key Vault, HashiCorp Vault), no junto a los datos |
| **Control de acceso** | Quién puede usar la clave (cifrar/descifrar) y quién puede administrarla, separados |
| **Rotación** | Cambio periódico de la clave maestra (en cifrado de sobre, rotar la KEK no exige recifrar todos los datos) |
| **Copia de seguridad de las claves** | Sin la clave, los datos y los backups son irrecuperables |
| **Auditoría** | Registro de cada uso de la clave |
| **Disponibilidad** | Si el KMS no está disponible, la base de datos puede no arrancar o no abrir el keystore |
| **Destrucción controlada** | Periodos de espera para eliminar claves (protección frente a errores), borrado criptográfico intencionado |

---

## 3. Arquitectura

### 3.1 Oracle Transparent Data Encryption

```text
 Keystore (wallet) ── software (ewallet.p12 / cwallet.sso auto-login) / HSM / Oracle Key Vault / OCI Vault
      │ contiene la CLAVE MAESTRA (TDE master key) de la CDB y de cada PDB
      ▼
 Claves de tablespace / de tabla (cifradas con la clave maestra, guardadas en la base de datos)
      ▼
 Datos cifrados en los archivos de datos, redo, undo, temporal (tablespaces cifrados), backups RMAN
 (los datos se descifran en la SGA al leerlos: las aplicaciones no cambian)
```

| Tipo | Ámbito | Notas |
|---|---|---|
| **Cifrado de tablespace** | Todo el tablespace (datos, índices, LOB) | Recomendado; sin impacto en índices ni en planes; cifrado en línea o fuera de línea de tablespaces existentes |
| **Cifrado de columna** | Columnas concretas | Limitaciones (índices, algunos tipos); útil en casos específicos |
| Licencia | Opción **Advanced Security** de Enterprise Edition | Incluido en servicios cloud de Oracle (OCI, Autonomous: cifrado siempre activado) |
| Keystore | Software (contraseña o *auto-login*), HSM, **Oracle Key Vault** (gestión centralizada), OCI Vault | *Auto-login* abre el keystore automáticamente: cómodo, pero el archivo `cwallet.sso` debe protegerse como la propia clave |
| Multitenant | Modo *united* (keystore de la CDB para todas las PDB) o *isolated* (keystore por PDB) | Relevante para unplug/plug y clonación |

### 3.2 PostgreSQL: opciones de cifrado en reposo

PostgreSQL comunitario **no** incluye TDE. Opciones:

| Opción | Características |
|---|---|
| **Cifrado de volumen** (LUKS, volúmenes cloud con KMS) | La más habitual; transparente; protege frente a robo de discos e instantáneas |
| **Servicios gestionados** (RDS, Aurora, Azure, Cloud SQL, OCI) | Cifrado del almacenamiento con KMS (clave del proveedor o del cliente) |
| **TDE de terceros** (Percona `pg_tde` como extensión, distribuciones comerciales de EDB y Cybertec) | Cifrado a nivel de PostgreSQL; requisitos y madurez según producto/versión |
| **`pgcrypto`** | Funciones de cifrado de columnas (`pgp_sym_encrypt`, `encrypt`); la gestión de claves queda en manos de la aplicación |
| **Cifrado en la aplicación** | Máxima protección frente a accesos internos; limita consultas |
| **Backups cifrados** (pgBackRest `repo-cipher-type`, Barman con cifrado del almacenamiento) | Imprescindible si los backups salen del entorno |

### 3.3 Cifrado de backups

| Herramienta | Mecanismo |
|---|---|
| pgBackRest | `repo1-cipher-type=aes-256-cbc` + `repo1-cipher-pass` (clave del repositorio en un gestor de secretos, día 5) |
| `pg_dump` | No cifra: cifrar el archivo (gpg/age) o el almacenamiento de destino |
| RMAN | `CONFIGURE ENCRYPTION FOR DATABASE ON` (transparente con el keystore TDE), por contraseña (`SET ENCRYPTION ON IDENTIFIED BY`) o dual; los backups de tablespaces cifrados con TDE ya están cifrados; el cifrado de backups RMAN a disco requiere Advanced Security (a la nube con el módulo de backup en la nube, según condiciones) |
| Data Pump | `ENCRYPTION=ALL` (S64D5) |
| Cloud | Instantáneas cifradas con la clave del volumen; copias entre regiones/cuentas re-cifradas con claves de destino (S61D3) |

### 3.4 Arquitectura de claves en la nube

```text
 KMS (cuenta de seguridad / claves gestionadas por el cliente, CMK)
   ├── Clave "rds-erp-prod"   → cifra volúmenes, instantáneas, logs de la BD de producción
   │     Política: uso por el servicio RDS de la cuenta de producción; administración por el equipo de seguridad
   ├── Clave "rds-erp-dr"     → réplica/copias en la región de DR
   ├── Clave "backup-boveda"  → bóveda de backups en la cuenta aislada (S61D3)
   └── Registro de uso (CloudTrail / Key Vault logs / OCI Audit)
```

| Tipo de clave | Control | Uso |
|---|---|---|
| Gestionada por el proveedor | Mínimo | Cifrado por defecto sin gestión |
| **Gestionada por el cliente (CMK)** | Políticas, rotación, auditoría, revocación | Producción y datos regulados |
| **Importada / BYOK / HSM dedicado** | Material de clave generado por el cliente | Requisitos regulatorios estrictos |
| **Claves externas** (*hold your own key*, External Key Store) | Clave fuera del proveedor | Soberanía de datos |

---

## 4. Funcionamiento interno

### 4.1 Rendimiento

- AES con aceleración por hardware (AES-NI en x86, extensiones criptográficas en ARM) hace que el cifrado de volumen o de tablespace tenga un impacto **pequeño** (habitualmente de un solo dígito porcentual), mayor en cargas de E/S intensiva sin caché.
- Oracle TDE de tablespace descifra al leer los bloques en la caché: los datos en la SGA están en claro, las consultas no cambian y los índices funcionan normalmente.
- El cifrado de **columna** o de **aplicación** impide usar índices normales para búsquedas por rango u ordenación sobre los valores cifrados; se usan técnicas como columnas de búsqueda con hash (*blind index*) o tokenización.

### 4.2 Rotación de claves

| Escenario | Procedimiento |
|---|---|
| Oracle TDE | `ADMINISTER KEY MANAGEMENT SET KEY ... WITH BACKUP` crea una nueva clave maestra; las claves de tablespace se recifran con ella (sin recifrar los datos); recifrar los datos con nuevas claves de tablespace es una operación aparte (*rekey*) |
| KMS cloud | Rotación automática de la clave (nuevas versiones del material); los datos cifrados con versiones anteriores siguen siendo legibles |
| Volúmenes LUKS | Añadir/cambiar *keyslots* (frases de paso o claves que desbloquean la clave maestra del volumen) |
| pgBackRest | El cambio de clave del repositorio requiere un repositorio nuevo (planificar) |
| Cifrado de aplicación | Versionado de claves (identificador de clave junto al dato cifrado) y recifrado progresivo |

### 4.3 Disponibilidad y recuperación de claves

- Una base de datos con TDE **no puede abrir** los tablespaces cifrados sin el keystore abierto: el keystore (y su contraseña o el acceso al HSM/OKV) forma parte del **plan de DR** (S51).
- Las **copias de seguridad del keystore** (`WITH BACKUP`) deben conservarse de forma segura y separada de los backups de datos (si se guardan juntos, el cifrado de los backups pierde sentido).
- En la nube, **eliminar o desactivar una clave KMS** hace inaccesibles la base de datos y todos sus backups cifrados con ella (S61D3): proteger las claves con políticas, periodos de espera de eliminación y alertas.

### 4.4 Cifrado y Data Guard / replicación

- Oracle: las standbys necesitan el keystore (copiado o compartido vía OKV); el redo de datos cifrados viaja cifrado; se puede cifrar la standby en primer lugar y hacer switchover para cifrar sin parada (técnicas documentadas por Oracle).
- PostgreSQL: el cifrado de volumen es independiente en cada nodo; la replicación debe ir por TLS.

---

## 5. Conceptos técnicos importantes

### 5.1 Qué protege cada medida (modelo de amenazas)

| Amenaza | Cifrado de volumen | TDE | Columna/aplicación | TLS |
|---|---|---|---|---|
| Robo de discos / instantáneas | ✔ | ✔ | ✔ | — |
| Robo de backups / volcados | ✔ si el backup hereda el cifrado | ✔ (backups RMAN) | ✔ | — |
| Administrador del SO malintencionado | ✘ (con el sistema en marcha) | Parcial (no lee archivos; sí memoria) | ✔ si la clave no está en el servidor | — |
| DBA o cuenta de BD comprometida | ✘ | ✘ | ✔ (cifrado de aplicación) | — |
| Interceptación de red | — | — | ✔ (datos cifrados) | ✔ |
| Inyección SQL en la aplicación | ✘ | ✘ | Parcial | — |

El cifrado **no sustituye** al control de acceso, la auditoría ni el *hardening*: protege frente a ciertos vectores concretos.

### 5.2 Contraseñas de usuarios de la base de datos

| Motor | Recomendación |
|---|---|
| PostgreSQL | `password_encryption = scram-sha-256` (por defecto desde PostgreSQL 14); `pg_hba.conf` con `scram-sha-256` (no `md5`, no `password`, nunca `trust` en red) |
| Oracle | Verificadores de contraseña modernos (12C, basados en SHA-2 con PBKDF2); `SQLNET.ALLOWED_LOGON_VERSION_SERVER = 12` o superior para no aceptar verificadores antiguos; eliminar verificadores 10G heredados |

### 5.3 Protección de datos sensibles más allá del cifrado

| Técnica | Uso |
|---|---|
| **Enmascaramiento** (estático en copias, dinámico en consultas: Oracle Data Redaction, vistas, `anon` en PostgreSQL) | Entornos no productivos, usuarios sin necesidad de ver el dato completo |
| **Tokenización** | Sustituir el dato (por ejemplo, número de tarjeta) por un token; el dato real en una bóveda separada |
| **Seudonimización** | Separar identificadores de los datos (RGPD) |
| **Minimización** | No almacenar lo que no se necesita |

### 5.4 Cumplimiento

- **PCI DSS**: cifrado de datos de titulares de tarjetas en reposo y en tránsito, gestión de claves con separación de funciones.
- **RGPD**: el cifrado es una medida técnica apropiada (art. 32) y puede eximir de notificar a los interesados una brecha si los datos estaban cifrados de forma robusta.
- **ENS** (España) y normas sectoriales: requisitos de cifrado según nivel.
- Evidencias: configuración (IaC), inventario de claves, registros de uso y rotación, pruebas de recuperación con claves.

---

## 6. Ejemplos ilustrativos

### 6.1 Oracle TDE: keystore y cifrado de un tablespace

```sql
-- Ubicación del keystore (19c+: parámetro WALLET_ROOT + TDE_CONFIGURATION)
ALTER SYSTEM SET WALLET_ROOT = '/u01/app/oracle/admin/CDB19/wallet' SCOPE = SPFILE;
-- (reinicio)
ALTER SYSTEM SET TDE_CONFIGURATION = 'KEYSTORE_CONFIGURATION=FILE' SCOPE = BOTH;

-- En CDB$ROOT: crear y abrir el keystore, crear la clave maestra
ADMINISTER KEY MANAGEMENT CREATE KEYSTORE IDENTIFIED BY "<contraseña-keystore>";
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "<contraseña-keystore>" CONTAINER = ALL;
ADMINISTER KEY MANAGEMENT SET KEY IDENTIFIED BY "<contraseña-keystore>" WITH BACKUP CONTAINER = ALL;
-- Opcional: auto-login local (solo se abre en este servidor)
ADMINISTER KEY MANAGEMENT CREATE LOCAL AUTO_LOGIN KEYSTORE FROM KEYSTORE IDENTIFIED BY "<contraseña-keystore>";

-- En la PDB: cifrar en línea un tablespace existente
ALTER TABLESPACE datos_fact ENCRYPTION ONLINE USING 'AES256' ENCRYPT;

-- Comprobaciones
SELECT con_id, wrl_type, status, wallet_type FROM v$encryption_wallet;
SELECT tablespace_name, encrypted FROM dba_tablespaces;
```

**Qué representa:** la configuración básica de TDE con un keystore de software en modo unificado: clave maestra para la CDB y sus PDB (con copia de seguridad del keystore), apertura automática local y cifrado en línea de un tablespace existente sin parada. En producción se valora Oracle Key Vault o un HSM para centralizar y separar las claves. Requiere licencia de Advanced Security (salvo en servicios cloud de Oracle). Las contraseñas no deberían escribirse en scripts (se pueden usar contraseñas externas almacenadas en el propio keystore, según versión).

### 6.2 Rotación de la clave maestra TDE

```sql
ADMINISTER KEY MANAGEMENT SET KEY USING TAG 'rotacion-2026-12'
  FORCE KEYSTORE IDENTIFIED BY "<contraseña-keystore>" WITH BACKUP USING 'pre-rotacion-2026-12' CONTAINER = ALL;

SELECT key_id, tag, creation_time, activation_time FROM v$encryption_keys ORDER BY creation_time;
```

**Qué representa:** rotación periódica de la clave maestra: se genera una nueva, se recifran las claves de tablespace (no los datos) y se conserva la copia del keystore anterior (necesaria para restaurar backups antiguos). La sintaxis completa depende de la versión.

### 6.3 PostgreSQL: TLS obligatorio y contraseñas SCRAM

```ini
# postgresql.conf
ssl = on
ssl_cert_file = '/etc/postgresql/tls/servidor.crt'
ssl_key_file  = '/etc/postgresql/tls/servidor.key'
ssl_min_protocol_version = 'TLSv1.2'
password_encryption = 'scram-sha-256'
```

```text
# pg_hba.conf — solo conexiones TLS desde la red, con SCRAM
hostssl  erp          app_erp      10.40.16.0/20   scram-sha-256
hostssl  replication  replicador   10.40.64.0/20   scram-sha-256
hostnossl all         all          0.0.0.0/0       reject
host     all          all          0.0.0.0/0       reject
```

**Qué representa:** cifrado en tránsito obligatorio (las conexiones sin TLS se rechazan explícitamente), versión mínima de TLS y contraseñas almacenadas con SCRAM-SHA-256. Los usuarios con contraseñas antiguas en MD5 deben restablecerlas para que se guarden con SCRAM. La gestión de certificados se ve en el día 2.

### 6.4 Cifrado de columna con `pgcrypto` (clave fuera de la base de datos)

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE clientes.datos_sensibles (
  cliente_id   bigint PRIMARY KEY,
  iban_cifrado bytea NOT NULL,
  iban_hash    bytea NOT NULL            -- para búsquedas exactas sin descifrar (HMAC con otra clave)
);

-- La aplicación pasa la clave en cada operación (desde su gestor de secretos), nunca guardada en la base de datos
INSERT INTO clientes.datos_sensibles
VALUES (1001,
        pgp_sym_encrypt('ES9121000418450200051332', current_setting('app.clave_datos')),
        hmac('ES9121000418450200051332', current_setting('app.clave_busqueda'), 'sha256'));

SELECT pgp_sym_decrypt(iban_cifrado, current_setting('app.clave_datos'))
FROM   clientes.datos_sensibles
WHERE  iban_hash = hmac('ES9121000418450200051332', current_setting('app.clave_busqueda'), 'sha256');
```

**Qué representa:** cifrado de una columna sensible con la clave proporcionada por la aplicación en la sesión (`SET app.clave_datos = ...`, desde su gestor de secretos), más un HMAC para búsquedas exactas sin descifrar. Advertencias: la clave viaja en la sesión (exige TLS), puede aparecer en logs si se registran las sentencias (`log_statement`), y lo más robusto es cifrar en la propia aplicación. El valor de ejemplo es un IBAN de prueba.

### 6.5 Backups cifrados con pgBackRest

```ini
# /etc/pgbackrest/pgbackrest.conf (permisos 0640, propietario postgres)
[global]
repo1-type=s3
repo1-s3-bucket=backups-bd-erp
repo1-s3-endpoint=s3.eu-west-1.amazonaws.com
repo1-s3-region=eu-west-1
repo1-s3-key-type=auto                 # credenciales del rol IAM de la instancia (sin claves en el archivo)
repo1-cipher-type=aes-256-cbc
repo1-retention-full=4
# repo1-cipher-pass se inyecta desde el gestor de secretos (variable PGBACKREST_REPO1_CIPHER_PASS)
```

**Qué representa:** los backups y el WAL archivado se cifran **en el cliente** antes de subir a S3 (además del cifrado del bucket con KMS), con la frase de cifrado del repositorio gestionada como secreto. Perder esa frase hace irrecuperables los backups: debe guardarse en un gestor de secretos con copia segura (día 5).

---

## 7. Cifrado en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Cifrado en reposo nativo | No en la versión comunitaria (volumen, servicios gestionados, TDE de terceros) | **TDE** (Advanced Security): tablespace y columna |
| Gestión de claves | Externa (KMS, LUKS, gestor de la aplicación) | Keystore (software, HSM), **Oracle Key Vault**, OCI Vault |
| Columna | `pgcrypto` | TDE de columna, `DBMS_CRYPTO` |
| En tránsito | TLS | TLS (TCPS) o cifrado de red nativo (obsoleto en versiones recientes) |
| Backups | pgBackRest (cifrado en el cliente), almacenamiento cifrado | RMAN con cifrado (TDE/contraseña), Data Pump `ENCRYPTION` |
| Enmascaramiento | Vistas, extensión `anon` | Data Redaction (Advanced Security), Data Masking |
| Contraseñas | SCRAM-SHA-256 | Verificadores 12C, `ALLOWED_LOGON_VERSION_SERVER` |

---

## 8. Enfoque profesional DBA

- **Cifrar siempre en reposo** (volumen/servicio/TDE) y **en tránsito** (TLS obligatorio, también en replicación y backups).
- **Cifrar los backups** con claves distintas de los datos y gestionadas como secretos.
- **Gestionar claves** en KMS/HSM/OKV con políticas, rotación, auditoría, copias y separación de funciones; incluirlas en el plan de DR.
- **Evaluar cifrado de columna o de aplicación** para datos especialmente sensibles, conociendo sus limitaciones.
- **Contraseñas** con SCRAM-SHA-256 / verificadores 12C.
- **Complementar** con enmascaramiento, tokenización y minimización.
- **Documentar y evidenciar** el cifrado para auditorías de cumplimiento.

---

## 9. Consideraciones técnicas

- **Perder una clave** equivale a perder los datos y los backups.
- **El cifrado de volumen** no protege frente a usuarios con acceso al sistema o a la base de datos.
- **TDE** requiere licencia en Oracle Enterprise Edition on-premise.
- **El keystore de auto-login** debe protegerse como la propia clave.
- **El cifrado de columna** limita índices, búsquedas y ordenaciones.
- **Las claves en sesiones o scripts** pueden filtrarse a logs.
- **La disponibilidad del KMS** condiciona la de la base de datos.
- **Las opciones de TDE para PostgreSQL** dependen de productos de terceros y su madurez.

---

## 10. Resumen conceptual

- El **cifrado** protege la confidencialidad **en reposo** (volumen, **TDE**, columna, aplicación), **en tránsito** (**TLS**) y en **backups**.
- **Cifrado de sobre**: DEK cifra los datos; KEK (en **KMS/HSM**) cifra la DEK; rotar la KEK no exige recifrar los datos.
- **Oracle TDE** (tablespace/columna, keystore/OKV, Advanced Security); **PostgreSQL**: cifrado de volumen o del servicio, TDE de terceros, `pgcrypto`, cifrado en la aplicación.
- **Gestión de claves**: almacenamiento seguro, control de acceso, **rotación**, copias, auditoría, disponibilidad, destrucción controlada.
- Cada capa protege frente a amenazas distintas; el cifrado **complementa** (no sustituye) control de acceso, auditoría y *hardening*.

---

## 11. Referencias y documentación

- [PostgreSQL — Encryption Options](https://www.postgresql.org/docs/current/encryption-options.html)
- [PostgreSQL — Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL — pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)
- [Oracle Database Advanced Security Guide 19c (TDE, Data Redaction)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [Oracle Key Vault](https://docs.oracle.com/en/database/oracle/key-vault/)
- [Oracle Database Security Guide — Configuring Network Data Encryption / TLS](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [pgBackRest — Configuration (repo-cipher-type)](https://pgbackrest.org/configuration.html)
- [AWS KMS — Concepts (envelope encryption)](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [NIST SP 800-57 — Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
