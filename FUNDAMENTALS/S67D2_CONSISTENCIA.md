# Semana 67 · Día 2 — Arquitectura avanzada y sistemas distribuidos: Consistencia

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Modelos de consistencia en sistemas replicados y distribuidos, su relación con el aislamiento transaccional y su aplicación a PostgreSQL, Oracle y servicios cloud
> **Tecnologías:** PostgreSQL 14–18 (`synchronous_commit`, `synchronous_standby_names`, réplicas en espera activa, replicación lógica), Oracle Database 19c/23ai (Data Guard: modos de protección, Active Data Guard con `STANDBY_MAX_DATA_DELAY` y redirección de DML, RAC), Aurora y otros servicios como referencia.

---

## 1. Introducción

### 1.1 Definición

En sistemas distribuidos, la **consistencia** describe **qué valores pueden observar los clientes** cuando leen datos que se escriben y replican en varios nodos: si una lectura ve siempre la última escritura confirmada, si dos clientes pueden ver órdenes distintos de los mismos cambios, o si un usuario puede no ver su propia escritura recién hecha. Cada **modelo de consistencia** es un contrato entre el sistema y las aplicaciones sobre esas garantías.

No debe confundirse con la **C de ACID** (que las transacciones respeten las reglas de integridad) ni con el **aislamiento** (qué ven las transacciones concurrentes dentro de un mismo sistema, S66D1), aunque están relacionados.

### 1.2 Propósito

- **Definir** qué puede esperar la aplicación al leer de réplicas o de nodos distintos.
- **Elegir** el equilibrio entre consistencia, latencia y disponibilidad para cada tipo de dato y operación.
- **Evitar errores** sutiles: lecturas obsoletas, escrituras que "desaparecen", órdenes incoherentes, conflictos.

### 1.3 Importancia y contexto

Al añadir réplicas (S44, S47, S61D4) para escalar lecturas o para DR, el sistema deja de ofrecer automáticamente la consistencia de un único servidor. El DBA debe saber qué garantiza cada configuración (síncrona, asíncrona, réplica de lectura) y comunicarlo a los equipos de desarrollo. Esta lección se apoya en el día 1 y prepara la disponibilidad (día 3), con la que mantiene un equilibrio inevitable (CAP/PACELC).

---

## 2. Fundamentos y conceptos

### 2.1 Espectro de modelos de consistencia

De más fuerte a más débil:

| Modelo | Garantía | Coste |
|---|---|---|
| **Linealizabilidad** (consistencia fuerte) | Cada operación parece ocurrir instantáneamente en un punto entre su inicio y su fin; toda lectura ve la escritura más reciente confirmada; un único orden global coherente con el tiempo real | Coordinación en cada operación (líder o consenso); latencia; menor disponibilidad ante particiones |
| **Serializabilidad estricta** | Serializable + linealizable (transacciones) | Spanner, CockroachDB (con matices) |
| **Secuencial** | Todos los nodos ven las operaciones en el mismo orden, respetando el orden de cada cliente (no necesariamente el tiempo real) | Coordinación del orden |
| **Causal** | Las operaciones con relación causa-efecto se ven en ese orden en todas partes; las concurrentes pueden verse en órdenes distintos | Seguimiento de dependencias |
| **Garantías de sesión** | Por cliente: *read-your-writes*, lecturas monótonas, escrituras monótonas, escrituras que siguen a lecturas | Enrutamiento o espera según la sesión |
| **Eventual** | Si dejan de llegar escrituras, todas las réplicas convergen al mismo valor (sin garantía de cuándo) | Mínimo; máxima disponibilidad y latencia baja |

### 2.2 Garantías de sesión

| Garantía | Significado | Problema que evita |
|---|---|---|
| **Read-your-writes** (lee tus escrituras) | Un cliente siempre ve sus propias escrituras confirmadas | El usuario guarda su perfil, recarga la página (lee de una réplica retrasada) y ve los datos antiguos |
| **Lecturas monótonas** | Un cliente nunca ve datos más antiguos que los que ya vio | Refrescar y ver aparecer y desaparecer un comentario (lecturas alternas en réplicas con distinto retraso) |
| **Escrituras monótonas** | Las escrituras de un cliente se aplican en su orden | Actualizaciones aplicadas en orden inverso |
| **Escrituras que siguen a lecturas** | Una escritura basada en una lectura se ordena después de lo leído | Respuesta visible antes que la pregunta |

