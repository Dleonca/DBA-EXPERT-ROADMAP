# Entidades y Atributos

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Entidades y atributos

---

## 1. Introducción

Las **entidades** y los **atributos** son los dos componentes más elementales del Modelo Entidad-Relación (ver el tema **Modelo ER**): una entidad representa un objeto, persona, lugar o concepto del mundo real sobre el que un sistema necesita almacenar información, y un atributo representa cada característica concreta de ese objeto que se desea registrar.

Aunque a nivel conceptual son ideas sencillas de enunciar, su correcta identificación y clasificación es uno de los pasos que más determina la calidad del diseño final de una base de datos: decidir si un elemento del negocio debe modelarse como una entidad independiente o como un simple atributo de otra entidad, o decidir qué tipo de atributo es cada característica (simple, compuesto, multivaluado, derivado), condiciona directamente cómo se transformarán esos conceptos en tablas, columnas y restricciones, y qué tan bien ese diseño resistirá la evolución futura del negocio.

Para un DBA, este tema tiene una doble relevancia. Por un lado, participa en el **diseño** de nuevas estructuras, donde debe saber identificar correctamente entidades y clasificar atributos antes de escribir una sola sentencia `CREATE TABLE`. Por otro lado, con mucha mayor frecuencia en la práctica profesional, debe **interpretar** estructuras ya existentes: al observar una tabla con sus columnas, el DBA necesita poder reconocer qué entidad representa, qué tipo de atributo es cada columna, y si el diseño físico que tiene delante refleja fielmente las reglas del negocio o, por el contrario, arrastra decisiones de modelado deficientes que convendría corregir.

---

## 2. Fundamentos y conceptos

### 2.1. Entidad, instancia, tabla y fila: cuatro niveles que no deben confundirse

Antes de clasificar entidades y atributos, es indispensable fijar con precisión cuatro términos que se usan en capas distintas de abstracción:

| Término | Nivel | Qué representa |
|---|---|---|
| **Entidad** | Conceptual | El concepto general (`CLIENTE`, `EMPLEADO`). |
| **Instancia** | Conceptual | Un elemento individual y concreto de esa entidad (el cliente "Carlos Pérez"). |
| **Tabla** | Físico/relacional | La estructura que implementa la entidad en el motor de base de datos. |
| **Fila (registro)** | Físico/relacional | La implementación concreta de una instancia dentro de la tabla. |

Esta distinción evita un error conceptual frecuente: tratar "entidad" y "tabla" como si fueran siempre sinónimos exactos. En la gran mayoría de los casos una entidad se traduce en una tabla, pero, como se verá en la sección 2.3, no todo lo que aparece como "elemento" en los requisitos de un sistema debe convertirse necesariamente en su propia entidad/tabla.

### 2.2. Criterios para identificar una entidad

La pregunta de fondo para decidir si un elemento del negocio debe modelarse como entidad es: **¿sobre este elemento necesitamos almacenar información de forma independiente, con varias instancias y características propias?**

Un elemento tiende a ser una entidad cuando:

1. Tiene información propia que el sistema necesita almacenar.
2. Puede tener varias instancias (varios clientes, varios productos).
3. Tiene varias características (atributos) que lo describen.
4. Necesita un identificador propio para distinguir cada instancia.
5. Puede relacionarse con otras entidades del modelo.
6. Tiene relevancia directa dentro de las reglas del negocio que el sistema debe soportar.

### 2.3. El límite entre entidad y atributo: una decisión que depende del negocio, no de una regla fija

Un mismo concepto del mundo real puede modelarse como **entidad independiente** o como **simple atributo** de otra entidad, y la decisión correcta depende exclusivamente de qué necesita el sistema, no de una regla universal.

**Ejemplo**: el concepto `CATEGORÍA` de un producto.

