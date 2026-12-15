# Semana 64 · Día 2 — Cloud, migraciones y seguridad empresarial: pg_upgrade

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Actualización de versión mayor de PostgreSQL con `pg_upgrade`: funcionamiento, modos, procedimiento, réplicas, alta disponibilidad y vuelta atrás
> **Tecnologías:** PostgreSQL 13–18 (`--clone` disponible desde 12; `--copy-file-range` desde 17; `--swap` desde 18; conservación de slots lógicos y suscripciones desde 17 —con origen 17+—; conservación de estadísticas del optimizador desde 18; `initdb` activa los checksums por defecto desde 18). Patroni, CloudNativePG y servicios gestionados como contexto.

---

## 1. Introducción

### 1.1 Definición

**`pg_upgrade`** es la herramienta de PostgreSQL para **actualizar un clúster a una versión mayor** sin volcar y recargar los datos. En lugar de exportar e importar (S64D1), crea un clúster nuevo vacío con la versión de destino, **traslada la definición del catálogo** (esquemas, tablas, índices, funciones, roles...) mediante un volcado solo de esquema, y **reutiliza los archivos de datos** de usuario existentes (copiándolos, enlazándolos, clonándolos o moviéndolos), ya que el formato de almacenamiento de las tablas e índices es compatible entre versiones mayores.

### 1.2 Propósito

- Actualizar bases de datos grandes con una **parada de minutos**, independiente del volumen de datos (en los modos de enlace, clonación o intercambio).
- Mantener las bases de datos en **versiones soportadas** (5 años por versión mayor, S55D5) y aprovechar mejoras de rendimiento y funcionalidad.

### 1.3 Importancia y contexto

Para bases de datos de cientos de GB o varios TB, un dump/restore puede requerir muchas horas de parada; `pg_upgrade` es el método habitual de actualización mayor en servidores propios y es el que usan internamente muchos servicios gestionados y operadores. Esta lección detalla su funcionamiento y el procedimiento seguro, incluidas las réplicas y los clústeres de alta disponibilidad. El día 3 trata la alternativa con replicación lógica, cuando se necesita una parada aún menor o un cambio de plataforma.

---

## 2. Fundamentos y conceptos

### 2.1 Qué hace `pg_upgrade`

```text
 Clúster antiguo (v13)                         Clúster nuevo (v17, creado con initdb)
 ├── Catálogo del sistema v13   ── pg_dump --schema-only (binario v17) ──►  Catálogo v17 (recreado)
 ├── Archivos de datos de usuario  ── copia / enlace duro / clonación / intercambio ──► mismos archivos
 ├── pg_xact, pg_multixact (estado de transacciones)  ── copiados/convertidos ──►
 └── Contadores (XID, OID, LSN...)  ── fijados en el clúster nuevo (pg_resetwal) ──►
```

- Los **archivos de datos** (tablas e índices) se reutilizan porque su formato en disco es compatible.
- El **catálogo** del sistema cambia entre versiones mayores, por eso se recrea con un volcado de esquema y una restauración en modo especial (`--binary-upgrade`) que conserva los OID y nombres de archivo (*relfilenode*).
- El **WAL** no se traslada: el clúster nuevo comienza una historia de WAL nueva (los backups y el archivado anteriores no sirven para PITR en el nuevo clúster).

### 2.2 Modos de transferencia de archivos

| Modo | Funcionamiento | Velocidad | Clúster antiguo tras la actualización |
|---|---|---|---|
| **`--copy`** (por defecto) | Copia todos los archivos de datos | Lenta (proporcional al tamaño); requiere el doble de espacio | **Intacto** y utilizable |
| **`--link`** | Enlaces duros (*hard links*) a los mismos archivos | Muy rápida | **No utilizable** una vez arrancado el clúster nuevo (comparten archivos); requiere el mismo sistema de archivos |
| **`--clone`** | Clonación con *reflinks* (copy-on-write: XFS con reflink, Btrfs, APFS) | Muy rápida | **Intacto**; el espacio solo crece con los cambios |
| **`--copy-file-range`** (PG 17+) | Copia eficiente con `copy_file_range()` del núcleo (puede aprovechar copy-on-write) | Rápida según el sistema de archivos | Intacto |
| **`--swap`** (PG 18+) | Mueve los directorios de datos del clúster antiguo al nuevo | La más rápida | **Destruido** (no recuperable) |

