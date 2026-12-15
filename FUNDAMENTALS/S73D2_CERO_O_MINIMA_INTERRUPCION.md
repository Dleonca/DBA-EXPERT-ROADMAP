# Semana 73 · Día 2 — DBA Senior: Migraciones con cero o mínima interrupción

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Arquitecturas y técnicas para migrar bases de datos con interrupción mínima o nula: sincronización continua (física, lógica, CDC), patrón carga inicial + cambios, despliegue azul/verde, cambio de conexiones mediante capas de indirección, escrituras duales, migraciones de esquema compatibles, gestión de secuencias, conflictos y retrasos, y preparación de la aplicación
> **Tecnologías:** PostgreSQL 14–18 (replicación física y lógica, `pg_createsubscriber` 17+, `failover` de slots lógicos 17+, PgBouncer `PAUSE/RESUME`), Oracle Database 19c/23ai (Data Guard, GoldenGate, ZDM, Application Continuity), servicios gestionados (RDS/Aurora Blue/Green Deployments, AWS DMS, Azure DMS, OCI GoldenGate), CDC con Debezium/Kafka. Complementa S64D3 (migración lógica) y S56D3/S61D4 (actualizaciones *rolling* y Blue/Green).

---

## 1. Introducción

### 1.1 Definición

Una migración con **mínima interrupción** (*near-zero downtime*) es aquella en la que la base de datos destino se mantiene **sincronizada continuamente** con el origen mientras este sigue en servicio, de modo que la parada se reduce al breve intervalo necesario para **detener las escrituras en el origen, aplicar los últimos cambios y redirigir las aplicaciones** (de segundos a pocos minutos). Una migración con **cero interrupción** real requiere además que la aplicación tolere el cambio sin errores visibles (reintentos, escrituras duales o arquitecturas activas en ambos sistemas).

### 1.2 Propósito

- **Cumplir SLO estrictos** (S71D2) que no admiten ventanas de horas.
- **Reducir el riesgo del corte**: el destino se valida con datos reales durante días antes del corte.
- **Permitir la vuelta atrás** mediante sincronización inversa (día 4).
- **Desacoplar** la duración de la migración del tamaño de la base de datos.

### 1.3 Importancia y contexto

Con volúmenes de terabytes, cualquier método "copiar todo en la ventana" es inviable para sistemas críticos. La técnica general —**carga inicial + captura de cambios + corte**— ya se usó en S64D3 (replicación lógica) y S64D4 (Data Guard, XTTS incremental). Esta lección generaliza las arquitecturas, profundiza en los detalles que determinan cuánto dura realmente la interrupción y en los cambios que necesita la aplicación.

---

## 2. Fundamentos y conceptos

### 2.1 El patrón general

```text
 Fase 1  Preparación del destino (esquema, configuración, seguridad)
 Fase 2  Carga inicial consistente (instantánea en un punto conocido: LSN / SCN)
 Fase 3  Captura y aplicación continua de cambios desde ese punto (retraso → segundos)
 Fase 4  Convivencia: validación (día 3), pruebas de lectura, ensayos; el origen sigue siendo el primario
 Fase 5  Corte: detener escrituras en el origen → esperar retraso = 0 → validar → redirigir → abrir escrituras en el destino
 Fase 6  (Opcional) replicación inversa destino → origen para poder volver (día 4)
```

La interrupción efectiva es solo la **fase 5**; todo lo demás ocurre con el servicio en funcionamiento.

### 2.2 Mecanismos de sincronización

