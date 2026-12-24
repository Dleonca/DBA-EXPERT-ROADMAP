# Examen diario — Semana 41, Día 2: PITR

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 41, Día 2: *PITR*), `FUNDAMENTALS/S41D2_PITR.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Recuperación tras caída frente a recuperación desde archivo.
  - Archivos de señal y parámetros de recuperación.
  - Elementos necesarios y elección de la copia base.
  - Procedimiento completo, punto de consistencia y pausa.
  - Líneas de tiempo.
  - Recuperación en servidor auxiliar frente a producción.
  - Efectos secundarios y estimación del RTO.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Elección precisa del objetivo → Semana 41, Día 3; validación → Día 4; otros fallos → Día 5.
  - Administración de réplicas → Semana 44; Flashback y recuperación en Oracle → Semanas 42 y 43.
  - Copias físicas (Semana 40) y archivado (Semana 41, Día 1) se dan por conocidos.

---

## Sección teórica

1. Compara la recuperación tras caída y la recuperación desde archivo: origen del WAL, punto de inicio, punto final y línea de tiempo.

2. ¿Qué diferencia hay entre `recovery.signal` y `standby.signal`? ¿Qué ocurre si existen ambos?

3. ¿Qué elementos son imprescindibles para un PITR?

4. ¿Qué es el punto de consistencia y por qué la copia base debe terminar antes del objetivo?

5. ¿Por qué se crea una línea de tiempo nueva? ¿Qué permite hacer si el punto elegido fue incorrecto?

6. ¿Qué ventaja ofrece `recovery_target_action = 'pause'` junto con `hot_standby = on`?

7. ¿Qué ocurre desde la versión 13 si el WAL termina antes de alcanzar el objetivo? ¿Por qué es una protección?

8. ¿Por qué no se puede hacer PITR de una sola base de datos?

9. ¿Por qué decidir un PITR sobre producción no es solo una cuestión técnica?

---

## Sección práctica

**Ejercicio 1. Elegir la copia base.** Copias disponibles:

| Copia | Inicio | Fin |
| --- | --- | --- |
| B1 | domingo 02:00 | domingo 02:47 |
| B2 | martes 02:00 | martes 02:50 |
| B3 | jueves 02:00 | jueves 02:52 |

El archivo de WAL es continuo desde el domingo a las 01:00 hasta ahora, viernes a las 10:00.

a) Objetivo: miércoles a las 11:42. ¿Qué copia usas?
b) Objetivo: martes a las 02:30. ¿Cuál usas y por qué no B2?
c) B2 está dañada. ¿Sigue siendo posible el objetivo de a)? ¿Con qué coste?
d) Objetivo: domingo a las 01:30. ¿Es posible?
e) Falta un segmento del miércoles a las 09:00. ¿Qué objetivos de ese día se pueden alcanzar?

**Ejercicio 2. Ejecutar la recuperación.** El miércoles a las 11:42 se ejecutó `DELETE FROM ventas.pedidos` sin filtro. Se detecta a las 11:55 y la aplicación sigue registrando pedidos.

a) ¿Recuperas en producción o en un servidor auxiliar? Justifícalo.
b) Ordena los pasos hasta poder consultar los datos recuperados.
c) Escribe la configuración de recuperación para detenerte a las 11:42:00 UTC, en pausa y sin afectar al archivo de producción.
d) Escribe dos consultas para comprobar que el punto es correcto.
e) ¿Cómo devuelves los pedidos sin perder los creados después de las 11:42?
f) ¿Qué comprobarías en claves foráneas y *triggers* al reintroducirlos?

**Ejercicio 3. Interpretar el registro.**

```text
LOG:  redo starts at A/3F000028
LOG:  consistent recovery state reached at A/44000100
LOG:  database system is ready to accept read-only connections
LOG:  recovery stopping before commit of transaction 9188231, time 2026-12-16 11:42:03.512+00
LOG:  pausing at the end of recovery
```

a) ¿Desde qué momento se pueden hacer consultas?
b) ¿Está incluida la transacción 9188231?
c) Escribe la orden para abrir la base a escritura.
d) ¿Qué archivo se crea al hacerlo y qué contiene?
e) En otro intento aparece `recovery ended before configured recovery target was reached`. Da dos causas posibles.

**Ejercicio 4. Estimar el RTO.** Copia base: domingo a las 02:00, 800 GB, restaurada a 200 MB/s. WAL: 40 GB al día, reaplicado a 50 MB/s. Objetivo: miércoles a las 14:00. Inspección y decisión: 20 minutos. (1 GB = 1.000 MB; WAL repartido por igual.)

a) Calcula cada fase y el total.
b) Recalcula con copias diarias a las 02:00.
c) ¿Qué parte de la reaplicación no se puede paralelizar?
d) Propón otras tres medidas para reducir el tiempo.
e) ¿Qué fase falta si se recupera en un servidor auxiliar?

**Ejercicio 5. Prevenir efectos secundarios.** Se restaura producción en un servidor auxiliar. Explica el riesgo y la medida:

a) Conserva `archive_mode = on` y el mismo `archive_command`.
b) Contiene dos suscripciones lógicas activas.
c) Tiene trabajos de `pg_cron` que envían facturas.
d) En otro caso, se hizo el PITR sobre producción: las secuencias han retrocedido y ya se enviaron números de factura a clientes.
e) Se sobrescribió `PGDATA` sin copiarlo antes. ¿Qué se ha podido perder?
f) ¿Qué debes hacer cuanto antes tras promover en producción?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `pg_wal` local, último *checkpoint*, fin del WAL y misma línea; archivo, `backup_label`, objetivo y línea nueva. |
| T2 | Termina al alcanzar el objetivo; continúa indefinidamente. Prevalece la réplica. |
| T3 | Copia base anterior, `backup_label`, WAL continuo, `.history`, misma versión y configuración. |
| T4 | El LSN final de la copia; antes, los archivos mezclan estados. |
| T5 | Para no sobrescribir la historia original; repetir desde la misma copia base. |
| T6 | Permite inspeccionar los datos en modo lectura antes de decidir. |
| T7 | Error fatal: evita abrir en un punto anterior sin advertirlo. |
| T8 | El WAL y el estado de las transacciones son comunes al clúster. |
| T9 | Se descartan transacciones legítimas posteriores de todas las bases. |
| P1 | a) B2. b) B1: B2 aún no había terminado. c) Sí, desde B1, con dos días más de WAL. d) No hay copia anterior. e) Solo los anteriores al hueco, con cualquier copia. |
| P2 | a) Auxiliar: producción conserva lo posterior. b) Restaurar B1 o la más reciente válida, configurar, `recovery.signal`, arrancar, seguir el registro e inspeccionar. c) `restore_command`, `recovery_target_time` con zona, `inclusive = off`, `pause`, `archive_mode = off` y otro puerto. d) `pg_last_xact_replay_timestamp()`; recuento y fecha máxima. e) Extraer e insertar solo los que no existan. f) Filas hijas borradas en cascada, orden y *triggers* que repitan efectos. |
| P3 | a) Tras alcanzar la consistencia. b) No. c) `SELECT pg_promote();`. d) `00000002.history`: línea de origen, LSN y motivo. e) Falta un segmento, objetivo posterior al último archivado u hora mal indicada. |
| P4 | a) 4.000 s ≈ 67 min; 140 GB, 2.800 s ≈ 47 min; con la inspección ≈ 133 min. b) 20 GB, 400 s ≈ 7 min; total ≈ 93 min. c) La realiza un único proceso. d) Incrementales, descarga anticipada del WAL, almacenamiento más rápido o `recovery_prefetch`. e) Extraer y reintroducir los datos. |
| P5 | a) Escribiría en el archivo de producción: desactivarlo. b) Consumiría cambios ajenos: deshabilitarlas y aislar la red. c) Efectos reales duplicados: desactivar y aislar. d) Números reutilizados: ajustar las secuencias por encima del último entregado. e) WAL no archivado y evidencia. f) Una copia base nueva. |