### 2.3 Requisitos

| Requisito | Detalle |
|---|---|
| Binarios de **ambas** versiones instalados | `-b` (antiguos) y `-B` (nuevos) |
| Clúster nuevo creado con `initdb` | Con codificación, configuración regional y opciones compatibles con el antiguo; **ajuste de checksums igual** (desde PG 18 `initdb` los activa por defecto: para un origen sin checksums, usar `--no-data-checksums`) |
| **Misma arquitectura** de CPU y opciones de compilación compatibles | Tamaño de bloque, etc. |
| **Extensiones** instaladas en la versión nueva | Mismas extensiones (con versión compatible) disponibles para el binario nuevo |
| Ambos clústeres **detenidos** durante la actualización | (la comprobación `--check` puede hacerse con el antiguo en marcha) |
| Usuario de instalación | Ejecutar como el usuario propietario (`postgres`) con acceso a ambos directorios |
| Espacio | En modo `--copy`, otro tanto del tamaño de los datos |

---

## 3. Arquitectura: procedimiento

### 3.1 Fases de una actualización con `pg_upgrade`

```text
 PREPARACIÓN (días antes)
   1. Leer las notas de versión de TODAS las versiones mayores intermedias (cambios incompatibles)
   2. Instalar binarios nuevos y paquetes de extensiones para la versión nueva
   3. initdb del clúster nuevo con las mismas opciones (encoding, locale, checksums)
   4. pg_upgrade --check (con el antiguo en marcha) → corregir incompatibilidades
   5. Ensayo completo en una copia (restauración de backup / clon) y medición de tiempos
   6. Pruebas de las aplicaciones contra la versión nueva
 EJECUCIÓN (ventana)
   7. Backup completo verificado del clúster antiguo (punto de vuelta atrás)
   8. Parar aplicaciones; detener el clúster antiguo limpiamente
   9. pg_upgrade (modo elegido)  → revisar la salida y los avisos
  10. Trasladar configuración (postgresql.conf, pg_hba.conf, parámetros) al clúster nuevo
  11. Arrancar el clúster nuevo; actualizar extensiones (scripts generados)
  12. Estadísticas: vacuumdb --analyze-in-stages (o --missing-stats-only en PG 18)
  13. Pruebas de humo; abrir tráfico
 POSTERIOR
  14. Reconstruir/actualizar réplicas; nuevo backup completo + archivado de WAL del clúster nuevo
  15. Supervisión reforzada (planes, rendimiento)
  16. Eliminar el clúster antiguo (delete_old_cluster.sh) tras el periodo de seguridad
```

### 3.2 Comprobaciones de `--check`

`pg_upgrade --check` detecta, sin modificar nada, problemas como:

| Problema | Ejemplo |
|---|---|
| Tipos de datos incompatibles en columnas de usuario | Tipos `reg*` (salvo algunos), tipos eliminados en versiones recientes |
| Extensiones o bibliotecas no disponibles en el binario nuevo | Bibliotecas de `shared_preload_libraries` o de funciones en C |
| Transacciones preparadas pendientes | `pg_prepared_xacts` |
| Diferencias de configuración incompatibles | Codificación, checksums, tamaños de bloque |
| Usuarios/objetos especiales | Funciones de sistema redefinidas, roles con nombres reservados |
| Slots de replicación lógica no consumidos (cuando se migran, PG 17+) | Slots con cambios pendientes |

### 3.3 Réplicas y alta disponibilidad

