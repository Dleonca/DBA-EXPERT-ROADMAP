# Semana 76 · Día 1 — Proyecto final: Alta disponibilidad de PostgreSQL

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de integración (**HA PostgreSQL** → HA Oracle → Backups → Recuperación → Monitoreo → hito de Integración)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Completa lo pendiente según el informe de implementación (S75D6): **DR regional** de PostgreSQL, procedimientos de failover y switchover, réplica retrasada y verificación funcional. Las **pruebas de fallos** formales se ejecutan en **S77D2**.

---

## 1. Objetivo de la fase

Dejar la alta disponibilidad y la recuperación ante desastres de todas las bases de datos PostgreSQL **operativas, documentadas y verificadas** frente a la matriz de resiliencia de S74D2:

- **dentro de la región**: failover automático con quórum (ya construido en S75D1), con su comportamiento verificado y los endpoints siguiendo al primario;
- **entre regiones**: *standby clusters* de Patroni en UE-2 para las bases de datos de UE-1 (y, según el dictamen de C-01, para las de MX-1), con procedimiento de promoción manual;
- **frente a errores lógicos**: réplica retrasada en la región DR;
- **operación**: switchovers planificados, mantenimiento sin parada, runbooks.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E1.1 | **Standby clusters en UE-2** | Uno por clúster de UE-1 (y LATAM si C-01 lo permite), sincronizados |
| E1.2 | **Réplica retrasada** | Miembro con retraso de aplicación de 4 h en la región DR |
| E1.3 | **Endpoints y conexión de aplicaciones** | Comportamiento ante failover validado (pooler, endpoint, reintentos) |
| E1.4 | **Runbooks de HA** | Switchover, failover automático (verificación posterior), promoción regional, failback, uso de la réplica retrasada |
| E1.5 | **Verificación funcional** | Switchover y failover controlados por clúster, con tiempos |
| E1.6 | **Ranuras de replicación lógica para CDC** | Persistencia de los slots tras un failover (preparación para la integración con el DW) |

---

## 3. Método paso a paso

### Paso 1 — Verificar el comportamiento dentro de la región

- `synchronous_mode: quorum` activo y réplicas en estado de quórum (S75D1 §6.3).
- Failover automático: el líder pierde la clave en el DCS → elección → promoción de la réplica con el log más avanzado del quórum (S68D4–D5).
- Endpoint de escritura: comprobación de salud contra la API de Patroni (`/primary` devuelve 200 solo en el líder); el pooler conecta siempre al endpoint, nunca a un nodo concreto.

### Paso 2 — Crear los *standby clusters* en la región DR

- Un clúster Patroni independiente en UE-2, con su propio DCS (S50D5), configurado con `standby_cluster`: su "líder de standby" replica del clúster principal y las demás réplicas de UE-2 replican del líder de standby (cascada, S68D1).
- Fuente de datos inicial y de recuperación ante cortes: el **repositorio de backups** replicado en UE-2 (`restore_command`), además del streaming (S76D3).
- Slot de replicación en el clúster principal para el standby cluster, con `max_slot_wal_keep_size` acotado (S75D1).

### Paso 3 — Añadir la réplica retrasada

- Miembro adicional del standby cluster con `recovery_min_apply_delay = 4h`, marcado para no ser candidato a líder ni recibir tráfico (`nofailover`, `noloadbalance`).
- Uso: ante un borrado masivo o corrupción lógica, pausar la aplicación de WAL y extraer los datos anteriores al error (S76D4).

### Paso 4 — Diseñar y probar la promoción regional

- Decisión **humana** (S68D2 §4.2): no hay failover automático entre regiones; se evita el split-brain ante particiones de red.
- Pasos: confirmar la pérdida de la región, **aislar** el antiguo primario si fuera alcanzable, promover el standby cluster (retirar `standby_cluster` de su configuración), redirigir endpoints y aplicaciones, registrar la pérdida de datos (retraso en el momento del fallo).

