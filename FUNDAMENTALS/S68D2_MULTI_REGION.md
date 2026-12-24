# Semana 68 · Día 2 — Arquitectura avanzada y sistemas distribuidos: Arquitecturas multirregión

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Arquitecturas de bases de datos desplegadas en varias regiones: patrones (activo–pasivo, lecturas globales, escritura particionada por región, activo–activo multilíder, consenso global), enrutamiento, failover regional, conflictos y residencia de datos
> **Tecnologías:** PostgreSQL (streaming entre regiones, replicación lógica bidireccional desde PG 16 con `origin = none`, Patroni standby cluster, Citus/sharding geográfico), Oracle (Data Guard, Global Data Services, GoldenGate activo–activo, Globally Distributed Database con sharding por lista/región), servicios cloud (Aurora Global Database, Azure geo-réplicas, Autonomous Data Guard entre regiones), SQL distribuido (Spanner, CockroachDB, YugabyteDB) como referencia.

---

## 1. Introducción

### 1.1 Definición

Una **arquitectura multirregión** despliega la base de datos (y normalmente la aplicación) en **dos o más regiones geográficas** de forma que el servicio sobreviva a la pérdida de una región completa y/o sirva a usuarios de distintas zonas del mundo con baja latencia. Va más allá de tener una réplica de DR: define **dónde se escribe**, **dónde se lee**, **cómo se enruta** cada petición, **qué ocurre** cuando una región falla o queda aislada y **qué datos** pueden residir en cada región.

### 1.2 Propósito

| Objetivo | Descripción |
|---|---|
| **Resiliencia regional** | Sobrevivir a la caída de una región con RTO/RPO acotados |
| **Latencia para usuarios globales** | Servir lecturas (y a veces escrituras) cerca del usuario |
| **Residencia y soberanía de datos** | Mantener datos de ciudadanos/clientes en su jurisdicción |
| **Escalado** | Repartir la carga entre regiones |
| **Continuidad durante mantenimientos** | Mover el tráfico de región para operaciones de alto riesgo |

### 1.3 Importancia y contexto

El día 1 trató el **transporte** de los datos entre regiones. Hoy se trata la **arquitectura completa**: cada patrón multirregión es una elección explícita en el espectro CAP/PACELC (S67D3) y entre modelos de consistencia (S67D2). Es una de las decisiones más caras e irreversibles de una plataforma de datos: multiplica costes, complejidad operativa y requisitos de la aplicación.

---

## 2. Fundamentos y conceptos

### 2.1 Preguntas que definen una arquitectura multirregión

| Pregunta | Opciones |
|---|---|
| ¿Dónde se escribe? | Una región (líder único) / cada región sus datos (particionado) / cualquier región (multilíder o consenso) |
| ¿Dónde se lee? | Región del líder / réplica local (eventual) / local con garantías (lecturas acotadas) |
| ¿Qué RPO ante pérdida de región? | > 0 (asíncrono) / 0 (síncrono o consenso entre regiones: latencia) |
| ¿Qué RTO? | Minutos con intervención humana / segundos automático |
| ¿Quién decide el failover? | Personas (runbook) / sistema con quórum en ≥ 3 regiones |
| ¿Cómo se resuelven conflictos? | No hay (un líder por dato) / LWW, reglas, CRDT / consenso los evita |
| ¿Qué datos pueden salir de su región? | Todos / ninguno / subconjuntos (anonimizados, agregados) |

### 2.2 Patrones principales

| Patrón | Escrituras | Lecturas | RPO regional | Complejidad |
|---|---|---|---|---|
| **1. Activo–pasivo (DR caliente)** | Región primaria | Región primaria | Lag asíncrono | Baja |
| **2. Lecturas globales, escritura única** | Región primaria | Réplicas locales en cada región | Lag | Media (consistencia de lectura) |
| **3. Escritura particionada por región** (*home region*, sharding geográfico) | Cada región escribe sus datos | Locales para datos propios | Lag por partición | Alta (enrutamiento, datos globales) |
| **4. Activo–activo multilíder** | Cualquier región | Locales | Lag + conflictos | Muy alta (conflictos) |
| **5. Consenso entre regiones** (SQL distribuido) | Cualquier región (vía líder de cada rango) | Locales con lecturas acotadas o vía líder | 0 | Alta (latencia de commit = RTT a la mayoría) |

