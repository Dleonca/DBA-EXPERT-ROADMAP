# Normalización de bases de datos: 1FN, 2FN, 3FN y BCNF

## 1. Introducción

La normalización es la disciplina del diseño relacional que organiza los atributos de un esquema en tablas de manera que cada dato se almacene en un único lugar lógico, determinado por las **dependencias funcionales** que existen entre los atributos. No es una técnica exclusiva de un motor de base de datos: es teoría relacional, formulada por Edgar F. Codd y extendida posteriormente por Codd, Boyce y otros autores, y se aplica igual en PostgreSQL, Oracle Database o cualquier otro sistema relacional.

Un DBA necesita dominar la normalización por dos razones complementarias. Primero, porque un esquema mal normalizado produce **anomalías**: dificultades para insertar, actualizar o eliminar información sin provocar inconsistencias. Segundo, porque la decisión de **hasta qué punto** normalizar —y cuándo desnormalizar deliberadamente— es una decisión de diseño con consecuencias directas en el rendimiento, la complejidad de las consultas y la facilidad de mantenimiento. Este documento cubre las cuatro formas normales más utilizadas en el diseño práctico (1FN, 2FN, 3FN y BCNF), los conceptos de dependencia funcional que las sustentan, y las implicaciones de implementarlas en PostgreSQL y Oracle Database.

**Importante sobre el alcance:** las formas normales son un concepto de **diseño lógico**. Ningún motor de base de datos "aplica" automáticamente la normalización ni verifica si un esquema cumple una forma normal determinada; esa verificación es responsabilidad del diseñador. Lo que sí es específico de cada motor es la forma en que se implementan las estructuras resultantes (tipos de clave, restricciones, índices), y eso se señala explícitamente donde corresponda.

---

## 2. Fundamentos y conceptos

### 2.1. El problema que resuelve la normalización

Considérese una tabla que mezcla información de pedidos, clientes y productos en una sola estructura:

| pedido_id | cliente | telefono_cliente | producto | precio |
|---|---|---|---|---|
| 1 | Carlos | 3001111111 | Teclado | 80000 |
| 2 | Carlos | 3001111111 | Mouse | 45000 |
| 3 | Ana | 3002222222 | Monitor | 650000 |
| 4 | Carlos | 3001111111 | Monitor | 650000 |

Esta estructura mezcla hechos sobre tres entidades distintas (cliente, producto, pedido) en una sola tabla. El teléfono de Carlos se repite en cada fila donde aparece, y el precio del monitor se repite cada vez que se vende. Esa redundancia no es solo un desperdicio de espacio: es una fuente de inconsistencia, porque la misma información puede divergir entre filas si se actualiza en unas y no en otras.

### 2.2. Dependencia funcional

Una **dependencia funcional** es la relación fundamental sobre la que se construyen todas las formas normales. Se dice que un atributo (o conjunto de atributos) **A determina funcionalmente** a otro atributo **B**, escrito:

```
A → B
```

cuando, para cada valor posible de A, existe un único valor correspondiente de B. Dicho de otra forma: si dos filas tienen el mismo valor de A, necesariamente deben tener el mismo valor de B.

```
producto_id → nombre_producto, precio
```

Esto significa que conocer el identificador de un producto determina de manera única su nombre y su precio.

Un punto que se pasa por alto con frecuencia: **las dependencias funcionales son reglas de negocio, no patrones observados en los datos actuales.** Que en una tabla de prueba todos los empleados de un mismo departamento tengan el mismo supervisor no demuestra que `departamento_id → supervisor_id`; esa dependencia solo existe si la regla de negocio la garantiza. El diseñador debe derivar las dependencias funcionales de las reglas del dominio, no de una muestra de datos.

### 2.3. Claves candidatas, atributos primos y superclaves

- **Superclave:** cualquier conjunto de atributos que determina funcionalmente a todos los demás atributos de la tabla (es decir, identifica de forma única cada fila, aunque pueda contener atributos redundantes para ese fin).
- **Clave candidata:** una superclave **mínima**: ningún subconjunto propio de ella es también una superclave. Una tabla puede tener varias claves candidatas.
- **Clave primaria:** la clave candidata elegida para identificar las filas en la implementación física.
- **Atributo primo:** atributo que forma parte de al menos una clave candidata.
- **Atributo no primo:** atributo que no forma parte de ninguna clave candidata.

