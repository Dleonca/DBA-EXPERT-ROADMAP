# Examen diario — Semana 61, Día 5: Monitoring

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 61, Día 5: *Monitoring*), `FUNDAMENTALS/S61D5_MONITORING.md`.
- **Motores involucrados:** PostgreSQL, Aurora PostgreSQL y Oracle Database en AWS.
- **Temas incluidos (nivel de diagnóstico y diseño):**
  - CloudWatch, Enhanced Monitoring y Performance Insights.
  - Sesiones activas medias y esperas.
  - Alarmas y eventos.
  - Logs del motor.
  - Integración con Prometheus y Grafana.
  - Tamaño, coste y permisos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arquitectura AWS completa → Semana 61, Día 6 (no se evalúa).
  - Supervisión en Azure y OCI, e IAM → Semana 62; SLO, capacidad y costes en la gestión → Semana 71.
  - Prometheus, Grafana, Alertmanager y logs (Semana 60), esperas y memoria (Semana 39) se dan por conocidos.

---

## Sección teórica

1. ¿Qué ves en Enhanced Monitoring que no ves en las métricas básicas de CloudWatch?

2. ¿Qué mide la media de sesiones activas y con qué se compara?

3. ¿Por qué el tipo de espera importa más que el porcentaje de CPU?

4. ¿Por qué una memoria libre baja puede ser normal en Aurora?

5. ¿Qué diferencia hay entre una alarma por métrica y un evento de RDS?

6. ¿Por qué debes decidir cómo tratar los datos ausentes?

7. ¿Qué ventajas e inconvenientes tiene usar solo herramientas de AWS?

8. ¿Qué límites de E/S debes revisar además del disco?

9. ¿Performance Insights sustituye la licencia de AWR y ASH? Explica.

---

## Sección práctica

**Ejercicio 1. Elegir la fuente.** ¿Dónde miras?

a) Qué consulta generó la carga a las 10:20
b) Qué proceso del sistema consumió memoria, con detalle de segundos
c) Hora exacta de un failover
d) Tendencia de almacenamiento de seis meses
e) Texto de un error de PostgreSQL
f) Mantenimiento anunciado por AWS

**Ejercicio 2. Interpretar la carga.** Una instancia tiene 8 vCPU. Explica cada caso y tu siguiente paso:

a) 1 sesión activa media
b) 8 sesiones, casi todas en CPU
c) 25 sesiones, 20 esperando `Lock:transactionid`
d) 14 sesiones, 11 esperando `IO:DataFileRead`
e) Instancia `db.t4g`: CPU baja, consultas lentas y saldo de créditos en cero

**Ejercicio 3. Diseñar alarmas.** `pg-erp-prod` tiene 500 GB asignados y 1.000 conexiones máximas.

a) Define seis alarmas con umbral, duración y severidad.
b) Escribe la orden para la alarma de espacio, al 15 %.
c) Se borran 100 GB de margen en dos horas. ¿Por qué el umbral fijo es insuficiente y qué añades?
d) El autoescalado está activo. ¿Se puede quitar la alarma?
e) ¿Qué eventos envías a la guardia y por qué canal?

**Ejercicio 4. Diagnosticar un incidente.** A las 10:05 crece la latencia.

| Dato | Antes | 10:05 |
|---|---|---|
| IOPS totales | 4.000 | 12.000 |
| Latencia de lectura | 1 ms | 18 ms |
| Cola de disco | 2 | 60 |
| CPU | 35 % | 40 % |
| IOPS configuradas | 12.000 | 12.000 |

a) ¿Cuál es el cuello de botella?
b) ¿Qué espera predomina, probablemente?
c) ¿Cómo encuentras la consulta responsable?
d) Compara subir las IOPS con optimizar la consulta.
e) Escribe una consulta de Logs Insights que cuente las sentencias de más de cinco segundos cada 15 minutos.

**Ejercicio 5. Integrar y optimizar.**

a) Dibuja cómo llegan a Grafana las métricas de AWS y las del motor.
b) ¿Qué permisos concedes al exporter de CloudWatch y cuáles nunca?
c) Una instancia de 16 vCPU tiene 0,8 sesiones activas y 9 % de CPU durante un mes. ¿Qué propones y qué compruebas antes?
d) La factura de logs se duplica. Da dos causas y dos medidas.
e) En Aurora Standard sube mucho `VolumeReadIOPs`. ¿Qué significa para el coste y qué investigas?
f) Diseña un panel de seis elementos para varias bases RDS.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Procesos, memoria y CPU del sistema, con más detalle. |
| T2 | Sesiones que trabajan o esperan; con las vCPU. |
| T3 | Señala qué detiene el trabajo. |
| T4 | `shared_buffers` ocupa mucha memoria por diseño. |
| T5 | Cruce de un umbral; hecho comunicado por el servicio. |
| T6 | La falta de datos también puede ser un fallo. |
| T7 | Poco mantenimiento; paneles separados y coste. |
| T8 | Los de la clase de instancia y sus créditos. |
| T9 | No: su uso directo sigue exigiendo licencia. |
| P1 | a) Performance o Database Insights. b) Enhanced Monitoring. c) Eventos de RDS. d) CloudWatch. e) CloudWatch Logs. f) AWS Health. |
| P2 | a) Capacidad libre. b) CPU cerca del límite: consultas principales. c) Bloqueo: sesión que bloquea. d) Lecturas de disco: planes, caché e IOPS. e) CPU limitada: optimizar o cambiar de clase. |
| P3 | a) Espacio, WAL, conexiones, CPU, retraso y XID. b) `FreeStorageSpace` menor de 75 GB, en bytes, con datos ausentes tratados. c) No mide la velocidad: previsión o tendencia. d) No: hay máximo y pausas. e) Failover, fallo, reinicio y poco espacio; EventBridge y SNS. |
| P4 | a) Se alcanzó el límite de IOPS. b) `IO:DataFileRead`. c) SQL principal por carga en ese intervalo. d) Rápido con coste; corrige la causa: pueden combinarse. e) Filtrar duración, extraer milisegundos y agrupar cada 15 minutos. |
| P5 | a) CloudWatch con exporter y PostgreSQL con otro, hacia Prometheus y Grafana. b) Lectura de métricas y descripción; nunca modificar ni borrar. c) Reducir la clase; picos, memoria, E/S y margen de failover. d) Registro excesivo o retención; ajustar nivel y caducidad. e) Más cobro por E/S: consultas, caché e índices. f) Estado, carga por vCPU, espacio, conexiones, retraso y copias. |
