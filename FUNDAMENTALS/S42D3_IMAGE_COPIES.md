# Semana 42 · Día 3 — Backup y recuperación avanzada: Image copies

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Image copies
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Una **image copy** (copia imagen) es una **copia exacta, bloque a bloque**, de un datafile, un control file o un archived redo log, con el mismo formato que el archivo original. A diferencia de un backup set, no es un formato propietario de RMAN: es un archivo que Oracle puede usar **directamente** como datafile.

Las image copies se crean con `BACKUP AS COPY` (o con copias del sistema operativo registradas después en RMAN) y solo pueden almacenarse en **disco**.

### 1.2 Propósito

- **Recuperación muy rápida:** en lugar de restaurar (copiar de vuelta) un datafile dañado, se puede **cambiar** la base de datos para que use la copia (`SWITCH`), aplicar el redo pendiente y continuar.
- **Estrategia de backup incrementalmente actualizada** (*incrementally updated backups*): mantener una copia de la base de datos que se "pone al día" cada día con incrementales, de modo que siempre exista una copia reciente lista para usarse.
- **Migraciones y reubicaciones** de datafiles con poco tiempo de inactividad.

### 1.3 Importancia y contexto

El día 2 estudió los backup sets, el formato por defecto. Las image copies sacrifican espacio (no omiten bloques ni comprimen) a cambio de **minimizar el tiempo de recuperación**. Son la base de la "estrategia de backup sugerida por Oracle" (*Oracle-suggested backup strategy*), muy usada cuando hay espacio en disco y el RTO es exigente.

---

## 2. Fundamentos y conceptos

### 2.1 Características de una image copy

| Característica | Image copy |
|---|---|
| Formato | Idéntico al archivo original |
| Contenido | **Todos** los bloques, incluidos los vacíos |
| Dispositivo | Solo **disco** (incluida la FRA o ASM) |
| Compresión / cifrado RMAN | No |
| Multiplexación | No: un archivo por copia |
| Uso directo | Sí: puede convertirse en el datafile activo (`SWITCH`) |
| Incrementales | Puede ser un **nivel 0**; los nivel 1 se guardan como backup sets y pueden **aplicarse** a la copia |
| Validación | RMAN comprueba los bloques mientras copia, igual que en backup sets |

### 2.2 Restaurar frente a cambiar (switch)

```text
RESTORE (backup set o copia):
  Copia del backup  ──(lectura + escritura de todo el archivo)──► ubicación original
  Duración ∝ tamaño del archivo

SWITCH (image copy):
  El control file pasa a apuntar a la copia; no se copia nada
  Duración ≈ segundos
```

Después de un `SWITCH`, la copia **es** el datafile de la base de datos: se recupera con redo y se pone en línea. El precio es que la base de datos queda funcionando desde la **ubicación del backup**, que puede estar en almacenamiento menos rápido o menos protegido, y que esa copia ya **no es un backup**. Más adelante conviene volver a la ubicación original (sección 4.4).

### 2.3 Copias creadas fuera de RMAN

Una image copy puede crearse:

- Con **RMAN** (`BACKUP AS COPY`): registrada automáticamente, con comprobación de bloques.
- **Manualmente** (*user-managed*): copiando el archivo con herramientas del sistema operativo o de almacenamiento, con el tablespace en modo backup (`ALTER TABLESPACE ... BEGIN BACKUP` / `END BACKUP`, o `ALTER DATABASE BEGIN BACKUP`) o con la base de datos cerrada. Después se registra con **`CATALOG DATAFILECOPY`** para que RMAN pueda usarla.

El modo backup (`BEGIN BACKUP`) hace que Oracle escriba en el redo la **imagen completa del bloque** la primera vez que se modifica cada bloque durante el backup, para poder reparar bloques fraccionados copiados por herramientas que no conocen el formato de Oracle. Esto aumenta el volumen de redo. RMAN no necesita este modo.

---

## 3. Arquitectura y componentes

### 3.1 Elementos

