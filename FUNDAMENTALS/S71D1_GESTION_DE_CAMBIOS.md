# Semana 71 · Día 1 — DBA Senior: Gestión de cambios

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Gestión de cambios en plataformas de bases de datos: tipos de cambio, evaluación de riesgo, autorización (CAB frente a revisión entre pares y automatización), planificación, ventanas y congelaciones, planes de vuelta atrás, cambios de esquema sin parada (expandir/contraer), integración con CI/CD y métricas
> **Tecnologías:** ITIL 4 (*Change Enablement*), prácticas DevOps/DORA; herramientas de migración de esquema (Flyway, Liquibase, Sqitch); PostgreSQL 14–18 (`lock_timeout`, `CREATE INDEX CONCURRENTLY`, `NOT VALID` + `VALIDATE`), Oracle Database 19c/23ai (operaciones `ONLINE`, `DBMS_REDEFINITION`, Edition-Based Redefinition, SQL Plan Baselines); ServiceNow/Jira SM.

---

## 1. Introducción

### 1.1 Definición

Un **cambio** es la adición, modificación o eliminación de cualquier elemento que pueda afectar a un servicio: esquema de base de datos, parámetros, versión del motor, parches, infraestructura, permisos, trabajos programados o configuración de alta disponibilidad. La **gestión de cambios** (en ITIL 4, *Change Enablement*) es la práctica que busca **maximizar el número de cambios exitosos** evaluando riesgos, autorizando y planificando su ejecución, sin convertirse en un freno innecesario.

### 1.2 Propósito

- **Reducir los incidentes provocados por cambios** (la causa más frecuente de incidentes, S70D5).
- **Equilibrar velocidad y riesgo**: permitir cambios frecuentes y seguros.
- **Coordinar** cambios que compiten por los mismos recursos o ventanas.
- **Asegurar la trazabilidad**: qué cambió, cuándo, quién lo aprobó y cómo se verificó (auditoría, S65D3).
- **Garantizar** que existe un plan de vuelta atrás o de corrección hacia delante.

### 1.3 Importancia y contexto

La semana 70 mostró que muchos incidentes tienen un cambio como desencadenante. El Mes 17 aborda las prácticas operativas del DBA senior: cambios (día 1), niveles de servicio (día 2), capacidad (día 3), costes (día 4) y documentación (día 5). En bases de datos, los cambios tienen riesgos específicos: **bloqueos** que paran la aplicación, cambios **irreversibles** sobre datos, regresiones de **planes** y dependencias entre aplicaciones que comparten esquemas.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de cambio

| Tipo | Definición | Autorización | Ejemplos de base de datos |
|---|---|---|---|
| **Estándar** | Preautorizado, bajo riesgo, repetible, con procedimiento documentado | No requiere aprobación individual | Crear un usuario con un rol estándar, añadir una partición prevista, ampliar un volumen con ampliación en línea |
| **Normal** | Requiere evaluación y autorización según su riesgo | Revisión entre pares, responsable técnico o CAB según riesgo | Migración de esquema, cambio de parámetros que requiere reinicio, actualización de versión menor |
| **De emergencia** | Debe implantarse cuanto antes para resolver un incidente o un riesgo inminente | Autoridad de emergencia (abreviada), documentación posterior | Crear un índice para mitigar un incidente, aplicar un parche de seguridad crítico |

El objetivo de una organización madura es **convertir cada vez más cambios en estándar** (automatizados, probados y repetibles) y reservar la revisión intensiva para los de alto riesgo.

### 2.2 Evaluación del riesgo

| Factor | Preguntas |
|---|---|
| **Impacto** | ¿Qué servicios y usuarios se ven afectados si falla? ¿Es producción? |
| **Probabilidad de fallo** | ¿Se ha hecho antes? ¿Está automatizado? ¿Se probó en un entorno representativo? |
| **Reversibilidad** | ¿Se puede deshacer? ¿Cuánto tarda? ¿Implica pérdida de datos? |
| **Duración y bloqueos** | ¿Qué bloqueos toma? ¿Cuánto tiempo? ¿Hay parada? |
| **Dependencias** | ¿Qué aplicaciones, réplicas, trabajos, integraciones dependen del objeto? |
| **Volumen** | ¿Cuántas filas se reescriben? ¿Cuánto WAL/redo genera? ¿Afecta a la replicación? |
| **Momento** | ¿Coincide con picos, cierres, campañas, congelaciones? |

