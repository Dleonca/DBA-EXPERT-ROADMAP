# Examen diario — Semana 23, Día 1: Diccionario Oracle

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 23, Día 1: *Diccionario Oracle*), `FUNDAMENTALS/S23D1_DICCIONARIO_ORACLE.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de consulta, inventario y revisión):**
  - Tablas base (`OBJ$`, `TAB$`, `COL$`...) y por qué no se modifican.
  - Familias de vistas (`USER_`, `ALL_`, `DBA_`, `CDB_`) y privilegios necesarios.
  - Orientación (`DICTIONARY`, `DICT_COLUMNS`) y vistas principales por área.
  - El diccionario en una CDB (enlaces de metadatos y de datos, `CON_ID`, `ORACLE_MAINTAINED`).
  - Caché del diccionario (`V$ROWCACHE`), SQL recursivo y contención.
  - Validez de los objetos y recompilación (`utlrp.sql`, `UTL_RECOMP`).
  - Qué ocurre en el diccionario con un `CREATE TABLE`; `DBMS_METADATA`; estadísticas del diccionario y de objetos fijos.
  - Consultas de inventario; buenas prácticas; comparación con los catálogos de PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vistas dinámicas `V$` → Semana 23, Día 2; AWR (`DBA_HIST_*`) → Día 3; ASH → Día 4; Scheduler → Día 5.
  - Mantenimiento de Oracle, segmentos y estadísticas en operación → Semana 25.
  - *Shared pool* en profundidad → Semana 31.
  - Data Pump → Semana 64; *Edition-Based Redefinition* en práctica → Semana 71.

---

## Sección teórica

1. ¿Qué son las tablas base del diccionario, a quién pertenecen y dónde se almacenan? ¿Por qué nunca deben modificarse directamente?

2. Compara las familias `USER_`, `ALL_`, `DBA_` y `CDB_`. ¿Por qué una aplicación que consulta `ALL_TABLES` puede obtener resultados distintos según el usuario?

3. ¿Cómo localizarías una vista del diccionario cuyo nombre no recuerdas, y el significado de sus columnas?

4. Explica los enlaces de metadatos y de datos en una CDB. ¿Cómo se construyen las vistas `CDB_`?

5. ¿Qué es la caché de filas del diccionario y por qué es necesaria? ¿Qué es el SQL recursivo?

6. ¿Cuándo pasa un objeto a `INVALID`? ¿Qué aportan las dependencias de grano fino y qué ocurre cuando alguien usa un objeto inválido?

7. Describe qué ocurre en el diccionario al ejecutar un `CREATE TABLE`. ¿Qué implica para la transacción en curso?

8. Explica `GET_DDL`, `GET_DEPENDENT_DDL`, `GET_GRANTED_DDL` y `SET_TRANSFORM_PARAM` de `DBMS_METADATA`.

9. Distingue las estadísticas del diccionario y las de objetos fijos. ¿Por qué las segundas deben recogerse con una carga representativa?

---

## Sección práctica

**Ejercicio 1. Inventario.** Indica las vistas y el criterio para responder:

a) Objetos inválidos y sus errores de compilación.
b) Tablas de aplicación sin clave primaria, excluyendo las de Oracle.
c) Claves foráneas sin índice que las soporte.
d) Índices inutilizables, incluidos los particionados.
e) Restricciones deshabilitadas o no validadas.
f) Objetos cuya estructura cambió en los últimos dos días.
g) Componentes con problemas y parches SQL aplicados.

**Ejercicio 2. Diagnóstico.** Indica la causa probable y la acción:

a) Tras un despliegue aparecen 340 objetos inválidos.
b) Las consultas de la herramienta de monitoreo sobre `V$` tardan 40 segundos desde la última actualización de versión.
c) Hay contención en `dc_sequences` durante las cargas masivas.
d) Se observan esperas `row cache lock` en un sistema que crea y elimina usuarios continuamente.
e) Un usuario recibe `ORA-04063` al ejecutar un paquete.
f) Un *script* de inventario ejecutado desde una PDB con vistas `CDB_` solo devuelve datos de esa PDB.

**Ejercicio 3. Permisos y seguridad.** Analiza:

a) ¿Qué concederías a una cuenta de monitoreo para leer las vistas `DBA_` y por qué no el rol `DBA`?
b) Un desarrollador propone corregir un dato con `UPDATE sys.obj$ ...`. ¿Qué le respondes?
c) ¿Con qué usuario y desde qué contenedor consultarías las tablas de todas las PDB?
d) ¿Qué vista es relevante ante una auditoría de licencias y por qué?

**Ejercicio 4. Documentar y reproducir un objeto.** Hay que recrear en otro entorno la tabla `VENTAS.PEDIDO` con sus índices, disparadores y privilegios.

a) ¿Qué funciones de `DBMS_METADATA` usarías y para qué parte cada una?
b) ¿Cómo evitarías que el DDL incluya los atributos de almacenamiento del origen?
c) ¿Cómo obtendrías los privilegios y roles de un usuario?
d) ¿Por qué este método es preferible a reconstruir el DDL a partir de `DBA_TABLES` y `DBA_TAB_COLUMNS`?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Tablas base y su uso directo.
b) Interfaz recomendada y visibilidad según privilegios.
c) Generación de DDL.
d) El concepto de objeto inválido.
e) Información sobre componentes y parches.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tablas internas de `SYS` en el tablespace `SYSTEM`, normalizadas y crípticas. Solo se cambian mediante DDL y paquetes de Oracle: tocarlas puede corromper la base y deja sin soporte. |
| T2 | Propios; accesibles; todos los de la base o PDB; todos los contenedores con `CON_ID`. `ALL_` depende de los privilegios de quien consulta. |
| T3 | `DICTIONARY` (filtrando por nombre o comentario) y `DICT_COLUMNS`; la *Database Reference*. |
| T4 | Metadatos: el código de Oracle se guarda una vez en la raíz y las PDB apuntan a él; datos: algunas vistas muestran datos de la raíz. Las `CDB_` consultan las `DBA_` de cada contenedor. |
| T5 | Área de la *shared pool* con filas del diccionario recientes; sin ella cada análisis provocaría lecturas. SQL recursivo: consultas internas de Oracle al diccionario. |
| T6 | Al cambiar un objeto referenciado. Grano fino: solo se invalidan los afectados por el cambio concreto. Se recompila al usarse; si falla, error (`ORA-04063`, `ORA-06508`). |
| T7 | Comprueba privilegios y cuota, inserta filas en las tablas base en una transacción recursiva, invalida entradas de caché y confirma. `COMMIT` implícito antes y después: confirma el trabajo pendiente. |
| T8 | DDL de un objeto; de sus dependientes (índices, disparadores, comentarios, privilegios); privilegios y roles de un usuario; ajuste del formato de salida. |
| T9 | Diccionario: tablas de `SYS` y esquemas de Oracle (`GATHER_DICTIONARY_STATS`). Objetos fijos: tablas `X$` (`GATHER_FIXED_OBJECTS_STATS`), que reflejan memoria: sin carga no representan la realidad. |
| P1 | a) `DBA_OBJECTS` con `STATUS='INVALID'` y `DBA_ERRORS`. b) `DBA_TABLES` sin fila `P` en `DBA_CONSTRAINTS`, filtrando esquemas `ORACLE_MAINTAINED`. c) `DBA_CONSTRAINTS` (`R`), `DBA_CONS_COLUMNS` y `DBA_IND_COLUMNS`. d) `STATUS='UNUSABLE'` en `DBA_INDEXES` y `DBA_IND_PARTITIONS`. e) `STATUS` y `VALIDATED` de `DBA_CONSTRAINTS`. f) `DBA_OBJECTS.LAST_DDL_TIME`. g) `DBA_REGISTRY` y `DBA_REGISTRY_SQLPATCH`. |
| P2 | a) Cambios en objetos referenciados: recompilar con `utlrp.sql`/`UTL_RECOMP` y revisar los que sigan inválidos. b) Estadísticas de objetos fijos ausentes u obsoletas: recogerlas con carga. c) Secuencias sin `CACHE`: aumentarla. d) DDL y gestión de usuarios masivos: rediseñar. e) Objeto inválido que no recompila: `DBA_ERRORS`. f) Comportamiento esperado: ejecutarlo desde la raíz con un usuario común. |
| P3 | a) `SELECT_CATALOG_ROLE` o `SELECT ANY DICTIONARY` (mínimo privilegio). b) Nunca: riesgo de corrupción y pérdida de soporte; usar DDL o Soporte. c) Usuario común con privilegios desde `CDB$ROOT`, vistas `CDB_`. d) `DBA_FEATURE_USAGE_STATISTICS`: registra las funcionalidades usadas. |
| P4 | a) `GET_DDL` para la tabla y `GET_DEPENDENT_DDL` para índices, disparadores, comentarios y privilegios sobre el objeto. b) `SET_TRANSFORM_PARAM`. c) `GET_GRANTED_DDL`. d) DDL completo y fiable, la misma API que usa Data Pump. |
| P5 | a) Internas y no consultables directamente frente a documentadas y consultables. b) Familias filtradas por privilegios frente a `pg_*`/`information_schema`, casi todo visible. c) `DBMS_METADATA` frente a `pg_dump --schema-only` y `pg_get_*def`. d) Existe con recompilación frente a dependencias que impiden el cambio o errores en ejecución. e) `DBA_REGISTRY*` frente a `version()` y `pg_extension`. |
