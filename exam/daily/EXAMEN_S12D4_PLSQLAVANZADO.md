# Examen diario — Semana 12, Día 4: PL/SQL avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 12, Día 4: *PL/SQL avanzado*), `FUNDAMENTALS/S12D4_PLSQL_AVANZADO.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo en la comparación final.
- **Temas incluidos (nivel de diseño, operación y diagnóstico):**
  - Optimizador del compilador (`PLSQL_OPTIMIZE_LEVEL`, integración de subprogramas, `PRAGMA INLINE`).
  - Paso de parámetros y `NOCOPY` (semántica ante excepciones, aliasing).
  - Llamadas a PL/SQL desde SQL (caché de subconsultas escalares, `PRAGMA UDF`, funciones en `WITH`, macros SQL, transpilador de 23ai).
  - Tipos de objeto; JSON en PL/SQL; LOB temporales y sus fugas.
  - Memoria de PL/SQL (shared pool, UGA, PGA), `ORA-04030`, `ORA-04036`, `PGA_AGGREGATE_LIMIT`.
  - `DBMS_SCHEDULER` (trabajos, programas, planificaciones, cadenas, clases, ventanas).
  - Advanced Queuing y TxEventQ (transaccionalidad, *outbox*); `DBMS_PIPE` y `DBMS_ALERT`.
  - Recursos externos (`UTL_HTTP`, `UTL_FILE`...) y ACL de red.
  - Redefinición basada en ediciones (EBR).
  - Herramientas de calidad (PL/Scope, `DBMS_HPROF`, cobertura, `UTL_CALL_STACK`, `PRAGMA DEPRECATE`, utPLSQL).
  - Recompilación y parámetros de compilación; despliegue; perfilado; seguridad; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `BULK COLLECT` y `FORALL` en detalle → Semana 12, Día 5.
  - SQL tuning y planes → Semana 13.
  - Configuración de la SGA y la PGA de la instancia → Semana 19.
  - Usuarios, privilegios y auditoría → Semana 21.
  - Scheduler y AWR/ASH en detalle → Semanas 22 y 23.
  - Resource Manager y memoria interna → Semanas 31 a 34.
  - Operaciones online y EBR en producción → Semana 71.
  - No se pide escribir código completo.

---

## Sección teórica

1. Explica los niveles de `PLSQL_OPTIMIZE_LEVEL` y qué se pierde con el nivel 0. ¿Qué es la integración de subprogramas y cómo se fuerza?

2. Explica cómo se pasan por defecto los parámetros `IN`, `OUT` e `IN OUT`. ¿Qué hace `NOCOPY`, cuándo puede ignorarse y cómo cambia la semántica ante excepciones?

3. Compara las técnicas para reducir el coste de llamar a PL/SQL desde SQL: caché de subconsultas escalares, `PRAGMA UDF`, funciones en `WITH`, macros SQL y transpilador.

4. ¿Dónde reside cada elemento de memoria de PL/SQL? ¿Por qué `PGA_AGGREGATE_TARGET` no protege frente a colecciones enormes y qué hace `PGA_AGGREGATE_LIMIT`?

5. Explica qué son los LOB temporales, dónde se guardan y cómo se producen sus fugas. ¿Qué error terminan provocando y cómo se diagnostican?

6. Explica la transaccionalidad de Advanced Queuing al encolar y al desencolar. ¿Por qué es la forma nativa de implementar el patrón *outbox*?

7. Compara `DBMS_PIPE`, `DBMS_ALERT` y AQ en transaccionalidad y fiabilidad.

8. Explica los conceptos de EBR: edición, objetos editionables, vistas de edición y disparadores entre ediciones. ¿Por qué las tablas no son editionables y qué problema de los paquetes resuelve EBR?

9. Explica qué ocurre con los parámetros de compilación al cambiar un parámetro de sistema y al hacer `ALTER ... COMPILE` sin `REUSE SETTINGS`.

---

## Sección práctica

**Ejercicio 1. Memoria.** Un proceso nocturno carga en una colección, con `BULK COLLECT` sin `LIMIT`, una tabla de 50 millones de filas.

