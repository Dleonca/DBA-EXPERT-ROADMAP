# Tablespaces en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** la estructura física de un tablespace (directorio externo, subdirectorio por versión, enlace simbólico en `pg_tblspc`) y su papel en el directorio de datos se presentaron en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), sección 2.10. Este documento estudia los tablespaces como **herramienta de administración**: los tablespaces predefinidos (`pg_default`, `pg_global`); la creación, modificación y eliminación; los **privilegios**; los parámetros **`default_tablespace`** y **`temp_tablespaces`**; el tablespace por defecto de cada **base de datos**; el **movimiento** de objetos entre tablespaces y su coste en bloqueos; las **opciones por tablespace** (costes de E/S para el optimizador); la relación con las **particiones**; las implicaciones para las **copias de seguridad**, la **replicación**, la **restauración** y las **actualizaciones mayores**; los casos de uso legítimos y los antipatrones; y la **comparación con los tablespaces de Oracle**, conceptualmente muy distintos. El almacenamiento físico de las relaciones se estudia en [S17D2](S17D2_ALMACENAMIENTO_FISICO.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Un **tablespace** de PostgreSQL es una **ubicación del sistema de archivos** (un directorio) donde se pueden guardar los archivos de tablas, índices, vistas materializadas y archivos temporales. Permite que un mismo clúster reparta sus datos entre varios volúmenes o dispositivos.

El concepto es mucho más simple que en otros motores, y esa sencillez lleva a confusiones frecuentes:

- En PostgreSQL, un tablespace **no** es una unidad lógica de organización (eso son los esquemas), ni una unidad de cuota, ni una unidad de copia o recuperación independiente.
- No es necesario crear tablespaces: un clúster puede funcionar toda su vida con el tablespace por defecto, y con almacenamiento moderno (volúmenes ampliables, SAN, nube) eso es lo habitual.
- Mover objetos entre tablespaces **reescribe** los datos y **bloquea** los objetos.

Los tablespaces son útiles en situaciones concretas: aprovechar almacenamiento de distintas características (NVMe para datos calientes, discos de mayor capacidad para históricos), separar los archivos temporales, o resolver un volumen lleno que no se puede ampliar. El DBA debe conocer cuándo aportan valor y qué implicaciones tienen en la operación.

---

## 2. Fundamentos y conceptos

### 2.1. Tablespaces predefinidos

| Tablespace | Ubicación | Contenido |
| --- | --- | --- |
| **`pg_default`** | `PGDATA/base/` | Tablespace por defecto de las bases `template0`, `template1` y de las bases creadas sin indicar otro |
| **`pg_global`** | `PGDATA/global/` | Catálogos compartidos del clúster; no se puede usar para objetos de usuario |

Cualquier otro tablespace se crea con `CREATE TABLESPACE` apuntando a un directorio fuera de `PGDATA`.

### 2.2. Creación, modificación y eliminación

```sql
CREATE TABLESPACE rapido OWNER dba LOCATION '/pgfast/ts_rapido';
ALTER  TABLESPACE rapido RENAME TO nvme1;
ALTER  TABLESPACE nvme1 OWNER TO erp_owner;
ALTER  TABLESPACE nvme1 SET (random_page_cost = 1.0, effective_io_concurrency = 256);
DROP   TABLESPACE nvme1;
```

| Operación | Requisitos y comportamiento |
| --- | --- |
| `CREATE TABLESPACE` | Superusuario (o rol con privilegios equivalentes); el directorio debe **existir, estar vacío** y pertenecer al usuario del sistema `postgres`; ruta **absoluta**; no puede ejecutarse dentro de un bloque de transacción |
| Efecto físico | Crea el subdirectorio `PG_<versión>_<catversion>` y el enlace simbólico `PGDATA/pg_tblspc/<oid>` |
| `ALTER TABLESPACE ... SET (...)` | Opciones de costes (sección 2.6) |
| `DROP TABLESPACE` | Solo si está **vacío en todas las bases** del clúster (no basta con vaciarlo en la base actual); deja de existir el enlace y el subdirectorio de versión |
| Cambiar la ubicación | No hay `ALTER TABLESPACE ... LOCATION`: se detiene el servidor, se mueve el directorio y se actualiza el enlace simbólico en `pg_tblspc` |