### Paso 5 — Preparar los slots lógicos para el CDC

El CDC hacia el DW (S74D2 §5.4) usa slots de replicación lógica; tras un failover, el slot debe existir en el nuevo primario o el conector perderá cambios. Opciones: slots permanentes gestionados por Patroni, o sincronización nativa de slots lógicos con `failover = true` y `sync_replication_slots` (PostgreSQL 17+). Se configura aquí y se verifica de extremo a extremo en el hito de Integración (S76D6).

### Paso 6 — Documentar y verificar

Runbooks con comandos exactos, tiempos medidos en los ensayos y criterios de verificación; actualización de la ficha de servicio (S71D5).

---

## 4. Plantillas

### 4.1 Hoja de resiliencia de un clúster

```text
Clúster:                 pg-<dominio>-<región>
Dentro de la región:     3 nodos (zonas a/b/c), quórum ANY 1, DCS 3 miembros, watchdog
Failover automático:     tiempo medido [s]; pérdida de datos: 0 (quórum)
Endpoint de escritura:   [nombre]; tiempo hasta redirección [s]
Región DR:               standby cluster [nombre] en [región]; retraso medio/máx [s]
Réplica retrasada:       [nombre], retraso [h]
Promoción regional:      runbook [RB-xx]; RTO medido [min]; RPO = retraso en el fallo
Slots lógicos (CDC):     [nombres], persistencia tras failover [mecanismo]
Última verificación:     [fecha, resultado]
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión |
|---|---|
| DR de UE-1 | Standby cluster en UE-2 de **1 nodo** por base de datos (líder de standby) + 1 réplica retrasada solo para pedidos, clientes y fidelización; tras una promoción regional se añaden réplicas con la automatización (S75D5) |
| DR de MX-1 | **Pendiente de C-01** (DPO): diseño preparado como standby clusters en UE-2; alternativa sin transferencia continua: backups en MX-1 con copia en otra zona y RTO ampliado a 8 h |
| Catálogo | El catálogo no contiene datos personales: sus réplicas de lectura en MX-1 y su DR en UE-2 no están afectados por C-01 |
| Endpoints | Balanceador interno por clúster con comprobación `GET /primary` de la API de Patroni (escritura) y `GET /replica?lag=10MB` (lectura) |
| Slots para CDC | Slots lógicos con sincronización nativa (`failover = true`, `sync_replication_slots = on` en las réplicas) y su inclusión en `synchronized_standby_slots`; alternativa si la versión de Patroni lo requiere: slots permanentes declarados en Patroni |
| Failover entre regiones | Manual, por decisión del coordinador del incidente con el responsable de negocio (S70D4) |

---

## 6. Ejemplo resuelto

### 6.1 Configuración del standby cluster en UE-2 (Patroni, `pg-catalogo-eu-dr`)

```yaml
scope: pg-catalogo-eu-dr
name: pg-catalogo-eu-dr-a
etcd3:
  hosts: [10.40.1.5:2379, 10.40.2.5:2379, 10.40.3.5:2379]     # DCS propio de UE-2
  protocol: https
bootstrap:
  dcs:
    standby_cluster:
      host: pg-catalogo-eu-rw.datos.veltara.internal          # endpoint de escritura de UE-1
      port: 5432
      primary_slot_name: dr_ue2
      create_replica_methods: [pgbackrest, basebackup]
      restore_command: 'pgbackrest --stanza=catalogo-eu --repo=2 archive-get %f "%p"'
    postgresql:
      parameters:                                             # mismos parámetros que el clúster principal (S75D1)
        shared_buffers: 16GB
        hot_standby: 'on'
postgresql:
  create_replica_methods: [pgbackrest, basebackup]
  pgbackrest:
    command: pgbackrest --stanza=catalogo-eu --repo=2 --delta restore
    keep_data: true
    no_params: true
  data_dir: /pgdata/18/data
  bin_dir: /usr/pgsql-18/bin
