# Examen diario — Semana 25, Día 3: Tablespace management

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 25, Día 3: *Tablespace management*), `FUNDAMENTALS/S25D3_TABLESPACE_MANAGEMENT.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de operación y capacidad):**
  - Capas del espacio (segmentos, archivos, almacenamiento) y su vigilancia.
  - Previsión de capacidad (fuentes, cálculo de días hasta el llenado, estacionalidad).
  - Procedimiento para añadir espacio; reducción de tablespaces y `ORA-03297`.
  - Movimiento de objetos en línea entre tablespaces.
  - Gestión de `SYSAUX`, `TEMP` y *undo*.
  - Ciclo de vida de los datos históricos; eliminación de tablespaces.
  - Espacio en ASM (`USABLE_FILE_MB`); buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estadísticas → Semana 25, Día 4; ventanas y tareas automáticas → Día 5.
  - Segmentos, extensiones y ASM en profundidad → Semana 34.
  - *Capacity planning* completo → Semana 39.
  - Data Guard → Semana 47; Data Pump y transporte en práctica → Semana 64; particionamiento → Semana 68.
  - Fundamentos de tablespaces, *undo* y archivos (ya evaluados en la Semana 20) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué no basta con vigilar la ocupación del tablespace respecto a su máximo autoextensible? ¿Qué tres capas deben comprobarse?

2. ¿Cómo se calculan los días hasta el llenado? ¿Qué puede hacer engañosa una regresión sobre un periodo corto?

3. ¿Qué opciones hay para obtener historial de ocupación con y sin Diagnostics Pack?

4. ¿Por qué reducir un tablespace es más difícil que ampliarlo? Explica `ORA-03297`.

5. ¿Por qué debe investigarse la causa del crecimiento antes de añadir espacio?

6. ¿Qué ocupa habitualmente `SYSAUX` y con qué mecanismo se controla cada ocupante?

7. ¿Qué diferencia hay entre `FREE_MB` y `USABLE_FILE_MB` en ASM? ¿Qué significa un valor negativo?

8. ¿Qué ventajas aporta pasar los datos históricos a un tablespace `READ ONLY`?

9. ¿Qué comprobarías antes de ejecutar `DROP TABLESPACE … INCLUDING CONTENTS AND DATAFILES CASCADE CONSTRAINTS`?

---

## Sección práctica

**Ejercicio 1. Previsión.** Un tablespace tiene un máximo de 2.000 GB y 1.460 GB usados. En los últimos 90 días creció 270 GB.

a) Calcula el crecimiento diario y los días hasta el llenado.
b) Con un margen de seguridad de 90 días, ¿cuánto tiempo tienes para pedir almacenamiento?
c) 120 de esos 270 GB corresponden a una carga única de hace dos meses. ¿Cómo cambia la previsión?
d) ¿Qué otra comprobación invalidaría el cálculo aunque el máximo sea correcto?
e) ¿Cómo guardarías el historial sin licencia adicional?

**Ejercicio 2. Alerta de espacio.** A las 02:30 llega una alerta: `APP_DATA` al 96 %, cuando a las 22:00 estaba al 71 %.

a) ¿Qué investigarías antes de ampliar y con qué vistas?
b) Resulta ser un proceso descontrolado. ¿Qué haces?
c) Si fuera crecimiento legítimo, describe el procedimiento de ampliación completo.
d) La base tiene una *standby*. ¿Qué parámetro y qué comprobación importan?
e) ¿Por qué un mismo umbral del 85 % no es adecuado para todos los tablespaces?

**Ejercicio 3. Reducir.** Un archivo de 30 GB contiene 4 GB de datos, pero `RESIZE 6G` falla.

a) Explica por qué y cómo localizarías el segmento causante.
b) Describe dos formas de resolverlo en línea.
c) ¿Cuándo preferirías vaciar y recrear el tablespace?
d) ¿Qué coste tienen los movimientos en *redo* y en espacio?
e) ¿Qué pregunta debes responder antes de reducir?

**Ejercicio 4. Tablespaces especiales.** Indica la causa probable y la acción:

a) `ORA-01652` en `TEMP` cada lunes a las 09:00.
b) `TEMP` ocupa 700 GB tras un pico puntual del trimestre pasado.
c) `SYSAUX` crece 6 GB al día y el principal ocupante es `AUDSYS`.
d) `SYSAUX` está dominado por `SM/OPTSTAT` en una base con 40.000 particiones.
e) El *undo* ocupa 500 GB tras un borrado masivo excepcional.
f) `USABLE_FILE_MB` de `+DATA` es −120.000 mientras `FREE_MB` es 900.000.

**Ejercicio 5. Ciclo de vida.** Una tabla de ventas particionada por mes guarda 7 años; solo se modifican los tres últimos meses.

a) Diseña las etapas del ciclo de vida y sus tablespaces.
b) ¿Cómo moverías una partición sin interrupción y con sus índices?
c) ¿Qué efecto tendría en las copias de seguridad?
d) ¿Cómo eliminarías los datos de más de 7 años?
e) Compara la gestión del espacio de Oracle y PostgreSQL en unidad de vigilancia, ampliación, reducción y datos históricos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La suma de los `MAXSIZE` suele superar el espacio real. Tablespace, capacidad de crecer de los archivos y espacio libre del almacenamiento. |
| T2 | (máximo − usado) / crecimiento diario. Estacionalidad (cierres, campañas) y cargas puntuales. |
| T3 | `DBA_HIST_TBSPC_SPACE_USAGE` y `OBJECT_GROWTH_TREND` con licencia; sin ella, trabajo propio que guarda la ocupación. |
| T4 | Un archivo solo se reduce hasta su última extensión ocupada: un segmento pequeño al final lo impide. |
| T5 | Ampliar puede alimentar un proceso descontrolado y ocultar el problema (papelera, carga anómala). |
| T6 | AWR (retención e intervalo), auditoría (`DBMS_AUDIT_MGMT` y tablespace propio), historial de estadísticas (retención, `PURGE_STATS`), asesores, Scheduler (`LOG_HISTORY`). `V$SYSAUX_OCCUPANTS`. |
| T7 | Bruto frente a realmente utilizable respetando la redundancia. Negativo: el grupo no podría restaurar la redundancia tras un fallo. |
| T8 | Se copia una vez, sus archivos no cambian y puede residir en almacenamiento más barato. |
| T9 | Segmentos que contiene, usuarios que lo tienen por defecto, dependencias y restricciones, y que existe una copia. |
| P1 | a) 3 GB/día; 540/3 = 180 días. b) ~90 días. c) 150/90 ≈ 1,67 GB/día: ~324 días. d) Que el almacenamiento no tenga espacio para alcanzar el máximo (o una estacionalidad no recogida). e) Trabajo diario del Scheduler que inserta la ocupación en una tabla propia. |
| P2 | a) Segmentos que han crecido (`DBA_SEGMENTS`), sesiones y transacciones activas, papelera. b) Detenerlo con su responsable, valorar la reversión y limpiar; no ampliar sin límite. c) Causa → espacio en ASM/SO → `RESIZE`, `MAXSIZE` o archivo nuevo → *standby* → verificar y registrar. d) `STANDBY_FILE_MANAGEMENT = AUTO` y espacio en la *standby*. e) El 15 % de 10 TB y el de 10 GB dan márgenes muy distintos. |
| P3 | a) Hay una extensión ocupada más allá de 6 GB: `DBA_EXTENTS` ordenado por posición. b) `MOVE ONLINE`/`REBUILD ONLINE` del segmento dentro del tablespace o a otro, y reducir. c) Con muchos segmentos repartidos o grandes recuperaciones. d) *Redo* del tamaño del objeto y espacio libre en el destino. e) Si el espacio se necesitará pronto. |
| P4 | a) Consulta o informe recurrente: identificar con `V$TEMPSEG_USAGE` y corregir antes de ampliar. b) `SHRINK SPACE KEEP n`. c) Auditoría sin purgar: archivar, purgar y mover a un tablespace propio. d) Reducir la retención y purgar. e) Crear uno menor, conmutar y eliminar el antiguo. f) Sin margen de redundancia: añadir discos o liberar; vigilar `USABLE_FILE_MB`. |
| P5 | a) Activo en almacenamiento rápido → partición movida y comprimida → `READ ONLY` → eliminación. b) `MOVE PARTITION … ONLINE … UPDATE INDEXES`. c) Los de solo lectura se copian una vez: copias menores. d) `DROP PARTITION` (o el tablespace). e) Tablespace frente a sistema de archivos; archivos frente a volumen; mover y reducir frente a reescribir; `READ ONLY`/transporte frente a particiones en otro tablespace. |
