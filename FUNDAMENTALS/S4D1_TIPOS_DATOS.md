# Tipos de datos

> **Alcance de este documento:** se estudian los tipos de datos desde la perspectiva del DBA: qué representa cada familia de tipos, cómo la almacena físicamente el motor y qué consecuencias tiene elegir uno u otro en integridad, espacio, rendimiento y mantenimiento. Se usan **PostgreSQL** (versión de referencia: 17, con notas sobre la 18) y **Oracle Database** (versiones de referencia: 19c y 23ai/26ai) como motores de estudio, separando siempre qué es concepto general de los RDBMS y qué es implementación de cada motor. La integridad y las restricciones se desarrollan en los días siguientes ([S4D2](S4D2_INTEGRIDAD.md), [S4D4](S4D4_RESTRICCIONES.md)); aquí solo se mencionan cuando el tipo de dato influye en ellas. La arquitectura de almacenamiento (páginas, bloques, tablespaces) se vio en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D2](S3D2_ORACLE_ARQUITECTURA.md).

---

## 1. Introducción

Un **tipo de dato** es la definición formal del conjunto de valores que puede contener una columna, una variable o una expresión, junto con las **operaciones** válidas sobre esos valores y su **representación física** en disco y en memoria. Cuando se declara `saldo NUMERIC(12,2)` no solo se dice "aquí va un número": se establece un dominio (números con hasta 12 dígitos, 2 de ellos decimales), qué operaciones aplican (suma, comparación, redondeo), cómo se ordena, cómo se compara con otros tipos y cuántos bytes ocupa.

En el modelo relacional, el tipo de dato es la implementación física del concepto de **dominio** de un atributo, estudiado en [S2D2](S2D2_ENTIDADES_ATRIBUTOS.md). Es la **primera línea de integridad** de una base de datos: antes de que actúe cualquier restricción `CHECK`, clave foránea o trigger, el motor ya rechaza un valor que no pertenece al tipo declarado.

Para un DBA, los tipos de datos importan por razones que van mucho más allá de "que el dato quepa":

- **Integridad:** un tipo mal elegido (por ejemplo, guardar fechas como texto) permite valores inválidos que ninguna aplicación detectará a tiempo.
- **Almacenamiento:** el tamaño de cada valor se multiplica por millones de filas, por cada índice que lo contiene, por cada copia de backup y por cada réplica.
- **Rendimiento:** el tipo determina el costo de comparar, ordenar e indexar, y si el optimizador puede o no usar un índice.
- **Exactitud:** tipos aproximados (coma flotante) usados para dinero producen errores de redondeo con consecuencias contables y legales.
- **Portabilidad y migración:** los tipos son una de las fuentes principales de incompatibilidad entre motores, y uno de los puntos más laboriosos de cualquier migración Oracle ↔ PostgreSQL.
- **Costo del cambio:** cambiar el tipo de una columna en una tabla grande de producción puede implicar reescribirla completa, con bloqueos y ventanas de mantenimiento.

---

## 2. Fundamentos y conceptos

### 2.1. Qué define un tipo de dato

Todo tipo de dato, en cualquier RDBMS, queda caracterizado por cuatro elementos:

| Elemento | Qué define | Ejemplo |
| --- | --- | --- |
| **Dominio** | El conjunto de valores válidos | `SMALLINT` en PostgreSQL: enteros entre −32 768 y 32 767 |
| **Operaciones** | Qué operadores y funciones aceptan el tipo | Se puede restar dos fechas; no se puede multiplicar dos fechas |
| **Representación física** | Cómo se codifica en bytes, en disco y en memoria | Un `DATE` de Oracle ocupa siempre 7 bytes |
| **Semántica de comparación y orden** | Cómo se decide si dos valores son iguales o cuál es mayor | En texto, depende de la **collation** (reglas de ordenación lingüística) |

### 2.2. Modificadores de tipo: longitud, precisión y escala

Muchos tipos aceptan **modificadores** que restringen el dominio:

- **Longitud** (`n` en `VARCHAR(n)`): número máximo de caracteres (o bytes, según el motor y la configuración).
- **Precisión** (`p` en `NUMERIC(p,s)`): número total de dígitos significativos.
- **Escala** (`s` en `NUMERIC(p,s)`): número de dígitos a la derecha del punto decimal.
- **Precisión fraccional de segundos** (`TIMESTAMP(6)`): cantidad de decimales en los segundos.

Ejemplo: `NUMERIC(7,2)` admite valores entre −99 999,99 y 99 999,99 (7 dígitos en total, 2 decimales). Un valor con más decimales se **redondea** a la escala; un valor con más dígitos enteros produce un **error de desbordamiento**.

### 2.3. Tipos de longitud fija y de longitud variable

Es una distinción física fundamental:

- **Longitud fija:** todos los valores ocupan los mismos bytes, sin importar su contenido (`INTEGER` en PostgreSQL siempre ocupa 4 bytes; `CHAR(10)` siempre guarda 10 caracteres, completando con espacios).
- **Longitud variable:** cada valor ocupa lo que necesita, más una pequeña cabecera que indica su longitud (`VARCHAR`, `TEXT`, `NUMBER` de Oracle, `NUMERIC` de PostgreSQL).

Los tipos fijos permiten al motor calcular directamente la posición de una columna dentro de la fila; los variables ahorran espacio pero obligan a leer las cabeceras de longitud para localizar las columnas siguientes.

### 2.4. Tipos exactos y tipos aproximados

- **Exactos:** representan el valor sin pérdida (`INTEGER`, `NUMERIC`/`NUMBER`). Una suma de `0.1 + 0.2` da exactamente `0.3`.
- **Aproximados:** usan el estándar **IEEE 754** de coma flotante binaria (`REAL`, `DOUBLE PRECISION`, `BINARY_FLOAT`, `BINARY_DOUBLE`). Muchos decimales simples (como 0,1) no tienen representación binaria exacta, por lo que `0.1 + 0.2` produce `0.30000000000000004`.

Los tipos aproximados son más rápidos para cálculo científico y ocupan un tamaño fijo, pero **nunca deben usarse para importes monetarios** ni para valores que se comparan por igualdad.

### 2.5. Tipos estándar SQL frente a tipos propietarios

El estándar **ISO/IEC 9075 (SQL)** define un conjunto de tipos (`INTEGER`, `NUMERIC`, `VARCHAR`, `DATE`, `TIMESTAMP`, `BOOLEAN`, etc.). Cada motor implementa un subconjunto del estándar, a veces con nombres o semánticas distintas, y añade tipos propios:

- **PostgreSQL** sigue el estándar de forma cercana y añade una gran cantidad de tipos propios (`JSONB`, arreglos, rangos, `UUID`, `INET`, tipos geométricos) y permite **crear tipos nuevos**.
- **Oracle Database** tiene un sistema de tipos históricamente propio (`NUMBER`, `VARCHAR2`, `DATE` con hora) y acepta nombres ANSI (`INTEGER`, `DECIMAL`, `FLOAT`) que **traduce internamente** a sus tipos nativos.

Esta diferencia explica por qué en Oracle se declara `INTEGER` y al consultar el diccionario de datos aparece `NUMBER(38)`.

### 2.6. NULL no es un valor del dominio

**NULL** representa la ausencia de valor (desconocido o no aplicable), no un valor especial dentro del tipo. Se aplica a todos los tipos y se almacena de forma distinta a los valores (ver sección 4). Una diferencia crítica entre motores, desarrollada en la sección 5.4, es que **Oracle trata la cadena vacía `''` como NULL**, mientras que PostgreSQL las distingue.

---

## 3. Arquitectura y componentes: familias de tipos de datos

Esta sección recorre las familias de tipos, primero en su concepto general y luego en la implementación de cada motor.

### 3.1. Tipos numéricos

#### PostgreSQL

| Tipo | Almacenamiento | Rango / precisión | Uso típico |
| --- | --- | --- | --- |
| `SMALLINT` (`int2`) | 2 bytes | −32 768 a 32 767 | Códigos, contadores pequeños |
| `INTEGER` (`int4`) | 4 bytes | ≈ ±2,1 mil millones | Identificadores, cantidades |
| `BIGINT` (`int8`) | 8 bytes | ≈ ±9,2 × 10¹⁸ | Identificadores de tablas grandes, contadores de eventos |
| `NUMERIC(p,s)` / `DECIMAL(p,s)` | Variable | Hasta 131 072 dígitos antes del punto y 16 383 después | Dinero, cantidades exactas |
| `REAL` (`float4`) | 4 bytes | ≈ 6 dígitos decimales de precisión | Mediciones científicas |
| `DOUBLE PRECISION` (`float8`) | 8 bytes | ≈ 15 dígitos decimales de precisión | Cálculo estadístico, telemetría |

- `NUMERIC` sin precisión ni escala acepta cualquier valor dentro de sus límites, sin redondeo. Desde PostgreSQL 14 también admite `Infinity` y `-Infinity`; ya admitía `NaN`.
- `SERIAL` y `BIGSERIAL` **no son tipos reales**: son una abreviatura que crea un `INTEGER`/`BIGINT` con una secuencia asociada. La forma recomendada actual es la **columna identidad** del estándar SQL (`GENERATED ... AS IDENTITY`).
- `MONEY` existe, pero su formato depende del parámetro `lc_monetary` de la sesión, lo que lo hace frágil. La práctica habitual es usar `NUMERIC`.

#### Oracle Database

| Tipo | Almacenamiento | Rango / precisión | Uso típico |
| --- | --- | --- | --- |
| `NUMBER(p,s)` | Variable, 1 a 22 bytes | Precisión 1–38 dígitos; escala −84 a 127 | Prácticamente todos los números de negocio |
| `NUMBER` (sin p ni s) | Variable | Máxima precisión, sin restricción de escala | Valores cuyo rango se desconoce |
| `FLOAT(b)` | Variable | Subtipo de `NUMBER` con precisión binaria `b` (1–126) | Compatibilidad ANSI |
| `BINARY_FLOAT` | 4 bytes (+1 de longitud) | IEEE 754 simple precisión | Cálculo científico |
| `BINARY_DOUBLE` | 8 bytes (+1 de longitud) | IEEE 754 doble precisión | Cálculo científico intensivo |

- Oracle **no tiene tipos enteros nativos de tamaño fijo** en SQL. `INTEGER`, `INT` y `SMALLINT` se convierten en `NUMBER(38)` (entero de hasta 38 dígitos). Un "entero" en Oracle es un `NUMBER` con escala 0.
- La **escala negativa** redondea a la izquierda del punto: `NUMBER(5,-2)` guarda 123 456 como 123 500.
- Una precisión menor a la escala es válida: `NUMBER(3,5)` admite solo valores como `0.00123` (hasta 3 dígitos significativos, todos tras dos ceros decimales).

### 3.2. Tipos de cadena de caracteres

#### Concepto general

- **Fija** (`CHAR(n)`): se completa con espacios hasta `n`. Útil solo para códigos de longitud realmente fija.
- **Variable** (`VARCHAR(n)`): guarda solo los caracteres usados, con límite `n`.
- **Texto largo**: valores de gran tamaño, sin límite práctico de longitud declarada.
- El tamaño real en bytes depende del **juego de caracteres** (*character set*): en UTF-8, una letra ASCII ocupa 1 byte, una `ñ` ocupa 2 y muchos caracteres asiáticos ocupan 3.

#### PostgreSQL

| Tipo | Comportamiento | Límite |
| --- | --- | --- |
| `CHARACTER(n)` / `CHAR(n)` | Rellena con espacios; los espacios finales se ignoran en la comparación | `n` en caracteres; ≈ 1 GB por valor |
| `CHARACTER VARYING(n)` / `VARCHAR(n)` | Variable, con límite de caracteres | `n` máximo 10 485 760; ≈ 1 GB por valor |
| `VARCHAR` sin `n` | Variable, sin límite declarado | ≈ 1 GB por valor |
| `TEXT` | Variable, sin límite declarado (tipo no estándar pero nativo) | ≈ 1 GB por valor |

- `n` se mide **siempre en caracteres**, no en bytes.
- En PostgreSQL, `TEXT`, `VARCHAR` y `VARCHAR(n)` tienen **la misma representación interna y el mismo rendimiento**; la documentación oficial indica que `CHAR(n)` suele ser *más lento* por el relleno de espacios. La diferencia entre `TEXT` y `VARCHAR(n)` es solo la validación del límite.
- El juego de caracteres se define **por base de datos** (`ENCODING`, habitualmente `UTF8`) y no puede cambiarse después de crearla.

#### Oracle Database

