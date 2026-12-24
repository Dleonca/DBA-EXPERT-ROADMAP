# Examen diario — Semana 66, Día 2: OLAP

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 66, Día 2: *OLAP*), `FUNDAMENTALS/S66D2_OLAP.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de aplicación y elección):**
  - OLTP frente a OLAP.
  - Subtotales y funciones de ventana.
  - Almacenamiento por filas y por columnas.
  - Paralelismo, memoria y particiones.
  - Vistas materializadas.
  - Índices analíticos y cargas mixtas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Data Warehouse y cargas → Semana 66, Día 3; Data Marts → Día 4; hechos y dimensiones en detalle → Día 5.
  - Particionamiento distribuido y sharding → Semana 67; extensiones → Semana 69.
  - Funciones de ventana básicas, planes, particionado, memoria (Semana 39) y OLTP (Semana 66, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué una misma base puede ir bien en OLTP y mal en OLAP?

2. ¿Qué significan *drill-down*, *roll-up* y *slice*?

3. ¿Por qué el formato por columnas acelera una suma?

4. ¿Qué desventaja tiene ese formato con actualizaciones pequeñas?

5. ¿Qué es la poda de particiones?

6. ¿Cuándo funciona bien un índice BRIN?

7. ¿Por qué no se usan índices bitmap de Oracle en tablas con muchas escrituras?

8. ¿Qué diferencia hay entre las vistas materializadas de PostgreSQL y de Oracle?

9. ¿Qué es HTAP?

---

## Sección práctica

**Ejercicio 1. Escribir consultas.** La tabla `ventas_mes(mes, region, ventas)` tiene una fila por mes y región.

a) Ventas por año y región, con subtotal anual y total general, en PostgreSQL.
b) ¿Cómo distingues un subtotal de una región sin nombre?
c) Ventas de cada región frente al mismo mes del año anterior.
d) Media móvil de 3 meses por región.
e) A una región le falta un mes. ¿Qué error produce `LAG(ventas, 12)` y cómo lo evitas?

**Ejercicio 2. Calcular la lectura.** Una tabla tiene 1.000 millones de filas de 200 bytes. La columna `importe` ocupa 8 bytes. El disco lee 1 GB/s. Usa 1 GB = 1.000 millones de bytes.

a) ¿Cuántos GB se leen por filas y cuánto tarda?
b) ¿Cuántos por columnas, sin compresión? ¿Y con compresión de 4 a 1?
c) La tabla por filas tiene 36 particiones mensuales iguales. ¿Cuánto se lee para un solo mes?
d) La consulta filtra con `to_char(fecha, 'YYYY-MM') = '2026-12'`. ¿Qué ocurre con la poda? Corrígela.
e) ¿Qué combinación usarías para una tabla de 20 TB?

**Ejercicio 3. Ajustar recursos.** El rol `analista` tiene `work_mem = 256MB`. Una consulta usa 8 procesos auxiliares y el líder, con 2 operaciones de memoria cada uno.

a) Calcula la memoria máxima aproximada de la consulta.
b) ¿Y con 10 consultas iguales?
c) ¿Por qué no se pone ese valor para todos los usuarios?
d) Escribe tres límites para el rol `analista`.
e) ¿Cómo sabes si una consulta usó disco por falta de memoria?

**Ejercicio 4. Elegir la técnica.** Justifica:

a) Un cuadro de mando repite la misma suma mensual 5.000 veces al día en PostgreSQL
b) Lo mismo en Oracle, sin poder cambiar las consultas
c) Tabla PostgreSQL de solo inserción, ordenada por fecha
d) Tabla Oracle de hechos con filtros por región, categoría y canal, cargada de noche
e) Informes sobre datos del momento en un OLTP Oracle con licencia adicional

**Ejercicio 5. Resolver una carga mixta.** Los informes se ejecutan en el primario PostgreSQL y duplican la latencia de los pedidos.

a) ¿Qué recursos comparten ambas cargas?
b) Propón una medida para hoy y otra definitiva.
c) Se mueven a una réplica y algunas consultas se cancelan. ¿Por qué? Da dos opciones y su coste.
d) El plan estima 100 filas y aparecen 4 millones. ¿Qué haces?
e) La vista materializada se refresca cada noche. ¿Qué debe saber el usuario?
f) ¿Cuándo propondrías un motor analítico separado?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Pocas filas por clave frente a recorrer millones. |
| T2 | Bajar de nivel, subir y filtrar por una dimensión. |
| T3 | Lee solo la columna, comprimida y en bloque. |
| T4 | Una fila afecta a muchas zonas: se carga por lotes. |
| T5 | Leer solo las particiones que pueden cumplir el filtro. |
| T6 | Si el valor sigue el orden físico. |
| T7 | Un cambio bloquea muchas filas. |
| T8 | Refresco completo y uso explícito; incremental y reescritura posible. |
| T9 | Transacciones y análisis sobre el mismo sistema. |
| P1 | a) `ROLLUP` por año y región. b) `GROUPING()`. c) `LAG` por región y mes. d) Ventana de dos filas previas y la actual. e) Compara otro mes: completar calendario o unir por fecha. |
| P2 | a) 200 GB; 200 segundos. b) 8 GB; 2 GB. c) Unos 5,6 GB. d) No poda: usar rango de fechas. e) Particiones, columnas, compresión y agregados. |
| P3 | a) Unos 4,6 GB. b) Unos 46 GB. c) Podría agotar la memoria. d) Memoria, paralelismo y tiempo máximo. e) Plan con lectura temporal o `log_temp_files`. |
| P4 | a) Vista materializada o tabla de agregados. b) Vista con reescritura. c) BRIN y particiones. d) Bitmap y transformación en estrella. e) Database In-Memory. |
| P5 | a) CPU, memoria, disco y caché. b) Límites u horario; réplica o sistema separado. c) Conflicto con la aplicación de cambios: esperar causa retraso; avisar al primario causa crecimiento. d) Estadísticas, también extendidas. e) Hasta qué fecha llegan los datos. f) Volumen, concurrencia o tiempos que ya no se alcanzan. |
