# Modelo Entidad-Relación (ER)
 
**Objetivo:** Comprender cómo se representan los datos de un sistema, cómo se relacionan entre sí y cómo se transforma un modelo ER en una estructura de base de datos relacional.

---

# 1. ¿Qué es el Modelo Entidad-Relación?

El Modelo Entidad-Relación (ER, Entity-Relationship Model) es una herramienta utilizada para diseñar y representar la estructura de una base de datos.

Permite identificar:

- Qué información necesita almacenar un sistema.
- Cuáles son los elementos principales de esa información.
- Qué características tiene cada elemento.
- Cómo se relacionan los diferentes elementos entre sí.
- Qué reglas deben cumplirse para mantener la integridad de los datos.

En términos sencillos, el modelo ER permite diseñar cómo estará organizada la información antes de crear las tablas en una base de datos.

### Ejemplo sencillo

Imaginemos un sistema para administrar una universidad.

La universidad necesita almacenar información sobre:

- Estudiantes.
- Profesores.
- Cursos.
- Matrículas.

Estos elementos representan diferentes conceptos del mundo real que necesitan ser almacenados y relacionados.

Por ejemplo:

- Un estudiante puede inscribirse en varios cursos.
- Un curso puede tener varios estudiantes.
- Un profesor puede impartir varios cursos.

El modelo ER permite representar estas situaciones de manera organizada.

## 1.1 ¿Para qué sirve?

El modelo ER se utiliza principalmente para:

1. Diseñar bases de datos antes de implementarlas.
2. Identificar entidades y sus características.
3. Definir las relaciones entre los datos.
4. Evitar información duplicada o estructuras mal diseñadas.
5. Establecer reglas de integridad.
6. Facilitar la comunicación entre desarrolladores, analistas y administradores de bases de datos.
7. Documentar la arquitectura de una base de datos.

## 1.2 ¿Por qué es importante para un DBA?

Un DBA no solamente administra servidores y ejecuta consultas SQL. También necesita comprender cómo está organizada la información que almacena una base de datos.

El conocimiento del modelo ER permite al DBA:

- Comprender la estructura de una base de datos existente.
- Identificar relaciones entre tablas.
- Detectar posibles problemas de diseño.
- Analizar dependencias entre los datos.
- Evaluar cambios en la estructura de una base de datos.
- Comprender cómo las relaciones afectan las consultas y el rendimiento.
- Participar en procesos de diseño y optimización.

**Importante:** El modelo ER es una representación del diseño de los datos. No es una base de datos ni un lenguaje de programación.

---

# 2. Elementos principales del Modelo ER

El modelo ER tiene tres componentes fundamentales:

1. Entidades.
2. Atributos.
3. Relaciones.

## 2.1 Entidades (Entities)

Una entidad representa un objeto, persona, lugar, concepto o elemento del mundo real sobre el cual necesitamos almacenar información.

Ejemplos:

- Persona.
- Cliente.
- Producto.
- Empleado.
- Departamento.
- Factura.
- Vehículo.

En una base de datos relacional, normalmente una entidad se transforma en una tabla.

### Ejemplo

Tenemos un sistema que administra clientes.

La entidad sería:

**CLIENTE**

Y necesitamos almacenar información como:

- Identificación.
- Nombre.
- Apellido.
- Correo electrónico.
- Teléfono.

La entidad CLIENTE representa el concepto que queremos almacenar.

Su representación simplificada:

```text
CLIENTE
----------------
id_cliente
nombre
apellido
correo
telefono
```

### Tipos de entidades

**A. Entidad fuerte**

Es una entidad que puede identificarse por sí misma y no depende de otra entidad para existir dentro del modelo.

Ejemplos:

- CLIENTE.
- PRODUCTO.
- EMPLEADO.

Normalmente tiene una clave primaria propia.

**B. Entidad débil**

Es una entidad cuya identificación o existencia depende de otra entidad.

Por ejemplo:

Una empresa registra empleados y cada empleado puede tener varios familiares como beneficiarios.

Podríamos tener:

- EMPLEADO.
- BENEFICIARIO.

