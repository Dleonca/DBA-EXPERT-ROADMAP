# Semana 76 · Día 3 — Proyecto final: Backups

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de integración (HA PostgreSQL → HA Oracle → **Backups** → Recuperación → Monitoreo → hito de Integración)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica al proyecto la Etapa IV (backups y archivado, S40–S42; inmutabilidad, S51D4; auditoría de backups, S52D1) con la política y capacidades de S74D3 §5.8.

---

## 1. Objetivo de la fase

Implantar y verificar una **política de backups** que garantice, para cada base de datos:

- el **RPO** frente a errores lógicos, corrupción, ransomware y desastres (los fallos de nodo, zona y CPD los cubre la replicación; los backups cubren lo que la replicación propaga o no alcanza);
- **copias fuera de la ubicación** y **copias inmutables** que un atacante con credenciales administrativas no pueda borrar (S51D4);
- **cifrado** de los backups (S74D5);
- **retención** conforme a los requisitos operativos y legales;
- **verificación continua**: un backup sin restauración probada no cuenta (S52D2; restauraciones en S76D4).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E3.1 | **Política de backups por sistema** | Tipos, frecuencia, retención, ubicaciones, inmutabilidad, cifrado, RPO resultante |
| E3.2 | **Repositorios** | Repositorios principal y secundario (otra región/sitio), con bloqueo de objetos |
| E3.3 | **Configuración PostgreSQL** | pgBackRest: *stanzas*, archivado continuo, programación, backups desde réplica, cifrado |
| E3.4 | **Configuración Oracle** | RMAN: estrategia por base de datos, catálogo de recuperación, backups desde la standby, cifrado, política de borrado de archivados |
| E3.5 | **Separación de credenciales** | Los administradores de bases de datos no pueden borrar las copias inmutables |
| E3.6 | **Verificaciones automáticas** | Comprobaciones diarias, validaciones semanales, alertas |
| E3.7 | **Informe de backups** | Estado, tamaños, duraciones, evidencias (S72D2) |

---

## 3. Método paso a paso

### Paso 1 — Definir la política por sistema

| Pregunta | Ejemplo de decisión |
|---|---|
| ¿Qué RPO frente a errores lógicos? | PITR con archivado continuo de WAL/redo (RPO de segundos a minutos) |
| ¿Qué retención operativa? | 35 días para PITR |
| ¿Retención legal o de negocio? | Copias mensuales de TAR durante 5 años; del ERP, cierres anuales 10 años |
| ¿Dónde? | Repositorio local a la región/CPD + copia en otra región/sitio |
| ¿Inmutabilidad? | Bloqueo de objetos (modo cumplimiento) durante al menos el periodo necesario para detectar un ataque |
| ¿Cifrado? | Siempre; claves fuera del repositorio |

### Paso 2 — Construir los repositorios

- **Nube**: almacenamiento de objetos con versionado y **bloqueo de objetos**, cifrado con claves del cliente, acceso solo por *endpoint* privado, en una **cuenta separada** de la de producción para el repositorio inmutable.
- **CPD**: almacenamiento de backups en CPD2 (copia rápida) y copia inmutable en Barcelona (dispositivo o almacenamiento con retención bloqueada).

### Paso 3 — Configurar PostgreSQL (pgBackRest)

- Una *stanza* por clúster, con dos repositorios: `repo1` (región del clúster) y `repo2` (UE-2, usado también por el DR, S76D1).
- Archivado de WAL asíncrono y paralelo; backups ejecutados **desde una réplica** para no cargar el primario.
- Programación: completo semanal, diferencial diario; WAL continuo.
- Cifrado del repositorio con clave del gestor de secretos.

### Paso 4 — Configurar Oracle (RMAN)

- **Catálogo de recuperación** en una base de datos independiente.
- Backups de TAR y ERP **desde la standby de CPD2** (descarga del primario), con *Block Change Tracking* en la standby.
- Archivados copiados con frecuencia a Barcelona para el RPO regional del ERP.
- Política de borrado de archivados coherente con Data Guard (no borrar lo no aplicado en las standbys ni lo no respaldado).
- Cifrado de los backups (TAR ya cifrado con TDE; RMAN cifra los backups del resto).

### Paso 5 — Separar credenciales

- Las credenciales que **escriben** en el repositorio no pueden **borrar** antes de que caduque el bloqueo; la gestión del repositorio inmutable pertenece a otro equipo (seguridad o almacenamiento).
- La retención de la herramienta de backup debe ser **compatible** con el bloqueo: si el bloqueo dura más que la retención de la herramienta, la eliminación fallará hasta que expire (configurar el bloqueo igual o menor que la retención y vigilar los errores de expiración).

### Paso 6 — Verificar y alertar

