# Semana 51 · Día 4 — Alta disponibilidad empresarial y recuperación: Inmutabilidad

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Inmutabilidad de los backups
> **Motores:** PostgreSQL (16/17/18) y Oracle Database (19c/23ai), con almacenamiento de objetos, cintas y appliances. Las capacidades de cada proveedor y herramienta deben contrastarse con su documentación.

---

## 1. Introducción

### 1.1 Definición

Un backup **inmutable** es una copia que, durante un **periodo de retención** definido, **no puede ser modificada ni eliminada** por nadie, incluidos los administradores del sistema de backups y las cuentas con privilegios elevados (según el modo de protección). Se basa en el principio **WORM** (*Write Once, Read Many*): escribir una vez, leer muchas.

Junto con el **aislamiento** (*air gap*), físico o lógico, la inmutabilidad es la principal defensa de los backups frente al **ransomware** y frente a errores o acciones maliciosas internas.

### 1.2 Propósito

- Garantizar que **existe una copia recuperable** aunque un atacante obtenga credenciales administrativas de producción y del sistema de backups.
- Proteger frente a **borrados accidentales** y errores de configuración (por ejemplo, una política de retención mal escrita).
- Cumplir **requisitos legales** de conservación (registros financieros, sanitarios) que exigen que los datos no se alteren durante un periodo.

### 1.3 Importancia y contexto

Los ataques de ransomware actuales no se limitan a cifrar los servidores: buscan **activamente** los backups (consolas de backup, repositorios, snapshots, réplicas) para cifrarlos o borrarlos antes de lanzar el ataque, eliminando la posibilidad de recuperación sin pagar. Un backup externo (día 3) que puede borrarse con las credenciales robadas no protege frente a este escenario. La inmutabilidad es la característica que lo hace resistente, y es el "1" adicional de la regla 3-2-1-1-0.

---

## 2. Fundamentos y conceptos

### 2.1 Modelo de amenazas

| Amenaza | ¿La detiene un backup externo normal? | ¿La detiene un backup inmutable? |
|---|---|---|
| Pérdida del sitio | Sí | Sí |
| Borrado accidental de un backup | Parcialmente | Sí (durante la retención) |
| Política de retención mal configurada que borra backups | No | Sí |
| Atacante con credenciales del servidor de base de datos | Depende de los permisos | Sí |
| Atacante con credenciales del sistema de backups | **No** | Sí (con modo estricto) |
| Atacante con credenciales de administrador de la cuenta de almacenamiento | **No** | Sí con modo de cumplimiento (*compliance*); no con modos que permiten anularlo |
| Cifrado malicioso de los archivos de backup | No | Sí (los objetos no pueden sobrescribirse) |
| Corrupción o malware **dentro** de los datos respaldados | No | **No**: la inmutabilidad protege la copia, no su contenido |

La última fila es importante: un backup inmutable de una base de datos ya comprometida (con datos alterados o malware latente) conserva ese estado. Por eso hacen falta **retención suficiente** (para disponer de puntos anteriores a la infección) y **verificación** del contenido al restaurar.

### 2.2 Inmutabilidad frente a aislamiento

| Concepto | Descripción |
|---|---|
| **Inmutabilidad** | Los datos no pueden modificarse ni borrarse durante la retención, aunque el sistema esté conectado |
| **Aislamiento físico** (*air gap*) | La copia no está conectada a ninguna red (cintas retiradas de la biblioteca, discos desconectados) |
| **Aislamiento lógico** | La copia está en un entorno separado (otra cuenta, otra red, credenciales independientes, conexión solo durante ventanas controladas: *cyber vault*) |

Las estrategias robustas combinan ambos: copias inmutables en un entorno lógicamente aislado y, para los datos más críticos, copias fuera de línea.

### 2.3 Mecanismos de inmutabilidad