| Tipo | Comportamiento | Límite |
| --- | --- | --- |
| `CHAR(n [BYTE\|CHAR])` | Fijo, rellena con espacios | 2 000 bytes |
| `VARCHAR2(n [BYTE\|CHAR])` | Variable | 4 000 bytes (estándar) o 32 767 bytes con `MAX_STRING_SIZE = EXTENDED` |
| `NCHAR(n)` / `NVARCHAR2(n)` | Igual que `CHAR`/`VARCHAR2`, pero en el **juego de caracteres nacional** | 2 000 / 4 000 (o 32 767) bytes |
| `CLOB` / `NCLOB` | Objeto grande de caracteres (ver 3.5) | Hasta (4 GB − 1) × tamaño de bloque |
| `LONG` | Texto largo heredado, **obsoleto** | 2 GB; múltiples limitaciones |

- **Semántica de longitud:** `VARCHAR2(20 BYTE)` admite 20 bytes; `VARCHAR2(20 CHAR)` admite 20 caracteres. Si no se indica, se usa el parámetro `NLS_LENGTH_SEMANTICS` (por defecto `BYTE`). En una base `AL32UTF8`, `VARCHAR2(20)` con semántica `BYTE` puede **no** admitir 20 caracteres acentuados o asiáticos.
- El límite de 4 000 bytes de `VARCHAR2` es absoluto aunque se use semántica `CHAR`: `VARCHAR2(4000 CHAR)` no admite 4 000 caracteres de 3 bytes.
- Oracle maneja **dos juegos de caracteres** por base de datos: el **juego de caracteres de la base** (para `CHAR`, `VARCHAR2`, `CLOB`; recomendado `AL32UTF8`) y el **juego de caracteres nacional** (para `NCHAR`, `NVARCHAR2`, `NCLOB`; `AL16UTF16` o `UTF8`).
- `VARCHAR` es una palabra reservada; hoy funciona como sinónimo de `VARCHAR2`, pero Oracle advierte que su semántica podría cambiar. Se usa siempre `VARCHAR2`.

### 3.3. Tipos de fecha y hora

#### Concepto general

- **Fecha:** día calendario, sin hora.
- **Hora:** hora del día, sin fecha.
- **Marca temporal** (*timestamp*): fecha + hora, con fracción de segundos.
- **Con zona horaria:** el valor representa un **instante absoluto** en la línea de tiempo.
- **Sin zona horaria:** el valor es una "hora de reloj" sin referencia; su interpretación queda a cargo de la aplicación.
- **Intervalo:** una duración (3 días, 2 horas), no un instante.

#### PostgreSQL

| Tipo | Almacenamiento | Resolución | Observaciones |
| --- | --- | --- | --- |
| `DATE` | 4 bytes | 1 día | Solo fecha |
| `TIME [WITHOUT TIME ZONE]` | 8 bytes | 1 microsegundo | Solo hora |
| `TIME WITH TIME ZONE` | 12 bytes | 1 microsegundo | Desaconsejado por la propia documentación |
| `TIMESTAMP [WITHOUT TIME ZONE]` | 8 bytes | 1 microsegundo | Fecha + hora, sin zona |
| `TIMESTAMP WITH TIME ZONE` (`timestamptz`) | 8 bytes | 1 microsegundo | Instante absoluto |
| `INTERVAL` | 16 bytes | 1 microsegundo | Duración (meses, días y microsegundos por separado) |

- **Punto clave:** `timestamptz` **no guarda la zona horaria**. Al insertar, convierte el valor a **UTC**; al leer, lo convierte a la zona del parámetro `TimeZone` de la sesión. Ocupa lo mismo que `timestamp`.
- `INTERVAL` almacena meses, días y microsegundos por separado porque un mes no tiene una cantidad fija de días ni un día tiene siempre 24 horas (cambios de horario de verano).

#### Oracle Database

| Tipo | Almacenamiento | Resolución | Observaciones |
| --- | --- | --- | --- |
| `DATE` | 7 bytes | 1 segundo | **Incluye hora**, a diferencia del estándar |
| `TIMESTAMP(fsp)` | 7 a 11 bytes | Hasta 9 decimales (por defecto 6) | Fecha + hora con fracción |
| `TIMESTAMP(fsp) WITH TIME ZONE` | 13 bytes | Igual | **Guarda la zona** (desplazamiento o región) |
| `TIMESTAMP(fsp) WITH LOCAL TIME ZONE` | 7 a 11 bytes | Igual | Se normaliza a la zona de la base y se muestra en la zona de la sesión |
| `INTERVAL YEAR TO MONTH` | 5 bytes | Meses | Duración en años y meses |
| `INTERVAL DAY TO SECOND` | 11 bytes | Hasta 9 decimales | Duración en días, horas, minutos y segundos |

- El `DATE` de Oracle es **fecha + hora hasta segundos**. Es una fuente constante de errores: `WHERE fecha = DATE '2026-03-15'` no encuentra filas cuya hora sea distinta de 00:00:00.
- Al contrario que en PostgreSQL, `TIMESTAMP WITH TIME ZONE` de Oracle **sí guarda la zona horaria** original. Por eso ocupa 13 bytes.
- Los datos de reglas de zonas horarias se distribuyen en **archivos de zona horaria** (*timezone files*) que deben actualizarse con los parches del motor, lo que es una tarea del DBA.

### 3.4. Tipo booleano

| Motor | Implementación |
| --- | --- |
| **PostgreSQL** | `BOOLEAN` nativo desde siempre; 1 byte; valores `true`, `false` y `NULL`. Acepta literales como `'t'`, `'yes'`, `'1'`. |
| **Oracle 19c y anteriores** | **No existe** `BOOLEAN` en SQL (sí en PL/SQL). Se simula con `NUMBER(1)` o `CHAR(1)` más una restricción `CHECK` (`'S'/'N'`, `'Y'/'N'`, `0/1`), sin convención única. |
| **Oracle 23ai y posteriores** | `BOOLEAN` nativo en SQL, con valores `TRUE`, `FALSE` y `NULL`. |

La ausencia histórica de `BOOLEAN` en Oracle hace que en esquemas heredados convivan varias convenciones, algo que el DBA debe documentar antes de una migración.

### 3.5. Tipos binarios y objetos grandes

Los **objetos grandes** (*Large Objects*, LOB) almacenan datos que no caben razonablemente en una fila normal: documentos, imágenes, XML extensos.

#### PostgreSQL

- `BYTEA`: cadena binaria de longitud variable, hasta ≈ 1 GB. Se almacena como cualquier otro valor variable y aprovecha **TOAST** (ver sección 4.3).
- **Large Objects** (`lo_*`, catálogo `pg_largeobject`): mecanismo separado que permite valores de hasta 4 TB y acceso por fragmentos (*streaming*). La tabla solo guarda un identificador (`OID`). Requiere gestión explícita: si se borra la fila, el objeto queda huérfano salvo que se limpie (por ejemplo con la utilidad `vacuumlo`).

