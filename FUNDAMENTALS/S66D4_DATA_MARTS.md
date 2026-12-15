# Semana 66 · Día 4 — Arquitectura avanzada y sistemas distribuidos: Data Marts

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Data Marts: tipos, diseño con dimensiones conformadas y matriz de bus, implementación física, refresco, seguridad, rendimiento y gobierno
> **Tecnologías:** PostgreSQL 15–18 (esquemas, vistas, vistas materializadas, RLS, particionado), Oracle Database 19c/23ai (esquemas, vistas materializadas, Virtual Private Database, Data Redaction, Resource Manager), herramientas de BI y capas semánticas. Funciones con licencia y disponibilidad según versión.

---

## 1. Introducción

### 1.1 Definición

Un **Data Mart** es un subconjunto de datos analíticos **orientado a un área de negocio, proceso o grupo de usuarios** concreto (ventas, finanzas, recursos humanos, logística), diseñado para responder sus preguntas de forma sencilla y eficiente. Normalmente sigue un **modelo dimensional** (estrella, día 5), contiene los hechos y dimensiones relevantes para ese ámbito, y puede ser una parte lógica del Data Warehouse o un almacén físicamente separado.

### 1.2 Propósito

- **Simplificar** el acceso: los usuarios ven solo los datos y métricas de su ámbito, con nombres de negocio.
- **Mejorar el rendimiento** con estructuras y agregados adaptados a las consultas del área.
- **Aislar** cargas y responsabilidades (cada área con su mart, recursos y ritmo de evolución).
- **Controlar el acceso** a datos sensibles por área.
- **Acelerar** la entrega de valor (un mart puede construirse antes que un DW corporativo completo).

### 1.3 Importancia y contexto

El día 3 presentó el Data Warehouse y sus capas; el Data Mart es, en la mayoría de arquitecturas, la **capa de presentación** que consumen las herramientas de BI. Su diseño determina si la organización obtiene métricas **coherentes** entre áreas (gracias a las dimensiones conformadas) o una proliferación de "verdades" contradictorias. El día 5 detalla el modelado dimensional sobre el que se construyen.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de Data Marts

| Tipo | Origen de los datos | Ventajas | Riesgos |
|---|---|---|---|
| **Dependiente** | Alimentado desde el **Data Warehouse** corporativo | Coherencia con el resto; una sola integración | Depende de que el DW exista y avance |
| **Independiente** | Alimentado **directamente** desde las fuentes | Rápido de construir | Silos, métricas incoherentes, integración repetida |
| **Híbrido** | DW + fuentes adicionales propias del área | Flexibilidad | Requiere gobierno para no perder la coherencia |
| **Virtual / lógico** | Vistas o capa semántica sobre el DW, sin copia física | Sin duplicación, siempre actualizado | Rendimiento depende del DW |

### 2.2 Dimensiones conformadas y matriz de bus

- Una **dimensión conformada** es una dimensión (fecha, cliente, producto, tienda) **compartida** por varios marts con el mismo significado, claves y atributos (o subconjuntos coherentes).
- Permite **combinar** métricas de distintos marts (por ejemplo, ventas y devoluciones por producto y mes) con resultados coherentes (*drill-across*).
- La **matriz de bus** (Kimball) cruza los **procesos de negocio** (filas) con las **dimensiones** (columnas) y guía el diseño y la planificación incremental de marts integrados.

```text
                      Fecha  Producto  Cliente  Tienda  Proveedor  Empleado  Promoción
 Ventas                 ✔       ✔         ✔        ✔                  ✔          ✔
 Devoluciones           ✔       ✔         ✔        ✔
 Inventario             ✔       ✔                  ✔        ✔
 Compras                ✔       ✔                           ✔
 Nóminas (RR. HH.)      ✔                                              ✔
```

### 2.3 Contenido de un Data Mart

| Elemento | Descripción |
|---|---|
| Tablas de hechos del área | Medidas del proceso con su grano (día 5) |
| Dimensiones (conformadas y propias) | Contexto descriptivo |
| Agregados | Resúmenes precalculados para las consultas habituales |
| Vistas de negocio | Nombres comprensibles, columnas calculadas, filtros estándar |
| Métricas definidas | Coherentes con el glosario corporativo (capa semántica) |
| Seguridad | Roles, filtros por filas y columnas |

