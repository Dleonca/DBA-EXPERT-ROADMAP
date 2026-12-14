# Semana 47 · Día 5 — Replicación y alta disponibilidad: Switchover

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Switchover en Oracle Data Guard (y su contraste con el failover)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **switchover** es una **transición de rol planificada** entre la base de datos primaria y una standby: la primaria pasa a ser standby y la standby pasa a ser primaria, **sin pérdida de datos** y manteniendo ambas en la configuración Data Guard, de modo que la operación es **reversible** (un segundo switchover devuelve los roles originales).

Se contrapone al **failover**, una transición **no planificada** en la que la standby asume el rol de primaria porque la primaria no está disponible; puede implicar pérdida de datos y deja a la antigua primaria fuera de la configuración hasta que se **reincorpore** (*reinstate*).

### 1.2 Propósito

- **Mantenimiento planificado** con mínima parada: parches del sistema operativo o de Oracle (*Standby-First Patch Apply*), cambios de hardware, migraciones de almacenamiento o de centro de datos.
- **Pruebas de recuperación ante desastres** (validar que la standby puede sostener la producción).
- **Rebalanceo** de la carga entre sitios.
- **Actualizaciones de versión** en rolling (con standby lógica transitoria).

### 1.3 Importancia y contexto

El switchover es la transición de rol **más segura** de Data Guard y la que más se practica. Es la forma de **demostrar** que la standby sirve: una standby que nunca ha sido primaria es una suposición, no una garantía. Esta lección cubre el procedimiento con SQL (12c+), sus comprobaciones, la gestión de clientes y servicios, y el contraste con el failover; el Broker (semana 48) simplifica todo a un comando, pero el DBA debe entender lo que ocurre por debajo.

---

## 2. Fundamentos y conceptos

### 2.1 Switchover frente a failover

| Aspecto | Switchover | Failover |
|---|---|---|
| Motivo | Planificado | Fallo de la primaria |
| Estado de la primaria | Operativa | Caída o inaccesible |
| Pérdida de datos | **Ninguna** | Depende del modo de protección y del redo recibido |
| Antigua primaria tras la operación | Standby en la configuración | Fuera de la configuración; requiere **reinstate** (con Flashback Database) o reconstrucción |
| Nueva incarnation | No (la historia continúa) | Sí (`RESETLOGS` en la nueva primaria) |
| Comandos (12c+, SQL) | `ALTER DATABASE SWITCHOVER TO ...` | `ALTER DATABASE FAILOVER TO ...` |
| Con Broker | `SWITCHOVER TO ...` | `FAILOVER TO ...` / Fast-Start Failover |

### 2.2 Qué garantiza el switchover

1. La primaria deja de generar redo (las sesiones se desconectan).
2. Todo el redo final (incluido un marcador de fin de redo, *end-of-redo*) se envía a la standby objetivo.
3. La standby aplica **todo** ese redo antes de convertirse en primaria.
4. Ambas bases de datos quedan con la misma historia y con roles intercambiados.

Por eso no hay pérdida de datos ni nueva incarnation.

### 2.3 Requisitos previos

| Requisito | Comprobación |
|---|---|
| La standby objetivo recibe y aplica redo, sin huecos ni retraso significativo | `V$DATAGUARD_STATS`, `V$ARCHIVE_GAP`, `V$ARCHIVE_DEST_STATUS` |
| Standby redo logs en **ambas** bases de datos | `V$STANDBY_LOG` |
| La antigua primaria tendrá destinos de transporte correctos como standby (y viceversa) | `VALID_FOR`, `LOG_ARCHIVE_CONFIG`, `FAL_SERVER` en ambas |
| Tempfiles en la standby | `V$TEMPFILE` (si no existen, la nueva primaria no tendrá espacio temporal) |
| Sin datafiles offline o en estado incoherente | `V$DATAFILE`, `V$RECOVER_FILE` |
| Parámetros equivalentes (memoria, procesos) en la standby | Revisión del spfile |
| Comprobación integrada | **`ALTER DATABASE SWITCHOVER TO <standby> VERIFY;`** (12c+) |

### 2.4 Gestión de los clientes

Tras el switchover, las aplicaciones deben conectarse a la nueva primaria. Mecanismos:

| Mecanismo | Funcionamiento |
|---|---|
| **Servicios basados en rol** | Servicios definidos con `srvctl add service ... -role PRIMARY` (Oracle Restart/Clusterware) o creados por un trigger de arranque según `DATABASE_ROLE`: el servicio solo se inicia donde la base de datos es primaria |
| **Descriptor de conexión con varias direcciones** | `ADDRESS_LIST` con los listeners de ambos sitios, `FAILOVER=ON`, `CONNECT_TIMEOUT`, `RETRY_COUNT`: el cliente prueba las direcciones hasta encontrar el servicio activo |
| **FAN** (*Fast Application Notification*) | Notifica a los pools de conexiones (UCP, OCI, JDBC) el cambio, para que cierren conexiones obsoletas de inmediato |
| **TAF / Application Continuity** | Reconexión automática y, con Application Continuity, repetición transparente de las transacciones en curso |

---

## 3. Arquitectura: el procedimiento de switchover

### 3.1 Visión general (12c+, SQL*Plus)

```text
  Primaria (ORCL_MAD)                              Standby (ORCL_BCN)
  ───────────────────                              ──────────────────
  1. SWITCHOVER TO ORCL_BCN VERIFY      →  comprobaciones (sin cambios)
  2. SWITCHOVER TO ORCL_BCN
     · desconecta sesiones
     · genera end-of-redo y lo envía     ───────►  aplica todo el redo
     · se convierte en PHYSICAL STANDBY            se convierte en PRIMARY (montada)
       (queda montada o detenida)
                                                   3. ALTER DATABASE OPEN
  4. STARTUP MOUNT (si estaba detenida)
     (OPEN READ ONLY con ADG)
     RECOVER MANAGED STANDBY DATABASE   ◄───────   envía redo a la nueva standby
       DISCONNECT
  5. Clientes → servicios de la nueva primaria
```

Antes de 12c, el procedimiento usaba `ALTER DATABASE COMMIT TO SWITCHOVER TO PHYSICAL STANDBY [WITH SESSION SHUTDOWN]` en la primaria y `COMMIT TO SWITCHOVER TO PRIMARY` en la standby. La sintaxis de 12c+ realiza ambos pasos desde la primaria y es la recomendada.

### 3.2 Consideraciones en RAC

- Versiones antiguas exigían detener todas las instancias de la primaria salvo una antes del switchover; en versiones recientes (12.2+, y con el Broker) el proceso gestiona las instancias de forma más automática. Consultar el procedimiento de la versión.
- Los servicios gestionados por Clusterware con roles se inician y detienen automáticamente según el nuevo rol.

### 3.3 Switchover a una standby con Active Data Guard

Si la standby estaba abierta en READ ONLY WITH APPLY, el switchover la convierte en primaria; las sesiones de solo lectura que tuviera se desconectan. La antigua primaria puede abrirse en solo lectura con aplicación (si hay licencia ADG) para seguir atendiendo consultas.

---

## 4. Funcionamiento interno

### 4.1 Qué ocurre en la primaria durante `SWITCHOVER TO`

1. Comprueba que la standby objetivo está preparada (como `VERIFY`).
2. Impide nuevas transacciones y **termina** las sesiones de usuario.
3. Archiva el log actual y genera el **end-of-redo**: un marcador que indica a la standby que no habrá más redo de esta primaria.
4. Espera a que la standby reciba el end-of-redo.
5. Convierte su control file en un **control file de standby**: la base de datos pasa a `PHYSICAL STANDBY`.
6. Queda montada (o se detiene, según versión y opciones).

### 4.2 Qué ocurre en la standby

1. Recibe el end-of-redo.
2. MRP aplica **todo** el redo pendiente.
3. Al llegar al end-of-redo, la standby está **exactamente** en el estado final de la primaria.
4. Convierte su control file en control file de primaria: `DATABASE_ROLE = PRIMARY`.
5. Queda montada; el DBA (o el Broker) la abre en lectura/escritura.
6. Al abrirse, sus destinos de transporte con `VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE)` se activan y empieza a enviar redo a la nueva standby.

### 4.3 Errores habituales y su tratamiento

| Situación | Causa probable | Acción |
|---|---|---|
| `VERIFY` informa de retraso o huecos | La standby no está al día | Esperar o resolver los huecos |
| `VERIFY` avisa de falta de standby redo logs en la primaria | No se crearon | Crearlos antes |
| La standby no tiene tempfiles | No se crearon | Añadirlos (o se crearán al abrir, según versión) |
| Sesiones que no se cierran | Procesos de usuario activos | Terminar sesiones o usar los mecanismos de la sentencia |
| El switchover falla a mitad | Problemas de red, procesos | Consultar el alert log de ambas; normalmente se puede **reintentar** o revertir: si la primaria ya es standby y la standby no llegó a primaria, se puede completar o devolver los roles con los procedimientos documentados (o con el Broker) |

