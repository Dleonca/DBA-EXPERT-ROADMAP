# Examen diario — Semana 44, Día 4: Sync y async

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 44, Día 4: *Sync y async*), `FUNDAMENTALS/S44D4_SYNC_Y_ASYNC.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y decisión):**
  - Recorrido de un `COMMIT` con replicación.
  - Niveles de `synchronous_commit`.
  - `synchronous_standby_names`: prioridad y quórum.
  - Coste de latencia según la distancia.
  - Comportamiento cuando falta el *standby* síncrono.
  - Sincronía por transacción y lectura tras escritura.
  - Garantías reales y supervisión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Análisis de las causas del retraso → Semana 44, Día 5.
  - Degradación y *failover* automáticos → Semana 46; protección en Data Guard → Semana 48.
  - Diseño formal de RPO y RTO → Semana 51.
  - Replicación física y *slots* (Semana 44, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. ¿En qué momento recibe el cliente la confirmación en modo asíncrono y en modo síncrono?

2. Diferencia `remote_write`, `on` y `remote_apply`.

3. ¿Qué ocurre con `synchronous_commit = on` si `synchronous_standby_names` está vacío?

4. ¿Por qué los `COMMIT` esperan indefinidamente si falta el *standby* síncrono?

5. Compara `FIRST n` y `ANY n`.

6. ¿Por qué un *standby* en cascada no puede ser síncrono respecto al primario?

7. ¿Qué diferencia hay entre `synchronous_commit = off` y `fsync = off`?

8. Se cancela un `COMMIT` que esperaba la confirmación síncrona. ¿Está confirmada la transacción?

9. Enumera tres cosas que la replicación síncrona no garantiza.

---

## Sección práctica

**Ejercicio 1. Interpretar configuraciones.** Hay tres *standbys* conectados: `db02`, `db03` y `db04`. Para cada valor, indica a quién se espera y qué ocurre si cae `db02`:

a) `'db02'`
b) `'FIRST 1 (db02, db03)'`
c) `'FIRST 2 (db02, db03, db04)'`
d) `'ANY 2 (db02, db03, db04)'`
e) En d), caen `db02` y `db03`. ¿Qué pasa con las escrituras y con las lecturas?

**Ejercicio 2. Medir el coste.** Prueba con 32 sesiones:

```text
Modo                      TPS      Latencia media
local                     14.820   2,16 ms
on (RTT 0,3 ms)           12.950   2,47 ms
on (RTT 6 ms)              4.210   7,60 ms
```

a) Comprueba la relación entre sesiones, TPS y latencia en la última fila.
b) Calcula la pérdida de TPS en cada modo respecto a `local`.
c) Con 6 ms de RTT, ¿cuál es el límite aproximado de un proceso que confirma fila a fila en una sola sesión?
d) ¿Cómo reducirías ese impacto sin cambiar el modo?
e) ¿Qué recomiendas para una región situada a 80 ms?

**Ejercicio 3. Resolver un bloqueo.** La aplicación "se ha colgado".

```text
  pid  | wait_event_type | wait_event | esperando    | query
 48211 | IPC             | SyncRep    | 00:02:14     | COMMIT
```

`pg_stat_replication` no devuelve filas.

a) ¿Qué ocurre?
b) ¿Qué funciona todavía?
c) Presenta las dos opciones al negocio con su riesgo.
d) Escribe la degradación a asíncrono. ¿Qué pasa con las sesiones en espera?
e) ¿Qué error de diseño lo provocó y cómo lo corriges?
f) ¿Por qué terminar esas sesiones no es una solución segura?

**Ejercicio 4. Aplicar sincronía selectiva.** El sistema guarda pagos y métricas de navegación.

a) Escribe la configuración global para los pagos, con dos candidatos locales.
b) Configura el rol `app_eventos` para que no espere al *standby*.
c) Escribe una transacción de métricas que no espere ni al disco local. ¿Qué se puede perder?
d) Un compañero quiere que una sola transacción sea síncrona, con `synchronous_standby_names` vacío. Responde.
e) Un usuario paga y no ve su pago en la réplica. ¿Qué dos soluciones hay y qué cuesta cada una?

**Ejercicio 5. Elegir la arquitectura.** Requisitos: sin pérdida si falla un servidor local, escrituras disponibles aunque caiga un *standby* y recuperación en otra región, situada a 60 ms, con pérdida de segundos.

a) Propón servidores, ubicación y modo de cada uno.
b) Escribe `synchronous_standby_names`.
c) ¿Qué pérdida hay si cae el primario? ¿Y toda la región?
d) Con quórum, ¿qué compruebas antes de promover?
e) Define tres métricas que vigilar.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tras el disco local; tras la confirmación de los *standbys* requeridos. |
| T2 | Escrito sin sincronizar; sincronizado en disco; aplicado y visible. |
| T3 | Equivale a `local`: no hay a quién esperar. |
| T4 | Confirmar rompería la garantía prometida. |
| T5 | Los de mayor prioridad; cualquiera del grupo, con la latencia del enésimo más rápido. |
| T6 | No está conectado al primario y el intermedio no reenvía su confirmación. |
| T7 | Puede perder las últimas transacciones sin corromper; puede corromper el clúster. |
| T8 | Sí en el primario, sin garantía en el *standby*. |
| T9 | Escrituras disponibles, protección ante errores lógicos o lecturas actuales en todos los *standbys*. |
| P1 | a) `db02`; se detienen las escrituras. b) `db02`; pasa a `db03`. c) `db02` y `db03`; pasan a ser `db03` y `db04`. d) Dos cualesquiera; siguen los otros dos. e) Las escrituras esperan; las lecturas continúan. |
| P2 | a) 32 / 0,0076 ≈ 4.210. b) 12,6 % y 71,6 %. c) Menos de 167 por segundo. d) Agrupar filas por transacción o usar más sesiones. e) Asíncrona, con síncrona local. |
| P3 | a) Falta el único *standby* síncrono. b) Lecturas. c) Esperar sin riesgo o continuar con posible pérdida. d) `ALTER SYSTEM` con valor vacío y `pg_reload_conf()`; se liberan. e) Un solo candidato: añadir otro. f) Ya están confirmadas localmente; la aplicación podría repetirlas. |
| P4 | a) `ANY 1 (db02, db03)` o `FIRST 1`, y `on`. b) `ALTER ROLE app_eventos SET synchronous_commit = local`. c) `SET LOCAL synchronous_commit = off`; las últimas confirmadas. d) No es posible: debe haber *standbys* síncronos definidos. e) `remote_apply` en el síncrono leído, con más latencia; o leer del primario, con más carga. |
| P5 | a) Primario y dos *standbys* locales síncronos; uno remoto asíncrono. b) `ANY 1 (db02, db03)` o `FIRST 1`. c) Ninguna confirmada si se promueve el adecuado; segundos. d) Cuál tiene más WAL recibido. e) Candidatos disponibles, sesiones en `SyncRep` y latencia o retraso remoto. |
