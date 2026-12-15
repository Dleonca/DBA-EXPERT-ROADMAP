# Semana 61 · Día 3 — Cloud, migraciones y seguridad empresarial: Backups en AWS

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Backups y recuperación de RDS y Aurora: backups automáticos, PITR, instantáneas, copias entre regiones y cuentas, AWS Backup e inmutabilidad
> **Tecnologías:** Amazon RDS (PostgreSQL, Oracle), Amazon Aurora PostgreSQL, AWS Backup (Vault Lock), AWS KMS, Amazon S3. Límites, precios y funciones deben verificarse en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

En RDS y Aurora, los **backups** son una función del servicio: AWS realiza **copias automáticas** del almacenamiento y conserva el **log de transacciones** para permitir la **recuperación a un instante** (PITR), y el cliente puede crear **instantáneas manuales**, **copiarlas** a otras regiones o cuentas, centralizarlas con **AWS Backup** y protegerlas contra borrado con **bloqueos de inmutabilidad**. Toda restauración crea una **instancia o clúster nuevo**.

### 1.2 Propósito

- Proteger frente a **errores lógicos** (borrados, actualizaciones erróneas), **corrupción**, **fallos del servicio**, **desastres regionales** y **ataques** (ransomware, cuentas comprometidas).
- Cumplir los **RPO/RTO** (S51D1) y los requisitos de **retención** normativos.
- Disponer de **evidencias** de backup y de pruebas de restauración (S52).

### 1.3 Importancia y contexto

En las Etapas IV y V se construyeron backups con pgBackRest, Barman, RMAN y operadores. En RDS/Aurora **no** se usan esas herramientas físicas: el servicio proporciona el mecanismo, pero **las decisiones** (retención, copias externas, aislamiento, inmutabilidad, pruebas) siguen siendo del DBA. Un error frecuente es pensar que "AWS hace los backups" basta: los backups automáticos se **eliminan con la instancia** (salvo que se conserven), están en **la misma cuenta y región** por defecto, y una cuenta comprometida puede borrarlos.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de backup

| Tipo | Funcionamiento | Retención | Uso |
|---|---|---|---|
| **Backups automáticos** | Instantánea diaria del almacenamiento (en la ventana de backup; la primera completa, luego incrementales) + **logs de transacciones** subidos a S3 cada pocos minutos | 1–35 días (RDS admite 0 = desactivado; Aurora mínimo 1) | **PITR** dentro del periodo de retención |
| **Instantáneas manuales** (*DB snapshots* / *cluster snapshots*) | Instantánea del almacenamiento a petición | Hasta que se eliminan | Antes de cambios, retención larga, copias entre regiones/cuentas |
| **Backup continuo de Aurora** | Backup continuo e incremental en el almacenamiento, sin ventana | 1–35 días | PITR |
| **AWS Backup** | Planes centralizados (programación, retención, copias entre regiones/cuentas, bóvedas con bloqueo) que gestionan instantáneas y backups continuos | Configurable (incluidos años) | Gobierno centralizado, cumplimiento, inmutabilidad |
| **Exportación de instantáneas a S3** | Datos exportados en formato Parquet | Según S3 | Análisis, archivo |
| **Backups lógicos** (`pg_dump`, Data Pump) | Herramientas del motor | Según destino | Portabilidad, migraciones, copias independientes del proveedor, restauraciones parciales |

### 2.2 PITR en RDS/Aurora

- **Último instante restaurable** (*LatestRestorableTime*): normalmente unos minutos antes del momento actual (por la frecuencia de subida de los logs).
- La restauración aplica la última instantánea anterior al instante y reproduce los logs hasta él.
- Siempre crea una **instancia/clúster nuevo** (con un endpoint nuevo): la aplicación debe redirigirse o los datos deben copiarse al original.
- No restaura la configuración de red ni todos los ajustes automáticamente: hay que indicar subred, grupos de seguridad, parameter group, etc.

### 2.3 Instantáneas: propiedades

| Propiedad | Detalle |
|---|---|
| Consistencia | Consistentes tras caída del almacenamiento; en Single-AZ la creación puede provocar una breve suspensión de E/S (en Multi-AZ se toma del standby) |
| Incrementales | Solo se almacenan los bloques cambiados respecto a la anterior (el coste depende de los cambios) |
| Cifrado | Heredan el cifrado de la instancia; se pueden **copiar cambiando la clave KMS**; una instancia no cifrada se cifra restaurando una copia cifrada de su instantánea |
| Compartición | Se pueden compartir con otras cuentas (las cifradas requieren una **clave KMS gestionada por el cliente** compartida; no se pueden compartir las cifradas con la clave gestionada por AWS) |
| Copia entre regiones | Manual o automática (replicación de backups automáticos entre regiones en RDS; copias en planes de AWS Backup) |

