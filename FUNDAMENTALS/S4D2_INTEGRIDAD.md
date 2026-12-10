# Integridad de datos

> **Alcance de este documento:** la sintaxis de claves y restricciones, sus estados en Oracle (`ENABLE`/`DISABLE`, `VALIDATE`/`NOVALIDATE`) y las restricciones diferibles ya se presentaron en [S2D4](S2D4_CLAVES_RESTRICCIONES.md); el detalle de cada tipo de restricción se desarrolla en [S4D4](S4D4_RESTRICCIONES.md), y las transacciones en [S4D5](S4D5_TRANSACCIONES_BASICAS.md). Este documento estudia la **integridad como propiedad global de una base de datos**: qué significa que los datos sean íntegros, en qué niveles puede romperse (lógico, transaccional y físico), qué mecanismos usan **PostgreSQL** (versión de referencia: 17, con notas sobre la 18) y **Oracle Database** (versiones de referencia: 19c y 23ai/26ai) para protegerla, y cómo la supervisa un DBA en producción. Los tipos de datos, primera barrera de integridad, se vieron en [S4D1](S4D1_TIPOS_DATOS.md).

---

## 1. Introducción

La **integridad de datos** es la propiedad por la cual los datos almacenados son **correctos, completos, consistentes entre sí y fieles a la realidad que representan**, y se mantienen así a lo largo del tiempo, a pesar de los errores de aplicación, de los accesos concurrentes, de las fallas de hardware y de las operaciones de mantenimiento.

No es un mecanismo único sino un **objetivo** que se consigue combinando varios mecanismos en distintas capas:

- El **modelo de datos** define qué es un dato válido (entidades, relaciones, dominios).
- Los **tipos de datos y las restricciones** hacen que el motor rechace lo inválido.
- Las **transacciones** garantizan que los cambios se apliquen completos o no se apliquen.
- El **control de concurrencia** impide que operaciones simultáneas dejen los datos en un estado incoherente.
- Los **mecanismos físicos** (registro de transacciones, sumas de verificación, escritura segura de páginas) protegen los bytes en disco.
- Los **procesos operativos** del DBA (verificación, backup, monitoreo) detectan y reparan lo que los mecanismos anteriores no evitaron.

Para un DBA, la integridad es la responsabilidad más básica del rol, estudiada como uno de sus pilares en [S1D1](S1D1_ROLDBA.md). Una base de datos lenta es un problema; una base de datos con datos incorrectos es un problema **de negocio, legal y de confianza**: facturas mal calculadas, inventario fantasma, historiales clínicos asociados al paciente equivocado. Además, la pérdida de integridad suele ser **silenciosa**: el sistema sigue funcionando mientras los datos se degradan, y cuando se detecta, los backups recientes también pueden contener el error.

---

## 2. Fundamentos y conceptos

### 2.1. Integridad, validez, exactitud y calidad

Son conceptos relacionados pero distintos, y conviene no confundirlos:

| Concepto | Pregunta que responde | ¿Puede garantizarlo el motor? |
| --- | --- | --- |
| **Validez** | ¿El valor pertenece al dominio permitido? | Sí (tipos, `CHECK`, `NOT NULL`) |
| **Consistencia** | ¿Los datos son coherentes entre sí? | En gran parte (claves foráneas, transacciones) |
| **Exactitud** | ¿El valor coincide con la realidad? | No: una fecha de nacimiento válida puede ser la equivocada |
| **Calidad de datos** | ¿Son los datos aptos para su uso (completos, actuales, sin duplicados semánticos)? | Solo parcialmente; es una disciplina de gestión |

El motor puede garantizar **validez** y **consistencia**. No puede garantizar que un dato válido sea **verdadero**. La integridad que estudia el DBA es la que el sistema puede **hacer cumplir** y **verificar**.

### 2.2. Clasificación de la integridad

Una clasificación útil distingue tres niveles, de lo más conceptual a lo más físico:

| Nivel | Qué protege | Amenazas típicas | Mecanismos principales |
| --- | --- | --- | --- |
| **Lógico** (o semántico) | Que los datos cumplan las reglas del modelo y del negocio | Errores de aplicación, cargas masivas, cambios manuales | Tipos, restricciones, triggers, diseño normalizado |
| **Transaccional** | Que los cambios sean atómicos y que la concurrencia no produzca estados incoherentes | Fallas a mitad de una operación, operaciones simultáneas | Transacciones ACID, bloqueos, MVCC, niveles de aislamiento |
| **Físico** | Que los bytes almacenados sean los que se escribieron | Fallas de disco, controladoras, memoria, bugs de software, escrituras incompletas | Registro de transacciones (WAL / redo), sumas de verificación, escritura segura de páginas, verificación de bloques |

### 2.3. Integridad lógica: las cuatro categorías clásicas

La teoría relacional clasifica las reglas de integridad lógica en cuatro categorías:

1. **Integridad de entidad:** cada fila es identificable de forma única. Ninguna columna de la clave primaria puede ser NULL y no puede haber dos filas con la misma clave.
2. **Integridad referencial:** toda referencia apunta a algo que existe. Una clave foránea debe coincidir con una clave existente en la tabla referenciada, o ser NULL si el modelo lo permite. Una fila que apunta a algo inexistente se llama **huérfana**.
3. **Integridad de dominio:** cada valor pertenece al conjunto de valores permitidos para ese atributo (tipo, rango, formato, lista de valores).
4. **Integridad definida por el usuario o de negocio:** reglas propias de la organización que no encajan en las anteriores: "un pedido no puede facturarse antes de despacharse", "la suma de los porcentajes de distribución debe ser 100", "un empleado no puede ser su propio jefe".

Las tres primeras se implementan directamente con mecanismos declarativos del motor. La cuarta es la más difícil: algunas reglas se expresan con `CHECK`, otras requieren triggers, procedimientos o validaciones en la aplicación.

### 2.4. Integridad declarativa frente a procedimental

- **Declarativa:** se **describe la regla** y el motor se encarga de cumplirla en cada operación (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `NOT NULL`). Es fiable, visible en el diccionario de datos, aprovechable por el optimizador y difícil de eludir.
- **Procedimental:** se **programa la verificación** (triggers, procedimientos almacenados, código de aplicación). Es flexible, pero depende de que el código sea correcto en todos los casos, incluida la concurrencia, y de que no exista otro camino para modificar los datos.

**Regla profesional:** usar siempre el mecanismo declarativo cuando exista; recurrir al procedimental solo para reglas que no se pueden declarar.

### 2.5. El principio de "la base de datos como última línea de defensa"

Es habitual que las aplicaciones validen los datos antes de enviarlos. Eso mejora la experiencia de usuario, pero **no sustituye** a la integridad en la base de datos, porque:

- Una base de datos empresarial tiene **muchos clientes**: varias aplicaciones, procesos ETL, integraciones, scripts de soporte, consolas de administración. Basta que uno no valide.
- La validación en la aplicación sufre **condiciones de carrera**: dos sesiones comprueban "no existe" al mismo tiempo y ambas insertan (ver sección 5.3).
- Las aplicaciones **cambian y se reescriben**; los datos permanecen durante décadas.

La base de datos es el único punto por el que pasan **todas** las modificaciones. Por eso es el lugar donde las reglas esenciales deben hacerse cumplir.

### 2.6. Relación entre integridad y ACID

Las propiedades **ACID** de una transacción (que se desarrollarán en [S4D5](S4D5_TRANSACCIONES_BASICAS.md)) sostienen la integridad:

- **Atomicidad:** un cambio que afecta a varias filas o tablas se aplica completo o no se aplica; no quedan estados intermedios.
- **Consistencia:** una transacción lleva la base de un estado válido a otro estado válido, según las reglas declaradas. Es la "C" que conecta ACID con las restricciones.
- **Aislamiento:** las transacciones concurrentes no ven ni producen estados intermedios incoherentes, según el nivel de aislamiento.
- **Durabilidad:** lo confirmado sobrevive a una caída; es la base de la integridad física.

Matiz importante: la "C" de ACID **no la garantiza el motor por sí solo**. El motor garantiza que se cumplan las reglas **declaradas**; si una regla de negocio no está declarada ni programada, una transacción puede confirmarse dejando datos lógicamente incorrectos.

---

## 3. Arquitectura y componentes

Esta sección ubica los componentes que participan en la integridad dentro de la arquitectura de cada motor.

### 3.1. Mapa de mecanismos por nivel y por motor