| Mecanismo | Nivel | Homogéneo / heterogéneo | Cambia versión mayor | Ejemplos |
|---|---|---|---|---|
| **Replicación física** | Bloques/WAL/redo | Homogéneo (misma versión mayor y plataforma compatible) | No (salvo actualizar después) | Streaming de PostgreSQL, Data Guard |
| **Replicación lógica nativa** | Filas (decodificación del WAL) | Homogéneo (PostgreSQL → PostgreSQL) | **Sí** | Publicaciones/suscripciones (S64D3) |
| **CDC con herramienta** | Filas (log del origen) | **Ambos** | Sí | GoldenGate, AWS DMS, Azure DMS, Debezium + Kafka, OCI GoldenGate |
| **Basado en disparadores** | Filas (disparadores que registran cambios) | Ambos | Sí | Herramientas antiguas (Slony, Bucardo); mayor carga en el origen |
| **Escrituras duales** | Aplicación | Ambos | Sí | La aplicación escribe en origen y destino |
| **Incremental de backups** | Bloques modificados | Homogéneo, entre plataformas (XTTS) | Según método | XTTS con incrementales (S64D4) |

### 2.3 Qué determina la duración real de la interrupción

| Componente | Cómo minimizarlo |
|---|---|
| Detener escrituras en el origen | Mecanismo rápido y fiable (pausar el pooler, revocar escritura, poner en solo lectura) |
| Vaciar el retraso de replicación | Retraso bajo y estable antes de empezar (segundos) |
| Sincronizar secuencias y objetos no replicados | Script preparado (S64D3) |
| Validación crítica en el corte | Validación previa continua; en el corte, solo comprobaciones rápidas |
| Redirigir las conexiones | Capa de indirección (DNS de TTL bajo, pooler, proxy, servicio de BD) |
| Reconexión de las aplicaciones | Pools que detectan el cambio, reintentos, Application Continuity |
| Calentamiento del destino | Caché precargada (`pg_prewarm`), estadísticas al día |

### 2.4 Requisitos y limitaciones de la sincronización lógica

| Requisito | PostgreSQL (replicación lógica) | CDC heterogéneo (GoldenGate/DMS/Debezium) |
|---|---|---|
| Identificación de filas | Clave primaria o `REPLICA IDENTITY` (FULL es costoso) | Clave primaria o única (suplementaria en Oracle) |
| Registro suficiente en el origen | `wal_level = logical` | Oracle: *supplemental logging*; PostgreSQL origen: `wal_level = logical` |
| Objetos no replicados | DDL, secuencias, objetos grandes (`lo`), tablas sin clave para `UPDATE/DELETE` | DDL según herramienta; tipos no soportados |
| Retención en el origen | Slots retienen WAL (vigilar disco, S68D1) | Retención de redo/archivados suficiente |
| Rendimiento de aplicación | Un *worker* por suscripción (paralelismo por suscripciones; `streaming = parallel` en PG 16+ para transacciones grandes) | Paralelismo configurable; claves y orden |
| Cambios de esquema durante la convivencia | Aplicar en destino antes que en origen (compatibles) | Según soporte de DDL de la herramienta |

---

## 3. Arquitectura

### 3.1 Arquitectura de referencia (PostgreSQL → PostgreSQL de versión superior)

```text
                 ┌──────────── Capa de indirección ────────────┐
 Aplicaciones ──►│ PgBouncer / HAProxy / DNS (TTL bajo) / proxy │──► ORIGEN PG 13 (primario)
                 └──────────────────────────────────────────────┘          │ publicación (wal_level=logical)
                                                                            ▼
                                                                    DESTINO PG 17 (suscriptor; solo lectura para la app)
                                                                            │ réplicas físicas propias, Patroni, backups
 Corte: PAUSE en PgBouncer → retraso 0 → secuencias → cambiar backend a destino → RESUME
 Vuelta atrás: suscripción inversa destino → origen preparada antes de abrir escrituras (día 4)
```

### 3.2 Arquitectura heterogénea (Oracle → PostgreSQL) con CDC

