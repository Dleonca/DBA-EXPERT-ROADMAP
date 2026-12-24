# Examen diario — Semana 38, Día 3: Pruebas de carga

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 38, Día 3: *Pruebas de carga*), `FUNDAMENTALS/S38D3_PRUEBAS_CARGA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de planificación profesional):**
  - Tipos de prueba de carga.
  - Caracterización de la carga real y modelo de carga.
  - Modelos abierto y cerrado; tiempo de reflexión.
  - Construcción de la carga sintética y enmascaramiento.
  - Captura y reproducción: Database Replay, SPA y registros.
  - Monitorización y criterios de aceptación.
  - Diferencias entre la prueba y la producción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Teoría de latencia y colas → Semana 38, Día 4; almacenamiento → Día 5; pruebas de estrés → Día 6 (no se evalúa).
  - Dimensionamiento → Semana 39; plataformas de monitorización → Semana 60; migraciones → Semana 64.
  - `pgbench` (Semana 38, Día 1) y diseño experimental (Día 2) se dan por conocidos.

---

## Sección teórica

1. Diferencia las pruebas nominal, de pico, escalonada, de resistencia y de ráfaga por la pregunta que responden.

2. ¿Qué debe contener un modelo de carga?

3. ¿Por qué el modelo cerrado puede ocultar la saturación?

4. ¿Qué representa el tiempo de reflexión y qué ocurre si se omite?

5. ¿Por qué no se deben usar siempre los mismos parámetros?

6. ¿Qué condiciones debe cumplir el enmascaramiento para que la prueba siga siendo válida?

7. ¿Qué diferencia hay entre Database Replay y SQL Performance Analyzer?

8. ¿Qué aportan, respectivamente, las pruebas a nivel de aplicación y a nivel de base de datos?

9. ¿Por qué los criterios de aceptación deben ser numéricos y previos?

---

## Sección práctica

**Ejercicio 1. Usuarios y ritmo.** Usa `usuarios = ritmo × (respuesta + reflexión)`.

a) 3.000 usuarios, 0,2 s de respuesta y 5,8 s de reflexión. ¿Qué ritmo generan?
b) ¿Qué ritmo intentarían generar sin reflexión?
c) ¿Cuántos usuarios hacen falta para 1.500 peticiones por segundo con 0,2 s y 3,8 s?
d) La respuesta sube a 4 s por saturación en el caso a). ¿Qué ritmo queda? ¿Qué riesgo de interpretación hay?
e) ¿Qué modelo usarías para una web pública?

**Ejercicio 2. Construir el modelo.** Tienes dos semanas de `pg_stat_statements` y acceso a la aplicación.

a) ¿Cómo seleccionas las sentencias que hay que incluir?
b) ¿Cómo pasas de sentencias a transacciones de negocio?
c) ¿Cómo obtienes el ritmo punta si `pg_stat_statements` es acumulativo?
d) ¿De dónde sacas la distribución de los parámetros?
e) ¿Qué procesos de fondo incluyes?
f) Indica las fuentes equivalentes en Oracle.

**Ejercicio 3. Interpretar una prueba escalonada.** Objetivos: p99 inferior a 400 ms y errores por debajo del 0,1 %. La punta prevista es de 3.200 tps.

| tps | p99 | Errores | CPU |
| --- | --- | --- | --- |
| 1.000 | 90 ms | 0 % | 18 % |
| 2.000 | 95 ms | 0 % | 33 % |
| 3.000 | 120 ms | 0 % | 48 % |
| 4.000 | 310 ms | 0,05 % | 55 % |
| 5.000 | 2.400 ms | 2,1 % | 57 % |

a) ¿Cuál es la capacidad demostrada y el margen sobre la punta?
b) ¿Es la CPU el límite? Justifícalo.
c) ¿Qué observarías en el escalón de 5.000 para encontrar la causa?
d) ¿Qué escalones añadirías?
e) ¿Qué pruebas faltan antes de aprobar el lanzamiento?

**Ejercicio 4. La prueba pasó, pero producción falló.** Una prueba de 15 minutos fue satisfactoria. En producción, el p99 se multiplicó por diez. En la prueba: datos al 10 %, 500 claves fijas, sin réplica síncrona, sin copias, 2.000 usuarios sin reflexión y generador en el mismo centro.

a) Explica el efecto de cada diferencia.
b) ¿Cuáles hacen la prueba más fácil y cuáles más difícil?
c) ¿Por qué pueden cambiar los planes con el 10 % de los datos?
d) Ordena las correcciones por prioridad.
e) ¿Qué problema solo habría mostrado una prueba de resistencia?

**Ejercicio 5. Elegir la estrategia.** Propón herramienta y procedimiento:

a) Oracle: comprobar que un cambio de versión no provoca regresiones en 4.000 sentencias.
b) Oracle: reproducir el cierre de mes con su concurrencia real en un servidor nuevo.
c) PostgreSQL: reproducir una hora de carga real. ¿Qué coste tiene la captura?
d) Una aplicación lenta cuya base está casi ociosa.
e) Escribe cinco criterios de aceptación para un alta de pedidos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Condiciones normales, peor momento previsto, inicio de la degradación, efectos del tiempo y respuesta y recuperación ante saltos. |
| T2 | Transacciones y mezcla, ritmo y variación, concurrencia, distribución de claves y procesos por lotes. |
| T3 | Si el sistema se ralentiza, llegan menos peticiones. |
| T4 | La pausa del usuario; sin ella, cada usuario virtual genera mucha más carga. |
| T5 | Se mediría la caché y no la distribución real de accesos y contención. |
| T6 | Irreversible y conservando distribución, tamaños y relaciones. |
| T7 | Reproduce la carga completa con concurrencia; compara sentencia a sentencia antes y después. |
| T8 | Detecta problemas de aplicación, pool y red; aísla el motor e itera rápido. |
| T9 | Permiten una decisión objetiva. |
| P1 | a) 500 por segundo. b) 15.000. c) 6.000. d) ≈ 306: la carga cae sola y parece que el sistema aguanta. e) Abierto. |
| P2 | a) Las que concentran la mayor parte del tiempo y las críticas. b) Registros de aplicación, `application_name`, código y secuencia de llamadas. c) Instantáneas periódicas y diferencias. d) Registros con parámetros o análisis de los datos. e) Autovacuum, copias, réplicas, estadísticas y lotes. f) AWR, ASH, `MODULE` y `ACTION`, enlaces capturados. |
| P3 | a) 4.000 tps; 25 %. b) No: 57 % con latencia disparada; hay otro recurso o bloqueos. c) Esperas, bloqueos, pool, E/S y errores. d) 4.250, 4.500 y 4.750. e) Resistencia, ráfaga, pico con procesos por lotes y repetición. |
| P4 | a) Todo en caché y planes distintos, sin latencia de confirmación remota, sin competencia de copias, más ritmo por usuario y sin red. b) Más difícil, la falta de reflexión; las demás, más fácil. c) Con pocos bloques, un recorrido completo parece barato. d) Datos y claves, réplica y procesos de fondo, modelo de carga, red y duración. e) Hinchazón, fugas, crecimiento y autovacuum de tablas grandes. |
| P5 | a) SQL Performance Analyzer con un conjunto de ajuste. b) Database Replay: captura, proceso, restauración al punto inicial y clientes de reproducción. c) Registro de todas las sentencias y herramienta como `pgreplay`; volumen de log y E/S notables: captura breve. d) Prueba de aplicación: pool, ORM, muchas llamadas. e) Percentiles a carga punta, errores, recursos, estabilidad y recuperación, con cifras. |
