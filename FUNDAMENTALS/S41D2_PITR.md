# Semana 41 · Día 2 — Backup y recuperación avanzada: PITR

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** PITR (Point-In-Time Recovery)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**PITR** (*Point-In-Time Recovery*, recuperación a un punto en el tiempo) es la capacidad de **restaurar un clúster PostgreSQL al estado exacto que tenía en un momento elegido** entre el backup base y el último WAL archivado. Se logra restaurando un **backup base físico** y **reaplicando el WAL archivado** hasta el punto deseado, deteniendo la recuperación allí.

### 1.2 Propósito

- **Deshacer errores lógicos:** un `DROP TABLE`, un `DELETE` sin `WHERE`, un `UPDATE` masivo incorrecto, un despliegue que corrompe datos.
- **Recuperar tras ataques o corrupción** detectados tarde: volver al último estado conocido como correcto.
- **Recuperar hasta el último cambio disponible** tras perder el servidor o el almacenamiento.
- **Crear copias de la base de datos tal como era** en un momento dado, para auditoría o análisis.

### 1.3 Importancia y contexto

Las réplicas protegen frente a fallos de hardware, pero **replican también los errores**: un `DROP TABLE` en el primario se aplica en milisegundos en todas las réplicas. Un `pg_dump` diario solo permite volver al momento del dump. PITR es el mecanismo que permite volver **al segundo anterior al error**.

Esta semana integra lo visto en la anterior: backup base (`pg_basebackup`, S40D5) + archivado de WAL (S41D1) = capacidad de PITR. El día 3 profundiza en los objetivos de recuperación; hoy se estudia el proceso completo.

---

## 2. Fundamentos y conceptos

### 2.1 La idea central

```text
Backup base (domingo 02:00)            Error (miércoles 11:42:15)      Ahora
        │                                         │                       │
WAL  ───┼─────────────────────────────────────────┼───────────────────────┼──►
        │◄──── WAL archivado reaplicado ─────────►│
        │                                         │
     restaurar                             detener aquí
```

1. Se restaura el **backup base**: el clúster vuelve al estado (difuso) del domingo.
2. Se reaplica el WAL desde el inicio del backup.
3. Se **detiene** la reaplicación justo antes del error.
4. Se abre la base de datos: refleja el estado del miércoles a las 11:42:14.

### 2.2 Recuperación tras caída vs recuperación desde archivo

PostgreSQL usa el mismo código de reaplicación de WAL (**redo**) en dos situaciones:

| | Recuperación tras caída (*crash recovery*) | Recuperación desde archivo (*archive recovery*) |
|---|---|---|
| Cuándo | Arranque tras una caída | Arranque con `recovery.signal` o `standby.signal` |
| Origen del WAL | Solo `pg_wal/` local | `restore_command` (archivo) + `pg_wal/` + streaming (standby) |
| Desde dónde | Último checkpoint en `pg_control` | LSN del `backup_label` |
| Hasta dónde | Fin del WAL local | Objetivo de recuperación o fin del WAL disponible |
| Resultado | Misma timeline | Nueva timeline al promover |

PITR es una **recuperación desde archivo con un objetivo**.

### 2.3 Archivos de señal

Desde PostgreSQL 12, el modo de arranque se controla con archivos vacíos en `PGDATA` (ya no existe `recovery.conf`; sus parámetros se pasaron a `postgresql.conf`):

| Archivo | Efecto |
|---|---|
| **`recovery.signal`** | Recuperación desde archivo; al terminar (alcanzar el objetivo o agotar el WAL), el servidor finaliza la recuperación según `recovery_target_action` |
| **`standby.signal`** | Modo standby: recuperación continua sin fin, esperando más WAL (archivo o streaming) |
| Ninguno | Arranque normal (con recuperación tras caída si es necesario) |

Si ambos existen, prevalece el modo standby.

### 2.4 Timelines

Al terminar una recuperación desde archivo y abrir la base de datos para escritura, PostgreSQL crea una **nueva timeline**:

```text
Timeline 1:  ──────────────────────────●──────────────────────────────► (historia original, incluye el error)
                                       │ 11:42:14 (punto de recuperación)
Timeline 2:                            └──────────────────────────────► (nueva historia tras el PITR)
```

