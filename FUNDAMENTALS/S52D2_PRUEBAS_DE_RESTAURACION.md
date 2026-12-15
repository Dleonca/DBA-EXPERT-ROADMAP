# Semana 52 · Día 2 — Alta disponibilidad empresarial y recuperación: Pruebas de restauración

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Pruebas de restauración (diseño de un programa de pruebas)
> **Motores:** PostgreSQL (16/17/18) con pgBackRest/`pg_restore`, y Oracle Database (19c/23ai) con RMAN.

---

## 1. Introducción

### 1.1 Definición

Una **prueba de restauración** es la ejecución controlada de una **recuperación real** de datos a partir de los backups existentes, en un entorno adecuado, con el fin de **demostrar** que la recuperación es posible, **medir** cuánto tarda y **verificar** que el resultado es correcto.

En la semana 41 (S41D4) se estudiaron los **niveles de validación** de una restauración (integridad del backup, continuidad del WAL, restaurabilidad, integridad de datos, completitud lógica, funcionalidad, tiempo). Este tema se centra en el **programa** de pruebas: qué tipos de restauración probar, con qué cobertura y frecuencia, cómo automatizarlas, cómo tratar las bases de datos muy grandes y cómo gestionar sus resultados.

### 1.2 Propósito

- Asegurar que **cada tipo de recuperación** que el negocio puede necesitar ha sido probado: base de datos completa, punto en el tiempo, objeto concreto, en otro servidor, en otro sitio.
- Garantizar que **todas** las bases de datos relevantes se prueban con una frecuencia acorde a su criticidad.
- Obtener **RTA reales** por tipo de restauración para el capacity planning y el plan de DR.
- Detectar regresiones (cambios que rompen la recuperabilidad) con rapidez.

### 1.3 Importancia y contexto

La auditoría (día 1) comprueba si existe **evidencia** de recuperabilidad; las pruebas de restauración la **generan**. Un programa maduro no depende de pruebas manuales esporádicas, sino de un proceso **sistemático**, en gran parte **automatizado**, cuyos resultados se revisan como cualquier otro indicador operativo.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de restauración a probar

| Tipo | Necesidad que cubre | PostgreSQL | Oracle |
|---|---|---|---|
| **Completa al último punto** | Pérdida del servidor/almacenamiento | pgBackRest/Barman `restore` + recuperación hasta el final del WAL | `RESTORE DATABASE` + `RECOVER DATABASE` |
| **Punto en el tiempo (PITR)** | Error lógico, corrupción | `--type=time/lsn/xid/name` | `SET UNTIL` + `RESETLOGS`, Flashback Database |
| **De un objeto concreto** | Borrado o modificación de una tabla | PITR en auxiliar + `pg_dump -t`; `pg_restore -t`/`-L` desde dump lógico | `RECOVER TABLE`, Flashback Table/Query, TSPITR |
| **De una base de datos dentro del clúster** | Una aplicación afectada en un clúster compartido | Restauración selectiva de bases de datos (por ejemplo, `--db-include` de pgBackRest) en auxiliar | PDB PITR, `RESTORE PLUGGABLE DATABASE` |
| **De un archivo o bloque** | Corrupción localizada | Reconstruir réplica / restaurar clúster | `RESTORE DATAFILE`, block media recovery |
| **En otro servidor / sitio** | DR, clonación | Restauración en host nuevo desde el repositorio externo | RMAN con DBID y autobackup en host nuevo, `DUPLICATE` |
| **Desde copia inmutable / fuera de línea** | Ransomware | Repositorio protegido, entorno limpio | Destino inmutable, entorno limpio |
| **Lógica en otra versión** | Migración, portabilidad | `pg_dump` + `pg_restore` en versión superior | Data Pump |
| **Del control file / configuración** | Pérdida de metadatos | Configuración desde el backup de archivos | `RESTORE CONTROLFILE/SPFILE FROM AUTOBACKUP` |

Un programa completo prueba **todos** los tipos que el DRP contempla, no solo la restauración completa.

### 2.2 Cobertura y frecuencia

| Criterio | Ejemplo de política |
|---|---|
| Tier 0–1 | Restauración completa con PITR **mensual** de cada base de datos; restauración de objeto trimestral; DR anual |
| Tier 2 | Restauración completa **trimestral** (rotando) |
| Tier 3 | Restauración **semestral** por muestreo |
| Tras cambios relevantes | Nueva versión mayor, cambio de herramienta de backup, cambio de repositorio, migración: prueba inmediata |
| Rotación | Cada ciclo prueba un backup distinto (no siempre el más reciente) y un punto de PITR distinto |

