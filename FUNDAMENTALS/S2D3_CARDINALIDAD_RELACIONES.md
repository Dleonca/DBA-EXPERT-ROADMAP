# Cardinalidad y Relaciones

> **Módulo:** Cardinalidad y Relaciones
> **Tema:** Cardinalidad y relaciones entre entidades

---

## 1. Introducción

Una **relación** representa una asociación entre dos o más entidades dentro de un modelo de datos: un `CLIENTE` **realiza** `PEDIDOS`, un `EMPLEADO` **trabaja en** un `DEPARTAMENTO`, un `ESTUDIANTE` **se matricula en** un `CURSO`. La **cardinalidad** precisa esa asociación respondiendo a una pregunta muy concreta: *¿cuántas instancias de una entidad pueden relacionarse con instancias de otra?*

Estos dos conceptos, introducidos de forma general en el tema **Modelo ER**, merecen un desarrollo propio porque son, en la práctica, la decisión de diseño que **más directamente determina la estructura física** de una base de datos relacional: una relación `1:N` se traduce en una columna de clave foránea; una relación `N:M` exige crear una tabla completa que no existiría si la cardinalidad fuera distinta. Equivocar la cardinalidad de una relación no es un detalle menor de nomenclatura: implica, literalmente, diseñar una estructura de tablas distinta de la que el negocio necesita.

Para un DBA, dominar la cardinalidad y las relaciones es indispensable por dos razones prácticas. Primero, porque **toda clave foránea en una base de datos existente es la materialización de una cardinalidad que alguien decidió en el diseño**, y el DBA debe poder leerla correctamente para entender cómo se comportará el sistema ante inserciones, actualizaciones y eliminaciones. Segundo, porque las decisiones asociadas a una relación —dónde colocar la clave foránea, qué acción tomar ante un `DELETE` del lado "padre", si la relación es obligatoria u opcional— tienen consecuencias operativas directas sobre la integridad, el rendimiento y el comportamiento del sistema en producción.

---

## 2. Fundamentos y conceptos

### 2.1. Los tres tipos de cardinalidad

| Cardinalidad | Definición | Ejemplo |
|---|---|---|
| **Uno a uno (1:1)** | Una instancia de A se relaciona con, como máximo, una instancia de B, y viceversa. | `PERSONA` — `PASAPORTE` |
| **Uno a muchos (1:N)** | Una instancia de A puede relacionarse con muchas instancias de B; cada instancia de B se relaciona con una sola instancia de A. | `CLIENTE` — `PEDIDO` |
| **Muchos a muchos (N:M)** | Una instancia de A puede relacionarse con muchas instancias de B, y viceversa. | `ESTUDIANTE` — `CURSO` |

La relación **1:N** es, con gran diferencia, la más frecuente en los sistemas transaccionales de negocio; la **N:M** es común pero siempre requiere una estructura adicional (sección 3.3); la **1:1** es la menos frecuente, y con frecuencia su necesidad real debe cuestionarse (sección 8).

### 2.2. Grado de una relación: cuántas entidades participan

Además de la cardinalidad (cuántas *instancias* participan), una relación se clasifica según cuántas **entidades distintas** intervienen en ella, lo que se denomina su **grado**:

| Grado | Nombre | Entidades participantes | Ejemplo |
|---|---|---|---|
| 1 | **Unaria (o recursiva)** | Una sola entidad, relacionada consigo misma. | `EMPLEADO` supervisa a `EMPLEADO` |
| 2 | **Binaria** | Dos entidades distintas. | `CLIENTE` — `PEDIDO` |
| 3 | **Ternaria** | Tres entidades distintas. | `PROVEEDOR` — `PRODUCTO` — `PROYECTO` |

La inmensa mayoría de las relaciones en un sistema de negocio son **binarias**. Las relaciones **unarias** (recursivas) y **ternarias** son menos frecuentes, pero aparecen con suficiente regularidad como para que un DBA deba reconocerlas y saber transformarlas correctamente (secciones 3.4 y 3.5).

### 2.3. Participación: cardinalidad mínima y máxima