- Los nuevos segmentos de WAL llevan el número de la nueva timeline (`00000002...`), de modo que **no sobrescriben** los segmentos de la timeline 1 en el archivo.
- Se crea y archiva el archivo **`00000002.history`**, que indica en qué LSN se separó la timeline 2 de la 1.
- La historia original sigue en el archivo: si el punto elegido no era el correcto, se puede repetir el PITR desde el mismo backup base, eligiendo otro punto en la timeline 1.

Las timelines son el mecanismo que permite **repetir recuperaciones y coexistir historias alternativas** sin confusión.

---

## 3. Arquitectura y componentes

### 3.1 Elementos necesarios

| Elemento | Función |
|---|---|
| **Backup base físico** anterior al punto objetivo | Punto de partida |
| **`backup_label`** (y `tablespace_map`) | Indica desde qué LSN empezar |
| **WAL archivado continuo** desde el inicio del backup hasta el punto objetivo | Cambios a reaplicar |
| **Archivos `.history`** de las timelines involucradas | Navegar entre timelines |
| **Binarios de la misma versión mayor** | Requisito de cualquier restauración física |
| **Servidor destino** con espacio suficiente | Datos + WAL descargado temporalmente |
| **Configuración de recuperación** | `restore_command`, objetivo, acción final |
| **`recovery.signal`** | Activar el modo de recuperación desde archivo |

### 3.2 Parámetros de recuperación

| Parámetro | Función |
|---|---|
| **`restore_command`** | Comando que copia un archivo del archivo de WAL a `pg_wal/` (`%f` nombre, `%p` ruta destino); debe devolver distinto de 0 si el archivo no existe |
| **`recovery_target_*`** | Punto de parada (día 3): `recovery_target`, `recovery_target_time`, `recovery_target_xid`, `recovery_target_lsn`, `recovery_target_name` |
| **`recovery_target_inclusive`** | Si se detiene justo después (`on`) o justo antes (`off`) del objetivo |
| **`recovery_target_timeline`** | Timeline a seguir (`latest` por defecto desde PG 12, `current` o un número) |
| **`recovery_target_action`** | Qué hacer al alcanzar el objetivo: `pause` (por defecto), `promote`, `shutdown` |
| **`recovery_end_command`** | Comando a ejecutar al finalizar la recuperación (opcional) |
| **`archive_cleanup_command`** | Limpieza del archivo en standbys (no se usa en PITR puntual) |

### 3.3 Proceso de recuperación

- El proceso **startup** es el que lee y reaplica el WAL.
- Para cada segmento que necesita, primero lo busca a través de `restore_command` en el archivo; si no lo encuentra, lo busca en `pg_wal/` local (y en standby, por streaming).
- **Checkpointer** realiza **restartpoints** (equivalente de checkpoints durante la recuperación), que permiten reanudar la recuperación sin empezar de cero si se interrumpe.
- Con **`hot_standby = on`** (valor por defecto), una vez alcanzado el punto de consistencia el servidor acepta **conexiones de solo lectura** durante la recuperación. Esto es clave en PITR: permite **inspeccionar los datos** en pausa antes de decidir si el punto es correcto.

---

## 4. Funcionamiento interno: procedimiento paso a paso

### 4.1 Preparación

1. **Determinar el objetivo:** cuándo ocurrió el error (hora aproximada, transacción, LSN). Cuanto más preciso, mejor (día 3).
2. **Elegir el backup base:** el más reciente que termine **antes** del objetivo (menos WAL a reaplicar = menor tiempo).
3. **Verificar la disponibilidad del WAL:** todos los segmentos desde el inicio de ese backup hasta el objetivo, sin huecos.
4. **Decidir dónde recuperar:**
   - **En un servidor aparte** (recomendado en errores lógicos): producción sigue funcionando; se extraen los datos necesarios del clúster recuperado y se reintroducen en producción.
   - **Sobre producción** (cuando todo el clúster debe volver atrás o el servidor se perdió): implica descartar todos los cambios posteriores al objetivo en **todas** las bases de datos del clúster.

### 4.2 Procedimiento sobre el servidor original (visión general)

