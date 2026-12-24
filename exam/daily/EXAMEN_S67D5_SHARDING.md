# Examen diario — Semana 67, Día 5: Sharding

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 67, Día 5: *Sharding*), `FUNDAMENTALS/S67D5_SHARDING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Cuándo hace falta sharding.
  - Clave, coubicación y tablas de referencia.
  - Consultas de uno o varios shards.
  - Citus y Oracle Globally Distributed Database.
  - Sharding en la aplicación.
  - Reequilibrio, copias y disponibilidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arquitectura distribuida completa → Semana 67, Día 6 (no se evalúa).
  - Regiones, latencia, quorum y consenso → Semana 68; extensiones → Semana 69; costes → Semana 71.
  - Transacciones distribuidas, consistencia, disponibilidad y particionamiento (Semana 67, Días 1 a 4), réplicas (Semana 44) y OLTP (Semana 66) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre particionar en un servidor y hacer sharding?

2. ¿Qué debes intentar antes de llegar al sharding?

3. ¿Por qué la clave de sharding es la decisión más importante?

4. ¿Qué significa coubicar tablas?

5. ¿Para qué sirve una tabla de referencia o duplicada?

6. ¿Por qué una consulta sin la clave es más cara?

7. ¿Qué limitación tienen las claves únicas en Citus?

8. ¿Por qué se usan más particiones lógicas que nodos?

9. ¿Cada shard necesita su propia alta disponibilidad? Explica.

---

## Sección práctica

**Ejercicio 1. Evaluar claves.** Un comercio tiene clientes, pedidos y líneas. Casi todas las consultas son de un cliente. Valora como clave:

a) `cliente_id`
b) `pais`
c) `fecha`
d) `pedido_id`
e) `estado`
f) ¿Cuál eliges y qué añades a la tabla `lineas`?

**Ejercicio 2. Escribir en Citus.**

a) Escribe las claves primarias de `clientes`, `pedidos` y `lineas`.
b) Distribuye las tres tablas de forma coubicada.
c) Convierte `paises` en tabla de referencia.
d) Escribe una consulta de un solo shard y otra que use todos.
e) ¿Cómo confirmas cuántos shards usa cada una?

**Ejercicio 3. Calcular el crecimiento.** Hay 32 shards iguales en 4 nodos.

a) ¿Cuántos tiene cada nodo?
b) Se pasa a 8 nodos. ¿Cuántos shards se mueven?
c) ¿Qué ocurre al pasar a 40 nodos sin cambiar los shards?
d) Un cliente concentra el 40 % de la carga. ¿Ayuda añadir nodos? Propón una solución.
e) Una operación necesita 10 shards y cada uno ofrece 99,95 %. Calcula la disponibilidad conjunta.

**Ejercicio 4. Diseñar para Oracle y para la aplicación.**

a) ¿Qué función tienen el catálogo y los *shard directors*?
b) ¿Qué tablas declararías como fragmentadas y cuáles como duplicadas?
c) ¿Cómo llega una conexión directamente al shard correcto?
d) En una aplicación con directorio, escribe los pasos para mover al cliente `acme` a otro shard.
e) ¿Qué trabajo asume tu equipo si hace el sharding en la aplicación?

**Ejercicio 5. Resolver situaciones.**

a) Un informe sin `cliente_id` satura todos los nodos en hora punta. ¿Qué haces?
b) Un traspaso entre clientes de shards distintos tarda más y a veces queda pendiente. Explica.
c) Cada shard se restauró a una hora distinta. ¿Qué problema aparece y cómo se evita?
d) Una migración de esquema se aplicó en 7 de 10 shards. ¿Qué haces?
e) Una base de 300 GB usa el 35 % de CPU y se propone sharding «para crecer». Responde.
f) Se eligió mal la clave. Describe el plan de cambio.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mismo servidor; servidores distintos y red. |
| T2 | Optimizar, crecer en vertical, réplicas, caché o separar dominios. |
| T3 | Decide reparto y rendimiento, y cuesta mucho cambiarla. |
| T4 | Guardar juntos los datos relacionados. |
| T5 | Copiar datos pequeños para unir sin red. |
| T6 | Pregunta a todos y combina. |
| T7 | Deben incluir la columna de distribución. |
| T8 | Se mueven partes completas sin recalcular todo. |
| T9 | Sí: si cae, falta parte de los datos. |
| P1 | a) Buena. b) Pocos valores y desiguales. c) Concentra lo nuevo. d) Reparte, pero separa los datos del cliente. e) Muy pocos valores y cambia. f) `cliente_id`, también en `lineas`. |
| P2 | a) Todas incluyen `cliente_id`. b) `create_distributed_table` con `colocate_with`. c) `create_reference_table`. d) Con y sin filtro por cliente. e) Número de tareas en `EXPLAIN`. |
| P3 | a) 8. b) 16. c) Al menos 8 nodos quedan sin shards. d) No por sí solo: aislarlo y, si hace falta, dividirlo. e) Cerca del 99,5 %. |
| P4 | a) Metadatos y consultas múltiples; enrutar conexiones. b) Clientes y pedidos; países. c) La aplicación entrega la clave. d) Copiar, seguir cambios, parar escrituras breves, validar, cambiar directorio y limpiar después. e) Enrutar, reequilibrar, migrar, consultar y resolver transacciones. |
| P5 | a) Moverlo a un almacén o réplica y limitarlo. b) Confirmación en dos fases y participante caído. c) Datos que no encajan: punto común de restauración. d) Detener, registrar, completar o revertir y mantener compatibilidad. e) Aún no: optimizar y escalar; definir señales. f) Nuevo sistema, copia, cambios continuos, validación, corte y vuelta atrás. |
