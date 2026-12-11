# ACID

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** la definición de las cuatro propiedades ACID se introdujo en [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 2.1. Aquí se estudia **cómo las implementa cada motor** y **qué puede romperlas** en un sistema real: la **atomicidad** (atomicidad de sentencia y de transacción, DDL transaccional, ausencia de undo en PostgreSQL frente al undo de Oracle), la **consistencia** (restricciones inmediatas y diferidas, restricciones no validadas, invariantes que la base no puede garantizar, y la diferencia con la "consistencia" del teorema CAP), una visión de conjunto del **aislamiento** (desarrollado en [S11D3](S11D3_MVCC.md) y [S11D4](S11D4_AISLAMIENTO.md)) y, con más detalle, la **durabilidad**: la regla de escritura anticipada del registro, la recuperación tras una caída, las páginas rotas (*torn pages*) y `full_page_writes`, las sumas de verificación, el comportamiento ante fallos de `fsync`, la cadena de confianza del almacenamiento, los niveles de durabilidad configurables, las operaciones sin registro (`UNLOGGED`, `NOLOGGING`) y la durabilidad más allá de un servidor (archivado, réplicas, modos de protección de Data Guard). Se cierra con la relación entre ACID y los modelos BASE de los sistemas distribuidos. El ciclo de vida y el rendimiento del `COMMIT` se vieron en [S11D1](S11D1_TRANSACCIONES.md); el almacenamiento y la caché de páginas del sistema operativo, en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md) y [S9D5](S9D5_MEMORIA_CPU.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

ACID es la promesa central de una base de datos relacional:

| Propiedad | Promesa |
| --- | --- |
| **Atomicidad** | Una transacción se aplica **entera o nada** |
| **Consistencia** | Una transacción lleva la base de un estado válido a otro estado válido, respetando las reglas declaradas |
| **Aislamiento** | Las transacciones concurrentes no interfieren entre sí más de lo que permite el nivel de aislamiento |
| **Durabilidad** | Lo confirmado **sobrevive** a caídas del proceso, del sistema operativo o de la alimentación |

Para un desarrollador, ACID suele ser una garantía abstracta. Para un DBA es un conjunto de **mecanismos concretos** (registro de transacciones, undo, versiones de fila, bloqueos, restricciones, sincronización con el disco) cuyo funcionamiento depende de la **configuración** y del **entorno**:

- Un parámetro como `fsync = off`, `synchronous_commit = off` o `COMMIT_WAIT = NOWAIT` cambia lo que significa "confirmado".
- Una controladora de disco con caché de escritura sin batería, o un almacenamiento en la nube mal configurado, puede **anular la durabilidad** aunque la base esté bien configurada.
- Una restricción creada como `NOT VALID` o `NOVALIDATE` no garantiza que los datos existentes la cumplan.
- Una operación `NOLOGGING` en Oracle o una tabla `UNLOGGED` en PostgreSQL renuncia a la durabilidad de esos datos.
- Las réplicas asíncronas pueden **perder** transacciones confirmadas en una conmutación por error.

Conocer dónde está la frontera entre lo que el motor garantiza y lo que depende de la configuración, del hardware y de la aplicación es responsabilidad del DBA.

---

## 2. Fundamentos y conceptos

### 2.1. Mecanismos que implementan cada propiedad

| Propiedad | PostgreSQL | Oracle |
| --- | --- | --- |
| Atomicidad | Estado de la transacción en `pg_xact`; versiones de fila invisibles si la transacción abortó; subtransacciones para savepoints | **Undo**: imagen anterior de cada cambio, aplicada en `ROLLBACK` y en la recuperación |
| Consistencia | Restricciones (`NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `EXCLUDE`), disparadores, tipos | Restricciones (`NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`), disparadores, tipos |
| Aislamiento | **MVCC** con instantáneas + bloqueos de fila y de tabla + SSI en `SERIALIZABLE` | **MVCC** con lecturas consistentes basadas en undo y SCN + bloqueos de fila en el ITL + bloqueos de tabla |
| Durabilidad | **WAL** escrito y sincronizado antes de responder al `COMMIT`; *checkpoints*; `full_page_writes` | **Redo** escrito por LGWR antes de responder al `COMMIT`; *checkpoints*; grupos de redo multiplexados |

### 2.2. Atomicidad de sentencia y de transacción

La atomicidad tiene **dos niveles**:

- **Atomicidad de sentencia:** una sentencia (por ejemplo, un `UPDATE` de 10 000 filas) se aplica completa o no se aplica; si falla en la fila 7 000, las 6 999 anteriores se deshacen.
- **Atomicidad de transacción:** el conjunto de sentencias se confirma o se revierte en bloque.

Los dos motores difieren en **qué ocurre con la transacción cuando falla una sentencia**:

| Motor | Tras un error en una sentencia |
| --- | --- |
| **PostgreSQL** | La transacción entra en estado **abortado**: cualquier sentencia posterior falla con `current transaction is aborted, commands ignored until end of transaction block` hasta el `ROLLBACK` (o hasta `ROLLBACK TO SAVEPOINT`). Un `COMMIT` en ese estado se convierte en `ROLLBACK` |
| **Oracle** | **Reversión a nivel de sentencia**: solo se deshace la sentencia fallida; la transacción sigue activa con los cambios anteriores, y la aplicación decide si confirma o revierte |

Algunos clientes y controladores simulan el comportamiento de Oracle en PostgreSQL creando un savepoint implícito antes de cada sentencia (por ejemplo, `ON_ERROR_ROLLBACK` en `psql`, o la opción `autosave` del controlador JDBC), con un coste en subtransacciones ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.4).

### 2.3. Atomicidad y DDL

| Motor | Comportamiento |
| --- | --- |
| **PostgreSQL** | **DDL transaccional**: `CREATE TABLE`, `ALTER TABLE`, `DROP`, `CREATE INDEX`... pueden formar parte de una transacción y revertirse con ella. Excepciones: `CREATE DATABASE`, `CREATE TABLESPACE`, `VACUUM`, `CREATE INDEX CONCURRENTLY`, `ALTER SYSTEM` y algunas otras no pueden ejecutarse dentro de un bloque de transacción |
| **Oracle** | Cada sentencia DDL ejecuta un **`COMMIT` implícito antes y después**: confirma la transacción en curso y no puede revertirse. Las migraciones de esquema con varios pasos no son atómicas; se protegen con **Edition-Based Redefinition**, `DBMS_REDEFINITION`, Flashback o scripts de reversión |

Consecuencia práctica: en PostgreSQL, una migración de esquema que falla a mitad puede revertirse completa; en Oracle, deja el esquema en un estado intermedio que hay que corregir a mano o con scripts de reversión.

### 2.4. Consistencia: lo que garantiza la base y lo que no

La "C" de ACID significa que la base **hace cumplir las reglas declaradas**: si una transacción violaría una restricción, falla. Pero la base solo conoce las reglas que se le declaran:

| Tipo de regla | ¿La garantiza la base? |
| --- | --- |
| Tipos, `NOT NULL`, `CHECK` de una fila, claves primarias y únicas, claves foráneas | **Sí**, si están declaradas y validadas |
| Exclusión entre filas (rangos que no se solapan) | Sí en PostgreSQL con `EXCLUDE`; en Oracle, con disparadores, vistas materializadas *on commit* o diseño |
| Reglas entre varias filas o tablas ("el saldo total de una cuenta coincide con la suma de sus movimientos", "un proyecto no tiene más de 10 miembros") | **No** de forma declarativa: depende de disparadores, de la aplicación y, sobre todo, del **aislamiento** (con lectura confirmada, dos transacciones concurrentes pueden romperla; [S11D4](S11D4_AISLAMIENTO.md)) |
| Reglas de negocio que solo conoce la aplicación | No |

Por eso es habitual decir que la "C" es en parte responsabilidad de la **aplicación**: la base aporta las herramientas (restricciones, disparadores, aislamiento serializable), pero las reglas complejas solo se cumplen si se declaran o se implementan correctamente.

### 2.5. Restricciones inmediatas, diferidas y no validadas

| Variante | PostgreSQL | Oracle |
| --- | --- | --- |
| **Inmediata** (por defecto) | Se comprueba al final de **cada sentencia** | Igual |
| **Diferible** (`DEFERRABLE`) | Puede comprobarse al **`COMMIT`** (`INITIALLY DEFERRED` o `SET CONSTRAINTS ... DEFERRED`). Admitido para `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` y `EXCLUDE`; **no** para `NOT NULL` ni `CHECK` | Admitido para **todos** los tipos de restricción |
| **No validada** | `NOT VALID` (claves foráneas y `CHECK`): se aplica a las filas nuevas y modificadas, pero **no** se comprobaron las existentes; `VALIDATE CONSTRAINT` las comprueba después con un bloqueo más débil | `ENABLE NOVALIDATE`: igual; `ENABLE VALIDATE` las comprueba. `RELY` indica al optimizador que confíe en una restricción no validada |
| Deshabilitada | (no existe para las restricciones; sí para los disparadores) | `DISABLE`: no se aplica en absoluto |

Las restricciones diferidas son necesarias cuando una transacción pasa por estados intermedios que violan la regla (intercambiar los valores únicos de dos filas, insertar filas con referencias circulares). Tienen dos costes: el error aparece en el `COMMIT` (más difícil de asociar a la sentencia que lo causó) y, en PostgreSQL, una restricción `UNIQUE` diferible no puede ser usada como árbitro de `INSERT ... ON CONFLICT`.

### 2.6. Durabilidad: la regla de escritura anticipada

Ambos motores se basan en el mismo principio, el **registro de escritura anticipada** (*write-ahead logging*):

1. Los cambios se aplican a las páginas o bloques **en memoria** (`shared_buffers` / *buffer cache*).
2. Cada cambio genera un **registro** en el WAL (PostgreSQL) o en el redo (Oracle).
3. El `COMMIT` solo responde al cliente cuando el registro de la transacción está **sincronizado en almacenamiento persistente**.
4. Las páginas de datos modificadas se escriben al disco **más tarde** (en los *checkpoints* o por los procesos de escritura en segundo plano), y **nunca antes** de que esté en disco el registro que describe su cambio.
5. Tras una caída, el motor **reproduce** el registro desde el último *checkpoint* para reconstruir los cambios confirmados que no habían llegado a los archivos de datos.

Ventaja: el `COMMIT` solo exige una escritura **secuencial** del registro, no escrituras aleatorias de todas las páginas modificadas.

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: atomicidad sin undo

PostgreSQL no tiene segmento de undo. Un `UPDATE` o `DELETE` no modifica la fila en su lugar: crea una **nueva versión** (o marca la existente con el `xmax` de la transacción). Por tanto:

- El **`ROLLBACK`** es casi instantáneo: basta con marcar el XID como **abortado** en `pg_xact`. Las versiones creadas por la transacción quedan como **filas muertas**, invisibles para todos, que `VACUUM` eliminará.
- La **recuperación tras una caída** no necesita fase de deshacer: las transacciones que no llegaron a confirmar no tienen registro de confirmación y se consideran abortadas; sus versiones son invisibles.
- El precio es la necesidad de **`VACUUM`** y la posible **hinchazón** de las tablas tras reversiones de transacciones grandes ([S11D3](S11D3_MVCC.md)).

### 3.2. Oracle: atomicidad con undo

Oracle modifica los bloques **en su lugar** y guarda la imagen anterior en el **undo**:

- El **`ROLLBACK`** recorre los registros de undo de la transacción en orden inverso y **restaura** cada cambio: su duración es proporcional al trabajo realizado (una transacción de una hora puede tardar del orden de una hora en revertirse).
- La **recuperación** tiene dos fases (sección 4.2): primero se reproduce el redo (incluido el redo **del propio undo**), y después se revierten las transacciones no confirmadas usando el undo.
- El undo también sirve a las **lecturas consistentes** y a **Flashback** ([S11D3](S11D3_MVCC.md)).

### 3.3. Componentes de la durabilidad

| Componente | PostgreSQL | Oracle |
| --- | --- | --- |
| Registro de transacciones | Segmentos de WAL en `pg_wal/` (16 MB por defecto) | **Grupos de redo** en línea, con **miembros multiplexados** (copias idénticas en discos distintos) |
| Proceso que escribe el registro | La propia sesión al confirmar, y el **WAL writer** en segundo plano | **LGWR** (y procesos auxiliares LGnn en versiones recientes) |
| Escritura de las páginas de datos | **Background writer**, **checkpointer** y las propias sesiones | **DBWn** |
| Punto de partida de la recuperación | Posición de *redo* del último *checkpoint* (en `pg_control`) | SCN del último *checkpoint* (en los **controlfiles** y las cabeceras de los archivos de datos) |
| Archivo de metadatos crítico | `pg_control` (en `global/`) | **Controlfiles** (multiplexados) |
| Archivado del registro | `archive_mode` + `archive_command`/`archive_library` | Modo **ARCHIVELOG** (procesos ARCn) |
| Protección de páginas parcialmente escritas | **`full_page_writes`** | Detección por comprobación de bloques; imágenes completas en redo solo en modo de copia en caliente manual (`BEGIN BACKUP`) |
| Sumas de verificación de páginas | **`data_checksums`** (opción de `initdb`; **activada por defecto desde PostgreSQL 18**); `pg_checksums` para activarlas con el clúster detenido | **`DB_BLOCK_CHECKSUM`** (`TYPICAL` por defecto), `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT` |

### 3.4. La cadena de confianza del almacenamiento

Cuando el motor llama a `fsync`/`fdatasync` (o escribe con `O_DSYNC`/`O_DIRECT`), confía en que, al volver la llamada, los datos estén en **almacenamiento persistente**. Esa confianza atraviesa varias capas:

```text
 Motor ─► caché de páginas del SO ─► sistema de archivos ─► gestor de volúmenes / RAID
       ─► controladora (caché de escritura) ─► caché interna del disco / SSD ─► medio físico
       (o bien: hipervisor ─► almacenamiento en red / en la nube)
```

Cualquier capa que **confirme la escritura sin haberla hecho persistente** rompe la durabilidad:

| Capa | Riesgo | Protección |
| --- | --- | --- |
| Caché de escritura de la controladora | Pérdida al cortarse la alimentación | Caché con **batería o memoria flash** (BBWC/FBWC); si no, modo *write-through* |
| Caché interna de los discos | Algunos discos de consumo ignoran las órdenes de vaciado | Discos de clase empresarial con **protección ante pérdida de alimentación** (PLP) |
| Sistemas de archivos en red | Semántica de `fsync` distinta | Configuraciones certificadas (NFS con opciones adecuadas, dNFS de Oracle) |
| Hipervisores y nube | Cachés del hipervisor configuradas como *write-back* inseguro | Configuración de discos adecuada; volúmenes del proveedor documentados como persistentes |

La herramienta **`pg_test_fsync`** mide la latencia de cada método de sincronización: latencias de sincronización imposiblemente bajas en un disco mecánico (menos de una rotación) suelen indicar una caché que **miente**.

---

## 4. Funcionamiento interno

### 4.1. Recuperación tras una caída en PostgreSQL

1. Al arrancar, el *postmaster* lee `pg_control` y detecta que el clúster no se detuvo limpiamente (`in production` en lugar de `shut down`).
2. Localiza el **punto de *redo*** del último *checkpoint*.
3. **Reproduce** los registros de WAL desde ese punto hasta el final del WAL válido. Para cada página, el primer registro tras el *checkpoint* suele ser una **imagen completa de la página** (*full page image*), que se restaura entera; los siguientes se aplican sobre ella.
4. Las transacciones con registro de confirmación quedan confirmadas; las demás, abortadas.
5. Se ejecuta un *checkpoint* de fin de recuperación y se abre el clúster.

La duración depende de la cantidad de WAL desde el último *checkpoint*, controlada por `checkpoint_timeout` y `max_wal_size`: *checkpoints* más espaciados reducen la escritura en funcionamiento normal, pero alargan la recuperación.

### 4.2. Recuperación tras una caída en Oracle

1. **Recuperación de la caché** (*roll forward*): SMON aplica el redo de los grupos en línea desde el *checkpoint*, reconstruyendo los bloques de datos **y de undo** tal como estaban en el momento de la caída, incluidos los cambios **no confirmados**.
2. La base se **abre** en cuanto termina la fase anterior.
3. **Recuperación de transacciones** (*roll back*): con el undo ya reconstruido, se revierten las transacciones que no se confirmaron. Se hace en segundo plano (**fast-start parallel rollback**, controlado por `FAST_START_PARALLEL_ROLLBACK`) y, si una sesión necesita una fila bloqueada por una transacción muerta, la revierte bajo demanda.

`FAST_START_MTTR_TARGET` establece el tiempo objetivo de la fase de *roll forward*, y Oracle ajusta la frecuencia de escritura incremental de bloques para cumplirlo (`V$INSTANCE_RECOVERY` muestra la estimación).

### 4.3. Páginas rotas y `full_page_writes`

Una página de PostgreSQL ocupa 8 KB, pero el sistema operativo y el disco escriben en unidades menores (4 KB, 512 bytes). Si el sistema cae **durante** la escritura de una página, puede quedar **mitad nueva y mitad antigua** (*torn page*). Aplicar sobre ella un registro de WAL que solo describe un cambio parcial produciría una página corrupta.

**`full_page_writes = on`** (por defecto) resuelve el problema: la **primera** vez que una página se modifica tras un *checkpoint*, se escribe en el WAL una **copia completa** de la página. En la recuperación, esa copia sobrescribe la página dañada antes de aplicar los demás cambios.

- Coste: aumento del volumen de WAL justo después de cada *checkpoint* (por eso *checkpoints* muy frecuentes generan mucho más WAL). `wal_compression` lo reduce.
- Desactivarlo solo es seguro con un sistema de archivos o almacenamiento que garantice **escrituras atómicas** de 8 KB (por ejemplo, ZFS con su modelo de copia en escritura); en caso de duda, no se desactiva.

Oracle no escribe imágenes completas de bloque en el redo durante el funcionamiento normal: detecta los bloques **fracturados** (cabecera y cola del bloque no coinciden) mediante las comprobaciones de bloque, y los repara mediante recuperación de medios con RMAN (*block media recovery*) o, en configuraciones con Active Data Guard, mediante la **reparación automática de bloques** desde la standby. Durante una copia en caliente manual (`ALTER TABLESPACE ... BEGIN BACKUP`), sí registra la imagen completa del bloque en la primera modificación, para que la copia, que puede leer bloques fracturados, sea recuperable.

### 4.4. Cuando `fsync` falla

En 2018 se descubrió (incidente conocido como "*fsyncgate*") que en Linux, si `fsync` devuelve un error de E/S, el kernel puede **descartar** las páginas sucias afectadas y marcarlas como limpias: un segundo `fsync` **devuelve éxito** aunque los datos nunca llegaron al disco. PostgreSQL reintentaba el `fsync` en los *checkpoints* y podía, por tanto, perder datos creyéndolos escritos.

Desde PostgreSQL 12 (y en versiones menores de las ramas anteriores), un fallo de `fsync` provoca un **`PANIC`**: el servidor se detiene y, al reiniciar, **reproduce el WAL**, que sí está a salvo. El parámetro `data_sync_retry` (por defecto `off`) mantiene ese comportamiento. La lección para el DBA es que un error de E/S en el almacenamiento de datos es un incidente grave: la base de datos prefiere detenerse a arriesgarse a perder datos confirmados.

### 4.5. Niveles de durabilidad configurables

| PostgreSQL `synchronous_commit` | El `COMMIT` espera a... | Riesgo ante una caída |
| --- | --- | --- |
| `off` | Nada (el WAL writer sincroniza poco después) | Pérdida de las transacciones de los últimos ~3 × `wal_writer_delay`; **sin corrupción** |
| `local` | Sincronización del WAL local | Ninguno local; con réplica síncrona, no espera a la réplica |
| `remote_write` | Que la réplica síncrona haya **recibido y escrito** (sin sincronizar) el WAL | Pérdida si caen a la vez primario y SO de la réplica |
| **`on`** (por defecto) | Sincronización local y, con réplicas síncronas, **sincronización en la réplica** | Ninguno ante la caída de un servidor |
| `remote_apply` | Que la réplica síncrona haya **aplicado** el cambio | Ninguno; además, visible en la réplica ([S11D1](S11D1_TRANSACCIONES.md), sección 4.5) |

| Oracle | Efecto |
| --- | --- |
| `COMMIT` (= `COMMIT WRITE IMMEDIATE WAIT`) | Espera la escritura del redo (por defecto) |
| `COMMIT WRITE BATCH NOWAIT` o `COMMIT_WAIT = NOWAIT` / `COMMIT_LOGGING = BATCH` | No espera; posible pérdida de las últimas confirmaciones ante una caída |
| Data Guard **Maximum Protection** | El primario no confirma sin que al menos una standby síncrona haya recibido el redo; si no hay ninguna disponible, el primario **se detiene** |
| Data Guard **Maximum Availability** | Síncrono mientras la standby responda; si no, continúa en asíncrono (pérdida posible solo si cae el primario en ese periodo) |
| Data Guard **Maximum Performance** (por defecto) | Transporte asíncrono: posible pérdida de las últimas transacciones en una conmutación por error |

La diferencia clave con `fsync = off` (PostgreSQL) es fundamental: **`synchronous_commit = off` puede perder transacciones recientes, pero nunca corrompe la base**; **`fsync = off` puede dejar la base corrupta e irrecuperable** tras una caída del sistema operativo. `fsync = off` solo es admisible en cargas iniciales desechables.

### 4.6. Operaciones sin registro

| Mecanismo | Funcionamiento | Consecuencia |
| --- | --- | --- |
| **Tablas `UNLOGGED`** (PostgreSQL) | Sus cambios no generan WAL | Tras una caída, la tabla se **vacía** (*truncate*); no se replica a las réplicas físicas; no se incluye en la recuperación desde copia + WAL |
| Tablas temporales | Sin WAL, solo de la sesión | No persisten |
| **`NOLOGGING`** (Oracle) | Las operaciones de **carga directa** (`INSERT /*+ APPEND */`, `CREATE TABLE AS SELECT`, `ALTER INDEX REBUILD`, SQL*Loader directo) sobre objetos `NOLOGGING` generan redo mínimo | Los bloques afectados **no pueden recuperarse** desde una copia anterior ni aplicarse en la standby: quedan marcados como no recuperables (`ORA-01578`/`ORA-26040` al leerlos) hasta una nueva copia |
| **`FORCE LOGGING`** (Oracle) | `ALTER DATABASE FORCE LOGGING` ignora `NOLOGGING` y registra todo | **Obligatorio** con Data Guard y recomendable siempre que la recuperabilidad importe |

`V$DATAFILE.UNRECOVERABLE_CHANGE#` y `UNRECOVERABLE_TIME` permiten detectar archivos de datos con operaciones no registradas posteriores a la última copia.

---

## 5. Conceptos técnicos importantes

### 5.1. Durabilidad no es lo mismo que recuperabilidad

| Concepto | Protege contra | Mecanismo |
| --- | --- | --- |
| **Durabilidad** (ACID) | Caída del proceso, del sistema operativo o de la alimentación del **mismo servidor** | WAL/redo sincronizado |
| Recuperabilidad ante pérdida de medios | Pérdida o corrupción de discos | Copias de seguridad + WAL/redo archivado |
| Recuperación ante desastres | Pérdida del servidor o del centro de datos | Réplicas en otro sitio, copias fuera del sitio |
| Recuperación ante errores lógicos | Un `DELETE` erróneo confirmado | Recuperación a un punto en el tiempo, Flashback, réplicas con retraso |

ACID solo garantiza la primera. Un `DELETE` erróneo confirmado es **perfectamente duradero**: la durabilidad no protege de los errores humanos.

### 5.2. Pérdida de datos en conmutaciones por error

Con **réplicas asíncronas**, el primario confirma antes de que la réplica reciba el cambio. Si el primario cae y se promociona la réplica, las transacciones confirmadas que no llegaron a ella **se pierden**, aunque el cliente recibió confirmación. Es una pérdida de **durabilidad a nivel del sistema**, no del motor.

- El **RPO** (*Recovery Point Objective*) del negocio determina si se acepta: RPO = 0 exige replicación **síncrona** (con su coste en la latencia del `COMMIT`; [S11D1](S11D1_TRANSACCIONES.md), sección 3.2).
- En PostgreSQL, los orquestadores (Patroni) pueden configurarse para no promocionar réplicas con un retraso superior a un umbral (`maximum_lag_on_failover`) o en modo síncrono estricto.
- En Oracle, el modo de protección y la configuración de *Fast-Start Failover* (`FastStartFailoverLagLimit`) determinan cuánta pérdida se acepta.

### 5.3. Sumas de verificación y detección de corrupción

La durabilidad supone que lo escrito se lee igual. Los fallos del almacenamiento (bits alterados, escrituras perdidas, escrituras en el lugar equivocado) pueden corromper datos **silenciosamente**:

| Protección | PostgreSQL | Oracle |
| --- | --- | --- |
| Suma de verificación de cada página/bloque | `data_checksums` (por defecto en 18; antes, opcional en `initdb` o con `pg_checksums` en frío) | `DB_BLOCK_CHECKSUM` (`TYPICAL` por defecto; `FULL` para comprobar también en memoria) |
| Comprobación lógica de estructuras | `amcheck` (`bt_index_check`, `verify_heapam`) | `DB_BLOCK_CHECKING`, `ANALYZE ... VALIDATE STRUCTURE`, `RMAN VALIDATE` |
| Escrituras perdidas | (sin mecanismo específico) | `DB_LOST_WRITE_PROTECT` (comparación con la standby); *shadow tablespaces* en 23ai |
| Suma de verificación del registro | CRC en cada registro de WAL | Suma de verificación en los bloques de redo |

Las sumas de verificación de datos **detectan** la corrupción, no la reparan: la reparación procede de copias, de la standby o del WAL.

### 5.4. ACID frente a BASE y la "C" de CAP

Muchos sistemas distribuidos (bases NoSQL, cachés, colas) ofrecen garantías más débiles, resumidas como **BASE** (*Basically Available, Soft state, Eventually consistent*): priorizan la disponibilidad y la escalabilidad, y los datos **convergen** con el tiempo.

| Término | Significado |
| --- | --- |
| **C de ACID** | Respeto de las reglas declaradas (restricciones) |
| **C de CAP** | **Linealizabilidad**: todas las lecturas ven la escritura más reciente, como si hubiera una sola copia de los datos |
| Consistencia eventual | Las réplicas convergen si dejan de llegar escrituras |

Son conceptos distintos que comparten palabra. El teorema CAP afirma que, ante una **partición de red**, un sistema replicado debe elegir entre **consistencia** (linealizable) y **disponibilidad**. Aplicado a las bases relacionales replicadas:

- Una configuración con **réplica síncrona** que se niega a confirmar si la réplica no responde (Maximum Protection, `synchronous_commit` con réplica síncrona obligatoria) elige **consistencia**.
- Una configuración **asíncrona** o que degrada a asíncrona (Maximum Availability) elige **disponibilidad**, aceptando una posible pérdida.
- Las lecturas en **réplicas asíncronas** no son linealizables: pueden devolver datos antiguos ([S11D1](S11D1_TRANSACCIONES.md), sección 4.5).

Las bases relacionales **distribuidas** modernas (sistemas compatibles con PostgreSQL como CockroachDB o YugabyteDB, Oracle Globally Distributed Database / Sharding, Oracle RAC dentro de un clúster) implementan transacciones ACID sobre varios nodos con protocolos de consenso o confirmación distribuida, a costa de latencia.

### 5.5. Resumen de qué puede romper cada propiedad

| Propiedad | Se debilita o rompe con... |
| --- | --- |
| Atomicidad | Autocommit en operaciones de varias sentencias; DDL de Oracle en medio de una transacción; transacciones de negocio repartidas entre varias transacciones de base de datos sin compensación |
| Consistencia | Restricciones no declaradas, deshabilitadas o no validadas; reglas entre filas con aislamiento insuficiente; disparadores desactivados durante cargas |
| Aislamiento | Niveles de aislamiento bajos con reglas entre filas; lecturas en réplicas asíncronas |
| Durabilidad | `fsync = off`; cachés de escritura sin batería o discos que ignoran el vaciado; `synchronous_commit = off` / `COMMIT NOWAIT` (pérdida acotada); `UNLOGGED`/`NOLOGGING`; réplicas asíncronas en una conmutación por error; un solo miembro de redo o un solo controlfile |

---

## 6. Ejemplos ilustrativos

### 6.1. Error dentro de una transacción: PostgreSQL frente a Oracle

```sql
-- PostgreSQL
BEGIN;
INSERT INTO cuenta (cuenta_id, saldo) VALUES (1, 100);
INSERT INTO cuenta (cuenta_id, saldo) VALUES (1, 200);   -- ERROR: duplicate key value violates unique constraint
INSERT INTO cuenta (cuenta_id, saldo) VALUES (2, 300);   -- ERROR: current transaction is aborted, commands ignored ...
COMMIT;                                                   -- ROLLBACK (el COMMIT se convierte en reversión)
SELECT count(*) FROM cuenta WHERE cuenta_id IN (1, 2);    -- 0
```

```sql
-- Oracle
INSERT INTO cuenta (cuenta_id, saldo) VALUES (1, 100);
INSERT INTO cuenta (cuenta_id, saldo) VALUES (1, 200);   -- ORA-00001: unique constraint violated (solo se deshace esta sentencia)
INSERT INTO cuenta (cuenta_id, saldo) VALUES (2, 300);   -- correcto
COMMIT;
SELECT COUNT(*) FROM cuenta WHERE cuenta_id IN (1, 2);    -- 2
```

La misma secuencia de sentencias produce resultados distintos: en Oracle, la aplicación debe decidir explícitamente si revierte tras un error; en PostgreSQL, la transacción entera está perdida salvo que se use un savepoint.

### 6.2. DDL transaccional en PostgreSQL

```sql
BEGIN;
ALTER TABLE pedido ADD COLUMN canal text;
UPDATE pedido SET canal = 'WEB' WHERE origen = 1;
CREATE INDEX pedido_canal_idx ON pedido (canal);
-- Se detecta un error en la migración
ROLLBACK;     -- la columna, los datos y el índice desaparecen
```

En Oracle, el `ALTER TABLE` habría confirmado inmediatamente y el `CREATE INDEX` también: el `ROLLBACK` solo revertiría el `UPDATE` intermedio.

### 6.3. Restricción única diferida para intercambiar valores

```sql
-- PostgreSQL
CREATE TABLE puesto (
    empleado_id int PRIMARY KEY,
    orden       int NOT NULL,
    CONSTRAINT puesto_orden_uk UNIQUE (orden) DEFERRABLE INITIALLY IMMEDIATE
);

BEGIN;
SET CONSTRAINTS puesto_orden_uk DEFERRED;
UPDATE puesto SET orden = 2 WHERE empleado_id = 10;   -- temporalmente, dos filas con orden 2
UPDATE puesto SET orden = 1 WHERE empleado_id = 20;
COMMIT;                                                -- la unicidad se comprueba aquí y se cumple
```

Sin la restricción diferible, el primer `UPDATE` fallaría. Oracle admite la misma técnica (`DEFERRABLE` y `SET CONSTRAINT ... DEFERRED`) y, además, para restricciones `CHECK` y `NOT NULL`.

### 6.4. Añadir una clave foránea sin bloquear la tabla durante la validación

```sql
-- PostgreSQL
ALTER TABLE linea_pedido
    ADD CONSTRAINT linea_pedido_fk FOREIGN KEY (pedido_id) REFERENCES pedido (pedido_id) NOT VALID;
-- Las filas nuevas ya se comprueban; las existentes todavía no
ALTER TABLE linea_pedido VALIDATE CONSTRAINT linea_pedido_fk;

-- Oracle
ALTER TABLE linea_pedido
    ADD CONSTRAINT linea_pedido_fk FOREIGN KEY (pedido_id) REFERENCES pedido (pedido_id) ENABLE NOVALIDATE;
ALTER TABLE linea_pedido MODIFY CONSTRAINT linea_pedido_fk ENABLE VALIDATE;
```

Mientras la restricción no esté validada, la base **no garantiza** que los datos existentes la cumplan.

### 6.5. Comprobar la configuración de durabilidad (PostgreSQL)

```sql
SELECT name, setting
FROM   pg_settings
WHERE  name IN ('fsync', 'synchronous_commit', 'full_page_writes', 'wal_sync_method',
                'data_checksums', 'synchronous_standby_names', 'archive_mode', 'wal_level');
```

```bash
# Latencia real de los métodos de sincronización en el volumen del WAL
pg_test_fsync -f /pgwal/test_fsync.out
```

`fsync` y `full_page_writes` deben estar en `on` en producción; `data_checksums` indica si el clúster detecta corrupción de páginas.

### 6.6. Comprobar la configuración de durabilidad (Oracle)

```sql
SELECT log_mode, force_logging, protection_mode, protection_level FROM v$database;

SELECT group#, COUNT(*) AS miembros FROM v$logfile GROUP BY group# ORDER BY group#;

SELECT name FROM v$controlfile;

SELECT name, value FROM v$parameter
WHERE  name IN ('commit_wait', 'commit_logging', 'db_block_checksum', 'db_block_checking',
                'db_lost_write_protect', 'fast_start_mttr_target');

-- Archivos de datos con operaciones NOLOGGING posteriores a la última copia (comparar con la fecha de la copia)
SELECT file#, name, unrecoverable_change#, unrecoverable_time
FROM   v$datafile
WHERE  unrecoverable_time IS NOT NULL;
```

Una base de producción debería estar en `ARCHIVELOG`, con `FORCE_LOGGING = YES` si tiene standby, al menos dos miembros por grupo de redo y varios controlfiles en discos distintos.

### 6.7. Durabilidad relajada solo donde se acepta

```sql
-- PostgreSQL: registro de eventos de navegación, donde perder el último segundo es aceptable
BEGIN;
SET LOCAL synchronous_commit = off;
INSERT INTO evento_web (sesion_id, url, momento) VALUES (...);
COMMIT;

-- Tabla de trabajo de una carga que puede repetirse desde el origen
CREATE UNLOGGED TABLE carga_staging (LIKE pedido INCLUDING DEFAULTS);
```

La relajación afecta solo a la transacción o a la tabla que lo necesita; el resto de la base mantiene la durabilidad completa.

### 6.8. Mensajes de la recuperación tras una caída (ilustrativo)

```text
# PostgreSQL
LOG:  database system was interrupted; last known up at 2026-12-10 22:14:03 UTC
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 3A/7C0012F8
LOG:  redo done at 3A/9E4F1B20 system usage: CPU: user: 2.41 s ... elapsed: 6.88 s
LOG:  checkpoint starting: end-of-recovery immediate wait
LOG:  database system is ready to accept connections

# Oracle (alert.log)
Beginning crash recovery of 1 threads
Started redo scan
Completed redo scan
Started redo application at Thread 1: logseq 4521, block 18233
Completed redo application of 512.37MB
Completed crash recovery at Thread 1: RBA 4523.90211.16, nab 90211, scn 0x000000001a2b3c4d
...
SMON: enabling tx recovery
```

En ambos casos, la cantidad de registro a reproducir (y por tanto el tiempo de recuperación) depende de la distancia desde el último *checkpoint*.

---

## 7. Enfoque profesional DBA

- **Conocer qué mecanismo implementa cada propiedad** en cada motor y explicar sus diferencias a los equipos de desarrollo (error en una transacción, DDL transaccional, coste del `ROLLBACK`).
- **Verificar la durabilidad de extremo a extremo:** `fsync` y `full_page_writes` activados, sincronización real del almacenamiento (`pg_test_fsync`, cachés protegidas), redo y controlfiles multiplexados, `ARCHIVELOG` y `FORCE LOGGING` donde corresponda.
- **Activar la detección de corrupción:** sumas de verificación de datos en PostgreSQL (por defecto desde la 18; planificar su activación en clústeres antiguos), `DB_BLOCK_CHECKSUM` y protección ante escrituras perdidas en Oracle; validaciones periódicas (`amcheck`, `RMAN VALIDATE`).
- **Restringir la durabilidad relajada** (`synchronous_commit = off`, `COMMIT NOWAIT`, `UNLOGGED`, `NOLOGGING`) a los casos documentados en los que el negocio acepta la pérdida, y no usar nunca `fsync = off` en producción.
- **Alinear el RPO del negocio** con la replicación (síncrona o asíncrona) y los modos de protección, y explicar que la durabilidad del motor no protege ante la pérdida del servidor ni ante errores lógicos.
- **Declarar las reglas en la base** siempre que sea posible (restricciones validadas, `EXCLUDE`, claves foráneas), validar las que se crearon como no validadas y señalar las reglas entre filas que dependen del aislamiento.
- **Ajustar el compromiso entre *checkpoints* y tiempo de recuperación** (`max_wal_size`, `checkpoint_timeout`; `FAST_START_MTTR_TARGET`).
- **Tratar los errores de E/S del almacenamiento como incidentes graves**, entendiendo por qué el motor se detiene en lugar de continuar.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `fsync = off` en producción | Corrupción irrecuperable tras una caída del SO | Nunca en producción |
| `full_page_writes = off` sin escrituras atómicas garantizadas | Páginas rotas no reparables | Mantener `on`; `wal_compression` para reducir el volumen |
| Caché de escritura sin batería o discos que ignoran el vaciado | Pérdida de transacciones confirmadas | Hardware con protección ante cortes; `pg_test_fsync` |
| Clúster PostgreSQL sin sumas de verificación | Corrupción silenciosa no detectada | Activarlas (`initdb`, `pg_checksums`, o por defecto en 18) |
| Un solo miembro de redo o un solo controlfile | Pérdida de la base ante el fallo de un disco | Multiplexar en discos distintos |
| Base Oracle en `NOARCHIVELOG` | Solo recuperable hasta la última copia en frío | `ARCHIVELOG` |
| `NOLOGGING` sin `FORCE LOGGING` en una base con standby | Bloques corruptos en la standby y en restauraciones | `FORCE LOGGING`; nueva copia tras operaciones no registradas |
| Tablas `UNLOGGED` con datos importantes | Vaciado tras una caída; ausentes en réplicas | Solo para datos reconstruibles |
| `synchronous_commit = off` global | Pérdida de las últimas confirmaciones | Solo por transacción o rol, donde se acepta |
| Réplicas asíncronas con RPO = 0 exigido | Pérdida en la conmutación por error | Replicación síncrona |
| Restricciones `NOT VALID` / `NOVALIDATE` olvidadas | Datos existentes que violan la regla | Validar tras la carga |
| Reglas entre filas en lectura confirmada | Violaciones por concurrencia | Aislamiento serializable o bloqueos explícitos |
| Errores tras una sentencia fallida en PostgreSQL ignorados por la aplicación | Transacción perdida sin que la aplicación lo advierta | Gestionar el error; savepoints si se necesita continuar |
| Migraciones de esquema en Oracle con varios pasos | Esquema a medio migrar si falla | Scripts de reversión; EBR; pruebas |
| Reversión de transacciones enormes en Oracle | Horas de *rollback* tras cancelarlas | Lotes; estimar con `USED_UREC` antes de cancelar |
| *Checkpoints* muy espaciados | Recuperación larga tras una caída | Equilibrar `max_wal_size` / `FAST_START_MTTR_TARGET` con el RTO |
| `PANIC` por fallo de `fsync` | Indisponibilidad | Investigar el almacenamiento; no forzar `data_sync_retry` |

---

## 9. Resumen conceptual

- ACID es un conjunto de **mecanismos concretos** cuyas garantías dependen de la configuración, del almacenamiento y de la aplicación.
- **Atomicidad:** PostgreSQL la logra **sin undo** (versiones de fila y estado en `pg_xact`; `ROLLBACK` instantáneo, limpieza posterior con `VACUUM`); Oracle, con **undo** (reversión proporcional al trabajo hecho). Tras un error, PostgreSQL **aborta la transacción**; Oracle solo **revierte la sentencia**. PostgreSQL tiene **DDL transaccional**; en Oracle el DDL **confirma implícitamente**.
- **Consistencia:** la base hace cumplir las **reglas declaradas**; las restricciones pueden ser inmediatas, **diferidas** (en PostgreSQL solo `UNIQUE`, PK, FK y `EXCLUDE`; en Oracle todas) o **no validadas** (`NOT VALID`, `NOVALIDATE`). Las reglas entre filas dependen del aislamiento y de la aplicación. La "C" de ACID no es la "C" de CAP.
- **Aislamiento:** MVCC, bloqueos y, en PostgreSQL, SSI; se estudia en los días siguientes.
- **Durabilidad:** regla de **escritura anticipada** (WAL/redo sincronizado antes de responder al `COMMIT`), **recuperación** reproduciendo el registro desde el último *checkpoint* (PostgreSQL sin fase de deshacer; Oracle con *roll forward* y después *roll back* con undo).
- **`full_page_writes`** protege a PostgreSQL de las **páginas rotas**; las **sumas de verificación** detectan la corrupción silenciosa; desde el "*fsyncgate*", un fallo de `fsync` provoca `PANIC`.
- La durabilidad atraviesa una **cadena de confianza** (SO, sistema de archivos, controladora, discos, hipervisor) que debe respetar la sincronización.
- La durabilidad es **configurable**: `synchronous_commit` y `COMMIT NOWAIT` pueden perder confirmaciones recientes sin corromper; `fsync = off` puede corromper; `UNLOGGED` y `NOLOGGING` renuncian a la durabilidad o recuperabilidad de esos datos (`FORCE LOGGING` lo impide en Oracle).
- Durabilidad no es **recuperabilidad**: la pérdida de medios, del servidor o los errores lógicos requieren copias, archivado y réplicas; las réplicas **asíncronas** pueden perder transacciones confirmadas en una conmutación por error.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
- [PostgreSQL — Reliability (cachés de escritura y sincronización)](https://www.postgresql.org/docs/current/wal-reliability.html)
- [PostgreSQL — Data Checksums](https://www.postgresql.org/docs/current/checksums.html)
- [PostgreSQL — WAL Configuration (`fsync`, `synchronous_commit`, `full_page_writes`, `wal_sync_method`, `data_sync_retry`)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [PostgreSQL — SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html)
- [PostgreSQL — ALTER TABLE (`NOT VALID`, `VALIDATE CONSTRAINT`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — CREATE TABLE (`UNLOGGED`, `DEFERRABLE`)](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL — pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html)
- [PostgreSQL — pg_checksums](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [PostgreSQL — amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [PostgreSQL Wiki — Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors)

### Oracle Database

- [Oracle Database 19c — Concepts: Transactions (atomicidad de sentencia)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Concepts: Data Integrity (restricciones diferidas y `NOVALIDATE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-integrity.html)
- [Oracle Database 19c — Concepts: Oracle Database Instance (recuperación de la instancia)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/oracle-database-instance.html)
- [Oracle Database 19c — Administrator's Guide: Managing the Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-the-redo-log.html)
- [Oracle Database 19c — Administrator's Guide: Managing Control Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-control-files.html)
- [Oracle Database 19c — Performance Tuning Guide: Tuning Instance Recovery Performance (`FAST_START_MTTR_TARGET`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Reference: `COMMIT_WAIT`, `COMMIT_LOGGING`, `DB_BLOCK_CHECKSUM`, `DB_LOST_WRITE_PROTECT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Backup and Recovery User's Guide: Block Media Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Data Guard 19c — Concepts and Administration: Data Guard Protection Modes](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/oracle-data-guard-protection-modes.html)

### Conceptos generales

- [Jim Gray y Andreas Reuter — *Transaction Processing: Concepts and Techniques* (Morgan Kaufmann, 1992)](https://www.sciencedirect.com/book/9780080519555/transaction-processing)
- [Theo Härder y Andreas Reuter — *Principles of Transaction-Oriented Database Recovery* (ACM Computing Surveys, 1983)](https://dl.acm.org/doi/10.1145/289.291)