1. **Detener** PostgreSQL.
2. **Conservar el estado actual:** mover o copiar `PGDATA` (y tablespaces) a otra ubicación. Contiene evidencia y, sobre todo, **segmentos de WAL no archivados** que podrían necesitarse.
3. **Restaurar el backup base** en `PGDATA` (y tablespaces), con propietario y permisos correctos.
4. **Vaciar `pg_wal/`** de la copia restaurada (si el backup incluía WAL, puede conservarse; el contenido obsoleto puede confundir la recuperación).
5. **Copiar a `pg_wal/` los segmentos no archivados** del clúster antiguo, si se quiere recuperar más allá del último segmento archivado.
6. **Configurar** `restore_command`, el objetivo y la acción en `postgresql.conf` (o `postgresql.auto.conf`).
7. **Crear `recovery.signal`**.
8. **Impedir conexiones de la aplicación** durante la recuperación (por ejemplo, ajustando temporalmente `pg_hba.conf` o el puerto).
9. **Arrancar** y seguir el log.
10. Al alcanzar el objetivo con `pause`: **inspeccionar** los datos con consultas de solo lectura.
11. Si el punto es correcto: **promover** (`SELECT pg_promote();`). Si no: detener, volver a restaurar el backup y repetir con otro objetivo (no se puede "retroceder" una recuperación ya avanzada).
12. Tras promover: nueva timeline, `recovery.signal` eliminado, base de datos abierta para escritura.
13. **Restaurar el acceso** de la aplicación.
14. **Tomar un nuevo backup base** en cuanto sea posible: es la nueva referencia en la nueva timeline.

### 4.3 Qué ocurre durante el arranque

1. El servidor encuentra `recovery.signal` y `backup_label`.
2. Lee el LSN de inicio de `backup_label` y la timeline.
3. Pide el primer segmento a `restore_command` y empieza a reaplicar.
4. Al alcanzar el **LSN final del backup**, registra que el clúster es **consistente** (`consistent recovery state reached`). A partir de aquí, con `hot_standby = on`, acepta conexiones de lectura.
5. Sigue reaplicando hasta encontrar el objetivo (por ejemplo, el primer commit con hora posterior a `recovery_target_time`).
6. Ejecuta `recovery_target_action`:
   - **`pause`:** detiene la reaplicación y espera; se reanuda con `pg_wal_replay_resume()` (que, en este contexto, finaliza la recuperación y promueve) o se promueve con `pg_promote()`.
   - **`promote`:** finaliza la recuperación y abre la base de datos para escritura.
   - **`shutdown`:** detiene el servidor; al arrancar de nuevo sin cambiar la configuración, volvería a entrar en recuperación (útil para tomar decisiones con calma o para preparar una copia).
7. Al promover: selecciona un nuevo ID de timeline, escribe el archivo `.history`, realiza un checkpoint de fin de recuperación y empieza a aceptar escrituras.

### 4.4 Si el objetivo no se alcanza

Si el WAL disponible termina antes del objetivo (falta un segmento o el objetivo es posterior al último WAL archivado), desde **PG 13** la recuperación termina con un **error FATAL** (`recovery ended before configured recovery target was reached`) en lugar de abrir la base de datos en un punto anterior sin avisar. Es una protección frente a recuperaciones incompletas inadvertidas.

### 4.5 PITR de "una sola base de datos"

PITR opera sobre **el clúster completo**: no se puede llevar una base de datos al pasado y dejar las demás en el presente. Cuando el error afecta solo a una base de datos o a algunas tablas, el procedimiento habitual es:

1. Realizar el PITR en un **servidor auxiliar**.
2. Extraer los objetos o filas necesarios (`pg_dump -t`, `COPY`, `postgres_fdw`/`dblink`).
3. Reintroducirlos en producción de forma controlada.

De esta forma, producción no pierde los cambios legítimos posteriores al error.

---

## 5. Conceptos técnicos importantes

### 5.1 Punto de consistencia

Hasta alcanzar el LSN final del backup base, los archivos restaurados son una mezcla de estados (copia difusa) y **no se pueden consultar**. Un objetivo de recuperación **anterior** al punto de consistencia de un backup no es alcanzable con ese backup: hay que usar uno anterior. Por eso el backup base elegido debe **terminar** antes del objetivo.

