# Semana 45 · Día 4 — Replicación y alta disponibilidad: DDL y sincronización

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** DDL y sincronización en la replicación lógica
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

En la replicación lógica de PostgreSQL, el **DDL** (*Data Definition Language*: `CREATE`, `ALTER`, `DROP`...) **no se replica**. Solo viajan los cambios de datos (`INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`). Por tanto, mantener el **esquema** de publicador y suscriptor **sincronizado** es responsabilidad del DBA o de los procesos de despliegue.

Este tema abarca:

- La **gestión de cambios de esquema** en un entorno con replicación lógica.
- La **sincronización inicial y la resincronización** de datos.
- La sincronización de lo que la replicación lógica no transporta: **secuencias** y otros objetos.
- El uso de la replicación lógica para **actualizaciones de versión** y **migraciones**, con su procedimiento de corte.

### 1.2 Propósito

- Evitar que un cambio de esquema **detenga** la replicación o provoque pérdida o corrupción de datos.
- Realizar migraciones y actualizaciones con **mínimo tiempo de inactividad** y con datos **verificados**.

### 1.3 Importancia y contexto

La ausencia de replicación de DDL es la limitación práctica más importante de la replicación lógica nativa. Un despliegue de aplicación que añade una columna en el publicador sin coordinarse con el suscriptor rompe la replicación en el siguiente cambio de esa tabla. Este tema convierte esa limitación en un **procedimiento controlado**.

---

## 2. Fundamentos y conceptos

### 2.1 Qué se replica y qué no

| Elemento | ¿Replicado? | Cómo gestionarlo |
|---|---|---|
| Datos de tablas publicadas | Sí | Publicaciones y suscripciones |
| `TRUNCATE` | Sí (si se publica) | — |
| **DDL** de tablas (`ALTER TABLE`, `CREATE INDEX`...) | **No** | Aplicar manualmente en ambos lados en el orden correcto |
| Tablas **nuevas** | No (ni su definición ni su inclusión en la suscripción) | Crear en el suscriptor + publicación + `REFRESH PUBLICATION` |
| **Secuencias** | **No** (su valor no avanza en el suscriptor) | Sincronizar con `setval()` antes de usar el suscriptor como primario |
| Vistas, funciones, tipos, extensiones, triggers | No | Desplegar en ambos lados según se necesiten |
| Roles y permisos | No | Gestionar por separado |
| Large objects | No | Mecanismos alternativos |
| Vistas materializadas | No (no son tablas publicables) | Refrescar en el suscriptor a partir de los datos replicados |

### 2.2 Tolerancia del suscriptor a diferencias de esquema

El apply worker localiza las columnas **por nombre**:

| Diferencia | Comportamiento |
|---|---|
| El suscriptor tiene **columnas adicionales** | Se aceptan; toman su valor por defecto o `NULL` (si son `NOT NULL` sin defecto, los `INSERT` fallan) |
| Al suscriptor le **falta una columna** publicada | **Error**: la replicación se detiene al recibir un cambio de esa tabla |
| **Tipos distintos** pero convertibles | Se aceptan (los valores llegan como texto y se convierten), salvo con `binary = true`, que exige tipos compatibles en binario |
| **Orden de columnas** distinto | Indiferente |
| **Índices, restricciones, triggers** distintos | Permitido (el suscriptor puede tener índices propios para informes) |
| **Nombres de tabla o esquema** distintos | No se admiten: deben coincidir |

### 2.3 Regla de oro del orden de despliegue

Como el suscriptor tolera **columnas de más** pero no **columnas de menos**:

| Cambio | Orden |
|---|---|
| **Añadir** una columna (o tabla) | **Primero el suscriptor**, después el publicador |
| **Eliminar** una columna (o tabla) | **Primero el publicador**, después el suscriptor |
| **Cambiar el tipo** de una columna | Analizar la convertibilidad; normalmente: tipo compatible en el suscriptor primero, o columna nueva + migración en varias fases |
| **Renombrar** una columna | Equivale a eliminar y añadir: requiere coordinación (o una fase intermedia con ambas columnas) |
| Añadir una restricción `NOT NULL` o `CHECK` | Primero asegurarse de que los datos del publicador la cumplen; aplicar en el suscriptor después de que los datos sean válidos |

---

## 3. Arquitectura: mecanismos de sincronización

### 3.1 Sincronización inicial (repaso y detalle)

| Mecanismo | Cuándo | Características |
|---|---|---|
| **`copy_data = true`** (por defecto) | Nueva suscripción o tabla añadida | Tablesync workers con `COPY` en un snapshot por tabla (día 3) |
| **`copy_data = false`** | El suscriptor ya tiene datos coherentes | Requiere que los datos correspondan exactamente al punto de inicio del slot |
| **`pg_createsubscriber`** (PG 17+) | Hay un standby físico disponible | Convierte el standby en suscriptor sin copia de datos |

### 3.2 Esquema inicial

La forma habitual de crear el esquema en el suscriptor:

```text
pg_dump --schema-only (publicador)  →  psql / pg_restore (suscriptor)
```

Consideraciones:

- Puede convenir **diferir** índices secundarios y claves foráneas hasta después de la sincronización inicial (se crean más rápido sobre datos completos), aunque la **identidad de réplica** (clave primaria) debe existir antes de recibir `UPDATE`/`DELETE`.
- Los **triggers** del esquema copiado no se disparan con los cambios replicados (modo réplica), salvo configuración explícita.

### 3.3 Captura de DDL para despliegues

PostgreSQL ofrece **event triggers** (`ddl_command_end`, `sql_drop`) que permiten **registrar** las sentencias DDL ejecutadas en el publicador (por ejemplo, en una tabla de auditoría). La replicación lógica nativa no las aplica en el suscriptor, pero estos registros pueden usarse para detectar cambios de esquema no coordinados o alimentar procesos de despliegue. Algunas herramientas y extensiones de terceros implementan replicación de DDL sobre este mecanismo.

Lo más robusto, en la práctica, es que **los cambios de esquema pasen por un proceso de despliegue** (migraciones versionadas) que los aplique en ambos lados en el orden correcto.

### 3.4 Sincronización de secuencias

Las secuencias del suscriptor **no avanzan**: si la aplicación pasa a escribir en el suscriptor (corte de una migración), el siguiente `nextval()` devolverá un valor ya usado y provocará violaciones de clave primaria.

Procedimiento:

1. Con las escrituras detenidas en el publicador, obtener el valor actual de cada secuencia (`pg_sequences.last_value` o `SELECT last_value FROM secuencia`).
2. En el suscriptor, fijarlo con `setval()` (opcionalmente con un margen de seguridad).
3. Incluir este paso en el **runbook** de corte.

---

## 4. Funcionamiento interno: procedimientos

### 4.1 Añadir una columna

1. **Suscriptor:** `ALTER TABLE t ADD COLUMN c tipo;` (sin `NOT NULL` sin defecto).
2. **Publicador:** `ALTER TABLE t ADD COLUMN c tipo;`
3. Los cambios posteriores incluyen `c`; las filas anteriores en el suscriptor tienen `c` a `NULL`/defecto, igual que en el publicador si la columna se añadió con el mismo defecto.

Si se invierte el orden, el primer cambio de `t` tras el paso 2 llega con una columna que el suscriptor no tiene: **error** y replicación detenida hasta aplicar el paso 1.

> Si la columna se añade con un `DEFAULT` en ambos lados, las filas existentes toman el defecto localmente en cada servidor: deben definirse igual para que los datos coincidan. Si la columna es una lista publicada (PG 15+) o la tabla se publica con lista de columnas, hay que revisar también la publicación.

### 4.2 Eliminar una columna