Una matriz sencilla (impacto × probabilidad, ajustada por reversibilidad) asigna **riesgo bajo, medio o alto**, que determina el nivel de autorización y de pruebas.

### 2.3 Autorización: CAB, pares y automatización

| Modelo | Descripción | Adecuado para |
|---|---|---|
| **CAB** (*Change Advisory Board*) | Comité que revisa cambios de forma periódica | Cambios de alto riesgo y transversales |
| **Autoridad de cambio delegada** | El responsable técnico del servicio autoriza | Riesgo medio |
| **Revisión entre pares** (*peer review*) | Otro ingeniero revisa el cambio (pull request) | La mayoría de cambios normales en equipos DevOps |
| **Automatización con controles** | La canalización de CI/CD ejecuta pruebas y políticas; el cambio pasa si las cumple | Cambios estándar y frecuentes |

La investigación DORA (*Accelerate*) encontró que los procesos de aprobación externos y pesados (CAB para todo) **no reducen** la tasa de fallos de los cambios y sí ralentizan la entrega; la revisión entre pares y los controles automatizados son más eficaces. El CAB conserva su papel para cambios de alto riesgo, coordinación y visibilidad.

### 2.4 Plan de vuelta atrás y corrección hacia delante

| Estrategia | Cuándo |
|---|---|
| **Vuelta atrás (*rollback*)** | El cambio es reversible: script inverso probado, revertir parámetro, *switchback* |
| **Corrección hacia delante (*roll-forward*)** | Deshacer es más arriesgado que corregir (por ejemplo, tras transformar datos) |
| **Restauración** | Último recurso: backup/PITR, Flashback Database (con punto de restauración garantizado) |
| **Desactivación** | *Feature flags* que desactivan el uso del cambio sin deshacerlo |

Todo cambio normal debe documentar **cómo se vuelve a un estado bueno**, cuánto tarda y si implica pérdida de datos, y definir **criterios de abandono** (*go/no-go*, umbrales para revertir).

---

## 3. Arquitectura del proceso

### 3.1 Ciclo de vida de un cambio normal

```text
 Solicitud → Evaluación (riesgo, impacto, recursos) → Autorización → Planificación (ventana, comunicación)
   → Implantación (con verificaciones previas y posteriores) → Revisión (éxito/fallo, incidentes asociados) → Cierre
```

### 3.2 Contenido de un registro de cambio

| Campo | Contenido |
|---|---|
| Descripción y motivo | Qué y por qué (vinculado a la historia, problema o incidente) |
| Elementos afectados | Bases de datos, esquemas, servidores, aplicaciones (CMDB) |
| Clasificación y riesgo | Tipo, riesgo, justificación |
| Plan de implantación | Pasos, responsables, duración estimada |
| Verificaciones previas | Estado de la replicación, espacio, backups recientes, bloqueos activos |
| Verificaciones posteriores | Pruebas funcionales, métricas, planes de ejecución |
| Plan de vuelta atrás | Pasos, duración, impacto en datos, criterio de activación |
| Pruebas realizadas | Entornos, resultados, tiempos medidos |
| Ventana y comunicación | Fecha, duración, aviso a usuarios y equipos |
| Aprobaciones | Quién y cuándo |
| Resultado | Éxito, éxito con incidencias, fallido, revertido |

### 3.3 Calendario, ventanas y congelaciones

| Elemento | Práctica |
|---|---|
| **Calendario de cambios** | Visible para todos; detecta conflictos (dos cambios sobre el mismo clúster) |
| **Ventanas de mantenimiento** | Acordadas con el negocio (SLA, día 2); cada vez menos necesarias con cambios en línea |
| **Congelaciones** (*change freeze*) | Periodos sin cambios no urgentes: cierres contables, campañas, festivos con poco personal |
| **Bloqueo de cambios ante presupuesto de errores agotado** | Política de SLO (día 2): si se agotó el presupuesto, solo cambios de fiabilidad |

