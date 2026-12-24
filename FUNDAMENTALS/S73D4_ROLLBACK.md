# Semana 73 · Día 4 — DBA Senior: Rollback (vuelta atrás) en migraciones

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Estrategias de vuelta atrás en migraciones críticas: vuelta atrás antes y después de abrir escrituras en el destino, punto de no retorno, replicación inversa, conservación del origen, puntos de restauración, criterios y autoridad para decidir, ventana de vuelta atrás, reconciliación de datos y corrección hacia delante como alternativa
> **Tecnologías:** PostgreSQL 14–18 (replicación lógica inversa, `pg_upgrade` con copia/clonación frente a enlace, réplicas conservadas, PITR), Oracle Database 19c/23ai (puntos de restauración garantizados y Flashback Database, `COMPATIBLE`, Data Guard switchback, GoldenGate bidireccional, AutoUpgrade `restore`), CDC inverso (DMS, Debezium), servicios gestionados (Blue/Green con retorno). Complementa S64D2–S64D4 (vuelta atrás en pg_upgrade, migración lógica y Oracle) y S71D1 (planes de vuelta atrás en cambios).

---

## 1. Introducción

### 1.1 Definición

La **vuelta atrás** (*rollback*, *fallback*) de una migración es el procedimiento planificado para **devolver el servicio al sistema de origen** (o a un estado anterior conocido) cuando la migración falla o el destino no cumple los criterios, **sin pérdida de datos inaceptable** y dentro de un tiempo acotado. No debe confundirse con el `ROLLBACK` transaccional: aquí se trata de revertir una operación de plataforma completa.

### 1.2 Propósito

- **Limitar el impacto** de una migración fallida: volver a un estado bueno en minutos u horas.
- **Hacer posible decidir el corte** con un riesgo acotado: el negocio aprueba más fácilmente un cambio reversible.
- **Proteger los datos** generados después del corte.
- **Dar un plan B** ejecutable bajo presión, sin improvisación.

### 1.3 Importancia y contexto

Las migraciones críticas suelen considerarse "de un solo sentido" porque, tras abrir escrituras en el destino, volver implica llevar también los datos nuevos al origen. La vuelta atrás debe diseñarse **desde el principio** (S73D1), porque condiciona la estrategia (día 2): algunos métodos la facilitan (Data Guard, replicación lógica con inversa, `pg_upgrade` con copia) y otros la complican (`pg_upgrade --link` tras arrancar el nuevo clúster, cambio de `COMPATIBLE` en Oracle). La validación (día 3) proporciona los criterios para activarla y el corte (día 5) la integra en su runbook.

---

## 2. Fundamentos y conceptos

### 2.1 Las dos fases de la vuelta atrás

| Fase | Situación | Vuelta atrás | Pérdida de datos |
|---|---|---|---|
| **Antes de abrir escrituras en el destino** | El destino no ha recibido cambios de usuarios; el origen está intacto (solo detenidas sus escrituras) | Sencilla: reabrir escrituras en el origen y devolver las conexiones | Ninguna |
| **Después de abrir escrituras en el destino** | Hay transacciones nuevas solo en el destino | Requiere **llevar esas transacciones al origen** (replicación inversa o reconciliación) o aceptar perderlas | Depende del mecanismo |

Gran parte del diseño consiste en **ampliar todo lo posible la primera fase** (validar antes de abrir escrituras) y en **habilitar la segunda** con replicación inversa.

### 2.2 Punto de no retorno

El **punto de no retorno** es el momento a partir del cual volver al origen deja de ser viable o razonable, por ejemplo:

| Causa | Ejemplo |
|---|---|
| Cambio irreversible en el destino o en el origen | Oracle: aumentar `COMPATIBLE` (impide volver a la versión anterior con los mismos ficheros); `pg_upgrade --link` tras arrancar el nuevo clúster (el antiguo ya no es utilizable) |
| Volumen de cambios nuevos sin replicación inversa | Horas de transacciones que no se pueden reconciliar |
| Dependencias que ya usan funciones nuevas | Aplicación desplegada que solo funciona con el destino |
| Retirada del origen | Origen apagado, licencias liberadas, infraestructura devuelta |
| Cambios en otros sistemas | Integraciones que ya apuntan al destino y procesaron datos |

El plan de corte debe **marcar explícitamente** el punto de no retorno y exigir una **decisión formal** antes de cruzarlo.

### 2.3 Estrategias de vuelta atrás

