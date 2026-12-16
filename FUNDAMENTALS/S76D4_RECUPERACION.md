# Semana 76 · Día 4 — Proyecto final: Recuperación

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de integración (HA PostgreSQL → HA Oracle → Backups → **Recuperación** → Monitoreo → hito de Integración)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica la Etapa IV (recuperación, PITR, pruebas de restauración S52D2, DR S51) a la plataforma construida, con los backups de S76D3 y la HA de S76D1–D2.

---

## 1. Objetivo de la fase

Demostrar que **los datos se pueden recuperar** en cada escenario previsto, dentro del RPO y el RTO comprometidos (S74D1 §6.3), con procedimientos documentados y ensayados:

- **errores lógicos** (borrados o actualizaciones erróneas) de una tabla o un conjunto de filas;
- **pérdida o corrupción** de una base de datos completa;
- **ransomware** (recuperación desde copias inmutables en un entorno limpio);
- **desastre regional** cuando la recuperación depende de backups (ERP y DWH en Barcelona).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E4.1 | **Catálogo de escenarios de recuperación** | Escenario, sistemas, método preferente, alternativa, RPO/RTO objetivo |
| E4.2 | **Runbooks de recuperación** | Pasos exactos por motor y escenario, con autorización y verificación |
| E4.3 | **Entorno de recuperación** | Servidores o capacidad reservada para restauraciones aisladas (incluido el entorno limpio para ransomware) |
| E4.4 | **Resultados de las pruebas de restauración** | Tiempos medidos frente a RTO, RPO obtenido, incidencias |
| E4.5 | **Programa de pruebas periódicas** | Calendario mensual/trimestral/anual (S52D2) |
| E4.6 | **Ajustes derivados** | Cambios en backups, capacidad o procedimientos por los resultados |

---

## 3. Método paso a paso

### Paso 1 — Catalogar los escenarios y elegir el método

| Escenario | PostgreSQL | Oracle |
|---|---|---|
| Error lógico reciente (minutos/horas) en pocas filas | Réplica retrasada (S76D1) o PITR en una instancia aparte y copia de las filas | Flashback Query/Table (dentro del *undo*), `RECOVER TABLE` de RMAN |
| Error lógico más antiguo | PITR en una instancia aparte desde los backups | `RECOVER TABLE` o restauración en una instancia auxiliar |
| Pérdida de la base de datos (corrupción, borrado del clúster) | Restauración completa + WAL (PITR al último momento) | Restauración completa + archivados; Flashback Database si procede |
| Ransomware | Restauración desde el repositorio inmutable en infraestructura limpia | Ídem desde la copia inmutable de Barcelona |
| Región (con dependencia de backups) | — (cubierto por los standby clusters) | ERP y DWH: restauración en Barcelona |

### Paso 2 — Preparar el entorno de recuperación

- Capacidad reservada para restaurar sin tocar producción (instancias que se crean con la automatización, S75D5; servidores de pruebas en Barcelona para Oracle).
- **Entorno limpio** para ransomware: cuenta o red aisladas, imágenes verificadas, credenciales nuevas.
- Herramientas instaladas y acceso a las claves de cifrado (keystore de TDE, claves del repositorio) por un procedimiento controlado.

### Paso 3 — Redactar los runbooks

Cada runbook: disparador, autorización, datos que hay que registrar (hora del error, RPO aceptado), pasos con comandos exactos, verificación técnica y de negocio, vuelta a la normalidad, comunicación.

### Paso 4 — Ejecutar las pruebas y medir

Para cada escenario representativo: tiempo total (desde la decisión hasta los datos disponibles), RPO obtenido y desviaciones; comparar con los objetivos.

### Paso 5 — Ajustar y programar

Corregir lo que no cumple (más paralelismo, más capacidad, cambio de método) y establecer el calendario de pruebas periódicas con evidencias (S72D2).

---

## 4. Plantillas

### 4.1 Registro de prueba de recuperación

```text
Prueba:            [ID] — [escenario] — [sistema]
Fecha / entorno:   [..]
Punto objetivo:    [fecha y hora / LSN / SCN]
Método:            [réplica retrasada / PITR / RECOVER TABLE / restauración completa ...]
Tiempos:           decisión → inicio [min] · restauración [h] · recuperación de logs [min] · verificación [min] · total [h]
RPO obtenido:      [diferencia entre el punto objetivo y el punto recuperado]
Verificación:      técnica [..] · negocio [..]
Objetivo RTO/RPO:  [..] → Cumple / No cumple
Incidencias y acciones: [..]
```

