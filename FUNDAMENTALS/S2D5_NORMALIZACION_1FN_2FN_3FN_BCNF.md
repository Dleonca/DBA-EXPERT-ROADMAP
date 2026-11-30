 
# Normalización de bases de datos (1FN, 2FN, 3FN y BCNF)

## 1. Objetivos de aprendizaje
- Comprender qué es la normalización de bases de datos.
- Identificar los problemas que aparecen cuando una tabla está mal diseñada.
- Comprender las dependencias funcionales.
- Identificar claves candidatas y atributos clave.
- Aplicar la Primera Forma Normal (1FN).
- Aplicar la Segunda Forma Normal (2FN).
- Aplicar la Tercera Forma Normal (3FN).
- Comprender la Forma Normal de Boyce-Codd (BCNF).
- Diferenciar las formas normales.
- Descomponer tablas correctamente.
- Identificar cuándo una tabla necesita normalización.
- Comprender la relación entre normalización, integridad y rendimiento.

---

# 2. ¿Qué es la normalización?

La normalización es un proceso de organización de los datos en tablas relacionadas, siguiendo determinadas reglas conocidas como formas normales.

Su objetivo principal es evitar problemas derivados de almacenar información repetida o dependencias incorrectas entre los atributos de una tabla.

Imagina que una empresa tiene una tabla como esta:

| pedido_id | cliente | telefono_cliente | producto | precio |
|---|---|---|---|---|
| 1 | Carlos | 3001111111 | Teclado | 80000 |
| 2 | Carlos | 3001111111 | Mouse | 45000 |
| 3 | Ana | 3002222222 | Monitor | 650000 |
| 4 | Carlos | 3001111111 | Monitor | 650000 |

Observa algunos problemas:

- La información de Carlos aparece repetida.
- El teléfono de Carlos está almacenado varias veces.
- El precio del monitor está repetido.
- Si cambia el teléfono de Carlos, debemos modificar varias filas.
- Si eliminamos el último pedido de un cliente, podríamos perder también su información.

La normalización permite reorganizar esta información para que cada dato se almacene en el lugar adecuado.

## 2.1. ¿Por qué es importante para un DBA?

Una base de datos normalizada ayuda a:

1. Reducir la duplicidad innecesaria.
2. Evitar inconsistencias.
3. Facilitar las actualizaciones.
4. Mantener la integridad de la información.
5. Simplificar el mantenimiento de las tablas.
6. Mejorar la claridad del modelo de datos.
7. Evitar anomalías al insertar, actualizar o eliminar registros.

**Importante:** normalizar no significa eliminar toda repetición de datos a cualquier costo. Significa organizar los datos de acuerdo con sus dependencias y reglas de negocio.

---

# 3. Problemas de una base de datos no normalizada: anomalías

Cuando una tabla está mal diseñada, pueden aparecer tres problemas principales.

Se conocen como anomalías de inserción, actualización y eliminación.

## 3.1. Anomalía de inserción

Ocurre cuando no podemos insertar un dato sin tener que introducir otro dato que todavía no existe o que no debería ser obligatorio.

Ejemplo:

Tenemos esta tabla:

| estudiante_id | estudiante | curso_id | curso |
|---|---|---|---|
| 1 | Carlos | 10 | SQL |
| 2 | Ana | 20 | Java |

La empresa quiere registrar un curso nuevo llamado PostgreSQL, pero todavía ningún estudiante se ha inscrito.

Si la tabla exige registrar un estudiante para guardar el curso, tenemos un problema de diseño.

No deberíamos necesitar un estudiante para registrar un curso.

**Solución:** separar estudiantes, cursos e inscripciones en tablas diferentes.

## 3.2. Anomalía de actualización

Ocurre cuando un mismo dato aparece repetido en varias filas y debemos modificarlo en todos los lugares.

Ejemplo:

| estudiante_id | estudiante | curso | profesor |
|---|---|---|---|
| 1 | Carlos | SQL | Pedro |
| 2 | Ana | SQL | Pedro |
| 3 | Luis | SQL | Pedro |

Si Pedro cambia de nombre o se modifica la información asociada al profesor, debemos actualizar varias filas.

Si modificamos dos filas y olvidamos una, la base de datos queda inconsistente.

