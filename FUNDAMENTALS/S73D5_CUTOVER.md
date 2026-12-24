# Semana 73 · Día 5 — DBA Senior: Cutover (corte)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Planificación y ejecución del corte de una migración crítica: runbook minuto a minuto, preparación previa (T-30 a T-1), centro de mando y roles, comunicación, puntos de decisión ir/no ir, congelación de escrituras, sincronización final, cambio de conexiones, verificaciones posteriores, apertura, hipercuidado y cierre
> **Tecnologías:** Herramientas de coordinación (canales de incidentes, puentes, tableros de tareas), automatización de pasos (scripts, Ansible, canalizaciones), PostgreSQL 14–18 y Oracle Database 19c/23ai con los mecanismos de los días anteriores (replicación lógica, Data Guard, GoldenGate, CDC, PgBouncer, servicios de Oracle, DNS). Integra los días 1–4 de la semana y las prácticas de cambios (S71D1) e incidentes (S70).

---

## 1. Introducción

### 1.1 Definición

El **cutover** (corte) es el momento controlado en que el servicio **deja de usar el sistema de origen y pasa a usar el destino**: se congelan las escrituras en el origen, se completa la sincronización, se valida, se redirigen las aplicaciones y se abre el destino a los usuarios. Es la culminación de la migración y, al mismo tiempo, el periodo de **mayor riesgo**: concentra muchas acciones, muchas personas y poco tiempo.

### 1.2 Propósito

- **Ejecutar la transición** dentro de la ventana acordada, sin pérdida de datos.
- **Coordinar** a todos los equipos con un guion único.
- **Tomar decisiones a tiempo** (seguir, corregir o volver) con criterios previos (día 4).
- **Comunicar** el estado a usuarios e interesados.
- **Dejar el destino operando** de forma estable y vigilada.

### 1.3 Importancia y contexto

Un buen corte es "aburrido": se ejecuta lo ensayado, en el orden previsto, con tiempos conocidos. Esa tranquilidad es el resultado de la planificación (día 1), de una arquitectura que reduce la parada (día 2), de una validación continua (día 3) y de una vuelta atrás preparada (día 4). El corte combina técnicas de gestión de cambios (S71D1: cambio normal de alto riesgo) y de gestión de incidentes (S70: coordinador, roles, cronología, comunicación).

---

## 2. Fundamentos y conceptos

### 2.1 El runbook de corte

| Característica | Descripción |
|---|---|
| **Secuencial y numerado** | Cada paso con número, hora prevista (T±), duración estimada |
| **Responsable por paso** | Persona (y suplente) que ejecuta y quien verifica |
| **Comando o acción exacta** | Scripts referenciados por versión; nada de "configurar X" sin detallar |
| **Criterio de finalización** | Cómo se sabe que el paso ha terminado bien (salida esperada, métrica) |
| **Dependencias** | Qué pasos deben completarse antes |
| **Puntos de decisión** | Ir/no ir con criterios y responsable (día 4) |
| **Procedimientos de vuelta atrás** | Referenciados desde cada fase |
| **Ensayado** | Probado en los ensayos generales con tiempos medidos |
| **Versionado** | Una versión aprobada y congelada para el corte |

### 2.2 Fases del corte

```text
 T-30 … T-1 días   Preparación: congelaciones, comunicación, verificaciones, ensayo final, ir/no ir del comité
 T-24 h … T-1 h    Preparativos finales: replicación al día, backups, accesos, equipos convocados, estado verde
 T0                Inicio de la ventana: anuncio, modo mantenimiento / degradado
 Fase A            Congelación de escrituras en el origen y de procesos (trabajos, integraciones)
 Fase B            Sincronización final (retraso 0), secuencias, objetos no replicados
 Fase C            Validación crítica (rápida, día 3)              ── Punto de decisión: ¿abrir el destino?
 Fase D            Cambio de conexiones (pooler/DNS/servicios), activación de trabajos e integraciones en el destino
 Fase E            Verificación posterior: transacciones de prueba, monitorización, pruebas de negocio de humo
 Fase F            Apertura a usuarios (fin del modo mantenimiento)  ── Punto de decisión: ¿continuar?
 T+horas/días      Hipercuidado: vigilancia reforzada, soporte inmediato, vuelta atrás disponible
 T+N días          Cierre: punto de no retorno, retirada del origen, lecciones aprendidas
```

