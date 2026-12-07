# Ciclo de Vida de los Datos

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Ciclo de vida de los datos (Data Lifecycle)

---

## 1. Introducción

El **ciclo de vida de los datos (*Data Lifecycle*)** es el conjunto de etapas por las que pasa un dato desde el momento en que se genera hasta que deja de tener valor o de ser requerido, y se elimina de forma definitiva o se conserva únicamente en un archivo de largo plazo. La disciplina que administra formalmente este ciclo dentro de una organización se conoce como **Data Lifecycle Management (DLM)**, y cuando se extiende a decisiones sobre en qué tipo de almacenamiento debe residir un dato según su valor y frecuencia de uso en cada momento, se habla de **Information Lifecycle Management (ILM)**.

Los datos **no son estáticos**: un registro de venta que hoy se consulta constantemente para procesar el inventario y generar reportes diarios, dentro de unos años probablemente ya no se consulte casi nunca, pero puede seguir siendo necesario conservarlo por obligaciones legales o de auditoría, antes de poder eliminarlo de forma definitiva. Administrar correctamente esta evolución —y no simplemente "guardar los datos y olvidarse de ellos"— es una de las responsabilidades centrales, y con frecuencia subestimadas, del DBA.

Comprender el ciclo de vida de los datos es importante para la administración de bases de datos porque:

- Permite **diseñar** estructuras de almacenamiento, particionamiento e índices pensando no solo en cómo se usan los datos hoy, sino en cómo cambiará su patrón de uso con el tiempo.
- Permite **planificar** la capacidad de almacenamiento a mediano y largo plazo, en lugar de reaccionar ante el agotamiento de espacio.
- Permite **cumplir obligaciones legales y normativas** de retención y eliminación de datos (por ejemplo, normativas de protección de datos personales), que imponen plazos concretos de conservación y, en algunos casos, el deber de eliminar información cuando el titular lo solicita.
- Permite distinguir con precisión conceptos que suelen confundirse entre sí, como **respaldo (backup)**, **archivado (archiving)** y **retención (retention)**, cada uno con un propósito distinto (ver sección 5).

---

## 2. Fundamentos y conceptos

### 2.1. El dato como activo con un ciclo de valor variable

Un principio de fondo que sustenta todo este tema es que **el valor de un dato para la organización no es constante en el tiempo**. Un mismo registro puede ser:

- **Crítico y de acceso frecuente** poco después de generarse (por ejemplo, una venta del día, consultada para actualizar inventario y atención al cliente).
- **De valor analítico, pero de acceso poco frecuente** meses después (útil para reportes históricos, comparativos anuales).
- **De valor exclusivamente legal o de cumplimiento** años después (debe conservarse por obligación normativa, aunque prácticamente nadie lo consulte).
- **Sin valor ni obligación de conservación** una vez vencido su periodo de retención, momento en el que puede (y en algunos casos, debe) eliminarse.

Diseñar la infraestructura de datos sin considerar esta evolución lleva a problemas típicos: tablas operativas que crecen indefinidamente con datos que ya nadie consulta activamente, degradando el rendimiento de las operaciones del día a día; o, en el extremo opuesto, eliminación de información que todavía era legalmente exigible conservar.

### 2.2. Ciclo de vida de los datos frente a ciclo de vida de una base de datos

Son conceptos relacionados, pero **no equivalentes**, y conviene distinguirlos desde el principio:

| Aspecto | Ciclo de vida de los **datos** | Ciclo de vida de una **base de datos** |
|---|---|---|
| Foco | La información en sí misma. | El sistema (motor, esquema, instancia) que la almacena. |
| Inicio | Cuando el dato se genera. | Cuando se planifica y diseña la base de datos. |
| Fin | Cuando el dato se elimina de forma definitiva (tras cumplir su retención). | Cuando la base de datos se retira, se migra o se reemplaza. |
| Independencia | Puede sobrevivir al sistema que lo almacenó originalmente (por ejemplo, tras una migración de motor). | Puede terminar sin que necesariamente se pierda la información (si se migró a otro sistema). |