| Mecanismo | Dónde | Características |
|---|---|---|
| **Bloqueo de objetos** (*Object Lock*) en almacenamiento de objetos | AWS S3, compatibles S3 (varios productos), OCI Object Storage (*retention rules*), Azure Blob (*immutable storage*), Google Cloud Storage (*bucket lock* / *object retention*) | Retención por objeto o por contenedor; modos con y sin posibilidad de anulación; retenciones legales (*legal hold*) |
| **Cintas WORM** y cintas retiradas | Bibliotecas LTO, custodia externa | Inmutables y fuera de línea por naturaleza |
| **Snapshots inmutables** de cabinas y sistemas de almacenamiento | Cabinas empresariales, sistemas de archivos con snapshots protegidos | Rápidos; deben estar protegidos frente a los administradores de la cabina y no ser la única copia (misma cabina) |
| **Appliances de backup** con protección | Por ejemplo, Oracle ZDLRA, appliances de terceros | Políticas de retención protegidas, replicación a otro appliance |
| **Repositorios endurecidos** (*hardened repositories*) | Servidores Linux con acceso restringido, sin credenciales persistentes, con atributos de inmutabilidad del sistema de archivos | Requieren un diseño cuidadoso: un administrador `root` puede anular protecciones locales |

### 2.4 Modos de retención (ejemplo: S3 Object Lock)

| Modo | Comportamiento |
|---|---|
| **Governance** | Protege frente a la mayoría de usuarios, pero los que tienen un permiso especial pueden anular la retención o borrar | 
| **Compliance** | **Nadie** (ni la cuenta raíz) puede borrar o acortar la retención hasta que expire |
| **Legal hold** | Retención indefinida hasta que se retire explícitamente, independiente de la retención por tiempo |

Otros proveedores ofrecen conceptos equivalentes (políticas de retención bloqueadas, contenedores con políticas inmutables bloqueadas). El modo de cumplimiento ofrece la máxima protección, pero también implica que los datos (y su coste) **no pueden eliminarse** antes de tiempo, incluso si fue un error.

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura de backups resistentes a ransomware

```text
 ┌──────── Entorno de producción (cuenta/red A) ────────┐
 │ PostgreSQL / Oracle                                   │
 │ Agente de backup: credenciales SOLO de escritura      │
 └──────────────────────────┬────────────────────────────┘
                            │ escritura (TLS, red privada)
 ┌──────────────────────────▼────────────────────────────┐
 │ Repositorio de backups (cuenta/red B, administración    │
 │ separada, MFA, aprobación dual)                         │
 │  · Almacenamiento de objetos con Object Lock (compliance│
 │    o governance estricto), versionado                   │
 │  · Retención mínima ≥ ventana de detección de ataques   │
 │  · Auditoría y alertas de borrados/cambios de política  │
 └──────────────────────────┬────────────────────────────┘
                            │ replicación controlada
 ┌──────────────────────────▼────────────────────────────┐
 │ Bóveda aislada / copia fuera de línea (opcional):       │
 │ otra región/proveedor, cintas, cyber vault              │
 └─────────────────────────────────────────────────────────┘
                            │
 ┌──────────────────────────▼────────────────────────────┐
 │ Entorno de recuperación limpio (clean room) para        │
 │ restaurar, analizar y verificar antes de reconectar     │
 └─────────────────────────────────────────────────────────┘
```

### 3.2 Principios de diseño

| Principio | Aplicación |
|---|---|
| **Separación de funciones** | Quien administra producción no administra el repositorio de backups, y viceversa |
| **Mínimo privilegio** | Credenciales de backup capaces de escribir y leer, no de borrar ni de cambiar políticas |
| **Autenticación fuerte** | MFA para la consola del repositorio y operaciones destructivas |
| **Aprobación dual** | Cambios de políticas de retención o desbloqueos requieren dos personas |
| **Credenciales efímeras** | Identidades federadas o tokens de corta duración en lugar de claves estáticas almacenadas en los servidores |
| **Auditoría y alertas** | Registro inmutable de accesos; alertas ante intentos de borrado o desactivación de protecciones |
| **Retención suficiente** | Mayor que el tiempo probable entre la intrusión y su detección (con frecuencia, semanas) |