### 2.3 Elección del momento

| Factor | Consideración |
|---|---|
| Actividad del negocio | Menor carga (madrugada, fin de semana), lejos de cierres y campañas |
| Disponibilidad de personas | Todos los roles clave disponibles y descansados (evitar cortes tras jornadas completas) |
| Soporte externo | Proveedores y soporte del fabricante localizables (S70D4) |
| Margen tras el corte | Tiempo para el hipercuidado antes del siguiente pico (no cortar justo antes del cierre mensual) |
| Calendario de cambios | Sin otros cambios en sistemas relacionados (S71D1) |
| Zonas horarias | Usuarios y equipos en distintas zonas |

### 2.4 Roles en el corte

| Rol | Responsabilidad |
|---|---|
| **Responsable del corte** (*cutover manager*) | Dirige la ejecución del runbook, controla tiempos, convoca decisiones (equivalente al coordinador de incidentes, S70D1) |
| **Líder técnico** (DBA senior) | Decisiones técnicas, diagnóstico ante desviaciones |
| **Ejecutores** | DBA origen/destino, aplicación, infraestructura, red |
| **Validadores** | Técnicos (datos) y de negocio (pruebas funcionales) |
| **Escriba** | Cronología con horas reales de cada paso y decisiones |
| **Comunicación** | Mensajes a usuarios e interesados según el plan |
| **Patrocinador / negocio** | Decisiones de ir/no ir que afectan al negocio (abrir escrituras, aceptar diferencias, volver con pérdida) |
| **Soporte en espera** | Proveedores, seguridad, equipos de integraciones |

---

## 3. Arquitectura del corte

### 3.1 Preparación previa (lista de comprobación)

| Plazo | Elemento |
|---|---|
| T-30 días | Fecha confirmada; comunicación inicial a usuarios e integraciones; congelación de esquema |
| T-14 días | Ensayo general completado con éxito; runbook versión final; plan de comunicación aprobado |
| T-7 días | Congelación de cambios en sistemas afectados; comité ir/no ir preliminar; reserva de soporte del proveedor |
| T-2 días | Validación continua sin diferencias; retraso de replicación estable en picos; backups verificados del origen y destino |
| T-1 día | Comité ir/no ir final; confirmación de participantes y suplentes; accesos probados (VPN, bastión, credenciales, PAM) |
| T-2 h | Canal y puente abiertos; tablero de seguimiento; monitorización de ambos sistemas visible; estado verde de todos los componentes |

### 3.2 Centro de mando

| Elemento | Práctica |
|---|---|
| Canal de coordinación | Canal único para el corte (actualizaciones de pasos, decisiones); canal separado para interesados |
| Puente de voz | Abierto durante toda la ventana |
| Tablero de seguimiento | Pasos con estado (pendiente, en curso, terminado, bloqueado), hora prevista frente a real |
| Paneles | Retraso de replicación, conexiones por sistema, errores de aplicaciones, latencia, recursos |
| Cronología | Registro con hora real de inicio/fin de cada paso y cada decisión (base del informe posterior) |
| Reglas | Una acción a la vez (salvo pasos paralelos previstos), anunciar antes de ejecutar, confirmar al terminar |

### 3.3 Congelación de escrituras y procesos

| Elemento | Mecanismo |
|---|---|
| Aplicaciones | Modo mantenimiento o solo lectura en la aplicación; pausa en el pooler (S73D2) |
| Base de datos de origen | Solo lectura (`default_transaction_read_only`, revocación de privilegios de escritura, `ALTER DATABASE ... OPEN READ ONLY` en Oracle o restricción de servicios), cierre de sesiones residuales |
| Trabajos programados | Desactivar en el origen (pg_cron, `DBMS_SCHEDULER`, cron, orquestadores) |
| Integraciones y ETL | Detener entradas (colas, ficheros, APIs) o almacenarlas para procesar después |
| Replicación de salida | CDC hacia otros sistemas (DW, Kafka): reconfigurar para el destino |
| Verificación | Comprobar que no quedan sesiones de escritura ni transacciones abiertas en el origen |

