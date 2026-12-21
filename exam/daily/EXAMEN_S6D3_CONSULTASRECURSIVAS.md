# Examen diario — Semana 6, Día 3: Consultas recursivas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 6, Día 3: *Consultas recursivas*), `FUNDAMENTALS/S6D3_CONSULTAS_RECURSIVAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL, ejecución y operación):**
  - Árboles, bosques, DAG y grafos con ciclos; modelos de jerarquía (lista de adyacencia, ruta materializada, conjuntos anidados, tabla de clausura; `ltree`).
  - Estructura de una CTE recursiva; evaluación iterativa con tabla de trabajo; restricciones del miembro recursivo y tipos.
  - Orden en profundidad o en anchura (`SEARCH`); ciclos y su control (`CYCLE`, `ORA-32044`, ruta manual, `UNION`, límite de profundidad).
  - `CONNECT BY`: `START WITH`, `PRIOR`, `NOCYCLE`, `ORDER SIBLINGS BY` y pseudocolumnas; orden de evaluación (filtrar frente a podar).
  - Componentes de ejecución (`Recursive Union`, `WorkTable Scan`; `RECURSIVE WITH PUMP`, `CONNECT BY WITH FILTERING`).
  - Coste y papel de los índices; crecimiento exponencial en grafos; ancestros; generadores de filas; lista de materiales.
  - CTE recursiva frente a `CONNECT BY`; integridad de las jerarquías; protección frente a recursiones descontroladas; recursión sobre el diccionario.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vistas y vistas materializadas → Semana 6, Días 4 y 5.
  - Triggers para validar ciclos y lógica procedural por niveles → Semanas 7 y 8.
  - Locks y cadenas de bloqueo en profundidad → Semana 11; monitoreo de sesiones → Semana 22.
  - Roles y privilegios → Semanas 16 y 21; catálogos y diccionario → Semanas 22 y 23.
  - Índices (GiST, basados en función, parciales) → Semana 35; planes → Semanas 36 y 37.
  - Particionamiento → Semana 68; extensiones (`ltree`, pgRouting) → Semana 69.
  - No se pide escribir consultas completas.

---

## Sección teórica

1. Distingue entre árbol, bosque, DAG y grafo con ciclos. ¿Por qué la distinción importa para que una consulta recursiva termine?

2. Compara los modelos de lista de adyacencia, ruta materializada, conjuntos anidados y tabla de clausura según sus ventajas e inconvenientes. ¿Por qué la lista de adyacencia es la más común?

3. Describe las partes de una CTE recursiva y su evaluación iterativa. ¿Qué contiene la tabla de trabajo en cada iteración y qué relación tiene el número de iteraciones con la jerarquía?

4. Enumera las restricciones del miembro recursivo y las diferencias de sintaxis entre motores (`RECURSIVE`, lista de columnas, `UNION`). ¿Por qué los tipos fijados por el ancla causan errores frecuentes?

5. Explica cómo se comporta cada motor ante un ciclo sin cláusula `CYCLE`. Describe los mecanismos de control disponibles y por qué `UNION` solo detiene ciclos si las filas repetidas son idénticas.

6. Explica la sintaxis de `CONNECT BY` (`START WITH`, `PRIOR`, `NOCYCLE`, `ORDER SIBLINGS BY`) y sus pseudocolumnas principales. ¿En qué orden produce el resultado por defecto?

7. Explica la diferencia entre filtrar en el `WHERE` y podar en el `CONNECT BY` (o en el miembro recursivo). ¿Por qué un filtro en el `WHERE` no poda ramas?

8. ¿Por qué el coste de una consulta recursiva depende críticamente de un índice sobre la columna de relación? ¿Qué índice se necesita para recorrer hacia abajo y cuál hacia arriba?

9. Explica por qué en un DAG o en un grafo denso una CTE con `UNION ALL` puede generar un número exponencial de filas. ¿Qué opciones propone el material?

---

## Sección práctica

