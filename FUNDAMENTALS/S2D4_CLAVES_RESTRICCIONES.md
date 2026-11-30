#  Claves y restricciones (Keys & Constraints)

## 1. Objetivos de aprendizaje
- Comprender qué son las claves en una base de datos relacional.
- Diferenciar una clave primaria (Primary Key) de una clave foránea (Foreign Key).
- Identificar claves candidatas, alternativas, compuestas y naturales.
- Comprender las restricciones de integridad de una base de datos.
- Utilizar `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` y `DEFAULT`.
- Comprender cómo las restricciones protegen la calidad de los datos.
- Crear tablas relacionadas aplicando claves y restricciones en PostgreSQL.
- Identificar errores comunes relacionados con las claves y las restricciones.

---

## 2. ¿Qué son las claves en una base de datos?

Una clave (*Key*) es un atributo o conjunto de atributos que permite identificar registros o establecer relaciones entre tablas.

Imagina una tabla de personas:

| id | nombre | apellido | correo |
|---|---|---|---|
| 1 | Carlos | Pérez | carlos@gmail.com |
| 2 | Ana | Gómez | ana@gmail.com |
| 3 | Luis | Torres | luis@gmail.com |

Observa que:

- El campo `id` permite identificar a cada persona.
- El correo también podría identificar a una persona si el sistema exige que sea único.
- El nombre no es suficiente porque varias personas pueden llamarse igual.

Las claves permiten resolver problemas como:

- ¿Cómo identifico un registro sin confundirlo con otro?
- ¿Cómo evito que existan registros duplicados?
- ¿Cómo relaciono una persona con sus pedidos?
- ¿Cómo impido que una tabla haga referencia a un registro que no existe?

### ¿Por qué son importantes para un DBA?

Un DBA debe garantizar que la información almacenada sea confiable.

Las claves ayudan a:

1. Identificar registros de forma precisa.
2. Evitar duplicidad de información.
3. Establecer relaciones entre tablas.
4. Mantener la integridad de los datos.
5. Facilitar consultas y operaciones sobre la información.
6. Diseñar correctamente la estructura de una base de datos.

---

## 3. Tipos de claves

Existen diferentes tipos de claves en el modelo relacional. Cada una tiene una función particular.

### 3.1. Superclave (Super Key)

Es cualquier atributo o conjunto de atributos que permite identificar de manera única un registro dentro de una tabla.

Ejemplo:

| id | documento | nombre |
|---|---|---|
| 1 | 1001 | Carlos |
| 2 | 1002 | Ana |
| 3 | 1003 | Luis |

En este ejemplo:

- `id` identifica de forma única a cada persona.
- `documento` también identifica de forma única a cada persona.
- La combinación `id + nombre` también identifica de forma única a cada registro.

Por lo tanto, las tres combinaciones pueden considerarse superclaves, siempre que los valores de `id` y `documento` sean únicos.

**Importante:** una superclave puede contener atributos innecesarios. Por ejemplo, si `id` ya identifica un registro, agregar `nombre` no aporta nada a la identificación.

### 3.2. Clave candidata (Candidate Key)

Es una superclave mínima: contiene únicamente los atributos necesarios para identificar de manera única un registro.

Ejemplo:

| id | documento | nombre |
|---|---|---|
| 1 | 1001 | Carlos |
| 2 | 1002 | Ana |
| 3 | 1003 | Luis |

Las claves candidatas son:

- `id`
- `documento`

Ambas identifican de forma única cada registro y no necesitan otros atributos.

Una tabla puede tener varias claves candidatas.

### 3.3. Clave primaria (Primary Key)

Es la clave candidata seleccionada para identificar oficialmente cada registro de una tabla.

Características:

- No puede contener valores duplicados.
- No puede contener valores `NULL`.
- Debe identificar de manera única cada fila.
- Una tabla solamente puede tener una restricción de clave primaria.
- Puede estar formada por una columna o por varias columnas.

