# Examen diario — Semana 14, Día 5: Directorios y archivos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 14, Día 5: *Directorios y archivos*), `FUNDAMENTALS/S14D5_DIRECTORIOS_ARCHIVOS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de estructura y operación):**
  - Mapa del directorio de datos (`PGDATA`) y función de cada subdirectorio.
  - Archivos de relación (fork principal, segmentos de 1 GB, `_fsm`, `_vm`, `_init`) y relfilenode; TOAST.
  - Directorios `base` y `global` (`pg_control`, `pg_filenode.map`).
  - WAL (`pg_wal`, nombres de segmento, `archive_status`, historia, `summaries`) y su retención.
  - Directorios del estado de las transacciones (`pg_xact`, `pg_subtrans`, `pg_multixact`...).
  - Archivos de configuración (`postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf`) y su ubicación.
  - Archivos de señal y de copia (`postmaster.pid`, `standby.signal`, `recovery.signal`, `backup_label`, `tablespace_map`).
  - Tablespaces (estructura, usos legítimos, limitaciones).
  - Temporales, sockets y otros elementos fuera de `PGDATA`.
  - Disposición según la distribución; permisos y SELinux; copias físicas coherentes.
  - De una tabla a su archivo; reescritura de relaciones; ciclo de vida de los segmentos de WAL; estadísticas acumuladas en disco.
  - Lo que nunca debe hacerse a mano; vigilancia del espacio; mover componentes del clúster.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Parámetros de configuración (`max_wal_size`, `log_*`, memoria) → Semana 15; `pg_hba.conf` en detalle → Semana 16.
  - Tablespaces, páginas, tuplas y VACUUM en detalle → Semana 17.
  - Internals de páginas, MVCC, WAL y *checkpoints* → Semanas 27 a 30.
  - Copias de seguridad, `pg_basebackup` y PITR → Semanas 40 y 41.
  - Ranuras y réplicas → Semana 44; replicación lógica → Semana 45.

---

## Sección teórica

1. Describe la función de `base/`, `global/`, `pg_wal/`, `pg_xact/`, `pg_tblspc/`, `pg_replslot/` y `pg_stat/`.

2. Explica cómo se almacena una relación en archivos: fork principal, segmentos, mapa de espacio libre, mapa de visibilidad y fork de inicialización. ¿Por qué el relfilenode puede no coincidir con el OID?

3. ¿Qué es TOAST y cuándo se utiliza?

4. ¿Qué contiene `global/pg_control` y por qué es crítico?

5. Explica la estructura del nombre de un segmento de WAL, la función de `archive_status` y qué factores impiden reciclar o eliminar un segmento.

6. ¿Qué contienen `pg_xact`, `pg_subtrans` y `pg_multixact`? ¿Por qué no son registros que se puedan borrar y cuándo se truncan?

7. Compara `postgresql.conf` y `postgresql.auto.conf`: cómo se modifican y cuál prevalece. ¿Qué parámetros permiten cambiar la ubicación de la configuración?

8. Explica `standby.signal`, `recovery.signal` y `backup_label`. ¿Qué ocurre si se borra `backup_label` de una copia restaurada?

9. ¿Qué son los tablespaces en PostgreSQL? ¿Cuáles son sus usos legítimos y sus limitaciones frente a los de Oracle?

---

## Sección práctica

**Ejercicio 1. Localizar archivos.** `SELECT pg_relation_filepath('ventas.pedido')` devuelve `base/16384/24611`, y la tabla ocupa 3,5 GB.

a) Explica cada componente de la ruta.
b) ¿Qué archivos tendrá la tabla en el directorio y qué contiene cada uno?
c) ¿En qué segmento y desplazamiento está el bloque 300.000?
d) Tras un `VACUUM FULL ventas.pedido`, ¿qué cambia en los archivos y por qué?
e) ¿Qué espacio adicional necesita esa operación?
f) ¿Cómo detectarías archivos huérfanos?

**Ejercicio 2. Espacio en disco.** El volumen del WAL está al 95 %.

a) Un compañero propone borrar los segmentos más antiguos de `pg_wal`. ¿Qué consecuencias tendría?
b) ¿Qué causas investigarías y con qué funciones o vistas?
c) ¿Qué indica un número creciente de archivos `.ready`?
d) ¿Cómo afecta una ranura de replicación inactiva?
e) Enumera las alertas habituales que configurarías para el espacio.
f) ¿Qué funciones usarías para medir el tamaño de bases, tablas con TOAST, índices, temporales y registros?

**Ejercicio 3. Lo que nunca debe hacerse.** Explica la consecuencia de cada acción:

a) Borrar archivos de `pg_xact` porque "son registros antiguos".
b) Borrar `postmaster.pid` con el servidor en marcha.
c) Editar `postgresql.auto.conf` a mano con el servidor en marcha.
d) Copiar los archivos de una tabla a otra base para "migrarla".
e) Ejecutar un antivirus sobre `PGDATA` en caliente.
f) Ejecutar `pg_resetwal` para resolver un arranque fallido sin analizar la causa.

**Ejercicio 4. Copias y movimientos.** Analiza:

a) ¿Por qué no es válido copiar `PGDATA` con `cp` o `rsync` con el servidor en marcha? Indica tres formas correctas de obtener una copia física.
b) ¿Qué archivos se excluyen o regeneran en una copia restaurada y cuál es imprescindible?
c) Describe el procedimiento para mover el directorio de datos completo a un nuevo volumen en Red Hat.
d) Describe el procedimiento para mover el WAL a otro volumen.
e) ¿Cómo moverías una tabla a otro tablespace y qué bloqueo implica?
f) ¿Por qué un tablespace nunca debe crearse dentro de `PGDATA`?

