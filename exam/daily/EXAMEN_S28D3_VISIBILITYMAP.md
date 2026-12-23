# Examen diario — Semana 28, Día 3: Visibility map

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 28, Día 3: *Visibility map*), `FUNDAMENTALS/S28D3_VISIBILITY_MAP.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Formato, tamaño y semántica de los bits *all-visible* y *all-frozen*; bandera de la página.
  - Operaciones que ponen y borran los bits.
  - Recorridos solo de índice y `Heap Fetches`.
  - Uso del mapa en `VACUUM` normal y agresivo, y en el planificador.
  - Inspección y comprobación con `pg_visibility`.
  - Comparación con el mapa de espacio libre; cómo mantener el mapa al día.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - XID y aritmética circular → Semana 28, Día 4; reinicio circular → Día 5.
  - *Vacuum* interno y estrategias de congelamiento → Semana 30.
  - Diseño de índices que cubren consultas → Semana 35; costes del planificador → Semana 36.
  - Conflictos de recuperación en réplicas → Semana 44.
  - Particionamiento → Semana 68 (solo se menciona como medida).

---

## Sección teórica

1. ¿Qué guarda el mapa de visibilidad, dónde reside y por qué ocupa tan poco?

2. ¿Qué garantiza *all-visible* y qué añade *all-frozen*? ¿Qué operaciones se benefician de cada uno?

3. ¿Por qué existe además una bandera en la propia página?

4. ¿Quién pone los bits y quién los borra? ¿Por qué la poda no los pone?

5. ¿Por qué un recorrido solo de índice en PostgreSQL necesita el mapa y en Oracle no hace falta nada equivalente?

6. ¿Qué diferencia hay en el uso del mapa entre un `VACUUM` normal y uno agresivo?

7. ¿Por qué un `VACUUM` normal puede no avanzar `relfrozenxid`?

8. ¿Cómo afecta un horizonte retenido al mapa y a los recorridos solo de índice?

9. Compara el mapa de visibilidad y el de espacio libre en precisión. ¿Por qué uno puede estar desactualizado sin riesgo y el otro no?

---

## Sección práctica

**Ejercicio 1. Cálculos.** Una tabla ocupa 100 GB, con `relpages = 13.107.200` y `relallvisible = 9.830.400`.

a) ¿Qué porcentaje de páginas es *all-visible*?
b) ¿Qué fracción de visitas al *heap* estimará el planificador en un recorrido solo de índice?
c) Estima el tamaño del mapa (cada página cubre unas 32.000 del *heap*).
d) ¿Por qué estos valores de `pg_class` pueden no coincidir con el estado real?
e) ¿Cómo obtendrías el recuento actual de páginas marcadas?

**Ejercicio 2. Leer un plan.** Una consulta muestra:

```text
Index Only Scan using ix_mov_fecha_importe on movimientos  (actual rows=1000000 loops=1)
  Index Cond: (fecha >= '2026-01-01')
  Heap Fetches: 948211