### 2.3 El dilema fundamental

```text
 RPO = 0 entre regiones  ⇒  el commit espera confirmación de otra región  ⇒  latencia ≥ RTT entre regiones
 Escrituras locales en todas las regiones sin esperar  ⇒  conflictos posibles o datos particionados por región
 Failover automático entre regiones  ⇒  árbitro/quórum en una tercera región (evitar split-brain)
```

No existe una arquitectura multirregión con escrituras locales rápidas, RPO cero y sin conflictos para el mismo dato: es la manifestación práctica de PACELC.

---

## 3. Arquitectura

### 3.1 Patrón 1 — Activo–pasivo

```text
 Región A (activa)                              Región B (pasiva / DR)
 App A ─► BD primaria + réplica síncrona local ──async──► Clúster standby (Patroni standby cluster / Data Guard)
                                                        App B en frío o tibia
 DNS / balanceador global ─► A ; en desastre ─► B (decisión humana + runbook)
```

- El más común y el más sencillo. La región B debe tener **capacidad suficiente** y configuración idéntica.
- Variante "*pilot light*": en B solo la base de datos; la aplicación se despliega al activar el DR (RTO mayor, coste menor).

### 3.2 Patrón 2 — Lecturas globales

```text
 Región A (escritura) ─async─► Réplica legible región B ─► App B (lecturas locales; escrituras → A)
                      ─async─► Réplica legible región C ─► App C
```

| Aspecto | PostgreSQL | Oracle | Cloud |
|---|---|---|---|
| Réplicas legibles | Hot standby | Active Data Guard | Aurora Global Database (hasta varias regiones secundarias), réplicas entre regiones de RDS/Azure |
| Escrituras desde regiones remotas | La app las envía a A (latencia WAN) | `ADG_REDIRECT_DML` (19c+) redirige DML puntual al primario | Aurora *write forwarding* en secundarias |
| Consistencia de lectura | Eventual; leer tus escrituras con LSN (S67D2) | `STANDBY_MAX_DATA_DELAY`, sincronización de sesión | Modos de consistencia de write forwarding (eventual, de sesión, global) |

Encaja con cargas **dominadas por lecturas** con escrituras tolerantes a la latencia hacia la región primaria.

### 3.3 Patrón 3 — Escritura particionada por región (*home region*)

```text
 Clientes UE ──► Región Frankfurt: shard/BD "UE" (primario local) ──async──► réplica DR en París
 Clientes EE. UU. ──► Región Virginia: shard/BD "US" (primario local) ──async──► réplica DR en Ohio
 Datos globales (catálogo, configuración): región maestra + réplicas de solo lectura en todas
```

| Elemento | Implementación |
|---|---|
| Asignación del dato a su región | Clave del cliente/inquilino con región "propietaria" (directorio, columna `region`) |
| PostgreSQL | Bases de datos/clústeres independientes por región + enrutamiento en la aplicación; Citus por región; replicación lógica de tablas globales |
| Oracle | **Globally Distributed Database** con sharding definido por el usuario (lista por región) o compuesto; tablas duplicadas para catálogos |
| Ventajas | Escrituras locales rápidas, sin conflictos (un único líder por dato), residencia de datos natural |
| Retos | Usuarios que viajan o cambian de región (migración del dato), consultas globales (agregación, DW), transacciones entre regiones |

Es el patrón más habitual cuando hay requisitos de **residencia de datos** y usuarios repartidos por el mundo.

### 3.4 Patrón 4 — Activo–activo multilíder

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Mecanismo | Replicación lógica bidireccional (PG 16+: `origin = none` evita bucles); extensiones/productos (pglogical, EDB PGD) | **GoldenGate** bidireccional con detección y resolución de conflictos (CDR) |
| Conflictos | Detección limitada en el núcleo (PG 18 amplía estadísticas de conflictos); fallos de aplicación por clave duplicada detienen la suscripción | Reglas de resolución configurables (LWW por columna de tiempo, prioridad de sitio, delta) |
| DDL | No se replica en la replicación lógica nativa | Replicación de DDL configurable en GoldenGate |
| Secuencias | No se replican: rangos por región o UUID | Rangos/secuencias por sitio |

