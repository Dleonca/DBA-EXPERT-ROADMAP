# Semana 48 · Día 1 — Alta disponibilidad empresarial: Oracle Data Guard avanzado

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Oracle Data Guard avanzado: topologías, Active Data Guard, actualizaciones y mantenimiento con mínima parada
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Más allá de la configuración básica de una primaria y una standby física (semana 47), Data Guard ofrece un conjunto de **capacidades avanzadas** para arquitecturas empresariales:

- **Topologías complejas:** varias standbys, cascada, instancias Far Sync, standbys en RAC.
- **Active Data Guard:** uso productivo de la standby (consultas, DML redirigido, reparación automática de bloques, backups incrementales rápidos).
- **Mantenimiento y actualizaciones con mínima parada:** *Standby-First Patch Apply*, actualizaciones en rolling con `DBMS_ROLLING`.
- **Protección avanzada de datos:** detección de escrituras perdidas, validación del redo, integración con Flashback.
- **Integración** con multitenant, RAC, RMAN y Recovery Appliance dentro de la **Maximum Availability Architecture (MAA)**.

### 1.2 Propósito

Diseñar y operar arquitecturas de alta disponibilidad y recuperación ante desastres que cumplan **RPO cercano o igual a cero**, **RTO de segundos a minutos**, **mantenimiento sin parada** perceptible y **aprovechamiento** de la inversión en standbys.

### 1.3 Importancia y contexto

El mes 12 trata la alta disponibilidad **empresarial**. Esta semana completa Data Guard: hoy las capacidades avanzadas; después el Broker (gestión), Fast-Start Failover (failover automático), los modos de protección y el retraso. Las semanas siguientes tratan RAC (49), la alta disponibilidad de PostgreSQL a escala (50) y la planificación de la recuperación ante desastres (51–52).

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de arquitectura MAA

Oracle describe arquitecturas de referencia MAA por niveles (las denominaciones exactas pueden variar entre documentos):

| Nivel | Componentes | Protege frente a |
|---|---|---|
| **Bronze** | Instancia única + RMAN + Flashback | Errores, corrupción (con restauración) |
| **Silver** | + **RAC** (o Data Guard local) | Fallo de servidor/instancia |
| **Gold** | + **Data Guard / Active Data Guard** en otro sitio | Desastre del sitio, corrupción, mantenimiento planificado |
| **Platinum** | + **GoldenGate**, Application Continuity, Edition-Based Redefinition | Cero tiempo de parada incluso en actualizaciones y migraciones |

Cada nivel añade coste y complejidad; la elección se basa en el RPO/RTO del negocio.

### 2.2 Topologías avanzadas

| Topología | Uso |
|---|---|
| **Varias standbys** (hasta 30 destinos directos) | Una local (HA, síncrona) y otra remota (DR, asíncrona); standbys dedicadas a informes o backups |
| **Cascada** | Reducir carga y tráfico de la primaria hacia sitios remotos o hacia muchas réplicas de lectura |
| **Far Sync** | Pérdida cero a larga distancia sin penalizar el commit con la latencia completa |
| **Standby en RAC** | Capacidad y disponibilidad equivalentes a una primaria en RAC; Multi-Instance Redo Apply |
| **Recovery Appliance como destino** | Backups continuos con pérdida de datos casi nula alimentados por el redo |
| **Standby con retraso** | Protección frente a errores lógicos (alternativa/complemento a Flashback) |

### 2.3 Capacidades de Active Data Guard (opción con licencia)

| Capacidad | Descripción |
|---|---|
| **Real-Time Query** | Standby abierta en solo lectura **mientras aplica** redo |
| **DML Redirection** (19c+) | DML ocasional ejecutado en la standby se **redirige** a la primaria de forma transparente (`ADG_REDIRECT_DML`); pensado para aplicaciones de lectura mayoritaria que escriben poco |
| **Tablas temporales globales y secuencias en la standby** | Permiten a más aplicaciones de informes funcionar en la standby |
| **Automatic Block Media Repair** | Reparación automática de bloques corruptos entre primaria y standby (S43D5) |
| **Block Change Tracking en la standby** | Backups incrementales rápidos desde la standby |
| **Far Sync** | Instancias Far Sync |
| **Rolling upgrades con `DBMS_ROLLING`** | Actualización de versión con mínima parada |
| **Servicios y enrutamiento global** (Global Data Services) | Balanceo de carga basado en servicios entre réplicas |
| **Real-Time Cascade** | Reenvío en cascada en tiempo real desde los standby redo logs |

