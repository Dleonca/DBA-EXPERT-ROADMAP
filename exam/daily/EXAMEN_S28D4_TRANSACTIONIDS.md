# Examen diario — Semana 28, Día 4: Transaction IDs

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 28, Día 4: *Transaction IDs*), `FUNDAMENTALS/S28D4_TRANSACTION_IDS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y cálculo):**
  - XID de 32 bits, aritmética circular y XID especiales.
  - Asignación perezosa y XID virtuales; XID de 64 bits con época.
  - CLOG (`pg_xact`), `pg_subtrans`, MultiXactId e identificadores de comando.
  - Marcas de tiempo de confirmación; transacciones preparadas.
  - Ritmo de consumo y proyecciones.
  - Coste de `COMMIT` y `ROLLBACK`; XID en las réplicas (visión general).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Límites, causas y respuesta al reinicio circular → Semana 28, Día 5.
  - WAL y confirmación → Semana 29; congelamiento interno → Semana 30.
  - SCN y *undo* de Oracle → Semana 33.
  - Replicación lógica y resolución de conflictos → Semana 45.
  - Instantáneas y subtransacciones desbordadas (Semana 28, Día 1) y MultiXact en tuplas (Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Cómo decide PostgreSQL si un XID es anterior a otro con un contador que da la vuelta?

2. ¿Qué significa la asignación perezosa de XID? Distingue XID y XID virtual.

3. ¿Qué diferencia hay entre `backend_xid` y `backend_xmin`?

4. ¿Qué guarda `pg_xact`, con qué densidad, y cuándo se pueden eliminar sus archivos?

5. ¿Por qué `ROLLBACK` es inmediato en PostgreSQL? ¿Quién paga el coste y cuándo?

6. ¿Qué aporta un XID de 64 bits y por qué no elimina la necesidad de congelar?

7. ¿Por qué una transacción preparada olvidada es más peligrosa que una sesión `idle in transaction`?

8. ¿Qué recursos distintos consume un MultiXact y por qué hay que vigilar los dos?

9. ¿Qué utilidad y qué coste tiene `track_commit_timestamp`?

---

## Sección práctica

**Ejercicio 1. Contar XID.** Indica cuántos XID consume cada caso:

a) Un informe que ejecuta 500 consultas en una transacción.
b) Una transacción que inserta un millón de filas con una sola sentencia.
c) Un cargador con *autocommit* que inserta un millón de filas, una por sentencia.
d) Una transacción con un bucle de 50.000 iteraciones, cada una con un bloque `EXCEPTION` que inserta.
e) `SELECT … FOR UPDATE` seguido de `COMMIT`, sin modificar nada.
f) Una transacción que solo llama a `nextval`.

**Ejercicio 2. Calcular el ritmo.** `pg_current_xact_id()` devuelve 8.420.000.000 a las 10:00 y 8.427.200.000 a las 11:00. La edad de la base (`age(datfrozenxid)`) es de 140 millones y `autovacuum_freeze_max_age` es de 200 millones.

a) Calcula los XID por segundo.
b) ¿En qué época está el contador y cuál es el XID de 32 bits a las 10:00? (2³² = 4.294.967.296)
c) ¿En cuánto tiempo se alcanzará el vacío anti-reinicio?
d) ¿En cuánto tiempo se alcanzarían los 2.000 millones si el congelamiento no avanzase?
e) ¿Por qué usar `pg_current_xact_id()` para medir tiene un pequeño efecto secundario y qué alternativa hay?
f) ¿Es preocupante la situación? Argumenta.

**Ejercicio 3. Ciclo de vida.** Ordena y explica qué estructura interviene en cada paso:

- La transacción se marca como confirmada en `pg_xact`.
- Una lectura pone el bit de pista.
- Se asigna el XID y se publica en ProcArray.
- El segmento de `pg_xact` se trunca.
- Se escribe el registro de confirmación en el WAL.
- `VACUUM` congela las tuplas.
- La transacción se retira de ProcArray.

a) Escribe el orden correcto.
b) ¿En qué momento otras sesiones empiezan a verla como terminada?
c) ¿Qué ocurriría si el servidor cae entre el registro de WAL y la actualización de `pg_xact`?
d) ¿Cuánto espacio ocupa en `pg_xact` el estado de 200 millones de XID?

**Ejercicio 4. Transacciones preparadas.** `pg_prepared_xacts` muestra una transacción preparada hace 23 días por una aplicación retirada.

a) ¿Qué retiene?
b) ¿Se resuelve reiniciando el servidor? ¿Por qué?
c) ¿Cómo decides entre confirmarla y revertirla?
d) Escribe la orden de resolución y qué permisos y conexión exige.
e) ¿Qué configuración y alerta evitarían la repetición?

**Ejercicio 5. Diagnóstico.** Indica qué consultarías y qué conclusión sacarías:

a) La aplicación perdió la conexión durante un `COMMIT` y no sabe si se confirmó. Había guardado su XID de 64 bits.
b) El consumo de XID se ha multiplicado por diez desde el último despliegue, sin más pedidos.
c) Esperas `LWLock:XactSLRU` tras una migración masiva.
d) Alguien compara dos XID con `>` para saber qué fila es más nueva.
e) Un proceso falla con `cannot have more than 2^32-2 commands in a transaction`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Compara la diferencia como entero con signo, módulo 2³²: unos 2.100 millones son pasado y otros tantos, futuro. Los especiales quedan fuera. |
| T2 | El XID se asigna al escribir por primera vez; el virtual lo tiene toda transacción, es local y no tiene coste global. |
| T3 | El XID propio (nulo si no ha escrito) frente al `xmin` de la instantánea, que retiene el horizonte. |
| T4 | Dos bits por XID; 32.768 por página. Cuando `datfrozenxid` de todas las bases los supera. |
| T5 | Solo cambia el estado en `pg_xact`. Lo pagan después las lecturas (bits de pista) y `VACUUM` (versiones muertas). |
| T6 | No da la vuelta y evita ambigüedad en funciones y seguimiento; las tuplas siguen guardando 32 bits. |
| T7 | No pertenece a ninguna sesión, sobrevive a reinicios y no la afectan los tiempos máximos; retiene horizonte, congelamiento y bloqueos. |
| T8 | El contador de 32 bits y el espacio de miembros, que puede agotarse antes si hay muchos bloqueadores. |
| T9 | Hora de confirmación de cada XID: conflictos lógicos, auditoría aproximada. Escrituras y espacio adicionales, y reinicio para activarlo. |
| P1 | a) 0. b) 1. c) Un millón. d) 50.001 (incluido el principal). e) 1. f) 0 por sí sola. |
| P2 | a) 7.200.000 / 3.600 = 2.000. b) Época 1; 4.125.032.704. c) 60 M / 2.000 = 30.000 s ≈ 8,3 h. d) 1.860 M / 2.000 = 930.000 s ≈ 10,8 días. e) Asigna un XID; `pg_snapshot_xmax(pg_current_snapshot())` o diferencias de edad. f) No si los vacíos avanzan: debe ser continuo; vigilar que la edad baje tras ellos. |
| P3 | a) Asignar y publicar → WAL de confirmación → `pg_xact` → retirar de ProcArray → bits de pista → congelar → truncar. b) Al retirarse de ProcArray. c) La recuperación rehace el estado desde el WAL. d) 200 M × 2 bits = 50 MB (≈ 47,7 MiB). |
| P4 | a) Horizonte, congelamiento y sus bloqueos. b) No: es persistente. c) Con el gestor de transacciones o los responsables: si las demás partes confirmaron. d) `COMMIT PREPARED` o `ROLLBACK PREPARED 'gid'`, conectado a la misma base, como propietario o superusuario. e) `max_prepared_transactions = 0` si no se usa; alerta por antigüedad. |
| P5 | a) `pg_xact_status(xid8)`: confirmada, abortada o nulo si es demasiado antigua. b) *Autocommit* por fila o subtransacciones: `pg_stat_statements` y revisión del despliegue. c) Tuplas sin bits de pista: `VACUUM` tras la carga. d) Incorrecto por la aritmética circular; usar `age()` o una columna de fecha. e) Demasiadas sentencias de modificación en una transacción: dividir en lotes. |
