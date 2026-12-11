# `GRANT` y `REVOKE`: privilegios sobre objetos

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia el **sistema de privilegios** de PostgreSQL: los **tipos de privilegios** por clase de objeto (tablas, columnas, secuencias, bases de datos, esquemas, funciones, tipos, tablespaces, parámetros...), la regla de la **propiedad** y los privilegios implícitos, los **privilegios por defecto de `PUBLIC`**, la sintaxis y semántica de **`GRANT`** y **`REVOKE`** (incluidos `WITH GRANT OPTION`, `ON ALL ... IN SCHEMA`, `CASCADE`/`RESTRICT` y el papel del **concedente**), los **privilegios por defecto** para objetos futuros (`ALTER DEFAULT PRIVILEGES`), la representación interna (**ACL** y `aclitem`), las **vistas** y su modelo de seguridad (`security_invoker` desde la 15, `security_barrier`), la **seguridad por filas** (*row level security*), el privilegio **`MAINTAIN`** (17+), y las técnicas para **consultar y auditar** los privilegios. Los roles y sus pertenencias se estudiaron en [S16D1](S16D1_ROLES.md) y los usuarios en [S16D2](S16D2_USUARIOS.md); los privilegios sobre parámetros en [S15D1](S15D1_POSTGRESQL_CONF.md) (sección 2.7). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Los roles definen **quién**; los privilegios definen **qué puede hacer cada quién sobre cada objeto**. `GRANT` concede privilegios y `REVOKE` los retira. Parece sencillo, pero el sistema tiene matices que causan problemas frecuentes:

- Conceder `SELECT` sobre una tabla no basta: también hace falta `USAGE` sobre su **esquema** y `CONNECT` sobre la **base**.
- `GRANT SELECT ON ALL TABLES IN SCHEMA` afecta solo a las tablas **existentes**; las tablas nuevas no reciben el privilegio salvo que se configuren **privilegios por defecto**.
- Las **funciones** son ejecutables por **todos** (`PUBLIC`) por defecto.
- `REVOKE` puede no tener efecto si el privilegio llega por otra vía (otro concedente, un rol del que se es miembro, `PUBLIC`).
- Una **vista** accede a sus tablas con los privilegios de su **propietario**, no del usuario que la consulta (salvo `security_invoker`).

Un modelo de privilegios bien diseñado, basado en roles funcionales ([S16D1](S16D1_ROLES.md), sección 5.1), privilegios mínimos, privilegios por defecto y auditoría periódica, es la base de la seguridad de los datos.

---

## 2. Fundamentos y conceptos

### 2.1. Privilegios por tipo de objeto

| Privilegio | Abreviatura (ACL) | Aplicable a | Permite |
| --- | --- | --- | --- |
| `SELECT` | `r` | Tablas, vistas, columnas, secuencias, objetos grandes | Leer; en secuencias, `currval` |
| `INSERT` | `a` | Tablas, columnas | Insertar |
| `UPDATE` | `w` | Tablas, columnas, secuencias | Modificar; en secuencias, `nextval` y `setval`; también necesario para `SELECT ... FOR UPDATE` |
| `DELETE` | `d` | Tablas | Borrar |
| `TRUNCATE` | `D` | Tablas | Vaciar |
| `REFERENCES` | `x` | Tablas, columnas | Crear claves foráneas que las referencien |
| `TRIGGER` | `t` | Tablas | Crear disparadores sobre ellas |
| **`MAINTAIN`** | `m` | Tablas, vistas materializadas (17+) | `VACUUM`, `ANALYZE`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`, `REINDEX`, `LOCK TABLE` |
| `CREATE` | `C` | Bases (crear esquemas), esquemas (crear objetos), tablespaces | Crear objetos |
| `CONNECT` | `c` | Bases | Conectarse |
| `TEMPORARY` | `T` | Bases | Crear tablas temporales |
| `EXECUTE` | `X` | Funciones, procedimientos | Ejecutar |
| `USAGE` | `U` | Esquemas (acceder a sus objetos), secuencias (`currval`, `nextval`), tipos, dominios, lenguajes, servidores y contenedores de datos externos | Usar |
| `SET`, `ALTER SYSTEM` | `s`, `A` | Parámetros (15+) | Cambiar el parámetro |

`ALL PRIVILEGES` concede todos los aplicables al tipo de objeto.

### 2.2. Lo que hace falta para acceder a una tabla

```text
 Conectarse a la base ─────────► CONNECT en la base (PUBLIC lo tiene por defecto)
 Llegar al esquema ────────────► USAGE en el esquema
 Leer la tabla ────────────────► SELECT en la tabla (o en las columnas concretas)
 Insertar con columna serial ──► INSERT en la tabla + USAGE en la secuencia (salvo identidad: columnas IDENTITY no lo requieren)
 Pasar la seguridad por filas ─► Políticas RLS que lo permitan (si la tabla las tiene activadas)