| Elemento | Función |
|---|---|
| **`BACKUP AS COPY`** | Crea image copies de datafiles, tablespaces, la base de datos, control file o archived logs |
| **`V$DATAFILE_COPY`** / `LIST COPY` | Registro de las copias en el repositorio |
| **`SWITCH DATAFILE ... TO COPY`** / **`SWITCH DATABASE TO COPY`** | Hace que la base de datos use las copias |
| **`RECOVER COPY OF ...`** | Aplica incrementales de nivel 1 a una copia para actualizarla |
| **`BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY`** | Crea incrementales pensados para actualizar copias |
| **`CATALOG DATAFILECOPY`** | Registra copias creadas fuera de RMAN |
| **Etiquetas** | Identifican qué copia actualizar en estrategias con varias copias |

### 3.2 Image copies multisección (12c+)

Desde Oracle 12c, `BACKUP AS COPY` admite **`SECTION SIZE`**: un datafile grande se copia en paralelo por varios canales, cada uno escribiendo su sección **dentro del mismo archivo de copia**. Reduce el tiempo de creación de copias de datafiles muy grandes (por ejemplo, tablespaces bigfile).

### 3.3 Image copies en la FRA

Si la copia se escribe en la FRA (formato por defecto cuando hay FRA y no se indica `FORMAT`), Oracle la gestiona como archivo **OMF** (*Oracle Managed Files*) y la considera en la gestión de espacio de la FRA. Es la configuración de la estrategia sugerida por Oracle.

---

## 4. Funcionamiento interno

### 4.1 Creación de una image copy con RMAN

1. El canal lee el datafile bloque a bloque.
2. Comprueba cada bloque (física y, si se pide, lógicamente).
3. Escribe el bloque en la misma posición del archivo de destino (incluidos los bloques vacíos).
4. Registra la copia en el repositorio con su **SCN de checkpoint**.

Con la base de datos abierta, la copia es **inconsistente** (bloques de distintos momentos), igual que cualquier backup en caliente: necesita redo para hacerse consistente.

### 4.2 Recuperación con `SWITCH` paso a paso (datafile dañado)

1. Se detecta un datafile dañado o perdido (por ejemplo, `ORA-01110` / `ORA-01157`).
2. Se pone **offline** el datafile (si la base de datos está abierta y el archivo no es de `SYSTEM` o del undo activo).
3. `SWITCH DATAFILE n TO COPY;` → el control file apunta a la copia.
4. `RECOVER DATAFILE n;` → RMAN aplica incrementales (si los hay) y el redo desde el SCN de la copia hasta el presente.
5. `ALTER DATABASE DATAFILE n ONLINE;`

El tiempo total depende casi exclusivamente del **redo a aplicar**, no del tamaño del archivo. Si la copia es reciente (por ejemplo, actualizada anoche), la recuperación tarda minutos aunque el datafile tenga cientos de GB.

### 4.3 Backups incrementalmente actualizados

Es la estrategia más característica de las image copies:

```text
Día 1: RECOVER COPY ... (no hay copia: no hace nada)
       BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY ... (no hay copia: crea una copia nivel 0)

Día 2: RECOVER COPY ... (no hay incremental todavía, o se aplica si existe)
       BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY ... → crea L1 (cambios día 1→2)

Día 3: RECOVER COPY ...  → aplica el L1 del día 2: la copia pasa a reflejar el día 2
       BACKUP INCREMENTAL LEVEL 1 ...  → crea L1 (cambios día 2→3)

Día N: la copia refleja el día N-1; existe un L1 con los cambios del día N-1 al N.
```

Resultado: en todo momento hay una **image copy de la base de datos con un día de antigüedad**, más un incremental de un día y los archived logs desde entonces. La recuperación es: `SWITCH` (segundos) + aplicar ≤ 1 incremental + redo de ≤ 1 día.

**Variante con ventana:** `RECOVER COPY OF DATABASE WITH TAG 'x' UNTIL TIME 'SYSDATE-7'` aplica a la copia solo los incrementales de más de 7 días: la copia refleja el estado de hace 7 días, y se conservan los incrementales de la última semana, lo que permite recuperar a **cualquier punto de los últimos 7 días** (la copia no puede "retroceder": solo avanza).

