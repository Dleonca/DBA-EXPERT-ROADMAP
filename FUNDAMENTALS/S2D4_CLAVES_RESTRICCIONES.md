# Claves y Restricciones

> **Módulo:** Cardinalidad y Relaciones
> **Tema:** Claves y restricciones (Keys & Constraints)

---

## 1. Introducción

Las **claves** (*keys*) identifican de forma única los registros de una tabla y materializan las relaciones entre tablas (desarrolladas con detalle en los temas **Modelo ER** y **Cardinalidad y relaciones**); las **restricciones** (*constraints*) son el mecanismo general y más amplio con el que un motor relacional **hace cumplir activamente, dato por dato y operación por operación, las reglas de integridad del modelo**. Toda clave primaria o foránea es, en realidad, un tipo particular de restricción; pero el concepto de restricción abarca mucho más: también incluye reglas de unicidad, de obligatoriedad, de validación de dominio y de valores por defecto.

La importancia de este tema para un DBA es directa: las restricciones son la **última línea de defensa de la calidad de los datos**. Una aplicación puede tener errores de validación, una integración puede fallar, un script de carga puede tener un error de lógica; en todos esos casos, si las restricciones del motor están correctamente definidas, los datos inválidos simplemente no llegan a almacenarse. Esta protección es independiente de qué aplicación, lenguaje o proceso intente escribir en la base de datos, lo cual la distingue de las validaciones implementadas únicamente en la capa de aplicación, que protegen solo mientras todo el tráfico pase, efectivamente, por esa aplicación.

---

## 2. Fundamentos y conceptos

### 2.1. Jerarquía de claves: de la superclave a la clave primaria

Antes de llegar a una clave primaria, conviene entender la jerarquía conceptual completa de la que surge:

| Concepto | Definición |
|---|---|
| **Superclave** | Cualquier conjunto de atributos que identifica de forma única cada fila, incluso si contiene atributos innecesarios para esa identificación. |
| **Clave candidata** | Una superclave **mínima**: no se puede quitar ningún atributo sin perder la capacidad de identificar de forma única cada fila. |
| **Clave primaria (PK)** | La clave candidata **elegida** como identificador oficial de la tabla. |
| **Clave alternativa** | Las claves candidatas que **no** fueron elegidas como primaria, pero cuya unicidad real en el negocio sigue debiendo protegerse (habitualmente mediante `UNIQUE`). |

Una tabla puede tener varias claves candidatas (por ejemplo, un identificador interno y un número de documento, si ambos son únicos); de todas ellas se selecciona una como clave primaria, y el resto quedan como alternativas. Este tema se desarrolló con mayor extensión, junto con las claves **foránea**, **compuesta**, **natural** y **sustituta**, en el tema **Modelo ER**; aquí se retoman únicamente como base para el concepto central de este documento: la **restricción**.

### 2.2. Qué es una restricción (constraint)

Una **restricción** es una regla declarativa, asociada a una columna o a una tabla, que el motor evalúa automáticamente en cada operación de escritura (`INSERT`, `UPDATE`, y en algunos casos `DELETE` sobre la tabla referenciada) para decidir si esa operación puede completarse. Si la condición no se cumple, el motor **rechaza la operación completa**, devolviendo un error, en lugar de almacenar un dato que viola la regla.

Esta característica —ser **declarativa** y evaluada **por el propio motor**— es lo que distingue una restricción de una validación hecha en código de aplicación: la restricción protege el dato sin importar qué proceso, aplicación o usuario intente modificarlo, incluyendo accesos directos a la base de datos que nunca pasan por la lógica de la aplicación.

### 2.3. Tipos de integridad que las restricciones garantizan

Las restricciones existen para proteger distintos niveles de integridad de los datos:

| Tipo de integridad | Qué garantiza | Mecanismo principal |
|---|---|---|
| **Integridad de entidad** | Que cada fila pueda identificarse de forma única y sin ambigüedad. | `PRIMARY KEY` |
| **Integridad referencial** | Que las relaciones entre tablas sean siempre válidas (ninguna clave foránea apunta a un registro inexistente). | `FOREIGN KEY` |
| **Integridad de dominio** | Que cada columna contenga únicamente valores dentro del conjunto permitido para su naturaleza. | Tipo de dato, `NOT NULL`, `CHECK`, `DEFAULT`, dominios |
| **Integridad definida por el negocio** | Reglas propias de la organización que no se derivan automáticamente del modelo de datos genérico. | `CHECK`, *triggers*, procedimientos, o lógica de aplicación, según su complejidad |

