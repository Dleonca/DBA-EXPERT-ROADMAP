# SPFILE y PFILE

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los parámetros de inicialización como sistema (clasificación, modificabilidad, `ALTER SYSTEM` y sus alcances) se estudiaron en [S19D2](S19D2_PARAMETROS.md). Este documento estudia los **archivos** donde se guardan: el **PFILE** (archivo de texto) y el **SPFILE** (archivo binario del servidor); sus formatos y diferencias; el **orden de búsqueda** al arrancar la instancia; la creación de uno a partir del otro (`CREATE SPFILE FROM PFILE`, `CREATE PFILE FROM SPFILE`, `FROM MEMORY`); los **PFILE de redirección** (que apuntan a un SPFILE en otra ubicación); el SPFILE en **ASM**, en **RAC** (compartido, con entradas por instancia) y con **Oracle Restart**; su ubicación con *homes* de solo lectura; su **protección y copia** (copia automática de RMAN, exportación a texto); la **recuperación** de un SPFILE perdido o dañado; y los errores habituales. El arranque de la instancia se estudia en [S19D4](S19D4_STARTUP_SHUTDOWN.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Para arrancar, una instancia de Oracle necesita leer sus **parámetros de inicialización** de un archivo. Existen dos formatos:

| Archivo | Formato | Quién lo modifica |
| --- | --- | --- |
| **PFILE** (*parameter file*, `init<SID>.ora`) | **Texto** | El administrador, con un editor |
| **SPFILE** (*server parameter file*, `spfile<SID>.ora`) | **Binario** | El **servidor**, mediante `ALTER SYSTEM` |

El SPFILE es el mecanismo estándar desde Oracle 9i y tiene ventajas decisivas: los cambios hechos con `ALTER SYSTEM` **persisten** tras los reinicios, puede residir en almacenamiento compartido (ASM) para RAC y Data Guard, y RMAN puede copiarlo automáticamente. El PFILE sigue siendo útil en situaciones concretas: creación de bases, recuperación de un SPFILE dañado, arranques con parámetros especiales y revisión legible de la configuración.

El DBA debe saber qué archivo usa cada instancia, cómo crear uno a partir del otro, cómo proteger el SPFILE y cómo recuperar la capacidad de arrancar cuando el SPFILE se pierde o contiene un valor que impide el arranque.

---

## 2. Fundamentos y conceptos

### 2.1. PFILE

```text
# initERP.ora
*.db_name='ERP'
*.db_unique_name='ERP'
*.control_files='/u02/oradata/ERP/control01.ctl','/u03/fra/ERP/control02.ctl'
*.db_block_size=8192
*.sga_target=150G
*.pga_aggregate_target=40G
*.processes=1500
*.compatible='19.0.0'
*.enable_pluggable_database=true
*.db_recovery_file_dest='/u03/fra'
*.db_recovery_file_dest_size=500G
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
```

| Característica | Detalle |
| --- | --- |
| Sintaxis | `parametro=valor`; listas separadas por comas; cadenas entre comillas simples; `#` para comentarios; `IFILE=` para incluir otro archivo |
| Prefijo de instancia | `*.parametro` (todas las instancias) o `ERP1.parametro` (una instancia, en RAC) |
| Lectura | Solo al arrancar; debe ser accesible **desde la máquina donde se ejecuta el cliente** que lanza `STARTUP PFILE=...` (es el cliente quien lo lee) |
| Cambios con `ALTER SYSTEM` | **No** se guardan en el PFILE: con una instancia arrancada desde PFILE, solo `SCOPE = MEMORY` |

### 2.2. SPFILE

| Característica | Detalle |
| --- | --- |
| Formato | Binario con cabecera y suma de verificación; **no se edita a mano** (editarlo con un editor de texto lo corrompe) |
| Lectura y escritura | Lo lee y escribe la **instancia** (en el servidor) |
| Persistencia | `ALTER SYSTEM ... SCOPE = SPFILE | BOTH` actualiza el archivo |
| Comentarios | La cláusula `COMMENT` de `ALTER SYSTEM` se guarda junto al valor |
| Ubicación | `$ORACLE_HOME/dbs` (o `ORACLE_BASE_CONFIG/dbs` con *homes* de solo lectura), o en ASM (`+DATA/ERP/PARAMETERFILE/spfile.xxx.yyy`) |
| Consulta | `SHOW PARAMETER spfile` (ruta del SPFILE en uso; vacío si se arrancó con PFILE), `V$SPPARAMETER` |
| Contenido legible | Con `strings` se ven los parámetros, pero la forma correcta es `CREATE PFILE FROM SPFILE` |

### 2.3. Orden de búsqueda al arrancar

Si `STARTUP` no indica un archivo, la instancia busca en el directorio de parámetros (`$ORACLE_HOME/dbs` o `ORACLE_BASE_CONFIG/dbs`), por este orden:

1. **`spfile<SID>.ora`**
2. `spfile.ora`
3. **`init<SID>.ora`** (PFILE)

Se usa el **primero** que exista. Con Oracle Restart o RAC, la ubicación del SPFILE está registrada en la configuración del recurso (`srvctl config database`) y se usa esa.

### 2.4. PFILE de redirección

Un PFILE puede contener **solo** la ubicación de un SPFILE:

```text
# $ORACLE_HOME/dbs/initERP.ora
SPFILE='+DATA/ERP/PARAMETERFILE/spfile.267.1186452011'
```

La instancia lee el PFILE, encuentra el parámetro `SPFILE` y carga ese SPFILE. Es la forma de usar un SPFILE que reside en **ASM** o en una ruta compartida (y la que crea DBCA en esos casos).

### 2.5. Conversiones entre formatos

| Sentencia | Efecto |
| --- | --- |
| **`CREATE SPFILE [= 'ruta'] FROM PFILE [= 'ruta']`** | Crea un SPFILE a partir de un PFILE (por defecto, en la ubicación estándar) |
| **`CREATE PFILE [= 'ruta'] FROM SPFILE [= 'ruta']`** | Exporta el SPFILE a texto: copia legible, revisión de cambios, comparación entre entornos |
| **`CREATE PFILE ... FROM MEMORY`** / `CREATE SPFILE ... FROM MEMORY` (11g+) | Genera el archivo con los **valores actuales de la instancia** (incluidos los no por defecto calculados): rescate cuando el SPFILE se perdió con la instancia en marcha |

Estas sentencias pueden ejecutarse con la instancia arrancada o, en algunos casos, sin ella (como `SYSDBA` conectado a una instancia inactiva), y no sobrescriben el SPFILE en uso por una instancia en ejecución.

---

## 3. Arquitectura y componentes

### 3.1. SPFILE en ASM, RAC y Oracle Restart

| Entorno | Configuración |
| --- | --- |
| **ASM** | SPFILE en un grupo de discos; un PFILE de redirección en `dbs` de cada servidor (o la ubicación registrada en Clusterware) |
| **RAC** | **Un SPFILE compartido** por todas las instancias, con entradas `*.parametro` comunes y `ERP1.parametro` específicas (`INSTANCE_NUMBER`, `THREAD`, `UNDO_TABLESPACE`); `ALTER SYSTEM ... SID = '...'` modifica las entradas específicas |
| **Oracle Restart / Clusterware** | `srvctl add database ... -spfile <ruta>` / `srvctl modify database -spfile`; `srvctl config database -db ERP` muestra la ubicación |
| **Data Guard** | Cada base (primaria y *standby*) tiene su SPFILE; los parámetros específicos de cada rol se mantienen coherentes (y el *broker* gestiona algunos) |

### 3.2. Copias del SPFILE

| Mecanismo | Funcionamiento |
| --- | --- |
| **Copia automática de RMAN** (`CONFIGURE CONTROLFILE AUTOBACKUP ON`) | Tras cada copia de seguridad y cada cambio estructural, RMAN copia automáticamente el archivo de control **y el SPFILE** |
| `BACKUP SPFILE` | Copia explícita con RMAN |
| `CREATE PFILE FROM SPFILE` periódico | Copia legible versionable en el control de configuración |
| Copia del archivo antes de cambios importantes | Vuelta atrás inmediata |

### 3.3. Recuperación de un SPFILE

| Situación | Procedimiento |
| --- | --- |
| SPFILE perdido, **instancia en marcha** | `CREATE SPFILE FROM MEMORY` (o `CREATE PFILE FROM MEMORY` y después `CREATE SPFILE FROM PFILE`) |
| SPFILE perdido, instancia detenida, con copia automática de RMAN | `STARTUP NOMOUNT` con un PFILE mínimo (solo `DB_NAME`) o la opción de RMAN que arranca una instancia ficticia, y **`RESTORE SPFILE FROM AUTOBACKUP`** |
| Sin copias | Reconstruir un PFILE a partir del **registro de alertas**, que lista en cada arranque todos los parámetros no por defecto ([S19D5](S19D5_ALERT_LOG.md)) |
| SPFILE con un **valor que impide arrancar** (por ejemplo, `SGA_TARGET` mayor que la memoria disponible) | `CREATE PFILE FROM SPFILE`, corregir el valor en el PFILE, arrancar con `STARTUP PFILE=...` y recrear el SPFILE con `CREATE SPFILE FROM PFILE` (o, si la instancia puede montarse, corregir con `ALTER SYSTEM ... SCOPE = SPFILE`) |

---

## 4. Funcionamiento interno

### 4.1. Cómo escribe el SPFILE `ALTER SYSTEM`

1. La sesión ejecuta `ALTER SYSTEM SET parametro = valor SCOPE = BOTH`.
2. La instancia valida el valor y lo aplica en memoria (si el parámetro es dinámico).
3. Escribe el nuevo valor (y el comentario) en el SPFILE, de forma atómica con su suma de verificación.
4. El registro de alertas recoge el cambio.

Si el SPFILE no es accesible en ese momento (por ejemplo, un problema de permisos o de ASM), el cambio con `SCOPE = BOTH` falla, aunque el valor en memoria podría haberse aplicado: conviene comprobar el resultado.

### 4.2. Qué ocurre en `STARTUP` con cada archivo

```text
STARTUP                      → busca spfile<SID>.ora, spfile.ora, init<SID>.ora en el directorio de parámetros
STARTUP PFILE='/ruta/init.ora' → lee ese PFILE (desde la máquina del cliente); si contiene SPFILE=..., carga ese SPFILE
STARTUP (con Oracle Restart)   → srvctl usa la ubicación registrada del SPFILE
```

Con un PFILE, la instancia arranca sin SPFILE asociado: `SHOW PARAMETER spfile` aparece vacío y los cambios permanentes no son posibles hasta crear un SPFILE y reiniciar con él.

---

## 5. Conceptos técnicos importantes

### 5.1. PFILE frente a SPFILE

| Aspecto | PFILE | SPFILE |
| --- | --- | --- |
| Formato | Texto | Binario |
| Edición | Editor de texto | `ALTER SYSTEM` |
| Persistencia de `ALTER SYSTEM` | No | Sí |
| Ubicación compartida (ASM, RAC) | Solo mediante redirección | Sí |
| Copia automática de RMAN | No | Sí |
| Leído por | El cliente que ejecuta `STARTUP PFILE=` | La instancia |
| Uso habitual | Creación, emergencia, revisión | Funcionamiento normal |

### 5.2. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Arrancar siempre con **SPFILE** | Persistencia de los cambios |
| Copia automática de RMAN activada | Recuperación del SPFILE |
| Exportar el SPFILE a PFILE periódicamente y tras cambios, y versionarlo | Historial legible y comparación entre entornos |
| Copia del SPFILE antes de cambios de parámetros estáticos | Vuelta atrás si la instancia no arranca |
| No editar el SPFILE con editores | Corrupción |
| En RAC, un único SPFILE compartido | Coherencia entre instancias |
| Conocer la ubicación real (`SHOW PARAMETER spfile`, `srvctl config`, *homes* de solo lectura) | Evitar modificar o restaurar el archivo equivocado |
| Al parchear fuera del sitio, llevar el SPFILE y el archivo de contraseñas al nuevo *home* (si no es de solo lectura) | La instancia arrancaría con otro archivo o sin él ([S18D1](S18D1_INSTALACION_INSTANCIAS.md), sección 6.7) |

### 5.3. SPFILE de Oracle frente a la configuración de PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Archivo principal | SPFILE binario (o PFILE de texto) | `postgresql.conf` (texto) |
| Cambios persistentes desde SQL | `ALTER SYSTEM ... SCOPE = SPFILE/BOTH` | `ALTER SYSTEM` → `postgresql.auto.conf` |
| Edición manual | Solo el PFILE | `postgresql.conf` |
| Validación antes de arrancar | Exportar a PFILE y revisar | `pg_file_settings`, `postgres -C` ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) |
| Copia automática | RMAN | Gestión de configuración |

