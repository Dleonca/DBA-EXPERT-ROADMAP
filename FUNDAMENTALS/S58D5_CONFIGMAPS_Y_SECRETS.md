# Semana 58 · Día 5 — Contenedores, orquestación y monitoreo: ConfigMaps y Secrets

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Configuración y datos sensibles en Kubernetes para bases de datos: ConfigMaps, Secrets, cifrado, gestores externos y rotación
> **Tecnologías:** Kubernetes 1.29+, cifrado en reposo (EncryptionConfiguration, KMS v2), External Secrets Operator, Secrets Store CSI Driver, HashiCorp Vault, Sealed Secrets / SOPS, cert-manager. PostgreSQL 16/17 y Oracle 19c/23ai.

---

## 1. Introducción

### 1.1 Definición

- Un **ConfigMap** es un objeto de Kubernetes que almacena **configuración no sensible** como pares clave-valor o archivos (por ejemplo, un `postgresql.conf` parcial, reglas de `pg_hba.conf`, consultas de un exporter, un `tnsnames.ora`).
- Un **Secret** es un objeto análogo para **datos sensibles**: contraseñas, claves de API, certificados y claves privadas TLS, credenciales de registros de imágenes, wallets de Oracle.

Ambos se **desacoplan** de las imágenes (S57D2) y de los Pods: se definen por separado y se **inyectan** en los contenedores como **variables de entorno** o como **archivos** montados.

### 1.2 Propósito

- **Reutilizar** la misma imagen con distintas configuraciones por entorno o clúster.
- **Gestionar la configuración como código** (GitOps, semana 55) sin incluir secretos en Git.
- **Controlar el acceso** a las credenciales mediante RBAC.
- **Rotar** contraseñas y certificados sin reconstruir imágenes.

### 1.3 Importancia y contexto

Una base de datos necesita configuración (parámetros, reglas de acceso) y muchos secretos (contraseñas de superusuario, de la aplicación, de replicación, de backups, certificados TLS, credenciales del almacenamiento de objetos). Errores típicos: contraseñas en variables de entorno visibles, Secrets accesibles a cualquiera con permisos amplios en el namespace, Secrets "cifrados" que solo están en base64, o rotaciones que dejan a la aplicación sin acceso. Esta lección cierra la semana y conecta con los operadores (semana 59), que crean y consumen estos objetos.

---

## 2. Fundamentos y conceptos

### 2.1 ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pg-erp-config
  namespace: bases-datos
data:
  PGTZ: "Europe/Madrid"                       # clave-valor (para variables de entorno)
  postgresql-extra.conf: |                    # archivo
    log_min_duration_statement = 500
    log_lock_waits = on
    shared_preload_libraries = 'pg_stat_statements'
```

| Característica | Detalle |
|---|---|
| Tamaño máximo | 1 MiB por objeto |
| `data` / `binaryData` | Texto / binario (base64) |
| `immutable: true` | No se puede modificar (se crea uno nuevo): evita cambios accidentales y reduce la carga en la API |
| Ámbito | Namespace |

### 2.2 Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pg-erp-app
  namespace: bases-datos
type: kubernetes.io/basic-auth
stringData:                                   # en claro al escribir; se almacena en base64 en data
  username: app_erp
  password: "..."                             # NUNCA en Git en claro (sección 5)
```

| Tipo | Uso |
|---|---|
| `Opaque` | Genérico |
| `kubernetes.io/basic-auth` | Usuario y contraseña |
| `kubernetes.io/tls` | Certificado (`tls.crt`) y clave privada (`tls.key`) |
| `kubernetes.io/dockerconfigjson` | Credenciales de registro de imágenes (`imagePullSecrets`, por ejemplo para Oracle Container Registry) |
| `kubernetes.io/ssh-auth` | Clave SSH |

**Importante**: base64 **no es cifrado**. Cualquiera con permiso `get` sobre el Secret puede leerlo. La protección real viene de: RBAC, **cifrado en reposo** en etcd, auditoría, y no almacenar los secretos en claro en Git.

### 2.3 Formas de consumo