| Situación | Procedimiento |
|---|---|
| **Réplicas físicas** en streaming | Tras actualizar el primario: **reconstruirlas** desde el primario nuevo (`pg_basebackup` o la herramienta de backup), o seguir el procedimiento documentado de **rsync** con `--hard-links` (actualiza las réplicas reutilizando sus archivos, solo con `--link` y siguiendo estrictamente el orden documentado) |
| **Slots de replicación física** | No se trasladan: recrearlos |
| **Slots lógicos y suscripciones** | Desde PG 17 (con origen 17+) se conservan si cumplen las condiciones; en versiones anteriores, recrear publicaciones/suscripciones y resincronizar |
| **Patroni** | Procedimiento específico: pausar Patroni, actualizar el líder con `pg_upgrade`, actualizar la configuración de Patroni (binarios, versión), limpiar/reinicializar el estado del clúster en el DCS, reconstruir las réplicas; existen guías y scripts de la comunidad |
| **CloudNativePG** | Actualización mayor **in situ** cambiando la imagen (versiones recientes del operador, usa `pg_upgrade` con parada) o clúster nuevo con importación/replicación lógica (S59D2) |
| **Servicios gestionados** | El proveedor ejecuta `pg_upgrade` internamente (actualización mayor in situ) o se usa Blue/Green (lógica) |

### 3.4 Vuelta atrás

| Modo usado | Posibilidad de volver al clúster antiguo |
|---|---|
| `--copy`, `--clone`, `--copy-file-range` | El clúster antiguo está intacto: se puede volver a arrancar (perdiendo los cambios hechos en el nuevo) |
| `--link` | Solo **antes** de arrancar el clúster nuevo (y, según la documentación, eliminando el archivo de control añadido); una vez arrancado, el antiguo no es utilizable: **restaurar el backup** |
| `--swap` | El antiguo se destruye: **restaurar el backup** |

Un **backup completo verificado** antes de empezar es obligatorio en cualquier modo.

---

## 4. Funcionamiento interno

### 4.1 Pasos internos

1. Comprobaciones de compatibilidad de ambos clústeres.
2. Volcado del esquema del clúster antiguo con `pg_dump --binary-upgrade` (y de los objetos globales).
3. Congelado y copia del estado de transacciones (`pg_xact`, `pg_multixact`) y fijación de los contadores (XID, OID, multixact) del clúster nuevo para que coincidan.
4. Restauración del esquema en el clúster nuevo conservando OID y *relfilenodes*.
5. Transferencia de los archivos de datos de usuario según el modo.
6. Generación de scripts auxiliares: `delete_old_cluster.sh` y, si procede, `update_extensions.sql`.
7. (PG 18+) Conservación de las estadísticas del optimizador.

### 4.2 Paralelismo

- `--jobs` (`-j N`) paraleliza el volcado/restauración del esquema por base de datos y la transferencia de archivos por tablespace.
- Con muchas bases de datos o muchos objetos (decenas de miles de tablas), la fase de esquema puede dominar el tiempo: el paralelismo ayuda.

### 4.3 Qué no se traslada

| Elemento | Acción |
|---|---|
| `postgresql.conf`, `pg_hba.conf`, `pg_ident.conf` | Copiar/adaptar manualmente (parámetros eliminados o renombrados en la versión nueva) |
| WAL y archivado | Nueva historia de WAL: nuevo backup base y configuración del archivado |
| Slots físicos | Recrear |
| Estadísticas del optimizador (antes de PG 18) | `ANALYZE` |
| Estadísticas acumuladas (`pg_stat_*`, `pg_stat_statements`) | Se reinician |
| Archivos fuera de `PGDATA` (scripts, certificados) | Configurar en el nuevo |

### 4.4 Tiempo de parada

| Componente | Duración típica |
|---|---|
| Parada limpia del antiguo | Segundos–minutos (checkpoint) |
| `pg_upgrade --link/--clone/--swap` | Minutos (dominado por el número de objetos del catálogo) |
| `pg_upgrade --copy` | Proporcional al tamaño (horas en bases de datos grandes) |
| Arranque + actualización de extensiones | Minutos |
| `ANALYZE` mínimo (primera etapa de `--analyze-in-stages`) | Minutos (depende del tamaño); en PG 18, reducido |
| Reconstrucción de réplicas | Después de abrir el tráfico (periodo sin redundancia) |

El tiempo exacto solo se conoce **ensayando** con una copia de producción.

---