**Solución:** almacenar la información del profesor en una tabla independiente y relacionarla con los cursos.

## 3.3. Anomalía de eliminación

Ocurre cuando al eliminar un registro también perdemos información que necesitamos conservar.

Ejemplo:

| estudiante_id | estudiante | curso |
|---|---|---|
| 1 | Carlos | SQL |
| 2 | Ana | Java |

Si Ana es la única estudiante inscrita en Java y eliminamos su inscripción, también podríamos perder la única información que tenemos sobre el curso Java.

**Solución:** separar los datos de estudiantes, cursos e inscripciones.

---

# 4. Conceptos necesarios antes de normalizar

Para entender las formas normales, primero debemos comprender algunos conceptos.

## 4.1. Atributo

Es una característica o propiedad de una entidad.

Ejemplo: una tabla de empleados puede tener:

- id
- nombre
- apellido
- salario
- fecha_contratacion

Cada columna es un atributo.

## 4.2. Tupla o registro

Es cada fila de una tabla.

Ejemplo:

| id | nombre | salario |
|---|---|---|
| 1 | Carlos | 3000000 |

La fila representa un registro o tupla.

## 4.3. Clave candidata

Es un atributo o conjunto mínimo de atributos que permite identificar de forma única cada registro.

Una tabla puede tener varias claves candidatas.

## 4.4. Atributo primo y no primo

Estos conceptos son importantes para comprender 2FN, 3FN y BCNF.

**Atributo primo:** es un atributo que forma parte de al menos una clave candidata.

**Atributo no primo:** es un atributo que no forma parte de ninguna clave candidata.

Ejemplo:

Supongamos una tabla con:

- estudiante_id
- curso_id
- nombre_estudiante
- nota

Si la clave candidata es `(estudiante_id, curso_id)`:

- `estudiante_id` es primo.
- `curso_id` es primo.
- `nombre_estudiante` es no primo.
- `nota` es no primo.

## 4.5. Dependencia funcional (Functional Dependency)

Es una relación entre atributos donde el valor de un atributo o conjunto de atributos determina el valor de otro atributo.

Se representa así:

\[
A \rightarrow B
\]

Se lee:

"A determina funcionalmente a B".

Esto significa que, para cada valor de A, existe un único valor correspondiente de B.

Ejemplo:

| estudiante_id | nombre |
|---|---|
| 1 | Carlos |
| 2 | Ana |
| 3 | Luis |

Si cada estudiante tiene un identificador único:

\[
estudiante\_id \rightarrow nombre
\]

Significa que conociendo el identificador podemos determinar el nombre del estudiante.

Otro ejemplo:

\[
producto\_id \rightarrow nombre\_producto, precio
\]

El identificador del producto determina su nombre y precio.

**Importante:** las dependencias funcionales se establecen a partir de las reglas del negocio, no solamente observando los datos actuales.

Que dos valores sean iguales en los registros de hoy no demuestra que uno determine al otro.

## 4.6. Dependencia funcional completa

Ocurre cuando un atributo depende de toda una clave compuesta y no solamente de una parte de ella.

Ejemplo:

\[
(estudiante\_id, curso\_id) \rightarrow nota
\]

La nota depende del estudiante y del curso en conjunto.

No depende solamente del estudiante ni solamente del curso.

## 4.7. Dependencia parcial

Ocurre cuando un atributo depende solamente de una parte de una clave compuesta.

Ejemplo:

\[
(estudiante\_id, curso\_id) \rightarrow nombre\_estudiante
\]

Pero en realidad:

\[
estudiante\_id \rightarrow nombre\_estudiante
\]

El nombre del estudiante depende solamente de `estudiante_id`, no de toda la clave compuesta.

Esta situación es uno de los problemas que busca resolver la Segunda Forma Normal.

## 4.8. Dependencia transitiva

Ocurre cuando un atributo no clave depende de otro atributo no clave, que a su vez depende de la clave.

Ejemplo:

\[
empleado\_id \rightarrow departamento\_id
\]

\[
departamento\_id \rightarrow nombre\_departamento
\]

Por lo tanto:

\[
empleado\_id \rightarrow nombre\_departamento
\]

El nombre del departamento depende indirectamente del empleado a través del identificador del departamento.

Esta situación es importante para comprender la Tercera Forma Normal.

