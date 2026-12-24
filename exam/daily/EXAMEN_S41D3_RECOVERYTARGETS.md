# Examen diario — Semana 41, Día 3: Recovery targets

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 41, Día 3: *Recovery targets*), `FUNDAMENTALS/S41D3_RECOVERY_TARGETS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de precisión operativa):**
  - Tipos de objetivo: `immediate`, nombre, tiempo, transacción y LSN.
  - Inclusión y exclusión; acción final.
  - Orden de confirmación frente a orden de XID.
  - Elección de la línea de tiempo.
  - Localización del objetivo con `pg_waldump` y otras fuentes.
  - Avance progresivo durante la pausa.
  - Zonas horarias; preparación previa al incidente.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Validación de restauraciones → Semana 41, Día 4; otros fallos → Día 5.
  - Objetivos de recuperación en Oracle → Semana 43; auditoría avanzada → Semanas 65 y 72.
  - Procedimiento de PITR (Semana 41, Día 2) se da por conocido.

---

## Sección teórica

1. ¿Por qué no es posible detener la recuperación a mitad de una transacción?

2. Compara los cinco tipos de objetivo en precisión y facilidad de obtención.

3. ¿Por qué es incorrecto pensar que `recovery_target_xid = 5004` recupera "todas las transacciones menores que 5004"?

4. ¿Qué hora se compara con `recovery_target_time`: la de inicio o la de confirmación? ¿Qué implica para una transacción larga?

5. ¿Cómo afecta `recovery_target_inclusive` a cada tipo de objetivo? ¿A cuál no se aplica?

6. ¿Cuándo usarías `recovery_target = 'immediate'`?

7. Estando en pausa, ¿por qué se puede avanzar, pero no retroceder?

8. ¿Qué diferencia hay entre `latest`, `current` y un número en `recovery_target_timeline`?

9. ¿Qué ocurre si se configuran dos objetivos a la vez? ¿Y si no se configura ninguno?

---

## Sección práctica

**Ejercicio 1. Localizar el objetivo.** Salida resumida de `pg_waldump`:

| tx | lsn del COMMIT | Hora (UTC) | Detalle |
| --- | --- | --- | --- |
| 5001 | C/10000100 | 10:15:02.100 | |
| 5007 | C/10000280 | 10:15:03.250 | |
| 5004 | C/100003A0 | 10:15:03.251 | rels: base/16384/30112 |
| 5005 | C/10000460 | 10:15:03.252 | |
| 5002 | C/10000700 | 10:15:09.400 | |

La tabla borrada por error tenía el *relfilenode* 30112.

a) ¿Qué transacción contiene el error?
b) Escribe la configuración por LSN y la equivalente por XID.
c) ¿Qué transacciones de la tabla se recuperan y cuáles no?
d) ¿Qué ocurre con `recovery_target_time = '… 10:15:03+00'`? ¿Y con `10:15:04+00`?
e) ¿Se puede recuperar 5005 sin el error mediante PITR? ¿Cómo la conservarías?

**Ejercicio 2. Zonas horarias.** Un usuario de Bogotá (UTC−5) informa: "se borró a las 11:42". El servidor usa `timezone = 'UTC'`.

a) ¿A qué hora UTC corresponde?
b) Se configura `recovery_target_time = '2026-12-16 11:42:00'`. ¿Qué instante se recupera, en hora de Bogotá?
c) ¿Cuántas horas de cambios se perderían de más?
d) Escribe el valor correcto de dos formas.
e) El reloj del servidor de aplicaciones va 90 segundos adelantado. ¿Cómo afecta y cómo confirmas la hora real?

**Ejercicio 3. Elegir el tipo de objetivo.** Justifica el tipo, la inclusión y la acción:

a) Un despliegue planificado para esta noche.
b) Un `DROP TABLE` en un sistema con 800 confirmaciones por segundo.
c) Comprobar automáticamente que la copia base de anoche arranca.
d) Los registros muestran el XID exacto de un `UPDATE` erróneo.
e) Se perdió el servidor y se quiere recuperar todo lo posible.
f) Se quiere conservar la transacción 7120, pero nada posterior.

**Ejercicio 4. Navegar por líneas de tiempo.** Desde la copia B1 (línea 1) se hizo un PITR a las 11:20, que creó la línea 2. Una hora después se descubre que el punto correcto era las 11:41 de la historia original.

a) Dibuja la situación.
b) ¿Qué ocurriría al repetir desde B1 con el valor por defecto de `recovery_target_timeline`?
c) Escribe la configuración correcta.
d) ¿Qué número tendrá la línea nueva al promover, si `00000002.history` está en el archivo?
e) ¿Qué archivos deben existir para poder recorrer la historia más adelante?

**Ejercicio 5. Avanzar con prudencia y prepararse.** Solo se sabe que el error ocurrió "entre las 11:35 y las 11:45".

a) Describe una estrategia con pausas sucesivas.
b) En pausa a las 11:40 los datos están bien. ¿Qué haces para llegar a las 11:42?
c) Al llegar a las 11:44, el error ya está aplicado. ¿Qué opciones quedan?
d) Escribe las órdenes que ejecutarías antes de un despliegue para tener un objetivo exacto y archivado.
e) Propón tres parámetros que habrían facilitado conocer el XID y la hora. ¿Cuál exige reinicio?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Los cambios solo son visibles con la confirmación, y ahí se evalúa el objetivo. |
| T2 | Fijo; exacto si se creó antes; aproximado; exacto con registros; exacto con análisis. |
| T3 | Cuenta el orden de confirmación, no el de asignación. |
| T4 | La de confirmación: una larga iniciada antes, pero confirmada después, no se recupera. |
| T5 | Detenerse después o antes del objetivo en tiempo, XID y LSN. No a los puntos con nombre. |
| T6 | Abrir la copia tal cual, clonar o verificar. |
| T7 | Los cambios ya se aplicaron a los archivos: hay que restaurar de nuevo. |
| T8 | La más reciente del archivo, la de la copia base o una concreta. |
| T9 | El servidor no arranca; recupera hasta el final del WAL disponible. |
| P1 | a) 5004. b) `recovery_target_lsn = 'C/100003A0'` o `recovery_target_xid = '5004'`, con `inclusive = off`. c) Sí 5001 y 5007; no 5004, 5005 ni 5002, aunque 5002 tenga un XID menor. d) Se pierde 5007; se incluye el borrado. e) No; recuperar en un auxiliar y reintroducir solo la tabla. |
| P2 | a) 16:42. b) Las 06:42. c) Cinco. d) `… 11:42:00-05` o `… 16:42:00+00`, o con nombre de zona. e) La hora informada es posterior a la real; confirmar con el registro del servidor o `pg_waldump`. |
| P3 | a) Nombre, `pause`. b) LSN, `off`, `pause`. c) `immediate`, `promote`. d) XID, `off`, `pause`. e) Ninguno: todo el WAL disponible. f) XID 7120, `on`. |
| P4 | a) Bifurcación de la línea 2 a las 11:20. b) Seguiría la línea 2 y no llegaría al punto deseado. c) `recovery_target_timeline = '1'`, o `current`, y la hora de las 11:41 con zona. d) 3. e) Los `.history` y los segmentos de cada línea. |
| P5 | a) Empezar antes de las 11:35 y avanzar en pasos cortos, inspeccionando. b) Cambiar el objetivo y reiniciar el servidor. c) Restaurar otra vez la copia base y elegir un punto anterior; afinar con `pg_waldump`. d) `pg_create_restore_point()` con nombre único y `pg_switch_wal()`. e) `log_statement`, `log_line_prefix` con hora y XID, y `track_commit_timestamp`, que exige reinicio. |