### 2.4 Eliminación de instancias y backups

| Al eliminar una instancia | Comportamiento |
|---|---|
| **Protección contra borrado** (*deletion protection*) | Impide eliminarla hasta desactivarla |
| **Instantánea final** | Opción (recomendada) al eliminar |
| **Backups automáticos** | Se eliminan con la instancia **salvo** que se elija conservarlos (*retain automated backups*), en cuyo caso se mantienen hasta el fin de su retención |
| **Instantáneas manuales y de AWS Backup** | Se conservan |

---

## 3. Arquitectura

### 3.1 Estrategia de backup en AWS por capas

```text
 Capa 1 — Recuperación operativa (misma región, misma cuenta)
   Backups automáticos con PITR (14–35 días)                  → errores lógicos recientes, RTO bajo
 Capa 2 — Retención y antes de cambios
   Instantáneas manuales / AWS Backup (diarias, semanales, mensuales)   → retención larga, cumplimiento
 Capa 3 — Región distinta (DR regional)
   Copias de instantáneas o replicación de backups automáticos a otra región   → desastre regional
   (+ réplicas entre regiones / Global Database, día 4, para RTO bajo)
 Capa 4 — Aislamiento y inmutabilidad
   Copias en una CUENTA de backup separada, bóveda de AWS Backup con Vault Lock (WORM),
   claves KMS propias de esa cuenta                             → cuenta comprometida, ransomware, borrados
 Capa 5 — Independencia del servicio
   Backups lógicos periódicos (pg_dump / Data Pump) en S3 con Object Lock   → portabilidad, salida del proveedor
```

Es la regla **3-2-1-1-0** (S51D3–D4) aplicada a la nube: varias copias, en distintos medios/regiones, una aislada e inmutable, y verificadas.

### 3.2 AWS Backup

| Elemento | Descripción |
|---|---|
| **Plan de backup** | Reglas: frecuencia, ventana, retención, transición a almacenamiento frío (según recurso), copias a otras regiones/cuentas |
| **Asignación de recursos** | Por etiquetas (`backup=tier0`) o por identificador |
| **Bóveda** (*backup vault*) | Contenedor de puntos de recuperación con su propia clave KMS y política de acceso |
| **Vault Lock** | Inmutabilidad: modo **gobernanza** (modificable por usuarios con permisos) o **cumplimiento** (*compliance*: nadie, ni la cuenta raíz, puede borrar ni acortar la retención una vez pasado el periodo de gracia) |
| **Backups continuos** (RDS/Aurora) | PITR gestionado por AWS Backup |
| **Backup Audit Manager** | Informes de cumplimiento de los controles de backup |
| **Restore testing** | Pruebas de restauración programadas y validación automática |
| **Logically air-gapped vault** | Bóveda aislada lógicamente, compartible entre cuentas (según disponibilidad) |

### 3.3 Organización multicuenta

```text
 AWS Organizations
 ├── Cuenta de producción  (RDS/Aurora + backups automáticos + AWS Backup local)
 │        │ copia de puntos de recuperación
 │        ▼
 ├── Cuenta de backup       (bóveda con Vault Lock en modo cumplimiento, clave KMS propia,
 │                           acceso muy restringido, región secundaria)
 └── Cuenta de seguridad    (auditoría: CloudTrail, alertas de borrados)
```

Separar las copias en otra cuenta evita que un atacante o un error con privilegios en producción pueda eliminar a la vez la base de datos y todos sus backups.

---

## 4. Funcionamiento interno

### 4.1 Restauración PITR

1. Elegir el instante (`--restore-time`) o el último restaurable.
2. AWS crea una instancia nueva desde la instantánea anterior más cercana y aplica los logs de transacciones.
3. La duración depende del tamaño de la base de datos, del volumen de cambios que reaplicar y, en RDS, de la **carga diferida** del almacenamiento: los bloques se descargan desde S3 a medida que se leen (*lazy loading*), por lo que la nueva instancia puede rendir menos hasta que se "calienta" (inicialización recomendable leyendo los datos).
4. En Aurora, la restauración crea un clúster sobre un volumen nuevo y es generalmente más rápida; el **fast cloning** (día 2) es aún más rápido cuando el objetivo es el estado actual.

### 4.2 Medir el RTA

El RTO real incluye: decisión, restauración, calentamiento, ajustes de configuración (parámetros, seguridad), verificación de datos y redirección de la aplicación (cambio de endpoint, DNS propio, secretos). Solo se conoce **midiéndolo** en pruebas (S52D2); para bases de datos grandes puede ser de horas.

