# Semana 66 · Día 5 — Arquitectura avanzada y sistemas distribuidos: Modelado dimensional

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Modelado dimensional: hechos, dimensiones, grano, claves sustitutas, dimensiones de cambio lento, tipos de tablas de hechos y patrones avanzados, con su implementación en PostgreSQL y Oracle
> **Tecnologías:** PostgreSQL 15–18 (`MERGE` desde 15, particionado, BRIN), Oracle Database 19c/23ai (particionado, índices bitmap, restricciones `RELY`, `MERGE`, `CREATE DIMENSION`). Metodología de Ralph Kimball.

---

## 1. Introducción

### 1.1 Definición

El **modelado dimensional** es una técnica de diseño de bases de datos analíticas que organiza los datos en **hechos** (medidas numéricas de un proceso de negocio: importe vendido, unidades, duración) y **dimensiones** (el contexto descriptivo de esas medidas: cuándo, qué, quién, dónde, cómo). Su estructura típica es el **esquema en estrella**: una tabla de hechos central rodeada de tablas de dimensiones desnormalizadas. Fue popularizado por **Ralph Kimball** y es la base de la capa de presentación de la mayoría de Data Warehouses y Data Marts (días 3–4).

### 1.2 Propósito

- **Comprensibilidad**: un modelo que los usuarios de negocio entienden ("ventas por producto, tienda y fecha").
- **Rendimiento**: consultas analíticas sencillas (pocas uniones, filtros sobre dimensiones, agregación sobre hechos) que los motores optimizan bien (star transformation, hash joins, poda, día 2).
- **Historia**: registrar cómo eran los atributos en el momento de cada hecho (dimensiones de cambio lento).
- **Integración**: dimensiones conformadas que permiten combinar procesos (día 4).

### 1.3 Importancia y contexto

Esta lección cierra la semana de diseño analítico: el OLTP (día 1) se modela normalizado para escribir con integridad; la presentación analítica (días 2–4) se modela **dimensionalmente** para consultar. El DBA que diseña o revisa un DW debe dominar los conceptos de grano, tipos de hechos, SCD y sus implicaciones físicas (particionado, índices, cargas).

---

## 2. Fundamentos y conceptos

### 2.1 Proceso de diseño en cuatro pasos (Kimball)

```text
 1. Seleccionar el PROCESO DE NEGOCIO        (ventas en tienda, pedidos online, inventario diario)
 2. Declarar el GRANO                         (una fila por línea de ticket; una fila por producto, tienda y día)
 3. Identificar las DIMENSIONES               (fecha, producto, tienda, cliente, promoción, cajero)
 4. Identificar los HECHOS (medidas)          (unidades, importe bruto, descuento, importe neto, coste)
```

El **grano** es la decisión más importante: define qué representa exactamente una fila de la tabla de hechos. Debe declararse **antes** de elegir dimensiones y hechos, y todos los hechos de la tabla deben ser coherentes con él. El grano más **atómico** (máximo detalle) es el más flexible: cualquier agregación puede derivarse de él.

### 2.2 Hechos y medidas

| Tipo de medida | Definición | Ejemplo | Agregación |
|---|---|---|---|
| **Aditiva** | Se puede sumar en todas las dimensiones | Importe vendido, unidades | `SUM` en cualquier dimensión |
| **Semiaditiva** | Se puede sumar en algunas dimensiones, no en el tiempo | Saldo de cuenta, existencias | Suma por cuenta/almacén; en el tiempo, último valor o media |
| **No aditiva** | No se puede sumar | Precio unitario, porcentajes, ratios | Calcular a partir de componentes aditivos (`SUM(margen)/SUM(ventas)`) |

Buena práctica: almacenar los **componentes aditivos** (numerador y denominador) y calcular los ratios en la consulta o la capa semántica.

### 2.3 Tipos de tablas de hechos