### 2.3 Profundidad de la verificación

| Nivel | Comprobaciones | Coste |
|---|---|---|
| Básico | El servidor arranca y alcanza la consistencia; consulta simple | Bajo |
| Estructural | `pg_amcheck` / `VALIDATE CHECK LOGICAL`, checksums | Medio |
| Lógico | Recuentos y huellas de tablas críticas frente a referencias | Medio |
| Funcional | Pruebas de la aplicación contra la base de datos restaurada | Alto |

Las pruebas automáticas frecuentes suelen aplicar los niveles básico, estructural y lógico; las funcionales, en pruebas periódicas con participación de los equipos de aplicación.

---

## 3. Arquitectura: plataforma de pruebas de restauración

### 3.1 Componentes

```text
┌──────────────────────── Orquestador (CI/CD, Rundeck, Ansible, cron) ────────────────────────┐
│ Calendario y selección (sistema, backup, punto de PITR, tipo de prueba)                       │
└───────────────┬──────────────────────────────────────────────────────────────────┬───────────┘
                │ provisiona (IaC)                                                  │ informa
                ▼                                                                   ▼
┌──────────────────────────────┐   lectura   ┌──────────────────────┐     ┌──────────────────────┐
│ Entorno aislado de pruebas   │◄────────────│ Repositorios de       │     │ Registro de resultados│
│  - red sin acceso a prod     │             │ backup (local/externo/│     │  (base de datos,      │
│  - credenciales de solo      │             │  inmutable)           │     │   panel, alertas)     │
│    lectura sobre repositorios│             └──────────────────────┘     └──────────────────────┘
│  - PostgreSQL / Oracle con   │
│    las mismas versiones      │
│  - verificaciones automáticas│
└──────────────────────────────┘
          └─ destrucción segura al terminar
```

### 3.2 Requisitos del entorno

| Requisito | Motivo |
|---|---|
| **Aislamiento de red** | Evitar efectos sobre producción (archivado, replicación, integraciones, correos) |
| **Mismas versiones** (binarios, parches, extensiones, collations) | Resultados representativos |
| **Capacidad suficiente** | Medir RTA comparables con un escenario real (o documentar la diferencia) |
| **Acceso de solo lectura** al repositorio | No poner en riesgo los backups |
| **Claves de cifrado** accesibles por el procedimiento de DR | Probar también su disponibilidad |
| **Protección de datos** | Los datos restaurados son reales: cifrado, acceso restringido, borrado seguro |
| **Efímero** | Se crea y destruye por prueba, evitando entornos olvidados con datos reales |

### 3.3 Bases de datos muy grandes

Restaurar decenas de terabytes con frecuencia puede ser inviable. Estrategias:

| Estrategia | Descripción | Qué demuestra / qué no |
|---|---|---|
| **Restauración completa menos frecuente** | Trimestral o semestral, con medición precisa del RTA | Todo, con menor frecuencia |
| **Restauración parcial** | Solo algunas bases de datos (pgBackRest `--db-include`), tablespaces (Oracle) o PDBs | Recuperabilidad de esas partes y del mecanismo; no el RTA completo |
| **Validación sin restaurar** | `pgbackrest verify`, `RESTORE ... VALIDATE` | Integridad y legibilidad de los backups; no la recuperación |
| **Restauraciones sobre snapshots/clones** del almacenamiento | Rápidas | Válidas solo si los snapshots son independientes de producción |
| **Restauración en el sitio DR** aprovechando la infraestructura de DR | Realista | Coordinación con el uso del sitio DR |
| **Extrapolación** | Medir throughput en restauraciones parciales y estimar el total | Aproximación documentada |

---

## 4. Funcionamiento interno: ejecución de una prueba automatizada

### 4.1 Pasos

1. **Seleccionar** sistema, backup (por ejemplo, aleatorio dentro de la retención) y punto de PITR.
2. **Provisionar** el entorno aislado con la versión adecuada.
3. **Restaurar** registrando la hora de inicio y fin de cada fase (obtención, restauración, aplicación de logs, apertura).
4. **Neutralizar efectos externos** (archivado desactivado, suscripciones y trabajos deshabilitados).
5. **Verificar** (estructural, lógico, opcionalmente funcional).
6. **Medir** RTA total y por fase; calcular el **RPA** de la prueba (último dato presente frente al objetivo).
7. **Registrar** resultados y evidencias (logs, informes, versiones).
8. **Destruir** el entorno y los datos de forma segura.
9. **Alertar** si la prueba falla o si el RTA supera el umbral.