### 3.4 Integración con CI/CD (cambios de esquema como código)

```text
 Desarrollador: migración versionada en el repositorio (V42__añadir_columna_estado.sql)
   → Pull request: revisión entre pares (DBA como revisor obligatorio para ciertos patrones)
   → CI: aplicar en una base de datos efímera, pruebas, comprobaciones automáticas (linting de migraciones:
         bloqueos peligrosos, falta de lock_timeout, índices no concurrentes, reescrituras de tabla)
   → Despliegue a preproducción con volumen representativo (medición de duración y bloqueos)
   → Producción (automática o con aprobación según riesgo) → verificación posterior → registro del cambio
```

| Herramienta | Características |
|---|---|
| Flyway | Migraciones SQL versionadas, tabla de historial, simple |
| Liquibase | *Changelogs* (SQL, XML, YAML), rollback declarado, precondiciones |
| Sqitch | Cambios con dependencias explícitas, scripts *deploy/revert/verify* |
| Herramientas del ORM | Migraciones generadas (revisar el SQL resultante) |

---

## 4. Funcionamiento interno: cambios de base de datos seguros

### 4.1 Bloqueos y la cola de bloqueos (PostgreSQL)

- Muchos `ALTER TABLE` toman `ACCESS EXCLUSIVE`. Aunque la operación sea instantánea (añadir columna anulable), **espera** a que terminen las transacciones que usan la tabla, y mientras espera **bloquea a todas las sesiones nuevas** que lleguen detrás (cola de bloqueos): una transacción larga + un DDL = aplicación parada.
- Patrón seguro: `SET lock_timeout = '3s'` antes del DDL y reintentos; asegurar que no hay transacciones largas.

| Operación PostgreSQL | Riesgo | Alternativa segura |
|---|---|---|
| `CREATE INDEX` | Bloquea escrituras durante toda la creación | `CREATE INDEX CONCURRENTLY` (no dentro de transacción; revisar índices `INVALID` si falla) |
| `ADD COLUMN ... DEFAULT` constante | Instantáneo desde PG 11 (sin reescritura) | — |
| `ADD COLUMN` con default volátil o cambio de tipo | Reescritura completa de la tabla | Columna nueva + relleno por lotes + cambio en la aplicación |
| `ADD CONSTRAINT ... FOREIGN KEY / CHECK` | Valida toda la tabla con bloqueo | `NOT VALID` y después `VALIDATE CONSTRAINT` (bloqueo más débil) |
| `SET NOT NULL` | Recorre la tabla | `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE` → `SET NOT NULL` (aprovecha la restricción, PG 12+) |
| `DROP COLUMN` | Rápido, pero rompe aplicaciones que aún la usan | Expandir/contraer |
| Renombrar | Rompe aplicaciones | Expandir/contraer (vistas o columnas duplicadas) |

### 4.2 Operaciones en línea (Oracle)

| Operación | Mecanismo en línea |
|---|---|
| Crear/reconstruir índices | `CREATE INDEX ... ONLINE`, `ALTER INDEX ... REBUILD ONLINE` |
| Mover tablas/particiones | `ALTER TABLE ... MOVE ONLINE` (12.2+), `MOVE PARTITION ... ONLINE` |
| Añadir columna con valor por defecto | Optimización de metadatos (11g+ para `NOT NULL`, 12c+ también anulables) |
| Restricciones | `ENABLE NOVALIDATE` y después `VALIDATE` |
| Redefinición completa (cambio de estructura, particionado) | **`DBMS_REDEFINITION`** |
| Cambios de código PL/SQL sin parada | **Edition-Based Redefinition** (EBR): versiones de objetos por edición |
| Conversión a particionada | `ALTER TABLE ... MODIFY PARTITION BY ... ONLINE` (12.2+, S67D4) |
| Protección de planes en actualizaciones | SQL Plan Baselines, SQL Plan Management |
| DDL con espera limitada | `DDL_LOCK_TIMEOUT` |