Estos conceptos son indispensables porque las definiciones formales de 2FN, 3FN y BCNF se expresan en términos de qué atributos son primos y qué conjuntos de atributos son superclaves, no en términos de "la clave primaria" únicamente.

### 2.4. Dependencia funcional completa y dependencia parcial

Cuando una clave es compuesta (formada por más de un atributo), es necesario distinguir cómo depende cada atributo no primo de esa clave:

- **Dependencia funcional completa:** un atributo depende de **toda** la clave compuesta, no de un subconjunto de ella.

  ```
  (estudiante_id, curso_id) → nota
  ```

  La nota no tiene sentido sin conocer tanto al estudiante como al curso.

- **Dependencia parcial:** un atributo no primo depende de **una parte** de una clave compuesta, no de la clave completa.

  ```
  (estudiante_id, curso_id) → nombre_estudiante
  ```

  pero en realidad:

  ```
  estudiante_id → nombre_estudiante
  ```

  El nombre del estudiante depende únicamente de `estudiante_id`; arrastrarlo dentro de una tabla cuya clave es `(estudiante_id, curso_id)` introduce redundancia: el nombre se repetirá en cada curso en que el estudiante esté inscrito.

### 2.5. Dependencia transitiva

Ocurre cuando un atributo no primo depende de **otro atributo no primo**, el cual a su vez depende de la clave:

```
empleado_id → departamento_id
departamento_id → nombre_departamento
```

Por transitividad:

```
empleado_id → nombre_departamento
```

El nombre del departamento depende del empleado solo *indirectamente*, a través de `departamento_id`. Esta cadena de dependencia es exactamente lo que busca eliminar la Tercera Forma Normal dentro de una misma tabla.

---

## 3. Arquitectura y componentes

Las formas normales no son reglas aisladas: forman una **jerarquía anidada**, en la que cada forma normal superior exige cumplir todas las anteriores y añade una condición adicional más estricta.

| Forma normal | Exige cumplir | Condición adicional |
|---|---|---|
| 1FN | — | Valores atómicos, sin grupos repetidos, filas identificables de forma única. |
| 2FN | 1FN | Ningún atributo no primo depende parcialmente de una clave candidata. |
| 3FN | 2FN | Ningún atributo no primo depende transitivamente de una clave candidata (a través de otro atributo no primo). |
| BCNF | 3FN | Todo determinante de una dependencia funcional no trivial es una superclave (condición más estricta que 3FN, sin la excepción para atributos primos). |

Por construcción: toda tabla en BCNF está en 3FN; toda tabla en 3FN está en 2FN; toda tabla en 2FN está en 1FN. La relación inversa no se cumple: una tabla puede estar en 3FN sin estar en BCNF.

**Componentes del análisis de normalización de un esquema:**

1. **Identificación de atributos y su dominio** — qué datos existen y qué valores válidos puede tomar cada uno.
2. **Derivación de las dependencias funcionales** a partir de las reglas de negocio.
3. **Determinación de las claves candidatas** a partir de esas dependencias.
4. **Clasificación de atributos** en primos y no primos.
5. **Evaluación de cada forma normal**, en orden, verificando si se cumple la condición adicional correspondiente.
6. **Descomposición** de la tabla cuando no se cumple una forma normal, preservando dos propiedades: unión sin pérdida y conservación de dependencias (ver sección 5).

Este flujo es el mismo independientemente del motor de destino; lo que cambia entre PostgreSQL y Oracle Database es exclusivamente la sintaxis para materializar el resultado (tipos de columna, sintaxis de claves generadas, restricciones disponibles), no el razonamiento de normalización en sí.

---

## 4. Funcionamiento interno

### 4.1. Primera Forma Normal (1FN)

Una tabla está en 1FN cuando:

