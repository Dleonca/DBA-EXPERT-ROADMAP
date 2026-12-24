# Examen diario — Semana 31, Día 5: PGA

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 31, Día 5: *PGA*), `FUNDAMENTALS/S31D5_PGA.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Estructura de la PGA: áreas privadas, áreas de trabajo, UGA, PL/SQL.
  - Memoria ajustable y no ajustable.
  - Intermediario de memoria y límite global.
  - Modos óptimo, de una pasada y de varias pasadas.
  - `PGA_AGGREGATE_LIMIT`; contabilidad por proceso.
  - Relación con el tablespace temporal; servidores compartidos y DRCP.
  - Sobreasignación y diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procesamiento SQL y métodos de unión → Semana 32.
  - Esperas en detalle → Semana 33; Resource Manager → Semana 34.
  - Planificación de capacidad → Semana 39.
  - `PGA_AGGREGATE_TARGET` y su asesor a nivel básico (Semana 18, Día 2) se dan por conocidos.
  - No se evalúan porcentajes internos exactos ni parámetros ocultos.

---

## Sección teórica

1. Enumera los componentes de la PGA e indica cuáles gestiona el intermediario de memoria.

2. ¿Qué diferencia de consecuencias hay cuando falta memoria ajustable y cuando crece sin control la no ajustable?

3. ¿Por qué `PGA_AGGREGATE_TARGET` es un objetivo y no un límite?

4. ¿Qué es el límite global de memoria y qué lo hace subir o bajar?

5. Compara los modos óptimo, de una pasada y de varias pasadas.

6. ¿Qué hace Oracle al superar `PGA_AGGREGATE_LIMIT` y a qué sesiones afecta primero?

7. ¿Dónde reside la UGA en servidor dedicado y en servidor compartido, y qué implica para el dimensionamiento?

8. ¿Qué relación hay entre la PGA y el tablespace temporal?

9. Distingue `ORA-04030`, `ORA-04036` y `ORA-01652`.

---

## Sección práctica

**Ejercicio 1. Calcular el límite por defecto.** Usa la regla del mayor entre 2 GB, el 200 % del objetivo y 3 MB por `PROCESSES` (sin considerar los topes por memoria física):

a) Objetivo de 10 GB y `PROCESSES = 4000`.
b) Objetivo de 3 GB y `PROCESSES = 2500`.
c) Objetivo de 512 MB y `PROCESSES = 300`.
d) ¿Qué riesgo tiene fijarlo a 0?
e) ¿Por qué hay que contar con la SGA y el SO antes de aumentarlo?

**Ejercicio 2. La misma consulta, dos tiempos.** Una ordenación de 800 MB tarda 40 segundos a las 03:00 y 6 minutos a las 11:00, con el mismo plan y el mismo volumen. El objetivo es de 20 GB.

a) Explica la diferencia.
b) ¿Qué esperas verías a las 11:00?
c) ¿Qué vistas confirmarían el modo de cada ejecución?
d) A esa hora, una sesión usa 6 GB en colecciones PL/SQL. ¿Cómo influye en la ordenación?
e) Propón dos soluciones distintas y sus límites.

**Ejercicio 3. Interpretar indicadores.** `V$PGASTAT` muestra: objetivo 8 GB; `aggregate PGA auto target` 300 MB; `total PGA allocated` 13,5 GB; `over allocation count` 41.200; `cache hit percentage` 62 %.

a) ¿Qué significa que lo disponible para áreas de trabajo sea solo de 300 MB?
b) Interpreta la sobreasignación.
c) ¿Se resuelve necesariamente aumentando el objetivo?
d) ¿Cómo localizarías a los consumidores? Escribe la consulta por proceso y sesión.
e) `V$PROCESS_MEMORY` atribuye el 80 % a la categoría `PL/SQL`. ¿Qué buscarías en el código?

**Ejercicio 4. Corregir un proceso.** Un procedimiento ejecuta `SELECT * BULK COLLECT INTO v_todo FROM movimientos` (10 millones de filas de unos 600 bytes) y se ejecuta en 5 sesiones a la vez. Aparece `ORA-04036`.

a) Estima la memoria por sesión y en total.
b) ¿Por qué el intermediario no puede evitarlo?
c) Reescribe el patrón de acceso y calcula la memoria aproximada por lote de 1.000 filas.
d) ¿Por qué una sesión inocente podría verse interrumpida? ¿Es lo habitual?
e) ¿Sería correcto limitarse a subir `PGA_AGGREGATE_LIMIT`?

**Ejercicio 5. Casos.** Indica la causa y la acción:

a) La PGA total crece en proporción al número de conexiones, casi todas inactivas.
b) `ORA-01652` en una consulta que antes funcionaba; el temporal no ha cambiado.
c) `MULTIPASSES_EXECUTIONS` mayor que cero en un informe diario.
d) `ORA-04030` en un único proceso con memoria libre en el servidor.
e) Tras pasar a servidor compartido, se agota el *large pool*.
f) Un compañero quiere fijar `SORT_AREA_SIZE` en toda la instancia. Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Área privada (persistente y de ejecución), áreas de trabajo, UGA, PL/SQL, búferes directos. Solo las áreas de trabajo. |
| T2 | Se usa el temporal: más lento. Lo otro presiona la memoria del servidor y acaba en `ORA-04030` o `ORA-04036`. |
| T3 | Solo gobierna la parte ajustable; si la no ajustable crece, el total lo supera. |
| T4 | Máximo que puede recibir un área de trabajo en ese momento; baja con más áreas activas y más memoria no ajustable. |
| T5 | Todo en memoria; una escritura y una lectura en el temporal; repetidas, con un tiempo mucho mayor. |
| T6 | Interrumpe llamadas (`ORA-04036`) y, si no basta, termina sesiones, empezando por las que más memoria no ajustable usan; no afecta a `SYS` ni a procesos de fondo. |
| T7 | En la PGA del proceso; en el *large pool* de la SGA: hay que dimensionarlo. |
| T8 | Lo que no cabe se vuelca a `TEMP`: una PGA pequeña genera E/S y puede agotarlo. |
| T9 | Memoria del proceso o del SO; límite de PGA de la instancia; falta de espacio temporal (u otro tablespace indicado). |
| P1 | a) 20 GB (frente a 11,7). b) ≈ 7,3 GB (frente a 6). c) 2 GB. d) Puede agotarse la memoria del servidor. e) La suma debe caber sin intercambio. |
| P2 | a) De noche recibe memoria para el modo óptimo; en punta el límite global es menor y usa el temporal. b) `direct path write temp` y `direct path read temp`. c) `V$SQL_WORKAREA_ACTIVE` y `V$SQL_WORKAREA`. d) Se descuenta de lo ajustable: baja el límite de todas. e) Objetivo mayor (memoria física), reducir filas y columnas, otra hora, corregir el consumidor PL/SQL. |
| P3 | a) La no ajustable consume casi todo el objetivo. b) El objetivo no pudo respetarse en numerosas ocasiones. c) No: primero, consumidores no ajustables. d) `V$PROCESS` unida a `V$SESSION` por `addr = paddr`, ordenada por `pga_alloc_mem DESC`, con usuario, módulo y `sql_id`. e) `BULK COLLECT` sin `LIMIT`, colecciones de paquete que no se liberan, cachés propias. |
| P4 | a) ≈ 6 GB por sesión, ≈ 30 GB en total (más la sobrecarga). b) No es ajustable. c) Cursor con `BULK COLLECT … LIMIT 1000`: ≈ 600 KB por lote. d) El límite es global: se eligen las mayores consumidoras, así que no es lo habitual, pero puede ocurrir. e) No: solo desplaza el problema; hay que corregir el código. |
| P5 | a) Memoria mínima y UGA por conexión: *pool*, DRCP o servidor compartido. b) Más volumen, plan distinto o menos PGA disponible: `V$TEMPSEG_USAGE`. c) Memoria muy insuficiente: prioridad alta. d) Límites del SO para el proceso o consumo desmedido: `ulimit` y su memoria. e) La UGA y las áreas pasan a la SGA: ampliarlo. f) No: con la gestión automática se ignora; volver a la manual pierde la adaptación, salvo casos puntuales por sesión. |