Comprobaciones diarias (último backup correcto, archivado al día), validaciones semanales (lectura de los backups), restauraciones periódicas (S76D4), alertas y evidencias.

---

## 4. Plantillas

### 4.1 Ficha de política de backups

```text
Base de datos:        [nombre]
Herramienta:          [pgBackRest / RMAN]
Backups:              completo [frecuencia] · incremental/diferencial [frecuencia] · log continuo [sí/no, frecuencia]
Origen del backup:    [primario / réplica / standby]
Repositorios:         repo1 [ubicación] · repo2 [ubicación] · inmutable [ubicación, bloqueo N días]
Retención:            operativa [días] · legal [plazo, copias]
Cifrado:              [algoritmo, gestión de la clave]
RPO lógico:           [minutos]
Tiempo de restauración estimado: [h] (S74D3) · medido [h] (S76D4)
Verificaciones:       diaria [..] · semanal [..] · restauración [periodicidad]
```

---

## 5. Política de backups de Grupo Veltara (E3.1)

| Sistema | Backups | Origen | Repositorios | Retención | RPO lógico |
|---|---|---|---|---|---|
| Bases de datos PostgreSQL UE | Completo semanal, diferencial diario, WAL continuo (asíncrono) | Réplica | `repo1` UE-1 + `repo2` UE-2 (cuenta separada, bloqueo 14 días) | 35 días (4 completos + diferenciales + WAL) | < 1 min |
| Bases de datos PostgreSQL LATAM | Ídem | Réplica | `repo1` MX-1 + `repo2` (UE-2 si C-01 lo autoriza; si no, otra zona de MX-1 con cuenta separada) | 35 días | < 1 min |
| Catálogo | Ídem | Réplica | `repo1` UE-1 + `repo2` UE-2 | 35 días | < 1 min (reconstruible) |
| TAR | RMAN nivel 0 semanal + nivel 1 diario; archivados cada 15 min | Standby CPD2 | CPD2 + copia inmutable en Barcelona (bloqueo 30 días) | 35 días operativa; copia mensual 5 años | ≤ 15 min (lógico; el regional lo cubre Barcelona por Data Guard) |
| ERP | RMAN nivel 0 semanal + nivel 1 diario; archivados con `ARCHIVE_LAG_TARGET = 300` y copia a Barcelona cada 5 min | Standby CPD2 | CPD2 + inmutable en Barcelona (bloqueo 30 días) | 35 días; cierre anual 10 años | ≤ 5 min (también regional, S74D1) |
| DWH | RMAN nivel 0 mensual + nivel 1 diario (incremental acumulativo semanal) | Primario (ventana diurna) | CPD2 + inmutable en Barcelona (bloqueo 14 días) | 35 días | 24 h (reconstruible desde las fuentes) |

---

## 6. Ejemplo resuelto

### 6.1 pgBackRest para `pg-catalogo-eu` (fragmento de `/etc/pgbackrest/pgbackrest.conf`)

```ini
[global]
repo1-type=s3
repo1-s3-endpoint=s3-privado.ue-1.nube.internal
repo1-s3-bucket=veltara-pgbackrest-ue1
repo1-s3-region=ue-1
repo1-path=/pgbackrest
repo1-retention-full=4
repo1-cipher-type=aes-256-cbc
repo1-bundle=y
repo1-block=y

repo2-type=s3
repo2-s3-endpoint=s3-privado.ue-2.nube.internal
repo2-s3-bucket=veltara-pgbackrest-ue2-inmutable
repo2-s3-region=ue-2
repo2-path=/pgbackrest
repo2-retention-full=4
repo2-cipher-type=aes-256-cbc
repo2-bundle=y
repo2-block=y

process-max=4
compress-type=zst
compress-level=3
archive-async=y
spool-path=/pgwal/pgbackrest-spool
backup-standby=y
start-fast=y
log-level-file=detail

[catalogo-eu]
pg1-path=/pgdata/18/data
pg1-host=pg-catalogo-eu-a
pg2-path=/pgdata/18/data
pg2-host=pg-catalogo-eu-b
pg3-path=/pgdata/18/data
pg3-host=pg-catalogo-eu-c
```

```ini
# Parámetros de PostgreSQL (configuración dinámica de Patroni)
archive_mode = on
archive_command = 'pgbackrest --stanza=catalogo-eu archive-push %p'
archive_timeout = 60
```

**Qué representa:** dos repositorios en regiones distintas, cifrados (las claves `repo1-cipher-pass` y `repo2-cipher-pass` y las credenciales de acceso se inyectan desde el gestor de secretos, no figuran en el archivo), compresión zstd, backups en bloques incrementales (`repo-block`, versiones recientes de pgBackRest), archivado asíncrono con *spool* en el volumen de WAL y backups tomados desde una réplica (`backup-standby`). `archive_timeout = 60` acota el RPO lógico en bases de datos con poca actividad. Las credenciales del repositorio `repo2` no tienen permiso para eliminar objetos bloqueados.