### 4.4 Volver a la ubicación original tras un `SWITCH`

Tras un `SWITCH`, la base de datos funciona desde la FRA u otra ubicación de backup. Para volver:

1. Crear una nueva copia del datafile (ahora el activo) **en la ubicación original**: `BACKUP AS COPY DATAFILE n FORMAT '+DATA';`
2. Poner offline el datafile, `SWITCH DATAFILE n TO COPY;` (ahora a la copia en la ubicación original), `RECOVER DATAFILE n;`, ponerlo online.
3. El archivo que estaba en uso en la FRA pasa a registrarse como una **copia** y puede conservarse como backup o eliminarse.

En Oracle 12c+ también se puede usar `ALTER DATABASE MOVE DATAFILE ... TO ...` para mover un datafile en línea.

### 4.5 `SWITCH DATABASE TO COPY`

Ante la pérdida de **todo** el almacenamiento de datos, con copias de todos los datafiles:

1. `STARTUP MOUNT` (con control file disponible o restaurado).
2. `SWITCH DATABASE TO COPY;` → todos los datafiles apuntan a sus copias.
3. `RECOVER DATABASE;`
4. `ALTER DATABASE OPEN;`

El servicio se recupera en el tiempo de aplicar el redo, no en el de copiar terabytes.

---

## 5. Conceptos técnicos importantes

### 5.1 Comparación detallada: backup set vs image copy

| Criterio | Backup set | Image copy |
|---|---|---|
| Espacio | Menor (bloques no usados omitidos + compresión) | Igual al tamaño de los datafiles |
| Tiempo de creación | Puede ser mayor por compresión | Lectura + escritura completa |
| Tiempo de recuperación | Restauración completa (∝ tamaño) | `SWITCH` casi instantáneo |
| Dispositivos | Disco y SBT | Solo disco |
| Cifrado / compresión RMAN | Sí | No |
| Incrementales de nivel 1 | Sí | No (pero se aplican a la copia) |
| Uso fuera de RMAN | No | Sí (archivo de datos estándar) |
| Uso típico | Retención larga, cinta/nube, poco espacio | RTO bajo, disco disponible, copia "lista para usar" |

Muchas estrategias combinan ambos: **image copies actualizadas en disco** para recuperación rápida + **backup sets** (copiados con `BACKUP RECOVERY AREA` o `BACKUP COPY OF DATABASE` a SBT) para retención larga y protección fuera del sitio.

### 5.2 Dependencia de etiquetas

En la estrategia incrementalmente actualizada, la **etiqueta** vincula los incrementales con la copia que deben actualizar. Si se usan etiquetas distintas por error, `RECOVER COPY` no encontrará incrementales aplicables, o se crearán copias nuevas de nivel 0 inesperadamente.

### 5.3 Espacio y FRA

- Una copia completa de la base de datos ocupa tanto como sus datafiles: la FRA debe dimensionarse para **copia + incrementales + archived logs + autobackups**.
- Si la FRA se llena, puede detenerse el archivado (día 4).

### 5.4 Limitaciones del `SWITCH`

- La base de datos pasa a depender de la ubicación de la copia (rendimiento, redundancia).
- La copia usada **deja de ser un backup**: tras un `SWITCH`, hay que crear un nuevo backup lo antes posible.
- Datafiles de `SYSTEM` o del undo en uso requieren la base de datos montada (no abierta) para hacer `SWITCH` y recuperar.

### 5.5 Copias de archived logs y control file

- `BACKUP AS COPY ARCHIVELOG ...` crea copias exactas de archived logs.
- `BACKUP AS COPY CURRENT CONTROLFILE FORMAT '...'` crea una copia del control file utilizable directamente (tras copiarla a la ubicación de `CONTROL_FILES`).

---

## 6. Ejemplos ilustrativos

### 6.1 Copia imagen de la base de datos

