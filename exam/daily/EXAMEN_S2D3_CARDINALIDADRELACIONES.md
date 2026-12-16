# Examen diario — Semana 2, Día 3: Cardinalidad y relaciones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 2, Día 3: *Cardinalidad y relaciones*), `FUNDAMENTALS/S2D3_CARDINALIDAD_RELACIONES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a nivel conceptual. Se cubren la verificación de claves foráneas, la verificación inmediata frente a diferida, la ausencia de `ON UPDATE` en Oracle y las consecuencias de no indexar las claves foráneas en cada motor.
- **Temas incluidos (nivel conceptual e introductorio):**
  - Cardinalidad 1:1, 1:N y N:M; grado unario, binario y ternario; participación (mín., máx.).
  - Dónde colocar la clave foránea en 1:1 y en 1:N; entidad asociativa para N:M.
  - Relaciones recursivas y ternarias, y las reglas sistemáticas de transformación.
  - Qué verifica el motor con una clave foránea; verificación inmediata frente a `DEFERRABLE`, a nivel de propósito.
  - Integridad referencial, acciones referenciales y la diferencia `ON UPDATE` entre motores.
  - Riesgo operativo de `CASCADE`.
  - Índices sobre claves foráneas como responsabilidad del DBA (por qué y con qué consecuencias).
  - Lectura de los ejemplos ilustrativos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Superclave, estados de las restricciones y `DEFERRABLE` en detalle → Semana 2, Día 4.
  - Normalización → Semana 2, Día 5.
  - DDL y restricciones en la práctica → Semana 4 (Mes 1).
  - Consultas recursivas (`WITH RECURSIVE`, `CONNECT BY`) → Semana 6, Día 3 (Mes 2).
  - Triggers para propagar cambios en Oracle → Semana 8, Día 5 (Mes 2).
  - Bloqueos y deadlocks → Semana 11, Día 5 (Mes 3).
  - Diseño de índices → Semana 35 (Mes 9).
  - No se pide escribir DDL ni consultas.

---

## Sección teórica

1. Explica la diferencia entre **cardinalidad** y **grado** de una relación. Pon un ejemplo de relación de cada grado.

2. ¿Por qué dos relaciones con la misma cardinalidad 1:N pueden traducirse en restricciones físicas distintas? Relaciónalo con la participación mínima.

3. Explica la regla de ubicación de la clave foránea en una relación 1:N y su razón estructural.

4. En una relación 1:1, ¿qué criterio guía la elección de la tabla que lleva la clave foránea? ¿Qué restricción adicional la hace estrictamente 1:1? ¿Cuándo convendría fusionar ambas entidades en una sola tabla?

5. ¿Por qué una relación ternaria no siempre puede descomponerse en tres relaciones binarias sin perder información?

6. Describe qué verifica el motor al insertar en la tabla hija y al eliminar en la tabla padre cuando existe una clave foránea.

7. Explica para qué sirve diferir la verificación de una restricción hasta el `COMMIT`. Pon un ejemplo de escenario que lo requiera.

8. Explica la diferencia entre PostgreSQL y Oracle en cuanto a `ON UPDATE` en las claves foráneas, y qué alternativas de diseño propone el material para Oracle.

9. ¿Por qué declarar una clave foránea no crea automáticamente un índice? Explica la consecuencia particular que tiene en Oracle la ausencia de ese índice.

---

## Sección práctica

**Ejercicio 1. Cardinalidad, participación y grado.** Para cada relación, indica la cardinalidad, la participación (mín., máx.) de cada lado y el grado:

a) Un vehículo tiene, como máximo, una póliza de seguro vigente, y cada póliza cubre un único vehículo; puede haber vehículos sin póliza.
b) Un autor escribe varios libros y un libro puede tener varios autores.
c) Una categoría puede tener subcategorías, que también son categorías.
d) Un médico prescribe un medicamento a un paciente con una dosis concreta para esa combinación.
e) Un departamento tiene uno o más empleados, y cada empleado pertenece a un solo departamento.

**Ejercicio 2. Transformar al modelo relacional.** Para cada relación del Ejercicio 1, describe la transformación según las reglas sistemáticas del material: dónde va la clave foránea o qué tabla asociativa se crea, qué clave primaria tendría, y si la clave foránea admitiría `NULL` o necesitaría `UNIQUE`.

**Ejercicio 3. Leer un esquema heredado.** Infiere la cardinalidad de cada relación a partir de estas descripciones de restricciones:

a) `empleado.id_jefe` es una clave foránea hacia `empleado.id_empleado` y admite `NULL`.
b) `licencia.id_conductor` es una clave foránea hacia `conductor` y tiene una restricción `UNIQUE`.
c) `inscripcion(id_alumno, id_taller)` tiene una clave primaria compuesta por ambas columnas, y cada una es clave foránea.
d) `factura.id_cliente` es una clave foránea `NOT NULL` sin `UNIQUE`.

