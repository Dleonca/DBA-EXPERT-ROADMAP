# Tablespaces en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** la jerarquía lógica de almacenamiento (bloque, extensión, segmento, tablespace) se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.4), y los archivos físicos en [S18D4](S18D4_ARCHIVOS_FISICOS.md). Este documento estudia el **tablespace de Oracle** como unidad de administración: sus **tipos** (permanentes, temporales, de *undo*; *smallfile* y *bigfile*); los tablespaces del sistema (`SYSTEM`, `SYSAUX`, *undo*, `TEMP`, `USERS`); la **gestión de extensiones** (local, `UNIFORM` y `AUTOALLOCATE`) y la **gestión del espacio de los segmentos** (ASSM y manual); los tablespaces con **tamaño de bloque distinto**; los **estados** (en línea, fuera de línea, solo lectura); los tablespaces **por defecto** y las **cuotas**; los **grupos de tablespaces temporales** y los temporales locales; el **cifrado** (TDE); los tablespaces en una **CDB**; y la **vigilancia del espacio** (vistas, métricas, umbrales). Los archivos de datos se estudian en [S20D2](S20D2_DATAFILES.md) y el *undo* en [S20D5](S20D5_UNDO.md). Los tablespaces de PostgreSQL, que son un concepto muy distinto, se estudiaron en [S17D1](S17D1_TABLESPACES.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En Oracle, **todo** segmento (tabla, índice, partición, LOB, *undo*, segmento temporal) reside en un **tablespace**, y todo tablespace está formado por uno o varios **archivos de datos** (o archivos temporales). El tablespace es la frontera entre la vista **lógica** (objetos del esquema) y la **física** (archivos en disco o en ASM).

El tablespace es una unidad de administración muy activa en Oracle:

- **Organización**: separar los datos de aplicaciones, los índices de las tablas, los datos históricos de los activos.
- **Espacio**: cuotas por usuario, crecimiento de los archivos, vigilancia de la ocupación.
- **Disponibilidad**: un tablespace puede ponerse **fuera de línea** o en **solo lectura** sin afectar al resto de la base.
- **Copia y recuperación**: RMAN puede copiar y recuperar tablespaces individuales; un tablespace de solo lectura se copia una vez.
- **Transporte**: los tablespaces transportables mueven datos entre bases copiando archivos.
- **Seguridad**: el cifrado TDE se aplica por tablespace.

Esto contrasta con PostgreSQL, donde un tablespace es solo un **directorio** alternativo para los archivos de las relaciones, sin gestión de espacio interna, sin estados y sin papel en la copia ([S17D1](S17D1_TABLESPACES.md)).

---

## 2. Fundamentos y conceptos

### 2.1. Tipos de tablespace

| Tipo | Contenido | Archivos | Genera *redo* |
| --- | --- | --- | --- |
| **Permanente** | Segmentos de tablas, índices, LOB, particiones | Archivos de datos | Sí (salvo operaciones `NOLOGGING`) |
| **Temporal** | Segmentos temporales: ordenaciones y *hash* que no caben en la PGA, tablas temporales globales, índices temporales | **Archivos temporales** (*tempfiles*) | No para los datos temporales |
| **De *undo*** | Segmentos de *undo* gestionados automáticamente | Archivos de datos | Sí ([S20D5](S20D5_UNDO.md)) |

| Variante | Descripción |
| --- | --- |
| **Smallfile** (tradicional) | Hasta 1 022 archivos de datos por tablespace; cada archivo hasta 4 194 303 bloques (**32 GB** con bloques de 8 KB) |
| **Bigfile** | **Un único** archivo de datos de hasta 4 294 967 295 bloques (**32 TB** con bloques de 8 KB, 128 TB con 32 KB); simplifica la gestión con ASM y OMF; un único archivo grande condiciona la copia y la restauración (RMAN puede repartir un archivo en secciones: `SECTION SIZE`) |