Ejemplo:

```sql
CREATE TABLE personas (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100),
    apellido VARCHAR(100)
);
```

En este caso, `id` es la clave primaria.

Insertar registros:

```sql
INSERT INTO personas (id, nombre, apellido)
VALUES
(1, 'Carlos', 'Pérez'),
(2, 'Ana', 'Gómez');
```

Si intentamos insertar otro registro con `id = 1`, PostgreSQL rechazará la operación porque la clave primaria no permite duplicados.

Tampoco permitirá insertar un registro con `id = NULL`.

**¿Por qué es importante?**

La clave primaria funciona como la identificación principal de cada registro. Otras tablas pueden utilizarla para relacionarse con esa información.

### 3.4. Clave alternativa (Alternate Key)

Es una clave candidata que no fue seleccionada como clave primaria.

Ejemplo:

Una tabla de usuarios puede tener:

- `id`: identificador interno.
- `correo`: correo electrónico único.
- `documento`: número de identificación único.

Si seleccionamos `id` como clave primaria, tanto `correo` como `documento` pueden funcionar como claves alternativas.

En PostgreSQL podemos garantizar su unicidad utilizando `UNIQUE`:

```sql
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY,
    correo VARCHAR(150) UNIQUE,
    documento VARCHAR(30) UNIQUE,
    nombre VARCHAR(100)
);
```

### 3.5. Clave foránea (Foreign Key)

Es una columna o conjunto de columnas que establece una relación con una clave primaria o una restricción única de otra tabla.

Su función principal es mantener la integridad referencial.

Imagina dos tablas:

**Tabla departamentos**

| id | nombre |
|---|---|
| 1 | Sistemas |
| 2 | Contabilidad |
| 3 | Recursos Humanos |

**Tabla empleados**

| id | nombre | departamento_id |
|---|---|---|
| 1 | Carlos | 1 |
| 2 | Ana | 2 |
| 3 | Luis | 1 |

El campo `departamento_id` de empleados es una clave foránea que hace referencia al campo `id` de departamentos.

SQL:

```sql
CREATE TABLE departamentos (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE empleados (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    departamento_id INTEGER,
    FOREIGN KEY (departamento_id)
        REFERENCES departamentos(id)
);
```

¿Qué garantiza esta relación?

- Un empleado puede pertenecer a un departamento existente.
- No se puede asignar un empleado al departamento 10 si ese departamento no existe.
- Si el campo permite `NULL`, un empleado puede no tener departamento asignado.

**Importante:** una clave foránea no tiene que ser necesariamente una clave primaria en la tabla referenciada. También puede referenciar una combinación de columnas con una restricción `UNIQUE`.

### 3.6. Clave compuesta (Composite Key)

Es una clave formada por dos o más columnas.

Se utiliza cuando una sola columna no es suficiente para identificar un registro.

Ejemplo: una tabla que registra los productos incluidos en cada pedido.

| pedido_id | producto_id | cantidad |
|---|---|---|
| 1 | 10 | 2 |
| 1 | 11 | 1 |
| 2 | 10 | 3 |

Un pedido puede contener varios productos y un producto puede aparecer en varios pedidos.

La combinación `pedido_id + producto_id` permite identificar cada línea de producto dentro de un pedido.

```sql
CREATE TABLE detalle_pedido (
    pedido_id INTEGER,
    producto_id INTEGER,
    cantidad INTEGER NOT NULL,
    PRIMARY KEY (pedido_id, producto_id)
);
```

La combinación no puede repetirse.

Por ejemplo, no podríamos insertar dos registros con `pedido_id = 1` y `producto_id = 10`.

**¿Cuándo se utiliza?**

- Tablas intermedias de relaciones muchos a muchos.
- Tablas de asociaciones.
- Tablas donde la identificación depende de varios atributos.

### 3.7. Clave natural (Natural Key)

