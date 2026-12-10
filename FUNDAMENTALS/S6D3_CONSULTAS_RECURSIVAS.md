# Consultas recursivas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las consultas que recorren **estructuras jerárquicas y de grafo** almacenadas en tablas relacionales: los modelos de datos para representarlas, las **CTE recursivas** del estándar SQL (en ambos motores) con su semántica, restricciones, control de ciclos y orden de recorrido (`SEARCH`, `CYCLE`), y la sintaxis propietaria **`CONNECT BY`** de Oracle. Se analiza su **ejecución interna**, su costo y sus riesgos, y su aplicación a problemas propios del DBA: cadenas de bloqueo, dependencias entre objetos, jerarquías de roles y orden de carga según claves foráneas. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. La estructura básica de una CTE recursiva se presentó en [S5D4](S5D4_CTE.md), sección 4.7; los self-joins en [S5D1](S5D1_JOIN_AVANZADOS.md), sección 5.2.

---

## 1. Introducción

Muchos datos de negocio son **jerárquicos** o forman **grafos**:

- La estructura organizativa: cada empleado tiene un jefe, que tiene un jefe...
- Las categorías de productos: una categoría contiene subcategorías de profundidad variable.
- La **lista de materiales** (*bill of materials*, BOM): un producto se compone de piezas, que se componen de otras piezas.
- Los planes de cuentas contables, las estructuras de carpetas, los hilos de comentarios.
- Las redes: rutas entre ciudades, relaciones entre personas, dependencias entre tareas.

En el modelo relacional, estas estructuras se representan habitualmente con una tabla en la que cada fila **apunta a su padre** (`jefe_id`, `categoria_padre_id`). Un self-join recorre **un nivel** de la jerarquía; dos self-joins, dos niveles. Pero si la profundidad es **variable o desconocida**, no se puede escribir un número fijo de joins. Hace falta una consulta que **se repita hasta agotar la estructura**: una **consulta recursiva**.

SQL ofrece dos mecanismos:

- **CTE recursivas** (`WITH RECURSIVE`), definidas en el estándar SQL:1999 y disponibles en **PostgreSQL** (desde la 8.4) y en **Oracle** (desde 11g Release 2, como *recursive subquery factoring*).
- **`CONNECT BY`**, sintaxis **propietaria de Oracle** disponible desde sus primeras versiones, todavía muy presente en código existente.

Para un DBA, las consultas recursivas importan por dos motivos:

- **Rendimiento y estabilidad:** una consulta recursiva mal escrita (sin índice sobre la columna del padre, sin control de ciclos, sin límite de profundidad) puede ejecutarse indefinidamente o consumir toda la memoria y el espacio temporal.
- **Trabajo propio del DBA:** muchos problemas de administración son recorridos de grafos: ¿quién está bloqueando, en última instancia, a esta sesión? ¿Qué objetos dejarán de funcionar si elimino esta tabla? ¿Qué privilegios tiene un usuario a través de roles anidados? ¿En qué orden debo cargar las tablas para respetar las claves foráneas?

---

## 2. Fundamentos y conceptos

### 2.1. Árboles, bosques y grafos

| Estructura | Definición | Ejemplo |
| --- | --- | --- |
| **Árbol** | Cada nodo tiene como máximo **un padre**; hay una única **raíz** sin padre; no hay ciclos | Organigrama |
| **Bosque** | Varios árboles independientes (varias raíces) | Categorías de varias tiendas |
| **Grafo dirigido acíclico** (DAG) | Un nodo puede tener **varios padres**, pero no hay ciclos | Lista de materiales (una pieza se usa en varios productos), dependencias entre tareas |
| **Grafo con ciclos** | Puede volverse a un nodo ya visitado | Rutas entre ciudades, relaciones entre personas |

Términos: **nodo** (cada elemento), **arista** o **relación** (la conexión padre-hijo), **raíz** (nodo sin padre), **hoja** (nodo sin hijos), **nivel** o **profundidad** (distancia desde la raíz), **camino** (secuencia de nodos desde la raíz hasta un nodo), **ancestros** y **descendientes**.

La distinción importa porque las consultas recursivas sobre **árboles** terminan siempre por sí solas, mientras que sobre **grafos con ciclos** pueden **no terminar** si no se controlan.

### 2.2. Modelos para almacenar jerarquías

| Modelo | Cómo se almacena | Ventajas | Inconvenientes |
| --- | --- | --- | --- |
| **Lista de adyacencia** | Cada fila guarda el id de su padre (`padre_id`) | Simple, normalizado, mover un subárbol cambia una sola fila; integridad con una clave foránea | Recorrer requiere recursión |
| **Ruta materializada** (*materialized path*) | Cada fila guarda su camino completo (`'1/4/17/'`) | Descendientes con un `LIKE '1/4/%'`; profundidad inmediata | Mover un subárbol exige actualizar todas sus rutas; sin integridad referencial natural |
| **Conjuntos anidados** (*nested sets*) | Cada nodo guarda dos números (izquierda, derecha) que delimitan su subárbol | Lecturas de subárboles muy rápidas, sin recursión | Insertar o mover nodos exige renumerar gran parte del árbol |
| **Tabla de clausura** (*closure table*) | Tabla aparte con **todos** los pares (ancestro, descendiente, distancia) | Consultas de ancestros y descendientes sin recursión; admite DAG | Ocupa mucho espacio (crece con la profundidad); mantenimiento con triggers o en la aplicación |

Soporte específico por motor:

- **PostgreSQL** ofrece la extensión **`ltree`**, un tipo de dato para rutas materializadas (`'Top.Ciencia.Astronomia'`) con operadores de ancestro/descendiente y soporte de índices GiST.
- **Oracle** está optimizado para la lista de adyacencia con `CONNECT BY` y CTE recursivas.

La **lista de adyacencia** es el modelo más común y el que se usa en el resto de este documento. Las consultas recursivas son precisamente el mecanismo que la hace práctica.

### 2.3. Estructura de una CTE recursiva