El alert log de **ambas** bases de datos es la fuente principal de diagnóstico.

### 4.4 Failover (contraste)

Cuando la primaria **no está disponible**:

1. En la standby elegida: detener la aplicación y **aplicar todo el redo recibido** (con `FINISH` en versiones anteriores, implícito en `FAILOVER TO` en 12c+).
2. `ALTER DATABASE FAILOVER TO ORCL_BCN;` (12c+): termina la recuperación y convierte la standby en primaria (con `RESETLOGS` implícito: **nueva incarnation**).
3. `ALTER DATABASE OPEN;`
4. Si la configuración no era síncrona, el redo que la standby no recibió **se pierde**.
5. La antigua primaria, cuando vuelve, **no puede** seguir como estaba: con Flashback Database se hace **reinstate** (flashback al SCN anterior a la transición y conversión en standby); sin Flashback, hay que **reconstruirla**.

El **Broker** automatiza el failover, el reinstate y, con **Fast-Start Failover**, la decisión misma de hacer failover (semana 48).

---

## 5. Conceptos técnicos importantes

### 5.1 Standby-First Patch Apply

Procedimiento para aplicar ciertos parches (certificados como *Standby-First*) con interrupción mínima:

1. Aplicar el parche en el **Oracle Home de la standby** (con la standby detenida o con un Oracle Home nuevo).
2. Reanudar la aplicación del redo; la standby funciona con el binario parcheado frente a una primaria sin parchear (combinación soportada para estos parches).
3. **Switchover**: la standby parcheada pasa a ser primaria.
4. Parchear la antigua primaria (ahora standby).
5. (Opcional) segundo switchover para volver a los roles originales.
6. Ejecutar los pasos SQL del parche (por ejemplo, `datapatch`) en la primaria final.

La interrupción para las aplicaciones se reduce a la duración de los switchovers.

### 5.2 Duración del switchover

| Fase | Duración típica |
|---|---|
| Cierre de sesiones en la primaria | Segundos (depende de las transacciones en curso) |
| Envío y aplicación del redo final | Segundos si la standby está al día |
| Conversión de roles | Segundos |
| Apertura de la nueva primaria | Segundos a un minuto (bases de datos grandes, RAC) |
| Reconexión de los clientes | Según FAN/servicios/descriptor de conexión |

Con una standby al día, el switchover completo suele llevar **uno o pocos minutos**; con el Broker, el proceso está más automatizado y validado.

### 5.3 Pruebas regulares

Recomendación MAA: realizar switchovers **periódicamente** (por ejemplo, trimestral o semestralmente), operando la producción desde el sitio secundario durante un tiempo. Valida:

- Que la standby tiene capacidad suficiente.
- Que la red, los servicios, los clientes y los procesos periféricos (backups, trabajos programados, monitorización, integraciones) funcionan desde el otro sitio.
- Que los procedimientos y las personas están preparados.

### 5.4 Elementos externos a revisar tras el switchover

| Elemento | Qué revisar |
|---|---|
| Trabajos programados (`DBMS_SCHEDULER`, cron) | Que se ejecuten solo en la primaria (comprobar el rol en el propio trabajo o usar servicios) |
| Backups RMAN | Estrategia en la nueva primaria/standby; catálogo con `DB_UNIQUE_NAME` |
| Monitorización y alertas | Umbrales y roles actualizados |
| Enlaces de base de datos y procesos que apuntan a la primaria | Que usen servicios, no nombres de host fijos |
| Wallets/keystores (TDE) | Disponibles y abiertos en la nueva primaria |
| Herramientas de integración (GoldenGate, ETL) | Reconfiguradas para leer de la nueva primaria |

---

## 6. Ejemplos ilustrativos

### 6.1 Verificación previa

```sql
-- En la primaria ORCL_MAD
ALTER DATABASE SWITCHOVER TO ORCL_BCN VERIFY;
```

```text
-- Resultado correcto
Database altered.

-- Resultado con problemas (ejemplo)
ORA-16475: succeeded with warnings, check alert log for more details
-- Alert log:
SWITCHOVER VERIFY WARNING: switchover target has no standby database defined in LOG_ARCHIVE_DEST_n parameter.
SWITCHOVER VERIFY WARNING: primary database has no standby redo logs ...
```

**Interpretación:** `VERIFY` no cambia nada; avisa de lo que impediría o complicaría el switchover. Los avisos deben corregirse antes de continuar.

### 6.2 Estado antes del switchover

```sql
-- En ambas
SELECT db_unique_name, database_role, open_mode, switchover_status FROM v$database;
```