| Estrategia | Funcionamiento | Pérdida de datos | Tiempo |
|---|---|---|---|
| **Origen intacto** (antes de escrituras en destino) | Reabrir el origen | Ninguna | Minutos |
| **Replicación inversa** (destino → origen) | Desde la apertura del destino, sus cambios se replican al origen; para volver, se detiene el destino, se espera retraso 0 y se redirige al origen | Ninguna (si la replicación está al día) | Minutos |
| **Switchback físico** | Data Guard: el antiguo primario sigue como standby del nuevo; switchover de vuelta | Ninguna | Minutos |
| **Punto de restauración / instantánea** | Flashback Database a un punto de restauración garantizado; restauración de instantánea del almacenamiento; copia conservada del clúster antiguo | **Se pierden** los cambios posteriores | Minutos–horas |
| **Restauración desde backup** | PITR al momento previo | Se pierden los cambios posteriores | Horas |
| **Reconciliación manual** | Volver al origen y reintroducir los cambios del destino (exportación de transacciones) | Riesgo de errores | Horas–días |
| **Corrección hacia delante** (*fix forward*) | No volver; corregir el problema en el destino | Ninguna | Variable |

### 2.4 Criterios de activación

Definidos antes del corte (no improvisados):

| Tipo | Ejemplo de criterio |
|---|---|
| Datos | Diferencias no explicadas en la validación crítica del corte (día 3) |
| Funcional | Fallo de un proceso crítico sin solución inmediata (alta de pedidos, cobros) |
| Rendimiento | Latencia p95 de transacciones críticas > 2× la línea base durante más de 15 minutos sin causa corregible |
| Estabilidad | Errores del motor (por ejemplo, ORA-00600 recurrentes), caídas |
| Tiempo | Corte que excede la ventana con riesgo de no completarse (*timebox*) |
| Integraciones | Sistemas externos que no pueden operar con el destino |

### 2.5 Autoridad y decisión

| Elemento | Práctica |
|---|---|
| Quién decide | Definido en el plan: normalmente el responsable del corte con el patrocinador/negocio para la decisión tras abrir escrituras |
| Plazos de decisión | Momentos fijos de decisión (*checkpoints*) en el runbook: "a las 03:30, si la validación no está completa, se vuelve atrás" |
| Información para decidir | Estado de la validación, incidencias, estimación del tiempo para corregir hacia delante frente al tiempo para volver |
| Sesgo a evitar | "Ya casi está" / coste hundido: seguir adelante por el esfuerzo invertido |

---

## 3. Arquitectura de la vuelta atrás

### 3.1 Vuelta atrás según el método de migración

| Método | Vuelta atrás disponible |
|---|---|
| `pg_upgrade` modo copia / clonación | El clúster antiguo intacto se puede volver a arrancar (perdiendo los cambios hechos en el nuevo si no hay replicación inversa) |
| `pg_upgrade --link` | Solo antes de arrancar el nuevo clúster; después, el antiguo no es utilizable → restaurar backup o réplica conservada (S64D2) |
| Replicación lógica (PostgreSQL) | **Suscripción inversa** destino → origen creada en el corte (S64D3) |
| Data Guard a nueva plataforma (misma versión) | Switchback (el origen pasa a standby del nuevo primario) |
| AutoUpgrade (Oracle) | Punto de restauración garantizado creado por AutoUpgrade y `restore` mientras no se aumente `COMPATIBLE` (S64D4) |
| GoldenGate / CDC | Replicación bidireccional o inversa configurada antes de abrir escrituras |
| Blue/Green gestionado | Según el servicio: tras el cambio, el entorno antiguo queda separado; la vuelta suele requerir replicación propia o restauración |
| Heterogénea (Oracle → PostgreSQL) | CDC inverso PostgreSQL → Oracle + versión anterior de la aplicación preparada |

### 3.2 Replicación inversa

```text
 Antes del corte:          ORIGEN (primario) ──replicación──► DESTINO (sin escrituras de usuarios)
 Corte:                    detener escrituras en origen → retraso 0 → validar
                           CREAR replicación inversa DESTINO ──► ORIGEN (sin copia inicial: ya son iguales)
                           abrir escrituras en DESTINO
 Periodo de vuelta atrás:  DESTINO (primario) ──replicación inversa──► ORIGEN (solo lectura, al día)
 Vuelta atrás:             detener escrituras en destino → retraso 0 → secuencias → redirigir a ORIGEN
 Fin del periodo:          retirar replicación inversa → punto de no retorno → retirada del origen
```