En 23ai, *bigfile* pasa a ser el formato por defecto de `SYSTEM`, `SYSAUX` y de los tablespaces de usuario (conviene confirmarlo en la guía de novedades de la versión usada).

### 2.2. Tablespaces del sistema

| Tablespace | Contenido | Observaciones |
| --- | --- | --- |
| **`SYSTEM`** | Diccionario de datos, código PL/SQL del sistema | Siempre en línea; no debe contener objetos de aplicación |
| **`SYSAUX`** | Componentes auxiliares: AWR, estadísticas del optimizador (historial), Scheduler, Oracle Text, Spatial, auditoría unificada (por defecto)... | Su crecimiento se analiza con `V$SYSAUX_OCCUPANTS`; AWR y la auditoría son los consumidores habituales |
| **Undo** (`UNDOTBS1`) | Segmentos de *undo* | Uno por instancia en RAC |
| **`TEMP`** | Segmentos temporales | Tablespace temporal por defecto |
| **`USERS`** | Tablespace permanente por defecto creado por DBCA | Habitualmente se crean tablespaces propios por aplicación |

### 2.3. Gestión de extensiones

| Modo | Funcionamiento |
| --- | --- |
| **Gestión local** (*locally managed*, por defecto y estándar) | El espacio libre y ocupado se registra en **mapas de bits** dentro de los propios archivos de datos; sin acceso al diccionario para asignar extensiones |
| Gestión por diccionario (*dictionary managed*) | Histórica: tablas `UET$`/`FET$` del diccionario; obsoleta y no permitida si `SYSTEM` es de gestión local |

| Asignación de extensiones | Funcionamiento | Uso |
| --- | --- | --- |
| **`AUTOALLOCATE`** (por defecto) | Oracle elige el tamaño: 64 KB las primeras, después 1 MB, 8 MB, 64 MB según crece el segmento | General: buen equilibrio para segmentos de tamaños muy distintos |
| **`UNIFORM SIZE n`** | Todas las extensiones del mismo tamaño (1 MB por defecto) | Tablespaces con segmentos de tamaño homogéneo; tablespaces temporales (siempre uniformes) |

### 2.4. Gestión del espacio de los segmentos

| Modo | Funcionamiento |
| --- | --- |
| **ASSM** (`SEGMENT SPACE MANAGEMENT AUTO`, por defecto) | Mapas de bits en el propio segmento indican el grado de ocupación de cada bloque (0–25 %, 25–50 %...); reduce la contención en las inserciones concurrentes; `PCTUSED`, `FREELISTS` no se usan |
| Manual (`MANUAL`) | Listas de bloques libres (*freelists*) y `PCTUSED`; histórico, solo para casos muy específicos |

La **marca de agua alta** (HWM) de un segmento separa los bloques que alguna vez se formatearon de los nunca usados; los recorridos completos leen hasta la HWM. Con ASSM existen una HWM baja y una alta. Los borrados no la bajan: se necesita `ALTER TABLE ... SHRINK SPACE`, `MOVE` o una reorganización (Semana 20, Día 6).

### 2.5. Tamaño de bloque

| Aspecto | Detalle |
| --- | --- |
| Tamaño estándar | `DB_BLOCK_SIZE` (fijado al crear la base, normalmente 8 KB; no se puede cambiar después) |
| Tablespaces con otro tamaño | `CREATE TABLESPACE ... BLOCKSIZE 16K`; exige una caché específica (`DB_16K_CACHE_SIZE`) |
| Uso legítimo | Transportar tablespaces desde bases con otro tamaño de bloque |
| Uso desaconsejado | Como "ajuste de rendimiento" generalizado: complica la gestión de la memoria (cachés separadas, no gestionadas automáticamente igual) |

### 2.6. Estados de un tablespace