Es una clave basada en un dato que tiene significado en el mundo real.

Ejemplos:

- Número de documento.
- Código ISBN de un libro.
- Código de producto.
- Número de identificación tributaria.

Ejemplo:

```sql
CREATE TABLE clientes (
    documento VARCHAR(30) PRIMARY KEY,
    nombre VARCHAR(100)
);
```

El documento funciona como identificador del cliente.

**Ventaja:** utiliza un dato que ya tiene significado en el negocio.

**Desventaja:** puede cambiar, tener formatos diferentes o presentar problemas de privacidad.

### 3.8. Clave sustituta o artificial (Surrogate Key)

Es una clave creada por el sistema, sin significado propio dentro del negocio.

Ejemplos:

- Un número autoincremental.
- Un UUID.
- Un identificador generado por una aplicación.

```sql
CREATE TABLE clientes (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    documento VARCHAR(30) UNIQUE,
    nombre VARCHAR(100)
);
```

En este ejemplo:

- `id` es la clave sustituta.
- `documento` es una clave alternativa con significado en el negocio.

**Ventajas:**

- No depende de datos personales o comerciales.
- Generalmente permanece estable.
- Facilita las relaciones entre tablas.

---

## 4. Diferencias entre los principales tipos de claves

| Tipo de clave | Función |
|---|---|
| Superclave | Identifica de forma única un registro. |
| Candidata | Superclave mínima que identifica un registro. |
| Primaria | Clave candidata elegida como identificador principal. |
| Alternativa | Clave candidata que no fue elegida como primaria. |
| Foránea | Establece una relación con otra tabla. |
| Compuesta | Está formada por varias columnas. |
| Natural | Utiliza un dato con significado en el negocio. |
| Sustituta | Es un identificador creado por el sistema. |

Una misma columna puede cumplir varias clasificaciones. Por ejemplo, una clave primaria puede ser natural o sustituta y también puede estar formada por varias columnas.

---

## 5. ¿Qué son las restricciones (Constraints)?

Una restricción es una regla que se define sobre una tabla o columna para controlar qué datos pueden almacenarse.

Su objetivo es mantener la integridad y calidad de la información.

Por ejemplo, imagina una tabla de empleados:

| id | nombre | edad | correo |
|---|---|---|---|
| 1 | Carlos | 30 | carlos@gmail.com |
| 2 | Ana | 25 | ana@gmail.com |

Podríamos establecer reglas como:

- El identificador debe ser único.
- El nombre no puede estar vacío (`NULL`).
- El correo no puede repetirse.
- La edad debe ser mayor o igual a 18.
- La fecha de creación debe tener un valor predeterminado.

Estas reglas se implementan mediante restricciones.

### ¿Por qué son importantes?

Las restricciones:

1. Evitan datos duplicados.
2. Impiden almacenar información inválida.
3. Mantienen las relaciones entre tablas.
4. Reducen errores de captura.
5. Protegen la información independientemente de qué aplicación se conecte a la base de datos.
6. Permiten que las reglas importantes del negocio se cumplan desde la base de datos.

---

## 6. Tipos de restricciones en PostgreSQL

### 6.1. PRIMARY KEY

Garantiza que cada registro tenga un identificador único y no nulo.

```sql
CREATE TABLE productos (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100)
);
```

No permite:

- Dos registros con el mismo `id`.
- Registros con `id = NULL`.

Una tabla solamente puede tener una clave primaria, aunque esta puede estar compuesta por varias columnas.

### 6.2. FOREIGN KEY

Garantiza que un valor relacionado exista en la tabla referenciada, salvo que la columna permita `NULL`.

```sql
CREATE TABLE categorias (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100)
);

CREATE TABLE productos (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100),
    categoria_id INTEGER,
    FOREIGN KEY (categoria_id)
        REFERENCES categorias(id)
);
```

Si intentamos insertar:

```sql
INSERT INTO productos (id, nombre, categoria_id)
VALUES (1, 'Teclado', 99);
```

