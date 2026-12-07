# Modelo Entidad-Relación (ER)

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Modelo ER (Entity-Relationship Model)

---

## 1. Introducción

El **Modelo Entidad-Relación (ER, Entity-Relationship Model)**, propuesto formalmente por Peter Chen en 1976, es una técnica de **modelado conceptual de datos** utilizada para representar, antes de construir una sola tabla, qué información necesita almacenar un sistema, cuáles son sus elementos principales, qué características tiene cada uno y cómo se relacionan entre sí.

Su propósito no es técnico en el sentido de "cómo se implementa en un motor específico", sino **conceptual**: permite a analistas, desarrolladores y administradores de bases de datos ponerse de acuerdo sobre la estructura lógica de la información del negocio, de forma independiente del sistema gestor (PostgreSQL, Oracle Database u otro) que finalmente la almacenará. Esa independencia inicial es, precisamente, lo que permite detectar errores de diseño (relaciones mal definidas, información duplicada, reglas de negocio no consideradas) en una etapa temprana y económica de corregir, antes de que se traduzcan en tablas reales, datos de producción y aplicaciones que dependen de ellas.

Para un DBA, el valor de dominar el Modelo ER no se limita al diseño de sistemas nuevos. En la práctica profesional es igual o más frecuente **interpretar** el modelo ER implícito en una base de datos ya existente: al recibir un esquema heredado, el DBA necesita poder reconstruir mentalmente qué entidades, relaciones y reglas de integridad representan esas tablas y esas claves foráneas, para poder diagnosticar problemas de diseño, evaluar el impacto de un cambio, u optimizar consultas con conocimiento real de cómo se relaciona la información.

---

## 2. Fundamentos y conceptos

### 2.1. Los tres elementos fundamentales

El Modelo ER se construye a partir de tres elementos:

| Elemento | Qué representa | Se transforma habitualmente en |
|---|---|---|
| **Entidad** | Un objeto, persona, lugar o concepto del mundo real sobre el que se necesita almacenar información. | Una tabla. |
| **Atributo** | Una característica o propiedad que describe una entidad. | Una columna. |
| **Relación** | Una asociación entre dos o más entidades. | Una clave foránea, o una tabla intermedia (según la cardinalidad). |

### 2.2. Entidades: fuertes y débiles

Una **entidad** representa un concepto independiente sobre el cual se recopila información: `CLIENTE`, `PRODUCTO`, `EMPLEADO`, `FACTURA`.

- **Entidad fuerte (*strong entity*)**: puede identificarse por sí misma, mediante un atributo propio, sin depender de ninguna otra entidad para existir dentro del modelo. La gran mayoría de las entidades de un sistema de negocio son de este tipo (`CLIENTE`, `PRODUCTO`).
- **Entidad débil (*weak entity*)**: su existencia o su identificación depende de otra entidad, denominada **entidad propietaria** o **entidad fuerte asociada**. Una entidad débil no tiene, por sí sola, un atributo que la identifique de forma única; necesita combinarse con la clave de su entidad propietaria.

**Ejemplo de entidad débil**: una organización registra `EMPLEADO` y, para cada empleado, uno o varios `BENEFICIARIO` (familiares a cargo). Un beneficiario no tiene sentido ni existencia fuera del contexto de su empleado; su identificación real es la combinación de `id_empleado` (de la entidad propietaria) junto con un número secuencial propio de beneficiario dentro de ese empleado. `BENEFICIARIO` se modela, por tanto, como entidad débil respecto de `EMPLEADO`.

> Que una entidad sea "débil" no implica que sea menos relevante para el negocio: el término describe exclusivamente una **dependencia de identificación**, no una jerarquía de importancia.

### 2.3. Atributos y su clasificación

Un **atributo** es una propiedad que describe a una entidad. No todos los atributos tienen la misma naturaleza, y distinguir sus tipos es relevante porque cada uno se traduce de forma distinta al modelo relacional:

| Tipo de atributo | Descripción | Ejemplo | Transformación habitual |
|---|---|---|---|
| **Simple (o atómico)** | No se descompone en partes menores dentro del modelo. | `edad`, `salario` | Una columna. |
| **Compuesto** | Puede dividirse en varios componentes significativos. | `direccion` → calle, número, ciudad, código postal | Varias columnas independientes, o una tabla aparte si el componente se repite o se relaciona con otras entidades. |
| **Multivaluado** | Puede tener más de un valor simultáneamente para una misma instancia de la entidad. | Un cliente con varios números telefónicos | Una tabla independiente relacionada mediante clave foránea (nunca una lista de valores dentro de una sola columna, lo que violaría la Primera Forma Normal). |
| **Derivado** | Su valor puede calcularse a partir de otro atributo. | `edad`, derivable de `fecha_nacimiento` | Habitualmente **no** se almacena como columna física; se calcula en el momento de la consulta, para evitar inconsistencias entre el valor almacenado y su fuente. |
| **Clave** | Identifica de manera única cada instancia de la entidad. | `id_cliente` | Se convierte en la **clave primaria** de la tabla (ver sección 3.1). |

### 2.4. Relaciones

Una **relación** representa cómo se asocian dos o más entidades entre sí: un `CLIENTE` **realiza** `PEDIDOS`; un `EMPLEADO` **trabaja en** un `DEPARTAMENTO`; un `ESTUDIANTE` **se matricula en** un `CURSO`. El Modelo ER no solo identifica que existe una asociación, sino que precisa **cuántas** instancias de cada entidad pueden participar en ella (cardinalidad, sección 3.2) y si esa participación es **obligatoria u opcional** (sección 3.3).

---

## 3. Arquitectura y componentes

### 3.1. Claves: el mecanismo de identificación y relación

Las **claves** son el componente que permite, por un lado, identificar de forma única cada instancia de una entidad y, por otro, establecer las relaciones entre entidades una vez transformadas en tablas.

| Tipo de clave | Definición |
|---|---|
| **Clave candidata (*candidate key*)** | Cualquier atributo, o combinación de atributos, que puede identificar de forma única cada instancia de una entidad. Una entidad puede tener varias claves candidatas (por ejemplo, `id_empleado`, `numero_documento` y `correo_corporativo` pueden ser todas candidatas si cada una es única). |
| **Clave primaria (*primary key*, PK)** | La clave candidata que se **selecciona** como identificador oficial de la entidad/tabla. No admite valores nulos ni duplicados, y cada tabla tiene exactamente una. |
| **Clave alterna (*alternate key*)** | Las claves candidatas que **no** fueron elegidas como primaria, pero que aun así deben protegerse mediante una restricción `UNIQUE` para preservar su unicidad real en el negocio. |
| **Clave foránea (*foreign key*, FK)** | Un atributo (o conjunto de atributos) de una entidad que referencia la clave primaria de otra entidad, materializando una relación y garantizando la **integridad referencial**: no puede existir un valor de clave foránea que no corresponda a un valor existente en la tabla referenciada. |
| **Clave compuesta (*composite key*)** | Una clave (primaria, candidata o foránea) formada por dos o más columnas, necesaria cuando ningún atributo individual identifica la instancia de forma única (frecuente en entidades débiles y en entidades asociativas, sección 3.4). |
| **Clave natural vs. clave sustituta (*surrogate key*)** | Una **clave natural** proviene de un atributo con significado propio en el negocio (un número de documento, un código de producto ya existente); una **clave sustituta** es un identificador artificial, sin significado de negocio, generado exclusivamente para identificar el registro (un entero autoincremental, un UUID). La elección entre ambas es una decisión de diseño con implicaciones técnicas que se detallan en la sección 5.1. |

### 3.2. Cardinalidad de las relaciones

La **cardinalidad** expresa cuántas instancias de una entidad pueden asociarse con instancias de otra entidad a través de una relación determinada.

| Cardinalidad | Descripción | Ejemplo |
|---|---|---|
| **Uno a uno (1:1)** | Una instancia de A se relaciona con, como máximo, una instancia de B, y viceversa. | `PERSONA` — `PASAPORTE`: una persona tiene un pasaporte, y cada pasaporte pertenece a una sola persona. |
| **Uno a muchos (1:N)** | Una instancia de A puede relacionarse con muchas instancias de B, pero cada instancia de B se relaciona con una sola instancia de A. | `CLIENTE` — `PEDIDO`: un cliente puede tener muchos pedidos; cada pedido pertenece a un solo cliente. Es la cardinalidad más frecuente en los sistemas transaccionales. |
| **Muchos a muchos (N:M)** | Una instancia de A puede relacionarse con muchas instancias de B, y viceversa. | `ESTUDIANTE` — `CURSO`: un estudiante se matricula en varios cursos; un curso tiene varios estudiantes. |