### 4.2 Referencias para la verificación lógica

Para comparar el resultado con lo esperado, se necesitan **referencias** del origen:

- Recuentos y huellas de tablas críticas capturados periódicamente en producción y almacenados (por ejemplo, en una tabla de referencia que también se respalda, S41D4).
- Marcas de tiempo de una **tabla de latido**: tras un PITR a las T, la última marca debe estar justo antes de T.
- Totales de negocio (saldos, número de pedidos por día) que deben coincidir.

### 4.3 Gestión de resultados

| Resultado | Acción |
|---|---|
| Éxito dentro de objetivos | Registrar evidencia |
| Éxito con RTA por encima del objetivo | Hallazgo: analizar fases (repositorio lento, WAL acumulado, capacidad) |
| Fallo de restauración | **Incidente**: la recuperabilidad está comprometida; investigar inmediatamente |
| Verificación fallida (corrupción, datos ausentes) | Incidente: revisar origen, backups anteriores, configuración |
| Prueba no ejecutada | Fallo del programa: alerta |

---

## 5. Conceptos técnicos importantes

### 5.1 Fallos que solo una restauración real revela

| Fallo | Por qué no lo detectan otras comprobaciones |
|---|---|
| Clave de cifrado no disponible en el procedimiento de DR | El backup se verifica íntegro, pero no se puede descifrar sin la clave |
| Extensión o versión de binario no instalada en el entorno de recuperación | El backup es correcto, pero el servidor no arranca |
| Tablespaces con rutas inexistentes | Se descubre al restaurar |
| Huecos de WAL/redo en un rango concreto | Solo aparecen al aplicar ese rango |
| Collation distinta en el sistema de destino | Índices sobre texto inconsistentes tras restaurar |
| Tiempo de obtención desde clases de archivo | Solo se ve al pedir los objetos |
| Pasos implícitos en el runbook | Los descubre quien ejecuta la prueba |
| Permisos del repositorio insuficientes desde el entorno de DR | Las credenciales de DR no estaban probadas |

### 5.2 Restauración selectiva en PostgreSQL

- Un backup físico se restaura como clúster completo, pero algunas herramientas permiten restaurar **solo ciertas bases de datos** (las demás quedan vacías/no utilizables), reduciendo tiempo y espacio en pruebas y recuperaciones de una sola aplicación (por ejemplo, `--db-include` en pgBackRest).
- Para objetos concretos, la vía habitual sigue siendo PITR en un auxiliar + extracción (S41D2), o un backup lógico si existe.

### 5.3 Restauraciones de prueba en Oracle

| Prueba | Técnica |
|---|---|
| Restauración completa en otro host | RMAN con DBID, autobackup, `SET NEWNAME` (S51D5) |
| Clon para pruebas desde backups | `DUPLICATE ... FROM BACKUP` (o `BACKUP LOCATION` sin conexión al objetivo) |
| Recuperación de tabla | `RECOVER TABLE ... AUXILIARY DESTINATION ... REMAP TABLE` (S43D4) |
| Validación sin restaurar | `RESTORE DATABASE VALIDATE`, `RESTORE ... PREVIEW` |
| Prueba funcional con datos actuales | Snapshot standby (S47D2) |

### 5.4 Protección de los datos en las pruebas

- Los entornos de prueba contienen **datos de producción**: aplicar los mismos controles de acceso, cifrado y auditoría.
- Destruir los datos al terminar (y verificar la destrucción).
- Si las pruebas funcionales requieren usuarios de otros equipos, considerar el **enmascaramiento** posterior a la restauración (sin alterar la medición del RTA de la restauración en sí).

---

## 6. Ejemplos ilustrativos

### 6.1 Registro de resultados de pruebas