### 2.3 Consistencia y replicación en sistemas de líder único

| Configuración | Lectura en el primario | Lectura en una réplica | Pérdida de datos ante failover |
|---|---|---|---|
| Replicación **asíncrona** | Fuerte (un solo nodo) | **Eventual** (retraso = lag) | Posible (lo no replicado) |
| Replicación **síncrona** (confirmación de recepción/escritura en la réplica) | Fuerte | **Eventual** aún (la réplica puede no haber **aplicado** el cambio) | Nula (con la configuración adecuada) |
| Síncrona con **aplicación** confirmada (`remote_apply` en PostgreSQL) | Fuerte | Lee tus escrituras tras el commit en las réplicas síncronas | Nula |
| **Almacenamiento compartido** (Aurora, RAC) | Fuerte | Aurora: lag de milisegundos en réplicas; RAC: todas las instancias ven los mismos datos (Cache Fusion) | Nula |

Una idea clave: **síncrona no significa que las réplicas sean consistentes para lectura**; significa que el commit espera hasta cierto punto (recepción, escritura, vaciado a disco o aplicación) en las réplicas.

### 2.4 Consistencia y aislamiento

| Concepto | Ámbito | Pregunta |
|---|---|---|
| **Aislamiento** (read committed, repeatable read, serializable) | Transacciones concurrentes | ¿Qué ve una transacción de las demás en curso? |
| **Consistencia de replicación** (linealizable, causal, eventual) | Copias de los datos | ¿Qué ve un cliente que lee de cualquier copia? |

Un sistema puede ser serializable en el primario y ofrecer consistencia eventual en las réplicas: ambas propiedades deben considerarse juntas.

---

## 3. Arquitectura

### 3.1 Niveles de `synchronous_commit` en PostgreSQL

| Valor | El commit espera a que... | Durabilidad | Lectura en réplicas síncronas tras el commit |
|---|---|---|---|
| `off` | Nada (ni siquiera el vaciado local del WAL) | Puede perder las últimas transacciones confirmadas ante caída local | — |
| `local` | Vaciado del WAL local | Local | Eventual |
| `remote_write` | La réplica síncrona **reciba y escriba** (sin `fsync`) el WAL | Sobrevive a la caída del primario (no a la caída simultánea de la réplica sin `fsync`) | Eventual |
| `on` (por defecto) | La réplica síncrona **vacíe a disco** (`fsync`) el WAL | Sin pérdida ante la caída del primario | Eventual |
| `remote_apply` | La réplica síncrona **aplique** el WAL | Sin pérdida | **Lee tus escrituras** en esas réplicas |

Se combina con `synchronous_standby_names` (`FIRST n (...)` o `ANY n (...)` para quórum) y se puede fijar **por transacción** (`SET LOCAL synchronous_commit = ...`) para aplicar consistencia o durabilidad más estrictas solo donde se necesita.

### 3.2 Oracle Data Guard y Active Data Guard

| Elemento | Efecto sobre la consistencia |
|---|---|
| **Modos de protección** (S48D4): Maximum Performance (ASYNC), Maximum Availability (SYNC/FASTSYNC), Maximum Protection (SYNC, el primario se detiene si no puede replicar) | Durabilidad del commit; no garantiza la lectura consistente en la standby |
| **Active Data Guard** (licencia): standby abierta en lectura con aplicación del redo en tiempo real | Lecturas en la standby con retraso (consistencia eventual) |
| **`STANDBY_MAX_DATA_DELAY`** (sesión en la standby) | Limita el retraso aceptable para las consultas: con `0` (y SYNC), la consulta solo se ejecuta si la standby está al día; si se supera, error `ORA-03172` |
| **`ALTER SESSION SYNC WITH PRIMARY`** | La sesión espera a que la standby se sincronice con el primario antes de continuar |
| **Redirección de DML** (`ADG_REDIRECT_DML`, 19c+) | Escrituras ocasionales en la standby que se redirigen al primario y cuyo resultado la sesión puede ver (lee tus escrituras) |
| **RAC** | Consistencia fuerte entre instancias de la misma base de datos (memoria coherente mediante Cache Fusion) |

