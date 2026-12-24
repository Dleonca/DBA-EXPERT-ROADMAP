# Examen diario — Semana 61, Día 4: Replicas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 61, Día 4: *Replicas*), `FUNDAMENTALS/S61D4_REPLICAS.md`.
- **Motores involucrados:** PostgreSQL, Aurora PostgreSQL y Oracle Database en AWS.
- **Temas incluidos (nivel de elección y operación):**
  - Standby, réplica de lectura y réplica Aurora.
  - Retraso y lecturas antiguas.
  - Promoción y cambio de región.
  - Conflictos entre consultas y limpieza.
  - Replicación lógica y Blue/Green.
  - Oracle y licencias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Alarmas y supervisión completa → Semana 61, Día 5.
  - Redes y DNS en profundidad → Semana 62; migraciones → Semana 64; varias regiones y consenso → Semana 68.
  - Replicación física y lógica (Semanas 44 y 45), Data Guard (Semanas 47 y 48), RPO y RTO (Semana 51) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un standby Multi-AZ y una réplica de lectura?

2. ¿Por qué el RPO de una réplica asíncrona depende del retraso?

3. ¿Qué ocurre al promover una réplica y por qué es irreversible?

4. ¿Por qué el retraso en Aurora es de milisegundos?

5. ¿Por qué una réplica nueva puede ir lenta al principio?

6. ¿Qué ventajas tiene una réplica en cascada?

7. ¿Qué ganas y qué pagas con `hot_standby_feedback`?

8. ¿Por qué un slot sin consumidor es peligroso?

9. ¿Qué licencia necesita una réplica Oracle abierta para lectura?

---

## Sección práctica

**Ejercicio 1. Elegir la opción.** Justifica cada elección:

a) Conmutación automática en la misma región, sin pérdida ante el fallo del primario
b) Informes que cargan la CPU del primario
c) Recuperación regional en minutos, con pérdida de segundos
d) Recuperación regional en 12 horas, con poco presupuesto
e) Paso de PostgreSQL 13 a 17 con poca parada
f) Réplica Oracle solo para desastres, sin Active Data Guard

**Ejercicio 2. Analizar el retraso.** El primario genera 40 MB/s de WAL. La réplica aplica 25 MB/s durante 20 minutos.

a) ¿Cuánto WAL se acumula?
b) Después el primario baja a 5 MB/s y la réplica mantiene 25 MB/s. ¿Cuánto tarda en ponerse al día?
c) Un cliente guarda un pedido y no lo ve en la siguiente página. Explica y propón dos soluciones.
d) La métrica de tiempo crece de noche, pero no hay cambios pendientes. ¿Por qué?
e) ¿Qué dos medidas combinas para valorar el retraso?

**Ejercicio 3. Resolver conflictos.** Un informe de 50 minutos en la réplica termina con un error de conflicto con la recuperación.

a) Explica la causa.
b) Compara subir `max_standby_streaming_delay` y activar `hot_standby_feedback`.
c) Esa réplica también es la de desastres. ¿Qué problema aparece y qué propones?
d) `TransactionLogsDiskUsage` pasa de 10 a 280 GB. Escribe la consulta que identifica la causa.
e) El slot pertenece a una migración abandonada. ¿Qué haces antes de borrarlo?

**Ejercicio 4. Ejecutar un cambio de región.** La región principal no responde. La réplica de Fráncfort tenía 18 segundos de retraso.

a) Estima los datos perdidos.
b) Escribe los pasos ordenados, con la orden de promoción.
c) ¿Qué riesgo hay si la región original vuelve y acepta escrituras? ¿Cómo lo evitas?
d) ¿Por qué usas un nombre DNS propio?
e) ¿Qué falta por reconstruir después?
f) ¿Cómo pruebas todo esto sin afectar a producción?

**Ejercicio 5. Actualizar con replicación lógica.**

a) Escribe la publicación y la suscripción, sin contraseñas reales.
b) ¿Qué parámetro y qué reinicio necesitas en el origen?
c) Tras el corte, los `INSERT` fallan por clave duplicada. ¿Qué se olvidó?
d) Durante la sincronización alguien añade una columna en el origen. ¿Qué ocurre?
e) Escribe la secuencia de corte en cinco pasos.
f) ¿Qué automatiza Blue/Green y qué debes seguir comprobando?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Disponibilidad automática; lecturas o desastre con promoción manual. |
| T2 | Se pierde lo confirmado que aún no llegó. |
| T3 | Pasa a ser independiente: hay que crear otra réplica. |
| T4 | Comparte el volumen; solo actualiza su caché. |
| T5 | Carga los bloques desde S3 al leerlos. |
| T6 | Menos envío desde el primario y réplicas locales en otra región. |
| T7 | Menos cancelaciones; más filas muertas en el primario. |
| T8 | Retiene WAL hasta llenar el disco. |
| T9 | Active Data Guard. |
| P1 | a) Multi-AZ. b) Réplica dedicada. c) Global Database o réplica en otra región. d) Copias en otra región. e) Blue/Green o replicación lógica. f) Réplica montada. |
| P2 | a) 18 GB. b) 15 minutos. c) Réplica atrasada: leer del primario tras escribir o esperar. d) Mide desde el último cambio aplicado. e) Tiempo y bytes, con el ritmo de cambios. |
| P3 | a) El primario limpió filas que el informe necesita. b) Más retraso en la réplica; más filas muertas en el primario. c) Aumenta el RPO y el RTO: separar las réplicas. d) Slots, actividad y WAL retenido por `restart_lsn`. e) Confirmar dueño, uso y consecuencias. |
| P4 | a) Hasta unos 18 segundos de cambios. b) Declarar, aislar, promover, comprobar, redirigir y vigilar; `promote-read-replica`. c) Dos primarios: bloquear acceso y no reactivar sin reconciliar. d) Se redirige sin cambiar cada aplicación. e) Multi-AZ, copias, alertas y nueva réplica. f) Promover una réplica creada para la prueba. |
| P5 | a) Todas las tablas; conexión con marcador y TLS. b) `rds.logical_replication = 1`, reinicio y permisos. c) Las secuencias. d) El DDL no se replica: la suscripción puede fallar. e) Parar escrituras, igualar, secuencias, validar y redirigir. f) Copia, sincronización y cambio; compatibilidad, objetos no replicados y vuelta atrás. |