## 5. Conceptos técnicos importantes

### 5.1 Checksums de datos y PostgreSQL 18

- `pg_upgrade` exige que el clúster nuevo tenga el **mismo ajuste de checksums** que el antiguo.
- Desde PostgreSQL 18, `initdb` activa los checksums **por defecto**: al actualizar desde un clúster sin checksums hay que crear el nuevo con `--no-data-checksums` (o activar antes los checksums en el antiguo con `pg_checksums`, con el clúster detenido).
- Activar checksums es recomendable (detección de corrupción, requisito de `pg_rewind` sin `wal_log_hints`), pero en clústeres grandes `pg_checksums --enable` requiere parada y recorre todos los datos.

### 5.2 Collation en la actualización

`pg_upgrade` mantiene los índices existentes; si la actualización coincide con un **cambio de sistema operativo/glibc** (por ejemplo, se instala la versión nueva en un servidor nuevo y se mueven los datos), los índices de texto pueden quedar inconsistentes: comprobar versiones de collation y reindexar (S64D1, S57D2). Actualizar la versión de PostgreSQL **en el mismo sistema operativo** evita este problema.

### 5.3 Saltar varias versiones

- `pg_upgrade` permite actualizar de una versión antigua soportada por la herramienta directamente a la nueva (por ejemplo, 12 → 17), sin pasos intermedios.
- Hay que leer las notas de versión de **todas** las versiones intermedias: cambios incompatibles (parámetros eliminados, cambios de comportamiento, funciones retiradas) se acumulan.

### 5.4 Después de la actualización

| Tarea | Motivo |
|---|---|
| `ANALYZE` (o verificar las estadísticas conservadas en PG 18) | Planes de ejecución correctos |
| `ALTER EXTENSION ... UPDATE` (script generado) | Versiones de extensiones adaptadas a la nueva versión |
| `REINDEX` de índices afectados por cambios de versión (si las notas lo indican) | Algunas versiones cambian el formato o el comportamiento de ciertos índices |
| Nuevo backup base y comprobación del archivado | PITR desde el nuevo clúster |
| Revisión de `pg_stat_statements` y planes de las consultas principales | Detectar regresiones de rendimiento |
| Eliminar el clúster antiguo | Tras confirmar que no se necesitará la vuelta atrás |

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación y comprobación (RHEL / paquetes PGDG)

```bash
# Como root: binarios y extensiones de la versión nueva
dnf install -y postgresql17-server postgresql17-contrib pgaudit_17 pg_partman_17

# Como postgres: crear el clúster nuevo con las mismas opciones que el antiguo
/usr/pgsql-13/bin/pg_controldata /var/lib/pgsql/13/data | grep -E 'checksum|Database block size'
psql -XAtc "SELECT pg_encoding_to_char(encoding), datcollate, datctype FROM pg_database WHERE datname = 'template1'"

/usr/pgsql-17/bin/initdb -D /var/lib/pgsql/17/data --encoding=UTF8 --locale=es_ES.UTF-8 --data-checksums

# Comprobación sin cambios (el antiguo puede estar en marcha)
/usr/pgsql-17/bin/pg_upgrade \
  -b /usr/pgsql-13/bin -B /usr/pgsql-17/bin \
  -d /var/lib/pgsql/13/data -D /var/lib/pgsql/17/data \
  --check --jobs 4
```

```text
Performing Consistency Checks on Old Live Server
------------------------------------------------
Checking cluster versions                                     ok
Checking database user is the install user                    ok
Checking for prepared transactions                            ok
Checking for contrib/isn with bigint-passing mismatch         ok
Checking for incompatible "aclitem" data type                 ok
Checking for presence of required libraries                   fatal
...
Your installation references loadable libraries that are missing from the new installation.
A list of problem libraries is in the file: .../loadable_libraries.txt
```

**Qué representa:** la preparación verifica que el clúster nuevo tenga las mismas opciones (checksums, codificación, configuración regional) y `--check` detecta incompatibilidades (en el ejemplo, una extensión sin paquete para la versión 17), que se corrigen antes de la ventana. La salida exacta varía entre versiones.