- Si el sistema solo necesita una clasificación simple, sin información adicional que administrar sobre la categoría (sin descripción, sin estado, sin reglas propias), puede bastar con un **atributo** `categoria` dentro de la tabla `producto`.
- Si el sistema necesita administrar las categorías como tal —su descripción, su estado, sus propias reglas, o relacionarlas con otras entidades—, entonces `CATEGORÍA` debe modelarse como una **entidad** independiente, relacionada con `PRODUCTO` mediante una clave foránea.

Esta misma pregunta se repite constantemente en el diseño real: una "dirección" puede ser un atributo compuesto de `CLIENTE`, o puede convertirse en una entidad `DIRECCION` independiente si un mismo cliente puede tener varias direcciones que necesitan administrarse por separado (facturación, envío). No existe una respuesta correcta en abstracto: depende de los requisitos del negocio que el modelo debe representar.

---

## 3. Arquitectura y componentes

### 3.1. Clasificación de las entidades

Más allá de la distinción entre entidad fuerte y débil (desarrollada en profundidad en el tema **Modelo ER**), conviene reforzar aquí los dos tipos que un DBA encuentra con mayor frecuencia al interpretar esquemas reales:

- **Entidad fuerte**: se identifica de forma independiente, mediante un atributo propio (su propia clave primaria). La gran mayoría de las entidades centrales de un negocio (`CLIENTE`, `PRODUCTO`, `EMPLEADO`, `DEPARTAMENTO`) son de este tipo.
- **Entidad débil**: su identificación depende de otra entidad (la *entidad propietaria*); su clave primaria se compone, al menos en parte, de la clave de esa entidad propietaria combinada con un discriminador propio (ver ejemplo de `BENEFICIARIO` respecto de `EMPLEADO` en el tema **Modelo ER**).
- **Entidad asociativa**: resuelve una relación muchos a muchos entre dos entidades, y con frecuencia incorpora **atributos propios de la relación** que no pertenecen a ninguna de las dos entidades originales (por ejemplo, `MATRICULA` entre `ESTUDIANTE` y `CURSO`, con sus propios atributos `fecha_matricula` y `nota_final`).

### 3.2. Clasificación de los atributos

Los atributos se clasifican según cuatro criterios distintos, que pueden combinarse entre sí para un mismo atributo (un atributo puede ser, simultáneamente, simple, monovalorado y obligatorio):

#### Según su divisibilidad

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Simple (atómico)** | No se descompone en partes significativas para el sistema. | `edad`, `salario` |
| **Compuesto** | Puede dividirse en componentes con sentido propio. | `direccion` → calle, ciudad, código postal |

#### Según la cantidad de valores que admite por instancia

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Monovalorado** | Tiene un único valor por cada instancia de la entidad. | `fecha_nacimiento` |
| **Multivaluado** | Puede tener varios valores simultáneos para la misma instancia. | Los teléfonos de un cliente |

#### Según su forma de obtención

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Almacenado (base)** | Su valor se captura y se guarda directamente. | `fecha_nacimiento` |
| **Derivado** | Su valor puede calcularse a partir de otros atributos. | `edad`, calculable desde `fecha_nacimiento` |

#### Según su función dentro de la identificación y la obligatoriedad

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Clave (identificador)** | Permite identificar de forma única cada instancia. | `id_cliente` |
| **Obligatorio** | Debe tener un valor para toda instancia. | `nombre` |
| **Opcional** | Puede no tener valor para algunas instancias. | `telefono_secundario` |

### 3.3. El dominio de un atributo

El **dominio** de un atributo es el conjunto de valores que ese atributo puede legítimamente tomar, según las reglas del negocio. Por ejemplo, el dominio del atributo `estado_pedido` podría limitarse a los valores `PENDIENTE`, `PAGADO`, `ENVIADO` y `CANCELADO`; el dominio de `salario` podría limitarse a valores numéricos no negativos.

El dominio no debe confundirse con el **tipo de dato**: el tipo de dato (`VARCHAR`, `NUMERIC`, `DATE`) define una **categoría general** de valores posibles a nivel del motor; el dominio es una regla **más específica**, propia del negocio, que puede requerir mecanismos adicionales (restricciones `CHECK`, tipos de dominio definidos por el usuario) para hacerse cumplir dentro del motor, como se detalla en la sección 5.2.