| Estado | Efecto | Observaciones |
| --- | --- | --- |
| **`ONLINE`** (lectura y escritura) | Normal | — |
| **`OFFLINE NORMAL`** | Checkpoint de sus archivos y cierre; datos no accesibles | No necesita recuperación al volver |
| `OFFLINE TEMPORARY` | Checkpoint de los archivos disponibles | Puede necesitar recuperación de los archivos que fallaron |
| `OFFLINE IMMEDIATE` | Sin checkpoint | Necesita recuperación de medios al volver; exige `ARCHIVELOG` |
| **`READ ONLY`** | Solo lectura: los archivos no se modifican ni se actualizan sus cabeceras en los checkpoints | Se copia una vez; puede residir en almacenamiento más barato o de solo lectura |
| `READ WRITE` | Vuelta a lectura y escritura | — |

`SYSTEM`, el tablespace de *undo* activo y el temporal por defecto no pueden ponerse fuera de línea.

### 2.7. Tablespaces por defecto y cuotas

| Concepto | Detalle |
| --- | --- |
| Tablespace permanente por defecto de la base | `ALTER DATABASE DEFAULT TABLESPACE users` |
| Tablespace temporal por defecto | `ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp` (o un grupo) |
| Por usuario | `CREATE/ALTER USER ... DEFAULT TABLESPACE ... TEMPORARY TABLESPACE ...` (Semana 21) |
| **Cuotas** | `ALTER USER app QUOTA 50G ON app_data` / `QUOTA UNLIMITED`; sin cuota, un usuario no puede crear segmentos en un tablespace (salvo el privilegio `UNLIMITED TABLESPACE`, que conviene no conceder) |
| Vista | `DBA_TS_QUOTAS` |

### 2.8. Tablespaces temporales

| Mecanismo | Descripción |
| --- | --- |
| **Grupos de tablespaces temporales** | Varios tablespaces temporales agrupados (`TABLESPACE GROUP temp_grp`); una sesión puede usar varios para operaciones paralelas; se asigna el grupo como tablespace temporal |
| **Tablespaces temporales locales** (12.2+, RAC) | `CREATE LOCAL TEMPORARY TABLESPACE`: archivos temporales en el almacenamiento local de cada nodo |
| Reducción | `ALTER TABLESPACE temp SHRINK SPACE [KEEP n]` o `ALTER TABLESPACE temp SHRINK TEMPFILE ...` |
| Consumo | `V$TEMPSEG_USAGE` (por sesión), `V$TEMP_SPACE_HEADER`, `DBA_TEMP_FREE_SPACE` |

### 2.9. Cifrado de tablespaces (TDE)