---

## 3. Arquitectura

### 3.1 Implementación física

| Opción | Descripción | Adecuada cuando |
|---|---|---|
| **Esquema por mart en la base de datos del DW** | `mart_ventas`, `mart_finanzas` con tablas, vistas y agregados | Opción habitual; comparte infraestructura y dimensiones |
| **Vistas sobre la capa de presentación** (mart virtual) | Sin copia física; vistas con nombres de negocio y seguridad | Volumen y rendimiento lo permiten |
| **Vistas materializadas / tablas de agregados** | Resúmenes refrescados tras cada carga | Consultas repetitivas sobre mucho volumen |
| **Base de datos o servicio separado** | Mart en otro servidor/motor (por ejemplo, un DW cloud o una base de datos del área) | Aislamiento de recursos, requisitos de soberanía/seguridad, área con cargas muy distintas |
| **Modelo semántico de la herramienta de BI** (por ejemplo, modelos importados en memoria) | Copia de los datos del mart en el motor de BI | Interactividad alta en volúmenes moderados |

### 3.2 Flujo de datos hacia los marts

```text
 DW: capa de integración ──► capa de presentación (hechos + dimensiones conformadas)
                                      │
             ┌────────────────────────┼─────────────────────────┐
             ▼                        ▼                         ▼
   mart_ventas (esquema)     mart_finanzas (esquema)     mart_rrhh (BD separada, acceso restringido)
   vistas de negocio          agregados contables         hechos de nóminas + dimensión empleado
   agregados diarios/mensuales cierre mensual             RLS/VPD por departamento
             │                        │                         │
             └──────────── capa semántica / herramientas de BI ─┘
```

### 3.3 Seguridad en los Data Marts

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Acceso por área | Esquemas + roles por mart (`GRANT USAGE`, `SELECT`) | Esquemas + roles |
| Restricción por filas (cada delegación ve su región) | **Row-Level Security** (políticas) | **Virtual Private Database** (`DBMS_RLS`), Real Application Security |
| Ocultar columnas sensibles | Vistas, privilegios por columna (`GRANT SELECT (col1, col2)`), extensión de anonimización | Privilegios por columna, **Data Redaction** (opción), vistas |
| Auditoría | pgAudit (S65D3) | Auditoría unificada |
| Contexto del usuario final (BI con cuenta de servicio) | Variables de sesión (`SET app.usuario`) usadas por políticas RLS; delegación de identidad desde la herramienta | `CLIENT_IDENTIFIER`/contextos de aplicación en políticas VPD |

### 3.4 Gestión de recursos

- Separar los recursos de cada mart (o de los usuarios de BI frente a las cargas): roles con límites (`work_mem`, `statement_timeout`, paralelismo) en PostgreSQL; **Resource Manager** y servicios en Oracle; almacenes de cómputo separados en DW cloud.
- Programar refrescos y cargas fuera de los periodos de mayor consulta o en recursos separados.

---

## 4. Funcionamiento interno

### 4.1 Refresco de los marts

| Mecanismo | Funcionamiento | Consideraciones |
|---|---|---|
| Vistas (virtual) | Siempre actualizadas | El coste se paga en cada consulta |
| Vistas materializadas (PostgreSQL) | `REFRESH MATERIALIZED VIEW [CONCURRENTLY]` completo tras la carga | `CONCURRENTLY` requiere un índice único y no bloquea las lecturas, pero es más lento |
| Vistas materializadas (Oracle) | Refresco rápido (logs, *partition change tracking*), completo o *out-of-place*; grupos de refresco | Reescritura de consultas sobre los agregados |
| Tablas de agregados mantenidas por el proceso de carga | `INSERT`/`MERGE` incremental de los periodos afectados | Control total; código a mantener |
| Copia a un almacén separado | Exportación/replicación tras la carga del DW | Latencia adicional |

El refresco forma parte de la **orquestación** de la carga (día 3): los marts se publican cuando sus datos de origen y sus pruebas de calidad están completos.

### 4.2 Consistencia de la publicación

