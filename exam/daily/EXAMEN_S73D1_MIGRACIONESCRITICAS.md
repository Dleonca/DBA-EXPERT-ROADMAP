# Examen diario — Semana 73, Día 1: Migraciones críticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 73, Día 1: *Migraciones críticas*), `FUNDAMENTALS/S73D1_MIGRACIONES_CRITICAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de estrategia y planificación):**
  - Tipos de migración y criterios de éxito.
  - Parada tolerable y elección de estrategia.
  - Descubrimiento de dependencias.
  - Migraciones de Oracle a PostgreSQL.
  - Fases, roles, riesgos y ensayos.
  - Congelaciones, criterios de ir/no ir y cierre.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cero o mínima interrupción en detalle → Semana 73, Día 2; validación → Día 3; rollback → Día 4; cutover → Día 5.
  - Proyecto final → Semana 74 en adelante.
  - `pg_upgrade`, replicación lógica, Data Pump y migraciones de Oracle (Semana 64), gestión de cambios y SLO (Semana 71) y riesgos (Semana 72) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una migración homogénea y una heterogénea?

2. ¿Por qué «que funcione igual» no es un buen criterio de éxito?

3. ¿Qué incluye el tiempo real de parada, además de copiar los datos?

4. ¿Por qué conviene separar el traslado del cambio de versión?

5. ¿Por qué pasar de Oracle a PostgreSQL es también un proyecto de desarrollo?

6. ¿Qué diferencia hay entre una prueba técnica y un ensayo general?

7. ¿Para qué se congela el esquema durante la migración?

8. ¿Qué es el hipercuidado?

9. ¿Por qué no se retira el origen justo después del cambio?

---

## Sección práctica

**Ejercicio 1. Elegir estrategia.** Propón un método y explica la razón:

a) PostgreSQL 13 a 17, 100 GB, con un fin de semana libre
b) PostgreSQL 13 a 17, 4 TB, con segundos de parada
c) Oracle 19c a servidores nuevos, misma versión, con minutos de parada
d) Oracle a PostgreSQL, con parada muy corta
e) Una base interna de 5 GB que puede parar una noche

**Ejercicio 2. Descubrir dependencias.** Nadie sabe quién usa una base antigua.

a) Nombra cuatro fuentes de información en PostgreSQL.
b) Escribe una consulta que muestre base, usuario, aplicación y dirección de las sesiones de clientes.
c) ¿Durante cuánto tiempo recoges datos y por qué?
d) Nombra dos vistas de Oracle para enlaces y trabajos programados.
e) Aparece una conexión que nadie reconoce. ¿Qué haces?

**Ejercicio 3. Calcular el plan.** Hay que copiar 2.000.000 MB a una velocidad real de 250 MB/s. La ventana es de 4 horas. En el ensayo, el cambio completo duró 110 minutos y la vuelta atrás, 40.

a) ¿Cuánto tarda la copia, en horas?
b) ¿Conviene hacerla dentro de la ventana? Propón una alternativa.
c) Se exige que quede libre el 30 % de la ventana. ¿Se cumple con el cambio de 110 minutos?
d) ¿Cabe también la vuelta atrás?
e) ¿Qué puede hacer que el día real sea más lento que el ensayo?

**Ejercicio 4. Revisar diferencias entre motores.** Indica el problema y qué decides al pasar de Oracle a PostgreSQL:

a) Una columna `DATE` con hora
b) Textos vacíos
c) `NUMBER` sin precisión
d) Un paquete PL/SQL con variables globales
e) Una consulta con `ROWNUM` y *hints*

**Ejercicio 5. Dirigir el proyecto.**

a) Escribe tres criterios de éxito medibles para salir de una versión sin soporte.
b) Escribe cinco criterios de ir/no ir.
c) El ensayo general falló, pero dirección quiere mantener la fecha. ¿Qué respondes?
d) Desarrollo quiere añadir una columna una semana antes del cambio. ¿Qué haces?
e) Se propone cambiar motor, nube y arquitectura en la misma noche. Explica el riesgo y propón un orden.
f) Escribe la lista de cierre, desde el fin del hipercuidado hasta retirar el origen.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mismo motor; motores distintos, con conversión. |
| T2 | No se puede medir. |
| T3 | Parar escrituras, sincronizar, validar, redirigir y comprobar. |
| T4 | Menos riesgo y fallos más fáciles de localizar. |
| T5 | Hay que convertir y probar código y aplicación. |
| T6 | Comprueba el método; repite todo con personas, volumen y reloj. |
| T7 | Evitar que origen y destino se separen. |
| T8 | Vigilancia y apoyo reforzados tras el cambio. |
| T9 | Se pierde la vuelta atrás ante problemas tardíos. |
| P1 | a) Dump o `pg_upgrade` con copia. b) Replicación lógica. c) Data Guard y switchover. d) CDC con aplicación adaptada. e) Dump y restauración: lo más sencillo. |
| P2 | a) Sesiones, logs, roles, trabajos o estadísticas. b) `pg_stat_activity` filtrada por clientes. c) Varias semanas con cierre mensual. d) `DBA_DB_LINKS` y `DBA_SCHEDULER_JOBS`. e) Investigar origen y dueño antes de seguir. |
| P3 | a) Unas 2,2. b) Consume más de la mitad: copiar antes y sincronizar. c) Sí: queda más del 50 %. d) Sí: suman 150 minutos, con margen. e) Red, carga, volumen o decisiones humanas. |
| P4 | a) Usar `timestamp` para conservar la hora. b) Oracle los trata como `NULL`: fijar una regla. c) Elegir tipo según datos reales. d) Rediseñar estado y funciones. e) Reescribir y medir el plan. |
| P5 | a) Versión, latencia y fecha, por ejemplo. b) Datos, rendimiento, ensayo, vuelta atrás y operación. c) No cumple los criterios: corregir y repetir, o aceptación formal del riesgo. d) Aplazar o aplicarlo de forma coordinada en ambos. e) Demasiados fallos posibles: pasos separados y reversibles. f) Criterios verificados, aprobación, backup final, accesos, licencias e inventario. |