### 2.4 Protección avanzada de datos

| Mecanismo | Función |
|---|---|
| **Validación del redo en la standby** | El redo se valida al recibirlo y al aplicarlo; una corrupción en la primaria no se propaga como corrupción física |
| **Detección de escrituras perdidas** (`DB_LOST_WRITE_PROTECT`) | La standby detecta escrituras que el almacenamiento de la primaria confirmó pero no persistió (`ORA-00752`) |
| **Flashback Database** en todos los miembros | Reinstate tras failover; seguir a la primaria tras un flashback; deshacer errores en la standby |
| **Comprobación de bloques** (`DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`) | Detección temprana de corrupción |

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura de referencia (ejemplo Gold)

```text
              CPD-A (Madrid)                               CPD-B (Lisboa)
┌──────────────────────────────────────┐     ┌──────────────────────────────────┐
│ Primaria RAC (2 nodos) ORCL_MAD      │     │ Standby física RAC ORCL_LIS      │
│   │  SYNC (latencia baja)            │     │   Active Data Guard (informes)   │
│   ▼                                  │     │   Backups RMAN                   │
│ Far Sync FS_MAD (otro edificio)  ────┼─ASYNC─►                               │
│                                      │     │                                  │
│ Standby local ORCL_MAD2 (SYNC)       │     └──────────────────────────────────┘
│   (failover local, FSFO)             │
└──────────────────────────────────────┘
               Observer (tercer sitio) ── supervisa primaria y standby objetivo
```

- **Pérdida cero** frente a la pérdida de la primaria (standby local síncrona).
- **Pérdida cero o casi cero** frente a la pérdida del CPD-A (Far Sync conserva el último redo si sobrevive; si no, pérdida acotada).
- **Failover automático** local con Fast-Start Failover (día 3).
- **Uso productivo** de la standby remota (informes y backups).

### 3.2 Data Guard y multitenant

| Aspecto | Comportamiento |
|---|---|
| Ámbito por defecto | El **CDB** completo; todas las PDBs se protegen juntas y cambian de rol juntas |
| PDBs nuevas | Se crean en la standby a través del redo |
| PDBs enchufadas (*plug-in*) o clonadas desde otro CDB | Sus datafiles deben copiarse a la standby (o usar opciones como `STANDBYS=NONE` y añadirlas después) |
| Transiciones por PDB | Versiones recientes (21c en adelante, mejoradas en 23ai) introducen configuraciones Data Guard por PDB (*DG PDB*) con el Broker, con limitaciones |

### 3.3 Data Guard con RAC

- La primaria y la standby pueden ser RAC con distinto número de nodos.
- Cada instancia de la primaria genera su propio **thread** de redo; la standby recibe todos los threads (standby redo logs por thread).
- La aplicación se ejecuta en una instancia de la standby o en varias (**Multi-Instance Redo Apply**, 12.2+).
- Servicios gestionados por Clusterware con roles (`-role PRIMARY`/`PHYSICAL_STANDBY`).

---

## 4. Funcionamiento interno: mantenimiento y actualizaciones con mínima parada

### 4.1 Standby-First Patch Apply

Repaso (S47D5): aplicar parches certificados primero en la standby, switchover, y luego en la antigua primaria. Ventajas:

- Validar el parche en un entorno real (la standby) antes de que afecte a la producción.
- Parada limitada a la duración del switchover.
- Vuelta atrás sencilla (switchover de regreso) si se detecta un problema.

### 4.2 Actualizaciones de versión en rolling con `DBMS_ROLLING`

Una actualización de versión mayor (por ejemplo, 19c a 23ai) no puede hacerse en una standby física mientras recibe redo de una primaria de otra versión. `DBMS_ROLLING` (Active Data Guard) automatiza el procedimiento de **standby lógica transitoria**:

```text
1. INIT_PLAN / BUILD_PLAN     Definir el plan (qué standby será la "futura primaria").
2. START_PLAN                 Convertir esa standby física en standby lógica transitoria
                              (SQL Apply): puede aplicar cambios aunque tenga otra versión.
3. Actualizar la standby lógica a la nueva versión mientras la primaria sigue en producción.
   SQL Apply la mantiene sincronizada.
4. SWITCHOVER                 La standby actualizada pasa a ser primaria (parada breve).
5. FINISH_PLAN                La antigua primaria se convierte en standby física,
                              se actualiza mediante el redo (Redo Apply la lleva a la nueva versión)
                              y se reincorpora.
```

- La parada para la aplicación se limita al switchover.
- Limitaciones: tipos de datos no soportados por SQL Apply; requiere planificación y pruebas.
- Sin Active Data Guard, existe un procedimiento manual equivalente (*transient logical standby*) con scripts.

### 4.3 Migraciones de plataforma o de centro de datos

| Escenario | Técnica Data Guard |
|---|---|
| Nuevo hardware, misma plataforma | Crear standby en el nuevo hardware + switchover |
| Nuevo almacenamiento (por ejemplo, a ASM) | Standby en el nuevo almacenamiento + switchover |
| Nuevo centro de datos o nube | Standby remota + switchover |
| Cambio de endianness | No con Data Guard físico (salvo combinaciones soportadas); usar transportable tablespaces multiplataforma o GoldenGate |

### 4.4 Flashback coordinado

- Si se hace **flashback de la primaria** (por ejemplo, para deshacer un error) y se abre con `RESETLOGS`, la standby física con Flashback Database puede seguirla: hace flashback a un SCN anterior y continúa en la nueva incarnation (en versiones recientes, el Broker y la propia standby lo automatizan en gran medida).
- Los **restore points** creados en la primaria se propagan a la standby en versiones recientes (19c+), facilitando el flashback coordinado.

---

## 5. Conceptos técnicos importantes

### 5.1 DML Redirection (19c+)

```sql
ALTER SESSION ENABLE ADG_REDIRECT_DML;   -- o parámetro ADG_REDIRECT_DML=TRUE a nivel de sistema
```

- El DML ejecutado en la standby se envía a la primaria, se ejecuta allí, y la sesión espera a que el cambio vuelva por el redo y se aplique en la standby, para garantizar que la sesión ve sus propios cambios.
- Adecuado para escrituras **ocasionales** (por ejemplo, registrar la auditoría de un informe); no para cargas transaccionales, por la latencia de ida y vuelta.
- También existe para PL/SQL (`ADG_REDIRECT_PLSQL`) en ciertos casos.

### 5.2 Selección de la topología

| Requisito | Topología recomendada |
|---|---|
| RPO 0 y RTO de segundos en el mismo sitio | Standby local SYNC + FSFO, o RAC + standby |
| RPO 0 ante desastre regional con latencia alta | Far Sync cercano a la primaria + standby remota |
| Lecturas intensivas fuera de la primaria | Active Data Guard en standbys dedicadas, cascada para muchas réplicas |
| Errores lógicos frecuentes | Flashback Database con retención suficiente; standby con retraso como complemento |
| Actualizaciones de versión sin parada | `DBMS_ROLLING` (ADG) o GoldenGate |
| Backups sin impacto en la primaria | RMAN en la standby + catálogo |

### 5.3 Coste y licencias

| Elemento | Licencia |
|---|---|
| Data Guard (física, lógica, snapshot, Broker, FSFO, switchover/failover) | Incluido en Enterprise Edition (la standby requiere licencia de base de datos) |
| Active Data Guard (consultas con aplicación, Far Sync, DML redirection, `DBMS_ROLLING`, ABMR...) | Opción con licencia en primaria y standbys |
| Compresión del transporte de redo | Advanced Compression Option |
| RAC en primaria/standby | Opción RAC |

Las condiciones deben verificarse en el *Licensing Information User Manual* de la versión; algunas plataformas en la nube incluyen condiciones distintas.

### 5.4 Pruebas y operación

- **Simulacros** periódicos de switchover y failover (con Broker y FSFO).
- **Snapshot standby** para validar cambios con datos reales.
- **Validación** de la configuración (`VALIDATE DATABASE` del Broker, día 2).
- **Supervisión** del retraso (día 5) y de los modos de protección (día 4).
- **Runbooks** por escenario: pérdida de primaria, pérdida del sitio, corrupción, error lógico, red degradada.

