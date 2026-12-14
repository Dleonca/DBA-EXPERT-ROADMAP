# Semana 50 · Día 1 — Alta disponibilidad empresarial: PostgreSQL HA

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Arquitecturas de alta disponibilidad para PostgreSQL
> **Tecnologías:** PostgreSQL 16/17/18 y herramientas del ecosistema (Patroni, etcd, HAProxy, PgBouncer, pgBackRest, operadores de Kubernetes). Las herramientas externas evolucionan con independencia de PostgreSQL: contrastar con su documentación.

---

## 1. Introducción

### 1.1 Definición

La **alta disponibilidad (HA)** de PostgreSQL es la capacidad de mantener el servicio de base de datos **operativo y con los datos protegidos** frente a fallos de componentes (servidor, almacenamiento, red, proceso, centro de datos) y durante el mantenimiento planificado, dentro de unos objetivos de **RTO** y **RPO** acordados.

PostgreSQL proporciona las **piezas** (replicación física y lógica, promoción, `pg_rewind`, slots, replicación síncrona, archivado de WAL), pero **no** un gestor de clúster integrado como Oracle Clusterware. Una arquitectura HA de PostgreSQL es, por tanto, una **composición** de PostgreSQL con herramientas externas.

### 1.2 Propósito

Integrar lo estudiado en las semanas 40–46 en una visión de **arquitectura empresarial**: qué capas componen una solución HA, qué opciones existen para cada una, cómo se combinan según los requisitos y cómo se opera la solución a lo largo de su vida (mantenimiento, actualizaciones, pruebas, observabilidad).

### 1.3 Importancia y contexto

Esta semana completa la alta disponibilidad de PostgreSQL: hoy la arquitectura global; después el **balanceo** (día 2), el **pooling con PgBouncer** (día 3), la **automatización del failover** de extremo a extremo (día 4) y la **replicación geográfica** (día 5). Es el equivalente PostgreSQL de las semanas 47–49 de Oracle (Data Guard, Broker, RAC).

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de disponibilidad

| Disponibilidad | Indisponibilidad máxima anual | Indisponibilidad mensual |
|---|---|---|
| 99 % | ~3,65 días | ~7,3 h |
| 99,9 % | ~8,8 h | ~43,8 min |
| 99,95 % | ~4,4 h | ~21,9 min |
| 99,99 % | ~52,6 min | ~4,4 min |
| 99,999 % | ~5,3 min | ~26 s |

Cada "nueve" adicional multiplica el coste y la complejidad. Un failover automático de 30–60 s varias veces al año es compatible con 99,99 %, pero no con 99,999 % sin medidas adicionales (aplicaciones resilientes, mantenimiento sin interrupción).

### 2.2 Qué protege cada mecanismo

| Amenaza | Mecanismo PostgreSQL / ecosistema |
|---|---|
| Caída del proceso PostgreSQL | Reinicio automático (systemd, Patroni) + recuperación tras caída |
| Caída del servidor | Réplica física + failover automático (Patroni) |
| Pérdida del almacenamiento del primario | Réplica con almacenamiento independiente |
| Pérdida del centro de datos o región | Réplica en otro sitio (día 5) + backups fuera del sitio |
| Corrupción física | Checksums, réplicas independientes, backups verificados |
| Error lógico (borrado, despliegue erróneo) | **PITR** desde backups + WAL; réplica con retraso |
| Mantenimiento planificado | Switchover, actualizaciones en rolling (menores), replicación lógica (mayores) |
| Ataque / ransomware | Backups inmutables y fuera de línea |

Una arquitectura HA sin **backups** y **PITR** no protege frente a los errores más frecuentes (los humanos): la replicación los replica.

### 2.3 Capas de una solución HA