1. **Publicador:** `ALTER TABLE t DROP COLUMN c;` (y, si existe, retirarla de la lista de columnas de la publicación antes).
2. **Suscriptor:** `ALTER TABLE t DROP COLUMN c;`

Si la columna se elimina primero en el suscriptor, los cambios del publicador (que aún la envían) fallarán.

### 4.3 Añadir una tabla a la replicación

1. **Publicador:** verificar identidad de réplica (día 2).
2. **Suscriptor:** crear la tabla (`pg_dump -s -t`).
3. **Publicador:** `ALTER PUBLICATION ... ADD TABLE` (o automático con `FOR ALL TABLES`/`TABLES IN SCHEMA`).
4. **Suscriptor:** `ALTER SUBSCRIPTION ... REFRESH PUBLICATION` → sincronización inicial de la tabla.

### 4.4 Resincronizar una tabla

Si una tabla del suscriptor ha divergido (escrituras locales, errores saltados, datos corruptos):

1. **Publicador:** quitar la tabla de la publicación (`ALTER PUBLICATION ... DROP TABLE`).
2. **Suscriptor:** `REFRESH PUBLICATION` (la tabla deja de replicarse) y `TRUNCATE` de la tabla local.
3. **Publicador:** volver a añadirla.
4. **Suscriptor:** `REFRESH PUBLICATION` → nueva copia inicial.

Alternativa: eliminar y recrear la suscripción si afecta a muchas tablas. Durante el proceso, la tabla del suscriptor está incompleta.

### 4.5 Actualización de versión mayor con replicación lógica

```text
Fase 1 — Preparación
  · Publicador (versión antigua): wal_level = logical, identidades de réplica.
  · Nuevo clúster (versión nueva): parámetros, roles (pg_dumpall -g), extensiones.
  · Esquema: pg_dump --schema-only del antiguo → nuevo (índices secundarios tras la carga, opcional).

Fase 2 — Replicación
  · CREATE PUBLICATION pub_upgrade FOR ALL TABLES (antiguo).
  · CREATE SUBSCRIPTION sub_upgrade ... (nuevo) → copia inicial + cambios continuos.
    (Alternativa PG 17+: standby físico + pg_createsubscriber + pg_upgrade del suscriptor.)
  · Esperar a que todas las tablas estén en estado 'r' y el retraso sea mínimo.

Fase 3 — Validación
  · Recuentos de filas, sumas de control de tablas críticas, pruebas funcionales contra el nuevo
    clúster en solo lectura.
  · ANALYZE en el nuevo clúster.

Fase 4 — Corte (ventana de minutos)
  · Detener escrituras en el antiguo (aplicación en mantenimiento, revocar conexiones).
  · Esperar a retraso cero (confirmed_flush_lsn del slot = pg_current_wal_lsn()).
  · Sincronizar SECUENCIAS en el nuevo.
  · Validación rápida final.
  · Redirigir la aplicación al nuevo clúster.

Fase 5 — Limpieza
  · DROP SUBSCRIPTION en el nuevo (elimina el slot del antiguo).
  · (Opcional) replicación inversa nuevo → antiguo como plan de vuelta atrás.
  · Retirar el clúster antiguo tras el periodo de garantía.
```

**Plan de vuelta atrás:** antes de abrir el nuevo clúster a escrituras, se puede crear una replicación **inversa** (publicación en el nuevo, suscripción con `copy_data = false` en el antiguo) para que el antiguo reciba los cambios y pueda volver a usarse si aparece un problema.

### 4.6 Verificación de la consistencia

| Técnica | Detalle |
|---|---|
| Recuento de filas por tabla | Rápido; detecta diferencias gruesas |
| Sumas de control por tabla | Por ejemplo, `md5(string_agg(t::text, '' ORDER BY pk))` sobre tablas pequeñas, o por rangos en tablas grandes |
| Comparación de agregados de negocio | Saldos, totales por día |
| Herramientas de comparación | Utilidades de terceros que comparan tablas por bloques de claves |
| Pruebas funcionales | Aplicación contra el destino |

