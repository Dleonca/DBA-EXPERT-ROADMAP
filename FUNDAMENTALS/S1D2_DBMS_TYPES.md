# Tipos de DBMS

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Tipos de DBMS (Database Management System)

---

## 1. Introducción

Un **DBMS (Database Management System)**, o **sistema gestor de bases de datos**, es el software que permite **crear, administrar, consultar, modificar y proteger** un conjunto de datos de forma organizada, sin que las aplicaciones que lo utilizan necesiten conocer cómo están almacenados físicamente esos datos ni implementar por sí mismas mecanismos de concurrencia, integridad o recuperación.

Es fundamental distinguir dos conceptos que suelen confundirse:

- La **base de datos** es el conjunto de datos en sí, organizado según un modelo determinado (tablas, documentos, pares clave-valor, grafos, etc.).
- El **DBMS** es el software, el motor, que crea, administra y da acceso a esa base de datos.

No existe un único tipo de DBMS porque no todos los problemas de datos tienen la misma naturaleza. La forma en que una aplicación bancaria necesita garantizar la consistencia de una transferencia de dinero es distinta de la forma en que una red social necesita almacenar relaciones de amistad, o de la forma en que una plataforma de IoT necesita almacenar millones de lecturas de sensores por segundo. Esta diversidad de necesidades es la razón por la cual, a lo largo de la historia de la informática, han surgido **distintos modelos de datos** y, con ellos, **distintas familias de DBMS**, cada una optimizada para un tipo de problema.

Para un DBA, conocer esta clasificación no es un ejercicio académico: en entornos empresariales modernos es habitual trabajar en arquitecturas de **persistencia poliglota** (*polyglot persistence*), donde coexisten varios tipos de DBMS, cada uno resolviendo la parte del problema para la que está mejor diseñado (por ejemplo, un RDBMS para los datos transaccionales del negocio, un motor de caché en memoria para sesiones de usuario, y un motor de búsqueda de texto para el catálogo de productos). Elegir, administrar y justificar correctamente el uso de cada tipo de motor es una responsabilidad directa del rol de DBA/arquitecto de datos.

---

## 2. Fundamentos y conceptos

### 2.1. Funciones principales de un DBMS

Independientemente del modelo de datos que utilice, todo DBMS cumple un conjunto de funciones comunes:

- **Almacenamiento y organización de datos**: decide cómo se guardan físicamente los datos (archivos, páginas, índices) para permitir un acceso eficiente.
- **Consulta y modificación de datos**: expone un lenguaje o una interfaz de programación (API) para leer y escribir datos (SQL en el caso relacional, pero cada familia tiene su propio mecanismo).
- **Control de acceso (seguridad)**: determina quién puede conectarse, y qué puede ver o modificar, mediante usuarios, roles, permisos y, en muchos casos, cifrado.
- **Gestión de la concurrencia**: coordina el acceso simultáneo de múltiples usuarios o procesos, evitando que se produzcan inconsistencias cuando varios intentan leer o escribir los mismos datos al mismo tiempo.
- **Garantía de integridad**: aplica las reglas que definen qué datos son válidos (tipos de datos, restricciones, relaciones), rechazando operaciones que las violen.
- **Backup y recuperación**: provee mecanismos para respaldar los datos y restaurarlos a un estado consistente tras un fallo.

### 2.2. Cómo interactúan los usuarios y las aplicaciones con un DBMS

En la práctica, ninguna aplicación accede directamente a los archivos físicos donde residen los datos. El flujo habitual es:

1. La aplicación (o un usuario mediante una herramienta administrativa) envía una **solicitud** al DBMS, generalmente en forma de una consulta o comando (en SQL, en el caso relacional; en otros lenguajes o formatos de API, según el tipo de DBMS).
2. El DBMS **recibe la solicitud**, verifica que el usuario tenga permisos para realizarla.
3. El DBMS **interpreta y procesa** la solicitud (en los motores relacionales, este paso incluye análisis sintáctico, optimización y generación de un plan de ejecución).
4. El DBMS **ejecuta** las operaciones necesarias sobre las estructuras internas de almacenamiento.
5. El DBMS **devuelve el resultado** (datos solicitados, confirmación de la operación, o un error) a quien hizo la solicitud.