### 3.3 Integración con las herramientas de backup

| Herramienta | Consideraciones con almacenamiento inmutable |
|---|---|
| **pgBackRest** | Puede escribir en contenedores con bloqueo de objetos; su **expiración** (`expire`) intentará borrar backups y WAL caducados: si la retención del bloqueo es mayor que la de la herramienta, los borrados fallarán hasta que expire el bloqueo. Hay que **alinear** la retención de pgBackRest con la del bloqueo (o gestionar la expiración con el ciclo de vida del almacenamiento). Consultar la documentación de la versión sobre el soporte de *object lock*. |
| **Barman cloud / WAL-G** | Mismas consideraciones: los procesos de limpieza deben respetar la retención inmutable |
| **RMAN** | Backups a almacenamiento de objetos con retención inmutable (por ejemplo, contenedores con reglas de retención en OCI mediante el Cloud Backup Module); `DELETE OBSOLETE` fallará sobre piezas protegidas hasta que expire la retención: coordinar la política de retención de RMAN con la del almacenamiento |
| **ZDLRA** | Protección integrada de los backups y del redo, replicación a otro appliance y a cinta/nube |

### 3.4 El "clean room" (entorno de recuperación limpio)

Tras un ataque, no se restaura directamente sobre la infraestructura comprometida:

1. Se prepara un **entorno aislado** (red sin conexión con producción, credenciales nuevas, imágenes de sistema operativo verificadas).
2. Se restaura la base de datos desde el backup inmutable elegido.
3. Se **analiza**: integridad de los datos, ausencia de cuentas o objetos maliciosos (usuarios creados por el atacante, código PL/SQL o funciones alteradas, trabajos programados sospechosos), comparación con referencias.
4. Solo después se reconecta progresivamente al nuevo entorno de producción.

---

## 4. Funcionamiento interno

### 4.1 Ciclo de vida de un objeto protegido

```text
t0         Se escribe el objeto (pieza de backup, segmento de WAL) con retención hasta t0 + 35 días.
t0..t0+35  Lectura permitida. Sobrescritura: crea una nueva versión (con versionado), la original se
           conserva. Borrado: denegado (o crea un marcador de borrado sin eliminar la versión protegida).
t0+35      La retención expira. El objeto puede borrarse (por la herramienta o por el ciclo de vida).
```

### 4.2 Interacción con la retención de la herramienta

| Situación | Resultado | Acción |
|---|---|---|
| Retención de la herramienta **mayor** que la del bloqueo | La herramienta borra cuando quiere; protección solo durante el bloqueo | Aceptable si el bloqueo cubre la ventana de detección |
| Retención de la herramienta **menor** que la del bloqueo | La herramienta intenta borrar objetos protegidos: errores en la expiración; el espacio no se libera hasta el fin del bloqueo | Alinear retenciones; dimensionar el coste |
| Bloqueo con **compliance** demasiado largo | Coste elevado e imposibilidad de borrar datos (incluidos datos que deban eliminarse por normativa de privacidad) | Definir la retención con cumplimiento normativo y legal |

### 4.3 Retención y obligaciones de borrado

La inmutabilidad entra en tensión con obligaciones como el **derecho de supresión** de datos personales. Las organizaciones lo resuelven con políticas documentadas (por ejemplo, los backups se conservan un periodo limitado e inmutable, y los datos suprimidos en producción se re-suprimen tras cualquier restauración), validadas por los responsables de protección de datos.

### 4.4 Detección temprana

La inmutabilidad funciona mejor con **detección** de ataques en curso:

- Alertas ante **cambios anómalos** en el volumen de datos modificados (picos de WAL/redo, cambios masivos).
- Supervisión de **accesos** a las consolas y repositorios de backup.
- Alertas ante intentos de **desactivar** el archivado, borrar backups o cambiar retenciones.
- Comparación periódica del tamaño y la tasa de compresión de los backups (los datos cifrados por ransomware no se comprimen).