```text
 Oracle (origen) ──redo/LogMiner──► Herramienta CDC (GoldenGate / DMS / Debezium) ──► PostgreSQL (destino)
   1. Esquema convertido (Ora2Pg/SCT) y creado en destino (sin claves ajenas ni disparadores activos durante la carga)
   2. Inicio de la captura en un SCN conocido
   3. Carga inicial consistente "AS OF SCN" (o carga + aplicación de cambios desde ese SCN)
   4. Aplicación continua; activar restricciones e índices restantes; validación (día 3)
   5. Corte: aplicación en solo lectura / parada de escrituras → retraso 0 → secuencias → redirigir aplicación (versión para PostgreSQL)
   6. Vuelta atrás: CDC inverso PostgreSQL → Oracle (requiere que el esquema y la aplicación lo permitan)
```

En las heterogéneas, el corte implica casi siempre **desplegar una nueva versión de la aplicación** (SQL y controladores distintos), que debe estar probada y lista para desplegarse en minutos.

### 3.3 Despliegues azul/verde

| Variante | Descripción |
|---|---|
| Gestionada (RDS/Aurora Blue/Green Deployments) | El servicio crea un entorno "verde" sincronizado (replicación lógica o física según el caso), permite cambiar versión/parámetros, y realiza el cambio de endpoints con salvaguardas (normalmente en menos de un minuto) |
| Propia | Dos entornos completos con replicación entre ellos y una capa de indirección que cambia de uno a otro |
| Oracle | Data Guard con standby actualizada (*transient logical standby* para actualizaciones *rolling*), GoldenGate entre versiones, Edition-Based Redefinition para código (S71D1) |

### 3.4 Capas de indirección para el cambio de conexiones

| Mecanismo | Ventajas | Precauciones |
|---|---|---|
| **DNS** (registro con TTL bajo) | Simple, universal | Cachés de clientes y de la JVM que ignoran el TTL; tiempo de propagación |
| **Pooler** (PgBouncer) | `PAUSE` drena y retiene conexiones, cambio de backend y `RESUME` sin errores en clientes | Pooler como componente crítico (redundancia) |
| **Proxy** (HAProxy, proxies gestionados, Pgpool) | Cambio rápido de destino | Configuración y salud del proxy |
| **Servicios de base de datos** (Oracle) | Los clientes se conectan a un servicio, no a una instancia; con Data Guard el servicio sigue al rol | Configuración de servicios y FAN |
| **Configuración centralizada** | La aplicación lee la cadena de conexión de un servicio de configuración | Recarga sin reinicio |
| **Cadenas de conexión con varios hosts** | `target_session_attrs=read-write` en libpq; listas de direcciones en Oracle Net | Requiere que solo un extremo admita escrituras |

---

## 4. Funcionamiento interno

### 4.1 Carga inicial consistente

| Técnica | Funcionamiento |
|---|---|
| Replicación lógica nativa | `copy_data = true`: copia cada tabla con una instantánea y aplica los cambios desde el punto del slot (S64D3) |
| `pg_createsubscriber` (PG 17+) | Convierte una réplica física (ya sincronizada) en suscriptor lógico, evitando la copia inicial de grandes volúmenes |
| Exportación con instantánea | `pg_dump --snapshot` con la instantánea exportada al crear el slot; Oracle Data Pump con `FLASHBACK_SCN` |
| Herramientas CDC | Carga completa + aplicación de cambios en caché desde el inicio de la carga (DMS "full load + CDC"), o SCN de inicio (GoldenGate: carga inicial y réplica con `AFTERCSN`/`ATCSN`) |
| Backups físicos | Restaurar y aplicar logs (Data Guard, incrementales XTTS) |

El requisito esencial: **ningún cambio se pierde ni se aplica dos veces** entre la instantánea y el inicio de la captura.

### 4.2 Convivencia: qué vigilar