```text
┌─────────────────────────────────────────────────────────────────────┐
│ 6. Aplicación: reintentos, idempotencia, timeouts, read/write split │
├─────────────────────────────────────────────────────────────────────┤
│ 5. Pooling: PgBouncer (día 3)                                       │
├─────────────────────────────────────────────────────────────────────┤
│ 4. Enrutamiento: HAProxy, VIP, DNS, libpq multi-host (día 2)        │
├─────────────────────────────────────────────────────────────────────┤
│ 3. Gestión del clúster y failover: Patroni (+ DCS: etcd)            │
├─────────────────────────────────────────────────────────────────────┤
│ 2. Replicación: física (streaming, síncrona/asíncrona), lógica      │
├─────────────────────────────────────────────────────────────────────┤
│ 1. Datos y protección: almacenamiento, checksums, backups + WAL     │
│    (pgBackRest/Barman), PITR, retención, copias fuera del sitio     │
└─────────────────────────────────────────────────────────────────────┘
          Transversal: observabilidad, seguridad, procedimientos, pruebas
```

### 2.4 Herramientas de gestión de HA

| Herramienta | Enfoque | Notas |
|---|---|---|
| **Patroni** | Agente por nodo + DCS (etcd, Consul, ZooKeeper, Kubernetes) | La opción más extendida; base de muchos operadores (S46D1) |
| **repmgr** | Herramienta de gestión de replicación con demonio `repmgrd` para failover | Sin DCS de consenso propio: requiere cuidado con el split-brain (testigos, fencing) |
| **pg_auto_failover** | Nodo *monitor* que coordina primario y réplicas | Arquitectura sencilla; el monitor es un componente crítico |
| **Operadores de Kubernetes** (CloudNativePG, Crunchy PGO, Zalando Postgres Operator, StackGres...) | Gestión declarativa del clúster en Kubernetes | Algunos usan Patroni; CloudNativePG implementa su propia lógica usando la API de Kubernetes |
| **Servicios gestionados** (en la nube) | El proveedor gestiona la HA | Menor control; RPO/RTO según el servicio |

La elección depende de la plataforma (VMs, físico, Kubernetes, nube), de las competencias del equipo y de los requisitos.

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura de referencia en un centro de datos

```text
                     Aplicaciones (pools con reintentos)
                                   │
                     VIP (keepalived) o balanceador
                                   │
                   ┌───── HAProxy × 2 ─────┐     :5000 RW   :5001 RO
                   │  chequeos a Patroni   │
                   └───────────┬───────────┘
                               │
            ┌──────────────────┼──────────────────┐
     ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐
     │ pg1         │    │ pg2         │    │ pg3         │
     │ PgBouncer   │    │ PgBouncer   │    │ PgBouncer   │
     │ Patroni     │    │ Patroni     │    │ Patroni     │
     │ PostgreSQL  │───►│ PostgreSQL  │    │ PostgreSQL  │
     │ (primario)  │───►│ (síncrona)  │    │ (asíncrona) │
     └─────────────┘    └─────────────┘    └─────────────┘
            │  etcd × 3 (nodos dedicados o coubicados con disco propio)
            │
     pgBackRest: backups + archivado de WAL → repositorio local + almacenamiento de objetos externo
```

Variantes habituales: PgBouncer en los servidores de aplicación (en lugar de en los nodos de base de datos), o HAProxy delante de PgBouncer.

### 3.2 Decisiones de diseño

| Decisión | Opciones | Criterio |
|---|---|---|
| Número de nodos PostgreSQL | 2, 3 o más | 3 permite mantener una réplica durante un failover o mantenimiento |
| Modo de replicación | Asíncrona / síncrona (estricta o no) | RPO requerido frente a latencia y disponibilidad (S44D4) |
| DCS | etcd, Consul, Kubernetes | Plataforma y competencias; siempre con quórum (3/5) y, entre dos sitios, tercera ubicación |
| Enrutamiento | HAProxy, VIP, DNS, multi-host | Plataforma de red, tipos de cliente |
| Pooling | PgBouncer (dónde), pools de la aplicación | Número de conexiones, modelo de la aplicación |
| Backups | pgBackRest, Barman, WAL-G | Tamaño, retención, repositorios, cifrado |
| Topología geográfica | Un sitio / dos sitios / multirregión | RTO/RPO ante desastre del sitio (día 5) |

### 3.3 Dimensionamiento