- Cada celda contiene **un único valor atómico**, de acuerdo con el dominio de la columna (no una lista ni una estructura interna).
- No existen **grupos repetidos** de columnas (como `telefono1`, `telefono2`, `telefono3`).
- Cada fila es identificable de forma única.

**Ejemplo de violación — valores multivaluados en una celda:**

| cliente_id | nombre | telefonos |
|---|---|---|
| 1 | Carlos | 3001111111, 3012222222 |
| 2 | Ana | 3003333333 |

Esto impide filtrar por un teléfono específico, actualizar uno sin afectar a los demás, o relacionar cada teléfono individualmente con otras entidades.

**Corrección — descomposición en dos tablas:**

| cliente_id | nombre |
|---|---|
| 1 | Carlos |
| 2 | Ana |

| telefono_id | cliente_id | telefono |
|---|---|---|
| 1 | 1 | 3001111111 |
| 2 | 1 | 3012222222 |
| 3 | 2 | 3003333333 |

**Ejemplo de violación — grupos repetidos:**

| pedido_id | producto_1 | producto_2 | producto_3 |
|---|---|---|---|
| 1 | Teclado | Mouse | Monitor |
| 2 | Mouse | NULL | NULL |

Esta estructura impone un límite artificial en la cantidad de productos por pedido y obliga a modificar el esquema (agregar columnas) si ese límite crece. La corrección es una tabla de detalle con una fila por combinación pedido-producto:

| pedido_id | producto |
|---|---|
| 1 | Teclado |
| 1 | Mouse |
| 1 | Monitor |
| 2 | Mouse |

**Nota de implementación — PostgreSQL vs. Oracle:** ambos motores permiten, técnicamente, almacenar listas serializadas dentro de una columna (por ejemplo JSON/JSONB en PostgreSQL, o JSON/CLOB en Oracle), lo cual puede ser una decisión de diseño válida para datos semiestructurados que no participan en el modelo relacional del dominio. Pero eso es distinto de violar 1FN: cuando el valor multivaluado representa atributos del dominio que requieren consultarse, filtrarse o relacionarse individualmente (como teléfonos de un cliente), la solución correcta es una tabla relacionada, no una columna semiestructurada.

### 4.2. Segunda Forma Normal (2FN)

Una tabla está en 2FN cuando cumple 1FN y, además, **ningún atributo no primo depende parcialmente de una clave candidata**. Si la clave primaria de una tabla no es compuesta (es un solo atributo), la tabla ya cumple 2FN automáticamente siempre que cumpla 1FN.

**Ejemplo de violación:**

| estudiante_id | curso_id | nombre_estudiante | nombre_curso | nota |
|---|---|---|---|---|
| 1 | 10 | Carlos | SQL | 4.5 |
| 1 | 20 | Carlos | Java | 4.0 |
| 2 | 10 | Ana | SQL | 5.0 |
| 2 | 20 | Ana | Java | 4.8 |

La clave candidata es `(estudiante_id, curso_id)`. Las dependencias funcionales presentes son:

```
(estudiante_id, curso_id) → nota                  -- dependencia completa
estudiante_id → nombre_estudiante                  -- dependencia parcial
curso_id → nombre_curso                             -- dependencia parcial
```

`nombre_estudiante` y `nombre_curso` dependen únicamente de una parte de la clave compuesta, lo que viola 2FN. El efecto práctico es que el nombre del estudiante se repite una vez por cada curso en el que está inscrito, y lo mismo ocurre con el nombre del curso.

**Corrección — descomposición según las dependencias:**

```sql
CREATE TABLE estudiantes (
    id     BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE cursos (
    id     BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE inscripciones (
    estudiante_id BIGINT NOT NULL,
    curso_id      BIGINT NOT NULL,
    nota          NUMERIC(3,2) CHECK (nota BETWEEN 0 AND 5),

    CONSTRAINT pk_inscripciones PRIMARY KEY (estudiante_id, curso_id),
    CONSTRAINT fk_inscripciones_estudiantes FOREIGN KEY (estudiante_id) REFERENCES estudiantes(id),
    CONSTRAINT fk_inscripciones_cursos FOREIGN KEY (curso_id) REFERENCES cursos(id)
);
```