Requisitos para que funcione: **evitar conflictos por diseño** (cada fila escrita normalmente en una sola región, IDs globales, operaciones conmutativas), resolución determinista del resto, supervisión de la divergencia y procedimientos para reconciliar. Sin esa disciplina, el activo–activo pierde datos silenciosamente (S67D2).

### 3.5 Patrón 5 — Consenso entre regiones (SQL distribuido)

```text
 Cada rango de datos replicado en 3 o 5 regiones con Raft/Paxos (día 5)
 Commit = mayoría de réplicas  ⇒  RPO 0 ante la pérdida de una región; failover automático en segundos
 Latencia de escritura ≥ RTT hasta la réplica que completa la mayoría
 Optimización: líderes cerca de quien escribe (*leaseholder/leader preferences*), réplicas no votantes para lecturas,
               lecturas "obsoletas acotadas" (*bounded staleness*/*follower reads*) locales
```

| Sistema | Notas |
|---|---|
| Google Spanner | TrueTime, configuraciones multirregión con réplicas de lectura y de testigo |
| CockroachDB | Localidad por tabla/fila (`REGIONAL BY ROW`, `GLOBAL` tables), supervivencia a región/zona |
| YugabyteDB | Compatible con la API de PostgreSQL; *geo-partitioning*, réplicas de lectura |
| Oracle 23ai | Globally Distributed Database con **replicación Raft** entre shards |

---

## 4. Funcionamiento interno

### 4.1 Enrutamiento global

| Capa | Mecanismo | Consideración |
|---|---|---|
| DNS | Respuestas por geolocalización/latencia con comprobaciones de salud (Route 53, Azure Traffic Manager, OCI DNS) | TTL y cachés de los clientes retrasan los cambios |
| Balanceador global / anycast | Global Accelerator, Front Door, CDN | Conmutación rápida para tráfico HTTP |
| Aplicación | Envía cada petición a la región "propietaria" del dato | Requiere directorio y lógica |
| Base de datos | Oracle **Global Data Services** (servicios globales por región y rol, con preferencia y failover); controladores con listas de hosts y `target_session_attrs` (PostgreSQL) | Los servicios de base de datos siguen al rol |

### 4.2 Failover regional

```text
 1. Detección: la región A deja de responder (sondas desde ≥ 2 regiones externas)
 2. Decisión: ¿partición o caída real? → árbitro en tercera región o decisión humana
 3. Aislar A (fencing): impedir escrituras si A sigue viva parcialmente (revocar DNS/servicios, detener primario si es accesible)
 4. Promover B (Patroni standby cluster → promoción; Data Guard failover; Aurora Global failover/switchover)
 5. Redirigir el tráfico (DNS/GDS/balanceador) y reconectar aplicaciones
 6. Evaluar la pérdida de datos (lag en el momento del fallo) y reconciliar si procede
 7. Más tarde: reconstruir A como standby y planificar el failback (switchover controlado)
```

En patrones 1–3 el paso 2 suele ser **humano**: el coste de un failover regional innecesario (pérdida de datos, split-brain, efecto en cascada) supera el de unos minutos de espera. En el patrón 5 lo resuelve el consenso.

### 4.3 Datos globales frente a datos regionales

| Tipo de dato | Ejemplo | Tratamiento |
|---|---|---|
| Regional (propiedad de una región) | Pedidos y clientes de la UE | Escritura en su región; DR en otra región de la misma jurisdicción |
| Global de lectura frecuente, escritura rara | Catálogo, precios, configuración | Una región maestra + réplicas de solo lectura en todas (tablas de referencia/duplicadas) |
| Global de escritura frecuente | Inventario mundial, saldos compartidos | El caso difícil: líder único (latencia para remotos), consenso global o rediseño (reservas por región) |
| Analítico | Ventas mundiales | DW central alimentado por CDC desde cada región (con datos agregados/anonimizados si hay restricciones) |

### 4.4 Identificadores y tiempo

- Generar identificadores **sin coordinación** entre regiones: UUID (preferiblemente v7, ordenables por tiempo), Snowflake con identificador de región, secuencias con rangos o incrementos por región.
- Los relojes de distintas regiones no son fiables para ordenar eventos (S67D1): evitar LWW basado en reloj para datos críticos; registrar la región de origen y un contador lógico.

