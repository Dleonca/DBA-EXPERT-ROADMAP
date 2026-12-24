# Examen diario — Semana 67, Día 4: Particionamiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 67, Día 4: *Particionamiento*), `FUNDAMENTALS/S67D4_PARTICIONAMIENTO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y mantenimiento):**
  - Rango, lista, hash y métodos compuestos.
  - Elección de la clave.
  - Poda e índices.
  - Operaciones de mantenimiento.
  - Reparto entre nodos y puntos calientes.
  - Ciclo de vida de los datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Sharding → Semana 67, Día 5.
  - Reparto geográfico y latencia → Semana 68; extensiones en profundidad → Semana 69; costes → Semana 71.
  - Particionado básico, planes, índices, tareas programadas (Semana 53) y Data Warehouse (Semana 66) se dan por conocidos.

---

## Sección teórica

1. ¿Qué ventaja da eliminar una partición frente a un `DELETE` masivo?

2. ¿Qué es la poda y qué necesita la consulta?

3. ¿Cuándo eliges rango, lista o hash?

4. ¿Por qué en PostgreSQL la clave primaria debe incluir la clave de partición?

5. ¿Qué diferencia hay entre un índice local y uno global en Oracle?

6. ¿Qué automatiza el particionado por intervalo de Oracle?

7. ¿Qué riesgo tiene una partición por defecto con datos?

8. ¿Por qué demasiadas particiones empeoran PostgreSQL?

9. ¿Por qué `hash mod N` es malo si se añaden nodos?

---

## Sección práctica

**Ejercicio 1. Elegir clave y método.** Justifica:

a) Registros de 90 días; casi siempre se busca por fecha
b) Pedidos por país, con cinco países y mantenimiento separado
c) Tabla con muchas inserciones simultáneas y búsqueda por `cliente_id`
d) Usuarios: 200.000 filas, búsqueda por clave primaria
e) Eventos por fecha y cliente, con gran volumen

**Ejercicio 2. Construir en PostgreSQL.** La tabla `eventos` se particiona por `momento`.

a) Escribe la tabla con clave primaria válida.
b) Escribe la partición de diciembre de 2026.
c) ¿Qué ocurre al insertar un evento de enero de 2027 si no hay más particiones?
d) Escribe un índice que ayude a buscar por cliente y fecha. ¿Dónde se crea realmente?
e) ¿Cómo garantizas que siempre existan particiones futuras?

**Ejercicio 3. Corregir la poda.** Indica si poda y reescribe si hace falta:

a) `WHERE momento >= '2026-12-14' AND momento < '2026-12-15'`
b) `WHERE date_trunc('day', momento) = '2026-12-14'`
c) `WHERE cliente_id = 42`
d) `WHERE momento >= now() - interval '1 day'`
e) ¿Dónde lo compruebas en PostgreSQL y en Oracle?

**Ejercicio 4. Calcular.**

a) Tres años de datos: ¿cuántas particiones hay por mes? ¿Y por día, con 365 días por año?
b) Cada mes se divide en 4 por hash y cada partición final tiene 3 índices. ¿Cuántas tablas finales e índices hay en 36 meses?
c) Una consulta sin fecha se ejecuta sobre esa tabla. ¿Qué coste añadido tiene?
d) Se reparte con `clave mod 4` y se pasa a 5 nodos. ¿Qué parte de las claves cambia de nodo, aproximadamente?
e) ¿Qué alternativa mueve menos datos?

**Ejercicio 5. Mantener y diagnosticar.**

a) Diseña el ciclo de vida de los eventos: caliente, antiguo y fuera de plazo.
b) Al crear la partición de enero, PostgreSQL indica que la partición por defecto contiene filas de ese mes. Escribe los pasos para resolverlo.
c) En Oracle, tras eliminar una partición, un índice global queda inutilizable. ¿Qué faltó y qué haces?
d) Todas las inserciones distribuidas van al último nodo. Explica y corrige.
e) Un cliente concentra el 60 % de los datos de una partición hash. ¿Qué haces?
f) Se quiere actualizar con frecuencia la columna de partición `estado`. ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Rápido, con poco WAL o redo y sin filas muertas. |
| T2 | Leer solo lo necesario; filtrar directamente por la clave. |
| T3 | Fechas o intervalos; valores concretos; reparto uniforme. |
| T4 | Cada índice único solo controla su partición. |
| T5 | Uno por partición; uno sobre toda la tabla. |
| T6 | Crea particiones al llegar datos nuevos. |
| T7 | Impide crear una que cubra esos datos. |
| T8 | Más planificación, memoria, bloqueos y archivos. |
| T9 | Casi todas las claves cambian de lugar. |
| P1 | a) Rango diario. b) Lista. c) Hash por cliente. d) No particionar. e) Rango y hash. |
| P2 | a) Clave con `id` y `momento`. b) Desde el 1 de diciembre hasta el 1 de enero, excluido. c) Error por falta de partición. d) Cliente y momento; en cada partición. e) `pg_partman` o tarea, más alerta. |
| P3 | a) Sí. b) No: rango del día. c) No por fecha: recorre todas las particiones. d) Sí, durante la ejecución. e) `EXPLAIN`; `PSTART` y `PSTOP`. |
| P4 | a) 36; 1.095. b) 144 tablas y 432 índices. c) Revisa y bloquea todas. d) Cerca del 80 %. e) Muchas particiones lógicas o hash consistente. |
| P5 | a) Rápido e indexado; comprimido o barato; exportar y eliminar. b) Apartar esas filas, crear la partición e insertarlas, en transacción y con bloqueo previsto. c) `UPDATE INDEXES`; reconstruir. d) Clave creciente por rango: hash o clave combinada. e) Aislarlo o dividir con otra columna. f) Mueve filas: elegir una clave estable. |
