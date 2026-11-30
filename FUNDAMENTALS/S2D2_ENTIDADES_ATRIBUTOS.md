# Semana 2 — Día 2: Entidades y atributos

## 1. Objetivos de aprendizaje

Al finalizar este tema debes ser capaz de:

- Comprender qué es una entidad y cómo identificarla.
- Diferenciar entidades fuertes y débiles.
- Comprender los diferentes tipos de entidades.
- Identificar atributos de una entidad.
- Diferenciar los tipos de atributos.
- Identificar atributos clave y sus características.
- Comprender cómo se representan las entidades y atributos en un modelo ER.
- Transformar entidades y atributos en tablas y columnas.
- Elegir correctamente los tipos de datos de los atributos.
- Identificar errores comunes en el diseño de entidades y atributos.
- Comprender la importancia de las entidades y atributos para un DBA.

---

# 2. ¿Qué es una entidad?

Una entidad (Entity) es un objeto, persona, lugar, concepto o elemento del mundo real sobre el cual necesitamos almacenar información en una base de datos.

En otras palabras, una entidad representa algo que tiene importancia para el sistema y sobre lo cual necesitamos registrar datos.

### Ejemplos de entidades

| Sistema | Entidades |
|---|---|
| Universidad | Estudiante, profesor, curso, matrícula |
| Hospital | Paciente, médico, cita, medicamento |
| Banco | Cliente, cuenta, transacción, préstamo |
| Tienda | Cliente, producto, pedido, categoría |
| Empresa | Empleado, departamento, proyecto |
| Biblioteca | Libro, autor, usuario, préstamo |

Por ejemplo, en un sistema de una tienda necesitamos almacenar información de los clientes.

Cada cliente tiene características como nombre, apellido, correo y teléfono.

Por lo tanto, CLIENTE es una entidad.

### Representación

En un diagrama ER tradicional, una entidad se representa mediante un rectángulo.

```text
+----------------------+
|       CLIENTE        |
+----------------------+
```

En una base de datos relacional, generalmente una entidad se convierte en una tabla.

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100),
    apellido VARCHAR(100),
    correo VARCHAR(150)
);
```

En este ejemplo:

- CLIENTE es la entidad.
- cliente es la tabla creada en PostgreSQL.
- Cada fila representa una instancia de la entidad.
- Cada columna representa un atributo.

## 2.1 ¿Qué es una instancia de una entidad?

Es un elemento individual que pertenece a una entidad.

Por ejemplo, si tenemos la entidad CLIENTE, cada cliente registrado es una instancia.

| id_cliente | nombre | apellido |
|---|---|---|
| 1 | Carlos | Pérez |
| 2 | María | Gómez |
| 3 | Andrés | López |

Aquí tenemos:

- Una entidad: CLIENTE.
- Tres instancias: Carlos, María y Andrés.

Es importante diferenciar:

- Entidad: representa el concepto general.
- Instancia: representa un elemento específico de ese concepto.
- Tabla: implementación de la entidad en una base de datos relacional.
- Fila o registro: implementación de una instancia.

## 2.2 ¿Cómo identificar una entidad?

Para identificar entidades debemos analizar qué elementos necesita administrar el sistema.

Una buena pregunta es:

**¿Sobre qué elementos necesitamos almacenar información de manera independiente?**

Ejemplo: una empresa necesita administrar empleados, departamentos y proyectos.

Podemos identificar:

- EMPLEADO: porque necesitamos registrar información de cada empleado.
- DEPARTAMENTO: porque necesitamos registrar información de cada departamento.
- PROYECTO: porque necesitamos registrar información de cada proyecto.

Sin embargo, no toda palabra que aparece en los requisitos de un sistema necesariamente debe convertirse en una entidad.

Debemos analizar si representa un elemento que necesita identificarse, almacenarse y administrarse.

### Criterios para identificar una entidad

1. Tiene información propia que necesitamos almacenar.
2. Puede tener varias instancias.
3. Tiene características o atributos.
4. Puede necesitar un identificador.
5. Puede relacionarse con otras entidades.
6. Tiene importancia dentro de las reglas del negocio.

---

# 3. Clasificación de las entidades

Existen diferentes formas de clasificar las entidades dependiendo de su naturaleza y función dentro del modelo.

## 3.1 Entidad fuerte

Una entidad fuerte es aquella que puede identificarse de manera independiente, sin necesitar otra entidad para completar su identificación.

Generalmente tiene su propia clave primaria.

Ejemplos:

- CLIENTE.
- PRODUCTO.
- EMPLEADO.
- DEPARTAMENTO.

Ejemplo:

```text
+---------------------+
|       CLIENTE       |
+---------------------+
| PK id_cliente       |
|    nombre           |
|    apellido         |
|    correo           |
+---------------------+
```

La entidad CLIENTE tiene su propio identificador: id_cliente.

Por lo tanto, puede identificarse independientemente de otras entidades.

## 3.2 Entidad débil

Una entidad débil es aquella cuya identificación depende de otra entidad.

No tiene una identificación completa e independiente dentro del modelo ER.

Ejemplo:

Una empresa registra empleados y los familiares que cada empleado tiene como beneficiarios.

Podemos tener:

**EMPLEADO**

- id_empleado.
- nombre.
- apellido.

**BENEFICIARIO**

- numero_beneficiario.
- nombre.
- parentesco.

El número de beneficiario puede repetirse entre empleados diferentes.

Por ejemplo:

| id_empleado | numero_beneficiario | nombre |
|---|---|---|
| 1 | 1 | Laura |
| 1 | 2 | Pedro |
| 2 | 1 | Andrés |

Para identificar un beneficiario necesitamos combinar:

- id_empleado.
- numero_beneficiario.

La clave primaria podría ser:

```sql
PRIMARY KEY (id_empleado, numero_beneficiario)
```

En este caso, BENEFICIARIO es una entidad débil respecto a EMPLEADO.

### Características de una entidad débil

- Depende de otra entidad para su identificación.
- Tiene una relación identificadora con una entidad fuerte.
- Generalmente utiliza una clave parcial.
- Su identificación suele incluir la clave de la entidad propietaria.

**Importante:** Una entidad débil no necesariamente significa que no pueda existir físicamente por separado. Se refiere a su dependencia dentro del modelo de identificación.

## 3.3 Entidad asociativa

Una entidad asociativa permite representar una relación entre dos o más entidades.

Se utiliza especialmente para resolver relaciones muchos a muchos (N:M).

Ejemplo:

Un estudiante puede inscribirse en muchos cursos y un curso puede tener muchos estudiantes.

Necesitamos una entidad intermedia llamada MATRICULA.

```text
ESTUDIANTE
    |
    | 1
    |
    | N