### 5.2 Tiempo de recuperación (RTO de un PITR)

```text
RTO ≈ tiempo de copiar/restaurar el backup base
    + tiempo de descargar el WAL necesario desde el archivo
    + tiempo de reaplicar ese WAL
    + tiempo de inspección y decisión
    + (si es en servidor aparte) tiempo de extraer y reintroducir datos
```

- La reaplicación la realiza **un único proceso** (startup): su velocidad depende de CPU, E/S aleatoria de los bloques modificados y latencia de `restore_command`. Puede ser bastante más lenta que la generación original del WAL en sistemas muy concurrentes.
- Reducir el RTO: backups base más frecuentes (o incrementales), almacenamiento rápido, `restore_command` eficiente (herramientas con descarga anticipada y paralela del WAL), `recovery_prefetch` (PG 15+, por defecto `try`), que anticipa la lectura de bloques referenciados en el WAL.

### 5.3 Pérdida de datos posterior al objetivo

Al promover en un punto anterior al presente, **todo lo ocurrido después en el clúster se descarta** (en la nueva timeline). Si el PITR se hace sobre producción, hay que evaluar qué transacciones legítimas se pierden y si deben reintroducirse. Esta es una **decisión de negocio**, no solo técnica.

### 5.4 Efectos secundarios a controlar en el clúster recuperado

| Elemento | Riesgo | Medida |
|---|---|---|
| **`archive_mode`/`archive_command`** | El clúster recuperado (en un servidor auxiliar) podría escribir en el **archivo de producción** | En servidores auxiliares, desactivar el archivado o apuntarlo a otro destino |
| **Suscripciones de replicación lógica** | Se reconectarían a los publicadores y consumirían cambios | Arrancar con suscripciones deshabilitadas o revisarlas antes de abrir |
| **Slots de replicación** | No se restauran desde `pg_basebackup` (su contenido se excluye); en otros métodos, pueden retener WAL | Revisar `pg_replication_slots` |
| **Trabajos programados** (`pg_cron`, cron del sistema) | Ejecutarían tareas contra datos antiguos o enviarían notificaciones | Desactivar en el auxiliar |
| **`primary_conninfo`** | Un clúster restaurado como standby podría conectarse a un primario equivocado | Revisar la configuración restaurada |
| **Secuencias** | Tras un PITR en producción, los valores de secuencias retroceden; identificadores ya entregados a sistemas externos pueden reutilizarse | Evaluar ajuste de secuencias |

### 5.5 Funciones de control durante la recuperación

| Función | Uso |
|---|---|
| `pg_is_in_recovery()` | Indica si el servidor está en recuperación |
| `pg_last_wal_replay_lsn()` | Último LSN reaplicado |
| `pg_last_xact_replay_timestamp()` | Hora del último commit reaplicado |
| `pg_get_wal_replay_pause_state()` (PG 14+) | `not paused`, `pause requested`, `paused` |
| `pg_wal_replay_pause()` / `pg_wal_replay_resume()` | Pausar / reanudar la reaplicación |
| `pg_promote()` (PG 12+) | Finalizar la recuperación y abrir para escritura |

---

## 6. Ejemplos ilustrativos

### 6.1 Escenario

```text
Domingo 02:00     pg_basebackup completo (B1) — termina a las 02:47
Miércoles 11:42   Un despliegue ejecuta: DELETE FROM ventas.pedidos;   (sin WHERE)
Miércoles 11:55   Se detecta el problema
Archivo de WAL    Continuo desde el domingo hasta las 11:55 (archive_timeout = 60 s)
Decisión          Recuperar en un servidor auxiliar hasta las 11:42:00 y reintroducir los pedidos
```

### 6.2 Restaurar el backup base en el servidor auxiliar

```bash
# Servidor auxiliar con la misma versión mayor de PostgreSQL, detenido
mkdir -p /pgdata/17/pitr && chmod 700 /pgdata/17/pitr
tar -C /pgdata/17/pitr -xf /backups/fisicos/B1/base.tar
# (descomprimir y extraer los tablespaces, si los hay)
rm -rf /pgdata/17/pitr/pg_wal/*
```

