# Actividad práctica — Semana 22, Día 3: Sesiones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S22D3_SESIONES.md`).

## 1. Lectura de `pg_stat_activity`

Interpreta cada fila y di si requiere acción:

| pid | state | duración desde | wait_event_type / wait_event | query |
| --- | --- | --- | --- | --- |
| 4101 | `idle` | `state_change` hace 3 h | `Client` / `ClientRead` | `UPDATE saldos SET ...` |
| 4102 | `idle in transaction` | `state_change` hace 47 min | `Client` / `ClientRead` | `SELECT * FROM pedidos ...` |
| 4103 | `active` | `query_start` hace 2 h | `Lock` / `transactionid` | `UPDATE inventario ...` |
| 4104 | `active` | `query_start` hace 8 min | `Client` / `ClientWrite` | `SELECT * FROM movimientos` |

Para la fila 4101, explica qué significa la columna `query` en una sesión `idle`. Para la 4102, explica su efecto sobre el horizonte de limpieza.

## 2. Cancelar o terminar

Para cada situación, decide entre **cancelar la sentencia**, **terminar la sesión** o **no actuar todavía**, y justifica:

a) Un informe ad hoc lleva 40 minutos en `active` y está degradando la E/S.
b) Una sesión `idle in transaction` desde hace 2 horas encabeza una cadena de bloqueos.
c) Una carga masiva lleva 3 horas modificando millones de filas en una sola transacción y alguien quiere "matarla" para liberar recursos.
d) Un operador propone `kill -9` sobre el proceso de una sesión que no responde.

## 3. Tiempos máximos por rol

Diseña la política de tiempos máximos para tres roles: `app_web` (usa un *pool*), `informes` y `mantenimiento`. Para cada uno, decide qué aplicarías entre `statement_timeout`, `idle_in_transaction_session_timeout`, `lock_timeout`, `transaction_timeout` e `idle_session_timeout`, y justifica por qué no fijarías un `statement_timeout` global bajo.

## 4. Operadores sin superusuario

El turno de noche necesita poder cancelar consultas problemáticas, pero hoy lo hace con una cuenta de superusuario compartida. Además, cuando hay un incidente no se sabe qué aplicación lanza cada sesión.

Propón los cambios (privilegios, identificación de las aplicaciones, configuración de los registros y muestreo de esperas) y explica qué problema resuelve cada uno.