```

Olvidar `USAGE` en el esquema es la causa más habitual de `permission denied for schema ...` tras conceder privilegios sobre las tablas.

### 2.3. Propiedad y privilegios implícitos

| Regla | Detalle |
| --- | --- |
| El **propietario** tiene todos los privilegios | No necesitan concederse; puede revocárselos a sí mismo (por ejemplo, para protegerse de errores), pero puede volver a concedérselos |
| Solo el propietario (o un superusuario, o un miembro del rol propietario) puede `ALTER`, `DROP`, `COMMENT`, cambiar el propietario o conceder privilegios sin `GRANT OPTION` | Los privilegios de modificación de estructura no son concedibles |
| Los **miembros** del rol propietario (con herencia) actúan como propietarios | Base del patrón de rol propietario ([S16D1](S16D1_ROLES.md), sección 5.1) |
| Los **superusuarios** omiten todas las comprobaciones | — |

### 2.4. Privilegios por defecto de `PUBLIC`

| Tipo de objeto | Privilegios concedidos a `PUBLIC` al crearlo |
| --- | --- |
| Base de datos | `CONNECT`, `TEMPORARY` |
| **Función, procedimiento** | **`EXECUTE`** |
| Lenguaje | `USAGE` |
| Tipo, dominio | `USAGE` |
| Esquema `public` en bases nuevas (15+) | `USAGE` |
| Tablas, vistas, secuencias, esquemas nuevos | Ninguno |

### 2.5. `GRANT` y `REVOKE`

```sql
GRANT privilegios ON objeto TO rol [, ...] [WITH GRANT OPTION] [GRANTED BY rol];
REVOKE [GRANT OPTION FOR] privilegios ON objeto FROM rol [, ...] [GRANTED BY rol] [CASCADE | RESTRICT];
```

| Elemento | Significado |
| --- | --- |
| `ON ALL TABLES / SEQUENCES / FUNCTIONS / PROCEDURES / ROUTINES IN SCHEMA s` | Todos los objetos **existentes** de ese tipo en el esquema |
| `WITH GRANT OPTION` | El destinatario puede, a su vez, conceder ese privilegio a otros |
| **Concedente** (*grantor*) | Cada privilegio se registra con quién lo concedió; un mismo privilegio puede estar concedido varias veces por distintos concedentes |
| `REVOKE ... CASCADE` | Revoca también los privilegios que el destinatario concedió a otros gracias a su `GRANT OPTION` |
| `REVOKE ... RESTRICT` (por defecto) | Falla si existen esas concesiones dependientes |
| Privilegios de columna | `GRANT SELECT (nombre, email) ON cliente TO soporte` |

Un `REVOKE` solo retira la concesión hecha **por el concedente actual** (o por el propietario, si quien revoca actúa como tal): si el privilegio también llega a través de `PUBLIC`, de otro concedente o de un rol del que el destinatario es miembro, **seguirá teniéndolo**.

### 2.6. Privilegios por defecto para objetos futuros

`ALTER DEFAULT PRIVILEGES` define qué privilegios recibirán los objetos que **un rol cree en el futuro**:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas
    GRANT SELECT ON TABLES TO erp_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas
    GRANT INSERT, UPDATE, DELETE ON TABLES TO erp_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas
    GRANT USAGE ON SEQUENCES TO erp_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner
    REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;        -- sin esquema: para todas las funciones que cree erp_owner
```