| Aspecto | Indicador |
|---|---|
| Retraso de replicación | Bytes/segundos de retraso estables y bajos, también en picos |
| Errores de aplicación de cambios | Conflictos de clave, filas no encontradas, tipos no soportados |
| Retención en el origen | Tamaño de WAL retenido por slots, redo/archivados disponibles |
| Divergencia de datos | Validación continua (día 3) |
| Carga añadida en el origen | CPU/E/S de la decodificación o captura |
| Cambios de esquema | Proceso coordinado (destino primero, compatibles) |

### 4.3 Secuencias, identidades y objetos no replicados

- **Secuencias**: la replicación lógica nativa no las replica en las versiones cubiertas (14–18); en el corte, fijar en el destino el valor máximo + margen (S64D3); alternativa: rangos disjuntos o UUID desde antes.
- **Objetos grandes, DDL, vistas materializadas, privilegios, usuarios, trabajos programados**: preparados en el destino por script y verificados.
- **Disparadores** en el destino: desactivados durante la aplicación de cambios si duplicarían efectos (en PostgreSQL, los disparadores normales no se disparan en el *apply* de replicación lógica salvo configurados como `ENABLE REPLICA`/`ALWAYS`).

### 4.4 Escrituras duales y patrón *strangler*

| Técnica | Funcionamiento | Riesgos |
|---|---|---|
| **Escrituras duales** | La aplicación escribe en ambos sistemas | Inconsistencia si una escritura falla (no hay transacción atómica entre ambos); requiere reconciliación |
| **Escritura en uno + CDC al otro** | Más fiable: una sola fuente de verdad en cada momento | Retraso de replicación |
| **Lecturas en sombra** (*shadow reads*) | La aplicación lee de ambos y compara (sin usar el resultado del destino) | Carga adicional; útil para validar |
| **Strangler (por funcionalidades)** | Migrar módulos o servicios uno a uno al nuevo sistema | Requiere separación de dominios y sincronización de datos compartidos |

La recomendación general es evitar escrituras duales directas salvo con un diseño cuidadoso (patrón *outbox*, idempotencia, reconciliación) y preferir **una fuente de verdad + replicación**.

### 4.5 Preparación de la aplicación

| Preparación | Motivo |
|---|---|
| Reintentos con *backoff* ante errores de conexión y de solo lectura | Absorber los segundos del corte |
| Pools que validan conexiones y se reciclan | No quedarse con conexiones al origen |
| Idempotencia de operaciones | Reintentos seguros |
| Modo de solo lectura / degradado (S67D3) | Seguir sirviendo lecturas durante el corte |
| Sin caché de DNS indefinida | Seguir cambios de endpoint |
| Oracle: Application Continuity / TAC, FAN | Reproducción transparente de transacciones en curso |
| Compatibilidad del esquema con versiones de aplicación anterior y nueva | Desplegar sin coordinación estricta (expandir/contraer, S71D1) |

---

## 5. Conceptos técnicos importantes

### 5.1 Elección de mecanismo

| Situación | Mecanismo recomendado |
|---|---|
| Misma versión, nueva infraestructura | Replicación física (streaming/Data Guard) + switchover |
| Nueva versión mayor de PostgreSQL con parada mínima | Replicación lógica nativa (o `pg_createsubscriber` + lógica), o Blue/Green gestionado |
| Nueva versión de Oracle con parada mínima | Data Guard + actualización *rolling* con *transient logical standby*, GoldenGate, ZDM lógico |
| Cambio de plataforma Oracle con distinta *endianness* | XTTS incremental (minutos) o GoldenGate (segundos) |
| Oracle → PostgreSQL | CDC (GoldenGate, DMS, Debezium) + nueva versión de la aplicación |
| Hacia servicios gestionados | Herramientas del proveedor (DMS, Blue/Green, Azure DMS) o replicación lógica |

### 5.2 Riesgos específicos