La cardinalidad indica **cuántas** asociaciones son posibles; la **participación** (u opcionalidad) indica si esa asociación es **obligatoria** para cada instancia. Formalmente, se expresa como un par **(mínimo, máximo)** por cada lado de la relación:

| Notación | Significado |
|---|---|
| `(0,1)` | Cero o una asociación (opcional, como máximo una). |
| `(1,1)` | Exactamente una asociación (obligatoria). |
| `(0,N)` | Cero o muchas asociaciones (opcional, sin límite superior). |
| `(1,N)` | Una o muchas asociaciones (obligatoria, al menos una). |

**Ejemplo**: un cliente puede existir sin haber realizado ningún pedido, pero un pedido no puede existir sin un cliente:

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

Esta distinción explica por qué dos relaciones con la **misma cardinalidad** (ambas `1:N`) pueden traducirse en restricciones físicas distintas: la cardinalidad por sí sola no dice si la columna de clave foránea debe ser `NOT NULL`; eso depende de la **participación mínima** del lado que contiene esa clave foránea.

---

## 3. Arquitectura y componentes

### 3.1. Relación uno a uno (1:1): dónde colocar la clave foránea

En una relación 1:1, la clave foránea puede colocarse, en principio, en cualquiera de las dos tablas, pero esa elección no es arbitraria: debe guiarse por la **dependencia de existencia** y la **opcionalidad** de cada lado.

```text
PERSONA (0,1) -------- (1,1) PASAPORTE
```

Si una persona puede existir sin pasaporte, pero un pasaporte no puede existir sin una persona, la clave foránea debe colocarse en el lado que depende del otro para existir (`PASAPORTE`, que referencia a `PERSONA`), y se complementa con una restricción `UNIQUE` sobre esa columna para impedir que una misma persona se asocie con más de un pasaporte, convirtiendo así una relación que de otro modo sería `1:N` en una estrictamente `1:1`.

Antes de modelar una relación como 1:1, conviene preguntarse si realmente se justifica **separar la información en dos tablas**: si ambos lados son siempre obligatorios `(1,1)` y no existe una razón funcional o de seguridad para separarlos (por ejemplo, aislar datos sensibles en una tabla con permisos distintos, o separar atributos consultados con muy distinta frecuencia), con frecuencia es más simple y eficiente fusionar ambas entidades en una sola tabla.

### 3.2. Relación uno a muchos (1:N): la regla de ubicación de la clave foránea

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

**Regla fundamental**: en una relación 1:N, la clave primaria del lado "uno" se incorpora como clave foránea en la tabla del lado "muchos". La razón estructural es simple: una columna solo puede almacenar un valor por fila, por lo que únicamente el lado que se asocia con **una sola** instancia del otro lado (el lado "muchos", donde cada fila pertenece a un solo "uno") puede representar la relación mediante una columna de clave foránea.

### 3.3. Relación muchos a muchos (N:M): la entidad asociativa

Una relación N:M **no puede representarse directamente** mediante una clave foránea simple en ninguna de las dos tablas originales, porque ninguna columna puede almacenar, de forma atómica, múltiples referencias hacia la otra entidad. Se resuelve descomponiendo la relación N:M en **dos relaciones 1:N**, mediante una **entidad asociativa** (tabla intermedia):

```text
ESTUDIANTE  N -------- M  CURSO

se transforma en:

ESTUDIANTE  1 ---- N  MATRICULA  N ---- 1  CURSO
```

La tabla asociativa incorpora, como mínimo, las claves foráneas hacia ambas entidades originales, combinadas habitualmente como **clave primaria compuesta** (lo que impide, por ejemplo, que un mismo estudiante se matricule dos veces en el mismo curso dentro de ese diseño). Como se señaló en el tema **Modelo ER**, esta tabla con frecuencia tiene **atributos propios** que describen la relación en sí misma (`fecha_matricula`, `nota_final`), no a ninguna de las dos entidades por separado.

### 3.4. Relaciones recursivas (autorreferenciadas)

Una relación **recursiva** (o **unaria**, según el grado descrito en la sección 2.2) ocurre cuando una entidad se relaciona consigo misma: la clave foránea de una tabla referencia a la **propia tabla**.