| Aspecto | Detalle |
| --- | --- |
| **`FOR ROLE`** | Los privilegios por defecto se aplican a los objetos creados **por ese rol** (por defecto, el rol que ejecuta el comando). Si los objetos los crea otro rol (por ejemplo, un desarrollador sin `SET ROLE` al propietario), **no** se aplican |
| `IN SCHEMA` | Limita a los objetos creados en ese esquema; sin `IN SCHEMA`, aplica a todos |
| Tipos de objeto | `TABLES`, `SEQUENCES`, `FUNCTIONS`/`ROUTINES`, `TYPES`, `SCHEMAS`, `LARGE OBJECTS` (18+) |
| Consulta | `pg_default_acl`; `\ddp` en `psql` |

La combinación de **rol propietario** + **`ALTER DEFAULT PRIVILEGES FOR ROLE` propietario** + despliegues hechos con `SET ROLE` propietario garantiza que todo objeto nuevo reciba automáticamente los privilegios correctos.

### 2.7. Vistas y seguridad

| Modelo | Comportamiento |
| --- | --- |
| **Por defecto** | La vista accede a las tablas con los privilegios de su **propietario**: el usuario solo necesita `SELECT` sobre la vista. Permite exponer un subconjunto de columnas o filas sin dar acceso a las tablas |
| **`security_invoker = true`** (15+) | La vista accede a las tablas con los privilegios del **usuario que la consulta** (y con sus políticas de seguridad por filas): el usuario necesita privilegios sobre las tablas subyacentes |
| **`security_barrier`** | Impide que funciones del usuario con efectos secundarios (por ejemplo, que filtran información en mensajes de error) se evalúen antes que las condiciones de la vista, evitando fugas de filas ocultas; necesario si la vista se usa para restringir filas |

### 2.8. Seguridad por filas

La **seguridad por filas** (*row level security*, RLS) añade, por tabla, **políticas** que filtran qué filas puede ver o modificar cada rol:

| Elemento | Detalle |
| --- | --- |
| Activación | `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` (y `FORCE ROW LEVEL SECURITY` para aplicarla también al propietario) |
| Políticas | `CREATE POLICY nombre ON tabla [FOR SELECT/INSERT/UPDATE/DELETE/ALL] TO roles USING (condición) [WITH CHECK (condición)]` |
| `USING` | Qué filas existentes son visibles o modificables |
| `WITH CHECK` | Qué filas nuevas o modificadas se aceptan |
| Políticas permisivas y restrictivas | Las permisivas se combinan con `OR`; las restrictivas (`AS RESTRICTIVE`), con `AND` |
| Sin políticas y RLS activada | Nadie ve filas (salvo el propietario sin `FORCE` y los roles con `BYPASSRLS`) |
| Uso típico | Multiinquilino (`tenant_id = current_setting('app.tenant')::int`), datos por departamento o región |

La RLS complementa a los privilegios de tabla (que siguen siendo necesarios) y tiene un coste en las consultas (las condiciones se añaden a cada acceso); su diseño se estudiará con más detalle en el módulo de seguridad.

---

## 3. Arquitectura y componentes

### 3.1. Listas de control de acceso (ACL)

Los privilegios de cada objeto se guardan en una columna **ACL** de su catálogo (`pg_class.relacl`, `pg_namespace.nspacl`, `pg_proc.proacl`, `pg_database.datacl`, `pg_attribute.attacl` para columnas...), como un arreglo de elementos `aclitem`:

```text
destinatario=privilegios/concedente

erp_ro=r/erp_owner              erp_ro tiene SELECT, concedido por erp_owner
erp_rw=arwd/erp_owner           INSERT, SELECT, UPDATE, DELETE
soporte=r*/erp_owner            SELECT con GRANT OPTION (el asterisco)
=r/erp_owner                    destinatario vacío = PUBLIC
erp_owner=arwdDxtm/erp_owner    el propietario, con todos los privilegios de tabla (m = MAINTAIN, 17+)
```

Una ACL **nula** significa "privilegios por defecto" (los del propietario más los de `PUBLIC` según el tipo de objeto). `aclexplode()` convierte una ACL en filas, y `acldefault()` muestra los privilegios por defecto de un tipo de objeto.

### 3.2. Vistas para consultar privilegios

| Fuente | Contenido |
| --- | --- |
| `\dp` / `\z` en `psql` | Privilegios de tablas, vistas, secuencias (y columnas) |
| `\dn+`, `\l+`, `\df+` | Privilegios de esquemas, bases y funciones |
| `\ddp` | Privilegios por defecto |
| `information_schema.role_table_grants`, `table_privileges`, `column_privileges`, `routine_privileges`, `usage_privileges` | Vistas estándar (solo muestran lo relacionado con el usuario actual y sus roles) |
| Catálogos + `aclexplode()` | Inventario completo (para superusuarios o roles con acceso al catálogo) |
| `has_table_privilege`, `has_column_privilege`, `has_schema_privilege`, `has_function_privilege`, `has_database_privilege`... | Privilegios **efectivos** de un rol (incluida la herencia) |

---

## 4. Funcionamiento interno

### 4.1. Comprobación de un privilegio

Para `SELECT nombre FROM ventas.cliente` ejecutado por `ana`:

1. ¿`ana` tiene `CONNECT` en la base? (al conectarse)
2. ¿Tiene `USAGE` en el esquema `ventas`? (al resolver el nombre)
3. ¿Tiene `SELECT` en la tabla `ventas.cliente`, o en la columna `nombre`? Se revisa la ACL de la tabla (y de la columna) buscando entradas para `ana`, para los roles de los que es miembro **con herencia** y para `PUBLIC`.
4. Si la tabla tiene RLS activada, se añaden las condiciones de las políticas aplicables a `ana`.
5. Si el acceso es a través de una vista, los pasos 2 a 4 para las tablas subyacentes se hacen con el **propietario de la vista** (o con `ana` si la vista es `security_invoker`).

### 4.2. Por qué un `REVOKE` "no funciona"

| Causa | Ejemplo | Solución |
| --- | --- | --- |
| El privilegio llega por **`PUBLIC`** | `REVOKE EXECUTE ON FUNCTION f FROM ana` no impide que `ana` la ejecute | `REVOKE EXECUTE ... FROM PUBLIC` |
| Llega por **pertenencia** a otro rol | `ana` es miembro de `erp_rw`, que tiene el privilegio | Revocar al rol o quitar la pertenencia |
| Fue concedido por **otro concedente** | Dos concesiones del mismo privilegio con distintos concedentes | `REVOKE ... GRANTED BY ...` o revocar como cada concedente |
| El rol es **propietario** o miembro del propietario | Privilegios implícitos | Cambiar la propiedad o la pertenencia |
| El rol es **superusuario** | Omite las comprobaciones | Quitar el atributo |

`has_table_privilege` con el rol afectado confirma si el privilegio efectivo desapareció.

### 4.3. Privilegios y dependencias en las bajas

Los privilegios concedidos **a** un rol y **por** un rol (como concedente) crean dependencias registradas en `pg_shdepend`: por eso `DROP ROLE` falla mientras existan, y `DROP OWNED BY` los elimina en la base actual ([S16D1](S16D1_ROLES.md), sección 4.2).

---

## 5. Conceptos técnicos importantes

### 5.1. Endurecimiento de los privilegios por defecto

