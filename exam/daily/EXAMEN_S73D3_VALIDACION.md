# Examen diario — Semana 73, Día 3: Validación

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 73, Día 3: *Validación*), `FUNDAMENTALS/S73D3_VALIDACION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño de pruebas y análisis):**
  - Niveles de validación.
  - Recuentos, agregados, hashes y comparación por filas.
  - Normalización entre motores.
  - Validación continua, durante el cambio y posterior.
  - Rendimiento, operación y negocio.
  - Gestión de diferencias y criterios de aceptación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Rollback → Semana 73, Día 4; cutover → Día 5; migración simulada → Día 6 (no se evalúa).
  - Proyecto final → Semana 74 en adelante.
  - `pg_stat_statements`, planes, backups y pruebas de restauración (Semana 52), evidencias de auditoría (Semana 72) y migraciones con mínima interrupción (Semana 73, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué no basta con contar filas?

2. ¿Qué diferencia hay entre un hash por tabla y uno por bloques?

3. ¿Qué significa normalizar los datos antes de compararlos?

4. ¿Por qué el orden de las filas puede cambiar un hash?

5. ¿Qué es un falso positivo durante la replicación?

6. ¿Por qué se valida antes del cambio y no solo al final?

7. ¿Qué es una prueba en paralelo?

8. ¿Por qué hay que probar también los backups del destino?

9. ¿Por qué corregir solo los datos no resuelve el problema?

---

## Sección práctica

**Ejercicio 1. Elegir la técnica.** Justifica:

a) Una tabla de pagos con 300 millones de filas
b) Una tabla de 12 provincias
c) Una tabla de registros temporales
d) Una función de cálculo de impuestos convertida de PL/SQL
e) El saldo total por mes que usa finanzas

**Ejercicio 2. Escribir controles en PostgreSQL.** Tabla `pagos (pago_id, cliente_id, fecha, importe, estado)`.

a) Escribe una consulta con recuento, suma de importe, primera y última fecha, y número de estados nulos.
b) ¿Qué error seguiría sin verse?
c) Con bloques de 100.000 claves, ¿en qué bloque está el pago 523.417?
d) El bloque 5 es distinto. ¿Cómo encuentras las filas?
e) ¿Cómo comparas mientras siguen llegando cambios?

**Ejercicio 3. Comparar Oracle y PostgreSQL.** Indica por qué el hash puede ser distinto y cómo lo normalizas:

a) `1.5` y `1.50`
b) Fechas en zonas horarias distintas
c) Texto vacío y `NULL`
d) Un `CHAR(10)` con espacios finales
e) Una fila con valores nulos en mitad del texto que se compara. ¿Por qué hay que representar siempre el nulo?

**Ejercicio 4. Validar el rendimiento.** El límite acordado es un 10 % más lento que el origen.

a) Una consulta pasa de 800 a 1.040 ms. Calcula el cambio. ¿Se acepta?
b) ¿Qué dos cosas compruebas antes de culpar al motor?
c) El plan cambió de *hash join* a *nested loop*. ¿Qué investigas?
d) Un proceso nocturno pasa de 42 a 45 minutos. Calcula el cambio y decide.
e) ¿Por qué no sirve probar con el destino recién arrancado y sin estadísticas?

**Ejercicio 5. Tomar decisiones.**

a) Hay 14 diferencias en 80 millones de filas. Alguien dice que son pocas. ¿Qué respondes?
b) Escribe el registro de una diferencia, con al menos seis campos.
c) Se excluyó una tabla del plan y nadie recuerda por qué. ¿Qué haces?
d) Escribe cinco criterios para aceptar la migración.
e) Todo coincide, pero no se ha probado un failover en el destino. ¿Está listo?
f) ¿Qué pruebas guardas y por qué?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No detecta valores cambiados ni errores que se compensan. |
| T2 | Solo indica diferencia; ayuda a localizarla. |
| T3 | Escribir los mismos valores de la misma forma. |
| T4 | Depende de cómo se combinan: ordenar o usar suma. |
| T5 | Una diferencia temporal por cambios que aún no llegaron. |
| T6 | Queda tiempo para corregir. |
| T7 | Ejecutar el mismo proceso en ambos y comparar. |
| T8 | El destino debe poder recuperarse desde el primer día. |
| T9 | El fallo volverá si no cambia el proceso. |
| P1 | a) Agregados y hash por bloques. b) Comparación completa. c) Exclusión justificada o recuento. d) Pruebas con las mismas entradas y casos límite. e) Informe comparado y aprobado por finanzas. |
| P2 | a) `count`, `sum`, `min`, `max` y filtro de nulos. b) Cambios en textos, clientes o errores compensados. c) 5. d) Subdividir o comparar por clave. e) Repetir los bloques distintos o usar un punto consistente. |
| P3 | a) Formato con decimales fijos. b) UTC y misma precisión. c) Regla única para vacío y nulo. d) Recorte acordado. e) Si se omite, cambian posiciones o dos filas distintas parecen iguales. |
| P4 | a) +30 %: no. b) Estadísticas, caché, carga o configuración. c) Estimaciones, estadísticas e índices. d) Cerca de +7 %: aceptable si cabe en su ventana. e) No representa el uso real. |
| P5 | a) Pueden ser un error repetido: analizar todas. b) Tabla, clave, columna, dos valores, hora, causa y estado. c) Incluirla o justificarla con su dueño. d) Datos, estructura, código, negocio, rendimiento y operación. e) No: falta validar la operación. f) Consultas, resultados, fechas y aprobaciones, para demostrar y repetir. |
