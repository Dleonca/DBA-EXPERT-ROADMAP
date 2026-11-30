# Día 3: Relaciones y cardinalidad en bases de datos
---

# 1. Objetivos de aprendizaje
- Comprender qué es una relación entre entidades.
- Identificar los diferentes tipos de relaciones.
- Comprender las cardinalidades 1:1, 1:N y N:M.
- Diferenciar cardinalidad de participación y opcionalidad.
- Comprender la cardinalidad mínima y máxima.
- Identificar relaciones obligatorias y opcionales.
- Comprender las relaciones recursivas.
- Identificar relaciones binarias, ternarias y de mayor grado.
- Transformar relaciones ER en estructuras relacionales.
- Comprender dónde colocar las claves foráneas.
- Implementar relaciones utilizando PostgreSQL.
- Comprender cómo las relaciones afectan la integridad referencial.

---

# 2. ¿Qué es una relación?

Una relación (Relationship) representa una asociación entre dos o más entidades dentro de una base de datos.

Permite establecer cómo se conectan los elementos que almacenamos.

Por ejemplo, en un sistema de ventas tenemos las siguientes entidades:

- CLIENTE.
- PEDIDO.
- PRODUCTO.

Necesitamos representar situaciones como:

- Un cliente realiza pedidos.
- Un pedido contiene productos.
- Un producto pertenece a una categoría.

Estas asociaciones son relaciones.

### Ejemplo

```text
CLIENTE -------- REALIZA -------- PEDIDO
```

En este ejemplo:

- CLIENTE es una entidad.
- PEDIDO es otra entidad.
- REALIZA es la relación entre ambas.

La relación indica que un cliente puede realizar pedidos.

## 2.1 ¿Para qué sirven las relaciones?

Las relaciones permiten:

1. Conectar información almacenada en diferentes tablas.
2. Evitar duplicar información innecesariamente.
3. Representar las reglas del negocio.
4. Mantener la integridad referencial.
5. Consultar información relacionada.
6. Representar cómo funciona realmente un sistema.

## 2.2 Ejemplo de una relación en una base de datos

Tenemos dos tablas:

**CLIENTE**

| id_cliente | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

**PEDIDO**

| id_pedido | id_cliente | total |
|---|---|---|
| 100 | 1 | 150000 |
| 101 | 1 | 80000 |
| 102 | 2 | 200000 |

La columna `id_cliente` de PEDIDO permite relacionar ambas tablas.

La relación se establece mediante una clave foránea.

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

La relación existe porque PEDIDO contiene una clave foránea que referencia a CLIENTE.

---

# 3. ¿Qué es la cardinalidad?

La cardinalidad indica cuántas instancias de una entidad pueden relacionarse con instancias de otra entidad.

En términos sencillos, permite responder:

**¿Cuántos registros de una tabla pueden estar relacionados con los registros de otra tabla?**

Existen tres tipos principales de cardinalidad:

1. Uno a uno (1:1).
2. Uno a muchos (1:N).
3. Muchos a muchos (N:M).

Estos tres tipos son fundamentales para el diseño de bases de datos relacionales.

---

# 4. Relación uno a uno (1:1)

Una relación uno a uno ocurre cuando una instancia de una entidad puede relacionarse con una sola instancia de otra entidad y viceversa.

Es decir:

- Un registro de A se relaciona con un registro de B.
- Un registro de B se relaciona con un registro de A.

### Ejemplo: PERSONA y PASAPORTE

Una persona puede tener asignado un pasaporte dentro de las reglas de este sistema.

Cada pasaporte pertenece a una sola persona.

```text
PERSONA  1 -------- 1  PASAPORTE
```

### Representación mediante tablas

**PERSONA**

| id_persona | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

**PASAPORTE**

| id_pasaporte | numero_pasaporte | id_persona |
|---|---|---|
| 10 | AB123456 | 1 |
| 11 | CD789012 | 2 |

