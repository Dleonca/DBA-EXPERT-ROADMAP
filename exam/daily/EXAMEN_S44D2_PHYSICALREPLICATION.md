# Examen diario — Semana 44, Día 2: Physical replication

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 44, Día 2: *Physical replication*), `FUNDAMENTALS/S44D2_PHYSICAL_REPLICATION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de operación y decisión):**
  - Tipos de *standby* y topologías.
  - Operaciones permitidas en *hot standby*.
  - Conflictos de recuperación y sus parámetros.
  - *Standby* con retraso intencionado.
  - Promoción, *switchover* y *failover* manuales.
  - `pg_rewind` y reincorporación del antiguo primario.
  - Elementos que no se replican.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Slots* → Semana 44, Día 3; modo síncrono → Día 4; medición del retraso → Día 5.
  - Replicación lógica → Semana 45; *failover* automático y *fencing* → Semana 46.
  - Creación de un *standby* (Semana 44, Día 1) y *timelines* (Semana 41) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué se dice que un *standby* es una recuperación que no termina?

2. Diferencia *warm standby*, *hot standby* y *standby* con retraso.

3. ¿Por qué una consulta de solo lectura en el *standby* puede chocar con un `VACUUM` del primario?

4. ¿Entre qué tres costes hay que elegir al gestionar los conflictos?

5. ¿Qué ocurre, paso a paso, al promover un *standby*?

6. Diferencia *switchover* y *failover* respecto a la pérdida de datos.

7. ¿Por qué el antiguo primario no siempre puede seguir al nuevo tras un *failover*?

8. ¿Qué requisitos tiene `pg_rewind` y cuándo hay que comprobarlos?

9. ¿Qué es el *split-brain* y por qué es tan difícil de corregir?

---

## Sección práctica

**Ejercicio 1. Clasificar operaciones.** Indica si se permiten en un *hot standby* y por qué:

a) `SELECT … FOR UPDATE`.
b) `pg_dump` de una base.
c) `CREATE TEMP TABLE`.
d) `ANALYZE`.
e) `COPY tabla TO STDOUT`.
f) `SELECT nextval('seq')`.

**Ejercicio 2. Tratar los conflictos.** Un informe de 20 minutos falla con `canceling statement due to conflict with recovery`.

```text
datname | confl_snapshot | confl_lock | confl_bufferpin
erp     |             41 |          2 |               0
```

a) ¿Cuál es la causa principal? ¿Y la de los otros dos conflictos?
b) Compara subir `max_standby_streaming_delay` y activar `hot_standby_feedback`.
c) El mismo *standby* se usa para alta disponibilidad. ¿Qué propones?
d) Escribe la configuración de un *standby* de informes.
e) ¿Qué riesgo tiene usar `-1` en `max_standby_streaming_delay`?

**Ejercicio 3. Aprovechar el retraso.** `db05` tiene `recovery_min_apply_delay = '4h'`. A las 10:02 se ejecuta `DROP TABLE ventas.tarifas` en el primario y se detecta a las 10:15.

a) ¿Hasta qué hora hay margen para actuar?
b) Escribe la primera orden y explica su urgencia.
c) Escribe la extracción y la reanudación.
d) Los datos obtenidos son de las 06:15. ¿Cómo llegarías a las 10:01?
e) ¿Por qué `db05` no debe ser el candidato a *failover*?
f) ¿Sustituye a las copias de seguridad?

**Ejercicio 4. Ejecutar un *switchover*.** Hay que pasar de `db01` a `db02` sin perder datos.

a) Ordena: promover `db02`, parar escrituras, crear `standby.signal` en `db01`, parar `db01`, redirigir la aplicación, comparar posiciones, arrancar `db01`.
b) ¿Por qué hay que parar `db01` limpiamente antes de promover?
c) ¿Por qué no hace falta reconstruir `db01`?
d) ¿Qué hay que hacer con `db03`, que replicaba desde `db01`?
e) ¿Qué diferencias de configuración entre servidores podrían causar problemas tras el cambio?

**Ejercicio 5. Recuperarse de un *failover*.** `db01` cayó y se promovió `db02`. Ahora `db01` vuelve a estar disponible.

```text
pg_rewind: servers diverged at WAL location B/7A0012F8 on timeline 1
pg_rewind: need to copy 1824 MB (total source directory size is 412 GB)
```

a) ¿Qué indica la primera línea?
b) Calcula el porcentaje copiado respecto al total. (1 GB = 1.024 MB.)
c) ¿Qué ocurre con las transacciones que solo existían en `db01`? ¿Qué harías antes si fueran importantes?
d) `data_checksums` está en `off` y `wal_log_hints` también. ¿Qué opción queda?
e) Alguien arrancó `db01` como primario durante diez minutos. ¿Qué problema hay y qué haces primero?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `startup` aplica WAL indefinidamente; promover es terminar esa recuperación. |
| T2 | Sin consultas; con lecturas; aplica cada transacción tras un tiempo fijo. |
| T3 | El WAL elimina versiones de filas que la consulta aún necesita. |
| T4 | Cancelar consultas, retrasar la réplica o acumular *bloat* en el primario. |
| T5 | Aplica lo pendiente, crea una *timeline*, elimina `standby.signal` y acepta escrituras. |
| T6 | Planificado y sin pérdida; imprevisto, con posible pérdida si es asíncrono. |
| T7 | Puede tener WAL que no llegó al nuevo: las historias divergen. |
| T8 | Sumas de comprobación o `wal_log_hints`, parada limpia y WAL desde la divergencia; antes de necesitarlo. |
| T9 | Dos primarios con escrituras distintas; no se combinan automáticamente. |
| P1 | a) No: bloquea filas. b) Sí, con posibles conflictos. c) No: escribe en el catálogo. d) No: guarda estadísticas. e) Sí. f) No: modifica la secuencia. |
| P2 | a) Limpieza de filas; bloqueos exclusivos. b) Más retraso; *bloat* en el primario. c) Separar los usos en dos *standbys*. d) `hot_standby` y esperas de al menos 20–30 min. e) El retraso puede crecer sin límite. |
| P3 | a) Hasta las 14:02. b) `pg_wal_replay_pause()`: evita aplicar el borrado. c) `pg_dump -t` y `pg_wal_replay_resume()`. d) Reiniciar con `recovery_target_time` y acción `pause`. e) Va cuatro horas atrás: alarga el cambio. f) No: retraso limitado y sin historial. |
| P4 | a) Parar escrituras, parar `db01`, comparar, promover, `standby.signal`, arrancar y redirigir (la aplicación puede redirigirse tras promover). b) Envía el WAL final y evita dos primarios. c) No tiene cambios que `db02` desconozca. d) Cambiar `primary_conninfo` a `db02`. e) `postgresql.conf`, `pg_hba.conf`, tareas y *slots* no se replican. |
| P5 | a) El punto desde el que las historias son distintas. b) ≈ 0,43 %. c) Se descartan; conservar una copia de `db01` y extraerlas. d) Reconstruir con `pg_basebackup`. e) *Split-brain*: aislar `db01` de la aplicación y conservarlo para comparar los datos. |