| Nivel | Mecanismo general | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| Lógico | Tipos de datos | Sistema de tipos estricto, dominios | Tipos nativos, dominios de uso (23ai) |
| Lógico | Restricciones declarativas | `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `EXCLUDE` | `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` |
| Lógico | Reglas procedimentales | Triggers en PL/pgSQL u otros lenguajes | Triggers en PL/SQL |
| Transaccional | Atomicidad y recuperación | WAL (*Write-Ahead Log*) | Redo log + undo |
| Transaccional | Concurrencia | MVCC con versiones de fila en la tabla + bloqueos | MVCC con undo + bloqueos de fila y de tabla (TM) |
| Físico | Detección de corrupción en bloque | *Data checksums* | `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING` |
| Físico | Protección ante escrituras parciales | `full_page_writes` | Verificación del bloque + recuperación de medios a nivel de bloque |
| Físico | Escrituras perdidas | Sin mecanismo específico integrado | `DB_LOST_WRITE_PROTECT` (con Data Guard) |
| Verificación | Herramientas de comprobación | `amcheck`, `pg_amcheck`, `pg_checksums` | `RMAN VALIDATE`, `DBVERIFY`, `ANALYZE ... VALIDATE STRUCTURE`, `DBMS_REPAIR` |

### 3.2. Componentes de integridad lógica

- **Diccionario de datos:** almacena la definición de cada regla. En PostgreSQL, el catálogo `pg_constraint` (y `pg_trigger` para triggers); en Oracle, `DBA_CONSTRAINTS`, `DBA_CONS_COLUMNS` y `DBA_TRIGGERS`. Si una regla no está en el diccionario, el motor no la conoce.
- **Índices de soporte:** `PRIMARY KEY` y `UNIQUE` necesitan un índice para comprobar duplicados de forma eficiente. PostgreSQL crea siempre un índice único; Oracle crea o **reutiliza** un índice (que puede ser incluso no único, por ejemplo para restricciones diferibles).
- **Ejecutor de sentencias:** en cada `INSERT`, `UPDATE`, `DELETE` o `MERGE`, evalúa las restricciones que afectan a las filas modificadas.
- **Triggers:** código que el motor ejecuta automáticamente antes o después de un evento.

### 3.3. Componentes de integridad transaccional

- **Registro de transacciones:** WAL en PostgreSQL; redo log en Oracle. Registra los cambios **antes** de escribirlos en los archivos de datos (principio *write-ahead*), lo que permite rehacer lo confirmado tras una caída.
- **Información de deshacer:** en PostgreSQL, las versiones anteriores de las filas permanecen en la propia tabla hasta que `VACUUM` las limpia; en Oracle, se guardan en el **tablespace de undo**. Ambas permiten revertir transacciones no confirmadas y ofrecer lecturas consistentes.
- **Gestor de bloqueos:** coordina el acceso concurrente a filas y objetos.

La arquitectura de WAL, redo y undo se estudió en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D2](S3D2_ORACLE_ARQUITECTURA.md).

### 3.4. Componentes de integridad física

- **Sumas de verificación de bloque** (*checksums*): un valor calculado a partir del contenido de la página o bloque y guardado en su cabecera. Al leer, se recalcula y se compara; si no coincide, el bloque está corrupto.
- **Protección ante páginas parcialmente escritas** (*torn pages*): el sistema operativo escribe en unidades más pequeñas que la página del motor (por ejemplo, 4 KB frente a 8 KB); una caída a mitad de la escritura deja una página mitad nueva y mitad vieja.
- **Herramientas de verificación:** leen estructuras completas (tablas, índices, archivos) buscando inconsistencias.
- **Backups y su validación:** un backup que contiene bloques corruptos no sirve para recuperar la integridad.

---

## 4. Funcionamiento interno

### 4.1. Evaluación de restricciones durante una escritura

De forma general, al ejecutar una modificación sobre una fila, el motor sigue esta secuencia:

1. **Triggers `BEFORE` de fila:** pueden modificar o rechazar la fila.
2. **Verificación de dominio:** `NOT NULL` y `CHECK`, evaluados sobre la fila individual.
3. **Escritura de la fila y del índice**, donde se comprueba la unicidad (`PRIMARY KEY`, `UNIQUE`).
4. **Verificación referencial:** existencia del padre al insertar o modificar un hijo; acción sobre los hijos al borrar o modificar un padre.
5. **Triggers `AFTER`.**
6. Si cualquier paso falla, la **sentencia completa** se revierte (no solo la fila), y la transacción queda a disposición de la aplicación para continuar o revertir.

Las restricciones **diferibles** (`DEFERRABLE INITIALLY DEFERRED`) trasladan la verificación del paso 3 o 4 al momento del `COMMIT`.

El orden exacto y algunos detalles varían por motor: por ejemplo, en PostgreSQL las claves foráneas se implementan como triggers internos que se disparan al final de la sentencia.

### 4.2. Cómo se implementa la integridad referencial

#### PostgreSQL: triggers internos de integridad referencial

En PostgreSQL, cada `FOREIGN KEY` se implementa mediante **triggers de sistema** (funciones internas `RI_FKey_*`) creados automáticamente en ambas tablas: en la tabla hija, para comprobar que el padre existe al insertar o modificar; en la tabla padre, para aplicar la acción (`NO ACTION`, `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`) al borrar o modificar. Son visibles en `pg_trigger` con `tgisinternal = true`.

Al insertar una fila hija, el trigger busca la fila padre y la bloquea con un **bloqueo de fila `FOR KEY SHARE`**. Ese bloqueo impide que otra transacción borre el padre o cambie su clave mientras la inserción del hijo no termine, pero **no impide** actualizar columnas del padre que no forman parte de la clave. Así se evita la condición de carrera "inserto un hijo mientras otro borra el padre" sin bloquear innecesariamente.

#### Oracle Database: verificación integrada en el motor

En Oracle, la integridad referencial está integrada en el motor de ejecución (no como triggers visibles). Su aspecto operativo más importante es la relación con los **bloqueos de tabla (TM)**:

- Cuando se borra una fila padre o se modifica su clave primaria, Oracle debe comprobar que no existan hijos.
- Si la columna de clave foránea de la tabla hija **tiene un índice**, Oracle localiza los hijos con ese índice y solo bloquea lo necesario.
- Si **no tiene índice**, Oracle toma un **bloqueo de tabla compartido sobre toda la tabla hija** durante la operación, lo que bloquea las modificaciones concurrentes de esa tabla y puede provocar esperas y bloqueos mutuos (*deadlocks*) graves en sistemas OLTP.

Por eso, en Oracle, **indexar las claves foráneas** es una práctica casi obligatoria cuando el padre recibe borrados o modificaciones de clave. En PostgreSQL no existe el bloqueo de tabla completo, pero sin índice en la clave foránea cada borrado de un padre obliga a **recorrer la tabla hija completa**, con el mismo efecto en rendimiento.

### 4.3. Integridad transaccional: qué pasa ante una caída

Supongamos una transferencia bancaria que debita una cuenta y acredita otra en una sola transacción, y el servidor se apaga a mitad de camino:

1. Antes de modificar las páginas de datos en memoria, el motor escribe los cambios en el **registro de transacciones** (WAL / redo).
2. En el `COMMIT`, el registro se fuerza a disco (`fsync`). Solo entonces se informa éxito al cliente.
3. Las páginas de datos modificadas se escriben a disco **más tarde**, de forma asíncrona (checkpoint, procesos de escritura).
4. Tras la caída, al arrancar, el motor ejecuta la **recuperación de instancia**:
   - **Rehace** (*redo / roll forward*) todo lo registrado, incluidos los cambios confirmados que no llegaron a los archivos de datos.
   - **Deshace** o **ignora** los cambios de transacciones que no confirmaron. En Oracle, se aplica el undo (*rollback*); en PostgreSQL, las versiones de fila creadas por transacciones no confirmadas quedan invisibles por el registro de estado de transacciones (`pg_xact`) y luego `VACUUM` las elimina.
5. Resultado: o ambas cuentas reflejan la transferencia, o ninguna. Nunca solo una.

Si un parámetro como `fsync = off` (PostgreSQL) desactiva la escritura forzada a disco, el paso 2 deja de ser cierto y una caída puede **corromper la base**, no solo perder transacciones recientes. Distinto es `synchronous_commit = off`, que puede perder las últimas transacciones confirmadas pero **no corrompe** la base.

### 4.4. Integridad física: detección de corrupción

#### PostgreSQL

- **Data checksums:** cuando están habilitados, cada página de 8 KB guarda una suma de verificación de 16 bits en su cabecera. Se calcula al escribir la página y se comprueba al leerla desde disco; si no coincide, la lectura falla con un error de verificación. Se habilitan al crear el clúster (`initdb --data-checksums`) o después, con el clúster detenido, mediante `pg_checksums --enable`. **Desde PostgreSQL 18, `initdb` habilita los checksums por defecto**; en versiones anteriores había que pedirlos expresamente.
- **`full_page_writes`** (activado por defecto): la primera vez que una página se modifica después de cada checkpoint, se escribe **la página completa** en el WAL. Si una caída deja una página parcialmente escrita, la recuperación la reconstruye a partir de esa imagen completa. Desactivarlo expone la base a páginas corruptas tras una caída.
- **`amcheck` / `pg_amcheck`:** verifican la coherencia lógica de índices B-tree (orden de las claves, estructura) y, desde la versión 14, de las tablas. Detectan corrupción que los checksums no ven, como índices que ya no corresponden a la tabla.
- La vista `pg_stat_database` incluye las columnas `checksum_failures` y `checksum_last_failure`.

#### Oracle Database

- **`DB_BLOCK_CHECKSUM`** (por defecto `TYPICAL`): cada bloque recibe una suma de verificación al escribirse y se comprueba al leerse. Con `FULL` también se verifica en memoria antes de escribir.
- **`DB_BLOCK_CHECKING`** (por defecto `FALSE`, salvo para el tablespace `SYSTEM`): verifica la **coherencia lógica interna** del bloque (cabeceras, espacio libre, entradas de fila) cada vez que se modifica. Detecta corrupción lógica antes de que llegue a disco, con un costo de CPU que crece con el nivel elegido (`LOW`, `MEDIUM`, `FULL`).
- **`DB_LOST_WRITE_PROTECT`:** detecta **escrituras perdidas** (*lost writes*): el almacenamiento confirma una escritura que en realidad nunca hizo, y el bloque queda con una versión anterior pero válida, invisible para los checksums. Es más eficaz combinado con una base standby de Data Guard.
- **`DB_ULTRA_SAFE`:** parámetro que ajusta de forma conjunta los tres anteriores.
- **Detección y registro:** los bloques corruptos detectados se registran en `V$DATABASE_BLOCK_CORRUPTION` y en el *alert log* (error típico: `ORA-01578`).
- **Reparación:** RMAN puede recuperar **bloques individuales** (*block media recovery*) a partir de backups y del redo archivado, sin restaurar el archivo completo. Con Active Data Guard, la reparación puede ser automática a partir de la standby.

### 4.5. Corrupción lógica frente a corrupción física

| Tipo | Qué es | Ejemplo | Cómo se detecta |
| --- | --- | --- | --- |
| **Física** (o de medio) | Los bytes del bloque no son los que se escribieron | Sector defectuoso, escritura parcial | Checksums, lectura del bloque |
| **Lógica del bloque** | El bloque tiene un checksum correcto pero su estructura interna es incoherente | Un bug escribe una cabecera inválida | `DB_BLOCK_CHECKING`, `amcheck`, `DBVERIFY` |
| **Lógica entre estructuras** | Cada bloque está bien, pero las estructuras no coinciden entre sí | Un índice apunta a filas que no existen | `amcheck` (heap + índice), `ANALYZE ... VALIDATE STRUCTURE CASCADE` |
| **Lógica de datos** | Las estructuras están bien, pero los datos violan reglas | Pedidos huérfanos cargados con restricciones deshabilitadas | Consultas de validación, re-validación de restricciones |

Un checksum correcto **no** demuestra que el dato sea correcto: solo que el bloque no cambió desde que se escribió.

---

## 5. Conceptos técnicos importantes

### 5.1. Restricciones confiables y no confiables

Una restricción solo protege la integridad si el motor **sabe que todas las filas la cumplen**:

- **PostgreSQL:** una restricción creada con `NOT VALID` se aplica a las filas nuevas pero no se ha comprobado sobre las existentes (columna `convalidated = false` en `pg_constraint`). Hasta ejecutar `VALIDATE CONSTRAINT`, la tabla puede contener filas que la incumplen. PostgreSQL 18 amplía `NOT VALID` a las restricciones `NOT NULL`.
- **Oracle Database:** combina los estados `ENABLE`/`DISABLE` (si se aplica a las filas nuevas) y `VALIDATE`/`NOVALIDATE` (si se garantizó sobre las existentes). Además existe `RELY`: el DBA **declara** que la restricción se cumple sin que Oracle la verifique, lo que permite al optimizador usarla (por ejemplo, para reescritura de consultas en data warehouses). Si la afirmación es falsa, las consultas pueden devolver **resultados incorrectos**.

Una restricción en estado no validado o en `RELY` es una **promesa**, no una garantía. El DBA debe saber cuáles existen y por qué.

### 5.2. Las restricciones ayudan al optimizador

Las restricciones no solo protegen: también informan al optimizador. Por ejemplo, si una clave foránea es `NOT NULL` y está validada, el optimizador puede **eliminar un join** innecesario hacia la tabla padre (*join elimination*, característica de Oracle; PostgreSQL elimina joins en casos más limitados, como `LEFT JOIN` hacia una clave única sin columnas usadas). Las restricciones `CHECK` permiten descartar particiones o evitar lecturas (*constraint exclusion* en PostgreSQL). Eliminar restricciones "por rendimiento" puede, paradójicamente, empeorar los planes de ejecución.

### 5.3. Integridad y concurrencia: condiciones de carrera

Una regla verificada con "consultar y luego escribir" no es segura bajo concurrencia:

```text
Sesión A: SELECT ... WHERE correo = 'x@y.com';  -- no existe
Sesión B: SELECT ... WHERE correo = 'x@y.com';  -- no existe
Sesión A: INSERT ... 'x@y.com';  COMMIT;
Sesión B: INSERT ... 'x@y.com';  COMMIT;         -- duplicado
```

Con MVCC, cada sesión ve una foto consistente que no incluye los cambios no confirmados de la otra, por lo que **ninguna lectura previa** detecta el conflicto. Las soluciones fiables son:

- **Restricciones declarativas** (`UNIQUE`): el índice único serializa las inserciones conflictivas; la segunda falla o espera.
- **Bloqueos explícitos** (`SELECT ... FOR UPDATE`, bloqueos de aplicación) en reglas que no pueden declararse.
- **Nivel de aislamiento `SERIALIZABLE`**: en PostgreSQL, implementado como *Serializable Snapshot Isolation* (SSI), detecta estas anomalías y aborta una de las transacciones. El `SERIALIZABLE` de Oracle es en realidad aislamiento de instantánea (*snapshot isolation*) y **no** detecta todas las anomalías de este tipo (por ejemplo, el *write skew*).

Lo mismo aplica a los **triggers** que validan reglas entre filas (por ejemplo, "no más de 3 préstamos activos por socio"): sin bloqueos explícitos o aislamiento serializable, dos sesiones concurrentes pueden pasar la validación a la vez.

### 5.4. Reglas que abarcan varias filas o tablas

Las restricciones `CHECK` en ambos motores solo evalúan **la fila actual**; no pueden consultar otras filas ni otras tablas. Para reglas más amplias:

- **PostgreSQL:** las **restricciones de exclusión** (`EXCLUDE USING gist`) garantizan, por ejemplo, que dos reservas de la misma sala no se solapen en el tiempo, algo imposible con `UNIQUE`. Para el resto, triggers con bloqueos adecuados.
- **Oracle Database:** triggers, vistas materializadas con `REFRESH FAST ON COMMIT` y una restricción sobre ellas (técnica avanzada), o validación en procedimientos con bloqueos. Las versiones recientes de Oracle AI Database 26ai incorporan **aserciones SQL** (`CREATE ASSERTION`, definidas por el estándar SQL desde hace décadas pero raramente implementadas); hay que comprobar su disponibilidad en la versión concreta. PostgreSQL no implementa aserciones.

### 5.5. Acciones referenciales

Al borrar o modificar una fila padre referenciada, la clave foránea define qué ocurre con los hijos:

| Acción | Efecto | Riesgo |
| --- | --- | --- |
| `NO ACTION` (predeterminada) | Rechaza la operación si quedan hijos (verificable al final de la sentencia, o diferible) | Ninguno; es la opción conservadora |
| `RESTRICT` | Rechaza inmediatamente, no diferible (PostgreSQL) | — |
| `CASCADE` | Borra o actualiza los hijos | Un `DELETE` de una fila puede borrar miles en cadena |
| `SET NULL` | Pone a NULL la clave de los hijos | Hijos sin padre "legítimos" que quizás el negocio no espera |
| `SET DEFAULT` | Asigna el valor por defecto (PostgreSQL) | El valor por defecto debe existir en el padre |

Oracle admite `ON DELETE CASCADE` y `ON DELETE SET NULL`; no tiene acciones `ON UPDATE` (las claves primarias, por diseño, no deberían cambiar). PostgreSQL admite todas las acciones tanto en `ON DELETE` como en `ON UPDATE`.

### 5.6. Deshabilitar la integridad para cargas masivas

En cargas de millones de filas, es habitual desactivar temporalmente restricciones o triggers para acelerar el proceso:

- **Oracle:** `ALTER TABLE ... DISABLE CONSTRAINT`, cargas *direct-path* (que omiten algunos mecanismos), y luego `ENABLE VALIDATE` (o `ENABLE NOVALIDATE` si no se quiere pagar la validación, asumiendo el riesgo).
- **PostgreSQL:** quitar y recrear restricciones, o crearlas `NOT VALID` y validarlas después. El parámetro `session_replication_role = replica` desactiva los triggers, **incluidos los de integridad referencial**, y está pensado para replicación, no para cargas de aplicación.

Toda desactivación debe terminar con una **re-validación** y quedar documentada; es el origen más frecuente de datos huérfanos en producción.

### 5.7. Integridad en backups y réplicas

- Un **backup físico** copia los bloques tal como están: si contienen corrupción, el backup también. Por eso hay que **validar** los backups (RMAN `VALIDATE`, `pg_verifybackup` en PostgreSQL 13+) y practicar restauraciones.
- Un **backup lógico** (`pg_dump`, Data Pump) relee las filas: suele **detectar** corrupción física al leer, pero no detecta corrupción lógica de datos.
- La **replicación física** (streaming en PostgreSQL, Data Guard en Oracle) replica los cambios del registro de transacciones; la corrupción del medio del primario no suele propagarse, lo que convierte a la standby en una fuente de reparación. La corrupción **lógica** (un `DELETE` erróneo), en cambio, se replica de inmediato. Contra eso protegen los backups con recuperación a un punto en el tiempo (*Point-In-Time Recovery*) y, en Oracle, Flashback.

---

## 6. Ejemplos ilustrativos

### 6.1. Las cuatro categorías de integridad lógica en un mismo diseño

```sql
-- PostgreSQL
CREATE TABLE socio (
    socio_id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,      -- integridad de entidad
    documento  VARCHAR(20) NOT NULL UNIQUE,                            -- entidad (clave alternativa)
    estado     VARCHAR(10) NOT NULL
               CHECK (estado IN ('ACTIVO','SUSPENDIDO','BAJA'))       -- integridad de dominio
);