- Las réplicas candidatas a primario deben tener **los mismos recursos** que el primario.
- Con N nodos, la capacidad tras un fallo es de N−1 nodos: si las réplicas sirven lecturas, el resto debe absorber la carga.
- `pg_wal` y el almacenamiento deben dimensionarse para la retención de WAL de los slots y para picos de generación de WAL.

---

## 4. Funcionamiento interno: ciclo de vida de la arquitectura

### 4.1 Operación normal

- El primario atiende escrituras; las réplicas, lecturas (según el diseño).
- Patroni renueva el liderazgo; HAProxy enruta según la API.
- Backups y archivado de WAL continuos; verificación periódica (S41D4).
- Supervisión de retraso, slots, conexiones, espacio, estado del DCS.

### 4.2 Fallos

| Fallo | Respuesta |
|---|---|
| Réplica caída | Sin impacto en escrituras (si no es la síncrona única con modo estricto); Patroni la reincorpora |
| Primario caído | Failover automático (S46D4, día 4) |
| Un miembro del DCS caído | Sin impacto (quórum mantenido) |
| Mayoría del DCS caída | Primario degradado (salvo `failsafe_mode`): indisponibilidad de escritura |
| HAProxy caído | El otro asume la VIP |
| Pérdida del sitio | Procedimiento de DR (día 5) |

### 4.3 Mantenimiento planificado

| Tarea | Procedimiento |
|---|---|
| Parámetros | `patronictl edit-config` + recarga o reinicio coordinado |
| Parches del sistema operativo | Nodo a nodo: réplicas primero, switchover, antiguo primario |
| **Versión menor** de PostgreSQL (17.2 → 17.3) | Igual: réplicas primero, switchover, último nodo; interrupción ≈ switchover |
| **Versión mayor** (16 → 17) | `pg_upgrade` (con parada, minimizable con `--link`/`--clone`), o **replicación lógica** hacia un nuevo clúster con corte breve (S45D4), o herramientas que combinan `pg_createsubscriber` y `pg_upgrade` |
| Ampliar recursos | Nodo a nodo con switchover |
| Mantenimiento del DCS | Miembro a miembro, manteniendo quórum |

### 4.4 Pruebas

La disponibilidad se demuestra probando: switchover, failover bajo carga, aislamiento de red, pérdida de quórum del DCS, caída de HAProxy, restauración de backups y PITR, procedimiento de DR. Las pruebas periódicas convierten la arquitectura en un sistema **conocido** (tiempos reales, comportamientos, procedimientos).

---

## 5. Conceptos técnicos importantes

### 5.1 RTO y RPO por escenario

| Escenario | RPO típico | RTO típico |
|---|---|---|
| Caída del primario, réplica síncrona | 0 | 30–60 s (failover automático) |
| Caída del primario, solo réplicas asíncronas | Segundos (retraso de envío) | 30–60 s |
| Pérdida del sitio, réplica remota asíncrona | Segundos a minutos | Minutos (decisión + promoción) |
| Error lógico | Hasta el instante previo al error (PITR) | Horas (restauración + WAL) o minutos con réplica con retraso |
| Pérdida total sin réplicas | Último WAL archivado | Restauración completa |

### 5.2 Observabilidad

| Área | Métricas / fuentes |
|---|---|
| Rol y estado | API de Patroni, `patronictl list`, `pg_is_in_recovery()` |
| Replicación | `pg_stat_replication`, retraso en bytes y tiempo, slots (S44D3, S44D5) |
| DCS | Salud de etcd, líder, latencia de `fsync` |
| Enrutamiento | Estado de backends en HAProxy (exactamente un primario) |
| Pooling | `SHOW POOLS`/`SHOW STATS` de PgBouncer (día 3) |
| Recursos | CPU, memoria, E/S, espacio de `pg_wal` y datos |
| Backups | Último backup correcto, archivado de WAL (`pg_stat_archiver`) |
| Aplicación | Errores de conexión, latencia de commit |

Herramientas habituales: Prometheus con `postgres_exporter`, exportadores de Patroni/etcd/HAProxy/PgBouncer, Grafana, sistemas de alertas.

### 5.3 Seguridad