---

# 5. Primera Forma Normal (1FN)

## 5.1. ¿Qué es la Primera Forma Normal?

Una tabla está en Primera Forma Normal (1FN) cuando:

- Cada celda contiene un único valor de acuerdo con el dominio de la columna.
- No existen grupos repetidos de columnas.
- Cada fila puede identificarse de manera única.
- Los atributos se almacenan de forma estructurada y consistente.

En términos sencillos:

**Cada columna debe contener un valor individual por cada fila, no una lista de valores mezclados en una sola celda.**

## 5.2. Ejemplo de una tabla que no cumple 1FN

| cliente_id | nombre | telefonos |
|---|---|---|
| 1 | Carlos | 3001111111, 3012222222 |
| 2 | Ana | 3003333333 |

El problema está en la columna `telefonos`.

Carlos tiene dos teléfonos almacenados dentro de una misma celda.

Esto dificulta:

- Buscar un teléfono específico.
- Actualizar uno de los teléfonos.
- Eliminar un teléfono.
- Relacionar cada teléfono con su cliente.

## 5.3. Cómo convertirla a 1FN

Podemos separar los teléfonos en registros individuales.

| cliente_id | nombre | telefono |
|---|---|---|
| 1 | Carlos | 3001111111 |
| 1 | Carlos | 3012222222 |
| 2 | Ana | 3003333333 |

Ahora cada celda contiene un único teléfono.

Sin embargo, seguimos repitiendo el nombre de Carlos.

Para mejorar el diseño, podemos separar la información en dos tablas.

**Tabla clientes**

| cliente_id | nombre |
|---|---|
| 1 | Carlos |
| 2 | Ana |

**Tabla telefonos_cliente**

| telefono_id | cliente_id | telefono |
|---|---|---|
| 1 | 1 | 3001111111 |
| 2 | 1 | 3012222222 |
| 3 | 2 | 3003333333 |

SQL:

```sql
CREATE TABLE clientes (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE telefonos_cliente (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    telefono VARCHAR(20) NOT NULL,

    CONSTRAINT fk_telefonos_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES clientes(id)
);
```

## 5.4. Ejemplo de grupos repetidos

Una tabla como esta tampoco tiene un diseño adecuado:

| pedido_id | producto_1 | producto_2 | producto_3 |
|---|---|---|---|
| 1 | Teclado | Mouse | Monitor |
| 2 | Mouse | NULL | NULL |

El problema es que los productos se almacenan en columnas repetidas.

¿Qué sucede si un pedido contiene diez productos?

Tendríamos que agregar más columnas.

Una mejor solución es:

**Tabla pedidos**

| pedido_id |
|---|
| 1 |
| 2 |

**Tabla detalle_pedido**

| pedido_id | producto |
|---|---|
| 1 | Teclado |
| 1 | Mouse |
| 1 | Monitor |
| 2 | Mouse |

Ahora podemos registrar tantos productos como sea necesario sin agregar nuevas columnas.

## 5.5. Cómo reconocer una tabla que no cumple 1FN

Busca:

- Listas separadas por comas en una misma celda.
- Columnas como teléfono1, teléfono2, teléfono3.
- Producto1, producto2, producto3.
- Varios valores mezclados en una columna.
- Grupos repetitivos de atributos.

**Regla para recordar:** una fila representa un registro y cada celda contiene un valor individual de su dominio.

---

# 6. Segunda Forma Normal (2FN)

## 6.1. ¿Qué es la Segunda Forma Normal?

Una tabla está en Segunda Forma Normal (2FN) cuando:

1. Cumple con la Primera Forma Normal.
2. Todos los atributos no primos dependen completamente de cada clave candidata, no solamente de una parte de una clave compuesta.

En términos sencillos:

**Si una tabla tiene una clave compuesta, los atributos que no forman parte de las claves deben depender de toda la clave, no de una parte.**

Una tabla con una clave candidata de una sola columna y que cumple 1FN ya cumple 2FN.

## 6.2. Ejemplo de una tabla que no cumple 2FN

Imagina una tabla de inscripciones:

| estudiante_id | curso_id | nombre_estudiante | nombre_curso | nota |
|---|---|---|---|---|
| 1 | 10 | Carlos | SQL | 4.5 |
| 1 | 20 | Carlos | Java | 4.0 |
| 2 | 10 | Ana | SQL | 5.0 |
| 2 | 20 | Ana | Java | 4.8 |

La clave primaria es compuesta:

\[
(estudiante\_id, curso\_id)
\]

Dependencias funcionales:

\[
(estudiante\_id, curso\_id) \rightarrow nota
\]

Pero también tenemos:

\[
estudiante\_id \rightarrow nombre\_estudiante
\]

\[
curso\_id \rightarrow nombre\_curso
\]

Observa el problema:

- El nombre del estudiante depende solamente de `estudiante_id`.
- El nombre del curso depende solamente de `curso_id`.
- La nota depende de la combinación de estudiante y curso.

Por lo tanto, existen dependencias parciales.

La tabla no cumple 2FN.

## 6.3. Cómo convertirla a 2FN

Debemos separar los datos según sus dependencias.

**Tabla estudiantes**

| estudiante_id | nombre_estudiante |
|---|---|
| 1 | Carlos |
| 2 | Ana |

**Tabla cursos**

| curso_id | nombre_curso |
|---|---|
| 10 | SQL |
| 20 | Java |

**Tabla inscripciones**

| estudiante_id | curso_id | nota |
|---|---|---|
| 1 | 10 | 4.5 |
| 1 | 20 | 4.0 |
| 2 | 10 | 5.0 |
| 2 | 20 | 4.8 |

Ahora:

- El nombre del estudiante depende de la clave de estudiantes.
- El nombre del curso depende de la clave de cursos.
- La nota depende de la combinación estudiante-curso.

SQL:

```sql
CREATE TABLE estudiantes (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE cursos (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE inscripciones (
    estudiante_id BIGINT NOT NULL,
    curso_id BIGINT NOT NULL,
    nota NUMERIC(3,2),

    CONSTRAINT pk_inscripciones
        PRIMARY KEY (estudiante_id, curso_id),

    CONSTRAINT fk_inscripciones_estudiantes
        FOREIGN KEY (estudiante_id)
        REFERENCES estudiantes(id),

    CONSTRAINT fk_inscripciones_cursos
        FOREIGN KEY (curso_id)
        REFERENCES cursos(id),

    CONSTRAINT chk_inscripciones_nota
        CHECK (nota BETWEEN 0 AND 5)
);
```

## 6.4. ¿Cuándo debes prestar atención a la 2FN?

Especialmente cuando encuentres:

- Claves primarias compuestas.
- Tablas intermedias de relaciones muchos a muchos.
- Atributos que dependen de una sola columna de la clave compuesta.
- Información de entidades diferentes mezclada en una misma tabla.

**Regla para recordar:** los atributos no primos deben depender de la clave completa.

---

# 7. Tercera Forma Normal (3FN)

## 7.1. ¿Qué es la Tercera Forma Normal?

Una tabla está en Tercera Forma Normal (3FN) cuando:

1. Cumple 2FN.
2. No tiene dependencias transitivas de atributos no primos respecto de las claves candidatas.

Formalmente, para toda dependencia funcional no trivial:

\[
X \rightarrow A
\]

debe cumplirse al menos una de estas condiciones:

- X es una superclave.
- A es un atributo primo.

En términos sencillos:

**Los atributos que no son clave no deben depender de otros atributos que tampoco son clave.**

## 7.2. Ejemplo de una tabla que no cumple 3FN

Imagina esta tabla:

| empleado_id | nombre_empleado | departamento_id | nombre_departamento |
|---|---|---|---|
| 1 | Carlos | 10 | Sistemas |
| 2 | Ana | 20 | Contabilidad |
| 3 | Luis | 10 | Sistemas |

La clave primaria es:

`empleado_id`

Dependencias funcionales:

\[
empleado\_id \rightarrow nombre\_empleado
\]

\[
empleado\_id \rightarrow departamento\_id
\]

\[
departamento\_id \rightarrow nombre\_departamento
\]

El problema es que:

- `empleado_id` determina el departamento.
- `departamento_id` determina el nombre del departamento.
- El nombre del departamento depende transitivamente de `empleado_id`.

Además, el nombre de Sistemas se repite.

La tabla no cumple 3FN.

## 7.3. Cómo convertirla a 3FN