La columna `id_persona` permite relacionar PASAPORTE con PERSONA.

### Implementación en PostgreSQL

```sql
CREATE TABLE persona (
    id_persona INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE pasaporte (
    id_pasaporte INT PRIMARY KEY,
    numero_pasaporte VARCHAR(30) UNIQUE NOT NULL,
    id_persona INT UNIQUE NOT NULL,

    CONSTRAINT fk_pasaporte_persona
        FOREIGN KEY (id_persona)
        REFERENCES persona(id_persona)
);
```

Observa algo importante:

La columna `id_persona` tiene dos restricciones:

- FOREIGN KEY: garantiza que la persona exista.
- UNIQUE: impide que una persona tenga más de un registro de pasaporte en esta tabla.

Por lo tanto, la relación es 1:1.

### ¿Dónde se coloca la clave foránea?

En una relación 1:1, la clave foránea puede colocarse en cualquiera de las dos tablas, pero la decisión depende de:

- La obligatoriedad de la relación.
- La dependencia entre las entidades.
- La lógica del negocio.
- La necesidad de separar información.

Normalmente se coloca en la tabla que depende de la otra o cuya existencia está condicionada por la primera.

### ¿Cuándo se utiliza una relación 1:1?

Algunos ejemplos:

- EMPLEADO — CREDENCIAL.
- PERSONA — PERFIL.
- USUARIO — CONFIGURACION.
- VEHICULO — DOCUMENTACION.

No todos estos casos necesariamente requieren dos tablas. A veces conviene mantener la información en una sola tabla. La separación debe tener una justificación funcional o técnica.

---

# 5. Relación uno a muchos (1:N)

Una relación uno a muchos ocurre cuando una instancia de una entidad puede relacionarse con varias instancias de otra entidad.

Sin embargo, cada instancia de la segunda entidad se relaciona con una sola instancia de la primera.

### Ejemplo: CLIENTE y PEDIDO

Un cliente puede realizar varios pedidos.

Pero cada pedido pertenece a un solo cliente.

```text
CLIENTE  1 -------- N  PEDIDO
```

### Representación mediante tablas

**CLIENTE**

| id_cliente | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

**PEDIDO**

| id_pedido | id_cliente | total |
|---|---|---|
| 100 | 1 | 150000 |
| 101 | 1 | 80000 |
| 102 | 1 | 50000 |
| 103 | 2 | 200000 |

Observa que el cliente con identificador 1 aparece en varios pedidos.

Esto demuestra que un cliente puede tener muchos pedidos.

### Implementación en PostgreSQL

```sql
CREATE TABLE cliente (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE pedido (
    id_pedido INT PRIMARY KEY,
    fecha_pedido DATE NOT NULL,
    total NUMERIC(12,2),
    id_cliente INT NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
);
```

La clave foránea se encuentra en PEDIDO.

¿Por qué?

Porque varios pedidos pueden pertenecer al mismo cliente.

La clave primaria de CLIENTE se copia como clave foránea en PEDIDO.

### Regla fundamental

**En una relación 1:N, la clave foránea normalmente se coloca en el lado N.**

### Otros ejemplos

| Entidad 1 | Entidad N | Relación |
|---|---|---|
| Departamento | Empleado | Un departamento tiene varios empleados |
| Cliente | Pedido | Un cliente realiza varios pedidos |
| Categoría | Producto | Una categoría agrupa varios productos |
| País | Ciudad | Un país tiene varias ciudades |
| Autor | Libro | Un autor puede escribir varios libros, si cada libro tiene un solo autor |

---

# 6. Relación muchos a muchos (N:M)

Una relación muchos a muchos ocurre cuando varias instancias de una entidad pueden relacionarse con varias instancias de otra entidad.

### Ejemplo: ESTUDIANTE y CURSO

Un estudiante puede inscribirse en varios cursos.

Un curso puede tener varios estudiantes.

```text
ESTUDIANTE  N -------- M  CURSO
```

### ¿Por qué no podemos implementarla directamente?