```text
RMAN> BACKUP AS COPY DATABASE FORMAT '+RECO' TAG 'COPIA_BASE';

Starting backup at 16-DEC-26
using channel ORA_DISK_1
channel ORA_DISK_1: starting datafile copy
input datafile file number=00005 name=+DATA/ORCL/DATAFILE/ventas.270.1150000001
output file name=+RECO/ORCL/DATAFILE/ventas.301.1150200011 tag=COPIA_BASE RECID=41 STAMP=1150200345
channel ORA_DISK_1: datafile copy complete, elapsed time: 00:12:05
...
```

**Qué representa:** cada datafile se copia como un archivo independiente con el mismo formato. `RECID` y `STAMP` identifican la copia en el control file.

### 6.2 Listado de copias

```text
RMAN> LIST COPY OF DATABASE;

List of Datafile Copies
=======================
Key     File S Completion Time Ckp SCN    Ckp Time  Sparse
------- ---- - --------------- ---------- --------- ------
41      5    A 16-DEC-26       88412010   16-DEC-26 NO
        Name: +RECO/ORCL/DATAFILE/ventas.301.1150200011
        Tag: COPIA_BASE
```

**Qué representa:** la copia del datafile 5, disponible (`A`), con su SCN de checkpoint. Ese SCN es el punto desde el cual habrá que aplicar incrementales y redo si se usa.

### 6.3 Estrategia sugerida por Oracle (script diario)

```text
RUN {
  RECOVER COPY OF DATABASE WITH TAG 'ORA_OSS_DIARIO';
  BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY WITH TAG 'ORA_OSS_DIARIO' DATABASE;
  BACKUP ARCHIVELOG ALL NOT BACKED UP;
}
```

**Qué representa:** cada ejecución aplica a la copia el incremental del día anterior y crea un nuevo incremental. El primer día crea la copia de nivel 0; el segundo, el primer incremental; desde el tercero, la copia se actualiza diariamente. Es el esquema que genera Enterprise Manager como estrategia sugerida.

### 6.4 Variante con ventana de recuperación de 7 días

```text
RUN {
  RECOVER COPY OF DATABASE WITH TAG 'OSS_7D' UNTIL TIME 'SYSDATE-7';
  BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY WITH TAG 'OSS_7D' DATABASE;
}
```

**Qué representa:** la copia se mantiene siete días por detrás; los incrementales de la última semana se conservan. Permite recuperar a cualquier punto de los últimos siete días (con los archived logs correspondientes), a costa de más espacio y de más incrementales a aplicar en una recuperación.

### 6.5 Recuperación rápida de un datafile con `SWITCH`

```text
RMAN> ALTER DATABASE DATAFILE 5 OFFLINE;
RMAN> SWITCH DATAFILE 5 TO COPY;

datafile 5 switched to datafile copy "+RECO/ORCL/DATAFILE/ventas.301.1150200011"

RMAN> RECOVER DATAFILE 5;

Starting recover at 17-DEC-26
channel ORA_DISK_1: starting incremental datafile backup set restore
...
starting media recovery
media recovery complete, elapsed time: 00:01:48

RMAN> ALTER DATABASE DATAFILE 5 ONLINE;
```

**Qué representa:** el datafile dañado se sustituye por su copia en segundos; RMAN aplica el incremental disponible y el redo; en menos de dos minutos el tablespace vuelve a estar disponible, sin copiar el archivo completo.

### 6.6 Registrar una copia creada fuera de RMAN

```sql
ALTER TABLESPACE ventas BEGIN BACKUP;
-- copia del datafile con herramientas del sistema o snapshot de almacenamiento
ALTER TABLESPACE ventas END BACKUP;
```

```text
RMAN> CATALOG DATAFILECOPY '/snap/ORCL/ventas01.dbf' TAG 'SNAP_20261216';
```

**Qué representa:** una copia hecha por la capa de almacenamiento se incorpora al repositorio de RMAN para que pueda usarse en restauraciones o `SWITCH`. El modo backup asegura que el redo permita reparar bloques fraccionados de la copia.

### 6.7 Copiar las image copies a SBT para retención larga

```text
RMAN> BACKUP DEVICE TYPE SBT COPY OF DATABASE WITH TAG 'ORA_OSS_DIARIO';
-- o, para todo el contenido de la FRA:
RMAN> BACKUP DEVICE TYPE SBT RECOVERY AREA;
```