### 6.2 Actualización en modo enlace

```bash
# 1. Backup completo verificado (pgBackRest, S40–S41)
pgbackrest --stanza=pg-erp --type=full backup && pgbackrest --stanza=pg-erp verify

# 2. Parar aplicaciones y el clúster antiguo
systemctl stop postgresql-13

# 3. Actualizar
cd /var/lib/pgsql
time /usr/pgsql-17/bin/pg_upgrade \
  -b /usr/pgsql-13/bin -B /usr/pgsql-17/bin \
  -d /var/lib/pgsql/13/data -D /var/lib/pgsql/17/data \
  --link --jobs 4

# 4. Configuración: trasladar y revisar parámetros (no copiar a ciegas)
diff <(grep -vE '^\s*(#|$)' 13/data/postgresql.conf) <(grep -vE '^\s*(#|$)' 17/data/postgresql.conf)
cp 13/data/pg_hba.conf 17/data/pg_hba.conf

# 5. Arrancar el nuevo y actualizar extensiones
systemctl enable --now postgresql-17
psql -X -f update_extensions.sql            # si pg_upgrade lo generó

# 6. Estadísticas
/usr/pgsql-17/bin/vacuumdb --all --analyze-in-stages --jobs 4
```

**Qué representa:** el procedimiento habitual con parada de minutos: backup verificado, actualización con enlaces duros y paralelismo, revisión de la configuración (los parámetros eliminados en la versión nueva impedirían el arranque), extensiones y estadísticas. Con `--link`, una vez arrancado el clúster 17, el 13 ya no es utilizable: la vuelta atrás es la restauración del backup.

### 6.3 Actualización con clonación (vuelta atrás inmediata)

```bash
# Sistema de archivos XFS con reflink=1 (mkfs.xfs -m reflink=1) o Btrfs
/usr/pgsql-17/bin/pg_upgrade -b /usr/pgsql-13/bin -B /usr/pgsql-17/bin \
  -d /var/lib/pgsql/13/data -D /var/lib/pgsql/17/data --clone --jobs 4
```

**Qué representa:** casi tan rápido como `--link` pero dejando el clúster antiguo **intacto** (los archivos se comparten hasta que se modifican), lo que permite volver a arrancar la versión 13 si las pruebas tras la actualización fallan (perdiendo los cambios hechos en la 17).

### 6.4 Réplicas tras la actualización

```bash
# Opción sencilla y segura: reconstruir cada réplica desde el primario actualizado
systemctl stop postgresql-13                                   # en la réplica
rm -rf /var/lib/pgsql/17/data
/usr/pgsql-17/bin/pg_basebackup -h db01 -U replicador -D /var/lib/pgsql/17/data -X stream -R -C -S db02 -P
systemctl enable --now postgresql-17
```

**Qué representa:** la reconstrucción de las réplicas desde el primario actualizado (con un slot nuevo). Mientras se reconstruyen, el clúster no tiene redundancia: para bases de datos muy grandes, el procedimiento de rsync con enlaces duros de la documentación de `pg_upgrade` reduce ese tiempo, a cambio de un procedimiento más delicado que debe seguirse al pie de la letra.

### 6.5 Validación posterior

```sql
SELECT version();
SELECT extname, extversion FROM pg_extension ORDER BY 1;

-- Estadísticas presentes (tablas sin analizar)
SELECT schemaname, relname, last_analyze, last_autoanalyze
FROM   pg_stat_user_tables
WHERE  last_analyze IS NULL AND last_autoanalyze IS NULL
ORDER  BY n_live_tup DESC LIMIT 20;

-- Comprobación de índices B-tree con amcheck (muestra)
CREATE EXTENSION IF NOT EXISTS amcheck;
SELECT bt_index_check(c.oid) FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
JOIN pg_am a ON a.oid = c.relam WHERE a.amname = 'btree' AND c.relname LIKE 'facturas%';
```

**Qué representa:** verificaciones rápidas tras la actualización: versión, extensiones actualizadas, tablas sin estadísticas (en versiones anteriores a la 18, todas hasta el `ANALYZE`) e integridad de índices de muestra con `amcheck` (útil sobre todo si hubo cambio de sistema operativo).