---

## 5. Conceptos técnicos importantes

### 5.1 Elección del patrón

| Requisito dominante | Patrón recomendado |
|---|---|
| DR regional con mínima complejidad | 1 — Activo–pasivo |
| Usuarios globales, carga de lectura, escrituras centralizables | 2 — Lecturas globales |
| Residencia de datos, usuarios asociables a una región | 3 — Escritura particionada por región |
| Escrituras locales en cualquier región, conflictos evitables o tolerables | 4 — Multilíder (con diseño anti-conflictos) |
| RPO 0 regional y failover automático, aceptando latencia de escritura | 5 — Consenso entre regiones |

Muchas organizaciones combinan: patrón 3 para los datos de clientes, 2 para los catálogos y 1 como DR dentro de cada jurisdicción.

### 5.2 Costes de una arquitectura multirregión

| Coste | Detalle |
|---|---|
| Infraestructura | Capacidad duplicada o triplicada (la región pasiva debe poder asumir el 100 %) |
| Transferencia | Tráfico entre regiones facturado (S62D5) |
| Licencias | Oracle: cada standby/réplica con licencia; Active Data Guard, GoldenGate, GDS |
| Aplicación | Enrutamiento, idempotencia, tolerancia a la consistencia eventual, IDs globales |
| Operación | Despliegues y parches coordinados, pruebas de failover regional periódicas, guardias |
| Cumplimiento | Mapas de flujos de datos, evaluaciones de transferencia internacional |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Región pasiva infradimensionada | El DR falla por saturación al activarse |
| Failover regional automático sin árbitro | Split-brain ante una partición de la WAN |
| Activo–activo sin estrategia de conflictos | Pérdida silenciosa de datos, divergencia |
| Dependencias ocultas de la región primaria (secretos, DNS, IAM, artefactos, monitorización) | La región B no puede funcionar sola |
| No probar el failback | Atrapados en la región secundaria o failback con pérdida de datos |
| Ignorar la residencia de datos en réplicas, backups y logs | Incumplimiento normativo |
| Elegir consenso global para cargas OLTP sensibles a la latencia | Commits lentos (decenas o cientos de ms) |

### 5.4 Pruebas

- **Switchover regional** periódico (por ejemplo, trimestral) con tráfico real: demuestra que B es operable.
- **Simulación de pérdida de región** (aislar la red, no solo apagar la base de datos).
- **Medición del RPO real** en el momento del corte y del RTO de extremo a extremo (incluida la reconexión de las aplicaciones).
- **Ensayos de reconciliación** en patrones con conflictos o pérdida de datos posible.

---

## 6. Ejemplos ilustrativos

### 6.1 Escritura particionada por región con enrutamiento en la aplicación

```python
import psycopg_pool

# Directorio de residencia: cliente → región propietaria (tabla global replicada en todas las regiones)
POOLS = {
    "eu": psycopg_pool.ConnectionPool(
        "host=pg-eu-primario.erp.example.com,pg-eu-dr.erp.example.com dbname=erp target_session_attrs=read-write"),
    "us": psycopg_pool.ConnectionPool(
        "host=pg-us-primario.erp.example.com,pg-us-dr.erp.example.com dbname=erp target_session_attrs=read-write"),
}

def region_de(cliente_id: int, pool_directorio) -> str:
    with pool_directorio.connection() as c:
        return c.execute("SELECT region FROM directorio_clientes WHERE cliente_id = %s", (cliente_id,)).fetchone()[0]

def registrar_pedido(cliente_id, pedido, pool_directorio):
    region = region_de(cliente_id, pool_directorio)
    with POOLS[region].connection() as conn:            # escritura en la región propietaria del cliente
        conn.execute("INSERT INTO pedidos (cliente_id, datos) VALUES (%s, %s)", (cliente_id, pedido))
```

**Qué representa:** el patrón *home region*: cada cliente vive en la base de datos de su región (residencia de datos, escrituras sin conflictos); la cadena de conexión con varios hosts y `target_session_attrs=read-write` permite que el pool encuentre el primario tras un failover dentro de la jurisdicción. El directorio se cachea en la aplicación en la práctica.