### 2.3. Privilegios

| Privilegio | Efecto |
| --- | --- |
| `CREATE` sobre el tablespace | Permite crear objetos en él (y usarlo como tablespace por defecto de una base) |
| Propietario | Todos los privilegios; puede concederlos |
| `pg_default` | Todos los roles pueden usarlo |

```sql
GRANT CREATE ON TABLESPACE historico TO erp_owner;
```

Sin `CREATE` sobre el tablespace, un usuario que lo tenga en su `default_tablespace` recibe un error al crear objetos.

### 2.4. Dónde se crean los objetos

| Mecanismo | Ámbito |
| --- | --- |
| Cláusula `TABLESPACE` explícita | `CREATE TABLE ... TABLESPACE x`, `CREATE INDEX ... TABLESPACE x`, `USING INDEX TABLESPACE x` en restricciones |
| **`default_tablespace`** | Parámetro (por sesión, rol, base o global): tablespace de los objetos creados sin cláusula explícita; vacío = el tablespace por defecto de la base |
| **Tablespace por defecto de la base** | `CREATE DATABASE ... TABLESPACE x`: donde van su catálogo y los objetos sin tablespace explícito |
| **`temp_tablespaces`** | Lista de tablespaces para tablas temporales y archivos temporales de consultas; se elige uno **al azar** por transacción y se rota entre ellos, repartiendo la carga |

Los índices **no** heredan el tablespace de su tabla: se crean en el tablespace indicado, en `default_tablespace` o en el por defecto de la base.

### 2.5. Tablespace de una base de datos

```sql
CREATE DATABASE dw TABLESPACE historico;
ALTER DATABASE dw SET TABLESPACE nvme1;      -- mueve los objetos que están en el tablespace por defecto de la base
```

`ALTER DATABASE ... SET TABLESPACE` copia físicamente todos los objetos que residen en el tablespace por defecto de la base al nuevo; requiere que **nadie esté conectado** a esa base y puede tardar mucho en bases grandes.

### 2.6. Opciones por tablespace

Cada tablespace puede tener sus propios valores de los parámetros de coste de E/S, para que el optimizador conozca las características de cada almacenamiento ([S15D5](S15D5_PARAMETROS_SERVIDOR.md), sección 2.7):

| Opción | Efecto |
| --- | --- |
| `seq_page_cost` | Coste de lectura secuencial para los objetos del tablespace |
| `random_page_cost` | Coste de lectura aleatoria |
| `effective_io_concurrency` | Concurrencia de lectura anticipada |
| `maintenance_io_concurrency` | Igual para operaciones de mantenimiento |

Ejemplo: tablas históricas en discos de alta capacidad con `random_page_cost = 4`, y tablas activas en NVMe con `random_page_cost = 1.1`; el optimizador estimará correctamente el coste de usar índices en cada una.

---

## 3. Arquitectura y componentes

### 3.1. Catálogo y estructura

| Elemento | Contenido |
| --- | --- |
| `pg_tablespace` | Nombre, OID, propietario, ACL, opciones (`spcoptions`) |
| `pg_tablespace_location(oid)` | Ruta del directorio |
| `pg_tablespace_size(nombre)` | Espacio ocupado |
| `pg_class.reltablespace` | Tablespace de cada relación (0 = el por defecto de su base) |
| `pg_database.dattablespace` | Tablespace por defecto de cada base |
| Estructura física | `<ubicación>/PG_17_<catversion>/<oid_base>/<relfilenode>` ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), sección 2.10) |

El subdirectorio con la versión y la versión del catálogo permite que, durante una actualización mayor con `pg_upgrade`, el clúster antiguo y el nuevo **compartan** la misma ubicación de tablespace sin mezclar archivos.

### 3.2. Movimiento de objetos