Separamos los departamentos de los empleados.

**Tabla departamentos**

| departamento_id | nombre_departamento |
|---|---|
| 10 | Sistemas |
| 20 | Contabilidad |

**Tabla empleados**

| empleado_id | nombre_empleado | departamento_id |
|---|---|---|
| 1 | Carlos | 10 |
| 2 | Ana | 20 |
| 3 | Luis | 10 |

SQL:

```sql
CREATE TABLE departamentos (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE empleados (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    departamento_id BIGINT NOT NULL,

    CONSTRAINT fk_empleados_departamentos
        FOREIGN KEY (departamento_id)
        REFERENCES departamentos(id)
);
```

Ahora:

- El nombre del empleado depende de `empleado_id`.
- El departamento del empleado se identifica mediante `departamento_id`.
- El nombre del departamento depende de la clave de departamentos.

Ya no tenemos la dependencia transitiva dentro de la tabla empleados.

## 7.4. ¿Cómo reconocer una dependencia transitiva?

Busca situaciones como:

- Un empleado tiene un departamento y el departamento tiene un nombre.
- Un pedido tiene un cliente y el cliente tiene una dirección.
- Una ciudad pertenece a un departamento geográfico y ese departamento tiene un nombre.
- Un producto tiene una categoría y la categoría tiene una descripción.

No significa que todas estas relaciones estén mal diseñadas. Significa que debes evaluar dónde debe almacenarse cada atributo según las dependencias funcionales.

**Regla para recordar:** los atributos no clave deben depender de la clave, de toda la clave y de nada más que la clave.

Esta frase es una ayuda para recordar 2FN y 3FN, pero no reemplaza sus definiciones formales.

---

# 8. Forma Normal de Boyce-Codd (BCNF)

## 8.1. ¿Qué es BCNF?

BCNF significa Boyce-Codd Normal Form.

Es una forma normal más estricta que la Tercera Forma Normal.

Una tabla está en BCNF cuando, para toda dependencia funcional no trivial:

\[
X \rightarrow Y
\]

X debe ser una superclave.

En términos sencillos:

**Todo atributo o conjunto de atributos que determina otros atributos debe ser capaz de identificar de forma única una fila.**

La diferencia principal con 3FN es que BCNF no permite ciertas dependencias cuyo determinante no es una superclave, aunque el atributo determinado sea primo.

## 8.2. Ejemplo de una tabla que cumple 3FN pero no BCNF

Consideremos una tabla de asignaciones:

| estudiante | asignatura | profesor |
|---|---|---|
| Carlos | SQL | Pedro |
| Ana | SQL | Pedro |
| Luis | Java | María |

Supongamos estas reglas de negocio:

1. Cada estudiante puede cursar varias asignaturas.
2. Cada profesor enseña una sola asignatura.
3. Una asignatura puede tener varios profesores.
4. Cada estudiante tiene un profesor asignado para cada asignatura.

Las dependencias funcionales son:

\[
(estudiante, asignatura) \rightarrow profesor
\]

\[
profesor \rightarrow asignatura
\]

Las claves candidatas son:

- `(estudiante, asignatura)`
- `(estudiante, profesor)`

Por lo tanto, los tres atributos son primos porque cada uno forma parte de al menos una clave candidata.

La tabla cumple 3FN porque en la dependencia:

\[
profesor \rightarrow asignatura
\]

el atributo `asignatura` es primo.

Sin embargo, no cumple BCNF porque `profesor` no es una superclave.

Un profesor puede aparecer en varias filas porque enseña a varios estudiantes.

## 8.3. Cómo convertirla a BCNF

Debemos descomponer la tabla en dos.

**Tabla profesor_asignatura**

| profesor | asignatura |
|---|---|
| Pedro | SQL |
| María | Java |

**Tabla estudiante_profesor**

| estudiante | profesor |
|---|---|
| Carlos | Pedro |
| Ana | Pedro |
| Luis | María |

Ahora:

- En profesor_asignatura, `profesor` determina la asignatura.
- En estudiante_profesor, la combinación estudiante-profesor identifica la asignación.

Las dependencias que permanecen en cada tabla tienen determinantes que son superclaves.

La descomposición es sin pérdida y conserva las dependencias funcionales del ejemplo.