### 3.3 Patrones de lectura en aplicaciones con réplicas

| Patrón | Funcionamiento | Garantía |
|---|---|---|
| **Todo al primario** | Lecturas y escrituras en el primario | Fuerte; no escala lecturas |
| **Lecturas tolerantes al retraso a réplicas** | Informes, búsquedas, listados | Eventual |
| **Pegajosidad tras escribir** (*sticky*) | Tras una escritura, la sesión lee del primario durante N segundos | Lee tus escrituras (aproximada) |
| **Lectura condicionada por posición** | La aplicación guarda el LSN/SCN de su última escritura y lee de una réplica solo si ya lo aplicó (si no, espera o lee del primario) | Lee tus escrituras y lecturas monótonas (exacta) |
| **Réplica por sesión fija** | Una sesión siempre lee de la misma réplica | Lecturas monótonas |
| **`remote_apply` en escrituras críticas** | El commit vuelve cuando la réplica ya aplicó | Lee tus escrituras inmediata en esa réplica (latencia del commit mayor) |

### 3.4 Sistemas multilíder y sin líder

| Mecanismo | Descripción |
|---|---|
| **Conflictos** | Dos nodos aceptan escrituras concurrentes sobre los mismos datos |
| **Last-write-wins (LWW)** | Gana la escritura con la marca temporal más alta: simple, pero **pierde datos** y depende de relojes (día 1) |
| **Resolución en la aplicación / reglas** | Funciones de resolución específicas (GoldenGate CDR, replicación lógica con manejadores) |
| **CRDT** | Tipos de datos que convergen automáticamente (contadores, conjuntos) |
| **Evitar conflictos** | Cada fila tiene un "propietario" (región) y solo se escribe allí |
| **Quórum (W + R > N)** | En sistemas sin líder: si las escrituras se confirman en W réplicas y las lecturas consultan R, con W + R > N cada lectura incluye al menos una réplica con la última escritura (no garantiza linealizabilidad por sí solo) |

---

## 4. Funcionamiento interno

### 4.1 Por qué una réplica síncrona puede devolver datos antiguos

```text
 t0  Cliente → primario: COMMIT
 t1  Primario envía el WAL a la réplica; la réplica lo recibe y vacía a disco (synchronous_commit = on)
 t2  Primario responde "COMMIT OK" al cliente
 t3  Cliente → réplica: SELECT  ← la réplica aún no ha APLICADO el WAL (startup process ocupado o en conflicto)
     → devuelve el valor anterior
 t4  La réplica aplica el WAL
```

Con `remote_apply`, el primario espera hasta t4 antes de responder, cerrando esa ventana (a costa de mayor latencia y de que un conflicto de aplicación en la réplica retrase los commits del primario).

### 4.2 Lectura condicionada por LSN/SCN

```text
 1. Escritura en el primario → commit → la aplicación obtiene la posición (LSN: pg_current_wal_insert_lsn();
    SCN en Oracle) y la guarda en la sesión del usuario (cookie, caché)
 2. Lectura posterior → elegir una réplica → comprobar pg_last_wal_replay_lsn() >= LSN guardado
      sí → leer en la réplica
      no → esperar brevemente / probar otra réplica / leer del primario
```

Ofrece "lee tus escrituras" exacta sin penalizar todas las escrituras. Algunos controladores y proxies implementan variantes de este patrón; Aurora y otros servicios ofrecen funciones propias de consistencia de lectura en réplicas (por ejemplo, la consistencia de lectura en los clústeres de Aurora Global Database con *write forwarding*).

### 4.3 Consistencia en la replicación lógica