| Tipo | Grano | Ejemplo | Características |
|---|---|---|---|
| **De transacción** | Un evento | Línea de ticket, movimiento bancario | La más común; muy grande; solo inserciones |
| **Instantánea periódica** | Estado al final de cada periodo | Existencias por producto, almacén y día; saldo mensual de cuentas | Densa (una fila por combinación y periodo aunque no haya actividad); medidas semiaditivas |
| **Instantánea acumulativa** | Una fila por instancia de un proceso con hitos | Pedido con fechas de alta, pago, envío, entrega | Se **actualiza** a medida que avanza el proceso; varias dimensiones de fecha; duraciones |
| **Sin hechos** (*factless*) | Relaciones o eventos sin medidas | Asistencia de alumnos a clases; productos en promoción cada día | Se cuentan filas; también para "lo que no ocurrió" (productos en promoción sin ventas) |
| **Agregada** | Resumen de otra tabla de hechos | Ventas por producto y mes | Rendimiento (vistas materializadas, día 2) |

### 2.4 Dimensiones

| Concepto | Descripción |
|---|---|
| **Atributos descriptivos** | Textos comprensibles para filtrar, agrupar y etiquetar (nombre del producto, categoría, marca, color) |
| **Desnormalización** | Las jerarquías (producto → subcategoría → categoría) en la misma tabla (esquema en estrella) |
| **Clave sustituta** (*surrogate key*) | Entero sin significado generado en el DW (`producto_key`), independiente de la clave natural del origen |
| **Clave natural / de negocio** | Identificador del origen (`codigo_producto`), conservado como atributo |
| **Fila "desconocido" / "no aplica"** | Miembros especiales (clave `-1`, `0`) para hechos sin valor en una dimensión (evita nulos en las claves ajenas) |
| **Dimensión de fecha** | Una fila por día con atributos de calendario (día de la semana, mes, trimestre, festivo, periodo fiscal); imprescindible |

### 2.5 Estrella frente a copo de nieve

| Esquema | Estructura | Ventajas | Inconvenientes |
|---|---|---|---|
| **Estrella** | Dimensiones desnormalizadas unidas directamente a los hechos | Consultas simples, menos uniones, mejor rendimiento, más comprensible | Redundancia en dimensiones (asumible: las dimensiones son pequeñas respecto a los hechos) |
| **Copo de nieve** (*snowflake*) | Dimensiones normalizadas en varias tablas (producto → subcategoría → categoría) | Menos redundancia | Más uniones, más complejo para usuarios y herramientas |

Recomendación de Kimball: **estrella**, salvo casos justificados (*outriggers* puntuales).

---

## 3. Arquitectura

### 3.1 Esquema en estrella de ejemplo (ventas)

```text
                           dim_fecha
                          (fecha_key, fecha, dia_semana, mes, trimestre, anio, festivo, ...)
                                 │
 dim_producto ─────────── hechos_ventas ─────────── dim_tienda
 (producto_key, codigo,    (fecha_key, producto_key,  (tienda_key, codigo, nombre,
  nombre, marca,            tienda_key, cliente_key,   ciudad, region, superficie, ...)
  subcategoria, categoria,  promocion_key,
  vigente_desde/hasta, ...) num_ticket [degenerada],
                            unidades, importe_bruto,
                            descuento, importe_neto, coste)
                                 │
 dim_promocion ──────────────────┼────────────────── dim_cliente
 (promocion_key, nombre,                            (cliente_key, codigo, segmento, provincia,
  tipo, medio, ...)                                  vigente_desde/hasta, version_actual, ...)
```

### 3.2 Dimensiones de cambio lento (SCD)