| Forma | Ejemplo | Actualización si cambia el objeto |
|---|---|---|
| Variable de entorno (`valueFrom`, `envFrom`) | `POSTGRES_PASSWORD` desde un Secret | **No**: requiere reiniciar el contenedor |
| Volumen (archivos) | `/etc/pg-secretos/password` | **Sí**, con retardo (sincronización del kubelet, del orden de un minuto) |
| Volumen con `subPath` | Un archivo concreto en una ruta existente | **No** se actualiza |
| Argumentos del comando | `args: ["-c", "work_mem=$(WORK_MEM)"]` (a partir de variables) | Requiere reinicio |

Para secretos, se prefieren **archivos montados** (no aparecen en `kubectl describe pod`, en el entorno de los procesos ni en volcados del entorno) y aplicaciones/imágenes que lean variables `*_FILE`.

### 2.4 Qué va en cada objeto

| ConfigMap | Secret |
|---|---|
| Parámetros de PostgreSQL/Oracle | Contraseñas (superusuario, aplicación, replicación, monitorización) |
| Reglas de `pg_hba.conf` (sin datos sensibles) | Certificados de servidor y CA privada; claves TLS |
| Consultas personalizadas de exporters | Credenciales del almacenamiento de backups (S3, Azure) y clave de cifrado de pgBackRest |
| `tnsnames.ora`, `sqlnet.ora` sin secretos | Wallets de Oracle (`cwallet.sso`, `ewallet.p12`) |
| Scripts de inicialización sin credenciales | Credenciales de registros privados |

---

## 3. Arquitectura

### 3.1 Flujo de configuración de una base de datos en Kubernetes

```text
 Git (GitOps)                              Gestor de secretos externo (Vault, AWS SM, Azure KV...)
   ├── ConfigMaps (parámetros, pg_hba)            │
   ├── Recurso del operador (Cluster)             │  External Secrets Operator / Secrets Store CSI
   └── ExternalSecret (referencia, sin valor) ────┘
            │                                     ▼
            ▼                               Secret de Kubernetes (cifrado en etcd)
      API server ──► etcd                         │
            │                                     │
            ▼                                     ▼
      Pod de base de datos:  ConfigMap → archivos de configuración / variables
                             Secret    → /etc/pg-secretos/* (archivos, modo 0400)
      Pod de aplicación:     Secret de la aplicación → credenciales de conexión
```

### 3.2 Cifrado en reposo y control de acceso

| Capa | Mecanismo |
|---|---|
| **etcd** | Cifrado en reposo de Secrets con `EncryptionConfiguration` (proveedores `aescbc`, `aesgcm`, `secretbox`, o **KMS v2** con claves en un KMS externo, recomendado). En Kubernetes gestionados se activa con la opción del proveedor |
| **RBAC** | Solo las identidades necesarias tienen `get`/`list`/`watch` sobre Secrets del namespace de bases de datos (`list` también expone el contenido) |
| **Creación de Pods** | Quien puede crear Pods en un namespace puede montar cualquier Secret de ese namespace: separar namespaces por sensibilidad |
| **Nodo** | Los Secrets montados se almacenan en **tmpfs** en el nodo, solo en nodos con Pods que los usan |
| **Auditoría** | Registrar accesos a Secrets en la auditoría de la API |
| **Backups de etcd** | Contienen los Secrets: proteger y cifrar (S51D3) |

### 3.3 Gestores de secretos externos

| Herramienta | Funcionamiento |
|---|---|
| **External Secrets Operator (ESO)** | Un objeto `ExternalSecret` (en Git, sin valores) indica qué secreto leer de un gestor externo; el operador crea y mantiene sincronizado el Secret de Kubernetes |
| **Secrets Store CSI Driver** | Monta secretos del gestor externo directamente como volumen en el Pod (opcionalmente sincroniza a un Secret) |
| **Vault Agent Injector** | Un sidecar obtiene y renueva secretos de Vault y los escribe en un volumen compartido; admite **credenciales dinámicas** de bases de datos |
| **Sealed Secrets** | Secrets cifrados con una clave del clúster, que **pueden guardarse en Git**; el controlador los descifra en el clúster |
| **SOPS** | Cifrado de archivos YAML con claves de KMS/age/PGP; integración con Flux/Argo CD |

### 3.4 Certificados TLS: cert-manager

**cert-manager** emite y **renueva automáticamente** certificados (desde una CA interna, Vault, ACME) y los guarda en Secrets `kubernetes.io/tls`. Para bases de datos permite TLS en servidor (con los nombres de los Services: `pg-erp-rw.bases-datos.svc`) y certificados de cliente para autenticación mutua (incluida la replicación). Varios operadores de PostgreSQL gestionan sus propios certificados o se integran con cert-manager.