---

## 5. Catálogo de escenarios de Grupo Veltara (E4.1, extracto)

| ID | Escenario | Sistema | Método preferente | Alternativa | Objetivo |
|---|---|---|---|---|---|
| RC-01 | Borrado masivo erróneo en las últimas 4 h | clientes, pedidos, fidelización | Réplica retrasada en UE-2 | PITR en instancia aparte | Datos recuperados < 1 h |
| RC-02 | Actualización errónea detectada a los 3 días | catálogo | PITR en instancia aparte + copia de filas | Recarga desde staging | < 2 h |
| RC-03 | Pérdida completa de un clúster PostgreSQL (los tres nodos) | cualquiera | Restauración desde `repo1` + WAL | Promoción del standby cluster de UE-2 | RPO < 1 min, RTO < 1 h |
| RC-04 | Ransomware en la cuenta de producción de la nube | todas las bases de datos PostgreSQL | Restauración desde `repo2` inmutable en cuenta limpia | — | RTO < 8 h (por prioridades) |
| RC-05 | Borrado de filas de proveedores en el ERP | ERP | Flashback Query / `RECOVER TABLE` | Restauración auxiliar | < 2 h |
| RC-06 | Pérdida de Madrid: ERP restaurado en Barcelona | ERP | Restauración RMAN + archivados copiados a Barcelona | — | RPO ≤ 5 min, RTO ≤ 8 h |
| RC-07 | Pérdida del DWH | DWH | Restauración RMAN en CPD2 o Barcelona | Recarga desde fuentes | RTO ≤ 24 h |
| RC-08 | Corrupción de bloques en TAR | TAR | Reparación automática de bloques desde la standby / `RECOVER ... BLOCK` | Failover a CPD2 | Sin interrupción / minutos |

---

## 6. Ejemplo resuelto

### 6.1 RC-01: recuperación de filas desde la réplica retrasada (PostgreSQL)

```sql
-- 10:42 UTC: un proceso de limpieza borró por error 18 230 socios de fidelización de Portugal (hora del error: 10:31)
-- En la réplica retrasada de UE-2 (aplica el WAL con 4 h de retraso: su estado es el de ~06:42)
SELECT pg_wal_replay_pause();                                   -- detener la aplicación antes de que llegue al error
SELECT pg_is_wal_replay_paused(), pg_last_xact_replay_timestamp();   -- true, ~06:42 → anterior al error

-- Extraer las filas afectadas (la réplica es de solo lectura)
\copy (SELECT * FROM fidelizacion.socios WHERE pais = 'PT') TO '/restore/socios_pt_0642.csv' WITH (FORMAT csv, HEADER)
-- Los movimientos no se borraron (la clave ajena no tiene borrado en cascada): siguen en el primario

SELECT pg_wal_replay_resume();                                  -- reanudar cuando la extracción termine
```

```sql
-- En el primario: cargar en staging y reinsertar solo lo que falta, sin pisar cambios posteriores al borrado
\copy staging.socios_pt FROM '/restore/socios_pt_0642.csv' WITH (FORMAT csv, HEADER)
INSERT INTO fidelizacion.socios
SELECT s.* FROM staging.socios_pt s
WHERE  NOT EXISTS (SELECT 1 FROM fidelizacion.socios x WHERE x.socio_id = s.socio_id);
-- Los saldos de los socios reinsertados se recalculan con todos sus movimientos, que siguen en el primario (conciliación con Marketing)
```

**Qué representa:** el método más rápido para un error reciente: la réplica retrasada ya contiene el estado anterior al error, solo hay que pausarla y extraer; la reinserción respeta los cambios legítimos posteriores y se concilia con el negocio. Tiempo medido en el ensayo: 38 minutos desde la decisión hasta los datos restaurados. Las fechas del ejemplo son ilustrativas.

### 6.2 RC-03: restauración completa con PITR (pgBackRest)

```bash
# En una instancia de recuperación creada con la automatización (mismo tamaño, sin conexión con la producción)
pgbackrest --stanza=catalogo-eu --repo=1 \
  --pg1-path=/pgdata/18/data \
  --type=time --target="2027-03-04 10:30:00+00" --target-action=promote \
  --archive-mode=off \
  --process-max=8 --delta restore

pg_ctl -D /pgdata/18/data start
psql -c "SELECT pg_is_in_recovery(), now();"     -- false tras alcanzar el objetivo y promover
```