- Publicar los datos de un mart de forma **atómica**: o se ven todos los datos de la carga del día, o ninguno (intercambio de particiones, refresco en una transacción, cambio de vistas a la nueva versión).
- Indicar a los usuarios la **frescura** de los datos (tabla de control con la última carga correcta, mostrada en los informes).

### 4.3 Rendimiento

| Técnica | Aplicación en marts |
|---|---|
| Agregados por niveles (día, mes, año) | Consultas de cuadros de mando |
| Particionado de hechos por fecha | Poda en consultas por periodo |
| Índices para las dimensiones más filtradas | Bitmap (Oracle), B-tree/BRIN (PostgreSQL) |
| Estadísticas tras el refresco | Planes correctos |
| Caché de la herramienta de BI / modelos importados | Interactividad |
| Reescritura con vistas materializadas (Oracle) | Uso transparente de agregados |

---

## 5. Conceptos técnicos importantes

### 5.1 Riesgos de los Data Marts

| Riesgo | Consecuencia | Mitigación |
|---|---|---|
| **Proliferación de marts independientes** | Silos, integraciones repetidas, costes | Gobierno, catálogo de marts, alimentación desde el DW |
| **Métricas divergentes** ("ventas" distinta en cada mart) | Desconfianza en los datos | Dimensiones conformadas, glosario y capa semántica común |
| **Dimensiones no conformadas** | Imposible combinar marts | Matriz de bus, propiedad de las dimensiones compartidas |
| **Copias de datos sensibles sin control** | Riesgo de privacidad y seguridad | Clasificación, seguridad por filas/columnas, auditoría |
| **Datos obsoletos sin aviso** | Decisiones con datos antiguos | Indicadores de frescura, alertas de carga |
| **Marts "muertos"** | Coste sin uso | Métricas de uso, retirada |

### 5.2 Autoservicio y capa semántica

- Las herramientas de BI (Power BI, Tableau, Looker, Oracle Analytics, Superset) definen **modelos semánticos**: relaciones, medidas calculadas, jerarquías, formatos.
- Una **capa semántica/de métricas** compartida (en la herramienta o independiente) evita que cada informe redefina las métricas.
- El DBA colabora en el rendimiento de las consultas generadas por esas herramientas (a menudo SQL poco óptimo) y en la seguridad de las cuentas de servicio.

### 5.3 Data Marts y data mesh

En enfoques de **data mesh**, cada dominio de negocio es responsable de publicar sus **productos de datos** (equivalentes a marts bien gobernados) con contratos, calidad y documentación, sobre una plataforma común. Las dimensiones conformadas siguen siendo necesarias para combinar productos de distintos dominios (identificadores y referencias comunes).

### 5.4 Ciclo de vida de un mart

```text
 1. Identificar el proceso de negocio y los usuarios (matriz de bus)
 2. Definir el grano, las dimensiones (conformadas) y las métricas (día 5)
 3. Implementar (esquema, tablas/vistas, agregados, seguridad) como código (migraciones, dbt, Terraform)
 4. Integrar en la orquestación de cargas (refresco, calidad, publicación atómica)
 5. Exponer en la capa semántica / BI; documentar en el catálogo
 6. Medir uso y rendimiento; evolucionar; retirar si deja de usarse
```

---

## 6. Ejemplos ilustrativos

### 6.1 Esquema de mart con vistas de negocio y privilegios (PostgreSQL)

```sql
CREATE SCHEMA mart_ventas;

CREATE VIEW mart_ventas.ventas AS
SELECT d.fecha, d.anio, d.mes, d.nombre_mes,
       p.nombre AS producto, p.categoria, p.marca,
       t.nombre AS tienda, t.region,
       c.segmento AS segmento_cliente,
       h.unidades, h.importe_neto AS ventas_netas, h.margen
FROM   dw.hechos_ventas h
JOIN   dw.dim_fecha    d ON d.fecha_key    = h.fecha_key
JOIN   dw.dim_producto p ON p.producto_key = h.producto_key
JOIN   dw.dim_tienda   t ON t.tienda_key   = h.tienda_key
JOIN   dw.dim_cliente  c ON c.cliente_key  = h.cliente_key;

CREATE ROLE lector_mart_ventas NOLOGIN;
GRANT USAGE ON SCHEMA mart_ventas TO lector_mart_ventas;
GRANT SELECT ON ALL TABLES IN SCHEMA mart_ventas TO lector_mart_ventas;
ALTER DEFAULT PRIVILEGES IN SCHEMA mart_ventas GRANT SELECT ON TABLES TO lector_mart_ventas;
```