```

a) ¿Se está cumpliendo el objetivo de este plan?
b) ¿Qué indica el valor de `Heap Fetches`?
c) Da tres causas posibles.
d) Tras un `VACUUM`, `Heap Fetches` baja a 310.000. ¿Qué sospecharías y cómo lo comprobarías?
e) ¿Cómo evitarías que vuelva a ocurrir?

**Ejercicio 3. Seguir los bits.** Una página está *all-visible* y *all-frozen*. Indica su estado después de cada operación, partiendo siempre del estado inicial:

a) `INSERT` de una fila en la página.
b) `SELECT … FOR UPDATE` de una fila.
c) `UPDATE` de una fila cuya nueva versión va a otra página. ¿Qué pasa con la otra página?
d) Inserción de una fila hija que referencia una fila de esta página.
e) Un `SELECT` normal.
f) Un `DELETE` revertido con `ROLLBACK`.

**Ejercicio 4. Tabla de solo inserción.** Una tabla de eventos recibe 50 millones de filas diarias, nunca se actualizan y se consulta con un índice que cubre la consulta.

a) ¿Por qué en la versión 12 los recorridos solo de índice eran lentos en esta tabla?
b) ¿Qué cambió en la 13?
c) Los datos se cargan cada noche con `COPY` en una tabla nueva. ¿Qué opción evitaría el trabajo posterior y qué condición exige?
d) ¿Qué ventaja tiene, además, para el congelamiento futuro?
e) Un proceso ejecuta cada noche `SELECT … FOR SHARE` sobre toda la tabla "para asegurar la lectura". ¿Qué daño causa?

**Ejercicio 5. Comprobar la integridad.** Una consulta por índice y otra por recorrido secuencial devuelven resultados distintos.

a) ¿Cómo podría un bit incorrecto del mapa provocar un resultado erróneo?
b) ¿Qué función detecta tuplas que contradicen el mapa?
c) ¿Cómo reconstruirías un mapa sospechoso?
d) ¿Qué opción de `VACUUM` evita confiar en él?
e) ¿Qué otra causa habitual de esta discrepancia descartarías y qué investigarías además del mapa?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Dos bits por página del *heap*, en el *fork* `vm`: unos 32 MB por TB. |
| T2 | Todas las tuplas visibles para cualquier instantánea; además, congeladas. Recorridos solo de índice y `VACUUM` normal; vacío agresivo. |
| T3 | Los recorridos secuenciales ya tienen la página y evitan consultar el mapa; ambas se mantienen coherentes. |
| T4 | `VACUUM` y `COPY FREEZE`; cualquier modificación de la página (los bloqueos solo borran *all-frozen*). La poda solo limpia: no evalúa ni registra la visibilidad para todos. |
| T5 | El índice no guarda visibilidad y hay que ir al *heap* salvo que la página sea visible para todos; Oracle resuelve la consistencia en el propio bloque del índice con ITL y *undo*. |
| T6 | Omite las *all-visible* (en rangos de al menos 32 páginas) frente a omitir solo las *all-frozen*. |
| T7 | Al saltar páginas *all-visible* no congeladas no puede garantizar que no contengan XID antiguos. |
| T8 | Las tuplas recientes no son visibles para todos: las páginas no pueden marcarse y aumentan las visitas al *heap*. |
| T9 | El de visibilidad debe ser exacto porque de él depende la corrección; el FSM solo orienta dónde insertar y, si se equivoca, se busca otra página. |
| P1 | a) 75 %. b) 25 %. c) ≈ 410 páginas, unos 3,2 MB. d) Son de la última ejecución de `VACUUM`/`ANALYZE`. e) `pg_visibility_map_summary('tabla')`. |
| P2 | a) No: se comporta casi como un `Index Scan`. b) Un 95 % de las filas necesitó visitar el *heap*. c) Autovacuum insuficiente, horizonte retenido, tabla muy modificada. d) Transacción antigua, *slot* o modificaciones continuas: `backend_xmin`, *slots*, `VACUUM VERBOSE`. e) Autovacuum más frecuente (también por inserciones) y tiempos máximos. |
| P3 | a) Ambos borrados. b) Se borra *all-frozen*, se conserva *all-visible*. c) Ambos borrados aquí y también en la página de destino. d) Como b: `FOR KEY SHARE`. e) Sin cambios. f) Ambos borrados: el `ROLLBACK` no los restaura. |
| P4 | a) Sin tuplas muertas, autovacuum no la visitaba y nadie ponía los bits. b) Umbral por inserciones. c) `COPY … FREEZE`, con la tabla creada o vaciada en la misma transacción. d) Páginas ya *all-frozen* que los vacíos agresivos omiten. e) Escribe en todas las tuplas: WAL, páginas sucias, pérdida de *all-frozen* y XID; la lectura ya es consistente sin él. |
| P5 | a) Se devolvería una fila que no es visible, sin comprobar el *heap*. b) `pg_check_visible` (y `pg_check_frozen`). c) `pg_truncate_visibility_map` seguido de `VACUUM`. d) `DISABLE_PAGE_SKIPPING`. e) Índice dañado o cambio de intercalación: `amcheck` y `REINDEX`; investigar además el almacenamiento y los errores conocidos de la versión. |