Las comparaciones deben hacerse con el publicador **sin escrituras** (o comparando en un mismo instante lógico), para no confundir diferencias legítimas por retraso con divergencias reales.

---

## 5. Conceptos técnicos importantes

### 5.1 Despliegues de aplicación en entornos replicados

- Las migraciones de esquema deben **conocer la topología**: aplicar en el suscriptor y en el publicador en el orden correcto.
- Preferir cambios **compatibles hacia atrás** (*expand/contract*): primero se añade (columna nueva, código que escribe en ambas), luego se migra, y finalmente se elimina lo antiguo en un despliegue posterior.
- Evitar `ALTER TABLE` que **reescriben** tablas grandes en el publicador (generan grandes volúmenes de WAL; con replicación lógica, una reescritura no genera cambios de filas replicados, pero sí afecta al tamaño del WAL y al retraso de decodificación).

### 5.2 `TRUNCATE` y claves foráneas

Si se publica `truncate`, un `TRUNCATE` de una tabla referenciada en el suscriptor puede fallar si existen tablas referenciantes que no están en la suscripción. Conviene que las tablas relacionadas por claves foráneas estén en la **misma suscripción**.

### 5.3 Columnas generadas e identidades

- Las columnas `GENERATED ... STORED` se calculan en el suscriptor (o se publican, PG 18).
- Las columnas `GENERATED ... AS IDENTITY` se replican como valores normales; la secuencia interna de la identidad en el suscriptor **no avanza** (mismo problema que las secuencias).

### 5.4 Grandes cargas y transacciones enormes

- Una carga masiva en el publicador genera una transacción enorme que, sin `streaming`, se decodifica completa (posiblemente volcando a disco en el publicador) antes de enviarse, aumentando el retraso.
- Con `streaming = on`/`parallel`, se envía mientras se ejecuta.
- Alternativa: cargas por lotes con commits intermedios.

### 5.5 Comprobación del estado de esquemas

Antes de un despliegue o como verificación periódica, comparar los esquemas:

- `pg_dump --schema-only` de ambos lados y comparación de diferencias (filtrando lo esperado).
- Consultas sobre `information_schema.columns` para las tablas publicadas.

---

## 6. Ejemplos ilustrativos

### 6.1 Error por columna ausente en el suscriptor

```text
-- Log del suscriptor
ERROR:  logical replication target relation "ventas.pedidos" is missing replicated column: "canal_venta"
CONTEXT:  processing remote data for replication origin "pg_16420" during message type "INSERT"
          for replication target relation "ventas.pedidos" in transaction 912877, finished at B/9C1A3F20
LOG:  background worker "logical replication apply worker" (PID 61022) exited with exit code 1
```

```sql
-- Corrección en el suscriptor
ALTER TABLE ventas.pedidos ADD COLUMN canal_venta text;
-- El apply worker se reinicia automáticamente y continúa desde la transacción fallida
```

**Interpretación:** la columna se añadió en el publicador antes que en el suscriptor. La replicación quedó detenida (todas las tablas de la suscripción) hasta añadirla. Sin pérdida de datos: el slot conservó los cambios.

### 6.2 Despliegue correcto de una columna nueva

```sql
-- 1. Suscriptor
ALTER TABLE ventas.pedidos ADD COLUMN canal_venta text;
-- 2. Publicador
ALTER TABLE ventas.pedidos ADD COLUMN canal_venta text;
```

**Qué representa:** el orden que evita el error del ejemplo anterior. En un proceso de despliegue automatizado, las migraciones se ejecutan primero en los suscriptores.

### 6.3 Comparar columnas de tablas publicadas

```sql
-- Ejecutar en ambos servidores y comparar resultados
SELECT table_schema, table_name,
       string_agg(column_name || ':' || data_type, ', ' ORDER BY column_name) AS columnas
FROM   information_schema.columns
WHERE  table_schema = 'ventas'
GROUP  BY table_schema, table_name
ORDER  BY table_name;
```

