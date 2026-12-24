# Examen diario — Semana 38, Día 1: pgbench

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 38, Día 1: *pgbench*), `FUNDAMENTALS/S38D1_PGBENCH.md`.
- **Motores involucrados:** PostgreSQL (herramientas de Oracle solo como mención).
- **Temas incluidos (nivel de aplicación e interpretación):**
  - Arquitectura: clientes, hilos, conexiones y modos de consulta.
  - Base de prueba integrada y factor de escala.
  - Escenarios integrados y scripts propios.
  - Opciones de ejecución: duración, ritmo, límite de latencia y registro.
  - Interpretación de la salida y ley de Little.
  - Curva de concurrencia y trampas habituales.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño experimental → Semana 38, Día 2; modelado de cargas reales → Día 3; percentiles y colas → Día 4; almacenamiento → Día 5.
  - Dimensionamiento → Semana 39.
  - PgBouncer → Semana 50; particionamiento → Semana 68.
  - `VACUUM`, *checkpoints* y bloqueos se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre `-c` y `-j`? ¿Qué ocurre si `-j` es demasiado bajo?

2. Compara los modos `simple`, `extended` y `prepared`. ¿Qué parte del trabajo evita el último?

3. ¿Qué determina el factor de escala? ¿Por qué debe relacionarse con la RAM?

4. ¿Por qué la escala no debería ser menor que el número de clientes en `tpcb-like`?

5. ¿Qué mide cada escenario integrado?

6. ¿Qué diferencia hay entre una carga cerrada y una con `-R`?

7. ¿Qué indican el retraso de programación y las transacciones omitidas?

8. ¿Cómo valida la ley de Little una salida de `pgbench`?

9. ¿Por qué usar distribuciones sesgadas en lugar de `random()` uniforme?

---

## Sección práctica

**Ejercicio 1. Interpretar una salida.** Prueba `tpcb-like` con 100 clientes, 4 hilos, escala 20, 60 segundos y modo `simple`: `tps = 4100`, latencia media de 24,4 ms y desviación de 31 ms.

a) Comprueba la ley de Little.
b) ¿Qué está midiendo realmente esta prueba? ¿Qué espera verías en `pg_stat_activity`?
c) Señala tres defectos más de la configuración.
d) ¿Qué sugiere que la desviación supere a la media?
e) Reescribe las órdenes de inicialización y de ejecución.

**Ejercicio 2. Elegir la escala.** El servidor tiene 128 GB de RAM.

a) ¿Cuánto ocupa aproximadamente la escala 2.000? ¿Cuántas cuentas tiene?
b) ¿Es válida para medir el almacenamiento?
c) Calcula una escala cuyos datos dupliquen la RAM.
d) ¿Qué escala usarías para medir solo CPU y caché?
e) ¿Por qué el estado de la base cambia entre la primera y la quinta ejecución?

**Ejercicio 3. Leer la curva.**

| Clientes | tps | Latencia media |
| --- | --- | --- |
| 16 | 20.000 | 0,80 ms |
| 32 | 36.000 | 0,89 ms |
| 64 | 45.000 | 1,42 ms |
| 128 | 45.500 | 2,81 ms |
| 256 | 41.000 | 6,24 ms |

a) ¿Dónde está el punto de trabajo razonable?
b) ¿Qué ocurre entre 64 y 128? ¿Y a partir de 128?
c) ¿Qué comprobarías para descartar que el límite sea el cliente?
d) La aplicación abre 600 conexiones. ¿Qué recomiendas?
e) ¿Por qué una sola ejecución por punto no basta?

**Ejercicio 4. Script propio.** Modela esta carga: 80 % consulta un pedido por clave; 20 % crea un pedido con dos líneas y descuenta existencias. Unos pocos productos concentran las ventas y hay 30 ms de reflexión.

a) Escribe el script de creación, con el identificador generado encadenado.
b) Escribe la orden con los pesos, 5 minutos, sentencias preparadas y latencia por sentencia.
c) ¿Qué distribución usas para los productos y por qué?
d) ¿Para qué sirve `permute`?
e) Con aislamiento `SERIALIZABLE` aparecen fallos. ¿Qué opción los trata?
f) ¿Por qué hace falta `-n` si solo existen tus tablas?

**Ejercicio 5. Verificar un objetivo.** Se exige sostener 5.000 tps con menos de 50 ms. La prueba con `-R 5000 -L 50` da 4.100 tps, un retraso de programación medio de 3.800 ms y un 18 % de transacciones omitidas.

a) ¿Se cumple el objetivo?
b) Explica cada dato.
c) La misma base con carga cerrada y 64 clientes da 4.300 tps y 14,9 ms. ¿Por qué parece correcto?
d) ¿Qué harías para encontrar el ritmo sostenible?
e) ¿Qué opciones usarías para analizar los percentiles después?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sesiones concurrentes; hilos del generador. El cliente se convierte en el cuello de botella. |
| T2 | Texto completo; protocolo extendido sin preparar; sentencias preparadas, sin repetir el análisis. |
| T3 | Filas y tamaño de los datos. Decide si se mide la memoria o la E/S. |
| T4 | Todos actualizan las mismas filas de `pgbench_branches`: contención de bloqueos. |
| T5 | Escritura con contención, escritura sin ella y lectura por clave. |
| T6 | Cada cliente espera su respuesta; las transacciones llegan a un ritmo fijo. |
| T7 | El sistema no sostiene el ritmo; transacciones que ya iban tarde respecto al límite. |
| T8 | Clientes ≈ tps × latencia; si no cuadra, hay tiempo fuera de la base. |
| T9 | Reproducen claves calientes: caché y contención realistas. |
| P1 | a) 4.100 × 0,0244 ≈ 100. b) Contención en 20 sucursales: `Lock:transactionid` o `tuple`. c) Prueba corta, modo `simple`, pocos hilos, una sola ejecución. d) Colas y cola larga de latencias. e) `pgbench -i -s 1000` y `pgbench -c 100 -j 16 -T 1800 -P 10 -M prepared`, o `-N`. |
| P2 | a) ≈ 30 GB; 200 millones. b) No: cabe en memoria. c) 256 GB / 15 MB ≈ 17.000. d) Una pequeña, pero no inferior a los clientes. e) Crece el historial, hay versiones muertas y la caché está caliente. |
| P3 | a) En torno a 64. b) Mismo rendimiento y doble latencia: cola; después cae por contención. c) CPU del cliente, `-j` y red. d) Un pool que limite las conexiones activas cerca de 64. e) No se conoce la variabilidad. |
| P4 | a) `INSERT … RETURNING id \gset`, dos líneas y `UPDATE` dentro de una transacción, con `\sleep 30 ms`. b) `-f consulta.sql@80 -f alta.sql@20 -T 300 -M prepared -r -n`. c) `random_zipfian`: unos pocos valores dominan. d) Dispersa las claves calientes para que no queden juntas. e) `--max-tries`. f) El `VACUUM` previo busca las tablas de `pgbench`. |
| P5 | a) No. b) No alcanza el ritmo, la cola crece y se descartan las que ya llegan tarde. c) La carga cerrada se frena con el servidor y oculta la cola. d) Escalones de `-R` hasta que retraso y omisiones se mantengan casi nulos. e) `-l`, con muestreo si procede. |
