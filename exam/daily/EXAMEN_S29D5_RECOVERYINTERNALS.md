# Examen diario — Semana 29, Día 5: Recovery internals

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 29, Día 5: *Recovery internals*), `FUNDAMENTALS/S29D5_RECOVERY_INTERNALS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y razonamiento):**
  - Puntos de partida: `pg_control`, `backup_label` y archivos de señal.
  - Bucle de reproducción; idempotencia; fin del WAL válido.
  - Punto de coherencia y consultas en una réplica.
  - Objetivos de PITR y acciones al alcanzarlos.
  - Líneas temporales y archivos de historia; promoción.
  - Rendimiento de la reproducción; conflictos de recuperación.
  - Herramientas y sus riesgos (`pg_rewind`, `pg_resetwal`); errores típicos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Vacuum* interno → Semana 30.
  - Copias base y ejecución completa de PITR → Semanas 40 y 41.
  - Recuperación en Oracle → Semanas 33 y 43.
  - Montaje y operación de réplicas → Semana 44; conmutación automática → Semana 46.
  - *Checkpoints* y archivado (Semana 29, Días 2 y 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre arrancar sin archivo de señal, con `recovery.signal` y con `standby.signal`?

2. ¿Por qué en una restauración se usa `backup_label` en lugar de `pg_control`?

3. ¿Qué hace que reproducir dos veces el mismo registro sea inofensivo?

4. ¿Cómo sabe el servidor, tras una caída, que ha llegado al final del WAL? ¿Es un error?

5. ¿Qué ocurre con las transacciones que no habían confirmado? Compáralo con Oracle en términos generales.

6. ¿Qué es el punto de coherencia y por qué una copia en caliente no puede abrirse antes?

7. ¿Qué es una línea temporal y qué problema resuelve?

8. ¿Por qué la reproducción puede ser más lenta que la generación de WAL? ¿Qué mejora la versión 15?

9. ¿Qué es un conflicto de recuperación y qué compromiso plantean sus parámetros?

---

## Sección práctica

**Ejercicio 1. Simular la reproducción.** El punto de *redo* es `0/5000`. En disco, la página A tiene LSN `0/5200`; la B, `0/4800`; la C quedó escrita a medias. El WAL contiene:

| LSN | Registro |
| --- | --- |
| 0/5100 | Modifica A |
| 0/5300 | Modifica C, con imagen completa |
| 0/5400 | Modifica B |
| 0/5500 | `COMMIT` de T1 (autora de los cambios en A y C) |
| 0/5600 | Modifica B (T2) |
| 0/5700 | Registro con CRC inválido |

a) Indica qué se hace con cada registro.
b) ¿Qué LSN tendrá cada página al final?
c) ¿Cómo se resuelve el estado de C?
d) ¿Qué ocurre con los cambios de T2, incluido el de `0/5400` si también era suyo?
e) ¿Qué ocurriría si la caída se repitiese durante la recuperación?

**Ejercicio 2. Planificar un PITR.** A las 10:42:15 alguien ejecutó y confirmó `DELETE FROM clientes`. La copia base terminó a las 02:30 y el archivo está completo.

a) Elige el objetivo de recuperación y justifica el margen.
b) ¿Qué acción configurarías al alcanzarlo y por qué?
c) Enumera los pasos, desde la restauración hasta la apertura.
d) Al comprobar, faltan pedidos de las 10:41 que deberían estar. ¿Puedes avanzar? ¿Y si te hubieras pasado de las 10:42:15?
e) ¿Por qué la restauración se hace en otro servidor si solo se perdió una tabla?
f) ¿Qué debes hacer justo después de abrir la base?

**Ejercicio 3. Líneas temporales.** Tras el PITR, la base opera en la línea 2. Una semana después se promueve su réplica.

a) ¿En qué línea temporal queda la nueva primaria?
b) ¿Qué archivos de historia existen y qué contienen?
c) ¿Cómo distinguirías por el nombre dos segmentos con la misma posición y distinta línea?
d) ¿Qué ocurriría si se pierde el archivo `.history` de la línea 3?
e) ¿Cómo podría el antiguo primario volver como réplica sin copiar toda la base y qué requisitos exige?

**Ejercicio 4. Errores.** Explica la causa y la acción:

a) `invalid record length at 4A/2C1D0040` tras un corte de energía.
b) `could not locate required checkpoint record`.
c) `recovery ended before configured recovery target was reached`.
d) `WAL ends before end of online backup`.
e) `requested WAL segment … has already been removed`, en una réplica.
f) `canceling statement due to conflict with recovery`.

**Ejercicio 5. Decisiones peligrosas.** Valora cada propuesta y argumenta:

a) "La restauración falla; borremos `backup_label` y arrancará."
b) "El servidor no arranca: ejecutemos `pg_resetwal -f` y seguimos trabajando."
c) "Pongamos `max_standby_streaming_delay = -1` para que nunca se cancele un informe en la réplica de conmutación."
d) "Una réplica con aplicación retrasada una hora sustituye a las copias."
e) "La recuperación lleva 20 minutos sin terminar: matemos el proceso y reiniciemos."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Recuperación tras caída con el WAL local; recuperación desde archivo hasta un objetivo y apertura en una línea nueva; recuperación continua como réplica. |
| T2 | La copia se hace en caliente: `pg_control` puede ser posterior al inicio y se omitiría WAL necesario. |
| T3 | El LSN de la página: si ya es igual o posterior, el cambio se omite. |
| T4 | Encuentra un registro incompleto o con CRC o continuidad inválidos. Es lo normal. |
| T5 | Sin registro de confirmación, se consideran abortadas; sus versiones quedan muertas para `VACUUM`. No hay fase de deshacer, a diferencia de Oracle. |
| T6 | LSN a partir del cual todas las páginas son coherentes; las páginas se copiaron en momentos distintos y hay que llegar al menos al final de la copia. |
| T7 | Rama de la historia del WAL: evita colisiones entre segmentos anteriores y posteriores a una bifurcación. |
| T8 | Aplica un solo proceso lo que generaron muchos, con lecturas síncronas. Precarga de bloques (`recovery_prefetch`). |
| T9 | La reproducción necesita eliminar o bloquear algo que una consulta usa: esperar retrasa la réplica; cancelar perjudica a la consulta; el *feedback* traslada la hinchazón al primario. |
| P1 | a) 5100: omitido (A ya está en 5200). 5300: imagen restaurada. 5400 y 5600: aplicados. 5500: T1 confirmada. 5700: fin. b) A 0/5200, B 0/5600, C 0/5300. c) Con la imagen completa, sin leer la página rota. d) Se aplican físicamente, pero T2 no confirmó: son versiones invisibles. e) Se repetiría sin problema gracias a los LSN. |
| P2 | a) P. ej., `recovery_target_time` a las 10:42:14, o el XID con `inclusive = off` si se conoce: lo más cerca posible antes del borrado. b) `pause`: comprobar antes de abrir. c) Copia base con `backup_label` → configurar restauración y objetivo → `recovery.signal` → arrancar → comprobar → reanudar (promueve). d) Sí: reiniciar con un objetivo posterior antes de promover; si se pasó, hay que restaurar de nuevo. e) Para no perder el trabajo posterior del resto de la base: extraer la tabla y volver a insertarla. f) Copia base nueva y revisión del archivado. |
| P3 | a) 3. b) `00000002.history` y `00000003.history`: antecesoras y LSN de bifurcación. c) Los ocho primeros caracteres. d) No se podría seguir o verificar esa historia: recuperarlo del archivo. e) `pg_rewind`, con `wal_log_hints` o sumas de verificación y parada limpia. |
| P4 | a) Fin normal del WAL: ninguna. b) Falta el segmento inicial: revisar `restore_command` y el archivo. c) Archivo incompleto o objetivo posterior al último WAL. d) Falta WAL de la copia: sin él no es utilizable. e) El primario ya lo recicló: archivo, *slot* o reconstruir. f) Conflicto con la reproducción: ajustar tiempos, *feedback* o la consulta. |
| P5 | a) Nunca: corrupción silenciosa. b) Último recurso: puede perder y corromper datos; copiar antes los archivos y después volcar a un clúster nuevo. c) No en una réplica de conmutación: retraso ilimitado; réplica separada para informes. d) No: protege de errores recientes, pero no es una copia. e) No: se empezaría de nuevo; vigilar el progreso en el registro (15+). |