MATRICULA
    |
    | N
    |
    | 1
  CURSO
```

MATRICULA puede almacenar:

- id_estudiante.
- id_curso.
- fecha_matricula.
- estado.
- nota_final.

La entidad asociativa tiene información propia y representa la participación de un estudiante en un curso.

---

# 4. ¿Qué es un atributo?

Un atributo (Attribute) es una característica o propiedad que describe una entidad.

Los atributos permiten almacenar los detalles de cada instancia.

Ejemplo:

La entidad CLIENTE puede tener los siguientes atributos:

- id_cliente.
- nombre.
- apellido.
- correo.
- teléfono.
- fecha_nacimiento.

Representación:

```text
              CLIENTE
                 |
    +------------+------------+
    |            |            |
 id_cliente    nombre       apellido
    |
  correo
    |
 telefono
```

En una base de datos relacional, cada atributo generalmente se convierte en una columna.

Ejemplo:

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100),
    apellido VARCHAR(100),
    correo VARCHAR(150),
    telefono VARCHAR(20),
    fecha_nacimiento DATE
);
```

Aquí:

- id_cliente es un atributo.
- nombre es un atributo.
- apellido es un atributo.
- correo es un atributo.
- telefono es un atributo.
- fecha_nacimiento es un atributo.

## 4.1 Diferencia entre entidad y atributo

Esta diferencia es fundamental.

| Entidad | Atributo |
|---|---|
| Representa un elemento o concepto | Representa una característica |
| Generalmente se transforma en una tabla | Generalmente se transforma en una columna |
| Puede tener múltiples instancias | Describe cada instancia |
| Puede tener relaciones | Puede participar en la identificación |

Ejemplo:

En una universidad:

- ESTUDIANTE es una entidad.
- nombre es un atributo.
- fecha_nacimiento es un atributo.
- CURSO es una entidad.
- nombre_curso es un atributo.

### ¿Cómo saber si algo es una entidad o un atributo?

Supongamos que estamos diseñando una base de datos para una tienda.