```sql
WITH RECURSIVE nombre (columnas) AS (     -- Oracle: WITH nombre (columnas) AS (
    consulta_ancla                         -- miembro no recursivo
    UNION ALL                              -- o UNION
    consulta_recursiva                     -- miembro recursivo: referencia a "nombre"
)
SELECT ... FROM nombre;
```

| Parte | Función |
| --- | --- |
| **Miembro ancla** (*anchor member*) | Produce las filas iniciales: el punto de partida del recorrido (la raíz, un nodo concreto, el primer valor de una serie) |
| **Operador** | `UNION ALL` (conserva todas las filas) o `UNION` (elimina duplicados; solo PostgreSQL lo admite en la parte recursiva) |
| **Miembro recursivo** (*recursive member*) | Referencia a la propia CTE; a partir de las filas de la iteración anterior, produce las de la siguiente |
| **Condición de terminación** | Implícita: la recursión termina cuando una iteración no produce filas nuevas |

### 2.4. Semántica: evaluación iterativa

A pesar del nombre, el motor evalúa una CTE recursiva de forma **iterativa**, no con llamadas recursivas:

1. Ejecutar el **miembro ancla**. Sus filas se añaden al **resultado** y forman la **tabla de trabajo** (*working table*).
2. Ejecutar el **miembro recursivo**, sustituyendo la referencia a la CTE por la **tabla de trabajo** (solo las filas de la iteración anterior, no todo el resultado acumulado).
3. Si se usa `UNION`, descartar las filas ya presentes en el resultado.
4. Si no se produjeron filas, **terminar**. Si se produjeron, añadirlas al resultado, convertirlas en la nueva tabla de trabajo y volver al paso 2.

Ejemplo con un organigrama:

```text
Iteración 0 (ancla):    {Directora}
Iteración 1:            {Gerente A, Gerente B}           ← hijos de la Directora
Iteración 2:            {Analista 1, Analista 2, Analista 3} ← hijos de los gerentes
Iteración 3:            {}                                ← los analistas no tienen subordinados: fin
Resultado:              las 6 filas
```

Cada iteración corresponde a **un nivel** de la jerarquía. El número de iteraciones es la **profundidad** del árbol.

### 2.5. Restricciones del miembro recursivo

Para que la evaluación iterativa sea bien definida, el estándar y los motores imponen restricciones al miembro recursivo:

| Restricción | PostgreSQL | Oracle Database |
| --- | --- | --- |
| La referencia a la CTE debe aparecer **una sola vez** en el miembro recursivo | Sí | Sí |
| No puede estar en una **subconsulta** del miembro recursivo | Sí | Sí |
| No puede estar en el lado que aporta NULL de un **join externo** | Sí | Sí |
| No se permiten **agregados**, `GROUP BY`, `DISTINCT`, `HAVING` en el miembro recursivo | Agregados y `GROUP BY` no; funciones de ventana sí se aceptan sintácticamente pero operan solo sobre la iteración | No (tampoco funciones analíticas, `MODEL` ni `CONNECT BY`) |
| `ORDER BY`, `LIMIT` dentro del miembro recursivo | No | No |
| Operador entre ancla y recursivo | `UNION ALL` o `UNION` | Solo `UNION ALL` |
| Palabra `RECURSIVE` | **Obligatoria** | No existe; la recursión se detecta por la autorreferencia |
| Lista de columnas tras el nombre de la CTE | Opcional | **Obligatoria** |
| Tipos de columnas | El tipo lo fija el miembro ancla; el recursivo debe coincidir (a menudo requiere `CAST`) | Igual: el ancla define el tipo y la longitud |

La regla de los **tipos** causa errores frecuentes: si el ancla produce `'Raíz'` (un texto de 4 caracteres en Oracle, o de tipo `text` en PostgreSQL con literal) y el miembro recursivo concatena rutas más largas, puede fallar por longitud o tipo. La práctica habitual es aplicar `CAST` en el ancla al tipo y longitud máximos esperados (`CAST(nombre AS VARCHAR2(4000))`).

### 2.6. Orden del resultado: profundidad o anchura

La evaluación iterativa produce las filas **por niveles** (recorrido **en anchura**, *breadth-first*), pero **ninguno** de los dos motores garantiza ese orden en el resultado si no se pide. Para presentar una jerarquía como un árbol indentado, se necesita el orden **en profundidad** (*depth-first*): cada nodo seguido de todos sus descendientes.

| Orden | Cómo obtenerlo |
| --- | --- |
| **En profundidad** | Cláusula `SEARCH DEPTH FIRST BY col SET orden` (estándar; PostgreSQL 14+, Oracle 11g R2+), u ordenar por la **ruta** acumulada |
| **En anchura** | Cláusula `SEARCH BREADTH FIRST BY col SET orden`, u ordenar por el **nivel** |

La cláusula `SEARCH` crea una columna de ordenación que luego se usa en el `ORDER BY` de la consulta principal.

### 2.7. Ciclos

Si los datos contienen un **ciclo** (A es jefe de B, B es jefe de C, C es jefe de A), la recursión con `UNION ALL` **no termina nunca**: cada iteración vuelve a producir filas. Puede deberse a la naturaleza de los datos (grafos de rutas) o a un **error de datos** en una estructura que debería ser un árbol.

Mecanismos de control:

| Mecanismo | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Cláusula estándar `CYCLE` | **14+**: `CYCLE col SET es_ciclo USING ruta` | **11g R2+**: `CYCLE col SET marca TO 'S' DEFAULT 'N'` |
| Detección automática | No: la consulta se ejecuta hasta agotar recursos o hasta un `statement_timeout` | **Sí**: sin cláusula `CYCLE`, Oracle detecta el ciclo y lanza `ORA-32044: cycle detected while executing recursive WITH query` |
| Técnica manual | Acumular la ruta en un arreglo y excluir nodos ya visitados (`WHERE NOT id = ANY(ruta)`) | Acumular la ruta en una cadena y excluir con `INSTR` |
| `UNION` en lugar de `UNION ALL` | Elimina filas **idénticas**: detiene ciclos solo si las filas que se repiten son idénticas (no si llevan nivel o ruta) | No admitido |
| Límite de profundidad | Condición `WHERE nivel < n` en el miembro recursivo | Igual |
| En `CONNECT BY` | — | `NOCYCLE` + pseudocolumna `CONNECT_BY_ISCYCLE`; sin `NOCYCLE`, `ORA-01436: CONNECT BY loop in user data` |