```sql
-- Tabla en la base de datos de gestión del equipo DBA (no en los sistemas probados)
CREATE TABLE dr.pruebas_restauracion (
    id               bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sistema          text        NOT NULL,
    motor            text        NOT NULL,       -- 'postgresql' | 'oracle'
    tipo_prueba      text        NOT NULL,       -- 'completa', 'pitr', 'objeto', 'otro_host', 'inmutable'
    backup_usado     text,
    objetivo_pitr    timestamptz,
    inicio           timestamptz NOT NULL,
    fin              timestamptz,
    rta_min          numeric GENERATED ALWAYS AS (EXTRACT(EPOCH FROM (fin - inicio)) / 60) STORED,
    rpa_seg          numeric,
    verificacion     text,                       -- 'OK' | 'FALLO' | detalle
    resultado        text        NOT NULL,       -- 'EXITO' | 'EXITO_FUERA_OBJETIVO' | 'FALLO'
    evidencia_url    text,
    observaciones    text
);

-- Sistemas tier 0–1 sin prueba exitosa en los últimos 35 días
SELECT s.sistema
FROM   dr.inventario s
WHERE  s.tier IN (0, 1)
  AND  NOT EXISTS (SELECT 1 FROM dr.pruebas_restauracion p
                   WHERE p.sistema = s.sistema AND p.resultado LIKE 'EXITO%'
                     AND p.inicio > now() - interval '35 days');
```

**Qué representa:** las pruebas se registran como datos estructurados; una consulta detecta los sistemas críticos sin prueba reciente (incumplimiento del programa), lo que también sirve de evidencia para la auditoría (día 1).

### 6.2 Restauración selectiva de una base de datos con pgBackRest

```bash
# Restaurar solo la base de datos "erp" del clúster (las demás no serán utilizables)
pgbackrest --stanza=pg-main --repo=2 --pg1-path=/restore/pg-main \
           --db-include=erp \
           --type=time --target="2026-12-14 23:00:00+00" --target-action=promote \
           --archive-mode=off restore
pg_ctl -D /restore/pg-main -o "-p 5499 -c listen_addresses=localhost" -w start
psql -p 5499 -d erp -c "SELECT count(*) FROM ventas.pedidos WHERE fecha < '2026-12-15';"
```

**Qué representa:** una prueba (o recuperación real) más rápida en un clúster con varias bases de datos grandes, limitada a la de interés. El comportamiento y las restricciones de `--db-include` deben consultarse en la documentación de la versión.

### 6.3 Restauración lógica de un objeto desde un dump (PostgreSQL)

```bash
createdb -p 5499 -T template0 prueba_objeto
pg_restore -p 5499 -d prueba_objeto -L <(pg_restore -l erp_2026-12-14.dump | grep -E ' ventas (pedidos|pedidos_)') \
           --exit-on-error erp_2026-12-14.dump
psql -p 5499 -d prueba_objeto -c "SELECT count(*) FROM ventas.pedidos;"
```

**Qué representa:** comprobar periódicamente que los backups lógicos (si forman parte de la estrategia) permiten recuperar objetos concretos (S40D2). La selección con `grep` es ilustrativa.

### 6.4 Clon de prueba desde backups con RMAN (sin conexión a la base de datos de origen)

```text
-- Instancia auxiliar en NOMOUNT con un pfile mínimo (DB_NAME=ORCLTST), en un servidor aislado
rman auxiliary /

RMAN> DUPLICATE DATABASE ORCL DBID 2847561930 TO ORCLTST
        UNTIL TIME "TO_DATE('2026-12-14 23:00:00','YYYY-MM-DD HH24:MI:SS')"
        BACKUP LOCATION '/mnt/backups_orcl'
        NOFILENAMECHECK;
```

**Qué representa:** una base de datos nueva (con nuevo DBID) creada solo a partir de los backups disponibles en una ubicación, sin conectarse a producción ni al catálogo: verifica que los backups son autosuficientes y permite pruebas funcionales. Los backups cifrados requieren las claves o contraseñas correspondientes.

### 6.5 Recuperación de tabla como prueba trimestral (Oracle)

```text
RMAN> RECOVER TABLE ventas.pedidos
        UNTIL TIME "SYSDATE - 2"
        AUXILIARY DESTINATION '/u09/aux_test'
        REMAP TABLE ventas.pedidos:pedidos_prueba_rest
        DATAPUMP DESTINATION '/u09/dp_test'
        NOTABLEIMPORT
        DUMP FILE 'pedidos_prueba.dmp';
```

**Qué representa:** se verifica el mecanismo completo de recuperación de una tabla (instancia auxiliar, restauración parcial, Data Pump) generando solo el archivo de exportación (`NOTABLEIMPORT`), sin tocar la base de datos de producción. Se mide el tiempo y se comprueba el contenido del archivo importándolo en un entorno de pruebas.

### 6.6 Panel de seguimiento (resumen)

