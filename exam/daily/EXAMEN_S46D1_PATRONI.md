# Examen diario — Semana 46, Día 1: Patroni

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 46, Día 1: *Patroni*), `FUNDAMENTALS/S46D1_PATRONI.md`.
- **Motores involucrados:** PostgreSQL, con Patroni como gestor de alta disponibilidad.
- **Temas incluidos (nivel de comprensión y operación):**
  - Problemas que resuelve y problemas que no.
  - Clave de líder, TTL y ciclo de alta disponibilidad.
  - Agente, almacén distribuido (DCS), API REST y `patronictl`.
  - Configuración local y dinámica.
  - Arranque, *slots*, modo síncrono y reincorporación.
  - Etiquetas y modo mantenimiento.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Interior de etcd → Semana 46, Día 2; HAProxy → Día 3; secuencia de *failover* → Día 4; *split-brain* y *watchdog* en detalle → Día 5.
  - PgBouncer → Semana 50; operadores de Kubernetes → Semana 59.
  - Replicación física, *slots* y modo síncrono (Semana 44) se dan por conocidos.

---

## Sección teórica

1. ¿Qué preguntas debe responder un sistema de alta disponibilidad automática? Indica cuáles delega Patroni en el DCS.

2. ¿Qué es la clave de líder y por qué tiene un tiempo de vida?

3. ¿Qué hace un primario que no consigue renovar su clave? ¿Por qué?

4. Describe lo que hace un agente en cada ciclo, según sea líder o réplica.

5. ¿Por qué debe cumplirse `loop_wait + 2 × retry_timeout ≤ ttl`?

6. ¿Por qué no se debe gestionar PostgreSQL con `systemctl` o `pg_ctl` en un nodo de Patroni?

7. Diferencia la configuración local y la dinámica. ¿Por qué se evita `ALTER SYSTEM`?

8. ¿Qué garantiza que `/primary` responda 200, frente a comprobar solo el puerto 5432?

9. Enumera cuatro cosas que Patroni no hace.

---

## Sección práctica

**Ejercicio 1. Interpretar el estado.**

```text
| Member | Role         | State     | TL | Lag in MB |
| pg1    | Leader       | running   |  4 |           |
| pg2    | Sync Standby | streaming |  4 |         0 |
| pg3    | Replica      | streaming |  4 |       850 |
```

a) ¿Qué papel tiene cada nodo?
b) Si cae `pg1`, ¿quién debe sustituirlo y con qué pérdida?
c) ¿Qué investigas en `pg3`?
d) ¿Qué código devuelve `/primary` en cada nodo? ¿Y `/replica?lag=10MB`?
e) Tras un cambio de líder, ¿qué columna debe cambiar en todos los nodos?

**Ejercicio 2. Validar los tiempos.** Indica si cada combinación es válida y qué efecto tiene:

a) `ttl = 30`, `loop_wait = 10`, `retry_timeout = 10`.
b) `ttl = 20`, `loop_wait = 10`, `retry_timeout = 10`.
c) `ttl = 60`, `loop_wait = 10`, `retry_timeout = 20`.
d) El negocio pide un cambio "en cinco segundos". ¿Qué riesgo explicas?

**Ejercicio 3. Elegir etiquetas y modos.**

a) Un nodo en otra región que nunca debe promoverse automáticamente.
b) Un nodo de informes que no debe recibir las lecturas de la aplicación.
c) Una réplica que replica desde `pg2`.
d) No se puede perder ninguna transacción confirmada, pero las escrituras deben seguir si cae la réplica síncrona. ¿Qué modo eliges y qué riesgo queda?
e) Igual, pero nunca se debe confirmar sin réplica síncrona.

**Ejercicio 4. Operar el clúster.** Escribe el comando o describe la acción:

a) Pasar el liderazgo de `pg1` a `pg2` esta noche, de forma planificada.
b) Cambiar `work_mem` a 64 MB en todos los nodos.
c) Cambiar un parámetro que exige reinicio y completar el cambio.
d) Reconstruir `pg3` desde cero.
e) Preparar una intervención manual y cerrarla correctamente.
f) Un mes después, un fallo no provoca *failover* y aparece `Maintenance mode: on`. Explica y propón una medida.

**Ejercicio 5. Revisar una propuesta.** Dos nodos PostgreSQL, un solo etcd instalado en `pg1`, `watchdog: off`, sin copias "porque hay réplica" y contraseñas escritas en `patroni.yml`.

a) ¿Qué ocurre si cae `pg1`?
b) Enumera cinco defectos.
c) Propón una arquitectura mínima correcta.
d) ¿Qué requisito de `pg_rewind` incluirías desde el arranque inicial?
e) ¿Qué tres elementos vigilarías?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Si ha caído, a quién promover, cómo evitar dos primarios, redirigir y reincorporar. Delega la decisión única de líder. |
| T2 | Permiso exclusivo y temporal: caduca si el líder desaparece. |
| T3 | Se degrada, para no coexistir con otro líder. |
| T4 | Renueva o se degrada; sigue al líder o compite si no lo hay; publica su estado. |
| T5 | Permite reintentar o degradarse antes de que caduque la clave. |
| T6 | El agente controla su arranque y su papel: las órdenes externas crean contradicciones. |
| T7 | Un nodo frente a todo el clúster; `postgresql.auto.conf` tiene prioridad y crea diferencias. |
| T8 | Que el nodo tiene la clave de líder, no solo que responde. |
| T9 | Balanceo, agrupación de conexiones, copias o protección ante errores lógicos. |
| P1 | a) Primario, réplica síncrona y réplica asíncrona. b) `pg2`, sin perder lo confirmado. c) Conflictos, disco, red o carga. d) 200, 503 y 503; no 200 en `pg1`, 200 en `pg2` y no 200 en `pg3`. e) TL. |
| P2 | a) Válida: 30 ≤ 30. b) No: 30 supera 20. c) Válida: 50 ≤ 60, con detección más lenta. d) Falsos cambios por pausas breves. |
| P3 | a) `nofailover: true`. b) `noloadbalance: true`, y quizá `nofailover`. c) `replicatefrom: pg2`. d) `synchronous_mode`; mientras no haya réplica síncrona, puede haber pérdida. e) `synchronous_mode_strict`: se bloquean las escrituras. |
| P4 | a) `patronictl switchover` con líder, candidato y hora. b) `edit-config --set postgresql.parameters.work_mem=64MB`. c) Lo mismo, `list` para ver el reinicio pendiente y `restart` coordinado. d) `patronictl reinit`. e) `pause`, intervención, `resume` y comprobación. f) Se olvidó reanudar: alerta de modo mantenimiento. |
| P5 | a) Cae también etcd: `pg2` no se promueve. b) Etcd único y en el mismo servidor, solo dos nodos, sin *watchdog*, sin copias y contraseñas en claro. c) Dos o tres nodos PostgreSQL y tres de etcd repartidos, copias, *watchdog* y enrutamiento. d) Sumas de comprobación o `wal_log_hints`. e) Líder único, retraso, salud del DCS o modo mantenimiento. |