---

## 3. Arquitectura y componentes

### 3.1. `CONNECT BY` en Oracle

Sintaxis propietaria para consultas jerárquicas:

```sql
SELECT LEVEL, empleado_id, nombre, jefe_id
FROM   empleado
START WITH jefe_id IS NULL                  -- raíces del recorrido
CONNECT BY PRIOR empleado_id = jefe_id      -- relación padre → hijo
ORDER SIBLINGS BY nombre;                   -- orden entre hermanos, manteniendo la jerarquía
```

| Elemento | Función |
| --- | --- |
| `START WITH condición` | Filas raíz del recorrido (equivale al miembro ancla). Si se omite, **todas** las filas se usan como raíz |
| `CONNECT BY condición` | Relación entre una fila y sus hijas. `PRIOR` marca la columna de la fila **padre** (la del nivel anterior) |
| `PRIOR` | Operador que se refiere al valor de la fila padre. `PRIOR empleado_id = jefe_id` recorre de arriba abajo; `PRIOR jefe_id = empleado_id`, de abajo arriba (hacia los ancestros) |
| `NOCYCLE` | Devuelve resultados aunque haya ciclos, cortando el recorrido al detectarlos |
| `ORDER SIBLINGS BY` | Ordena los hermanos de cada nivel **conservando** el orden en profundidad |

Pseudocolumnas y funciones propias:

| Elemento | Devuelve |
| --- | --- |
| `LEVEL` | Nivel de la fila (1 para las raíces) |
| `CONNECT_BY_ROOT col` | Valor de la columna en la **raíz** de la rama |
| `SYS_CONNECT_BY_PATH(col, 'sep')` | Camino desde la raíz hasta la fila |
| `CONNECT_BY_ISLEAF` | 1 si la fila es una hoja, 0 si tiene hijos |
| `CONNECT_BY_ISCYCLE` | 1 si la fila tiene un hijo que también es ancestro (requiere `NOCYCLE`) |

`CONNECT BY` produce por defecto el resultado **en orden de profundidad** (cada nodo seguido de sus descendientes), lo que lo hace muy cómodo para presentar árboles.

### 3.2. Orden de evaluación de `CONNECT BY`

Un punto que causa errores frecuentes: en una consulta con `CONNECT BY`, Oracle evalúa las cláusulas en este orden:

1. **Joins** del `FROM` (si hay varias tablas, sus condiciones de join en `ON` o en el `WHERE`).
2. **`START WITH`** y **`CONNECT BY`**: se construye la jerarquía.
3. **Resto del `WHERE`**: se filtran las filas **del resultado jerárquico**.

Consecuencia: un filtro en el `WHERE` **elimina filas individuales**, pero **no poda ramas**: los descendientes de una fila eliminada siguen apareciendo (con su `LEVEL` original). Para **podar una rama completa**, la condición debe ir en el `CONNECT BY`:

```sql
-- Excluye solo a los empleados inactivos, pero sus subordinados siguen apareciendo
... CONNECT BY PRIOR empleado_id = jefe_id
WHERE activo = 'S';

-- Excluye a los inactivos y a toda su rama
... CONNECT BY PRIOR empleado_id = jefe_id AND activo = 'S';
```

En una CTE recursiva sucede lo mismo: un filtro en el **miembro recursivo** poda la rama (la fila no entra en la tabla de trabajo y, por tanto, no genera hijos); un filtro en la **consulta principal** solo elimina filas del resultado.

### 3.3. Componentes de ejecución

#### PostgreSQL

| Nodo del plan | Función |
| --- | --- |
| **`Recursive Union`** | Coordina las iteraciones: ejecuta el ancla, luego el miembro recursivo repetidamente, y acumula el resultado |
| **`WorkTable Scan`** | Lee la **tabla de trabajo** (las filas de la iteración anterior) dentro del miembro recursivo |
| **`CTE Scan`** | Lee el resultado de la CTE recursiva desde la consulta principal (una CTE recursiva **siempre** se materializa) |

- La tabla de trabajo y el resultado se guardan en **tuplestores** que usan `work_mem` y se desbordan a archivos temporales.
- Con `UNION`, se mantiene además una **tabla hash** con todas las filas producidas para descartar duplicados; también limitada por la memoria de trabajo.
- El optimizador **no sabe cuántas iteraciones** habrá: estima el tamaño del resultado con una heurística (aproximadamente 10 veces el tamaño estimado del ancla), lo que puede desviar los planes de la consulta principal.

#### Oracle Database

| Operación del plan | Uso |
| --- | --- |
| **`UNION ALL (RECURSIVE WITH)`** con **`RECURSIVE WITH PUMP`** | CTE recursiva: la operación "bomba" alimenta cada iteración con las filas de la anterior |
| **`CONNECT BY WITH FILTERING`** | `CONNECT BY` que evalúa la condición de conexión nivel a nivel, normalmente con acceso por índice a la tabla para cada nivel |
| **`CONNECT BY NO FILTERING WITH START-WITH`** | Variante que carga las filas y construye la jerarquía en memoria; habitual cuando se recorre gran parte de la tabla |
| **`CONNECT BY PUMP`** | Alimenta cada nivel con las filas del anterior |

Ambos motores realizan, en cada iteración, un **join** entre las filas del nivel anterior y la tabla base. Por eso un **índice sobre la columna de relación** (`jefe_id` para recorrer hacia abajo; `empleado_id`, la clave primaria, para recorrer hacia arriba) es determinante para el rendimiento.

---

## 4. Funcionamiento interno

### 4.1. Costo de una consulta recursiva

El costo total es, aproximadamente:

```text
Σ (por cada iteración) costo de unir las filas de la iteración anterior con la tabla base
```