| Operación | Efecto | Bloqueo |
| --- | --- | --- |
| `ALTER TABLE t SET TABLESPACE x` | Copia todos los archivos de la tabla (no sus índices) al nuevo tablespace | **`ACCESS EXCLUSIVE`** durante toda la copia: ni lecturas ni escrituras |
| `ALTER INDEX i SET TABLESPACE x` | Copia el índice | `ACCESS EXCLUSIVE` sobre el índice (y bloqueo sobre la tabla) |
| `ALTER TABLE ALL IN TABLESPACE a [OWNED BY r] SET TABLESPACE b [NOWAIT]` | Mueve todas las tablas (o índices, vistas materializadas) de un tablespace a otro en la base actual | Bloqueos exclusivos sucesivos; con `NOWAIT`, falla si no los obtiene |
| `REINDEX ... CONCURRENTLY` con `TABLESPACE` (14+) | Reconstruye un índice en otro tablespace **sin bloquear escrituras** | Bloqueos breves |
| `pg_repack` (extensión) con opción de tablespace | Reconstruye la tabla en otro tablespace con bloqueos breves | Breves |
| Tabla particionada | Cada partición tiene su tablespace; el de la tabla padre es el valor por defecto de las particiones nuevas | — |

Mover una tabla grande con `ALTER TABLE ... SET TABLESPACE` en producción implica **indisponibilidad** de la tabla durante la copia: se planifica en una ventana o se usan herramientas en línea.

### 3.3. Tablespaces, copias y replicación

| Aspecto | Implicación |
| --- | --- |
| **Copia física** (`pg_basebackup`) | Incluye todos los tablespaces; en formato `tar`, uno por tablespace; en formato `plain`, se restauran en **las mismas rutas** salvo que se use `--tablespace-mapping` (`-T antigua=nueva`) |
| **Réplicas físicas** | Las réplicas necesitan los tablespaces en sus rutas (mapeadas al crearlas); un `CREATE TABLESPACE` en el primario se reproduce en las réplicas y **falla** (deteniendo la aplicación del WAL) si la ruta no existe allí |
| **Varias réplicas o clústeres en el mismo servidor** | No pueden compartir la misma ruta de tablespace (salvo el caso de `pg_upgrade` por el subdirectorio de versión) |
| **Restauración** | Requiere el almacenamiento de todos los tablespaces |
| **Pérdida de un volumen de tablespace** | El clúster queda dañado: no se puede "descartar" el tablespace perdido y seguir; se recupera desde la copia |
| **Copias lógicas** (`pg_dump`) | Registran los tablespaces de los objetos; `--no-tablespaces` permite restaurar todo en el tablespace por defecto del destino |

---

## 4. Funcionamiento interno

### 4.1. Creación de un objeto en un tablespace

1. `CREATE TABLE ventas.hist (...) TABLESPACE historico`.
2. Se comprueba el privilegio `CREATE` sobre `historico`.
3. Se asigna un relfilenode y se crea el archivo `<ubicación_historico>/PG_17_.../<oid_base>/<relfilenode>`; si es el primer objeto de esa base en ese tablespace, se crea también el subdirectorio de la base.
4. El registro en el WAL incluye el tablespace: las réplicas crean el archivo en su ruta correspondiente.
5. `pg_class.reltablespace` guarda el OID del tablespace.

### 4.2. Movimiento de una tabla

1. Se obtiene el bloqueo `ACCESS EXCLUSIVE`.
2. Se crea un nuevo relfilenode en el tablespace de destino y se **copian** los archivos (bloque a bloque, registrando la operación en el WAL si `wal_level` lo requiere).
3. Al confirmar, el catálogo apunta al nuevo relfilenode y los archivos antiguos se eliminan.
4. Se libera el bloqueo.

El volumen de WAL generado es proporcional al tamaño de la tabla, con su impacto en archivado y réplicas ([S12D5](S12D5_BULK_PROCESSING.md), sección 3.3).

### 4.3. Archivos temporales con varios tablespaces temporales

Con `temp_tablespaces = 'temp1, temp2'`, cada vez que una transacción necesita crear un archivo temporal elige uno de la lista (empezando por uno aleatorio y rotando), lo que reparte la E/S temporal entre volúmenes. Si la lista está vacía, los temporales van al tablespace por defecto de la base (`base/pgsql_tmp`).

---

## 5. Conceptos técnicos importantes