---

## 4. Funcionamiento interno

### 4.1 Propagación de cambios

| Cambio | Qué ocurre | Qué hay que hacer en la base de datos |
|---|---|---|
| ConfigMap montado como archivo | El kubelet actualiza el archivo (enlace simbólico atómico) tras un retardo | PostgreSQL no relee la configuración sola: `pg_reload_conf()` (o reinicio si el parámetro lo exige); los operadores lo automatizan |
| Secret montado como archivo (contraseña) | El archivo se actualiza | La contraseña **en la base de datos** también debe cambiarse (`ALTER ROLE`), y los clientes deben usar la nueva |
| Variable de entorno | No cambia | Reiniciar el Pod (por ejemplo, con un *rollout* o una anotación con el hash de la configuración) |
| Certificado TLS renovado | Nuevos archivos | `pg_reload_conf()` (PostgreSQL recarga los archivos SSL al recargar la configuración) |

Patrón habitual: incluir en la plantilla del Pod una **anotación con el hash** del ConfigMap/Secret, de modo que un cambio provoque un reinicio controlado; o usar un controlador que lo haga (Reloader). Para bases de datos, preferir **recarga** antes que reinicio, salvo parámetros que lo requieran.

### 4.2 Rotación de contraseñas de bases de datos

Cambiar una contraseña implica tres partes que deben coordinarse: el **gestor de secretos**, la **base de datos** y los **clientes**. Estrategias:

| Estrategia | Funcionamiento |
|---|---|
| **Dos usuarios alternos** (A/B) | La aplicación usa A; se cambia la contraseña de B; la aplicación pasa a B; después se rota A. Sin interrupción |
| **Rollover gradual de contraseñas** (Oracle 21c y 19c con RU recientes: `PASSWORD_ROLLOVER_TIME` en el perfil) | Durante un periodo, la contraseña antigua y la nueva son válidas |
| **Credenciales dinámicas** (Vault database secrets engine) | Cada aplicación obtiene usuarios temporales con caducidad; Vault los crea y elimina en la base de datos |
| **Autenticación sin contraseña** | Certificados de cliente (`cert` en `pg_hba.conf`), IAM de la nube (servicios gestionados), Kerberos |
| Cambio simple | Breve interrupción mientras los clientes reconectan con la nueva contraseña |

PostgreSQL no admite dos contraseñas válidas a la vez para un mismo rol; Oracle sí con el rollover gradual.

### 4.3 Secretos y operadores

Los operadores de PostgreSQL suelen:

- **Generar** las contraseñas del superusuario y del usuario de la aplicación en Secrets (por ejemplo, `<cluster>-app` con `username`, `password`, `uri`, `jdbc-uri` en CloudNativePG).
- **Aceptar** Secrets existentes proporcionados por el usuario (por ejemplo, desde ESO).
- **Gestionar** certificados TLS de servidor y de replicación.
- **Aplicar** cambios de configuración declarados en su recurso (recarga o reinicio *rolling* según el parámetro).

El DBA debe saber **qué Secrets crea el operador**, quién tiene acceso a ellos y cómo se rotan.

---

## 5. Conceptos técnicos importantes

### 5.1 Secretos y Git (GitOps)

| Opción | Qué se guarda en Git |
|---|---|
| ❌ Secret en claro / base64 | El secreto (inaceptable) |
| Sealed Secrets | El secreto cifrado con la clave pública del clúster |
| SOPS | El YAML con los valores cifrados (KMS/age) |
| **External Secrets Operator** | Solo la **referencia** al secreto en el gestor externo |
| Generación por el operador | Nada (el Secret se crea en el clúster) |

### 5.2 Riesgos frecuentes

| Riesgo | Prevención |
|---|---|
| Contraseñas en variables de entorno | Archivos montados y `*_FILE` |
| `kubectl get secret -o yaml` al alcance de muchos | RBAC por namespace; auditoría |
| Secrets en etcd sin cifrar | Cifrado en reposo con KMS |
| Secrets en Git, en el historial de CI o en logs | ESO/Sealed Secrets/SOPS; `no_log` en Ansible (S56D4); escáneres (S55D1) |
| Contraseñas compartidas entre aplicaciones | Un usuario por aplicación con privilegios mínimos |
| Rotación que rompe la aplicación | Estrategias de rotación sin interrupción; pruebas |
| Certificados caducados | cert-manager y alertas de caducidad |
| `pg_hba.conf` en ConfigMap con reglas amplias | Revisión por PR; reglas mínimas |