**Ejercicio 1. Evaluación iterativa.** Un organigrama tiene: Directora (raíz); Gerente A y Gerente B dependen de ella; Analista 1 y 2 dependen de A; Analista 3 depende de B.

a) Describe el contenido de la tabla de trabajo y del resultado en cada iteración de una CTE que obtiene todos los subordinados de la Directora.
b) ¿Cuántas iteraciones se ejecutan? ¿En qué orden sale el resultado si no se pide un orden?
c) Describe cómo presentarías el resultado como un árbol indentado en cada motor.
d) Describe cómo obtendrías la cadena de mando del Analista 3 hasta la raíz y por qué es eficiente.

**Ejercicio 2. Filtrar frente a podar.** En Oracle se quiere el organigrama sin los empleados inactivos ni sus subordinados.

a) Analiza qué devuelve `... CONNECT BY PRIOR empleado_id = jefe_id WHERE activo = 'S'`.
b) Indica dónde debe ir la condición para podar la rama.
c) Describe el comportamiento equivalente en una CTE recursiva: condición en el miembro recursivo frente a la consulta principal.

**Ejercicio 3. Ciclos y protección.** Por un error de carga, A es jefe de B, B de C y C de A.

a) Explica qué ocurre con una CTE recursiva con `UNION ALL` sin control en PostgreSQL y en Oracle.
b) Describe la cláusula `CYCLE` en cada motor y cómo marca y detiene la expansión.
c) ¿Qué ocurre con `CONNECT BY` sin `NOCYCLE` y con `NOCYCLE`?
d) Enumera las protecciones que deberían incluir todas las consultas recursivas sobre datos que podrían contener ciclos.
e) ¿Qué restricciones declarativas y qué otros mecanismos protegen la integridad de la jerarquía? ¿Por qué los ciclos largos no pueden impedirse con restricciones?

**Ejercicio 4. Rendimiento y casos especiales.** Analiza:

a) Una jerarquía de 15 niveles sobre una tabla de 10 millones de filas sin índice en `jefe_id` tarda horas. Explica el coste y la corrección.
b) En Oracle, se necesita localizar rápidamente las raíces (`jefe_id IS NULL`) con un índice B-tree. ¿Qué problema existe y cómo se resuelve?
c) Una explosión de lista de materiales: una bicicleta lleva 2 ruedas y cada rueda 36 radios; el mismo tornillo se usa en el cuadro y en el manillar. Explica cómo se acumulan las cantidades y cómo se obtiene el total por pieza.
d) Un desarrollador usa `SELECT LEVEL FROM pedidos CONNECT BY LEVEL <= 10` para generar 10 números. ¿Qué ocurre? ¿Qué forma es la correcta en cada motor?
e) El optimizador de PostgreSQL estima mal las filas de una CTE recursiva. ¿Por qué?

**Ejercicio 5. Recursión aplicada a la administración.** Indica qué catálogo recorrerías en cada motor, si podría haber ciclos y por qué el DBA lo necesita:

a) Encontrar la sesión raíz de una cadena de bloqueos.
b) Determinar qué vistas y funciones se ven afectadas antes de eliminar una tabla.
c) Obtener todos los roles efectivos de un usuario a través de roles concedidos a roles.
d) Calcular el orden de carga de las tablas según sus claves foráneas.
e) Decidir entre CTE recursiva y `CONNECT BY` para un desarrollo nuevo que debe ser portable y acumular costes a lo largo del camino.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Árbol: un padre y una raíz. Bosque: varias raíces. DAG: varios padres sin ciclos. Grafo: con ciclos. En árboles termina; con ciclos puede no terminar. |
| T2 | Adyacencia: simple, FK, mover = una fila, requiere recursión. Ruta: `LIKE`, pero mover es costoso. Anidados: lecturas rápidas, renumeración costosa. Clausura: sin recursión, admite DAG, pero ocupa espacio. La adyacencia es normalizada y la recursión la hace práctica. |
| T3 | Ancla, `UNION ALL`/`UNION`, miembro recursivo, terminación implícita. La tabla de trabajo contiene solo las filas de la iteración anterior. Cada iteración es un nivel; el número de iteraciones es la profundidad. |
| T4 | Una referencia, no en subconsulta ni en el lado NULL de un join externo, sin agregados ni `ORDER BY`/`LIMIT`. PG: `RECURSIVE` obligatorio y `UNION` admitido. Oracle: lista de columnas obligatoria y solo `UNION ALL`. El ancla fija tipo y longitud: usar `CAST`. |
| T5 | PG sigue hasta agotar recursos o el timeout; Oracle da `ORA-32044`. `CYCLE` (PG 14+, Oracle 11gR2+), ruta manual, límite de nivel. Las filas con nivel o ruta no son idénticas, así que `UNION` no las descarta. |
| T6 | `START WITH` = raíces; `PRIOR` = columna del padre; `NOCYCLE` corta ciclos; `ORDER SIBLINGS BY` ordena hermanos. `LEVEL`, `CONNECT_BY_ROOT`, `SYS_CONNECT_BY_PATH`, `ISLEAF`, `ISCYCLE`. Por defecto en profundidad. |
| T7 | Orden: joins → jerarquía → `WHERE`. El `WHERE` elimina filas sueltas y los descendientes siguen apareciendo. Podar en `CONNECT BY` o en el miembro recursivo impide que se generen hijos. |
| T8 | Cada iteración une con la tabla base. Con índice: proporcional a los nodos visitados. Sin índice: profundidad × tamaño de la tabla. Hacia abajo: `jefe_id` (FK sin índice automático); hacia arriba: la PK. |
| T9 | Cada camino visita el nodo de nuevo. Opciones: `UNION` sin nivel ni ruta (PG), ruta excluyente, procedimiento por niveles, herramientas de grafos. |
| P1 | a) It0 {Directora}; It1 {A, B}; It2 {A1, A2, A3}; It3 {} y fin; 6 filas. b) 3 iteraciones con filas más una vacía; orden no garantizado. c) `SEARCH DEPTH FIRST` u orden por ruta; `CONNECT BY` + `ORDER SIBLINGS BY` con `LEVEL` para indentar. d) Ancla el analista, unión `base.id = trabajo.padre_id`: búsquedas por PK, una por nivel. |
| P2 | a) Quita solo a los inactivos; sus subordinados siguen apareciendo. b) `CONNECT BY PRIOR … AND activo = 'S'`. c) En el miembro recursivo poda; en la principal solo filtra. |
| P3 | a) PG no termina hasta el timeout o los recursos; Oracle da `ORA-32044`. b) PG `CYCLE id SET es_ciclo USING ruta`; Oracle `SET … TO 'S' DEFAULT 'N'`: marca la fila y no la expande. c) `ORA-01436` / resultados cortados con `CONNECT_BY_ISCYCLE`. d) Límite de nivel, detección de ciclos, `statement_timeout`/`temp_file_limit` o Resource Manager. e) FK, `CHECK(padre<>id)`, índice único parcial para raíz única; los ciclos largos requieren recorrer ancestros (trigger o aplicación). |
| P4 | a) 15 recorridos completos: indexar `jefe_id`. b) El B-tree no indexa entradas totalmente NULL: índice `(jefe_id, 0)` o basado en función. c) Multiplicar las cantidades a lo largo del camino y sumar por pieza en la consulta principal (UNION ALL necesario). d) Multiplica por cada fila de la tabla; usar `dual` en Oracle y `generate_series` en PG. e) Heurística de unas 10 veces el ancla: no conoce el número de iteraciones. |
| P5 | a) `pg_blocking_pids` / `BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`. b) `pg_depend` + `pg_rewrite` / `DBA_DEPENDENCIES`. c) `pg_auth_members` / `DBA_ROLE_PRIVS`. d) `pg_constraint` / `DBA_CONSTRAINTS` (posibles ciclos por FK cruzadas). e) CTE recursiva: estándar y acumula expresiones. |