### 5.1. Cuándo usar tablespaces

| Caso | Valoración |
| --- | --- |
| **Almacenamiento heterogéneo** (NVMe para datos activos, discos de capacidad para históricos) | Uso legítimo, con opciones de coste por tablespace |
| **Archivos temporales** en un volumen dedicado (rápido y aislado) | Uso legítimo (`temp_tablespaces`) |
| Volumen lleno que no se puede ampliar | Solución de emergencia; mejor ampliar el volumen si es posible |
| Separar índices de tablas "por rendimiento" | Poco útil con almacenamiento moderno (la E/S ya se reparte en los dispositivos subyacentes) |
| "Organizar" los objetos de cada aplicación | **No**: para eso están los esquemas y las bases |
| Cuotas de espacio por aplicación | **No** existen cuotas: se controlan con monitoreo o con volúmenes separados |
| Copiar o recuperar una parte del clúster | **No es posible** con tablespaces |
| Almacenamiento en la nube con volúmenes ampliables | Normalmente innecesarios |

### 5.2. Riesgos operativos

| Riesgo | Detalle |
| --- | --- |
| Más puntos de fallo | Cada volumen de tablespace es imprescindible para el clúster |
| Complejidad en copias, restauraciones y réplicas | Rutas que deben existir y mapearse |
| Rutas distintas entre entornos | Restauraciones en pruebas que fallan |
| Tablespace dentro de `PGDATA` | Problemas con las copias y herramientas (PostgreSQL lo advierte) |
| Movimientos con bloqueo exclusivo | Indisponibilidad |
| Monitoreo incompleto | Un tablespace lleno detiene las escrituras en sus objetos |

### 5.3. Tablespaces en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Naturaleza | Un **directorio** donde se guardan archivos de objetos | Unidad **lógica** de almacenamiento formada por uno o varios **archivos de datos** |
| Necesidad | Opcional | **Obligatoria**: todo segmento reside en un tablespace (`SYSTEM`, `SYSAUX`, `UNDO`, `TEMP`, tablespaces de usuario) |
| Organización interna | Un archivo (o segmentos de 1 GB) por relación | Segmentos, extensiones y bloques dentro de archivos de datos compartidos |
| Crecimiento | El sistema de archivos | `AUTOEXTEND` de los archivos de datos; tablespaces *bigfile* |
| Cuotas | No | **Cuotas** por usuario y tablespace |
| Undo y temporales | No hay undo; temporales en `temp_tablespaces` | Tablespaces de undo y temporales específicos |
| Transporte | No | **Tablespaces transportables** entre bases |
| Estado | Siempre en línea | `ONLINE`/`OFFLINE`, `READ ONLY` |
| Recuperación | Del clúster completo | Recuperación de archivos de datos o tablespaces concretos (con RMAN) |

Los tablespaces de Oracle se estudiarán en la Semana 20; la diferencia conceptual es tan grande que conviene no trasladar prácticas de un motor al otro.

---

## 6. Ejemplos ilustrativos

### 6.1. Crear un tablespace para datos históricos

```bash
# Volumen de capacidad montado en /pghist (con SELinux y permisos; S14D1)
sudo install -d -o postgres -g postgres -m 0700 /pghist/ts_historico
sudo semanage fcontext -a -t postgresql_db_t "/pghist(/.*)?" && sudo restorecon -Rv /pghist
```

```sql
CREATE TABLESPACE historico OWNER erp_owner LOCATION '/pghist/ts_historico';
ALTER  TABLESPACE historico SET (random_page_cost = 3.0, effective_io_concurrency = 32);
GRANT  CREATE ON TABLESPACE historico TO erp_owner;
```

En las réplicas, el directorio `/pghist/ts_historico` debe existir con los mismos permisos **antes** de que el `CREATE TABLESPACE` llegue por el WAL.

### 6.2. Particiones antiguas en el tablespace histórico

```sql
-- Particiones nuevas en el tablespace rápido (por defecto de la tabla padre)
ALTER TABLE ventas.movimiento SET TABLESPACE nvme1;           -- en una tabla particionada: valor por defecto para particiones nuevas

-- Mover una partición antigua al tablespace histórico (bloquea solo esa partición)
ALTER TABLE ventas.movimiento_2024_01 SET TABLESPACE historico;
ALTER INDEX ventas.movimiento_2024_01_fecha_idx SET TABLESPACE historico;
```

