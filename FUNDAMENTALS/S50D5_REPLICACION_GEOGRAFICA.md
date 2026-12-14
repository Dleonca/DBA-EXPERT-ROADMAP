# Semana 50 · Día 5 — Alta disponibilidad empresarial: Replicación geográfica

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Replicación geográfica (multisitio y multirregión) con PostgreSQL
> **Tecnologías:** PostgreSQL 16/17/18, Patroni (standby cluster), pgBackRest, replicación lógica. Las herramientas externas deben contrastarse con su documentación.

---

## 1. Introducción

### 1.1 Definición

La **replicación geográfica** consiste en mantener copias de la base de datos en **ubicaciones físicas distintas** (otro centro de datos, otra región de la nube, otro país) para sobrevivir a la **pérdida completa de un sitio** y, en algunos casos, para acercar los datos a usuarios distribuidos geográficamente.

En PostgreSQL se construye combinando:

- **Replicación física** asíncrona (o síncrona a distancias cortas) hacia un sitio remoto.
- **Clústeres standby** completos en el sitio remoto (por ejemplo, el *standby cluster* de Patroni).
- **Repositorios de backups y WAL** replicados o ubicados fuera del sitio principal.
- **Replicación lógica** para subconjuntos de datos o topologías particulares.

### 1.2 Propósito

- **Recuperación ante desastres (DR):** pérdida del centro de datos o de la región por incendio, inundación, corte eléctrico prolongado, fallo de red regional, incidente del proveedor.
- **Cumplimiento normativo:** requisitos de copias en otra ubicación.
- **Proximidad:** lecturas desde réplicas cercanas a los usuarios.
- **Migraciones** entre centros de datos o hacia/desde la nube.

### 1.3 Importancia y contexto

Las arquitecturas de los días anteriores protegen frente a fallos **dentro** de un sitio. La replicación geográfica añade el último nivel de protección y obliga a enfrentarse a una restricción física: la **latencia** de la distancia. Es también el contexto en el que se aplican las decisiones de la semana 51 (RPO/RTO, planes de DR, backups externos, inmutabilidad, pruebas de DR).

---

## 2. Fundamentos y conceptos

### 2.1 La latencia de la distancia

La luz en fibra recorre aproximadamente **200 km por milisegundo**; con el trazado real de las redes y el equipamiento, la latencia de ida y vuelta (RTT) es mayor que la teórica:

| Distancia aproximada | RTT típico |
|---|---|
| Mismo campus / zonas de disponibilidad de una región | 0,5–2 ms |
| 100 km | 2–5 ms |
| 500–1.000 km (mismo país/continente) | 10–30 ms |
| Intercontinental | 70–200+ ms |

Consecuencias:

- La **replicación síncrona** añade al menos un RTT a cada commit: viable entre zonas cercanas, normalmente **inviable** entre regiones lejanas para cargas OLTP.
- La replicación entre regiones suele ser **asíncrona**: el RPO es el retraso de transporte en el momento del desastre.

### 2.2 Patrones de despliegue

| Patrón | Descripción | RPO / RTO ante pérdida del sitio |
|---|---|---|
| **Activo-pasivo con réplica remota** | Primario y réplicas en el sitio A; réplica(s) en el sitio B | RPO: segundos (asíncrono); RTO: minutos (decisión + promoción + redirección) |
| **Clúster HA en cada sitio** (*standby cluster*) | Clúster Patroni completo en A; clúster standby en B que replica desde A | Igual, pero el sitio B ya tiene alta disponibilidad local tras la promoción |
| **Tres zonas en una región** (síncrono entre zonas) | Nodos en tres zonas de disponibilidad cercanas, con DCS repartido | RPO 0 y failover automático ante pérdida de una zona |
| **Zonas + región remota** | Lo anterior + réplica asíncrona en otra región | Protección frente a zona (automática) y región (manual) |
| **Solo backups remotos** | Backups y WAL en otra región, sin réplica | RPO: último WAL archivado; RTO: horas (restauración) |
| **Activo-activo lógico** | Escrituras en varias regiones con replicación lógica bidireccional | Complejo (conflictos, S45D5); requiere particionar las escrituras o herramientas especializadas |

### 2.3 Failover regional: ¿automático o manual?

| Enfoque | Ventajas | Riesgos |
|---|---|---|
| **Automático** | RTO mínimo | Riesgo de promover por una partición de red entre regiones (split-brain), con el primario aún sirviendo; pérdida de datos asíncrona sin decisión consciente |
| **Manual (o con confirmación humana)** | Decisión informada (¿está realmente perdido el sitio?, ¿cuánto se pierde?) | RTO mayor; depende de personas y procedimientos |