Ahora `nombre_estudiante` depende de la clave de `estudiantes`, `nombre_curso` depende de la clave de `cursos`, y `nota` depende de la clave compuesta completa de `inscripciones`. Esta estructura —una tabla intermedia que resuelve una relación N:M entre dos entidades— es el escenario donde las violaciones de 2FN aparecen con más frecuencia.

### 4.3. Tercera Forma Normal (3FN)

Una tabla está en 3FN cuando cumple 2FN y, además, para toda dependencia funcional no trivial `X → A`, se cumple al menos una de estas condiciones:

- X es una superclave, o
- A es un atributo primo.

En términos operativos: **ningún atributo no primo depende de otro atributo no primo** (dependencia transitiva).

**Ejemplo de violación:**

| empleado_id | nombre_empleado | departamento_id | nombre_departamento |
|---|---|---|---|
| 1 | Carlos | 10 | Sistemas |
| 2 | Ana | 20 | Contabilidad |
| 3 | Luis | 10 | Sistemas |

La clave primaria es `empleado_id`. Las dependencias son:

```
empleado_id → nombre_empleado, departamento_id
departamento_id → nombre_departamento
```

`nombre_departamento` depende de `departamento_id`, que a su vez depende de `empleado_id`: es una dependencia transitiva. El síntoma visible es la repetición de "Sistemas" en cada fila de un empleado de ese departamento, y el riesgo de que una actualización incompleta deje el nombre del departamento inconsistente entre filas.

**Corrección:**

```sql
CREATE TABLE departamentos (
    id     BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE empleados (
    id               BIGINT PRIMARY KEY,
    nombre           VARCHAR(100) NOT NULL,
    departamento_id  BIGINT NOT NULL,

    CONSTRAINT fk_empleados_departamentos FOREIGN KEY (departamento_id) REFERENCES departamentos(id)
);
```

`nombre_departamento` ahora depende únicamente de la clave de `departamentos`; `empleados` solo conserva la referencia `departamento_id`, eliminando la dependencia transitiva.

Una regla mnemotécnica extendida —"todo atributo no clave debe depender de la clave, de toda la clave, y de nada más que la clave"— resume simultáneamente 2FN (depender de toda la clave) y 3FN (depender de nada más que la clave), aunque no sustituye las definiciones formales.

### 4.4. Forma Normal de Boyce-Codd (BCNF)

BCNF es una forma normal más estricta que 3FN. Una tabla está en BCNF cuando, para toda dependencia funcional no trivial `X → Y`, **X es necesariamente una superclave** (sin la excepción de "o Y es primo" que permite 3FN).

El caso en que 3FN permite una dependencia que BCNF prohíbe ocurre cuando existen **claves candidatas superpuestas**: dos o más claves candidatas que comparten atributos entre sí.

**Ejemplo — una tabla en 3FN pero no en BCNF:**

| estudiante | asignatura | profesor |
|---|---|---|
| Carlos | SQL | Pedro |
| Ana | SQL | Pedro |
| Luis | Java | María |

Reglas de negocio asumidas: un estudiante puede cursar varias asignaturas; cada profesor enseña una sola asignatura; una asignatura puede tener varios profesores; cada estudiante tiene asignado un profesor por cada asignatura que cursa.

Dependencias funcionales:

```
(estudiante, asignatura) → profesor
profesor → asignatura
```

Claves candidatas: `(estudiante, asignatura)` y `(estudiante, profesor)`. Como los tres atributos participan en al menos una clave candidata, los tres son primos. La tabla cumple 3FN porque en `profesor → asignatura`, el atributo determinado (`asignatura`) es primo — eso basta para 3FN. Pero no cumple BCNF, porque el determinante (`profesor`) **no es una superclave**: un mismo profesor puede aparecer en varias filas (enseña a varios estudiantes), por lo que `profesor` por sí solo no identifica una fila única.

**Corrección — descomposición en dos tablas:**

| profesor | asignatura |
|---|---|
| Pedro | SQL |
| María | Java |