**Qué representa:** un mart "virtual" sobre la capa de presentación del DW: vistas con nombres de negocio que ocultan las claves sustitutas y las uniones, y un rol de lectura limitado al esquema del mart (los usuarios no acceden a las tablas del DW directamente). Para que los usuarios del mart no necesiten permisos sobre `dw`, las vistas se ejecutan con los privilegios de su propietario (comportamiento por defecto de las vistas en PostgreSQL).

### 6.2 Agregado mensual con refresco concurrente (PostgreSQL)

```sql
CREATE MATERIALIZED VIEW mart_ventas.ventas_mes_region AS
SELECT d.anio, d.mes, t.region, p.categoria,
       SUM(h.unidades) AS unidades, SUM(h.importe_neto) AS ventas_netas, SUM(h.margen) AS margen
FROM   dw.hechos_ventas h
JOIN   dw.dim_fecha d    ON d.fecha_key    = h.fecha_key
JOIN   dw.dim_tienda t   ON t.tienda_key   = h.tienda_key
JOIN   dw.dim_producto p ON p.producto_key = h.producto_key
GROUP  BY d.anio, d.mes, t.region, p.categoria;

CREATE UNIQUE INDEX ON mart_ventas.ventas_mes_region (anio, mes, region, categoria);

-- Paso final de la carga diaria (orquestador)
REFRESH MATERIALIZED VIEW CONCURRENTLY mart_ventas.ventas_mes_region;
ANALYZE mart_ventas.ventas_mes_region;
```

**Qué representa:** el agregado que alimenta los cuadros de mando, refrescado tras la carga sin bloquear las consultas de los usuarios (gracias al índice único y `CONCURRENTLY`); las herramientas de BI consultan este agregado en lugar de la tabla de hechos.

### 6.3 Seguridad por filas: cada delegación ve su región

```sql
-- PostgreSQL: RLS sobre una tabla del mart (las políticas no se aplican a vistas directamente)
CREATE TABLE mart_ventas.ventas_detalle AS SELECT * FROM mart_ventas.ventas WHERE false;  -- estructura; la carga el proceso de publicación
ALTER TABLE mart_ventas.ventas_detalle ENABLE ROW LEVEL SECURITY;

CREATE POLICY por_region ON mart_ventas.ventas_detalle
  FOR SELECT TO lector_mart_ventas
  USING (region = current_setting('app.region', true));

-- La herramienta de BI, conectada con una cuenta de servicio, fija el contexto del usuario final
SET app.region = 'Norte';
SELECT region, SUM(ventas_netas) FROM mart_ventas.ventas_detalle GROUP BY region;   -- solo "Norte"
```

```sql
-- Oracle: VPD
CREATE OR REPLACE FUNCTION f_politica_region (p_esquema VARCHAR2, p_objeto VARCHAR2) RETURN VARCHAR2 AS
BEGIN
  RETURN 'region = SYS_CONTEXT(''CTX_BI'', ''REGION'')';
END;
/
BEGIN
  DBMS_RLS.ADD_POLICY(object_schema => 'MART_VENTAS', object_name => 'VENTAS_DETALLE',
                      policy_name => 'POL_REGION', function_schema => 'SEGURIDAD',
                      policy_function => 'F_POLITICA_REGION', statement_types => 'SELECT');
END;
/
```

**Qué representa:** la restricción por filas se aplica en la base de datos, de modo que ninguna consulta (de BI o ad hoc) puede saltársela; el contexto del usuario final lo establece la herramienta (variable de sesión en PostgreSQL, contexto de aplicación en Oracle). Debe protegerse que el usuario no pueda cambiar ese contexto por sí mismo (por ejemplo, fijándolo en una función de inicio de sesión o mediante un pooler que lo controle). En PostgreSQL, las políticas no se aplican al propietario de la tabla ni a roles con `BYPASSRLS`.

