# Examen diario — Semana 61, Día 2: Aurora PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 61, Día 2: *Aurora PostgreSQL*), `FUNDAMENTALS/S61D2_AURORA_POSTGRESQL.md`.
- **Motores involucrados:** Aurora PostgreSQL, comparado con PostgreSQL.
- **Temas incluidos (nivel de arquitectura y elección):**
  - Volumen compartido, seis copias y quórum.
  - Endpoints y reparto de lecturas.
  - Failover y prioridades.
  - Diferencias internas con PostgreSQL.
  - Clones, Serverless v2 y Global Database.
  - Coste de E/S.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Copias y PITR → Semana 61, Día 3; réplicas en detalle → Día 4; supervisión → Día 5.
  - Migración desde Oracle → Semana 64; sharding → Semana 67; quórum y consenso en teoría → Semana 68.
  - RDS (Semana 61, Día 1), WAL, checkpoints y replicación física se dan por conocidos.

---

## Sección teórica

1. ¿Qué comparten las instancias de un clúster Aurora?

2. ¿Qué significa que «el log es la base de datos»?

3. ¿Qué tolera un quórum de escritura de 4 sobre 6?

4. ¿Por qué añadir una réplica es rápido?

5. ¿Para qué sirve cada endpoint?

6. ¿Por qué la recuperación tras una caída es casi inmediata?

7. ¿Por qué `shared_buffers` es mucho mayor que en PostgreSQL?

8. ¿Qué diferencia hay entre un clon y restaurar una copia?

9. ¿Qué limita el mínimo de capacidad en Serverless v2?

---

## Sección práctica

**Ejercicio 1. Analizar fallos.** Hay dos copias de los datos en cada una de tres zonas. Indica si se puede escribir y leer:

a) Falla una copia
b) Falla una zona completa
c) Falla una zona y otra copia más
d) Falla el escritor, con dos réplicas activas
e) Falla la única instancia del clúster. ¿Se pierden datos? ¿Cuánto cambia el tiempo de recuperación?

**Ejercicio 2. Diseñar el clúster.** Un ERP tiene mucha escritura, lecturas de la web e informes pesados.

a) Dibuja las instancias y sus zonas.
b) Asigna un endpoint a cada carga.
c) ¿Qué prioridad de promoción pones a la instancia de informes y por qué?
d) ¿De qué tamaño debe ser la réplica candidata a escritora?
e) Una aplicación abre 200 conexiones al reader endpoint y casi todas van a una réplica. Explica.

**Ejercicio 3. Corregir a un DBA de PostgreSQL.** Responde a cada propuesta:

a) «Configuro `archive_command` hacia S3.»
b) «Bajo `shared_buffers` al 25 %.»
c) «Espacio los checkpoints para reducir escrituras completas de página.»
d) «Miro el retraso en `pg_stat_replication`.»
e) «Leo en la réplica justo después de escribir: el disco es el mismo.»
f) «Con seis copias ya no necesito copias de seguridad.»

**Ejercicio 4. Calcular el coste.** Usa estos precios ficticios:

| Concepto | Standard | I/O-Optimized |
|---|---|---|
| Instancias al mes | 2.000 | 2.600 |
| Almacenamiento al mes | 200 | 450 |
| E/S, por millón | 0,20 | 0 |

a) Calcula ambos costes con 6.000 millones de operaciones al mes.
b) Calcúlalos con 2.000 millones.
c) ¿Desde qué volumen conviene I/O-Optimized?
d) Una consulta lee la tabla entera cada minuto. ¿Qué haces antes de cambiar de modelo?
e) ¿Qué clústeres pondrías en Serverless v2 y cuáles no?

**Ejercicio 5. Operar y decidir.**

a) Necesitas probar una actualización mayor con datos reales. Describe el uso de un clon.
b) ¿Qué riesgo de datos tiene ese clon y qué controles pones?
c) Escribe la consulta que muestra el rol y el retraso de cada instancia.
d) Una región queda inaccesible. ¿Qué diferencia hay entre *switchover* y *failover* de Global Database?
e) Una base estable de 40 GB, con presupuesto ajustado, ¿necesita Aurora? Decide.
f) ¿Cómo medirías el tiempo de failover que percibe la aplicación?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El mismo volumen de almacenamiento. |
| T2 | La instancia envía registros y el almacenamiento forma las páginas. |
| T3 | Perder dos copias, incluida una zona. |
| T4 | No copia la base: usa el mismo volumen. |
| T5 | Escritor, lectores, grupo elegido o instancia concreta. |
| T6 | El almacenamiento ya aplica los registros. |
| T7 | No depende de la caché del sistema para sus datos. |
| T8 | Comparte páginas hasta que cambian; crea otro volumen. |
| T9 | Memoria, caché y conexiones disponibles. |
| P1 | a) Ambas. b) Ambas. c) Lectura sí, escritura no hasta reparar. d) Se promueve una réplica. e) No se pierden datos confirmados; tarda más al crear una instancia. |
| P2 | a) Escritor y réplica igual en otra zona; instancia de informes. b) Escritor, lector o personalizado, y personalizado para informes. c) La más baja: no debe recibir la carga principal. d) Igual que el escritor. e) Reparto por DNS y por conexión: revisar caché y pool. |
| P3 | a) No existe ese archivado: el servicio copia de forma continua. b) El valor alto es intencionado. c) No hay ese mecanismo tradicional. d) `aurora_replica_status()`. e) Su caché puede ir unos milisegundos por detrás. f) Un borrado llega a las seis copias. |
| P4 | a) Standard 3.400; Optimized 3.050. b) Standard 2.600; Optimized 3.050. c) Más de 4.250 millones. d) Revisar plan, índice y frecuencia. e) Carga variable o pruebas sí; carga alta y estable, normalmente no. |
| P5 | a) Clonar, actualizar, probar, medir y eliminar. b) Datos reales: accesos, red, enmascarado y caducidad. c) Identificador, rol y retraso desde `aurora_replica_status()`. d) Planificado sin pérdida; desastre con posible pérdida de segundos. e) Normalmente RDS es suficiente. f) Escrituras continuas, hora del último y primer éxito, y varias repeticiones. |