### 6.2 Replicación lógica bidireccional sin bucles (PostgreSQL 16+)

```sql
-- Región EU
CREATE PUBLICATION pub_eu FOR TABLE preferencias_usuario;
CREATE SUBSCRIPTION sub_desde_us
  CONNECTION 'host=pg-us.erp.example.com dbname=erp user=replicador sslmode=verify-full'
  PUBLICATION pub_us
  WITH (origin = none, copy_data = false);         -- no reenviar lo que llegó de otra región

-- Región US (simétrico)
CREATE PUBLICATION pub_us FOR TABLE preferencias_usuario;
CREATE SUBSCRIPTION sub_desde_eu
  CONNECTION 'host=pg-eu.erp.example.com dbname=erp user=replicador sslmode=verify-full'
  PUBLICATION pub_eu
  WITH (origin = none, copy_data = false);
```

**Qué representa:** un activo–activo mínimo para una tabla de baja conflictividad: `origin = none` evita que los cambios reboten indefinidamente entre regiones. El núcleo de PostgreSQL no resuelve conflictos de forma configurable (una clave duplicada detiene la suscripción hasta intervenir): el diseño debe evitar que la misma fila se modifique en ambas regiones (por ejemplo, claves UUID y cada usuario editado solo desde su región).

### 6.3 Servicios globales con Oracle Global Data Services

```text
GDSCTL> add gdspool -gdspool erp_pool
GDSCTL> add region -region europa,america
# Añade el primario y sus standbys; el grupo debe estar vacío (no usar antes 'add database'). -region: solo la del primario
GDSCTL> add brokerconfig -connect db-mad:1521/erp_mad -region europa -gdspool erp_pool
GDSCTL> modify database -database erp_fra -gdspool erp_pool -region europa               # región de la standby
GDSCTL> add service -gdspool erp_pool -service erp_rw -role PRIMARY -preferred_all
GDSCTL> add service -gdspool erp_pool -service erp_ro -role PHYSICAL_STANDBY -preferred_all -lag 30 -locality LOCAL_ONLY -region_failover
GDSCTL> start service -gdspool erp_pool -service erp_rw,erp_ro
```

**Qué representa:** servicios globales que siguen al rol (el servicio de escritura siempre en el primario, esté donde esté tras un failover) y un servicio de lectura servido por standbys de la región del cliente con un **retraso máximo** aceptable (30 s); si una standby supera el retraso, deja de recibir conexiones. La opción `-failover_primary` solo se admite con el rol `PHYSICAL_STANDBY` y permitiría que el servicio de lectura pasara al primario. Requiere licencia de Active Data Guard o GoldenGate; las opciones exactas dependen de la versión de GDS.

### 6.4 Aurora Global Database: failover y switchover gestionados

```bash
# Switchover planificado (sin pérdida de datos): mover la región primaria
aws rds switchover-global-cluster \
  --global-cluster-identifier erp-global \
  --target-db-cluster-identifier arn:aws:rds:eu-west-1:123456789012:cluster:erp-eu-west-1

# Failover ante pérdida de región (puede perder los datos no replicados)
aws rds failover-global-cluster \
  --global-cluster-identifier erp-global \
  --target-db-cluster-identifier arn:aws:rds:eu-west-1:123456789012:cluster:erp-eu-west-1 \
  --allow-data-loss
```

**Qué representa:** en servicios gestionados, el patrón 1/2 se opera con comandos que coordinan el cambio de rol entre regiones; la distinción explícita entre **switchover** (planificado, sin pérdida) y **failover con pérdida aceptada** refleja la decisión de RPO que el equipo debe tomar conscientemente. Las opciones disponibles dependen de la versión del motor y de la CLI.

### 6.5 Matriz de decisión para una plataforma de comercio global

```text
 Dato                         Patrón                              RPO región   Latencia escritura
 Clientes, pedidos, pagos     3 — home region (UE / EE. UU. / APAC) lag (s)      local
 DR de cada región            1 — standby en otra región de la      lag (s)      —
                                  misma jurisdicción
 Catálogo y precios           2 — maestro en UE + réplicas lectura  lag (s)      remota (rara)
 Inventario de almacenes      3 — propiedad del almacén/región      lag (s)      local
 Saldo de tarjetas regalo     5 — consenso entre 3 regiones         0            RTT a mayoría
 Analítica mundial            DW central vía CDC (datos seudonimizados)
```