| Riesgo | Mitigación |
|---|---|
| Retraso que no converge en picos | Medir en el periodo de mayor carga; paralelizar la aplicación; cortar en baja actividad |
| Disco del origen lleno por WAL retenido | `max_slot_wal_keep_size`, alertas (S68D1) |
| Tablas sin clave primaria | Añadir clave o `REPLICA IDENTITY FULL` (con coste) antes de empezar |
| Diferencias de semántica en heterogéneas | Validación funcional y de datos (día 3) |
| Cambios de esquema no coordinados | Congelación o proceso destino-primero |
| Escrituras que llegan al origen tras el corte | Bloqueo explícito (solo lectura, revocación, apagado de listeners) |
| Dos sistemas escribibles a la vez | Un único sistema con escritura en cada momento; verificación en el runbook |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Confiar en DNS con clientes que lo cachean | Escrituras en el origen tras el corte (pérdida o divergencia) |
| No bloquear escrituras en el origen | Cambios perdidos en el destino |
| Olvidar secuencias | Claves duplicadas en las primeras inserciones |
| Retraso medido solo en horas tranquilas | Corte que se alarga en un pico |
| Escrituras duales sin reconciliación | Divergencias silenciosas |
| Aplicación sin reintentos | Errores visibles para los usuarios en un corte de segundos |
| Validación solo al final | Divergencias descubiertas en el corte |
| Destino frío (sin estadísticas ni caché) | Primeras horas lentas |

### 5.4 Coste de la mínima interrupción

- Infraestructura duplicada durante la convivencia, licencias de herramientas (GoldenGate), carga añadida en el origen.
- Complejidad operativa y de pruebas.
- Se justifica cuando el coste de una ventana larga (S71D2, S72D5) supera estos costes; para sistemas no críticos, una ventana planificada puede ser la opción más sensata.

---

## 6. Ejemplos ilustrativos

### 6.1 Convivencia con replicación lógica nativa y control del retraso

```sql
-- ORIGEN (PG 13): publicación de todas las tablas
CREATE PUBLICATION mig_pub FOR ALL TABLES;

-- DESTINO (PG 17): esquema creado previamente (pg_dump --schema-only), suscripción
CREATE SUBSCRIPTION mig_sub
  CONNECTION 'host=pg13-erp dbname=erp user=replicador sslmode=verify-full'
  PUBLICATION mig_pub WITH (copy_data = true, streaming = on);

-- Seguimiento en el destino: estado de la copia inicial por tabla
SELECT srrelid::regclass, srsubstate FROM pg_subscription_rel WHERE srsubstate <> 'r';   -- 'r' = sincronizada

-- Seguimiento en el origen: retraso del slot en bytes
SELECT slot_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS retraso
FROM   pg_replication_slots WHERE slot_name = 'mig_sub';
```

**Qué representa:** la convivencia en una actualización de versión mayor: el destino se llena y se mantiene al día mientras el origen sigue en servicio; el corte puede programarse cuando todas las tablas estén sincronizadas y el retraso sea de segundos de forma estable.

### 6.2 Corte con PgBouncer sin errores para los clientes

```text
-- Consola de administración de PgBouncer (psql -p 6432 pgbouncer)
PAUSE erp;                 -- espera a que terminen las transacciones en curso y retiene las nuevas peticiones
-- (en el origen) bloquear escrituras residuales de conexiones directas:
--   ALTER DATABASE erp SET default_transaction_read_only = on;  + terminar sesiones de escritura restantes
-- esperar retraso = 0 y sincronizar secuencias (script del runbook)
-- editar pgbouncer.ini: [databases] erp = host=pg17-erp dbname=erp
RELOAD;
RESUME erp;                -- las peticiones retenidas continúan, ahora contra el destino
```

**Qué representa:** con un pooler como capa de indirección, los clientes no ven errores: sus peticiones esperan unos segundos durante `PAUSE` y continúan contra el nuevo servidor tras `RESUME`. La duración de la pausa debe ser inferior a los tiempos de espera de las aplicaciones; `default_transaction_read_only` evita escrituras de clientes que no pasen por el pooler (aunque un cliente puede anularlo en su sesión, por lo que se complementa con revocación de privilegios o cierre de accesos de red).

