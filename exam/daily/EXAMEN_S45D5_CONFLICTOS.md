# Examen diario — Semana 45, Día 5: Conflictos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 45, Día 5: *Conflictos*), `FUNDAMENTALS/S45D5_CONFLICTOS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diagnóstico y resolución):**
  - Causas y tipos de conflicto.
  - Conflictos que detienen y conflictos que se omiten.
  - Reintentos, `disable_on_error` y retención de WAL.
  - Corrección de datos, `SKIP` y resincronización.
  - Topologías bidireccionales y `origin = none`.
  - Prevención, supervisión y verificación posterior.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Montaje de la replicación → Semana 45, Día 6 (no se evalúa).
  - *Split-brain* y consenso → Semana 46; bases distribuidas → Semana 67.
  - Publicaciones, suscripciones y cambios de esquema (Semana 45, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué un conflicto en una tabla detiene todas las de la suscripción?

2. ¿Qué conflictos provocan error y cuáles se omiten?

3. ¿Por qué un `UPDATE` omitido puede ser más peligroso que un error?

4. ¿Qué ocurre en el publicador mientras el suscriptor reintenta sin éxito?

5. ¿Qué omite exactamente `SKIP`?

6. ¿Por qué el orden recomendado empieza por corregir la causa y no por saltar la transacción?

7. ¿Qué resuelve `origin = none` y qué no resuelve?

8. ¿Por qué un `CHECK` más estricto en el suscriptor es un riesgo?

9. ¿Qué mejora PostgreSQL 18 en la detección de conflictos?

---

## Sección práctica

**Ejercicio 1. Interpretar el error.**

```text
ERROR:  conflict detected on relation "ventas.clientes": conflict=insert_exists
DETAIL: Key (id)=(48211); existing local tuple (48211, Ana Torres, Bogotá); remote tuple (48211, Ana Torres, Medellín).
CONTEXT: ... message type "INSERT" ... in transaction 913004, finished at B/9D2210A8
```

a) ¿Qué ha ocurrido?
b) ¿Qué dato es el correcto y quién lo decide?
c) Escribe la corrección sin perder la transacción remota.
d) ¿Hay que reanudar algo manualmente? Distingue según `disable_on_error`.
e) Escribe la medida que evita que se repita.

**Ejercicio 2. Valorar un `SKIP`.** Con el mismo error, un compañero quiere ejecutar `SKIP` "porque es solo una fila". La transacción 913004 contiene el cliente, un pedido y 15 líneas.

a) ¿Qué se perdería?
b) ¿De dónde se obtiene el LSN y cómo se escribe la orden?
c) Después llega un `UPDATE` de ese pedido. ¿Qué ocurre?
d) ¿En qué caso sí sería razonable?
e) ¿Qué trabajo queda después de un `SKIP`?

**Ejercicio 3. Leer las estadísticas.**

```text
  subname   | apply_error_count | confl_insert_exists | confl_update_missing | confl_delete_missing
 sub_ventas |                37 |                  37 |                  120 |                    4
```

a) ¿Hay 37 filas duplicadas? Explica.
b) ¿Qué indican los 120 y los 4?
c) ¿Qué habrías visto en PostgreSQL 16?
d) ¿Cómo localizas las filas divergentes en una tabla de 200 millones de filas?
e) ¿Qué harías con las tablas afectadas?

**Ejercicio 4. Clasificar y resolver.** Indica si detiene la replicación y cuál es la acción:

a) `permission denied for table pedidos`.
b) Un `DELETE` de una fila que no existe en el suscriptor.
c) Un `ENABLE ALWAYS TRIGGER` del suscriptor falla.
d) El suscriptor exige `NOT NULL` en una columna que el publicador envía nula.
e) Un usuario modificó localmente una fila y después llega su `UPDATE`.
f) Los conflictos de c) y d) se repiten desde hace seis horas. ¿Qué riesgo hay en el publicador?

**Ejercicio 5. Diseñar un sistema bidireccional.** Dos sedes escriben pedidos y ambas necesitan verlos todos.

a) ¿Qué ocurre sin `origin = none`?
b) Escribe la suscripción de una de las sedes.
c) Propón claves que no colisionen, con dos alternativas.
d) Ambas sedes modifican a la vez el mismo pedido. ¿Qué resultado puede haber?
e) Define la regla de escritura que lo evita.
f) El negocio exige que las dos sedes modifiquen cualquier pedido. ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Se respeta el orden de confirmación con un único proceso. |
| T2 | Claves duplicadas y restricciones, error; `UPDATE` o `DELETE` sin fila, se omiten. |
| T3 | La divergencia crece sin detener nada ni avisar. |
| T4 | El *slot* retiene WAL y catálogo. |
| T5 | La transacción remota completa. |
| T6 | Corregir no pierde cambios; saltar crea divergencia. |
| T7 | Evita bucles; no resuelve escrituras simultáneas. |
| T8 | Rechaza datos válidos en el origen y detiene la replicación. |
| T9 | Registro detallado y contadores por tipo, también de los casos que antes eran silenciosos. |
| P1 | a) La fila existía por una inserción local. b) Normalmente el publicador; lo confirma el responsable de los datos. c) `DELETE` de la fila local, tras guardarla si hace falta. d) No si reintenta; con la suscripción deshabilitada, `ENABLE`. e) `REVOKE` de escritura al rol de aplicación. |
| P2 | a) Cliente, pedido y 15 líneas. b) `finished at`: `ALTER SUBSCRIPTION … SKIP (lsn = 'B/9D2210A8')`. c) Se omite: el pedido no existe. d) Si el cambio no debe existir en el destino y se acepta y documenta. e) Verificar, resincronizar y documentar. |
| P3 | a) No: probablemente reintentos del mismo conflicto. b) Cambios sobre filas ausentes: divergencia. c) Los errores, pero no los casos omitidos. d) Recuentos y huellas por rangos de clave. e) Resincronizarlas y corregir la causa. |
| P4 | a) Sí: corregir propietario o permisos. b) No: investigar la ausencia. c) Sí: arreglar o cambiar el modo del *trigger*. d) Sí: igualar la restricción. e) No: prevalece el remoto; evitar escrituras locales. f) Acumulación de WAL, *slot* invalidado o disco lleno. |
| P5 | a) Los cambios vuelven a su origen: errores o bucles. b) `WITH (origin = none, copy_data = false)`, con datos iniciales coherentes. c) UUID; secuencias con incremento 2 y distinto inicio. d) Cada sede puede quedarse con el valor de la otra. e) Cada pedido tiene una sede propietaria. f) La replicación nativa no lo garantiza: un solo primario u otra solución específica. |