```

```yaml
# En el clúster principal (patronictl edit-config de pg-catalogo-eu): slot permanente para el standby cluster
slots:
  dr_ue2:
    type: physical
```

**Qué representa:** el standby cluster nace desde el repositorio de backups de UE-2 (sin copiar toda la base de datos por la red entre regiones), recibe el WAL por streaming a través del endpoint del primario de UE-1 y, si el streaming se corta, sigue recuperando desde el archivo (`restore_command`); el slot permanente declarado en Patroni existe en cualquier nodo que sea primario en UE-1, de modo que el DR sigue funcionando tras un failover dentro de la región. El repositorio `repo2` se describe en S76D3.

### 6.2 Réplica retrasada en el standby cluster

```yaml
# patroni.yml local del miembro pg-pedidos-eu-dr-retrasada
tags:
  nofailover: true
  noloadbalance: true
  clonefrom: false
postgresql:
  parameters:
    recovery_min_apply_delay: 4h
```

```sql
-- Comprobación del retraso real de aplicación
SELECT now() - pg_last_xact_replay_timestamp() AS retraso_aplicacion,
       pg_is_wal_replay_paused() AS pausada;
```

**Qué representa:** un miembro que recibe el WAL al día pero lo aplica con 4 horas de retraso y que nunca será promovido automáticamente; es la herramienta más rápida para recuperar datos borrados o corrompidos por error en las últimas horas (S68D1 §4.3, S76D4). La forma exacta de fijar parámetros solo en un miembro depende de la versión de Patroni (configuración local frente a dinámica) y debe verificarse.

### 6.3 Switchover planificado y verificación

```bash
patronictl -c /etc/patroni/patroni.yml switchover pg-catalogo-eu --leader pg-catalogo-eu-a --candidate pg-catalogo-eu-b --force
patronictl -c /etc/patroni/patroni.yml list
curl -s -o /dev/null -w '%{http_code}\n' --cacert /etc/patroni/tls/ca.crt https://10.10.2.11:8008/primary   # 200 en el nuevo líder
```

```text
 Verificación del switchover (preproducción con carga de 800 búsquedas/s y 50 escrituras/s)
 Interrupción de escrituras: 6 s · Errores en clientes: 0 (reintentos de la aplicación) · Lecturas: sin interrupción
 Endpoint redirigido en 4 s (intervalo de comprobación de 2 s × 2) · Standby cluster de UE-2 reconectado en 9 s
```

**Qué representa:** el switchover es la operación más frecuente (parches, mantenimiento): debe ser rutinario, medido y sin errores visibles; se verifica que el endpoint, las aplicaciones y el DR siguen al nuevo líder.

### 6.4 Runbook de promoción regional (extracto)

```text
 RB-PG-07 — Promoción del standby cluster en UE-2 (pérdida de la región UE-1)
 Autorización: coordinador del incidente + responsable de negocio del servicio (registrar hora y nombres)
 1. Confirmar la pérdida de UE-1 desde dos fuentes externas (sondas desde MX-1 y desde el CPD; estado del proveedor)
 2. Registrar el último LSN recibido en UE-2 y el retraso estimado (RPO real):
      SELECT pg_last_wal_receive_lsn(), pg_last_xact_replay_timestamp();
 3. Aislar UE-1 si es parcialmente alcanzable: retirar los endpoints de UE-1 del DNS interno; deshabilitar los poolers de UE-1
 4. Promover: patronictl -c /etc/patroni/patroni.yml edit-config pg-catalogo-eu-dr   → eliminar la sección standby_cluster
    (el líder de standby pasa a líder normal; comprobar con patronictl list)
 5. Añadir 2 réplicas en otras zonas de UE-2 con la automatización (Terraform + Ansible, S75D5)
 6. Redirigir: endpoint de escritura del servicio → pg-catalogo-eu-dr; reiniciar los pools de las aplicaciones si cachean DNS
 7. Verificar: transacción de prueba, monitorización, backups hacia repo2 desde el nuevo primario (S76D3)
 8. Comunicar: servicio restablecido en UE-2, pérdida de datos estimada (paso 2)
 Failback (planificado, días después): reconstruir UE-1 como standby cluster de UE-2 → switchover regional en ventana