### 6.2 Programación y verificación (PostgreSQL)

```bash
# Inicialización (una vez) y comprobación del archivado hacia ambos repositorios
pgbackrest --stanza=catalogo-eu stanza-create
pgbackrest --stanza=catalogo-eu check

# Programación (temporizadores systemd o el orquestador corporativo), en el nodo de backups del clúster:
#   domingo 01:00   pgbackrest --stanza=catalogo-eu --type=full --repo=1 backup
#   lunes–sábado    pgbackrest --stanza=catalogo-eu --type=diff --repo=1 backup
#   diario 03:00    pgbackrest --stanza=catalogo-eu --repo=2 --type=diff backup   (completo semanal también en repo2)
#   sábado 05:00    pgbackrest --stanza=catalogo-eu --repo=1 verify

pgbackrest --stanza=catalogo-eu info --output=json | jq '.[0].backup[-1] | {label, type, "fin": .timestamp.stop, "tam": .info.repository.delta}'
```

**Qué representa:** la creación de la *stanza*, la comprobación de que el WAL llega a los repositorios, la programación de completos y diferenciales en ambos repositorios y la verificación semanal de los backups (`verify` comprueba sumas de control de archivos y WAL); la salida JSON alimenta la monitorización (S76D5). Con Patroni, los backups deben ejecutarse en un nodo con acceso a la configuración y a todos los nodos del clúster; pgBackRest localiza el primario y la réplica a partir de `pg1`–`pg3`.

### 6.3 Repositorio inmutable (almacenamiento de objetos)

```text
 Cuenta de backups (separada de producción), bucket veltara-pgbackrest-ue2-inmutable:
  - Versionado: activado
  - Bloqueo de objetos: modo cumplimiento, retención por defecto 14 días (≤ retención de pgBackRest: 4 completos semanales ≈ 28–35 días)
  - Cifrado: clave del cliente en el KMS de la cuenta de backups
  - Acceso: solo desde endpoints privados de las subredes de datos; rol de escritura sin permiso de eliminación de versiones;
    administración del bucket por el equipo de seguridad (no por los DBA)
  - Alertas: intentos de eliminación denegados → SIEM
```

**Qué representa:** la defensa frente al ransomware (S51D4, S74D5): aunque un atacante obtenga las credenciales de los DBA o de pgBackRest, no puede borrar ni sobrescribir las copias de los últimos 14 días. El periodo de bloqueo se elige igual o menor que la retención de la herramienta para que la expiración normal no falle.

### 6.4 RMAN para TAR desde la standby de CPD2

```text
-- Configuración persistente (conectado al catálogo de recuperación)
RMAN> CONNECT TARGET sys@tar_cpd2  CATALOG rman_cat@catrman
RMAN> CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 35 DAYS;
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP ON;
RMAN> CONFIGURE DEVICE TYPE DISK PARALLELISM 8 BACKUP TYPE TO COMPRESSED BACKUPSET;
RMAN> CONFIGURE COMPRESSION ALGORITHM 'BASIC';                 -- sin Advanced Compression (S74D1 RS-02)
RMAN> CONFIGURE ARCHIVELOG DELETION POLICY TO APPLIED ON ALL STANDBY BACKED UP 1 TIMES TO DISK;
RMAN> CONFIGURE DB_UNIQUE_NAME tar_cpd1 CONNECT IDENTIFIER 'tar_cpd1';
RMAN> CONFIGURE DB_UNIQUE_NAME tar_bcn  CONNECT IDENTIFIER 'tar_bcn';

-- Nivel 0 semanal (domingo) y nivel 1 diario, en la standby de CPD2
RMAN> RUN {
        BACKUP INCREMENTAL LEVEL 0 SECTION SIZE 64G DATABASE TAG 'TAR_L0';
        BACKUP ARCHIVELOG ALL NOT BACKED UP 1 TIMES TAG 'TAR_ARC';
      }
RMAN> BACKUP INCREMENTAL LEVEL 1 DATABASE TAG 'TAR_L1';        -- lunes a sábado

-- Archivados cada 15 minutos y copia a Barcelona (repositorio inmutable)
RMAN> BACKUP ARCHIVELOG ALL NOT BACKED UP 1 TIMES TAG 'TAR_ARC';
```