Un beneficiario pertenece a un empleado. Para identificarlo podríamos utilizar el identificador del empleado junto con un número de beneficiario.

En este caso, BENEFICIARIO puede modelarse como entidad débil.

**Importante:** Una entidad débil no significa que sea menos importante. Significa que tiene una dependencia de identificación respecto a otra entidad.

---

## 2.2 Atributos (Attributes)

Los atributos son las características o propiedades que describen una entidad.

Por ejemplo, para la entidad CLIENTE:

- id_cliente.
- nombre.
- apellido.
- correo.
- teléfono.
- fecha_nacimiento.

Cada atributo representa un dato que necesitamos almacenar.

### Clasificación de los atributos

**A. Atributo simple**

Es un atributo que no se divide en componentes más pequeños dentro del modelo.

Ejemplos:

- Edad.
- Salario.
- Fecha_nacimiento.

**B. Atributo compuesto**

Es un atributo que puede dividirse en varios componentes.

Ejemplo:

Dirección:

- Calle.
- Número.
- Ciudad.
- Código postal.

Otro ejemplo:

Nombre completo:

- Primer nombre.
- Segundo nombre.
- Primer apellido.
- Segundo apellido.

**C. Atributo multivaluado**

Es un atributo que puede tener varios valores para una misma entidad.

Ejemplo:

Un cliente puede tener varios números telefónicos.

En un modelo ER tradicional se representa con un óvalo doble.

En una base de datos relacional normalmente se recomienda crear una tabla independiente para almacenar esos valores.

Ejemplo:

CLIENTE:

| id_cliente | nombre |
|---|---|
| 1 | Carlos |

TELEFONO_CLIENTE:

| id_telefono | id_cliente | telefono |
|---|---|---|
| 1 | 1 | 3001111111 |
| 2 | 1 | 3012222222 |

**D. Atributo derivado**

Es un atributo cuyo valor puede calcularse a partir de otro u otros atributos.

Ejemplo:

- Fecha_nacimiento.
- Edad.

La edad puede calcularse utilizando la fecha de nacimiento y la fecha actual.

Por eso, normalmente se almacena la fecha de nacimiento y se calcula la edad cuando se necesita.

**E. Atributo clave**

Es un atributo que permite identificar de manera única cada registro de una entidad.

Ejemplo:

CLIENTE:

- id_cliente.
- nombre.
- apellido.

El atributo id_cliente identifica de manera única a cada cliente.

En el diagrama ER tradicional se representa subrayado.

---

# 3. Claves en el modelo de datos

Las claves permiten identificar registros y establecer relaciones entre las tablas.

Son fundamentales para comprender cómo funciona una base de datos relacional.

## 3.1 Clave primaria (Primary Key - PK)

Es una columna o combinación de columnas que identifica de manera única cada registro de una tabla.

Características:

- No puede repetirse.
- No puede contener valores NULL.
- Cada tabla puede tener una sola restricción PRIMARY KEY.
- Puede estar compuesta por una o varias columnas.

Ejemplo:

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100),
    correo VARCHAR(150)
);
```

En este ejemplo, id_cliente identifica de manera única a cada cliente.

## 3.2 Clave foránea (Foreign Key - FK)

Es una columna o conjunto de columnas que establece una relación con una clave primaria o una clave única de otra tabla.

Su función principal es mantener la integridad referencial.

Ejemplo:

Tenemos dos tablas:

CLIENTE

| id_cliente (PK) | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

PEDIDO

| id_pedido (PK) | id_cliente (FK) | total |
|---|---|---|
| 100 | 1 | 150000 |
| 101 | 1 | 80000 |
| 102 | 2 | 200000 |

La columna id_cliente de PEDIDO es una clave foránea que referencia a CLIENTE.

Esto significa que cada pedido debe estar asociado a un cliente existente.

Ejemplo en SQL:

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100)
);

CREATE TABLE pedido (
    id_pedido INT PRIMARY KEY,
    id_cliente INT NOT NULL,
    total NUMERIC(12,2),

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
);
```

## 3.3 Clave candidata (Candidate Key)