| estudiante | profesor |
|---|---|
| Carlos | Pedro |
| Ana | Pedro |
| Luis | María |

En la primera tabla, `profesor` es ahora una superclave (determina `asignatura` y es la clave de la tabla). En la segunda, `(estudiante, profesor)` identifica la asignación. Ambas dependencias funcionales del ejemplo original quedan representadas con determinantes que son superclaves en su tabla correspondiente.

**Advertencia práctica sobre BCNF:** a diferencia de la descomposición hacia 3FN, no siempre es posible descomponer una tabla a BCNF conservando **simultáneamente** la propiedad de unión sin pérdida y la conservación de todas las dependencias funcionales originales. Por esta razón, 3FN es en la práctica el estándar de diseño más común en sistemas transaccionales, y BCNF se persigue cuando el caso específico lo permite sin sacrificar la verificabilidad de las dependencias.

---

## 5. Conceptos técnicos importantes

### 5.1. Propiedades de una descomposición correcta

Descomponer una tabla no es simplemente dividir columnas en varias tablas: la descomposición debe preservar dos propiedades.

- **Unión sin pérdida (lossless join):** al reunir las tablas descompuestas mediante `JOIN` sobre los atributos compartidos, debe recuperarse exactamente la relación original, sin generar filas espurias ni perder filas.
- **Conservación de dependencias (dependency preservation):** cada dependencia funcional del esquema original debe poder verificarse usando únicamente las tablas resultantes, sin necesidad de reconstruir la tabla original mediante `JOIN`.

Toda descomposición basada en seguir una dependencia funcional (como se hizo en los ejemplos de 2FN y 3FN) garantiza la unión sin pérdida. La conservación de dependencias, en cambio, no está garantizada automáticamente en todos los casos —es posible, aunque infrecuente en la práctica de diseño, que una descomposición sin pérdida no permita verificar alguna dependencia sin un `JOIN` adicional—, y es la propiedad que ocasionalmente debe sacrificarse al forzar BCNF.

### 5.2. Normalización y modelo ER

El proceso de normalización está estrechamente relacionado con el **[Modelo Entidad-Relación](S2D1_MODELO_ER.md)**: un modelo ER bien diseñado, donde cada entidad representa un concepto del dominio con sus atributos propios y las relaciones se modelan explícitamente (incluyendo entidades asociativas para relaciones N:M), tiende a producir de forma natural tablas que ya cumplen 3FN. La normalización formal sirve entonces como una herramienta de **verificación**: confirma que el modelo lógico no introdujo redundancias al traducirse a tablas, y detecta violaciones que no son evidentes en el diagrama ER (particularmente dependencias parciales y transitivas entre atributos de una misma entidad).

### 5.3. Desnormalización como decisión consciente

La desnormalización introduce redundancia **de manera deliberada y controlada** para favorecer un patrón de consulta específico, normalmente en escenarios de lectura intensiva o de agregación (más característicos de cargas **[OLAP](S1D4_OLTP_OLAP.md)** que **OLTP**). Ejemplos típicos: almacenar un total precalculado en una tabla de pedidos, mantener una tabla resumen de ventas, o replicar ciertos atributos para evitar `JOIN` costosos en consultas frecuentes.

Antes de desnormalizar, un DBA debe evaluar:

1. Qué consulta específica presenta el problema de rendimiento y cuánto cuesta realmente ejecutarla.
2. Si existen índices adecuados que resolverían el problema sin tocar el esquema.
3. Si el SQL de la consulta puede reescribirse de forma más eficiente.
4. Qué mecanismo mantendrá sincronizados los datos redundantes (triggers, vistas materializadas, procesos ETL) y qué riesgo de divergencia introduce ese mecanismo.
5. Si el caso de uso es realmente analítico (donde la redundancia controlada es aceptable) o transaccional (donde las anomálías de actualización son más costosas que el `JOIN` evitado).

La regla general es diseñar primero según las formas normales, medir el rendimiento con datos y carga representativos, y desnormalizar únicamente de forma selectiva y documentada cuando la medición lo justifique — nunca como punto de partida del diseño.