Esta clasificación es útil porque permite al DBA razonar sobre **qué mecanismo corresponde a qué tipo de regla**: una regla de identificación es un asunto de clave primaria; una regla de valores permitidos es un asunto de dominio; una regla compleja que depende de múltiples tablas o de lógica condicional puede exceder lo que una restricción declarativa puede expresar, y requerir un *trigger* o lógica adicional.

---

## 3. Arquitectura y componentes

### 3.1. Las restricciones principales del modelo relacional

| Restricción | Qué garantiza |
|---|---|
| **`PRIMARY KEY`** | Identificación única y obligatoria (no nula) de cada fila. |
| **`FOREIGN KEY`** | Que el valor de una columna exista como clave primaria/única en otra tabla (integridad referencial). |
| **`UNIQUE`** | Que los valores de una columna, o de una combinación de columnas, no se repitan. |
| **`NOT NULL`** | Que una columna no pueda quedar sin valor. |
| **`CHECK`** | Que los valores de una columna, o la combinación de varias columnas de la misma fila, cumplan una condición booleana definida. |
| **`DEFAULT`** | Que, si no se proporciona un valor explícito al insertar, se asigne automáticamente un valor predeterminado. |

`DEFAULT` merece una precisión conceptual: **no es, en sentido estricto, una restricción de integridad** como las demás (no rechaza una operación por sí misma), sino una característica de definición de columna que asigna un valor cuando la aplicación no proporciona uno explícitamente. No debe confundirse con `NOT NULL`: si se inserta explícitamente el valor `NULL`, el valor por defecto **no** se aplica, y la operación será rechazada si, además, la columna tiene `NOT NULL`.

### 3.2. Restricciones a nivel de columna frente a nivel de tabla

Las restricciones pueden declararse de dos formas, con el mismo efecto final pero distinta expresividad:

- **A nivel de columna**: se declaran inmediatamente después del tipo de dato de esa columna, y solo pueden involucrar a esa columna individual.
- **A nivel de tabla**: se declaran de forma separada (habitualmente al final de la definición de la tabla), y pueden involucrar **varias columnas simultáneamente**, como es el caso obligatorio de una clave primaria o única compuesta, o de una restricción `CHECK` que compara dos columnas entre sí.

Nombrar explícitamente cada restricción (mediante la cláusula `CONSTRAINT nombre_restriccion`) es una práctica recomendada en ambos motores: facilita identificar qué restricción provocó un error, y simplifica su modificación o eliminación posterior, en lugar de depender de un nombre generado automáticamente por el motor.

### 3.3. Estados de una restricción: una capacidad diferenciada en Oracle Database

Un aspecto arquitectónico donde PostgreSQL y Oracle Database difieren de forma notable es la posibilidad de **gestionar el estado de una restricción de forma independiente de su existencia**:

- **Oracle Database** permite que una restricción exista en el diccionario de datos pero no esté activa, mediante combinaciones de estado:
  - `ENABLE` / `DISABLE`: activa o desactiva la aplicación de la restricción sobre nuevas operaciones.
  - `VALIDATE` / `NOVALIDATE`: indica si los datos **ya existentes** en la tabla deben cumplir (o se garantiza que cumplen) la restricción, independientemente de si esta se aplica a partir de ahora sobre nuevas operaciones.
  
  Esto permite, por ejemplo, declarar una restricción `CHECK` como `ENABLE NOVALIDATE`: se aplicará a partir de ese momento sobre todo dato nuevo, sin necesidad de verificar de inmediato (ni rechazar la operación por) los datos históricos que ya existían, una técnica útil para introducir restricciones sobre tablas grandes en producción sin una validación masiva inmediata.
- **PostgreSQL no ofrece una gestión de estados de restricción equivalente a `ENABLE`/`DISABLE`/`NOVALIDATE`** sobre restricciones ya existentes de forma tan granular; el mecanismo más cercano es declarar una restricción `NOT VALID` al añadirla (disponible para `CHECK` y `FOREIGN KEY`), que permite crearla sin validar inmediatamente las filas existentes, y validarla después explícitamente mediante `ALTER TABLE ... VALIDATE CONSTRAINT`, pero sin la posibilidad posterior de "deshabilitarla" temporalmente sin eliminarla.

### 3.4. Restricciones diferibles (`DEFERRABLE`)