Tenemos el siguiente elemento: CATEGORÍA.

¿Es una entidad o un atributo?

Depende de los requisitos.

**Caso 1: Categoría como atributo**

Si únicamente necesitamos guardar una clasificación sencilla del producto y no necesitamos administrar información adicional sobre ella, podría ser un atributo.

```text
PRODUCTO
- id_producto
- nombre
- categoria
```

**Caso 2: Categoría como entidad**

Si necesitamos administrar categorías, sus descripciones, estados y relaciones con productos, es mejor crear una entidad independiente.

```text
PRODUCTO
- id_producto
- nombre
- id_categoria (FK)

CATEGORIA
- id_categoria
- nombre
- descripcion
- estado
```

La decisión depende de las necesidades del negocio y de cómo se utilizará la información.

---

# 5. Tipos de atributos

Los atributos pueden clasificarse según su estructura, cantidad de valores, forma de obtención y función dentro del modelo.

## 5.1 Atributo simple

Es un atributo que se considera indivisible para el propósito del sistema.

Ejemplos:

- Edad.
- Salario.
- Estado.
- Fecha_nacimiento.
- Peso.

Ejemplo:

```text
EMPLEADO
- id_empleado
- nombre
- salario
```

El salario se considera simple porque no necesitamos dividirlo en componentes para representar el dato.

## 5.2 Atributo compuesto

Es un atributo que puede dividirse en componentes más pequeños.

Ejemplo: DIRECCIÓN.

Puede estar compuesta por:

- Calle.
- Número.
- Barrio.
- Ciudad.
- Departamento.
- Código postal.

Otro ejemplo: NOMBRE COMPLETO.

Puede dividirse en:

- Primer nombre.
- Segundo nombre.
- Primer apellido.
- Segundo apellido.

### ¿Por qué utilizar atributos compuestos?

Porque en ocasiones necesitamos consultar o modificar sus componentes de manera independiente.

Por ejemplo:

- Buscar clientes por ciudad.
- Filtrar empleados por departamento.
- Consultar personas por apellido.

En una base de datos relacional, normalmente los componentes se representan como columnas independientes cuando se necesitan consultar por separado.

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    primer_nombre VARCHAR(50),
    segundo_nombre VARCHAR(50),
    primer_apellido VARCHAR(50),
    segundo_apellido VARCHAR(50),
    ciudad VARCHAR(100),
    barrio VARCHAR(100)
);
```

## 5.3 Atributo monovalorado

Es un atributo que tiene un único valor para cada instancia de una entidad.

Ejemplo:

Un empleado tiene una fecha de nacimiento.

| id_empleado | nombre | fecha_nacimiento |
|---|---|---|
| 1 | Carlos | 1990-05-10 |
| 2 | María | 1995-08-15 |

Cada empleado tiene un solo valor de fecha de nacimiento.

## 5.4 Atributo multivaluado

Es un atributo que puede tener varios valores para una misma instancia.

Ejemplo:

Un cliente puede tener varios números telefónicos.

```text
CLIENTE
- id_cliente
- nombre
- telefonos
```

Conceptualmente:

```text
Carlos
  |
  +-- 3001111111
  +-- 3012222222
  +-- 3023333333
```

En la notación Chen se representa mediante un óvalo doble.

### ¿Cómo se implementa en una base de datos relacional?

No es recomendable almacenar varios teléfonos en una sola columna separados por comas.

Una solución normalizada es crear una tabla independiente.

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100)
);

CREATE TABLE telefono_cliente (
    id_telefono INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_cliente INT NOT NULL,
    telefono VARCHAR(20) NOT NULL,

    FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
);
```

De esta manera, cada teléfono se almacena en un registro independiente.

## 5.5 Atributo derivado

Es un atributo cuyo valor puede calcularse a partir de otros datos almacenados.

Ejemplo:

La edad puede calcularse utilizando la fecha de nacimiento.

```text
fecha_nacimiento = 1990-05-10

edad = calcular según la fecha actual
```

En un modelo ER tradicional, los atributos derivados se representan con óvalos discontinuos.

### ¿Se deben almacenar los atributos derivados?

Depende del caso.

Por ejemplo, la edad cambia con el tiempo. Si la almacenamos como un dato fijo, puede quedar desactualizada.

Es preferible almacenar fecha_nacimiento y calcular la edad cuando se necesite.

En PostgreSQL:

```sql
SELECT
    fecha_nacimiento,
    EXTRACT(YEAR FROM AGE(CURRENT_DATE, fecha_nacimiento))::INT AS edad
FROM cliente;
```

Otros ejemplos de atributos derivados:

- Total de una factura: suma de sus detalles.
- Saldo de una cuenta: depende de sus movimientos, según las reglas del sistema.
- Duración de un contrato: diferencia entre fechas.
- Total de pedidos: cantidad de pedidos registrados para un cliente.

**Importante:** No todos los valores calculables deben evitarse como columnas almacenadas. En determinados sistemas se pueden almacenar valores derivados por razones de rendimiento, auditoría o requisitos históricos, siempre que se controle su consistencia.

## 5.6 Atributo clave

Es un atributo que permite identificar de manera única una instancia de una entidad.

Ejemplo:

```text
CLIENTE
- id_cliente (PK)
- nombre
- apellido
- correo
```

El atributo id_cliente identifica a cada cliente.

En los diagramas ER tradicionales se representa subrayado.

### Características

- Debe identificar de manera única cada instancia.
- No debe tener valores repetidos.
- Debe permitir identificar los registros de forma confiable.
- En una clave primaria no se permiten valores NULL.

## 5.7 Atributo opcional

Es un atributo que puede no tener un valor para algunas instancias.

Ejemplo:

Un cliente puede tener un teléfono secundario, pero no todos los clientes lo proporcionan.

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    telefono_secundario VARCHAR(20)
);
```

En este caso, telefono_secundario permite NULL.

## 5.8 Atributo obligatorio

Es un atributo que debe tener un valor para cada instancia.

Ejemplo:

El nombre de un cliente es obligatorio.

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);
```

La restricción NOT NULL impide que el atributo quede sin valor.

---

# 6. Claves y atributos identificadores

Los atributos también cumplen funciones especiales dentro del diseño de bases de datos.

Es importante conocer los siguientes conceptos.

## 6.1 Clave primaria (Primary Key)

Es el atributo o conjunto de atributos elegido para identificar de manera única cada registro.

Ejemplo:

```sql
CREATE TABLE empleado (
    id_empleado INT PRIMARY KEY,
    nombre VARCHAR(100),
    salario NUMERIC(12,2)
);
```

id_empleado es la clave primaria.

## 6.2 Clave candidata (Candidate Key)

Es un atributo o combinación de atributos que puede identificar de manera única cada instancia.

Ejemplo:

Una tabla de empleados tiene:

- id_empleado.
- numero_documento.
- correo_corporativo.

Si los tres son únicos y obligatorios según las reglas del sistema, pueden ser claves candidatas.

Elegimos una como clave primaria y las demás pueden tener restricciones UNIQUE.

## 6.3 Clave alternativa

Es una clave candidata que no fue seleccionada como clave primaria.

Ejemplo:

- id_empleado: PK.
- numero_documento: clave alternativa.
- correo_corporativo: clave alternativa.

En PostgreSQL:

```sql
CREATE TABLE empleado (
    id_empleado INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero_documento VARCHAR(30) NOT NULL UNIQUE,
    correo_corporativo VARCHAR(150) NOT NULL UNIQUE,
    nombre VARCHAR(100) NOT NULL
);
```

## 6.4 Clave compuesta

Está formada por dos o más atributos.

Ejemplo:

Una tabla de matrícula puede utilizar:

- id_estudiante.
- id_curso.

La combinación identifica cada matrícula.

```sql
CREATE TABLE matricula (
    id_estudiante INT,
    id_curso INT,
    fecha_matricula DATE,

    PRIMARY KEY (id_estudiante, id_curso)
);
```

Ninguna de las dos columnas tiene que ser única por separado, pero su combinación sí debe serlo.

## 6.5 Clave sustituta (Surrogate Key)

Es un identificador creado artificialmente para identificar registros, sin representar necesariamente un dato del negocio.

Ejemplo:

```sql
id_cliente BIGINT GENERATED ALWAYS AS IDENTITY
```

El identificador se genera automáticamente.

Se diferencia de una clave natural porque no representa directamente un atributo propio del negocio.

**Ejemplo de clave natural:** número de documento de identidad.

**Ejemplo de clave sustituta:** id_cliente generado por la base de datos.

Un DBA debe comprender cuándo conviene utilizar cada alternativa.

---

# 7. Dominio de un atributo