Requisitos y precauciones:

| Aspecto | Consideración |
|---|---|
| Compatibilidad de esquema | El origen debe poder recibir los cambios del destino: no aplicar en el destino cambios de esquema incompatibles durante el periodo de vuelta atrás |
| Versiones | Replicación lógica de una versión mayor más nueva a una más antigua: admitida en general, con limitaciones (tipos y funciones nuevos no utilizables) |
| Heterogénea | CDC PostgreSQL → Oracle con transformaciones inversas; probado en ensayos |
| Secuencias | En la vuelta atrás, fijar las secuencias del origen por encima de los valores usados en el destino |
| Carga | La replicación inversa añade carga al nuevo primario |
| Vigilancia | Retraso de la replicación inversa como indicador crítico mientras dure el periodo |

### 3.3 Conservación del origen

| Elemento | Práctica |
|---|---|
| Origen accesible y protegido | En solo lectura o sin conexiones de aplicaciones, con su configuración intacta |
| Backups | Backup completo del origen justo antes del corte (y retenido) |
| Infraestructura y licencias | No liberar hasta cerrar el periodo de vuelta atrás |
| Aplicación anterior | Versión previa de la aplicación desplegable (heterogéneas o cambios de aplicación) |
| Integraciones | Configuración de los sistemas conectados para volver a apuntar al origen |

### 3.4 Ventana de vuelta atrás

| Factor | Influencia en la duración de la ventana |
|---|---|
| Procesos de negocio periódicos | Mantener la vuelta atrás al menos hasta superar un cierre diario, semanal o mensual en el destino |
| Coste de la convivencia | Infraestructura duplicada, licencias, carga de la replicación inversa |
| Riesgo residual | Cuanto más crítico y más cambios, más larga la ventana |
| Restricciones de esquema | Durante la ventana no se pueden aplicar cambios incompatibles con el origen |

Ejemplo típico: replicación inversa durante 1–2 semanas (incluyendo un cierre), después punto de no retorno formal.

---

## 4. Funcionamiento interno

### 4.1 Vuelta atrás antes de abrir escrituras (caso más frecuente)

```text
 Situación: durante el corte, la validación crítica encuentra diferencias no explicadas (o se excede el tiempo).
 1. Decisión de vuelta atrás (responsable del corte) — registrada con la hora
 2. Mantener el destino sin escrituras (bloqueado) para análisis posterior
 3. Reabrir escrituras en el origen (revertir solo lectura, restaurar privilegios)
 4. Devolver las conexiones al origen (pooler/DNS/servicios)
 5. Verificaciones posteriores en el origen (transacciones de prueba, monitorización)
 6. Comunicación: servicio restablecido en el sistema anterior; nueva fecha de corte pendiente
 7. Análisis de la causa con los datos del destino conservados; ajuste del plan; nuevo ensayo
```

Duración típica: minutos; sin pérdida de datos.

### 4.2 Vuelta atrás tras abrir escrituras con replicación inversa

```text
 1. Decisión (responsable del corte + negocio), registrada
 2. Detener escrituras en el destino (PAUSE en el pooler, solo lectura)
 3. Esperar retraso 0 de la replicación inversa; comprobar con recuentos de control
 4. Sincronizar secuencias en el origen (valores máximos del destino + margen)
 5. Redirigir conexiones al origen y abrir escrituras
 6. Si hubo cambio de aplicación (heterogénea): desplegar la versión anterior
 7. Verificaciones posteriores; comunicación
 8. Decidir qué hacer con el destino (mantener para análisis, reconstruir la sincronización para un nuevo intento)
```

### 4.3 Vuelta atrás con pérdida de datos

Cuando no hay replicación inversa (o falló), volver implica **perder** las transacciones hechas en el destino o reintroducirlas:

| Opción | Consideraciones |
|---|---|
| Aceptar la pérdida | Solo con decisión explícita del negocio y cuantificación (S70D4: decisiones con opciones cuantificadas) |
| Reconciliar | Extraer las transacciones del destino (por marca de tiempo, logs de la aplicación, auditoría, tablas de eventos) y reaplicarlas en el origen; riesgo de conflictos y errores |
| Reintroducción por los usuarios | Para volúmenes pequeños, con listados de operaciones afectadas |

Por ello, cuanto más tiempo se trabaja en el destino sin replicación inversa, **menos viable** es la vuelta atrás y más se impone la corrección hacia delante.

### 4.4 Corrección hacia delante frente a vuelta atrás

