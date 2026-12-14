# Semana 51 · Día 3 — Alta disponibilidad empresarial y recuperación: Backups externos

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Backups externos (fuera del sitio)
> **Motores:** PostgreSQL (16/17/18) con pgBackRest/Barman/WAL-G, y Oracle Database (19c/23ai) con RMAN. Las herramientas externas deben contrastarse con su documentación.

---

## 1. Introducción

### 1.1 Definición

Un **backup externo** (*offsite backup*) es una copia de seguridad almacenada en una **ubicación física y administrativa distinta** de la del sistema protegido: otro centro de datos, otra región de la nube, otro proveedor, cintas custodiadas fuera de las instalaciones, o un repositorio aislado. Su objetivo es que **el mismo evento** que destruye o compromete los datos de producción (y sus réplicas) **no** afecte a las copias.

### 1.2 Propósito

- Sobrevivir a la **pérdida completa del sitio** (incendio, inundación, desastre regional).
- Sobrevivir a la **pérdida del proveedor** o de la cuenta (cierre, error administrativo, compromiso de la cuenta).
- Sobrevivir a **ataques** que alcanzan a todo lo accesible desde la red de producción (ransomware).
- Cumplir **requisitos normativos** de conservación y separación de copias.
- Disponer de una **fuente de restauración** independiente de las réplicas (que replican errores y corrupción).

### 1.3 Importancia y contexto

Las réplicas remotas (S50D5, S47) protegen frente a la pérdida de un sitio, pero **no** frente a errores lógicos, corrupción replicada ni atacantes con acceso administrativo. Los backups externos son la última línea de defensa. Este tema trata su diseño (ubicaciones, herramientas, cifrado, retención, coste) y su relación con el RTO; el día 4 añade la **inmutabilidad**, que los protege de su borrado o alteración.

---

## 2. Fundamentos y conceptos

### 2.1 Regla 3-2-1 y sus extensiones

| Regla | Significado |
|---|---|
| **3** | Al menos tres copias de los datos (producción + dos backups) |
| **2** | En al menos dos soportes o tecnologías distintas |
| **1** | Al menos una copia **fuera del sitio** |
| **+1** (3-2-1-1) | Al menos una copia **inmutable** o **fuera de línea** (*air-gapped*) |
| **+0** (3-2-1-1-0) | **Cero errores** en la verificación de las copias (restauraciones probadas) |

### 2.2 Tipos de ubicación externa

| Ubicación | Ventajas | Inconvenientes |
|---|---|---|
| **Otro centro de datos propio** | Control total | Coste de infraestructura; requiere separación administrativa |
| **Almacenamiento de objetos en otra región** (S3, Azure Blob, GCS, OCI Object Storage, compatibles S3) | Escalable, duradero, con replicación y bloqueo de objetos | Dependencia del proveedor; coste de salida de datos; latencia/throughput de restauración |
| **Otro proveedor de nube** | Protege frente a la pérdida del proveedor o de la cuenta | Complejidad, coste de transferencia |
| **Cinta** (bibliotecas, custodia externa) | Fuera de línea por naturaleza, coste bajo por TB, larga retención | Lenta en restauración; logística |
| **Appliances de backup** (por ejemplo, Oracle Zero Data Loss Recovery Appliance, appliances de terceros) | Integración, deduplicación, protección | Coste |
| **Repositorio aislado / bóveda** (*cyber vault*) | Separación de red y de credenciales | Diseño y operación específicos |

### 2.3 Separación administrativa

Una copia "externa" que pueden borrar las **mismas credenciales** que administran producción no protege frente a un atacante con esas credenciales ni frente a un error administrativo. Principios:

- **Cuentas/proyectos/tenants distintos** para el repositorio de backups.
- Credenciales del proceso de backup con **permisos mínimos** (escribir y leer; no borrar, o borrar solo mediante políticas de retención controladas).
- Administración del repositorio por un **equipo distinto** o con **aprobación dual**.
- **Inmutabilidad** (día 4).

### 2.4 Qué debe incluir el backup externo