- Con un **índice** sobre la columna de relación, cada iteración hace una búsqueda por índice por cada fila de la tabla de trabajo (nested loop): el costo es proporcional al **número de nodos visitados**.
- **Sin índice**, cada iteración puede requerir un recorrido completo de la tabla (o un hash join que la lee completa): el costo es proporcional a **profundidad × tamaño de la tabla**. En una jerarquía de 15 niveles sobre una tabla de 10 millones de filas, son 150 millones de filas leídas, aunque el subárbol buscado sea pequeño.
- El optimizador elige el método de join de cada iteración **una sola vez**, basándose en estimaciones; si la estimación del número de filas por nivel es mala, el método puede ser inadecuado para algunos niveles.

### 4.2. Crecimiento en grafos con varios caminos

En un **árbol**, cada nodo se visita una vez. En un **grafo** donde un nodo puede alcanzarse por **varios caminos** (un DAG como la lista de materiales, o un grafo con ciclos), una CTE con `UNION ALL` **visita el nodo una vez por cada camino**:

```text
       A
      / \
     B   C
      \ /
       D        ← D se alcanza por A→B→D y por A→C→D: aparece dos veces
       |
       E        ← E aparece dos veces (una por cada camino a D), y así sucesivamente
```

En grafos densos, el número de caminos crece **exponencialmente** con la profundidad: una consulta que parece sencilla puede generar millones de filas. Las opciones son:

- Usar `UNION` (PostgreSQL) cuando las filas producidas **no incluyen el camino ni el nivel**, de modo que un nodo repetido sea una fila idéntica y se descarte.
- Acumular la ruta y excluir nodos ya visitados **en ese camino** (evita ciclos, pero no la multiplicación por caminos distintos).
- Calcular **por niveles** con una tabla temporal y lógica procedural (PL/pgSQL, PL/SQL) que lleve el conjunto global de nodos visitados.
- Para problemas de grafos complejos (caminos mínimos en redes grandes), considerar herramientas especializadas: la extensión **pgRouting** en PostgreSQL, **Oracle Graph** (*Property Graph*, con soporte de consultas de grafos SQL/PGQ en 23ai), o una base de datos de grafos ([S1D2](S1D2_DBMS_TYPES.md)).

### 4.3. Ejecución de la detección de ciclos

La cláusula `CYCLE` del estándar funciona así:

```sql
CYCLE id SET es_ciclo USING ruta          -- PostgreSQL 14+
CYCLE id SET es_ciclo TO 'S' DEFAULT 'N'  -- Oracle
```

1. El motor mantiene, para cada fila, la **ruta** de valores de `id` recorridos hasta ella (en PostgreSQL, explícita en la columna `ruta`, un arreglo de filas; en Oracle, internamente).
2. Al generar una fila nueva, comprueba si su `id` ya está en la ruta de su padre.
3. Si está, la fila se emite con la marca de ciclo (`es_ciclo = true` / `'S'`) y **no se sigue expandiendo**.

El costo es mantener y comparar la ruta en cada fila, proporcional a la profundidad. En Oracle, sin cláusula `CYCLE`, la detección es automática y termina la consulta con error (`ORA-32044`), lo que es más seguro por defecto que el comportamiento de PostgreSQL, que no detecta nada por sí mismo.

### 4.4. Recorrido hacia arriba: ancestros

Para obtener los **ancestros** de un nodo (la cadena de mando de un empleado, la ruta de una categoría hasta la raíz), se invierte la dirección:

- El **ancla** es el nodo de partida.
- El **miembro recursivo** une la tabla de trabajo con la tabla base por `base.id = trabajo.padre_id`.

En cada iteración se obtiene **un único** padre (en un árbol), y la búsqueda se hace por **clave primaria**, por lo que el recorrido hacia arriba es muy eficiente: tantas búsquedas por índice como niveles.

### 4.5. Generadores de filas

Una consulta recursiva no necesita una tabla jerárquica: el miembro recursivo puede **generar** valores. Es una técnica habitual para crear series (fechas, números) con las que completar datos ([S6D2](S6D2_FUNCIONES_ANALITICAS.md), sección 5.3):

| Motor | Técnicas |
| --- | --- |
| **PostgreSQL** | `generate_series()` (función nativa, la forma idiomática y más eficiente); CTE recursiva |
| **Oracle** | `SELECT LEVEL FROM dual CONNECT BY LEVEL <= n` (forma clásica); CTE recursiva; en 23ai, constructores de valores de tabla más amplios |

La forma `CONNECT BY LEVEL <= n` sobre `dual` funciona porque, al no haber condición con `PRIOR`, cada nivel genera una fila nueva (dual tiene una sola fila) hasta que `LEVEL` supera `n`. Usarla sobre una tabla de **varias** filas multiplica el resultado de forma explosiva y es un error común.

### 4.6. Lista de materiales: acumular a lo largo del camino

En la explosión de una **lista de materiales**, las cantidades se **multiplican** a lo largo del camino: si una bicicleta lleva 2 ruedas y cada rueda 36 radios, la bicicleta necesita 72 radios. El miembro recursivo acumula el producto:

```text
cantidad_total(hijo) = cantidad_total(padre) × cantidad(padre → hijo)
```

Como una pieza puede aparecer por **varios caminos** (los mismos tornillos en el cuadro y en el manillar), el total de cada pieza básica se obtiene después **sumando** sus apariciones en la consulta principal (`GROUP BY pieza`). Este es un caso en el que **sí** se quieren todos los caminos (con `UNION ALL`), porque cada uno aporta su cantidad.

---

## 5. Conceptos técnicos importantes

### 5.1. CTE recursiva frente a `CONNECT BY`