---

## 6. Ejemplos ilustrativos

### 6.1 Consultas con Active Data Guard y DML ocasional

```sql
-- En la standby (READ ONLY WITH APPLY)
ALTER SESSION ENABLE ADG_REDIRECT_DML;

SELECT COUNT(*) FROM ventas.pedidos WHERE fecha >= TRUNC(SYSDATE);   -- se ejecuta en la standby
INSERT INTO informes.log_ejecucion (informe, ejecutado_en) VALUES ('ventas_diarias', SYSTIMESTAMP);
COMMIT;   -- el INSERT se ejecutó en la primaria y la sesión espera a ver el cambio aplicado
```

**Qué representa:** una aplicación de informes que funciona íntegramente contra la standby, incluyendo una escritura ocasional de registro, sin cambiar su lógica.

### 6.2 Topología con Far Sync (parámetros de la primaria)

```sql
ALTER SYSTEM SET log_archive_config = 'DG_CONFIG=(ORCL_MAD,FS_MAD,ORCL_LIS,ORCL_MAD2)' SCOPE = BOTH;

-- Primaria → Far Sync (síncrono, cercano)
ALTER SYSTEM SET log_archive_dest_2 =
  'SERVICE=FS_MAD SYNC AFFIRM VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=FS_MAD' SCOPE = BOTH;
```

```sql
-- En la instancia Far Sync FS_MAD: reenvío asíncrono a la standby remota
ALTER SYSTEM SET log_archive_dest_2 =
  'SERVICE=ORCL_LIS ASYNC VALID_FOR=(STANDBY_LOGFILES,STANDBY_ROLE) DB_UNIQUE_NAME=ORCL_LIS' SCOPE = BOTH;
```

**Qué representa:** la primaria paga solo la latencia hasta la Far Sync (en la misma ciudad); la Far Sync reenvía a Lisboa. En la práctica, esta topología se configura con el Broker usando la propiedad `RedoRoutes`, que expresa las rutas de redo para cada rol.

### 6.3 Rutas de redo con el Broker (`RedoRoutes`)

```text
DGMGRL> EDIT DATABASE 'ORCL_MAD' SET PROPERTY RedoRoutes = '(LOCAL : FS_MAD SYNC)';
DGMGRL> EDIT FAR_SYNC 'FS_MAD'  SET PROPERTY RedoRoutes = '(ORCL_MAD : ORCL_LIS ASYNC)';
DGMGRL> EDIT DATABASE 'ORCL_LIS' SET PROPERTY RedoRoutes = '(LOCAL : ORCL_MAD ASYNC)';
```

**Qué representa:** cuando `ORCL_MAD` es primaria, envía a la Far Sync, que reenvía a Lisboa; cuando `ORCL_LIS` sea primaria (tras un failover), enviará directamente a Madrid. El Broker traduce estas rutas a parámetros `LOG_ARCHIVE_DEST_n` (día 2).

### 6.4 Esquema de una actualización con `DBMS_ROLLING`

```sql
-- En la primaria (19c), con ORCL_LIS como futura primaria
EXEC DBMS_ROLLING.INIT_PLAN(future_primary => 'ORCL_LIS');
EXEC DBMS_ROLLING.BUILD_PLAN;
SELECT instid, target, phase, description FROM dba_rolling_plan;
EXEC DBMS_ROLLING.START_PLAN;
-- ... actualizar ORCL_LIS a la nueva versión (ahora es standby lógica transitoria) ...
EXEC DBMS_ROLLING.SWITCHOVER;
-- ... reiniciar la antigua primaria con los binarios nuevos como standby física ...
EXEC DBMS_ROLLING.FINISH_PLAN;
```

**Qué representa:** el flujo general del procedimiento automatizado; cada paso tiene requisitos y comprobaciones (`DBA_ROLLING_EVENTS`, `DBA_ROLLING_STATUS`) que se detallan en la documentación. Requiere Active Data Guard.

### 6.5 Snapshot standby para validar un cambio