El dominio de un atributo es el conjunto de valores permitidos que puede tomar ese atributo.

Por ejemplo:

Para el atributo estado de un pedido, podríamos definir los valores permitidos:

- PENDIENTE.
- PAGADO.
- ENVIADO.
- CANCELADO.

El dominio establece qué valores son válidos.

Otro ejemplo:

| Atributo | Dominio |
|---|---|
| edad | Números enteros dentro de un rango válido |
| correo | Cadenas con formato de correo |
| fecha_nacimiento | Fechas válidas |
| salario | Valores numéricos no negativos |
| estado_pedido | Estados definidos por el negocio |

### ¿Cómo controlar el dominio en PostgreSQL?

Mediante tipos de datos y restricciones.

```sql
CREATE TABLE pedido (
    id_pedido INT PRIMARY KEY,
    estado VARCHAR(20) NOT NULL,
    total NUMERIC(12,2) NOT NULL,

    CONSTRAINT chk_estado
        CHECK (
            estado IN (
                'PENDIENTE',
                'PAGADO',
                'ENVIADO',
                'CANCELADO'
            )
        ),

    CONSTRAINT chk_total
        CHECK (total >= 0)
);
```

Aquí estamos estableciendo reglas sobre los valores permitidos.

**Importante:** El tipo de dato define una categoría de valores posibles, mientras que las restricciones permiten establecer reglas más específicas.

---

# 8. Tipos de datos de los atributos

Cuando transformamos un modelo lógico en un modelo físico, debemos elegir tipos de datos apropiados.

En PostgreSQL, algunos de los tipos más utilizados son:

| Tipo | Uso | Ejemplo |
|---|---|---|
| SMALLINT | Enteros pequeños | 25 |
| INTEGER | Números enteros | 1000 |
| BIGINT | Enteros grandes | 987654321 |
| NUMERIC | Números decimales exactos | 1500.50 |
| REAL | Números aproximados | 3.1415 |
| VARCHAR(n) | Texto de longitud máxima definida | 'Carlos' |
| TEXT | Texto de longitud variable | Descripción |
| DATE | Fecha | 2026-11-27 |
| TIME | Hora | 14:30:00 |
| TIMESTAMP | Fecha y hora | 2026-11-27 14:30:00 |
| BOOLEAN | Verdadero o falso | TRUE |
| UUID | Identificador universal | UUID |

### Ejemplo de selección de tipos

Para una entidad EMPLEADO:

```sql
CREATE TABLE empleado (
    id_empleado BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    documento VARCHAR(30) UNIQUE NOT NULL,
    salario NUMERIC(12,2),
    fecha_nacimiento DATE,
    fecha_contratacion DATE NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE
);
```

### Buenas prácticas al elegir tipos de datos

1. Utilizar INTEGER o BIGINT según el volumen esperado de identificadores.
2. Utilizar NUMERIC para cantidades monetarias que requieren precisión decimal.
3. Utilizar DATE para fechas sin hora.
4. Utilizar TIMESTAMP para registrar fecha y hora.
5. Utilizar VARCHAR para cadenas con límites definidos.
6. Utilizar TEXT cuando no sea necesario establecer un límite específico.
7. Utilizar BOOLEAN para valores verdaderos o falsos.
8. Evitar almacenar números telefónicos como INTEGER: deben ser texto porque pueden incluir prefijos, ceros iniciales y otros caracteres.
9. No almacenar fechas como VARCHAR si necesitas operaciones y validaciones propias de fechas.

---

# 9. Representación de entidades y atributos en el modelo ER

En la notación Chen:

| Elemento | Representación |
|---|---|
| Entidad | Rectángulo |
| Entidad débil | Rectángulo doble |
| Atributo | Óvalo |
| Atributo clave | Óvalo con nombre subrayado |
| Atributo multivaluado | Óvalo doble |
| Atributo derivado | Óvalo discontinuo |
| Relación | Rombo |

Ejemplo conceptual:

```text
                  (nombre)
                     |
                     |
(documento) ---- [EMPLEADO] ---- (salario)
                     |
                     |
              (fecha_ingreso)
```

En este ejemplo:

- EMPLEADO es la entidad.
- nombre es un atributo.
- documento es un atributo.
- salario es un atributo.
- fecha_ingreso es un atributo.

En la práctica, las herramientas modernas también utilizan notación Crow's Foot para mostrar las tablas, sus columnas y sus relaciones.

---

