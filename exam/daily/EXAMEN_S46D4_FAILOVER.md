# Examen diario — Semana 46, Día 4: Failover

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 46, Día 4: *Failover*), `FUNDAMENTALS/S46D4_FAILOVER.md`.
- **Motores involucrados:** PostgreSQL gestionado con Patroni, etcd y HAProxy.
- **Temas incluidos (nivel de análisis y operación):**
  - Fases y duración de un *failover*.
  - Pérdida de datos según el tipo de replicación.
  - Elección del candidato y `maximum_lag_on_failover`.
  - Comportamiento ante distintos fallos.
  - *Failover* manual y falsos cambios.
  - Reincorporación, normalización y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Split-brain*, *watchdog* y modo *failsafe* en detalle → Semana 46, Día 5.
  - Automatización ampliada → Semana 50; RPO, RTO y recuperación ante desastres → Semana 51; *failover* en Data Guard → Semanas 47 y 48.
  - Patroni, etcd y HAProxy (Semana 46, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. Enumera las fases de un *failover*, desde el fallo hasta la normalización.

2. ¿Qué componentes suman el tiempo de interrupción?

3. ¿Qué se gana y qué se arriesga al reducir `ttl`?

4. ¿Qué condiciones debe cumplir una réplica para intentar ser líder?

5. ¿Por qué Patroni puede preferir quedarse sin primario?

6. ¿Cómo influye el WAL recibido pero no aplicado en la promoción?

7. ¿Qué es un falso *failover* y qué consecuencias tiene?

8. ¿Qué hace Patroni si PostgreSQL se detiene, pero el agente sigue vivo?

9. ¿Por qué un *failover* que nunca se ha probado no es una garantía?

---

## Sección práctica

**Ejercicio 1. Construir la cronología.** `ttl = 30 s`, `loop_wait = 10 s`. El primario cae 5 segundos después de renovar su clave. El candidato debe aplicar 1.200 MB de WAL a 100 MB/s. HAProxy comprueba cada 3 s con `rise 2`.

a) ¿Cuándo caduca la clave?
b) ¿Entre qué instantes detectarán la ausencia las réplicas?
c) ¿Cuánto tarda en aplicar el WAL pendiente?
d) Calcula la interrupción en el peor caso, sin contar la reconexión.
e) ¿Qué factor reducirías primero, sin tocar `ttl`?

**Ejercicio 2. Elegir al candidato.** `maximum_lag_on_failover` es de 1 MB. Cae `pg1`:

| Nodo | Retraso | Etiquetas |
|---|---|---|
| pg2 | 12 MB | ninguna |
| pg3 | 0,4 MB | ninguna |
| pg4 | 0 MB | `nofailover: true` |

a) ¿Quién se promueve y por qué no los otros?
b) ¿Qué datos pueden perderse con replicación asíncrona?
c) `pg3` también está caído. ¿Qué ocurre?
d) Escribe el *failover* manual e indica quién debe aprobarlo.
e) ¿Qué alternativa hay antes de forzarlo?
f) Con modo síncrono y `pg3` como réplica síncrona, ¿qué cambia?

**Ejercicio 3. Predecir el comportamiento.** Indica qué hace Patroni:

a) Se apaga el servidor del primario.
b) El proceso de PostgreSQL muere, pero el servidor está bien.
c) Cae uno de los tres miembros de etcd.
d) Caen dos de los tres miembros de etcd.
e) El primario pierde la red con todos.
f) Cae una réplica asíncrona.

**Ejercicio 4. Investigar un cambio.** A las 03:12 hubo una promoción. El servidor antiguo nunca se apagó: hubo una pausa de 40 segundos de la máquina virtual durante una copia del hipervisor. La replicación es asíncrona.

a) ¿Cómo se clasifica este suceso?
b) ¿Qué ocurrió con la clave de líder?
c) El equipo quiere subir `ttl` a 120. Valora la propuesta.
d) ¿Qué otra medida actúa sobre la causa?
e) Hay pagos confirmados solo en `pg1`. ¿Qué haces antes de que se reincorpore?

**Ejercicio 5. Normalizar y probar.**

a) Escribe la lista de comprobaciones después de un *failover*.
b) `pg1` vuelve, pero `pg_rewind` falla. ¿Qué opciones hay?
c) Diseña una prueba que mida la interrupción y la pérdida de datos.
d) El cliente registró 1.840 inserciones confirmadas y en el nuevo primario hay 1.836. Interpreta.
e) Propón un calendario de tres pruebas de dificultad creciente y su criterio de éxito.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Fallo, detección, decisión, promoción, reconfiguración, reincorporación y normalización. |
| T2 | Caducidad, ciclo, WAL pendiente, balanceador y reconexión. |
| T3 | Detección más rápida; más falsos cambios. |
| T4 | Sin `nofailover`, sana, retraso permitido, la más avanzada y síncrona si procede; sin líder sano. |
| T5 | Evita perder más datos de lo permitido o tener dos primarios. |
| T6 | Debe aplicarse antes de abrir: alarga la interrupción. |
| T7 | Promoción con un primario sano; interrupción y posible pérdida. |
| T8 | Intenta reiniciarlo hasta `primary_start_timeout`; después permite el cambio. |
| T9 | No se conocen tiempos, errores ni reacción de la aplicación. |
| P1 | a) A los 25 s. b) Entre 25 y 35 s. c) 12 s. d) 35 + 12 + 6 = 53 s. e) El WAL pendiente: conflictos o rendimiento de la réplica. |
| P2 | a) `pg3`: `pg2` supera el límite y `pg4` está excluido. b) Lo confirmado que no recibió, hasta alrededor de 0,4 MB. c) No hay candidato: queda sin primario. d) `patronictl failover --candidate pg2`; el responsable del negocio. e) Recuperar `pg1` o valorar `pg4`, que tiene todos los datos. f) Solo se promueve la síncrona, sin perder lo confirmado. |
| P3 | a) Caduca la clave y promueve una réplica. b) Reinicia localmente. c) Nada: hay quórum. d) El primario se degrada y no hay otro. e) Se degrada; se promueve uno en el lado con quórum. f) No hay cambio. |
| P4 | a) Falso *failover*. b) Caducó durante la pausa. c) Evita este caso, pero alarga los fallos reales. d) Evitar pausas del hipervisor en estos servidores. e) Aislar y copiar `pg1`, analizar su WAL y conciliar: `pg_rewind` los descarta. |
| P5 | a) Líder, réplicas, sincronía, HAProxy, aplicación, archivado, copia, *slots* y causa. b) `patronictl reinit` o eliminación automática configurada. c) Inserciones numeradas por el punto de escritura, con registro de confirmaciones y huecos. d) Cuatro transacciones confirmadas perdidas: coherente con modo asíncrono. e) *Switchover*, apagado del primario y aislamiento con carga; tiempos y datos dentro del objetivo. |