**Ejemplo**: una organización puede migrar su plataforma transaccional de Oracle Database a PostgreSQL. El **ciclo de vida de la base de datos** Oracle concluye con esa migración (se retira esa instancia), pero el **ciclo de vida de los datos** que contenía continúa: la información sigue existiendo, ahora en el nuevo motor, conservando su historia y sus obligaciones de retención.

### 2.3. Visión general de las etapas

Aunque distintas fuentes y marcos de gobierno de datos enumeran el ciclo con variantes menores, para efectos de este material se estudian **seis etapas** que resultan especialmente relevantes desde la perspectiva de un DBA:

```text
Creación → Almacenamiento → Uso y procesamiento → Compartición/Distribución → Archivado → Eliminación
```

Estas etapas no son necesariamente secuenciales y excluyentes en la práctica: un mismo dato puede alternar entre "uso" y "compartición" muchas veces antes de pasar a "archivado", y la etapa de "almacenamiento" ocurre de forma continua desde la creación hasta la eliminación. Se presentan de forma secuencial únicamente como marco de estudio.

---

## 3. Arquitectura y componentes: las etapas del ciclo de vida

### 3.1. Creación o generación (*Data Creation / Capture*)

Es el momento en que un dato existe por primera vez dentro de un sistema. Puede originarse de distintas formas: la captura directa de un usuario (un formulario), una transacción de negocio (una venta), la integración desde otro sistema (una API, un archivo de intercambio), o la generación automática desde un dispositivo (un sensor IoT).

**Responsabilidades del DBA en esta etapa:**

- Diseñar estructuras de almacenamiento apropiadas (tipos de datos, restricciones de integridad) que impidan, desde el origen, la entrada de información inválida o inconsistente.
- Garantizar, mediante las propiedades transaccionales del motor (ACID), que la creación de un dato se registre de forma completa y duradera, o no se registre en absoluto.
- Evitar duplicidad y errores de captura mediante restricciones (`UNIQUE`, `CHECK`) y validaciones a nivel de esquema.

### 3.2. Almacenamiento (*Data Storage*)

Una vez creado, el dato debe persistirse de forma que pueda recuperarse posteriormente. Esta etapa es continua: se extiende durante toda la vida del dato, no solo en el momento inicial de su creación.

El almacenamiento puede materializarse en distintos tipos de repositorio según la naturaleza del dato (ver el tema de **Tipos de DBMS**): bases de datos relacionales (PostgreSQL, Oracle Database), motores NoSQL, archivos planos, o un *Data Warehouse* para datos ya consolidados con fines analíticos.

**Responsabilidades del DBA en esta etapa:**

- Administrar la capacidad de almacenamiento (espacio en disco, crecimiento de tablespaces/tablespaces de Oracle o de los archivos de datos de PostgreSQL) y anticipar su agotamiento.
- Definir la ubicación física de los datos (tablespaces, particiones) según criterios de rendimiento y organización.
- Configurar los mecanismos que garantizan la durabilidad de lo almacenado (WAL en PostgreSQL, redo log en Oracle), estudiados en profundidad en los módulos de arquitectura de cada motor.

### 3.3. Uso y procesamiento (*Data Usage*)

Es la etapa en la que los datos se consultan, se modifican y se utilizan activamente para soportar los procesos de negocio: registrar ventas, actualizar inventarios, generar reportes operativos, calcular indicadores.

**Responsabilidades del DBA en esta etapa:**

- Optimizar el acceso a los datos (índices, estadísticas actualizadas, planes de ejecución eficientes).
- Administrar la concurrencia, de modo que múltiples usuarios o procesos puedan leer y escribir simultáneamente sin comprometer la integridad ni el rendimiento.
- Controlar el acceso mediante autenticación y autorización apropiadas.
- Supervisar que las operaciones de uso cotidiano no comprometan la disponibilidad general del sistema (por ejemplo, una consulta mal escrita que consuma recursos excesivos).

### 3.4. Compartición o distribución (*Data Sharing*)

Los datos, con frecuencia, no son utilizados exclusivamente por el sistema o el departamento que los generó: deben compartirse entre distintas áreas (ventas, contabilidad, gerencia) o con sistemas externos (integraciones, APIs), respetando siempre el principio de que **no todos necesitan acceder a toda la información**.