En la práctica, el failover **dentro** de un sitio o región es automático, y el failover **entre regiones** suele ser **manual o semiautomático** (un procedimiento automatizado que una persona autoriza). Si se automatiza, requiere un árbitro en una **tercera ubicación** y cercado fiable del sitio original.

### 2.4 Failback

Tras un failover regional, el sitio original, cuando se recupera, debe **reincorporarse** como réplica del nuevo primario (con `pg_rewind` o reconstrucción) y, si se desea, devolver el rol con un **switchover** planificado (*failback*). El failback es una operación planificada, no urgente, que debe estar igualmente documentada.

---

## 3. Arquitectura y componentes

### 3.1 Standby cluster de Patroni

Patroni permite definir un clúster completo que, en lugar de ser primario, **replica desde otro clúster**:

```text
Sitio A (región principal)                          Sitio B (región DR)
┌──────────────────────────────┐                   ┌───────────────────────────────────┐
│ Clúster Patroni "pg-erp"     │                   │ Clúster Patroni "pg-erp-dr"       │
│  pg1 (primario) ─ pg2, pg3   │                   │  (standby_cluster)                │
│  etcd A (3)                  │── WAL streaming ─►│  pgB1 (standby leader) ─► pgB2    │
│  HAProxy A                   │   (asíncrono)     │  etcd B (3)                       │
└──────────────┬───────────────┘                   │  HAProxy B                         │
               │                                   └───────────────────────────────────┘
               └── pgBackRest: repositorio A + repositorio en almacenamiento de objetos
                   replicado entre regiones (o repositorio B)
```

- El clúster B tiene su propio DCS y su propio líder (**standby leader**), que replica desde el clúster A (por streaming hacia un endpoint del clúster A, o con `restore_command` desde el repositorio de WAL).
- Las demás réplicas del clúster B replican en cascada desde el standby leader.
- Para el DR, se **promueve el clúster B** eliminando la configuración `standby_cluster` (con `patronictl edit-config`): el standby leader pasa a primario y el clúster B queda operativo con su HA local.
- Los dos clústeres tienen **DCS independientes**: no hay consenso entre regiones, por lo que la promoción del clúster B es una **decisión explícita** (protege frente a promociones por particiones de red).

### 3.2 Repositorios de backups y WAL entre regiones

| Opción | Descripción |
|---|---|
| Repositorio en almacenamiento de objetos con **replicación entre regiones** | Backups y WAL disponibles en la región DR |
| **Varios repositorios** en pgBackRest (`repo1` local, `repo2` en otra región) | Copias independientes; archivado a ambos |
| Repositorio en la región DR | Backups/WAL enviados directamente a la región remota |

Además de alimentar el standby cluster (como respaldo del streaming), los repositorios remotos permiten **reconstruir** en la región DR si las réplicas también se perdieran o corrompieran. Con **inmutabilidad** (bloqueo de objetos), protegen frente a ransomware (semana 51).

### 3.3 Red

| Aspecto | Consideración |
|---|---|
| **Ancho de banda** | Debe superar la **tasa de generación de WAL en el pico** (S39D4), más el tráfico de backups y de reconstrucciones |
| **Latencia** | Determina la viabilidad de la sincronía y el retraso mínimo |
| **Cifrado** | TLS en la replicación (`sslmode=verify-full`) y/o túneles cifrados (VPN, enlaces privados) |
| **Redundancia** | Enlaces redundantes entre regiones; supervisión del retraso como indicador de problemas |
| **Coste** | El tráfico entre regiones suele facturarse en la nube |

### 3.4 Enrutamiento global

| Mecanismo | Uso en DR |
|---|---|
| **DNS** con registros actualizados en el procedimiento de DR (TTL bajo) | Habitual: el nombre de la base de datos apunta a la región activa |
| **Balanceadores globales** del proveedor | Redirección entre regiones |
| **Cadenas multi-host** con hosts de ambas regiones y `target_session_attrs=read-write` | El cliente encuentra el primario allá donde esté |
| **Configuración de la aplicación** desplegada en la región DR | Las aplicaciones de la región DR se conectan a su base de datos local |

En un desastre regional, normalmente también hay que activar la **aplicación** en la región DR: la base de datos es una parte del plan de DR completo.

---

## 4. Funcionamiento interno

### 4.1 Operación normal