- Los cambios se aplican en el **orden de commit** del origen (transacciones completas): un suscriptor ve estados que existieron en el origen (con retraso).
- Con **varias suscripciones** (varias tablas en suscripciones distintas), el suscriptor puede ver estados que **nunca** existieron juntos en el origen (una tabla más adelantada que otra): las consultas que unen tablas de suscripciones distintas pueden ser incoherentes.
- En replicación bidireccional, sin evitar los conflictos, la consistencia final no está garantizada.

### 4.4 Consistencia en cachés

Las cachés (Redis, cachés de aplicación) son otra copia de los datos: tienen su propio modelo de consistencia (invalidación, TTL). Errores habituales: invalidar la caché antes del commit (una lectura concurrente recarga el valor antiguo), cachés que no se invalidan tras actualizaciones masivas. Estrategias: invalidar tras el commit, eventos de cambio (CDC/outbox) que invalidan, TTL cortos para datos sensibles a la consistencia.

---

## 5. Conceptos técnicos importantes

### 5.1 Elegir la consistencia por tipo de dato

| Dato / operación | Consistencia necesaria | Configuración |
|---|---|---|
| Saldos, pagos, inventario reservado | Fuerte (primario, serializable o bloqueo adecuado) | Escrituras y lecturas de control en el primario; replicación síncrona para durabilidad |
| Perfil del usuario tras editarlo | Lee tus escrituras | Pegajosidad, LSN, `remote_apply` |
| Catálogo de productos, contenidos | Eventual (segundos aceptables) | Réplicas, cachés |
| Informes y analítica | Eventual (minutos/horas) | Réplicas, DW |
| Contadores de visitas, *likes* | Eventual, incluso aproximada | Agregación asíncrona, CRDT |
| Datos regulatorios / auditoría | Fuerte y duradera | Primario, síncrona, inmutabilidad |

### 5.2 Pruebas de consistencia

- Pruebas de **lee tus escrituras**: escribir y leer inmediatamente a través del camino real de la aplicación (pooler, balanceador, réplicas) bajo carga.
- Pruebas de **failover**: escrituras confirmadas antes del fallo, ¿existen después? (S52D3: pérdida de datos medida).
- Herramientas de verificación de sistemas distribuidos (por ejemplo, **Jepsen**) han encontrado violaciones de consistencia en numerosas bases de datos; sus informes son una referencia valiosa al evaluar sistemas.

### 5.3 Comunicación con los equipos de desarrollo

El DBA debe documentar, para cada base de datos:

- Qué endpoints/servicios existen (escritura, lectura) y su garantía de consistencia.
- El retraso típico y máximo esperado de las réplicas (con métricas visibles, S60).
- Qué ocurre en un failover (pérdida de datos posible o no, reconexión).
- Qué patrones usar para "lee tus escrituras".

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Enrutar todas las lecturas a réplicas sin analizar | Usuarios que no ven sus cambios; decisiones con datos obsoletos |
| Creer que "síncrona" implica lecturas actualizadas en la réplica | Lecturas obsoletas inesperadas |
| Resolver conflictos con la hora del sistema | Pérdida silenciosa de escrituras |
| Validaciones de negocio (por ejemplo, saldo disponible) sobre réplicas | Decisiones incorrectas (sobreventa, descubiertos) |
| Cachés invalidadas antes del commit | Valores antiguos persistentes |
| Uniones de tablas replicadas por suscripciones distintas | Resultados que nunca existieron en el origen |

---

## 6. Ejemplos ilustrativos

### 6.1 Consistencia por transacción en PostgreSQL

```sql
-- postgresql.conf del primario: dos réplicas síncronas por quórum
-- synchronous_standby_names = 'ANY 1 (db02, db03)'

-- Operación crítica: la réplica debe haberla APLICADO antes de confirmar al cliente
BEGIN;
SET LOCAL synchronous_commit = remote_apply;
UPDATE perfiles SET direccion = 'Calle Mayor 1' WHERE usuario_id = 77;
COMMIT;

-- Registro de eventos poco crítico: sin esperar a las réplicas ni al disco
BEGIN;
SET LOCAL synchronous_commit = off;
INSERT INTO eventos_navegacion (usuario_id, pagina, momento) VALUES (77, '/perfil', now());
COMMIT;
```