**Responsabilidades del DBA en esta etapa:**

- Diseñar y mantener roles y privilegios que reflejen fielmente qué puede ver o modificar cada usuario o sistema, siguiendo el principio de mínimo privilegio.
- Garantizar que la información sensible compartida entre sistemas viaje y se almacene de forma protegida (cifrado en tránsito y en reposo, cuando corresponda).
- Supervisar y auditar los accesos y las conexiones externas al sistema.

### 3.5. Archivado y conservación (*Data Archiving*)

Con el tiempo, parte de la información deja de consultarse con la frecuencia de un dato "activo", pero puede seguir siendo necesario conservarla, ya sea para análisis histórico ocasional o por obligación normativa. **Archivar no significa eliminar**: el dato archivado sigue existiendo, generalmente en una ubicación distinta, optimizada para almacenamiento de bajo costo y acceso poco frecuente, en lugar de permanecer en las estructuras operativas principales.

El archivado busca, sobre todo, **separar los datos "calientes" (de acceso frecuente) de los datos "fríos" (de acceso poco frecuente)**, de forma que las estructuras operativas principales permanezcan livianas y eficientes para el trabajo diario, mientras los datos históricos se conservan en un lugar adecuado a su patrón de uso real.

**Responsabilidades del DBA en esta etapa:**

- Definir una estrategia de archivado (qué datos, con qué antigüedad, hacia qué destino) acorde a los patrones reales de consulta y a las políticas de retención del negocio.
- Garantizar que el proceso de traslado hacia el archivo histórico sea consistente (no se pierdan ni se dupliquen registros) y que los datos archivados sigan siendo recuperables si se necesitan nuevamente.
- Verificar que el archivado respete las relaciones de integridad entre tablas (por ejemplo, no archivar una tabla "padre" sin considerar sus tablas "hijas" relacionadas).

### 3.6. Eliminación o destrucción (*Data Deletion / Destruction*)

Es la etapa final: los datos dejan de tener valor o de estar sujetos a una obligación de conservación, y se eliminan de manera **controlada y deliberada**, no accidental.

**Responsabilidades del DBA en esta etapa:**

- Ejecutar eliminaciones únicamente conforme a políticas de retención verificadas y, en los contextos que lo requieran, debidamente autorizadas.
- Verificar dependencias entre tablas antes de eliminar, para no comprometer la integridad referencial de información relacionada que aún deba conservarse.
- Tener presente que eliminar un registro de la tabla operativa **no garantiza que todas sus copias hayan desaparecido**: pueden existir respaldos, réplicas, exportaciones u otros sistemas (por ejemplo, un Data Warehouse) que todavía contengan esa información, lo cual es especialmente relevante cuando la eliminación responde a una obligación normativa de borrado total.

---

## 4. Funcionamiento interno: cómo transita un dato por el ciclo dentro del motor

Más allá de la descripción conceptual de cada etapa, es útil entender qué ocurre técnicamente dentro del motor de base de datos en los tránsitos más relevantes del ciclo:

### 4.1. De la creación a la durabilidad

Cuando una transacción crea un dato (`INSERT`) y se confirma (`COMMIT`), el motor no se limita a "escribirlo en una tabla": registra el cambio en su mecanismo de registro de transacciones (**WAL** en PostgreSQL, **redo log** en Oracle) antes de garantizar la confirmación al cliente, de forma que el dato sea **durable** incluso si el servidor falla inmediatamente después. Este mecanismo, estudiado en profundidad en los módulos de arquitectura de cada motor, es lo que convierte la etapa de "creación" en un hecho confiable, no en una simple escritura en memoria.

### 4.2. Del almacenamiento activo al archivado: separación física de datos calientes y fríos

Técnicamente, archivar no implica necesariamente "mover el dato a otro sistema completamente distinto" desde el primer momento; con frecuencia se implementa mediante mecanismos dentro del mismo motor relacional:

- **Particionamiento por rango de fecha**: una tabla de hechos o de transacciones se divide en particiones (por ejemplo, una partición por mes o por año). Los datos recientes residen en particiones "activas"; las particiones antiguas pueden moverse a un **tablespace** de almacenamiento más económico (discos más lentos pero de mayor capacidad), sin mover físicamente cada fila de forma individual.
- **Oracle — Information Lifecycle Management (ILM) e Information Lifecycle Management automático**: Oracle Database ofrece mecanismos nativos para automatizar esta separación, entre ellos **Heat Map** (que registra el patrón real de acceso y modificación de los datos a nivel de bloque/segmento) y **Automatic Data Optimization (ADO)**, que puede, según políticas definidas, comprimir o mover automáticamente particiones "frías" hacia niveles de almacenamiento de menor costo, sin intervención manual constante del DBA.
- **PostgreSQL**: no ofrece un equivalente nativo a Heat Map/ADO dentro del motor base; el archivado por particionamiento y tablespaces en PostgreSQL se implementa de forma más explícita por el DBA, combinando particionamiento declarativo, tablespaces en distintos medios de almacenamiento, y procesos planificados (por ejemplo, mediante trabajos programados) para mover o desprender particiones antiguas.

### 4.3. De la eliminación lógica a la liberación física del espacio

Un punto técnico importante, y con frecuencia mal entendido, es que **eliminar una fila (`DELETE`) no siempre libera inmediatamente el espacio físico que ocupaba**, debido a cómo cada motor maneja internamente la concurrencia multiversión:

- En **PostgreSQL**, al usar MVCC, una fila eliminada no se borra físicamente de inmediato: se marca como no visible para las transacciones futuras, pero el espacio que ocupaba solo se recupera y queda disponible para reutilización mediante el proceso de mantenimiento `VACUUM` (automatizado habitualmente por `autovacuum`). Hasta que ese mantenimiento ocurre, el espacio sigue físicamente ocupado dentro del archivo de la tabla.
- En **Oracle Database**, una fila eliminada libera su espacio dentro del bloque de datos de forma más inmediata para su reutilización por nuevas filas dentro del mismo segmento, aunque el espacio total asignado al segmento (el *high water mark*) no se reduce automáticamente sin una operación explícita de reorganización.

Esta distinción es relevante para el ciclo de vida porque significa que **la etapa de "eliminación" tiene, en la práctica, dos momentos**: el momento en que el dato deja de ser visible/accesible (eliminación lógica), y el momento en que el espacio que ocupaba se recupera realmente para el sistema (liberación física), que depende del mecanismo de mantenimiento propio de cada motor.

---

## 5. Conceptos técnicos importantes

### 5.1. Backup (respaldo) frente a Archiving (archivado)

Es uno de los pares de conceptos que más se confunden, y conviene fijarlo con precisión:

| | **Backup (respaldo)** | **Archiving (archivado)** |
|---|---|---|
| Propósito | Permitir **recuperar** el sistema ante una pérdida o falla (error humano, corrupción, desastre). | Conservar datos que ya no se usan activamente, separándolos del almacenamiento operativo principal. |
| Naturaleza | Una copia **adicional** de los datos, generalmente completa o incremental de todo el sistema. | Los datos **originales**, trasladados o reubicados, no necesariamente duplicados. |
| Frecuencia | Periódica y recurrente (diaria, semanal), según una política de respaldo. | Un traslado puntual (o programado) cuando los datos cumplen el criterio de "frío" definido. |
| Relación con el ciclo de vida | Una salvaguarda transversal que protege los datos **durante** cualquier etapa del ciclo. | Una etapa específica **dentro** del ciclo de vida de los datos. |

Un respaldo **no sustituye** una estrategia de archivado, ni viceversa: un respaldo protege contra la pérdida accidental de información activa; el archivado organiza la información según su valor y frecuencia de uso a lo largo del tiempo.

- **Herramientas habituales en PostgreSQL**: `pg_dump`/`pg_dumpall` (respaldo lógico), `pg_basebackup` (respaldo físico), y mecanismos de archivado continuo de WAL para recuperación a un punto en el tiempo.
- **Herramientas habituales en Oracle Database**: **RMAN (Recovery Manager)** para respaldos físicos administrados por el propio motor, y **Data Pump** (`expdp`/`impdp`) para respaldos y exportaciones lógicas.