---

## 5. Conceptos técnicos importantes

### 5.1 Elegir la retención inmutable

| Factor | Consideración |
|---|---|
| **Tiempo de permanencia del atacante** antes de la detección | Puede ser de semanas; la retención debe superarlo |
| **RPO frente a ransomware** | Frecuencia de backups inmutables (y del WAL/redo inmutable) |
| **Coste** | Más retención inmutable = más almacenamiento no eliminable |
| **Normativa** | Retenciones mínimas obligatorias y máximas (protección de datos) |
| **Puntos de recuperación** | Disponer de varios puntos (diarios, semanales, mensuales) para elegir uno anterior a la infección |

### 5.2 Verificar que la inmutabilidad funciona

- Intentar **borrar** o **sobrescribir** un objeto protegido con las credenciales del backup (y con credenciales administrativas en modo de prueba) y comprobar que se deniega.
- Revisar la **configuración** del contenedor (bloqueo activado, modo, retención por defecto, versionado) y su protección frente a cambios.
- Comprobar que **todos** los componentes necesarios (backups, WAL/redo, metadatos, autobackups de control file) están en el almacenamiento protegido.
- Restaurar desde el almacenamiento inmutable en un entorno limpio (día 5).

### 5.3 Inmutabilidad de los metadatos y las claves

- Proteger también los **metadatos** del repositorio (catálogo de backups, archivos de información), o asegurarse de que pueden reconstruirse.
- Las **claves de cifrado** deben estar protegidas frente al atacante pero **disponibles** para la recuperación: KMS con políticas de borrado diferido, copias custodiadas fuera de línea.
- Un atacante que borre o rote las claves puede inutilizar backups inmutables cifrados: el sistema de claves forma parte del modelo de amenazas.

### 5.4 Snapshots y réplicas no son suficientes

| Mecanismo | Limitación frente a ransomware |
|---|---|
| Réplicas (Data Guard, streaming) | Replican el cifrado o borrado de datos realizado a través de la base de datos; si el atacante controla los servidores, puede atacarlas también |
| Snapshots de almacenamiento no protegidos | Borrables por el administrador del almacenamiento |
| Snapshots en la misma cabina | Se pierden con la cabina |
| Flashback / PITR local | Útiles frente a errores, pero dependen de la base de datos y de su almacenamiento |

---

## 6. Ejemplos ilustrativos

### 6.1 Contenedor S3 con Object Lock (configuración conceptual)

```bash
# Creación del bucket con Object Lock (debe habilitarse al crearlo) en la cuenta de backups
aws s3api create-bucket --bucket empresa-backups-pg-dr --region eu-central-1 \
    --create-bucket-configuration LocationConstraint=eu-central-1 \
    --object-lock-enabled-for-bucket

# Retención por defecto: 35 días en modo COMPLIANCE
aws s3api put-object-lock-configuration --bucket empresa-backups-pg-dr \
    --object-lock-configuration '{
      "ObjectLockEnabled": "Enabled",
      "Rule": { "DefaultRetention": { "Mode": "COMPLIANCE", "Days": 35 } }
    }'
```

**Qué representa:** todo objeto escrito en el contenedor queda protegido 35 días; nadie puede borrarlo ni acortar la retención. El versionado se habilita automáticamente con Object Lock. Debe ejecutarse por el equipo que administra la cuenta de backups, no por el de producción.

