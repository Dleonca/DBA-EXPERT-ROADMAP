# Semana 68 · Día 1 — Arquitectura avanzada y sistemas distribuidos: Replicación geográfica

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Diseño de la replicación geográfica (entre centros de datos y regiones) para PostgreSQL y Oracle: topologías, transporte por WAN, dimensionamiento del ancho de banda, protección de datos a distancia y supervisión
> **Tecnologías:** PostgreSQL 14–18 (streaming en cascada, slots, `recovery_min_apply_delay`, replicación lógica, Patroni standby cluster), Oracle Database 19c/23ai (Data Guard con *Far Sync*, compresión de redo, *cascading*, Active Data Guard, GoldenGate), servicios cloud (réplicas entre regiones, Aurora Global Database). Ver S50D5 para el procedimiento detallado de *standby cluster* con Patroni.

---

## 1. Introducción

### 1.1 Definición

La **replicación geográfica** mantiene copias de una base de datos en **ubicaciones físicamente distantes** (otro centro de datos, otra región cloud, otro país), separadas por una red de área extensa (WAN) con latencias de milisegundos a cientos de milisegundos. A diferencia de la replicación dentro de un centro o entre zonas cercanas, la distancia impone que la replicación sea habitualmente **asíncrona**, que el ancho de banda sea un recurso limitado y costoso, y que el diseño de la topología tenga en cuenta fallos de sitios completos.

### 1.2 Propósito

- **Recuperación ante desastres** regionales (S51): incendio, inundación, fallo eléctrico o de red regional, caída de una región cloud.
- **Lecturas locales** para usuarios lejanos (latencia).
- **Residencia de datos** y separación por jurisdicción.
- **Migraciones** entre centros o proveedores (S64).
- **Protección frente a errores** con réplicas retrasadas.

### 1.3 Importancia y contexto