| Acción | Motivo |
| --- | --- |
| `REVOKE CONNECT ON DATABASE x FROM PUBLIC` y conceder a los roles de la aplicación | Que solo los roles previstos se conecten a cada base |
| `REVOKE TEMPORARY ON DATABASE x FROM PUBLIC` donde no se necesite | Evitar tablas temporales arbitrarias |
| `REVOKE CREATE ON SCHEMA public FROM PUBLIC` (bases anteriores a la 15) | Evitar suplantaciones por `search_path` |
| `REVOKE ALL ON SCHEMA public FROM PUBLIC` si no se usa | Reducir superficie |
| `ALTER DEFAULT PRIVILEGES ... REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC` | Las funciones nuevas no son ejecutables por todos |
| Revocar `EXECUTE` de funciones `SECURITY DEFINER` y conceder solo a quien corresponda | Capacidades controladas |

### 5.2. Patrones de privilegios

| Rol funcional | Privilegios |
| --- | --- |
| Lectura (`<sistema>_ro`) | `CONNECT` en la base, `USAGE` en los esquemas, `SELECT` en tablas, vistas y secuencias (existentes y por defecto) |
| Escritura (`<sistema>_rw`) | Lo anterior (por pertenencia) + `INSERT`, `UPDATE`, `DELETE` en tablas, `USAGE` en secuencias |
| Ejecución (`<sistema>_exec`) | `EXECUTE` en las funciones de la API (cuando el acceso es solo mediante funciones) |
| Mantenimiento | `MAINTAIN` (17+) en tablas concretas o `pg_maintain` |
| Auditoría o análisis global | `pg_read_all_data` (14+) en lugar de concesiones tabla a tabla |
| API por funciones | Sin privilegios sobre tablas; `EXECUTE` sobre funciones `SECURITY DEFINER` con `search_path` fijado |

### 5.3. Privilegios de columna, vistas o RLS

| Necesidad | Mecanismo recomendado |
| --- | --- |
| Ocultar columnas sensibles (salario, documento) | Privilegios de **columna** o **vista** con las columnas permitidas |
| Ocultar filas a ciertos usuarios (por región, por inquilino) | **RLS**, o vistas con `security_barrier` |
| Datos enmascarados (mostrar parcialmente) | Vistas con expresiones, o extensiones de enmascaramiento |
| Acceso solo mediante operaciones controladas | Funciones `SECURITY DEFINER` |

Los privilegios de columna tienen una limitación práctica: `SELECT *` falla para quien no tiene privilegio sobre todas las columnas, lo que puede romper aplicaciones; las vistas suelen ser más cómodas.

### 5.4. Privilegios en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Privilegios de sistema | Atributos de rol y roles predefinidos | Privilegios de sistema (`CREATE TABLE`, `SELECT ANY TABLE`, `ALTER ANY ...`) |
| Acceso a objetos de un esquema | `USAGE` en el esquema + privilegio en el objeto | Privilegio en el objeto (el esquema es el usuario) |
| Privilegios para objetos futuros | `ALTER DEFAULT PRIVILEGES` | Esquema completo: `GRANT SELECT ANY TABLE ON SCHEMA` (23ai) o roles y procedimientos |
| Funciones ejecutables por todos por defecto | Sí (`PUBLIC`) | No |
| Seguridad por filas | RLS (políticas) | Virtual Private Database (`DBMS_RLS`), Oracle Label Security, Real Application Security |
| Vistas | Privilegios del propietario (o del invocador con `security_invoker`) | Privilegios del propietario; necesita privilegios concedidos directamente (no por roles) para crear vistas sobre objetos de otros |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración completa de privilegios de una aplicación