### 4.3 Patrón expandir/contraer (*expand/contract*, *parallel change*)

```text
 Objetivo: renombrar clientes.telefono → clientes.telefono_movil sin parada

 1. EXPANDIR   Añadir la columna nueva (anulable).                             [compatible con la app antigua]
 2. DOBLE ESCRITURA  La aplicación escribe en ambas (o disparador temporal).
 3. RELLENO    Copiar los datos existentes por lotes (sin transacciones enormes, controlando el retraso de réplicas).
 4. CAMBIAR LECTURAS  La aplicación lee de la nueva.                           [desplegable y reversible]
 5. DEJAR DE ESCRIBIR en la antigua (nueva versión de la aplicación).
 6. CONTRAER   Eliminar la columna antigua (cambio separado, días después).    [punto de no retorno, tras verificar]
```

Cada paso es un cambio pequeño, reversible y compatible con la versión anterior de la aplicación, lo que permite despliegues sin parada y vuelta atrás en cualquier punto antes de contraer.

### 4.4 Cambios de datos masivos

| Práctica | Motivo |
|---|---|
| Procesar por lotes (por ejemplo, 5 000–50 000 filas por transacción) | Bloqueos cortos, menos bloat/undo, replicación al día |
| Pausas y supervisión del retraso de réplicas | Evitar romper el RPO o las lecturas en réplicas |
| Idempotencia y reanudación | Un fallo a mitad no obliga a empezar de cero |
| Copia de seguridad lógica de lo afectado | Vuelta atrás de datos (tabla de respaldo o exportación) |
| Medir en preproducción con volumen real | Estimar duración, WAL/redo y carga |

### 4.5 Cambios de configuración, parches y versiones

| Cambio | Práctica |
|---|---|
| Parámetros | Saber si requieren recarga o reinicio (`pg_settings.context`; `ISSYS_MODIFIABLE` en `V$PARAMETER`); aplicar con la herramienta de configuración (Patroni, Ansible) y no a mano; registrar valor anterior |
| Versiones menores / RU | Rolling con switchover (S56D3); RAC rolling; Data Guard Standby-First |
| Versiones mayores | Planes específicos (S64): pg_upgrade, replicación lógica, AutoUpgrade; pruebas de regresión de planes |
| Alta disponibilidad | Cambios en un nodo cada vez, verificando la salud del clúster entre pasos |

---

## 5. Conceptos técnicos importantes

### 5.1 Métricas

| Métrica (DORA y gestión de cambios) | Definición |
|---|---|
| **Tasa de fallo de cambios** | % de cambios que provocan un incidente, rollback o corrección urgente |
| **Tiempo de entrega de cambios** | Desde el commit hasta producción |
| **Frecuencia de despliegue** | Cambios por periodo |
| **Tiempo de recuperación tras un cambio fallido** | Hasta restablecer el servicio |
| Cambios de emergencia (%) | Un porcentaje alto indica planificación o calidad insuficientes |
| Cambios no autorizados detectados | Fallos de control (comparar el estado real con el registrado) |
| Incidentes con cambio como desencadenante | Vínculo con postmortems (S70D5) |

### 5.2 Detección de cambios no registrados

- **Desviación de configuración** (*drift*): comparar la configuración real con la declarada en el repositorio (Ansible en modo comprobación, `terraform plan`, S56/S63).
- **Auditoría de DDL**: pgaudit con `ddl`, disparadores de eventos (`event triggers`) en PostgreSQL; Unified Auditing de acciones DDL en Oracle (S65D3).
- **Comparación de esquemas** entre el repositorio y producción (herramientas de *diff* de esquemas).

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| DDL sin `lock_timeout` con transacciones largas activas | Aplicación bloqueada por la cola de bloqueos |
| `CREATE INDEX` no concurrente en tabla grande | Escrituras bloqueadas durante minutos u horas |
| Cambios de esquema incompatibles con la versión desplegada | Errores en la aplicación durante el despliegue |
| Sin plan de vuelta atrás probado | Incidentes prolongados |
| Actualizaciones masivas en una sola transacción | Bloqueos, bloat/undo enorme, réplicas atrasadas |
| Probar con datos pequeños | Duraciones y bloqueos subestimados |
| Cambios manuales fuera del repositorio | Deriva, entornos inconsistentes |
| CAB para todo | Lentitud, cambios agrupados y más arriesgados |
| Cambios de emergencia sin registro posterior | Pérdida de trazabilidad |

