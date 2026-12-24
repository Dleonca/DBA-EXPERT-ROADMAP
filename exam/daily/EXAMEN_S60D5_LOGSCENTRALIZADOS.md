# Examen diario — Semana 60, Día 5: Logs centralizados

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 60, Día 5: *Logs centralizados*), `FUNDAMENTALS/S60D5_LOGS_CENTRALIZADOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Recorrido de los logs y almacenes.
  - Configuración de PostgreSQL y fuentes de Oracle.
  - Logs en Kubernetes.
  - Etiquetas, búsquedas y métricas derivadas.
  - Volumen, retención y privacidad.
  - Correlación de eventos y pgBadger.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Observabilidad integral → Semana 60, Día 6 (no se evalúa).
  - Auditoría y cumplimiento en profundidad → Semanas 65 y 72; gestión de incidentes → Semana 70.
  - Métricas, paneles y alertas (Semana 60, Días 1 a 4), registro en scripts (Semana 53) y bloqueos se dan por conocidos.

---

## Sección teórica

1. ¿Qué aporta un log que no aporta una métrica, y al revés?

2. ¿Por qué se centralizan los logs?

3. ¿Qué diferencia hay entre Loki y Elasticsearch al indexar?

4. ¿Qué ventaja tiene JSON frente al texto con prefijo?

5. ¿Por qué el PID no debe ser una etiqueta?

6. ¿Qué se pierde al eliminar un Pod si no hay almacén central?

7. ¿Por qué importan la zona horaria y la sincronización de relojes?

8. ¿Cuándo es adecuado alertar a partir de un log?

9. ¿Por qué la auditoría debe quedar fuera del control del administrador de la base?

---

## Sección práctica

**Ejercicio 1. Interpretar mensajes.** Indica qué ocurre y tu primera comprobación:

a) `remaining connection slots are reserved`
b) `server process was terminated by signal 9`
c) `checkpoints are occurring too frequently`
d) `archive command failed`
e) `ORA-00257`
f) `ORA-00600`

**Ejercicio 2. Configurar PostgreSQL.** Necesitas diagnosticar lentitud, bloqueos y uso de disco temporal, sin guardar datos personales.

a) Escribe ocho parámetros con valores razonables.
b) Se propone `log_statement = 'all'` de forma permanente. Responde.
c) Se registra `ALTER ROLE app PASSWORD 'Clave2026'`. ¿Qué haces ahora y cómo lo evitas?
d) ¿Qué cambia en la configuración si PostgreSQL está en un contenedor?
e) ¿Qué añade `auto_explain` y qué coste vigilas?

**Ejercicio 3. Calcular y decidir la retención.** `log_connections` y `log_disconnections` generan dos líneas de 200 bytes por conexión. Hay 3.000 conexiones por segundo.

a) Calcula el volumen diario.
b) ¿Qué problema de diseño indica ese número de conexiones y qué propones?
c) Define la retención de operación, auditoría y depuración.
d) Un incidente empezó 12 días antes de detectarse. Los logs duran 7 días. ¿Qué cambias?
e) ¿Qué debe hacer el agente si el almacén central no responde? ¿Qué riesgo tiene?

**Ejercicio 4. Diseñar y consultar.** Usas Loki para `pg-erp`.

a) Clasifica como etiqueta o contenido: clúster, instancia, PID, nivel, consulta, IP, componente.
b) Escribe la búsqueda de errores graves del clúster.
c) Escribe el recuento de interbloqueos por instancia en 15 minutos.
d) Escribe una alerta para cualquier `PANIC`.
e) El log de Oracle divide un mismo evento en varias líneas. ¿Qué configura el agente?

**Ejercicio 5. Reconstruir un incidente.**

```text
09:58:10Z  Despliegue de la aplicación 4.12
10:03 CET  Sin eventos en PostgreSQL
11:01:05 CET  LOG: process 812 still waiting for ShareLock
11:01:40 CET  Aviso del chat: latencia alta
10:02:30Z  FATAL: sorry, too many clients already
11:04 CET  Se cancela la sesión 640
```

a) Ordena los eventos en UTC. CET equivale a UTC+1.
b) Formula la hipótesis más probable.
c) ¿Qué datos necesitas para confirmarla?
d) ¿Por qué el agotamiento de conexiones puede ser una consecuencia?
e) ¿Qué obtendrías con pgBadger y qué con `pg_stat_statements`?
f) Propón dos mejoras para que el próximo diagnóstico sea más rápido.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Detalle de un evento; tendencia barata y continua. |
| T2 | Buscar en todos los sistemas y conservarlos tras un fallo. |
| T3 | Solo etiquetas; texto completo. |
| T4 | Campos claros sin expresiones frágiles. |
| T5 | Demasiados valores distintos. |
| T6 | Los logs guardados en el nodo o contenedor. |
| T7 | Sin ellas se ordenan mal los hechos. |
| T8 | Evento importante sin métrica equivalente. |
| T9 | Evita que pueda alterar las pruebas de sus actos. |
| P1 | a) Conexiones agotadas: sesiones y pooler. b) Normalmente falta de memoria: núcleo y límites. c) `max_wal_size` bajo o carga alta. d) WAL sin archivar: destino y espacio. e) Archivado detenido: FRA o destino lleno. f) Error interno: ADR y soporte. |
| P2 | a) Duración mínima, bloqueos, temporales, checkpoints, autovacuum, formato, DDL y parámetros sin valores. b) No: volumen, coste y privacidad; solo temporal. c) Cambiar la clave y limitar acceso; usar `\password`. d) `stderr`, sin rotación interna. e) Planes; tiempo de medición y volumen. |
| P3 | a) 1,2 MB/s: unos 104 GB al día. b) Conexiones demasiado cortas: usar un pooler. c) Semanas o meses; según norma; horas o días. d) Ampliar al menos por encima de la detección habitual. e) Guardar y reintentar con límite: disco lleno o pérdida. |
| P4 | a) Etiquetas: clúster, instancia, nivel y componente; el resto, contenido. b) Selector, análisis JSON y filtro por nivel. c) `sum by (instance)` de `count_over_time`. d) Recuento mayor que cero, crítica y con runbook. e) Agrupación desde la marca de tiempo. |
| P5 | a) 09:03 sin eventos; 09:58:10 despliegue; 10:01:05 espera; 10:01:40 aviso; 10:02:30 sin conexiones; 10:04 cancelación. b) Un cambio del despliegue mantiene un bloqueo. c) Sesión 640, consulta, objeto, migración y evolución posterior. d) Las sesiones bloqueadas no liberan su conexión. e) Momento y evento; coste acumulado por consulta. f) UTC, anotación de despliegues, límites de espera e identificadores. |