| Tipo | Tratamiento del cambio de un atributo | Historia | Uso |
|---|---|---|---|
| **Tipo 0** | No cambia nunca (se conserva el valor original) | Valor original | Atributos fijos (fecha de alta) |
| **Tipo 1** | **Sobrescribe** el valor | No | Correcciones, atributos cuya historia no interesa |
| **Tipo 2** | **Nueva fila** (nueva clave sustituta) con fechas de validez y marca de versión vigente | **Completa** | Atributos cuya historia afecta al análisis (segmento del cliente, región de la tienda) |
| **Tipo 3** | Columna adicional con el **valor anterior** | Limitada (un cambio) | Comparar "antes/después" de una reorganización |
| **Tipo 4** | Atributos muy cambiantes en una **minidimensión** separada | En la minidimensión | Atributos volátiles (rango de edad, nivel de ingresos) |
| **Tipo 6** (1+2+3) | Tipo 2 + columna con el valor **actual** actualizada en todas las versiones | Completa + vista actual | Analizar tanto "como era" como "como es ahora" |

Con **tipo 2**, cada hecho apunta a la versión de la dimensión **vigente en el momento del hecho**: las ventas de 2025 se atribuyen al segmento que tenía el cliente en 2025.

### 3.3 Patrones avanzados

| Patrón | Descripción | Ejemplo |
|---|---|---|
| **Dimensiones conformadas** | Compartidas entre tablas de hechos (día 4) | `dim_fecha`, `dim_producto` en ventas e inventario |
| **Dimensión con roles** (*role-playing*) | Una misma dimensión con varios significados en un hecho | `fecha_pedido_key`, `fecha_envio_key`, `fecha_entrega_key` → `dim_fecha` (vistas con nombres distintos) |
| **Dimensión degenerada** | Identificador de la transacción sin tabla de dimensión, guardado en el hecho | Número de ticket, número de pedido |
| **Dimensión basura** (*junk*) | Agrupa indicadores y códigos de baja cardinalidad en una dimensión | Combinaciones de `forma_pago`, `es_online`, `tipo_entrega` |
| **Minidimensión** | Atributos volátiles separados de una dimensión grande (tipo 4) | Perfil demográfico del cliente |
| **Outrigger** | Dimensión secundaria referenciada desde otra dimensión | Fecha de alta del cliente → `dim_fecha` |
| **Tabla puente** (*bridge*) | Relaciones muchos a muchos entre hechos y dimensiones (multivalor) o jerarquías variables | Varios diagnósticos por visita; cuentas con varios titulares (con factor de ponderación) |
| **Jerarquías** | Fijas (columnas en la dimensión) o variables/recursivas (tabla puente de jerarquía) | Producto → categoría; organigrama |
| **Hechos llegados tarde** | Hechos que llegan después de que la dimensión haya cambiado | Buscar la versión de la dimensión vigente en la fecha del hecho |
| **Dimensiones llegadas tarde** (*early-arriving facts*) | El hecho llega antes que su miembro de dimensión | Crear un miembro provisional (*inferred member*) y completarlo después |

---

## 4. Funcionamiento interno

### 4.1 Claves sustitutas: motivos

| Motivo | Explicación |
|---|---|
| Independencia de los sistemas de origen | Las claves naturales pueden cambiar, reutilizarse o colisionar entre fuentes |
| Historia (SCD tipo 2) | Una clave natural tiene varias versiones → varias claves sustitutas |
| Miembros especiales | Desconocido, no aplica, pendiente |
| Rendimiento | Enteros compactos en las claves ajenas de la (enorme) tabla de hechos |
| Integración | Varias fuentes con claves distintas para la misma entidad |

La **dimensión de fecha** suele usar una clave "inteligente" (`20261215`) por comodidad y para facilitar el particionado de los hechos.

### 4.2 Carga de hechos: búsqueda de claves sustitutas

```text
 Para cada fila de hechos de staging:
   fecha_key    ← dim_fecha por fecha
   producto_key ← dim_producto por codigo_producto AND fecha_hecho BETWEEN vigente_desde AND vigente_hasta
   cliente_key  ← dim_cliente por codigo_cliente (versión vigente en la fecha del hecho) o -1 si no existe
   ...
   INSERT en hechos (en la partición de la fecha)
```

