# Examen diario — Semana 69, Día 4: FDW

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 69, Día 4: *FDW*), `FUNDAMENTALS/S69D4_FDW.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Servidor, mapeo de usuario y tabla externa.
  - Delegación de trabajo al servidor remoto.
  - Estimaciones, conexiones y lotes.
  - Transacciones entre servidores.
  - Seguridad.
  - Database links de Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Archivos y almacenamiento de objetos → Semana 69, Día 5.
  - Incidentes → Semana 70; documentación y capacidad → Semana 71; auditorías → Semana 72.
  - Planes, replicación lógica (Semana 45), pools (Semana 50), TLS (Semana 65), transacciones distribuidas (Semana 67), latencia (Semana 68) y extensiones (Semana 69, Día 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es un FDW?

2. ¿Qué función tienen el servidor, el mapeo de usuario y la tabla externa?

3. ¿Qué significa delegar trabajo y por qué es tan importante?

4. ¿Qué puede impedir que un filtro se delegue?

5. ¿Qué hace `use_remote_estimate` y qué cuesta?

6. ¿Quién actualiza las estadísticas de una tabla externa?

7. ¿Es atómica una escritura en dos servidores con `postgres_fdw`?

8. ¿Qué diferencia hay entre `postgres_fdw` y `dblink`?

9. ¿Qué ventaja transaccional tienen los database links entre bases Oracle?

---

## Sección práctica

**Ejercicio 1. Configurar el acceso.** La base `erp` debe leer `facturas` de la base remota `fact`.

a) Escribe la extensión y el servidor, con TLS verificado.
b) Escribe el mapeo para `rol_informes`.
c) Importa solo la tabla necesaria en un esquema propio.
d) ¿Qué permisos debe tener el usuario remoto?
e) ¿Qué ejecutas después para tener estadísticas y cómo lo mantienes?

**Ejercicio 2. Analizar la delegación.** `facturas` tiene 20 millones de filas remotas. Indica qué viaja por la red:

a) `WHERE fecha >= DATE '2026-12-01'`
b) `WHERE mi_funcion(fecha) = 12`
c) `SELECT cliente_id, sum(total) ... GROUP BY cliente_id`, todo delegable
d) Unión de `facturas` con otra tabla externa del mismo servidor
e) Unión de `facturas` con una tabla de otro servidor
f) ¿Qué orden muestra la consulta remota?

**Ejercicio 3. Calcular viajes.** La ida y vuelta es de 5 ms.

a) Un *nested loop* hace una consulta remota por cada una de 4.000 filas locales. ¿Cuánto tarda solo la red, con un viaje por fila?
b) Propón dos formas de evitarlo.
c) Se leen 1.000.000 de filas con `fetch_size` 100. ¿Cuántos lotes son?
d) ¿Y con 10.000? ¿Qué coste puede tener subirlo?
e) ¿Qué opción reduce los viajes al insertar?

**Ejercicio 4. Escribir en dos sistemas.** Una transacción guarda un pedido local y una factura remota.

a) ¿Qué puede ocurrir si falla justo entre las dos confirmaciones?
b) ¿Cómo lo detectas después?
c) Propón un diseño más seguro.
d) ¿Cambia tu respuesta si las dos bases son Oracle?
e) El servidor remoto se detiene. ¿Qué pasa con la venta? ¿Es aceptable?

**Ejercicio 5. Resolver situaciones.**

a) Un mapeo para `PUBLIC` usa un usuario remoto administrador. Explica el riesgo y corrige.
b) El remoto se queda sin conexiones al crecer el número de sesiones locales. Explica y propón.
c) Una consulta estima 1.000 filas remotas y llegan 6 millones. ¿Qué revisas?
d) Un panel consulta la tabla externa cada 5 segundos. Propón una alternativa.
e) Escribe en Oracle un enlace y una consulta que lo use.
f) Un equipo quiere que 12 aplicaciones lean directamente su base mediante FDW. ¿Qué problema a largo plazo ves?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Conector para consultar datos externos como tablas. |
| T2 | Destino; credenciales; columnas y objeto remoto. |
| T3 | El remoto filtra o agrupa y envía menos filas. |
| T4 | Funciones propias, colaciones o tipos no seguros. |
| T5 | Pregunta al remoto; planifica más lento. |
| T6 | Un `ANALYZE` programado, no autovacuum. |
| T7 | No: se confirma por separado. |
| T8 | Tablas integradas en el plan; SQL enviado como texto. |
| T9 | Confirmación coordinada en dos fases. |
| P1 | a) `CREATE EXTENSION` y `CREATE SERVER` con `verify-full`. b) `CREATE USER MAPPING`. c) `IMPORT FOREIGN SCHEMA ... LIMIT TO`. d) Solo lectura de esa tabla. e) `ANALYZE` y tarea programada. |
| P2 | a) Solo las filas del filtro. b) Todas las filas. c) Un resultado por cliente. d) Solo el resultado, si la condición es delegable. e) Filas de ambos. f) `EXPLAIN (VERBOSE)`. |
| P3 | a) 20 segundos. b) Mejor estimación, traer un conjunto o copiar datos. c) 10.000. d) 100; más memoria por lote. e) `batch_size`. |
| P4 | a) Queda una y falta la otra. b) Conciliación con identificador común. c) Confirmar local con outbox y envío repetible. d) Sí, hay dos fases, con posible duda y espera. e) Falla o espera: desacoplar. |
| P5 | a) Todos usan sus permisos: mapeo por rol y mínimo acceso. b) Una conexión por sesión y mapeo: pool y límites. c) `ANALYZE`, estimación remota y filtros. d) Réplica lógica o vista materializada. e) `CREATE DATABASE LINK` y `tabla@enlace`. f) Dependencia de su esquema: API, eventos o vistas acordadas. |