Este nivel de indirección —la aplicación nunca manipula los archivos directamente— es lo que permite que el DBMS pueda optimizar el acceso, proteger la integridad y coordinar la concurrencia de forma transparente para quien consume los datos.

### 2.3. El modelo de datos como criterio de clasificación

El criterio principal que distingue a un tipo de DBMS de otro es su **modelo de datos**: la forma lógica en que organiza y relaciona la información. Un modelo de datos no es solamente una preferencia de almacenamiento; determina qué tipo de consultas se pueden expresar de forma natural y eficiente, qué garantías de consistencia ofrece el motor por defecto, y a qué tipo de carga de trabajo se adapta mejor.

Por esta razón, la clasificación de los DBMS que se desarrolla en la sección 3 es, en esencia, una clasificación de **modelos de datos**: relacional, documental, clave-valor, columnar ancho, de grafos, jerárquico, de red, entre otros. Cada modelo representa una forma distinta de responder a la misma pregunta: *¿cómo se representan las entidades del mundo real y sus relaciones dentro del sistema?*

---

## 3. Clasificación de los DBMS

### 3.1. DBMS Relacional (RDBMS)

Organiza los datos en **tablas** compuestas por **filas** y **columnas**, donde cada tabla representa una entidad y las relaciones entre entidades se establecen mediante **claves primarias** y **claves foráneas**. Este modelo se fundamenta formalmente en el **álgebra relacional** y se consulta mediante **SQL (Structured Query Language)**.

- **Características distintivas**: esquema definido de antemano (*schema-on-write*), fuerte soporte de integridad referencial y de restricciones, cumplimiento de las propiedades **ACID** (Atomicidad, Consistencia, Aislamiento, Durabilidad) en la gran mayoría de implementaciones.
- **Casos de uso típicos**: sistemas transaccionales de negocio (ventas, finanzas, inventarios), cualquier escenario donde la consistencia estricta de los datos y las relaciones entre entidades sea crítica.
- **Ejemplos**: **PostgreSQL**, **Oracle Database**, **MySQL**, **Microsoft SQL Server**, **IBM Db2**.

> **Nota sobre PostgreSQL y Oracle**: ambos son RDBMS, pero no implementan el modelo relacional de forma idéntica a nivel interno. PostgreSQL es además **objeto-relacional** (admite tipos de datos definidos por el usuario, herencia de tablas, entre otras extensiones sobre el modelo relacional puro), mientras que Oracle Database añade capacidades propias como su arquitectura multitenant (CDB/PDB) y su propio motor de almacenamiento y recuperación (SGA, redo logs). Estas diferencias de implementación se estudiarán en profundidad en los módulos de arquitectura específicos de cada motor.

```text
+----+----------+------------+
| id | nombre   | cliente_id |
+----+----------+------------+
| 1  | Factura A|     101    |
| 2  | Factura B|     102    |
+----+----------+------------+
```

### 3.2. DBMS de Documentos (Document DBMS)

Almacena la información en **documentos** semiestructurados, generalmente en formatos como **JSON**, **BSON** o **XML**. Cada documento puede tener una estructura propia, sin necesidad de que todos los documentos de una misma colección compartan exactamente los mismos campos.

- **Características distintivas**: esquema flexible (*schema-on-read* o *schemaless*), cada documento agrupa en un solo lugar la información que en un modelo relacional estaría repartida en varias tablas relacionadas, lo que facilita ciertos patrones de lectura a costa de mayor duplicación de datos.
- **Casos de uso típicos**: catálogos de productos con atributos variables, perfiles de usuario, contenido de aplicaciones donde la estructura de los datos cambia con frecuencia.
- **Ejemplos**: **MongoDB**, **CouchDB**, **Amazon DocumentDB**.

