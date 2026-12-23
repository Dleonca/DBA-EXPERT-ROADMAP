# Examen diario — Semana 28, Día 1: MVCC profundo

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 28, Día 1: *MVCC profundo*), `FUNDAMENTALS/S28D1_MVCC_PROFUNDO.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Construcción de una instantánea (`xmin`, `xmax`, `xip`, `subxip`) y mejoras de la versión 14.
  - Tipos de instantánea internos.
  - Reglas completas de visibilidad; bits de pista; identificadores de comando combinados.
  - Subtransacciones y su desbordamiento.
  - Horizontes de limpieza por tipo de relación; instantáneas exportadas.
  - Conflictos de escritura por nivel de aislamiento (`EvalPlanQual`, error `40001`).
  - MVCC en las réplicas (visión general).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Formato y operaciones de tuplas, HOT y MultiXact → Semana 28, Día 2; mapa de visibilidad → Día 3.
  - XID, `pg_xact` y aritmética circular → Día 4; reinicio circular → Día 5.
  - WAL → Semana 29; *vacuum* interno y congelamiento → Semana 30.
  - *Undo* y consistencia de lectura en Oracle → Semana 33.
  - Replicación y conflictos en réplicas en detalle → Semana 44.

---

## Sección teórica

1. ¿Qué contiene una instantánea y qué significa cada uno de sus componentes?

2. ¿Por qué tomar una instantánea hace que la sesión retenga el horizonte de limpieza?

3. ¿Qué problema tenían las versiones anteriores a la 14 con miles de conexiones inactivas y qué cambió?

4. ¿Por qué la comprobación de visibilidad consulta primero la instantánea y después el estado de la transacción?

5. ¿Para qué sirve una instantánea *dirty*? Explica su papel en la comprobación de unicidad.

6. ¿Qué es el desbordamiento de subtransacciones y por qué perjudica a sesiones que no usan subtransacciones?

7. ¿Qué diferencia hay entre los horizontes de datos, de catálogos de una base y de catálogos compartidos? ¿Qué retiene especialmente un *slot* lógico?

8. Explica `EvalPlanQual`. ¿Por qué una misma sentencia puede trabajar con dos momentos distintos?

9. ¿Para qué se exporta una instantánea y qué coste tiene mantenerla?

---

## Sección práctica

**Ejercicio 1. Decidir la visibilidad.** Una instantánea tiene `xmin = 1000`, `xmax = 1010`, `xip = {1000, 1004, 1007}`. Indica si cada tupla es visible y justifícalo. El estado indicado es el **actual**:

| Tupla | `xmin` | `xmax` |
| --- | --- | --- |
| A | 990 (confirmada) | 0 |
| B | 1004 (confirmada) | 0 |
| C | 995 (confirmada) | 1007 (confirmada) |
| D | 995 (confirmada) | 1002 (confirmada) |
| E | 1012 (confirmada) | 0 |
| F | 1003 (abortada) | 0 |
| G | 990 (confirmada) | 1001 (abortada) |

a) Resuelve las siete tuplas.
b) ¿Qué bits de pista podrían ponerse durante esta lectura y qué consecuencia tienen?
c) ¿Cómo cambiaría el resultado de B y C con una instantánea nueva?
d) ¿Cambiaría D si su `xmax` fuese solo un bloqueo de fila?

**Ejercicio 2. Actualización concurrente.** `cuentas` tiene la fila 7 con saldo 120. T1 ejecuta `UPDATE … SET saldo = saldo - 100 WHERE id = 7`. Antes de que confirme, T2 ejecuta `UPDATE … SET saldo = saldo - 50 WHERE id = 7 AND saldo >= 50`.

a) ¿Qué hace T2 al encontrar la fila y qué evento de espera muestra?
b) T1 confirma. ¿Cuántas filas actualiza T2 en lectura confirmada y por qué?
c) ¿Y si T1 revierte? Indica el saldo final.
d) ¿Y si T1 confirma y T2 está en lectura repetible?
e) ¿Qué debe hacer la aplicación en el caso d?
f) Con un saldo inicial de 200 y lectura confirmada, ¿cuál es el saldo final?

**Ejercicio 3. Subtransacciones.** Un proceso PL/pgSQL inserta 100.000 filas en una sola transacción, con un bloque `EXCEPTION` por fila. Durante su ejecución, todo el servidor se degrada con esperas `LWLock:SubtransSLRU`.

a) Explica la cadena causal.
b) ¿A partir de cuántas subtransacciones con XID aparece el problema?
c) ¿Por qué empeora si además hay un informe abierto desde hace dos horas?
d) ¿Cómo confirmarías qué sesión lo provoca?
e) Propón dos rediseños del proceso.
f) ¿Qué mitigación de configuración ofrece la versión 17 y por qué no es la solución de fondo?

**Ejercicio 4. Horizontes.** Un clúster tiene las bases `erp` e `informes`. Para cada situación indica qué no se puede limpiar:

a) Una transacción de lectura repetible abierta desde ayer en `informes`.
b) Un *slot* lógico abandonado en `erp`.
c) Una consulta de seis horas en una réplica con `hot_standby_feedback = on`.
d) Una sesión `idle` (sin transacción) desde hace una semana.
e) Una copia lógica en paralelo de `erp` que dura cinco horas.

**Ejercicio 5. Diagnóstico por síntomas.** Indica el origen interno probable y la actuación:

a) `Lock:transactionid` en muchas sesiones.
b) Errores `could not serialize access due to concurrent update`.
c) `pg_class` y `pg_attribute` ocupan 40 GB.
d) `LWLock:ProcArray` en una versión 12 con 3.000 conexiones.
e) La primera consulta tras una carga genera escrituras.
f) Un compañero propone usar `old_snapshot_threshold` en PostgreSQL 17. Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `xmin`: menor XID en curso (lo anterior ha terminado); `xmax`: primer XID aún no asignado al tomarla (desde él, invisible); `xip`/`subxip`: en curso entre ambos. |
| T2 | Publica su `xmin` en ProcArray: no puede eliminarse ninguna versión que esa instantánea pueda necesitar. |
| T3 | Cada instantánea recorría todas las entradas de proceso. La 14 usa un array denso de XID en curso, reutiliza instantáneas y calcula el horizonte solo cuando hace falta. |
| T4 | Una transacción pudo confirmar después de tomar la instantánea: para ella sigue en curso, aunque su estado ya sea confirmado. |
| T5 | Ve lo no confirmado e identifica a su autor: al encontrar un posible duplicado, espera a que esa transacción termine. |
| T6 | Más de 64 subtransacciones con XID: las instantáneas de cualquier sesión quedan marcadas y deben consultar `pg_subtrans` para resolver los padres. |
| T7 | Los datos dependen de transacciones de esa base; los compartidos, de todas. Un *slot* lógico retiene los catálogos (`catalog_xmin`). |
| T8 | Tras esperar a otra transacción que confirma, reevalúa la condición sobre la versión más reciente: filas no tocadas según la instantánea y filas modificadas según su última versión. |
| T9 | Que varias sesiones vean los mismos datos (copia lógica paralela). La transacción exportadora retiene el horizonte. |
| P1 | a) A visible; B no (en curso para la instantánea); C sí (el borrado aún no cuenta); D no (1002 no está en `xip` y confirmó); E no (≥ `xmax`); F no (abortada); G sí (borrado abortado). b) `XMIN/XMAX_COMMITTED` o `INVALID` donde se consulte el estado: ensucian la página. c) B visible; C invisible. d) Sí: sería visible. |
| P2 | a) Espera: `Lock:transactionid`. b) Cero: sobre la versión nueva el saldo es 20 y no cumple. c) Actualiza una; 70. d) Error `40001`. e) Reintentar la transacción completa. f) 50. |
| P3 | a) Cada bloque crea una subtransacción con XID; se supera la caché y todos consultan `pg_subtrans`. b) 64. c) Mantiene un `xmin` bajo y amplía el rango que hay que consultar. d) `pg_stat_get_backend_subxact()` (16+), `pg_stat_slru`, actividad. e) `ON CONFLICT`, validación previa por conjuntos, lotes con confirmación intermedia. f) `subtransaction_buffers`: agranda la caché, pero persisten el consumo y el desbordamiento. |
| P4 | a) Tablas y catálogos de `informes`, y catálogos compartidos; no las tablas de `erp`. b) Sobre todo los catálogos (de `erp` y compartidos), además del WAL. c) Datos en el primario, según la base de la réplica o el *slot*. d) Nada: sin instantánea. e) Versiones muertas de `erp` posteriores a su instantánea. |
| P5 | a) Transacciones que retienen filas: identificar la cabeza y acortarlas. b) Conflicto en lectura repetible o serializable: reintentos. c) Horizonte de catálogos (*slot* lógico) o mucho DDL y tablas temporales. d) Coste de instantáneas: *pool* y actualizar. e) Bits de pista: `VACUUM` tras la carga. f) Se eliminó en la 17: usar tiempos máximos. |