---

## 4. Funcionamiento interno: de entidades y atributos a estructuras físicas

### 4.1. Transformación general

Como se describió con mayor detalle en el tema **Modelo ER**, cada tipo de atributo sigue una regla de transformación propia al pasar del modelo conceptual al modelo físico:

| Elemento conceptual | Transformación habitual |
|---|---|
| Entidad | Tabla |
| Atributo simple | Columna |
| Atributo compuesto | Varias columnas independientes, o una tabla aparte si el componente tiene relaciones propias |
| Atributo multivaluado | Tabla independiente relacionada mediante clave foránea |
| Atributo derivado | Habitualmente **no** se almacena como columna; se calcula en la consulta (ver sección 4.3 para la alternativa de columna generada) |
| Atributo clave | `PRIMARY KEY` de la tabla |

### 4.2. Qué ocurre internamente cuando se declara una columna

Al ejecutar una sentencia que define una columna (por ejemplo, dentro de un `CREATE TABLE`), el motor realiza, conceptualmente, los siguientes pasos:

1. **Registra la columna en el catálogo del sistema** (el diccionario de datos interno del motor): su nombre, su posición ordinal dentro de la tabla, su tipo de dato, y si admite valores nulos.
2. **Reserva el tipo de almacenamiento correspondiente**: cada tipo de dato tiene una representación física interna propia (tamaño fijo o variable, codificación), que determina cuánto espacio ocupará cada valor dentro de una fila.
3. **Asocia las restricciones declaradas** (`NOT NULL`, `CHECK`, `DEFAULT`, `UNIQUE`) como metadatos adicionales que el motor validará en cada operación de escritura posterior sobre esa columna.
4. **Actualiza las vistas de catálogo consultables por el DBA**: en PostgreSQL, estas definiciones quedan reflejadas en las vistas estándar `information_schema.columns` y en el catálogo propio `pg_attribute`; en Oracle Database, quedan reflejadas en las vistas del diccionario de datos `USER_TAB_COLUMNS` / `ALL_TAB_COLUMNS` / `DBA_TAB_COLUMNS`.

### 4.3. Atributos derivados: cálculo en consulta frente a columnas generadas

Cuando se decide no almacenar un atributo derivado como un valor fijo (para evitar que quede desactualizado respecto de los atributos de los que depende), existen, en la práctica, dos formas de obtenerlo:

1. **Calcularlo en el momento de la consulta**, mediante una expresión SQL que combina los atributos base (por ejemplo, calculando la edad a partir de la fecha de nacimiento cada vez que se consulta).
2. **Declarar una columna generada (*generated/virtual column*)**, una capacidad que ambos motores ofrecen, aunque con sintaxis propia:
   - **PostgreSQL** ofrece columnas generadas almacenadas mediante `GENERATED ALWAYS AS (expresión) STORED` (disponible desde PostgreSQL 12): el valor se calcula a partir de otras columnas de la misma fila y se almacena físicamente, pero el motor impide que se le asigne un valor directamente por `INSERT`/`UPDATE`, garantizando que nunca queda desincronizado respecto de las columnas de las que depende.
   - **Oracle Database** ofrece una capacidad equivalente mediante **columnas virtuales** (*virtual columns*), definidas con `GENERATED ALWAYS AS (expresión)`, que por defecto no se almacenan físicamente (se calculan en el momento de accederse), aunque pueden indexarse como si fueran columnas reales.

Esta capacidad resuelve, a nivel físico, la tensión descrita en la sección 3.2 entre "no almacenar un derivado para evitar inconsistencias" y "necesitar su valor con frecuencia por razones de rendimiento": una columna generada se mantiene siempre consistente con sus columnas base porque es el propio motor, no la aplicación, quien garantiza su cálculo.

---

## 5. Conceptos técnicos importantes

