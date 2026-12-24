# Examen diario — Semana 38, Día 2: Benchmarking

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 38, Día 2: *Benchmarking*), `FUNDAMENTALS/S38D2_BENCHMARKING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel metodológico):**
  - Tipos de prueba; pregunta, hipótesis y variables.
  - *Benchmarks* estándar y derivados.
  - Métricas y rendimiento con objetivo de latencia.
  - Control del entorno y diseño del experimento.
  - Análisis de la variabilidad.
  - Leyes de Amdahl y universal de escalabilidad.
  - Presentación honesta y restricciones legales.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Modelado y reproducción de cargas reales → Semana 38, Día 3; latencia en detalle → Día 4; almacenamiento → Día 5.
  - Dimensionamiento → Semana 39; nube → Semanas 61 y 62.
  - `pgbench` (Semana 38, Día 1) se da por conocido.

---

## Sección teórica

1. Diferencia un *microbenchmark* de una prueba de sistema. ¿Qué error se comete al extrapolar el primero?

2. ¿Por qué el criterio de decisión debe fijarse antes de medir?

3. ¿Por qué el rendimiento con objetivo de latencia es más útil que el rendimiento máximo?

4. ¿Qué justifica cambiar una sola variable y alternar las configuraciones?

5. ¿Qué diferencia hay entre medir en frío y en caliente? ¿Cuál es la correcta?

6. ¿Qué indica un coeficiente de variación del 15 %?

7. ¿Qué limita la aceleración según la ley de Amdahl? ¿Qué añade la ley universal?

8. ¿Por qué no se pueden comparar resultados de HammerDB con resultados oficiales TPC-C?

9. ¿Qué precaución legal existe al publicar resultados de Oracle?

---

## Sección práctica

**Ejercicio 1. Plantear el experimento.** La dirección pregunta: "¿Es mejor el servidor nuevo?". Tiene más núcleos y otro almacenamiento.

a) Reformula la pregunta de manera verificable.
b) Escribe una hipótesis con cifras.
c) Clasifica las variables: independiente, controladas y métricas.
d) El servidor cambia CPU y disco a la vez. ¿Qué puedes concluir y qué no?
e) Define el criterio de decisión.

**Ejercicio 2. Analizar repeticiones.** Resultados en tps:

| Configuración | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A | 10.100 | 9.900 | 10.000 | 10.050 |
| B | 10.300 | 10.150 | 10.400 | 10.250 |

a) Calcula la mediana de cada una y la diferencia porcentual.
b) ¿Se solapan los resultados?
c) ¿Consideras la diferencia real? ¿Y relevante?
d) B empeora el p99 de 18 a 41 ms. ¿Cambia tu recomendación?
e) Las pruebas se hicieron en orden A, A, A, A, B, B, B, B. ¿Qué duda introduce?

**Ejercicio 3. Encontrar los errores.** Un informe afirma: "El motor X es 3 veces más rápido que el Y. Probamos X el lunes, con la caché caliente y `fsync = off`, y el Y el martes, recién arrancado. Duración: 60 segundos. El generador estaba en el mismo servidor. Mostramos la media de la mejor ejecución."

a) Enumera al menos seis defectos y su efecto.
b) ¿Cuáles favorecen a X?
c) Propón un diseño corregido en ocho líneas como máximo.
d) ¿Qué datos faltan para poder reproducirlo?
e) ¿Cómo llamarías a esta práctica?

**Ejercicio 4. Escalabilidad.**

a) Con una fracción serializada del 5 %, calcula la aceleración según Amdahl con 16 y 64 núcleos, y el máximo teórico.
b) ¿Compensa pasar de 16 a 64 núcleos? Calcula la ganancia relativa.
c) Con σ = 0,03 y κ = 0,0004, calcula la capacidad relativa de la ley universal para N = 32, 49 y 128.
d) ¿Qué indica el resultado de 128?
e) Relaciona σ y κ con ejemplos de una base de datos.

**Ejercicio 5. Presentar resultados.** Has medido `wal_compression = lz4`: +4 % de tps, −50 % de WAL, +6 puntos de CPU, con 5 repeticiones.

a) Escribe la conclusión en tres frases para dirección técnica.
b) Enumera los elementos que debe contener el informe.
c) ¿Qué limitaciones declararías?
d) ¿Recomendarías adoptarlo si la CPU ya está al 85 %?
e) El equipo comercial quiere publicar una comparación con Oracle. ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un componente aislado frente al conjunto. Una mejora local puede no afectar al total. |
| T2 | Evita acomodar la conclusión a los datos. |
| T3 | El máximo suele alcanzarse con latencias inaceptables. |
| T4 | Atribuir el efecto a su causa y evitar confundirlo con una deriva del entorno. |
| T5 | Cachés vacías o llenas. Ninguna en absoluto: depende de la pregunta, pero sin mezclarlas. |
| T6 | Entorno poco controlado: no se distinguen diferencias menores. |
| T7 | La parte serializada. El coste de coordinación, que hace caer el rendimiento. |
| T8 | Son derivados no auditados y con reglas distintas. |
| T9 | La licencia puede prohibirlo sin autorización del fabricante. |
| P1 | a) y b) Métrica, carga, umbral y diferencia esperada concretos. c) El servidor; versión, datos, carga, cliente y parámetros; tps y percentiles. d) Compara servidores completos, no atribuye la mejora a un componente. e) Umbral numérico previo, incluido el coste. |
| P2 | a) 10.025 y 10.275: +2,5 %. b) No: 10.100 frente a 10.150. c) Probablemente real, pero pequeña. d) Sí: la cola empeora más del doble. e) Deriva del entorno o de los datos: alternar. |
| P3 | a) Caché distinta, durabilidad desactivada, día y orden distintos, prueba corta, cliente compartido, mejor ejecución y solo media. b) Caché y `fsync`. c) Misma durabilidad y estado inicial, cliente separado, calentamiento, duración con varios *checkpoints*, alternancia, repeticiones, barrido y percentiles. d) Hardware, versiones, configuración, datos y carga. e) *Benchmarketing*. |
| P4 | a) ≈ 9,1 y ≈ 15,4; máximo 20. b) Un 69 % más con el cuádruple de núcleos. c) ≈ 13,8; ≈ 14,5; ≈ 11,3. d) El rendimiento cae al superar el máximo. e) σ: bloqueo o recurso único, como la escritura del WAL; κ: coordinación entre participantes, como la coherencia de cachés. |
| P5 | a) Efecto, coste y recomendación con cifras. b) Pregunta, entorno, carga, variabilidad, percentiles, curvas, limitaciones y datos brutos. c) Carga sintética, volumen, hardware y duración. d) No sin más: falta margen; valorar primero la CPU. e) Revisar el contrato y pedir autorización; el uso interno es distinto de la publicación. |