Es cualquier atributo o combinación de atributos que puede identificar de manera única un registro.

Ejemplo:

Una tabla de empleados puede tener:

- id_empleado.
- numero_documento.
- correo_corporativo.

Si los tres son únicos, pueden ser claves candidatas.

Se selecciona una de ellas como clave primaria.

## 3.4 Clave compuesta (Composite Key)

Es una clave primaria formada por dos o más columnas.

Ejemplo:

Una tabla MATRICULA:

| id_estudiante | id_curso | fecha |
|---|---|---|
| 1 | 10 | 2026-01-10 |
| 1 | 11 | 2026-01-11 |
| 2 | 10 | 2026-01-12 |

Podemos utilizar una clave primaria compuesta:

```sql
PRIMARY KEY (id_estudiante, id_curso)
```

Así evitamos que un mismo estudiante tenga dos registros para el mismo curso en esta estructura.

---

# 4. Relaciones (Relationships)

Una relación representa la asociación que existe entre dos o más entidades.

Ejemplos:

- Un CLIENTE realiza PEDIDOS.
- Un EMPLEADO trabaja en un DEPARTAMENTO.
- Un ESTUDIANTE se matricula en un CURSO.
- Un PRODUCTO pertenece a una CATEGORIA.

Las relaciones permiten entender cómo se conecta la información dentro de un sistema.

## 4.1 Cardinalidad

La cardinalidad indica cuántas instancias de una entidad pueden relacionarse con instancias de otra entidad.

Existen tres tipos principales.

### A. Uno a uno (1:1)

Una instancia de una entidad se relaciona con una sola instancia de otra entidad y viceversa.

Ejemplo:

PERSONA — PASAPORTE

Una persona tiene un pasaporte y cada pasaporte pertenece a una sola persona.

```text
PERSONA  1 -------- 1  PASAPORTE
```

Otros ejemplos posibles:

- País y capital, bajo determinadas reglas del sistema.
- Empleado y casillero asignado exclusivamente.

### B. Uno a muchos (1:N)

Una instancia de una entidad puede relacionarse con muchas instancias de otra entidad.

Pero cada instancia de la segunda entidad se relaciona con una sola instancia de la primera.

Ejemplo:

CLIENTE — PEDIDO

Un cliente puede realizar muchos pedidos.

Cada pedido pertenece a un solo cliente.

```text
CLIENTE  1 -------- N  PEDIDO
```

Este tipo de relación es muy frecuente en las bases de datos.

### C. Muchos a muchos (N:M)

Una instancia de una entidad puede relacionarse con muchas instancias de otra entidad y viceversa.

Ejemplo:

ESTUDIANTE — CURSO

Un estudiante puede inscribirse en muchos cursos.

Un curso puede tener muchos estudiantes.

```text
ESTUDIANTE  N -------- M  CURSO
```

En una base de datos relacional, esta relación normalmente se transforma en una tabla intermedia.

Ejemplo:

ESTUDIANTE:

| id_estudiante | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

CURSO:

| id_curso | nombre |
|---|---|
| 10 | Bases de datos |
| 11 | Programación |

MATRICULA:

| id_estudiante | id_curso |
|---|---|
| 1 | 10 |
| 1 | 11 |
| 2 | 10 |

La tabla MATRICULA permite representar la relación muchos a muchos.

---

# 5. Participación y opcionalidad

La cardinalidad indica cuántas asociaciones pueden existir, pero también necesitamos conocer si una relación es obligatoria u opcional.

Esto se conoce como participación o restricción de participación.

Ejemplo:

Un cliente puede existir sin haber realizado pedidos.

Pero un pedido debe pertenecer obligatoriamente a un cliente.

Podemos interpretarlo así:

- CLIENTE: puede tener cero o muchos pedidos.
- PEDIDO: debe pertenecer a un cliente.

En notación de cardinalidad mínima y máxima:

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

Interpretación:

- Un cliente puede tener entre cero y muchos pedidos.
- Un pedido debe estar relacionado con exactamente un cliente.

### Cardinalidad mínima y máxima