### 4.3 Coste del almacenamiento de backups

- El almacenamiento de backups automáticos e instantáneas de la región es gratuito hasta un tamaño equivalente al almacenamiento aprovisionado (RDS) o del clúster en ciertos casos; por encima se factura.
- Las instantáneas manuales y las copias entre regiones se facturan, y la transferencia entre regiones también.
- Retenciones largas sin política de expiración acumulan coste: AWS Backup con reglas de ciclo de vida lo controla.

### 4.4 Backups lógicos en RDS/Aurora

- `pg_dump` / `pg_dumpall` (sin roles con contraseñas en RDS, por las restricciones de superusuario: `--no-role-passwords`) desde una instancia EC2 o un contenedor en la misma VPC, preferiblemente contra una **réplica** o un **clon** para no cargar el primario.
- Oracle: **Data Pump** (`DBMS_DATAPUMP`) a `DATA_PUMP_DIR` y transferencia a S3 con la integración S3 (option group).
- Ventajas: portabilidad (otra versión, otro proveedor, on-premise), restauraciones parciales (una tabla), independencia de las instantáneas del servicio.

---

## 5. Conceptos técnicos importantes

### 5.1 Riesgos específicos

| Riesgo | Mitigación |
|---|---|
| Eliminar la instancia elimina los backups automáticos | Protección contra borrado, instantánea final, conservar backups automáticos, AWS Backup |
| Cuenta comprometida (borrado de instancias e instantáneas) | Cuenta de backup separada, Vault Lock (cumplimiento), alertas de CloudTrail ante borrados |
| Clave KMS eliminada o desactivada | Todos los backups cifrados con ella quedan **irrecuperables**: proteger las claves (periodo de espera de eliminación, permisos, claves en la cuenta de backup) |
| Desastre regional | Copias en otra región (instantáneas, replicación de backups automáticos, réplicas/Global Database) |
| Retención de PITR insuficiente para descubrir un error | Ampliar retención; instantáneas periódicas largas; backups lógicos |
| Backups no probados | Pruebas de restauración periódicas (AWS Backup restore testing, scripts propios) |
| Dependencia del proveedor | Backups lógicos portables |

### 5.2 Pruebas de restauración en AWS

Automatizables (S52D2):

1. Restaurar (PITR o instantánea) a una instancia nueva en una subred aislada.
2. Ejecutar validaciones (conexión, recuentos, consultas de negocio, `amcheck` en PostgreSQL).
3. Registrar el resultado y el tiempo (RTA) en el repositorio DBA.
4. Eliminar la instancia de prueba.

AWS Backup ofrece **restore testing** con planes y validación mediante funciones (Lambda); también se puede orquestar con Step Functions o con los scripts y pipelines del equipo.

### 5.3 Oracle en RDS: backups

- Backups automáticos e instantáneas como en PostgreSQL (con PITR).
- Sin acceso RMAN directo: algunas tareas RMAN están disponibles mediante `rdsadmin.rdsadmin_rman_util` (por ejemplo, validar o hacer backups a directorios para su transferencia a S3).
- Data Pump para copias lógicas.
- En RDS Custom for Oracle o EC2, RMAN completo (S42–S43) hacia S3 (Oracle Secure Backup Cloud Module, o a disco y luego a S3).

### 5.4 Indicadores para el informe de backups

| Indicador | Fuente |
|---|---|
| Último instante restaurable (desfase con el actual) | `LatestRestorableTime` (API) |
| Retención configurada frente a la política | `BackupRetentionPeriod` |
| Instantáneas recientes en la región secundaria y en la cuenta de backup | AWS Backup / API |
| Estado de los trabajos de AWS Backup | AWS Backup (eventos, Audit Manager) |
| Última prueba de restauración y su RTA | Repositorio DBA |

Se integran en el informe de backups (S54D4) y en las alertas (S60D4).

---

## 6. Ejemplos ilustrativos

### 6.1 Restauración PITR de una instancia RDS

```bash
aws rds describe-db-instances --db-instance-identifier pg-erp-prod \
  --query 'DBInstances[0].[LatestRestorableTime,BackupRetentionPeriod]'

aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier pg-erp-prod \
  --target-db-instance-identifier pg-erp-pitr-20261215-1041 \
  --restore-time 2026-12-15T09:41:00Z \
  --db-instance-class db.r7g.2xlarge \
  --db-subnet-group-name datos-privadas \
  --vpc-security-group-ids sg-0aislada0000restaur \
  --db-parameter-group-name pg17-erp \
  --no-multi-az --no-publicly-accessible \
  --tags Key=proposito,Value=pitr Key=incidente,Value=INC-2026-0912

aws rds wait db-instance-available --db-instance-identifier pg-erp-pitr-20261215-1041
```