**Ejemplo**: `EMPLEADO` — `JEFE`, donde un jefe es, a su vez, un empleado, y puede supervisar a varios empleados (relación 1:N recursiva):

```text
EMPLEADO
   |
   | reporta a
   |
EMPLEADO (la misma entidad)
```

La clave foránea de esta relación admite valores `NULL` (para el empleado de mayor jerarquía, que no reporta a nadie dentro del sistema), y su cardinalidad puede ser 1:N (un jefe, muchos subordinados directos) o, en otros contextos de negocio (como categorías y subcategorías jerárquicas, o productos relacionados entre sí), seguir otra cardinalidad según el caso.

### 3.5. Relaciones ternarias

Una relación **ternaria** vincula **tres** entidades distintas en una sola asociación con sentido propio, que no siempre puede descomponerse correctamente en relaciones binarias independientes sin perder información.

**Ejemplo**: una empresa registra qué proveedor suministra qué producto a qué proyecto, con una cantidad específica para esa combinación concreta de las tres entidades:

```text
        PROVEEDOR
            |
            |
         SUMINISTRA
          /     \
         /       \
    PRODUCTO   PROYECTO
```

Intentar reemplazar esta relación por tres relaciones binarias separadas (`PROVEEDOR`–`PRODUCTO`, `PRODUCTO`–`PROYECTO`, `PROVEEDOR`–`PROYECTO`) perdería la información conjunta de **qué cantidad específica** suministra ese proveedor, de ese producto, para ese proyecto en particular: cada combinación de las tres entidades es un hecho propio, no la simple intersección de tres asociaciones independientes. Se resuelve, de forma análoga a una relación N:M, mediante una tabla asociativa que contiene las claves foráneas de las **tres** entidades participantes, habitualmente combinadas en una clave primaria compuesta.

---

## 4. Funcionamiento interno

### 4.1. Transformación de la relación ER al modelo relacional: reglas sistemáticas

| Tipo de relación | Transformación |
|---|---|
| **1:1** | Clave foránea en una de las dos tablas (la que depende de la otra), con restricción `UNIQUE`; `NOT NULL` si la participación de ese lado es obligatoria. |
| **1:N** | Clave primaria del lado "uno" incorporada como clave foránea en la tabla del lado "muchos" (sección 3.2). |
| **N:M** | Tabla asociativa con las claves foráneas de ambas entidades, habitualmente como clave primaria compuesta (sección 3.3). |
| **Recursiva (unaria)** | Clave foránea que referencia a la misma tabla donde está definida (sección 3.4). |
| **Ternaria** | Tabla asociativa que incorpora las claves foráneas de las tres entidades participantes (sección 3.5). |

### 4.2. Qué verifica el motor internamente al aplicar una restricción de clave foránea

Cuando una tabla tiene una columna declarada como `FOREIGN KEY`, el motor no se limita a "recordar" esa relación como metadato: la hace cumplir activamente en cada operación de escritura.

1. **Al insertar o actualizar una fila en la tabla "hija"** (la que contiene la clave foránea): el motor verifica que el valor proporcionado exista efectivamente como clave primaria (o clave única referenciada) en la tabla "padre". Si no existe, la operación se rechaza con un error de violación de restricción.
2. **Al intentar eliminar o actualizar una fila en la tabla "padre"**: el motor verifica si existen filas en la tabla "hija" que la referencien, y aplica la **acción referencial** configurada (`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`), descrita en la sección 5.1.
3. **Internamente, esta verificación requiere localizar eficientemente las filas relacionadas**, lo que depende directamente de que exista un índice adecuado sobre la columna referenciada (casi siempre ya indexada, por ser clave primaria o única) y, de forma menos automática, sobre la columna de clave foránea del lado "hijo" (sección 5.3).

### 4.3. Momento de la verificación: inmediata frente a diferida

Por defecto, ambos motores verifican una restricción de clave foránea de forma **inmediata**, es decir, en el momento exacto en que se ejecuta la sentencia que la afecta, dentro de la transacción en curso. Sin embargo, existen escenarios (por ejemplo, insertar simultáneamente dos filas que se referencian mutuamente entre sí) en los que conviene **diferir** esa verificación hasta el momento del `COMMIT`:

- **PostgreSQL** permite declarar una restricción como `DEFERRABLE`, y controlar si se verifica `INITIALLY IMMEDIATE` (por defecto) o `INITIALLY DEFERRED`, pudiendo además controlarse en tiempo de ejecución mediante `SET CONSTRAINTS`.
- **Oracle Database** ofrece la misma capacidad, también mediante la cláusula `DEFERRABLE` al definir la restricción, con el mismo control sobre si se verifica de inmediato o se posterga hasta el `COMMIT`.

---

## 5. Conceptos técnicos importantes

### 5.1. Integridad referencial y acciones referenciales

La **integridad referencial** es la garantía de que una clave foránea siempre apunta a un registro que efectivamente existe (o a un valor nulo, si la columna lo permite). Las **acciones referenciales** determinan qué debe ocurrir en la tabla "hija" cuando el registro referenciado en la tabla "padre" se modifica o se elimina:

| Acción | Comportamiento |
|---|---|
| `RESTRICT` / `NO ACTION` | Impide la operación sobre el padre si existen hijos que lo referencian. |
| `CASCADE` | Propaga la eliminación o la modificación hacia los registros hijos. |
| `SET NULL` | Establece la clave foránea del hijo en `NULL` (solo si la columna lo permite). |
| `SET DEFAULT` | Establece la clave foránea del hijo en su valor por defecto. |

> **Diferencia importante entre motores**: **PostgreSQL** admite definir estas acciones tanto para `ON DELETE` como para `ON UPDATE` (es decir, puede propagar automáticamente, por ejemplo, un cambio en el valor de la clave primaria del padre hacia todas las claves foráneas que la referencian, mediante `ON UPDATE CASCADE`). **Oracle Database no ofrece una cláusula `ON UPDATE` para restricciones de clave foránea**: solo admite especificar el comportamiento ante `DELETE` (`ON DELETE CASCADE`, `ON DELETE SET NULL`, o ninguna acción, equivalente a `RESTRICT`). Si en Oracle se necesita propagar un cambio en el valor de una clave primaria hacia sus referencias, debe implementarse explícitamente mediante un *trigger*, o evitarse por diseño utilizando claves sustitutas estables que, por definición, no deberían necesitar actualizarse nunca (ver el tema **Modelo ER**, sección sobre claves naturales y sustitutas).

### 5.2. El riesgo operativo de `CASCADE`

`ON DELETE CASCADE` es una herramienta poderosa, pero su uso indiscriminado es una fuente frecuente de incidentes en producción: una sola operación de eliminación sobre un registro "padre" puede desencadenar la eliminación silenciosa de un volumen de información mucho mayor del que la persona que ejecutó la operación anticipaba, especialmente cuando existen varios niveles de dependencias en cascada (A depende de B, que depende de C). El DBA debe revisar, para cada restricción `CASCADE`, si realmente refleja una regla del negocio ("si se elimina el pedido, deben eliminarse sus líneas de detalle, porque no tienen sentido por separado") o si se usó como una solución de conveniencia que oculta un riesgo de pérdida de datos no deseada.

### 5.3. Índices sobre columnas de clave foránea: una responsabilidad del DBA, no automática

Un punto técnico que ambos motores comparten, y que con frecuencia se asume incorrectamente: **declarar una columna como `FOREIGN KEY` no crea automáticamente un índice sobre ella**, ni en PostgreSQL ni en Oracle Database (a diferencia de la clave primaria o de una restricción `UNIQUE`, que sí quedan respaldadas por un índice de forma automática en ambos motores).

La ausencia de un índice sobre la columna de clave foránea del lado "hijo" tiene consecuencias distintas, pero relevantes, en cada motor:

- En ambos motores, las consultas que realizan combinaciones (*joins*) frecuentes a través de esa columna se ven perjudicadas sin un índice adecuado.
- En **Oracle Database**, la ausencia de índice sobre la clave foránea tiene además una implicación de **concurrencia** particular: al eliminar (o modificar ciertas operaciones sobre) una fila en la tabla "padre", Oracle puede necesitar bloquear la tabla "hija" completa (en lugar de solo las filas afectadas) mientras verifica que no existan hijos huérfanos, si no existe un índice que permita localizar rápidamente esas filas; este comportamiento es una causa documentada de problemas de bloqueo en sistemas con alta concurrencia. Por esta razón, es una práctica recomendada de forma consistente en el ecosistema Oracle indexar explícitamente toda columna de clave foránea.
- En **PostgreSQL**, el impacto principal de la falta de índice se refleja sobre todo en el rendimiento de las consultas con *joins* y en el propio proceso de verificación de la restricción al eliminar del lado padre (que requiere recorrer la tabla hija), sin el mismo patrón documentado de bloqueo de tabla completa que en Oracle, aunque sigue siendo una buena práctica general indexar las columnas usadas en combinaciones frecuentes.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos: muestran cómo los conceptos anteriores se expresan en cada motor. No son una secuencia de pasos para ejecutar.

### 6.1. Relación 1:1 (PostgreSQL)

```sql
CREATE TABLE persona (
    id_persona INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre     VARCHAR(100) NOT NULL
);

CREATE TABLE pasaporte (
    id_pasaporte      INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero_pasaporte  VARCHAR(30) NOT NULL UNIQUE,
    id_persona        INTEGER NOT NULL UNIQUE,

    CONSTRAINT fk_pasaporte_persona
        FOREIGN KEY (id_persona) REFERENCES persona (id_persona)
);
```

La restricción `UNIQUE` sobre `id_persona` es lo que convierte una relación que, sin ella, sería `1:N` (una persona con varios pasaportes) en una estrictamente `1:1`.

### 6.2. Relación 1:N con acciones referenciales distintas por motor