### 5.4 El papel del DBA senior

- Define los **patrones seguros** y las reglas de revisión automática de migraciones.
- Revisa cambios de alto riesgo y participa en el CAB como especialista.
- Convierte procedimientos repetidos en **cambios estándar automatizados**.
- Exige y revisa **planes de vuelta atrás** y verificaciones.
- Vincula cambios, incidentes y postmortems para mejorar el proceso.

---

## 6. Ejemplos ilustrativos

### 6.1 Migración segura con `lock_timeout` y reintentos (PostgreSQL)

```sql
-- V57__clientes_add_telefono_movil.sql  (Flyway)
SET lock_timeout = '3s';
SET statement_timeout = '30s';
ALTER TABLE clientes ADD COLUMN telefono_movil text;     -- instantáneo si obtiene el bloqueo
```

```bash
# Envoltorio de despliegue: reintenta si no obtiene el bloqueo, sin bloquear a la aplicación
for intento in 1 2 3 4 5; do
  if flyway -url="jdbc:postgresql://pg-erp/erp" migrate; then echo "OK"; exit 0; fi
  echo "Intento $intento fallido (probable lock_timeout); reintentando en 20 s"; sleep 20
done
echo "No se pudo aplicar la migración: revisar transacciones largas"; exit 1
```

**Qué representa:** el DDL espera como máximo 3 segundos por el bloqueo; si no lo obtiene, falla sin formar una cola que detenga a la aplicación, y se reintenta más tarde. En PostgreSQL el DDL es transaccional: un fallo deja el esquema como estaba.

### 6.2 Índice y restricción sin bloqueos prolongados (PostgreSQL)

```sql
-- Índice: fuera de transacción (Flyway: migración marcada como no transaccional)
CREATE INDEX CONCURRENTLY IF NOT EXISTS pedidos_cliente_fecha_idx ON pedidos (cliente_id, fecha);

-- Si falló, queda INVALID y debe eliminarse antes de reintentar
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;

-- Clave ajena en dos pasos
ALTER TABLE pedidos ADD CONSTRAINT pedidos_cliente_fk
  FOREIGN KEY (cliente_id) REFERENCES clientes (cliente_id) NOT VALID;     -- rápido, sin validar existentes
ALTER TABLE pedidos VALIDATE CONSTRAINT pedidos_cliente_fk;                -- valida con SHARE UPDATE EXCLUSIVE
```

**Qué representa:** las variantes en línea de operaciones que, en su forma simple, bloquearían las escrituras durante toda la duración; la validación posterior permite el tráfico normal mientras recorre la tabla.

### 6.3 Redefinición en línea (Oracle)