**Ejercicio 4. Acciones referenciales y riesgos.** Una base de datos tiene esta cadena de dependencias, todas con `ON DELETE CASCADE`:

`cliente` → `pedido` → `linea_pedido` → `devolucion`

a) Describe qué ocurre al eliminar un cliente y por qué el material lo considera un riesgo operativo.
b) Propón para cada eslabón la acción referencial que reflejaría mejor una regla de negocio razonable, y justifícalo.
c) El sistema se migrará de PostgreSQL a Oracle y usa `ON UPDATE CASCADE` sobre la clave primaria de `cliente`, que es su número de documento. Explica el problema y qué alternativa propondrías.

**Ejercicio 5. Índices y concurrencia.** En una base Oracle con alta concurrencia, los usuarios reportan bloqueos cuando se eliminan productos descatalogados, y la tabla `linea_pedido` queda bloqueada completa durante esas operaciones. La columna `linea_pedido.id_producto` es una clave foránea sin índice.

a) Explica la causa según el material.
b) ¿Qué recomendación haría el DBA y por qué es una responsabilidad suya y no algo automático?
c) Explica qué impacto tendría la misma ausencia de índice en PostgreSQL.
*(No se pide escribir la sentencia de creación del índice.)*

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cardinalidad = cuántas instancias; grado = cuántas entidades distintas. Unaria (empleado supervisa a empleado), binaria (cliente–pedido), ternaria (proveedor–producto–proyecto). |
| T2 | La cardinalidad no indica obligatoriedad; la participación mínima del lado con la clave foránea decide `NOT NULL` o `NULL`. |
| T3 | La clave primaria del lado "uno" va como clave foránea en el lado "muchos", porque una columna guarda un solo valor por fila. |
| T4 | Va en el lado que depende del otro para existir, con `UNIQUE`. Conviene fusionar si ambos lados son (1,1) y no hay razón funcional, de seguridad o de frecuencia de acceso para separarlos. |
| T5 | Cada combinación de las tres entidades es un hecho propio (por ejemplo, la cantidad), que se pierde al separar en asociaciones independientes. |
| T6 | Hija: el valor debe existir en el padre o la operación se rechaza. Padre: comprueba si hay hijos y aplica la acción referencial. Requiere localizar filas, lo que depende de los índices. |
| T7 | Diferir hasta el `COMMIT` permite, por ejemplo, insertar dos filas que se referencian mutuamente. Ambos motores lo permiten con `DEFERRABLE`. No se exige sintaxis detallada. |
| T8 | PostgreSQL admite acciones `ON UPDATE`; Oracle solo `ON DELETE`. Alternativas: claves sustitutas estables o triggers si es imprescindible. |
| T9 | Solo la PK y `UNIQUE` crean índice automáticamente. En Oracle, sin índice en la clave foránea, una eliminación en el padre puede bloquear la tabla hija completa. |
| P1 | a) 1:1, vehículo (0,1) y póliza (1,1), binaria. b) N:M, binaria. c) 1:N recursiva (unaria). d) Ternaria. e) 1:N, departamento (1,N) y empleado (1,1), binaria. |
| P2 | a) Clave foránea en póliza, `UNIQUE` y `NOT NULL`. b) Tabla asociativa autor–libro con PK compuesta. c) Clave foránea autorreferenciada que admite `NULL`. d) Tabla asociativa con tres claves foráneas, PK compuesta y atributo dosis. e) Clave foránea `NOT NULL` en empleado (el mínimo de 1 empleado por departamento no se garantiza solo con la clave foránea). |
| P3 | a) 1:N recursiva; b) 1:1; c) N:M resuelta con tabla asociativa; d) 1:N con participación obligatoria del lado factura. |
| P4a | Elimina en cadena pedidos, líneas y devoluciones, con un volumen mayor del esperado, de forma silenciosa. |
| P4b | Propuesta coherente, por ejemplo `RESTRICT` cliente→pedido, `CASCADE` pedido→línea (las líneas no tienen sentido solas) y `RESTRICT` línea→devolución, justificada con el negocio. |
| P4c | Oracle no tiene `ON UPDATE`. Usar una clave sustituta estable con `UNIQUE` sobre el documento, o un trigger como último recurso. |
| P5a | Sin índice en la clave foránea del hijo, Oracle bloquea la tabla hija completa para verificar que no queden huérfanos. |
| P5b | Indexar explícitamente la clave foránea: el motor no lo hace solo y es una práctica recomendada de forma consistente en Oracle. |
| P5c | En PostgreSQL afecta sobre todo al rendimiento de los *joins* y a la verificación al borrar del padre (recorrido de la tabla hija), sin el mismo patrón de bloqueo de tabla completa. |
