# Examen diario — Semana 31, Día 3: Shared pool

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 31, Día 3: *Shared pool*), `FUNDAMENTALS/S31D3_SHARED_POOL.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Gestor de *heaps*, tipos de trozo, subpools y área reservada.
  - Mecánica de `ORA-04031`.
  - *Library cache*: objetos, cursores padre e hijo.
  - Análisis duro, blando y caché de cursores de sesión.
  - *Mutex*, bloqueos y *pins*; invalidaciones.
  - Motivos por los que no se comparten cursores.
  - *Row cache* y *result cache*.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Redo buffer* → Semana 31, Día 4; PGA → Día 5.
  - Fases del análisis, optimizador, `CURSOR_SHARING` y cursores adaptativos en profundidad → Semana 32.
  - *Latches* y *mutex* en detalle → Semana 33.
  - Estabilidad de planes → Semana 37; *Edition-Based Redefinition* → Semana 71.

---

## Sección teórica

1. Distingue trozos libres, recreables, liberables y permanentes. ¿Cuáles permiten recuperar memoria bajo presión?

2. ¿Para qué se divide la *shared pool* en subpools y qué efecto indeseado puede tener?

3. ¿Qué función cumple el área reservada y qué vista indica si es insuficiente?

4. Describe la secuencia que sigue Oracle antes de devolver `ORA-04031`.

5. Diferencia cursor padre e hijo. ¿Qué determina cada uno?

6. Compara análisis duro, blando, con caché de sesión y ausencia de análisis.

7. ¿Qué significan `cursor: pin S wait on X`, `cursor: pin S` y `library cache: mutex X`?

8. ¿Qué invalida un cursor y por qué un DDL en hora punta puede provocar una tormenta de análisis?

9. ¿Cuándo conviene la *result cache* y cuándo perjudica?

---

## Sección práctica

**Ejercicio 1. Medir el análisis.** En una hora, un sistema ejecuta 12.000 sentencias por segundo, con 11.800 análisis por segundo, de los que 9.500 son duros.

a) ¿Qué porcentaje de las ejecuciones provoca un análisis duro? Valóralo.
b) ¿Qué patrón de la aplicación lo explica?
c) ¿Cómo encontrarías las sentencias que solo difieren en los literales? Escribe la consulta.
d) ¿Qué efectos esperas en CPU, memoria y otros componentes de la SGA?
e) ¿Cuál es la corrección y qué paliativo temporal existe?
f) Tras corregirlo, los análisis duros bajan a 5 por segundo, pero los totales siguen en 11.800. ¿Qué mejorarías aún?

**Ejercicio 2. Leer un `ORA-04031`.** `ORA-04031: unable to allocate 4160 bytes of shared memory ("shared pool","SELECT * FROM pedidos WHE...","SQLA^3f2a","tmp")`. `V$SGASTAT` indica 1,8 GB libres en la *shared pool*.

a) ¿Cómo puede fallar una petición de 4 KB con 1,8 GB libres?
b) ¿Qué indica el texto de la sentencia y el nombre de la asignación?
c) ¿Qué comprobarías a continuación?
d) Un compañero propone `ALTER SYSTEM FLUSH SHARED_POOL` cada hora. Valóralo.
e) ¿Qué papel tendría ampliar el área reservada en este caso?

**Ejercicio 3. Demasiados hijos.** Un mismo `SQL_ID` tiene `VERSION_COUNT = 4.200`. `V$SQL_SHARED_CURSOR` muestra sobre todo `BIND_LENGTH_UPGRADEABLE` y `LANGUAGE_MISMATCH`.

a) Explica cada motivo.
b) ¿Qué perjuicio causa tener tantos hijos?
c) ¿Quién debe corregirlo y cómo?
d) ¿Qué motivo esperarías si cada cliente usara su propio esquema con las mismas tablas y sentencias sin cualificar?
e) ¿Se resolvería aumentando la *shared pool*?

**Ejercicio 4. Despliegue en producción.** A las 12:00 alguien recompila el paquete `PKG_VENTAS`. En segundos, 400 sesiones quedan bloqueadas.

a) Explica la cadena: qué espera la compilación y qué esperan las demás sesiones.
b) ¿Qué evento verías en cada grupo?
c) ¿Cuál es la mitigación inmediata?
d) Al terminar la compilación, sube la CPU durante un minuto. ¿Por qué?
e) ¿Cómo evitarías que se repita?

**Ejercicio 5. Casos.** Indica la causa y la acción:

a) `row cache lock` sobre `dc_sequences`.
b) `latch: Result Cache: RC Latch` en una tabla que se modifica continuamente.
c) `cursor: pin S` en una función llamada 80.000 veces por segundo.
d) Tras recopilar estadísticas, aumentan los análisis duros durante unas horas, de forma gradual.
e) Alguien consulta `X$KSMSP` en producción y la base se detiene durante segundos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Disponible; reconstruible si no está fijado; lo libera su propietario; dura toda la instancia. Los recreables no fijados. |
| T2 | Reparte *latches* y listas para reducir la contención. Uno puede agotarse mientras otros tienen memoria. |
| T3 | Memoria contigua para peticiones grandes. `V$SHARED_POOL_RESERVED` (`REQUEST_FAILURES`, `REQUEST_MISSES`). |
| T4 | Listas de libres → liberar recreables → reserva, si es grande → crecimiento inmediato con MMAN → error. |
| T5 | Padre: texto de la sentencia. Hijo: versión ejecutable con plan, entorno, enlaces y objetos. |
| T6 | Optimización completa; reutilizar un hijo; encontrarlo directamente en la sesión; ejecutar un cursor ya abierto. Coste decreciente. |
| T7 | Otra sesión está construyendo el cursor; uso concurrente intensísimo del mismo cursor; contención en un objeto o *bucket*. |
| T8 | DDL, estadísticas y cambios de privilegios. Todos los cursores dependientes deben analizarse de nuevo a la vez. |
| T9 | Consultas costosas y repetidas sobre datos casi estáticos. Con DML frecuente se invalida y genera contención. |
| P1 | a) ≈ 79 %: muy grave. b) Literales en lugar de variables de enlace. c) `V$SQLAREA` o `V$SQL` agrupada por `force_matching_signature` (distinta de 0) con recuento de `sql_id` descendente. d) CPU en análisis, memoria con cursores de un solo uso, contención, crecimiento de la *shared pool* a costa de la caché. e) Variables de enlace; `CURSOR_SHARING = FORCE`. f) Mantener cursores abiertos: caché de sentencias del controlador y `SESSION_CACHED_CURSORS`. |
| P2 | a) Fragmentación o subpool concreto agotado. b) El plan de una sentencia con posibles literales: presión de cursores. c) Literales, memoria por subpool, `VERSION_COUNT`, incidente en el ADR. d) Mala idea: provoca análisis masivos y oculta la causa. e) Escaso: ayuda a peticiones grandes, no a la presión general de cursores. |
| P3 | a) Longitudes de enlace variables; configuraciones NLS distintas. b) Búsquedas largas con *mutex*, memoria y análisis. c) Desarrollo o el controlador: tipos y longitudes homogéneos y NLS uniforme. d) `AUTH_CHECK_MISMATCH` o `TRANSLATION_MISMATCH`. e) No: habría sitio para más versiones, con la misma contención. |
| P4 | a) La compilación espera a que termine quien lo ejecuta; las nuevas ejecuciones se encolan detrás. b) `library cache pin` y `library cache lock`. c) Cancelar la compilación, la cabeza evitable de la cola. d) Cursores dependientes invalidados: análisis duros simultáneos. e) Despliegues en ventana y control de cambios. |
| P5 | a) Secuencias sin caché: aumentar `CACHE`. b) Invalidaciones continuas: no usar *result cache* ahí. c) Exceso de llamadas: lotes o caché en la aplicación. d) Invalidación escalonada: comportamiento esperado. e) Recorre toda la *shared pool* con el *latch*: prohibirlo en producción. |