Ambos motores permiten declarar que la verificación de una restricción se posponga hasta el momento del `COMMIT` de la transacción, en lugar de evaluarse inmediatamente al ejecutar cada sentencia:

- Se declara mediante `DEFERRABLE`, combinado con `INITIALLY IMMEDIATE` (verificación inmediata por defecto, salvo que se indique lo contrario dentro de la transacción) o `INITIALLY DEFERRED` (verificación pospuesta por defecto).
- Es especialmente relevante para restricciones de clave foránea en escenarios donde dos filas deben insertarse referenciándose mutuamente entre sí (por ejemplo, dos tablas con claves foráneas cruzadas), lo cual sería imposible de resolver si cada inserción individual se verificara de inmediato.

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre internamente al ejecutar una operación de escritura sobre una tabla con restricciones

1. El motor recibe la sentencia (`INSERT`, `UPDATE` o `DELETE`).
2. Antes de confirmar el cambio, evalúa **cada restricción aplicable** a las columnas afectadas: tipo de dato, `NOT NULL`, `CHECK`, unicidad (mediante el índice asociado a la clave primaria o a la restricción `UNIQUE`), y clave foránea (verificando la existencia del valor referenciado, o las dependencias existentes si la operación afecta a la tabla "padre" de una relación).
3. Si **todas** las restricciones se cumplen, el cambio se aplica (sujeto, además, a las reglas generales de la transacción en curso).
4. Si **alguna** restricción falla, la operación completa se rechaza con un error específico que identifica la restricción violada (por su nombre, si fue declarada explícitamente), y ningún cambio parcial queda aplicado.

Esta secuencia explica por qué las restricciones tienen un costo de procesamiento en cada escritura: cada restricción adicional es una verificación adicional que el motor debe realizar antes de confirmar la operación. Este costo es, casi siempre, una inversión razonable frente al riesgo de almacenar datos inválidos, pero es un factor real que el DBA debe tener presente al diseñar tablas de muy alta frecuencia de escritura.

### 4.2. Añadir una restricción sobre una tabla que ya contiene datos

Cuando se añade una restricción a una tabla que ya tiene filas, el motor necesita decidir si **valida retroactivamente** los datos existentes contra la nueva regla:

- Por defecto, en ambos motores, añadir una restricción (`CHECK`, `FOREIGN KEY`, `NOT NULL`) sobre una tabla con datos existentes **verifica inmediatamente** que todas las filas ya almacenadas cumplan esa regla, y rechaza la operación completa si alguna fila la viola.
- Para evitar ese costo de validación inmediata sobre tablas muy grandes, ambos motores ofrecen un mecanismo para añadir la restricción sin esa verificación retroactiva: `NOT VALID` en PostgreSQL (seguido, cuando se desee completar la validación, de `VALIDATE CONSTRAINT`), y `ENABLE NOVALIDATE` en Oracle Database (sección 3.3). En ambos casos, la restricción protege de inmediato toda escritura **nueva**, mientras los datos **preexistentes** podrían seguir conteniendo valores que, estrictamente, la violan, hasta que se realice la validación completa.

### 4.3. NULL dentro de una restricción UNIQUE

Un comportamiento interno que con frecuencia sorprende: en ambos motores, una restricción `UNIQUE` **permite, por defecto, múltiples filas con valor `NULL`** en la columna restringida, porque dos valores `NULL` no se consideran "iguales" entre sí a efectos de esa comprobación (consistente con la lógica de tres valores descrita en el tema **Entidades y atributos**). PostgreSQL, desde su versión 15, permite modificar explícitamente este comportamiento mediante la cláusula `NULLS NOT DISTINCT`, que trata todos los valores `NULL` como iguales entre sí para esa restricción, rechazando así más de una fila con valor nulo. **Oracle Database no ofrece una cláusula equivalente**: sus restricciones `UNIQUE` siempre permiten múltiples valores `NULL`, sin posibilidad de configurar ese comportamiento de forma declarativa.

---

## 5. Conceptos técnicos importantes

### 5.1. `PRIMARY KEY` frente a `UNIQUE`: diferencias que van más allá de "ambas evitan duplicados"

