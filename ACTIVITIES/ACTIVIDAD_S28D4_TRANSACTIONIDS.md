# Actividad práctica — Semana 28, Día 4: Transaction IDs

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S28D4_TRANSACTION_IDS.md`).

## 1. Tipos de identificadores

Explica brevemente qué es cada identificador y en qué situación se asigna: XID, XID virtual, `FullTransactionId` (XID de 64 bits con época), XID de subtransacción, MultiXactId y CID. Después, indica cuáles de ellos consume cada operación:

a) Un `SELECT` en una transacción de solo lectura.
b) Un `INSERT` simple en autocommit.
c) Un bloque PL/pgSQL con `EXCEPTION` que inserta una fila por iteración.
d) Dos transacciones que bloquean la misma fila con `FOR SHARE`.

## 2. Ritmo de consumo

El monitoreo muestra que la base consume 400 millones de XID al día, mientras que el negocio procesa unos 2 millones de pedidos diarios. Formula hipótesis sobre la causa (según los patrones del material), describe cómo medirías el ritmo de forma correcta sin consumir XID al medir, y cómo estimarías el tiempo hasta los umbrales de congelamiento.

## 3. Transacciones preparadas y CLOG

a) Se encuentra en `pg_prepared_xacts` una transacción preparada de hace 40 días. Explica qué retiene, por qué es peligrosa y qué configuración propondrías si la aplicación no usa 2PC.
b) Explica por qué en PostgreSQL la confirmación es barata y la reversión instantánea, y compáralo con Oracle.
c) Explica qué contiene `pg_xact` y qué espera aparecería si hay contención al consultarlo.

## 4. Funciones y configuración

Decide y justifica:

a) ¿Activarías `track_commit_timestamp` en todos los servidores?
b) ¿Qué función usarías para saber si la transacción 5.000.123.456 se confirmó, abortó o sigue en curso?
c) ¿Qué columnas de `pg_stat_activity` y qué vistas consultarías para encontrar qué retiene el horizonte?
d) Un proceso ejecuta millones de sentencias dentro de una única transacción y falla por un límite: ¿qué límite es y qué propones?