```json
{
  "_id": "u1001",
  "nombre": "Ana Torres",
  "direcciones": [
    { "tipo": "casa", "ciudad": "Bogotá" },
    { "tipo": "oficina", "ciudad": "Medellín" }
  ]
}
```

### 3.3. DBMS de Clave-Valor (Key-Value DBMS)

El modelo más simple de todos: almacena información como pares de **clave** y **valor**, donde el valor puede ser un dato simple o una estructura opaca para el motor (el DBMS no interpreta su contenido).

- **Características distintivas**: acceso extremadamente rápido mediante la clave (operaciones típicamente O(1)), ausencia de esquema, de relaciones y, en general, de capacidad de consulta por el contenido del valor.
- **Casos de uso típicos**: caché de aplicaciones, almacenamiento de sesiones de usuario, contadores y colas simples.
- **Ejemplos**: **Redis**, **Amazon DynamoDB** (que combina características de clave-valor y de documentos), **Riak**.

### 3.4. DBMS de Grafos (Graph DBMS)

Representa la información como **nodos** (entidades), **relaciones** (conexiones entre nodos, que pueden tener dirección y tipo) y **propiedades** (atributos tanto de nodos como de relaciones).

- **Características distintivas**: optimizado para **recorrer relaciones** de forma eficiente, incluso cuando son profundas o muy numerosas (por ejemplo, "amigos de amigos de amigos"); en un RDBMS, ese mismo recorrido requeriría múltiples operaciones de *join* costosas.
- **Casos de uso típicos**: redes sociales, sistemas de recomendación, detección de fraude (análisis de relaciones entre cuentas y transacciones), gestión de identidades y accesos.
- **Ejemplos**: **Neo4j**, **Amazon Neptune**, **ArangoDB**.

### 3.5. DBMS de Columna Ancha (Wide-Column / Column-Family DBMS)

Almacena los datos en **familias de columnas**, donde cada fila puede tener un conjunto distinto de columnas dentro de la misma familia. No debe confundirse con un almacenamiento **columnar** orientado a análisis (como el de muchos motores OLAP): el modelo de columna ancha es, ante todo, un modelo **distribuido** pensado para escribir y leer grandes volúmenes de datos con alta disponibilidad.

- **Características distintivas**: diseñado desde su concepción para la **distribución horizontal** entre muchos nodos, alta tolerancia a fallos, y escritura masiva; generalmente sacrifica garantías de consistencia inmediata a cambio de disponibilidad y escalabilidad (ver **teorema CAP** en la sección 5).
- **Casos de uso típicos**: registros de eventos a gran escala, series de datos de sensores distribuidos, sistemas de mensajería con alto volumen de escritura.
- **Ejemplos**: **Apache Cassandra**, **HBase**.

### 3.6. DBMS de Series de Tiempo (Time Series DBMS)

Especializado en almacenar y consultar datos asociados a una marca de tiempo (*timestamp*), optimizando operaciones típicas de este tipo de datos: agregaciones por ventanas de tiempo, compresión de series largas, y retención/expiración automática de datos antiguos.

- **Casos de uso típicos**: métricas de monitoreo de infraestructura, datos de sensores IoT, cotizaciones financieras.
- **Ejemplos**: **InfluxDB**, **TimescaleDB** (este último, en particular, es una extensión que añade capacidades de series de tiempo sobre PostgreSQL, un ejemplo de cómo un mismo motor relacional puede extenderse hacia otro modelo de datos).

### 3.7. DBMS Orientado a Objetos (OODBMS)

Almacena y gestiona la información como **objetos**, en una forma cercana a cómo se representan en lenguajes de programación orientados a objetos (con atributos, métodos y relaciones de herencia), evitando la necesidad de "traducir" entre objetos de la aplicación y filas de una tabla (un problema conocido como *object-relational impedance mismatch*).

- **Casos de uso típicos**: aplicaciones con modelos de dominio muy orientados a objetos y jerarquías de clases complejas.
- **Ejemplos**: **ObjectDB**, **GemStone/S**, **ZODB**, **Perst**, **db4o**.

### 3.8. DBMS Jerárquico (Hierarchical DBMS)

