# Examen diario — Semana 30, Día 3: Bloat

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 30, Día 3: *Bloat*), `FUNDAMENTALS/S30D3_BLOAT.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión de la dinámica interna):**
  - Modelo de equilibrio: ritmo de generación, tiempo entre limpiezas y tamaño estable.
  - Elección de la página para una versión nueva; mapa de espacio libre.
  - Por qué una tabla no encoge.
  - Mecánica de la hinchazón en índices B-tree y en TOAST.
  - Cómo calculan los estimadores y sus errores.
  - Episodios de retención y tablas de colas; medidas en el tiempo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Congelamiento → Semana 30, Día 4; árbol de diagnóstico → Día 5.
  - Internals de B-tree en profundidad → Semana 35.
  - Planificación de capacidad → Semana 39; particionamiento → Semana 68; `jsonb` → Semana 69.
  - Ejecución de `pg_repack` y uso de `pgstattuple` (Semana 24, Día 4) se dan por conocidos.

---

## Sección teórica

1. Explica el modelo de equilibrio. ¿Qué determina el tamaño estable de una tabla?

2. ¿Por qué es el pico, y no la media, lo que fija el tamaño a largo plazo?

3. ¿En qué orden busca PostgreSQL sitio para una versión nueva?

4. ¿Por qué el espacio liberado no se aprovecha hasta que `VACUUM` actualiza el mapa de espacio libre? ¿Qué diferencia tiene la poda?

5. ¿Por qué el FSM puede ser aproximado sin causar errores?

6. ¿Por qué un índice puede hincharse con `VACUUM` al día?

7. ¿Qué particularidad tiene la hinchazón de TOAST y por qué pasa desapercibida?

8. Enumera las fuentes de error de los estimadores estadísticos. ¿Para qué son adecuados?

9. Distingue hinchazón en aumento, heredada y en equilibrio. ¿Qué acción corresponde a cada una?

---

## Sección práctica

**Ejercicio 1. Aplicar el modelo.** Una tabla tiene 20 GB de datos vivos y genera 2 GB por hora de versiones muertas.

a) Estima su tamaño en equilibrio con una limpieza cada 30 minutos y cada 6 horas.
b) Una transacción olvidada retiene el horizonte 48 horas. ¿Qué tamaño alcanza aproximadamente?
c) Al terminar esa sesión y vaciar, ¿qué ocupa la tabla y cuánto espacio libre interno tiene?
d) ¿Cuánto tardaría en volver a crecer si se reanuda la limpieza cada 30 minutos?
e) ¿Qué efectos permanentes sufren las consultas y las copias?
f) ¿Qué dos medidas propones, una correctiva y otra preventiva?

**Ejercicio 2. Leer la serie.** Mediciones semanales:

| Semana | Tabla A | Filas A | Tabla B | Filas B | Tabla C | Filas C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 12 GB | 40 M | 80 GB | 30 M | 10,2 GB | 35 M |
| 2 | 19 GB | 40 M | 80 GB | 30 M | 10,6 GB | 35 M |
| 3 | 27 GB | 41 M | 80 GB | 31 M | 10,3 GB | 35 M |
| 4 | 35 GB | 41 M | 80 GB | 31 M | 10,5 GB | 36 M |

a) Clasifica cada tabla según su dinámica.
b) ¿Cuál es urgente y por qué?
c) ¿Qué comprobarías primero en A?
d) ¿Reescribirías B? ¿De qué depende?
e) ¿Qué harías con C?

**Ejercicio 3. Tabla de colas.** Una tabla de tareas mantiene unas 5.000 filas vivas, procesa 2 millones al día (inserción, dos cambios de estado y borrado) y ocupa 9 GB. Tiene índices en `estado` y `creada_en`.

a) ¿Cuántas versiones muertas genera al día, como mínimo?
b) ¿Por qué crece el índice sobre `creada_en`?
c) ¿Por qué el índice en `estado` agrava el problema?
d) Propón la configuración de autovacuum y de almacenamiento.
e) Propón un cambio de diseño que evite el problema.
f) ¿Por qué un informe de dos horas en la misma base es especialmente dañino aquí?

**Ejercicio 4. Estimar y confirmar.** Un estimador indica un 38 % de hinchazón en una tabla con columnas `jsonb` y `numeric` y un 25 % en otra con enteros y fechas.

a) ¿Cuál de los dos valores te merece menos confianza y por qué?
b) ¿Cómo confirmarías cada uno con el menor coste?
c) ¿Qué puede hacer que `pgstattuple_approx` sea impreciso?
d) Una tabla con `fillfactor = 70` aparece siempre con un 30 % libre. ¿Es hinchazón?
e) ¿Cómo medirías la hinchazón de su tabla TOAST?

**Ejercicio 5. Valorar afirmaciones.** Argumenta:

a) "Hemos borrado la mitad de la tabla y ejecutado `VACUUM`: ya hay más espacio en disco."
b) "La poda resuelve la hinchazón, así que autovacuum importa menos."
c) "En Oracle, una transacción olvidada produce el mismo efecto sobre las tablas."
d) "Actualizar el campo `estado` de una fila con un documento de 5 MB duplica el documento."
e) "Un 20 % de espacio libre en una tabla muy actualizada es un problema."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Datos vivos más ritmo de generación por el tiempo entre limpiezas **efectivas** (más relleno y fragmentación). |
| T2 | El espacio se reutiliza, pero no se devuelve: la tabla conserva el máximo alcanzado hasta una reescritura. |
| T3 | Misma página (actualización) → última usada por la sesión → FSM → ampliar. |
| T4 | Las inserciones solo encuentran lo que el FSM anuncia. La poda no lo actualiza: beneficia sobre todo a las actualizaciones de esa misma página. |
| T5 | Solo es una pista: el proceso comprueba la página y busca otra si no cabe. |
| T6 | Las páginas casi vacías no se fusionan y solo se reciclan al quedar totalmente vacías; divisiones y patrones de cola. |
| T7 | Se reescribe el valor completo al modificarlo y es otra relación, con umbrales propios, que hay que medir aparte. |
| T8 | `reltuples`, ancho medio antes de comprimir, alineación, columnas sin estadísticas. Detectar candidatas, no decidir. |
| T9 | Crece sin más filas: corregir la causa. Estable y alta: reescritura puntual si importa. Ligeras oscilaciones: nada. |
| P1 | a) ≈ 21 GB y ≈ 32 GB. b) ≈ 116 GB (20 + 96). c) Sigue en ≈ 116 GB, con unos 96 GB libres. d) No crecería: reutiliza el espacio libre. e) Recorridos completos y copias físicas unas 5–6 veces mayores, caché menos eficaz. f) Reescritura en línea; `idle_in_transaction_session_timeout` (o `transaction_timeout`) y alerta. |
| P2 | a) A en aumento; B heredada o grande por naturaleza; C en equilibrio. b) A: crece sin más filas. c) Horizonte retenido, ejecución de autovacuum y umbrales. d) Confirmar antes la hinchazón (filas anchas también lo explicarían); según impacto y espacio. e) Nada. |
| P3 | a) Unos 6 millones (dos actualizaciones y un borrado por tarea). b) Patrón de cola: se insertan claves a la derecha y se vacía la izquierda. c) Impide que los cambios de estado sean HOT. d) Umbral absoluto bajo con escala 0, coste propio, `fillfactor` bajo; truncado según réplicas. e) Particiones por tiempo que se eliminan, índice parcial, borrado directo sin estados intermedios. f) Durante dos horas no se elimina ninguna versión: crecimiento proporcional a su enorme rotación. |
| P4 | a) La primera: anchos variables, compresión y TOAST. b) `pgstattuple_approx`, y `pgstattuple` si hace falta. c) FSM desactualizado en las páginas que omite. d) No: es la reserva configurada. e) `pg_relation_size(reltoastrelid)` y `pgstattuple` sobre ella. |
| P5 | a) Incorrecta: queda libre dentro de la tabla. b) Incorrecta: no limpia índices, no actualiza el FSM ni cruza páginas. c) Incorrecta: crece el *undo*, no la tabla. d) Incorrecta: se reutiliza el puntero TOAST. e) Incorrecta: es normal y útil para reutilizarlo. |
