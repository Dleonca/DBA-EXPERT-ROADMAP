# Examen diario — Semana 30, Día 2: Autovacuum

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 30, Día 2: *Autovacuum*), `FUNDAMENTALS/S30D2_AUTOVACUUM.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y ajuste):**
  - Lanzador: visita de bases, `autovacuum_naptime` y prioridades.
  - Trabajador: construcción de la lista, nueva comprobación, tablas TOAST y temporales huérfanas.
  - Reparto del coste entre trabajadores.
  - Autocancelación y vacío anti-reinicio.
  - Dependencia de las estadísticas acumuladas.
  - Límites de concurrencia y novedades por versión; observación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Hinchazón → Semana 30, Día 3; congelamiento → Día 4; árbol de diagnóstico completo → Día 5.
  - Particionamiento → Semana 68 (solo se menciona como medida).
  - Automatización y paneles → Semanas 53 y 60.
  - Fórmulas de umbral (Semana 17, Día 5) y fases de `VACUUM` (Semana 30, Día 1) se dan por conocidas.

---

## Sección teórica

1. ¿Qué hace el lanzador y por qué no se conecta a ninguna base?

2. ¿Cómo influye el número de bases en la frecuencia con que se crea un trabajador?

3. ¿En qué caso el lanzador altera su orden normal de visita?

4. Describe los pasos de un trabajador. ¿Por qué vuelve a comprobar cada tabla antes de procesarla?

5. ¿Por qué aumentar `autovacuum_max_workers` no acelera por sí solo la limpieza?

6. ¿Qué tablas no participan en el reparto del coste y qué ventaja y riesgo tiene?

7. ¿Cuándo se cancela un autovacuum a sí mismo y qué excepción existe?

8. ¿Por qué tras una caída del servidor autovacuum puede quedarse "ciego"?

9. ¿Qué mejoras de las versiones 13, 16 y 18 afectan más a la operación diaria?

---

## Sección práctica

**Ejercicio 1. Calcular visitas y umbrales.** Un clúster con 12 bases usa `autovacuum_naptime = 1min` y los umbrales por defecto (50 + 20 %).

a) ¿Cada cuánto intentará lanzar un trabajador, aproximadamente?
b) ¿Con cuántas filas muertas se activará el vacío en una tabla de 800 millones de filas en la versión 17?
c) ¿Y en la versión 18 con `autovacuum_vacuum_max_threshold` por defecto?
d) Propón parámetros por tabla para que se active con unos 8 millones de filas muertas.
e) ¿Qué ocurriría con 600 bases y el mismo valor de `autovacuum_naptime`?

**Ejercicio 2. Repartir el coste.** `autovacuum_vacuum_cost_limit = 200`, espera de 2 ms y cinco trabajadores activos.

a) ¿Qué límite recibe cada uno?
b) Un vacío que tardaba 22 minutos en solitario, limitado por el coste, ¿cuánto tardaría ahora?
c) El equipo sube `autovacuum_max_workers` a 10. ¿Qué cambia?
d) Propón un cambio que aumente realmente la capacidad e indica qué vigilarías.
e) A la tabla `pedidos` se le asigna `autovacuum_vacuum_cost_limit = 1000`. ¿Qué ocurre con ella y con las demás?
f) ¿Desde qué versión se aplican estos cambios a los vacíos en curso?

**Ejercicio 3. Analizar una espera.** `sesiones_web` (50.000 filas, miles de actualizaciones por minuto) tiene 4 millones de filas muertas. Los tres trabajadores llevan cinco horas en tablas de 2 TB.

a) Explica por qué no se procesa.
b) ¿Sirve reducir `autovacuum_naptime`?
c) ¿Qué haces de inmediato?
d) Propón la configuración permanente de esa tabla y del clúster.
e) ¿Requieren reinicio esos cambios en la versión 16? ¿Y en la 18?

**Ejercicio 4. Cancelaciones.** El registro muestra cada noche `canceling autovacuum task` en `ventas`, a la misma hora en que un proceso ejecuta `LOCK TABLE ventas` y `TRUNCATE ventas_tmp`.

a) ¿Qué mecanismo decide la cancelación y cuánto se espera?
b) ¿Qué consecuencia acumulada tiene?
c) Semanas después, el proceso nocturno se queda esperando y aparece `(to prevent wraparound)`. Explica por qué.
d) ¿Es buena idea terminar ese vacío? Argumenta.
e) Propón la solución definitiva.

**Ejercicio 5. Casos.** Indica la causa y la acción:

a) Tras una parada inmediata, ninguna tabla se vacía durante horas y los planes empeoran.
b) `autovacuum = off` en la configuración, pero aparecen trabajadores.
c) Una base con tablas temporales de sesiones que desaparecieron en una caída.
d) La tabla principal está limpia, pero su TOAST ocupa diez veces más.
e) `pg_stat_reset()` se ejecuta cada noche "para tener estadísticas diarias".
f) Escribe la consulta que muestre qué están haciendo los trabajadores y desde cuándo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Decide qué base visitar y pide al *postmaster* un trabajador. Usa datos compartidos; el trabajo exige conectarse a cada base. |
| T2 | Intenta visitar cada base una vez por `naptime`: el intervalo es `naptime / N`. |
| T3 | Si una base supera los límites de congelamiento, pasa a ser prioritaria. |
| T4 | Conectar → leer estadísticas → lista de candidatas → huérfanas → procesar. Entre la lista y el proceso pudo vaciarla otro trabajador u otra sesión. |
| T5 | El límite de coste se reparte: más trabajadores, cada uno más lento, con el mismo total. |
| T6 | Las que tienen parámetros de coste propios: van a su ritmo y no frenan a otras, pero su E/S se suma a la global. |
| T7 | Si bloquea a otra sesión más de `deadlock_timeout`. El anti-reinicio no se cancela. |
| T8 | Pierde los contadores de filas muertas: no supera umbrales hasta acumular de nuevo. |
| T9 | Activación por inserciones; recarga de los parámetros de coste en caliente; tope absoluto del umbral y número de trabajadores sin reinicio. |
| P1 | a) Cada 5 s. b) 160.000.050. c) 100 millones. d) P. ej., `scale_factor = 0.01` o escala 0 y umbral 8.000.000. e) Intervalos de 0,1 s: lanzamientos continuos, limitados por los trabajadores; aumentar el valor. |
| P2 | a) 40. b) ≈ 110 minutos. c) Más tablas a la vez, cada una más lenta (20 por trabajador). d) Subir el límite global (p. ej., 1.000–2.000) vigilando latencia y WAL. e) Usa su propio límite sin reparto; las demás se reparten el global. f) 16. |
| P3 | a) No hay trabajadores libres. b) No: el límite es la concurrencia. c) `VACUUM (ANALYZE)` manual de la tabla. d) Umbrales absolutos bajos, coste propio y `fillfactor`; más trabajadores y más límite de coste. e) `autovacuum_max_workers`: sí en la 16; en la 18 basta recargar hasta `autovacuum_worker_slots`. Los de tabla y coste, no. |
| P4 | a) El detector de deadlocks tras `deadlock_timeout` (1 s por defecto). b) No se completa el vacío: hinchazón y edad creciente. c) Superó `autovacuum_freeze_max_age`: ese vacío no cede. d) En general, no: volverá a lanzarse y el riesgo aumenta. e) Eliminar el `LOCK TABLE` o cambiar el patrón, y programar un vacío propio. |
| P5 | a) Contadores perdidos: `VACUUM ANALYZE` de las tablas importantes. b) Prevención del reinicio circular; reactivarlo. c) El trabajador las elimina al visitar la base. d) Umbrales propios de TOAST: ajustar `toast.*`. e) Borra la información de la que depende: guardar instantáneas y restar. f) `pg_stat_activity` con `backend_type = 'autovacuum worker'` (`pid`, `datname`, `xact_start`, `query`, espera). |