**Qué representa:** una comprobación simple de coherencia de columnas entre publicador y suscriptor, útil antes de desplegar o tras un incidente.

### 6.4 Registrar DDL en el publicador con un event trigger

```sql
CREATE TABLE dba.ddl_log (
    ejecutado_en timestamptz DEFAULT now(),
    usuario      text        DEFAULT current_user,
    comando      text,
    objeto       text,
    sentencia    text
);

CREATE OR REPLACE FUNCTION dba.registrar_ddl() RETURNS event_trigger
LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
  FOR r IN SELECT * FROM pg_event_trigger_ddl_commands() LOOP
    INSERT INTO dba.ddl_log (comando, objeto, sentencia)
    VALUES (r.command_tag, r.object_identity, current_query());
  END LOOP;
END;
$$;

CREATE EVENT TRIGGER trg_registrar_ddl ON ddl_command_end
  EXECUTE FUNCTION dba.registrar_ddl();
```

**Qué representa:** cada DDL ejecutado en el publicador queda registrado con hora, usuario y sentencia, lo que permite detectar cambios de esquema que no han pasado por el procedimiento coordinado. Si `dba.ddl_log` se incluyera en una publicación, el registro llegaría al suscriptor como datos (no se aplicaría como DDL).

### 6.5 Sincronizar secuencias en el corte

```sql
-- En el publicador, con las escrituras detenidas: generar las sentencias setval
SELECT format('SELECT setval(%L, %s, true);',
              schemaname || '.' || sequencename,
              COALESCE(last_value, 1) + 1000)
FROM   pg_sequences
WHERE  schemaname NOT IN ('pg_catalog', 'information_schema');
```

```text
 SELECT setval('ventas.pedidos_id_seq', 1285331, true);
 SELECT setval('ventas.clientes_id_seq', 48211, true);
 ...
```

**Qué representa:** las sentencias generadas se ejecutan en el suscriptor (nuevo primario) antes de abrirlo a escrituras. El margen de 1.000 cubre posibles valores consumidos en el último instante; es un criterio prudente, no un requisito.

### 6.6 Comprobar retraso cero antes del corte

```sql
-- Publicador, con la aplicación detenida
SELECT slot_name,
       pg_current_wal_lsn()                                       AS actual,
       confirmed_flush_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn) AS pendiente_bytes
FROM   pg_replication_slots
WHERE  slot_name = 'sub_upgrade';
```

**Qué representa:** cuando `pendiente_bytes` es cero (o solo corresponde a WAL que no contiene cambios publicados, como registros de checkpoint), el suscriptor ha aplicado todo. Es la condición para redirigir la aplicación sin perder datos. Una tabla de latido (S44D5) replicada permite comprobarlo también desde el suscriptor.

### 6.7 Suma de control de una tabla

```sql
-- Ejecutar en ambos servidores (sin escrituras en curso) y comparar
SELECT count(*) AS filas,
       md5(string_agg(md5(t::text), '' ORDER BY t.id)) AS huella
FROM   ventas.clientes t;
```

**Qué representa:** una huella de todo el contenido de la tabla, ordenada por clave. Válida para tablas de tamaño moderado; para tablas muy grandes, se calcula por rangos de clave. Requiere que la representación textual de los tipos sea idéntica en ambos servidores (por ejemplo, misma configuración de `DateStyle`, `TimeZone` y versiones compatibles).

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL replicación lógica | Oracle GoldenGate (referencia) |
|---|---|---|
| Replicación de DDL | No nativa (event triggers para registrar) | Soportada (con configuración y limitaciones) |
| Carga inicial | `copy_data`, `pg_createsubscriber` | Data Pump/RMAN con SCN de inicio + Replicat desde ese SCN |
| Secuencias | No replicadas | Soporte de replicación de secuencias (según configuración) |
| Actualizaciones de versión con mínima parada | Patrón habitual | Patrón habitual (también con Data Guard *transient logical standby* para *rolling upgrades*) |
| Verificación de datos | Herramientas externas o consultas | **Veridata** (producto de comparación) |