### 5.3 Configuración de PostgreSQL desde ConfigMaps

| Método | Comentario |
|---|---|
| Archivo incluido (`include_dir` / `include_if_exists`) apuntando a un ConfigMap montado | Configuración por capas; recarga con `pg_reload_conf()` |
| Argumentos `-c` | Simples; requieren reinicio para cambiar |
| `ALTER SYSTEM` | Persistido en el volumen de datos, **fuera** del control de Git: evitarlo en entornos declarativos (o deshabilitarlo: `allow_alter_system = off` en PostgreSQL 17+) |
| Recurso del operador | La forma estándar con operadores: el operador genera la configuración y la aplica |

### 5.4 Oracle: wallets y configuración de red

- **Wallets** (Secure External Password Store, TLS) en Secrets montados como archivos con permisos restrictivos; `TNS_ADMIN` apuntando al directorio montado (junto a `sqlnet.ora` y `tnsnames.ora` desde un ConfigMap).
- Credenciales de **Oracle Container Registry** en un Secret `dockerconfigjson` para descargar las imágenes.
- El Oracle Database Operator usa Secrets para las contraseñas administrativas y los wallets de las bases de datos que gestiona.

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de PostgreSQL por capas desde un ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: pg-lab-config
  namespace: bases-datos
data:
  postgresql.conf: |
    listen_addresses = '*'
    allow_alter_system = off
    include_dir = 'conf.d'                    # relativo al directorio de este archivo
  10-base.conf: |
    log_min_duration_statement = 500
    log_line_prefix = '%m [%p] %q%u@%d app=%a '
    shared_preload_libraries = 'pg_stat_statements'
  20-memoria.conf: |
    shared_buffers = 1GB
    work_mem = 16MB
    maintenance_work_mem = 256MB
```

```yaml
# Fragmento del Pod: postgresql.conf principal en /etc/postgresql y el resto en su subdirectorio conf.d
containers:
  - name: postgres
    image: postgres:17.2
    args: ["-c", "config_file=/etc/postgresql/postgresql.conf"]
    volumeMounts:
      - { name: config, mountPath: /etc/postgresql, readOnly: true }
volumes:
  - name: config
    configMap:
      name: pg-lab-config
      items:
        - { key: postgresql.conf, path: postgresql.conf }
        - { key: 10-base.conf, path: conf.d/10-base.conf }
        - { key: 20-memoria.conf, path: conf.d/20-memoria.conf }
```

```bash
kubectl -n bases-datos apply -f pg-lab-config.yaml        # cambio de work_mem
# ... tras la propagación al volumen (del orden de un minuto):
kubectl -n bases-datos exec pg-lab-0 -- psql -U postgres -XAtc "SELECT pg_reload_conf()"
# En otra llamada: la sesión que pide la recarga todavía puede mostrar los valores anteriores
kubectl -n bases-datos exec pg-lab-0 -- psql -U postgres -XAtc \
  "SELECT name, setting, pending_restart FROM pg_settings WHERE name IN ('work_mem','shared_buffers')"
```

**Qué representa:** configuración versionable en Git, organizada por archivos y cargada con `include_dir`; los parámetros dinámicos se aplican con una recarga, y `pending_restart` señala los que requieren reinicio. Deshabilitar `ALTER SYSTEM` mantiene Git como única fuente de verdad. (`include_dir` es una directiva del archivo de configuración, no un parámetro: con `-c include_dir=...` PostgreSQL no arranca. Por eso se indica un `postgresql.conf` propio con `config_file`, que sustituye al generado por `initdb`; `pg_hba.conf` sigue en el directorio de datos. El archivo principal queda fuera de `conf.d` para que no se incluya a sí mismo.)

### 6.2 Secret de credenciales montado como archivos

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pg-lab-credenciales
  namespace: bases-datos
type: Opaque
stringData:
  password: "..."            # generado y aplicado fuera de Git (o mediante ExternalSecret)
  replicador: "..."
```

