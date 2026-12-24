# Examen diario — Semana 67, Día 2: Consistencia

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 67, Día 2: *Consistencia*), `FUNDAMENTALS/S67D2_CONSISTENCIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de aplicación y elección):**
  - Modelos de consistencia.
  - Garantías de sesión.
  - Confirmación síncrona y lectura en réplicas.
  - Lectura según LSN o SCN.
  - Active Data Guard.
  - Conflictos, cachés y replicación lógica.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - CAP y disponibilidad → Semana 67, Día 3; particionamiento → Día 4; sharding → Día 5.
  - Regiones, latencia, quorum y consenso → Semana 68.
  - Aislamiento, replicación física y lógica (Semanas 44 y 45), Data Guard (Semanas 47 y 48) y relojes (Semana 67, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre consistencia fuerte y eventual?

2. ¿Qué diferencia hay entre aislamiento y consistencia de replicación?

3. ¿Qué garantiza «leer tus propias escrituras»?

4. ¿Qué son las lecturas monótonas?

5. ¿Por qué una réplica síncrona puede devolver un dato antiguo?

6. ¿Qué cambia con `remote_apply` y qué cuesta?

7. ¿Qué diferencia hay entre `remote_write` y `on`?

8. ¿Qué hace `STANDBY_MAX_DATA_DELAY` en Oracle?

9. ¿Qué problema tiene «gana la última escritura»?

---

## Sección práctica

**Ejercicio 1. Elegir la consistencia.** Indica qué garantía hace falta y dónde leerías:

a) Saldo antes de autorizar un pago
b) Perfil que el usuario acaba de editar
c) Catálogo de productos
d) Informe mensual
e) Reserva de la última habitación

**Ejercicio 2. Ajustar la confirmación.** PostgreSQL tiene `synchronous_standby_names = 'ANY 1 (db02, db03)'`.

a) Escribe una transacción que espere a que una réplica aplique el cambio.
b) Escribe otra para registrar visitas sin esperar al disco.
c) Tras la primera, el usuario lee de `db03` y ve el dato antiguo. ¿Por qué puede ocurrir?
d) Propón dos soluciones.
e) Una consulta larga en la réplica retrasa la aplicación. ¿Qué efecto tiene en los `COMMIT` con `remote_apply`?

**Ejercicio 3. Leer según la posición.** La última escritura quedó en `3/5A0001C8`. `db02` ha aplicado `3/59FFFF00` y `db03`, `3/5A000200`.

a) ¿Qué réplica puede atender al usuario?
b) Escribe la consulta que lo comprueba en una réplica.
c) Escribe en pseudocódigo la elección, con un tiempo máximo.
d) ¿Dónde guardas la posición de cada usuario?
e) ¿Qué ventaja tiene frente a enviar al usuario al primario durante 5 segundos?

**Ejercicio 4. Analizar un conflicto.** Dos regiones cambian la misma fila. El reloj de A va 300 ms atrasado; el de B es correcto. A marca 10:00:00.120 y B marca 10:00:00.200.

a) ¿A qué hora real escribió A?
b) ¿Cuál gana si decide la marca de hora?
c) ¿Cuál fue en realidad la última?
d) ¿Avisa el sistema de la pérdida?
e) Propón dos diseños que lo eviten.

**Ejercicio 5. Diagnosticar.**

a) Un comentario aparece, desaparece y vuelve a aparecer al recargar. Explica y corrige.
b) La caché se borra antes del `COMMIT` y conserva un valor antiguo. Describe la secuencia y corrígela.
c) `pedidos` y `lineas` llegan por suscripciones distintas. Un informe muestra líneas sin pedido. Explica.
d) En Oracle, escribe el ajuste que admite 5 segundos de retraso. ¿Qué ocurre si se supera?
e) Una tienda comprueba el stock en una réplica asíncrona y vende de más. Corrige el diseño.
f) Hay 5 copias, se confirma en 3 y se lee de 2. ¿Se cruzan siempre escritura y lectura? ¿Y si se confirma en 2?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Se ve siempre lo último confirmado; las copias coinciden con el tiempo. |
| T2 | Transacciones a la vez; copias de los datos. |
| T3 | El cliente ve lo que acaba de confirmar. |
| T4 | Nunca se vuelve a un estado anterior al ya visto. |
| T5 | Guardó el WAL, pero aún no lo aplicó. |
| T6 | Espera a que se pueda leer; confirmación más lenta. |
| T7 | Recibido y escrito; asegurado en disco. |
| T8 | Limita el retraso aceptado por la sesión. |
| T9 | Descarta cambios válidos y depende de relojes. |
| P1 | a) Fuerte, primario. b) Leer lo propio: primario o réplica comprobada. c) Eventual, réplica. d) Eventual, réplica o almacén. e) Fuerte, actualización atómica en primario. |
| P2 | a) `SET LOCAL synchronous_commit = remote_apply`. b) `SET LOCAL ... = off`. c) Pudo confirmar `db02` y no `db03`. d) Comprobar LSN o exigir ambas; también primario. e) Los retrasa. |
| P3 | a) `db03`. b) `pg_last_wal_replay_lsn()` mayor o igual que la posición. c) Probar réplicas, esperar poco y usar el primario. d) Sesión, cookie firmada o caché. e) Es exacto y no carga el primario sin necesidad. |
| P4 | a) 10:00:00.420. b) B. c) A. d) No, normalmente. e) Una región dueña por fila, regla de negocio o tipos que convergen. |
| P5 | a) Réplicas con distinto retraso: fijar una o comprobar posición. b) Otra lectura recarga lo antiguo antes de confirmar: borrar después. c) Avanzan por separado: una suscripción o esperar a ambas. d) `ALTER SESSION SET STANDBY_MAX_DATA_DELAY = 5`; error `ORA-03172`. e) Restar en el primario con condición. f) No: 3 más 2 no supera 5; tampoco con 2. |
