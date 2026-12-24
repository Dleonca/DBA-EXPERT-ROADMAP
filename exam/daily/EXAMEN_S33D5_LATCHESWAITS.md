# Examen diario — Semana 33, Día 5: Latches y waits

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 33, Día 5: *Latches y waits*), `FUNDAMENTALS/S33D5_LATCHES_WAITS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - *Latches*: padre e hijos, obtención, giro y sueño, estadísticas.
  - *Mutex* y sus esperas.
  - Interfaz de esperas: vistas, historial e histogramas.
  - CPU frente a esperas; cola del sistema operativo.
  - Herramientas para cuelgues (visión general y precauciones).
  - Método: del evento a la sentencia y al objeto.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Resource Manager → Semana 34; internals de índices → Semana 35.
  - Ajuste de planes → Semana 37; benchmarking → Semana 38; capacidad → Semana 39.
  - *Enqueues* (Semana 33, Día 4), AWR y ASH (Semana 23) y componentes de la SGA (Semana 31) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es un *latch* y en qué se diferencia de un *enqueue* en duración, orden y objeto protegido?

2. ¿Para qué sirven los *latches* hijos?

3. Describe qué hace un proceso cuando encuentra ocupado un *latch*. ¿Por qué gira antes de dormir?

4. ¿Por qué la proporción de fallos de un *latch* no basta para declararlo un problema?

5. ¿Qué ventajas aporta un *mutex* frente a un *latch*?

6. Diferencia `cursor: pin S`, `cursor: pin S wait on X` y `library cache: mutex X`.

7. ¿Cómo se ve en Oracle el tiempo que un proceso pasa esperando un núcleo libre?

8. ¿Por qué la falta de CPU puede manifestarse como contención de *latches*?

9. ¿Qué revela un histograma de esperas que la media oculta?

---

## Sección práctica

**Ejercicio 1. Interpretar estadísticas.**

| *Latch* | gets | misses | spin_gets | sleeps | wait_time |
| --- | --- | --- | --- | --- | --- |
| cache buffers chains | 9.000 M | 60 M | 59,9 M | 100.000 | 40 s |
| shared pool | 80 M | 4 M | 1,2 M | 2,8 M | 3.900 s |
| redo allocation | 300 M | 0,9 M | 0,88 M | 20.000 | 6 s |

a) Calcula el porcentaje de fallos de cada uno.
b) ¿Cuál es el problema real y por qué?
c) ¿Qué coste oculto puede tener la primera fila aunque apenas duerma?
d) ¿Qué investigarías en el segundo?
e) El intervalo fue de una hora con `DB time` de 40.000 s. ¿Qué peso tiene cada uno?

**Ejercicio 2. Localizar un bloque caliente.** ASH muestra que el 45 % de las muestras son `latch: cache buffers chains`, casi todas con el mismo `P1`.

a) ¿Qué representa `P1`?
b) Describe los pasos hasta llegar al objeto y a la sentencia, con las vistas de cada uno.
c) El bloque pertenece a una tabla de 8 bloques usada como segunda tabla de un `NESTED LOOPS` ejecutado 3 millones de veces por minuto. Explica la contención.
d) Propón dos correcciones.
e) ¿Por qué no ayudaría ampliar la caché?

**Ejercicio 3. ¿CPU o contención?** Un servidor de 16 núcleos muestra: columna `r` de `vmstat` entre 40 y 55, `DB CPU` de 15,8 núcleos, y en el top de esperas `latch: shared pool`, `library cache: mutex X` y `log file sync`.

a) ¿Está saturada la CPU? Justifícalo.
b) Explica cómo esa saturación provoca las tres esperas.
c) ¿Qué orden de investigación seguirías?
d) Un compañero propone modificar `_spin_count`. Responde.
e) Aparece también `resmgr:cpu quantum`. ¿Qué significa?

**Ejercicio 4. Leer un histograma.** `log file sync` en una hora:

| Cubeta | Esperas |
| --- | --- |
| Hasta 1 ms | 940.000 |
| 1–2 ms | 52.000 |
| 2–4 ms | 6.000 |
| 512–1024 ms | 2.000 |

a) Estima la media aproximada y explica por qué engaña.
b) ¿Cuánto tiempo total aportan las 2.000 esperas largas frente al resto?
c) ¿Qué porcentaje de las confirmaciones está afectado?
d) ¿Qué hipótesis plantearías?
e) ¿Con qué vista obtendrías estos datos y con cuál verías las últimas esperas de una sesión concreta?

**Ejercicio 5. Actuar ante un cuelgue.** Los usuarios dicen que "la base está colgada". Puedes conectarte, aunque despacio.

a) Ordena tus primeras cinco comprobaciones.
b) `V$WAIT_CHAINS` muestra 600 sesiones con una misma raíz que espera `log file switch (archiving needed)`. ¿Cuál es la causa y la solución?
c) ¿Qué harías si no pudieras conectarte de forma normal?
d) ¿Qué precauciones exige un volcado del estado del sistema?
e) Escribe la consulta que agrupe las sesiones activas por evento, separando las que están en CPU.
f) ¿Qué información conservarías antes de reiniciar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Exclusión de microsegundos sobre estructuras de memoria, sin orden garantizado; el *enqueue* protege recursos durante más tiempo y con cola ordenada. |
| T2 | Repartir la protección de una estructura para que accesos a partes distintas no compitan. |
| T3 | Gira, duerme y reintenta. Probablemente se libere en microsegundos: dormir y despertar costaría más. |
| T4 | Los fallos resueltos girando apenas cuestan: importa el tiempo dormido y su peso en el DB time. |
| T5 | Va dentro del objeto: más granularidad y menos memoria. |
| T6 | Referencias concurrentes al mismo cursor; otra sesión lo está construyendo; competencia por un objeto o *bucket*. |
| T7 | No es un evento: aparece como CPU o alarga otras esperas. |
| T8 | El propietario pierde la CPU con el *latch* tomado y los demás giran y duermen. |
| T9 | Pocas esperas muy largas entre muchas breves. |
| P1 | a) ≈ 0,67 %, 5 % y 0,3 %. b) `shared pool`: 2,8 millones de sueños y 3.900 s. c) CPU consumida al girar. d) Análisis duros, literales, hijos, redimensionamientos. e) 0,1 %, ≈ 9,8 % y 0,015 %. |
| P2 | a) La dirección del *latch*. b) `V$LATCH_CHILDREN` → `X$BH` por `HLADDR` y `TCH` → `DBA_OBJECTS` → ASH por `SQL_ID` → plan. c) Los mismos bloques se leen lógicamente millones de veces bajo el mismo *latch*. d) Cambiar a unión *hash* o reescribir; caché en la aplicación o de resultados si es casi estática. e) Los bloques ya están en memoria. |
| P3 | a) Sí: la cola supera varias veces los 16 núcleos y la base usa casi todos. b) Los propietarios de *latch* y *mutex*, y LGWR, tardan en obtener CPU. c) Sentencias que más CPU consumen, análisis duros y procesos ajenos; después, las esperas. d) No: parámetro oculto que no corrige la causa. e) Resource Manager está limitando la CPU de esa sesión. |
| P4 | a) ≈ 2 ms (con puntos medios de cubeta, ≈ 2,1): ninguna confirmación típica tarda eso; la mayoría baja de 1 ms y unas pocas rondan el segundo. b) ≈ 1.500 s frente a unos 570 s como mucho. c) 0,2 %. d) Pausas del almacenamiento, cambios de grupo o CPU agotada en momentos concretos; correlacionar horas. e) `V$EVENT_HISTOGRAM` y `V$SESSION_WAIT_HISTORY`. |
| P5 | a) CPU y memoria del servidor, registro de alertas, sesiones por evento, cadenas de espera, espacio en disco. b) Archivado detenido, normalmente por destino lleno: liberar espacio según el procedimiento o cambiar el destino. c) Conexión preliminar (`-prelim`) y *hang analyze*. d) Costoso y voluminoso: a petición de Soporte. e) `V$SESSION` con `status = 'ACTIVE'` y `type = 'USER'`, agrupada por `CASE WHEN state = 'WAITING' THEN event ELSE 'ON CPU' END`. f) Cadenas de espera, volcado de ASH, alertas, trazas y métricas del SO. |