### 5.2. Recovery (recuperación)

Es el proceso de restablecer la base de datos a un estado consistente tras un fallo, apoyándose en los respaldos y en el registro de transacciones del motor (WAL en PostgreSQL, redo/archived redo log en Oracle). El concepto de **Point-in-Time Recovery (PITR)** —restaurar el sistema exactamente al estado que tenía en un instante específico— es una capacidad directamente relacionada con la combinación de un respaldo base y el registro continuo de transacciones, y se profundiza en los módulos de backup y recuperación específicos de cada motor.

### 5.3. Data Retention (retención de datos)

Es el periodo durante el cual una organización está obligada, por requerimientos legales, normativos o de política interna, a **conservar** determinados datos antes de poder eliminarlos. Las políticas de retención varían según el tipo de dato, el sector (financiero, salud, gobierno) y la jurisdicción aplicable.

El DBA no puede eliminar información de forma arbitraria: debe actuar conforme a las políticas de retención vigentes, que normalmente son definidas por áreas legales o de cumplimiento de la organización, no por el equipo de datos de forma unilateral. En algunos marcos regulatorios de protección de datos personales existe además el llamado **derecho al olvido** (*right to be forgotten*), que puede obligar a eliminar datos de una persona específica antes de que termine un periodo de retención general, lo cual añade una capa adicional de complejidad a la etapa de eliminación.

### 5.4. Data Governance (gobernanza de datos)

Es el conjunto de políticas, roles y responsabilidades que determinan **cómo deben administrarse los datos** dentro de una organización: quién es responsable de cada conjunto de datos (*data ownership*), quién puede acceder a ellos, cómo deben clasificarse según su sensibilidad, cuánto tiempo deben conservarse y cuándo pueden eliminarse. La gobernanza de datos es un marco organizacional más amplio que involucra a varias áreas (legal, seguridad de la información, negocio), y el DBA es uno de los actores técnicos que **ejecuta e implementa** las decisiones que ese marco define, no quien las define de forma unilateral.

### 5.5. Data Classification (clasificación de datos) y Data Security

Antes de poder aplicar correctamente retención, archivado o controles de acceso, una organización necesita **clasificar** sus datos según su sensibilidad (por ejemplo, públicos, internos, confidenciales, datos personales sensibles). Esta clasificación determina qué controles de **seguridad** deben aplicarse en cada etapa del ciclo: cifrado en reposo y en tránsito, enmascaramiento de datos sensibles en ambientes no productivos, auditoría de accesos, y restricciones de quién puede ver o modificar cada categoría de información.

### 5.6. Legal Hold (retención legal)

Es una instrucción que **suspende temporalmente** la eliminación programada de ciertos datos, habitualmente debido a un litigio, una investigación o una auditoría en curso, aunque su periodo normal de retención ya haya vencido. El DBA debe ser capaz de identificar y excepcionar estos datos de cualquier proceso automatizado de eliminación mientras el *legal hold* esté vigente.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos: muestran cómo los conceptos anteriores se reflejan en estructuras y comandos reales, no una secuencia de pasos para ejecutar.

### 6.1. Restricciones de integridad en la etapa de creación

```sql
CREATE TABLE clientes (
    id              SERIAL PRIMARY KEY,
    nombre          VARCHAR(100) NOT NULL,
    email           VARCHAR(150) UNIQUE NOT NULL,
    fecha_creacion  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Las restricciones (`NOT NULL`, `UNIQUE`) actúan en el momento mismo de la **creación** del dato, impidiendo que entren al sistema registros incompletos o duplicados, en lugar de tener que corregirlos después.

### 6.2. Particionamiento como base técnica del archivado

```sql
CREATE TABLE ventas (
    id          BIGSERIAL,
    cliente_id  INTEGER,
    total       NUMERIC(10,2),
    fecha_venta DATE NOT NULL
) PARTITION BY RANGE (fecha_venta);

CREATE TABLE ventas_2024 PARTITION OF ventas
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE ventas_2025 PARTITION OF ventas
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

