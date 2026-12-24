# Examen diario — Semana 45, Día 2: Publications

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 45, Día 2: *Publications*), `FUNDAMENTALS/S45D2_PUBLICATIONS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y aplicación):**
  - Ámbito: tablas, esquemas o toda la base.
  - Operaciones publicadas.
  - Identidad de réplica: modos, requisitos y efecto en el publicador.
  - Filtros de filas y listas de columnas.
  - Tablas particionadas.
  - Modificación de publicaciones, permisos y catálogo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Opciones y estados de la suscripción → Semana 45, Día 3; cambios de esquema → Día 4; conflictos → Día 5.
  - Diseño del particionamiento → Semana 68; seguridad avanzada → Semanas 65 y 72.
  - Conceptos de replicación lógica (Semana 45, Día 1) se dan por conocidos.

---

## Sección teórica

1. Compara `FOR TABLE`, `FOR TABLES IN SCHEMA` y `FOR ALL TABLES` ante la creación de tablas nuevas.

2. ¿Qué registra cada modo de `REPLICA IDENTITY`: `DEFAULT`, `USING INDEX`, `FULL` y `NOTHING`?

3. ¿Por qué añadir una tabla a una publicación puede romper la aplicación del origen?

4. ¿Qué dos costes tiene `REPLICA IDENTITY FULL`?

5. ¿Por qué las columnas del filtro deben formar parte de la identidad si se publican `UPDATE` y `DELETE`?

6. ¿Qué efecto tiene no publicar `truncate`? Da un caso en el que convenga.

7. ¿Qué cambia `publish_via_partition_root`?

8. ¿Por qué una lista de columnas no sustituye al control de acceso?

9. ¿Basta con `ALTER PUBLICATION … ADD TABLE` para que el suscriptor reciba la tabla? Explica.

---

## Sección práctica

**Ejercicio 1. Elegir la identidad de réplica.** Indica la mejor opción:

a) Tabla con clave primaria.
b) Tabla sin clave primaria, con índice único sobre `(codigo, sede)`, ambas `NOT NULL`.
c) Igual que b), pero `sede` admite nulos.
d) Tabla de eventos sin clave, que solo recibe inserciones y se purga en el origen.
e) Tabla pequeña sin ninguna clave, con `UPDATE` ocasionales y sin posibilidad de cambiar su estructura.

**Ejercicio 2. Resolver un incidente.** Tras ejecutar `ALTER PUBLICATION pub_erp ADD TABLE app.logs`, la aplicación muestra:

```text
ERROR: cannot update table "logs" because it does not have a replica identity and publishes updates
```

a) ¿En qué servidor falla y por qué?
b) ¿Cuál es la acción más rápida para restablecer el servicio?
c) Propón dos soluciones permanentes.
d) ¿Fallan también los `INSERT`?
e) ¿Qué comprobación previa lo habría evitado? Indica qué catálogo consulta.

**Ejercicio 3. Seguir un filtro.** La publicación usa `WHERE (region = 'NORTE')` y publica todas las operaciones. Indica qué recibe el suscriptor:

a) `INSERT` de un pedido de `SUR`.
b) Un pedido pasa de `SUR` a `NORTE`.
c) Un pedido pasa de `NORTE` a `SUR`.
d) Cambia el importe de un pedido de `NORTE`.
e) Un pedido pasa de `SUR` a `OESTE`.
f) La suscripción recibe además otra publicación de la misma tabla sin filtro. ¿Qué filas llegan?

**Ejercicio 4. Escribir publicaciones.**

a) `productos` y `categorias`, sin propagar vaciados.
b) Todo el esquema `contabilidad`, incluidas las tablas futuras. ¿Qué privilegio exige?
c) `clientes` sin documento de identidad ni datos bancarios. ¿Qué columna no puede faltar?
d) Pedidos de `NORTE`, con las columnas mínimas y la identidad adecuada.
e) Una tabla particionada por mes hacia un destino sin particiones.
f) La consulta que muestra qué se publica realmente.

**Ejercicio 5. Diseñar y revisar.** Una empresa tiene una sola publicación `FOR ALL TABLES`, usada por informes, por una filial y por un proveedor externo.

a) Enumera tres problemas.
b) Propón un nuevo diseño.
c) Ordena los pasos para añadir `ventas.devoluciones`: refrescar, comprobar identidad, crear la tabla en el destino y añadirla a la publicación.
d) ¿Qué ocurre si se refresca antes de crear la tabla en el destino?
e) ¿Cuándo sí es adecuado `FOR ALL TABLES`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La primera no las incluye; las otras sí, aunque el suscriptor debe crearlas y refrescar. |
| T2 | Clave primaria; índice único elegido; fila antigua completa; nada. |
| T3 | Sin identidad válida, sus `UPDATE` y `DELETE` fallan en el publicador. |
| T4 | Más WAL y búsquedas costosas en el suscriptor. |
| T5 | Hay que evaluar el filtro sobre la fila antigua. |
| T6 | El vaciado no llega al destino: protege de accidentes o conserva historial. |
| T7 | Publica los cambios como si fueran de la tabla raíz. |
| T8 | Reduce datos enviados; el acceso depende de `pg_hba.conf`, roles y privilegios. |
| T9 | No: debe existir en el destino y ejecutarse `REFRESH PUBLICATION`. |
| P1 | a) `DEFAULT`. b) `USING INDEX`. c) Hacerla `NOT NULL`, si es posible; si no, clave primaria o `FULL`. d) Publicar solo `insert`. e) `FULL`. |
| P2 | a) En el publicador: el WAL no podría identificar la fila. b) Quitar la tabla de la publicación. c) Clave primaria, índice único o `FULL`; o publicación separada solo de inserciones. d) No. e) Tablas sin identidad utilizable: `pg_class.relreplident` y `pg_index`. |
| P3 | a) Nada. b) `INSERT`. c) `DELETE`. d) `UPDATE`. e) Nada. f) Todas. |
| P4 | a) `WITH (publish = 'insert, update, delete')`. b) `FOR TABLES IN SCHEMA`; superusuario. c) Lista de columnas; la clave primaria. d) Índice único con `id` y `region`, lista que los incluya y `WHERE`. e) `publish_via_partition_root = true`. f) `pg_publication_tables`. |
| P5 | a) Datos innecesarios o sensibles, tablas nuevas sin preparar y cambios que afectan a todos. b) Una publicación por consumidor, con listas explícitas, columnas o filtros. c) Identidad, crear en destino, añadir y refrescar. d) Error: la tabla no existe. e) Migraciones o actualizaciones completas. |