```yaml
volumes:
  - name: secretos
    secret:
      secretName: pg-lab-credenciales
      defaultMode: 0400
containers:
  - name: postgres
    env:
      - { name: POSTGRES_PASSWORD_FILE, value: /etc/pg-secretos/password }
    volumeMounts:
      - { name: secretos, mountPath: /etc/pg-secretos, readOnly: true }
```

**Qué representa:** las contraseñas llegan al contenedor como archivos de solo lectura con permisos restrictivos (no como variables visibles); la imagen oficial lee la contraseña inicial desde el archivo. (`defaultMode` se aplica junto con `fsGroup` del Pod; si el proceso no es propietario, puede necesitarse `0440`.)

### 6.3 ExternalSecret desde un gestor externo

```yaml
apiVersion: external-secrets.io/v1beta1        # la versión de la API depende de la versión de ESO
kind: ExternalSecret
metadata:
  name: pg-erp-app
  namespace: erp
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-dba
    kind: ClusterSecretStore
  target:
    name: pg-erp-app                            # Secret de Kubernetes que se crea/actualiza
    template:
      type: kubernetes.io/basic-auth
  data:
    - secretKey: username
      remoteRef: { key: bases-datos/pg-erp/app, property: username }
    - secretKey: password
      remoteRef: { key: bases-datos/pg-erp/app, property: password }
```

**Qué representa:** en Git solo está la **referencia** (dónde está el secreto y cómo construir el Secret); el valor vive en el gestor externo, con auditoría y rotación centralizadas, y ESO mantiene el Secret de Kubernetes sincronizado.

### 6.4 Certificado TLS para la base de datos con cert-manager

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: pg-erp-servidor
  namespace: bases-datos
spec:
  secretName: pg-erp-tls                        # Secret kubernetes.io/tls resultante
  duration: 2160h                               # 90 días
  renewBefore: 360h                             # renovar 15 días antes
  commonName: pg-erp-rw.bases-datos.svc
  dnsNames:
    - pg-erp-rw
    - pg-erp-rw.bases-datos.svc
    - pg-erp-ro.bases-datos.svc
    - "*.pg-erp.bases-datos.svc"
  issuerRef:
    name: ca-interna-dba
    kind: ClusterIssuer
```

**Qué representa:** un certificado de servidor con los nombres de los Services (día 3), renovado automáticamente; montado en el Pod como `ssl_cert_file`/`ssl_key_file`, permite a los clientes conectar con `sslmode=verify-full`. Tras la renovación, una recarga de PostgreSQL aplica los archivos nuevos (los operadores lo gestionan).

### 6.5 Rotación sin interrupción con dos usuarios (PostgreSQL)

```sql
-- Estado inicial: la aplicación usa app_erp_a; app_erp_b existe con los mismos privilegios (rol de grupo app_erp_rw)
-- 1. Nueva contraseña para B (generada por el gestor de secretos)
ALTER ROLE app_erp_b PASSWORD 'nueva-contraseña-B';
-- 2. Actualizar el secreto de la aplicación para usar app_erp_b → reinicio/recarga de la aplicación
-- 3. Verificar que no quedan sesiones de A
SELECT count(*) FROM pg_stat_activity WHERE usename = 'app_erp_a';
-- 4. Rotar A para la siguiente vez (o deshabilitarla hasta entonces)
ALTER ROLE app_erp_a PASSWORD 'nueva-contraseña-A';
```

**Qué representa:** como PostgreSQL no admite dos contraseñas a la vez por rol, se alternan dos roles con los mismos privilegios (heredados de un rol de grupo); la aplicación cambia de usuario sin cortar el servicio. En Oracle, el **rollover gradual** de contraseñas permite rotar un solo usuario manteniendo la contraseña antigua válida durante un tiempo.

### 6.6 RBAC: solo el equipo DBA y el operador leen los Secrets de bases de datos

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: lectura-secretos-bd
  namespace: bases-datos
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: lectura-secretos-bd-dba
  namespace: bases-datos
subjects:
  - kind: Group
    name: equipo-dba                      # grupo del proveedor de identidad
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: lectura-secretos-bd
  apiGroup: rbac.authorization.k8s.io
```

**Qué representa:** los Secrets del namespace de bases de datos solo son legibles por el equipo DBA (y por la ServiceAccount del operador, con su propio RBAC); los equipos de aplicaciones reciben **sus** credenciales en **su** namespace (por ejemplo, mediante ESO), no acceso al namespace de la base de datos.