### 5.1. La regla de integridad de entidad

La **regla de integridad de entidad** (*entity integrity*) es un principio fundamental del modelo relacional: **toda tabla debe tener una clave primaria, y ningún componente de esa clave primaria puede contener un valor `NULL`**. Esta regla no es una convención de buenas prácticas: es aplicada de forma obligatoria por el motor en el momento de declarar una restricción `PRIMARY KEY` (que internamente combina, en ambos motores, una restricción de unicidad con una restricción implícita de no nulidad sobre cada columna que la compone).

Esta regla está directamente conectada con el concepto de **atributo clave** descrito en la sección 3.2: un atributo clave, por definición, no puede admitir ausencia de valor, porque dejaría de cumplir su función de identificar de forma confiable cada instancia.

### 5.2. Mecanismos para controlar el dominio de un atributo

Controlar el dominio de un atributo (sección 3.3) dentro del motor se logra combinando distintos mecanismos, con diferencias relevantes entre PostgreSQL y Oracle Database:

- **Tipo de dato**: la primera capa de control, que acota la categoría general de valores (un `DATE` no admite un texto arbitrario).
- **Restricción `CHECK`**: permite expresar reglas de dominio más específicas, como limitar `estado_pedido` a un conjunto de valores concretos, o exigir que `salario` sea no negativo.
- **Dominio definido por el usuario (*domain*)**: **PostgreSQL** permite crear explícitamente un tipo de dominio reutilizable mediante `CREATE DOMAIN`, que encapsula un tipo base junto con restricciones asociadas, de forma que ese dominio pueda reutilizarse en varias columnas o tablas sin repetir la misma restricción `CHECK` una y otra vez. **Oracle Database no ofrece un equivalente directo a `CREATE DOMAIN`**; el control de dominio reutilizable en Oracle se logra habitualmente mediante restricciones `CHECK` repetidas en cada tabla, mediante **subtipos** en el contexto de PL/SQL, o mediante tipos de objeto definidos por el usuario cuando el caso lo justifica.

### 5.3. NULL y lógica de tres valores

El valor `NULL` representa la **ausencia de información** (un valor desconocido, no aplicable o aún no capturado), y no debe confundirse con cero, con una cadena vacía, o con el valor booleano falso: son conceptualmente distintos, y el motor los trata de forma diferente. En SQL, la presencia de `NULL` introduce una **lógica de tres valores** (verdadero, falso, y *desconocido*): cualquier comparación directa contra `NULL` (por ejemplo, `columna = NULL`) no produce verdadero ni falso, sino *desconocido*, razón por la cual deben usarse los operadores específicos (`IS NULL`, `IS NOT NULL`) para evaluar la ausencia de valor.

Esta distinción es relevante al clasificar un atributo como **obligatorio** u **opcional** (sección 3.2): un atributo obligatorio se declara `NOT NULL` precisamente para impedir que el motor acepte la ausencia de información en un campo que el negocio exige conocer siempre.

### 5.4. Tipos de datos: equivalencias generales entre PostgreSQL y Oracle Database

Al transformar atributos en columnas físicas, cada motor ofrece su propio catálogo de tipos de datos. La siguiente tabla resume las equivalencias más utilizadas, sin asumir que su comportamiento interno es idéntico entre ambos motores:

| Categoría | PostgreSQL | Oracle Database |
|---|---|---|
| Entero | `SMALLINT`, `INTEGER`, `BIGINT` | `NUMBER` (sin decimales, o con precisión y escala definida), `PLS_INTEGER` en PL/SQL |
| Decimal exacto | `NUMERIC(p,s)` | `NUMBER(p,s)` |
| Texto de longitud variable acotada | `VARCHAR(n)` | `VARCHAR2(n)` |
| Texto de longitud variable sin límite práctico definido a priori | `TEXT` | `CLOB` (para textos muy extensos; `VARCHAR2` tiene un límite máximo propio según configuración) |
| Fecha (sin hora) | `DATE` | `DATE` (en Oracle, `DATE` almacena también una componente de hora, a diferencia de PostgreSQL) |
| Fecha y hora | `TIMESTAMP` | `TIMESTAMP` |
| Verdadero/falso | `BOOLEAN` | Sin tipo booleano nativo en SQL hasta versiones recientes (Oracle Database 23c introduce `BOOLEAN` en SQL); tradicionalmente se modela mediante `NUMBER(1)` o `CHAR(1)` con una restricción `CHECK` |
| Identificador universal | `UUID` | No existe un tipo nativo equivalente; se modela habitualmente como `RAW(16)` o `VARCHAR2(36)` |