Organiza la información en una estructura de **árbol invertido**, donde cada registro hijo tiene exactamente **un** padre, lo que permite representar de forma natural relaciones de **uno a muchos**, pero no de **muchos a muchos** sin introducir redundancia.

- **Casos de uso típicos y ejemplos históricos y vigentes**:
  - **IBM IMS**: ampliamente utilizado en banca, telecomunicaciones y salud por su alto rendimiento en transacciones (OLTP) y su fiabilidad en sistemas heredados (*legacy*) que aún operan en producción.
  - **Windows Registry**: la base de datos interna de configuración de Windows, que estructura claves, subclaves y valores en forma de árbol.
  - **DNS (Domain Name System)**: el directorio de nombres de internet opera como un árbol global, con servidores raíz en la base y entradas individuales en las hojas.
  - **Active Directory y LDAP**: sistemas de directorio empresariales que organizan jerárquicamente usuarios, equipos y recursos.
  - **Sistemas de archivos** (como NTFS o HFS+): organizan directorios y archivos siguiendo una jerarquía estricta padre-hijo.

### 3.9. DBMS de Red (Network DBMS)

Generaliza el modelo jerárquico permitiendo que un registro (nodo) tenga **más de un padre**, mediante punteros que conectan registros entre sí, lo que sí permite representar relaciones de **muchos a muchos** de forma directa.

- **Casos de uso típicos y ejemplos históricos**:
  - **IDMS (Integrated Database Management System)**: muy utilizado en entornos *mainframe* y sistemas IBM z/OS para procesamiento de transacciones de alto volumen.
  - **IMS (Information Management System)**: desarrollado por IBM, fundamental históricamente en banca y finanzas.
  - **TurboIMAGE**: diseñado para sistemas HP 3000, orientado al procesamiento eficiente de datos empresariales.
  - **UNIDATA/UniVerse**: sistema multidimensional que combina estructuras de red con organización multidimensional, usado en manufactura y salud.
  - **Integrated Data Store (IDS)**: el sistema pionero, creado por **Charles Bachman**, que formalizó el modelo de red (trabajo que le hizo merecedor del premio Turing en 1973).

### 3.10. NewSQL

Familia de motores relacionales modernos que buscan combinar la **escalabilidad horizontal** y el alto rendimiento característicos de los motores NoSQL distribuidos con las **garantías ACID** y el lenguaje **SQL** propios de los RDBMS tradicionales.

- **Características distintivas**: distribución nativa de los datos entre múltiples nodos manteniendo consistencia transaccional fuerte, algo que los RDBMS tradicionales no fueron diseñados originalmente para resolver de forma nativa.
- **Ejemplos**: **CockroachDB**, **Google Spanner**, **VoltDB**, **NuoDB**, **SingleStore**, **TiDB**.

### 3.11. DBMS en Memoria (In-Memory DBMS)

Almacena y procesa los datos **principalmente en memoria RAM** en lugar de en disco, lo que permite una latencia de acceso mínima. Algunos de estos motores ofrecen persistencia opcional (volcando periódicamente a disco o registrando un log de cambios), pero su característica distintiva es que la ruta principal de lectura/escritura evita el acceso a almacenamiento persistente tradicional.

- **Casos de uso típicos**: caché de aplicaciones, procesamiento analítico de baja latencia, sistemas que requieren tiempos de respuesta en microsegundos o milisegundos muy bajos.
- **Ejemplos**: **Redis**, **SAP HANA**, **Apache Ignite**, **Aerospike**, **Oracle TimesTen**, **Amazon MemoryDB**, **Volt Active Data**.

### 3.12. Tabla resumen de la clasificación