**Qué representa:** los backups de TAR se toman en la standby síncrona de CPD2 (sin carga para el primario), registrados en el catálogo de recuperación (que conoce las tres bases de datos de la configuración, de modo que los backups de una sirven para restaurar cualquiera); la política de borrado evita eliminar archivados no aplicados en las standbys. Los datos de TAR están cifrados con TDE, por lo que los backups contienen bloques cifrados (S75D2); la copia a Barcelona se realiza con el mecanismo del almacenamiento inmutable (replicación o copia programada). Se usa el algoritmo de compresión `BASIC` porque los algoritmos `LOW`, `MEDIUM` y `HIGH` requieren la opción Advanced Compression, que Veltara no tiene.

### 6.5 Verificaciones automáticas (E3.6)

| Comprobación | PostgreSQL | Oracle | Frecuencia | Alerta |
|---|---|---|---|---|
| Último backup correcto | `pgbackrest info` (última copia < 26 h) | `V$RMAN_BACKUP_JOB_DETAILS` / catálogo (estado `COMPLETED`) | Diaria | SEV3 si falla; SEV2 si > 48 h |
| Archivado al día | `pg_stat_archiver` (`failed_count`, último archivado < 5 min) + `pgbackrest check` | Antigüedad del último archivado respaldado y copiado a Barcelona | Continua | SEV2 si > 15 min |
| Validación de lectura | `pgbackrest verify` | `RESTORE DATABASE VALIDATE; RESTORE ARCHIVELOG ... VALIDATE` | Semanal | SEV3 |
| Espacio del repositorio | Métricas del almacenamiento | FRA/almacenamiento de backups | Diaria | Días hasta agotamiento < 30 (S71D3) |
| Inmutabilidad | Configuración del bloqueo sin cambios; intentos de borrado denegados | Ídem en Barcelona | Diaria / continua | SIEM |
| Restauración real | S76D4 | S76D4 | Mensual / trimestral | — |

### 6.6 Informe de backups (resumen de la primera semana)

```text
 Bases de datos con política aplicada: 5 clústeres PostgreSQL de la oleada 2 + 3 Oracle (100 %)
 Backups correctos en 7 días: 100 % (1 fallo de diferencial en tpv-latam por espacio de spool → corregido; DV-06)
 Duración media: completo catálogo 11 min · diferencial pedidos (n/a, oleada 3) · TAR L0 2 h 40 min (desde CPD2) · DWH L1 1 h 50 min
 Archivado: retraso máximo observado 2 min 10 s (ERP a Barcelona: 4 min 30 s, objetivo ≤ 5 min ✔ con poco margen)
 Validaciones semanales: sin errores
 Repositorios inmutables: bloqueo activo; 3 intentos de borrado denegados (pruebas de seguridad planificadas) registrados en el SIEM
```

**Qué representa:** la evidencia de que la política funciona y se supervisa (S52D1); el margen ajustado del archivado del ERP hacia Barcelona queda como riesgo a vigilar en las pruebas de S77.

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Cobertura | Todas las bases de datos con política aplicada |
| RPO lógico cumplido | Archivado continuo dentro de los objetivos |
| Fuera de la ubicación e inmutable | Copia en otra región/sitio con bloqueo, credenciales separadas |
| Cifrado | Repositorios y backups cifrados; claves fuera del repositorio |
| Sin carga en el primario | Backups desde réplica o standby donde es posible |
| Coherencia con Data Guard | Política de borrado de archivados correcta |
| Verificación | Comprobaciones y validaciones automáticas con alertas y evidencias |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Considerar la réplica o el DR como backup | Los errores lógicos y el ransomware se replican |
| Repositorios accesibles con las credenciales de producción | El ransomware destruye también los backups |
| Bloqueo de objetos más largo que la retención de la herramienta sin preverlo | Errores de expiración y crecimiento del repositorio |
| Borrar archivados no aplicados en las standbys | Huecos en Data Guard |
| Claves de cifrado guardadas con los backups | Cifrado inútil |
| Claves de cifrado perdidas | Backups irrecuperables |
| No vigilar el archivado | RPO real muy superior al previsto |
| Usar compresión avanzada de RMAN sin licencia | Incumplimiento de licencias |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S76D1 HA PostgreSQL | `repo2` como fuente del standby cluster |
| S76D4 Recuperación | Restauraciones y PITR con estos backups |
| S76D5 Monitoreo | Métricas y alertas de backups |
| S77D2–D3 | Pruebas de restauración bajo escenarios de fallo; auditoría de backups |

---

## 10. Referencias

- Backups y archivado: S40–S42 (pg_dump, backups físicos, archivado de WAL, RMAN) · Backups externos e inmutabilidad: S51D3–S51D4 · Auditoría de backups: S52D1
- [pgBackRest — User Guide](https://pgbackrest.org/user-guide.html) · [pgBackRest — Configuration Reference](https://pgbackrest.org/configuration.html)
- [Oracle Database Backup and Recovery User's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Data Guard — Using RMAN to Back Up and Restore Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