### 3.3. Participación y opcionalidad

La cardinalidad indica **cuántas** asociaciones son posibles; la **participación** (u opcionalidad) indica si esa asociación es **obligatoria** para cada instancia o si puede existir sin ella. Esto se expresa habitualmente mediante un par de valores **(mínimo, máximo)**:

| Notación | Significado |
|---|---|
| `(0,1)` | Cero o una asociación (opcional, como máximo una). |
| `(1,1)` | Exactamente una asociación (obligatoria, no puede ser más de una). |
| `(0,N)` | Cero o muchas asociaciones (opcional, sin límite superior). |
| `(1,N)` | Una o muchas asociaciones (obligatoria, al menos una). |

**Ejemplo**: en la relación `CLIENTE`–`PEDIDO`, un cliente puede existir sin haber realizado ningún pedido todavía, pero un pedido no puede existir sin estar asociado a un cliente:

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

Esta distinción es la que determina, en el modelo relacional, si una columna de clave foránea admitirá valores `NULL` o deberá declararse `NOT NULL`: la opcionalidad del modelo ER se traduce directamente en una restricción concreta sobre la tabla.

### 3.4. Entidad asociativa (resolviendo las relaciones N:M)

Una relación **muchos a muchos** no puede representarse directamente mediante una clave foránea simple, porque ninguna de las dos tablas podría almacenar, en una sola columna, múltiples referencias hacia la otra sin violar la atomicidad de los datos. Se resuelve mediante una **entidad asociativa** (también llamada *tabla puente* o *tabla intermedia*): una nueva entidad que participa en dos relaciones **1:N**, una hacia cada una de las entidades originales.

```text
ESTUDIANTE  N -------- M  CURSO

se transforma en:

ESTUDIANTE  1 ---- N  MATRICULA  N ---- 1  CURSO
```

Es importante notar que la entidad asociativa **no es un simple artefacto técnico**: con frecuencia tiene sentido propio dentro del negocio y **atributos propios** que no pertenecen ni a una entidad ni a la otra, sino a la relación en sí misma. En el ejemplo anterior, `MATRICULA` puede tener sus propios atributos: `fecha_matricula`, `nota_final`, `estado`, información que describe la matrícula como hecho concreto, no al estudiante ni al curso por separado.

### 3.5. Notaciones gráficas

Existen varias convenciones para representar gráficamente un modelo ER; las dos más extendidas son:

- **Notación de Chen**: la notación original, que usa rectángulos para entidades, óvalos para atributos (óvalos dobles para los multivaluados, discontinuos para los derivados, subrayados para los atributos clave) y rombos para las relaciones.
- **Notación Crow's Foot (pata de cuervo)**: la más utilizada actualmente en herramientas de modelado, donde la cardinalidad y la opcionalidad se representan mediante símbolos en los extremos de las líneas que conectan las entidades (por ejemplo, `||` para "exactamente uno", `o<` para "cero o muchos").

```text
CLIENTE ||------o< PEDIDO
```

Esta línea se interpreta como: un cliente tiene cero o muchos pedidos (`o<`), y cada pedido pertenece a exactamente un cliente (`||`), combinando en una sola notación la cardinalidad y la participación descritas en las secciones 3.2 y 3.3.

---

## 4. Funcionamiento interno: del Modelo ER al modelo relacional

### 4.1. Los tres niveles de modelado

Antes de transformar un modelo ER en tablas reales, conviene distinguir tres niveles de abstracción progresivos, cada uno con un propósito distinto:

| Nivel | Qué define | Independencia del motor |
|---|---|---|
| **Conceptual** | Entidades, relaciones y reglas de negocio, en un lenguaje cercano al dominio del negocio. | Totalmente independiente de cualquier motor de base de datos. |
| **Lógico** | Tablas, columnas, claves primarias y foráneas, normalización, pero todavía sin tipos de datos específicos de un motor. | Independiente del motor, aunque ya expresado en términos relacionales. |
| **Físico** | Implementación concreta: tipos de datos exactos, restricciones, índices, mecanismos de generación de identificadores, particionamiento, tablespaces. | Específico de un motor (PostgreSQL, Oracle Database), y puede variar incluso entre versiones de un mismo motor. |