**Qué representa:** el clúster vuelve al estado difuso del backup del domingo. El `backup_label` incluido en `base.tar` queda en la raíz del directorio.

### 6.3 Configuración de recuperación

```ini
# /pgdata/17/pitr/postgresql.auto.conf (añadido)
restore_command          = 'cp /archivo_wal/db01/%f %p'
recovery_target_time     = '2026-12-16 11:42:00+00'
recovery_target_inclusive = off
recovery_target_action   = 'pause'

# Aislamiento del servidor auxiliar
port            = 5433
archive_mode    = off
```

```bash
touch /pgdata/17/pitr/recovery.signal
pg_ctl -D /pgdata/17/pitr start
```

**Qué representa:** la recuperación descargará cada segmento desde el archivo, se detendrá antes del primer commit posterior a las 11:42:00 y quedará en pausa. El servidor auxiliar escucha en otro puerto y **no archiva** (para no mezclar su WAL con el archivo de producción).

### 6.4 Seguimiento en el log

```text
LOG:  starting point-in-time recovery to 2026-12-16 11:42:00+00
LOG:  restored log file "000000010000000A0000003F" from archive
LOG:  redo starts at A/3F000028
LOG:  restored log file "000000010000000A00000040" from archive
...
LOG:  consistent recovery state reached at A/44000100
LOG:  database system is ready to accept read-only connections
...
LOG:  recovery stopping before commit of transaction 9188231, time 2026-12-16 11:42:03.512+00
LOG:  pausing at the end of recovery
HINT:  Execute pg_wal_replay_resume() to promote.
```

**Interpretación:** el backup se restauró, se alcanzó la consistencia (desde ese momento se puede consultar), y la recuperación se detuvo antes de la transacción 9188231, confirmada a las 11:42:03, la primera posterior al objetivo. Probablemente es la del `DELETE`, lo que conviene verificar.

### 6.5 Inspeccionar antes de decidir

```sql
-- Conectado al auxiliar (puerto 5433), en modo solo lectura
SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), pg_last_xact_replay_timestamp();
--  t | paused | 2026-12-16 11:41:58.207+00

SELECT count(*), max(creado_en) FROM ventas.pedidos;
--  1284331 | 2026-12-16 11:41:57+00
```

**Qué representa:** la recuperación está en pausa; el último commit reaplicado es de las 11:41:58 y la tabla contiene los pedidos. El punto es correcto.

### 6.6 Promover y extraer los datos

```sql
SELECT pg_promote();
```

```bash
# Extraer la tabla del auxiliar y cargarla en una tabla temporal de producción
pg_dump -h aux01 -p 5433 -U postgres -d erp -t ventas.pedidos --data-only -Fc -f pedidos_1142.dump
```

```sql
-- En producción: cargar en una tabla de trabajo y reintroducir de forma controlada
CREATE TABLE ventas.pedidos_recuperados (LIKE ventas.pedidos INCLUDING ALL);
-- (restaurar los datos del dump en pedidos_recuperados, p. ej. con pg_restore sobre una tabla renombrada,
--  o usando postgres_fdw contra el auxiliar)

INSERT INTO ventas.pedidos
SELECT r.* FROM ventas.pedidos_recuperados r
WHERE  NOT EXISTS (SELECT 1 FROM ventas.pedidos p WHERE p.id = r.id);
```

**Qué representa:** producción conserva los pedidos creados después de las 11:42 (legítimos) y recupera los borrados. La reintroducción concreta depende del caso (claves foráneas, triggers, datos derivados) y debe acordarse con los responsables de la aplicación.

### 6.7 Archivo de historia generado tras la promoción

```text
# 00000002.history
1	A/4F2B3C88	before 2026-12-16 11:42:00+00
```