- TLS en todas las conexiones (clientes, replicación, API de Patroni, etcd).
- Roles con mínimo privilegio (replicación, monitorización, backups).
- Secretos fuera de los archivos de configuración (gestores de secretos).
- Segmentación de red: puertos de replicación, API y DCS accesibles solo entre nodos y desde administración.

### 5.4 Errores frecuentes de diseño

| Error | Consecuencia |
|---|---|
| Confiar en la replicación como backup | Los errores lógicos y el ransomware se replican |
| DCS de 2 miembros o en un solo sitio | Sin consenso real o sin failover ante pérdida del sitio |
| Réplica síncrona única con modo estricto | Escrituras bloqueadas si cae |
| Réplicas con menos recursos que el primario | El nuevo primario no soporta la carga |
| Aplicaciones sin reintentos | Cada failover se convierte en un incidente de aplicación |
| Sin pruebas | Comportamiento desconocido en el incidente real |
| Componentes sin redundancia (un HAProxy, un PgBouncer central) | Nuevos puntos únicos de fallo |

---

## 6. Ejemplos ilustrativos

### 6.1 Vista global del clúster

```bash
patronictl -c /etc/patroni/patroni.yml list
etcdctl endpoint health --cluster -w table
echo "show servers state" | socat stdio /run/haproxy/admin.sock | awk '{print $2, $4, $6}'
psql -h pg1 -p 6432 -U pgbouncer_admin pgbouncer -c "SHOW POOLS;"
pgbackrest --stanza=pg-erp info
```

**Qué representa:** una comprobación de todas las capas: gestor del clúster, consenso, enrutamiento, pooling y backups. Automatizada, constituye el "panel de salud" de la arquitectura.

### 6.2 Actualización de versión menor en rolling

```bash
# 1. Réplicas (una a una): instalar binarios nuevos y reiniciar a través de Patroni
patronictl -c /etc/patroni/patroni.yml restart pg-erp pg3 --force
patronictl -c /etc/patroni/patroni.yml restart pg-erp pg2 --force
# 2. Switchover al nodo ya actualizado
patronictl -c /etc/patroni/patroni.yml switchover pg-erp --leader pg1 --candidate pg2 --force
# 3. Actualizar y reiniciar el antiguo primario
patronictl -c /etc/patroni/patroni.yml restart pg-erp pg1 --force
patronictl -c /etc/patroni/patroni.yml list     # comprobar versión y estado
```

**Qué representa:** la única interrupción de escrituras es el switchover (segundos). Las notas de la versión menor pueden incluir pasos adicionales (por ejemplo, reindexaciones) que deben revisarse.

### 6.3 Opciones para una actualización de versión mayor

| Método | Parada | Complejidad | Notas |
|---|---|---|---|
| `pg_dump`/`pg_restore` | Larga (proporcional al tamaño) | Baja | Bases de datos pequeñas |
| `pg_upgrade --link` / `--clone` | Minutos | Media | En un clúster Patroni: actualizar el primario y reconstruir réplicas (o `rsync` según la documentación de `pg_upgrade`) |
| Replicación lógica a un clúster nuevo | Segundos a minutos (corte) | Alta | Requiere identidad de réplica, sincronizar secuencias, coordinar DDL (S45D4) |
| `pg_createsubscriber` (PG 17+) + `pg_upgrade` | Corte breve | Alta | Evita la copia inicial de datos |

### 6.4 Matriz de pruebas (extracto)

```text
Prueba                                  Frecuencia   Resultado esperado              Último resultado
--------------------------------------  -----------  ------------------------------  -------------------
Switchover planificado                  Mensual      < 10 s sin errores de app       2026-12-02: 6 s OK
Apagado abrupto del primario            Trimestral   Failover < 60 s, RPO 0 (sync)   2026-11-14: 41 s OK
Aislamiento de red del primario         Semestral    Degradación, 1 solo primario    2026-09-20: OK
Pérdida de 2/3 miembros etcd            Semestral    Primario degradado, sin split   2026-09-20: OK
Restauración PITR en entorno aislado    Mensual      RTO < 2 h                       2026-12-10: 1h21 OK
DR: promoción en el sitio secundario    Anual        RTO < 30 min, RPO < 1 min       2026-06-05: 22 min OK
```