| Aspecto | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| Cantidad permitida por tabla | Exactamente una (puede ser compuesta). | Varias por tabla. |
| Admite `NULL` | No, nunca. | Sí, y además puede admitir varios `NULL` (sección 4.3). |
| Rol | Identificador oficial de la fila; habitualmente referenciado por claves foráneas de otras tablas. | Garantiza unicidad de un atributo que no fue elegido como identificador principal (clave alternativa). |
| Índice asociado | Se crea automáticamente un índice único en ambos motores. | Se crea automáticamente un índice único en ambos motores. |

### 5.2. `CHECK` no sustituye a `NOT NULL`

Un error conceptual frecuente es asumir que una restricción `CHECK`, por sí sola, garantiza que una columna tenga siempre un valor. En realidad, en el estándar SQL (seguido por ambos motores), si la expresión de un `CHECK` evalúa a `NULL` (lo cual ocurre, por ejemplo, cuando la propia columna evaluada es `NULL`), la restricción se considera **satisfecha**, no violada. Por esta razón, si un atributo debe ser verdaderamente obligatorio, es necesario declarar **ambas** restricciones: `NOT NULL` para exigir un valor, y `CHECK` para validar que ese valor cumple la regla de dominio adicional.

### 5.3. `CHECK` entre columnas y restricciones de negocio más allá del dominio simple

Una restricción `CHECK` no está limitada a validar una sola columna contra un valor fijo: puede comparar **varias columnas de la misma fila** entre sí (por ejemplo, verificar que una fecha de fin sea posterior a una fecha de inicio). Cuando la regla de negocio requiere comparar datos de **otras filas** o de **otras tablas** (por ejemplo, "el total de una factura debe coincidir con la suma de sus líneas de detalle"), una restricción declarativa simple ya no es suficiente, y la regla debe implementarse mediante mecanismos procedimentales (*triggers*, funciones) o controlarse desde la lógica de la aplicación, según la complejidad y el costo de verificación aceptable.

### 5.4. El costo de las restricciones frente al costo de no tenerlas

Cada restricción adicional representa trabajo de verificación adicional en cada escritura (sección 4.1), pero ese costo debe compararse con el costo de **no** tener la restricción: datos inconsistentes que, con el tiempo, generan errores en reportes, decisiones de negocio basadas en información incorrecta, y esfuerzos de depuración de datos mucho más costosos que la verificación que se evitó. La decisión profesional correcta no es eliminar restricciones para ganar rendimiento sin análisis, sino diseñarlas de forma deliberada, evaluando su costo real frente al riesgo que mitigan.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos: muestran cómo los conceptos anteriores se expresan en cada motor. No son una secuencia de pasos para ejecutar.

### 6.1. Restricciones a nivel de columna y a nivel de tabla, nombradas explícitamente

```sql
CREATE TABLE detalle_pedido (
    pedido_id   INTEGER NOT NULL,
    producto_id INTEGER NOT NULL,
    cantidad    INTEGER NOT NULL,

    CONSTRAINT pk_detalle_pedido
        PRIMARY KEY (pedido_id, producto_id),

    CONSTRAINT chk_detalle_cantidad
        CHECK (cantidad > 0)
);
```

La clave primaria compuesta se declara a nivel de tabla porque involucra dos columnas; la restricción `CHECK` recibe un nombre explícito (`chk_detalle_cantidad`), lo que permite identificarla de inmediato en un mensaje de error, sin depender del nombre que el motor habría generado automáticamente.

### 6.2. `UNIQUE` y el comportamiento de `NULL` (diferencia entre motores)

```sql
-- PostgreSQL 15+: exige unicidad incluyendo NULL (un solo NULL permitido)
CREATE TABLE usuarios (
    id     INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    correo VARCHAR(150) UNIQUE NULLS NOT DISTINCT
);
```

```sql
-- Oracle Database: no existe una cláusula equivalente a NULLS NOT DISTINCT;
-- la restricción UNIQUE admite múltiples filas con correo = NULL por defecto
CREATE TABLE usuarios (
    id     NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    correo VARCHAR2(150) UNIQUE
);
```

Si el negocio necesitara, en Oracle, impedir más de una fila con `correo` nulo, tendría que resolverse mediante un mecanismo adicional (por ejemplo, un índice basado en función que trate el valor nulo como un valor fijo), ya que el motor no ofrece la cláusula declarativa que sí existe en PostgreSQL desde su versión 15.

### 6.3. Añadir una restricción sin validar de inmediato los datos existentes

```sql
-- PostgreSQL
ALTER TABLE pedido
    ADD CONSTRAINT chk_pedido_total CHECK (total >= 0) NOT VALID;

-- Validar más adelante, cuando sea oportuno:
ALTER TABLE pedido
    VALIDATE CONSTRAINT chk_pedido_total;
```