### 6.3 Blue/Green gestionado (Amazon RDS)

```bash
# Crear el entorno verde con la nueva versión mayor (sincronizado con el azul)
aws rds create-blue-green-deployment \
  --blue-green-deployment-name erp-pg17 \
  --source arn:aws:rds:eu-west-1:123456789012:db:pg-erp \
  --target-engine-version 17.4 \
  --target-db-parameter-group-name erp-pg17-params

# Tras validar el entorno verde (lecturas, pruebas), realizar el cambio con tiempo máximo
aws rds switchover-blue-green-deployment \
  --blue-green-deployment-identifier bgd-xxxxxxxx \
  --switchover-timeout 300
```

**Qué representa:** el patrón azul/verde empaquetado por el proveedor: sincronización, validación del entorno nuevo y cambio de endpoints con comprobaciones (si las salvaguardas fallan o se excede el tiempo, el cambio no se completa). Las versiones y limitaciones admitidas (por ejemplo, para replicación lógica en actualizaciones mayores) dependen del servicio y deben consultarse.

### 6.4 Oracle → PostgreSQL con AWS DMS (carga completa + CDC)

```json
{
  "rules": [
    { "rule-type": "selection", "rule-id": "1", "rule-name": "ventas",
      "object-locator": { "schema-name": "VENTAS", "table-name": "%" }, "rule-action": "include" },
    { "rule-type": "transformation", "rule-id": "2", "rule-name": "minusculas",
      "rule-target": "schema", "object-locator": { "schema-name": "VENTAS" },
      "rule-action": "convert-lowercase" },
    { "rule-type": "transformation", "rule-id": "3", "rule-name": "tablas-minusculas",
      "rule-target": "table", "object-locator": { "schema-name": "VENTAS", "table-name": "%" },
      "rule-action": "convert-lowercase" }
  ]
}
```

```text
 Tarea DMS: tipo "Full load, ongoing replication"; modo de preparación de tablas "Do nothing" (esquema creado con Ora2Pg/SCT);
 LOB en modo limitado con tamaño máximo medido; validación de datos de DMS activada; origen Oracle con supplemental logging.
```

**Qué representa:** una migración heterogénea con CDC: el esquema convertido se crea antes, DMS copia los datos y aplica los cambios continuamente con transformaciones de nombres (mayúsculas de Oracle → minúsculas en PostgreSQL), y su validación integrada compara origen y destino (complemento de la validación del día 3). Equivalentes: GoldenGate (incluido OCI GoldenGate), Azure DMS, Debezium.

### 6.5 Medición del tiempo de parada en el ensayo

```text
 ENSAYO 2 — Corte PG 13 → PG 17 (preproducción, volumen completo, carga simulada de 800 tps)
 Paso                                         Inicio     Fin        Duración
 PAUSE en PgBouncer (drenado de transacciones) 02:00:00   02:00:04   4 s
 Origen en solo lectura + cierre de sesiones   02:00:04   02:00:07   3 s
 Espera retraso = 0                            02:00:07   02:00:09   2 s
 Sincronización de secuencias (214)            02:00:09   02:00:12   3 s
 Comprobaciones rápidas (recuentos de control) 02:00:12   02:00:31   19 s
 Cambio de backend + RELOAD + RESUME           02:00:31   02:00:33   2 s
 TOTAL interrupción de escrituras                                    33 s
 Lecturas: sin interrupción (réplicas del destino ya en servicio)
 Errores en clientes: 0 (peticiones retenidas por el pooler; máx. espera 33 s < timeout 60 s)
 Acción: reducir comprobaciones rápidas a 5 s (mover parte a validación continua previa)
```

