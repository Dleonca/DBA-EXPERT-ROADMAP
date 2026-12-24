# Examen diario — Semana 73, Día 2: Cero o mínima interrupción

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 73, Día 2: *Cero o mínima interrupción*), `FUNDAMENTALS/S73D2_CERO_O_MINIMA_INTERRUPCION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y aplicación):**
  - Carga inicial, sincronización, convivencia y cambio.
  - Replicación física, lógica y CDC.
  - Qué determina la duración de la parada.
  - Redirección de conexiones.
  - Secuencias y objetos no replicados.
  - Azul/verde, escrituras duales y preparación de la aplicación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Validación de datos en detalle → Semana 73, Día 3; replicación inversa y rollback → Día 4; runbook de cutover → Día 5.
  - Proyecto final → Semana 74 en adelante.
  - PgBouncer (Semana 50), replicación lógica y herramientas de migración (Semana 64), réplicas y latencia (Semana 68), expandir/contraer (Semana 71) y migraciones críticas (Semana 73, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué fases se hacen con el servicio funcionando y cuál causa la parada?

2. ¿Qué diferencia hay entre replicación física y lógica al cambiar de versión mayor?

3. ¿Qué es CDC?

4. ¿Por qué la copia inicial debe empezar en un punto conocido?

5. ¿Por qué hay que bloquear las escrituras en el origen?

6. ¿Qué ocurre si se olvidan las secuencias?

7. ¿Qué riesgo tiene cambiar solo el DNS?

8. ¿Por qué las escrituras duales pueden dejar datos distintos?

9. ¿Cuándo es mejor aceptar una parada planificada?

---

## Sección práctica

**Ejercicio 1. Elegir el mecanismo.** Justifica:

a) PostgreSQL 14 a 17 con parada de segundos
b) Mover una base PostgreSQL a otro servidor, con la misma versión
c) Oracle a PostgreSQL con cambios continuos
d) Oracle 19c a otra plataforma compatible, misma versión
e) RDS a una versión mayor nueva, con herramientas del proveedor

**Ejercicio 2. Preparar la replicación lógica.** Origen PostgreSQL 14, destino PostgreSQL 17.

a) Escribe la publicación y la suscripción con copia inicial. No escribas contraseñas.
b) ¿Qué parámetro debe tener el origen?
c) Una tabla no tiene clave primaria. ¿Qué problema hay y qué haces?
d) Nombra cuatro cosas que no se copian solas.
e) Escribe una consulta para medir en el origen el retraso del slot.
f) El destino se para dos días. ¿Qué peligro corre el origen?

**Ejercicio 3. Medir la parada.** En el ensayo: pausar, 5 s; bloquear escrituras, 4 s; esperar el retraso, 6 s; comprobar, 40 s; redirigir, 5 s.

a) Calcula el total.
b) La aplicación espera como máximo 45 s. ¿Qué ocurrirá?
c) ¿Qué paso reduces primero y cómo?
d) Si ese paso baja a 15 s, ¿cuánto dura todo?
e) ¿Qué debe hacer la aplicación si aun así pierde la conexión?

**Ejercicio 4. Cambiar con PgBouncer.** Escribe en orden las acciones, desde la pausa hasta abrir el destino. Después responde:

a) ¿Qué hace `PAUSE` con las peticiones nuevas?
b) ¿Cómo evitas que alguien escriba directamente en el origen?
c) ¿Cuándo ajustas las secuencias?
d) ¿Cómo compruebas que las conexiones van al destino?
e) ¿Por qué `default_transaction_read_only` no basta como protección?

**Ejercicio 5. Resolver problemas.**

a) De noche el retraso es de 1 s, pero a mediodía llega a 20 minutos. ¿Qué haces antes de fijar la fecha?
b) Desarrollo cambia una tabla durante la convivencia. ¿En qué lado aplicas primero una columna nueva y por qué?
c) Tras el cambio, una aplicación sigue escribiendo en el origen. Explica el daño y la respuesta.
d) El destino va lento la primera mañana. Da dos causas y cómo prevenirlas.
e) Un sistema interno puede parar 2 horas y el equipo pide GoldenGate. ¿Qué recomiendas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Preparar, copiar, sincronizar y convivir; el cambio final. |
| T2 | La física exige la misma versión mayor; la lógica permite otra. |
| T3 | Captura y envío continuo de cambios. |
| T4 | No perder ni repetir cambios. |
| T5 | Lo que se escriba allí no llegará al destino. |
| T6 | Se repiten claves al insertar. |
| T7 | Algunos clientes guardan la dirección antigua. |
| T8 | Una escritura puede funcionar y la otra no. |
| T9 | Si la parada cuesta menos que la complejidad. |
| P1 | a) Replicación lógica. b) Replicación física. c) CDC y aplicación adaptada. d) Data Guard. e) Blue/Green, tras comprobar límites. |
| P2 | a) `CREATE PUBLICATION` y `CREATE SUBSCRIPTION ... copy_data = true`. b) `wal_level = logical`. c) Fallan modificaciones y borrados: clave o identidad de réplica. d) DDL, secuencias, roles, trabajos u objetos grandes. e) Diferencia entre LSN actual y confirmado. f) Disco lleno por WAL retenido. |
| P3 | a) 60 s. b) Habrá errores por tiempo de espera. c) Comprobaciones: moverlas a la convivencia. d) 35 s. e) Reintentar con espera y sin duplicar operaciones. |
| P4 | Pausar, bloquear origen, retraso cero, secuencias, comprobar, cambiar destino, recargar y reanudar. a) Las retiene. b) Quitar permisos o cerrar red y sesiones. c) Sin escrituras y antes de abrir. d) `SHOW SERVERS` y sesiones en ambos lados. e) El cliente puede cambiarlo en su sesión. |
| P5 | a) Buscar la causa, acelerar y medir picos; elegir baja actividad. b) Destino, para que acepte los cambios nuevos. c) Datos separados: cortar, identificar y reconciliar. d) Caché fría o sin estadísticas: preparar y analizar. e) Ventana planificada: más sencilla y barata. |