```text
ORCL_MAD  PRIMARY           READ WRITE            TO STANDBY
ORCL_BCN  PHYSICAL STANDBY  READ ONLY WITH APPLY  NOT ALLOWED
```

```sql
-- En la standby
SELECT name, value FROM v$dataguard_stats WHERE name IN ('transport lag','apply lag');
--  transport lag  +00 00:00:00
--  apply lag      +00 00:00:00
```

**Interpretación:** la primaria puede pasar a standby y la standby está al día. (`NOT ALLOWED` en la standby es normal con el procedimiento de 12c+, que se inicia desde la primaria.)

### 6.3 Ejecución del switchover

```sql
-- 1. En la primaria ORCL_MAD
ALTER DATABASE SWITCHOVER TO ORCL_BCN;
--  Database altered.   (ORCL_MAD queda como physical standby)

-- 2. En la nueva primaria ORCL_BCN
ALTER DATABASE OPEN;

-- 3. En la nueva standby ORCL_MAD (si quedó detenida: STARTUP MOUNT)
STARTUP MOUNT;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

```sql
-- 4. Comprobación
SELECT db_unique_name, database_role, open_mode FROM v$database;
--  ORCL_BCN  PRIMARY           READ WRITE
--  ORCL_MAD  PHYSICAL STANDBY  MOUNTED
```

**Qué representa:** el procedimiento completo de 12c+. Los roles se intercambian sin pérdida de datos; los destinos con `VALID_FOR` adecuado hacen que `ORCL_BCN` envíe ahora redo a `ORCL_MAD` sin cambiar parámetros.

### 6.4 Servicio basado en rol (instancia única con Oracle Restart)

```bash
srvctl add service -db ORCL_MAD -service erp_rw -role PRIMARY -failovertype TRANSACTION -commit_outcome TRUE
srvctl add service -db ORCL_BCN -service erp_rw -role PRIMARY -failovertype TRANSACTION -commit_outcome TRUE
srvctl add service -db ORCL_MAD -service erp_ro -role PHYSICAL_STANDBY
srvctl add service -db ORCL_BCN -service erp_ro -role PHYSICAL_STANDBY
```

**Qué representa:** el servicio `erp_rw` solo se inicia en la base de datos que tenga el rol de primaria; `erp_ro`, en la standby (para consultas con ADG). Tras el switchover, Clusterware/Oracle Restart (y el Broker) inician y detienen los servicios según el nuevo rol; las opciones de `failovertype` y `commit_outcome` habilitan Application Continuity.

### 6.5 Descriptor de conexión de la aplicación

```text
ERP_RW =
  (DESCRIPTION =
    (CONNECT_TIMEOUT = 5)(RETRY_COUNT = 3)(RETRY_DELAY = 2)(TRANSPORT_CONNECT_TIMEOUT = 3)
    (ADDRESS_LIST =
      (LOAD_BALANCE = OFF)(FAILOVER = ON)
      (ADDRESS = (PROTOCOL = TCP)(HOST = db-mad.example.local)(PORT = 1521))
      (ADDRESS = (PROTOCOL = TCP)(HOST = db-bcn.example.local)(PORT = 1521)))
    (CONNECT_DATA = (SERVICE_NAME = erp_rw)))
```

**Qué representa:** el cliente intenta conectarse al servicio `erp_rw` en Madrid y, si no está disponible (porque el servicio está ahora en Barcelona), en Barcelona. Con reintentos y tiempos cortos, la reconexión tras el switchover es rápida y transparente para la configuración de la aplicación.

### 6.6 Trabajo programado que solo se ejecuta en la primaria

```sql
BEGIN
  IF SYS_CONTEXT('USERENV', 'DATABASE_ROLE') = 'PRIMARY' THEN
    ventas.pkg_cierre.ejecutar_cierre_diario;
  END IF;
END;
/
```

**Qué representa:** una salvaguarda en trabajos que podrían existir en ambas bases de datos (por ejemplo, en procesos externos al scheduler de Oracle): solo actúan donde la base de datos es primaria. Los trabajos de `DBMS_SCHEDULER` se replican con la base de datos, pero solo se ejecutan en la que está abierta en lectura/escritura.

### 6.7 Failover (contraste) y reinstate

```sql
-- Primaria ORCL_MAD perdida. En la standby ORCL_BCN:
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
ALTER DATABASE FAILOVER TO ORCL_BCN;
ALTER DATABASE OPEN;
```

```sql
-- Cuando ORCL_MAD vuelve (con Flashback Database activado), en la nueva primaria:
SELECT TO_CHAR(standby_became_primary_scn) FROM v$database;
--  91883021