| Favorece la vuelta atrás | Favorece la corrección hacia delante |
|---|---|
| Problema grave sin diagnóstico claro | Causa identificada y corrección rápida y segura (índice, parámetro, estadísticas) |
| Integridad de datos en duda | Problema de rendimiento acotado con solución conocida |
| Vuelta atrás rápida, probada y sin pérdida | Vuelta atrás lenta o con pérdida de datos |
| Dentro de la ventana de corte | Ya pasado el punto de no retorno |
| Impacto amplio en usuarios | Impacto limitado con solución temporal |

La decisión compara **tiempo y riesgo** de ambas opciones; la regla por defecto en el corte debe ser "ante la duda, volver" si la vuelta atrás es rápida y sin pérdida.

---

## 5. Conceptos técnicos importantes

### 5.1 Ensayar la vuelta atrás

- La vuelta atrás **se ensaya** igual que el corte (S73D1): con volumen real, midiendo tiempos y con los participantes reales.
- Probar las dos variantes: antes de abrir escrituras y con replicación inversa tras unas horas de carga simulada en el destino.
- Verificar que el origen recibe correctamente los cambios (validación de la replicación inversa, día 3).

### 5.2 Particularidades por motor

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Irreversibilidad de la actualización | `pg_upgrade --link` tras arrancar el nuevo clúster | Aumento de `COMPATIBLE` |
| Puntos de restauración | Instantáneas del almacenamiento, copia conservada del clúster, PITR | **Puntos de restauración garantizados** + Flashback Database (requiere configuración y espacio en la FRA) |
| Replicación inversa | Suscripción lógica destino → origen | Data Guard switchback (misma versión), GoldenGate bidireccional |
| Vuelta atrás de actualización con standby | Réplica en la versión antigua conservada (sin conectar al nuevo primario) | Standby en la versión anterior (Data Guard *standby-first* / rolling) |
| Herramientas | Scripts de corte inverso | AutoUpgrade `-restore`, `FLASHBACK DATABASE TO RESTORE POINT` |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Sin plan de vuelta atrás ("no hará falta") | Atrapados en un destino con problemas |
| Plan no ensayado | Falla cuando se necesita |
| Abrir escrituras en el destino antes de completar la validación | Vuelta atrás con pérdida o reconciliación |
| Cruzar el punto de no retorno sin decisión explícita (por ejemplo, subir `COMPATIBLE` "de paso") | Vuelta atrás imposible |
| Replicación inversa no vigilada | Vuelta atrás con datos incompletos |
| Cambios de esquema incompatibles durante la ventana de vuelta atrás | Rompe la replicación inversa |
| Retirar el origen demasiado pronto | Sin opción ante problemas tardíos (cierre mensual) |
| Sesgo de coste hundido | Seguir adelante con un destino defectuoso |
| Olvidar secuencias en la vuelta atrás | Claves duplicadas en el origen |

### 5.4 Comunicación de la vuelta atrás

- Una vuelta atrás bien ejecutada es un **éxito del proceso**, no un fracaso: protege al negocio.
- Comunicación preparada (plantillas) para usuarios e interesados: servicio restablecido, impacto, siguiente paso.
- Postmortem (S70D5) y ajuste del plan antes del siguiente intento.

---

## 6. Ejemplos ilustrativos

### 6.1 Replicación inversa con replicación lógica (PostgreSQL)

```sql
-- En el CORTE, tras retraso 0 (origen PG 13 sin escrituras, destino PG 17 idéntico):

-- 1) Destino (PG 17): publicación para la vuelta atrás
CREATE PUBLICATION vuelta_pub FOR ALL TABLES;

-- 2) Origen (PG 13): eliminar la publicación de ida no es necesario aún; crear suscripción inversa sin copia
--    Si el origen se dejó en solo lectura con default_transaction_read_only, anularlo solo en esta sesión:
SET default_transaction_read_only = off;
CREATE SUBSCRIPTION vuelta_sub
  CONNECTION 'host=pg17-erp dbname=erp user=replicador sslmode=verify-full'
  PUBLICATION vuelta_pub
  WITH (copy_data = false, enabled = true);

-- 3) Destino: retirar la suscripción de ida (el origen ya no recibe escrituras de usuarios)
ALTER SUBSCRIPTION mig_sub DISABLE;
ALTER SUBSCRIPTION mig_sub SET (slot_name = NONE);   -- desasociar antes de eliminar
DROP SUBSCRIPTION mig_sub;
-- (en el origen) SELECT pg_drop_replication_slot('mig_sub');

-- 4) Abrir escrituras en el destino. Vigilar el retraso de 'vuelta_sub' en el destino:
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS retraso
FROM   pg_replication_slots WHERE slot_name = 'vuelta_sub';
```

