# Examen diario — Semana 67, Día 1: Sistemas distribuidos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 67, Día 1: *Sistemas distribuidos*), `FUNDAMENTALS/S67D1_SISTEMAS_DISTRIBUIDOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de comprensión y diseño):**
  - Falacias y modelos de fallo.
  - Arquitecturas compartidas y distribuidas.
  - Modelos de replicación.
  - Mayoría, cercado y tiempos de espera.
  - Transacciones distribuidas y sagas.
  - Relojes, LSN y SCN.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Consistencia → Semana 67, Día 2; CAP y disponibilidad → Día 3; particionamiento → Día 4; sharding → Día 5.
  - Replicación geográfica, latencia, quorum y consenso en profundidad → Semana 68.
  - Replicación (Semanas 44 y 45), Patroni (Semana 46), Data Guard (Semanas 47 y 48), RAC (Semana 49) y outbox (Semana 66) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué un nodo no puede saber con certeza si otro está caído?

2. Elige dos falacias y explica un error de diseño que cause cada una.

3. ¿Qué comparten los nodos en *shared-disk* y en *shared-nothing*?

4. ¿Qué resuelve la replicación y qué resuelve el particionamiento?

5. ¿Qué diferencia hay entre líder único y multilíder?

6. ¿Por qué un clúster de consenso suele tener un número impar de nodos?

7. ¿Para qué sirve el cercado (*fencing*)?

8. ¿Qué diferencia hay entre una transacción en dos fases y una saga?

9. ¿Por qué no se debe ordenar escrituras de varios nodos por su hora?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica la arquitectura y el modelo de replicación, si lo hay:

a) PostgreSQL con Patroni y dos réplicas
b) Oracle RAC de dos nodos
c) Citus con cuatro nodos de datos
d) GoldenGate con escrituras en Madrid y Bogotá
e) Una única instancia Oracle

**Ejercicio 2. Calcular la mayoría.**

a) Completa mayoría y fallos tolerados para 2, 3, 4 y 5 nodos.
b) ¿Qué aporta pasar de 3 a 4 nodos?
c) Hay 3 nodos: dos en la zona A y uno en la B. ¿Qué ocurre si cae A? ¿Y si cae B?
d) Propón un reparto mejor.
e) Hay 5 nodos repartidos 2, 2 y 1. ¿Qué caídas de zonas soporta?

**Ejercicio 3. Analizar transacciones distribuidas.**

a) Escribe en PostgreSQL una transacción preparada que resta 100 a una cuenta, y su confirmación.
b) El coordinador cae después de preparar. ¿Qué queda bloqueado y qué otro daño causa si dura horas?
c) Escribe la consulta que detecta el problema en PostgreSQL y la vista equivalente en Oracle.
d) ¿Por qué no puedes deshacerla sin comprobar el otro participante?
e) ¿Cuándo prefieres no usar una transacción distribuida?

**Ejercicio 4. Diseñar una saga.** Una compra reserva stock, cobra y crea el envío. Cada paso usa una base distinta.

a) Escribe los pasos y la compensación de cada uno.
b) Falla la creación del envío. ¿Qué se ejecuta y en qué orden?
c) Falla también la devolución del cobro. ¿Qué haces?
d) ¿Por qué cada paso debe poder repetirse?
e) ¿Qué estado intermedio puede ver el cliente?

**Ejercicio 5. Resolver fallos.**

a) Un primario se pausa 40 segundos, se promueve una réplica y después el primero despierta. ¿Qué riesgo hay y qué lo evita?
b) Con un tiempo de espera de 3 segundos hay cambios de líder cada día sin caídas reales. Explica y propón.
c) Una aplicación compara la hora de dos servidores para saber si una réplica está al día. Corrígela con una consulta PostgreSQL.
d) Un equipo propone una base distribuida para 200 transacciones por segundo y 80 GB. Responde.
e) Una escritura necesita 3 idas y vueltas entre regiones de 40 ms. Calcula el tiempo mínimo y propón una mejora.
f) ¿Cómo probarías una partición de red en un entorno de ensayo?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Caído, lento o aislado se ven igual: no responde. |
| T2 | Falacia real y consecuencia concreta, como red fiable o latencia cero. |
| T3 | Los datos; nada. |
| T4 | Copias para disponibilidad y lecturas; reparto de datos y escrituras. |
| T5 | Un solo punto de escritura; varios, con posibles conflictos. |
| T6 | Uno par no tolera más fallos que el impar anterior. |
| T7 | Impedir que un nodo sustituido siga escribiendo. |
| T8 | Confirmación conjunta; pasos locales con compensaciones. |
| T9 | Los relojes difieren y se pierden cambios. |
| P1 | a) Copias completas, líder único. b) Disco compartido. c) Sin compartir, datos repartidos. d) Multilíder. e) Todo en un servidor, sin replicación. |
| P2 | a) 2 y 0; 2 y 1; 3 y 1; 3 y 2. b) Ningún fallo tolerado más. c) Sin mayoría; continúa. d) Uno por cada una de tres zonas. e) Cualquiera sola, y no dos si quedan menos de 3 nodos. |
| P3 | a) `PREPARE TRANSACTION` y `COMMIT PREPARED`. b) Filas bloqueadas; impide limpiar versiones antiguas. c) `pg_prepared_xacts`; `DBA_2PC_PENDING`. d) El otro pudo confirmar: quedarían distintos. e) Frecuencia alta, red lenta o servicios independientes. |
| P4 | a) Liberar stock, devolver cobro y cancelar envío. b) Devolver y después liberar. c) Reintentar, registrar y avisar para resolverlo. d) Los mensajes pueden repetirse. e) Cobrado y pendiente de envío, por ejemplo. |
| P5 | a) Dos primarios: cercado, mandato y pérdida de liderazgo. b) Falsos positivos: aumentar plazo y corregir pausas. c) Comparar LSN aplicado con el de la escritura. d) Un servidor con réplicas basta; menos complejidad. e) 120 ms; coordinar menos o acercar datos. f) Cortar red entre grupos, observar escrituras y recuperar. |