| Componente | PostgreSQL | Oracle |
|---|---|---|
| Backups base / completos e incrementales | pgBackRest/Barman/WAL-G | Backup sets RMAN |
| Logs para recuperación y PITR | **WAL archivado** | **Archived redo logs** |
| Metadatos para restaurar | Manifiestos, `backup.info`/`archive.info` del repositorio | **Autobackup de control file y spfile**; catálogo de recuperación (y su propio backup) |
| Claves y secretos | Clave de cifrado del repositorio (custodiada aparte) | **Keystore TDE**, contraseñas de cifrado de RMAN (custodiados aparte) |
| Configuración | `postgresql.conf`, `pg_hba.conf`, configuración de Patroni y herramientas | spfile (en el autobackup), password file, `tnsnames.ora`/`sqlnet.ora`, configuración del Broker |
| Documentación | Runbooks, inventario | Runbooks, DBID, inventario |

Un backup sin el WAL/redo necesario, sin las claves para descifrarlo o sin la información para identificarlo es, en la práctica, inútil.

---

## 3. Arquitectura y componentes

### 3.1 PostgreSQL

| Herramienta | Soporte de repositorios externos |
|---|---|
| **pgBackRest** | Varios repositorios simultáneos (`repo1`, `repo2`...), tipos `posix`, `s3`, `azure`, `gcs`, `sftp`, `cifs`; cifrado del repositorio (`repoN-cipher-type`); archivado asíncrono y paralelo; retención por repositorio; verificación (`verify`); restauración desde cualquier repositorio (`--repo`) |
| **Barman** | Servidor de backups central; con **barman-cloud** (`barman-cloud-backup`, `barman-cloud-wal-archive`) envía backups y WAL a almacenamiento de objetos |
| **WAL-G** | Backups y WAL a almacenamiento de objetos con compresión y cifrado; habitual en entornos cloud/Kubernetes |
| `pg_basebackup` + `archive_command` propio | Posible, pero hay que implementar cifrado, retención, verificación y transferencia: no recomendado para producción empresarial |

### 3.2 Oracle

| Mecanismo | Descripción |
|---|---|
| **RMAN a SBT** con una **Media Management Library** | Envío a software de backup corporativo, bibliotecas de cintas, appliances |
| **Oracle Database Cloud Backup Module** (para OCI u otros destinos compatibles) | Biblioteca SBT que escribe en almacenamiento de objetos; los backups a Oracle Cloud requieren cifrado RMAN |
| **`BACKUP RECOVERY AREA TO DEVICE TYPE SBT`** / **`BACKUP BACKUPSET`** | Copiar a SBT los backups ya existentes en la FRA (estrategia disco → cinta/nube) |
| **Duplexing** (`COPIES 2`) | Escribir dos copias simultáneas en destinos distintos |
| **Zero Data Loss Recovery Appliance** (ZDLRA) | Recibe incrementales y redo en tiempo real; puede replicar a otro appliance y a cinta/nube |
| **Catálogo de recuperación** | Debe protegerse también fuera del sitio (es una base de datos más) |

Cifrado de backups RMAN: transparente (keystore), por contraseña o dual; el cifrado de backups a disco requiere **Advanced Security Option**, mientras que los backups a Oracle Cloud tienen condiciones específicas (consultar el *Licensing Information User Manual*).

### 3.3 Flujo típico

```text
             Producción (sitio A)
   ┌──────────────────────────────────────┐
   │ PostgreSQL / Oracle                  │
   │   backups + WAL/redo                 │
   └───────────┬───────────────┬──────────┘
               │               │
     Repositorio local     Repositorio externo (otra región / proveedor / cuenta)
     (restauración rápida, (DR, ransomware, retención larga;
      retención corta)      cifrado; inmutable — día 4)
                                   │
                           Copia fuera de línea (cinta / bóveda) — opcional
```

El repositorio **local** reduce el RTO de las restauraciones habituales; el **externo** protege frente a desastres y ataques.

---

## 4. Funcionamiento interno

### 4.1 Transferencia y "siembra" inicial

- El primer backup completo hacia un repositorio remoto puede tardar mucho (ancho de banda limitado). Opciones: **siembra** con soportes físicos (servicios de transferencia de datos de los proveedores), compresión, incrementales posteriores.
- El **archivado de WAL/redo** continuo hacia el repositorio remoto determina el **RPO** frente a la pérdida del sitio cuando no hay réplica remota (o si la réplica también se pierde).
- Con **archivado asíncrono** (pgBackRest `archive-async`) o colas locales, los retrasos de red no bloquean el archivado en producción, pero el WAL pendiente de enviar es una ventana de pérdida potencial.

### 4.2 Restauración desde el repositorio externo