Se hace en SQL masivo (uniones entre staging y dimensiones), no fila a fila. Las dimensiones se cargan **antes** que los hechos.

### 4.3 Implicaciones físicas

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Particionado de hechos | Por rango de fecha (`fecha_key` o fecha) | Por rango/intervalo de fecha; subparticiones si procede |
| Índices en hechos | B-tree en claves ajenas más filtradas, BRIN en fecha; uniones hash | **Índices bitmap locales** en cada clave ajena + star transformation |
| Restricciones FK | A menudo no declaradas (coste de carga) o validadas en la carga | Declaradas con **`RELY DISABLE NOVALIDATE`**: el optimizador las usa (eliminación de uniones, reescrituras) sin coste de validación |
| Dimensiones | Índice único en la clave sustituta; índice en clave natural + vigencia | Ídem; `CREATE DIMENSION` para jerarquías (reescritura con vistas materializadas) |
| Compresión | Extensiones columnares | Compresión básica/avanzada/HCC en particiones de hechos |
| Estadísticas | Tras cada carga; estadísticas extendidas entre columnas correlacionadas de dimensiones | Incrementales en hechos particionados |

### 4.4 Consultas típicas sobre una estrella

```sql
SELECT d.anio, d.trimestre, p.categoria, t.region,
       SUM(h.importe_neto) AS ventas, SUM(h.unidades) AS unidades
FROM   hechos_ventas h
JOIN   dim_fecha d    ON d.fecha_key = h.fecha_key
JOIN   dim_producto p ON p.producto_key = h.producto_key
JOIN   dim_tienda t   ON t.tienda_key = h.tienda_key
WHERE  d.anio = 2026 AND p.categoria = 'Electrónica'
GROUP  BY d.anio, d.trimestre, p.categoria, t.region;
```

Patrón: **filtros** sobre atributos de dimensiones, **uniones** por claves sustitutas, **agregación** de medidas de hechos. El optimizador filtra las dimensiones (pequeñas) y las usa para seleccionar hechos (hash join, star transformation, poda por la dimensión de fecha).

---

## 5. Conceptos técnicos importantes

### 5.1 Errores de diseño frecuentes

| Error | Consecuencia |
|---|---|
| No declarar el grano o mezclar granos en una tabla de hechos | Dobles contabilizaciones, resultados incorrectos |
| Grano demasiado agregado | Imposible responder preguntas de detalle |
| Almacenar ratios en lugar de componentes aditivos | Agregaciones incorrectas |
| Sumar medidas semiaditivas en el tiempo | Saldos o existencias multiplicados |
| Claves naturales del origen como claves de dimensión | Sin historia, colisiones, problemas al cambiar el origen |
| SCD tipo 1 donde se necesitaba historia | Análisis históricos distorsionados |
| Dimensiones con atributos codificados sin descripción | Modelo incomprensible para usuarios |
| Copo de nieve excesivo | Consultas complejas y lentas |
| Nulos en claves ajenas de hechos | Uniones que pierden filas; usar miembros "desconocido" |
| Uniones entre tablas de hechos directamente | Resultados incorrectos (*fan trap*); combinar por dimensiones conformadas (*drill-across*) |

### 5.2 Modelado dimensional frente a otros modelos

| Modelo | Uso |
|---|---|
| **3FN** | OLTP y capa de integración (Inmon) |
| **Data Vault** | Capa de integración auditable y adaptable (día 3) |
| **Dimensional (estrella)** | Capa de presentación, consumo analítico |
| **Tabla ancha única** (*one big table*) | Algunas plataformas columnares modernas desnormalizan aún más para consultas sencillas; se pierde la gestión de dimensiones y la historia controlada |

### 5.3 Dimensión de fecha completa