CREATE TABLE prestamo (
    prestamo_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    socio_id         BIGINT NOT NULL REFERENCES socio (socio_id),     -- integridad referencial
    fecha_prestamo   DATE   NOT NULL,
    fecha_devolucion DATE,
    CHECK (fecha_devolucion IS NULL
           OR fecha_devolucion >= fecha_prestamo)                    -- regla de negocio entre columnas
);
```

Cada restricción corresponde a una categoría de la sección 2.3. La regla "un socio suspendido no puede recibir préstamos" **no** puede expresarse con un `CHECK`, porque depende de otra tabla: requiere un trigger o lógica con bloqueo adecuado.

### 6.2. Detectar claves foráneas sin índice (Oracle)

```sql
-- Columnas de clave foránea cuya primera columna no inicia ningún índice
SELECT c.table_name, c.constraint_name, cc.column_name
FROM   dba_constraints  c
JOIN   dba_cons_columns cc
       ON cc.owner = c.owner AND cc.constraint_name = c.constraint_name
WHERE  c.constraint_type = 'R'
AND    c.owner = 'VENTAS'
AND    cc.position = 1
AND    NOT EXISTS (
         SELECT 1 FROM dba_ind_columns ic
         WHERE  ic.table_owner     = c.owner
         AND    ic.table_name      = c.table_name
         AND    ic.column_name     = cc.column_name
         AND    ic.column_position = 1);