1. El primario de la región A genera WAL; lo envía a sus réplicas locales (síncronas/asíncronas) y al standby leader de B (asíncrono).
2. El standby leader de B lo aplica y lo reenvía a sus réplicas.
3. El WAL se archiva en el repositorio (y su copia en la otra región).
4. Se supervisa el **retraso entre regiones** (RPO real) y el estado del clúster B.
5. Opcionalmente, las réplicas de B sirven **lecturas** a usuarios cercanos.

### 4.2 Procedimiento de DR (pérdida de la región A)

```text
1. Detección y declaración del desastre (alertas, confirmación de que la región A no es recuperable
   en el RTO, decisión del responsable).
2. Evaluación del RPO: último LSN recibido en B frente al último conocido de A (retraso reciente).
3. Cercado de la región A en lo posible (que no vuelva a aceptar escrituras si se recupera:
   cortar el enrutamiento hacia A, deshabilitar su DNS, no arrancar sus servicios).
4. Promoción del clúster B: eliminar standby_cluster en su configuración dinámica.
   El standby leader se promueve; el clúster B tiene HA local.
5. Redirección: DNS / balanceador global / configuración de la aplicación hacia la región B.
6. Activación de la aplicación en la región B; verificación funcional.
7. Restablecimiento de la protección: backups en B, nuevo destino DR (otra región o A cuando vuelva).
8. Comunicación y registro (pérdida de datos estimada, tiempos).
```

### 4.3 Failback

1. La región A se recupera; su clúster **no** debe arrancar como primario (cercado del paso 3).
2. Se reconstruye A como **standby cluster** de B (con `pg_rewind` si es posible, o reconstrucción desde backup/`pg_basebackup`).
3. Cuando A está al día, se planifica un **switchover** entre clústeres en una ventana: detener escrituras en B, esperar retraso cero, promover A, convertir B en standby cluster, redirigir.

### 4.4 Replicación lógica en escenarios geográficos

| Uso | Descripción |
|---|---|
| **Subconjuntos por región** | Publicar en cada región solo los datos de esa región (filtros de filas, S45D2), por ejemplo, por requisitos de **residencia de datos** |
| **Consolidación** | Varias regiones publican hacia una base de datos central de informes |
| **Migraciones entre regiones/proveedores** | Replicación lógica con corte breve |
| **Activo-activo** | Escrituras en varias regiones con `origin = none` y particionado estricto de escrituras; los conflictos no se resuelven automáticamente (S45D5); existen productos y extensiones de terceros orientados a multimaestro con resolución de conflictos |

---

## 5. Conceptos técnicos importantes

### 5.1 RPO y RTO regionales

| Componente | Determina |
|---|---|
| Retraso de transporte entre regiones | RPO ante pérdida de la región |
| Archivado de WAL hacia el repositorio remoto (`archive_timeout`, streaming de WAL) | RPO si se pierden también las réplicas remotas |
| Tiempo de decisión | Parte (a menudo la mayor) del RTO |
| Promoción del clúster DR | Segundos |
| Redirección (TTL del DNS, despliegue de la aplicación) | Minutos |
| Capacidad de la región DR | Si no está dimensionada, el servicio queda degradado |

El RPO entre regiones debe **medirse** (S44D5) y comunicarse: en un pico de escritura, puede ser mucho mayor que el habitual.

### 5.2 Requisitos no técnicos

- **Residencia y soberanía de datos**: legislación que restringe en qué países pueden almacenarse ciertos datos (condiciona la elección de la región DR y el uso de filtros en replicación lógica).
- **Contratos y SLA** con el proveedor de nube o centro de datos.
- **Personal y acceso**: el equipo debe poder operar en la región DR aunque la región principal (y sus herramientas, bastiones, credenciales) no esté disponible.
- **Dependencias**: servicios de identidad, gestión de secretos, DNS, colas, almacenamiento de archivos de la aplicación también deben existir en la región DR.

### 5.3 Pruebas de DR

| Prueba | Frecuencia orientativa |
|---|---|
| Verificar el retraso y el estado del standby cluster | Continua (supervisión) |
| Restaurar desde el repositorio remoto en la región DR | Mensual/trimestral |
| Simulacro de promoción del clúster DR (en un entorno de pruebas o con aislamiento) | Semestral/anual |
| Switchover regional completo con la aplicación (opera desde la región DR un tiempo) | Anual |
| Failback | Tras cada switchover/failover regional |

