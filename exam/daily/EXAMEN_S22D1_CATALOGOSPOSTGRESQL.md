# Examen diario — Semana 22, Día 1: Catálogos PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 22, Día 1: *Catálogos PostgreSQL*), `FUNDAMENTALS/S22D1_CATALOGOS_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de consulta e inventario):**
  - Catálogos compartidos y por base; OID, tipos alias (`regclass`...) y `to_regclass`; `relfilenode`.
  - Catálogos principales (`pg_class`, `pg_namespace`, `pg_attribute`, `pg_type`, `pg_index`, `pg_constraint`, `pg_proc`, `pg_depend`, `pg_database`, `pg_authid`, `pg_extension`...).
  - Vistas del sistema; `information_schema` y sus límites; funciones de información (tamaños, definiciones, privilegios).
  - Cachés de catálogo e invalidación; `psql` como explorador (`ECHO_HIDDEN`); catálogos y seguridad.
  - Qué ocurre en los catálogos con un `CREATE TABLE`; dependencias y `DROP`.
  - Consultas de inventario habituales; buenas prácticas; comparación con el diccionario de Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vistas de estadísticas acumuladas → Semana 22, Día 2; sesiones → Día 3; conexiones → Día 4; jobs → Día 5.
  - Diccionario de Oracle y vistas dinámicas → Semana 23.
  - Mantenimiento, reindexación y bloat → Semana 24.
  - Internals (memory contexts, relcache) → Semana 27.
  - Replicación lógica (`pg_publication`) → Semana 45; particionamiento → Semana 68; extensiones → Semana 69.

---

## Sección teórica

1. Distingue catálogos compartidos y por base, con ejemplos. ¿Qué ve una conexión a la base `ventas` de la base `rrhh`?

2. ¿Qué es un OID y cómo se relacionan los catálogos? ¿Qué aportan `regclass` y `to_regclass`? ¿Por qué `relfilenode` puede diferir del OID?

3. Describe `pg_class`, `pg_attribute`, `pg_index`, `pg_constraint` y `pg_proc`, con sus columnas clave.

4. ¿Qué indica `pg_index.indisvalid = false` y cuál es su causa habitual?

5. Compara `information_schema` con los catálogos `pg_*`: ventajas, inconvenientes y uso recomendado.

6. Enumera funciones de información para tamaños, definiciones y privilegios.

7. Explica las cachés de catálogo y su invalidación. ¿Qué consecuencias tienen las bases con cientos de miles de tablas o particiones?

8. ¿Qué catálogos son legibles por cualquiera y cuáles están restringidos? ¿Por qué no deben incluirse secretos en el código de las funciones?

9. Explica los tipos de dependencia de `pg_depend` y qué ocurre con `DROP` con y sin `CASCADE`.

---

## Sección práctica

**Ejercicio 1. Inventario.** Indica qué catálogos o vistas combinarías para responder:

a) Tablas sin clave primaria.
b) Claves foráneas sin índice que las soporte.
c) Índices inválidos.
d) Índices duplicados.
e) Funciones `SECURITY DEFINER` sin `search_path` fijado.
f) Extensiones instaladas con versión anterior a la disponible.
g) Edad de congelamiento por base.

**Ejercicio 2. CREATE TABLE.** Se ejecuta `CREATE TABLE app.pedidos (id bigint PRIMARY KEY, cliente_id bigint REFERENCES app.clientes, total numeric(12,2))`.

a) ¿Qué filas se crean en `pg_class`?
b) ¿Qué se crea en `pg_type` y `pg_attribute` (incluidas las columnas de sistema)?
c) ¿Qué se registra en `pg_constraint`, `pg_index` y `pg_trigger`?
d) ¿Qué dependencias se registran?
e) ¿Qué consecuencia tiene que una aplicación cree y elimine miles de tablas temporales por hora?

**Ejercicio 3. Herramientas.** Analiza:

a) ¿Cómo descubrirías las consultas a los catálogos que ejecuta `\d+ app.pedidos`?
b) ¿Cómo obtendrías la definición de una vista, de un índice y de una función?
c) ¿Cómo obtendrías el tamaño total de una tabla, el de sus índices y el de la base, en formato legible?
d) ¿Cómo comprobarías si un rol puede leer una columna concreta?
e) ¿Cómo resolverías el nombre de una relación a partir de su OID?

