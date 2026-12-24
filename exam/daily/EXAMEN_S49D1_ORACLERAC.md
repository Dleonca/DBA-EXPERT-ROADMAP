# Examen diario — Semana 49, Día 1: Oracle RAC

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 49, Día 1: *Oracle RAC*), `FUNDAMENTALS/S49D1_ORACLE_RAC.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de arquitectura):**
  - Una base de datos y varias instancias.
  - Almacenamiento compartido, redes, VIP y SCAN.
  - Elementos propios de cada instancia y compartidos.
  - Procesos, servicios globales y vistas `GV$`.
  - Fallo de una instancia.
  - Escalabilidad, variantes, licencias y relación con Data Guard.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Clusterware y expulsión de nodos → Semana 49, Día 2; ASM → Día 3; Cache Fusion en detalle → Día 4; servicios y nodos → Día 5.
  - Bases distribuidas → Semana 67.
  - Data Guard (Semanas 47 y 48) y recuperación de instancia (Semana 43) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre base de datos e instancia, y cómo cambia la relación en RAC?

2. Compara *shared-everything* y *shared-nothing*. ¿Qué ventaja y qué coste tiene el modelo de RAC?

3. ¿Por qué cada instancia tiene su propio hilo de redo y su propio undo? ¿Por qué están en almacenamiento compartido?

4. ¿Qué aporta una VIP cuando cae un nodo?

5. ¿Qué ventaja ofrece SCAN a los clientes cuando se añade un nodo?

6. Distingue GCS, GES y GRD.

7. ¿Por qué RAC no sustituye a Data Guard ni a las copias?

8. ¿Por qué añadir nodos puede no mejorar el rendimiento?

9. ¿Qué diferencia hay entre RAC y RAC One Node?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica si es propio de cada instancia, compartido o ambas cosas, y explica:

a) *Buffer cache*.
b) Archivos de datos.
c) Grupos de *online redo log*.
d) *Tablespace* de undo.
e) spfile.
f) PGA.

**Ejercicio 2. Usar las vistas y los parámetros.** RAC de dos nodos, `ORCL1` y `ORCL2`.

a) Escribe una consulta con el estado y el hilo de cada instancia.
b) Escribe el número de sesiones de usuario por instancia.
c) Un DBA consulta `V$SESSION` y dice que hay 40 sesiones; la aplicación abre 90. Explica la diferencia.
d) Asigna `UNDOTBS2` solo a `ORCL2` en el spfile.
e) Asigna 32 GB de `SGA_TARGET` a todas. ¿Qué error de capacidad debes evitar?

**Ejercicio 3. Seguir un fallo.** Cae `racnode2`.

a) Ordena: recuperar el hilo 2, detectar la caída, deshacer transacciones sin confirmar, reconfigurar el directorio global.
b) ¿Quién aplica el redo de `ORCL2` y cómo puede leerlo?
c) ¿Qué ocurre con las transacciones no confirmadas de `ORCL2`?
d) ¿Se detiene `ORCL1`? Explica con precisión.
e) ¿Se ha perdido alguna transacción confirmada?

**Ejercicio 4. Calcular la capacidad.** Cada nodo tiene 32 núcleos. La carga usa 22 núcleos de media en cada uno.

a) Si cae uno de los dos nodos, ¿qué carga recibe el otro? ¿Cabe?
b) ¿Cuál es el máximo de uso por nodo para que quepa sin superar el 80 % tras la caída?
c) Con tres nodos y la misma carga total, ¿cuánto usa cada superviviente al caer uno?
d) ¿Qué coste de licencia aumenta al pasar a tres nodos?
e) ¿Es realista suponer que la carga se reparte sin coste adicional? Justifica.

**Ejercicio 5. Revisar una propuesta.** «Compramos RAC de dos nodos, con una sola cabina y una sola red privada. Así no necesitamos copias ni segundo sitio, y la aplicación irá el doble de rápido. Usaremos Standard Edition 2 con 19c».

a) Identifica los puntos únicos de fallo.
b) Corrige la afirmación sobre copias y segundo sitio.
c) Corrige la afirmación sobre el rendimiento.
d) Corrige la licencia.
e) Propón una arquitectura que cubra fallo de nodo, de cabina y de sitio.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Archivos frente a memoria y procesos; varias instancias para una base. |
| T2 | Todos acceden a todo; no hay que repartir datos, pero sí coordinar los bloques. |
| T3 | Escriben sin competir; otra instancia puede leerlos para recuperar. |
| T4 | Migra y rechaza enseguida la conexión, sin esperar el tiempo límite de TCP. |
| T5 | Un nombre único: no cambia la configuración de los clientes. |
| T6 | Coordina bloques; coordina bloqueos; guarda quién tiene qué. |
| T7 | Hay una sola copia de datos: comparte corrupción, errores y desastre. |
| T8 | Si las instancias modifican los mismos bloques, aumenta la coordinación. |
| T9 | Varias instancias activas; una sola, que se traslada. |
| P1 | a) Propio. b) Compartidos. c) y d) Asignados a cada instancia, pero en almacenamiento compartido. e) Compartido, con valores comunes o específicos. f) Propia. |
| P2 | a) `GV$INSTANCE` con `INST_ID` y `THREAD#`. b) `GV$SESSION` con `GROUP BY inst_id`. c) `V$` solo muestra la instancia actual. d) `ALTER SYSTEM SET undo_tablespace … SCOPE = SPFILE SID = 'ORCL2'`. e) `SID = '*'`; que supere la memoria de algún nodo. |
| P3 | a) Detectar, reconfigurar, recuperar y deshacer. b) Una superviviente, desde el almacenamiento compartido. c) Se deshacen. d) Pausa breve y bloques afectados no disponibles; el resto continúa. e) No: su redo está escrito. |
| P4 | a) 44 núcleos: no cabe en 32. b) 25,6 / 2 = 12,8 núcleos, el 40 %. c) 22 núcleos cada uno. d) La opción RAC y la edición, en todos los núcleos. e) No: hay coordinación y puede haber contención. |
| P5 | a) Cabina, red privada y sitio. b) Necesita copias y réplica independiente. c) Depende de la contención de la aplicación. d) SE2 no incluye RAC desde 19c: Enterprise Edition con la opción. e) RAC con redes redundantes, espejo entre cabinas, Data Guard en otro sitio y RMAN. |