**Qué representa:** la consistencia y la durabilidad se ajustan **por transacción**: el cambio de perfil será visible inmediatamente en la réplica síncrona que lo confirme (lee tus escrituras para lecturas enrutadas a ella), mientras que el evento de navegación prioriza la latencia. Con `ANY 1`, solo se garantiza en **una** de las réplicas: las lecturas posteriores deben ir a esa o comprobar la posición.

### 6.2 Lectura condicionada por LSN en la aplicación (Python)

```python
import psycopg

def guardar_perfil(primario: psycopg.Connection, usuario_id: int, direccion: str) -> str:
    with primario.transaction():
        primario.execute("UPDATE perfiles SET direccion = %s WHERE usuario_id = %s", (direccion, usuario_id))
    return primario.execute("SELECT pg_current_wal_insert_lsn()::text").fetchone()[0]   # posición tras el commit

def leer_perfil(replicas: list[psycopg.Connection], primario: psycopg.Connection,
                usuario_id: int, lsn_minimo: str | None):
    for r in replicas:
        if lsn_minimo is None or r.execute(
                "SELECT pg_last_wal_replay_lsn() >= %s::pg_lsn", (lsn_minimo,)).fetchone()[0]:
            return r.execute("SELECT * FROM perfiles WHERE usuario_id = %s", (usuario_id,)).fetchone()
    return primario.execute("SELECT * FROM perfiles WHERE usuario_id = %s", (usuario_id,)).fetchone()
```

**Qué representa:** "lee tus escrituras" exacta: la sesión del usuario guarda el LSN de su última escritura; las lecturas usan una réplica solo si ya ha aplicado esa posición y, si ninguna lo ha hecho, el primario. (Simplificación: en producción se usan pools, timeouts y un número máximo de comprobaciones.)

### 6.3 Active Data Guard: límite de retraso para consultas

```sql
-- En una sesión conectada a la standby de lectura (Active Data Guard)
ALTER SESSION SET STANDBY_MAX_DATA_DELAY = 5;       -- aceptar como máximo 5 s de retraso
SELECT saldo FROM cuentas WHERE id = 42;            -- ORA-03172 si la standby lleva más de 5 s de retraso

ALTER SESSION SET STANDBY_MAX_DATA_DELAY = 0;       -- solo datos al día (requiere transporte SYNC)
ALTER SESSION SYNC WITH PRIMARY;                    -- esperar a estar sincronizado con el primario
```

**Qué representa:** Oracle permite declarar, por sesión, cuánto retraso es aceptable para las consultas en la standby, convirtiendo la consistencia eventual en "acotada" o fuerte para las sesiones que lo requieren. Requiere la licencia de Active Data Guard.

### 6.4 Detectar el retraso antes de enrutar lecturas

```sql
-- PostgreSQL, en la réplica: segundos desde la última transacción aplicada (0 o NULL si no hay actividad)
SELECT CASE WHEN pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn() THEN 0
            ELSE EXTRACT(EPOCH FROM now() - pg_last_xact_replay_timestamp()) END AS retraso_s;

-- Oracle, en la standby
SELECT name, value, time_computed FROM v$dataguard_stats WHERE name IN ('apply lag', 'transport lag');
```

**Qué representa:** comprobaciones que un balanceador (por ejemplo, HAProxy con la API de Patroni y su parámetro de lag máximo, S46D3) o la aplicación usan para no enviar lecturas a réplicas demasiado retrasadas (consistencia eventual acotada).

### 6.5 Conflicto en replicación multilíder con LWW (lo que se pierde)

```text
 Región A (10:00:00.120, reloj atrasado 300 ms):  UPDATE stock SET cantidad = 5  WHERE id = 1
 Región B (10:00:00.200, reloj correcto):          UPDATE stock SET cantidad = 7  WHERE id = 1
 Resolución last-write-wins por marca temporal: gana B (0.200 > 0.120)... aunque en tiempo real A ocurrió después (10:00:00.420)
 Resultado: la actualización de A se pierde sin error.
```