---

## 7. Configuración y secretos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Configuración | `postgresql.conf` por capas (`include_dir`), `pg_hba.conf`, recurso del operador | Parámetros (SPFILE) aplicados por scripts/operador; `sqlnet.ora`/`tnsnames.ora` en ConfigMaps |
| Recarga | `pg_reload_conf()`; `pending_restart` | `ALTER SYSTEM ... SCOPE=MEMORY/BOTH` para dinámicos; reinicio para estáticos |
| Contraseñas | Secrets; `*_FILE`; un rol por aplicación | Secrets; wallets (SEPS) |
| Rotación sin interrupción | Dos roles alternos; credenciales dinámicas (Vault) | Rollover gradual de contraseñas (`PASSWORD_ROLLOVER_TIME`); credenciales dinámicas |
| TLS | `ssl_cert_file`/`ssl_key_file` desde Secret TLS; recarga | Wallet con certificados (TCPS) |
| Bloquear cambios fuera de Git | `allow_alter_system = off` (PG 17+) | Control de privilegios (`ALTER SYSTEM`) y auditoría |

---

## 8. Enfoque profesional DBA

- **ConfigMaps** para configuración, versionados en Git y revisados por PR; **Secrets** para todo lo sensible.
- **Secrets como archivos** montados con permisos restrictivos; evitar variables de entorno.
- **Cifrado en reposo** de etcd (KMS), **RBAC** estricto por namespace y **auditoría**.
- **Gestor de secretos externo** (ESO, CSI, Vault) o Secrets cifrados (Sealed Secrets/SOPS); **nunca** secretos en claro en Git.
- **cert-manager** (o el operador) para certificados TLS con los nombres de los Services y renovación automática.
- **Rotación planificada** sin interrupción (roles alternos, rollover gradual, credenciales dinámicas).
- **Recarga** de la base de datos tras cambios; reinicios solo cuando el parámetro lo exija.
- **Conocer qué Secrets crea el operador** y quién accede a ellos.

---

## 9. Consideraciones técnicas

- **base64 no es cifrado**.
- **Las variables de entorno** no se actualizan sin reiniciar; los volúmenes con `subPath` tampoco.
- **La propagación** de cambios a volúmenes tarda (del orden de un minuto).
- **Quien puede crear Pods** en un namespace puede leer sus Secrets.
- **`list` sobre Secrets** expone su contenido.
- **Los backups de etcd** contienen los Secrets.
- **PostgreSQL no relee** la configuración sin `pg_reload_conf()`.
- **El límite de 1 MiB** por ConfigMap/Secret.
- **Las APIs** de ESO, cert-manager y otros componentes cambian entre versiones.

---

## 10. Resumen conceptual

- **ConfigMaps** (configuración) y **Secrets** (datos sensibles) desacoplan la configuración de imágenes y Pods; se consumen como **variables** o **archivos**.
- **Secrets**: tipos (`Opaque`, `basic-auth`, `tls`, `dockerconfigjson`), **base64 ≠ cifrado**; protección con **cifrado en reposo (KMS)**, **RBAC**, **auditoría**, separación de namespaces.
- **Gestores externos** (External Secrets Operator, Secrets Store CSI, Vault) y **Sealed Secrets/SOPS** para GitOps sin secretos en claro.
- **cert-manager** para TLS con renovación automática.
- Cambios: archivos montados se actualizan (con retardo), variables no; la base de datos requiere **recarga** o **reinicio**.
- **Rotación** de contraseñas sin interrupción: **roles alternos** (PostgreSQL), **rollover gradual** (Oracle), **credenciales dinámicas**.

---

## 11. Referencias y documentación

- [Kubernetes — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes — Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Kubernetes — Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [External Secrets Operator](https://external-secrets.io/)
- [Secrets Store CSI Driver](https://secrets-store-csi-driver.sigs.k8s.io/)
- [cert-manager](https://cert-manager.io/docs/)
- [HashiCorp Vault — Database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [PostgreSQL — Setting Parameters (include_dir, allow_alter_system)](https://www.postgresql.org/docs/current/config-setting.html)
- [Oracle Database Security Guide — Gradual Database Password Rollover](https://docs.oracle.com/en/database/oracle/oracle-database/21/dbseg/)