El Modelo ER, tal como se ha descrito hasta aquí, corresponde al **nivel conceptual** (y, en su versión más detallada con atributos y claves definidos, ya se acerca al **nivel lógico**). El trabajo de un DBA incluye llevar ese diseño hasta el **nivel físico**, tomando decisiones que ya son propias del motor concreto que administrará esos datos.

### 4.2. Reglas generales de transformación

El paso del modelo ER al modelo relacional sigue un conjunto de reglas sistemáticas:

1. **Entidad fuerte → Tabla**: cada entidad fuerte se transforma en una tabla independiente, con su propia clave primaria.
2. **Atributo simple → Columna**: cada atributo simple se convierte en una columna de la tabla correspondiente.
3. **Atributo clave → `PRIMARY KEY`**: el atributo identificador de la entidad se declara como clave primaria de la tabla.
4. **Atributo compuesto → Varias columnas (o tabla aparte)**: se descompone en sus componentes como columnas independientes si no se necesita consultarlos como una unidad separada; se traslada a una tabla propia si el componente tiene relaciones propias con otras entidades.
5. **Atributo multivaluado → Tabla independiente**: se crea una tabla relacionada mediante clave foránea hacia la entidad original, nunca una columna que almacene varios valores.
6. **Relación 1:N → Clave foránea en el lado "muchos"**: la clave primaria del lado "uno" se incorpora como columna de clave foránea en la tabla del lado "muchos".
7. **Relación 1:1 → Clave foránea con restricción `UNIQUE`**: se coloca una clave foránea en una de las dos tablas (la elección depende de cuál de las dos entidades tiene participación opcional) y se restringe con `UNIQUE` para impedir que una misma instancia se asocie con más de una del otro lado.
8. **Relación N:M → Tabla asociativa**: se crea una nueva tabla (sección 3.4) que contiene, como mínimo, las claves foráneas hacia ambas entidades, habitualmente combinadas como clave primaria compuesta.
9. **Entidad débil → Tabla con clave compuesta**: la tabla resultante incorpora, como parte de su clave primaria, la clave foránea hacia su entidad propietaria, combinada con su propio atributo discriminador parcial.

### 4.3. Entidad débil transformada

Retomando el ejemplo de la sección 2.2:

```text
EMPLEADO (entidad fuerte)        BENEFICIARIO (entidad débil)
  id_empleado (PK)                 id_empleado (PK, FK)
  nombre                           numero_beneficiario (PK)
                                    nombre
                                    parentesco
```

La clave primaria de `beneficiario` queda compuesta por `(id_empleado, numero_beneficiario)`: el primer componente es, a la vez, la clave foránea que la vincula con su entidad propietaria, exactamente como anticipa la regla 9 anterior.

---

## 5. Conceptos técnicos importantes

### 5.1. Claves naturales frente a claves sustitutas (*surrogate keys*)

Esta es una de las decisiones de diseño más relevantes al transformar el modelo ER en tablas reales, y tiene consecuencias técnicas directas:

- Una **clave natural** (por ejemplo, un número de documento de identidad, un código de producto ya definido por el negocio) tiene la ventaja de tener significado por sí misma, pero el riesgo de que, si cambia en el negocio o resulta no ser tan única como se asumió, su modificación se propague de forma costosa a todas las tablas que la referencian como clave foránea.
- Una **clave sustituta** (un entero autogenerado, un UUID) es estable por definición (nunca cambia porque no tiene significado de negocio que pueda cambiar), simplifica las relaciones entre tablas, y suele ocupar menos espacio e indexarse de forma más eficiente que una clave natural compuesta por varias columnas. Su desventaja es que no aporta significado por sí misma y requiere, casi siempre, una restricción `UNIQUE` adicional sobre la clave natural correspondiente para seguir garantizando su unicidad real en el negocio.

Ambos motores ofrecen mecanismos nativos para generar claves sustitutas numéricas de forma automática, aunque con una evolución histórica distinta:

- **PostgreSQL**: el mecanismo subyacente es siempre una **secuencia** (`SEQUENCE`), un objeto independiente que genera valores incrementales. El tipo `serial`/`bigserial` (una convención histórica de PostgreSQL) crea automáticamente una secuencia asociada a la columna; desde PostgreSQL 10, la sintaxis estándar **`GENERATED ALWAYS AS IDENTITY`** cumple el mismo propósito siguiendo más de cerca el estándar SQL, y es la forma recomendada actualmente.
- **Oracle Database**: históricamente, antes de la versión 12c, la generación automática de claves se implementaba combinando una **secuencia** (`CREATE SEQUENCE`) con un *trigger* que asignaba su siguiente valor en cada `INSERT`. Desde Oracle Database 12c, existe la sintaxis estándar **`GENERATED ALWAYS AS IDENTITY`**, equivalente en su propósito a la de PostgreSQL, que internamente sigue apoyándose en una secuencia administrada por el propio motor, sin necesidad de un *trigger* explícito.

### 5.2. Integridad referencial y acciones ante modificaciones (`ON DELETE` / `ON UPDATE`)

Una clave foránea no solo exige que el valor referenciado exista: también permite definir **qué debe ocurrir** si el registro referenciado en la tabla "padre" se modifica o se elimina. Esto se define mediante cláusulas de acción referencial, soportadas (con la misma semántica general) tanto en PostgreSQL como en Oracle Database:

| Acción | Comportamiento |
|---|---|
| `RESTRICT` / `NO ACTION` | Impide la eliminación o modificación del registro padre si existen registros hijos que lo referencian. |
| `CASCADE` | Propaga la eliminación o modificación hacia los registros hijos correspondientes. |
| `SET NULL` | Al eliminar o modificar el padre, la clave foránea del hijo se establece en `NULL` (solo válido si la columna admite valores nulos, lo cual depende de la opcionalidad definida en el modelo ER, sección 3.3). |
| `SET DEFAULT` | Al eliminar o modificar el padre, la clave foránea del hijo toma su valor por defecto definido. |

La elección de una acción u otra **no es un detalle técnico menor**: depende directamente de la regla de negocio que el modelo ER debió capturar. Por ejemplo, si un `PEDIDO` requiere obligatoriamente un `CLIENTE` (participación `(1,1)`), normalmente no tendría sentido permitir `SET NULL`; la pregunta de negocio real (¿se puede eliminar un cliente que ya tiene pedidos?) determina si corresponde `RESTRICT` o `CASCADE`.

### 5.3. Relación entre el Modelo ER y la normalización

El Modelo ER y la **normalización** son conceptos relacionados pero distintos: el Modelo ER identifica qué entidades y relaciones existen en el negocio; la normalización es el proceso posterior que verifica y ajusta esas tablas para eliminar redundancias y evitar anomalías de actualización, inserción o eliminación, aplicando un conjunto progresivo de reglas (Primera, Segunda y Tercera Forma Normal, entre otras). Un modelo ER bien construido —en particular, uno que identifica correctamente los atributos multivaluados y compuestos, y que no mezcla atributos de distintas entidades dentro de una sola— suele acercarse de forma natural a un diseño ya normalizado, pero ambos procesos son analíticamente distintos y se estudian con mayor profundidad en un tema dedicado.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos: muestran cómo los conceptos anteriores se traducen en estructuras reales en cada motor. No son una secuencia de pasos para ejecutar.

### 6.1. Relación 1:N con clave foránea (PostgreSQL)

```sql
CREATE TABLE cliente (
    id_cliente  INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre      VARCHAR(100) NOT NULL,
    correo      VARCHAR(150) UNIQUE
);

CREATE TABLE pedido (
    id_pedido   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente  INTEGER NOT NULL,
    fecha       DATE NOT NULL DEFAULT CURRENT_DATE,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES cliente (id_cliente)
        ON DELETE RESTRICT
);
```

La columna `id_cliente` en `pedido` materializa la relación `CLIENTE (1) — (N) PEDIDO`; su declaración `NOT NULL` refleja que la participación de `PEDIDO` en la relación es obligatoria `(1,1)`, y `ON DELETE RESTRICT` impide eliminar un cliente mientras existan pedidos asociados a él.

### 6.2. La misma relación 1:N (Oracle Database)

