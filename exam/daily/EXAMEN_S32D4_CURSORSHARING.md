# Examen diario — Semana 32, Día 4: Cursor sharing

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 32, Día 4: *Cursor sharing*), `FUNDAMENTALS/S32D4_CURSOR_SHARING.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Equilibrio entre no compartir y compartir siempre.
  - `CURSOR_SHARING` y sus consideraciones.
  - *Bind peeking* y sus riesgos.
  - Compartición adaptativa: cursores sensibles y conscientes.
  - Motivos de multiplicación de hijos y su límite.
  - Vistas de diagnóstico; relación con los histogramas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Líneas base y lectura de planes complejos → Semana 32, Día 5.
  - *Mutex* y esperas en detalle → Semana 33.
  - Trabajo práctico con el CBO y perfiles SQL → Semana 37.
  - Fases del análisis (Semana 32, Día 2), estimador (Día 3) e histogramas (Semana 13, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema tiene cada extremo: no compartir nunca y compartir siempre un único plan?

2. ¿Qué hace `CURSOR_SHARING = FORCE` y por qué se considera un paliativo?

3. ¿Qué es *bind peeking* y por qué puede producir planes que parecen aleatorios?

4. Distingue un cursor sensible de uno consciente de los enlaces.

5. ¿Cómo decide Oracle qué hijo usar con un cursor consciente?

6. ¿Por qué la compartición adaptativa no evita las primeras ejecuciones lentas? ¿Qué alternativa existe?

7. ¿Qué relación hay entre los histogramas y la estabilidad de las sentencias con enlaces?

8. ¿Por qué las longitudes de las cadenas enlazadas pueden multiplicar los hijos?

9. ¿Qué ocurre cuando un padre acumula demasiados hijos y qué síntomas aparecen antes?

---

## Sección práctica

**Ejercicio 1. Seguir un cursor.** `SELECT * FROM pedidos WHERE estado = :b1`. La tabla tiene 10 millones de filas: el 95 % `CERRADO`, el 0,01 % `ANULADO`. Hay histograma e índice en `estado`. El cursor no está en memoria y se ejecuta, en este orden: `ANULADO`, `CERRADO`, `CERRADO`, `CERRADO`, `ANULADO`.

a) ¿Qué plan se genera en la primera ejecución y por qué?
b) ¿Qué ocurre en las siguientes con `CERRADO`?
c) ¿Cuándo aparece un hijo nuevo y qué plan tendrá?
d) ¿Qué valores esperas en `IS_BIND_SENSITIVE` e `IS_BIND_AWARE` al principio y al final?
e) ¿Qué habría pasado si la primera ejecución hubiese sido con `CERRADO`?
f) ¿Y si la columna no tuviese histograma?

**Ejercicio 2. Diagnosticar los hijos.** Asocia cada situación con su motivo en `V$SQL_SHARED_CURSOR` y propón la corrección:

a) Un controlador envía cadenas con la longitud real de cada valor.
b) Unas sesiones ejecutan `ALTER SESSION SET optimizer_mode = FIRST_ROWS_10` y otras no.
c) Aplicaciones con `NLS_SORT` distinto según el país del usuario.
d) Cincuenta esquemas con las mismas tablas y sentencias sin cualificar.
e) Un servicio enlaza el identificador como texto y otro como número.
f) Aparecen hijos nuevos de forma gradual tras recopilar estadísticas.

**Ejercicio 3. Valorar `FORCE`.** Una aplicación comercial, sin acceso al código, genera 3.000 análisis duros por segundo con literales.

a) ¿Qué mejora esperas al activar `FORCE`?
b) ¿Qué riesgo aparece en las consultas que filtran por columnas muy sesgadas?
c) ¿Cómo limitarías el alcance del cambio y excluirías una sentencia concreta?
d) ¿Qué verás en el texto de los cursores?
e) ¿Por qué sigue siendo preferible que el proveedor use variables de enlace?

**Ejercicio 4. Lunes lento.** Una consulta con enlaces va bien toda la semana, pero algunos lunes tarda 50 veces más, hasta que alguien "vacía la *shared pool*". La instancia se reinicia cada domingo.

a) Formula la hipótesis más probable.
b) ¿Qué comprobarías mientras está lenta?
c) ¿Por qué parece funcionar vaciar la *shared pool*? ¿Qué daño causa?
d) Propón tres soluciones y compáralas.
e) ¿Qué evidencia confirmaría tu hipótesis comparando con el martes?

**Ejercicio 5. Decidir la estrategia.** Para cada caso, elige entre variables de enlace con un solo plan, enlaces con compartición adaptativa o literales, y justifícalo:

a) Búsqueda de un pedido por su clave primaria, 5.000 veces por segundo.
b) Filtro por `estado` con dos valores extremos y volúmenes muy distintos.
c) Informe mensual de almacén de datos que se ejecuta 10 veces al día.
d) Filtro por `pais`, con distribución casi uniforme y un histograma innecesario.
e) Escribe una consulta que liste las 20 sentencias con más hijos y explica el siguiente paso.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un análisis duro y un cursor por valor; o un plan malo para parte de los valores. |
| T2 | Sustituye literales por enlaces generados. Alivia sin corregir la aplicación, con coste de normalización y posibles planes inadecuados. |
| T3 | El plan se optimiza con el valor del análisis duro y lo heredan los demás: depende de quién ejecute primero tras una invalidación o reinicio. |
| T4 | Podría depender del valor; ya se ha comprobado que depende y se elige el hijo según el valor. |
| T5 | Calcula la selectividad del valor y busca un hijo cuyo rango la contenga; si no lo hay, optimiza de nuevo. |
| T6 | Necesita observar ejecuciones dispares antes de reaccionar. `/*+ BIND_AWARE */`. |
| T7 | Hacen que el valor espiado cambie la estimación: útiles con sesgo real; en otros casos, fuente de inestabilidad. |
| T8 | Se agrupan en cubetas de longitud y cada una puede crear un hijo; con varias variables, las combinaciones se multiplican. |
| T9 | Se marca obsoleto y se crea otro. Antes: `cursor: mutex S/X`, `library cache: mutex X`, memoria. |
| P1 | a) Índice: el valor espiado es muy selectivo. b) Reutilizan el índice para 9,5 millones de filas: lentas. c) Tras observar cubetas muy distintas; recorrido completo. d) Sensible `Y` y consciente `N`; después, consciente `Y`. e) Recorrido completo también para `ANULADO`. f) Estimación uniforme: un único plan, sin sensibilidad. |
| P2 | a) `BIND_LENGTH_UPGRADEABLE` (o `BIND_MISMATCH`): tamaño fijo en el controlador. b) `OPTIMIZER_MISMATCH`: entorno uniforme. c) `LANGUAGE_MISMATCH`: unificar NLS. d) `AUTH_CHECK_MISMATCH` o `TRANSLATION_MISMATCH`: legítimo si son objetos distintos; valorar el diseño. e) `BIND_MISMATCH`: mismo tipo. f) `ROLL_INVALID_MISMATCH`: esperado. |
| P3 | a) Fuerte caída de análisis duros, CPU y presión en la *shared pool*. b) Un plan heredado del valor espiado. c) Por sesión (disparador de inicio para ese usuario); `CURSOR_SHARING_EXACT`. d) `:"SYS_B_0"`, etc. e) Sin coste de normalización, con control de qué literales mantener y sin efectos en otras sentencias. |
| P4 | a) Tras el reinicio, el primer valor espiado genera un plan malo para la mayoría. b) `V$SQL` (plan, sensible, consciente) y `+PEEKED_BINDS`. c) Fuerza un nuevo análisis con otro valor; provoca análisis duros en todo el sistema. d) Eliminar el histograma si un plan sirve para todos; `BIND_AWARE`; fijar el plan aceptable (mecanismo del Día 5). e) Distinto `PLAN_HASH_VALUE` y distinto valor espiado. |
| P5 | a) Enlaces con un plan: siempre es óptimo. b) Compartición adaptativa, o literales si solo hay unos pocos valores. c) Literales aceptables: el análisis es insignificante y el plan se ajusta al valor. d) Un plan, quitando el histograma. e) `V$SQLAREA` ordenada por `version_count DESC` con `FETCH FIRST 20 ROWS ONLY`; después, `V$SQL_SHARED_CURSOR` del `SQL_ID`. |