a) Explica qué memoria consume y por qué.
b) Distingue `ORA-04030` de `ORA-04036`.
c) ¿Qué vistas usarías para identificar las sesiones con más PGA, la parte de PL/SQL y la proximidad al límite?
d) Otro proceso construye documentos con concatenación de CLOB en un bucle y el tablespace temporal se llena con `ORA-01652`. Diagnostica y propón la corrección.
e) Un procedimiento recibe una colección de 1 millón de registros en `IN OUT` y se llama en un bucle. Explica el coste y la corrección, con sus riesgos.

**Ejercicio 2. Rendimiento de funciones en SQL.** Una consulta sobre 10 millones de filas llama a una función PL/SQL sencilla de cálculo.

a) Explica el coste del cambio de contexto.
b) La función recibe pocos valores distintos. ¿Qué técnica aprovecha esa repetición?
c) ¿Cuándo usarías `PRAGMA UDF` y qué inconveniente tiene?
d) ¿Qué ventaja tienen las macros SQL y el transpilador frente a las anteriores?
e) Describe los pasos del material para perfilar un proceso PL/SQL lento y saber si el tiempo está en SQL o en PL/SQL.

**Ejercicio 3. Integración y asincronía.** Una aplicación debe notificar a un sistema externo cada pedido confirmado.

a) Un desarrollador llama a `UTL_HTTP` dentro de la transacción del pedido. Enumera los problemas.
b) Diseña la alternativa con AQ: qué ocurre al confirmar, cómo consume el proceso y qué pasa si falla.
c) ¿Qué configuración de red exige `UTL_HTTP` desde 11g?
d) ¿Cómo usarías `DBMS_SCHEDULER` para el consumidor y dónde consultarías su historial?
e) ¿Por qué `DBMS_PIPE` no sirve para este caso?

**Ejercicio 4. Despliegue sin interrupción.** Hay que cambiar un paquete muy usado y añadir una columna con transformación de datos, sin parar la aplicación.

a) Describe los pasos del paso de sesiones entre ediciones.
b) ¿Por qué ninguna sesión antigua recibe `ORA-04068`?
c) Si no se usa EBR, ¿qué alternativas ofrece el material?
d) Tras un parche quedan cientos de unidades inválidas. ¿Cómo las recompilas manteniendo los parámetros?
e) ¿Cómo comprobarías el impacto de un cambio antes de desplegarlo y cómo retirarías una interfaz obsoleta?
f) ¿Cómo se logra un despliegue sin interrupción en PostgreSQL?

**Ejercicio 5. Seguridad y calidad.** Analiza:

a) Riesgos y controles de `UTL_HTTP`, `UTL_FILE`, trabajos externos, `DBMS_PIPE` y colas.
b) ¿Qué herramienta usarías para cada necesidad: cobertura de pruebas, tiempo por subprograma, tiempo por línea, pila estructurada, referencias a identificadores, pruebas unitarias?
c) ¿Qué usos actuales razonables tienen los tipos de objeto y qué desaconseja el material?
d) ¿Cuál es el patrón eficiente para procesar JSON en PL/SQL?
e) Indica el equivalente en PostgreSQL de AQ, `DBMS_SCHEDULER`, PL/Scope y utPLSQL.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | 0 = sin optimización (se pierde la obtención por lotes); 1 = local; 2 (por defecto) = global + lotes de 100; 3 = integración automática. La integración sustituye la llamada por el cuerpo; se fuerza con `PRAGMA INLINE(nombre, 'YES')`. |
| T2 | IN por referencia; OUT e IN OUT por valor con copia de vuelta al terminar con éxito. NOCOPY pasa por referencia; es una indicación que puede ignorarse (conversión, elemento de colección, llamadas remotas). Ante un fallo quedan los cambios parciales; riesgo de aliasing. |
| T3 | Caché escalar para valores repetidos; UDF compila optimizada para SQL (más lenta desde PL/SQL); WITH FUNCTION define la función en la consulta; macros: el cuerpo pasa a SQL sin llamada; transpilador 23ai convierte funciones sencillas sin SQL. |
| T4 | Código en la shared pool, estado de paquetes en la UGA, locales y colecciones en la PGA, LOB temporales en el tablespace temporal. TARGET solo gobierna las áreas de trabajo SQL; LIMIT es el límite duro y termina las sesiones que más consumen (`ORA-04036`). |
| T5 | Creados en PL/SQL (explícitamente o al concatenar), en el tablespace temporal. Fugas: no liberarlos, variables de paquete, clientes que no los liberan, pools. `ORA-01652`; `V$TEMPORARY_LOBS`, `V$TEMPSEG_USAGE`. |
| T6 | ENQUEUE solo visible si se confirma; un DEQUEUE revertido devuelve el mensaje (reintentos y luego cola de excepciones). El evento se encola en la misma transacción que el dato, con entrega fiable y consumo bloqueante. |
| T7 | PIPE no es transaccional (se envía aunque se revierta); ALERT sí (se entrega al confirmar); ninguno garantiza entrega persistente. AQ es transaccional y persistente. |
| T8 | Edición = espacio de versiones de objetos editionables (PL/SQL, vistas, sinónimos, tipos). Las vistas de edición cubren las tablas; los disparadores entre ediciones sincronizan hacia delante y hacia atrás. Las tablas guardan datos: se hacen cambios compatibles. Evita `ORA-04068` en las sesiones con estado. |
| T9 | Cambiar el parámetro de sistema no recompila nada: solo afecta a compilaciones futuras. Sin REUSE SETTINGS se usan los de la sesión (se puede perder la compilación nativa o los flags). |
| P1 | a) PGA del proceso (colección sin límite propio). b) 04030: el SO no da más memoria; 04036: se supera el límite de la instancia y Oracle termina sesiones. c) `V$PROCESS`+`V$SESSION`, `V$PROCESS_MEMORY`, `V$PGASTAT`. d) Fuga de LOB temporales: liberar con `FREETEMPORARY`, usar `DBMS_LOB.APPEND` o generar en SQL. e) Copia doble de entrada y salida y PGA duplicada: NOCOPY, con riesgo de cambios parciales. |
| P2 | a) Un cambio SQL↔PL/SQL por fila. b) Caché de subconsultas escalares (`SELECT f(x) FROM dual`) o DETERMINISTIC. c) Si se llama sobre todo desde SQL; es más lenta desde PL/SQL. d) Eliminan la llamada PL/SQL. e) MODULE/ACTION + ASH (`IN_SQL`/`IN_PLSQL`) → `V$SQL` con `PROGRAM_ID`/línea → `DBMS_HPROF` → parámetros de compilación. |
| P3 | a) Bloqueos durante la espera, timeouts, la notificación sale aunque se revierta, errores de red. b) ENQUEUE en la transacción; consumidor con DEQUEUE bloqueante; si revierte, el mensaje vuelve y tras MAX_RETRIES pasa a excepciones. c) ACL con `DBMS_NETWORK_ACL_ADMIN` (y wallet para TLS). d) Trabajo o programa con planificación; `DBA_SCHEDULER_JOB_RUN_DETAILS`. e) No transaccional ni persistente. |
| P4 | a) Crear E2 → desplegar código y vistas, añadir columnas → disparadores entre ediciones y transformación → servicio con EDITION=E2 → retirar la edición cuando no quedan sesiones. b) Las versiones antiguas siguen en su edición. c) Ventana de despliegue o cambios solo en el cuerpo sin estado. d) `UTL_RECOMP.RECOMP_PARALLEL` y `REUSE SETTINGS`. e) PL/Scope y `DBA_DEPENDENCIES`; `PRAGMA DEPRECATE`. f) Versiones paralelas de la API (`api_v1`/`api_v2`). |
| P5 | a) Exfiltración: ACL mínimas y revocar de PUBLIC; directorios específicos; credenciales y `CREATE EXTERNAL JOB` restringido; canales privados; privilegios por cola. b) `DBMS_PLSQL_CODE_COVERAGE`, `DBMS_HPROF`, `DBMS_PROFILER`, `UTL_CALL_STACK`, PL/Scope, utPLSQL. c) Parámetros estructurados y funciones de tabla; se desaconsejan las tablas de objetos. d) `JSON_TABLE` en una sentencia. e) `SKIP LOCKED`/PGMQ, `pg_cron`, `plpgsql_check`, pgTAP. |
