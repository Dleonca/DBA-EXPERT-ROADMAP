# Examen diario — Semana 28, Día 5: Wraparound

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 28, Día 5: *Wraparound*), `FUNDAMENTALS/S28D5_WRAPAROUND.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de diagnóstico, prevención y respuesta):**
  - Mecanismo del fallo y función del congelamiento.
  - `relfrozenxid`, `datfrozenxid` y mínimo del clúster.
  - Límites calculados: vacío anti-reinicio, advertencia, detención y modo de emergencia de `VACUUM`.
  - MultiXact: contador y espacio de miembros.
  - Causas reales por las que el congelamiento no avanza.
  - Vigilancia, procedimiento de emergencia y cálculo del tiempo de recuperación.
  - Prevención y cambios por versión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Algoritmo interno de `VACUUM` y del congelamiento, y su ajuste fino → Semana 30.
  - SCN en Oracle → Semana 33.
  - *Slots* y `hot_standby_feedback` en detalle → Semanas 44 y 45.
  - Automatización de la vigilancia → Semanas 53, 54 y 60.
  - Particionamiento → Semana 68 (solo se menciona como medida).

---

## Sección teórica

1. Explica con precisión qué ocurriría a una fila no congelada si el contador avanzase más de 2³¹ transacciones. ¿Se borraría?

2. ¿Qué representa `relfrozenxid` y qué condición debe cumplir un `VACUUM` para avanzarlo?

3. ¿Cómo puede una sola tabla poner en riesgo todo el clúster?

4. Ordena los límites por los que pasa un clúster cuyo congelamiento no avanza y describe el efecto de cada uno.

5. ¿Qué operaciones siguen funcionando cuando el servidor rechaza asignar XID?

6. ¿Qué hace `VACUUM` en modo de emergencia (`vacuum_failsafe_age`) y qué deja sin hacer?

7. ¿Por qué los MultiXact tienen dos formas de agotarse?

8. ¿Por qué autovacuum no puede resolver el caso de una tabla temporal antigua?

9. ¿Por qué se desaconsejan `VACUUM FULL` y el modo de usuario único en la emergencia?

---

## Sección práctica

**Ejercicio 1. Valorar el riesgo.** Un clúster con `autovacuum_freeze_max_age = 200.000.000` consume 3.000 XID por segundo y muestra:

| Base | `age(datfrozenxid)` |
| --- | --- |
| `erp` | 1.650.000.000 |
| `informes` | 212.000.000 |
| `template0` | 198.000.000 |

a) ¿Qué base preocupa y por qué 212 millones es normal?
b) Calcula el porcentaje de `erp` respecto a los 2.000 millones.
c) ¿Cuántas horas quedan hasta ese valor de referencia?
d) ¿Qué comportamiento especial debería mostrar ya `VACUUM` en las tablas más antiguas (14+)?
e) Escribe la consulta que localice las diez relaciones responsables, incluidas TOAST y temporales.

**Ejercicio 2. Encontrar la causa.** Asocia cada indicio con su causa y su solución:

a) El registro repite cada pocas horas `ERROR` en `automatic vacuum of table "erp.app.facturas"`.
b) La tabla más antigua es `pg_temp_14.tmp_calculo`.
c) Un *slot* con `active = false` y `xmin` muy antiguo.
d) `VACUUM VERBOSE` indica muchas tuplas muertas que aún no pueden eliminarse.
e) Todos los trabajadores llevan 20 horas en tablas de varios TB.
f) `pg_prepared_xacts` devuelve una fila del mes pasado.

**Ejercicio 3. Emergencia.** Las aplicaciones reciben `database is not accepting commands that assign new transaction IDs…`.

a) ¿Qué comunicas y qué severidad asignas?
b) Ordena: verificar la edad, localizar tablas, eliminar retenciones, `VACUUM`, confirmar el mensaje, análisis posterior.
c) ¿Por qué hay que eliminar las retenciones antes de lanzar `VACUUM`?
d) Escribe la orden para vaciar en paralelo las tablas más antiguas y la opción que acelera cada una.
e) Un compañero propone reiniciar y otro `VACUUM FULL`. Responde a ambos.
f) ¿Qué factores determinan cuántas horas durará?

**Ejercicio 4. Diseñar la vigilancia.** Define un cuadro de control.

a) Indica cinco métricas con umbral de aviso y crítico.
b) ¿Por qué la proyección en días es más útil que la edad absoluta?
c) ¿Por qué vigilar los errores de `VACUUM` además de las edades?
d) ¿Cómo vigilarías MultiXact?
e) ¿Qué acción debe tener asociada cada alerta?

**Ejercicio 5. Prevención.** Valora cada propuesta y argumenta:

a) "Subamos `autovacuum_freeze_max_age` a 1.800 millones para que no moleste."
b) "Desactivemos autovacuum: así no habrá vacíos anti-reinicio."
c) "Congelaremos las tablas mayores por la noche, de forma escalonada, antes de llegar al umbral."
d) "Con PostgreSQL 18 el problema ha desaparecido."
e) "Las particiones cerradas se congelan una vez y no vuelven a costar."
f) Una carga nocturna mediante bloques `EXCEPTION` consume 80 millones de XID. ¿Qué propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Su `xmin` parecería futuro y sería invisible: sigue físicamente en la página, pero no se ve (pérdida aparente). |
| T2 | Cota por debajo de la cual todo está congelado. Haber recorrido todas las páginas no *all-frozen*. |
| T3 | Fija el `datfrozenxid` de su base y este, el límite de todo el clúster, porque el contador es común. |
| T4 | Vacío anti-reinicio (200 M por defecto) → modo de emergencia (1.600 M, por tabla) → advertencias (~40 M antes del límite) → rechazo de XID (~3 M antes). El límite real de 2³¹ no llega a alcanzarse. |
| T5 | Las lecturas y `VACUUM`. |
| T6 | Suprime el control de coste y la limpieza de índices para congelar cuanto antes; deja las entradas de índice muertas para después. |
| T7 | Contador de 32 bits y espacio de miembros de 2³² entradas; muchos bloqueadores por fila agotan antes el segundo. |
| T8 | Sus páginas están en la memoria privada de la sesión propietaria: solo ella puede vaciarla; hay que terminarla. |
| T9 | `VACUUM FULL` necesita asignar un XID y reescribe todo; el modo único pierde paralelismo, autovacuum y visibilidad de los mensajes. |
| P1 | a) `erp`; superar ligeramente 200 M es el ciclo normal del vacío anti-reinicio. b) 82,5 %. c) 350 M / 3.000 ≈ 116.667 s ≈ 32,4 h. d) Modo de emergencia: supera 1.600 M (si es la edad de la tabla). e) `pg_class` con `relkind IN ('r','t','m')`, `age(relfrozenxid)`, tamaño y `relpersistence`, ordenada `DESC LIMIT 10`, conectado a `erp`. |
| P2 | a) Corrupción o índice dañado: leer el error y repararlo. b) Tabla temporal de una sesión larga: terminarla. c) *Slot* abandonado: confirmar y eliminarlo. d) Horizonte retenido: localizar quién. e) Capacidad insuficiente: coste, trabajadores, memoria, vacíos manuales. f) Transacción preparada olvidada: resolverla. |
| P3 | a) Máxima: la base está de hecho en solo lectura. b) Confirmar → retenciones → localizar → `VACUUM` → verificar → análisis. c) Lo posterior al horizonte retenido no se puede congelar: el vacío sería inútil. d) `vacuumdb --min-xid-age=… --jobs=N -d erp` con `--no-index-cleanup` (`INDEX_CLEANUP OFF`). e) Reiniciar no congela nada (aunque libera sesiones, no *slots* ni preparadas); `VACUUM FULL` exige XID y tarda más. f) Páginas no congeladas, almacenamiento, índices, paralelismo. |
| P4 | a) P. ej.: edad de XID (500 M / 1.000 M), de MultiXact (800 M / 1.200 M), transacción más antigua, *slots* y preparadas, errores de vacío. b) Relaciona el margen con el ritmo real y dice cuándo actuar. c) Una tabla que siempre falla no avanza aunque lo demás funcione. d) `mxid_age(datminmxid)` y tamaño de `pg_multixact/members`. e) Un procedimiento concreto y un responsable. |
| P5 | a) Peligrosa: elimina el margen; valores moderados solo con vigilancia. b) Incorrecta: se lanzan igualmente y llegan todos juntos, además de la hinchazón. c) Correcta. d) Incorrecta: mejora el congelamiento, pero los XID siguen siendo de 32 bits. e) Correcta mientras no se modifiquen. f) Carga por conjuntos con `ON CONFLICT` o tabla intermedia y validación previa. |
