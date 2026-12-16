# Examen diario — Semana 1, Día 2: Tipos de DBMS

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 1, Día 2: *Tipos de DBMS*), `FUNDAMENTALS/S1D2_DBMS_TYPES.md`.
- **Motores involucrados:** el tema es transversal. PostgreSQL y Oracle Database solo aparecen como ejemplos de RDBMS, junto con las particularidades que menciona el material (objeto-relacional en PostgreSQL; CDB/PDB, SGA y redo logs en Oracle) a nivel de mención. No se evalúa la administración de ninguno de los dos.
- **Temas incluidos (nivel conceptual e introductorio):**
  - Diferencia entre base de datos y DBMS.
  - Funciones comunes de todo DBMS y flujo de una solicitud.
  - El modelo de datos como criterio de clasificación.
  - Las 11 familias del material (relacional, documentos, clave-valor, grafos, columna ancha, series de tiempo, orientado a objetos, jerárquico, red, NewSQL, en memoria), con sus características, casos de uso y ejemplos representativos.
  - Componentes internos comunes, descritos como responsabilidades: almacenamiento, procesador de consultas, transacciones, concurrencia, seguridad y recuperación.
  - ACID frente a BASE y el teorema CAP, a nivel de definición y de compromiso.
  - *Schema-on-write* frente a *schema-on-read*.
  - Mecanismos de consulta por familia (SQL, `GET`/`SET`/`DELETE`, Cypher, CQL), solo para reconocerlos.
  - Criterios profesionales de elección de un DBMS, persistencia políglota y riesgo de sobreingeniería.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arquitectura cliente-servidor → Semana 1, Día 3.
  - OLTP y OLAP, y almacenamiento columnar analítico → Semana 1, Día 4; Semana 66 (Mes 17).
  - Arquitectura interna de PostgreSQL y Oracle (SGA, redo, CDB/PDB, instancia frente a base de datos, procesos y memoria) → Semana 3 (Mes 1); Semanas 18–20 (Mes 5).
  - Diseño relacional (modelo ER, claves, normalización) → Semana 2 (Mes 1).
  - Transacciones, ACID en profundidad, MVCC, aislamiento y bloqueos → Semana 4, Día 5; Semana 11 (Mes 3).
  - Optimizador y planes de ejecución → Semanas 13, 32, 36 y 37.
  - Sistemas distribuidos, consistencia, disponibilidad, particionamiento, sharding y consenso (CAP aplicado) → Semanas 67–68 (Mes 17).
  - JSONB, búsqueda de texto completo y extensiones de PostgreSQL (incluida TimescaleDB) → Semana 69 (Mes 17).
  - Opciones analíticas e in-memory de Oracle → Semana 66 (Mes 17).
  - Sintaxis de MongoDB, Redis, Cypher, Gremlin o CQL: solo se piden para reconocerlas, nunca para escribirlas.

---

## Sección teórica

1. Explica la diferencia entre **base de datos** y **DBMS**. ¿Por qué usar ambos términos como sinónimos lleva a errores en una conversación técnica con un equipo de desarrollo?

2. Enumera las funciones comunes a todo DBMS según el material. Elige dos y explica qué problema concreto tendría una aplicación que tuviera que implementarlas por sí misma.

3. Describe el flujo de una solicitud desde la aplicación hasta el DBMS y de vuelta. ¿Por qué el hecho de que la aplicación nunca acceda directamente a los archivos físicos permite optimizar, proteger la integridad y coordinar la concurrencia?

4. ¿Por qué el material afirma que la clasificación de los DBMS es, en esencia, una clasificación de **modelos de datos**? Menciona tres aspectos que el modelo de datos determina.

5. Explica la diferencia entre **ACID** y **BASE**. Pon un ejemplo de negocio que exija ACID y otro que pueda tolerar BASE, y justifica cada uno.

6. Según el **teorema CAP**, ¿qué no se puede garantizar a la vez en un sistema distribuido ante una partición de red? ¿Por qué muchos motores de columna ancha priorizan la disponibilidad, mientras que los relacionales tradicionales priorizan la consistencia?