```sql
-- Cambiar el tipo de una columna y particionar la tabla sin parada
EXEC DBMS_REDEFINITION.CAN_REDEF_TABLE('VENTAS', 'PEDIDOS', DBMS_REDEFINITION.CONS_USE_PK);

CREATE TABLE ventas.pedidos_int (
  pedido_id NUMBER PRIMARY KEY, cliente_id NUMBER, fecha DATE, importe NUMBER(14,2))
  PARTITION BY RANGE (fecha) INTERVAL (NUMTOYMINTERVAL(1,'MONTH'))
  (PARTITION p0 VALUES LESS THAN (DATE '2024-01-01'));

EXEC DBMS_REDEFINITION.START_REDEF_TABLE('VENTAS', 'PEDIDOS', 'PEDIDOS_INT');
DECLARE n PLS_INTEGER;
BEGIN
  DBMS_REDEFINITION.COPY_TABLE_DEPENDENTS('VENTAS', 'PEDIDOS', 'PEDIDOS_INT',
    copy_indexes => DBMS_REDEFINITION.CONS_ORIG_PARAMS,
    ignore_errors => TRUE, num_errors => n);     -- la clave primaria ya existe en PEDIDOS_INT: su copia da error
END;
/
-- Revisar antes de terminar: solo deben aparecer los errores de la clave primaria y su índice
SELECT object_type, object_name, base_table_name, ddl_txt FROM dba_redefinition_errors;

EXEC DBMS_REDEFINITION.SYNC_INTERIM_TABLE('VENTAS', 'PEDIDOS', 'PEDIDOS_INT');
EXEC DBMS_REDEFINITION.FINISH_REDEF_TABLE('VENTAS', 'PEDIDOS', 'PEDIDOS_INT');   -- bloqueo breve al final
```

**Qué representa:** la tabla sigue en uso mientras se copia a una estructura nueva y se sincronizan los cambios; solo el paso final toma un bloqueo breve para intercambiar las tablas. Requiere espacio para la copia y tiene restricciones documentadas (tipos, dependencias).

### 6.4 Registro de cambio normal (extracto)

```text
 CHG-2026-1302 — Añadir índice pedidos(cliente_id, fecha) en pg-erp (producción)
 Motivo: PRB-2026-077 (consultas de historial de cliente > 2 s; postmortem INC-2026-1201)
 Riesgo: BAJO-MEDIO — operación en línea (CONCURRENTLY), probada en preproducción con copia de producción:
         duración 11 min, sin bloqueo de escrituras, +18 GB de WAL (réplicas al día con lag máx. 25 s)
 Verificaciones previas: replicación sana (lag < 5 s), espacio libre > 60 GB, sin transacciones > 10 min,
                         backup completo de las últimas 24 h correcto
 Implantación: 14/01 10:00 UTC (fuera de cierre mensual); ejecución por la canalización (job db-migrate)
 Verificación posterior: índice válido; plan de la consulta usa el índice; p95 de historial < 200 ms
 Vuelta atrás: DROP INDEX CONCURRENTLY pedidos_cliente_fecha_idx (1 min, sin impacto en datos)
 Abandono: lag de réplicas > 120 s o latencia de escrituras +50 % → cancelar la creación
 Aprobación: revisión entre pares (L. Gómez, DBA) — cambio normal de riesgo bajo-medio
```

**Qué representa:** un registro proporcionado al riesgo: datos medidos en preproducción, verificaciones objetivas, criterio de abandono y vuelta atrás, con autorización por revisión entre pares en lugar de CAB.

### 6.5 Comprobación automática de migraciones en CI

```yaml
# Fragmento de canalización (conceptual)
db-lint:
  script:
    - |
      for f in $(git diff --name-only origin/main -- db/migrations/*.sql); do
        if grep -qiP 'CREATE (UNIQUE )?INDEX (?!CONCURRENTLY)' "$f"; then echo "ERROR $f: índice sin CONCURRENTLY"; exit 1; fi
        if grep -qiE 'ALTER TABLE' "$f" && ! grep -qi 'lock_timeout' "$f"; then echo "ERROR $f: ALTER TABLE sin lock_timeout"; exit 1; fi
        if grep -qiE 'ALTER COLUMN .* TYPE' "$f"; then echo "AVISO $f: cambio de tipo (posible reescritura): revisión DBA obligatoria"; fi
      done
db-test:
  services: [postgres:18]
  script:
    - flyway -url=jdbc:postgresql://postgres/test migrate
    - ./pruebas_integracion.sh
```

**Qué representa:** reglas automáticas que detectan patrones peligrosos antes de la revisión humana (las expresiones regulares son una aproximación; en la práctica se complementan con herramientas de linting de migraciones como `squawk`), y una base de datos efímera donde se aplican las migraciones y se ejecutan pruebas.

---

