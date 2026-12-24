# Examen diario — Semana 45, Día 3: Subscriptions

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 45, Día 3: *Subscriptions*), `FUNDAMENTALS/S45D3_SUBSCRIPTIONS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de operación):**
  - Elementos y opciones de una suscripción.
  - Sincronización inicial y estados por tabla.
  - Procesos de aplicación y de copia.
  - Pausa, refresco, cambio y eliminación.
  - Retraso y reparto de carga.
  - Seguridad, propietarios y supervisión.
  - Conversión de un *standby* con `pg_createsubscriber`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cambios de esquema, secuencias y corte → Semana 45, Día 4; `SKIP` y resolución de errores → Día 5.
  - `pg_upgrade` → Semana 64.
  - Conceptos y publicaciones (Semana 45, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué crea `CREATE SUBSCRIPTION` en cada servidor con las opciones por defecto?

2. Describe la sincronización inicial de una tabla.

3. ¿Por qué el suscriptor no es consistente entre tablas hasta que todas están listas?

4. Diferencia `DISABLE` y `DROP` respecto al *slot*.

5. ¿Cuándo es válido `copy_data = false` y qué ocurre si se usa mal?

6. ¿Qué ventaja y qué inconveniente tiene `disable_on_error = true`?

7. ¿Qué hace `streaming = parallel` y a qué transacciones ayuda?

8. ¿Qué se gana y qué se pierde al repartir las tablas en varias suscripciones?

9. ¿Por qué se recomienda revocar la escritura sobre las tablas suscritas?

---

## Sección práctica

**Ejercicio 1. Interpretar la sincronización.**

```text
      tabla          | srsubstate | srsublsn
 ventas.categorias   | r          | B/90012A00
 ventas.productos    | d          |
 ventas.devoluciones | i          |
```

a) Explica el estado de cada tabla.
b) ¿Se puede publicar ya un informe que combine `productos` y `categorias`?
c) `devoluciones` lleva horas sin avanzar. Indica dos causas posibles.
d) ¿Qué parámetros revisas en el suscriptor?
e) ¿Qué ocurre con los cambios hechos en `productos` durante la copia?

**Ejercicio 2. Estimar la copia inicial.** Hay cuatro tablas de 600, 200, 100 y 100 GB. Cada proceso copia a 100 MB/s y `max_sync_workers_per_subscription = 2`. El publicador genera 20 GB de WAL por hora. (1 GB = 1.000 MB.)

a) Calcula la duración, suponiendo que la tabla mayor empieza en primer lugar.
b) ¿Mejora con cuatro procesos? Explica.
c) ¿Cuánto WAL retiene el *slot* durante la copia, aproximadamente?
d) `max_slot_wal_keep_size` es de 20 GB. ¿Qué ocurrirá?
e) ¿Qué alternativa evita la copia si hay un *standby* físico al día?

**Ejercicio 3. Crear y administrar.** Escribe:

a) La suscripción a `pub_catalogo`, con conexión cifrada verificada, que se deshabilite ante un error.
b) La incorporación de una tabla recién añadida a la publicación.
c) La pausa y la reanudación durante un mantenimiento.
d) El cambio de servidor de origen por uno con otra dirección.
e) La consulta de control del *slot* durante la pausa.

**Ejercicio 4. Retirar una suscripción.** El publicador está apagado y no volverá hasta mañana. `DROP SUBSCRIPTION sub_ventas` falla.

a) ¿Por qué falla?
b) Escribe la secuencia para eliminarla ahora.
c) ¿Qué queda pendiente y cuándo se hace?
d) ¿Qué pasará si se olvida?
e) ¿Cómo lo registrarías para que no se olvide?

**Ejercicio 5. Diagnosticar.** Indica la causa probable y la acción:

a) `subenabled = f`, sin que nadie la haya deshabilitado.
b) El retraso crece solo durante cargas de una única transacción de 80 GB.
c) El retraso crece siempre, con miles de transacciones pequeñas por segundo y un núcleo saturado en el suscriptor.
d) Los `UPDATE` de una tabla con `REPLICA IDENTITY FULL` tardan segundos por fila.
e) Al crear la sexta suscripción, no arranca su proceso de aplicación.
f) Un usuario ve la contraseña en el código de despliegue. ¿Qué alternativa propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | *Slot* en el publicador; suscripción, origen y procesos en el suscriptor; inicia la copia. |
| T2 | *Slot* temporal con *snapshot*, `COPY`, cambios pendientes y entrega al proceso principal. |
| T3 | Cada tabla se copia en su propio *snapshot*. |
| T4 | Pausa y el *slot* sigue reteniendo; elimina también el *slot* remoto. |
| T5 | Si los datos coinciden con el inicio del *slot*; si no, conflictos y divergencias. |
| T6 | Evita reintentos sin fin; la replicación queda parada hasta que alguien actúe. |
| T7 | Recibe y aplica en paralelo transacciones grandes antes de confirmarse. |
| T8 | Más procesos de aplicación; se pierde la consistencia entre suscripciones. |
| T9 | Evita divergencias y conflictos. |
| P1 | a) Lista; copiando; pendiente. b) No: datos parciales. c) Sin procesos libres o errores repetidos. d) `max_sync_workers_per_subscription`, `max_logical_replication_workers` y `max_worker_processes`. e) Se aplican después, desde su *snapshot*. |
| P2 | a) 6.000 s = 100 min; las otras tres terminan en 67. b) No: manda la tabla mayor. c) ≈ 33 GB. d) El *slot* puede invalidarse y la copia habría que repetirla: ampliar el límite. e) `pg_createsubscriber` (PG 17+). |
| P3 | a) `sslmode=verify-full` y `disable_on_error = true`. b) Crear la tabla y `REFRESH PUBLICATION`. c) `DISABLE` y `ENABLE`. d) `ALTER SUBSCRIPTION … CONNECTION`, comprobando que el *slot* existe allí. e) Diferencia entre el LSN actual y `restart_lsn` en el publicador. |
| P4 | a) Necesita conectar para borrar el *slot*. b) `DISABLE`, `SET (slot_name = NONE)` y `DROP`. c) `pg_drop_replication_slot('sub_ventas')` cuando vuelva. d) *Slot* huérfano: retiene WAL y puede llenar el disco. e) Tarea con responsable, más alerta de *slots* inactivos. |
| P5 | a) Error con `disable_on_error`: revisar el registro. b) Decodificación al confirmar: `streaming` o lotes. c) Un solo proceso: repartir tablas. d) Recorridos completos: clave o índice adecuado. e) Límite de procesos, *slots* o `walsenders`. f) `.pgpass` o certificados, y cambiar la contraseña. |