> **Advertencia importante**: estas equivalencias son una guía general de correspondencia conceptual, no una afirmación de que ambos tipos se comporten de forma idéntica a nivel interno (precisión, rango, almacenamiento). Antes de dar por válida una equivalencia en un diseño real, se debe consultar la documentación oficial de la versión exacta del motor administrado.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos: muestran cómo los conceptos de entidad y atributo se reflejan en estructuras reales. No son una secuencia de pasos para ejecutar.

### 6.1. Atributo multivaluado resuelto como tabla independiente (PostgreSQL)

```sql
CREATE TABLE cliente (
    id_cliente INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre     VARCHAR(100) NOT NULL
);

CREATE TABLE telefono_cliente (
    id_telefono INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente  INTEGER NOT NULL REFERENCES cliente (id_cliente),
    telefono    VARCHAR(20) NOT NULL
);
```

El atributo multivaluado `telefonos` del concepto `CLIENTE` no se representa como una columna que almacene varios valores, sino como una tabla relacionada, permitiendo que cada número telefónico sea un dato consultable, validable y modificable de forma independiente.

### 6.2. Dominio reutilizable mediante `CREATE DOMAIN` (PostgreSQL)

```sql
CREATE DOMAIN estado_pedido_valido AS VARCHAR(20)
    CHECK (VALUE IN ('PENDIENTE', 'PAGADO', 'ENVIADO', 'CANCELADO'));

CREATE TABLE pedido (
    id_pedido INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    estado    estado_pedido_valido NOT NULL
);
```

El dominio `estado_pedido_valido` encapsula el tipo base y la regla de valores permitidos en un solo objeto reutilizable; cualquier otra tabla que necesite una columna de estado de pedido puede declararla con ese mismo dominio, sin repetir la restricción `CHECK`.

### 6.3. El mismo control de dominio en Oracle Database (sin `CREATE DOMAIN`)

```sql
CREATE TABLE pedido (
    id_pedido NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    estado    VARCHAR2(20) NOT NULL,

    CONSTRAINT chk_pedido_estado
        CHECK (estado IN ('PENDIENTE', 'PAGADO', 'ENVIADO', 'CANCELADO'))
);
```

Al no existir un equivalente directo a `CREATE DOMAIN` en Oracle Database (sección 5.2), la misma regla de dominio se expresa repitiendo la restricción `CHECK` directamente en cada tabla que la necesite.

### 6.4. Columna generada para un atributo derivado

```sql
-- PostgreSQL (columna generada almacenada)
CREATE TABLE factura (
    id_factura   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cantidad     NUMERIC(10,2) NOT NULL,
    precio_unit  NUMERIC(10,2) NOT NULL,
    total        NUMERIC(10,2) GENERATED ALWAYS AS (cantidad * precio_unit) STORED
);
```

```sql
-- Oracle Database (columna virtual)
CREATE TABLE factura (
    id_factura   NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cantidad     NUMBER(10,2) NOT NULL,
    precio_unit  NUMBER(10,2) NOT NULL,
    total        NUMBER(10,2) GENERATED ALWAYS AS (cantidad * precio_unit)
);
```

En ambos casos, `total` es un atributo derivado (sección 3.2) que el propio motor calcula automáticamente a partir de `cantidad` y `precio_unit`, sin que la aplicación pueda asignarle directamente un valor inconsistente con esas dos columnas base.