```

Consulta simplificada (no contempla claves compuestas completas) que ilustra cómo el DBA usa el diccionario de datos para localizar el riesgo de bloqueos de tabla descrito en la sección 4.2.

### 6.3. Restricciones no validadas o en `RELY`

```sql
-- PostgreSQL: restricciones que aún no se comprobaron sobre los datos existentes
SELECT conrelid::regclass AS tabla, conname, contype
FROM   pg_constraint
WHERE  NOT convalidated;
```

```sql
-- Oracle: restricciones deshabilitadas, no validadas o declaradas como RELY
SELECT owner, table_name, constraint_name, constraint_type, status, validated, rely
FROM   dba_constraints
WHERE  owner = 'VENTAS'
AND    (status = 'DISABLED' OR validated = 'NOT VALIDATED' OR rely = 'RELY');
```

Estas consultas permiten auditar qué reglas son promesas y cuáles son garantías (sección 5.1).

### 6.4. Restricción de exclusión (PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE reserva_sala (
    sala_id  INTEGER   NOT NULL,
    periodo  TSTZRANGE NOT NULL,
    EXCLUDE USING gist (sala_id WITH =, periodo WITH &&)
);
```

Garantiza que no existan dos reservas de la **misma sala** (`=`) con periodos que se **solapen** (`&&`). Es una regla entre filas que el motor hace cumplir de forma declarativa y segura bajo concurrencia.