7. Explica la diferencia entre ***schema-on-write*** y ***schema-on-read***. ¿Qué responsabilidad se traslada a la aplicación en el segundo enfoque?

8. El material distingue el modelo de **columna ancha** del almacenamiento **columnar** orientado a análisis. Explica la diferencia según lo descrito en el documento. *(No se pide profundizar en el almacenamiento columnar analítico, que se estudia en semanas posteriores.)*

9. ¿Por qué los modelos **jerárquico** y **de red** se consideran mayoritariamente heredados? ¿En qué situación profesional sigue siendo relevante que un DBA los conozca?

---

## Sección práctica

**Ejercicio 1. Clasificación por modelo de datos.** Para cada descripción, indica a qué familia de DBMS corresponde y qué característica del material te permite identificarla:

a) Cada registro hijo tiene exactamente un padre y la estructura es un árbol invertido.
b) Los registros se conectan por punteros y un registro puede tener más de un padre.
c) Los datos se almacenan como documentos JSON y cada documento de una colección puede tener campos distintos.
d) El motor guarda un valor opaco asociado a una clave y no interpreta su contenido.
e) Motor relacional distribuido entre muchos nodos que mantiene ACID y se consulta con SQL.
f) La ruta principal de lectura y escritura evita el almacenamiento persistente; la persistencia es opcional.
g) La información se representa como nodos, relaciones con dirección y tipo, y propiedades.

**Ejercicio 2. Reconocer el modelo por su consulta.** Observa estos fragmentos, del mismo nivel que los ejemplos ilustrativos del material:

```text
(1) GET carrito:usuario:2045
(2) MATCH (a:Cuenta)-[:TRANSFIRIO_A]->(b:Cuenta) RETURN a, b;
(3) SELECT lectura, valor FROM lecturas_por_sensor WHERE sensor_id = 77;
```

a) Indica a qué familia de DBMS corresponde cada fragmento y qué mecanismo de consulta representa.
b) El fragmento (3) se parece a SQL. Explica por qué, según el material, eso no significa que el motor se comporte como un RDBMS.
*(No se pide escribir consultas en ninguno de estos lenguajes.)*

**Ejercicio 3. Elegir y justificar.** Una cadena de tiendas necesita resolver cuatro necesidades. Para cada una, propón el tipo de DBMS más adecuado y justifícalo con al menos dos criterios del enfoque profesional del material (naturaleza de los datos, volumen, consistencia, patrones de consulta, escalabilidad, capacidad operativa del equipo, etc.):

a) Registro de ventas, pagos e inventario, donde no se tolera ninguna inconsistencia.
b) Sesiones de los usuarios de la tienda en línea, con lecturas por identificador de sesión y tiempos de respuesta muy bajos.
c) Detección de fraude analizando relaciones entre cuentas, tarjetas y dispositivos a varios niveles de profundidad.
d) Métricas de los servidores de la plataforma, con agregaciones por intervalos y borrado automático de datos antiguos.

Con tus respuestas, explica si esta empresa estaría aplicando **persistencia políglota** y qué responsabilidades nuevas asumiría el equipo DBA por ello.

**Ejercicio 4. Detectar sobreingeniería.** Un desarrollador propone añadir MongoDB a una aplicación que ya usa PostgreSQL, con el único argumento de que "los productos tienen algunos atributos variables". La aplicación es pequeña y el equipo solo tiene experiencia en PostgreSQL.

a) ¿Qué riesgo describe el material para esta situación?
b) ¿Qué alternativa menciona el material dentro del propio motor relacional? Explica por qué eso no convierte a PostgreSQL en un motor documental completo.
c) ¿Qué información adicional necesitarías para cambiar tu recomendación?

**Ejercicio 5. Clasificación no excluyente.** Explica por qué cada producto no encaja en una única categoría, según el material:

a) Amazon DynamoDB.
b) PostgreSQL con TimescaleDB.
c) Redis.