# 10. Del diseño de entidades y atributos a PostgreSQL

Vamos a desarrollar un ejemplo completo.

## Escenario: Sistema de empleados de una empresa

Una empresa necesita almacenar información de sus empleados.

Cada empleado tiene:

- Identificador.
- Documento.
- Nombre.
- Apellido.
- Correo electrónico.
- Teléfono.
- Fecha de nacimiento.
- Salario.
- Estado.

### Paso 1. Identificar la entidad

La entidad es EMPLEADO porque representa un elemento que necesitamos administrar.

### Paso 2. Identificar los atributos

| Atributo | Descripción |
|---|---|
| id_empleado | Identificador interno |
| documento | Documento de identidad |
| nombre | Nombre del empleado |
| apellido | Apellido del empleado |
| correo | Correo electrónico |
| telefono | Número telefónico |
| fecha_nacimiento | Fecha de nacimiento |
| salario | Salario del empleado |
| activo | Estado del empleado |

### Paso 3. Identificar las claves

- id_empleado: clave primaria.
- documento: clave candidata y alternativa, si es único.
- correo: clave candidata y alternativa, si es único y obligatorio.

### Paso 4. Definir los dominios y restricciones

- nombre: texto obligatorio.
- documento: texto obligatorio y único.
- salario: número decimal no negativo.
- fecha_nacimiento: fecha válida.
- activo: valor booleano.

### Paso 5. Crear la tabla

```sql
CREATE TABLE empleado (
    id_empleado BIGINT GENERATED ALWAYS AS IDENTITY,
    documento VARCHAR(30) NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    correo VARCHAR(150),
    telefono VARCHAR(20),
    fecha_nacimiento DATE,
    salario NUMERIC(12,2),
    activo BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT pk_empleado
        PRIMARY KEY (id_empleado),

    CONSTRAINT uq_empleado_documento
        UNIQUE (documento),

    CONSTRAINT chk_empleado_salario
        CHECK (salario IS NULL OR salario >= 0)
);
```

### Paso 6. Insertar registros

```sql
INSERT INTO empleado (
    documento,
    nombre,
    apellido,
    correo,
    telefono,
    fecha_nacimiento,
    salario
)
VALUES
(
    '123456789',
    'Carlos',
    'Pérez',
    'carlos@email.com',
    '3001111111',
    '1990-05-10',
    3500000
),
(
    '987654321',
    'María',
    'Gómez',
    'maria@email.com',
    '3012222222',
    '1995-08-15',
    4200000
);
```

### Paso 7. Consultar los registros

```sql
SELECT *
FROM empleado;
```

### Paso 8. Consultar la estructura de la tabla

En PostgreSQL puedes consultar las columnas y sus tipos de datos mediante:

```sql
SELECT
    column_name,
    data_type,
    character_maximum_length,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'empleado'
ORDER BY ordinal_position;
```

Así puedes comprobar cómo los atributos del diseño se convirtieron en columnas físicas.

---

# 11. Buenas prácticas de diseño para un DBA

El diseño correcto de entidades y atributos es importante para mantener bases de datos consistentes, comprensibles y fáciles de mantener.

## 11.1 Utilizar nombres claros

Evitar nombres ambiguos como:

- dato1.
- campo2.
- valor.
- info.

Preferir:

- fecha_nacimiento.
- numero_documento.
- salario.
- estado_pedido.

## 11.2 Evitar almacenar varios datos en una sola columna

Diseño problemático:

| id_cliente | telefonos |
|---|---|
| 1 | 3001111111, 3012222222 |

Mejor diseño:

CLIENTE:

| id_cliente | nombre |
|---|---|
| 1 | Carlos |

TELEFONO_CLIENTE:

| id_telefono | id_cliente | telefono |
|---|---|---|
| 1 | 1 | 3001111111 |
| 2 | 1 | 3012222222 |

## 11.3 Evitar atributos redundantes

No almacenar información que puede calcularse fácilmente, salvo que exista una razón de negocio o técnica.

Ejemplo:

Almacenar fecha_nacimiento y edad puede generar inconsistencias porque la edad cambia con el tiempo.

## 11.4 Elegir correctamente la clave primaria

Una clave primaria debe ser estable, única y no nula.

No se recomienda utilizar atributos que pueden cambiar con frecuencia como identificadores principales sin analizar sus consecuencias.

## 11.5 Definir correctamente la obligatoriedad