```sql
-- Base: solo los roles de la aplicación se conectan
REVOKE CONNECT, TEMPORARY ON DATABASE erp FROM PUBLIC;
GRANT  CONNECT ON DATABASE erp TO erp_ro, erp_rw;

-- Esquema
GRANT USAGE ON SCHEMA ventas TO erp_ro;               -- erp_rw lo hereda (es miembro de erp_ro)

-- Objetos existentes
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO erp_ro;
GRANT SELECT ON ALL SEQUENCES IN SCHEMA ventas TO erp_ro;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA ventas TO erp_rw;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA ventas TO erp_rw;

-- Objetos futuros creados por el rol propietario
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas GRANT SELECT ON TABLES TO erp_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas GRANT SELECT ON SEQUENCES TO erp_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas GRANT INSERT, UPDATE, DELETE ON TABLES TO erp_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner IN SCHEMA ventas GRANT USAGE ON SEQUENCES TO erp_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_owner REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
```

### 6.2. Leer las ACL

```text
erp=> \dp ventas.pedido
                                    Access privileges
 Schema |  Name  | Type  |       Access privileges        | Column privileges | Policies
--------+--------+-------+--------------------------------+-------------------+----------
 ventas | pedido | table | erp_owner=arwdDxtm/erp_owner  +|                   |
        |        |       | erp_ro=r/erp_owner            +|                   |
        |        |       | erp_rw=awd/erp_owner           |                   |
```

```sql
SELECT n.nspname AS esquema, c.relname AS objeto, a.grantee::regrole AS destinatario,
       a.privilege_type, a.is_grantable, a.grantor::regrole AS concedente
FROM   pg_class c
JOIN   pg_namespace n ON n.oid = c.relnamespace
CROSS  JOIN LATERAL aclexplode(c.relacl) a
WHERE  n.nspname = 'ventas' AND c.relkind IN ('r', 'v', 'm', 'p')
ORDER  BY 1, 2, 3, 4;
```

`aclexplode` muestra `grantee = 0` para `PUBLIC`; al convertirlo a `regrole` aparece como `-`.

### 6.3. Privilegios efectivos de un rol

```sql
SELECT c.relname,
       has_table_privilege('app_portal', c.oid, 'SELECT') AS lee,
       has_table_privilege('app_portal', c.oid, 'INSERT') AS inserta,
       has_table_privilege('app_portal', c.oid, 'DELETE') AS borra
FROM   pg_class c
WHERE  c.relnamespace = 'ventas'::regnamespace AND c.relkind = 'r'
ORDER  BY c.relname;
```

### 6.4. Funciones ejecutables por `PUBLIC`

```sql
-- Funciones de los esquemas de la aplicación que cualquiera puede ejecutar
SELECT p.oid::regprocedure AS funcion, p.prosecdef AS security_definer
FROM   pg_proc p
WHERE  p.pronamespace IN ('ventas'::regnamespace, 'api'::regnamespace)
AND    (p.proacl IS NULL                                            -- privilegios por defecto: PUBLIC tiene EXECUTE
        OR EXISTS (SELECT 1 FROM aclexplode(p.proacl) a WHERE a.grantee = 0));
```

Las funciones `SECURITY DEFINER` de esta lista son las primeras a revisar.

### 6.5. Privilegios de columna y vista

```sql
-- Soporte puede ver los datos de contacto, no los financieros
GRANT SELECT (cliente_id, nombre, email, telefono) ON ventas.cliente TO soporte;

-- Alternativa con vista (más cómoda para SELECT *)
CREATE VIEW ventas.cliente_contacto WITH (security_barrier) AS
    SELECT cliente_id, nombre, email, telefono FROM ventas.cliente WHERE activo;
ALTER VIEW ventas.cliente_contacto OWNER TO erp_owner;
GRANT SELECT ON ventas.cliente_contacto TO soporte;
```

### 6.6. Vista con los privilegios del invocador (15+)

```sql
CREATE VIEW informes.ventas_region WITH (security_invoker = true) AS
    SELECT region, sum(total) AS total FROM ventas.pedido GROUP BY region;
-- Quien consulta la vista necesita SELECT en ventas.pedido, y se le aplican sus políticas RLS
```

### 6.7. Seguridad por filas para multiinquilino