### 3.4 Cambio de conexiones

| Mecanismo | Verificación |
|---|---|
| Pooler (PgBouncer) | Backend cambiado; `SHOW SERVERS` apunta al destino |
| DNS | Resolución desde las redes de las aplicaciones (no solo desde el equipo del DBA); clientes reiniciados si cachean |
| Servicios de Oracle | Servicio iniciado solo en el destino (`srvctl status service`), listeners actualizados |
| Cadenas de conexión de aplicaciones | Despliegue de configuración; reinicio controlado de pools |
| Integraciones externas | Cada sistema conectado confirmado (lista de dependencias, S73D1) |
| Origen | Sin conexiones nuevas de aplicaciones tras el cambio (monitorización de `pg_stat_activity`/`V$SESSION` en el origen) |

---

## 4. Funcionamiento interno: ejecución

### 4.1 Disciplina de ejecución

- **Seguir el runbook**: las desviaciones se anuncian, se deciden y se registran.
- **Controlar el tiempo**: cada paso tiene duración prevista; si un paso excede su tiempo en un margen definido (por ejemplo, +50 %), el responsable del corte evalúa (esperar, corregir, volver).
- **Verificar cada paso** antes de iniciar el siguiente (criterio de finalización).
- **No improvisar en la base de datos de producción**: cualquier acción fuera del runbook se trata como un cambio de emergencia (S71D1) con decisión explícita.
- **Cansancio**: en cortes largos, prever relevos y descansos; las decisiones críticas no se toman con personas agotadas.

### 4.2 Gestión de desviaciones

| Situación | Respuesta |
|---|---|
| Paso más lento de lo previsto | Estimar el tiempo restante; comparar con la ventana y el tiempo de vuelta atrás; decidir |
| Error en un paso con solución conocida (runbook de contingencia) | Aplicar la contingencia prevista |
| Error sin solución conocida | Diagnóstico con plazo (*timebox*); si se agota, vuelta atrás (día 4) |
| Diferencia de validación | Clasificar (falso positivo en vuelo, esperada, error); decisión en el punto de control |
| Ausencia de una persona clave | Suplente previsto |
| Incidente en otro sistema | El responsable del corte evalúa si afecta; posible pausa |

Regla: **la ventana incluye el tiempo de la vuelta atrás**. Si el corte completo dura 2 h y la vuelta atrás 30 min en una ventana de 4 h, la última decisión de continuar debe tomarse con al menos 30 min (más margen) antes del final.

### 4.3 Verificación posterior y apertura

| Verificación | Ejemplo |
|---|---|
| Transacciones de prueba | Alta, modificación y consulta de un pedido de prueba (y su eliminación o marcado) |
| Pruebas de humo de negocio | Usuarios clave ejecutan los procesos críticos |
| Monitorización | Errores de aplicación, latencia, conexiones, replicación del destino (réplicas, DR), backups programados |
| Integraciones | Mensajes y ficheros fluyendo; CDC hacia el DW funcionando |
| Trabajos programados | Activados en el destino, desactivados en el origen |
| Seguridad | Auditoría hacia el SIEM, accesos correctos |

Solo tras estas verificaciones se **abre a los usuarios** y se comunica el fin de la ventana.

### 4.4 Hipercuidado (*hypercare*)

| Aspecto | Práctica |
|---|---|
| Duración | Días o semanas según la criticidad; al menos hasta superar un ciclo de negocio relevante (cierre diario/semanal/mensual) |
| Vigilancia reforzada | Paneles específicos, umbrales de alerta más sensibles, revisión periódica de métricas (latencia, errores, planes) |
| Equipo dedicado | Guardia reforzada con conocimiento de la migración; canal directo con usuarios clave |
| Gestión de incidencias | Triaje rápido: ¿problema de la migración o preexistente? |
| Vuelta atrás disponible | Replicación inversa vigilada hasta el punto de no retorno (día 4) |
| Rendimiento | Revisión diaria de consultas principales (regresiones de plan), estadísticas, bloat, capacidad |
| Comunicación | Informe diario de estado durante el hipercuidado |