### 6.3. Archivos temporales en volúmenes dedicados

```sql
CREATE TABLESPACE temp1 LOCATION '/pgtemp1/ts';
CREATE TABLESPACE temp2 LOCATION '/pgtemp2/ts';
GRANT CREATE ON TABLESPACE temp1, temp2 TO PUBLIC;
```

```ini
# postgresql.conf
temp_tablespaces = 'temp1, temp2'
```

### 6.4. Inventario de tablespaces y objetos

```sql
SELECT t.spcname, pg_tablespace_location(t.oid) AS ubicacion,
       pg_size_pretty(pg_tablespace_size(t.oid)) AS tamano,
       pg_get_userbyid(t.spcowner) AS propietario, t.spcoptions
FROM   pg_tablespace t
ORDER  BY t.spcname;

-- Objetos de la base actual por tablespace
SELECT coalesce(t.spcname, '(por defecto de la base)') AS tablespace,
       c.relkind, count(*) AS objetos,
       pg_size_pretty(sum(pg_relation_size(c.oid))) AS tamano
FROM   pg_class c
LEFT   JOIN pg_tablespace t ON t.oid = c.reltablespace
WHERE  c.relkind IN ('r', 'i', 'm', 't')
GROUP  BY 1, 2
ORDER  BY 1, 2;
```

### 6.5. Mover todo lo de un tablespace (con ventana de mantenimiento)

```sql
SET lock_timeout = '5s';
ALTER TABLE ALL IN TABLESPACE viejo SET TABLESPACE nvme1 NOWAIT;
ALTER INDEX ALL IN TABLESPACE viejo SET TABLESPACE nvme1 NOWAIT;
ALTER MATERIALIZED VIEW ALL IN TABLESPACE viejo SET TABLESPACE nvme1 NOWAIT;
-- Repetir en cada base del clúster que tenga objetos en "viejo"; después:
DROP TABLESPACE viejo;
```

### 6.6. Reconstruir un índice en otro tablespace sin bloquear (14+)

```sql
REINDEX (TABLESPACE nvme1) INDEX CONCURRENTLY ventas.pedido_cliente_idx;
```

### 6.7. Copia física con tablespaces en otras rutas

```bash
pg_basebackup -h pg-primario -U svc_replicacion -D /pgdata/17/replica1 -Fp -Xs -P \
     -T /pghist/ts_historico=/pghist_replica/ts_historico \
     -T /pgfast/ts_rapido=/pgfast_replica/ts_rapido
```

### 6.8. `DROP TABLESPACE` que falla

```sql
DROP TABLESPACE historico;
-- ERROR:  tablespace "historico" is not empty

-- ¿En qué bases tiene objetos? (consultar pg_class en cada base, o revisar el directorio)
```

```bash
sudo -u postgres ls /pghist/ts_historico/PG_17_*/
# 16384  24577        ← OID de las bases que aún tienen objetos en este tablespace
```

---

## 7. Enfoque profesional DBA