*(No se pide instalar ni configurar extensiones; eso corresponde a semanas posteriores.)*

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Base de datos = conjunto de datos organizado según un modelo; DBMS = software que la crea, administra y da acceso. El error debe ser plausible (por ejemplo, confundir "migrar la base" con "cambiar de motor", o "la base está caída" con "el motor no responde"). |
| T2 | Nombra las seis funciones (almacenamiento, consulta/modificación, seguridad, concurrencia, integridad, backup/recuperación). Las consecuencias deben estar ligadas a la función elegida (por ejemplo, sin concurrencia hay escrituras simultáneas inconsistentes; sin integridad la aplicación tendría que validar todo por sí misma). |
| T3 | Cinco pasos: solicitud, verificación de permisos, interpretación y procesamiento (en relacional: análisis, optimización, plan), ejecución, respuesta. Relaciona la indirección con optimizar, proteger y coordinar de forma transparente. |
| T4 | El modelo es la forma lógica de organizar y relacionar la información. Determina qué consultas se expresan de forma natural y eficiente, qué garantías de consistencia ofrece por defecto y a qué carga se adapta mejor. |
| T5 | ACID prioriza la corrección; BASE prioriza la disponibilidad con consistencia eventual. Ejemplos coherentes, como transferencias o inventario para ACID y contadores de "me gusta" para BASE, con una justificación basada en la tolerancia a inconsistencias temporales. |
| T6 | No se pueden garantizar a la vez consistencia, disponibilidad y tolerancia a particiones ante una partición. Columna ancha = distribuida y orientada a disponibilidad; relacional = instancia única o clúster fuertemente acoplado, por lo que prioriza la consistencia. |
| T7 | En *schema-on-write* el esquema se define antes y se valida en cada escritura. En *schema-on-read* la estructura se interpreta al leer, y la aplicación asume interpretar y validar los datos. |
| T8 | Columna ancha = modelo distribuido con familias de columnas por fila, pensado para escritura masiva y alta disponibilidad. Columnar analítico = almacenamiento orientado a análisis (OLAP). No debe desarrollar el columnar más allá de esta distinción. |
| T9 | Rara vez se eligen para desarrollos nuevos, pero siguen en sistemas críticos de banca y telecomunicaciones. Su relevancia está en el mantenimiento o la migración de sistemas heredados. |
| P1 | a) Jerárquico; b) red; c) documentos; d) clave-valor; e) NewSQL; f) en memoria; g) grafos. Cada una con la característica distintiva del material, no solo el nombre. |
| P2a | (1) Clave-valor, con operaciones simples sobre una clave. (2) Grafos, con un lenguaje de consulta de grafos tipo Cypher. (3) Columna ancha, con un lenguaje propio inspirado en SQL tipo CQL. |
| P2b | La sintaxis se parece a SQL, pero la semántica es distinta: los datos están agrupados físicamente por la clave de partición en pocos nodos del clúster, no en una tabla relacional completa. |
| P3 | a) Relacional (ACID, integridad, datos estructurados y relacionados). b) Clave-valor o en memoria (acceso por clave, latencia mínima). c) Grafos (recorridos profundos que en relacional exigirían múltiples *joins*). d) Series de tiempo (agregación por ventanas, compresión, retención automática). La persistencia políglota debe reconocerse, junto con sus costes: nuevas herramientas y habilidades, backup, monitoreo, parches, optimización y capacidad para cada motor, y coherencia de datos entre motores. |
| P4a | Riesgo de sobreingeniería: complejidad operativa sin una necesidad real claramente identificada. |
| P4b | Tipos documentales dentro del RDBMS (JSON/JSONB). Reduce la necesidad de un motor adicional, pero no lo convierte en un motor documental completo. |
| P4c | Datos que podrían cambiar la decisión: volumen y crecimiento, variabilidad real del esquema, patrones de consulta, necesidades de escalabilidad horizontal y capacidad del equipo para operar otro motor. |
| P5 | a) DynamoDB es clave-valor y también admite documentos. b) PostgreSQL es relacional y TimescaleDB añade capacidades de series de tiempo sobre él. c) Redis aparece como clave-valor y como motor en memoria. Debe concluir que la clasificación es una guía conceptual, no una etiqueta rígida. |