**Importante:** este ejemplo depende de las reglas de negocio establecidas. Si un profesor pudiera enseñar varias asignaturas, las dependencias y las claves candidatas serían diferentes.

---

# 9. Comparación entre las formas normales

| Forma normal | Regla principal | Problema que busca resolver |
|---|---|---|
| 1FN | Valores individuales y sin grupos repetidos. | Datos múltiples en una celda y estructuras repetitivas. |
| 2FN | Cumple 1FN y no tiene dependencias parciales de atributos no primos. | Atributos que dependen de una parte de una clave compuesta. |
| 3FN | Cumple 2FN y no tiene dependencias transitivas de atributos no primos. | Atributos no clave que dependen de otros atributos no clave. |
| BCNF | Todo determinante de una dependencia funcional no trivial es superclave. | Dependencias que todavía pueden generar anomalías aunque se cumpla 3FN. |

## 9.1. Diferencia esencial entre 3FN y BCNF

Esta es una de las diferencias más importantes del tema.

En 3FN se permite una dependencia funcional no trivial:

\[
X \rightarrow A
\]

si X es superclave **o** A es primo.

En BCNF se exige que X sea superclave.

Por eso:

- Toda tabla en BCNF también está en 3FN.
- Una tabla en 3FN no necesariamente está en BCNF.

---

# 10. ¿Qué significa descomponer una tabla?

Descomponer es dividir una tabla en dos o más tablas para organizar mejor sus atributos y dependencias.

Pero no basta con dividir una tabla. La descomposición debe conservar correctamente la información.

Existen dos propiedades importantes.

## 10.1. Descomposición sin pérdida (Lossless Join)

Significa que, al unir nuevamente las tablas mediante JOIN, podemos recuperar exactamente la información original, sin generar registros adicionales ni perder registros.

Ejemplo:

Tabla original:

| empleado_id | departamento_id | departamento |
|---|---|---|
| 1 | 10 | Sistemas |
| 2 | 20 | Contabilidad |

Después de descomponer:

Empleados:

| empleado_id | departamento_id |
|---|---|
| 1 | 10 |
| 2 | 20 |

Departamentos:

| departamento_id | departamento |
|---|---|
| 10 | Sistemas |
| 20 | Contabilidad |

Podemos recuperar la información:

```sql
SELECT
    e.empleado_id,
    e.departamento_id,
    d.departamento
FROM empleados e
JOIN departamentos d
    ON e.departamento_id = d.departamento_id;
```

La unión recupera los registros originales.

Una buena descomposición debe evitar las uniones con pérdida de información.

## 10.2. Conservación de dependencias (Dependency Preservation)

Significa que las dependencias funcionales originales pueden comprobarse utilizando las tablas resultantes, sin necesidad de unirlas todas.

Es una propiedad importante porque permite mantener las reglas de integridad de manera sencilla.

**Importante:** una descomposición puede ser sin pérdida y, aun así, no conservar todas las dependencias funcionales. En el diseño relacional se busca, cuando sea posible, conseguir ambas propiedades.

---

# 11. Ejemplo completo: normalizar una base de datos de una tienda

Vamos a trabajar con un caso más cercano a un sistema empresarial.

## 11.1. Tabla inicial

Imagina que tenemos esta tabla:

| pedido_id | fecha | cliente_id | cliente | producto_id | producto | cantidad | precio |
|---|---|---|---|---|---|---|---|
| 1 | 2026-01-10 | 10 | Carlos | 100 | Teclado | 2 | 80000 |
| 1 | 2026-01-10 | 10 | Carlos | 101 | Mouse | 1 | 45000 |
| 2 | 2026-01-11 | 11 | Ana | 102 | Monitor | 1 | 650000 |
| 3 | 2026-01-12 | 10 | Carlos | 102 | Monitor | 2 | 650000 |

La clave candidata de cada fila podría ser:

\[
(pedido\_id, producto\_id)
\]

Dependencias funcionales:

\[
pedido\_id \rightarrow fecha, cliente\_id
\]

\[
cliente\_id \rightarrow cliente
\]

\[
producto\_id \rightarrow producto, precio
\]

\[
(pedido\_id, producto\_id) \rightarrow cantidad
\]

Problemas:

- La fecha depende solamente de `pedido_id`.
- El cliente depende de `cliente_id`.
- El nombre y precio del producto dependen de `producto_id`.
- La cantidad depende de la combinación del pedido y producto.

Tenemos dependencias parciales y transitivas.

## 11.2. Diseño normalizado

Podemos dividir la información en cuatro tablas.

**Tabla clientes**

| id | nombre |
|---|---|
| 10 | Carlos |
| 11 | Ana |

**Tabla productos**

| id | nombre | precio |
|---|---|---|
| 100 | Teclado | 80000 |
| 101 | Mouse | 45000 |
| 102 | Monitor | 650000 |

**Tabla pedidos**

| id | fecha | cliente_id |
|---|---|---|
| 1 | 2026-01-10 | 10 |
| 2 | 2026-01-11 | 11 |
| 3 | 2026-01-12 | 10 |

**Tabla detalle_pedido**

| pedido_id | producto_id | cantidad |
|---|---|---|
| 1 | 100 | 2 |
| 1 | 101 | 1 |
| 2 | 102 | 1 |
| 3 | 102 | 2 |

## 11.3. Implementación en PostgreSQL

```sql
CREATE TABLE clientes (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE productos (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio NUMERIC(12,2) NOT NULL CHECK (precio > 0)
);

CREATE TABLE pedidos (
    id BIGINT PRIMARY KEY,
    fecha DATE NOT NULL,
    cliente_id BIGINT NOT NULL,

    CONSTRAINT fk_pedidos_clientes
        FOREIGN KEY (cliente_id)
        REFERENCES clientes(id)
);

CREATE TABLE detalle_pedido (
    pedido_id BIGINT NOT NULL,
    producto_id BIGINT NOT NULL,
    cantidad INTEGER NOT NULL CHECK (cantidad > 0),

    CONSTRAINT pk_detalle_pedido
        PRIMARY KEY (pedido_id, producto_id),

    CONSTRAINT fk_detalle_pedido_pedidos
        FOREIGN KEY (pedido_id)
        REFERENCES pedidos(id),

    CONSTRAINT fk_detalle_pedido_productos
        FOREIGN KEY (producto_id)
        REFERENCES productos(id)
);
```

## 11.4. Consultar la información normalizada

Aunque la información está distribuida en varias tablas, podemos recuperarla mediante JOIN.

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
INNER JOIN clientes c
    ON p.cliente_id = c.id
INNER JOIN detalle_pedido dp
    ON p.id = dp.pedido_id
INNER JOIN productos pr
    ON dp.producto_id = pr.id
ORDER BY p.id;
```

Esto demuestra que normalizar no significa perder la capacidad de consultar información relacionada.

---

# 12. ¿Normalizar siempre mejora el rendimiento?

No necesariamente.

La normalización mejora la estructura y consistencia de los datos, pero puede aumentar la cantidad de JOIN necesarios para recuperar información.

Por eso, el diseño de una base de datos debe considerar tanto la integridad como el rendimiento.

## Ventajas de normalizar

- Reduce la duplicidad de datos.
- Evita anomalías.
- Facilita el mantenimiento.
- Mejora la consistencia.
- Simplifica las actualizaciones.
- Define mejor las responsabilidades de cada tabla.

## Posibles desventajas

- Puede requerir más JOIN.
- Puede aumentar la complejidad de algunas consultas.
- Algunas consultas analíticas pueden requerir más operaciones.
- Un diseño excesivamente fragmentado puede dificultar determinadas lecturas.

## ¿Qué es la desnormalización?

La desnormalización consiste en introducir cierta redundancia de manera controlada para mejorar determinados patrones de consulta.

Ejemplos:

- Guardar un total calculado en una tabla de pedidos.
- Mantener una tabla resumen de ventas.
- Copiar ciertos datos para evitar JOIN frecuentes.

Pero debe hacerse de manera consciente.

Antes de desnormalizar, un DBA debe evaluar:

1. Qué consulta está causando el problema.
2. Cuánto cuesta ejecutar esa consulta.
3. Si existen índices adecuados.
4. Si se puede mejorar el SQL.
5. Qué riesgos de inconsistencia introduce la redundancia.
6. Cómo se mantendrán sincronizados los datos duplicados.

**Regla:** primero diseña correctamente y mide el rendimiento; después evalúa si necesitas desnormalizar.

---

# 13. Herramientas para analizar la normalización

Como estás trabajando con PostgreSQL y DBeaver, puedes utilizar estas herramientas para revisar tu diseño.

## 13.1. DBeaver

Puedes utilizar el diagrama ER para:

- Visualizar las tablas.
- Identificar claves primarias.
- Identificar claves foráneas.
- Observar relaciones entre tablas.
- Detectar columnas que parecen repetir información.
- Comprender cómo está organizado el modelo.

El diagrama ER ayuda a visualizar el diseño, aunque no determina automáticamente si una tabla cumple 1FN, 2FN, 3FN o BCNF.

## 13.2. PostgreSQL

Puedes consultar las restricciones de una tabla mediante:

```sql
SELECT
    tc.table_name,
    tc.constraint_name,
    tc.constraint_type,
    kcu.column_name
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.table_schema = kcu.table_schema
WHERE tc.table_schema = 'public'
ORDER BY tc.table_name, tc.constraint_name;
```

También puedes revisar las columnas:

```sql
SELECT
    table_name,
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