| Tipo de DBMS | Modelo de datos | Ejemplos representativos |
|---|---|---|
| Relacional (RDBMS) | Tablas, filas y columnas; claves primarias/foráneas | PostgreSQL, Oracle Database, MySQL, SQL Server |
| Documentos | Documentos JSON/BSON/XML | MongoDB, CouchDB |
| Clave-valor | Pares clave → valor | Redis, DynamoDB |
| Grafos | Nodos, relaciones, propiedades | Neo4j, Amazon Neptune |
| Columna ancha | Familias de columnas distribuidas | Apache Cassandra, HBase |
| Series de tiempo | Datos indexados por timestamp | InfluxDB, TimescaleDB |
| Orientado a objetos | Objetos con atributos y herencia | ObjectDB, GemStone/S |
| Jerárquico | Árbol invertido, un padre por registro | IBM IMS, Windows Registry, DNS |
| Red | Grafo de punteros, varios padres por registro | IDMS, IMS, Integrated Data Store |
| NewSQL | Relacional distribuido con ACID y SQL | CockroachDB, Google Spanner |
| En memoria | Datos residentes principalmente en RAM | Redis, SAP HANA, Oracle TimesTen |

---

## 4. Funcionamiento interno: componentes comunes de un DBMS

Más allá de su modelo de datos, todo DBMS —con independencia del tipo— se construye internamente alrededor de un conjunto de responsabilidades que interactúan entre sí:

1. **Gestor de almacenamiento (*storage engine*)**: decide cómo se organizan físicamente los datos en archivos, páginas, bloques o estructuras distribuidas, y cómo se accede a ellos de forma eficiente (por ejemplo, mediante índices).
2. **Procesador de consultas (*query processor*)**: interpreta la solicitud recibida (una sentencia SQL, una operación sobre una clave, una consulta de grafo) y la traduce en una serie de operaciones concretas sobre el almacenamiento. En los motores relacionales, este componente incluye un **optimizador** que evalúa distintas estrategias de ejecución y elige la de menor costo estimado.
3. **Gestor de transacciones**: coordina las operaciones que deben tratarse como una unidad atómica, aplicando (según el motor y su configuración) las garantías ACID o un modelo de consistencia más flexible (ver sección 5).
4. **Gestor de concurrencia**: controla el acceso simultáneo de múltiples sesiones a los mismos datos, mediante bloqueos, control de versiones multiversión (MVCC) u otros mecanismos, evitando que las operaciones concurrentes produzcan resultados inconsistentes.
5. **Gestor de seguridad**: autentica a quien se conecta y autoriza únicamente las operaciones permitidas según sus privilegios.
6. **Gestor de recuperación**: mantiene los mecanismos (registros de transacciones, puntos de control, replicación) necesarios para devolver el sistema a un estado consistente tras un fallo.

La forma concreta en que cada tipo de DBMS implementa estos seis componentes varía enormemente: un RDBMS invierte un esfuerzo considerable en su optimizador de consultas y en garantizar ACID de forma estricta; un DBMS de columna ancha distribuido suele priorizar la disponibilidad y la tolerancia a particiones de red por encima de la consistencia inmediata, aceptando garantías más débiles (modelo **BASE**, descrito en la siguiente sección) a cambio de escalar de forma casi lineal entre muchos nodos.

---

## 5. Conceptos técnicos importantes

### 5.1. ACID vs. BASE

Estos dos conjuntos de garantías resumen las dos filosofías principales que adoptan los distintos tipos de DBMS frente a la consistencia de los datos:

- **ACID** (*Atomicity, Consistency, Isolation, Durability* — Atomicidad, Consistencia, Aislamiento, Durabilidad): el conjunto de garantías transaccionales clásico de los RDBMS. Prioriza la **corrección** de los datos en todo momento, incluso a costa de rendimiento o disponibilidad bajo ciertas condiciones de falla.
- **BASE** (*Basically Available, Soft state, Eventually consistent* — Básicamente disponible, estado flexible, consistencia eventual): un conjunto de garantías más relajado, adoptado por muchos motores NoSQL distribuidos. Prioriza que el sistema siga **disponible** y responda rápido, aceptando que, durante un breve periodo, distintas réplicas de un mismo dato puedan no estar sincronizadas, hasta que eventualmente converjan a un estado consistente.

### 5.2. Teorema CAP