| Atributo | Ejemplo |
|---|---|
| `fecha_key`, `fecha` | 20261215, 2026-12-15 |
| Día de la semana (número, nombre), fin de semana | 2, martes, no |
| Día del mes, del año | 15, 349 |
| Semana ISO, mes (número, nombre), trimestre, año | 51, 12, diciembre, T4, 2026 |
| Periodo fiscal (mes, trimestre, año fiscal) | Según la organización |
| Festivo (nacional, regional), día laborable | Según calendario |
| Indicadores relativos (se recalculan a diario, o en vistas) | Mes actual, año anterior, últimos 30 días |

Se genera una vez para un rango amplio (por ejemplo, 1990–2050) y se completa con los calendarios de festivos.

### 5.4 Pruebas del modelo

- **Recuentos y sumas** de la tabla de hechos frente al origen para el mismo periodo.
- **Integridad**: todas las claves ajenas de los hechos existen en las dimensiones; sin nulos.
- **SCD**: para cada clave natural, exactamente una versión vigente; fechas de validez sin solapamientos ni huecos.
- **Grano**: unicidad de la combinación que define el grano (por ejemplo, ticket + línea).
- Automatizadas en las transformaciones (dbt tests, día 3).

---

## 6. Ejemplos ilustrativos

### 6.1 DDL de un esquema en estrella (PostgreSQL)

```sql
CREATE TABLE dw.dim_fecha (
  fecha_key      int PRIMARY KEY,          -- AAAAMMDD
  fecha          date NOT NULL UNIQUE,
  dia_semana     smallint NOT NULL,
  nombre_dia     text NOT NULL,
  es_fin_semana  boolean NOT NULL,
  mes            smallint NOT NULL,
  nombre_mes     text NOT NULL,
  trimestre      smallint NOT NULL,
  anio           smallint NOT NULL,
  es_festivo     boolean NOT NULL DEFAULT false
);

CREATE TABLE dw.dim_cliente (
  cliente_key     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  codigo_cliente  text NOT NULL,                     -- clave natural
  segmento        text NOT NULL,                     -- SCD tipo 2
  provincia       text NOT NULL,                     -- SCD tipo 2
  segmento_actual text NOT NULL,                     -- tipo 6: valor actual en todas las versiones
  email_hash      text,                              -- tipo 1 (sin historia); sin datos personales en claro
  vigente_desde   date NOT NULL,
  vigente_hasta   date NOT NULL DEFAULT DATE '9999-12-31',
  es_vigente      boolean NOT NULL DEFAULT true
);
CREATE UNIQUE INDEX ON dw.dim_cliente (codigo_cliente) WHERE es_vigente;    -- una única versión vigente
CREATE INDEX ON dw.dim_cliente (codigo_cliente, vigente_desde, vigente_hasta);

CREATE TABLE dw.hechos_ventas (
  fecha_key     int    NOT NULL,
  producto_key  bigint NOT NULL,
  tienda_key    bigint NOT NULL,
  cliente_key   bigint NOT NULL,           -- -1 = desconocido
  promocion_key bigint NOT NULL,           -- 0 = sin promoción
  num_ticket    text   NOT NULL,           -- dimensión degenerada
  linea         smallint NOT NULL,
  unidades      int    NOT NULL,
  importe_bruto numeric(12,2) NOT NULL,
  descuento     numeric(12,2) NOT NULL,
  importe_neto  numeric(12,2) NOT NULL,
  coste         numeric(12,2) NOT NULL
) PARTITION BY RANGE (fecha_key);
-- Grano: una fila por línea de ticket → unicidad (fecha_key, num_ticket, linea) validada en la carga
```

**Qué representa:** dimensiones con claves sustitutas, una dimensión de cliente con SCD tipo 2 (fechas de validez, versión vigente garantizada por un índice único parcial) y tipo 6 (`segmento_actual`), y una tabla de hechos particionada por fecha con dimensión degenerada, grano documentado y medidas aditivas (el margen se calcula como `importe_neto - coste`).

### 6.2 Carga de una dimensión SCD tipo 2 (PostgreSQL 15+)