**Qué representa:** un registro que convierte la disponibilidad en evidencia medible y revisable.

---

## 7. Comparación con Oracle Database

| Capa | PostgreSQL | Oracle |
|---|---|---|
| Replicación física | Streaming replication | Data Guard (Redo Transport + Redo Apply) |
| Gestión del clúster / failover | Patroni + etcd (externos) | Data Guard Broker + Fast-Start Failover (integrados) |
| HA local activo-activo | No nativo | RAC |
| Enrutamiento | HAProxy, VIP, multi-host | SCAN, servicios por rol, FAN |
| Pooling | PgBouncer (externo) | Pools en el cliente (UCP), DRCP en el servidor |
| Continuidad de la aplicación | Reintentos en la aplicación | Application Continuity, Transaction Guard |
| Backups | pgBackRest/Barman/WAL-G + `pg_basebackup` | RMAN |
| Coste | Software libre; coste en integración y operación | Licencias (EE, RAC, ADG); herramientas integradas |

---

## 8. Enfoque profesional DBA

- **Partir de RTO/RPO por escenario** (no solo "que no se caiga") y diseñar cada capa para cumplirlos.
- **Componer la solución** con herramientas maduras y bien soportadas, evitando combinaciones caseras.
- **Eliminar puntos únicos de fallo** en todas las capas (DCS, HAProxy, PgBouncer, red).
- **Integrar backups, PITR y copias fuera del sitio** como parte inseparable de la HA.
- **Planificar el mantenimiento** (menores en rolling, mayores con el método adecuado).
- **Observar todas las capas** con métricas y alertas coherentes.
- **Probar periódicamente** y documentar resultados y procedimientos.
- **Exigir aplicaciones resilientes**: reintentos, idempotencia, timeouts.

---

## 9. Consideraciones técnicas

- **PostgreSQL no incluye gestor de clúster**: la HA depende de herramientas externas y de su correcta integración.
- **Más componentes = más superficie de fallo y de operación**; cada uno debe ser redundante y supervisado.
- **El failover tiene un coste**: interrupción de segundos, posible pérdida en modo asíncrono, reconexiones.
- **Las versiones mayores** no pueden actualizarse en rolling con replicación física.
- **Kubernetes** añade capacidades (declaratividad, automatización) y complejidad (almacenamiento persistente, redes).
- **Las herramientas** (Patroni, repmgr, operadores) tienen ciclos de vida propios y cambios de comportamiento entre versiones.

---

## 10. Resumen conceptual

- La HA de PostgreSQL es una **composición** de capas: datos y backups, replicación, gestión del clúster, enrutamiento, pooling y aplicación.
- Cada amenaza requiere un mecanismo: réplicas para fallos de servidor/almacenamiento, **PITR y backups** para errores lógicos, **réplicas remotas** para desastres.
- **Patroni + etcd** es la opción más extendida para la gestión del clúster; existen alternativas (repmgr, pg_auto_failover, operadores de Kubernetes, servicios gestionados).
- Decisiones clave: número de nodos, modo de replicación, DCS con quórum, enrutamiento, pooling, backups y topología geográfica.
- El **mantenimiento** se hace en rolling para versiones menores y con métodos específicos para mayores.
- **Observabilidad, seguridad y pruebas periódicas** son parte de la arquitectura, no complementos.

---

## 11. Referencias y documentación

- [PostgreSQL — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [PostgreSQL — Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [PostgreSQL — pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
- [Patroni — Documentación](https://patroni.readthedocs.io/en/latest/)
- [repmgr — Documentación](https://www.repmgr.org/docs/current/)
- [pg_auto_failover — Documentación](https://pg-auto-failover.readthedocs.io/)
- [CloudNativePG — Documentación](https://cloudnative-pg.io/documentation/current/)
- [pgBackRest — User Guide](https://pgbackrest.org/user-guide.html)
- [postgres_exporter (Prometheus)](https://github.com/prometheus-community/postgres_exporter)
