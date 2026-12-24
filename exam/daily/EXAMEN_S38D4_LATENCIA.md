# Examen diario — Semana 38, Día 4: Latencia

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 38, Día 4: *Latencia*), `FUNDAMENTALS/S38D4_LATENCIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y diagnóstico):**
  - Tiempo de servicio, espera, respuesta y rendimiento.
  - Percentiles, histogramas y amplificación.
  - Ley de Little, utilización y colas.
  - Causas de la latencia de cola.
  - Presupuesto de latencia y latencia de `COMMIT`.
  - Fuentes de medición en ambos motores.
  - Omisión coordinada y objetivos de latencia.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Medición del almacenamiento → Semana 38, Día 5.
  - Dimensionamiento → Semana 39; replicación síncrona → Semanas 44 y 47; pools → Semana 50; plataformas de monitorización → Semana 60.
  - Pruebas de carga (Semana 38, Día 3) y esperas (Semana 33) se dan por conocidas.

---

## Sección teórica

1. Diferencia tiempo de servicio, tiempo de espera y tiempo de respuesta. ¿Cuál crece con la utilización?

2. ¿Por qué la media es un mal indicador de la latencia?

3. ¿Por qué no se pueden promediar los p99 de cada minuto?

4. ¿Qué revela un histograma con dos modos?

5. Enuncia la ley de Little y dos usos para un DBA.

6. ¿Por qué la latencia se dispara antes de llegar al 100 % de utilización?

7. Cita cinco causas de latencia de cola en bases de datos y su mecanismo.

8. ¿Qué espera un `COMMIT` en cada motor? ¿Qué se arriesga al relajar esa espera?

9. ¿Qué es la omisión coordinada?

---

## Sección práctica

**Ejercicio 1. Calcular percentiles.** De 100 peticiones, 99 tardan 2 ms y una tarda 1.000 ms.

a) Calcula la media y el p50.
b) ¿Alguna petición típica tarda lo que indica la media?
c) Una página web hace 50 consultas. ¿Qué probabilidad hay de que al menos una supere el p99?
d) ¿Y el p99,9?
e) ¿Qué consecuencia tiene para el diseño de la aplicación?

**Ejercicio 2. Colas y pool.** Un pool tiene 40 conexiones y cada transacción las ocupa 5 ms.

a) Calcula la capacidad máxima.
b) A 6.000 tps, ¿cuántas conexiones están ocupadas y cuál es la utilización?
c) Un índice eliminado sube la ocupación a 8 ms. ¿Qué pasa a 6.000 tps?
d) Con la aproximación `R = S / (1 − U)` y S = 4 ms, calcula R para el 50, 80, 90 y 95 %.
e) ¿Se resuelve c) duplicando el pool? Razona.

**Ejercicio 3. Presupuesto de latencia.** Una transacción envía 25 sentencias en serie. La red tarda 0,4 ms por ida y vuelta, cada sentencia se ejecuta en 0,3 ms y el `COMMIT` final (no contado entre ellas) tarda 2 ms, más un viaje de red.

a) Calcula el tiempo total y la parte de red.
b) La aplicación se traslada a otra región con 8 ms por viaje. Recalcula.
c) ¿Mejoraría algo una CPU el doble de rápida en el caso b)?
d) Propón tres formas de reducir los viajes.
e) `pg_stat_statements` muestra 0,3 ms por sentencia y el usuario se queja. ¿Quién tiene razón?

**Ejercicio 4. Omisión coordinada.** Un sistema recibe 500 peticiones por segundo. En una prueba de 10 minutos se detiene por completo durante 20 segundos.

a) ¿Cuántas peticiones llegan durante la pausa y qué porcentaje del total son?
b) Estima el p99 real, si las afectadas esperan entre 0 y 20 s de manera uniforme.
c) Un generador cerrado con un cliente y peticiones de 2 ms, ¿qué p99 mostraría?
d) ¿Cómo lo mides correctamente con `pgbench`?
e) Propón dos causas de una pausa así en PostgreSQL y cómo confirmarlas.

**Ejercicio 5. Elegir la medición.** Indica la fuente, qué aporta y su límite:

a) Distribución de lecturas monobloque en Oracle, en microsegundos.
b) Percentiles de una sentencia en PostgreSQL.
c) `COMMIT` lento en Oracle: distinguir almacenamiento de otras causas.
d) `COMMIT` lento en PostgreSQL.
e) Redacta un objetivo de latencia completo para "consulta de saldo", con percentil, carga, ventana y punto de medida.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Trabajo del recurso, cola y suma de ambos. La espera. |
| T2 | Distribución asimétrica: oculta la cola. |
| T3 | Hay que combinar histogramas o datos brutos: cada minuto tiene distinta distribución y volumen. |
| T4 | Dos caminos distintos, como caché y disco. |
| T5 | Elementos = ritmo × tiempo. Validar mediciones y dimensionar pools. |
| T6 | Con poca holgura, las llegadas irregulares se acumulan en cola. |
| T7 | Fallos de caché, *checkpoints*, mantenimiento, bloqueos, cambio de plan, memoria del SO, red o pool, con su mecanismo. |
| T8 | WAL o *redo* escrito de forma duradera. Perder las últimas confirmaciones, sin corrupción. |
| T9 | El generador deja de enviar mientras espera y no registra las peticiones que habrían sufrido la pausa. |
| P1 | a) ≈ 12 ms y 2 ms. b) No. c) 1 − 0,99^50 ≈ 39,5 %. d) ≈ 4,9 %. e) Reducir o agrupar llamadas y vigilar la cola, no la media. |
| P2 | a) 8.000 tps. b) 30; 75 %. c) Capacidad de 5.000: la cola crece sin límite y aparecen errores. d) 8, 20, 40 y 80 ms. e) Solo si el servidor tiene recursos libres; puede empeorar la contención. Hay que restaurar el índice. |
| P3 | a) 25 × 0,7 + 2,4 = 19,9 ms; 10,4 de red. b) 25 × 8,3 + 10 = 217,5 ms. c) Apenas: 208 ms son de red. d) Procedimiento o función, lotes, `RETURNING`, modo *pipeline*. e) Ambos: la vista mide solo el servidor. |
| P4 | a) 10.000; ≈ 3,3 %. b) Las 3.000 peores superan el p99: ≈ 14 s. c) ≈ 2 ms. d) Ritmo fijo con `-R`, que incluye el retraso, y límite `-L`. e) Bloqueo exclusivo en cola (`pg_locks`, `log_lock_waits`) o E/S saturada por *checkpoint* (`log_checkpoints`, esperas de E/S). |
| P5 | a) `V$EVENT_HISTOGRAM_MICRO`: acumulado de la instancia. b) No nativos: cliente, `pgbench -l` o registros; `pg_stat_statements` solo da media y desviación. c) `log file sync` frente a `log file parallel write`: si solo sube el primero, CPU, planificación o exceso de confirmaciones. d) `pg_stat_wal` o `pg_stat_io` según versión, espera `WALSync` y `pg_test_fsync`. e) Por ejemplo, p99 < 50 ms a carga punta, en el 99 % de las ventanas de 5 minutos, medido en la aplicación. |