| Notación | Significado |
|---|---|
| (0,1) | Cero o una relación |
| (1,1) | Exactamente una relación |
| (0,N) | Cero o muchas relaciones |
| (1,N) | Una o muchas relaciones |

Esta distinción es importante para diseñar correctamente las restricciones de las tablas.

---

# 6. Entidad asociativa (Associative Entity)

Una entidad asociativa se utiliza para resolver relaciones muchos a muchos.

También se conoce como entidad puente o tabla intermedia.

Ejemplo:

Tenemos:

ESTUDIANTE y CURSO.

Un estudiante puede inscribirse en varios cursos y un curso puede tener varios estudiantes.

La relación original es:

```text
ESTUDIANTE N -------- M CURSO
```

Para implementarla en una base de datos relacional, creamos una entidad intermedia:

```text
ESTUDIANTE 1 ---- N MATRICULA N ---- 1 CURSO
```

La entidad MATRICULA puede tener atributos propios:

- id_matricula.
- fecha_matricula.
- nota_final.
- estado.

Esto es importante porque la matrícula no solamente conecta dos entidades: también almacena información sobre la relación.

---

# 7. Notaciones utilizadas en los diagramas ER

Existen diferentes formas de representar un modelo entidad-relación.

Las dos más conocidas son:

## 7.1 Notación de Chen

Es una notación tradicional.

Utiliza:

- Rectángulos: entidades.
- Óvalos: atributos.
- Rombos: relaciones.
- Óvalos subrayados: atributos clave.
- Óvalos dobles: atributos multivaluados.
- Óvalos discontinuos: atributos derivados.
- Rectángulos dobles: entidades débiles.
- Rombos dobles: relaciones identificadoras.

Ejemplo conceptual:

```text
              (nombre)
                 |
                 |
          [CLIENTE]
                 |
                 |
              REALIZA
                 |
                 |
              [PEDIDO]
                 |
                 |
             (fecha)
```

## 7.2 Notación Crow's Foot (Pata de cuervo)

Es muy utilizada en herramientas de modelado de bases de datos.

Representa las relaciones mediante líneas y símbolos que indican cardinalidad y opcionalidad.

Ejemplo:

```text
CLIENTE ||------o< PEDIDO
```

Interpretación:

- Un cliente puede tener cero o muchos pedidos.
- Cada pedido pertenece a un solo cliente.

Símbolos habituales:

| Símbolo | Significado |
|---|---|
| `||` | Exactamente uno |
| `o|` | Cero o uno |
| `|<` | Uno o muchos |
| `o<` | Cero o muchos |

La pata de cuervo representa el lado de muchos.

---

# 8. Del modelo ER al modelo relacional

Este es uno de los puntos más importantes del tema.

El modelo ER permite diseñar conceptualmente la estructura de los datos.

El modelo relacional representa esos datos mediante tablas, columnas, claves y restricciones.

Por eso, necesitamos transformar el diseño ER en una estructura relacional.

### Reglas generales de transformación

**1. Entidad → Tabla**

Cada entidad fuerte generalmente se transforma en una tabla.

Ejemplo:

```text
Entidad: CLIENTE

Tabla: cliente
```

**2. Atributo → Columna**

Cada atributo se transforma normalmente en una columna.

Ejemplo:

```text
CLIENTE
- id_cliente
- nombre
- correo
```

**3. Identificador → Clave primaria**

El atributo identificador se transforma en PRIMARY KEY.

**4. Relación 1:N → Clave foránea**

La clave primaria del lado uno se coloca como clave foránea en la tabla del lado muchos.

Ejemplo:

```text
CLIENTE 1 -------- N PEDIDO
```

La tabla PEDIDO contiene id_cliente como FK.

**5. Relación 1:1 → Clave foránea con restricción UNIQUE**

Se puede colocar una FK en una de las tablas y agregar UNIQUE para evitar múltiples asociaciones.

La ubicación depende de las reglas de participación y del diseño.

**6. Relación N:M → Tabla intermedia**

Se crea una tabla asociativa que contiene las claves foráneas de ambas entidades.

**7. Atributo multivaluado → Tabla independiente**