```sql
ALTER TABLE ventas.pedido ENABLE ROW LEVEL SECURITY;

CREATE POLICY pedido_por_inquilino ON ventas.pedido
    FOR ALL TO erp_rw
    USING      (tenant_id = current_setting('app.tenant_id')::int)
    WITH CHECK (tenant_id = current_setting('app.tenant_id')::int);

-- La aplicación, en cada transacción:
BEGIN;
SELECT set_config('app.tenant_id', '42', true);
SELECT count(*) FROM ventas.pedido;      -- solo los pedidos del inquilino 42
COMMIT;
```

El propietario de la tabla no está sujeto a las políticas salvo `FORCE ROW LEVEL SECURITY`; los roles con `BYPASSRLS` las omiten.

### 6.8. Mantenimiento sin propiedad (17+)

```sql
GRANT MAINTAIN ON ventas.pedido, ventas.linea_pedido TO soporte_n2;
-- soporte_n2 puede ejecutar VACUUM, ANALYZE, REINDEX, CLUSTER y LOCK TABLE sobre esas tablas
```

### 6.9. `GRANT OPTION` y `REVOKE ... CASCADE`

```sql
GRANT SELECT ON ventas.pedido TO jefe_bi WITH GRANT OPTION;
SET ROLE jefe_bi;
GRANT SELECT ON ventas.pedido TO analista1;        -- concedido por jefe_bi
RESET ROLE;

REVOKE SELECT ON ventas.pedido FROM jefe_bi;
-- ERROR:  dependent privileges exist
-- HINT:  Use CASCADE to revoke them too.
REVOKE SELECT ON ventas.pedido FROM jefe_bi CASCADE;  -- también desaparece el de analista1
```

---

## 7. Enfoque profesional DBA

- **Conceder privilegios a roles funcionales**, no a usuarios, y construir la cadena completa: `CONNECT` en la base, `USAGE` en el esquema, privilegios en los objetos (y en las secuencias).
- **Usar privilegios por defecto** (`ALTER DEFAULT PRIVILEGES FOR ROLE` propietario) y desplegar con el rol propietario, para que los objetos nuevos reciban automáticamente los privilegios correctos.
- **Endurecer los valores por defecto de `PUBLIC`**: `CONNECT` y `TEMPORARY` en las bases, `CREATE` en `public`, `EXECUTE` en las funciones (en especial las `SECURITY DEFINER`).
- **Elegir el mecanismo adecuado** para restringir columnas o filas: privilegios de columna, vistas (con `security_barrier`), RLS, funciones `SECURITY DEFINER`; conocer el modelo de privilegios de las vistas y `security_invoker` (15+).
- **Delegar el mantenimiento** con `MAINTAIN` o `pg_maintain` (17+) y el acceso global de lectura con `pg_read_all_data`, en lugar de superusuario.
- **Saber por qué un `REVOKE` no surte efecto** (PUBLIC, pertenencias, concedentes, propiedad) y verificar los privilegios efectivos con `has_*_privilege`.
- **Auditar periódicamente** las ACL (con `aclexplode`), los privilegios por defecto y las funciones ejecutables por `PUBLIC`.
- **Gestionar los privilegios como código** (scripts o herramientas declarativas) y revisarlos en cada despliegue.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `GRANT` en tablas sin `USAGE` en el esquema | `permission denied for schema` | Conceder `USAGE` |
| `GRANT ... ON ALL TABLES` sin privilegios por defecto | Las tablas nuevas quedan sin acceso | `ALTER DEFAULT PRIVILEGES` |
| Privilegios por defecto sin `FOR ROLE` adecuado | No se aplican a los objetos creados por otro rol | Desplegar con el rol propietario |
| Columnas `serial` sin `USAGE` en la secuencia | Fallos en `INSERT` | Conceder la secuencia o usar columnas `IDENTITY` |
| Funciones ejecutables por `PUBLIC` | Cualquiera ejecuta funciones sensibles | Revocar de `PUBLIC` |
| `REVOKE` a un usuario que recibe el privilegio por `PUBLIC` o por un rol | El acceso continúa | Revisar todas las vías |
| `WITH GRANT OPTION` sin control | Propagación de privilegios | Usarlo excepcionalmente |
| Vistas para restringir filas sin `security_barrier` | Fuga de filas por funciones con efectos secundarios | `security_barrier` o RLS |
| Vistas con el propietario como superusuario | La vista accede a todo | Propietarios con privilegios mínimos |
| RLS activada sin políticas | Nadie ve filas | Definir políticas |
| RLS que no se aplica al propietario | Expectativa de protección incumplida | `FORCE ROW LEVEL SECURITY` si procede |
| Privilegios de columna con aplicaciones que usan `SELECT *` | Errores de permisos | Vistas |
| Concesiones directas a usuarios individuales | Administración inmanejable | Roles funcionales |