### 5.4. Diferencia práctica entre 3FN y BCNF en el diseño cotidiano

En el diseño de la mayoría de los sistemas transaccionales, las violaciones de BCNF que no son también violaciones de 3FN son relativamente raras: requieren claves candidatas superpuestas, una situación que aparece con más frecuencia en modelos con reglas de negocio inusuales (como el ejemplo de profesor/asignatura/estudiante) que en el modelado típico de entidades de negocio. Por eso, en la práctica profesional, 3FN suele ser el objetivo de diseño por defecto, y la verificación de BCNF se reserva para los casos en que el análisis de dependencias funcionales revela claves candidatas que se superponen.

---

## 6. Ejemplos ilustrativos

El siguiente caso integra las cuatro formas normales sobre un esquema más cercano a un sistema real. Estos ejemplos son **ilustrativos**: muestran cómo razonar sobre un diseño y cómo se vería la estructura resultante; no son pasos de un ejercicio a reproducir.

### 6.1. Esquema inicial (sin normalizar)

| pedido_id | fecha | cliente_id | cliente | producto_id | producto | cantidad | precio |
|---|---|---|---|---|---|---|---|
| 1 | 2026-01-10 | 10 | Carlos | 100 | Teclado | 2 | 80000 |
| 1 | 2026-01-10 | 10 | Carlos | 101 | Mouse | 1 | 45000 |
| 2 | 2026-01-11 | 11 | Ana | 102 | Monitor | 1 | 650000 |
| 3 | 2026-01-12 | 10 | Carlos | 102 | Monitor | 2 | 650000 |

Clave candidata: `(pedido_id, producto_id)`. Dependencias funcionales identificadas:

```
pedido_id → fecha, cliente_id
cliente_id → cliente
producto_id → producto, precio
(pedido_id, producto_id) → cantidad
```

Hay dependencias parciales (`fecha` y `cliente_id` dependen solo de `pedido_id`; `producto` y `precio` dependen solo de `producto_id`) y una dependencia transitiva (`cliente` depende de `cliente_id`, que depende de `pedido_id`).

### 6.2. Esquema normalizado (3FN)

```sql
CREATE TABLE clientes (
    id     BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE productos (
    id     BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio NUMERIC(12,2) NOT NULL CHECK (precio > 0)
);

CREATE TABLE pedidos (
    id          BIGINT PRIMARY KEY,
    fecha       DATE NOT NULL,
    cliente_id  BIGINT NOT NULL,
    CONSTRAINT fk_pedidos_clientes FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);

CREATE TABLE detalle_pedido (
    pedido_id   BIGINT NOT NULL,
    producto_id BIGINT NOT NULL,
    cantidad    INTEGER NOT NULL CHECK (cantidad > 0),
    CONSTRAINT pk_detalle_pedido PRIMARY KEY (pedido_id, producto_id),
    CONSTRAINT fk_detalle_pedido_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
    CONSTRAINT fk_detalle_pedido_productos FOREIGN KEY (producto_id) REFERENCES productos(id)
);
```

Esta sintaxis `CREATE TABLE` con restricciones `PRIMARY KEY`, `FOREIGN KEY` y `CHECK` es prácticamente idéntica entre **PostgreSQL** y **Oracle Database** (ambos implementan el estándar SQL para DDL básico); las diferencias de sintaxis entre motores aparecen en aspectos ya cubiertos en **[S2D4 — Claves y restricciones](S2D4_CLAVES_RESTRICCIONES.md)**, como la generación de identificadores (`GENERATED ALWAYS AS IDENTITY`) o los estados de restricción propios de Oracle (`ENABLE`/`DISABLE`/`VALIDATE`/`NOVALIDATE`), no en la lógica de normalización.

### 6.3. Consulta sobre el esquema normalizado

La normalización no impide recuperar la información combinada; solo requiere expresar explícitamente las relaciones mediante `JOIN`:

```sql
SELECT
    p.id AS pedido_id,
    p.fecha,
    c.nombre AS cliente,
    pr.nombre AS producto,
    dp.cantidad,
    pr.precio,
    dp.cantidad * pr.precio AS subtotal
FROM pedidos p
JOIN clientes c    ON p.cliente_id = c.id
JOIN detalle_pedido dp ON p.id = dp.pedido_id
JOIN productos pr  ON dp.producto_id = pr.id
ORDER BY p.id;
```

### 6.4. Verificación de la estructura resultante

Tanto PostgreSQL como Oracle exponen catálogos para auditar las restricciones y columnas de un esquema ya normalizado, útiles para confirmar que las claves y relaciones quedaron implementadas como se diseñaron.

**PostgreSQL** (vía el estándar `information_schema`):

```sql
SELECT tc.table_name, tc.constraint_name, tc.constraint_type, kcu.column_name
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.table_schema = kcu.table_schema
WHERE tc.table_schema = 'public'
ORDER BY tc.table_name, tc.constraint_name;
```

**Oracle Database** (vía las vistas del diccionario de datos):

```sql
SELECT table_name, constraint_name, constraint_type
FROM user_constraints
ORDER BY table_name, constraint_name;

SELECT table_name, column_name, data_type, nullable
FROM user_tab_columns
ORDER BY table_name, column_id;
```

Estas consultas inspeccionan la estructura física, pero no determinan por sí mismas si un esquema está normalizado: esa evaluación depende de las dependencias funcionales derivadas de las reglas de negocio, no de lo que el catálogo del motor puede inferir de las columnas.

---

## 7. Enfoque profesional DBA

Desde la perspectiva de un DBA, la normalización no es un ejercicio académico aislado sino una herramienta de diagnóstico y diseño que se aplica en varios momentos del ciclo de vida de un sistema:

- **En el diseño inicial**, al traducir el modelo ER a esquema físico, la normalización formal confirma que no se introdujeron dependencias parciales o transitivas al agrupar atributos en tablas, especialmente en relaciones N:M resueltas mediante tablas asociativas (ver **[S2D3 — Cardinalidad y relaciones](S2D3_CARDINALIDAD_RELACIONES.md)**).
- **En la revisión de esquemas heredados**, identificar violaciones de 2FN o 3FN explica frecuentemente por qué un sistema sufre inconsistencias recurrentes (el clásico "se actualizó en un lugar pero no en otro") y orienta una refactorización dirigida en lugar de parches puntuales.
- **En la evaluación de propuestas de desnormalización**, el DBA debe poder articular con precisión qué dependencia funcional se está violando deliberadamente, y exigir un mecanismo explícito (trigger, vista materializada, proceso batch) que mantenga la consistencia de la redundancia introducida — una desnormalización sin ese mecanismo es simplemente una inconsistencia latente.
- **En el diagnóstico de anomalías de inserción, actualización o eliminación** reportadas como "bugs" de aplicación: con frecuencia la causa raíz es un esquema que no alcanza 2FN o 3FN, no un error de lógica de aplicación.
- **Al dimensionar el costo de las formas normales más altas**, un DBA experimentado reconoce que normalizar exhaustivamente hasta BCNF en cada tabla no siempre es la decisión correcta: debe sopesar la reducción de redundancia contra el incremento en la cantidad de `JOIN` necesarios para las consultas más frecuentes del sistema, y documentar explícitamente cuándo se opta por detenerse en 3FN.

La competencia distintiva de un DBA aquí no es "saber aplicar las fórmulas" de cada forma normal, sino **identificar correctamente las dependencias funcionales reales del dominio** — un paso que requiere conocimiento del negocio, no solo de la sintaxis SQL — y usar ese análisis para justificar decisiones de diseño ante otros equipos (desarrollo, arquitectura, analítica).

---

## 8. Consideraciones técnicas