**Qué representa:** desde el primer cambio de usuario en el destino, el origen recibe esas transacciones y se mantiene al día; la vuelta atrás consiste en detener escrituras en el destino, esperar retraso 0, ajustar secuencias y redirigir. `copy_data = false` es correcto porque ambos sistemas son idénticos en ese instante; el orden de los pasos evita bucles (la suscripción de ida se elimina antes de abrir escrituras).

### 6.2 Punto de restauración garantizado en una actualización (Oracle)

```sql
-- Antes de la actualización (AutoUpgrade lo crea automáticamente si se configura)
CREATE RESTORE POINT antes_upgrade_19c GUARANTEE FLASHBACK DATABASE;
SELECT name, guarantee_flashback_database, time, storage_size FROM v$restore_point;

-- Vuelta atrás tras una actualización fallida (antes de aumentar COMPATIBLE):
-- SHUTDOWN IMMEDIATE; STARTUP MOUNT (con el Oracle Home anterior según el procedimiento de downgrade/flashback)
-- FLASHBACK DATABASE TO RESTORE POINT antes_upgrade_19c;
-- ALTER DATABASE OPEN RESETLOGS;

-- Cuando la nueva versión se da por buena (punto de no retorno):
DROP RESTORE POINT antes_upgrade_19c;
-- ALTER SYSTEM SET COMPATIBLE = '19.0.0' SCOPE = SPFILE;   -- irreversible: solo tras el periodo de estabilización
```

**Qué representa:** un punto de restauración garantizado permite volver al estado exacto anterior a la actualización (perdiendo los cambios posteriores) mientras `COMPATIBLE` no se aumente; el punto de restauración consume espacio en la FRA (vigilar) y su eliminación y el cambio de `COMPATIBLE` marcan el punto de no retorno. Con AutoUpgrade, el equivalente es `java -jar autoupgrade.jar -config ... -restore -jobs <n>`.

### 6.3 Switchback con Data Guard tras migrar de plataforma

```text
 Situación: migración del ERP Oracle 19c a nuevos servidores mediante Data Guard (S64D4).
 Corte:  DGMGRL> SWITCHOVER TO erp_nuevo;     -- el antiguo (erp_viejo) pasa a standby física del nuevo primario
 Periodo de vuelta atrás: erp_viejo recibe redo del nuevo primario (sin pérdida de datos)
 Vuelta atrás:  DGMGRL> SWITCHOVER TO erp_viejo;  -- minutos, sin pérdida
 Fin del periodo: retirar erp_viejo de la configuración (REMOVE DATABASE) → punto de no retorno
```

**Qué representa:** cuando la migración es un cambio de plataforma con la misma versión, Data Guard ofrece la vuelta atrás más sencilla: el origen se convierte en standby del destino y basta otro switchover para volver.

### 6.4 Matriz de decisión de vuelta atrás en el runbook

```text
 PUNTO DE DECISIÓN D3 — 03:30 (antes de abrir escrituras en el destino)
   Validación crítica completa y sin diferencias        → CONTINUAR (abrir escrituras, D4)
   Diferencias explicadas y aceptadas por negocio        → CONTINUAR con registro
   Diferencias no explicadas / validación incompleta     → VOLVER (procedimiento VA-1, ~10 min, sin pérdida)

 PUNTO DE DECISIÓN D4 — 04:30 (tras 30 min de escrituras en el destino)
   Transacciones de prueba y monitorización OK           → CONTINUAR (hipercuidado)
   Problema con corrección conocida < 30 min             → CORREGIR HACIA DELANTE (con plazo)
   Problema grave sin diagnóstico / datos en duda        → VOLVER (VA-2, replicación inversa, ~20 min, sin pérdida)

 PUNTO DE NO RETORNO PNR — D+14 (tras el cierre semanal y la facturación quincenal en el destino)
   Comité de cierre: retirar replicación inversa y origen; aumentar COMPATIBLE / limpiar slots
```

**Qué representa:** decisiones preparadas con antelación en momentos fijos, criterios objetivos, procedimientos y tiempos medidos en los ensayos; el punto de no retorno se cruza con una decisión formal, días después del corte.

### 6.5 Sincronización de secuencias en la vuelta atrás (PostgreSQL)