| Aspecto | Detalle |
| --- | --- |
| Creación | `CREATE TABLESPACE ... ENCRYPTION USING 'AES256' ENCRYPT` |
| Conversión | En línea (12.2+) con `ALTER TABLESPACE ... ENCRYPTION ONLINE ENCRYPT`, o fuera de línea |
| Claves | Almacén de claves (*keystore*/*wallet*) ([S18D4](S18D4_ARCHIVOS_FISICOS.md), sección 2.7) |
| Efecto | Los bloques se cifran en disco (y en las copias y el *redo*); en la *buffer cache* están descifrados |
| Licencia | Forma parte de Oracle Advanced Security (opción con licencia en las ediciones *on-premises*); confirmar con el contrato |

### 2.10. Tablespaces en una CDB

| Contenedor | Tablespaces |
| --- | --- |
| `CDB$ROOT` | `SYSTEM`, `SYSAUX`, *undo*, `TEMP`, `USERS` propios |
| Cada **PDB** | `SYSTEM`, `SYSAUX`, `TEMP` propios; *undo* propio en **modo de *undo* local** (por defecto desde 12.2); tablespaces de aplicación |
| Nombres | Los nombres de tablespace son únicos **dentro** de cada contenedor: dos PDB pueden tener un tablespace `APP_DATA` |
| Vistas | `DBA_TABLESPACES` en el contenedor actual; `CDB_TABLESPACES` desde la raíz |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de tablespaces y espacio

| Vista | Contenido |
| --- | --- |
| `DBA_TABLESPACES` | Atributos: tipo, estado, gestión de extensiones y segmentos, `BIGFILE`, `BLOCK_SIZE`, `ENCRYPTED`, `LOGGING`, `FORCE_LOGGING`, `RETENTION` |
| `V$TABLESPACE` | Tablespaces conocidos por el archivo de control |
| `DBA_DATA_FILES`, `DBA_TEMP_FILES` | Archivos de cada tablespace, tamaño, `AUTOEXTENSIBLE`, `MAXBYTES` |
| `DBA_FREE_SPACE` | Extensiones libres (lenta en tablespaces muy fragmentados) |
| **`DBA_TABLESPACE_USAGE_METRICS`** | Ocupación en bloques respecto al **tamaño máximo** (incluido el crecimiento automático) |
| `DBA_SEGMENTS`, `DBA_EXTENTS` | Segmentos y extensiones por tablespace |
| `V$SYSAUX_OCCUPANTS` | Consumidores de `SYSAUX` |
| `DBA_HIST_TBSPC_SPACE_USAGE` | Historial de ocupación (AWR, con licencia) |
| `DBA_THRESHOLDS`, `DBA_OUTSTANDING_ALERTS` | Umbrales y alertas de espacio |

### 3.2. Alertas de espacio del servidor

El proceso **MMON** comprueba periódicamente la ocupación de los tablespaces de gestión local y genera **alertas del servidor** cuando se superan los umbrales configurados (por defecto, **85 %** advertencia y **97 %** crítico), visibles en `DBA_OUTSTANDING_ALERTS`, en el registro de alertas y en Enterprise Manager. Los umbrales se ajustan con `DBMS_SERVER_ALERT.SET_THRESHOLD`, globalmente o por tablespace. En tablespaces con crecimiento automático, la ocupación se mide respecto al tamaño máximo.

### 3.3. Tablespaces transportables

| Paso | Descripción |
| --- | --- |
| 1 | Comprobar que el conjunto es autocontenido (`DBMS_TTS.TRANSPORT_SET_CHECK`) |
| 2 | Poner los tablespaces en `READ ONLY` |
| 3 | Exportar los metadatos con Data Pump (`TRANSPORT_TABLESPACES`) |
| 4 | Copiar los archivos de datos (con conversión de *endianness* mediante RMAN `CONVERT` si las plataformas difieren) |
| 5 | Importar los metadatos en la base destino |

Es el mecanismo más rápido para mover grandes volúmenes entre bases (y la base de las migraciones con *Full Transportable Export/Import*).

---

## 4. Funcionamiento interno

### 4.1. Asignación de espacio a un segmento

1. Un `INSERT` necesita un bloque con espacio en un segmento.
2. Con ASSM, se consultan los **bloques de mapa de bits** del segmento para encontrar un bloque con espacio suficiente por encima del umbral; varias sesiones concurrentes se reparten bloques distintos.
3. Si no hay bloques libres por debajo de la HWM, se **avanza la HWM** formateando bloques nuevos de las extensiones ya asignadas.
4. Si el segmento no tiene más extensiones libres, se **asigna una extensión** nueva: el tablespace (gestión local) busca espacio libre en los mapas de bits de sus archivos.
5. Si no hay espacio en ningún archivo y alguno es **autoextensible**, se amplía el archivo (hasta `MAXSIZE`).
6. Si no es posible: **`ORA-01653: unable to extend table ... in tablespace ...`** (`ORA-01654` para índices, `ORA-01652` para segmentos temporales, `ORA-01688`/`ORA-01691` para particiones y LOB), registrado también en el registro de alertas ([S19D5](S19D5_ALERT_LOG.md)).

Con **Resumable Space Allocation** (`RESUMABLE_TIMEOUT`), la sentencia se **suspende** en lugar de fallar, el DBA recibe una alerta y puede añadir espacio; la sentencia continúa sin perder el trabajo hecho.

### 4.2. Creación diferida de segmentos

Desde 11gR2, `DEFERRED_SEGMENT_CREATION = TRUE` (por defecto) hace que una tabla vacía **no tenga segmento** hasta la primera fila. Esto reduce el espacio de esquemas con muchas tablas vacías, pero un usuario sin cuota puede crear la tabla y recibir el error de cuota (`ORA-01950`) en el primer `INSERT`.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de tablespaces

| Criterio | Práctica habitual |
| --- | --- |
| Por aplicación o esquema | Un tablespace (o varios) por aplicación: cuotas, transporte, copia y restauración independientes |
| Datos e índices | Separarlos es una práctica organizativa (no de rendimiento con almacenamiento moderno) |
| Datos históricos | Tablespaces por periodo (con particionado), pasados a `READ ONLY` y comprimidos |
| LOB grandes | Tablespace propio |
| Tamaño de bloque | El estándar, salvo transporte |
| *Bigfile* frente a *smallfile* | *Bigfile* con ASM/OMF y archivos grandes; *smallfile* cuando conviene repartir en varios sistemas de archivos |
| Nombres | Coherentes y descriptivos (`APP_DATA`, `APP_IDX`, `APP_LOB`, `APP_HIST_2025`) |

### 5.2. Tablespaces de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Naturaleza | Contenedor lógico con archivos propios y gestión interna del espacio | Directorio del sistema de archivos |
| Obligatorio | Todo segmento reside en uno | Opcional (`pg_default`) |
| Gestión del espacio | Extensiones, mapas de bits, cuotas, alertas | La del sistema de archivos |
| Estados | En línea, fuera de línea, solo lectura | No |
| Copia y recuperación individual | Sí (RMAN) | No (el clúster es la unidad) |
| Transporte entre bases | Tablespaces transportables | No |
| Cifrado | TDE por tablespace | No integrado (cifrado del sistema de archivos) |

---

## 6. Ejemplos ilustrativos

### 6.1. Ocupación de los tablespaces

```sql
SELECT m.tablespace_name,
       ROUND(m.used_space * t.block_size / 1024 / 1024 / 1024, 1)      AS usado_gb,
       ROUND(m.tablespace_size * t.block_size / 1024 / 1024 / 1024, 1) AS maximo_gb,
       ROUND(m.used_percent, 1)                                         AS pct_sobre_maximo
FROM   dba_tablespace_usage_metrics m
JOIN   dba_tablespaces t ON t.tablespace_name = m.tablespace_name
ORDER  BY m.used_percent DESC;
```

```text
TABLESPACE_NAME   USADO_GB  MAXIMO_GB  PCT_SOBRE_MAXIMO
---------------- --------- ---------- -----------------
APP_DATA             812.4     1024.0              79.3
SYSAUX                38.2       64.0              59.7
APP_IDX              201.7      512.0              39.4
```

### 6.2. Crear tablespaces de aplicación

```sql
-- Con OMF (DB_CREATE_FILE_DEST configurado): Oracle nombra y ubica el archivo
CREATE BIGFILE TABLESPACE app_data
  DATAFILE SIZE 100G AUTOEXTEND ON NEXT 10G MAXSIZE 2T
  EXTENT MANAGEMENT LOCAL AUTOALLOCATE
  SEGMENT SPACE MANAGEMENT AUTO;

-- Smallfile con rutas explícitas y extensiones uniformes
CREATE TABLESPACE app_idx
  DATAFILE '/u02/oradata/ERP/app_idx01.dbf' SIZE 30G AUTOEXTEND ON NEXT 1G MAXSIZE 32767M,
           '/u02/oradata/ERP/app_idx02.dbf' SIZE 30G AUTOEXTEND ON NEXT 1G MAXSIZE 32767M
  EXTENT MANAGEMENT LOCAL UNIFORM SIZE 8M;

ALTER USER app QUOTA UNLIMITED ON app_data QUOTA UNLIMITED ON app_idx;
```

### 6.3. Atributos de los tablespaces

```sql
SELECT tablespace_name, contents, status, bigfile, block_size,
       extent_management, allocation_type, segment_space_management,
       logging, force_logging, encrypted
FROM   dba_tablespaces;
```

### 6.4. Tablespace histórico en solo lectura

```sql
ALTER TABLESPACE app_hist_2024 READ ONLY;
-- RMAN: con BACKUP OPTIMIZATION ON, no vuelve a copiarlo si ya hay copias suficientes
SELECT tablespace_name, status FROM dba_tablespaces WHERE tablespace_name LIKE 'APP_HIST%';
```

### 6.5. Consumo del tablespace temporal

```sql
SELECT s.sid, s.username, s.sql_id, u.tablespace, u.segtype,
       ROUND(u.blocks * t.block_size / 1024 / 1024) AS mb
FROM   v$tempseg_usage u
JOIN   v$session s        ON s.saddr = u.session_addr
JOIN   dba_tablespaces t  ON t.tablespace_name = u.tablespace
ORDER  BY u.blocks DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.6. Consumidores de `SYSAUX`

```sql
SELECT occupant_name, schema_name, ROUND(space_usage_kbytes / 1024 / 1024, 1) AS gb
FROM   v$sysaux_occupants ORDER BY space_usage_kbytes DESC FETCH FIRST 8 ROWS ONLY;
```

```text
OCCUPANT_NAME       SCHEMA_NAME          GB
------------------- ------------ ----------
SM/AWR              SYS                21.4
AUDSYS              AUDSYS              9.8
SM/OPTSTAT          SYS                 3.1
SM/ADVISOR          SYS                 1.2
```

### 6.7. Umbrales de alerta para un tablespace

```sql
BEGIN
  DBMS_SERVER_ALERT.SET_THRESHOLD(
    metrics_id              => DBMS_SERVER_ALERT.TABLESPACE_PCT_FULL,
    warning_operator        => DBMS_SERVER_ALERT.OPERATOR_GE, warning_value  => '80',
    critical_operator       => DBMS_SERVER_ALERT.OPERATOR_GE, critical_value => '92',
    observation_period      => 1, consecutive_occurrences => 1,
    instance_name           => NULL,
    object_type             => DBMS_SERVER_ALERT.OBJECT_TYPE_TABLESPACE,
    object_name             => 'APP_DATA');
END;
/
SELECT object_name, reason, suggested_action FROM dba_outstanding_alerts WHERE object_type = 'TABLESPACE';
```

### 6.8. Suspensión por falta de espacio (*resumable*)

```sql
ALTER SYSTEM SET resumable_timeout = 3600 SCOPE = BOTH;     -- una hora antes de fallar
SELECT user_id, session_id, status, error_msg, suspend_time FROM dba_resumable;
```

---

## 7. Enfoque profesional DBA

- **Diseñar los tablespaces** por aplicación y ciclo de vida de los datos, con gestión local, ASSM y `AUTOALLOCATE` salvo motivo.
- **Controlar el crecimiento**: `AUTOEXTEND` con `MAXSIZE` definido, vigilancia de la ocupación respecto al máximo, umbrales de alerta ajustados, previsión de capacidad con el historial.
- **Asignar cuotas** explícitas y evitar `UNLIMITED TABLESPACE`.
- **Mantener `SYSTEM` y `SYSAUX` limpios**: sin objetos de aplicación; vigilar AWR y la auditoría en `SYSAUX`.
- **Usar los estados** (`READ ONLY` para históricos, fuera de línea para mantenimientos) y los tablespaces transportables para mover datos.
- **Gestionar el espacio temporal**: tamaño adecuado, grupos cuando convenga, identificación de las sesiones que lo agotan.
- **Aplicar TDE** cuando la política de seguridad lo exija, gestionando el almacén de claves.
- **En CDB**, administrar los tablespaces de cada PDB y vigilar desde la raíz con las vistas `CDB_`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `AUTOEXTEND` sin `MAXSIZE` | Llenado del sistema de archivos o del grupo de discos | `MAXSIZE` y vigilancia del almacenamiento |
| Vigilar `DBA_FREE_SPACE` sin tener en cuenta el crecimiento automático | Falsas alarmas o falsa tranquilidad | `DBA_TABLESPACE_USAGE_METRICS` |
| Objetos de aplicación en `SYSTEM` | Contención, problemas en actualizaciones | Tablespaces propios |
| `SYSAUX` creciendo sin control | Llenado por AWR o auditoría | Retención de AWR, purga de la auditoría |
| `UNLIMITED TABLESPACE` concedido | Usuarios que llenan cualquier tablespace | Cuotas |
| Tablespaces con tamaños de bloque distintos sin motivo | Gestión de memoria más compleja | Tamaño estándar |
| *Bigfile* enorme sin `SECTION SIZE` en RMAN | Copias y restauraciones lentas (un único canal por archivo) | Copias por secciones |
| `TEMP` pequeño para cargas de informes | `ORA-01652` | Dimensionar y revisar las consultas |
| `OFFLINE IMMEDIATE` en `NOARCHIVELOG` | No permitido | Modo `ARCHIVELOG` |
| Tablespaces cifrados sin copia del almacén de claves | Datos irrecuperables | Copia segura del *wallet* |

---

## 9. Resumen conceptual

- En Oracle, todo segmento reside en un **tablespace**, formado por archivos de datos (o temporales); hay tablespaces **permanentes**, **temporales** y de ***undo***, en variante **smallfile** (muchos archivos de hasta 32 GB con bloque de 8 KB) o **bigfile** (un archivo de hasta 32 TB).
- Los tablespaces del sistema son **`SYSTEM`** (diccionario), **`SYSAUX`** (AWR, estadísticas, auditoría...), el de *undo*, **`TEMP`** y `USERS`.
- La **gestión local** con mapas de bits es el estándar; las extensiones se asignan con **`AUTOALLOCATE`** o **`UNIFORM`**; el espacio de los segmentos se gestiona con **ASSM**.
- Un tablespace puede estar **en línea**, **fuera de línea** o en **solo lectura**; tiene **cuotas** por usuario y puede ser el **por defecto** de la base.
- Los tablespaces temporales admiten **grupos** y variantes **locales** en RAC; TDE cifra tablespaces completos; en una CDB, cada PDB tiene los suyos.
- La ocupación se vigila con **`DBA_TABLESPACE_USAGE_METRICS`** y las **alertas del servidor** (85 %/97 % por defecto); la falta de espacio produce `ORA-01653`/`01654`/`01652`, que **Resumable** puede convertir en una suspensión.
- Los **tablespaces transportables** mueven datos entre bases copiando archivos.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Tablespaces](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tablespaces.html)
- [Oracle Database 19c — Concepts: Tablespaces](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — SQL Language Reference: CREATE TABLESPACE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-TABLESPACE.html) y [ALTER TABLESPACE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLESPACE.html)
- [Oracle Database 19c — Administrator's Guide: Managing Space for Schema Objects (alertas, Resumable)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html)
- [Oracle Database 19c — Administrator's Guide: Transporting Data](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/transporting-data.html)
- [Oracle Database 19c — Advanced Security Guide: Transparent Data Encryption](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_SERVER_ALERT](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SERVER_ALERT.html)
- [Oracle Database 23ai — New Features Guide (bigfile por defecto, reducción de tablespaces)](https://docs.oracle.com/en/database/oracle/oracle-database/23/nfcoa/)