Utilizar NOT NULL cuando el dato sea obligatorio.

Permitir NULL cuando realmente exista una ausencia de información válida.

No confundir NULL con cero, cadena vacía o falso.

## 11.6 Utilizar tipos de datos adecuados

No utilizar VARCHAR para absolutamente todo.

Elegir tipos que representen correctamente la naturaleza de cada dato.

## 11.7 Comprender las reglas del negocio

Antes de crear una entidad o atributo, debemos comprender qué necesita el sistema.

Por ejemplo:

- ¿Un empleado puede tener varios teléfonos?
- ¿Un cliente puede tener varios correos?
- ¿Un producto puede pertenecer a más de una categoría?
- ¿El salario es obligatorio?
- ¿La fecha de nacimiento puede ser desconocida?

Las respuestas determinan el diseño.

---

# 12. Errores comunes en el diseño

| Error | Problema que puede ocasionar |
|---|---|
| Confundir entidades con atributos | Estructura incorrecta |
| No definir identificadores | Dificultad para identificar registros |
| Almacenar listas en una columna | Dificultad para consultar y mantener datos |
| Utilizar tipos de datos incorrectos | Errores de validación y almacenamiento |
| Duplicar información | Inconsistencias |
| No definir restricciones | Datos inválidos |
| Usar nombres ambiguos | Dificultad de mantenimiento |
| Almacenar valores derivados sin control | Datos desactualizados |
| Permitir NULL sin justificación | Información incompleta |

---

# 13. Importancia de las entidades y atributos para un DBA

Un DBA debe comprender profundamente la estructura de los datos porque sus decisiones afectan directamente la administración de la base de datos.

### 13.1 Administración de estructuras

El DBA necesita comprender las entidades y sus atributos para crear, modificar y eliminar tablas y columnas correctamente.

### 13.2 Integridad de datos

Debe establecer restricciones para garantizar que la información almacenada cumpla las reglas del negocio.

### 13.3 Rendimiento

Una mala definición de atributos puede ocasionar problemas en las consultas.

Por ejemplo:

- Tipos de datos inadecuados.
- Columnas innecesariamente grandes.
- Información duplicada.
- Falta de identificadores adecuados.

### 13.4 Seguridad

Algunos atributos pueden contener información sensible, como documentos, correos o datos personales.

El DBA debe comprender qué información se almacena y aplicar las políticas de acceso y protección correspondientes.

### 13.5 Mantenimiento y evolución

Cuando un sistema cambia, pueden necesitarse nuevos atributos o entidades.

El DBA debe evaluar cómo esos cambios afectan las estructuras existentes, las aplicaciones y los datos.

---


#  Resumen general

| Concepto | Definición |
|---|---|
| Entidad | Elemento sobre el cual se almacena información |
| Instancia | Elemento individual de una entidad |
| Entidad fuerte | Puede identificarse independientemente |
| Entidad débil | Depende de otra entidad para identificarse |
| Entidad asociativa | Representa una asociación entre entidades |
| Atributo | Característica de una entidad |
| Atributo simple | No se divide en componentes para el sistema |
| Atributo compuesto | Puede dividirse en componentes |
| Atributo monovalorado | Tiene un único valor por instancia |
| Atributo multivaluado | Puede tener varios valores por instancia |
| Atributo derivado | Puede calcularse a partir de otros datos |
| Atributo clave | Permite identificar una instancia |
| Dominio | Valores permitidos para un atributo |
| Clave primaria | Identificador único seleccionado para la tabla |
| Clave candidata | Identificador único potencial |
| Clave alternativa | Clave candidata no seleccionada como primaria |
| Clave compuesta | Clave formada por varios atributos |
| Clave sustituta | Identificador artificial |

## Idea fundamental para recordar

Una entidad representa qué elemento queremos almacenar en una base de datos, mientras que los atributos representan qué información necesitamos conocer sobre ese elemento.

Por ejemplo:

- ENTIDAD: EMPLEADO.
- ATRIBUTOS: identificación, nombre, apellido, salario y fecha de contratación.
- INSTANCIA: Carlos Pérez, empleado con identificación 1001.

El diseño correcto de entidades y atributos es la base para construir tablas bien estructuradas, establecer restricciones y mantener la integridad de los datos.

---

**Meta final:** Poder identificar y diseñar correctamente las entidades y atributos de un sistema antes de comenzar a crear sus tablas en PostgreSQL.