-- En ORCL_MAD:
STARTUP MOUNT;
FLASHBACK DATABASE TO SCN 91883021;
ALTER DATABASE CONVERT TO PHYSICAL STANDBY;
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

**Qué representa:** el failover crea una nueva incarnation en `ORCL_BCN`; la antigua primaria se reincorpora como standby retrocediendo (Flashback) al SCN en que la standby se convirtió en primaria. Las transacciones de `ORCL_MAD` posteriores a ese SCN (no replicadas) se descartan. El Broker realiza este **reinstate** automáticamente.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle Data Guard | PostgreSQL |
|---|---|---|
| Switchover manual | `ALTER DATABASE SWITCHOVER TO ...` (un comando en la primaria, 12c+) | Detener el primario limpiamente, verificar replay, `pg_promote()`, reconfigurar el antiguo primario (S44D2) |
| Switchover gestionado | Broker `SWITCHOVER TO` | `patronictl switchover` |
| Verificación previa | `SWITCHOVER TO ... VERIFY` | Comprobaciones manuales o de la herramienta |
| Marcador de fin de redo | End-of-redo | Checkpoint de apagado enviado a los standbys |
| Nueva línea histórica | Solo en failover (incarnation) | Siempre al promover (nueva timeline, también en switchover) |
| Reincorporación tras failover | Reinstate con Flashback Database | `pg_rewind` |
| Redirección de clientes | Servicios por rol, FAN, Application Continuity | HAProxy, multi-host, VIP |

---

## 8. Enfoque profesional DBA

- **Verificar siempre** con `SWITCHOVER TO ... VERIFY` y con las vistas de retraso y huecos antes de ejecutar.
- **Preparar ambos lados** para ambos roles: standby redo logs, `VALID_FOR`, `FAL_SERVER`, tempfiles, parámetros, wallets.
- **Usar servicios basados en rol** y descriptores con varias direcciones; habilitar FAN y, si es posible, Application Continuity.
- **Revisar los elementos externos** (trabajos, backups, monitorización, integraciones) en cada switchover.
- **Practicar switchovers periódicamente** y operar desde el sitio secundario.
- **Usar Standby-First Patch Apply** para reducir las paradas por parches.
- **Activar Flashback Database** en todos los miembros para reinstates rápidos tras un failover.
- **Documentar** el procedimiento y sus tiempos reales; migrar a la gestión con el Broker (semana 48).

---

## 9. Consideraciones técnicas

- **El switchover requiere que la primaria esté operativa**; si no lo está, la operación es un failover.
- **Sin standby redo logs en la primaria**, la nueva standby no podrá recibir en tiempo real.
- **Sin tempfiles en la standby**, la nueva primaria tendrá problemas con operaciones que usan espacio temporal.
- **Los clientes** deben poder encontrar la nueva primaria (servicios por rol, descriptores, FAN).
- **La sintaxis** cambió en 12c; los procedimientos antiguos (`COMMIT TO SWITCHOVER`) siguen documentados para versiones anteriores.
- **RAC** añade pasos o consideraciones según la versión.
- **Un failover** crea una nueva incarnation y requiere reinstate (Flashback) o reconstrucción de la antigua primaria.

---

## 10. Resumen conceptual

- El **switchover** es una transición de rol **planificada**, **sin pérdida de datos** y **reversible**; el **failover** es **no planificado**, puede perder datos y crea una nueva incarnation.
- En 12c+: **`ALTER DATABASE SWITCHOVER TO <standby> VERIFY`**, después **`SWITCHOVER TO <standby>`** en la primaria, **`OPEN`** en la nueva primaria y reanudación de la aplicación en la nueva standby.
- La primaria envía un **end-of-redo**; la standby aplica todo antes de convertirse en primaria.
- Requisitos: standby al día, **standby redo logs** en ambos lados, **`VALID_FOR`** correcto, tempfiles, parámetros equivalentes.
- Los clientes siguen a la primaria mediante **servicios basados en rol**, **descriptores con varias direcciones**, **FAN** y **Application Continuity**.
- Usos: mantenimiento (**Standby-First Patch Apply**), pruebas de DR, migraciones.
- Tras un **failover**, la antigua primaria se reincorpora con **reinstate** (Flashback Database).

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Role Transitions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Broker 19c — Switchover and Failover Operations](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices — Role Transition Best Practices](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle Real Application Clusters Administration — srvctl add service (-role)](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Database Net Services Administrator's Guide — Connect-time failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Application Continuity — Documentación y guías MAA](https://www.oracle.com/database/technologies/high-availability/app-continuity.html)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