**Ejercicio 5. Distribuciones, permisos y estadísticas.** Analiza:

a) Compara la ubicación de datos, configuración, registros y sockets en Red Hat y en Debian.
b) El servidor no arranca tras restaurar el directorio con permisos `0755`. ¿Por qué? ¿Qué permisos debe tener?
c) Los datos están en `/pgdata` en RHEL con SELinux activo y el servidor no puede acceder. ¿Qué contexto falta?
d) Tras una parada inmediata, las estadísticas de `pg_stat_user_tables` aparecen a cero. ¿Por qué y qué efecto tiene en autovacuum?
e) ¿Dónde se guardan los archivos temporales de las consultas y cuándo se eliminan?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | base: bases por OID; global: catálogos compartidos y pg_control; pg_wal: WAL; pg_xact: estado de los XID; pg_tblspc: enlaces a los tablespaces; pg_replslot: ranuras; pg_stat: estadísticas guardadas al parar. |
| T2 | Páginas de 8 kB en segmentos de 1 GB (.1, .2), _fsm espacio libre, _vm visibilidad, _init para UNLOGGED. Las reescrituras (TRUNCATE, VACUUM FULL, CLUSTER, REINDEX) cambian el relfilenode. |
| T3 | Compresión y almacenamiento fuera de línea de valores grandes en una tabla asociada, porque la fila debe caber en 8 kB. |
| T4 | Versión, identificador del sistema, estado, último checkpoint, tamaños y sumas: sin él el clúster no arranca ni se recupera. |
| T5 | Línea temporal + número de segmento (24 hex). .ready → .done tras archivar. Retención por checkpoint, archivado pendiente, ranuras, wal_keep_size, max/min_wal_size. |
| T6 | Estado de los XID, padres de las subtransacciones, multixacts (SLRU). Son datos de visibilidad esenciales; se truncan al avanzar el congelamiento con VACUUM. |
| T7 | conf a mano o con gestión de configuración (include); auto.conf solo con ALTER SYSTEM, se lee después y prevalece (`allow_alter_system`). `config_file`, `hba_file`, `ident_file`, `data_directory`. |
| T8 | standby: arranca como réplica; recovery: recuperación desde el archivo y promoción; backup_label: punto de inicio de la recuperación de una copia base. Sin él la recuperación empieza mal y la copia queda corrupta. |
| T9 | Directorios fuera de PGDATA para otro almacenamiento o capacidad. No son unidades de copia ni de recuperación independientes (no son transportables); perder el volumen daña el clúster; con almacenamiento flexible es mejor ampliar el volumen. |
| P1 | a) Tablespace pg_default (base), OID de la base y relfilenode. b) 24611, .1, .2, .3 (segmentos), _fsm y _vm. c) Segmento 300000/131072 = 2 (archivo .2), desplazamiento (300000−262144)×8192. d) Relfilenode nuevo: archivos nuevos y los antiguos se borran al confirmar. e) El tamaño de la tabla más la copia nueva. f) Comparando los archivos del directorio con el catálogo. |
| P2 | a) Clúster irrecuperable y réplicas y copias inservibles. b) Archivado (`pg_ls_archive_statusdir`), ranuras (`pg_replication_slots`), wal_keep_size, max_wal_size. c) Archivado atrasado o fallando. d) Retiene el WAL desde restart_lsn. e) Ocupación del volumen de WAL, .ready crecientes, ranuras inactivas, temporales. f) `pg_database_size`, `pg_table_size`/`pg_total_relation_size`, `pg_indexes_size`, `pg_ls_tmpdir`, `pg_ls_logdir`. |
| P3 | a) Pérdida de visibilidad: datos corruptos. b) Posible segundo servidor sobre los mismos datos. c) ALTER SYSTEM sobrescribe los cambios. d) Basura (dependen del catálogo y del estado de las transacciones). e) Bloqueos de archivos y copias incoherentes. f) Herramienta de último recurso con datos inconsistentes. |
| P4 | a) Los archivos cambian durante la copia (páginas rotas). Servidor detenido, pg_basebackup/pgBackRest/Barman, instantáneas atómicas de todos los volúmenes. b) Se excluyen postmaster.pid, pg_stat_tmp, pg_replslot, pgsql_tmp, pg_dynshmem; imprescindible: backup_label. c) Detener, copiar conservando propietarios, permisos y enlaces, drop-in con PGDATA, SELinux, arrancar. d) Detener, mover pg_wal, enlace simbólico, SELinux, arrancar. e) `ALTER TABLE … SET TABLESPACE` (reescritura con bloqueo exclusivo) o herramientas en línea. f) Causa problemas en copias y herramientas. |
| P5 | a) RH: `/var/lib/pgsql/17/data`, configuración en PGDATA, `PGDATA/log`, `/run/postgresql`. Debian: `/var/lib/postgresql/17/main`, `/etc/postgresql/17/main`, `/var/log/postgresql`, `/var/run/postgresql`. b) Se niega a arrancar con permisos abiertos: 0700 (0750 con grupo). c) `postgresql_db_t` (y `postgresql_log_t` para logs). d) Solo se guardan al parar limpiamente; autovacuum pierde los contadores de su disparo hasta que se acumulen (ANALYZE). e) `base/pgsql_tmp` o el pgsql_tmp del tablespace; al terminar la operación o al arrancar tras una caída. |
