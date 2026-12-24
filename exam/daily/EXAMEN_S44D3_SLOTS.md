# Examen diario — Semana 44, Día 3: Slots

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 44, Día 3: *Slots*), `FUNDAMENTALS/S44D3_SLOTS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de operación y prevención):**
  - *Slots* físicos y lógicos, permanentes y temporales.
  - `restart_lsn`, `xmin` y `catalog_xmin`.
  - Ciclo de vida, avance e invalidación.
  - Interpretación de `pg_replication_slots`.
  - Límites de retención y comparación con otros mecanismos.
  - Riesgos: disco lleno, *bloat* y *wraparound*.
  - Alertas, inventario y retirada.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Replicación síncrona → Semana 44, Día 4; análisis del retraso → Día 5.
  - Suscripciones y sincronización de *slots* lógicos → Semana 45; captura de cambios (CDC) → Semana 67.
  - *Streaming* y replicación física (Semana 44, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve un *slot* y qué riesgo introduce?

2. Diferencia lo que retiene un *slot* físico y uno lógico.

3. ¿Qué es `restart_lsn` y qué lo hace avanzar?

4. ¿Qué ocurre con un *slot* permanente cuando su consumidor se desconecta?

5. ¿Qué significan los valores `reserved`, `extended`, `unreserved` y `lost`?

6. ¿Cómo puede un *slot* provocar *bloat* en todo el clúster?

7. ¿Qué hace `max_slot_wal_keep_size` y qué sacrifica?

8. ¿Qué cambia si se crea un *slot* físico con reserva inmediata?

9. ¿Qué pasa con los *slots* del antiguo primario tras un *failover*?

---

## Sección práctica

**Ejercicio 1. Interpretar el estado.** `max_slot_wal_keep_size = 64GB` y el primario genera 10 GB de WAL por hora.

```text
 slot_name      | slot_type | active | wal_status | wal_retenido | margen  | edad_xmin
 standby_db03   | physical  | f      | extended   | 58 GB        | 6144 MB |   4821390
 standby_db02   | physical  | t      | reserved   | 12 MB        | 63 GB   |       210
 sub_inventario | logical   | t      | reserved   | 220 MB       | 63 GB   |
```

a) ¿Qué *slot* exige atención y por qué dos motivos?
b) ¿Cuánto falta para que se invalide?
c) ¿Cuánto tiempo lleva aproximadamente sin avanzar?
d) ¿Qué preguntas antes de eliminarlo?
e) ¿Qué indica que tenga `xmin`?

**Ejercicio 2. Elegir la retención.** Compara para un *standby* que puede estar desconectado hasta 8 horas. El primario genera 10 GB/h y su volumen de WAL tiene 200 GB libres.

a) Calcula el WAL necesario.
b) Valora `wal_keep_size`.
c) Valora un *slot* sin límite.
d) Propón un límite para el *slot* y justifica el número.
e) ¿Qué añade un archivo de WAL a d)?

**Ejercicio 3. Responder a una emergencia.** El primario se ha detenido: `PANIC: … No space left on device`. Tras recuperar espacio y arrancar:

```text
 cdc_antiguo | f | 340 GB
```

a) Un compañero quiere borrar archivos de `pg_wal` con `rm`. Responde.
b) Ordena los pasos para resolver la causa.
c) Escribe la eliminación del *slot*.
d) ¿El espacio se libera al instante? Explica.
e) Propón tres medidas para que no se repita.

**Ejercicio 4. Escribir y corregir.**

a) Crea un *slot* físico para `db04` que reserve WAL desde ahora, y configura el *standby*.
b) `pg_drop_replication_slot` falla porque el *slot* está activo. ¿Qué haces?
c) Escribe la consulta que muestra el WAL retenido y la edad de los horizontes.
d) Esa consulta falla en un *standby* con *slots* propios. ¿Por qué y qué cambias?
e) Un *slot* aparece como `lost`. ¿Qué opciones tiene su *standby*?

**Ejercicio 5. Diseñar la gestión.**

a) Define cuatro alertas con un umbral y su motivo.
b) Escribe el procedimiento para retirar un *standby*.
c) Propón una norma de nombres y los datos del inventario.
d) `hot_standby_feedback` está activo y un informe del *standby* dura seis horas. ¿Qué efecto tiene en el primario?
e) Tras un *failover*, los otros *standbys* no conectan porque su *slot* no existe. ¿Qué faltaba en el plan?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Conserva el WAL que falta por consumir; puede llenar el disco si el consumidor no vuelve. |
| T2 | WAL y quizá `xmin`; WAL y `catalog_xmin`. |
| T3 | El WAL más antiguo que puede necesitar el consumidor; avanza con sus confirmaciones. |
| T4 | Queda inactivo y sigue reteniendo. |
| T5 | Dentro de lo normal; por encima, pero retenido; ya sin garantía; WAL perdido. |
| T6 | Su horizonte impide que `VACUUM` elimine filas muertas. |
| T7 | Limita lo retenido e invalida el *slot*; sacrifica la continuidad del consumidor. |
| T8 | Protege el WAL desde la creación, no desde la primera conexión. |
| T9 | No existen en el nuevo; hay que crearlos, salvo los lógicos sincronizados. |
| P1 | a) `standby_db03`: retención de WAL y horizonte antiguo. b) ≈ 36 min. c) ≈ 5,8 h. d) Si `db03` volverá, cuándo y si tiene otra fuente de WAL. e) Tenía `hot_standby_feedback` activo. |
| P2 | a) 80 GB. b) Consumo conocido, pero siempre ocupado y sin adaptación. c) Exacto, pero puede llenar el volumen en 20 h. d) Entre 80 y 200 GB con margen, por ejemplo 100–120. e) Continuidad si el *slot* se invalida. |
| P3 | a) Puede hacer irrecuperable el clúster: no. b) Identificar el *slot*, confirmar con el responsable, eliminarlo, *checkpoint* y verificar. c) `SELECT pg_drop_replication_slot('cdc_antiguo')`. d) No: al reciclar en los *checkpoints*. e) Límite, alertas e inventario. |
| P4 | a) `pg_create_physical_replication_slot('standby_db04', true)` y `primary_slot_name`. b) Detener antes a su consumidor. c) `pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)` y `age()`. d) En recuperación no hay posición de escritura: `pg_last_wal_receive_lsn()` o la de aplicación. e) Ponerse al día desde el archivo y recrear el *slot*, o reconstruirse. |
| P5 | a) Inactividad, WAL retenido, estado, edad del horizonte o espacio libre. b) Parar el *standby*, comprobar que está inactivo, eliminar el *slot* y actualizar inventario y alertas. c) Rol y consumidor; responsable, fecha y uso. d) No se limpian filas durante ese tiempo: *bloat*. e) Crear los *slots* en el candidato y reapuntar los *standbys*. |