### 6.5. Configuración de integridad física

```ini
# postgresql.conf — valores que protegen la integridad física (predeterminados)
fsync = on
full_page_writes = on
wal_log_hints = on            # requerido si se usan herramientas como pg_rewind sin checksums
```

```sql
-- PostgreSQL: ¿el clúster tiene checksums activos?
SHOW data_checksums;

-- Fallos de checksum detectados por base de datos
SELECT datname, checksum_failures, checksum_last_failure
FROM   pg_stat_database;
```

```sql
-- Oracle: parámetros de protección de bloques
SELECT name, value
FROM   v$parameter
WHERE  name IN ('db_block_checksum','db_block_checking','db_lost_write_protect');

-- Bloques corruptos registrados
SELECT file#, block#, blocks, corruption_type
FROM   v$database_block_corruption;
```

### 6.6. Verificación periódica de estructuras

```bash
# PostgreSQL: verificar tablas e índices B-tree de una base con amcheck
pg_amcheck --database=ventas --heapallindexed

# Oracle: validar físicamente y lógicamente la base con RMAN (sin hacer backup)
rman target / <<EOF
VALIDATE CHECK LOGICAL DATABASE;
EOF
```

Ambos comandos **solo leen y verifican**; registran lo que encuentran (RMAN lo deja en `V$DATABASE_BLOCK_CORRUPTION`). Se programan como tareas periódicas en producción.