#### Oracle Database

- `RAW(n)`: binario variable, hasta 2 000 bytes (32 767 con `MAX_STRING_SIZE = EXTENDED`).
- `BLOB`: binario grande. `CLOB`/`NCLOB`: texto grande.
- `BFILE`: puntero a un archivo **externo** al motor, en el sistema de archivos del servidor, de solo lectura. El archivo no está protegido por los backups de la base ni por sus transacciones.
- `LONG RAW`: heredado y **obsoleto**.
- Los LOB pueden almacenarse como **SecureFiles** (implementación moderna, predeterminada desde 12c, con soporte de compresión, deduplicación y cifrado, algunas de estas funciones sujetas a licencia) o **BasicFiles** (implementación heredada).
- Un LOB pequeño puede guardarse **en la fila** (*inline*, hasta unos 4 000 bytes); uno mayor se guarda en un **segmento LOB** aparte y la fila solo contiene el **localizador** (*LOB locator*).

### 3.6. Tipos semiestructurados: JSON y XML

| Motor | JSON | XML |
| --- | --- | --- |
| **PostgreSQL** | `JSON`: guarda el texto tal cual, valida la sintaxis y reprocesa el texto en cada consulta. `JSONB`: formato **binario descompuesto**, sin espacios ni claves duplicadas, sin orden de claves garantizado, más rápido de consultar e **indexable con GIN**. | `XML` con validación de sintaxis y funciones XPath |
| **Oracle 19c** | No hay tipo nativo: JSON en `VARCHAR2`, `CLOB` o `BLOB` con la restricción `IS JSON` | `XMLType` |
| **Oracle 21c y posteriores** | Tipo nativo `JSON`, almacenado en el formato binario **OSON** | `XMLType` |

Estos tipos acercan el RDBMS al modelo de documentos estudiado en [S1D2](S1D2_DBMS_TYPES.md). Su uso no reemplaza el diseño relacional: se recomiendan para datos realmente variables (atributos opcionales, cargas de integración), no como forma de evitar el modelado.

### 3.7. Otros tipos relevantes

| Familia | PostgreSQL | Oracle Database |
| --- | --- | --- |
| **Identificador único universal (UUID)** | `UUID` nativo, 16 bytes. `gen_random_uuid()` (v4) desde la versión 13; `uuidv7()` desde la versión 18 | No hay tipo nativo; se usa `RAW(16)` con `SYS_GUID()` |
| **Direcciones de red** | `INET`, `CIDR`, `MACADDR` | Sin tipo nativo; se usan cadenas |
| **Arreglos** | Cualquier tipo puede declararse como arreglo (`INTEGER[]`, `TEXT[]`) | Colecciones `VARRAY` y *nested tables* (tipos de objeto) |
| **Rangos** | `INT4RANGE`, `DATERANGE`, `TSTZRANGE`, etc.; multirangos desde la versión 14 | Sin equivalente nativo |
| **Enumerados** | `CREATE TYPE ... AS ENUM` (4 bytes por valor) | Sin equivalente; se usa tabla de referencia o `CHECK` |
| **Geoespaciales** | Tipos geométricos básicos; PostGIS (extensión) para SIG profesional | `SDO_GEOMETRY` (Oracle Spatial) |
| **Vectores** | Extensión `pgvector` (no incluida en el núcleo) | `VECTOR` nativo desde 23ai |
| **Dirección física de fila** | `ctid` (columna de sistema, no un tipo de usuario estable) | `ROWID` y `UROWID` como tipos de datos |

### 3.8. Tipos definidos por el usuario

- **PostgreSQL:** permite crear **dominios** (`CREATE DOMAIN`: un tipo base con restricciones reutilizables), **tipos compuestos**, **enumerados**, **rangos** y, en C, **tipos base** completamente nuevos. Todos se registran en el catálogo `pg_type`.
- **Oracle Database:** permite crear **tipos de objeto** (`CREATE TYPE ... AS OBJECT`), con atributos y métodos, y **colecciones**. No tiene un equivalente directo a `CREATE DOMAIN` hasta la versión 23ai, que introduce **dominios de uso** (*usecase domains*, `CREATE DOMAIN`).

---

## 4. Funcionamiento interno

### 4.1. Cómo registra el motor los tipos

#### PostgreSQL: el catálogo `pg_type`

Cada tipo (de sistema o creado por el usuario) es una fila del catálogo `pg_type`. Algunas de sus columnas explican el comportamiento físico:

| Columna | Significado |
| --- | --- |
| `typlen` | Longitud en bytes si es fija; `-1` si es de longitud variable (*varlena*); `-2` si es una cadena C terminada en cero |
| `typbyval` | Si el valor se pasa **por valor** (cabe en un registro de CPU, como `int4`) o **por referencia** (puntero a memoria) |
| `typalign` | Alineación requerida: `c` (1 byte), `s` (2), `i` (4), `d` (8) |
| `typstorage` | Estrategia TOAST por defecto: `p` (*plain*), `e` (*external*), `m` (*main*), `x` (*extended*) |
| `typinput` / `typoutput` | Funciones que convierten entre texto y representación interna |

Cada columna de cada tabla queda registrada en `pg_attribute`, con su tipo (`atttypid`) y su modificador (`atttypmod`, por ejemplo la longitud de un `VARCHAR(n)`).

#### Oracle Database: el diccionario de datos

Oracle guarda los tipos de cada columna en el diccionario de datos, visibles en `DBA_TAB_COLUMNS` (o `USER_`/`ALL_`): `DATA_TYPE`, `DATA_LENGTH` (bytes), `DATA_PRECISION`, `DATA_SCALE`, `CHAR_LENGTH` y `CHAR_USED` (`B` para semántica de bytes, `C` para caracteres). Internamente cada tipo tiene un **código numérico** (por ejemplo, `2` para `NUMBER`, `1` para `VARCHAR2`, `12` para `DATE`), visible con la función `DUMP`.

### 4.2. Representación física de algunos tipos

#### `NUMBER` de Oracle: base 100 de longitud variable

Oracle no guarda los números en binario sino en un formato **decimal de base 100**:

1. Un primer byte de **exponente** (con el signo codificado).
2. Hasta 20 bytes de **mantisa**, cada uno con dos dígitos decimales (un "dígito" en base 100).
3. Un byte terminador adicional en números negativos.

Consecuencia directa: el tamaño depende del **valor**, no de la declaración. `NUMBER(38)` con el valor `7` ocupa 2 bytes, igual que `NUMBER(1)` con `7`. Declarar la precisión no ahorra espacio; **valida el dominio**.