### 6.5. Consultar el catálogo del motor para reconocer entidades y atributos ya existentes

```sql
-- PostgreSQL
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'empleado'
ORDER BY ordinal_position;
```

```sql
-- Oracle Database
SELECT column_name, data_type, nullable
FROM user_tab_columns
WHERE table_name = 'EMPLEADO'
ORDER BY column_id;
```

Ambas consultas permiten al DBA reconstruir, a partir del catálogo del motor, qué atributos (columnas) componen una entidad (tabla) ya existente, sin depender de documentación externa que pueda estar desactualizada.

---

## 7. Enfoque profesional DBA

- **Reconocer el modelo conceptual detrás de un esquema físico**: dado un conjunto de tablas sin documentación, el DBA debe poder identificar qué representa cada tabla como entidad, qué columnas son atributos clave, cuáles son derivados mal implementados (almacenados sin control de consistencia), y cuáles reflejan atributos multivaluados resueltos correctamente o, por el contrario, "aplanados" incorrectamente en una sola columna.
- **Cuestionar decisiones de "entidad vs. atributo" durante el diseño**: cuando un elemento se modela como atributo simple pero el negocio ya muestra señales de necesitar administrarlo con reglas propias (estados, descripciones, relaciones), el DBA debe poder anticipar que convertirlo más adelante en una entidad independiente implicará un cambio estructural más costoso que diseñarlo correctamente desde el inicio.
- **Elegir mecanismos de control de dominio apropiados al motor administrado**: aprovechar `CREATE DOMAIN` en PostgreSQL cuando una misma regla de valores se repetirá en varias tablas; en Oracle Database, evaluar si conviene centralizar esa regla mediante otros mecanismos (subtipos PL/SQL, tablas de referencia) en lugar de duplicar la misma restricción `CHECK` sin control en cada tabla.
- **Decidir con criterio entre calcular en consulta y usar una columna generada/virtual**: una columna generada añade consistencia garantizada por el motor, pero también una dependencia de la versión del motor que la soporta y, en el caso de las columnas almacenadas, un costo de espacio adicional; el DBA debe evaluar ese compromiso según la frecuencia de consulta y el costo real de recalcular el valor en cada lectura.
- **Vigilar la selección de tipos de datos en diseños nuevos y migrados**: elegir un tipo de dato inadecuado (por ejemplo, un número para almacenar un teléfono, o un texto libre sin restricción para un estado que debería tener un dominio acotado) genera problemas de validación, de rendimiento y de calidad de datos que se detectan, con frecuencia, solo después de que el sistema ya está en producción.
- **Aplicar la regla de integridad de entidad sin excepciones**: verificar que toda tabla nueva (y, al auditar tablas heredadas, toda tabla existente) tenga definida una clave primaria válida es una de las revisiones más básicas, y a la vez más frecuentemente descuidadas, en el diseño de bases de datos empresariales.
- **Distinguir claramente `NULL` de otros valores "vacíos" al definir obligatoriedad**: el DBA debe evaluar, para cada atributo, si el negocio realmente permite la ausencia de información (lo que justifica `NULL`) o si lo que se necesita es, en cambio, un valor por defecto definido (`DEFAULT`) para los casos en que el dato aún no se ha capturado.

---

## 8. Consideraciones técnicas