---

## 8. Enfoque profesional DBA

- **Tratar el esquema como parte del flujo de replicación**: toda migración se aplica en ambos lados con el orden correcto (añadir: suscriptor primero; eliminar: publicador primero).
- **Integrar las reglas en el proceso de despliegue** (migraciones versionadas, revisión de cambios).
- **Registrar el DDL** en el publicador para detectar cambios no coordinados.
- **Sincronizar secuencias** y cualquier objeto no replicado en los cortes.
- **Verificar la consistencia** antes de cortes y tras incidentes, con el publicador sin escrituras.
- **Diseñar procedimientos de resincronización** de tablas y de suscripciones completas.
- **Preparar un plan de vuelta atrás** (replicación inversa) en actualizaciones y migraciones.
- **Ensayar** el procedimiento completo en un entorno de pruebas con volúmenes realistas.

---

## 9. Consideraciones técnicas

- **El DDL no se replica**: un cambio no coordinado detiene la replicación.
- **El suscriptor tolera columnas adicionales, no ausentes**; columnas `NOT NULL` sin defecto en el suscriptor hacen fallar los `INSERT`.
- **Las secuencias no avanzan** en el suscriptor (tampoco las de columnas identity).
- **Tablas nuevas** requieren creación en el suscriptor y `REFRESH PUBLICATION`.
- **Resincronizar** una tabla implica un periodo con datos incompletos en el suscriptor.
- **Las reescrituras de tablas** y las cargas masivas en el publicador aumentan el retraso.
- **Las sumas de control** dependen de la representación textual idéntica de los datos en ambos servidores.
- **Los procedimientos con `pg_createsubscriber`** requieren PG 17+.

---

## 10. Resumen conceptual

- La replicación lógica **no replica DDL, secuencias, large objects ni objetos distintos de tablas**.
- El suscriptor admite **columnas adicionales** pero no **ausentes**: **añadir primero en el suscriptor, eliminar primero en el publicador**.
- Las **tablas nuevas** requieren creación en el suscriptor, inclusión en la publicación y **`REFRESH PUBLICATION`**.
- La **sincronización inicial** se hace con `copy_data`, o se evita con **`pg_createsubscriber`** (PG 17+).
- Las **secuencias** se sincronizan con `setval()` en el corte.
- La **actualización de versión** con replicación lógica sigue fases: preparación, replicación, validación, **corte con retraso cero** y limpieza, con plan de vuelta atrás.
- Los **event triggers** permiten registrar DDL; los procesos de despliegue deben conocer la topología.

---

## 11. Referencias y documentación

- [Logical Replication — Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html)
- [Logical Replication — Quick Setup y Initial Snapshot](https://www.postgresql.org/docs/current/logical-replication-architecture.html)
- [ALTER SUBSCRIPTION — REFRESH PUBLICATION](https://www.postgresql.org/docs/current/sql-altersubscription.html)
- [Event Triggers](https://www.postgresql.org/docs/current/event-triggers.html)
- [Event Trigger Functions (pg_event_trigger_ddl_commands)](https://www.postgresql.org/docs/current/functions-event-triggers.html)
- [Sequence Manipulation Functions (setval)](https://www.postgresql.org/docs/current/functions-sequence.html)
- [Upgrading a PostgreSQL Cluster — Via Replication](https://www.postgresql.org/docs/current/upgrading.html#UPGRADING-VIA-REPLICATION)
- [pg_createsubscriber](https://www.postgresql.org/docs/current/app-pgcreatesubscriber.html)
- [Oracle GoldenGate Documentation](https://docs.oracle.com/en/middleware/goldengate/) (referencia comparativa)