```text
 Resultado (catálogo, 13 GB): restauración 4 min · reproducción de WAL de 3 días 6 min · verificación 10 min · total 21 min ✔ (RTO 1 h)
 Prueba equivalente estimada para pedidos-eu (265 GB a ~500 MB/s): ~25 min de restauración + reproducción de WAL según el
 tiempo desde el último completo → objetivo < 1 h a confirmar en la oleada 3
```

**Qué representa:** la restauración a un punto exacto en una instancia aislada; `--archive-mode=off` evita que el clúster restaurado archive WAL en el repositorio de producción y genere una línea de tiempo conflictiva. Si se trata de sustituir el clúster de producción, se restaura en los nodos (o se crean nuevos) y Patroni reconstruye las réplicas; si el objetivo es recuperar datos, se copian las filas desde la instancia restaurada.

### 6.3 RC-04: recuperación ante ransomware (procedimiento resumido)

```text
 1. Declarar incidente de seguridad SEV1 (S70D2): contención por el SOC; no reutilizar credenciales ni infraestructura comprometidas
 2. Determinar el último punto limpio (análisis del SOC: inicio de la intrusión, primeras acciones maliciosas)
 3. Crear la cuenta/red limpia con IaC desde el repositorio verificado (S75D5), con credenciales nuevas del gestor de secretos
 4. Restaurar por prioridad de negocio (S74D1): clientes → inventario → pedidos → catálogo → fidelización → TPV
    pgbackrest --repo=2 (inmutable) ... --type=time --target=<último punto limpio> restore
 5. Verificar integridad (amcheck, recuentos, validación de negocio) y ausencia de artefactos maliciosos (funciones, roles, extensiones nuevos)
 6. Reconfigurar endpoints y aplicaciones hacia el entorno limpio; reactivar backups y DR
 7. Registro para el postmortem y para notificaciones regulatorias (S70D5, S72D3)

 Ensayo (preproducción, 5 clústeres de la oleada 2): entorno limpio creado en 1 h 10 min; restauraciones en paralelo 1 h 25 min;
 verificaciones 50 min → total 3 h 25 min ✔ (objetivo 8 h; a revisar cuando se añadan pedidos, clientes e inventario)
```

**Qué representa:** el escenario que justifica la inmutabilidad y la cuenta separada (S76D3): la recuperación no puede depender de nada de lo que el atacante haya podido controlar; el orden de restauración sigue las prioridades del negocio.

### 6.4 RC-05: recuperación de filas en el ERP (Oracle)

```sql
-- Error de hace 40 minutos: comprobar si el undo conserva la imagen anterior
SELECT COUNT(*) FROM erp_app.proveedores AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '45' MINUTE);

-- Reinsertar las filas borradas desde la imagen anterior
INSERT INTO erp_app.proveedores
SELECT * FROM erp_app.proveedores AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '45' MINUTE) p
WHERE  NOT EXISTS (SELECT 1 FROM erp_app.proveedores x WHERE x.proveedor_id = p.proveedor_id);
COMMIT;
```

```text
-- Si el undo ya no cubre el periodo (ORA-01555 / ORA-08180): recuperación de la tabla desde backups con RMAN
RMAN> RECOVER TABLE erp_app.proveedores
        UNTIL TIME "TO_DATE('2027-03-04 09:10:00','YYYY-MM-DD HH24:MI:SS')"
        AUXILIARY DESTINATION '/u02/rman_aux'
        REMAP TABLE erp_app.proveedores:proveedores_rec;
```

**Qué representa:** en Oracle, los errores recientes se resuelven con Flashback Query sin restaurar nada (si `UNDO_RETENTION` y el espacio de *undo* lo permiten); si no, `RECOVER TABLE` crea automáticamente una instancia auxiliar, recupera la tabla al momento indicado y la deja con otro nombre para conciliarla. En un ERP de un fabricante, la reinserción directa de filas debe acordarse con el fabricante o hacerse mediante las funciones de la aplicación, por la integridad entre tablas.

### 6.5 RC-06: ERP restaurado en Barcelona (desastre regional)