```sql
BEGIN;
-- 1. Cerrar las versiones vigentes cuyos atributos de tipo 2 han cambiado
UPDATE dw.dim_cliente d
SET    vigente_hasta = s.fecha_cambio - 1, es_vigente = false
FROM   staging.clientes s
WHERE  d.codigo_cliente = s.codigo_cliente AND d.es_vigente
AND    (d.segmento, d.provincia) IS DISTINCT FROM (s.segmento, s.provincia);

-- 2. Insertar nuevas versiones (clientes nuevos o con cambios)
INSERT INTO dw.dim_cliente (codigo_cliente, segmento, provincia, segmento_actual, email_hash, vigente_desde)
SELECT s.codigo_cliente, s.segmento, s.provincia, s.segmento, s.email_hash, s.fecha_cambio
FROM   staging.clientes s
WHERE  NOT EXISTS (SELECT 1 FROM dw.dim_cliente d WHERE d.codigo_cliente = s.codigo_cliente AND d.es_vigente);

-- 3. Tipo 1 y tipo 6: actualizar en TODAS las versiones del cliente
UPDATE dw.dim_cliente d
SET    segmento_actual = s.segmento, email_hash = s.email_hash
FROM   staging.clientes s
WHERE  d.codigo_cliente = s.codigo_cliente
AND    (d.segmento_actual, d.email_hash) IS DISTINCT FROM (s.segmento, s.email_hash);
COMMIT;
```

**Qué representa:** el procedimiento clásico de SCD tipo 2 en una transacción: cerrar las versiones que cambian, insertar las nuevas versiones (y los clientes nuevos) y propagar los atributos de tipo 1/6 a todas las versiones. `IS DISTINCT FROM` compara correctamente los nulos. Es idempotente si se ejecuta dos veces con el mismo lote (la segunda vez no hay diferencias).

### 6.3 Carga de hechos con búsqueda de claves y miembro desconocido

```sql
INSERT INTO dw.hechos_ventas
  (fecha_key, producto_key, tienda_key, cliente_key, promocion_key, num_ticket, linea,
   unidades, importe_bruto, descuento, importe_neto, coste)
SELECT to_char(s.fecha, 'YYYYMMDD')::int,
       p.producto_key,
       t.tienda_key,
       COALESCE(c.cliente_key, -1),
       COALESCE(pr.promocion_key, 0),
       s.num_ticket, s.linea, s.unidades, s.importe_bruto, s.descuento,
       s.importe_bruto - s.descuento, s.coste
FROM   staging.lineas_ticket s
JOIN   dw.dim_producto p  ON p.codigo_producto = s.codigo_producto
                         AND s.fecha BETWEEN p.vigente_desde AND p.vigente_hasta
JOIN   dw.dim_tienda   t  ON t.codigo_tienda = s.codigo_tienda
                         AND s.fecha BETWEEN t.vigente_desde AND t.vigente_hasta
LEFT   JOIN dw.dim_cliente c ON c.codigo_cliente = s.codigo_cliente
                            AND s.fecha BETWEEN c.vigente_desde AND c.vigente_hasta
LEFT   JOIN dw.dim_promocion pr ON pr.codigo_promocion = s.codigo_promocion;
```

**Qué representa:** los hechos se asocian a la versión de cada dimensión **vigente en la fecha del hecho** (correcto también para hechos llegados tarde; unir por `es_vigente` los asignaría a la versión actual, por ejemplo a la región nueva de una tienda); los clientes no identificados (ventas anónimas) y las ventas sin promoción apuntan a miembros especiales en lugar de a nulos. Las uniones internas con producto y tienda deberían complementarse con una comprobación de filas rechazadas (claves sin correspondencia) para no perder hechos en silencio.

### 6.4 Oracle: hechos particionados, bitmaps y restricciones RELY