En una base de datos relacional tradicional no representamos directamente una relación N:M mediante una única clave foránea.

Necesitamos crear una tabla intermedia.

Esta tabla permite dividir la relación N:M en dos relaciones 1:N.

### Solución: entidad asociativa

Creamos una entidad llamada MATRICULA.

```text
ESTUDIANTE  1 -------- N  MATRICULA
                              |
                              |
                              N
                              |
                              1
                            CURSO
```

Ahora tenemos:

- Un estudiante puede tener muchas matrículas.
- Un curso puede tener muchas matrículas.
- Cada matrícula pertenece a un estudiante.
- Cada matrícula pertenece a un curso.

### Representación mediante tablas

**ESTUDIANTE**

| id_estudiante | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

**CURSO**

| id_curso | nombre |
|---|---|
| 10 | Bases de datos |
| 11 | Programación |

**MATRICULA**

| id_estudiante | id_curso | fecha |
|---|---|---|
| 1 | 10 | 2026-01-10 |
| 1 | 11 | 2026-01-15 |
| 2 | 10 | 2026-01-12 |

La tabla MATRICULA conecta ambas entidades.

### Implementación en PostgreSQL

```sql
CREATE TABLE estudiante (
    id_estudiante INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE curso (
    id_curso INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE matricula (
    id_estudiante INT NOT NULL,
    id_curso INT NOT NULL,
    fecha_matricula DATE NOT NULL,

    PRIMARY KEY (id_estudiante, id_curso),

    CONSTRAINT fk_matricula_estudiante
        FOREIGN KEY (id_estudiante)
        REFERENCES estudiante(id_estudiante),

    CONSTRAINT fk_matricula_curso
        FOREIGN KEY (id_curso)
        REFERENCES curso(id_curso)
);
```

Observa que MATRICULA utiliza una clave primaria compuesta:

```sql
PRIMARY KEY (id_estudiante, id_curso)
```

Esto evita que un mismo estudiante tenga más de una matrícula para el mismo curso dentro de este diseño.

### ¿Cuándo se utiliza una relación N:M?

Algunos ejemplos:

- Estudiante — Curso.
- Empleado — Proyecto.
- Producto — Pedido.
- Autor — Libro.
- Médico — Paciente, si se modela el historial de atenciones mediante otra entidad.

**Importante:** La tabla intermedia puede tener atributos propios, como fecha, cantidad, estado o precio.

---

# 7. Comparación de las tres cardinalidades

| Cardinalidad | Significado | Implementación habitual |
|---|---|---|
| 1:1 | Un registro se relaciona con uno | FK + UNIQUE |
| 1:N | Un registro se relaciona con muchos | FK en el lado N |
| N:M | Muchos registros se relacionan con muchos | Tabla intermedia |

### Resumen visual

```text
UNO A UNO

A  1 -------- 1  B


UNO A MUCHOS

A  1 -------- N  B


MUCHOS A MUCHOS

A  N -------- M  B
```

---

# 8. Cardinalidad mínima y máxima

Hasta ahora hemos estudiado cuántos registros pueden relacionarse.

Pero existe otro concepto importante: la cardinalidad mínima y máxima.

Esta permite definir:

- Si una relación es obligatoria.
- Si una relación es opcional.
- Cuántas asociaciones como mínimo y máximo puede tener una instancia.

Por ejemplo:

Un cliente puede realizar cero o muchos pedidos.

Un pedido debe pertenecer obligatoriamente a un cliente.

Se representa así:

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

Interpretación:

**CLIENTE (0,N)**

- Mínimo: 0 pedidos.
- Máximo: muchos pedidos.

**PEDIDO (1,1)**

- Mínimo: 1 cliente.
- Máximo: 1 cliente.

### Valores habituales

| Notación | Significado |
|---|---|
| (0,1) | Cero o una relación |
| (1,1) | Exactamente una relación |
| (0,N) | Cero o muchas relaciones |
| (1,N) | Una o muchas relaciones |