```sql
-- PostgreSQL: admite ON DELETE y ON UPDATE
CREATE TABLE pedido (
    id_pedido  INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente INTEGER NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente) REFERENCES cliente (id_cliente)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

```sql
-- Oracle Database: solo admite ON DELETE (no existe ON UPDATE para FK)
CREATE TABLE pedido (
    id_pedido  NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente NUMBER NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente) REFERENCES cliente (id_cliente)
        ON DELETE RESTRICT
);
```

Este par de ejemplos ilustra directamente la diferencia señalada en la sección 5.1: PostgreSQL puede propagar automáticamente una actualización de la clave primaria del padre; Oracle Database no ofrece esa cláusula para claves foráneas, y requeriría un mecanismo adicional (un *trigger*) si esa propagación fuera realmente necesaria.

### 6.3. Relación N:M mediante entidad asociativa

```sql
CREATE TABLE matricula (
    id_estudiante INTEGER NOT NULL,
    id_curso      INTEGER NOT NULL,
    fecha         DATE NOT NULL DEFAULT CURRENT_DATE,
    nota_final    NUMERIC(4,2),

    PRIMARY KEY (id_estudiante, id_curso),

    CONSTRAINT fk_matricula_estudiante
        FOREIGN KEY (id_estudiante) REFERENCES estudiante (id_estudiante),

    CONSTRAINT fk_matricula_curso
        FOREIGN KEY (id_curso) REFERENCES curso (id_curso)
);
```

La clave primaria compuesta `(id_estudiante, id_curso)` impide, por diseño, que un mismo estudiante tenga más de una matrícula para el mismo curso, resolviendo la relación N:M descrita en la sección 3.3.

### 6.4. Relación recursiva (autorreferenciada)

```sql
CREATE TABLE empleado (
    id_empleado INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre      VARCHAR(100) NOT NULL,
    id_jefe     INTEGER,

    CONSTRAINT fk_empleado_jefe
        FOREIGN KEY (id_jefe) REFERENCES empleado (id_empleado)
);
```

La columna `id_jefe` referencia a la misma tabla `empleado`; su valor `NULL` representa, en este diseño, al empleado de mayor jerarquía, que no reporta a ningún otro dentro del sistema.

### 6.5. Relación ternaria mediante tabla asociativa de tres claves foráneas

```sql
CREATE TABLE suministro (
    id_proveedor NUMBER NOT NULL,
    id_producto  NUMBER NOT NULL,
    id_proyecto  NUMBER NOT NULL,
    cantidad     NUMBER NOT NULL,

    PRIMARY KEY (id_proveedor, id_producto, id_proyecto),

    FOREIGN KEY (id_proveedor) REFERENCES proveedor (id_proveedor),
    FOREIGN KEY (id_producto)  REFERENCES producto (id_producto),
    FOREIGN KEY (id_proyecto)  REFERENCES proyecto (id_proyecto)
);
```

Cada fila representa un hecho conjunto entre las tres entidades (sección 3.5): qué cantidad de un producto específico suministra un proveedor específico para un proyecto específico, información que se perdería si se descompusiera en relaciones binarias independientes.

### 6.6. Índice explícito sobre una columna de clave foránea

```sql
CREATE INDEX idx_pedido_id_cliente ON pedido (id_cliente);
```

Como se explicó en la sección 5.3, ni PostgreSQL ni Oracle crean este índice de forma automática al declarar la restricción `FOREIGN KEY`; el DBA debe crearlo explícitamente cuando la columna se use con frecuencia en combinaciones (*joins*) o cuando el motor administrado (particularmente Oracle) pueda verse afectado por bloqueos ante eliminaciones en la tabla referenciada.

---

## 7. Enfoque profesional DBA

- **Leer la cardinalidad real a partir de las restricciones existentes**: ante una base de datos sin documentación, el DBA debe poder inferir si una relación es 1:1, 1:N o N:M observando la presencia de restricciones `UNIQUE` sobre la clave foránea, la existencia de una tabla con clave primaria compuesta que combina dos claves foráneas, o una columna de clave foránea autorreferenciada.
- **Auditar las acciones referenciales configuradas, en particular `CASCADE`**: verificar que cada `ON DELETE CASCADE` (o su ausencia, cuando debería existir) refleje efectivamente una regla de negocio, y no una decisión tomada por conveniencia sin considerar el alcance real de una eliminación en cadena.
- **Indexar de forma deliberada las columnas de clave foránea**: no asumir que el motor lo hace automáticamente (sección 5.3); en entornos Oracle con alta concurrencia, esta revisión es particularmente crítica por el riesgo de bloqueo de tabla completa ante eliminaciones en la tabla padre sin un índice adecuado del lado hijo.
- **Diferenciar correctamente las capacidades de `ON UPDATE` entre motores**: al migrar un diseño desde PostgreSQL hacia Oracle Database (o viceversa), el DBA debe identificar cualquier dependencia de `ON UPDATE CASCADE` y planear su equivalente (normalmente, evitar la necesidad de actualizar claves primarias mediante el uso de claves sustitutas estables, o implementar la propagación mediante *triggers* si resulta estrictamente necesaria).
- **Evaluar si una relación 1:1 realmente justifica dos tablas separadas**: antes de aceptar un diseño con una relación 1:1 obligatoria en ambos lados, el DBA debe cuestionar si no sería más simple y eficiente fusionar ambas entidades en una sola tabla, salvo que exista una razón funcional, de seguridad o de rendimiento que justifique la separación.
- **Reconocer relaciones ternarias y recursivas, y resistir la tentación de simplificarlas incorrectamente**: descomponer una relación ternaria en relaciones binarias sin un análisis cuidadoso puede perder información de negocio real (sección 3.5); el DBA debe poder explicar por qué una relación de ese tipo requiere una tabla asociativa de tres claves foráneas.
- **Comprender el impacto de las relaciones sobre el plan de pruebas de integridad**: antes de cualquier migración de datos, carga masiva o depuración de información histórica, el DBA debe mapear todas las dependencias referenciales involucradas para anticipar en qué orden deben ejecutarse las operaciones y qué efectos en cascada pueden dispararse.

---

## 8. Consideraciones técnicas

- **Cardinalidad y participación no son lo mismo, y confundirlas genera diseños incorrectos**: la cardinalidad dice cuántas instancias pueden relacionarse; la participación dice si esa relación es obligatoria. Dos relaciones con la misma cardinalidad `1:N` pueden requerir restricciones físicas distintas (`NOT NULL` o no) según su participación mínima.
- **Una relación 1:1 no siempre justifica dos tablas**: como se señaló en la sección 3.1, separar información en dos tablas cuando ambos lados son obligatorios y no existe una razón funcional para la separación añade complejidad (un `JOIN` adicional en cada consulta) sin un beneficio claro.
- **`CASCADE` reduce el control explícito sobre las eliminaciones**: facilita el mantenimiento de la integridad sin código adicional, pero traslada la responsabilidad de anticipar el alcance de una eliminación al diseño de la restricción, en lugar de a cada operación individual; esto exige mayor disciplina de revisión en el diseño inicial.
- **La ausencia de `ON UPDATE` en las claves foráneas de Oracle no es una limitación menor**: en diseños que dependen de actualizar claves primarias con cierta frecuencia (una práctica, en general, poco recomendable independientemente del motor), esta diferencia entre PostgreSQL y Oracle Database debe resolverse explícitamente en el diseño, no asumirse como equivalente.
- **Las relaciones recursivas pueden complicar las consultas y la integridad en estructuras profundas**: una jerarquía de muchos niveles (por ejemplo, una estructura organizacional extensa) requiere, con frecuencia, técnicas de consulta recursiva (por ejemplo, `WITH RECURSIVE` en PostgreSQL, o `CONNECT BY` en Oracle Database) que exceden el alcance de una simple clave foránea autorreferenciada, y se estudian con mayor profundidad en temas de consultas avanzadas.
- **No toda relación N:M necesita un identificador propio artificial**: la clave primaria compuesta de las dos (o tres) claves foráneas participantes suele ser suficiente y preferible a introducir un identificador sustituto adicional sin una razón clara, salvo que la entidad asociativa necesite ser referenciada, a su vez, por otra tabla.

---

## 9. Resumen conceptual

- La **cardinalidad** (1:1, 1:N, N:M) determina cuántas instancias de una entidad pueden asociarse con instancias de otra, y es la decisión de diseño que más directamente define la estructura física resultante: una columna de clave foránea para 1:1/1:N, o una tabla asociativa completa para N:M.
- El **grado** de una relación (unaria/recursiva, binaria, ternaria) indica cuántas entidades distintas participan; las relaciones ternarias no siempre pueden descomponerse en relaciones binarias sin pérdida de información.
- La **participación** (cardinalidad mínima y máxima) es un concepto distinto de la cardinalidad: determina si la relación es obligatoria u opcional para cada lado, y se traduce directamente en si la columna de clave foránea admite `NULL`.
- La **integridad referencial** se aplica activamente por el motor en cada operación de escritura, mediante **acciones referenciales** (`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`); PostgreSQL admite estas acciones tanto para `DELETE` como para `UPDATE`, mientras que **Oracle Database solo las admite para `DELETE`**, una diferencia relevante al diseñar o migrar entre ambos motores.
- Ningún motor crea automáticamente un índice sobre una columna de clave foránea; el DBA debe crearlo explícitamente, con especial atención en Oracle Database por su implicación directa en el comportamiento de bloqueos ante eliminaciones en la tabla referenciada.
- Comprender correctamente las relaciones y su cardinalidad es tan relevante para **diseñar** nuevas estructuras como para **interpretar** las ya existentes al administrar, optimizar o migrar un sistema en producción.

---

## Referencias y documentación oficial

- PostgreSQL — [Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
- PostgreSQL — [SET CONSTRAINTS (restricciones diferibles)](https://www.postgresql.org/docs/current/sql-set-constraints.html)
- PostgreSQL — [WITH Queries (Recursive Queries)](https://www.postgresql.org/docs/current/queries-with.html)
- Oracle Database — [SQL Language Reference — FOREIGN KEY Constraints](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- Oracle Database — [Database Concepts — Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- Oracle Database — [Hierarchical Queries (CONNECT BY)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Hierarchical-Queries.html)