El **teorema CAP** (*Consistency, Availability, Partition tolerance*) establece que, en un sistema de datos **distribuido**, no es posible garantizar simultáneamente las tres propiedades siguientes ante la presencia de una partición de red (una falla de comunicación entre nodos):

- **Consistency (Consistencia)**: todos los nodos ven los mismos datos al mismo tiempo.
- **Availability (Disponibilidad)**: todas las solicitudes reciben una respuesta, aunque no sea la más actualizada.
- **Partition tolerance (Tolerancia a particiones)**: el sistema sigue funcionando aunque se pierda la comunicación entre algunos de sus nodos.

Este teorema es la razón técnica de fondo por la que muchos motores NoSQL distribuidos (por ejemplo, de columna ancha) eligen deliberadamente priorizar **disponibilidad** sobre **consistencia** estricta cuando ocurre una partición de red, mientras que los motores relacionales tradicionales, al operar normalmente sobre una única instancia o un clúster fuertemente acoplado, priorizan la consistencia.

### 5.3. Esquema rígido (*schema-on-write*) vs. esquema flexible (*schema-on-read*)

- **Schema-on-write**: la estructura de los datos (tipos de columnas, restricciones) se define **antes** de insertar información, y el motor la valida en cada escritura. Es el enfoque típico de los RDBMS.
- **Schema-on-read**: los datos se almacenan sin una estructura rígida predefinida, y es la aplicación (o quien consulta los datos) quien interpreta su estructura **en el momento de leerlos**. Es el enfoque típico de los motores de documentos y de algunos motores de columna ancha.

### 5.4. Lenguajes y mecanismos de consulta por tipo de DBMS

No todos los tipos de DBMS se consultan con SQL. Cada familia suele definir su propio lenguaje o API, adaptado a su modelo de datos:

| Tipo de DBMS | Mecanismo de consulta típico |
|---|---|
| Relacional | **SQL** (estándar ISO/IEC 9075, con extensiones propias por motor) |
| Documentos | API/consulta propia del motor (por ejemplo, el lenguaje de consultas de MongoDB) |
| Clave-valor | Operaciones simples (`GET`, `SET`, `DELETE`) sobre una clave |
| Grafos | Lenguajes de consulta de grafos (por ejemplo, **Cypher** en Neo4j, **Gremlin**) |
| Columna ancha | Lenguajes propios inspirados en SQL (por ejemplo, **CQL** en Cassandra), con semántica distinta a la de un RDBMS |
| NewSQL | **SQL**, con extensiones para distribución y particionamiento |

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos muestran, para distintos tipos de DBMS, cómo se representa y consulta una misma idea de negocio (un cliente y sus compras). Son ejemplos explicativos, no ejercicios a ejecutar.

### 6.1. Modelo relacional (SQL)

```sql
SELECT c.nombre, p.producto, p.monto
FROM clientes c
JOIN pedidos p ON p.cliente_id = c.id
WHERE c.id = 101;
```

El dato de "cliente" y el de "pedido" están en tablas separadas, relacionadas mediante una clave foránea; para combinarlos se necesita una operación explícita de `JOIN`.

### 6.2. Modelo de documentos

```json
{
  "cliente_id": 101,
  "nombre": "Ana Torres",
  "pedidos": [
    { "producto": "Monitor", "monto": 350 },
    { "producto": "Teclado", "monto": 80 }
  ]
}
```

En este modelo, los pedidos del cliente ya están incluidos dentro del mismo documento: no se necesita una operación de combinación para obtenerlos juntos, a cambio de que esa información quede duplicada si el mismo producto aparece en documentos de distintos clientes.

### 6.3. Modelo de clave-valor

```text
GET sesion:usuario:101
→ "{ \"token\": \"abc123\", \"expira\": \"2026-12-07T23:00:00Z\" }"
```

El motor no interpreta el contenido del valor: simplemente lo almacena y lo devuelve asociado a su clave, de forma extremadamente rápida.

### 6.4. Modelo de grafos (lenguaje Cypher, ilustrativo)

