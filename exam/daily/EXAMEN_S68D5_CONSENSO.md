# Examen diario — Semana 68, Día 5: Consenso

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 68, Día 5: *Consenso*), `FUNDAMENTALS/S68D5_CONSENSO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de comprensión y operación):**
  - Propiedades y límites del consenso.
  - Paxos y Raft.
  - Elección de líder y confirmación.
  - Lecturas linealizables.
  - Operación de etcd.
  - Raft en bases distribuidas y Oracle 23ai.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño completo de arquitectura → Semana 68, Día 6 (no se evalúa).
  - Extensiones → Semana 69; diagnóstico y gestión de incidentes → Semana 70.
  - Patroni (Semana 46), Data Guard (Semanas 47 y 48), sistemas distribuidos y sharding (Semana 67), latencia y quorum (Semana 68, Días 3 y 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve el consenso?

2. ¿Qué diferencia hay entre seguridad y vivacidad?

3. ¿Qué papel tiene el líder en Raft?

4. ¿Qué es un término (*term*)?

5. ¿Por qué el tiempo de elección es aleatorio?

6. ¿Cuándo se considera confirmada una entrada nueva?

7. ¿Qué diferencia hay entre consenso y confirmación en dos fases?

8. ¿Por qué una réplica síncrona no equivale a consenso?

9. ¿Por qué las bases distribuidas usan muchos grupos Raft?

---

## Sección práctica

**Ejercicio 1. Seguir una elección.** N1, líder del término 5, cae. Los últimos registros de los otros cuatro nodos son:

| Nodo | Término | Índice |
|---|---|---|
| N2 | 5 | 80 |
| N3 | 5 | 82 |
| N4 | 4 | 90 |
| N5 | 5 | 79 |

a) N2 se presenta en el término 6. ¿Quién puede votarle?
b) ¿Puede ganar?
c) ¿Puede ganar N4, que tiene el índice más alto? Explica.
d) Las entradas 81 y 82 solo estaban en N1 y N3. ¿Estaban confirmadas?
e) Si gana N2, ¿qué ocurre con ellas en N3?

**Ejercicio 2. Seguir una escritura.** Un grupo tiene 3 nodos: N1 es líder.

a) Ordena: responder al cliente, guardar en el líder, confirmar, enviar a seguidores, recibir mayoría.
b) N3 está caído. ¿Se puede confirmar?
c) N1 cae antes de enviar la entrada. ¿Qué puede ocurrir con ella?
d) El cliente no recibió respuesta. ¿Puede suponer que no se guardó?
e) N1 vuelve con un término antiguo. ¿Qué hace?

**Ejercicio 3. Calcular la confirmación.** Un grupo de 5 miembros tiene el líder en Madrid. Las respuestas de los demás tardan 1, 3, 30 y 80 ms.

a) ¿Cuántas respuestas de seguidores necesita?
b) ¿Cuánto añade la red a la confirmación?
c) Cae el seguidor de 3 ms. ¿Cuánto añade ahora?
d) Los clientes que escriben están en la región lejana. ¿Qué cambiarías?
e) ¿Por qué no bastaría con pasar a 7 miembros para acelerar?

**Ejercicio 4. Operar etcd.** Patroni usa un clúster de 3 miembros.

a) Escribe las órdenes para ver estado, hacer una copia y listar miembros.
b) Hay que sustituir un miembro. ¿Qué ventaja da añadir primero un *learner*?
c) ¿Por qué se desfragmentan los miembros de uno en uno?
d) El término sube 15 veces en una hora. ¿Qué indica y qué revisas?
e) ¿Qué diferencia hay entre la lectura normal de `etcdctl get` y la que usa `--consistency=s`?

**Ejercicio 5. Decidir y corregir.**

a) Tres miembros están en regiones con 90 ms entre ellas y usan un tiempo de elección de 100 ms. ¿Qué ocurrirá?
b) Un líder aislado responde una lectura sin comprobar nada. ¿Qué riesgo hay y qué técnica lo evita?
c) Un equipo guarda ficheros de 20 MB en etcd. Responde.
d) Compara Patroni con streaming síncrono y una base con Raft integrado en dos aspectos.
e) En Oracle 23ai, un grupo tiene factor de replicación 3. ¿Cuántos shards puede perder y qué sucede con el liderazgo?
f) Una aplicación OLTP cabe en un servidor y usa muchas extensiones de PostgreSQL. ¿Recomiendas SQL distribuido?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Acordar valores y orden aunque algunos nodos fallen. |
| T2 | Nunca decidir mal; acabar decidiendo. |
| T3 | Ordena las entradas y las envía. |
| T4 | Número creciente de época, con un líder como máximo. |
| T5 | Evita empates repetidos. |
| T6 | La mayoría la ha guardado en el término actual. |
| T7 | Mayoría con los mismos datos; todos con datos distintos. |
| T8 | No elige líder ni evita por sí sola dos primarios. |
| T9 | Reparten líderes y escrituras. |
| P1 | a) Él mismo, N4 y N5. b) Sí: 3 de 5. c) No: su último término es menor. d) No. e) Se sustituyen. |
| P2 | a) Guardar, enviar, recibir mayoría, confirmar y responder. b) Sí, con N1 y N2. c) Se descarta si otro líder avanza. d) No: consultar o repetir con clave única. e) Se vuelve seguidor y se pone al día. |
| P3 | a) 2. b) 3 ms. c) 30 ms. d) Acercar líder y mayoría. e) Haría falta una respuesta más. |
| P4 | a) `endpoint status`, `snapshot save` y `member list`. b) Se pone al día sin votar. c) Se bloquea mientras trabaja: conservar mayoría. d) Elecciones repetidas: disco, red y pausas. e) Último valor confirmado; valor local, quizá antiguo. |
| P5 | a) Elecciones continuas: ampliar tiempos. b) Dato antiguo; confirmar liderazgo con ReadIndex. c) Solo metadatos pequeños: usar otro almacén. d) Elección externa o integrada; un primario o un líder por grupo. e) Uno; se elige otro automáticamente. f) No: primario con réplicas; menos latencia y más compatibilidad. |