| Factor | Efecto en el RTO |
|---|---|
| **Throughput** desde el repositorio (red, almacenamiento de objetos, paralelismo de la herramienta) | Dominante en bases de datos grandes |
| **Clase de almacenamiento** (estándar, poco frecuente, archivo profundo) | Las clases de archivo pueden requerir **horas** para que los objetos estén disponibles para lectura |
| Descifrado y descompresión | CPU en el destino |
| Volumen de WAL/redo a aplicar | Depende de la antigüedad del backup base |
| Disponibilidad de la infraestructura de destino | Debe existir (o poder crearse) en el sitio de recuperación |

Por eso el RTO desde el repositorio externo debe **medirse** (día 5), no suponerse.

### 4.3 Retención

| Concepto | Consideración |
|---|---|
| Retención operativa | Lo necesario para PITR en la ventana acordada (por ejemplo, 14–35 días) |
| Retención larga | Copias mensuales/anuales por requisitos legales (con `KEEP` en RMAN o repositorios con retención propia) |
| Coherencia backup–WAL | Conservar todo el WAL/redo desde el backup más antiguo retenido |
| Retención por repositorio | Puede ser distinta: corta en local, larga en externo |
| Políticas de ciclo de vida del almacenamiento de objetos | Transición a clases más baratas y expiración; deben alinearse con la retención de la herramienta para no borrar objetos que la herramienta aún necesita |

### 4.4 Verificación