```sql
CREATE TABLE hechos_ventas (
  fecha_key NUMBER(8) NOT NULL, producto_key NUMBER NOT NULL, tienda_key NUMBER NOT NULL,
  cliente_key NUMBER NOT NULL, num_ticket VARCHAR2(20) NOT NULL, linea NUMBER(4) NOT NULL,
  unidades NUMBER NOT NULL, importe_neto NUMBER(12,2) NOT NULL, coste NUMBER(12,2) NOT NULL)
PARTITION BY RANGE (fecha_key) INTERVAL (100)          -- un intervalo cada 100 unidades de clave (aprox. mensual sobre AAAAMMDD)
  (PARTITION p_inicial VALUES LESS THAN (20200101))
COMPRESS FOR QUERY LOW;                                  -- HCC en Exadata/Autonomous; en otros entornos ROW STORE COMPRESS

CREATE BITMAP INDEX hv_producto_bix ON hechos_ventas (producto_key) LOCAL;
CREATE BITMAP INDEX hv_tienda_bix   ON hechos_ventas (tienda_key)   LOCAL;
CREATE BITMAP INDEX hv_cliente_bix  ON hechos_ventas (cliente_key)  LOCAL;

ALTER TABLE hechos_ventas ADD CONSTRAINT hv_producto_fk FOREIGN KEY (producto_key)
  REFERENCES dim_producto (producto_key) RELY DISABLE NOVALIDATE;
ALTER TABLE hechos_ventas ADD CONSTRAINT hv_tienda_fk FOREIGN KEY (tienda_key)
  REFERENCES dim_tienda (tienda_key) RELY DISABLE NOVALIDATE;
```

**Qué representa:** la implementación física típica en Oracle: hechos particionados por intervalo, comprimidos, con índices bitmap locales en las claves ajenas (star transformation, día 2) y claves ajenas **declaradas pero no aplicadas** (`RELY DISABLE NOVALIDATE`): el optimizador confía en ellas (eliminación de uniones, reescritura con vistas materializadas) sin el coste de validarlas en cada carga, porque la integridad la garantiza el proceso de carga. El intervalo numérico sobre una clave `AAAAMMDD` es una aproximación (los valores no son continuos); particionar por una columna de tipo `DATE` con `INTERVAL (NUMTOYMINTERVAL(1,'MONTH'))` es más preciso. Partitioning y algunas compresiones requieren licencia.

### 6.5 Instantánea acumulativa de pedidos

```sql
CREATE TABLE dw.hechos_pedidos_ciclo (
  pedido_num           text PRIMARY KEY,           -- una fila por pedido
  cliente_key          bigint NOT NULL,
  fecha_pedido_key     int NOT NULL,                -- roles de la dimensión de fecha
  fecha_pago_key       int NOT NULL DEFAULT 0,      -- 0 = aún no ocurrido
  fecha_envio_key      int NOT NULL DEFAULT 0,
  fecha_entrega_key    int NOT NULL DEFAULT 0,
  importe              numeric(12,2) NOT NULL,
  horas_hasta_pago     numeric,
  horas_hasta_entrega  numeric,
  estado_actual        text NOT NULL
);

-- Vistas de rol sobre la dimensión de fecha para las herramientas de BI
CREATE VIEW dw.dim_fecha_pedido  AS SELECT fecha_key AS fecha_pedido_key,  fecha AS fecha_pedido,  mes, anio FROM dw.dim_fecha;
CREATE VIEW dw.dim_fecha_entrega AS SELECT fecha_key AS fecha_entrega_key, fecha AS fecha_entrega, mes, anio FROM dw.dim_fecha;
```

**Qué representa:** una tabla de hechos que sigue el **ciclo de vida** de cada pedido: la fila se crea con el pedido y se **actualiza** al alcanzar cada hito (pago, envío, entrega), con duraciones calculadas para medir tiempos de proceso; las varias fechas usan la misma dimensión con distintos **roles**, expuestos como vistas para que las herramientas no se confundan. El miembro de fecha `0` ("aún no ocurrido") debe existir en `dim_fecha`.

---