Se crea otra tabla para almacenar los diferentes valores.

**8. Atributo compuesto → Columnas independientes**

Por ejemplo, una dirección puede dividirse en ciudad, calle y código postal, si el sistema necesita consultar esos componentes por separado.

---

# 9. Ejemplo práctico: Modelo ER de una tienda

Vamos a construir un modelo de una tienda que vende productos a sus clientes.

## 9.1 Identificación de entidades

Identificamos los principales elementos del sistema:

- CLIENTE.
- PEDIDO.
- PRODUCTO.
- CATEGORIA.
- DETALLE_PEDIDO.

## 9.2 Identificación de atributos

### CLIENTE

- id_cliente (PK).
- nombre.
- apellido.
- correo.
- telefono.

### PEDIDO

- id_pedido (PK).
- fecha_pedido.
- estado.
- id_cliente (FK).

### PRODUCTO

- id_producto (PK).
- nombre.
- precio.
- stock.
- id_categoria (FK).

### CATEGORIA

- id_categoria (PK).
- nombre.
- descripcion.

### DETALLE_PEDIDO

- id_pedido (PK, FK).
- id_producto (PK, FK).
- cantidad.
- precio_unitario.

## 9.3 Identificación de relaciones

| Relación | Cardinalidad | Explicación |
|---|---|---|
| CLIENTE - PEDIDO | 1:N | Un cliente puede realizar varios pedidos |
| PEDIDO - PRODUCTO | N:M | Un pedido puede incluir varios productos |
| CATEGORIA - PRODUCTO | 1:N | Una categoría puede tener varios productos |
| PEDIDO - DETALLE_PEDIDO | 1:N | Un pedido contiene uno o varios detalles |
| PRODUCTO - DETALLE_PEDIDO | 1:N | Un producto puede aparecer en muchos detalles |

## 9.4 Diagrama ER

```text
CLIENTE
--------
PK id_cliente
   nombre
   apellido
   correo
   telefono
     |
     | 1
     |
     | N
PEDIDO
--------
PK id_pedido
   fecha_pedido
   estado
FK id_cliente
     |
     | 1
     |
     | N
DETALLE_PEDIDO
--------------
PK, FK id_pedido
PK, FK id_producto
       cantidad
       precio_unitario
     |
     | N
     |
     | 1
PRODUCTO
--------
PK id_producto
   nombre
   precio
   stock
FK id_categoria
     |
     | N
     |
     | 1
CATEGORIA
---------
PK id_categoria
   nombre
   descripcion
```

La entidad DETALLE_PEDIDO resuelve la relación muchos a muchos entre PEDIDO y PRODUCTO.

## 9.5 Implementación en PostgreSQL

Ahora transformamos nuestro modelo en tablas utilizando SQL.

```sql
CREATE TABLE cliente (
    id_cliente INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    correo VARCHAR(150) UNIQUE,
    telefono VARCHAR(20)
);

CREATE TABLE categoria (
    id_categoria INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT
);

CREATE TABLE producto (
    id_producto INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    precio NUMERIC(12,2) NOT NULL,
    stock INT NOT NULL DEFAULT 0,
    id_categoria INT NOT NULL,

    CONSTRAINT fk_producto_categoria
        FOREIGN KEY (id_categoria)
        REFERENCES categoria(id_categoria),

    CONSTRAINT chk_producto_precio
        CHECK (precio >= 0),

    CONSTRAINT chk_producto_stock
        CHECK (stock >= 0)
);

CREATE TABLE pedido (
    id_pedido INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_pedido TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estado VARCHAR(30) NOT NULL,
    id_cliente INT NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
);

CREATE TABLE detalle_pedido (
    id_pedido INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario NUMERIC(12,2) NOT NULL,

    PRIMARY KEY (id_pedido, id_producto),

    CONSTRAINT fk_detalle_pedido
        FOREIGN KEY (id_pedido)
        REFERENCES pedido(id_pedido),

    CONSTRAINT fk_detalle_producto
        FOREIGN KEY (id_producto)
        REFERENCES producto(id_producto),

    CONSTRAINT chk_detalle_cantidad
        CHECK (cantidad > 0),

    CONSTRAINT chk_detalle_precio
        CHECK (precio_unitario >= 0)
);
```