**Qué representa:** la interrupción real se mide paso a paso en el ensayo; el desglose muestra dónde optimizar (aquí, la validación durante el corte) y confirma que los clientes no ven errores con el diseño elegido.

---

## 7. Migraciones de mínima interrupción en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Sincronización física | Streaming | Data Guard |
| Sincronización lógica nativa | Publicaciones/suscripciones; `pg_createsubscriber` (17+) | *Transient logical standby* (actualizaciones rolling), LogMiner |
| CDC | Debezium, DMS, herramientas comerciales | **GoldenGate** (licencia), DMS, Debezium |
| Herramienta de migración del fabricante | — | **Zero Downtime Migration** (física y lógica) |
| Cambio de conexiones | PgBouncer `PAUSE/RESUME`, proxies, `target_session_attrs` | Servicios, FAN, listas de direcciones, Connection Manager |
| Transparencia para la aplicación | Reintentos de la aplicación | **Application Continuity / TAC** |
| Azul/verde gestionado | RDS/Aurora Blue/Green | Servicios OCI (Data Guard/GoldenGate), RDS for Oracle (según soporte) |

---

## 8. Enfoque profesional DBA

- **Aplicar el patrón** carga inicial consistente + captura de cambios + corte breve.
- **Elegir el mecanismo** según homogeneidad, versión, plataforma y herramientas disponibles.
- **Diseñar la capa de indirección** que permita cambiar conexiones en segundos sin errores.
- **Garantizar una sola fuente de escritura** en cada momento y bloquear el origen en el corte.
- **Vigilar la convivencia**: retraso en picos, retención en el origen, errores de aplicación, divergencias.
- **Preparar secuencias y objetos no replicados** con scripts probados.
- **Preparar la aplicación**: reintentos, pools, idempotencia, Application Continuity.
- **Medir la interrupción real** en ensayos y optimizar cada paso.

---

## 9. Consideraciones técnicas

- **La replicación lógica nativa** no replica DDL ni (en general) secuencias.
- **Las tablas sin clave primaria** complican `UPDATE/DELETE` en la replicación lógica.
- **Los slots y la captura** retienen WAL/redo en el origen.
- **El DNS** no garantiza el cambio inmediato por las cachés de los clientes.
- **GoldenGate y Active Data Guard** requieren licencias; ZDM es gratuita.
- **Las escrituras duales** no son atómicas entre sistemas.

---

## 10. Resumen conceptual

- **Mínima interrupción**: destino sincronizado continuamente; parada limitada al corte; **cero real** exige aplicación tolerante.
- **Patrón**: preparación → carga inicial consistente → captura continua → convivencia y validación → corte → replicación inversa opcional.
- **Mecanismos**: física, lógica nativa, CDC (GoldenGate, DMS, Debezium), disparadores, escrituras duales, incrementales.
- **Duración real** determinada por bloqueo de escrituras, retraso, secuencias, validación, cambio de conexiones y reconexión.
- **Arquitecturas**: homogénea con replicación lógica, heterogénea con CDC y nueva aplicación, azul/verde, capas de indirección.
- **Aplicación preparada**: reintentos, pools, idempotencia, compatibilidad de esquema, Application Continuity.

---

## 11. Referencias y documentación

- [PostgreSQL — Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [PostgreSQL — pg_createsubscriber](https://www.postgresql.org/docs/current/app-pgcreatesubscriber.html)
- [PgBouncer — Admin console (PAUSE, RESUME)](https://www.pgbouncer.org/usage.html)
- [Amazon RDS — Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
- [AWS DMS — Using Oracle as a source / PostgreSQL as a target](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.Oracle.html)
- [Oracle GoldenGate — documentación](https://docs.oracle.com/en/middleware/goldengate/)
- [Oracle Zero Downtime Migration — documentación](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/)
- [Oracle Real Application Clusters — Application Continuity](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/ensuring-application-continuity.html)
- [Debezium — documentación](https://debezium.io/documentation/)