Las pruebas de DR se tratan en la semana 51.

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| DCS único repartido entre dos regiones con mayoría en una | Pérdida de esa región = sin quórum en la otra; o promociones por particiones |
| Failover regional automático sin árbitro externo ni cercado | Split-brain entre regiones |
| Región DR sin capacidad suficiente | El servicio no se sostiene tras el failover |
| Repositorio de backups solo en la región principal | Pérdida de backups junto con el sitio |
| Dependencias de la aplicación no replicadas | La base de datos está disponible pero la aplicación no |
| No probar el procedimiento | RTO real desconocido y errores en el momento crítico |
| Olvidar el cercado del sitio original | Al recuperarse, el antiguo primario acepta escrituras |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de un standby cluster en Patroni

```yaml
# Configuración dinámica del clúster de la región DR (pg-erp-dr), en su propio etcd
bootstrap:
  dcs:
    standby_cluster:
      host: pg-erp-primary.region-a.example.local   # endpoint del primario de la región A (p. ej., HAProxy/VIP)
      port: 5432
      primary_slot_name: dr_region_b
      create_replica_methods:
        - pgbackrest
        - basebackup
      restore_command: "pgbackrest --stanza=pg-erp archive-get %f %p"
```

```bash
patronictl -c /etc/patroni/patroni.yml list
```

```text
+ Cluster: pg-erp-dr (7449815220381234567) -------+-----------+----+-----------+
| Member | Host        | Role           | State     | TL | Lag in MB |
+--------+-------------+----------------+-----------+----+-----------+
| pgB1   | 10.20.4.11  | Standby Leader | streaming |  7 |           |
| pgB2   | 10.20.4.12  | Replica        | streaming |  7 |         0 |
+--------+-------------+----------------+-----------+----+-----------+
```

**Qué representa:** el clúster de la región B replica desde la región A a través de un slot (que debe existir en el primario de A, por ejemplo como slot permanente de Patroni) y puede recurrir al repositorio de WAL si el streaming se interrumpe. Mismo identificador de sistema: es una copia física del clúster A.

### 6.2 Supervisar el RPO entre regiones

```sql
-- En el primario de la región A
SELECT application_name, client_addr, state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), flush_lsn)) AS pendiente,
       write_lag, flush_lag, replay_lag
FROM   pg_stat_replication
WHERE  application_name LIKE 'pgB%';
```

```sql
-- En el standby leader de la región B (tabla de latido replicada, S44D5)
SELECT now() - ts AS retraso_region_b FROM dba.heartbeat WHERE id = 1;
```

**Qué representa:** el WAL pendiente de llegar a la región B es la pérdida potencial en un desastre de la región A en ese instante; el latido lo traduce a tiempo.

### 6.3 Promoción del clúster DR

```bash
# En la región B, tras la decisión de activar el DR
patronictl -c /etc/patroni/patroni.yml edit-config pg-erp-dr --force \
  -s 'standby_cluster=null'
patronictl -c /etc/patroni/patroni.yml list
```

```text
+ Cluster: pg-erp-dr (7449815220381234567) -------+-----------+----+-----------+
| Member | Host        | Role           | State     | TL | Lag in MB |
+--------+-------------+----------------+-----------+----+-----------+
| pgB1   | 10.20.4.11  | Leader         | running   |  8 |           |
| pgB2   | 10.20.4.12  | Replica        | streaming |  8 |         0 |
+--------+-------------+----------------+-----------+----+-----------+
```

**Qué representa:** eliminar la sección `standby_cluster` convierte el standby leader en primario (nueva timeline 8); la réplica pgB2 lo sigue. A continuación, se redirige el tráfico (DNS/balanceador global) y se activa la aplicación en la región B. La sintaxis exacta para eliminar la clave puede variar; también puede editarse interactivamente con `patronictl edit-config`.

### 6.4 Archivado a dos repositorios con pgBackRest

```ini
# /etc/pgbackrest/pgbackrest.conf (ilustrativo)
[global]
repo1-type=posix
repo1-path=/backup/pgbackrest
repo1-retention-full=2

repo2-type=s3
repo2-s3-bucket=empresa-pg-backups-region-b
repo2-s3-region=eu-west-3
repo2-s3-endpoint=s3.eu-west-3.amazonaws.com
repo2-path=/pg-erp
repo2-retention-full=4
repo2-cipher-type=aes-256-cbc

archive-async=y
compress-type=zst

[pg-erp]
pg1-path=/pgdata/17/main
```

**Qué representa:** cada segmento de WAL y cada backup se guardan en un repositorio local (restauraciones rápidas) y en un repositorio de almacenamiento de objetos en otra región (DR), cifrado. Las credenciales se gestionan fuera del archivo (variables de entorno o perfiles del proveedor). Los nombres de parámetros deben verificarse en la documentación de pgBackRest de la versión instalada.