La semana 50 (S50D5) introdujo la replicación geográfica con Patroni. Esta semana la trata como **problema de arquitectura**, en ambos motores, conectándola con los fundamentos de la semana 67 (consistencia, disponibilidad, CAP/PACELC): replicación geográfica (hoy), arquitecturas multirregión (día 2), latencia (día 3), quórum (día 4) y consenso (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Factores que condicionan la replicación a distancia

| Factor | Impacto |
|---|---|
| **Latencia (RTT)** | Replicación síncrona: cada commit espera la ida y vuelta → inviable a larga distancia para OLTP (día 3) |
| **Ancho de banda** | Debe soportar el **pico** de generación de WAL/redo, no la media; si no, el retraso crece |
| **Coste** | Transferencia entre regiones facturada (S62D5); enlaces dedicados |
| **Fiabilidad del enlace** | Cortes y degradaciones: la réplica debe recuperarse sin reconstruirse (retención de WAL/redo, archivado) |
| **Seguridad** | Datos que cruzan redes externas: cifrado (TLS/IPsec), cumplimiento |
| **Jurisdicción** | Datos personales fuera de la UE: requisitos legales |

### 2.2 Modos de replicación a distancia

| Modo | RPO | Impacto en el primario | Uso geográfico |
|---|---|---|---|
| **Síncrono a larga distancia** | 0 | Latencia de commit = RTT WAN | Excepcional (distancias cortas, < ~100 km, cargas tolerantes) |
| **Síncrono a un punto cercano + asíncrono al lejano** | 0 respecto al punto cercano | Latencia local | Far Sync (Oracle), réplica síncrona en la misma región + cascada |
| **Asíncrono** | Segundos (lag) | Mínimo | Lo habitual para DR regional |
| **Asíncrono con retraso deliberado** | Horas (protección lógica) | Mínimo | Protección frente a borrados/corrupción lógica |
| **Basado en backups/archivado** (log shipping) | Minutos–horas | Mínimo | Sitios con poco ancho de banda, DR económico |
| **Lógico** (filtrado) | Segundos | Decodificación | Subconjuntos de datos, distintas versiones, residencia de datos |

### 2.3 Topologías

```text
 1. Estrella:        Primario ──► Réplica local (síncrona)
                            └──► Réplica región B (asíncrona)
                            └──► Réplica región C (asíncrona)        ← el primario envía N veces por la WAN

 2. Cascada:         Primario ──► Réplica local ──► Réplica región B ──► Réplica local B
                                                       (una sola transferencia por la WAN; la región B se abastece localmente)

 3. Far Sync (Oracle): Primario ──SYNC──► Far Sync (cerca, sin datos) ──ASYNC──► Standby lejana
                                                       (RPO 0 sin pagar el RTT WAN en cada commit)

 4. Hub de backups:   Primario ──► repositorio de WAL/backups replicado entre regiones ──► restauración/réplica en B
```

| Topología | Ventajas | Inconvenientes |
|---|---|---|
| Estrella | Simple; cada réplica independiente | Varias transferencias WAN desde el primario |
| **Cascada** | Ahorra ancho de banda WAN y carga del primario | La réplica intermedia es un punto de fallo para las de abajo; retraso acumulado |
| **Far Sync** | RPO 0 frente a la pérdida del sitio principal sin latencia WAN | Licencia (Active Data Guard); una instancia más que operar |
| Archivado/backups | Muy robusto ante cortes de red | RPO mayor; recuperación más lenta |

---

## 3. Arquitectura

### 3.1 PostgreSQL

| Componente | Uso geográfico |
|---|---|
| **Streaming replication** asíncrona | Réplica en otra región |
| **Replicación en cascada** (`primary_conninfo` apuntando a otra réplica) | Una réplica de la región B recibe el WAL y abastece a las demás de B |
| **Slots de replicación** | Retienen el WAL si la réplica remota se desconecta (con `max_slot_wal_keep_size` para no llenar el primario) |
| **Archivado de WAL a un repositorio replicado** (pgBackRest/Barman a almacenamiento de objetos con replicación entre regiones) | La réplica remota puede recuperarse de cortes largos leyendo del archivo (`restore_command`) |
| **`recovery_min_apply_delay`** | Réplica retrasada (por ejemplo, 4 h) para protegerse de errores lógicos |
| **Patroni standby cluster** | Clúster completo en la región B (con su propio DCS) que replica del clúster A (S50D5) |
| **Replicación lógica** | Subconjuntos por región, otra versión mayor, residencia de datos |
| **`wal_compression`** | Reduce el volumen de WAL (páginas completas comprimidas): menos ancho de banda |

### 3.2 Oracle

| Componente | Uso geográfico |
|---|---|
| **Data Guard** (standby física) | DR regional; modo de transporte ASYNC a larga distancia |
| **Far Sync** | Instancia ligera (sin archivos de datos) cerca del primario que recibe el redo en SYNC y lo reenvía en ASYNC a la standby lejana (requiere Active Data Guard) |
| **Cascading standby** | Una standby reenvía el redo a otras |
| **Compresión de redo en el transporte** (`COMPRESSION=ENABLE`) | Menos ancho de banda (requiere Advanced Compression, salvo en ciertos casos de reconstrucción de huecos) |
| **Active Data Guard** | Standby remota abierta en lectura para usuarios locales |
| **`DelayMins`** (Broker) | Standby retrasada |
| **GoldenGate** | Replicación lógica, bidireccional, entre versiones/plataformas |
| **Global Data Services (GDS)** | Enrutamiento global de servicios por región y rol entre bases de datos replicadas |
| **Broker** con varias standbys y FSFO con *observers* en varios sitios | Gestión y failover coordinados |

### 3.3 Servicios cloud

| Servicio | Replicación geográfica |
|---|---|
| RDS (PostgreSQL/Oracle) | Réplicas de lectura entre regiones (asíncronas); replicación de backups automáticos (S61D3–D4) |
| Aurora | **Global Database** (replicación a nivel de almacenamiento, retraso típico < 1 s, switchover gestionado) |
| Azure Flexible Server | Geo-réplicas, backups georredundantes (S62D1) |
| OCI | Data Guard entre regiones (Base DB, Exadata), Autonomous Data Guard entre regiones (S62D2) |

### 3.4 Red para la replicación geográfica

| Aspecto | Práctica |
|---|---|
| Conectividad | Enlaces privados (Direct Connect/ExpressRoute/FastConnect, peering entre regiones, VPN de respaldo) (S62D5) |
| Cifrado | TLS en la replicación (`sslmode=verify-full`; TCPS/cifrado en Oracle Net) e IPsec/MACsec en los enlaces |
| Ajuste de TCP | Ventanas TCP y búferes adecuados al producto ancho de banda × retardo (BDP), día 3; en Oracle, `SDU` y `RECV_BUF_SIZE`/`SEND_BUF_SIZE` |
| Supervisión | Latencia, pérdida de paquetes, utilización del enlace |
| Aislamiento | El tráfico de replicación no debe competir sin control con backups masivos u otras transferencias (QoS, programación) |

---

## 4. Funcionamiento interno

### 4.1 Dimensionamiento del ancho de banda

```text
 Ancho de banda necesario ≈ (pico de generación de WAL/redo en MB/s) × 8 × factor de margen (1,3–2)
                             ÷ ratio de compresión (si se comprime)

 Ejemplo: pico de redo de 40 MB/s durante el cierre mensual, margen 1,5, compresión 2:1
   40 × 8 × 1,5 / 2 = 240 Mbit/s de capacidad sostenida reservada para la replicación
```

- Medir el **pico**, no la media: cargas masivas, reindexaciones, `VACUUM FULL`, cierres de periodo generan ráfagas.
- Si el enlace no da para el pico, el retraso crece durante la ráfaga y se recupera después (aceptable si el RPO lo tolera y el WAL/redo se retiene).
- Operaciones como reconstruir una réplica remota (copia completa) requieren mucho más: planificar la **sembrado inicial** (*seeding*) con backups locales en la región remota o transferencia física.

| Fuente de datos | PostgreSQL | Oracle |
|---|---|---|
| Generación de log | `pg_stat_wal` (`wal_bytes`), diferencia de `pg_current_wal_lsn()` en el tiempo | `V$SYSSTAT` ('redo size'), AWR (Diagnostics Pack), `V$ARCHIVED_LOG` (tamaño por hora) |

### 4.2 Recuperación tras cortes del enlace

| Duración del corte | PostgreSQL | Oracle |
|---|---|---|
| Corta | El slot retiene el WAL; la réplica se pone al día al reconectar | El primario reenvía el redo pendiente (*gap resolution* automática desde los archivados) |
| Larga | Slot invalidado si supera `max_slot_wal_keep_size` → la réplica obtiene el WAL del **archivo** (`restore_command`) si existe; si no, reconstruir | Si los archivados se borraron del primario antes de enviarse, recuperarlos de backups o reconstruir/rollforward incremental desde servicio (`RECOVER ... FROM SERVICE`) |

Diseño recomendado: **archivado de WAL/redo en un repositorio accesible desde la región remota** como red de seguridad del streaming.

### 4.3 Réplicas retrasadas

- Se mantiene una réplica que aplica los cambios con **N horas de retraso**: si alguien borra datos por error o una aplicación los corrompe, hay una ventana para detener la aplicación del log y recuperar los datos (o promover hasta justo antes del error).
- PostgreSQL: `recovery_min_apply_delay = '4h'` (la réplica recibe el WAL pero no lo aplica hasta pasado el retraso); Oracle: `DelayMins` en el Broker.
- Complementa (no sustituye) a PITR desde backups (S41): es más rápida para errores recientes.

### 4.4 Supervisión del RPO geográfico

| Métrica | Interpretación |
|---|---|
| Retraso de transporte (bytes/tiempo sin recibir) | Problemas de red o ancho de banda |
| Retraso de aplicación | La réplica no aplica al ritmo (E/S, conflictos, recursos) |
| WAL/redo retenido en el primario | Riesgo de llenado de disco si la réplica remota no consume |
| Último segmento archivado y replicado al repositorio remoto | RPO de la vía de archivado |
| Tiempo desde la última transacción aplicada | Con actividad baja puede ser engañoso (S44D5) |

Alertas basadas en el RPO acordado (S51D1, S60D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Decisiones de diseño

| Pregunta | Opciones |
|---|---|
| ¿Qué RPO frente a la pérdida de la región principal? | 0 (Far Sync, síncrona cercana con algo de distancia) / segundos (asíncrona) / minutos (archivado) |
| ¿Qué RTO regional? | Minutos (réplica caliente + automatización) / horas (restauración desde backups replicados) |
| ¿Lecturas en la región remota? | Réplicas legibles (hot standby, Active Data Guard) |
| ¿Protección frente a errores lógicos? | Réplica retrasada + PITR |
| ¿Cuántas regiones? | 2 (DR) / 3 (DR + testigo o lecturas globales) |
| ¿Datos completos o parciales? | Física (completa) / lógica (subconjuntos, residencia) |

### 5.2 Relación con la consistencia y la disponibilidad

- La réplica geográfica asíncrona ofrece **consistencia eventual** para lecturas (S67D2) y, en un failover regional, **pérdida de datos** igual al retraso.
- Promover automáticamente entre regiones sin testigo ni quórum arriesga el **split-brain** ante particiones de la WAN (S67D3): el failover regional suele ser una **decisión humana** guiada por runbook, o automático solo con un tercer sitio árbitro (día 4).

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Dimensionar el enlace con la media de WAL/redo | Retraso creciente en cada pico |
| Réplica remota sin archivado de respaldo | Reconstrucción completa tras un corte largo |
| Slots sin límite y réplica remota caída | Disco del primario lleno |
| Réplica remota sin capacidad (CPU/E/S) para asumir la producción | DR inservible |
| Replicación sin cifrar por enlaces "privados" | Exposición de datos |
| Sin pruebas de failover regional ni de failback | RTO desconocido; procedimientos rotos |
| Configuración y parches divergentes entre regiones | Sorpresas al promover |

### 5.4 Cumplimiento y datos personales

- Replicar datos personales a otra jurisdicción (fuera del Espacio Económico Europeo, por ejemplo) requiere base legal y garantías (RGPD, capítulo V).
- Soluciones: regiones dentro de la misma jurisdicción para DR, replicación lógica que excluya datos personales, seudonimización, acuerdos contractuales.

---

## 6. Ejemplos ilustrativos

### 6.1 Topología en cascada con réplica retrasada (PostgreSQL)

```text
 Región A (Madrid)                         Región B (Frankfurt)
 pg-a1 (primario) ──SYNC──► pg-a2          pg-b1 ◄──ASYNC (WAN, slot "pg_b1")── pg-a2
                                           pg-b1 ──► pg-b2 (cascada local)
                                           pg-b3 ◄── pg-b1 (cascada, recovery_min_apply_delay = 4h)
 Archivado: pgBackRest repo1 (A) + repo2 en almacenamiento de objetos de la región B
```

```ini
# pg-b1: postgresql.conf / señal de standby
primary_conninfo = 'host=pg-a2.erp.example.com port=5432 user=replicador sslmode=verify-full sslrootcert=/etc/pki/ca-bd.crt'
primary_slot_name = 'pg_b1'
restore_command = 'pgbackrest --stanza=erp --repo=2 archive-get %f "%p"'

# pg-b3: réplica retrasada
primary_conninfo = 'host=pg-b1.erp.example.com port=5432 user=replicador sslmode=verify-full sslrootcert=/etc/pki/ca-bd.crt'
recovery_min_apply_delay = '4h'
```

**Qué representa:** una sola transferencia por la WAN (de pg-a2, réplica local del primario, para no cargar al primario), redistribución local en la región B, una réplica retrasada para errores lógicos y el archivo replicado como respaldo del streaming tras cortes largos. Con Patroni, esta topología se expresa como *standby cluster* (S50D5).

### 6.2 Far Sync y standby lejana (Oracle Data Guard Broker)

```text
DGMGRL> ADD FAR_SYNC fs_madrid AS CONNECT IDENTIFIER IS fs_madrid;
DGMGRL> EDIT DATABASE erp_mad SET PROPERTY RedoRoutes = '(LOCAL : fs_madrid SYNC)';
DGMGRL> EDIT FAR_SYNC fs_madrid SET PROPERTY RedoRoutes = '(erp_mad : erp_fra ASYNC)';
DGMGRL> EDIT DATABASE erp_fra SET PROPERTY RedoCompression = 'ENABLE';
DGMGRL> EDIT CONFIGURATION SET PROTECTION MODE AS MaxAvailability;
DGMGRL> ENABLE FAR_SYNC fs_madrid;
DGMGRL> SHOW CONFIGURATION VERBOSE;
```

**Qué representa:** el primario de Madrid envía el redo en SYNC a una instancia Far Sync cercana (latencia baja, RPO 0 ante la pérdida del primario) y esta lo reenvía en ASYNC y comprimido a la standby de Frankfurt; ante un desastre en el centro principal, el redo que tenía la Far Sync se envía a la standby lejana antes de promoverla (*zero data loss* si la Far Sync sobrevive). Requiere Active Data Guard (y Advanced Compression para la compresión del transporte); la sintaxis de `RedoRoutes` depende de la versión.

### 6.3 Medición del pico de WAL para dimensionar el enlace (PostgreSQL)

```sql
-- Muestreo cada minuto (por ejemplo, con un exporter o un trabajo programado) y cálculo del pico
CREATE TABLE IF NOT EXISTS dba.wal_muestras (momento timestamptz PRIMARY KEY, lsn pg_lsn);
INSERT INTO dba.wal_muestras VALUES (now(), pg_current_wal_lsn());

WITH tasas AS (
  SELECT momento,
         pg_wal_lsn_diff(lsn, lag(lsn) OVER w)
           / extract(epoch FROM momento - lag(momento) OVER w) AS bytes_s
  FROM   dba.wal_muestras
  WINDOW w AS (ORDER BY momento))
SELECT date_trunc('hour', momento) AS hora,
       round(max(bytes_s) / 1024 / 1024, 1) AS pico_mb_s,
       round(avg(bytes_s) / 1024 / 1024, 1) AS media_mb_s
FROM   tasas
WHERE  bytes_s IS NOT NULL
GROUP  BY 1
ORDER  BY pico_mb_s DESC
LIMIT  10;
```

**Qué representa:** la generación de WAL medida con resolución de minutos para conocer los picos (horas de cierre, cargas masivas) que el enlace geográfico debe soportar, comparados con la media. La tasa se calcula con funciones de ventana en una CTE y se agrega fuera (no se pueden anidar funciones de ventana dentro de agregados). Con Prometheus, `rate()` sobre el contador de bytes de WAL resuelve lo mismo (S60D1).

### 6.4 Comprobación del retraso geográfico (Oracle)

```sql
-- En la standby remota
SELECT name, value, unit, time_computed FROM v$dataguard_stats
WHERE  name IN ('transport lag', 'apply lag', 'apply finish time');

-- En el primario: destino remoto y errores de transporte
SELECT s.dest_id, s.destination, s.status, s.error, s.gap_status
FROM   v$archive_dest_status s
JOIN   v$archive_dest d ON d.dest_id = s.dest_id      -- TARGET solo está en V$ARCHIVE_DEST
WHERE  d.target = 'STANDBY';
```

**Qué representa:** separar el retraso de **transporte** (red, ancho de banda) del de **aplicación** (capacidad de la standby) para diagnosticar dónde actuar, y detectar huecos de redo pendientes.

---

## 7. Replicación geográfica en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Física asíncrona | Streaming | Data Guard ASYNC |
| RPO 0 sin latencia WAN | Réplica síncrona local + cascada (RPO 0 solo respecto al sitio local) | **Far Sync** (Active Data Guard) |
| Cascada | Sí | Cascading standby |
| Compresión del transporte | `wal_compression` (páginas completas); compresión TLS no recomendada | Compresión de redo (Advanced Compression) |
| Respaldo ante cortes | Archivado + `restore_command` | Resolución de huecos desde archivados; `RECOVER FROM SERVICE` |
| Réplica retrasada | `recovery_min_apply_delay` | `DelayMins` |
| Lógica/filtrada | Publicaciones con filtros de filas/columnas | GoldenGate |
| Enrutamiento global | DNS/balanceadores, Patroni standby cluster | Global Data Services |

---

## 8. Enfoque profesional DBA

- **Diseñar la topología** (estrella, cascada, Far Sync, archivado) según RPO, RTO, ancho de banda y coste.
- **Dimensionar el enlace por el pico** de WAL/redo, con compresión y margen; planificar el sembrado inicial.
- **Proteger el primario** de réplicas remotas caídas (límites de slots, retención de archivados).
- **Añadir el archivo replicado** como respaldo del streaming y una **réplica retrasada** frente a errores lógicos.
- **Cifrar** la replicación y respetar la **jurisdicción** de los datos.
- **Supervisar** transporte, aplicación, retención y archivado con alertas por RPO.
- **Probar** failover y failback regionales y mantener las regiones con la misma configuración y capacidad.

---

## 9. Consideraciones técnicas

- **La replicación síncrona a larga distancia** penaliza cada commit con el RTT.
- **La cascada** concentra el riesgo en la réplica intermedia.
- **Far Sync, compresión de redo y Active Data Guard** requieren licencias.
- **Los slots sin límite** pueden llenar el disco del primario.
- **El ancho de banda** debe cubrir los picos, no la media.
- **Los failovers automáticos entre regiones** sin árbitro arriesgan el split-brain.
- **Las transferencias entre regiones** tienen coste y requisitos legales.

---

## 10. Resumen conceptual

- La **replicación geográfica** copia datos entre ubicaciones lejanas por WAN: casi siempre **asíncrona**, limitada por **latencia** y **ancho de banda**.
- **Topologías**: **estrella**, **cascada**, **Far Sync** (Oracle), **archivado/backups** replicados.
- **PostgreSQL**: streaming (en cascada), slots con límite, archivado con `restore_command`, `recovery_min_apply_delay`, standby cluster de Patroni, replicación lógica.
- **Oracle**: Data Guard ASYNC, **Far Sync**, cascading, compresión de redo, Active Data Guard, `DelayMins`, GoldenGate, Global Data Services.
- **Dimensionamiento** por el pico de log, **recuperación** tras cortes, **réplicas retrasadas**, **supervisión** de transporte y aplicación, **cifrado** y **jurisdicción**.

---

## 11. Referencias y documentación

- [PostgreSQL — Log-Shipping Standby Servers (cascading replication)](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL — Replication settings (recovery_min_apply_delay, max_slot_wal_keep_size)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [Patroni — Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html)
- [Oracle Data Guard Concepts and Administration 19c (Far Sync, cascading, redo transport)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Broker 19c (RedoRoutes, DelayMins)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Global Data Services Concepts and Administration Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/gsmug/)
- [Oracle MAA — Data Guard best practices](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