- **Integridad**: verificación de checksums de los archivos del repositorio (`pgbackrest verify`, `RESTORE ... VALIDATE`, `VALIDATE BACKUPSET`).
- **Completitud**: continuidad del WAL/redo.
- **Restauración real** desde el repositorio externo, en un entorno aislado (S41D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Cifrado y gestión de claves

| Práctica | Motivo |
|---|---|
| **Cifrar** los backups externos | Los datos salen del perímetro; protección frente a accesos no autorizados al repositorio |
| **Custodiar las claves aparte** del repositorio | Si la clave está junto al backup, el cifrado no protege; si se pierde la clave, el backup es inútil |
| Claves en un **gestor de secretos/KMS** replicado y accesible en el DR | Disponibilidad durante el desastre |
| **Rotación** de claves con planificación | Los backups antiguos necesitan las claves antiguas |
| En Oracle, **respaldar el keystore TDE** | Sin él, ni los datafiles cifrados ni los backups cifrados de forma transparente se pueden usar |

### 5.2 Coste

| Componente | Consideración |
|---|---|
| Almacenamiento | Por GB y clase; compresión y deduplicación reducen el volumen |
| Transferencia | Entrada normalmente gratuita; **salida** (restauraciones, copias entre regiones) facturada |
| Operaciones (peticiones) | Muchos objetos pequeños (segmentos de WAL de 16 MB) generan muchas peticiones |
| Recuperación desde clases de archivo | Coste y tiempo de recuperación |

El coste de **restaurar** debe estar presupuestado: un plan que funciona técnicamente pero cuya restauración no puede pagarse en un desastre no es viable.

### 5.3 Seguridad del repositorio

- Acceso solo por **red privada** o con cifrado TLS.
- **Credenciales con mínimo privilegio** (por ejemplo, el host de producción puede escribir pero no borrar).
- **Registro de auditoría** de accesos y borrados en el repositorio.
- **Alertas** ante borrados masivos o cambios de políticas.
- **Separación de cuentas** y administración independiente.

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Backup "externo" en la misma cuenta y con las mismas credenciales | Borrado por el atacante o por error administrativo |
| Claves de cifrado solo en el servidor de producción | Backups inservibles tras perder el servidor |
| Solo backups base sin WAL/redo en el repositorio externo | RPO = antigüedad del backup |
| Políticas de ciclo de vida que borran WAL necesario | Huecos que impiden la recuperación |
| RTO no medido desde el repositorio remoto | Sorpresas de días en lugar de horas |
| Catálogo de RMAN sin backup externo | Restauraciones más complejas (control file, DBID) |
| Clase de archivo profundo para backups recientes | Restauraciones con horas de espera adicionales |

---

## 6. Ejemplos ilustrativos

### 6.1 pgBackRest con repositorio local y repositorio externo cifrado

```ini
# /etc/pgbackrest/pgbackrest.conf (ilustrativo)
[global]
process-max=8
compress-type=zst
compress-level=3
archive-async=y
spool-path=/var/spool/pgbackrest
start-fast=y

# Repositorio 1: local (restauraciones rápidas), retención corta
repo1-path=/backup/pgbackrest
repo1-retention-full=2

# Repositorio 2: almacenamiento de objetos en otra región y otra cuenta, cifrado, retención larga
repo2-type=s3
repo2-s3-bucket=empresa-backups-pg-dr
repo2-s3-region=eu-central-1
repo2-s3-endpoint=s3.eu-central-1.amazonaws.com
repo2-s3-key-type=web-id
repo2-path=/pg-erp
repo2-cipher-type=aes-256-cbc
repo2-retention-full=8
repo2-bundle=y
repo2-block=y

[pg-erp]
pg1-path=/pgdata/17/main
```

```bash
pgbackrest --stanza=pg-erp --repo=2 --type=full backup
pgbackrest --stanza=pg-erp info
pgbackrest --stanza=pg-erp --repo=2 verify
```

**Qué representa:** cada segmento de WAL se archiva en ambos repositorios; los backups se programan por repositorio. El repositorio 2 está cifrado (la contraseña del cifrado, `repo2-cipher-pass`, se proporciona por variable de entorno o archivo protegido, no aquí), usa identidad federada en lugar de claves estáticas, agrupa archivos pequeños (*bundling*) y usa incrementales por bloques (*block incremental*, versiones recientes de pgBackRest). Los nombres de los parámetros deben verificarse en la versión instalada.

### 6.2 Barman cloud

```bash
# Archivado de WAL directamente al almacenamiento de objetos (archive_command)
archive_command = 'barman-cloud-wal-archive --cloud-provider aws-s3 --gzip s3://empresa-backups-pg-dr/pg-erp pg-erp %p'

# Backup base
barman-cloud-backup --cloud-provider aws-s3 --gzip --encryption AES256 \
  s3://empresa-backups-pg-dr/pg-erp pg-erp
```

**Qué representa:** la variante "cloud" de Barman, sin servidor central, enviando WAL y backups al almacenamiento de objetos con cifrado del lado del servidor del proveedor.

### 6.3 RMAN: disco local + copia a la nube

```text
RMAN> CONFIGURE CHANNEL DEVICE TYPE 'SBT_TAPE' PARMS
      'SBT_LIBRARY=/u01/app/oracle/lib/libopc.so, SBT_PARMS=(OPC_PFILE=/u01/app/oracle/dbs/opcORCL.ora)';
RMAN> CONFIGURE ENCRYPTION FOR DATABASE ON;

-- Backup diario a la FRA (disco)
RMAN> BACKUP INCREMENTAL LEVEL 1 DATABASE PLUS ARCHIVELOG;

-- Copia de los backups de la FRA a almacenamiento de objetos (SBT)
RMAN> BACKUP DEVICE TYPE SBT RECOVERY AREA;

-- Archived logs cada hora a SBT
RMAN> BACKUP DEVICE TYPE SBT ARCHIVELOG ALL NOT BACKED UP 1 TIMES;
```

**Qué representa:** la estrategia disco (FRA, restauración rápida) + nube (protección externa) usando el módulo de backup en la nube como biblioteca SBT. El archivo de parámetros del módulo contiene el destino y la referencia a credenciales en un wallet. Requisitos de licencia y cifrado según el destino.

### 6.4 Proteger el keystore TDE y el autobackup

```sql
-- Copia de seguridad del keystore (Oracle 19c+, sintaxis de ADMINISTER KEY MANAGEMENT)
ADMINISTER KEY MANAGEMENT BACKUP KEYSTORE USING 'pre_dr_2026_12'
  FORCE KEYSTORE IDENTIFIED BY "********" TO '/secure/keystore_backups/';
```

```text
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP ON;
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE SBT TO '%F';
```

**Qué representa:** el keystore se respalda en una ubicación segura distinta de los backups (y se custodia según la política de seguridad); el autobackup de control file y spfile se envía también al destino externo, para poder iniciar la restauración solo con el DBID.

### 6.5 Medir el throughput de restauración desde el repositorio externo

```bash
# Restauración de prueba en un servidor aislado de la región DR, desde el repositorio 2
time pgbackrest --stanza=pg-erp --repo=2 --pg1-path=/restore/pg-erp \
     --process-max=16 --type=immediate --target-action=promote restore
```

```text
real    52m14.210s      (≈ 2 TB restaurados → ~660 MB/s)
```

**Qué representa:** el dato que alimenta el RTO del escenario "pérdida del sitio sin réplica" o "ransomware": sin esta medición, el RTO de restauración externa es una suposición.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Herramienta nativa | `pg_basebackup` + archivado (básico) | RMAN (completo) |
| Herramientas para repositorios externos | pgBackRest, Barman (cloud), WAL-G | RMAN + SBT (MML, Cloud Backup Module), ZDLRA |
| Varios destinos simultáneos | pgBackRest multi-repo; doble archivado | Duplexing, varios destinos de archivado, `BACKUP BACKUPSET`/`RECOVERY AREA` |
| Cifrado | En la herramienta (pgBackRest, WAL-G) o en el almacenamiento | RMAN (transparente/contraseña/dual; licencias según destino) |
| Metadatos imprescindibles | Información del repositorio, manifiestos | Autobackup de control file/spfile, catálogo, DBID |
| Claves | Clave del repositorio | Keystore TDE + contraseñas de RMAN |

---

## 8. Enfoque profesional DBA

- **Aplicar 3-2-1-1-0** a todas las bases de datos según su tier.
- **Separar administrativamente** el repositorio externo (otra cuenta, mínimos privilegios, administración independiente).
- **Incluir todo lo necesario para restaurar**: backups, WAL/redo, metadatos, configuración, claves (custodiadas aparte) y documentación.
- **Cifrar** y gestionar las claves en un sistema disponible durante el DR.
- **Alinear la retención** de la herramienta con las políticas de ciclo de vida del almacenamiento.
- **Medir el RTO** de restauración desde el repositorio externo y presupuestar su coste.
- **Verificar** periódicamente la integridad y realizar restauraciones reales.
- **Supervisar** el archivado hacia el repositorio externo (WAL/redo pendiente = RPO en riesgo).

---

## 9. Consideraciones técnicas

- **El ancho de banda** limita tanto el envío (RPO) como la restauración (RTO).
- **Las clases de almacenamiento de archivo** retrasan la recuperación.
- **La salida de datos** de la nube tiene coste.
- **Los archivos pequeños** (segmentos de WAL) generan muchas operaciones: agrupar o usar herramientas que lo optimicen.
- **Las claves perdidas** convierten los backups cifrados en inútiles.
- **Las licencias** (cifrado y compresión de RMAN, módulos de nube) deben verificarse.
- **Los nombres de parámetros** de las herramientas cambian entre versiones.

---

## 10. Resumen conceptual

- Un **backup externo** se guarda en una ubicación **física y administrativamente** distinta para sobrevivir a la pérdida del sitio, del proveedor o a ataques.
- Regla **3-2-1-1-0**: tres copias, dos soportes, una fuera del sitio, una inmutable o fuera de línea, cero errores en la verificación.
- Debe incluir **backups, WAL/redo, metadatos, configuración, claves y documentación**.
- PostgreSQL: **pgBackRest** (multirrepositorio, cifrado), **Barman cloud**, **WAL-G**. Oracle: **RMAN a SBT** (MML, Cloud Backup Module), **ZDLRA**, duplexing, autobackup y catálogo protegidos.
- **Cifrado** con claves custodiadas aparte; **separación de credenciales**; **retención** coherente con el ciclo de vida del almacenamiento.
- El **RTO** desde el repositorio externo depende del throughput y de la clase de almacenamiento: debe **medirse**.

---

## 11. Referencias y documentación

- [pgBackRest — User Guide (múltiples repositorios, S3/Azure/GCS, cifrado)](https://pgbackrest.org/user-guide.html)
- [pgBackRest — Configuration Reference](https://pgbackrest.org/configuration.html)
- [Barman — Documentación (barman-cloud)](https://docs.pgbarman.org/)
- [WAL-G — Documentación](https://github.com/wal-g/wal-g)
- [PostgreSQL — Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Oracle Database Backup and Recovery User's Guide 19c — Configuring Backup to SBT, Encryption](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database Cloud Backup Module](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/)
- [Oracle Zero Data Loss Recovery Appliance](https://docs.oracle.com/en/engineered-systems/zero-data-loss-recovery-appliance/)
- [Oracle Database Advanced Security Guide — Backing up keystores](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