```sql
-- Oracle Database
ALTER TABLE pedido
    ADD CONSTRAINT chk_pedido_total CHECK (total >= 0) ENABLE NOVALIDATE;

-- Validar más adelante, cuando sea oportuno:
ALTER TABLE pedido
    MODIFY CONSTRAINT chk_pedido_total VALIDATE;
```

Ambos fragmentos ilustran la técnica descrita en la sección 4.2: aplicar la restricción de inmediato sobre toda escritura nueva, sin forzar una verificación masiva e inmediata de las filas ya existentes en una tabla potencialmente muy grande.

### 6.4. Deshabilitar temporalmente una restricción (capacidad propia de Oracle)

```sql
-- Oracle Database
ALTER TABLE pedido DISABLE CONSTRAINT chk_pedido_total;

-- (operaciones que, temporalmente, no serán verificadas contra esa restricción)

ALTER TABLE pedido ENABLE CONSTRAINT chk_pedido_total;
```

Esta capacidad de **deshabilitar y volver a habilitar** una restricción ya existente, sin eliminarla ni recrearla, es propia de Oracle Database (sección 3.3) y no tiene un equivalente directo en PostgreSQL, donde deshabilitar temporalmente una verificación de este tipo normalmente implica eliminar la restricción y volver a crearla.

### 6.5. `DEFAULT` y su interacción con `NOT NULL`

```sql
CREATE TABLE pedido (
    id_pedido      INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_creacion TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estado         VARCHAR(30) NOT NULL DEFAULT 'PENDIENTE'
);
```

Si una inserción no proporciona valor para `fecha_creacion` o `estado`, el motor asigna automáticamente los valores predeterminados; pero si la sentencia de inserción asignara explícitamente `NULL` a cualquiera de las dos columnas, la operación sería rechazada por la restricción `NOT NULL`, ilustrando que `DEFAULT` solo actúa ante la **ausencia** de un valor explícito, no ante un valor nulo explícito (sección 3.1).

---

## 7. Enfoque profesional DBA

- **Distinguir con precisión qué tipo de integridad protege cada restricción**: antes de proponer o auditar un diseño, el DBA debe identificar si una regla del negocio corresponde a integridad de entidad, referencial, de dominio, o a una regla de negocio que excede lo que una restricción declarativa simple puede expresar.
- **Evaluar el costo de validación al introducir restricciones sobre tablas grandes en producción**: usar `NOT VALID`/`VALIDATE CONSTRAINT` en PostgreSQL, o `ENABLE NOVALIDATE`/`MODIFY CONSTRAINT ... VALIDATE` en Oracle Database, para aplicar una nueva regla a los datos futuros sin bloquear la tabla con una verificación masiva e inmediata sobre un volumen de datos ya existente, y planificar aparte la validación completa de los datos históricos.
- **Aprovechar los estados de restricción de Oracle Database cuando administre ese motor**: la capacidad de `DISABLE`/`ENABLE` sin eliminar la restricción es útil, por ejemplo, durante cargas masivas de datos donde se desea omitir temporalmente la verificación por razones de rendimiento, siempre evaluando el riesgo de permitir datos inválidos durante esa ventana.
- **No asumir equivalencia automática de comportamiento entre motores al migrar restricciones**: el comportamiento de `UNIQUE` frente a `NULL` (sección 4.3), la disponibilidad de `NULLS NOT DISTINCT`, y la posibilidad de deshabilitar restricciones sin eliminarlas son ejemplos concretos de diferencias que deben revisarse explícitamente, no asumirse como iguales.
- **Nombrar siempre las restricciones de forma explícita y consistente**: una convención de nombres clara (por ejemplo, prefijos como `pk_`, `fk_`, `uq_`, `chk_`) acelera el diagnóstico de errores de integridad y facilita el mantenimiento del esquema a lo largo del tiempo.
- **Verificar los datos existentes antes de endurecer una restricción**: antes de agregar `NOT NULL`, un `CHECK` más estricto, o una nueva clave foránea sobre una tabla que ya tiene datos, el DBA debe identificar y resolver (corregir o depurar) cualquier dato que incumpla la nueva regla, para evitar que la operación sea rechazada o que se introduzcan excepciones poco controladas mediante `NOVALIDATE`/`NOT VALID` sin un plan posterior de limpieza.
- **Entender que las restricciones protegen la integridad lógica, no sustituyen la estrategia de backup y recuperación**: una restricción impide almacenar un dato inválido, pero no protege contra la pérdida de datos válidos por un fallo físico, una eliminación accidental o un desastre; ambas disciplinas son complementarias, no intercambiables.