**Qué representa:** la timeline 2 se separó de la timeline 1 en el LSN `A/4F2B3C88`, con el motivo de la parada. En el servidor auxiliar, con el archivado desactivado, el archivo queda solo en su `pg_wal`. En un PITR sobre producción con archivado activo, este archivo se archivaría junto a los segmentos de la timeline 2.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL PITR | Oracle Database |
|---|---|---|
| Nombre | Point-In-Time Recovery | **DBPITR** (Database Point-In-Time Recovery) con RMAN |
| Ámbito | Clúster completo | Base de datos completa; también **TSPITR** (tablespace) y `RECOVER TABLE` (tabla) |
| Requisitos | Backup base + WAL archivado | Backup RMAN + archived redo logs, modo ARCHIVELOG |
| Apertura tras la recuperación | Nueva **timeline** | `ALTER DATABASE OPEN RESETLOGS` → nueva **incarnation** |
| Inspección antes de abrir | `pause` + conexiones de solo lectura | `OPEN READ ONLY` antes de `RESETLOGS` |
| Alternativas sin restaurar | No nativas | **Flashback Database**, Flashback Table/Query/Drop (según configuración) |

La idea es común (backup + logs + punto de parada + nueva línea histórica), pero Oracle ofrece granularidades y mecanismos de "flashback" que PostgreSQL no tiene de forma nativa. Se estudiará en la semana 43.

---

## 8. Enfoque profesional DBA

- **Garantizar que PITR es posible:** backups base periódicos, archivado continuo y monitorizado, retención coherente.
- **Tener un procedimiento escrito (runbook)** y practicarlo: en un incidente no hay tiempo para descubrir el procedimiento.
- **Preferir la recuperación en un servidor auxiliar** para errores lógicos, salvo que todo el clúster deba volver atrás.
- **Preservar el estado actual** antes de tocar nada en producción.
- **Usar `pause`** para inspeccionar antes de promover.
- **Aislar el clúster recuperado:** archivado, suscripciones, trabajos programados, conexiones de la aplicación.
- **Determinar el objetivo con precisión** (día 3) y comunicar qué datos se recuperan y cuáles se pierden.
- **Tomar un nuevo backup base** tras un PITR que promueve un clúster de producción.
- **Medir el RTO** de PITR en pruebas periódicas, con volúmenes reales de WAL.

---

## 9. Consideraciones técnicas

- **Cualquier hueco en el WAL** hace inalcanzable todo lo posterior; desde PG 13 la recuperación falla explícitamente si no alcanza el objetivo.
- **El backup base debe terminar antes del objetivo.**
- **No se puede retroceder** una recuperación: si se avanza demasiado, hay que empezar de nuevo desde el backup base.
- **PITR es de clúster completo.**
- **Misma versión mayor y plataforma compatible.**
- **`hot_standby = on`** es necesario para inspeccionar en pausa; sin él, `pause` se comporta como `shutdown`.
- **Promover descarta** todo lo posterior en la nueva timeline.
- **La reaplicación es monoproceso**: estimar su duración con pruebas.
- **Tablas unlogged** quedan vacías tras la recuperación.
- **`restore_command` debe fallar** (código distinto de 0) cuando el archivo no existe; un comando que "inventa" éxito provoca errores graves.

---

## 10. Resumen conceptual

- **PITR** = restaurar un **backup base** + reaplicar el **WAL archivado** + **detenerse** en un objetivo.
- Se activa con **`recovery.signal`** y se configura con **`restore_command`**, **`recovery_target_*`** y **`recovery_target_action`** (PG 12+; sin `recovery.conf`).
- El clúster es consultable a partir del **punto de consistencia**; con **`pause`** se inspecciona antes de promover.
- Al promover se crea una **nueva timeline** y un archivo **`.history`**: la historia original sigue disponible para nuevos intentos.
- PITR afecta al **clúster completo**; para errores localizados se recupera en un **servidor auxiliar** y se reintroducen los datos.
- El RTO depende del tamaño del backup y, sobre todo, del **volumen de WAL a reaplicar**.
- Tras un PITR en producción: **nuevo backup base**.

---

## 11. Referencias y documentación

- [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Recovering Using a Continuous Archive Backup](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-PITR-RECOVERY)
- [Timelines](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-TIMELINES)
- [Write Ahead Log — Archive Recovery y Recovery Target (parámetros)](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-ARCHIVE-RECOVERY)
- [Recovery Control Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL)
- [Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)
- [PostgreSQL 12 Release Notes (integración de recovery.conf en postgresql.conf)](https://www.postgresql.org/docs/12/release-12.html)
- [Oracle Database 19c Backup and Recovery User's Guide — Performing Point-in-Time Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)