- **La clasificación de un atributo no es siempre permanente**: un atributo que hoy es monovalorado (por ejemplo, un único correo electrónico por cliente) puede convertirse, por un cambio en las reglas del negocio, en multivaluado (varios correos por cliente); el diseño debe poder evolucionar sin obligar a una reescritura completa del modelo, lo que refuerza la importancia de modelar desde el inicio con atención a este tipo de señales.
- **Los atributos derivados almacenados sin control generan deuda de datos**: si se decide almacenar un valor derivado (por ejemplo, por razones de rendimiento) sin usar una columna generada ni un mecanismo equivalente que garantice su recomputación, la responsabilidad de mantenerlo sincronizado recae en la aplicación o en procesos adicionales, con el riesgo de que, tarde o temprano, quede desactualizado respecto de los datos que debería reflejar.
- **No todas las capacidades de columnas generadas/virtuales están disponibles en todas las versiones**: las columnas generadas almacenadas de PostgreSQL requieren la versión 12 o superior; las columnas virtuales de Oracle existen desde versiones anteriores, pero sus capacidades (por ejemplo, su indexación) pueden variar según la versión administrada.
- **La ausencia de `CREATE DOMAIN` en Oracle no es una limitación menor en diseños con muchas reglas de dominio repetidas**: en migraciones entre motores, este es un punto concreto donde el diseño lógico (el dominio como concepto) debe reimplementarse de forma distinta según el motor destino, sin asumir una traducción automática uno a uno.
- **Confundir entidad con atributo en el diseño inicial tiene un costo de corrección creciente con el tiempo**: cuanto más tiempo lleve un sistema en producción con un atributo que debería haber sido una entidad independiente, más aplicaciones, consultas e integraciones dependerán de la estructura incorrecta, incrementando el costo y el riesgo de corregirla.
- **Los tipos de datos "aparentemente equivalentes" entre motores no siempre comparten límites y comportamiento exactos** (sección 5.4): por ejemplo, `DATE` en Oracle incluye una componente horaria que `DATE` en PostgreSQL no tiene; dar por sentada una equivalencia sin verificarla puede introducir errores sutiles en una migración.

---

## 9. Resumen conceptual

- Una **entidad** representa un concepto del negocio sobre el que se almacena información con varias instancias; un **atributo** representa una característica concreta de esa entidad. Decidir si un elemento es entidad o atributo depende de los requisitos reales del negocio, no de una regla universal.
- Los atributos se clasifican según su **divisibilidad** (simple/compuesto), su **cardinalidad de valores** (monovalorado/multivaluado), su **forma de obtención** (almacenado/derivado) y su **función** (clave, obligatorio, opcional).
- El **dominio** de un atributo (los valores que legítimamente puede tomar) es un concepto distinto del tipo de dato, y se controla mediante tipos de dato, restricciones `CHECK`, y, en PostgreSQL, mediante dominios reutilizables (`CREATE DOMAIN`), capacidad sin equivalente directo en Oracle Database.
- La **regla de integridad de entidad** exige que toda tabla tenga una clave primaria válida, sin componentes nulos; el valor `NULL` representa ausencia de información y participa en una lógica de tres valores que exige operadores específicos (`IS NULL`) para evaluarlo correctamente.
- Un atributo derivado puede resolverse calculándolo en cada consulta, o mediante una **columna generada** (PostgreSQL, `GENERATED ALWAYS AS (...) STORED`) o **columna virtual** (Oracle Database, `GENERATED ALWAYS AS (...)`), que garantizan su consistencia automática con las columnas de las que depende.
- Las equivalencias de tipos de datos entre PostgreSQL y Oracle Database son una guía conceptual, no una garantía de comportamiento idéntico; cada motor tiene su propio catálogo de tipos y su propio diccionario de datos (`information_schema` frente a las vistas `USER_TAB_COLUMNS`/`ALL_TAB_COLUMNS`) para consultar la estructura física real de sus entidades.

---

## Referencias y documentación oficial

- PostgreSQL — [Domain Types](https://www.postgresql.org/docs/current/domains.html)
- PostgreSQL — [Generated Columns](https://www.postgresql.org/docs/current/ddl-generated-columns.html)
- PostgreSQL — [The Information Schema](https://www.postgresql.org/docs/current/information-schema.html)
- PostgreSQL — [Data Types](https://www.postgresql.org/docs/current/datatype.html)
- Oracle Database — [SQL Language Reference — Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- Oracle Database — [Database Concepts — Virtual Columns](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- Oracle Database — [Static Data Dictionary Views (USER_TAB_COLUMNS)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
