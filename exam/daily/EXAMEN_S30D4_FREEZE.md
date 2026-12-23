# Examen diario — Semana 30, Día 4: Freeze

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 30, Día 4: *Freeze*), `FUNDAMENTALS/S30D4_FREEZE.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y estrategia):**
  - Límites de congelamiento y su acotación.
  - Decisión tupla a tupla y por página (16+); congelamiento oportunista.
  - Tratamiento de MultiXact al congelar.
  - Cálculo del nuevo `relfrozenxid` (15+).
  - Congelamiento anticipado (18).
  - Coste en E/S y WAL; estrategias según la carga; indicadores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diagnóstico de problemas de `VACUUM` → Semana 30, Día 5.
  - Particionamiento → Semana 68 (solo se menciona como medida).
  - Automatización de vacíos escalonados → Semana 53.
  - Reinicio circular y respuesta de emergencia (Semana 28, Día 5) y mapa de visibilidad (Semana 28, Día 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una tupla que debe congelarse, una que puede y una que no puede?

2. ¿Por qué el horizonte limita el congelamiento aunque la tupla sea muy antigua?

3. ¿Por qué `vacuum_freeze_min_age` no se fija a cero en todas las tablas?

4. Explica la decisión por página de la versión 16 y por qué su coste adicional es bajo.

5. ¿Qué hace `VACUUM` con un `xmax` que es un MultiXact antiguo? ¿Cuál es el caso más costoso?

6. ¿Qué cambió en la versión 15 en el cálculo de `relfrozenxid` y qué efecto práctico tiene?

7. ¿Qué problema resuelve el congelamiento anticipado de la 18 y cómo evita el trabajo inútil?

8. Desglosa el coste de congelar una página. ¿A qué otros componentes afecta?

9. ¿Por qué una tabla de solo inserción y una OLTP muy actualizada requieren estrategias opuestas?

---

## Sección práctica

**Ejercicio 1. Clasificar tuplas.** El XID actual es 1.000 M y el horizonte (`OldestXmin`) es 990 M. `vacuum_freeze_min_age = 50 M`, `vacuum_freeze_table_age = 150 M`, `autovacuum_freeze_max_age = 200 M`. La tabla tiene `relfrozenxid = 830 M`.

a) Calcula el límite de congelamiento.
b) Clasifica las tuplas confirmadas con `xmin` 930 M, 970 M y 995 M.
c) ¿Será agresivo el próximo vacío? ¿Es ya obligatorio para autovacuum por edad?
d) Una transacción olvidada fija el horizonte en 700 M. ¿Qué cambia en las tres tuplas?
e) Una página contiene solo las tuplas de 930 M y 970 M. ¿Qué hará la versión 16 y en qué estado queda?
f) ¿Y una página con las de 970 M y 995 M?

**Ejercicio 2. Interpretar el registro.** Tras un vacío:

```text
automatic aggressive vacuum of table "erp.app.eventos": index scans: 0
pages: 0 removed, 52428800 remain, 51380224 scanned (98.00% of total)
frozen: 50331648 pages from table (96.00% of total) had 3019898880 tuples frozen
new relfrozenxid: 988412331, which is 191000000 XIDs ahead of previous value
```

a) ¿Qué tamaño tiene la tabla?
b) ¿Qué indica que hubiese que congelar el 96 % de las páginas?
c) ¿Qué volumen de WAL podría haber generado en el peor caso, sin compresión?
d) ¿Cómo se habría evitado este vacío masivo?
e) ¿Qué ocurrirá en el próximo vacío agresivo si la tabla no se modifica?

**Ejercicio 3. Elegir la estrategia.** Propón ajustes y justifícalos:

a) Tabla de auditoría: 80 millones de inserciones diarias, sin modificaciones (versión 15).
b) Tabla de pedidos: cada fila cambia cinco veces en su primera hora.
c) Carga mensual de 500 millones de filas en una tabla nueva.
d) Base que consume 6.000 XID por segundo: ¿cada cuánto se alcanzan los 200 millones y qué ajustarías?
e) Histórico de 8 TB en una sola tabla.

**Ejercicio 4. Tabla con MultiXact.** `clientes` recibe miles de pedidos concurrentes por cliente y `mxid_age(relminmxid)` crece deprisa, aunque `age(relfrozenxid)` es baja.

a) ¿De dónde proceden los MultiXact?
b) ¿Qué parámetros controlan su congelamiento?
c) ¿Qué hace `VACUUM` si todos los miembros ya terminaron y ninguno actualizó?
d) ¿Qué ocurre automáticamente si el espacio de miembros está muy ocupado?
e) ¿Qué medida de vigilancia añadirías?

**Ejercicio 5. Valorar afirmaciones.** Argumenta:

a) "Congelar es gratis porque solo cambia unos bits."
b) "Si ejecuto `VACUUM (FREEZE)` a diario en todas las tablas, evito problemas."
c) "Una página congelada ya no puede volver a modificarse."
d) "Desde la 16 ya no hacen falta vacíos agresivos."
e) "`vacuum_max_eager_freeze_failure_rate = 0` acelera el congelamiento anticipado."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Anterior al límite; entre el límite y el horizonte (elegible); posterior al horizonte (no visible para todos). |
| T2 | Congelada significa visible para cualquiera: solo es válido si ya lo es para todas las instantáneas. |
| T3 | En filas que se modifican pronto, el trabajo se desperdicia. |
| T4 | Si algo debe congelarse, o si quedaría *all-frozen* o ya se registra su imagen completa, se congela toda la página: se aprovecha una escritura y un WAL ya pagados. |
| T5 | Lo elimina si nadie es relevante o lo sustituye por el único XID relevante. Lo más costoso es crear otro con los miembros vivos. |
| T6 | Usa el XID más antiguo que realmente queda sin congelar: la edad baja más y los vacíos agresivos se espacian. |
| T7 | Las páginas *all-visible* sin congelar se acumulan hasta el vacío agresivo. Lee una parte cada vez y se detiene si fracasa demasiado. |
| T8 | Lectura, página sucia, registro de WAL y posible imagen completa. Réplicas, archivado y *checkpoints*. |
| T9 | Lo que no cambia se congela una vez y pronto; lo que cambia perdería el trabajo hecho. |
| P1 | a) 940 M con `OldestXmin − min_age` (las versiones recientes parten del XID actual, 950 M; la clasificación no cambia). b) Debe; puede; no puede. c) Sí: edad 170 M > 150 M. No: menos de 200 M. d) Ninguna puede congelarse. e) Congela ambas: *all-visible* y *all-frozen*. f) No quedaría *all-frozen*: normalmente no la congela, salvo que ya vaya a registrarse la imagen completa, en cuyo caso podría congelar la de 970 M. |
| P2 | a) 52.428.800 × 8 KB = 400 GB. b) Que se insertó sin congelarse hasta ahora: trabajo acumulado. c) Hasta unos 384 GB en imágenes completas, menos el hueco libre. d) Vacíos por inserción con `freeze_min_age` bajo, `COPY FREEZE`, versión 16+ o particiones. e) Omitirá casi todas las páginas. |
| P3 | a) `autovacuum_freeze_min_age = 0` por tabla y vacíos por inserción frecuentes. b) Valores por defecto y `fillfactor`. c) `COPY … FREEZE` en la misma transacción que la crea o vacía, o `VACUUM (FREEZE)` posterior. d) ≈ 33.333 s ≈ 9,3 h; `autovacuum_freeze_max_age` de 400–800 M con vigilancia, vacíos escalonados y menor consumo de XID. e) Particionar por tiempo: cada partición cerrada se congela una vez. |
| P4 | a) `FOR KEY SHARE` concurrente de las claves foráneas sobre la misma fila padre. b) `vacuum_multixact_freeze_min_age`, `vacuum_multixact_freeze_table_age`, `autovacuum_multixact_freeze_max_age`. c) Invalida `xmax`. d) Se reduce el límite efectivo y se congela antes. e) Edad por tabla y base, y tamaño de `pg_multixact/members`. |
| P5 | a) Incorrecta: E/S y WAL. b) Incorrecta: desperdicio en tablas OLTP; aplicarlo donde los datos son estables. c) Incorrecta: se modifica y pierde el bit. d) Incorrecta: son menos y más ligeros, no inexistentes. e) Incorrecta: lo desactiva. |