---

## 6. Ejemplos ilustrativos

### 6.1. Qué archivo usa la instancia

```sql
SHOW PARAMETER spfile
-- NAME     TYPE    VALUE
-- spfile   string  /u01/app/oracle/dbs/spfileERP.ora

SELECT DECODE(COUNT(*), 0, 'PFILE', 'SPFILE') AS arrancada_con
FROM   v$spparameter WHERE isspecified = 'TRUE';
```

### 6.2. Exportar el SPFILE para revisarlo y versionarlo

```sql
CREATE PFILE = '/u01/app/oracle/admin/ERP/pfile/initERP_2026-12-11.ora' FROM SPFILE;
```

```text
# Contenido (extracto): los comentarios de ALTER SYSTEM aparecen como comentarios del PFILE
*.open_cursors=800#CHG-4471 aumento por app_portal
*.processes=2000#CHG-4472
```

### 6.3. Recuperar una instancia que no arranca por un parámetro erróneo

```text
SQL> STARTUP
ORA-00821: Specified value of sga_target 400G is too small, needs to be at least ...   (o ORA-27102: out of memory)
```

```sql
-- Conectado a la instancia inactiva como SYSDBA
CREATE PFILE = '/tmp/initERP_fix.ora' FROM SPFILE;
```

```bash
vi /tmp/initERP_fix.ora          # corregir *.sga_target
```