## 7. Modelado dimensional en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Claves sustitutas | `IDENTITY` / secuencias | `IDENTITY` / secuencias |
| SCD | `UPDATE` + `INSERT`, `MERGE` (15+), índices únicos parciales para la versión vigente | `MERGE`, `UPDATE` + `INSERT` |
| Hechos | Particionado declarativo por rango; BRIN en fecha | Particionado por rango/intervalo; compresión |
| Índices en hechos | B-tree en FK selectivas | **Bitmap locales** + star transformation |
| Restricciones informativas | No existen restricciones "de confianza" sin validar para el optimizador (FK `NOT VALID` no se usan para eliminar uniones) | **`RELY DISABLE NOVALIDATE`** |
| Jerarquías | Columnas en la dimensión | Columnas + `CREATE DIMENSION` (reescritura) |
| Agregados | Vistas materializadas / tablas | Vistas materializadas con reescritura |

---

## 8. Enfoque profesional DBA

- **Aplicar el proceso de cuatro pasos** y **declarar el grano** explícitamente (preferiblemente atómico).
- **Diseñar estrellas** con dimensiones desnormalizadas, comprensibles, con **claves sustitutas** y **miembros especiales**.
- **Elegir el tipo de SCD** por atributo según las necesidades de análisis histórico.
- **Usar el tipo de tabla de hechos** adecuado (transacción, instantánea periódica, acumulativa, sin hechos) y tratar correctamente las medidas **semiaditivas** y **no aditivas**.
- **Aplicar patrones** (roles, degeneradas, basura, minidimensiones, puentes) cuando corresponda.
- **Implementar físicamente** con particionado por fecha, índices y restricciones adecuados a cada motor, cargas masivas y estadísticas.
- **Probar** grano, integridad, SCD y totales frente al origen.

---

## 9. Consideraciones técnicas

- **Mezclar granos** en una tabla de hechos produce resultados erróneos.
- **Las medidas semiaditivas** no se suman en el tiempo.
- **El SCD tipo 2** hace crecer las dimensiones y exige buscar la versión por fecha al cargar hechos.
- **Las restricciones `RELY`** confían en que la carga garantice la integridad (si no, resultados incorrectos).
- **Los índices bitmap** no son adecuados con DML concurrente.
- **Las claves inteligentes de fecha** no son continuas (atención en particionado por intervalos numéricos).
- **Particionado y compresión** de Oracle tienen requisitos de licencia.

---

## 10. Resumen conceptual

- El **modelado dimensional** organiza la analítica en **hechos** (medidas) y **dimensiones** (contexto) en **esquemas en estrella**.
- Proceso: **proceso de negocio → grano → dimensiones → hechos**; el **grano** es la decisión clave.
- Medidas **aditivas**, **semiaditivas**, **no aditivas**; tablas de hechos de **transacción**, **instantánea periódica**, **instantánea acumulativa**, **sin hechos**, **agregadas**.
- Dimensiones desnormalizadas con **claves sustitutas**, **miembros especiales**, **dimensión de fecha**; **SCD** tipos 0, 1, 2, 3, 4 y 6.
- Patrones: **conformadas**, **roles**, **degeneradas**, **basura**, **minidimensiones**, **outriggers**, **puentes**, hechos y dimensiones que llegan tarde.
- Implementación: particionado por fecha, índices (bitmap/BRIN/B-tree), restricciones `RELY` en Oracle, cargas masivas con búsqueda de claves y pruebas del modelo.

---

## 11. Referencias y documentación

- Kimball, R. y Ross, M. *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling* (Wiley), 3.ª ed.
- [Kimball Group — Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)
- [Oracle Database Data Warehousing Guide 19c (esquemas en estrella, dimensiones, RELY)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/)
- [Oracle Database SQL Language Reference — CREATE DIMENSION](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-DIMENSION.html)
- [PostgreSQL — MERGE](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [dbt — Snapshots (implementación de SCD tipo 2)](https://docs.getdbt.com/docs/build/snapshots)
