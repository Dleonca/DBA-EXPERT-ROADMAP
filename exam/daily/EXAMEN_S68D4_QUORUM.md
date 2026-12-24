# Examen diario — Semana 68, Día 4: Quorum

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 68, Día 4: *Quorum*), `FUNDAMENTALS/S68D4_QUORUM.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y configuración):**
  - Mayoría y fallos tolerados.
  - Intersección de quorums.
  - Quorum de liderazgo, durabilidad y pertenencia.
  - Testigos y reparto entre sitios.
  - Patroni, Clusterware y Fast-Start Failover.
  - Cercado y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Consenso por dentro (Raft y Paxos) → Semana 68, Día 5.
  - Diseño completo de arquitectura → Semana 68, Día 6 (no se evalúa).
  - Patroni (Semana 46), Fast-Start Failover (Semana 48), RAC (Semana 49), consistencia y disponibilidad (Semana 67) y latencia (Semana 68, Día 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es un quorum mayoritario?

2. ¿Por qué dos mayorías del mismo grupo siempre comparten un miembro?

3. ¿Por qué dos votantes no mejoran la tolerancia frente a uno?

4. ¿Qué diferencia hay entre quorum de liderazgo y de durabilidad?

5. ¿Qué es un testigo y dónde debe estar?

6. ¿Qué diferencia hay entre `FIRST 1` y `ANY 1`?

7. ¿Qué debe hacer un primario que pierde la mayoría?

8. ¿Para qué sirve el *watchdog* en Patroni?

9. ¿Por qué perder el quorum y parar puede ser correcto?

---

## Sección práctica

**Ejercicio 1. Calcular repartos.** Indica el quorum y si se sobrevive a la pérdida de cualquier sitio:

a) 3 votantes en 3 sitios (1, 1, 1)
b) 3 votantes en 2 sitios (2, 1)
c) 5 votantes en 3 sitios (2, 2, 1)
d) 5 votantes en 3 sitios (3, 1, 1)
e) En c), cae un sitio con 2 votantes y después un nodo más. ¿Queda quorum?

**Ejercicio 2. Configurar la durabilidad.** Las réplicas responden en: `r1` 1 ms, `r2` 2 ms y `r3` 25 ms.

a) Escribe la configuración que espera a dos cualesquiera.
b) ¿Cuánto añade aproximadamente a cada confirmación?
c) ¿Y con `FIRST 2 (r3, r1, r2)`?
d) Cae `r1`. ¿Qué ocurre con a)? ¿Y si después cae `r2`?
e) Con a), se pierden el primario y una réplica. ¿Se conserva lo confirmado? ¿Cómo eliges la réplica que promueves?

**Ejercicio 3. Configurar Patroni.**

a) `loop_wait` es 10 y `retry_timeout` es 10. ¿Cuál es el `ttl` mínimo?
b) Escribe el fragmento con modo síncrono y *watchdog* obligatorio.
c) Cae etcd completo. ¿Qué ocurre sin `failsafe_mode`? ¿Y con él, si todos los miembros se ven?
d) ¿Qué cambia con `synchronous_mode_strict`?
e) etcd comparte un disco saturado con otra aplicación. ¿Qué síntoma verás?

**Ejercicio 4. Analizar una partición.** CPD1 tiene el primario y `etcd-1`; CPD2, la réplica síncrona y `etcd-2`; CPD3, `etcd-3`.

a) CPD1 queda aislado. Describe qué ocurre en cada lado.
b) ¿Qué evita que el antiguo primario siga escribiendo?
c) Solo se corta la conexión entre CPD1 y CPD2; ambos ven a CPD3. ¿Es obligatorio cambiar de primario? Explica.
d) El testigo se traslada a CPD1. ¿Qué pasa si cae CPD1?
e) Diseña el equivalente en Oracle con Data Guard.

**Ejercicio 5. Resolver situaciones.**

a) `ANY 2 (r1, r2)` detiene las escrituras cada vez que se reinicia una réplica. Explica y corrige.
b) El primario acepta conexiones, pero cada `COMMIT` queda en espera `SyncRep`. ¿Qué revisas y qué riesgo tiene quitar la espera?
c) Un compañero fuerza el cambio sin apagar el primario aislado. ¿Qué puede ocurrir?
d) Hay 3 nodos y quieres hacer mantenimiento de uno sin perder tolerancia. ¿Qué diseño necesitas?
e) En RAC de dos sitios hay dos discos de votación en A y uno en B. ¿Qué cambias?
f) Escribe tres pruebas y el resultado que esperas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Más de la mitad de los votantes. |
| T2 | Juntas suman más que el total. |
| T3 | Ambos hacen falta: si cae uno, no hay mayoría. |
| T4 | Quién es primario; cuántas copias tiene el cambio. |
| T5 | Votante que desempata, en un sitio independiente. |
| T6 | Prioridad por orden; basta la más rápida. |
| T7 | Dejar de aceptar escrituras. |
| T8 | Reiniciar el nodo si Patroni se cuelga. |
| T9 | Evita dos primarios y datos distintos. |
| P1 | a) 2, sí. b) 2, no. c) 3, sí. d) 3, no. e) No: quedan 2. |
| P2 | a) `ANY 2 (r1, r2, r3)`. b) 2 ms. c) 25 ms. d) Sigue con 25 ms; se detienen. e) Sí; comparar LSN y elegir la más avanzada. |
| P3 | a) 30. b) `synchronous_mode` y `watchdog: mode: required`. c) Pasa a solo lectura; mantiene el liderazgo. d) Sin réplica síncrona no se confirma. e) Cambios de líder y conmutaciones sin caída real. |
| P4 | a) CPD1 pierde mayoría; CPD2 y CPD3 promueven la réplica. b) Expira el liderazgo y actúa el *watchdog*. c) No: el primario aún alcanza mayoría, pero falla la réplica. d) CPD2 queda sin mayoría. e) Primario, standby y observer en un tercer sitio. |
| P5 | a) Exige ambas: `ANY 1` o tercera réplica. b) Réplicas y red; se podría perder lo confirmado. c) Dos primarios. d) 5 votantes. e) Uno por sitio y un tercer sitio. f) Aislar primario, parar etcd y congelar Patroni, con efecto concreto. |