```text
MATCH (c:Cliente {id: 101})-[:REALIZO]->(p:Pedido)
RETURN c.nombre, p.producto, p.monto;
```

La consulta expresa directamente la relación "un cliente realizó un pedido" como un recorrido entre nodos conectados, sin necesidad de una operación de combinación equivalente al `JOIN` relacional.

### 6.5. Modelo de columna ancha (CQL, ilustrativo)

```text
SELECT producto, monto
FROM pedidos_por_cliente
WHERE cliente_id = 101;
```

Aunque la sintaxis se parece a SQL, internamente el motor está optimizado para que esta consulta se resuelva leyendo datos ya agrupados físicamente por `cliente_id` en uno o pocos nodos del clúster distribuido, en lugar de recorrer una tabla relacional completa.

---

## 7. Enfoque profesional DBA

Un DBA en entornos empresariales no solo administra el motor que ya está instalado: con frecuencia participa en la **decisión de qué tipo de DBMS usar** para un problema determinado, y debe sostener esa decisión con criterios técnicos. Aspectos que debe analizar:

- **Naturaleza de los datos**: ¿son altamente estructurados y relacionados entre sí (favorece un modelo relacional), o son documentos con estructura variable, grafos de relaciones, o series temporales?
- **Volumen y velocidad de crecimiento**: un volumen que crecerá de forma sostenida y distribuida puede favorecer motores pensados para escalar horizontalmente (columna ancha, NewSQL) sobre un RDBMS tradicional de instancia única.
- **Requisitos de consistencia del negocio**: procesos financieros o de inventario que no toleran inconsistencias temporales requieren garantías ACID; otros escenarios (por ejemplo, contadores de "me gusta" en una red social) pueden tolerar consistencia eventual (BASE) a cambio de mayor disponibilidad y rendimiento.
- **Patrones de consulta esperados**: si las consultas típicas requieren recorrer relaciones profundas (redes, jerarquías de organización), un motor de grafos puede ser más adecuado que forzar ese recorrido mediante múltiples *joins* en un modelo relacional.
- **Costos y modelo de licenciamiento**: motores comerciales (como Oracle Database) tienen modelos de costos distintos a los de motores de código abierto (como PostgreSQL), lo cual influye en decisiones de arquitectura a largo plazo.
- **Escalabilidad requerida**: escalabilidad vertical (más recursos en un mismo servidor) frente a escalabilidad horizontal (más nodos), y qué tan nativamente soporta cada motor ese tipo de crecimiento.
- **Seguridad y cumplimiento normativo**: capacidades de auditoría, cifrado y control de acceso disponibles en cada motor, y si cumplen los requisitos regulatorios del sector.
- **Soporte del proveedor y madurez del ecosistema**: disponibilidad de soporte empresarial, documentación, comunidad y herramientas de administración.
- **Capacidad operativa propia del equipo**: administrar un motor distribuido de columna ancha o un motor de grafos requiere conocimientos distintos a los de administrar un RDBMS tradicional; introducir un nuevo tipo de DBMS implica también una curva de aprendizaje y nuevas responsabilidades operativas (backup, monitoreo, parches, optimización de consultas, planificación de capacidad) específicas de ese motor.

En la práctica, muchas arquitecturas empresariales modernas no eligen "un" tipo de DBMS, sino que combinan varios (persistencia poliglota), y el DBA debe ser capaz de justificar, administrar y mantener la coherencia de datos entre esos distintos motores.

---

## 8. Consideraciones técnicas