| Aspecto | CTE recursiva | `CONNECT BY` (Oracle) |
| --- | --- | --- |
| Estándar SQL | Sí | No |
| Portabilidad | PostgreSQL, Oracle 11g R2+, SQL Server, MySQL 8+, etc. | Solo Oracle (y algunos motores que lo imitan) |
| Orden en profundidad | Con `SEARCH DEPTH FIRST` u ordenando por ruta | Por defecto; `ORDER SIBLINGS BY` para hermanos |
| Acumular valores a lo largo del camino (productos, sumas, rutas) | Natural: cualquier expresión en el miembro recursivo | Limitado: `SYS_CONNECT_BY_PATH` para cadenas; para cálculos, trucos o funciones adicionales |
| Varias tablas en la recursión | Sí, el miembro recursivo puede unir varias tablas | Con limitaciones (joins evaluados antes de la jerarquía) |
| Generación de series | Sí | `CONNECT BY LEVEL` |
| Detección de ciclos | Cláusula `CYCLE`; en Oracle, error automático | `NOCYCLE`, `CONNECT_BY_ISCYCLE`; error automático sin `NOCYCLE` |
| Rendimiento en Oracle | Bueno | Muy optimizado tras décadas de uso; a menudo algo más eficiente para jerarquías simples |

Recomendación general: **CTE recursivas** para código nuevo y portable, y para cálculos acumulados a lo largo del camino; **`CONNECT BY`** es perfectamente válido en código Oracle existente o para jerarquías simples donde su sintaxis es más concisa. Al migrar de Oracle a PostgreSQL, todo `CONNECT BY` debe reescribirse como CTE recursiva.

### 5.2. Índices para consultas recursivas

| Recorrido | Índice necesario |
| --- | --- |
| Hacia abajo (descendientes) | Sobre la columna del **padre** (`jefe_id`), que normalmente es una clave foránea **sin índice automático** ([S4D4](S4D4_RESTRICCIONES.md)) |
| Hacia arriba (ancestros) | Sobre la columna del **nodo** (`empleado_id`), normalmente la clave primaria |
| Raíces (`jefe_id IS NULL`) | En Oracle, los índices B-tree no incluyen entradas con todas las columnas NULL; para localizar raíces rápidamente se usa un índice compuesto con una constante (`(jefe_id, 0)`) o un índice basado en función. En PostgreSQL, el B-tree sí indexa NULL; un índice parcial (`WHERE jefe_id IS NULL`) es una opción compacta |

### 5.3. Integridad de las jerarquías

Las consultas recursivas son tan fiables como los datos que recorren:

- Una **clave foránea** de `padre_id` hacia la misma tabla garantiza que todo padre existe.
- Una restricción `CHECK (padre_id <> id)` evita que un nodo sea su propio padre (el ciclo más simple).
- Los **ciclos más largos** no pueden impedirse con restricciones declarativas: requieren un trigger (que recorra los ancestros del nuevo padre antes de aceptar el cambio) o validación en la aplicación. Una consulta recursiva periódica con detección de ciclos sirve para **auditar** la integridad.
- Si la estructura debe tener **una sola raíz**, se puede garantizar con un índice único parcial (PostgreSQL: `CREATE UNIQUE INDEX ... ((true)) WHERE padre_id IS NULL`) o un índice único basado en función (Oracle).

### 5.4. Límites y protección frente a recursiones descontroladas

Ningún motor impone por defecto un número máximo de iteraciones para las CTE recursivas (a diferencia de otros motores, como SQL Server, con `MAXRECURSION`). Las protecciones son:

- **Condición de profundidad** en el miembro recursivo (`WHERE nivel < 50`), que debe estar en **todas** las consultas recursivas sobre datos que podrían contener ciclos o ser más profundos de lo esperado.
- **Detección de ciclos** (`CYCLE`, `NOCYCLE`, o ruta manual).
- **Límites de tiempo y recursos:** `statement_timeout` y `temp_file_limit` en PostgreSQL; perfiles y **Resource Manager** en Oracle.

### 5.5. Consultas recursivas sobre el diccionario de datos

Muchos catálogos del sistema son, en sí mismos, grafos que el DBA necesita recorrer:

| Problema | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Cadenas de bloqueo (quién bloquea a quién, hasta la sesión raíz) | `pg_blocking_pids(pid)` en `pg_stat_activity` | `V$SESSION.BLOCKING_SESSION` (y `FINAL_BLOCKING_SESSION` desde 11g R2) |
| Dependencias entre objetos (vistas sobre vistas, funciones) | `pg_depend` + `pg_rewrite` | `DBA_DEPENDENCIES` |
| Roles concedidos a roles | `pg_auth_members` | `DBA_ROLE_PRIVS` |
| Jerarquía de particiones | `pg_inherits`; funciones `pg_partition_tree()`, `pg_partition_ancestors()` | `DBA_TAB_PARTITIONS`, `DBA_TAB_SUBPARTITIONS` |
| Orden de tablas según claves foráneas | `pg_constraint` (`contype = 'f'`) | `DBA_CONSTRAINTS` (`CONSTRAINT_TYPE = 'R'`) |

Algunos de estos grafos **pueden tener ciclos** legítimos (dos tablas con claves foráneas cruzadas; roles que se otorgan mutuamente en motores que lo permiten), por lo que las consultas deben incluir control de ciclos.

---

## 6. Ejemplos ilustrativos

### 6.1. Organigrama completo con nivel, ruta y orden en profundidad

```sql
-- PostgreSQL 14+
WITH RECURSIVE organigrama (empleado_id, nombre, jefe_id, nivel, ruta) AS (
    SELECT empleado_id, nombre, jefe_id, 1, CAST(nombre AS text)
    FROM   empleado
    WHERE  jefe_id IS NULL
    UNION ALL
    SELECT e.empleado_id, e.nombre, e.jefe_id, o.nivel + 1, o.ruta || ' > ' || e.nombre
    FROM   empleado e
    JOIN   organigrama o ON e.jefe_id = o.empleado_id
)
SEARCH DEPTH FIRST BY nombre SET orden
SELECT repeat('    ', nivel - 1) || nombre AS arbol, nivel, ruta
FROM   organigrama
ORDER  BY orden;
```

