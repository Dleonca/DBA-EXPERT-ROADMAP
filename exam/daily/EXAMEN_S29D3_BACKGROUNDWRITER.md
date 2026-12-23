# Examen diario — Semana 29, Día 3: Background writer

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 29, Día 3: *Background writer*), `FUNDAMENTALS/S29D3_BACKGROUND_WRITER.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y ajuste):**
  - Diferencias entre *background writer* y *checkpointer*.
  - Algoritmo: estimación de la demanda, recorrido por delante del reloj, límite por ciclo.
  - Hibernación y tareas secundarias.
  - Parámetros y capacidad; métricas de efectividad.
  - Escrituras duplicadas.
  - *Walwriter* y confirmación asíncrona.
  - Cuándo ajustar y cuándo no.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Archivado → Semana 29, Día 4; recuperación → Día 5.
  - DBWn y LGWR de Oracle → Semanas 31 y 33.
  - Benchmarking → Semana 38.
  - Barrido del reloj (Semana 27, Día 3) y *checkpoints* (Semana 29, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué objetivo distinto persiguen el *background writer* y el *checkpointer*? ¿Podría uno sustituir al otro?

2. ¿Por qué el *background writer* solo escribe búferes con contador de uso 0 y sin fijar?

3. ¿Cómo estima cuántos búferes limpios harán falta y qué papel tiene `bgwriter_lru_multiplier`?

4. ¿Qué indica exactamente `maxwritten_clean`?

5. ¿Por qué el *background writer* no ejecuta `fsync`? ¿Quién lo hace?

6. ¿Qué es una escritura duplicada y cuándo la favorece un ajuste demasiado agresivo?

7. Cita una tarea del *background writer* que no tiene que ver con limpiar búferes y para qué sirve.

8. ¿Cuál es la función del *walwriter* y por qué las confirmaciones síncronas no dependen de él?

9. ¿Qué ocurre al fijar `bgwriter_lru_maxpages = 0`?

---

## Sección práctica

**Ejercicio 1. Calcular la capacidad.** Calcula las páginas por segundo y los MB/s máximos con páginas de 8 KB:

a) Valores por defecto (200 ms, 100 páginas).
b) `bgwriter_delay = 100ms`, `bgwriter_lru_maxpages = 500`.
c) `bgwriter_delay = 50ms`, `bgwriter_lru_maxpages = 1000`.
d) Las sesiones asignan 12.000 búferes por segundo y un 30 % de las víctimas está sucio. ¿Qué configuraciones bastarían en teoría?
e) ¿Por qué la capacidad máxima no equivale a la E/S que realmente generará?

**Ejercicio 2. Interpretar métricas.** Para cada servidor, decide la acción:

| Servidor | Escrituras cliente (`normal`) | Escrituras *bgwriter* | `maxwritten_clean` | Desalojos |
| --- | --- | --- | --- | --- |
| A | 480.000/h | 1.750.000/h | crece sin parar | altos |
| B | 390.000/h | 220.000/h | estable | altos, a ráfagas |
| C | 900/h | 1.100/h | 0 | casi nulos |
| D | 40.000/h | 6.000.000/h | estable | moderados |

a) Diagnóstico y ajuste del servidor A.
b) Diagnóstico y ajuste del servidor B.
c) ¿Hay que tocar algo en C?
d) ¿Qué sospechas en D y cómo lo comprobarías?
e) ¿Qué harías si en A el almacenamiento está al 100 % de utilización?

**Ejercicio 3. Analizar un incidente.** A las 11:00 un informe lee 20 GB por índice, de forma dispersa. Las altas de pedidos pasan de 5 ms a 90 ms y sus sesiones muestran `IO:DataFileWrite`.

a) Explica la secuencia de hechos.
b) ¿Por qué el anillo de lectura masiva no protegió la caché?
c) ¿Qué métricas lo confirmarían?
d) Propón una medida en el informe, otra en la configuración y otra en la arquitectura.
e) ¿Por qué un *checkpoint* más frecuente no es la solución?

**Ejercicio 4. Confirmación asíncrona.** Una aplicación usa `synchronous_commit = off` con `wal_writer_delay = 200ms`.

a) ¿Cuál es la ventana máxima aproximada de pérdida ante una caída?
b) ¿Qué ocurre con esas transacciones si solo se cierra la conexión del cliente?
c) ¿Puede quedar una transacción aplicada a medias?
d) ¿Cómo reducirías la ventana y qué coste tendría?
e) ¿Es adecuado para un proceso que envía un correo de confirmación tras el `COMMIT`? Razona.

**Ejercicio 5. Valorar afirmaciones.** Argumenta:

a) "Las escrituras de clientes en contexto `bulkwrite` indican que falla el *background writer*."
b) "Un *background writer* más agresivo siempre reduce la E/S total."
c) "Si el *background writer* trabaja bien, la recuperación tras una caída no depende de los *checkpoints*."
d) "Hay que ajustarlo en todos los servidores recién instalados."
e) Describe el método de ajuste que seguirías, con las métricas antes y después.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Latencia (víctimas limpias) frente a recuperabilidad (todas las sucias hasta el *redo*). No: uno no garantiza un punto de recuperación y el otro no se anticipa a la demanda. |
| T2 | Son las que el reloj reutilizará pronto; escribir páginas activas sería inútil porque se volverán a modificar. |
| T3 | Media suavizada de asignaciones por ciclo multiplicada por el parámetro, que añade margen para los picos. |
| T4 | Ciclos detenidos por alcanzar el máximo de páginas sin cubrir la estimación. |
| T5 | Basta con pasar la página al SO para reutilizar el búfer; la durabilidad la asegura el siguiente *checkpoint*. |
| T6 | Una página escrita anticipadamente que se vuelve a ensuciar antes del *checkpoint* y se escribe otra vez. |
| T7 | Registrar las transacciones en curso en el WAL, para que las réplicas alcancen un estado consultable. |
| T8 | Escribir y sincronizar el WAL pendiente periódicamente; las síncronas fuerzan ellas mismas el WAL hasta su registro. |
| T9 | Deja de escribir búferes, pero mantiene sus tareas secundarias. |
| P1 | a) 500/s; ≈ 3,9 MB/s. b) 5.000/s; ≈ 39 MB/s. c) 20.000/s; ≈ 156 MB/s. d) Hacen falta 3.600/s: b y c. e) Solo escribe lo que estima necesario y está sucio. |
| P2 | a) Limitado (cerca de los 1,8 millones/h posibles): subir `lru_maxpages` y reducir la espera. b) Demanda subestimada en ráfagas: subir el multiplicador. c) No. d) Escrituras duplicadas: comparar con las del *checkpointer* y las páginas modificadas; bajar el multiplicador. e) Primero reducir la E/S o mejorar el almacenamiento: ser más agresivo lo agrava. |
| P3 | a) Se disparan las asignaciones, el reloj avanza, el *background writer* se queda atrás y las sesiones escriben sus víctimas. b) Solo se aplica a recorridos secuenciales grandes. c) Escrituras de cliente, `maxwritten_clean`, desalojos y esperas. d) Otra hora o mejor consulta; más capacidad del *background writer*; réplica de lectura o más caché. e) Añade E/S e imágenes completas sin garantizar víctimas limpias a tiempo. |
| P4 | a) Unos 600 ms (3 × 200). b) Nada: se harán duraderas igualmente. c) No: se pierde entera o se conserva. d) Reducir `wal_writer_delay`: más sincronizaciones. e) No: el correo podría confirmar algo que se pierda; usar confirmación síncrona. |
| P5 | a) Incorrecta: es el comportamiento del anillo. b) Incorrecta: puede duplicar escrituras. c) Incorrecta: solo los *checkpoints* avanzan el punto de *redo*. d) Incorrecta: solo si las métricas lo justifican. e) Medir con diferencias, cambiar un parámetro, repetir con la misma carga y vigilar la E/S total. |