```sql
STARTUP PFILE = '/tmp/initERP_fix.ora';
CREATE SPFILE FROM PFILE = '/tmp/initERP_fix.ora';   -- sobrescribe el SPFILE erróneo (no está en uso: se arrancó con PFILE)
SHUTDOWN IMMEDIATE
STARTUP                                              -- arranca de nuevo con el SPFILE corregido
```

Ejemplo ilustrativo: el error concreto depende del parámetro; el procedimiento (exportar, corregir, arrancar con PFILE, recrear el SPFILE) es el mismo.

### 6.4. Rescatar el SPFILE con la instancia en marcha

```sql
-- El archivo spfileERP.ora se borró por error; la instancia sigue en ejecución
CREATE SPFILE FROM MEMORY;
-- Revisar el resultado: incluye valores calculados que quizá no se quieran fijar
CREATE PFILE = '/tmp/initERP_memoria.ora' FROM MEMORY;
```

### 6.5. Restaurar el SPFILE desde la copia automática de RMAN

```text
$ rman target /
RMAN> STARTUP NOMOUNT;                     -- sin SPFILE, RMAN arranca una instancia ficticia
RMAN> SET DBID 2948576120;                 -- necesario si no hay catálogo ni archivo de control
RMAN> RESTORE SPFILE FROM AUTOBACKUP;      -- busca en la FRA o en la ubicación configurada
RMAN> SHUTDOWN IMMEDIATE;
RMAN> STARTUP;
```