```sql
CREATE TABLE cliente (
    id_cliente  NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre      VARCHAR2(100) NOT NULL,
    correo      VARCHAR2(150) UNIQUE
);

CREATE TABLE pedido (
    id_pedido   NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente  NUMBER NOT NULL,
    fecha       DATE DEFAULT SYSDATE NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES cliente (id_cliente)
);
```

El mismo diseño conceptual se expresa con los tipos de datos propios de Oracle (`NUMBER`, `VARCHAR2`, `SYSDATE`) y su propia sintaxis de columna identidad (disponible desde la versión 12c, equivalente en propósito a la de PostgreSQL, como se explicó en la sección 5.1), ilustrando que el **modelo lógico es el mismo**, pero su **implementación física** difiere según el motor.

### 6.3. Resolución de una relación N:M mediante entidad asociativa

```sql
CREATE TABLE estudiante (
    id_estudiante INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre        VARCHAR(100) NOT NULL
);

CREATE TABLE curso (
    id_curso INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre   VARCHAR(100) NOT NULL
);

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

La tabla `matricula` es la entidad asociativa descrita en la sección 3.4: su clave primaria compuesta `(id_estudiante, id_curso)` impide que un mismo estudiante se matricule dos veces en el mismo curso, y el atributo `nota_final` ilustra cómo una relación N:M puede tener información propia que no pertenece a ninguna de las dos entidades originales por separado.

### 6.4. Atributo multivaluado resuelto como tabla independiente

```sql
CREATE TABLE telefono_cliente (
    id_telefono INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente  INTEGER NOT NULL,
    telefono    VARCHAR(20) NOT NULL,

    CONSTRAINT fk_telefono_cliente
        FOREIGN KEY (id_cliente) REFERENCES cliente (id_cliente)
        ON DELETE CASCADE
);
```

Permite que un mismo cliente tenga múltiples números telefónicos (regla 5 de la sección 4.2), en lugar de almacenarlos como una lista separada por comas dentro de una sola columna, lo cual impediría consultar, indexar o validar cada número de forma independiente.

---

## 7. Enfoque profesional DBA

- **Leer esquemas existentes como un modelo ER implícito**: ante una base de datos heredada, el DBA debe poder reconstruir mentalmente, a partir de las tablas, claves primarias y foráneas existentes, cuáles son las entidades, relaciones y reglas de participación que el diseño original pretendía representar, incluso sin documentación formal.
- **Participar en revisiones de diseño antes de la implementación**: detectar en el modelo ER (o en el modelo lógico derivado de él) relaciones mal definidas, cardinalidades incorrectas o atributos multivaluados no resueltos es mucho menos costoso que corregirlos después de que la tabla ya tiene datos de producción y aplicaciones dependientes.
- **Evaluar el impacto de las acciones referenciales**: decidir entre `RESTRICT`, `CASCADE` o `SET NULL` (sección 5.2) tiene consecuencias operativas reales (por ejemplo, un `ON DELETE CASCADE` mal aplicado puede eliminar en cadena mucha más información de la que el usuario que ejecutó la operación esperaba); el DBA debe verificar que estas acciones reflejen la regla de negocio real, no una elección arbitraria o por comodidad.
- **Entender la relación entre el diseño ER y el rendimiento**: toda clave foránea implica, en la práctica, columnas que se usarán frecuentemente en combinaciones (*joins*) entre tablas; el DBA debe asegurarse de que esas columnas estén correctamente indexadas, y de que las relaciones N:M resueltas mediante tablas asociativas no se conviertan en cuellos de botella por falta de índices sobre sus claves foráneas.
- **Distinguir los tres niveles de modelado al comunicarse con distintos interlocutores**: con analistas de negocio, el DBA debe poder hablar en términos del modelo conceptual (entidades y relaciones); con desarrolladores, en términos del modelo lógico; y al implementar o afinar el sistema, debe dominar el modelo físico específico del motor administrado.
- **Elegir con criterio entre claves naturales y sustitutas**: una decisión que el DBA debe poder argumentar técnicamente (estabilidad del valor, tamaño, rendimiento de índices), no limitarse a replicar una convención por costumbre.
- **Detectar relaciones muchos a muchos no resueltas**: un error de diseño frecuente es intentar representar una relación N:M mediante columnas repetidas o listas de valores dentro de una sola columna; el DBA debe poder identificar este patrón y proponer la entidad asociativa correspondiente.

---

## 8. Consideraciones técnicas

- **El modelo ER no sustituye a la normalización, ni viceversa**: son herramientas complementarias (sección 5.3); un modelo ER correctamente construido facilita la normalización posterior, pero no la garantiza automáticamente.
- **Una cardinalidad mal identificada es costosa de corregir después**: diseñar una relación como `1:1` cuando en realidad el negocio permite `1:N` (o a la inversa) limita incorrectamente qué información puede almacenarse, y corregirlo una vez el sistema está en producción, con datos y aplicaciones dependientes, implica cambios estructurales de mayor riesgo.
- **No definir correctamente la opcionalidad genera dos tipos de problema simétricos**: permitir `NULL` en una columna que el negocio exige como obligatoria abre la puerta a datos incompletos; exigir un valor que el negocio permite dejar vacío fuerza a las aplicaciones a inventar valores ficticios para poder insertar un registro.
- **Las entidades débiles y las claves compuestas incrementan la complejidad de las relaciones dependientes**: toda tabla que referencie a una entidad débil debe replicar, como parte de su propia clave foránea, la clave compuesta completa de esa entidad, lo que puede volver más compleja la estructura si la dependencia se extiende a varios niveles.
- **Los atributos derivados no almacenados tienen un costo de cómputo en cada consulta**: la decisión de no almacenar un atributo derivado (como la edad, calculada desde la fecha de nacimiento) evita inconsistencias, pero implica recalcularlo cada vez que se consulta; en consultas muy frecuentes sobre grandes volúmenes, esto puede ser una consideración de rendimiento a evaluar, sin que ello implique necesariamente volver a almacenarlo de forma redundante.
- **La sintaxis de columnas identidad no es intercambiable entre motores sin verificar la versión**: `GENERATED ALWAYS AS IDENTITY` está disponible en PostgreSQL desde la versión 10 y en Oracle Database desde la versión 12c; en versiones anteriores de cada motor, la generación de claves sustitutas requiere los mecanismos previos descritos en la sección 5.1 (secuencias explícitas, con o sin *trigger* según el motor).

---

## 9. Resumen conceptual

- El **Modelo Entidad-Relación** es una técnica de modelado conceptual que representa la información de un sistema mediante **entidades**, **atributos** y **relaciones**, de forma independiente del motor de base de datos que finalmente la almacenará.
- Las **entidades** pueden ser **fuertes** (identificables por sí mismas) o **débiles** (dependientes de otra entidad para su identificación); los **atributos** se clasifican en simples, compuestos, multivaluados, derivados y clave, y cada tipo tiene una transformación propia al modelo relacional.
- Las **claves** (candidata, primaria, alterna, foránea, compuesta, natural o sustituta) son el mecanismo que identifica cada registro y materializa las relaciones entre tablas; la **cardinalidad** (1:1, 1:N, N:M) y la **participación/opcionalidad** determinan cómo se restringen esas relaciones.
- Las relaciones **muchos a muchos** se resuelven siempre mediante una **entidad asociativa** (tabla intermedia), que puede además tener atributos propios de la relación.
- El paso del modelo ER al modelo relacional sigue reglas sistemáticas de transformación, y se desarrolla a través de tres niveles de abstracción progresivos: **conceptual, lógico y físico**, siendo este último el único específico de un motor concreto (PostgreSQL u Oracle Database).
- Decisiones como elegir entre clave natural o sustituta, y definir correctamente las acciones referenciales (`ON DELETE`/`ON UPDATE`), no son detalles menores de sintaxis: son decisiones de diseño con consecuencias directas sobre la integridad, el rendimiento y el comportamiento del sistema en producción.

---

## Referencias y documentación oficial

- PostgreSQL — [Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
- PostgreSQL — [Constraints (Primary Keys, Foreign Keys, Unique)](https://www.postgresql.org/docs/current/ddl-constraints.html)
- Oracle Database — [SQL Language Reference — Identity Columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- Oracle Database — [Database Concepts — Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- IBM — [Entity Relationship Diagram](https://www.ibm.com/think/topics/entity-relationship-diagram)