### 6.4 Tabla de control de frescura

```sql
CREATE TABLE mart_control.publicaciones (
  mart          text        NOT NULL,
  fecha_datos   date        NOT NULL,      -- datos completos hasta esta fecha
  publicado_en  timestamptz NOT NULL DEFAULT now(),
  filas         bigint,
  calidad_ok    boolean     NOT NULL,
  PRIMARY KEY (mart, fecha_datos)
);

-- Consulta usada por los informes y por una alerta (S60D4) si el mart está desactualizado
SELECT mart, max(fecha_datos) AS datos_hasta, max(publicado_en) AS ultima_publicacion
FROM   mart_control.publicaciones WHERE calidad_ok GROUP BY mart;
```

**Qué representa:** los usuarios saben hasta qué fecha están completos los datos que ven, y el equipo recibe una alerta si un mart no se publica a tiempo (SLA de datos).

---

## 7. Data Marts en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Separación lógica | Esquemas, roles | Esquemas, roles; PDB por área en multitenant |
| Agregados | Vistas materializadas (refresco completo/concurrente), tablas de agregados | Vistas materializadas con refresco rápido y **reescritura** |
| Seguridad por filas | **RLS** | **VPD**, Real Application Security, Label Security |
| Ocultar columnas | Privilegios por columna, vistas | Privilegios por columna, **Data Redaction** |
| Recursos | Parámetros por rol, réplicas | **Resource Manager**, servicios |
| Mart separado | Otra instancia, réplica lógica | Otra PDB/base de datos, Autonomous Data Warehouse |

---

## 8. Enfoque profesional DBA

- **Construir marts dependientes** del DW con **dimensiones conformadas** y una **matriz de bus** como guía.
- **Elegir la implementación** (virtual, esquema con agregados, separado) según volumen, rendimiento y aislamiento.
- **Integrar los refrescos** en la orquestación con publicación atómica e **indicadores de frescura**.
- **Aplicar la seguridad en la base de datos** (roles por mart, RLS/VPD, ocultación de columnas, auditoría).
- **Optimizar** con agregados, particionado, índices y estadísticas; colaborar con los equipos de BI en el SQL generado.
- **Gobernar**: catálogo de marts, métricas comunes, uso medido, retirada de marts sin uso.

---

## 9. Consideraciones técnicas

- **Los marts independientes** tienden a generar métricas contradictorias.
- **Las vistas materializadas de PostgreSQL** se refrescan completas.
- **RLS** no se aplica a propietarios ni a roles con `BYPASSRLS`; el contexto del usuario debe protegerse.
- **VPD, Data Redaction y Label Security** tienen requisitos de edición/licencia.
- **Las copias de datos sensibles** en marts multiplican la superficie de riesgo.
- **Las herramientas de BI** pueden generar consultas ineficientes o con cuentas compartidas.

---

## 10. Resumen conceptual

- Un **Data Mart** es un subconjunto analítico orientado a un área o proceso, normalmente **dimensional**.
- Tipos: **dependiente** (desde el DW), **independiente** (desde fuentes), **híbrido**, **virtual**.
- **Dimensiones conformadas** y **matriz de bus** garantizan coherencia y permiten combinar marts.
- Implementación: esquemas, **vistas de negocio**, **agregados/vistas materializadas**, almacenes separados, modelos semánticos de BI.
- Operación: **refresco** integrado en la carga, **publicación atómica**, **frescura** visible, **seguridad** (roles, **RLS/VPD**, columnas), **recursos**, **gobierno** (catálogo, métricas, uso).

---

## 11. Referencias y documentación

- Kimball, R. y Ross, M. *The Data Warehouse Toolkit* (Wiley), capítulos sobre la arquitectura de bus y dimensiones conformadas
- [Kimball Group — Dimensional Modeling Techniques (bus matrix, conformed dimensions)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)
- [PostgreSQL — Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Oracle Database Data Warehousing Guide 19c — Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/)
- [Oracle Database Security Guide — Using Oracle Virtual Private Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database Advanced Security Guide — Data Redaction](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- Dehghani, Z. *Data Mesh* (O'Reilly)