### 6.5 Replicación lógica con filtro por región (residencia de datos)

```sql
-- Publicador central
CREATE PUBLICATION pub_clientes_ue
  FOR TABLE crm.clientes WHERE (region_residencia = 'UE'),
            crm.contratos WHERE (region_residencia = 'UE');
```

```sql
-- Suscriptor en la región europea
CREATE SUBSCRIPTION sub_clientes_ue
  CONNECTION 'host=pg-central.example.local dbname=crm user=repl_logica sslmode=verify-full'
  PUBLICATION pub_clientes_ue;
```

**Qué representa:** solo los datos de clientes con residencia en la UE se replican a la región europea (identidad de réplica y columnas del filtro según S45D2). Es una herramienta técnica que debe validarse con los responsables de cumplimiento.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Réplica remota | Streaming asíncrono / standby cluster de Patroni | Data Guard standby remota (ASYNC) |
| Pérdida cero a distancia | Standby síncrono cercano + asíncrono lejano | **Far Sync** (Active Data Guard) |
| Clúster HA en el sitio DR | Standby cluster con réplicas en cascada | Standby RAC; cascada |
| Failover regional automático | No recomendado sin árbitro externo; normalmente manual | Fast-Start Failover con observer en tercer sitio (posible) |
| Lecturas en el sitio remoto | Hot standby | Active Data Guard |
| Subconjuntos por región / activo-activo | Replicación lógica (con sus límites) | GoldenGate |
| Backups en otra región | pgBackRest/Barman/WAL-G con repositorios remotos | RMAN a almacenamiento remoto, Recovery Appliance, Oracle Cloud |

---

## 8. Enfoque profesional DBA

- **Definir RPO/RTO regionales** con el negocio y diseñar la topología en consecuencia.
- **Usar standby clusters** con DCS independientes por región y decidir conscientemente sobre la automatización del failover regional.
- **Mantener backups y WAL en otra región**, cifrados y, si es posible, inmutables.
- **Dimensionar la red** para el pico de WAL y la región DR para la carga completa.
- **Documentar y practicar** el procedimiento de DR y de failback, incluido el **cercado** del sitio original.
- **Supervisar el retraso entre regiones** como RPO real.
- **Coordinar** con aplicaciones, redes, seguridad y cumplimiento (dependencias, DNS, residencia de datos).
- **Probar** periódicamente (restauración remota, promoción, switchover regional).

---

## 9. Consideraciones técnicas

- **La latencia** impide la sincronía entre regiones lejanas para cargas OLTP.
- **El RPO asíncrono** varía con la carga: puede crecer mucho en picos.
- **Un DCS compartido entre dos regiones** sin tercera ubicación no permite failover automático seguro.
- **El cercado** del sitio original es esencial para evitar dos primarios tras su recuperación.
- **El tráfico entre regiones** tiene coste y debe cifrarse.
- **La replicación lógica activo-activo** no resuelve conflictos automáticamente.
- **Las herramientas** (Patroni standby cluster, pgBackRest multirrepositorio) tienen requisitos y sintaxis que dependen de la versión.

---

## 10. Resumen conceptual

- La **replicación geográfica** protege frente a la **pérdida de un sitio** manteniendo copias en otras ubicaciones.
- La **latencia** de la distancia hace que entre regiones lejanas la replicación sea **asíncrona**: el RPO es el retraso en el momento del desastre.
- Patrones: réplica remota, **standby cluster** (clúster HA completo en la región DR), zonas síncronas + región asíncrona, solo backups remotos, activo-activo lógico.
- El **failover regional** suele ser **manual o con confirmación**; requiere evaluar el RPO, **cercar** el sitio original, promover y **redirigir** (DNS, balanceadores, aplicación).
- **Backups y WAL en otra región** (cifrados, inmutables) completan la protección.
- La **replicación lógica** permite subconjuntos por región y migraciones, con sus límites.
- El **failback** y las **pruebas de DR** forman parte del diseño.

---

## 11. Referencias y documentación

- [PostgreSQL — Log-Shipping Standby Servers y Cascading Replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [Patroni — Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html)
- [Patroni — Dynamic Configuration (standby_cluster)](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [pgBackRest — Configuration Reference (múltiples repositorios, cifrado)](https://pgbackrest.org/configuration.html)
- [PostgreSQL — Logical Replication Row Filters](https://www.postgresql.org/docs/current/logical-replication-row-filter.html)
- [PostgreSQL — libpq multiple hosts](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-MULTIPLE-HOSTS)
- [Oracle Data Guard Concepts and Administration — Far Sync](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/) (referencia comparativa)