```sql
-- Oracle con CONNECT BY
SELECT LPAD(' ', 4 * (LEVEL - 1)) || nombre          AS arbol,
       LEVEL                                          AS nivel,
       SUBSTR(SYS_CONNECT_BY_PATH(nombre, ' > '), 4)  AS ruta,
       CONNECT_BY_ISLEAF                              AS es_hoja
FROM   empleado
START WITH jefe_id IS NULL
CONNECT BY PRIOR empleado_id = jefe_id
ORDER SIBLINGS BY nombre;
```

```text
arbol                     nivel  ruta
------------------------  -----  ----------------------------------
Directora                   1    Directora
    Gerente A               2    Directora > Gerente A
        Analista 1          3    Directora > Gerente A > Analista 1
        Analista 2          3    Directora > Gerente A > Analista 2
    Gerente B               2    Directora > Gerente B
        Analista 3          3    Directora > Gerente B > Analista 3
```

`SEARCH DEPTH FIRST BY nombre` (PostgreSQL) y `ORDER SIBLINGS BY nombre` (Oracle) producen el mismo orden: cada jefe seguido de sus subordinados, y los hermanos ordenados alfabéticamente.

### 6.2. Cadena de mando de un empleado (recorrido hacia arriba)

```sql
-- Válido en ambos motores (añadir RECURSIVE en PostgreSQL)
WITH cadena (empleado_id, nombre, jefe_id, distancia) AS (
    SELECT empleado_id, nombre, jefe_id, 0
    FROM   empleado
    WHERE  empleado_id = 4711
    UNION ALL
    SELECT e.empleado_id, e.nombre, e.jefe_id, c.distancia + 1
    FROM   empleado e
    JOIN   cadena c ON e.empleado_id = c.jefe_id      -- el padre de la fila anterior
)
SELECT nombre, distancia FROM cadena ORDER BY distancia;
```

Cada iteración busca **un** empleado por clave primaria: tantas búsquedas como niveles tenga la cadena.

### 6.3. Explosión de una lista de materiales

```sql
-- PostgreSQL (en Oracle, quitar RECURSIVE)
-- composicion(producto_id, componente_id, cantidad): "cada unidad de producto_id lleva cantidad de componente_id"
WITH RECURSIVE explosion (componente_id, cantidad_total, nivel) AS (
    SELECT c.componente_id, c.cantidad, 1
    FROM   composicion c
    WHERE  c.producto_id = 'BICI-01'
    UNION ALL
    SELECT c.componente_id, e.cantidad_total * c.cantidad, e.nivel + 1
    FROM   composicion c
    JOIN   explosion e ON c.producto_id = e.componente_id
    WHERE  e.nivel < 20                                    -- protección de profundidad
)
SELECT x.componente_id, SUM(x.cantidad_total) AS unidades_necesarias
FROM   explosion x
WHERE  NOT EXISTS (SELECT 1 FROM composicion c         -- solo piezas básicas (hojas)
                   WHERE  c.producto_id = x.componente_id)
GROUP  BY x.componente_id
ORDER  BY x.componente_id;
```

- La cantidad se **multiplica** a lo largo del camino.
- La suma final agrupa las apariciones de una misma pieza por caminos distintos.
- La condición de nivel protege contra errores de datos (una pieza que, por error, se contiene a sí misma).

### 6.4. Control de ciclos

```sql
-- PostgreSQL 14+: cláusula CYCLE
WITH RECURSIVE rutas (origen, destino, km) AS (
    SELECT origen, destino, km FROM tramo WHERE origen = 'Cali'
    UNION ALL
    SELECT r.origen, t.destino, r.km + t.km
    FROM   rutas r
    JOIN   tramo t ON t.origen = r.destino
)
CYCLE destino SET es_ciclo USING camino
SELECT origen, destino, km, camino
FROM   rutas
WHERE  NOT es_ciclo;
```

```sql
-- PostgreSQL (cualquier versión): técnica manual con arreglo
WITH RECURSIVE rutas (origen, destino, km, visitados) AS (
    SELECT origen, destino, km, ARRAY[origen, destino]
    FROM   tramo WHERE origen = 'Cali'
    UNION ALL
    SELECT r.origen, t.destino, r.km + t.km, r.visitados || t.destino
    FROM   rutas r
    JOIN   tramo t ON t.origen = r.destino
    WHERE  NOT t.destino = ANY (r.visitados)              -- no volver a un nodo del camino
)
SELECT * FROM rutas;
```

```sql
-- Oracle: cláusula CYCLE
WITH rutas (origen, destino, km) AS (
    SELECT origen, destino, km FROM tramo WHERE origen = 'Cali'
    UNION ALL
    SELECT r.origen, t.destino, r.km + t.km
    FROM   rutas r
    JOIN   tramo t ON t.origen = r.destino
)
CYCLE destino SET es_ciclo TO 'S' DEFAULT 'N'
SELECT origen, destino, km FROM rutas WHERE es_ciclo = 'N';
```

Estas consultas enumeran **todos los caminos simples** desde Cali, cuyo número puede crecer exponencialmente en redes grandes (sección 4.2). Para calcular el camino **más corto** en redes reales, se usan herramientas especializadas.

### 6.5. Generación de series

```sql
-- PostgreSQL
SELECT d::date AS dia
FROM   generate_series(DATE '2026-12-01', DATE '2026-12-31', INTERVAL '1 day') AS d;
```

```sql
-- Oracle: generador clásico con CONNECT BY sobre dual
SELECT DATE '2026-12-01' + LEVEL - 1 AS dia
FROM   dual
CONNECT BY LEVEL <= 31;
```

### 6.6. Cadena de bloqueos hasta la sesión raíz

```sql
-- PostgreSQL: árbol de bloqueos a partir de las sesiones que bloquean y no están bloqueadas
WITH RECURSIVE bloqueos AS (
    SELECT a.pid, 0 AS nivel, ARRAY[a.pid] AS ruta, a.usename, a.state, a.query
    FROM   pg_stat_activity a
    WHERE  cardinality(pg_blocking_pids(a.pid)) = 0                -- no está bloqueada
    AND    EXISTS (SELECT 1 FROM pg_stat_activity b
                   WHERE  a.pid = ANY (pg_blocking_pids(b.pid)))  -- pero bloquea a alguien
    UNION ALL
    SELECT b.pid, k.nivel + 1, k.ruta || b.pid, b.usename, b.state, b.query
    FROM   bloqueos k
    JOIN   pg_stat_activity b ON k.pid = ANY (pg_blocking_pids(b.pid))
    WHERE  NOT b.pid = ANY (k.ruta)
)
SELECT repeat('  ', nivel) || pid AS arbol, usename, state, left(query, 60) AS consulta
FROM   bloqueos
ORDER  BY ruta;
```