- **Usar tablespaces solo cuando aporten valor**: almacenamiento heterogéneo, temporales dedicados o restricciones de capacidad; no para organización lógica ni como unidad de copia.
- **Configurar opciones de coste por tablespace** cuando los dispositivos tienen características distintas.
- **Preparar las réplicas y los entornos de restauración** con las rutas de los tablespaces (o usar `--tablespace-mapping`), y crear los directorios en las réplicas antes de crear tablespaces en el primario.
- **Mover objetos con planificación**: ventanas para `SET TABLESPACE`, `REINDEX CONCURRENTLY` y herramientas en línea para minimizar bloqueos; prever el volumen de WAL generado.
- **Gestionar privilegios** (`CREATE` sobre el tablespace) y `default_tablespace`/`temp_tablespaces` por rol o base cuando corresponda.
- **Vigilar el espacio** de cada volumen de tablespace y considerarlo en la protección (redundancia) igual que el volumen de datos.
- **No trasladar** los conceptos de tablespace de Oracle (cuotas, transporte, recuperación por tablespace) a PostgreSQL.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tablespaces para "organizar" | Complejidad sin beneficio | Esquemas y bases |
| Tablespace dentro de `PGDATA` | Problemas en copias y herramientas | Fuera de `PGDATA` |
| `CREATE TABLESPACE` sin la ruta en las réplicas | La réplica deja de aplicar WAL | Crear los directorios antes |
| Restaurar copias en rutas distintas | Fallo de la restauración | `--tablespace-mapping` |
| `ALTER TABLE ... SET TABLESPACE` en horario de servicio | Tabla bloqueada durante la copia | Ventana; herramientas en línea |
| Mover tablas olvidando sus índices | Índices en el tablespace antiguo | Mover índices explícitamente |
| `DROP TABLESPACE` con objetos en otras bases | Error | Vaciarlo en todas las bases |
| Volumen de tablespace sin la misma protección que los datos | Pérdida del clúster | Misma redundancia |
| Volumen de tablespace lleno | Errores de escritura en sus objetos | Monitoreo |
| Opciones de coste no ajustadas para almacenamiento distinto | Planes inadecuados | `ALTER TABLESPACE ... SET` |
| Esperar cuotas por tablespace | No existen | Monitoreo o volúmenes separados |

---

## 9. Resumen conceptual

- Un **tablespace** de PostgreSQL es un **directorio** donde se guardan archivos de relaciones; los predefinidos son `pg_default` (`base/`) y `pg_global` (`global/`); los demás se crean con `CREATE TABLESPACE ... LOCATION` en un directorio vacío fuera de `PGDATA`.
- Los objetos van al tablespace indicado explícitamente, al de **`default_tablespace`** o al **tablespace por defecto de la base**; los temporales, a **`temp_tablespaces`** (rotando entre ellos). Crear objetos requiere el privilegio `CREATE` sobre el tablespace.
- Cada tablespace admite **opciones de coste** de E/S para el optimizador.
- **Mover** objetos (`SET TABLESPACE`, `ALL IN TABLESPACE`) los **copia** con bloqueo **`ACCESS EXCLUSIVE`**; `REINDEX CONCURRENTLY` con `TABLESPACE` (14+) y herramientas como `pg_repack` reducen los bloqueos.
- Los tablespaces **no** son unidades de copia, recuperación, cuota ni transporte: las copias físicas, las réplicas y las restauraciones necesitan todas sus rutas (o mapearlas), y la pérdida de un volumen de tablespace daña el clúster.
- Son útiles para **almacenamiento heterogéneo** y **temporales dedicados**; con volúmenes ampliables suelen ser innecesarios.
- Los tablespaces de **Oracle** son un concepto distinto (lógico, obligatorio, con archivos de datos, cuotas, estados y transporte).

---

## Referencias y documentación oficial

- [PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html)
- [PostgreSQL — CREATE TABLESPACE](https://www.postgresql.org/docs/current/sql-createtablespace.html), [ALTER TABLESPACE](https://www.postgresql.org/docs/current/sql-altertablespace.html) y [DROP TABLESPACE](https://www.postgresql.org/docs/current/sql-droptablespace.html)
- [PostgreSQL — Client Connection Defaults (`default_tablespace`, `temp_tablespaces`)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — ALTER TABLE (`SET TABLESPACE`, `ALL IN TABLESPACE`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — ALTER DATABASE (`SET TABLESPACE`)](https://www.postgresql.org/docs/current/sql-alterdatabase.html)
- [PostgreSQL — REINDEX (`TABLESPACE`, `CONCURRENTLY`)](https://www.postgresql.org/docs/current/sql-reindex.html)
- [PostgreSQL — pg_basebackup (`--tablespace-mapping`)](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [PostgreSQL — Database File Layout (estructura de los tablespaces)](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [PostgreSQL — `pg_tablespace`](https://www.postgresql.org/docs/current/catalog-pg-tablespace.html)
- [Oracle Database 19c — Administrator's Guide: Managing Tablespaces (para la comparación)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tablespaces.html)