```

**Qué representa:** la promoción regional es una decisión de negocio ejecutada con un procedimiento preciso: registrar el RPO real, aislar la región perdida para evitar dos primarios, promover, recuperar la redundancia y redirigir (S68D2, S70D4). El failback se planifica como un cambio, no como una urgencia.

### 6.5 Slots lógicos que sobreviven al failover (preparación del CDC)

```sql
-- En el primario: slot lógico para el conector CDC creado con la opción de failover (PostgreSQL 17+)
SELECT pg_create_logical_replication_slot('cdc_dwh', 'pgoutput', false, false, true);   -- último parámetro: failover

-- Configuración (gestionada por Patroni):
--   primario:  synchronized_standby_slots = 'pg_catalogo_eu_b, pg_catalogo_eu_c'
--   réplicas:  sync_replication_slots = on ; hot_standby_feedback = on ; primary_slot_name configurado ; dbname en primary_conninfo
SELECT slot_name, slot_type, failover, synced FROM pg_replication_slots;   -- en una réplica: cdc_dwh con synced = true
```

**Qué representa:** sin esta configuración, un failover dentro de la región haría que el conector de CDC no encontrase su slot en el nuevo primario y obligaría a una resincronización completa del DW; con slots sincronizados, el conector continúa desde la posición confirmada. Los nombres de las réplicas en `synchronized_standby_slots` son los de sus slots físicos; con Patroni, la alternativa es declarar el slot lógico como permanente en su configuración. El comportamiento debe verificarse en el hito de Integración (S76D6).

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Matriz de resiliencia cubierta | Cada clúster con mecanismo para nodo, zona, región y error lógico |
| DR sincronizado | Retraso medio de los standby clusters < 10 s (objetivo de S74D2) |
| Sin dos primarios posibles | Promoción regional manual con aislamiento; quórum y watchdog dentro de la región |
| Endpoints fiables | Redirección medida tras switchover y failover; aplicaciones sin errores persistentes |
| Runbooks ejecutables | Comandos exactos, tiempos medidos, autorización definida |
| CDC preparado | Slots lógicos que sobreviven al failover |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Standby cluster conectado a un nodo concreto en lugar del endpoint | DR detenido tras un failover en la región principal |
| Slot del DR no permanente | El slot desaparece tras un failover; el DR depende solo del archivo |
| Failover regional automático sin árbitro | Riesgo de split-brain (S68D4) |
| Réplica retrasada candidata a líder | Promoción de una réplica con horas de retraso |
| Endpoints basados en DNS con TTL alto | Aplicaciones conectadas al antiguo primario |
| Olvidar los slots lógicos del CDC | Resincronización completa del DW tras cada failover |
| DR sin capacidad ni cuotas en UE-2 | Promoción imposible (S71D3) |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S76D3 Backups | Repositorio `repo2` en UE-2 usado por el standby cluster |
| S76D4 Recuperación | Uso de la réplica retrasada y PITR |
| S76D5 Monitoreo | Alertas de retraso del DR, estado de Patroni, DCS |
| S76D6 Integración | Verificación de extremo a extremo (aplicaciones, CDC, backups tras failover) |
| S77D2 Pruebas de fallos | Pruebas formales de nodo, zona, región y DCS |

---

## 10. Referencias

- Patroni y standby cluster: Etapa IV (S50D5) · Replicación geográfica, multirregión, quórum y consenso: S68D1–S68D5
- [Patroni — Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html)
- [Patroni — REST API (health checks)](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [PostgreSQL — Logical Replication Failover](https://www.postgresql.org/docs/current/logical-replication-failover.html)
- [PostgreSQL — Replication settings (recovery_min_apply_delay, sync_replication_slots)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
