# Actividad práctica — Semana 44, Día 3: Slots

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S44D3_SLOTS.md`).

## 1. Slot, `wal_keep_size` o archivo

Compara los tres mecanismos para garantizar el WAL a un standby (slot, `wal_keep_size`, archivo de WAL) en: garantía, riesgo sobre el primario y comportamiento ante una desconexión larga. Recomienda una combinación para un standby de alta disponibilidad y justifícala.

## 2. Diagnóstico de `pg_wal` lleno

El volumen `pg_wal` del primario está al 96 % y crece. `pg_replication_slots` muestra un slot físico `replica_bi` con `active = false`, `wal_status = 'extended'` y un `restart_lsn` de hace 9 días. Describe paso a paso el diagnóstico (cálculo del WAL retenido), la decisión que tomarías (y con quién la consultarías), la acción y la prevención (incluido el parámetro de límite y, en la 18, la invalidación de slots inactivos).

## 3. Horizontes y bloat

Explica qué representan `xmin` y `catalog_xmin` de un slot, cómo se relacionan con `hot_standby_feedback` y qué efecto tienen en el bloat y en el riesgo de *wraparound* del primario. Indica qué alertas recomendarías sobre ellos.

## 4. Gestión y failover

a) Diseña la política de gestión de slots: nomenclatura, inventario con responsable, alertas y retirada de un standby (en qué orden y por qué no se puede eliminar un slot activo).
b) Tras un failover, los standbys que seguían al antiguo primario no encuentran sus slots. Explica por qué y qué harías.
c) Explica qué cambia en la versión 17 para los slots lógicos.
d) Indica qué parámetro de slots requiere reinicio y cómo afecta a la planificación.