- **No existe un DBMS "mejor" en abstracto**: cada tipo de DBMS representa un conjunto de compromisos (consistencia vs. disponibilidad, flexibilidad de esquema vs. integridad garantizada, velocidad de lectura simple vs. capacidad de consulta compleja). La elección correcta depende del problema concreto, no de una jerarquía universal de calidad entre modelos.
- **Un RDBMS puede extenderse hacia otros modelos**: como se mencionó con TimescaleDB sobre PostgreSQL, varios RDBMS modernos ofrecen extensiones o tipos de datos que permiten cubrir parcialmente necesidades de otros modelos (JSON/JSONB en PostgreSQL y Oracle, por ejemplo, permiten almacenar datos semiestructurados dentro de un motor relacional). Esto no convierte automáticamente a un RDBMS en un motor documental completo, pero reduce en muchos casos la necesidad de introducir un motor adicional.
- **La clasificación no siempre es excluyente**: algunos motores combinan características de varias categorías (por ejemplo, DynamoDB se describe habitualmente como clave-valor, pero también admite documentos; PostgreSQL es relacional pero soporta tipos de datos documentales mediante `JSONB`). La clasificación es una guía conceptual, no una etiqueta rígida y única por producto.
- **Riesgo de sobreingeniería**: introducir un tipo de DBMS especializado (grafos, columna ancha, series de tiempo) sin una necesidad real claramente identificada añade complejidad operativa (nuevas herramientas, nuevas habilidades requeridas, nuevos puntos de falla) que puede no justificarse frente a simplemente modelar bien el problema en el motor relacional ya existente.
- **Los modelos jerárquico y de red son mayoritariamente heredados**: aunque siguen presentes en sistemas críticos de producción (banca, telecomunicaciones), rara vez se eligen para nuevos desarrollos; su relevancia actual para un DBA suele estar ligada al mantenimiento o la migración de sistemas heredados, no al diseño de arquitecturas nuevas.
- **La consistencia eventual tiene implicaciones de diseño para las aplicaciones**: adoptar un motor BASE no es una decisión que afecte solo a la base de datos; la aplicación debe diseñarse para tolerar, detectar o resolver ventanas temporales de inconsistencia, lo cual añade complejidad al desarrollo que debe sopesarse frente a la ganancia en disponibilidad y escalabilidad.

---

## 9. Resumen conceptual

- Un **DBMS** es el software que crea, administra, consulta, modifica y protege una **base de datos**; ambos conceptos son distintos y no deben usarse como sinónimos.
- Todo DBMS, independientemente de su tipo, cumple funciones comunes: almacenamiento, consulta/modificación, seguridad, concurrencia, integridad y recuperación, implementadas internamente mediante un gestor de almacenamiento, un procesador de consultas, un gestor de transacciones, un gestor de concurrencia, un gestor de seguridad y un gestor de recuperación.
- El criterio principal de clasificación de los DBMS es su **modelo de datos**: relacional, documental, clave-valor, grafos, columna ancha, series de tiempo, orientado a objetos, jerárquico, de red, NewSQL y en memoria, cada uno con sus propios ejemplos representativos (PostgreSQL y Oracle Database como motores relacionales, entre otros).
- Las garantías **ACID** y **BASE**, y el **teorema CAP**, explican por qué distintos tipos de DBMS hacen compromisos distintos entre consistencia, disponibilidad y tolerancia a fallos de red, especialmente en sistemas distribuidos.
- Elegir el tipo de DBMS adecuado es una decisión de arquitectura que un DBA debe poder sustentar considerando la naturaleza de los datos, el volumen, los requisitos de consistencia, los patrones de consulta, los costos, la escalabilidad, la seguridad y la capacidad operativa del equipo.
- En entornos empresariales modernos es común la **persistencia poliglota**: combinar varios tipos de DBMS dentro de una misma arquitectura, cada uno resolviendo la parte del problema para la que está mejor diseñado.

---

## Referencias y documentación oficial

- PostgreSQL — [Documentación oficial](https://www.postgresql.org/docs/)
- Oracle Database — [Documentation Library](https://docs.oracle.com/en/database/oracle/oracle-database/)
- MongoDB — [Documentación oficial](https://www.mongodb.com/docs/)
- Redis — [Documentación oficial](https://redis.io/docs/latest/)
- Neo4j — [Documentación oficial](https://neo4j.com/docs/)
- Apache Cassandra — [Documentación oficial](https://cassandra.apache.org/doc/latest/)
- Google Spanner — [Documentación oficial](https://cloud.google.com/spanner/docs)
- CockroachDB — [Documentación oficial](https://www.cockroachlabs.com/docs/)