#### `NUMERIC` de PostgreSQL

También es decimal de longitud variable: guarda grupos de **4 dígitos decimales** en enteros de 2 bytes, más una cabecera con el peso, el signo y la escala. Su aritmética se implementa en software, por lo que es más **lenta** que la de `INTEGER`, `BIGINT` o `DOUBLE PRECISION`, que usan instrucciones nativas de la CPU.

#### Fechas

- **Oracle `DATE`:** 7 bytes fijos: siglo, año, mes, día, hora, minuto y segundo, cada uno en un byte (con desplazamientos).
- **PostgreSQL `timestamp`/`timestamptz`:** un entero de 8 bytes con los **microsegundos** transcurridos desde el 1 de enero de 2000 a medianoche.

### 4.3. Valores de longitud variable

#### PostgreSQL: *varlena* y TOAST

Los tipos de longitud variable (`TEXT`, `VARCHAR`, `NUMERIC`, `BYTEA`, `JSONB`, arreglos) usan el formato **varlena**: una cabecera de longitud seguida de los datos.

- Si el valor es pequeño (hasta 126 bytes), la cabecera ocupa **1 byte**; si es mayor, **4 bytes**.
- Una fila debe caber en una **página de 8 KB**. Para valores grandes se usa **TOAST** (*The Oversized-Attribute Storage Technique*): cuando una fila supera unos **2 KB** (`TOAST_TUPLE_THRESHOLD`), el motor intenta primero **comprimir** los valores grandes y, si no basta, los **trocea y mueve** a una tabla TOAST asociada, dejando en la fila un puntero.
- La compresión usa `pglz` o, desde la versión 14, `lz4` (parámetro `default_toast_compression` o `ALTER TABLE ... SET COMPRESSION`).
- Las **estrategias de almacenamiento** por columna son: `PLAIN` (sin compresión ni TOAST, para tipos fijos), `EXTENDED` (comprimir y luego mover; predeterminada para la mayoría de los variables), `EXTERNAL` (mover sin comprimir; acelera operaciones de subcadena sobre textos grandes) y `MAIN` (comprimir, y mover solo como último recurso).

Efecto práctico: una consulta que no selecciona las columnas "toasteadas" no necesita leer la tabla TOAST, lo que mantiene ligeras las lecturas de la tabla principal.

#### Oracle Database: longitudes de columna en la fila

En el formato de fila de Oracle, cada columna se precede de un **byte de longitud** (1 byte si el valor ocupa hasta 250 bytes; 3 bytes si es mayor). Si una fila no cabe en un bloque, se produce **encadenamiento de filas** (*row chaining*): la fila se reparte en varios bloques. Si una fila crece por un `UPDATE` y ya no cabe en su bloque, se produce **migración de filas** (*row migration*): la fila se mueve a otro bloque y en el original queda un puntero. Ambos fenómenos aumentan las lecturas de E/S; el tipo y la longitud real de las columnas influyen directamente en ellos.

### 4.4. Almacenamiento de NULL

- **PostgreSQL:** si una fila tiene al menos un NULL, la cabecera de la fila incluye un **mapa de bits de nulos** (*null bitmap*) con un bit por columna. Un valor NULL **no ocupa espacio** en la zona de datos.
- **Oracle Database:** un NULL en medio de la fila ocupa **1 byte** (el byte de longitud con un valor especial). Los NULL **al final de la fila** (*trailing nulls*) no se almacenan. Por eso, en Oracle, colocar las columnas que suelen ser NULL al final de la tabla ahorra espacio.

### 4.5. Alineación y orden de columnas en PostgreSQL

PostgreSQL alinea cada valor según su `typalign`: un `BIGINT` debe empezar en una dirección múltiplo de 8. Si una columna de 1 byte (`BOOLEAN`) precede a un `BIGINT`, el motor inserta **bytes de relleno** (*padding*) entre ambos.

```text
Orden A: boolean (1) + [7 bytes de relleno] + bigint (8) + boolean (1) + [7] + bigint (8)  = 32 bytes
Orden B: bigint (8) + bigint (8) + boolean (1) + boolean (1)                              = 18 bytes
```

Además, cada fila tiene una **cabecera de 23 bytes** (alineada a 24). En tablas de cientos de millones de filas, el orden de las columnas puede cambiar el tamaño total de forma apreciable. Oracle no tiene este problema de alineación en el formato de fila.

### 4.6. Conversión entre tipos (*casting*)

Cuando una expresión combina tipos distintos, el motor debe **convertir** uno de ellos:

- **Conversión explícita:** la escribe quien programa (`CAST(x AS INTEGER)`, `x::integer` en PostgreSQL, `TO_NUMBER`, `TO_DATE`, `TO_CHAR` en Oracle).
- **Conversión implícita:** el motor la decide por su cuenta.

Las políticas de cada motor son distintas:

- **PostgreSQL** es **estricto**: desde la versión 8.3 eliminó la mayoría de conversiones implícitas hacia y desde texto. Comparar una columna `INTEGER` con `'abc'` produce un error en lugar de un resultado sorpresivo. Las conversiones disponibles se registran en el catálogo `pg_cast`.
- **Oracle Database** es **permisivo**: convierte implícitamente entre `VARCHAR2`, `NUMBER` y `DATE` siguiendo reglas documentadas. Al comparar una columna de caracteres con un número, convierte **la columna** a número, lo que tiene dos efectos: puede fallar en tiempo de ejecución (`ORA-01722: invalid number`) si alguna fila tiene texto no numérico, y **impide usar un índice normal** sobre esa columna.

Las conversiones de cadenas a fechas dependen además de parámetros de sesión: `NLS_DATE_FORMAT` en Oracle y `DateStyle` en PostgreSQL. Una conversión implícita que funciona en un entorno puede fallar en otro con distinta configuración regional.

---

## 5. Conceptos técnicos importantes

### 5.1. Collation (intercalación)

La **collation** define cómo se ordenan y comparan las cadenas: si `'a'` y `'A'` son iguales, si `'ñ'` va después de `'n'`, si las tildes importan.

- **PostgreSQL:** cada base tiene una collation predeterminada (definida al crearla) y puede indicarse por columna o por expresión. Los proveedores son la biblioteca C del sistema operativo (`libc`), **ICU** y, desde la versión 17, un proveedor integrado (`builtin`). Una actualización de la biblioteca del sistema operativo puede cambiar el orden de algunas cadenas y **dejar índices de texto inconsistentes**, por lo que requiere reindexar: es un riesgo operativo real en actualizaciones de servidor.
- **Oracle Database:** la ordenación se controla con `NLS_SORT` y `NLS_COMP` (por defecto, comparación **binaria**). Desde 12.2 existe la **collation a nivel de columna** (*column-level collation*, requiere `MAX_STRING_SIZE = EXTENDED`).