Con esta estructura, una partición antigua (por ejemplo, `ventas_2024`) puede trasladarse a un tablespace de almacenamiento más económico, o incluso desprenderse de la tabla principal (`DETACH PARTITION`) para archivarla por separado, sin necesidad de mover fila por fila, ilustrando el mecanismo técnico descrito en la sección 4.2.

### 6.3. Otorgar acceso compartido con mínimo privilegio

```sql
CREATE ROLE usuario_ventas LOGIN PASSWORD 'valor_gestionado_de_forma_segura';
GRANT SELECT ON TABLE clientes TO usuario_ventas;
```

El rol recibe únicamente permiso de **lectura** sobre la información que su función de negocio requiere consultar, conforme al principio de mínimo privilegio aplicado en la etapa de compartición.

### 6.4. Identificar registros sujetos a una política de retención (sin eliminarlos)

```sql
SELECT *
FROM ventas
WHERE fecha_venta < CURRENT_DATE - INTERVAL '5 years';
```

Esta consulta identifica los registros que **ya cumplieron** el periodo de retención definido (cinco años, en este ejemplo), como paso previo de verificación antes de cualquier decisión de archivado o eliminación; no ejecuta ninguna acción destructiva por sí misma.

### 6.5. Respaldo lógico y físico (sintaxis ilustrativa)

```bash
# PostgreSQL: respaldo lógico de una base de datos completa
pg_dump -U postgres -d ventas -F c -f ventas.backup

# PostgreSQL: respaldo físico de la instancia completa
pg_basebackup -D /respaldos/base -Fp -Xs -P
```

```bash
# Oracle Database: respaldo físico administrado mediante RMAN (sintaxis conceptual)
RMAN TARGET /
BACKUP DATABASE PLUS ARCHIVELOG;
```

Estos comandos ilustran el concepto de **backup** descrito en la sección 5.1: una copia adicional de los datos, pensada para recuperación ante fallos, y no como mecanismo de archivado de datos fríos.

---

## 7. Enfoque profesional DBA

- **Diseñar considerando la evolución del dato, no solo su estado inicial**: al modelar una tabla de alto volumen (ventas, transacciones, eventos), el DBA debe anticipar desde el diseño cómo se separarán los datos activos de los históricos (particionamiento, tablespaces), en lugar de enfrentarlo como un problema posterior cuando la tabla ya es inmanejable.
- **Distinguir con precisión backup, archivado y retención ante cualquier interlocutor**: son conceptos que con frecuencia se usan de forma intercambiada por personas no técnicas (negocio, auditoría, legal); el DBA debe poder explicar con claridad que un respaldo no es una estrategia de conservación histórica, y que una política de retención no se satisface automáticamente con solo tener respaldos.
- **Conocer y aplicar las políticas de retención vigentes, sin decidirlas unilateralmente**: el DBA ejecuta las políticas de retención y eliminación que la organización (típicamente a través de áreas legales o de cumplimiento) define, verificando que cualquier eliminación masiva cuente con el respaldo normativo correspondiente.
- **Planificar y automatizar el archivado, en lugar de ejecutarlo de forma manual y reactiva**: aprovechar mecanismos nativos del motor (particionamiento, ILM/Heat Map/ADO en Oracle, tablespaces de bajo costo) para que la separación entre datos calientes y fríos ocurra de forma sistemática y verificable.
- **Verificar la recuperabilidad real de los datos archivados**: un dato "archivado" que no puede recuperarse cuando se necesita no cumple su propósito; el DBA debe probar periódicamente que la información histórica sigue siendo accesible y consistente.
- **Tener presente el impacto de eliminaciones masivas en el rendimiento y en la integridad**: una eliminación de grandes volúmenes de datos debe planificarse considerando bloqueos, generación de WAL/redo, el mantenimiento posterior necesario para liberar espacio (`VACUUM` en PostgreSQL, reorganización de segmentos en Oracle) y las dependencias referenciales con otras tablas.
- **Coordinarse con las áreas de seguridad y gobierno de datos**: la clasificación de sensibilidad de los datos, las obligaciones de cifrado y los *legal holds* no son decisiones exclusivamente técnicas, pero su implementación correcta en la base de datos sí es responsabilidad directa del DBA.