### Ejemplo 1: Cliente y pedido

Un cliente puede existir sin realizar pedidos.

Por eso su participación es opcional.

Un pedido debe tener un cliente.

Por eso su participación es obligatoria.

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

### Ejemplo 2: Departamento y empleado

Supongamos que un departamento puede existir sin empleados, pero cada empleado debe pertenecer a un departamento.

```text
DEPARTAMENTO (0,N) -------- (1,1) EMPLEADO
```

### Ejemplo 3: Persona y pasaporte

Supongamos que una persona puede no tener pasaporte, pero un pasaporte debe pertenecer a una persona.

```text
PERSONA (0,1) -------- (1,1) PASAPORTE
```

Esta distinción es importante porque una relación puede ser 1:1 y, al mismo tiempo, tener participación opcional de uno de sus lados.

---

# 9. Diferencia entre cardinalidad y participación

Son conceptos relacionados, pero no significan exactamente lo mismo.

**Cardinalidad:** indica cuántas instancias pueden relacionarse.

**Participación:** indica si una instancia está obligada a participar en la relación.

Ejemplo:

Un cliente puede tener muchos pedidos.

La cardinalidad máxima es muchos.

Pero puede existir un cliente que todavía no tenga pedidos.

La participación mínima es cero.

Por eso:

```text
CLIENTE (0,N) -------- (1,1) PEDIDO
```

### Comparación

| Concepto | Pregunta que responde |
|---|---|
| Cardinalidad | ¿Cuántos registros pueden relacionarse? |
| Participación | ¿Es obligatorio que exista la relación? |
| Cardinalidad mínima | ¿Cuál es el mínimo de relaciones permitidas? |
| Cardinalidad máxima | ¿Cuál es el máximo de relaciones permitidas? |

---

# 10. Relaciones obligatorias y opcionales en SQL

La obligatoriedad de una relación puede implementarse mediante restricciones.

### Relación obligatoria

Si un pedido debe tener obligatoriamente un cliente:

```sql
id_cliente INT NOT NULL
```

La restricción NOT NULL obliga a que cada pedido tenga un identificador de cliente.

Además, la clave foránea garantiza que el cliente exista.

### Relación opcional

Si un empleado puede no tener un casillero asignado:

```sql
id_casillero INT NULL
```

La columna permite NULL.

Pero cuando se proporciona un valor, la clave foránea exige que el casillero exista.

### Ejemplo completo

```sql
CREATE TABLE empleado (
    id_empleado INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE casillero (
    id_casillero INT PRIMARY KEY,
    codigo VARCHAR(20) UNIQUE NOT NULL
);

CREATE TABLE asignacion_casillero (
    id_asignacion INT PRIMARY KEY,
    id_empleado INT NOT NULL UNIQUE,
    id_casillero INT NOT NULL UNIQUE,

    FOREIGN KEY (id_empleado)
        REFERENCES empleado(id_empleado),

    FOREIGN KEY (id_casillero)
        REFERENCES casillero(id_casillero)
);
```

En este ejemplo, la tabla asignacion_casillero permite modelar una relación 1:1 entre empleado y casillero.

Para empleados sin casillero, simplemente no se crea una asignación.

Esta es una forma de representar la opcionalidad sin permitir valores NULL en la tabla de asignaciones.

---

# 11. Relaciones recursivas o autorreferenciadas

Una relación recursiva ocurre cuando una entidad se relaciona consigo misma.

También se conoce como relación autorreferenciada.

### Ejemplo: EMPLEADO y JEFE

En una empresa, un empleado puede tener otro empleado como jefe.

Ambos pertenecen a la entidad EMPLEADO.

```text
EMPLEADO
    |
    | reporta a
    |
EMPLEADO
```

La relación normalmente es 1:N:

- Un jefe puede supervisar a muchos empleados.
- Cada empleado puede tener un jefe.

### Implementación en PostgreSQL