PostgreSQL rechazará la operación si no existe la categoría 99.

### 6.3. UNIQUE

Garantiza que los valores de una columna o combinación de columnas no se repitan.

```sql
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY,
    correo VARCHAR(150) UNIQUE
);
```

No permite dos usuarios con el mismo correo.

**Diferencia entre PRIMARY KEY y UNIQUE:**

| PRIMARY KEY | UNIQUE |
|---|---|
| Identifica oficialmente cada fila. | Garantiza valores únicos. |
| No permite NULL. | En PostgreSQL permite varios NULL por defecto. |
| Solo puede existir una por tabla. | Puede haber varias por tabla. |
| Puede ser compuesta. | También puede ser compuesta. |

En PostgreSQL, una restricción `UNIQUE` permite varios valores `NULL` por defecto, porque se consideran distintos para esta comprobación. Si se necesita impedir varios valores nulos, se puede usar `NULLS NOT DISTINCT` (PostgreSQL 15 o posterior).

Ejemplo:

```sql
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY,
    correo VARCHAR(150) UNIQUE NULLS NOT DISTINCT
);
```

### 6.4. NOT NULL

Garantiza que una columna no pueda almacenar valores `NULL`.

```sql
CREATE TABLE empleados (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    salario NUMERIC(10,2) NOT NULL
);
```

No permite insertar un empleado sin nombre o sin salario.

**Importante:** `NULL` no significa cero, cadena vacía ni espacio en blanco. Representa la ausencia de un valor conocido.

Por ejemplo:

- `salario = 0`: el salario tiene un valor de cero.
- `salario = NULL`: no se conoce o no se ha asignado el salario.
- `nombre = ''`: se ha almacenado una cadena vacía.

### 6.5. CHECK

Permite definir una condición que los valores deben cumplir.

Ejemplo:

```sql
CREATE TABLE empleados (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    edad INTEGER CHECK (edad >= 18),
    salario NUMERIC(10,2) CHECK (salario >= 0)
);
```

Reglas:

- La edad debe ser igual o superior a 18.
- El salario no puede ser negativo.

También podemos utilizar varias condiciones:

```sql
CREATE TABLE productos (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio NUMERIC(10,2)
        CHECK (precio > 0),
    stock INTEGER
        CHECK (stock >= 0)
);
```

**Importante:** una restricción `CHECK` no sustituye a `NOT NULL`. En PostgreSQL, si la expresión de `CHECK` resulta verdadera o `NULL`, la restricción se considera satisfecha. Si el valor debe ser obligatorio, utiliza ambas restricciones.

### 6.6. DEFAULT

Establece un valor predeterminado cuando no se proporciona uno al insertar un registro.

```sql
CREATE TABLE pedidos (
    id INTEGER PRIMARY KEY,
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    estado VARCHAR(30) DEFAULT 'Pendiente'
);
```

Si insertamos:

```sql
INSERT INTO pedidos (id)
VALUES (1);
```

PostgreSQL asignará automáticamente:

- La fecha y hora actual.
- El estado `Pendiente`.

**Importante:** `DEFAULT` no es una restricción de integridad del mismo tipo que `PRIMARY KEY` o `CHECK`, pero es una característica de definición de columnas que ayuda a establecer valores iniciales.

Si insertamos explícitamente `NULL`, el valor predeterminado no se aplica.

---

## 7. Resumen de las restricciones

| Restricción | ¿Qué garantiza? |
|---|---|
| PRIMARY KEY | Identificación única y obligatoria. |
| FOREIGN KEY | Integridad de las relaciones entre tablas. |
| UNIQUE | Evita valores duplicados. |
| NOT NULL | Obliga a proporcionar un valor. |
| CHECK | Valida una condición. |
| DEFAULT | Asigna un valor cuando no se proporciona uno. |

---

## 8. Integridad de los datos