Observa cómo el diseño ER se transforma en tablas reales.

También puedes identificar:

- PRIMARY KEY: identifica cada registro.
- FOREIGN KEY: establece relaciones.
- NOT NULL: obliga a proporcionar un valor.
- UNIQUE: evita duplicados.
- CHECK: valida determinadas condiciones.
- DEFAULT: establece un valor predeterminado.

---

# 10. Diferencia entre modelo conceptual, lógico y físico

Es importante comprender que el diseño de una base de datos puede desarrollarse en diferentes niveles.

## 10.1 Modelo conceptual

Representa la información desde una perspectiva general del negocio.

Se concentra en:

- Entidades.
- Relaciones.
- Reglas del negocio.
- Conceptos principales.

No necesita definir tipos de datos ni detalles específicos de un motor de base de datos.

Ejemplo:

```text
CLIENTE 1 -------- N PEDIDO
```

## 10.2 Modelo lógico

Define con mayor detalle cómo se organizará la información.

Incluye:

- Entidades o tablas.
- Atributos o columnas.
- Claves primarias.
- Claves foráneas.
- Relaciones.
- Normalización.

Todavía es independiente de detalles específicos de implementación del motor.

## 10.3 Modelo físico

Representa cómo se implementará realmente la base de datos en un sistema gestor específico.

Incluye:

- Nombre de tablas.
- Tipos de datos.
- Restricciones.
- Índices.
- Secuencias o mecanismos de generación de identificadores.
- Particionamiento.
- Consideraciones de almacenamiento.

Ejemplo:

```sql
CREATE TABLE cliente (
    id_cliente BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);
```

Aquí ya estamos definiendo detalles de implementación para PostgreSQL.

### Comparación

| Característica | Conceptual | Lógico | Físico |
|---|---|---|---|
| Entidades | Sí | Sí | Se implementan como tablas |
| Atributos | Generales | Detallados | Columnas |
| Relaciones | Sí | Sí | Claves y restricciones |
| Tipos de datos | No | Generalmente no específicos | Sí |
| Motor de BD | Independiente | Independiente | Específico |
| Índices | No | No necesariamente | Sí |

---

# 11. Errores comunes al diseñar un modelo ER

Un DBA debe aprender a identificar errores de diseño porque pueden ocasionar problemas de integridad, mantenimiento y rendimiento.

### 1. No definir claves primarias

Sin una identificación única, puede ser difícil distinguir los registros y relacionarlos correctamente.

### 2. No identificar correctamente las cardinalidades

Ejemplo:

Diseñar una relación 1:1 cuando realmente debería ser 1:N.

Esto puede limitar incorrectamente el almacenamiento de información.

### 3. No resolver relaciones muchos a muchos

En una base de datos relacional, normalmente necesitamos una tabla intermedia.

### 4. Duplicar información innecesariamente

Por ejemplo, guardar el nombre completo de un cliente repetidamente en cada pedido, cuando podemos relacionar los pedidos mediante id_cliente.

### 5. No definir correctamente la opcionalidad

Permitir NULL cuando el dato debería ser obligatorio o exigir un dato que realmente puede ser opcional.

### 6. No definir restricciones de integridad

Una estructura puede permitir valores inválidos si no se definen correctamente sus restricciones.

### 7. Diseñar sin comprender las reglas del negocio

Antes de crear una estructura es necesario comprender cómo funciona el sistema.

Por ejemplo:

¿Un cliente puede tener varios pedidos?

¿Un pedido puede existir sin cliente?

¿Un producto puede pertenecer a varias categorías?

Las respuestas determinan el diseño.

---

# 12. Relación entre el Modelo ER y la normalización

El modelo ER permite identificar entidades y relaciones. La normalización ayuda a organizar las tablas para reducir redundancias y evitar anomalías en los datos.

Son conceptos relacionados, pero no son lo mismo.

Las formas normales más importantes son:

**Primera Forma Normal (1FN)**

