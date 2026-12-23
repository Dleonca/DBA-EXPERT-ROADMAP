# Examen diario — Semana 25, Día 2: Segmentos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 25, Día 2: *Segmentos*), `FUNDAMENTALS/S25D2_SEGMENTOS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de medición, decisión y mantenimiento):**
  - Tipos de segmento; estructura de espacio con ASSM (HWM alta y baja).
  - `PCTFREE`, filas migradas y encadenadas.
  - Medición (`DBA_SEGMENTS`, `DBMS_SPACE`); asesor de segmentos.
  - Recuperación de espacio (`SHRINK SPACE`, `MOVE`, `MOVE ONLINE`, `DBMS_REDEFINITION`, particiones).
  - Mantenimiento de índices (`REBUILD`, `COALESCE`, `SHRINK`, `UNUSABLE`, invisibles).
  - Segmentos LOB; compresión y sus licencias; papelera de reciclaje.
  - Fases de `SHRINK SPACE`; por qué un borrado masivo no reduce el segmento.
  - Elección de la técnica; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Gestión de tablespaces → Semana 25, Día 3; estadísticas → Día 4; Scheduler → Día 5.
  - Extensiones, bloques y ASM a nivel interno → Semana 34; diseño de índices → Semana 35.
  - Particionamiento → Semana 68; redefinición y operaciones en línea en práctica → Semana 71.

---

## Sección teórica

1. ¿Qué diferencia hay entre la HWM alta y la baja con ASSM? ¿Hasta dónde lee un recorrido completo?

2. Distingue fila migrada y encadenada. ¿Qué coste añade una fila migrada y por qué no cambia su `ROWID`?

3. ¿Qué controla `PCTFREE`? Describe un patrón de uso en el que el valor por defecto sería insuficiente.

4. ¿Por qué un `DELETE` masivo no reduce el segmento? ¿Qué operaciones bajan la HWM?

5. Explica las dos fases de `SHRINK SPACE` y sus requisitos. ¿Por qué exige `ROW MOVEMENT`?

6. Compara `MOVE`, `MOVE ONLINE` y `DBMS_REDEFINITION` en disponibilidad, efecto sobre los índices y tipo de cambio que permiten.

7. Compara `REBUILD ONLINE`, `COALESCE` y `SHRINK SPACE` en índices. ¿Por qué se desaconsejan las reconstrucciones rutinarias?

8. Explica el funcionamiento de la papelera de reciclaje. ¿Cuándo libera espacio Oracle automáticamente?

9. Compara la compresión básica y la avanzada de filas en uso y licencia.

---

## Sección práctica

**Ejercicio 1. Elegir la técnica.** Indica la técnica y justifícala:

a) Tabla de 200 GB en ASSM tras purgar el 60 %, en uso continuo, sin dependencia de `ROWID`.
b) Tabla que debe cambiar de tablespace y comprimirse, con DML concurrente.
c) Tabla con un 30 % de filas migradas.
d) Convertir en línea una tabla en particionada.
e) Índices `UNUSABLE` tras un `MOVE`.
f) Purga mensual de datos por fecha.
g) Tablespace con 80 GB en objetos `BIN$…`.

**Ejercicio 2. Diagnóstico.** Indica la causa y la acción:

a) `SELECT COUNT(*)` tarda minutos en una tabla con 300 filas.
b) `table fetch continued row` crece mucho en consultas por índice.
c) Tras `ALTER TABLE pedidos MOVE`, las consultas hacen recorridos completos y las inserciones fallan por un índice único.
d) `ALTER TABLE … SHRINK SPACE` falla con un error sobre el movimiento de filas.
e) Se eliminaron tablas por 50 GB y el tablespace no muestra más espacio disponible.
f) Una tabla de 2 GB tiene un `LOBSEGMENT` de 600 GB.

**Ejercicio 3. Planificar un `SHRINK`.** Tabla de 500 GB con 280 GB recuperables según el asesor.

a) ¿Cómo confirmarías la estimación del asesor?
b) ¿Cómo repartirías las dos fases entre el horario normal y la ventana?
c) ¿Qué efecto esperas en *redo*, *undo* y Data Guard?
d) ¿Qué debes comprobar sobre las aplicaciones?
e) ¿Qué hace `CASCADE`?
f) ¿En qué caso no merecería la pena hacerlo?

**Ejercicio 4. Índices.** Analiza:

a) Un proveedor recomienda reconstruir todos los índices cada domingo. ¿Qué respondes?
b) ¿Cómo comprobarías, sin eliminarlo, que un índice no se necesita?
c) Un índice de una tabla de colas tiene muchos bloques hoja casi vacíos y las búsquedas por rango son lentas. ¿Qué opciones evaluarías?
d) ¿Qué efecto tiene `SKIP_UNUSABLE_INDEXES = TRUE` y qué límite tiene?

**Ejercicio 5. Medición y comparación.** Analiza:

a) ¿Qué aporta `DBMS_SPACE.SPACE_USAGE` frente a `DBA_SEGMENTS`?
b) ¿Cómo estimarías el tamaño de una tabla antes de crearla?
c) ¿Cómo estimarías la ganancia de comprimir una tabla?
d) Compara Oracle y PostgreSQL en origen del espacio no usado, compactación en línea, reserva para crecimiento, filas que no caben y papelera.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Por encima de la alta, bloques nunca formateados; por debajo de la baja, todos formateados; entre ambas, mezcla. Lee hasta la HWM, con bloques llenos o vacíos. |
| T2 | Migrada: creció y no cabe en su bloque, queda un puntero (una E/S adicional por índice); encadenada: no cabe en ningún bloque. El `ROWID` original se conserva mediante el puntero. |
| T3 | Espacio reservado por bloque para el crecimiento de las filas. Filas insertadas casi vacías y completadas después. |
| T4 | Libera espacio dentro de los bloques sin bajar la HWM. `SHRINK`, `MOVE`, redefinición y `TRUNCATE`. |
| T5 | Compactar moviendo filas hacia el inicio (en línea) y bajar la HWM (bloqueo breve). ASSM y `ROW MOVEMENT`, porque los `ROWID` cambian. |
| T6 | `MOVE` bloquea y deja índices `UNUSABLE` (salvo `UPDATE INDEXES`); `ONLINE` (12.2+) permite DML y mantiene índices; redefinición: en línea, con cambios de estructura y más pasos. |
| T7 | Reconstruye; fusiona hojas adyacentes sin liberar espacio; compacta y libera. Los B-tree de Oracle reutilizan bien el espacio: coste sin beneficio. |
| T8 | `DROP` renombra a `BIN$…` y sigue ocupando; se recupera con `FLASHBACK … TO BEFORE DROP`. Se libera cuando el tablespace necesita espacio, antes de ampliar archivos. |
| T9 | Solo cargas directas, incluida en EE; también DML convencional, opción Advanced Compression. |
| P1 | a) `SHRINK SPACE COMPACT` y `SHRINK SPACE CASCADE`. b) `MOVE ONLINE` (con compresión y licencia si es avanzada). c) `MOVE [ONLINE]` y ajustar `PCTFREE`. d) `DBMS_REDEFINITION`. e) `REBUILD [ONLINE]`. f) Particionado y `DROP`/`TRUNCATE PARTITION`. g) `PURGE TABLESPACE` o `PURGE DBA_RECYCLEBIN`. |
| P2 | a) HWM alta tras un borrado: `SHRINK`/`MOVE`. b) Filas migradas (o encadenadas): `LIST CHAINED ROWS`, `MOVE` y `PCTFREE`. c) Índices `UNUSABLE`: reconstruir; usar `UPDATE INDEXES` u `ONLINE`. d) Falta `ENABLE ROW MOVEMENT`. e) Papelera: purgar. f) Datos LOB fuera de la fila: medir con `SPACE_USAGE` y reorganizar o purgar LOB. |
| P3 | a) `DBMS_SPACE.SPACE_USAGE`. b) `COMPACT` en horario normal; `SHRINK SPACE` en momento tranquilo. c) Considerables: mueve filas (`DELETE`/`INSERT` internos); archivado y transporte. d) Que no guarden `ROWID`. e) Extiende la operación a los segmentos dependientes (índices). f) Si el espacio se reutilizará pronto. |
| P4 | a) No sin medir: solo por motivos concretos. b) Hacerlo invisible y vigilar el rendimiento. c) `COALESCE` o `SHRINK`; `REBUILD ONLINE` si se mide beneficio; rediseñar la cola. d) Permite DML ignorando índices no utilizables, salvo los únicos. |
| P5 | a) Ocupación real de los bloques frente a espacio asignado. b) `DBMS_SPACE.CREATE_TABLE_COST`. c) `DBMS_COMPRESSION.GET_COMPRESSION_RATIO`. d) HWM y migradas frente a tuplas muertas; nativa frente a extensiones; `PCTFREE` frente a `fillfactor`; encadenamiento frente a TOAST; sí frente a no. |