### 4.5 Cierre

- **Punto de no retorno** formal (día 4): retirada de la replicación inversa, de los puntos de restauración, aumento de `COMPATIBLE` si procede.
- **Retirada del origen** controlada (S73D1): backup final archivado, accesos revocados, infraestructura y licencias liberadas, inventario actualizado (S71D5).
- **Verificación de los criterios de éxito** (rendimiento, costes, objetivos del proyecto).
- **Revisión post-implantación / lecciones aprendidas** (S70D5, S52D5), incluida la comparación entre los tiempos ensayados y los reales.
- **Documentación** actualizada: ficha de servicio, runbooks operativos del nuevo sistema.

---

## 5. Conceptos técnicos importantes

### 5.1 Plan de comunicación del corte

| Momento | Destinatarios | Contenido |
|---|---|---|
| T-30 / T-7 días | Usuarios, integraciones, soporte | Fecha, ventana, impacto esperado, qué deben hacer |
| T-1 día | Todos los anteriores | Recordatorio y confirmación |
| T0 | Usuarios, interesados | Inicio de la ventana |
| Durante | Interesados | Hitos (cada hora o en cada fase) |
| Fin de la ventana | Todos | Servicio disponible en el nuevo sistema, cómo informar de problemas |
| Vuelta atrás (si ocurre) | Todos | Servicio restablecido en el sistema anterior; siguiente paso |
| Hipercuidado | Interesados | Informe diario |
| Cierre | Todos | Migración completada |

### 5.2 Indicadores del corte

| Indicador | Uso |
|---|---|
| Duración real frente a ensayada por fase | Precisión de la planificación |
| Interrupción efectiva de escrituras y de lecturas | Cumplimiento del objetivo de parada |
| Desviaciones del runbook | Calidad del runbook y de los ensayos |
| Incidencias en hipercuidado (por severidad y causa) | Calidad de la migración |
| Pérdida de datos | Objetivo: cero |
| Cumplimiento de SLO en las semanas posteriores | Estabilidad del destino |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Runbook genérico, no ensayado | Improvisación, errores, ventana excedida |
| Sin puntos de decisión con criterios | Seguir adelante por inercia (coste hundido) |
| Ventana sin margen para la vuelta atrás | Imposible volver a tiempo |
| Olvidar trabajos programados o integraciones | Procesos duplicados (en ambos sistemas) o detenidos |
| Escrituras que llegan al origen tras el cambio | Pérdida de datos o divergencia |
| Abrir a usuarios sin verificación posterior | Problemas descubiertos por los usuarios |
| Equipo agotado | Errores humanos en momentos críticos |
| Comunicación insuficiente | Usuarios sorprendidos, integraciones fallidas |
| Hipercuidado demasiado corto | Problemas del primer cierre mensual sin equipo preparado |
| Retirar el origen antes del punto de no retorno formal | Sin vuelta atrás ante problemas tardíos |

### 5.4 Automatización del corte

| Práctica | Beneficio |
|---|---|
| Scripts idempotentes por fase | Repetibles y reanudables tras un fallo |
| Comprobaciones automáticas de criterios de finalización | Menos dependencia de la observación manual |
| Ejecución desde una canalización o herramienta de orquestación | Registro automático de quién ejecutó qué y cuándo |
| "Botón" de vuelta atrás preparado | Reacción rápida y probada |
| Mismos scripts en ensayos y en producción | Lo ensayado es lo ejecutado |

---

## 6. Ejemplos ilustrativos

### 6.1 Extracto de runbook de corte (PostgreSQL 13 → 17 con replicación lógica)