### 5.2. Juego de caracteres (*character set*)

Define cómo se codifican los caracteres en bytes. Es una decisión **casi irreversible**: se fija al crear la base y cambiarla implica migrar los datos.

- **PostgreSQL:** `ENCODING` por base de datos; lo habitual es `UTF8`. `SQL_ASCII` no valida nada y debe evitarse.
- **Oracle Database:** juego de caracteres de la base (recomendado `AL32UTF8`, el UTF-8 completo de Oracle) y juego de caracteres nacional. El nombre `UTF8` en Oracle corresponde a una versión **antigua** (CESU-8) que no admite todos los caracteres de 4 bytes.

### 5.3. Zonas horarias y el instante absoluto

Un sistema distribuido en varios países debe distinguir entre **"lo que marcaba el reloj del usuario"** y **"el instante en que ocurrió"**. La práctica profesional habitual es guardar los instantes como **marcas con zona horaria** (`timestamptz` en PostgreSQL; `TIMESTAMP WITH TIME ZONE` o `WITH LOCAL TIME ZONE` en Oracle) y convertir a hora local solo al mostrar. Usar marcas sin zona en estos sistemas produce errores al ordenar eventos, sobre todo en los cambios de horario de verano.

### 5.4. La cadena vacía en Oracle

En Oracle Database, **una cadena de longitud cero en `VARCHAR2` es NULL**. Consecuencias:

- `WHERE nombre = ''` nunca devuelve filas (comparar con NULL da *desconocido*).
- Una columna `VARCHAR2 NOT NULL` rechaza `''`.
- Al migrar de PostgreSQL a Oracle, los valores `''` se convierten en NULL; al migrar de Oracle a PostgreSQL, el código que suponía esa equivalencia deja de funcionar.

PostgreSQL sigue el estándar: `''` es un valor válido y distinto de NULL.

### 5.5. Precisión y redondeo

- `NUMERIC(10,2)`/`NUMBER(10,2)` **redondea** los decimales sobrantes y **rechaza** los enteros que no caben.
- Los tipos de coma flotante pueden mostrar valores como `2.9999999999999996` en lugar de `3`.
- En Oracle, `BINARY_DOUBLE` y `NUMBER` dan resultados distintos para la misma operación; mezclarlos en una expresión convierte el resultado al tipo de mayor precedencia (`BINARY_DOUBLE`).

### 5.6. Tipo de dato e índices

El tipo influye directamente en la indexación:

- Las claves más pequeñas producen **índices más compactos**: más entradas por página o bloque, menos niveles en el árbol B, menos E/S.
- Un `UUID` aleatorio (v4) como clave primaria provoca inserciones dispersas en el índice; los identificadores secuenciales (o `UUIDv7`, ordenados por tiempo) mantienen la inserción concentrada al final del índice.
- Comparar columnas con valores de **otro tipo** obliga a una conversión que puede anular el uso del índice (sección 4.6).
- Algunos tipos tienen índices especializados: `JSONB` y arreglos con **GIN**, rangos y geometrías con **GiST** en PostgreSQL; índices de texto (Oracle Text) o JSON en Oracle.

### 5.7. Cambio de tipo de una columna (`ALTER ... TYPE` / `MODIFY`)

- **PostgreSQL:** `ALTER TABLE ... ALTER COLUMN ... TYPE` normalmente **reescribe la tabla completa y sus índices** con un bloqueo `ACCESS EXCLUSIVE` (impide incluso lecturas). Hay excepciones sin reescritura cuando el cambio es **compatible binariamente**: por ejemplo, aumentar el límite de un `VARCHAR(n)` o pasar de `VARCHAR(n)` a `TEXT`.
- **Oracle Database:** `ALTER TABLE ... MODIFY` permite **ampliar** la longitud de `VARCHAR2` o la precisión de `NUMBER` como operación de diccionario, sin reescribir datos. **Reducir** una longitud o cambiar a un tipo incompatible exige que la columna esté vacía o que los datos actuales quepan; los cambios de fondo suelen hacerse con columna nueva y copia, o con redefinición en línea (`DBMS_REDEFINITION`).

En ambos motores, elegir bien el tipo al diseñar es mucho más barato que cambiarlo en producción.

---

## 6. Ejemplos ilustrativos

### 6.1. La misma tabla en ambos motores

El siguiente diseño representa un pedido de una tienda en línea. Muestra cómo la misma intención se expresa con tipos distintos en cada motor.

```sql
-- PostgreSQL
CREATE TABLE pedido (
    pedido_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_uuid   UUID           NOT NULL,
    fecha_pedido   TIMESTAMPTZ    NOT NULL DEFAULT now(),
    fecha_entrega  DATE,
    total          NUMERIC(12,2)  NOT NULL,
    pagado         BOOLEAN        NOT NULL DEFAULT false,
    estado         VARCHAR(20)    NOT NULL,
    notas          TEXT,
    metadatos      JSONB
);
```

```sql
-- Oracle Database 23ai
CREATE TABLE pedido (
    pedido_id      NUMBER(19) GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_uuid   RAW(16)                     NOT NULL,
    fecha_pedido   TIMESTAMP WITH TIME ZONE    DEFAULT SYSTIMESTAMP NOT NULL,
    fecha_entrega  DATE,
    total          NUMBER(12,2)                NOT NULL,
    pagado         BOOLEAN                     DEFAULT FALSE NOT NULL,
    estado         VARCHAR2(20 CHAR)           NOT NULL,
    notas          CLOB,
    metadatos      JSON
);
```

Qué representa cada decisión:

- `BIGINT` / `NUMBER(19)`: identificador con margen para miles de millones de filas. En Oracle, `NUMBER(19)` es una **restricción de dominio**, no un tamaño de almacenamiento fijo.
- `UUID` frente a `RAW(16)`: el mismo dato de 16 bytes; en Oracle no hay tipo nativo.
- `TIMESTAMPTZ` frente a `TIMESTAMP WITH TIME ZONE`: ambos representan un instante absoluto, pero solo Oracle conserva la zona original.
- `fecha_entrega DATE`: en PostgreSQL es solo fecha; en Oracle, el mismo tipo también lleva hora (00:00:00 si no se indica).
- `VARCHAR2(20 CHAR)`: la semántica `CHAR` explícita evita depender de `NLS_LENGTH_SEMANTICS`.
- `BOOLEAN` en Oracle solo es válido desde 23ai; en 19c se usaría `NUMBER(1)` con un `CHECK`.
- `notas` como `TEXT`/`CLOB`: en PostgreSQL, `TEXT` es un tipo variable normal; en Oracle, `CLOB` es un LOB con almacenamiento separado.