**Ejercicio 4. Dependencias y seguridad.** Analiza:

a) `DROP TABLE app.clientes` falla. ¿Por qué y cómo verías qué depende de ella?
b) ¿Qué ocurre con un índice al eliminar su tabla y por qué?
c) ¿Qué tipo de dependencia tienen los objetos de una extensión?
d) Un desarrollador incluyó una contraseña en el código de una función. ¿Qué riesgo hay?
e) ¿Por qué nunca deben modificarse los catálogos directamente?

**Ejercicio 5. Comparación y buenas prácticas.** Analiza:

a) Compara los catálogos de PostgreSQL con el diccionario de Oracle en almacenamiento, interfaz, estándar, visibilidad e identificadores.
b) ¿Por qué conviene usar `regclass` en lugar de unir por nombre?
c) ¿Qué esquemas filtrarías en un inventario y por qué?
d) ¿Qué revisarías en tus consultas de catálogo al cambiar de versión mayor?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Compartidos en global (pg_database, pg_authid, pg_tablespace…); por base en base/<oid> (pg_class, pg_proc…). No ve las tablas de rrhh, pero sí roles y bases. |
| T2 | Identificador de 32 bits; las referencias son por OID. regclass convierte nombre↔OID con el esquema; to_regclass devuelve NULL si no existe. relfilenode cambia con reescrituras. |
| T3 | Relaciones (relname, relkind, relnamespace…); columnas (attnum, atttypid, attisdropped); índices (indisunique, indisprimary, indisvalid); restricciones (contype p/f/u/c/x/n); funciones (prokind, prosecdef, provolatile). |
| T4 | Índice inválido, normalmente por un CREATE INDEX CONCURRENTLY fallido. |
| T5 | Estándar, portable y estable, pero sin conceptos propios, filtrado por privilegios y lento con muchos objetos. pg_* para administración. |
| T6 | pg_relation_size/table/indexes/total/database_size, pg_size_pretty; pg_get_viewdef/indexdef/functiondef/constraintdef; has_*_privilege, pg_has_role, aclexplode. |
| T7 | syscache/catcache y relcache por proceso; un DDL envía invalidaciones que cada proceso procesa. Más memoria por conexión y planificación más cara. |
| T8 | Casi todos legibles; restringidos pg_authid, pg_statistic, pg_user_mapping. prosrc es visible para todos. |
| T9 | n (CASCADE necesario), a (se elimina con el objeto), i (interna), e (extensión), P/S (partición). Sin CASCADE falla y lista las dependencias. |
| P1 | a) pg_class + pg_constraint (contype p). b) pg_constraint (f) + pg_index sin índice que empiece por las columnas. c) pg_index.indisvalid. d) pg_index agrupado por indrelid, indkey, indclass y predicado. e) pg_proc.prosecdef + proconfig sin search_path. f) pg_extension vs pg_available_extensions. g) age(pg_database.datfrozenxid). |
| P2 | a) La tabla, el índice PK y TOAST con su índice si procede. b) El tipo compuesto y su array; columnas de usuario y de sistema (ctid, xmin, xmax, cmin, cmax, tableoid). c) PK y FK; el índice PK; disparadores internos de la FK. d) Con el esquema, tipos, tabla referenciada, propietario. e) Hinchazón de pg_class/pg_attribute/pg_type que también necesitan vacuum. |
| P3 | a) `\set ECHO_HIDDEN on` o `psql -E`. b) pg_get_viewdef, pg_get_indexdef, pg_get_functiondef. c) pg_size_pretty(pg_total_relation_size), pg_indexes_size, pg_database_size. d) has_column_privilege. e) `16391::regclass`. |
| P4 | a) Dependencias normales (FK, vistas): pg_depend/mensaje del DROP. b) Se elimina (dependencia automática). c) e (extensión). d) prosrc es visible para cualquiera. e) Corrupción lógica (allow_system_table_mods). |
| P5 | a) Tablas en pg_catalog frente a SYS; pg_* frente a DBA/ALL/USER; information_schema frente a no; casi todo visible frente a filtrado; OID/regclass frente a OBJECT_ID. b) Resuelve esquemas y comillas. c) pg_catalog, information_schema, pg_toast. d) Columnas renombradas o eliminadas. |