| # | T± | Paso | Responsable / verificador | Criterio de finalización | Duración |
|---|---|---|---|---|---|
| 1 | T-02:00 | Abrir canal, puente y tablero; confirmar participantes | Resp. corte | Todos presentes | 10 min |
| 2 | T-01:30 | Verificar estado verde: retraso < 5 s, validación continua sin diferencias, backups OK | DBA destino / Líder técnico | Panel verde | 15 min |
| 3 | T-00:15 | Comunicación de inicio a interesados | Comunicación | Mensaje enviado | — |
| 4 | T0 | Activar modo mantenimiento en aplicaciones (solo lectura) | Aplicación | Banner visible, escrituras rechazadas | 2 min |
| 5 | T+00:02 | Desactivar trabajos en el origen (`cron.unschedule`/cron SO) e integraciones de entrada | DBA origen / Integraciones | Lista de trabajos desactivados | 5 min |
| 6 | T+00:07 | `PAUSE erp` en PgBouncer; origen en solo lectura; cerrar sesiones de escritura | DBA origen | 0 sesiones de escritura en `pg_stat_activity` | 2 min |
| 7 | T+00:09 | Esperar retraso 0 del slot `mig_sub` | DBA destino | `confirmed_flush_lsn` = LSN actual | 1 min |
| 8 | T+00:10 | Sincronizar secuencias (script `seq_sync_v3.sql`) | DBA destino | 214 secuencias ajustadas, sin errores | 1 min |
| 9 | T+00:11 | Validación crítica (recuentos de control y hash de 12 tablas críticas) | DBA / Validador | 0 diferencias | 5 min |
| **D1** | T+00:16 | **Decisión: abrir el destino** (criterios: pasos 7–9 OK) | **Resp. corte + Líder técnico** | Decisión registrada | — |
| 10 | T+00:17 | Crear replicación inversa (`vuelta_sub`; en el origen, con `SET default_transaction_read_only = off` solo en esa sesión, S73D4) y retirar `mig_sub` | DBA destino/origen | `vuelta_sub` activa | 3 min |
| 11 | T+00:20 | Cambiar backend de PgBouncer a pg17, `RELOAD`, `RESUME` | DBA destino | `SHOW SERVERS` → pg17 | 1 min |
| 12 | T+00:21 | Activar trabajos e integraciones en el destino | DBA destino / Integraciones | Lista activada | 5 min |
| 13 | T+00:26 | Transacciones de prueba y pruebas de humo de negocio | Validadores de negocio | Casos críticos OK | 15 min |
| **D2** | T+00:41 | **Decisión: apertura a usuarios** | **Resp. corte + Negocio** | Decisión registrada | — |
| 14 | T+00:42 | Desactivar modo mantenimiento; comunicación de fin | Aplicación / Comunicación | Usuarios operando | 3 min |
| VA-1 | — | Vuelta atrás antes de D1: reabrir origen y `RESUME` contra pg13 | DBA origen | Origen operativo | ~10 min |
| VA-2 | — | Vuelta atrás tras D1: procedimiento con replicación inversa (S73D4) | DBA | Origen operativo sin pérdida | ~20 min |

**Qué representa:** un runbook ejecutable: pasos numerados con hora relativa, responsables, criterios objetivos de finalización, duraciones medidas en los ensayos, puntos de decisión explícitos y procedimientos de vuelta atrás referenciados.

### 6.2 Verificación de ausencia de escrituras en el origen

```sql
-- PostgreSQL (origen): sesiones que no son de solo lectura o con transacción de escritura abierta
SELECT pid, usename, application_name, client_addr, state, backend_xid, left(query, 80) AS consulta
FROM   pg_stat_activity
WHERE  backend_type = 'client backend' AND pid <> pg_backend_pid()
  AND  (backend_xid IS NOT NULL OR state = 'idle in transaction');

-- Confirmar que el LSN del origen no avanza (salvo actividad interna mínima) durante 60 s
SELECT pg_current_wal_lsn();   -- repetir y comparar
```

```sql
-- Oracle (origen): base de datos abierta en solo lectura o sin sesiones de usuario activas
SELECT open_mode FROM v$database;
SELECT sid, serial#, username, program, status FROM v$session
WHERE  type = 'USER' AND username NOT IN ('SYS', 'SYSTEM') ORDER BY status;
SELECT current_scn FROM v$database;   -- repetir y comparar
```