```sql
-- Oracle: árbol de bloqueos con CONNECT BY sobre V$SESSION
SELECT LPAD(' ', 2 * (LEVEL - 1)) || s.sid AS arbol,
       s.username, s.status, s.event, s.sql_id
FROM   v$session s
WHERE  s.sid IN (SELECT blocking_session FROM v$session)       -- raíces y bloqueadores intermedios
   OR  s.blocking_session IS NOT NULL                          -- sesiones bloqueadas
START WITH s.blocking_session IS NULL
CONNECT BY NOCYCLE PRIOR s.sid = s.blocking_session;
```

Ambas muestran, para cada sesión que bloquea a otras sin estar bloqueada, el árbol de sesiones que esperan por ella. La sesión **raíz** es la que hay que investigar (normalmente una transacción abierta sin actividad; ver [S4D5](S4D5_TRANSACCIONES_BASICAS.md)). En Oracle RAC, se usaría `GV$SESSION` considerando también la instancia. `pg_blocking_pids` es costosa en sistemas con muchos bloqueos y no debe ejecutarse con alta frecuencia.

### 6.7. Objetos que dependen de una tabla

```sql
-- Oracle: todo lo que depende, directa o indirectamente, de VENTAS.PEDIDO
SELECT LPAD(' ', 2 * (LEVEL - 1)) || owner || '.' || name AS objeto, type, LEVEL
FROM   dba_dependencies
START WITH referenced_owner = 'VENTAS' AND referenced_name = 'PEDIDO'
CONNECT BY NOCYCLE PRIOR owner = referenced_owner
               AND PRIOR name  = referenced_name
               AND PRIOR type  = referenced_type;
```

Es la consulta que el DBA ejecuta **antes** de modificar o eliminar una tabla: muestra las vistas, procedimientos, paquetes y triggers que quedarán inválidos ([S4D3](S4D3_DDL_DML.md), sección 3.4). En PostgreSQL, el equivalente recorre `pg_depend` (y `pg_rewrite` para las vistas); `DROP ... RESTRICT` ya informa de las dependencias directas al fallar.

### 6.8. Orden de carga de tablas según claves foráneas

```sql
-- PostgreSQL: nivel de cada tabla en el grafo de claves foráneas del esquema 'ventas'
WITH RECURSIVE fk AS (
    SELECT conrelid AS hija, confrelid AS padre
    FROM   pg_constraint
    WHERE  contype = 'f'
    AND    connamespace = 'ventas'::regnamespace
    AND    conrelid <> confrelid                   -- ignorar autorreferencias
),
niveles (tabla, nivel, ruta) AS (
    SELECT c.oid, 0, ARRAY[c.oid]
    FROM   pg_class c
    WHERE  c.relnamespace = 'ventas'::regnamespace
    AND    c.relkind IN ('r', 'p')
    AND    NOT EXISTS (SELECT 1 FROM fk WHERE fk.hija = c.oid)   -- tablas sin padres
    UNION ALL
    SELECT fk.hija, n.nivel + 1, n.ruta || fk.hija
    FROM   niveles n
    JOIN   fk ON fk.padre = n.tabla
    WHERE  NOT fk.hija = ANY (n.ruta)              -- protección frente a ciclos
)
SELECT tabla::regclass AS tabla, MAX(nivel) AS orden_carga
FROM   niveles
GROUP  BY tabla
ORDER  BY orden_carga, tabla::regclass::text;
```

Una tabla debe cargarse **después** de todas las tablas a las que referencia: su nivel es el **máximo** de los caminos que llegan a ella. El orden de borrado o truncado es el inverso. Las tablas que forman ciclos de claves foráneas no aparecerán con un nivel definido y requieren tratamiento especial (restricciones diferibles, [S4D4](S4D4_RESTRICCIONES.md), sección 4.4).

---

## 7. Enfoque profesional DBA