---

## 7. Enfoque profesional DBA

- **Defender la integridad declarativa en las revisiones de diseño:** exigir claves primarias en todas las tablas, claves foráneas para todas las relaciones, `NOT NULL` donde el dato es obligatorio y `CHECK` para dominios cerrados. Resistir el argumento "la aplicación ya lo valida".
- **Indexar las claves foráneas** (especialmente en Oracle) cuando la tabla padre recibe borrados o cambios de clave, y revisarlo en cada cambio de esquema.
- **Auditar el estado de las restricciones:** inventario periódico de restricciones deshabilitadas, no validadas o `RELY`, con su justificación documentada.
- **Gobernar las cargas masivas:** definir el procedimiento de desactivación y re-validación de restricciones, y verificar que se completó.
- **Configurar la protección física desde el inicio:** checksums en PostgreSQL (en versiones anteriores a la 18, decidirlo al ejecutar `initdb`); en Oracle, evaluar `DB_BLOCK_CHECKING` y `DB_LOST_WRITE_PROTECT` según la criticidad y el costo de CPU aceptable. **Nunca** desactivar `fsync` ni `full_page_writes` en producción.
- **Monitorear corrupción:** alertas sobre `ORA-01578`, `ORA-01110`, errores de checksum en el log de PostgreSQL, `checksum_failures`, `V$DATABASE_BLOCK_CORRUPTION`.
- **Verificar periódicamente:** programar `RMAN VALIDATE`, `pg_amcheck` y la validación de backups (`pg_verifybackup`, restauraciones de prueba).
- **Tener un plan de reparación:** saber de antemano cómo recuperar un bloque (RMAN *block media recovery*), una tabla (PITR en otra instancia, Flashback) o una réplica. Antes de cualquier reparación, **preservar evidencia** (copia de los archivos afectados) y analizar la causa raíz (almacenamiento, memoria, firmware), porque la corrupción suele repetirse.
- **Entender la concurrencia:** reconocer cuándo una regla de negocio implementada en triggers o en la aplicación es vulnerable a condiciones de carrera y proponer el mecanismo correcto.
- **Separar integridad de exactitud:** comunicar a negocio qué garantiza la base de datos y qué depende de los procesos de captura y de calidad de datos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Integridad referencial solo en la aplicación | Filas huérfanas por scripts, ETL o errores de código | Claves foráneas declaradas en la base |
| Clave foránea sin índice (Oracle) | Bloqueos de tabla en la tabla hija, *deadlocks* | Indexar las claves foráneas |
| Clave foránea sin índice (PostgreSQL) | Recorridos completos de la tabla hija en cada borrado del padre | Indexar según el patrón de uso |
| `ON DELETE CASCADE` indiscriminado | Borrados masivos inesperados en cadena | Reservarlo para relaciones de composición reales |
| Restricciones `NOVALIDATE`, `NOT VALID` o `RELY` olvidadas | Datos inválidos y, con `RELY`, resultados de consulta incorrectos | Inventario y re-validación |
| Reglas de negocio en triggers sin bloqueo | Violaciones bajo concurrencia | Bloqueos explícitos o `SERIALIZABLE` (PostgreSQL) |
| `SERIALIZABLE` en Oracle asumido como serializable puro | Anomalías de tipo *write skew* no detectadas | Bloqueos explícitos para reglas entre filas |
| `fsync = off` o `full_page_writes = off` (PostgreSQL) | Corrupción tras una caída | Mantener activados en producción |
| Checksums no habilitados (PostgreSQL < 18) | Corrupción silenciosa no detectada | Habilitar al crear el clúster o con `pg_checksums` |
| `DB_BLOCK_CHECKING` en `FULL` (Oracle) | Sobrecosto de CPU apreciable | Evaluar el nivel según criticidad y pruebas |
| Escrituras perdidas en el almacenamiento | Bloques antiguos pero válidos, invisibles a los checksums | `DB_LOST_WRITE_PROTECT` con Data Guard (Oracle) |
| Backups no verificados | Backups con corrupción descubiertos durante una emergencia | Validación periódica y restauraciones de prueba |
| Corrupción lógica replicada | La standby recibe el mismo error | PITR, Flashback y retención adecuada de backups |
| Triggers de integridad desactivados con `session_replication_role` | Se omiten las claves foráneas | Uso restringido a procesos de replicación |
| Aserciones SQL | No existen en PostgreSQL; en Oracle dependen de la versión | Verificar la versión antes de diseñar con ellas |