**Qué representa:** recuperación a un instante (por ejemplo, un minuto antes de un borrado accidental) en una instancia nueva, en un grupo de seguridad aislado, para validar y extraer los datos antes de decidir si se reincorporan al original o se cambia la aplicación de destino (S41D2). La hora se expresa en UTC.

### 6.2 Instantánea manual antes de un cambio y copia a otra región

```bash
aws rds create-db-snapshot --db-instance-identifier pg-erp-prod \
  --db-snapshot-identifier pg-erp-pre-chg-2026-0455 \
  --tags Key=cambio,Value=CHG-2026-0455

aws rds wait db-snapshot-available --db-snapshot-identifier pg-erp-pre-chg-2026-0455

aws rds copy-db-snapshot --region eu-central-1 --source-region eu-west-1 \
  --source-db-snapshot-identifier arn:aws:rds:eu-west-1:123456789012:snapshot:pg-erp-pre-chg-2026-0455 \
  --target-db-snapshot-identifier pg-erp-pre-chg-2026-0455 \
  --kms-key-id arn:aws:kms:eu-central-1:123456789012:alias/rds-dr \
  --copy-tags
```

**Qué representa:** una instantánea antes de un cambio importante (punto de vuelta atrás) y su copia a la región de DR, recifrada con una clave KMS de esa región.

### 6.3 Replicación de backups automáticos entre regiones

```bash
aws rds start-db-instance-automated-backups-replication --region eu-central-1 \
  --source-db-instance-arn arn:aws:rds:eu-west-1:123456789012:db:pg-erp-prod \
  --backup-retention-period 7 \
  --kms-key-id arn:aws:kms:eu-central-1:123456789012:alias/rds-dr
```

**Qué representa:** los backups automáticos (instantáneas y logs de transacciones) se replican a otra región, lo que permite **PITR en la región de DR** (con el retraso de la replicación). Disponible para determinados motores y versiones de RDS.

### 6.4 Plan de AWS Backup con copia a una cuenta aislada

```json
{
  "BackupPlanName": "bd-tier0",
  "Rules": [
    {
      "RuleName": "diario-35d",
      "TargetBackupVaultName": "boveda-prod",
      "ScheduleExpression": "cron(0 2 * * ? *)",
      "StartWindowMinutes": 60,
      "Lifecycle": { "DeleteAfterDays": 35 },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:eu-central-1:999999999999:backup-vault:boveda-aislada",
          "Lifecycle": { "DeleteAfterDays": 365 }
        }
      ]
    },
    {
      "RuleName": "continuo-pitr",
      "TargetBackupVaultName": "boveda-prod",
      "EnableContinuousBackup": true,
      "Lifecycle": { "DeleteAfterDays": 35 }
    }
  ]
}
```

```bash
aws backup put-backup-vault-lock-configuration --region eu-central-1 \
  --backup-vault-name boveda-aislada \
  --min-retention-days 30 --max-retention-days 3650 \
  --changeable-for-days 3                      # tras 3 días, el bloqueo (modo cumplimiento) es irrevocable
```

**Qué representa:** un plan que, para los recursos etiquetados como tier 0, hace backups diarios con retención de 35 días y PITR continuo, y copia los puntos de recuperación a una bóveda en **otra cuenta y región** con **Vault Lock** (inmutable tras el periodo de gracia, S51D4). La estructura exacta del plan y la disponibilidad de las opciones deben verificarse para cada tipo de recurso.

### 6.5 Prueba de restauración automatizada (esquema)

```bash
#!/usr/bin/env bash
# prueba_restauracion_rds.sh — restaura la última instantánea automática en una subred aislada,
# valida y registra el RTA (S52D2). Simplificado.
set -Eeuo pipefail
ORIGEN=pg-erp-prod
DESTINO="prueba-rest-$(date +%Y%m%d%H%M)"
INICIO=$(date +%s)

aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier "$ORIGEN" \
  --target-db-instance-identifier "$DESTINO" --use-latest-restorable-time \
  --db-instance-class db.r7g.large --db-subnet-group-name datos-aisladas \
  --vpc-security-group-ids sg-0aislada0000restaur --no-multi-az --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier "$DESTINO"

HOST=$(aws rds describe-db-instances --db-instance-identifier "$DESTINO" \
  --query 'DBInstances[0].Endpoint.Address' --output text)
FILAS=$(psql "host=$HOST dbname=erp user=validador sslmode=verify-full sslrootcert=/etc/ssl/rds/global-bundle.pem" \
  -XAtc "SELECT count(*) FROM facturas WHERE fecha >= current_date - 1")

RTA_MIN=$(( ($(date +%s) - INICIO) / 60 ))
psql "service=repo_dba" -c "INSERT INTO dr.pruebas_restauracion (sistema, tipo, fecha, rta_min, resultado, detalle)
                            VALUES ('$ORIGEN', 'PITR', now(), $RTA_MIN, 'OK', 'facturas último día: $FILAS')"

aws rds delete-db-instance --db-instance-identifier "$DESTINO" --skip-final-snapshot --delete-automated-backups
```