```text
Pruebas de restauración — diciembre 2026
Sistema   Motor       Tier  Última prueba  Tipo        RTA (min)  Objetivo  Resultado
--------  ----------  ----  -------------  ----------  ---------  --------  ----------------------
pg-erp    PostgreSQL  1     2026-12-10     PITR        81         120       ÉXITO
FACT      Oracle      1     2026-12-03     otro host   142        120       ÉXITO FUERA DE OBJETIVO
pg-crm    PostgreSQL  1     2026-10-28     completa    44         120       ⚠ SIN PRUEBA EN 35 DÍAS
BI        Oracle      2     2026-11-20     completa    63         480       ÉXITO
```

**Qué representa:** visibilidad inmediata de cumplimiento del programa y de los sistemas que requieren acción (FACT fuera de objetivo, pg-crm sin prueba reciente).

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Restauración completa | pgBackRest/Barman `restore` | RMAN `RESTORE`/`RECOVER` |
| PITR de prueba | Objetivos `time`/`lsn`/`xid`/`name` | `SET UNTIL`, Flashback Database |
| Restauración parcial | Bases de datos seleccionadas (según herramienta) en un clúster | Tablespace, datafile, PDB, tabla (`RECOVER TABLE`) |
| Clon desde backups | Restauración en otro host | `DUPLICATE ... BACKUP LOCATION` |
| Validación sin restaurar | `pgbackrest verify`, `pg_verifybackup` | `RESTORE ... VALIDATE`, `PREVIEW` |
| Prueba funcional sin restaurar | Réplica / restauración | Snapshot standby |

---

## 8. Enfoque profesional DBA

- **Diseñar un programa** que cubra todos los tipos de restauración del DRP, con frecuencia por tier.
- **Automatizar** las pruebas repetibles en entornos aislados y efímeros.
- **Rotar** backups y puntos de PITR probados.
- **Verificar** en profundidad (estructural y lógica) y medir RTA/RPA por fase.
- **Tratar los fallos de prueba como incidentes** y los RTA fuera de objetivo como hallazgos.
- **Abordar las bases de datos muy grandes** con estrategias específicas y documentadas.
- **Proteger los datos** de los entornos de prueba y destruirlos al terminar.
- **Registrar resultados** de forma estructurada para la auditoría y la mejora.

---

## 9. Consideraciones técnicas

- **Probar solo el backup más reciente** no garantiza los anteriores (retención).
- **Un entorno de prueba con menos recursos** subestima la capacidad real: documentar el factor.
- **Las restauraciones parciales** no demuestran el RTA completo.
- **La validación sin restaurar** no sustituye a la restauración.
- **Los entornos no aislados** pueden contaminar producción (archivado, integraciones).
- **Las herramientas y opciones** (restauración selectiva, `DUPLICATE` desde ubicación) varían entre versiones.

---

## 10. Resumen conceptual

- Un **programa de pruebas de restauración** demuestra de forma sistemática que cada tipo de recuperación necesaria funciona y mide su duración.
- Tipos: **completa**, **PITR**, **objeto**, **base de datos dentro del clúster/PDB**, **archivo/bloque**, **otro servidor/sitio**, **desde copia inmutable**, **lógica**, **metadatos**.
- **Cobertura y frecuencia** por tier, con **rotación** de backups y puntos de recuperación.
- **Plataforma automatizada**: selección, provisión aislada, restauración, verificación, medición, registro, destrucción.
- **Bases de datos muy grandes**: restauraciones completas menos frecuentes, parciales, validación sin restaurar, extrapolación documentada.
- Los resultados se **registran** y se **gestionan** (fallos como incidentes, RTA fuera de objetivo como hallazgos).

---

## 11. Referencias y documentación

- [pgBackRest — User Guide (restore, delta, db-include, PITR)](https://pgbackrest.org/user-guide.html)
- [pgBackRest — Command Reference (restore)](https://pgbackrest.org/command.html)
- [PostgreSQL — pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [PostgreSQL — pg_amcheck](https://www.postgresql.org/docs/current/app-pgamcheck.html)
- [Oracle Database Backup and Recovery User's Guide — Duplicating a Database (BACKUP LOCATION)](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database Backup and Recovery Reference — DUPLICATE, RECOVER TABLE, RESTORE ... VALIDATE](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [NIST SP 800-84 — Guide to Test, Training, and Exercise Programs](https://csrc.nist.gov/publications/detail/sp/800-84/final)