```sql
CREATE TABLE empleado (
    id_empleado INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    id_jefe INT,

    CONSTRAINT fk_empleado_jefe
        FOREIGN KEY (id_jefe)
        REFERENCES empleado(id_empleado)
);
```

Observa que id_jefe referencia a la misma tabla EMPLEADO.

Ejemplo de registros:

| id_empleado | nombre | id_jefe |
|---|---|---|
| 1 | Laura | NULL |
| 2 | Carlos | 1 |
| 3 | María | 1 |
| 4 | Pedro | 2 |

Interpretación:

- Laura es la jefa principal.
- Carlos y María reportan a Laura.
- Pedro reporta a Carlos.

### Otros ejemplos

- Categoría y subcategoría.
- Persona y familiar.
- Empleado y supervisor.
- Producto y producto relacionado.

---

# 12. Relaciones según el número de entidades participantes

Las relaciones también pueden clasificarse según la cantidad de entidades que participan.

## 12.1 Relación unaria

Involucra una sola entidad.

Ejemplo: EMPLEADO supervisa a EMPLEADO.

Es una relación recursiva.

## 12.2 Relación binaria

Involucra dos entidades.

Es la forma más común.

Ejemplo:

```text
CLIENTE -------- PEDIDO
```

## 12.3 Relación ternaria

Involucra tres entidades.

Ejemplo:

Una empresa registra qué proveedor suministra qué producto a qué proyecto.

Participan:

- PROVEEDOR.
- PRODUCTO.
- PROYECTO.

```text
        PROVEEDOR
            |
            |
         SUMINISTRA
          /     \
         /       \
    PRODUCTO   PROYECTO
```

En este caso, la relación representa una asociación conjunta entre las tres entidades.

No siempre se puede reemplazar correctamente una relación ternaria por tres relaciones binarias independientes, porque se podría perder información sobre la asociación conjunta.

En una implementación relacional suele crearse una tabla que contiene las claves foráneas de las tres entidades.

Ejemplo conceptual:

```sql
CREATE TABLE suministro (
    id_proveedor INT NOT NULL,
    id_producto INT NOT NULL,
    id_proyecto INT NOT NULL,
    cantidad INT NOT NULL,

    PRIMARY KEY (
        id_proveedor,
        id_producto,
        id_proyecto
    ),

    FOREIGN KEY (id_proveedor)
        REFERENCES proveedor(id_proveedor),

    FOREIGN KEY (id_producto)
        REFERENCES producto(id_producto),

    FOREIGN KEY (id_proyecto)
        REFERENCES proyecto(id_proyecto)
);
```

---

# 13. Transformación de relaciones ER al modelo relacional

Este es uno de los conocimientos más importantes para un DBA.

Debes aprender a interpretar un diagrama ER y convertirlo en tablas, claves primarias y claves foráneas.

### Regla 1: Relación 1:1

- Colocar una clave foránea en una de las tablas.
- Utilizar UNIQUE para garantizar que no se repita.
- Considerar NOT NULL si la participación es obligatoria.

### Regla 2: Relación 1:N

- Colocar la clave primaria de la entidad del lado uno como clave foránea en la tabla del lado muchos.

Ejemplo:

```text
DEPARTAMENTO 1 -------- N EMPLEADO
```

La tabla EMPLEADO contiene id_departamento.

### Regla 3: Relación N:M

- Crear una tabla intermedia.
- Incorporar las claves foráneas de ambas entidades.
- Definir una clave primaria compuesta o un identificador propio con restricciones UNIQUE adecuadas.

### Regla 4: Relación recursiva

- Crear una clave foránea que referencia a la misma tabla.

### Regla 5: Relación ternaria

- Crear una tabla asociativa que incluya las claves de las entidades participantes.

---

# 14. Integridad referencial

La integridad referencial es una regla que garantiza que las relaciones entre las tablas sean consistentes.

Se implementa principalmente mediante claves foráneas.

Ejemplo:

Tenemos:

CLIENTE:

| id_cliente | nombre |
|---|---|
| 1 | Carlos |
| 2 | María |

PEDIDO:

| id_pedido | id_cliente |
|---|---|
| 100 | 1 |
| 101 | 2 |

Si intentamos insertar un pedido con id_cliente = 99, PostgreSQL rechazará la operación porque no existe ese cliente.

```sql
INSERT INTO pedido (id_pedido, id_cliente)
VALUES (102, 99);
```

Resultado esperado:

```text
ERROR: insert or update on table "pedido"
violates foreign key constraint
```

Esto evita que existan pedidos asociados a clientes inexistentes.

## 14.1 Acciones referenciales

Cuando existe una clave foránea, debemos definir qué sucede si se actualiza o elimina un registro relacionado.

Las principales opciones son:

| Acción | Comportamiento |
|---|---|
| RESTRICT | Impide eliminar o modificar una referencia si existen dependencias |
| NO ACTION | Rechaza la operación si se viola la restricción al comprobarla |
| CASCADE | Propaga la eliminación o actualización |
| SET NULL | Coloca NULL en la clave foránea |
| SET DEFAULT | Asigna el valor predeterminado |

Ejemplo:

```sql
CREATE TABLE pedido (
    id_pedido INT PRIMARY KEY,
    id_cliente INT NOT NULL,

    FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

Interpretación:

- No se puede eliminar un cliente que tenga pedidos asociados.
- Si cambia el identificador del cliente, PostgreSQL actualiza las referencias.

**Importante para un DBA:** CASCADE debe utilizarse con cuidado porque una operación puede afectar múltiples registros relacionados.

---

# 15. Ejemplo práctico completo: sistema de una tienda

Vamos a integrar lo aprendido mediante un ejemplo.

## Escenario

Una tienda necesita administrar:

- Clientes.
- Pedidos.
- Productos.
- Categorías.

Reglas del negocio:

1. Un cliente puede realizar varios pedidos.
2. Cada pedido pertenece a un cliente.
3. Un pedido puede contener varios productos.
4. Un producto puede aparecer en varios pedidos.
5. Una categoría puede tener varios productos.
6. Cada producto pertenece a una categoría.

## 15.1 Identificar las relaciones

| Entidades | Cardinalidad | Explicación |
|---|---|---|
| CLIENTE - PEDIDO | 1:N | Un cliente realiza varios pedidos |
| PEDIDO - PRODUCTO | N:M | Un pedido contiene varios productos |
| CATEGORIA - PRODUCTO | 1:N | Una categoría contiene varios productos |

## 15.2 Diseñar el modelo

```text
CLIENTE
   |
   | 1
   |
   | N
PEDIDO
   |
   | 1
   |
   | N
DETALLE_PEDIDO
   |
   | N
   |
   | 1
PRODUCTO
   |
   | N
   |
   | 1