---

## 9. Resumen conceptual

- Los **privilegios** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` (17+), `CREATE`, `CONNECT`, `TEMPORARY`, `EXECUTE`, `USAGE`, y `SET`/`ALTER SYSTEM` sobre parámetros) se conceden con **`GRANT`** y se retiran con **`REVOKE`**, por tipo de objeto e incluso por columna.
- Acceder a una tabla exige la cadena completa: **`CONNECT`** en la base, **`USAGE`** en el esquema y el privilegio sobre el objeto (y sobre las secuencias si se usan).
- El **propietario** tiene todos los privilegios implícitamente y es el único que modifica la estructura; los miembros del rol propietario actúan como él.
- **`PUBLIC`** recibe por defecto `CONNECT` y `TEMPORARY` en las bases, `EXECUTE` en las funciones y `USAGE` en tipos y lenguajes: valores que conviene endurecer.
- Cada concesión registra su **concedente**; `WITH GRANT OPTION` permite reconceder y `REVOKE ... CASCADE` retira lo concedido en cadena. Un `REVOKE` no elimina un privilegio que llega por `PUBLIC`, por pertenencias o por otros concedentes.
- **`ALTER DEFAULT PRIVILEGES FOR ROLE`** define los privilegios de los objetos que **ese rol** cree en el futuro: clave junto con el rol propietario.
- Las ACL (`aclitem`: `destinatario=privilegios/concedente`) se consultan con `\dp`, `aclexplode()`, `information_schema` y las funciones **`has_*_privilege`** para los privilegios efectivos.
- Las **vistas** acceden con los privilegios de su propietario (o del invocador con `security_invoker`, 15+); `security_barrier` evita fugas; la **seguridad por filas** filtra filas por rol mediante políticas `USING`/`WITH CHECK`.

---

## Referencias y documentación oficial

- [PostgreSQL — Privileges (tipos, abreviaturas, privilegios por defecto)](https://www.postgresql.org/docs/current/ddl-priv.html)
- [PostgreSQL — GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
- [PostgreSQL — REVOKE](https://www.postgresql.org/docs/current/sql-revoke.html)
- [PostgreSQL — ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) y [CREATE POLICY](https://www.postgresql.org/docs/current/sql-createpolicy.html)
- [PostgreSQL — CREATE VIEW (`security_barrier`, `security_invoker`)](https://www.postgresql.org/docs/current/sql-createview.html)
- [PostgreSQL — Rules and Privileges (seguridad de las vistas)](https://www.postgresql.org/docs/current/rules-privileges.html)
- [PostgreSQL — Access Privilege Inquiry Functions y `aclexplode`](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-INFO-ACCESS)
- [PostgreSQL — `pg_default_acl`](https://www.postgresql.org/docs/current/catalog-pg-default-acl.html)
- [PostgreSQL — Predefined Roles (`pg_read_all_data`, `pg_maintain`)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — Schemas: Usage Patterns (seguridad del esquema `public`)](https://www.postgresql.org/docs/current/ddl-schemas.html#DDL-SCHEMAS-PATTERNS)