**Qué representa:** en la práctica se elige un patrón **por tipo de dato**, no uno para todo el sistema: el consenso global (más caro y lento) se reserva para el dato que realmente necesita escrituras globales con RPO 0.

---

## 7. Multirregión en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Activo–pasivo regional | Streaming + Patroni standby cluster; operadores con réplica en otra región | Data Guard (+ Far Sync), FSFO con observers en varias regiones |
| Lecturas globales | Hot standby; enrutamiento en la aplicación | Active Data Guard + `ADG_REDIRECT_DML` |
| Enrutamiento global | DNS, balanceadores, multi-host + `target_session_attrs` | **Global Data Services** (servicios por región, rol y lag) |
| Escritura particionada por región | Bases de datos por región, Citus, enrutamiento propio | Globally Distributed Database (sharding por lista/compuesto) |
| Activo–activo | Replicación lógica bidireccional (PG 16+ `origin`), productos de terceros | **GoldenGate** con CDR |
| Consenso entre regiones | Sistemas compatibles (YugabyteDB, CockroachDB) | Globally Distributed Database con Raft (23ai) |

---

## 8. Enfoque profesional DBA

- **Partir de los requisitos** (RPO/RTO regional, latencia por región, residencia de datos, presupuesto) y elegir el patrón **por tipo de dato**.
- **Hacer explícito el compromiso** PACELC de cada patrón ante el negocio.
- **Diseñar el failover regional** (árbitro o decisión humana, fencing, runbook) y el **failback**.
- **Eliminar dependencias ocultas** de la región primaria (secretos, IAM, DNS, observabilidad, artefactos).
- **Evitar conflictos por diseño** en multilíder; IDs globales sin coordinación.
- **Respetar la residencia** también en réplicas, backups, logs y DW.
- **Probar periódicamente** switchover y pérdida de región, midiendo RPO y RTO reales.

---

## 9. Consideraciones técnicas

- **RPO 0 entre regiones** implica latencia de commit de al menos un RTT entre regiones.
- **El failover regional automático** requiere un árbitro en una tercera región.
- **La replicación lógica nativa** de PostgreSQL no resuelve conflictos ni replica DDL ni secuencias.
- **GoldenGate, Active Data Guard y GDS** requieren licencias.
- **La región pasiva** debe tener capacidad completa y configuración idéntica.
- **Las transferencias entre regiones** tienen coste y requisitos legales.
- **Los servicios gestionados** simplifican la operación pero limitan topologías.

---

## 10. Resumen conceptual

- Una **arquitectura multirregión** decide dónde se escribe, dónde se lee, cómo se enruta, qué pasa al fallar una región y dónde residen los datos.
- **Patrones**: activo–pasivo, lecturas globales, escritura particionada por región (*home region*), activo–activo multilíder, consenso entre regiones.
- **Dilema**: RPO 0 ⇒ latencia entre regiones; escrituras locales en todas partes ⇒ conflictos o datos particionados; failover automático ⇒ árbitro.
- **Enrutamiento** (DNS, balanceadores, aplicación, GDS), **failover regional** con fencing, **datos globales frente a regionales**, **IDs sin coordinación**.
- Elegir el patrón **por tipo de dato**, controlar costes y cumplimiento, y **probar** switchover, failover y failback.

---

## 11. Referencias y documentación

- [PostgreSQL — CREATE SUBSCRIPTION (origin)](https://www.postgresql.org/docs/current/sql-createsubscription.html)
- [PostgreSQL — Logical Replication: Conflicts](https://www.postgresql.org/docs/current/logical-replication-conflicts.html)
- [Patroni — Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html)
- [Oracle Global Data Services Concepts and Administration Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/gsmug/)
- [Oracle GoldenGate — documentación](https://docs.oracle.com/en/middleware/goldengate/)
- [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [AWS — Disaster recovery of workloads on AWS (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [CockroachDB — Multi-region capabilities overview](https://www.cockroachlabs.com/docs/stable/multiregion-overview)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulo 5 (replicación multilíder)