**Qué representa:** la congelación de escrituras se **verifica**, no se supone: sin transacciones de escritura activas y con el LSN/SCN estable; es la condición para que la sincronización final sea completa y la vuelta atrás antes de abrir el destino no pierda datos.

### 6.3 Mensajes de comunicación

```text
 [T-7 días] Asunto: Migración de la plataforma ERP — domingo 15/02, 02:00–04:00 (hora peninsular)
 El domingo 15 de febrero, entre las 02:00 y las 04:00, el ERP estará en modo de solo consulta durante la migración a la
 nueva plataforma. Las operaciones de alta y modificación no estarán disponibles durante ese intervalo (estimado 45 min).
 Integraciones: los ficheros recibidos durante la ventana se procesarán automáticamente al finalizar.
 Contacto: canal #migracion-erp / mesa de servicio.

 [Fin] Asunto: Migración del ERP completada — servicio disponible (02:47)
 La migración ha finalizado correctamente y el ERP está disponible con normalidad desde las 02:47. Si detecta cualquier
 anomalía, comuníquelo a la mesa de servicio indicando "MIGRACIÓN ERP". El equipo permanecerá en vigilancia reforzada
 durante las próximas dos semanas.
```

**Qué representa:** comunicación anticipada con impacto concreto, instrucciones para integraciones y canal de contacto, y cierre con instrucciones para reportar anomalías durante el hipercuidado.

### 6.4 Panel de hipercuidado (indicadores)

```text
 HIPERCUIDADO MIG-ERP — Día 3
 Latencia p95 transacciones críticas: 38 ms (línea base origen 41 ms)             OK
 Errores de aplicación (5xx relacionados con BD): 0,01 % (objetivo < 0,05 %)      OK
 Consultas con regresión de plan detectadas: 1 (informe mensual) → estadísticas extendidas aplicadas   EN SEGUIMIENTO
 Replicación inversa a origen (vuelta atrás): retraso medio 0,8 s, máx. 4 s        OK
 Réplicas y DR del destino: al día; backup completo y prueba de restauración OK     OK
 Incidencias abiertas: 2 (SEV4: formato de fecha en un informe; SEV3: trabajo nocturno 20 % más lento)
 Próximo hito: cierre semanal (día 5); punto de no retorno previsto D+14 tras facturación quincenal
```

**Qué representa:** la vigilancia estructurada tras el corte: rendimiento frente a la línea base, errores, regresiones, estado de la vuelta atrás, protección del destino e incidencias, con los hitos de negocio que deben superarse antes del punto de no retorno.

### 6.5 Informe de cierre del corte (resumen)

```text
 INFORME DE CORTE — MIG-ERP (PostgreSQL 13 → 17)
 Ventana: 02:00–04:00 · Interrupción de escrituras para los usuarios: 47 min (ensayo: 45 min) · Lecturas: sin interrupción
 Desviaciones: paso 9 (validación) +2 min por revalidación de un bloque con fila en vuelo (falso positivo)
 Decisiones: D1 02:18 continuar · D2 02:43 abrir a usuarios (servicio disponible 02:47)
 Pérdida de datos: ninguna (validación posterior completa D+1 sin diferencias)
 Hipercuidado: 14 días; 6 incidencias (0 SEV1/SEV2); 1 regresión de plan corregida
 Punto de no retorno: D+14 (comité 01/03) — replicación inversa retirada, origen apagado, backup final archivado (7 años)
 Criterios de éxito: versión soportada ✔ · latencia ≤ línea base ✔ · coste −12 % ✔
 Lecciones: mover la validación de hashes a la convivencia; añadir comprobación de DNS desde la red de aplicaciones
```

**Qué representa:** el cierre documentado con tiempos reales frente a ensayados, decisiones, resultado, hipercuidado, punto de no retorno, criterios de éxito y lecciones aprendidas para futuras migraciones.

---

## 7. El corte en PostgreSQL y Oracle