Estas consultas permiten inspeccionar la estructura, pero recuerda que las dependencias funcionales y las formas normales se determinan principalmente a partir de las reglas del negocio y el diseño lógico.

---

# 14. Errores comunes al estudiar normalización

1. **Creer que 1FN significa simplemente tener una clave primaria.**  
   La 1FN se enfoca en los valores de los atributos y en eliminar grupos repetidos.

2. **Pensar que toda tabla con una clave primaria está en 2FN.**  
   Deben evaluarse las dependencias funcionales y las claves candidatas.

3. **Confundir dependencia parcial con dependencia transitiva.**  
   La parcial depende de una parte de una clave compuesta; la transitiva pasa por otro atributo.

4. **Creer que BCNF y 3FN son exactamente iguales.**  
   BCNF es más estricta.

5. **Dividir tablas sin analizar las dependencias funcionales.**  
   Una descomposición incorrecta puede perder información.

6. **Creer que normalizar elimina todos los valores repetidos.**  
   Los valores de claves foráneas se repiten de forma normal en relaciones 1:N.

7. **Pensar que una base de datos más normalizada siempre es más rápida.**  
   La normalización y el rendimiento son aspectos relacionados, pero no equivalentes.

8. **Normalizar sin conocer las reglas del negocio.**  
   Las dependencias funcionales deben reflejar las reglas reales de la organización.

---
## Resumen: lo que debes memorizar

| Concepto | Recuerda |
|---|---|
| Normalización | Organiza los datos para reducir redundancias y anomalías. |
| Anomalía de inserción | Dificultad para insertar información independientemente. |
| Anomalía de actualización | El mismo dato debe modificarse en varios lugares. |
| Anomalía de eliminación | Se pierde información no relacionada que debería conservarse. |
| Dependencia funcional | Un atributo determina el valor de otro. |
| Dependencia parcial | Un atributo no primo depende de una parte de una clave compuesta. |
| Dependencia transitiva | Un atributo no primo depende de otro atributo no primo a través de una dependencia. |
| 1FN | Valores individuales y sin grupos repetidos. |
| 2FN | 1FN y ausencia de dependencias parciales de atributos no primos. |
| 3FN | 2FN y ausencia de dependencias transitivas de atributos no primos. |
| BCNF | Todo determinante de una dependencia funcional no trivial es superclave. |
| Descomposición sin pérdida | Permite reconstruir exactamente la relación original. |
| Conservación de dependencias | Las dependencias pueden comprobarse sin reconstruir toda la tabla. |
| Desnormalización | Introduce redundancia controlada para necesidades concretas. |

---

## Recursos oficiales y complementarios

### Documentación de PostgreSQL

- [PostgreSQL — Database Design](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — Table Expressions and JOIN](https://www.postgresql.org/docs/current/queries-table-expressions.html)

### Material teórico

- [Database Normalization — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description)
- [Database Design — PostgreSQL Documentation](https://www.postgresql.org/docs/current/ddl.html)

La normalización es principalmente un concepto de diseño relacional; no es una operación automática que PostgreSQL ejecute por ti. El motor proporciona las herramientas para implementar el diseño que hayas definido.