**Qué representa:** una prueba de restauración periódica que mide el tiempo real, valida datos de negocio y deja evidencia en el repositorio DBA, eliminando después la instancia de prueba. En un script de producción se añadirían manejo de errores con `trap` para eliminar la instancia aunque falle la validación (S53D3), credenciales desde Secrets Manager y parámetros en variables con validación (la inserción mostrada es simplificada).

---

## 7. Backups de PostgreSQL y Oracle en AWS

| Aspecto | RDS/Aurora PostgreSQL | RDS for Oracle |
|---|---|---|
| PITR | Backups automáticos / backup continuo | Backups automáticos |
| Herramientas físicas propias | No (sin acceso a WAL) | RMAN limitado vía `rdsadmin_rman_util` |
| Backups lógicos | `pg_dump` desde EC2/contenedor | Data Pump + integración S3 |
| Clonado rápido | Aurora fast cloning | No (restaurar instantánea) |
| Entre regiones | Copias de instantáneas, replicación de backups automáticos, Global Database | Copias de instantáneas, replicación de backups automáticos, réplicas entre regiones |
| Autogestionado (EC2) | pgBackRest/Barman a S3 (S40–S41) | RMAN a S3 (S42–S43) |

---

## 8. Enfoque profesional DBA

- **No delegar la estrategia**: AWS proporciona mecanismos; el DBA define retención, copias, aislamiento, inmutabilidad y pruebas.
- **Activar** protección contra borrado, instantánea final y conservación de backups automáticos.
- **Copias en otra región y en otra cuenta**, con **Vault Lock** en modo cumplimiento para los sistemas críticos.
- **Proteger las claves KMS** de las que dependen los backups.
- **Complementar con backups lógicos** para portabilidad y restauraciones parciales.
- **Probar restauraciones** periódicamente y medir el RTA real (incluido el calentamiento).
- **Informar** de los indicadores de backup y alertar sobre desviaciones.

---

## 9. Consideraciones técnicas

- **Toda restauración crea una instancia nueva** con un endpoint nuevo.
- **Los backups automáticos** desaparecen con la instancia si no se conservan.
- **Las instantáneas cifradas** con la clave gestionada por AWS no se pueden compartir entre cuentas.
- **Una clave KMS eliminada** hace irrecuperables los backups cifrados con ella.
- **Las instancias restauradas** en RDS pueden rendir menos hasta cargar sus bloques.
- **La retención máxima de PITR** es de 35 días: para más, instantáneas o AWS Backup.
- **El Vault Lock en modo cumplimiento** es irreversible tras el periodo de gracia.

---

## 10. Resumen conceptual

- RDS/Aurora ofrecen **backups automáticos** (instantánea diaria + logs cada pocos minutos; Aurora continuo) con **PITR** de 1 a 35 días, **instantáneas manuales**, copias entre **regiones** y **cuentas**, y **exportación a S3**.
- **Restaurar** = crear una instancia/clúster **nuevo**; el RTA incluye restauración, calentamiento, configuración, validación y redirección.
- **AWS Backup**: planes, bóvedas, copias entre cuentas/regiones, **Vault Lock** (inmutabilidad), backups continuos, pruebas de restauración.
- Estrategia por capas: PITR local, retención larga, otra región, **otra cuenta inmutable**, **backups lógicos** portables.
- Riesgos clave: borrado de instancias, cuentas comprometidas, **claves KMS**, desastres regionales, backups no probados.

---

## 11. Referencias y documentación

- [Amazon RDS — Backing up and restoring](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html)
- [Amazon RDS — Restoring a DB instance to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
- [Amazon RDS — Replicating automated backups to another AWS Region](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html)
- [Amazon Aurora — Backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/BackupRestoreAurora.html)
- [AWS Backup — Developer Guide](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [AWS Backup — Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS Backup — Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)
- [Amazon RDS for Oracle — Common DBA tasks (RMAN, Data Pump, S3 integration)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.Oracle.CommonDBATasks.html)