```text
RMAN> CONNECT TARGET /  CATALOG rman_cat@catrman_bcn        -- catálogo replicado/accesible desde Barcelona
RMAN> SET DBID 3920114567;
RMAN> STARTUP NOMOUNT;
RMAN> RESTORE SPFILE FROM AUTOBACKUP;  RESTORE CONTROLFILE FROM AUTOBACKUP;
RMAN> ALTER DATABASE MOUNT;
RMAN> CATALOG START WITH '/backup_bcn/erp/' NOPROMPT;        -- copias inmutables y archivados copiados a Barcelona
RMAN> RUN {
        SET NEWNAME FOR DATABASE TO '+DATA_BCN';
        RESTORE DATABASE;
        SWITCH DATAFILE ALL;
        RECOVER DATABASE;                                     -- hasta el último archivado disponible en Barcelona
      }
RMAN> ALTER DATABASE OPEN RESETLOGS;
```

```text
 Resultado del ensayo (copia de 3 TB): restauración 3 h 05 min (8 canales) · recuperación de archivados 35 min ·
 verificación del fabricante y de Finanzas 1 h 10 min · total 4 h 50 min ✔ (RTO 8 h) · RPO: 4 min 20 s ✔ (≤ 5 min)
```

**Qué representa:** el único escenario en el que el ERP depende de los backups (S74D2 §5.3): el ensayo confirma el RTO con margen y el RPO con poco margen (S76D3 §6.6), lo que se vigila con una alerta específica sobre la copia de archivados a Barcelona. El DBID y las rutas son ilustrativos.

### 6.6 Resultados y programa de pruebas (E4.4, E4.5)

| Escenario | Último resultado | Objetivo | Estado | Periodicidad |
|---|---|---|---|---|
| RC-01 réplica retrasada | 38 min | < 1 h | ✔ | Trimestral |
| RC-02 PITR de filas | 52 min | < 2 h | ✔ | Trimestral |
| RC-03 restauración completa (catálogo) | 21 min | < 1 h | ✔ | Mensual (rotando clústeres) |
| RC-04 ransomware (oleada 2) | 3 h 25 min | < 8 h | ✔ (revisar con oleadas 3–4) | Anual (ejercicio completo) |
| RC-05 ERP filas | 25 min (Flashback) | < 2 h | ✔ | Semestral |
| RC-06 ERP en Barcelona | 4 h 50 min, RPO 4 min 20 s | 8 h / 5 min | ✔ (RPO con poco margen) | Anual |
| RC-07 DWH | 17 h (extrapolado de C-02) | 24 h | ✔ | Anual |
| RC-08 bloques TAR | Reparación automática verificada en preproducción | Sin interrupción | ✔ | Anual |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Escenarios completos | Errores lógicos, pérdida de base de datos, ransomware y desastre regional cubiertos |
| Métodos adecuados | El método más rápido para cada caso, con alternativa |
| Ensayado y medido | Tiempos y RPO reales frente a los objetivos |
| Aislamiento | Restauraciones sin riesgo para producción; entorno limpio para ransomware |
| Runbooks ejecutables | Comandos exactos, autorización y verificación de negocio |
| Programa periódico | Calendario con evidencias |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Restaurar sobre producción para recuperar unas filas | Pérdida de los cambios posteriores |
| Clúster restaurado que archiva en el repositorio de producción | Líneas de tiempo conflictivas, repositorio contaminado |
| Dejar que la réplica retrasada alcance el error | Se pierde la ventaja de la réplica |
| Recuperar en la infraestructura comprometida (ransomware) | Reinfección |
| Claves de cifrado no disponibles en el entorno de recuperación | Backups ilegibles |
| Medir solo la restauración y no la verificación | RTO real subestimado |
| No repetir las pruebas cuando crecen los datos | RTO desactualizados |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S76D5 Monitoreo | Alertas de retraso de archivado, réplica retrasada, backups |
| S76D6 Integración | Recuperación integrada con aplicaciones y CDC |
| S77D2 Pruebas de fallos | Escenarios ejecutados bajo carga y sin aviso |
| S77D3 Auditoría | Evidencias de restauraciones probadas |

---

## 10. Referencias

- PITR en PostgreSQL: S41 · Recuperación con RMAN: S43 · DR: S51 · Pruebas de restauración: S52D2 · Incidentes de seguridad: S70D2
- [pgBackRest — Restore](https://pgbackrest.org/command.html#command-restore)
- [PostgreSQL — Recovery Target settings](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET)
- [Oracle Database Backup and Recovery User's Guide 19c — Recovering Tables and Table Partitions](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database Development Guide 19c — Using Oracle Flashback Technology](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/flashback.html)
