# Actividad práctica — Semana 28, Día 1: MVCC profundo

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S28D1_MVCC_PROFUNDO.md`).

## 1. Leer una instantánea

Una sesión obtiene una instantánea con `xmin = 1000`, `xmax = 1010` y lista de transacciones en curso `{1003, 1007}`. Para cada tupla, decide si es visible para esa instantánea y justifica con las reglas de visibilidad del material:

a) Tupla con `xmin = 998` (confirmada) y `xmax` vacío.
b) Tupla con `xmin = 1003` y `xmax` vacío.
c) Tupla con `xmin = 1005` (confirmada antes de tomar la instantánea) y `xmax = 1007`.
d) Tupla con `xmin = 1012` (confirmada).
e) Tupla con `xmin = 995` (confirmada) y `xmax = 999` (abortada).

Indica también qué papel tienen los bits de pista en la evaluación y por qué pueden provocar escrituras durante una lectura.

## 2. Desbordamiento de subtransacciones

En hora punta, decenas de sesiones esperan en `LWLock:SubtransSLRU`. Se descubre una función PL/pgSQL que procesa 2 millones de filas en un bucle con un bloque `EXCEPTION` por fila, y un controlador que crea un *savepoint* automático por sentencia.

Explica el mecanismo del desbordamiento (a partir de cuántas subtransacciones y qué consecuencia tiene para **todas** las sesiones), cómo lo detectarías (16+) y qué cambios propondrías en el código y en el controlador.

## 3. Conflictos de escritura

Dos sesiones ejecutan a la vez `UPDATE cuentas SET saldo = saldo - 100 WHERE id = 7`.

- Describe qué ocurre en lectura confirmada (qué espera aparece y qué hace `EvalPlanQual` cuando la primera confirma).
- Describe qué ocurre en lectura repetible o serializable y qué error recibe la aplicación.
- Redacta el requisito que pondrías al equipo de desarrollo para los niveles altos de aislamiento.

## 4. Horizontes y retenciones

Para cada situación, indica qué horizonte se retiene (datos de usuario, catálogos, réplica) y qué consecuencia tiene:

a) Un *slot* de replicación lógica abandonado con un `catalog_xmin` antiguo.
b) Un `pg_dump` paralelo de 7 horas sobre el primario.
c) Consultas largas en una réplica con `hot_standby_feedback` activado.
d) Un administrador que actualiza a la 17 y conserva `old_snapshot_threshold` en la configuración.