| Paso | PostgreSQL | Oracle |
|---|---|---|
| Congelar escrituras | `default_transaction_read_only`, revocación, `PAUSE` en PgBouncer | `ALTER DATABASE OPEN READ ONLY` (con reinicio en modo apropiado), parada de servicios, `ALTER SYSTEM QUIESCE RESTRICTED` (con Resource Manager) |
| Desactivar trabajos | `cron.unschedule` / `cron.alter_job` (pg_cron), cron del SO | `DBMS_SCHEDULER.DISABLE`, `JOB_QUEUE_PROCESSES = 0` |
| Sincronización final | Retraso 0 de la suscripción/slot | Data Guard (switchover), GoldenGate (retraso 0, `LAG`) |
| Secuencias | `setval` por script | GoldenGate/secuencias según método; ajuste manual |
| Cambio de conexiones | PgBouncer, DNS, `target_session_attrs` | Servicios (`srvctl`), Data Guard con servicios por rol, FAN, DNS |
| Verificar origen sin escrituras | `pg_stat_activity`, LSN estable | `V$SESSION`, SCN estable, `OPEN_MODE` |

---

## 8. Enfoque profesional DBA

- **Construir un runbook ejecutable**, ensayado y versionado, con responsables, criterios y tiempos.
- **Preparar el corte con antelación** (T-30 a T-1) y llegar con todo en verde.
- **Organizar el centro de mando** con roles claros, cronología y tableros.
- **Verificar la congelación** de escrituras y procesos antes de sincronizar.
- **Decidir en los puntos previstos** con criterios objetivos, reservando tiempo para la vuelta atrás.
- **Verificar antes de abrir** a los usuarios.
- **Mantener un hipercuidado** que cubra los ciclos de negocio relevantes.
- **Cerrar formalmente**: punto de no retorno, retirada del origen, criterios de éxito y lecciones aprendidas.

---

## 9. Consideraciones técnicas

- **La ventana** debe incluir el tiempo de la vuelta atrás y un margen.
- **El DNS** puede no reflejar el cambio en clientes con caché.
- **Los trabajos programados e integraciones** son una fuente habitual de errores en el corte.
- **`default_transaction_read_only`** puede anularlo una sesión: complementar con privilegios o red.
- **Abrir Oracle en solo lectura** requiere reiniciar en modo `MOUNT` y abrir `READ ONLY` (o usar otras técnicas de quiesce).
- **Las decisiones críticas** no deben tomarse con equipos agotados.

---

## 10. Resumen conceptual

- **Cutover**: transición controlada del origen al destino; momento de mayor riesgo de la migración.
- **Runbook**: secuencial, con responsables, comandos exactos, criterios de finalización, puntos de decisión y vuelta atrás; ensayado y versionado.
- **Fases**: preparación (T-30 a T-1), congelación, sincronización final, validación crítica, cambio de conexiones, verificación, apertura, hipercuidado, cierre.
- **Centro de mando** con roles (responsable del corte, líder técnico, ejecutores, validadores, escriba, comunicación, negocio).
- **Gestión de desviaciones** con plazos y reserva de tiempo para volver; **comunicación** planificada.
- **Hipercuidado** hasta superar ciclos de negocio y **cierre** con punto de no retorno, retirada del origen y lecciones aprendidas.

---

## 11. Referencias y documentación

- [PostgreSQL — Logical Replication: Monitoring](https://www.postgresql.org/docs/current/logical-replication-monitoring.html)
- [PgBouncer — Usage (PAUSE, RESUME, RELOAD)](https://www.pgbouncer.org/usage.html)
- [pg_cron — documentación](https://github.com/citusdata/pg_cron)
- [Oracle Data Guard Broker 19c — Switchover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database Administrator's Guide 19c — Quiescing a Database / Opening a Database in Read-Only Mode](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/starting-up-and-shutting-down.html)
- [Oracle Zero Downtime Migration — documentación](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/)
- [Google SRE Book — Managing Incidents (estructura de mando aplicable a cortes)](https://sre.google/sre-book/managing-incidents/)