CATEGORIA
```

## 15.3 Crear las tablas

```sql
CREATE TABLE cliente (
    id_cliente INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE categoria (
    id_categoria INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE producto (
    id_producto INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio NUMERIC(12,2) NOT NULL,
    id_categoria INT NOT NULL,

    FOREIGN KEY (id_categoria)
        REFERENCES categoria(id_categoria),

    CHECK (precio >= 0)
);

CREATE TABLE pedido (
    id_pedido INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha DATE NOT NULL DEFAULT CURRENT_DATE,
    id_cliente INT NOT NULL,

    FOREIGN KEY (id_cliente)
        REFERENCES cliente(id_cliente)
);

CREATE TABLE detalle_pedido (
    id_pedido INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario NUMERIC(12,2) NOT NULL,

    PRIMARY KEY (id_pedido, id_producto),

    FOREIGN KEY (id_pedido)
        REFERENCES pedido(id_pedido),

    FOREIGN KEY (id_producto)
        REFERENCES producto(id_producto),

    CHECK (cantidad > 0),
    CHECK (precio_unitario >= 0)
);
```

## 15.4 Consultar información relacionada

Para consultar los pedidos de los clientes:

```sql
SELECT
    c.nombre AS cliente,
    p.id_pedido,
    p.fecha
FROM cliente c
INNER JOIN pedido p
    ON c.id_cliente = p.id_cliente;
```

Para consultar los productos incluidos en cada pedido:

```sql
SELECT
    p.id_pedido,
    pr.nombre AS producto,
    dp.cantidad,
    dp.precio_unitario
FROM pedido p
INNER JOIN detalle_pedido dp
    ON p.id_pedido = dp.id_pedido
INNER JOIN producto pr
    ON dp.id_producto = pr.id_producto;
```

Aquí puedes observar cómo las relaciones diseñadas en el modelo ER permiten consultar información de varias tablas mediante JOIN.

---

# 16. Errores comunes al diseñar relaciones

Un DBA debe aprender a identificar problemas de diseño antes de que afecten la integridad de la base de datos.

| Error | Consecuencia |
|---|---|
| Confundir 1:N con N:M | Estructura incorrecta |
| No crear una tabla intermedia para N:M | Dificultad para representar las asociaciones |
| Colocar una FK en el lado incorrecto | Restricciones que no representan el negocio |
| No definir NOT NULL cuando corresponde | Relaciones incompletas |
| No utilizar UNIQUE en una relación 1:1 | Se pueden permitir múltiples asociaciones |
| No definir claves foráneas | Referencias a registros inexistentes |
| Utilizar CASCADE sin analizar sus efectos | Eliminaciones o modificaciones no deseadas |
| No analizar la cardinalidad mínima | No se representan correctamente las reglas del negocio |
| Convertir una relación ternaria en binarias sin justificación | Pérdida de información |

---

# 17. Importancia de las relaciones y cardinalidades para un DBA

Comprender las relaciones no solamente sirve para diseñar una base de datos.

También es necesario para administrarla correctamente.

### 17.1 Integridad de los datos

Las relaciones permiten garantizar que los registros estén conectados correctamente.

### 17.2 Consultas SQL

Permiten comprender cómo realizar JOIN entre tablas.

### 17.3 Rendimiento

Las claves foráneas y las columnas utilizadas en las relaciones deben analizarse al diseñar índices y optimizar consultas.

En PostgreSQL, crear una clave foránea no crea automáticamente un índice en la columna que la contiene.

Por eso, un DBA debe evaluar si conviene crear índices adicionales, especialmente en columnas utilizadas frecuentemente en JOIN o en búsquedas.

### 17.4 Administración de cambios

Si una tabla está relacionada con muchas otras, modificar su estructura puede afectar diferentes componentes del sistema.

### 17.5 Eliminación y actualización de datos

El DBA debe comprender las dependencias entre tablas antes de ejecutar operaciones DELETE o UPDATE.

### 17.6 Análisis de bases de datos existentes

Al revisar una base de datos, el DBA debe poder identificar:

- Qué tablas están relacionadas.
- Qué claves foráneas existen.
- Qué relaciones son obligatorias.
- Qué tablas dependen de otras.
- Qué restricciones protegen los datos.

---

## Reglas fundamentales que debes recordar

1. En una relación 1:1 se utiliza normalmente una clave foránea con UNIQUE.
2. En una relación 1:N, la clave foránea normalmente se coloca en el lado N.
3. En una relación N:M se crea una tabla intermedia.
4. NOT NULL permite representar la obligatoriedad de una FK.
5. UNIQUE permite restringir asociaciones duplicadas.
6. FOREIGN KEY garantiza la integridad referencial.
7. Las relaciones recursivas utilizan claves foráneas que apuntan a la misma tabla.

---
**Meta final:** Ser capaz de interpretar y diseñar las relaciones de una base de datos, implementar correctamente sus claves foráneas y comprender cómo las cardinalidades determinan la estructura relacional.