---

## 7. Actualización de versión mayor: PostgreSQL y Oracle

| Aspecto | PostgreSQL (`pg_upgrade`) | Oracle (AutoUpgrade, día 4) |
|---|---|---|
| Principio | Reutilizar archivos de datos, recrear catálogo | Actualizar el diccionario de datos en el sitio |
| Herramienta recomendada | `pg_upgrade` | AutoUpgrade |
| Comprobaciones previas | `--check` | Modo `analyze` / prechecks de AutoUpgrade |
| Vuelta atrás | Clúster antiguo intacto (copy/clone) o backup | Restore point garantizado (Flashback Database) / backup / downgrade |
| Estadísticas | Recalcular (conservadas desde PG 18) | Recopilar estadísticas de diccionario y fijas |
| Réplicas | Reconstruir o rsync | Data Guard: standby actualizada mediante el redo del primario (procedimiento específico) |

---

## 8. Enfoque profesional DBA

- **Leer las notas de versión** de todas las versiones intermedias.
- **Preparar** binarios, extensiones y un clúster nuevo con las mismas opciones (incluidos los checksums en PG 18).
- **Ejecutar `--check`** con antelación y **ensayar** con una copia de producción, midiendo tiempos.
- **Backup completo verificado** antes de la ventana.
- **Elegir el modo** según el equilibrio entre velocidad y vuelta atrás (`--clone` si el sistema de archivos lo permite).
- **Trasladar la configuración** con revisión, actualizar extensiones, **recalcular estadísticas**.
- **Reconstruir réplicas**, nuevo backup base y archivado, supervisión de rendimiento.
- **Coordinar** con el gestor de HA (Patroni) o el operador y seguir sus procedimientos.

---

## 9. Consideraciones técnicas

- **`--link` y `--swap`** impiden volver al clúster antiguo una vez arrancado el nuevo.
- **El WAL no se traslada**: los backups del clúster antiguo no sirven para PITR en el nuevo.
- **Los checksums** deben coincidir (atención al valor por defecto de PG 18).
- **Las extensiones** deben existir para la versión nueva.
- **La configuración** puede contener parámetros eliminados en la versión nueva.
- **Las réplicas** quedan sin servicio hasta reconstruirlas.
- **Las estadísticas** deben recalcularse antes de la versión 18.
- **Un cambio de SO simultáneo** introduce riesgos de collation.

---

## 10. Resumen conceptual

- **`pg_upgrade`** actualiza un clúster a una versión mayor **reutilizando los archivos de datos** y **recreando el catálogo**; parada de minutos en modos rápidos.
- **Modos**: `--copy` (lento, antiguo intacto), **`--link`** (rápido, antiguo inutilizable), **`--clone`** (rápido, antiguo intacto, requiere reflinks), `--copy-file-range` (17+), **`--swap`** (18+, antiguo destruido).
- **Procedimiento**: notas de versión → binarios y extensiones → `initdb` compatible → **`--check`** → ensayo → **backup** → parada → `pg_upgrade` → configuración → extensiones → **estadísticas** → réplicas → nuevo backup → limpieza.
- **No se trasladan**: configuración, WAL/archivado, slots físicos, estadísticas (antes de 18).
- **HA**: reconstruir réplicas; procedimientos específicos para Patroni, operadores y servicios gestionados.

---

## 11. Referencias y documentación

- [PostgreSQL — pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
- [PostgreSQL — Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [PostgreSQL — vacuumdb (--analyze-in-stages)](https://www.postgresql.org/docs/current/app-vacuumdb.html)
- [PostgreSQL — pg_checksums](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [PostgreSQL 17 — Release notes (slots lógicos en pg_upgrade)](https://www.postgresql.org/docs/17/release-17.html)
- [PostgreSQL 18 — Release notes (estadísticas conservadas, --swap, checksums por defecto)](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL — amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [CloudNativePG — PostgreSQL major version upgrades](https://cloudnative-pg.io/documentation/current/postgres_upgrades/)