---

## 8. Consideraciones técnicas

- **Archivar no es eliminar, y respaldar no es archivar**: confundir estos conceptos lleva a decisiones de arquitectura equivocadas, como asumir que tener buenos respaldos exime de una estrategia explícita de archivado, o que archivar un dato equivale a cumplir con su eliminación definitiva.
- **La eliminación lógica y la liberación física de espacio no son simultáneas**: como se describió en la sección 4.3, un `DELETE` no garantiza, por sí solo, que el espacio ocupado se libere de inmediato; ignorar esto puede llevar a sorpresas en la planificación de capacidad de almacenamiento.
- **Eliminar un registro de la tabla operativa no elimina todas sus copias**: respaldos, réplicas, exportaciones a otros sistemas (Data Warehouse, integraciones) pueden seguir conteniendo esa información. Cuando la eliminación responde a una obligación legal de borrado total (por ejemplo, un derecho al olvido), el DBA debe identificar y coordinar la eliminación en **todos** los lugares donde ese dato pueda residir, no únicamente en la tabla de origen.
- **Las capacidades nativas de ILM varían significativamente entre motores**: Oracle Database ofrece mecanismos automatizados propios (Heat Map, Automatic Data Optimization) que no tienen un equivalente nativo directo en PostgreSQL, donde estas estrategias deben construirse de forma más explícita combinando particionamiento, tablespaces y procesos planificados por el propio equipo de datos.
- **Las políticas de retención pueden entrar en tensión entre sí**: una obligación legal de conservar ciertos datos durante un plazo determinado puede coexistir con una solicitud de eliminación bajo un derecho al olvido; resolver esa tensión no es una decisión puramente técnica, y el DBA debe escalarla a las áreas responsables en lugar de decidirla por su cuenta.
- **El costo de almacenamiento debe considerarse en la estrategia de archivado**: mantener indefinidamente todo en almacenamiento de alto rendimiento (pensado para datos "calientes") es ineficiente en costo; pero mover datos a un almacenamiento de archivo demasiado agresivo, sin considerar necesidades ocasionales de consulta histórica, puede generar fricción operativa al negocio.

---

## 9. Resumen conceptual

- El **ciclo de vida de los datos** describe las etapas por las que transita la información desde su creación hasta su eliminación definitiva: **creación, almacenamiento, uso y procesamiento, compartición, archivado y eliminación**.
- Es un concepto distinto al **ciclo de vida de una base de datos** (el sistema que almacena la información): los datos pueden sobrevivir a una migración o reemplazo del motor que los alojaba.
- Internamente, la durabilidad de los datos se apoya en los mecanismos de registro de transacciones de cada motor (WAL, redo log); el archivado se materializa con frecuencia mediante particionamiento y tablespaces de distinto nivel de costo/rendimiento, con capacidades de automatización que varían notablemente entre PostgreSQL y Oracle Database (por ejemplo, ILM/Heat Map/ADO en Oracle); y la eliminación lógica de una fila no siempre coincide con la liberación física inmediata de su espacio.
- Es indispensable distinguir con precisión **backup** (protección ante fallos), **archiving** (separación de datos fríos del almacenamiento operativo) y **retention** (obligación de conservar datos durante un periodo determinado): no son sinónimos ni sustitutos entre sí.
- Conceptos como **Data Governance**, **Data Classification**, **Data Security** y **Legal Hold** enmarcan, desde una perspectiva organizacional, las decisiones que el DBA ejecuta técnicamente dentro de cada etapa del ciclo.
- El trabajo del DBA no concluye cuando un dato queda almacenado: su responsabilidad se extiende a que ese dato pueda usarse, protegerse, compartirse de forma controlada, conservarse el tiempo necesario, y finalmente eliminarse de forma correcta y verificable.

---

## Referencias y documentación oficial

- PostgreSQL — [Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- PostgreSQL — [Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- PostgreSQL — [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- Oracle Database — [Information Lifecycle Management (ILM) and Heat Map](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- Oracle Database — [Backup and Recovery User's Guide (RMAN)](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- Oracle Database — [Data Pump Export/Import](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