```sql
-- En el DESTINO (antes de volver): generar los setval para el ORIGEN con margen
SELECT format('SELECT setval(%L, %s, true);',
              quote_ident(schemaname) || '.' || quote_ident(sequencename),
              coalesce(last_value, 1) + 1000)
FROM   pg_sequences
WHERE  schemaname NOT IN ('pg_catalog', 'information_schema');
-- Ejecutar la salida en el ORIGEN antes de abrir sus escrituras
```

**Qué representa:** igual que en el corte de ida (S64D3), las secuencias no viajan con la replicación lógica; en la vuelta atrás, el origen debe continuar por encima de los valores usados en el destino para evitar claves duplicadas.

---

## 7. Vuelta atrás en PostgreSQL y Oracle

| Mecanismo | PostgreSQL | Oracle |
|---|---|---|
| Sin pérdida, misma versión | Réplica física conservada / switchover (Patroni) | Data Guard switchback |
| Sin pérdida, distinta versión | Replicación lógica inversa | GoldenGate bidireccional; standby en versión anterior (rolling) |
| Volver a un punto anterior | Instantánea del almacenamiento, clúster antiguo (pg_upgrade copia/clonación), PITR | **Punto de restauración garantizado + Flashback Database**, RMAN PITR |
| Acción irreversible típica | `pg_upgrade --link` tras arrancar el nuevo clúster; eliminar slots/origen | Aumentar `COMPATIBLE`; eliminar el punto de restauración |
| Heterogénea (desde Oracle) | CDC inverso PostgreSQL → Oracle + aplicación anterior | — |

---

## 8. Enfoque profesional DBA

- **Diseñar la vuelta atrás desde el principio** y elegir métodos que la permitan.
- **Validar antes de abrir escrituras** para maximizar la fase de vuelta atrás sin pérdida.
- **Configurar replicación inversa** cuando la criticidad lo justifique, y vigilarla.
- **Definir el punto de no retorno** y cruzarlo solo con decisión formal.
- **Fijar criterios, autoridad y puntos de decisión** en el runbook.
- **Conservar el origen** (datos, infraestructura, licencias, aplicación anterior) durante la ventana.
- **Ensayar la vuelta atrás** con tiempos medidos.
- **Comparar** vuelta atrás y corrección hacia delante con criterios de tiempo y riesgo, evitando el sesgo de coste hundido.

---

## 9. Consideraciones técnicas

- **Aumentar `COMPATIBLE` en Oracle** impide volver a la versión anterior con los mismos ficheros.
- **`pg_upgrade --link`** hace inutilizable el clúster antiguo tras arrancar el nuevo.
- **Los puntos de restauración garantizados** consumen espacio en la FRA mientras existen.
- **La replicación inversa** exige compatibilidad de esquema durante la ventana.
- **Las secuencias** deben sincronizarse también en la vuelta atrás.
- **GoldenGate** requiere licencia; Data Guard físico está incluido en Enterprise Edition.

---

## 10. Resumen conceptual

- **Vuelta atrás**: devolver el servicio al origen o a un estado anterior conocido, sin pérdida inaceptable y en tiempo acotado.
- **Dos fases**: antes de abrir escrituras en el destino (sencilla, sin pérdida) y después (requiere replicación inversa o reconciliación).
- **Punto de no retorno**: acciones irreversibles, cambios acumulados, retirada del origen; cruzarlo con decisión formal.
- **Estrategias**: origen intacto, replicación inversa, switchback, puntos de restauración, restauración, reconciliación, corrección hacia delante.
- **Criterios, autoridad y puntos de decisión** en el runbook; **ventana de vuelta atrás** que cubra los procesos periódicos.
- **Ensayos** de la vuelta atrás y comunicación de la vuelta atrás como éxito del proceso.

---

## 11. Referencias y documentación

- [PostgreSQL — pg_upgrade (Reverting to old cluster)](https://www.postgresql.org/docs/current/pgupgrade.html)
- [PostgreSQL — Logical Replication: Subscription](https://www.postgresql.org/docs/current/logical-replication-subscription.html)
- [Oracle Database Upgrade Guide 19c — Downgrading and Flashback](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Database Backup and Recovery User's Guide 19c — Flashback Database and Restore Points](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Data Guard Broker 19c — Switchover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle GoldenGate — Bidirectional replication](https://docs.oracle.com/en/middleware/goldengate/)
- [Amazon RDS — Blue/Green Deployments: switchover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-switching.html)