- Cada columna debe almacenar valores atómicos.
- No se deben almacenar listas de valores en una misma celda.
- Cada registro debe poder identificarse.

**Segunda Forma Normal (2FN)**

- Debe cumplir la 1FN.
- Cada atributo no clave debe depender de la clave primaria completa.
- Es especialmente importante cuando existen claves compuestas.

**Tercera Forma Normal (3FN)**

- Debe cumplir la 2FN.
- Los atributos no clave no deben depender transitivamente de la clave primaria.

Ejemplo de una estructura problemática:

| id_cliente | nombre_cliente | ciudad | codigo_postal |
|---|---|---|---|
| 1 | Carlos | Barranquilla | 080001 |
| 2 | María | Barranquilla | 080001 |

Dependiendo de las reglas del sistema, podemos separar la información de ciudad en otra tabla y relacionarla mediante una clave.

La normalización se estudiará con mayor profundidad en otro día del plan.

---

# 13. Herramientas para diseñar diagramas ER

Existen herramientas que permiten construir diagramas de bases de datos y visualizar sus relaciones.

Algunas opciones:

1. **DBeaver:** permite visualizar y generar diagramas ER a partir de bases de datos existentes.
2. **dbdiagram.io:** permite diseñar diagramas utilizando una sintaxis sencilla.
3. **Draw.io (diagrams.net):** permite crear diagramas manualmente.
4. **MySQL Workbench:** permite diseñar modelos de bases de datos y diagramas ER.
5. **ERDPlus:** herramienta educativa para practicar modelos ER.

Para practicar con PostgreSQL puedes utilizar DBeaver, especialmente porque permite comparar el diseño con las tablas que realmente existen en una base de datos.

---

# 14. ¿Qué debe saber un DBA sobre el Modelo ER?

Al terminar este tema debes poder:

- Explicar qué es un modelo entidad-relación.
- Identificar entidades en un escenario real.
- Diferenciar entidades fuertes y débiles.
- Identificar atributos y sus diferentes tipos.
- Reconocer claves primarias y foráneas.
- Diferenciar claves candidatas y compuestas.
- Identificar relaciones 1:1, 1:N y N:M.
- Comprender la participación y opcionalidad.
- Identificar entidades asociativas.
- Interpretar diagramas ER.
- Transformar un modelo ER en tablas relacionales.
- Reconocer la diferencia entre modelo conceptual, lógico y físico.
- Comprender cómo las decisiones de diseño afectan la integridad de los datos.

---

# 17. Recursos para profundizar

Para complementar el estudio puedes consultar:

- **PostgreSQL Documentation:** https://www.postgresql.org/docs/
- **IBM - Entity Relationship Modeling:** https://www.ibm.com/think/topics/entity-relationship-diagram
- **ERDPlus:** https://erdplus.com/
- **DBeaver Documentation:** https://dbeaver.com/docs/dbeaver/

Se recomienda practicar los diagramas y después implementar las estructuras utilizando SQL.

---

# 18. Resumen final

El Modelo Entidad-Relación es una herramienta fundamental para diseñar bases de datos.

Sus tres elementos principales son:

| Elemento | Función |
|---|---|
| Entidad | Representa un objeto o concepto que queremos almacenar |
| Atributo | Describe las características de una entidad |
| Relación | Representa cómo se conectan las entidades |

Las tres cardinalidades principales son:

- 1:1 — Uno a uno.
- 1:N — Uno a muchos.
- N:M — Muchos a muchos.

Las claves principales que debes conocer son:

- PK — Primary Key.
- FK — Foreign Key.
- Candidate Key — Clave candidata.
- Composite Key — Clave compuesta.

**Idea fundamental para recordar:**

El modelo ER permite comprender y diseñar cómo se organiza la información. Después, ese diseño se transforma en tablas, columnas, claves y restricciones dentro de un sistema gestor de bases de datos.

**Meta de aprendizaje:** Ser capaz de observar un sistema real, identificar qué información necesita almacenar, diseñar sus entidades y relaciones y convertir ese diseño en una estructura relacional correctamente definida.