### 6.2. Inspeccionar los tipos y su almacenamiento

```sql
-- PostgreSQL: tamaño en bytes de distintos valores
SELECT pg_column_size(7::integer)              AS int4,      -- 4
       pg_column_size(7::bigint)               AS int8,      -- 8
       pg_column_size(7::numeric)              AS numeric,   -- variable
       pg_column_size('hola'::text)            AS texto,     -- 4 bytes de dato + cabecera
       pg_column_size(now()::timestamptz)      AS tstz;      -- 8
```

```sql
-- Oracle: representación interna de un valor
SELECT DUMP(7)           AS numero,  -- Typ=2 Len=2: ...
       DUMP(SYSDATE)     AS fecha,   -- Typ=13 Len=8 (SYSDATE es un DATE en memoria; en tabla, Typ=12 Len=7)
       DUMP('ñ')         AS texto    -- la longitud depende del juego de caracteres
FROM dual;
```

Estas funciones (`pg_column_size` y `DUMP`) permiten **comprobar** lo que se describe en la sección 4, en lugar de suponerlo.

### 6.3. Coma flotante frente a decimal exacto

```sql
-- PostgreSQL
SELECT 0.1::double precision + 0.2::double precision AS flotante,  -- 0.30000000000000004
       0.1::numeric + 0.2::numeric                   AS exacto;    -- 0.3
```

Ilustra por qué los importes monetarios deben usar `NUMERIC`/`NUMBER`.

### 6.4. El `DATE` de Oracle y la comparación por igualdad

```sql
-- Oracle: fecha_entrega guarda hora; esta consulta pierde las filas con hora distinta de 00:00:00
SELECT * FROM pedido WHERE fecha_entrega = DATE '2026-03-15';

-- Forma correcta por rango, que además permite usar un índice sobre fecha_entrega
SELECT * FROM pedido
WHERE  fecha_entrega >= DATE '2026-03-15'
AND    fecha_entrega <  DATE '2026-03-16';
```

Usar `TRUNC(fecha_entrega) = DATE '2026-03-15'` también daría el resultado correcto, pero aplicar una función a la columna impide usar un índice normal sobre ella.

### 6.5. Conversión implícita que anula un índice (Oracle)

```sql
-- documento es VARCHAR2 e indexado; se compara contra un número
SELECT * FROM cliente WHERE documento = 12345678;
-- Oracle lo evalúa como: TO_NUMBER(documento) = 12345678
-- -> no usa el índice sobre documento y puede fallar con ORA-01722

-- Forma correcta: el literal coincide con el tipo de la columna
SELECT * FROM cliente WHERE documento = '12345678';
```

### 6.6. Dominio reutilizable en PostgreSQL

```sql
CREATE DOMAIN importe AS NUMERIC(12,2)
    CHECK (VALUE >= 0);

CREATE TABLE factura (
    factura_id  BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    subtotal    importe NOT NULL,
    impuesto    importe NOT NULL
);
```

El dominio centraliza en un solo lugar la definición de qué es un "importe" válido; cambiar la regla afecta a todas las columnas que lo usan.

### 6.7. Ampliar una columna sin reescribir la tabla

```sql
-- PostgreSQL: compatible binariamente, sin reescritura de la tabla
ALTER TABLE pedido ALTER COLUMN estado TYPE VARCHAR(40);

-- Oracle: ampliación como operación de diccionario
ALTER TABLE pedido MODIFY (estado VARCHAR2(40 CHAR));
```

Ambos cambios son rápidos; en cambio, `ALTER COLUMN estado TYPE INTEGER USING ...` en PostgreSQL reescribiría la tabla completa.

---

## 7. Enfoque profesional DBA

En entornos empresariales, el DBA no suele escribir todas las tablas, pero **revisa, aprueba y mantiene** las decisiones de tipos. Lo que debe dominar:

- **Revisión de diseño:** detectar en una revisión de esquema los antipatrones habituales: fechas o números guardados como texto, coma flotante para dinero, `CHAR(n)` para valores variables, longitudes arbitrarias (`VARCHAR(4000)` "por si acaso"), identificadores `INTEGER` en tablas que crecerán más allá de 2 100 millones de filas.
- **Estándares de la organización:** definir y documentar convenciones de tipos (cómo se representan booleanos en Oracle 19c, qué tipo usar para identificadores, montos, fechas con zona) para que todos los esquemas sean coherentes.
- **Capacidad y almacenamiento:** estimar el tamaño de las tablas a partir del tamaño real de sus tipos (no del declarado en Oracle `NUMBER`), considerar índices, TOAST o segmentos LOB, y el impacto en backups y réplicas.
- **Juego de caracteres y collation:** decidirlos al crear la base, porque cambiarlos después es una migración. Planificar la reindexación de índices de texto cuando se actualiza la biblioteca de collation del sistema operativo (PostgreSQL).
- **Zonas horarias:** mantener actualizados los archivos de zona horaria (Oracle) y la configuración `TimeZone` (PostgreSQL); verificar que servidores, aplicaciones y bases usan convenciones coherentes.
- **Agotamiento de identificadores:** monitorear cuánto falta para que una secuencia o columna identidad alcance el máximo de su tipo. Un `INTEGER` agotado detiene las inserciones de la aplicación.
- **Cambios de tipo en producción:** evaluar si un `ALTER` reescribe la tabla, cuánto tarda, qué bloqueos toma y si requiere ventana de mantenimiento o técnicas en línea.
- **Diagnóstico de rendimiento:** reconocer en un plan de ejecución una conversión implícita que impide el uso de un índice (`TO_NUMBER(columna)`, `INTERNAL_FUNCTION` en Oracle; casts sobre la columna en PostgreSQL).
- **LOB y objetos grandes:** supervisar el crecimiento de segmentos LOB (Oracle) y tablas TOAST o *large objects* huérfanos (PostgreSQL), que no siempre son visibles al mirar solo el tamaño de la tabla.
- **Migraciones entre motores:** construir la **tabla de equivalencias de tipos** del proyecto y documentar las diferencias de comportamiento (`DATE` con hora, cadena vacía como NULL, booleanos, zonas horarias), que son la causa principal de errores funcionales tras una migración.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Montos en `REAL`/`FLOAT`/`BINARY_DOUBLE` | Errores de redondeo acumulados | Usar `NUMERIC`/`NUMBER` con escala definida |
| Fechas en `VARCHAR` | Valores inválidos, orden incorrecto, imposibilidad de aritmética de fechas | Usar tipos temporales nativos |
| `DATE` de Oracle comparado por igualdad | Filas omitidas por la parte horaria | Comparar por rangos |
| `TIMESTAMP` sin zona en sistemas multipaís | Eventos mal ordenados, errores en cambios de horario | Tipos con zona horaria para instantes |
| `VARCHAR2(n)` con semántica `BYTE` en `AL32UTF8` | Errores de inserción con texto no ASCII (`ORA-12899`) | Semántica `CHAR` explícita o calcular bytes |
| Cadena vacía en Oracle | `''` se convierte en NULL | Considerarlo en lógica de aplicación y migraciones |
| `INTEGER`/`SERIAL` como clave en tablas muy grandes | Agotamiento del rango | `BIGINT` desde el diseño |
| `UUID` v4 como clave primaria | Índices fragmentados, inserciones dispersas | Evaluar claves secuenciales o UUID ordenados por tiempo |
| Conversiones implícitas (Oracle) | Índice no utilizado, `ORA-01722` intermitente | Literales y variables del mismo tipo que la columna |
| `JSON`/`JSONB` como sustituto del modelo | Integridad débil, consultas complejas | Reservarlos para datos realmente variables |
| `LONG`/`LONG RAW` (Oracle) | Tipos obsoletos con múltiples restricciones | Migrar a `CLOB`/`BLOB` |
| `BFILE` (Oracle) | El archivo no está cubierto por backups ni transacciones | Incluir el sistema de archivos en la estrategia de respaldo |
| Large Objects de PostgreSQL | Objetos huérfanos al borrar filas | Limpieza periódica o usar `BYTEA` si el tamaño lo permite |
| `ALTER ... TYPE` en tabla grande (PostgreSQL) | Reescritura completa con bloqueo exclusivo | Planificar ventana o estrategia por etapas |
| Actualización de `libc` del sistema operativo (PostgreSQL) | Índices de texto corruptos lógicamente | Collation ICU o `builtin`, o reindexar tras actualizar |
| Características dependientes de versión | `BOOLEAN`, `JSON` nativo y `VECTOR` no existen en Oracle 19c; `uuidv7()` no existe antes de PostgreSQL 18 | Verificar la versión del motor de producción antes de diseñar |

---

## 9. Resumen conceptual

- Un **tipo de dato** define dominio, operaciones, representación física y semántica de comparación. Es la primera barrera de integridad de la base.
- La elección de tipos afecta **integridad, espacio, rendimiento, exactitud, portabilidad** y el **costo de cambiar** el esquema en producción.
- **Exactos frente a aproximados:** `NUMERIC`/`NUMBER` para dinero y conteos exactos; coma flotante solo para cálculo científico.
- **PostgreSQL** ofrece enteros de tamaño fijo (`SMALLINT`, `INTEGER`, `BIGINT`); **Oracle** representa todo número de negocio con `NUMBER`, de longitud variable en base 100, cuyo tamaño depende del valor y no de la declaración.
- En PostgreSQL, `TEXT` y `VARCHAR` tienen el mismo rendimiento; en Oracle, `VARCHAR2` tiene un límite de 4 000 bytes (32 767 en modo extendido) y la **semántica BYTE/CHAR** importa con UTF-8.
- El `DATE` de **Oracle incluye hora**; el de PostgreSQL no. `timestamptz` de PostgreSQL convierte a UTC y no guarda la zona; `TIMESTAMP WITH TIME ZONE` de Oracle sí la guarda.
- **Oracle trata `''` como NULL**; PostgreSQL no.
- Los valores grandes se gestionan con **TOAST** en PostgreSQL y con **LOB** (SecureFiles) en Oracle.
- PostgreSQL es **estricto** con las conversiones implícitas; Oracle es **permisivo**, y una conversión implícita sobre una columna puede anular un índice.
- **Juego de caracteres** y **collation** se deciden al crear la base y son difíciles de cambiar.
- Muchas capacidades dependen de la **versión**: `BOOLEAN`, `JSON` nativo y `VECTOR` en Oracle; `lz4`, multirangos, collation `builtin` y `uuidv7()` en PostgreSQL.
- El DBA revisa, estandariza y monitorea los tipos de datos: su trabajo es que la elección inicial sea correcta, porque corregirla en producción es caro.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Chapter 8. Data Types](https://www.postgresql.org/docs/current/datatype.html)
- [PostgreSQL — Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html)
- [PostgreSQL — Character Types](https://www.postgresql.org/docs/current/datatype-character.html)
- [PostgreSQL — Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- [PostgreSQL — JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL — Type Conversion](https://www.postgresql.org/docs/current/typeconv.html)
- [PostgreSQL — Collation Support](https://www.postgresql.org/docs/current/collation.html)
- [PostgreSQL — Character Set Support](https://www.postgresql.org/docs/current/multibyte.html)
- [PostgreSQL — `pg_type` catalog](https://www.postgresql.org/docs/current/catalog-pg-type.html)
- [PostgreSQL — CREATE DOMAIN](https://www.postgresql.org/docs/current/sql-createdomain.html)
- [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — Large Objects](https://www.postgresql.org/docs/current/largeobjects.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Types.html)
- [Oracle Database 23ai — SQL Language Reference: Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Data-Types.html)
- [Oracle Database 19c — Data Type Comparison Rules (conversión implícita)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Type-Comparison-Rules.html)
- [Oracle Database 19c — Globalization Support Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/nlspg/index.html)
- [Oracle Database 19c — Datetime Data Types and Time Zone Support](https://docs.oracle.com/en/database/oracle/oracle-database/19/nlspg/datetime-data-types-and-time-zone-support.html)
- [Oracle Database 19c — SecureFiles and Large Objects Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adlob/index.html)
- [Oracle Database 19c — JSON Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adjsn/index.html)
- [Oracle Database 19c — Concepts: Tables and Table Clusters (formato de fila)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/tables-and-table-clusters.html)
- [Oracle Database 19c — MAX_STRING_SIZE](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/MAX_STRING_SIZE.html)

### Estándar

- [ISO/IEC 9075 — Lenguaje SQL (referencia general)](https://www.iso.org/standard/76583.html)
- [IEEE 754 — Aritmética de coma flotante (referencia general)](https://en.wikipedia.org/wiki/IEEE_754)