**Qué representa:** por qué la resolución de conflictos por reloj es peligrosa; las alternativas son evitar los conflictos (cada dato se escribe en una sola región), resolverlos con lógica de negocio o usar estructuras que convergen (CRDT).

---

## 7. Consistencia en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Consistencia en el primario | Fuerte (un nodo) | Fuerte; también entre instancias de RAC |
| Durabilidad configurable del commit | `synchronous_commit` (off/local/remote_write/on/**remote_apply**), por transacción | Modos de protección de Data Guard; `COMMIT WRITE` (NOWAIT/BATCH) |
| Lecturas en réplicas | Eventual; comparación de LSN | Eventual; **`STANDBY_MAX_DATA_DELAY`**, `SYNC WITH PRIMARY` (ADG) |
| Escrituras desde réplicas | No (salvo herramientas externas) | Redirección de DML (ADG) |
| Quórum de réplicas síncronas | `ANY n (...)` | Varias standbys SYNC / *far sync* |
| Multilíder | Replicación lógica bidireccional (conflictos) | GoldenGate con resolución de conflictos |
| Orden | LSN | SCN |

---

## 8. Enfoque profesional DBA

- **Distinguir** consistencia de replicación, aislamiento y la C de ACID.
- **Documentar** las garantías de cada endpoint (primario, réplicas) y el retraso esperado.
- **Elegir por tipo de dato**: fuerte donde el negocio lo exige, eventual donde se tolera.
- **Ofrecer patrones** de "lee tus escrituras" (pegajosidad, LSN/SCN, `remote_apply`, `STANDBY_MAX_DATA_DELAY`).
- **Evitar conflictos** en arquitecturas multilíder en lugar de resolverlos por reloj.
- **Probar** la consistencia real (lecturas tras escrituras, failovers) bajo carga.

---

## 9. Consideraciones técnicas

- **"Síncrona"** no garantiza que la réplica haya aplicado el cambio (salvo `remote_apply`).
- **`remote_apply`** aumenta la latencia del commit y acopla el primario a la aplicación en la réplica.
- **`ANY n`** garantiza en algunas réplicas, no en todas.
- **Las réplicas con conflictos de consultas** (hot standby) pueden retrasar la aplicación.
- **La replicación lógica con varias suscripciones** puede mostrar estados nunca existentes en el origen.
- **Active Data Guard** y su redirección de DML requieren licencia.

---

## 10. Resumen conceptual

- La **consistencia** define qué pueden observar los clientes al leer datos replicados: **linealizable**, **secuencial**, **causal**, **garantías de sesión** (*read-your-writes*, lecturas monótonas...), **eventual**.
- Distinta del **aislamiento** y de la **C de ACID**, pero complementaria.
- En **líder único**: el primario es fuerte; las réplicas son **eventuales** salvo mecanismos explícitos (`remote_apply`, comparación de **LSN/SCN**, `STANDBY_MAX_DATA_DELAY`).
- En **multilíder/sin líder**: **conflictos** (LWW peligroso, CRDT, evitar conflictos) y **quórums** (W + R > N).
- Diseño: **consistencia por tipo de dato**, patrones de enrutamiento de lecturas, cachés invalidadas tras el commit, documentación y pruebas.

---

## 11. Referencias y documentación

- [PostgreSQL — WAL Configuration: synchronous_commit](https://www.postgresql.org/docs/current/runtime-config-wal.html#GUC-SYNCHRONOUS-COMMIT)
- [PostgreSQL — Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)
- [PostgreSQL — Hot Standby (query conflicts)](https://www.postgresql.org/docs/current/hot-standby.html)
- [Oracle Data Guard Concepts and Administration — Active Data Guard (STANDBY_MAX_DATA_DELAY, DML redirection)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulos 5 (replicación) y 9 (consistencia y consenso)
- Herlihy, M. y Wing, J. *Linearizability: A Correctness Condition for Concurrent Objects* (ACM TOPLAS, 1990)
- Terry, D. et al. *Session Guarantees for Weakly Consistent Replicated Data* (1994)
- [Jepsen — Análisis de consistencia de sistemas distribuidos](https://jepsen.io/analyses)