**Qué representa:** las copias en disco (recuperación rápida) se respaldan como backup sets en cinta/nube (retención y protección fuera del sitio), combinando las ventajas de ambos formatos.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle image copies | PostgreSQL |
|---|---|---|
| Copia física usable directamente | Sí, por datafile | Un backup `pg_basebackup` en formato plain es un `PGDATA` usable, pero solo como clúster completo |
| Sustituir un archivo dañado por su copia | `SWITCH DATAFILE` + `RECOVER` | No: se restaura el clúster |
| Copia actualizada con incrementales | `RECOVER COPY OF DATABASE` | `pg_combinebackup` (PG 17) genera un nuevo backup sintético, no actualiza en el lugar |
| Copias del almacenamiento registradas en la herramienta | `CATALOG DATAFILECOPY` | Snapshots + API de backup; sin catálogo nativo |

---

## 8. Enfoque profesional DBA

- **Usar image copies cuando el RTO es exigente** y hay espacio en disco suficiente.
- **Combinar** image copies en disco con backup sets en cinta/nube para retención larga.
- **Implementar la estrategia incrementalmente actualizada** con etiquetas consistentes y documentadas; activar **Block Change Tracking** para que los incrementales diarios sean rápidos.
- **Dimensionar la FRA** para copia + incrementales + archived logs + margen.
- **Tras un `SWITCH`**, crear inmediatamente un nuevo backup y planificar el retorno a la ubicación original.
- **Practicar** el procedimiento de `SWITCH` y `RECOVER` en pruebas: es rápido pero requiere precisión.
- **Validar** las copias (`VALIDATE DATAFILECOPY ALL`, `RESTORE ... VALIDATE`).
- **Proteger las copias:** no están cifradas por RMAN; el cifrado debe venir de TDE (datos cifrados en el datafile) o de la capa de almacenamiento.

---

## 9. Consideraciones técnicas

- **Solo disco**: no se pueden escribir image copies en SBT.
- **Sin compresión ni cifrado** RMAN; ocupan lo mismo que los datafiles.
- **Una copia usada con `SWITCH` deja de ser un backup.**
- **Los incrementales de nivel 1** se almacenan como backup sets aunque se apliquen a copias.
- **La copia solo avanza**: `RECOVER COPY` no puede llevar la copia a un estado anterior.
- **Etiquetas inconsistentes** rompen la estrategia incrementalmente actualizada.
- **Copias manuales** requieren modo backup (más redo) y registro con `CATALOG`.
- **Datafiles de SYSTEM/undo** requieren la base de datos montada para `SWITCH`.
- **Rendimiento tras un `SWITCH`:** la base de datos funciona sobre el almacenamiento de la copia.

---

## 10. Resumen conceptual

- Una **image copy** es una copia exacta, bloque a bloque, de un datafile, control file o archived log, utilizable directamente por Oracle.
- Solo en **disco**, sin compresión ni cifrado RMAN, ocupando lo mismo que el original.
- Su gran ventaja es la **recuperación por `SWITCH`**: se apunta la base de datos a la copia y se aplica redo, sin copiar el archivo.
- La **estrategia incrementalmente actualizada** (`RECOVER COPY` + `BACKUP INCREMENTAL LEVEL 1 FOR RECOVER OF COPY`) mantiene una copia siempre reciente.
- Tras un `SWITCH`, la copia pasa a ser el datafile activo: hay que respaldar de nuevo y planificar el retorno a la ubicación original.
- Se combinan con **backup sets** para obtener a la vez RTO bajo y retención larga.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Backing Up the Database* (image copies e *incrementally updated backups*) y *Performing Complete Database Recovery* / *Performing Flashback and Database Point-in-Time Recovery*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *BACKUP*, *SWITCH*, *RECOVER*, *CATALOG*
- [Oracle Database 19c Administrator's Guide — Managing Data Files (ALTER DATABASE MOVE DATAFILE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c Reference — V$DATAFILE_COPY](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-DATAFILE_COPY.html)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