- **Exigir protección en toda consulta recursiva de producción:** condición de profundidad máxima y control de ciclos cuando los datos lo admitan, además de límites de tiempo y espacio temporal.
- **Indexar las columnas de relación:** la columna del padre (normalmente una clave foránea sin índice automático) para recorridos hacia abajo; revisar los planes para confirmar búsquedas por índice en cada iteración.
- **Proteger la integridad de las jerarquías:** clave foránea autorreferencial, `CHECK (padre_id <> id)` y auditorías periódicas de ciclos con consultas recursivas.
- **Reconocer los operadores recursivos en los planes:** `Recursive Union` y `WorkTable Scan` (PostgreSQL); `RECURSIVE WITH PUMP`, `CONNECT BY WITH FILTERING` (Oracle). Tener en cuenta que las estimaciones de filas de las CTE recursivas son aproximadas.
- **Vigilar la explosión de caminos** en grafos que no son árboles, y proponer modelos alternativos (tabla de clausura, `ltree`) o herramientas de grafos cuando las consultas recursivas no escalen.
- **Usar consultas recursivas en la administración diaria:** árboles de bloqueo, análisis de impacto antes de cambios de esquema (dependencias), privilegios efectivos a través de roles anidados, orden de carga y borrado según claves foráneas.
- **Planificar migraciones:** cada `CONNECT BY`, `LEVEL`, `SYS_CONNECT_BY_PATH` y `CONNECT_BY_ROOT` de Oracle debe traducirse a CTE recursivas al migrar a PostgreSQL, validando el orden del resultado y el comportamiento ante ciclos (Oracle lanza error; PostgreSQL no se detiene).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Ciclo en los datos con `UNION ALL` (PostgreSQL) | Ejecución indefinida hasta agotar recursos | `CYCLE` (14+), ruta con arreglo, límite de nivel, `statement_timeout` |
| Ciclo en los datos (Oracle) | `ORA-32044` (CTE) u `ORA-01436` (`CONNECT BY`) | `CYCLE` o `NOCYCLE`, y corregir los datos si debían formar un árbol |
| Sin índice en la columna del padre | Un recorrido completo por nivel | Índice sobre la columna del padre |
| Grafo con varios caminos a un nodo | Crecimiento exponencial de filas | `UNION` (PostgreSQL) sin columnas de camino, lógica procedural o herramientas de grafos |
| Tipos del miembro ancla más estrechos que los del recursivo | Errores de tipo o longitud | `CAST` en el ancla |
| Filtro en el `WHERE` para excluir una rama | Solo elimina filas sueltas; los descendientes siguen | Filtro en el `CONNECT BY` o en el miembro recursivo |
| Resultado sin `ORDER BY` | Orden no garantizado | `SEARCH`, orden por ruta o `ORDER SIBLINGS BY` |
| `CONNECT BY LEVEL <= n` sobre una tabla de varias filas | Resultado multiplicado explosivamente | Usarlo solo sobre `dual` o con `PRIOR` adecuado |
| Agregados en el miembro recursivo | No permitidos | Agregar en la consulta principal |
| `UNION` en el miembro recursivo en Oracle | No admitido | `UNION ALL` + `CYCLE` o lógica explícita |
| Estimaciones de filas de la CTE recursiva | Planes desviados en la consulta principal | Revisar planes; materializar el resultado si se reutiliza |
| `CONNECT BY` en código a migrar | No existe en PostgreSQL | Reescritura como CTE recursiva |
| Raíces con `padre_id IS NULL` en índices B-tree de Oracle | No indexadas | Índice compuesto con constante o basado en función |
| Consultas recursivas frecuentes sobre jerarquías grandes y estables | Costo repetido | Ruta materializada, `ltree`, tabla de clausura o vista materializada |

---

## 9. Resumen conceptual

- Las **consultas recursivas** recorren estructuras jerárquicas y grafos de profundidad variable, normalmente almacenados como **lista de adyacencia** (cada fila apunta a su padre).
- Una **CTE recursiva** tiene un **miembro ancla** (punto de partida) y un **miembro recursivo** (que se une con la iteración anterior), separados por `UNION ALL` (o `UNION` en PostgreSQL).
- Se evalúa de forma **iterativa**: cada iteración procesa solo las filas de la anterior (**tabla de trabajo**) y termina cuando no se producen filas nuevas.
- **PostgreSQL** exige `WITH RECURSIVE`; **Oracle** usa `WITH` con lista de columnas obligatoria y solo `UNION ALL`.
- El miembro recursivo no admite agregados, `DISTINCT` ni referencias múltiples a la propia CTE; los tipos los fija el ancla.
- **`SEARCH DEPTH FIRST` / `BREADTH FIRST`** controlan el orden; **`CYCLE`** detecta y corta los ciclos (PostgreSQL 14+, Oracle 11g R2+). Oracle detecta ciclos por defecto con error; PostgreSQL **no**.
- **`CONNECT BY`** (Oracle) ofrece `START WITH`, `PRIOR`, `LEVEL`, `SYS_CONNECT_BY_PATH`, `CONNECT_BY_ROOT`, `CONNECT_BY_ISLEAF`, `NOCYCLE` y `ORDER SIBLINGS BY`; el `WHERE` filtra filas **después** de construir la jerarquía, sin podar ramas.
- El costo es un **join por iteración**: el índice sobre la columna de relación es imprescindible. En grafos con varios caminos, el número de filas puede crecer **exponencialmente**.
- Las consultas recursivas también **generan series** (`generate_series` en PostgreSQL; `CONNECT BY LEVEL` en Oracle).
- Para el DBA, resuelven problemas de administración: **cadenas de bloqueo**, **dependencias** entre objetos, **roles anidados**, **jerarquías de particiones** y **orden de carga** según claves foráneas.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — WITH Queries: Recursive Queries, Search Order, Cycle Detection](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-RECURSIVE)
- [PostgreSQL — SELECT: WITH Clause (`SEARCH`, `CYCLE`)](https://www.postgresql.org/docs/current/sql-select.html#SQL-WITH)
- [PostgreSQL — Set Returning Functions (`generate_series`)](https://www.postgresql.org/docs/current/functions-srf.html)
- [PostgreSQL — `ltree`](https://www.postgresql.org/docs/current/ltree.html)
- [PostgreSQL — System Information Functions (`pg_blocking_pids`, `pg_partition_tree`)](https://www.postgresql.org/docs/current/functions-info.html)
- [PostgreSQL — `pg_depend` catalog](https://www.postgresql.org/docs/current/catalog-pg-depend.html)
- [PostgreSQL — `pg_auth_members` catalog](https://www.postgresql.org/docs/current/catalog-pg-auth-members.html)
- [PostgreSQL 14 — Release Notes (`SEARCH` y `CYCLE`)](https://www.postgresql.org/docs/14/release-14.html)
- [pgRouting — Documentación](https://docs.pgrouting.org/)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Hierarchical Queries](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Hierarchical-Queries.html)
- [Oracle Database 19c — SQL Language Reference: Hierarchical Query Pseudocolumns](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Hierarchical-Query-Pseudocolumns.html)
- [Oracle Database 19c — SQL Language Reference: SYS_CONNECT_BY_PATH](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONNECT_BY_PATH.html)
- [Oracle Database 19c — SQL Language Reference: SELECT (Recursive Subquery Factoring, `search_clause`, `cycle_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 19c — Reference: `V$SESSION` (`BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)
- [Oracle Database 19c — Reference: `DBA_DEPENDENCIES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_DEPENDENCIES.html)
- [Oracle Database 23ai — Graph Developer's Guide for Property Graph (SQL/PGQ)](https://docs.oracle.com/en/database/oracle/property-graph/)