## 7. Cambios de base de datos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| DDL transaccional | Sí (casi todo el DDL se puede revertir con `ROLLBACK`) | No (el DDL confirma implícitamente) |
| Espera de bloqueo de DDL | `lock_timeout` | `DDL_LOCK_TIMEOUT` |
| Índices en línea | `CREATE INDEX CONCURRENTLY`, `REINDEX CONCURRENTLY` | `CREATE INDEX ... ONLINE`, `REBUILD ONLINE` |
| Restricciones sin bloqueo largo | `NOT VALID` + `VALIDATE` | `ENABLE NOVALIDATE` + `VALIDATE` |
| Reestructuración completa | Expandir/contraer, replicación lógica, `pg_repack` | `DBMS_REDEFINITION`, `MOVE ONLINE`, `MODIFY PARTITION BY ONLINE` |
| Código sin parada | Versionado de funciones/esquemas | Edition-Based Redefinition |
| Vuelta atrás de datos | PITR, tablas de respaldo | Flashback (Query/Table/Database), puntos de restauración garantizados |
| Protección de planes | (Extensiones como `pg_hint_plan`) | SQL Plan Baselines |

---

## 8. Enfoque profesional DBA

- **Clasificar** los cambios y aplicar autorización proporcional al riesgo; convertir lo repetible en estándar.
- **Evaluar** impacto, reversibilidad, bloqueos, volumen y dependencias con datos medidos en entornos representativos.
- **Usar patrones seguros**: operaciones en línea, `lock_timeout`, expandir/contraer, lotes.
- **Exigir planes de vuelta atrás** y criterios de abandono probados.
- **Integrar los cambios de esquema en CI/CD** con revisión entre pares y comprobaciones automáticas.
- **Respetar calendarios, ventanas y congelaciones**, y vincular cambios con incidentes y SLO.
- **Detectar cambios no registrados** con auditoría y comparación de configuraciones.
- **Medir** la tasa de fallo y el tiempo de entrega para mejorar el proceso.

---

## 9. Consideraciones técnicas

- **Un DDL que espera un bloqueo** bloquea a las sesiones que llegan detrás.
- **`CREATE INDEX CONCURRENTLY`** no puede ejecutarse en una transacción y puede dejar índices inválidos.
- **El DDL de Oracle** confirma implícitamente; en PostgreSQL es transaccional.
- **Los cambios masivos de datos** afectan al WAL/redo, a las réplicas y al bloat/undo.
- **Flashback Database** y algunas operaciones en línea dependen de la edición y la configuración.
- **Los procesos de aprobación pesados** no reducen por sí solos la tasa de fallos.

---

## 10. Resumen conceptual

- **Cambio**: cualquier modificación con posible efecto en el servicio; **gestión de cambios**: maximizar cambios exitosos.
- **Tipos**: estándar (preautorizado), normal (según riesgo), emergencia (abreviado).
- **Riesgo**: impacto, probabilidad, reversibilidad, bloqueos, dependencias, volumen, momento.
- **Autorización**: CAB para alto riesgo; revisión entre pares y controles automatizados para la mayoría.
- **Vuelta atrás**, corrección hacia delante, restauración, desactivación; criterios de abandono.
- **Cambios seguros de base de datos**: cola de bloqueos y `lock_timeout`, operaciones en línea, **expandir/contraer**, lotes, rolling.
- **CI/CD** para el esquema, **métricas** DORA y detección de cambios no registrados.

---

## 11. Referencias y documentación

- AXELOS. *ITIL 4: Change Enablement Practice Guide*
- Forsgren, N.; Humble, J.; Kim, G. *Accelerate* (IT Revolution, 2018)
- [DORA — Research and capabilities](https://dora.dev/)
- [PostgreSQL — ALTER TABLE (locking notes)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — CREATE INDEX (Building Indexes Concurrently)](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [Oracle Database Administrator's Guide 19c — Redefining Tables Online](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database Development Guide 19c — Edition-Based Redefinition](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)
- [Flyway — Documentation](https://documentation.red-gate.com/flyway) · [Liquibase — Documentation](https://docs.liquibase.com/)