El `DBID` se anota en la documentación de cada base (o se obtiene del nombre de las copias automáticas): sin él, la restauración es más difícil.

### 6.6. SPFILE en ASM con PFILE de redirección

```sql
CREATE SPFILE = '+DATA/ERP/spfileERP.ora' FROM PFILE = '/tmp/initERP.ora';
```

```text
# $ORACLE_HOME/dbs/initERP.ora
SPFILE='+DATA/ERP/spfileERP.ora'
```

```bash
srvctl modify database -db ERP -spfile +DATA/ERP/spfileERP.ora     # con Oracle Restart o RAC
srvctl config database -db ERP | grep -i spfile
```

### 6.7. Comparar la configuración de dos entornos

```bash
# Exportar en ambos y comparar (ordenando las líneas)
diff <(sort initERP_prod.ora) <(sort initERP_qa.ora)
```

---

## 7. Enfoque profesional DBA

- **Arrancar siempre con SPFILE** y saber dónde está (`SHOW PARAMETER spfile`, `srvctl config`, *homes* de solo lectura, ASM).
- **Proteger el SPFILE**: copia automática de RMAN, exportaciones a PFILE versionadas, copia antes de cambios estáticos.
- **Dominar las conversiones** (`CREATE SPFILE/PFILE FROM PFILE/SPFILE/MEMORY`) y los **PFILE de redirección**.
- **Saber recuperar** la capacidad de arrancar ante un SPFILE perdido o con un valor erróneo, y documentar el `DBID` de cada base.
- **Usar un SPFILE compartido en RAC**, con entradas específicas solo donde corresponda.
- **No editar nunca el SPFILE** con herramientas de texto.
- **Trasladar el SPFILE** correctamente en los parcheos fuera del sitio y en las migraciones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Editar el SPFILE con un editor de texto | Archivo corrupto; la instancia no arranca | `CREATE PFILE`, editar, `CREATE SPFILE` |
| Instancia arrancada con PFILE sin saberlo | Cambios que no persisten | Comprobar `SHOW PARAMETER spfile` |
| `spfile<SID>.ora` y `init<SID>.ora` divergentes | Arranques con configuraciones distintas según cuál exista | Mantener solo el SPFILE (o un PFILE de redirección) |
| Sin copia automática de RMAN | Recuperación del SPFILE difícil | `CONTROLFILE AUTOBACKUP ON` |
| `DBID` no documentado | Restauraciones de SPFILE y archivo de control más complejas | Inventario |
| Cambio estático erróneo sin copia previa | Instancia que no arranca | Exportar a PFILE antes |
| `CREATE SPFILE FROM MEMORY` sin revisar | Se fijan valores calculados que antes eran por defecto | Revisar y depurar el resultado |
| PFILE en la máquina equivocada con `STARTUP PFILE=` remoto | El cliente no encuentra el archivo | Ejecutar desde el servidor |
| Parcheo fuera del sitio sin copiar el SPFILE | La instancia arranca con otro archivo o no arranca | Procedimiento de cambio de *home* |
| SPFILE distinto por instancia en RAC | Configuración incoherente | SPFILE compartido |