### 6.2 Política de mínimo privilegio para el agente de backup (concepto)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EscrituraYLecturaDeBackups",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::empresa-backups-pg-dr", "arn:aws:s3:::empresa-backups-pg-dr/*"]
    },
    {
      "Sid": "DenegarCambiosDeProteccion",
      "Effect": "Deny",
      "Action": ["s3:PutObjectRetention", "s3:BypassGovernanceRetention",
                 "s3:PutBucketObjectLockConfiguration", "s3:DeleteBucket",
                 "s3:PutBucketPolicy", "s3:PutLifecycleConfiguration"],
      "Resource": ["arn:aws:s3:::empresa-backups-pg-dr", "arn:aws:s3:::empresa-backups-pg-dr/*"]
    }
  ]
}
```

**Qué representa:** las credenciales que usan los servidores de base de datos pueden escribir y leer backups, pero no modificar la protección. Si la herramienta debe poder borrar objetos expirados (por ejemplo, `expire` de pgBackRest), se concede `DeleteObject`, sabiendo que el bloqueo impedirá borrar los protegidos. Los nombres de acciones son de AWS; otros proveedores tienen equivalentes.

### 6.3 Alinear la retención de pgBackRest con el bloqueo

```ini
# Backups completos semanales, retención de 6 completos (≈ 6 semanas) en el repositorio inmutable,
# con bloqueo de 35 días: los backups más antiguos que la herramienta expira ya no están bloqueados.
repo2-retention-full-type=count
repo2-retention-full=6
repo2-retention-archive-type=full
```

**Qué representa:** la herramienta expira backups de más de ~6 semanas, cuando el bloqueo de 35 días ya ha vencido, evitando errores de borrado. El WAL se conserva acorde a los backups completos retenidos. Comprobar el comportamiento concreto y las opciones de la versión de pgBackRest.

### 6.4 Retención inmutable en OCI para backups RMAN (concepto)

```text
1. En Object Storage (cuenta/compartimento de backups), crear el bucket para RMAN.
2. Añadir una regla de retención (retention rule) con duración, por ejemplo, 30 días,
   y bloquearla (tras el periodo de gracia, no puede modificarse ni eliminarse).
3. Configurar el Cloud Backup Module (opc*.ora) con ese bucket.
4. En RMAN, ajustar RETENTION POLICY y la frecuencia de DELETE OBSOLETE para no intentar
   borrar piezas aún protegidas (o aceptar los errores hasta su expiración).
```

**Qué representa:** el equivalente conceptual para backups de Oracle en almacenamiento de objetos de OCI. Los pasos y opciones exactos dependen del servicio y de la versión del módulo.

### 6.5 Prueba de inmutabilidad

```bash
# Con las credenciales del agente de backup
aws s3api delete-object --bucket empresa-backups-pg-dr \
    --key pg-erp/archive/pg-erp/17-1/0000000700000003/000000070000000300000042-a1b2c3.zst \
    --version-id 3HL4kqtJlcpXroDTDmJ.rmSpXd3dIbrHY
```

```text
An error occurred (AccessDenied) when calling the DeleteObject operation: Access Denied because object protected by object lock.
```

**Qué representa:** evidencia de que un segmento de WAL protegido no puede borrarse. Esta comprobación forma parte de las pruebas periódicas (día 5) y de las auditorías.

### 6.6 Detección: tasa de compresión anómala de backups

```sql
-- Oracle: comparar la tasa de compresión de los backups recientes
SELECT TRUNC(start_time) AS dia, input_type,
       ROUND(input_bytes / 1024 / 1024 / 1024)  AS entrada_gb,
       ROUND(output_bytes / 1024 / 1024 / 1024) AS salida_gb,
       ROUND(compression_ratio, 2)              AS ratio