La integridad de los datos consiste en mantener la información correcta, coherente y válida dentro de una base de datos.

Existen varios tipos importantes:

### 8.1. Integridad de entidad (Entity Integrity)

Garantiza que cada registro pueda identificarse de manera única.

Se consigue principalmente mediante la clave primaria.

Ejemplo:

```sql
id INTEGER PRIMARY KEY
```

No pueden existir dos registros con el mismo identificador ni registros sin identificador.

### 8.2. Integridad referencial (Referential Integrity)

Garantiza que las relaciones entre tablas sean válidas.

Se consigue mediante las claves foráneas.

Ejemplo:

Un pedido no puede pertenecer a un cliente que no existe.

```sql
FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
```

### 8.3. Integridad de dominio (Domain Integrity)

Garantiza que los valores almacenados pertenezcan al conjunto de valores permitidos para una columna.

Se consigue mediante:

- Tipos de datos.
- NOT NULL.
- CHECK.
- DEFAULT.
- Dominios definidos por el usuario.

Ejemplo:

```sql
edad INTEGER CHECK (edad >= 18)
```

### 8.4. Integridad definida por el negocio (Business Integrity)

Son reglas particulares que una organización necesita cumplir.

Ejemplos:

- Un empleado no puede tener un salario negativo.
- Un pedido debe tener una fecha de creación.
- Un producto debe tener un precio mayor que cero.
- Un cliente no puede realizar pedidos si está bloqueado.

Estas reglas pueden implementarse con restricciones, procedimientos, funciones, triggers o lógica de aplicación, según su complejidad.

---

## 9. Acciones de las claves foráneas: ON DELETE y ON UPDATE

Cuando una tabla tiene una clave foránea, debemos decidir qué sucede si se modifica o elimina el registro relacionado.

Imagina:

- Un cliente tiene varios pedidos.
- Los pedidos hacen referencia al cliente mediante `cliente_id`.

¿Qué debería pasar si eliminamos un cliente que tiene pedidos?

PostgreSQL permite definir diferentes comportamientos.

### 9.1. RESTRICT

Impide eliminar o modificar el registro referenciado mientras existan registros relacionados.

```sql
FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
ON DELETE RESTRICT
```

Es útil cuando no queremos perder información relacionada.

### 9.2. CASCADE

Propaga la operación a los registros relacionados.

```sql
FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
ON DELETE CASCADE
```

Si eliminamos un cliente, también se eliminarán sus pedidos relacionados.

**Precaución:** utilizar `CASCADE` sin comprender sus efectos puede provocar eliminaciones masivas de información.

### 9.3. SET NULL

Cuando se elimina el registro referenciado, la clave foránea de los registros relacionados se establece en `NULL`.

```sql
FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
ON DELETE SET NULL
```

La columna `cliente_id` debe permitir `NULL`.

### 9.4. SET DEFAULT

Cuando se elimina el registro referenciado, se asigna el valor predeterminado de la clave foránea.

```sql
FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
ON DELETE SET DEFAULT
```

El valor predeterminado debe cumplir la relación referencial. Por ejemplo, si el valor es 0, debe existir un cliente con identificador 0.

### 9.5. NO ACTION

Es el comportamiento predeterminado.

La operación se rechaza si al comprobar la restricción existen referencias que la dejarían inválida. En PostgreSQL, una restricción puede declararse `DEFERRABLE` para permitir que esa comprobación se posponga hasta el final de la transacción.

### Comparación

| Acción | Comportamiento |
|---|---|
| RESTRICT | Impide eliminar o modificar el registro referenciado si hay dependencias. |
| CASCADE | Propaga la eliminación o actualización a los registros relacionados. |
| SET NULL | Establece la clave foránea en NULL. |
| SET DEFAULT | Establece el valor predeterminado. |
| NO ACTION | Rechaza la operación si la integridad no se cumple al comprobar la restricción. |

