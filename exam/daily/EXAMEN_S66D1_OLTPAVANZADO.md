# Examen diario — Semana 66, Día 1: OLTP avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 66, Día 1: *OLTP avanzado*), `FUNDAMENTALS/S66D1_OLTP_AVANZADO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Contención de filas, bloques y secuencias.
  - Bloqueo optimista, colas e idempotencia.
  - Claves crecientes y aleatorias.
  - Coste de la confirmación.
  - Actualizaciones HOT, vacuum y undo.
  - Pruebas de carga y escalado.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - OLAP → Semana 66, Día 2; Data Warehouse → Día 3; Data Marts → Día 4; modelado dimensional → Día 5.
  - Consistencia distribuida, particionamiento y sharding → Semana 67; latencia entre regiones → Semana 68.
  - MVCC, aislamiento, bloqueos, índices, pools (Semana 50), replicación (Semana 44) y reintentos (Semanas 53 y 54) se dan por conocidos.

---

## Sección teórica

1. ¿Qué caracteriza a una carga OLTP?

2. ¿Qué es una fila caliente? Da un ejemplo.

3. ¿Por qué añadir conexiones puede empeorar el rendimiento?

4. ¿Qué diferencia hay entre bloqueo optimista y pesimista?

5. ¿Qué garantiza `Serializable` en PostgreSQL y qué debe hacer la aplicación?

6. ¿Qué ventaja tiene UUID v7 sobre UUID v4 en un índice?

7. ¿Qué es una actualización HOT y qué la impide?

8. ¿Qué se arriesga con `synchronous_commit = off`?

9. ¿Por qué una media de latencia puede ocultar un problema?

---

## Sección práctica

**Ejercicio 1. Corregir la concurrencia.** Dos sesiones compran el último producto:

```sql
SELECT stock FROM productos WHERE id = 7;      -- ambas leen 1
UPDATE productos SET stock = 0 WHERE id = 7;
INSERT INTO pedidos (producto_id) VALUES (7);
```

a) ¿Qué resultado incorrecto aparece?
b) Reescribe la actualización para que sea segura.
c) ¿Qué debe comprobar la aplicación antes de insertar el pedido?
d) Escribe una versión con columna `version`.
e) ¿Cuál eliges aquí y por qué?

**Ejercicio 2. Calcular límites.**

a) Cada transacción mantiene bloqueada la misma fila durante 5 ms. ¿Cuántas por segundo puede actualizarla como máximo?
b) El contador se reparte en 10 filas y la carga se reparte igual. ¿Cuál es el nuevo máximo?
c) ¿Qué cuesta más después de repartirlo?
d) Llegan 800 transacciones por segundo y cada una ocupa una conexión 10 ms. ¿Cuántas conexiones están ocupadas de media?
e) El pool tiene 500 conexiones. ¿Qué propones?

**Ejercicio 3. Diseñar patrones.**

a) Escribe en PostgreSQL la consulta con la que un trabajador toma 10 tareas sin esperar a otros.
b) ¿Qué índice ayuda a esa consulta?
c) Escribe una tabla de pagos que impida duplicados si se repite la petición.
d) Un pedido debe avisar a otro sistema. Describe el patrón outbox y el fallo que evita.
e) Un trabajador muere después de marcar una tarea como `EN_CURSO`. ¿Qué añades?

**Ejercicio 4. Diagnosticar.** Explica causa probable y solución:

a) PostgreSQL muestra muchas esperas `Lock:transactionid` sobre una tabla de saldos
b) Oracle RAC muestra `enq: TX - index contention` en una clave creciente
c) Predomina `log file sync` y cada fila se confirma por separado
d) Una tabla PostgreSQL crece sin parar y hay una sesión `idle in transaction` desde ayer
e) Solo el 5 % de las actualizaciones son HOT y `fillfactor` es 100

**Ejercicio 5. Probar y escalar.**

```text
clientes    tx/s     p95
16          3.000    6 ms
64          7.800    11 ms
128         8.000    38 ms
256         7.100    190 ms
```

a) ¿Dónde está el punto de saturación? Justifica.
b) ¿Qué límite de conexiones activas probarías?
c) La prueba reparte los productos por igual. ¿Qué problema puede ocultar?
d) El negocio exige no perder pedidos si cae una zona. ¿Qué configuras y qué latencia añades?
e) Ordena estas medidas por prioridad: sharding, optimizar consultas, réplicas de lectura, servidor mayor.
f) ¿Qué lecturas no enviarías a una réplica asíncrona?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Muchas transacciones cortas, pocas filas y alta concurrencia. |
| T2 | Muchas sesiones la modifican: stock, saldo o contador. |
| T3 | Compiten por CPU, memoria y bloqueos. |
| T4 | Comprueba al escribir; bloquea antes. |
| T5 | Un resultado equivalente a ejecutar en serie; reintentar errores `40001`. |
| T6 | Inserta casi en orden y divide menos páginas. |
| T7 | Evita entradas nuevas de índice; columna indexada cambiada o falta de espacio. |
| T8 | Perder las últimas confirmaciones tras una caída, sin corrupción. |
| T9 | Los casos lentos se ven en percentiles. |
| P1 | a) Dos pedidos y una unidad. b) Restar 1 con `stock > 0`. c) Que se actualizó una fila. d) Condición por versión e incremento. e) La resta atómica: simple y sin lectura previa. |
| P2 | a) 200. b) 2.000. c) Leer el total y repartir. d) 8. e) Un pool mucho menor, con margen y prueba de carga. |
| P3 | a) `FOR UPDATE SKIP LOCKED` con límite y cambio de estado. b) Estado, prioridad e id, o parcial. c) Clave de idempotencia única. d) Evento en la misma transacción; evita pedido sin aviso o al revés. e) Hora de toma, plazo y vuelta a pendiente. |
| P4 | a) Fila caliente: repartir o acortar. b) Bloque derecho: secuencia escalable o índice hash. c) Confirmaciones excesivas: lotes y almacenamiento rápido. d) Impide limpiar: cerrar y poner tiempo máximo. e) Bajar `fillfactor` y revisar índices sobre columnas cambiantes. |
| P5 | a) Entre 64 y 128: casi no sube y la latencia crece. b) Cerca de 64, y medir. c) Filas calientes. d) Réplica síncrona en otra zona; ida y vuelta, cerca de 1 ms. e) Optimizar, servidor, réplicas y sharding. f) Saldo o datos recién escritos. |