---

## 8. Consideraciones técnicas

- **Cada restricción adicional tiene un costo real de verificación**: el objetivo del diseño no es maximizar el número de restricciones sin criterio, sino proteger las reglas de integridad realmente relevantes para el negocio, con un costo de verificación proporcional al riesgo que mitigan (sección 5.4).
- **Una clave primaria garantiza identificación, no corrección semántica del dato**: una fila puede tener un identificador perfectamente válido y, al mismo tiempo, contener un valor absurdo en otra columna (un salario con un error de varios órdenes de magnitud, por ejemplo) si no existe una restricción de dominio (`CHECK`) adecuada para esa columna.
- **`NOVALIDATE`/`NOT VALID` deja una ventana de datos potencialmente inconsistentes**: usar estos mecanismos sin un plan explícito para completar la validación posterior puede dejar, de forma indefinida, filas antiguas que no cumplen una regla que, en apariencia, ya está "activa" en el esquema.
- **La ausencia de equivalente a `ENABLE`/`DISABLE` en PostgreSQL implica un enfoque distinto para cargas masivas**: en escenarios donde en Oracle se desactivaría temporalmente una restricción para una carga masiva, en PostgreSQL la alternativa habitual pasa por eliminar y volver a crear la restricción, o por validar los datos antes de la carga mediante otros medios, lo cual cambia el procedimiento operativo recomendado según el motor administrado.
- **Los índices asociados a restricciones de unicidad son automáticos, pero los de clave foránea no**: como se detalló en el tema **Cardinalidad y relaciones**, ni PostgreSQL ni Oracle Database crean automáticamente un índice sobre una columna de clave foránea, lo cual debe gestionarse de forma deliberada por el DBA, especialmente relevante en Oracle por su implicación en el comportamiento de bloqueos.
- **Las restricciones `CHECK` complejas pueden tener un costo de evaluación no trivial**: una expresión `CHECK` que invoca funciones costosas (en lugar de comparaciones simples) se evalúa en cada escritura afectada, por lo que su complejidad debe ser proporcional a la frecuencia de esas escrituras.

---

## 9. Resumen conceptual

- Una **clave** identifica registros o establece relaciones; una **restricción** es el mecanismo general con el que el motor hace cumplir, en cada operación de escritura, las reglas de integridad del modelo: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` y `DEFAULT` son sus expresiones concretas.
- Las restricciones protegen cuatro niveles de integridad: **de entidad** (clave primaria), **referencial** (clave foránea), **de dominio** (tipo de dato, `NOT NULL`, `CHECK`, `DEFAULT`) y **de negocio** (reglas propias de la organización, que pueden exceder lo declarativo).
- `CHECK` no sustituye a `NOT NULL` (un valor `NULL` satisface un `CHECK` por defecto), y `DEFAULT` solo actúa ante la ausencia de un valor, no ante un `NULL` explícito.
- Ambos motores permiten añadir restricciones sin validar inmediatamente los datos existentes (`NOT VALID`/`VALIDATE CONSTRAINT` en PostgreSQL; `ENABLE NOVALIDATE`/`MODIFY CONSTRAINT ... VALIDATE` en Oracle), pero **solo Oracle Database** permite además **deshabilitar y volver a habilitar** una restricción existente sin eliminarla, mediante sus estados `ENABLE`/`DISABLE`.
- El comportamiento de `UNIQUE` frente a valores `NULL` (que por defecto admite varios `NULL` en ambos motores) puede modificarse explícitamente en PostgreSQL 15 o superior mediante `NULLS NOT DISTINCT`, capacidad sin equivalente directo en Oracle Database.
- Diseñar restricciones correctamente es una inversión que protege la calidad de los datos independientemente de qué aplicación o proceso escriba en la base de datos, y complementa —sin sustituir— una estrategia sólida de backup y recuperación.

---

## Referencias y documentación oficial

- PostgreSQL — [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- PostgreSQL — [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- PostgreSQL — [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- Oracle Database — [SQL Language Reference — Constraints](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- Oracle Database — [Database Concepts — Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- Oracle Database — [ALTER TABLE — Managing Constraints](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLE.html)