---

## 9. Resumen conceptual

- La **integridad** es la propiedad de que los datos sean válidos, consistentes y protegidos a lo largo del tiempo. No es un mecanismo único, sino el resultado de varios mecanismos en distintas capas.
- Se protege en tres niveles: **lógico** (reglas del modelo y del negocio), **transaccional** (atomicidad y concurrencia) y **físico** (bytes correctos en disco).
- La integridad lógica clásica tiene cuatro categorías: **de entidad, referencial, de dominio y de negocio**.
- La integridad **declarativa** (restricciones) es preferible a la **procedimental** (triggers, código); la base de datos es la **última línea de defensa** porque es el único punto por el que pasan todas las modificaciones.
- El motor garantiza las reglas **declaradas**, no la exactitud de los datos ni las reglas que nadie definió.
- En **PostgreSQL**, las claves foráneas se implementan con triggers internos y bloqueos `FOR KEY SHARE`; en **Oracle**, una clave foránea **sin índice** provoca bloqueos de tabla en la tabla hija.
- Las comprobaciones de tipo "consultar y luego escribir" son vulnerables a **condiciones de carrera**; los índices únicos, los bloqueos explícitos y `SERIALIZABLE` (con sus diferencias por motor) son las defensas.
- La integridad transaccional descansa en el registro de transacciones (**WAL / redo**) y en la información de deshacer (**versiones de fila / undo**).
- La integridad física se protege con **checksums**, protección ante páginas parcialmente escritas (`full_page_writes`) y verificación de bloques (`DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`).
- Una restricción **no validada** o en `RELY` es una promesa, no una garantía.
- El DBA audita restricciones, configura la protección física, verifica periódicamente estructuras y backups, y tiene preparado un plan de reparación ante corrupción.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — `pg_constraint` catalog](https://www.postgresql.org/docs/current/catalog-pg-constraint.html)
- [PostgreSQL — Explicit Locking (row-level locks, `FOR KEY SHARE`)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL — Transaction Isolation (Serializable Snapshot Isolation)](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
- [PostgreSQL — Data Checksums](https://www.postgresql.org/docs/current/checksums.html)
- [PostgreSQL — `pg_checksums`](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [PostgreSQL — `amcheck`](https://www.postgresql.org/docs/current/amcheck.html)
- [PostgreSQL — `pg_amcheck`](https://www.postgresql.org/docs/current/app-pgamcheck.html)
- [PostgreSQL — `pg_verifybackup`](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
- [PostgreSQL — WAL configuration (`fsync`, `full_page_writes`)](https://www.postgresql.org/docs/current/runtime-config-wal.html)

### Oracle Database

- [Oracle Database 19c — Concepts: Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-integrity.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — SQL Language Reference: constraint clause](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/constraint.html)
- [Oracle Database 19c — Database Development Guide: Maintaining Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/constraints.html)
- [Oracle Database 19c — Reference: `DB_BLOCK_CHECKSUM`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DB_BLOCK_CHECKSUM.html)
- [Oracle Database 19c — Reference: `DB_BLOCK_CHECKING`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DB_BLOCK_CHECKING.html)
- [Oracle Database 19c — Reference: `DB_LOST_WRITE_PROTECT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DB_LOST_WRITE_PROTECT.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Validating Database Files and Backups](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/validating-database-files-backups.html)
- [Oracle Database 19c — Utilities: DBVERIFY](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-dbverify-utility.html)

### Referencias generales

- [ISO/IEC 9075 — Lenguaje SQL (referencia general)](https://www.iso.org/standard/76583.html)
- [E. F. Codd — A Relational Model of Data for Large Shared Data Banks (1970)](https://dl.acm.org/doi/10.1145/362384.362685)