FROM   v$rman_backup_job_details
WHERE  start_time > SYSDATE - 14
ORDER  BY start_time;
```

**Interpretación:** si la tasa de compresión cae bruscamente (de 4:1 a 1,1:1) sin cambios en la carga, puede indicar que los datos están siendo cifrados (los datos cifrados no se comprimen). En PostgreSQL, la información equivalente está en la salida de `pgbackrest info` (tamaños de base de datos y de backup).

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Destino inmutable | Almacenamiento de objetos con bloqueo vía pgBackRest/Barman/WAL-G; repositorios endurecidos | Almacenamiento de objetos con retención bloqueada vía Cloud Backup Module/SBT; cintas WORM; ZDLRA |
| Coordinación de retención | Retención de la herramienta frente a bloqueo del almacenamiento | `RETENTION POLICY`/`DELETE OBSOLETE` frente a bloqueo |
| Logs para PITR inmutables | WAL archivado en el repositorio protegido | Archived logs respaldados en el destino protegido |
| Claves | Clave del repositorio (KMS/custodia) | Keystore TDE, contraseñas RMAN (custodia) |
| Protección integrada adicional | — | ZDLRA (protección de backups y redo en tiempo real) |

---

## 8. Enfoque profesional DBA

- **Incluir al menos una copia inmutable** (y, para los sistemas críticos, una fuera de línea o en bóveda aislada) en la estrategia de backups.
- **Diseñar con separación de funciones** y mínimos privilegios junto con los equipos de seguridad y almacenamiento.
- **Elegir modo y retención** (governance/compliance, días) según el modelo de amenazas, la normativa y el coste.
- **Alinear** la retención de pgBackRest/Barman/WAL-G o RMAN con la retención inmutable.
- **Proteger** también WAL/redo, metadatos, autobackups y **claves**.
- **Detectar** ataques en curso (anomalías en backups, cambios masivos, accesos a repositorios).
- **Restaurar en un entorno limpio** y verificar el contenido antes de reconectar.
- **Probar** la inmutabilidad (intentos de borrado) y la restauración desde copias inmutables periódicamente.

---

## 9. Consideraciones técnicas

- **La inmutabilidad protege la copia, no su contenido**: hacen falta puntos anteriores a la infección y verificación.
- **Governance** puede anularse con permisos especiales; **compliance** no puede anularse ni por error.
- **El bloqueo de objetos** suele tener que habilitarse al crear el contenedor.
- **Retenciones desalineadas** generan errores de expiración o costes inesperados.
- **Las claves de cifrado** forman parte del modelo de amenazas.
- **Los repositorios locales "endurecidos"** pueden ser anulados por quien obtenga `root`.
- **El coste** de la retención inmutable debe presupuestarse.
- **La terminología y las capacidades** varían entre proveedores y versiones.

---

## 10. Resumen conceptual

- Un backup **inmutable** (WORM) no puede modificarse ni borrarse durante su retención; junto con el **aislamiento** (físico o lógico), protege los backups frente a ransomware, errores y acciones internas.
- Mecanismos: **bloqueo de objetos** (governance, compliance, legal hold), **cintas WORM/fuera de línea**, **snapshots protegidos**, **appliances** (ZDLRA), repositorios endurecidos.
- Principios: **separación de funciones**, **mínimo privilegio**, MFA, aprobación dual, credenciales efímeras, auditoría.
- Hay que **alinear** la retención de las herramientas (pgBackRest, Barman, WAL-G, RMAN) con la del almacenamiento y proteger **WAL/redo, metadatos y claves**.
- La recuperación tras un ataque se hace en un **entorno limpio**, eligiendo un punto anterior a la infección y verificando el contenido.
- La inmutabilidad debe **probarse** y su retención **presupuestarse** y ajustarse a la normativa.

---

## 11. Referencias y documentación

- [AWS — Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Microsoft Azure — Immutable storage for Azure Blob Storage](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)
- [Google Cloud — Bucket Lock y retención de objetos](https://cloud.google.com/storage/docs/bucket-lock)
- [Oracle Cloud Infrastructure — Object Storage Retention Rules](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingretentionrules.htm)
- [pgBackRest — Configuration Reference (repositorios S3/Azure/GCS, retención)](https://pgbackrest.org/configuration.html)
- [Oracle Database Backup and Recovery User's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Zero Data Loss Recovery Appliance](https://docs.oracle.com/en/engineered-systems/zero-data-loss-recovery-appliance/)
- [CISA — #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [NIST SP 1800-11 — Data Integrity: Recovering from Ransomware and Other Destructive Events](https://www.nccoe.nist.gov/data-integrity-recovering-ransomware-and-other-destructive-events)