Estas acciones pueden utilizarse tanto con `ON DELETE` como con `ON UPDATE`.

Ejemplo:

```sql
CREATE TABLE pedidos (
    id INTEGER PRIMARY KEY,
    cliente_id INTEGER,
    FOREIGN KEY (cliente_id)
        REFERENCES clientes(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

---

## 10. Restricciones a nivel de columna y a nivel de tabla

Las restricciones pueden declararse de dos maneras.

### A nivel de columna

Se aplican directamente a una columna.

```sql
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY,
    correo VARCHAR(150) UNIQUE,
    nombre VARCHAR(100) NOT NULL
);
```

### A nivel de tabla

Se declaran separadamente y pueden involucrar varias columnas.

```sql
CREATE TABLE detalle_pedido (
    pedido_id INTEGER,
    producto_id INTEGER,
    cantidad INTEGER NOT NULL,

    CONSTRAINT pk_detalle_pedido
        PRIMARY KEY (pedido_id, producto_id),

    CONSTRAINT chk_cantidad
        CHECK (cantidad > 0)
);
```

**¿Por qué asignar nombres a las restricciones?**

Porque facilita su identificación, mantenimiento y modificación.

Por ejemplo:

```sql
CONSTRAINT uq_usuario_correo UNIQUE (correo)
```

En lugar de depender de nombres generados automáticamente por PostgreSQL, podemos reconocer fácilmente la finalidad de cada restricción.

---

## 11. Crear, modificar y eliminar restricciones

Un DBA no solamente crea tablas. También necesita administrar su estructura.

### Agregar una restricción

```sql
ALTER TABLE usuarios
ADD CONSTRAINT uq_usuarios_correo
UNIQUE (correo);
```

### Agregar una clave foránea

```sql
ALTER TABLE pedidos
ADD CONSTRAINT fk_pedidos_clientes
FOREIGN KEY (cliente_id)
REFERENCES clientes(id);
```

### Agregar una restricción CHECK

```sql
ALTER TABLE productos
ADD CONSTRAINT chk_productos_precio
CHECK (precio > 0);
```

### Eliminar una restricción

```sql
ALTER TABLE usuarios
DROP CONSTRAINT uq_usuarios_correo;
```

### Cambiar una columna para que no admita NULL

```sql
ALTER TABLE usuarios
ALTER COLUMN nombre SET NOT NULL;
```

### Permitir nuevamente valores NULL

```sql
ALTER TABLE usuarios
ALTER COLUMN nombre DROP NOT NULL;
```

**Atención:** antes de agregar restricciones a tablas que ya contienen datos, hay que comprobar que los registros existentes cumplen las nuevas reglas. Si hay datos inválidos, PostgreSQL puede rechazar la operación.

---

##  Consideraciones importantes para un DBA

###  Las claves foráneas no siempre crean índices automáticamente

En PostgreSQL:

- La clave primaria crea automáticamente un índice único.
- Una restricción `UNIQUE` crea automáticamente un índice único.
- Una clave foránea no crea automáticamente un índice sobre la columna que referencia.

¿Por qué importa?

Cuando se consulta una tabla relacionada o se elimina/actualiza un registro de la tabla padre, PostgreSQL puede necesitar buscar registros en la tabla hija.

Por eso, en muchos casos conviene crear un índice sobre la columna de la clave foránea.

Ejemplo:

```sql
CREATE INDEX idx_pedidos_cliente_id
ON pedidos(cliente_id);
```

No es obligatorio crear índices para todas las claves foráneas. Debe evaluarse según las consultas, el volumen de datos y las operaciones que realiza la aplicación.

###  Las restricciones tienen impacto en las operaciones

Cada vez que se inserta, actualiza o elimina información, PostgreSQL debe comprobar las restricciones correspondientes.

Esto representa trabajo adicional para la base de datos, pero es necesario para proteger la integridad.

El objetivo no es eliminar restricciones para ganar velocidad sin analizar el problema, sino diseñarlas correctamente.

###  Cuidado con ON DELETE CASCADE

Una eliminación puede propagarse a varias tablas.

Antes de utilizar `CASCADE`, analiza:

- Qué tablas dependen de la tabla principal.
- Cuántos registros podrían eliminarse.
- Si la información debe conservarse por razones históricas o de auditoría.
- Si es preferible desactivar, archivar o marcar registros en lugar de eliminarlos.

###  Una clave primaria no garantiza que los datos sean correctos desde el punto de vista del negocio

Por ejemplo, un empleado podría tener:

- Un identificador válido.
- Un nombre.
- Un salario de 1000000000.

La clave primaria garantiza su identificación, pero no garantiza que el salario sea razonable. Para eso se requieren otras reglas.

###  Las restricciones no reemplazan los respaldos

Las restricciones protegen la integridad lógica de los datos, pero no protegen contra:

- Fallos físicos.
- Eliminaciones accidentales.
- Corrupción de archivos.
- Errores de infraestructura.
- Pérdida de información.

El DBA debe combinar integridad, seguridad, monitoreo y políticas de respaldo y recuperación.

---

##  Errores comunes que debes evitar

1. **Pensar que PRIMARY KEY y UNIQUE son lo mismo.**  
   Ambos garantizan unicidad, pero la clave primaria también es la identificación principal y no admite NULL.

2. **Pensar que una clave foránea siempre debe ser NOT NULL.**  
   Puede permitir NULL si la relación es opcional.

3. **Crear claves foráneas sin comprender la relación entre las tablas.**  
   Primero debe estar claro qué información depende de otra.

4. **Utilizar ON DELETE CASCADE en todas las relaciones.**  
   Puede provocar la eliminación de datos que deberían conservarse.

5. **No establecer restricciones CHECK para reglas importantes.**  
   Esto puede permitir datos inválidos.

6. **Creer que DEFAULT impide almacenar NULL.**  
   DEFAULT solamente se aplica cuando no se proporciona un valor y no sustituye a NOT NULL.

7. **No nombrar las restricciones.**  
   Los nombres descriptivos facilitan el mantenimiento.

8. **Crear claves primarias con columnas que pueden cambiar.**  
   Conviene evaluar si es mejor una clave sustituta estable.

9. **No revisar los datos existentes antes de agregar restricciones.**  
   Los datos que incumplen la regla pueden impedir que se aplique.

---

## Conceptos que debes recordar

- **Clave:** atributo o conjunto de atributos que permite identificar registros o establecer relaciones.
- **Superclave:** conjunto de atributos que identifica de forma única una fila.
- **Clave candidata:** superclave mínima.
- **Clave primaria:** clave candidata elegida para identificar cada registro.
- **Clave alternativa:** clave candidata que no fue seleccionada como primaria.
- **Clave foránea:** columna o conjunto de columnas que establece una relación con otra tabla.
- **Clave compuesta:** clave formada por dos o más columnas.
- **Clave natural:** utiliza un dato con significado en el negocio.
- **Clave sustituta:** identificador generado por el sistema.
- **Constraint:** regla que controla los datos permitidos.
- **PRIMARY KEY:** identifica de forma única y obligatoria.
- **FOREIGN KEY:** garantiza la integridad referencial.
- **UNIQUE:** evita duplicados.
- **NOT NULL:** impide valores nulos.
- **CHECK:** valida condiciones.
- **DEFAULT:** establece valores predeterminados.
- **Integridad de entidad:** garantiza la identificación de los registros.
- **Integridad referencial:** mantiene válidas las relaciones entre tablas.
- **Integridad de dominio:** controla los valores permitidos.

---
##  Recursos oficiales para profundizar

- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — Data Definition](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html)

Estos recursos son especialmente útiles para conocer el comportamiento real de las restricciones y las operaciones de mantenimiento en PostgreSQL.