- **La normalización es teoría relacional, no una característica de un motor específico.** Ni PostgreSQL ni Oracle Database "normalizan" un esquema automáticamente; ambos simplemente proporcionan los mecanismos (claves, restricciones, tipos de datos) para implementar el diseño que el DBA ya determinó mediante el análisis de dependencias funcionales.
- **El costo de un `JOIN` adicional no es uniforme entre cargas de trabajo.** En sistemas **OLTP**, donde las transacciones suelen tocar pocas filas y los `JOIN` se resuelven con índices sobre claves foráneas, el costo de la normalización es generalmente bajo y sus beneficios de integridad dominan. En cargas **OLAP**, donde las consultas agregan grandes volúmenes de filas, los `JOIN` repetidos entre tablas de hechos y dimensiones normalizadas pueden ser costosos, lo que motiva modelos deliberadamente desnormalizados como el esquema en estrella (ver **[S1D4 — OLTP y OLAP](S1D4_OLTP_OLAP.md)**).
- **Las vistas materializadas** (disponibles en ambos motores: `CREATE MATERIALIZED VIEW` en PostgreSQL y en Oracle) permiten obtener los beneficios de consulta de una estructura desnormalizada sin abandonar un esquema base normalizado: la redundancia vive en un objeto derivado y refrescable, no en las tablas transaccionales.
- **La verificación de dependencias funcionales no puede automatizarse completamente a partir del esquema físico.** Ninguna consulta a `information_schema` (PostgreSQL) ni a las vistas `USER_*`/`ALL_*` (Oracle) puede confirmar por sí sola que una dependencia funcional existe como regla de negocio; esas vistas solo muestran las restricciones ya declaradas (claves, `CHECK`, `UNIQUE`), que son la implementación de un análisis de dependencias hecho previamente por el diseñador.
- **La elección entre 3FN y BCNF rara vez depende del motor.** Es una decisión de modelado que se resuelve antes de escribir DDL. Donde sí interviene el motor es en cómo se implementan las claves candidatas superpuestas resultantes: cualquier clave candidata adicional a la primaria se declara como restricción `UNIQUE`, sintaxis equivalente en PostgreSQL y Oracle.
- **Versionado:** las construcciones DDL usadas en los ejemplos de este documento (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `UNIQUE`) son estables desde versiones muy antiguas de ambos motores y no están sujetas a dependencias de versión relevantes para el diseño normalizado en sí.

---

## 9. Resumen conceptual

| Concepto | Idea central |
|---|---|
| Normalización | Organizar atributos en tablas según sus dependencias funcionales, para minimizar redundancia y anomalías. |
| Anomalía de inserción | No se puede registrar un dato sin forzar la existencia de otro dato no relacionado todavía disponible. |
| Anomalía de actualización | Un mismo valor repetido en varias filas exige múltiples modificaciones para mantener consistencia. |
| Anomalía de eliminación | Al borrar un registro se pierde información independiente que debía conservarse. |
| Dependencia funcional (A → B) | Para cada valor de A existe un único valor de B; es una regla de negocio, no una observación de los datos. |
| Dependencia parcial | Un atributo no primo depende de una parte de una clave compuesta, no de la clave completa. |
| Dependencia transitiva | Un atributo no primo depende de otro atributo no primo, que a su vez depende de la clave. |
| Clave candidata / superclave | Conjunto mínimo (candidata) o no necesariamente mínimo (superclave) de atributos que identifica cada fila de forma única. |
| 1FN | Valores atómicos, sin grupos repetidos, filas identificables de forma única. |
| 2FN | 1FN + ausencia de dependencias parciales de atributos no primos respecto a una clave candidata. |
| 3FN | 2FN + ausencia de dependencias transitivas de atributos no primos. |
| BCNF | Todo determinante de una dependencia funcional no trivial es una superclave (más estricta que 3FN). |
| Unión sin pérdida | Una descomposición correcta permite reconstruir exactamente la relación original mediante `JOIN`. |
| Conservación de dependencias | Las dependencias funcionales originales pueden verificarse sin reconstruir la tabla completa. |
| Desnormalización | Redundancia introducida deliberadamente, con un mecanismo explícito de sincronización, para favorecer un patrón de consulta específico. |

### Documentación oficial

- [PostgreSQL — Database Design (Chapter 5, DDL)](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- [Oracle Database — Data Integrity Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/data-integrity.html)
- [Oracle Database SQL Language Reference — CREATE TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-TABLE.html)
- [Oracle Database — Materialized Views Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/23/dwhsg/basic-materialized-views.html)