```text
DGMGRL> CONVERT DATABASE 'ORCL_LIS' TO SNAPSHOT STANDBY;
-- ... ejecutar el script de migración de la aplicación y pruebas funcionales ...
DGMGRL> CONVERT DATABASE 'ORCL_LIS' TO PHYSICAL STANDBY;
```

**Qué representa:** probar un despliegue sobre una copia exacta y actual de producción; al terminar, la standby descarta los cambios y vuelve a sincronizarse, sin haber dejado de recibir redo.

---

## 7. Comparación con PostgreSQL

| Capacidad avanzada | Oracle Data Guard | PostgreSQL |
|---|---|---|
| Lectura en la réplica | Active Data Guard (licencia) | Hot standby (incluido) |
| Escritura ocasional desde la réplica | DML Redirection | No nativo (la aplicación escribe en el primario) |
| Pérdida cero a distancia | Far Sync | Standby síncrono cercano + asíncrono en cascada (no equivalente exacto) |
| Actualización de versión mayor con mínima parada | `DBMS_ROLLING` / transient logical standby | Replicación lógica (semana 45) |
| Parches con mínima parada | Standby-First Patch Apply + switchover | Actualizar réplicas + switchover (versiones menores) |
| Réplica temporalmente escribible | Snapshot standby | No nativo |
| Reparación automática de bloques | ABMR | No |
| Detección de escrituras perdidas | `DB_LOST_WRITE_PROTECT` | No nativo (checksums detectan corrupción, no escrituras perdidas coherentes) |

---

## 8. Enfoque profesional DBA

- **Partir del RPO/RTO** y del nivel MAA adecuado para cada sistema; no todos necesitan Platinum.
- **Diseñar topologías** que combinen protección local (síncrona, FSFO) y remota (asíncrona o Far Sync).
- **Rentabilizar las standbys** con Active Data Guard cuando esté licenciado: informes, backups, validaciones.
- **Planificar el mantenimiento** con Standby-First y switchovers; las actualizaciones de versión con `DBMS_ROLLING` o GoldenGate.
- **Activar Flashback Database** y la detección de escrituras perdidas según MAA.
- **Gestionar con el Broker** (día 2) para simplificar topologías complejas.
- **Probar** regularmente cada componente (switchover, failover, Far Sync, snapshot standby).
- **Controlar las licencias** de cada capacidad utilizada.

---

## 9. Consideraciones técnicas

- **Active Data Guard** se activa al abrir la standby con aplicación: controlarlo si no está licenciado.
- **DML Redirection** añade latencia de ida y vuelta: solo para escrituras ocasionales.
- **Far Sync** protege la última parte del redo solo si sobrevive al desastre: ubicarla en un edificio o zona distinta a la primaria.
- **`DBMS_ROLLING`** depende de SQL Apply: tipos de datos y operaciones no soportados deben revisarse.
- **Multitenant**: PDBs enchufadas requieren pasos adicionales en la standby.
- **RAC**: standby redo logs por thread y servicios por rol.
- **Las capacidades** y su sintaxis evolucionan entre 19c, 21c y 23ai.

---

## 10. Resumen conceptual

- Data Guard avanzado abarca **topologías complejas** (varias standbys, cascada, Far Sync, RAC), **Active Data Guard**, **mantenimiento sin parada** y **protección avanzada de datos**.
- **Active Data Guard** (licencia) añade consultas con aplicación, **DML Redirection**, reparación automática de bloques, Far Sync, BCT en standby y **`DBMS_ROLLING`**.
- **Far Sync** permite pérdida cero a larga distancia; **`RedoRoutes`** del Broker define las rutas de redo por rol.
- **Standby-First Patch Apply** y **`DBMS_ROLLING`** reducen la parada de parches y actualizaciones a la duración de un switchover.
- **Flashback Database** y **`DB_LOST_WRITE_PROTECT`** completan la protección.
- Las arquitecturas se eligen por **niveles MAA** en función del RPO/RTO y del coste.

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Active Data Guard — Visión general](https://www.oracle.com/database/data-guard/)
- [Oracle Database High Availability Overview and Best Practices (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
- [Oracle MAA Reference Architectures](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [Oracle Database PL/SQL Packages and Types Reference — DBMS_ROLLING](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ROLLING.html)
- [Oracle Data Guard Broker 19c — RedoRoutes](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