---

## 9. Resumen conceptual

- Los parámetros se guardan en un **PFILE** (texto, `init<SID>.ora`, editable, leído por el cliente que arranca y sin persistencia de `ALTER SYSTEM`) o en un **SPFILE** (binario, `spfile<SID>.ora`, leído y escrito por la instancia, con persistencia de los cambios).
- Al arrancar sin indicar archivo, la instancia busca **`spfile<SID>.ora`**, `spfile.ora` e **`init<SID>.ora`** por ese orden en el directorio de parámetros; Oracle Restart y RAC usan la ubicación registrada.
- Un **PFILE de redirección** (`SPFILE='...'`) permite usar un SPFILE en **ASM** o en una ruta compartida; en **RAC**, un SPFILE compartido contiene entradas comunes (`*.`) y por instancia.
- **`CREATE SPFILE FROM PFILE`**, **`CREATE PFILE FROM SPFILE`** y **`FROM MEMORY`** convierten entre formatos y rescatan la configuración.
- El SPFILE se protege con la **copia automática de RMAN**, exportaciones a PFILE versionadas y copias antes de cambios; se recupera con `FROM MEMORY`, con **`RESTORE SPFILE FROM AUTOBACKUP`** (conociendo el `DBID`) o reconstruyéndolo desde el **registro de alertas**.
- Ante un valor que impide arrancar: exportar a PFILE, corregir, arrancar con `STARTUP PFILE=` y recrear el SPFILE.
- Nunca se edita el SPFILE a mano.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Initialization Parameters Using a Server Parameter File](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/creating-and-configuring-an-oracle-database.html)
- [Oracle Database 19c — SQL Language Reference: CREATE SPFILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-SPFILE.html) y [CREATE PFILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-PFILE.html)
- [Oracle Database 19c — Administrator's Guide: Starting Up a Database (búsqueda del archivo de parámetros)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/starting-up-and-shutting-down.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Restoring the Server Parameter File](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Real Application Clusters Administration and Deployment Guide 19c: Server Parameter File in Oracle RAC](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Database 19c — Reference: `SPFILE` y `V$SPPARAMETER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
