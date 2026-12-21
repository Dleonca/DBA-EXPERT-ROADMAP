# Examen diario — Semana 3, Día 1: Arquitectura de PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 3, Día 1: *PostgreSQL arquitectura*), `FUNDAMENTALS/S3D1_PostgreSQL_Arquitectura.md`.
- **Motores involucrados:** PostgreSQL. Oracle Database aparece solo como advertencia de que no deben trasladarse sus términos a PostgreSQL.
- **Temas incluidos (nivel conceptual y de arquitectura general):**
  - Cluster, instancia, base de datos, esquema y tablespace en PostgreSQL.
  - Proceso frente a sesión; modelo de un proceso backend por conexión.
  - El proceso principal (postmaster) y los procesos auxiliares (checkpointer, background writer, WAL writer, autovacuum, archiver, WAL sender y receiver, startup).
  - Memoria compartida (`shared_buffers`, WAL buffers) frente a memoria privada (`work_mem`, `maintenance_work_mem`, `temp_buffers`).
  - El directorio de datos (`PGDATA`) y sus subdirectorios principales.
  - Secuencias de inicio, conexión y procesamiento de una consulta; lectura mediante buffers.
  - Escritura, `COMMIT` y WAL; checkpoints y recuperación tras una caída.
  - MVCC y la necesidad de `VACUUM`, a nivel introductorio.
  - Las consideraciones técnicas del material: el cluster no es alta disponibilidad, WAL y réplica no son backup, no manipular `PGDATA`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arquitectura de Oracle → Semana 3, Día 2.
  - Instancia frente a base de datos como comparación entre motores → Semana 3, Día 3.
  - Procesos y memoria frente al sistema operativo (HugePages, NUMA, IPC) → Semana 3, Día 4.
  - Comparación de motores → Semana 3, Día 5.
  - Transacciones, aislamiento, MVCC en profundidad y locks → Semana 11 (Mes 3).
  - Estadísticas y planes de ejecución (`EXPLAIN`) → Semana 13; Semana 36.
  - `initdb`, `pg_ctl` y directorios en la práctica → Semana 14.
  - Parámetros de memoria y conexiones (ajuste) → Semana 15.
  - `pg_hba.conf` y autenticación → Semana 16.
  - Páginas, tuplas, vacuum y autovacuum → Semana 17; Semanas 28 y 30.
  - Catálogos y vistas de estadísticas → Semana 22.
  - Internals: buffer manager y memory contexts → Semana 27; WAL, checkpoints y archivado → Semana 29.
  - Backups y PITR → Semanas 40 y 41; replicación → Semanas 44 y 45; PgBouncer → Semana 50.
  - No se pide ejecutar comandos ni modificar parámetros.

---

## Sección teórica

1. En PostgreSQL, ¿qué significa *cluster de bases de datos*? ¿Por qué el material insiste en que no debe confundirse con un clúster de alta disponibilidad?

2. Explica la diferencia entre **instancia**, **base de datos** y **esquema** en PostgreSQL. ¿Qué implica que una conexión se establezca a una base de datos concreta y no pueda cambiarse con `USE`?

3. Describe el modelo de **un proceso backend por conexión**. ¿Qué ventaja aporta y qué implicación tiene para `max_connections`?

4. Enumera las responsabilidades del proceso principal (postmaster) y explica por qué se le considera el supervisor del cluster.

5. Explica la diferencia entre el **background writer** y el **checkpointer**. ¿Por qué uno no sustituye al otro?

6. Compara la memoria compartida y la memoria privada de PostgreSQL. ¿Por qué `shared_buffers` no es toda la caché disponible para los datos?

7. ¿Por qué `work_mem` no es un límite global por sesión? Explica el riesgo de configurarlo demasiado alto.

8. Explica la regla central del **Write-Ahead Logging** y por qué permite confirmar una transacción sin escribir de inmediato todas las páginas de datos modificadas.

9. ¿Por qué MVCC necesita mantenimiento? Explica qué hace `VACUUM` normal, en qué se diferencia de `VACUUM FULL` y por qué el vacuum normal no suele reducir el tamaño de los archivos.

---

## Sección práctica

**Ejercicio 1. Clasificar componentes.** Clasifica cada elemento como *proceso*, *estructura de memoria compartida*, *memoria privada*, *directorio o archivo* o *concepto lógico*, y explica en una línea su función:

a) `shared_buffers`
b) `pg_wal/`
c) Autovacuum launcher
d) `work_mem`
e) Esquema `public`
f) `base/<OID>/`
g) WAL buffers
h) WAL sender
i) `global/`
j) `temp_buffers`

**Ejercicio 2. Recorrido de una consulta.** Una aplicación ejecuta:

```sql
SELECT nombre, apellido FROM public.personas WHERE id = 25;
```

a) Describe, en orden, las fases por las que pasa la sentencia dentro del backend.
b) Explica qué ocurre si la página necesaria ya está en `shared_buffers` y qué ocurre si no lo está.
c) Existe un índice sobre `id`. ¿Está obligado el optimizador a usarlo? Justifica tu respuesta.
*(Ejemplo ilustrativo del material; no se pide ejecutarlo.)*

**Ejercicio 3. Escritura y confirmación.** Una transacción actualiza 50 filas y ejecuta `COMMIT`.

a) Describe la secuencia conceptual desde la modificación hasta la confirmación al cliente.
b) ¿En qué momento pueden escribirse las páginas sucias en los archivos de datos y qué procesos pueden hacerlo?
c) Si el servidor cae justo después de confirmar, explica cómo se recuperan los cambios al arrancar.
d) Explica qué compromiso se asume al reducir la espera de `synchronous_commit`.

**Ejercicio 4. Diagnóstico de situaciones.** Para cada situación, explica la causa probable según el material y qué debería hacer o evitar el DBA:

a) Un desarrollador propone elevar `max_connections` de 100 a 2.000 para soportar más usuarios.
b) Un administrador, con el disco lleno, quiere borrar archivos antiguos de `pg_wal/` manualmente.
c) Tras eliminar el 60 % de las filas de una tabla y ejecutar `VACUUM`, el tamaño del archivo en disco no disminuye.
d) Una consulta tarda distinto la primera vez que se ejecuta y las siguientes.

**Ejercicio 5. Creencias erróneas.** Explica por qué cada afirmación es incorrecta:

a) "Tenemos un cluster PostgreSQL, así que ya tenemos alta disponibilidad."
b) "Como guardamos todos los WAL, no necesitamos backups."
c) "La réplica en otro centro de datos es nuestro backup."
d) "Checkpoints más frecuentes siempre son mejores porque reducen el tiempo de recuperación."
e) "PostgreSQL tiene SGA y PGA como Oracle, solo que con otro nombre."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Conjunto de bases de datos administradas por una instancia en un mismo directorio de datos. La alta disponibilidad requiere primario, standby, replicación y failover. |
| T2 | Instancia = servidor en ejecución con procesos y memoria; base de datos = unidad lógica del cluster; esquema = espacio de nombres dentro de la base. Para cambiar de base de datos hay que abrir una nueva conexión. |
| T3 | Cada conexión tiene un backend dedicado, lo que da aislamiento, pero consume memoria y recursos por conexión. `max_connections` no debe elevarse sin analizar la memoria y considerar el pooling. |
| T4 | Inicializa la memoria compartida, lee la configuración, escucha conexiones, crea backends, lanza y supervisa los auxiliares, gestiona el apagado y los fallos. |
| T5 | El background writer escribe gradualmente para mantener buffers limpios. El checkpointer garantiza que las páginas del checkpoint estén en disco y registra el punto de recuperación. |
| T6 | Compartida: accesible por todos los procesos, creada al iniciar. Privada: por proceso. El sistema operativo mantiene además su propia caché de archivos. |
| T7 | Se aplica por operación (ordenamiento o hash). Varias operaciones por consulta y varias sesiones concurrentes multiplican el consumo, con riesgo de presión de memoria. |
| T8 | Los registros WAL se persisten antes que las páginas de datos. Al hacer `COMMIT` basta volcar el WAL (escritura secuencial); las páginas se escriben después y el WAL permite rehacerlas. |
| T9 | Las versiones antiguas se convierten en tuplas muertas. `VACUUM` deja ese espacio reutilizable dentro de la tabla. `VACUUM FULL` reescribe la tabla y devuelve espacio al sistema, con un bloqueo fuerte y espacio temporal adicional. También previene el wraparound de XID. |
| P1 | a) Memoria compartida (caché de páginas). b) Directorio (segmentos WAL). c) Proceso (lanza los workers de autovacuum). d) Memoria privada (ordenamientos y hash). e) Concepto lógico (espacio de nombres). f) Directorio (archivos de una base). g) Memoria compartida. h) Proceso (envía WAL a las réplicas). i) Directorio (catálogos compartidos). j) Memoria privada (tablas temporales). |
| P2a | Recepción → parser → análisis semántico y permisos → reescritura → planificación → ejecución → entrega. |
| P2b | Si la página está en memoria, se usa la copia. Si no, se lee del almacenamiento, posiblemente desde la caché del sistema operativo, y se incorpora a `shared_buffers`. |
| P2c | No. Elige según el coste estimado; puede preferir un escaneo secuencial. |
| P3a | Nuevas versiones de tuplas → buffers sucios → registros WAL → volcado del WAL al hacer `COMMIT` → confirmación al cliente. |
| P3b | Más tarde, mediante el checkpointer, el background writer o los backends que necesiten liberar buffers. |
| P3c | Se localiza el último checkpoint y se reaplica el WAL posterior (REDO) antes de aceptar conexiones. |
| P3d | Menor latencia a cambio de poder perder transacciones ya confirmadas ante ciertos fallos. |
| P4a | Más procesos implican más memoria y más recursos. Hay que analizar la carga real y considerar un pooler. |
| P4b | No manipular `PGDATA`: puede impedir el arranque o perder datos. El WAL se retiene por checkpoints, archivado o replicación; hay que investigar la causa. |
| P4c | El vacuum normal deja el espacio reutilizable sin devolverlo al sistema. `VACUUM FULL` lo devuelve, pero con implicaciones de bloqueo. |
| P4d | Caché: la primera vez hay lecturas físicas; después, páginas en `shared_buffers` o en la caché del sistema operativo. |
| P5 | a) Cluster = varias bases en una instancia. b) Hace falta una copia base además del WAL. c) La réplica reproduce los errores lógicos. d) Más carga de I/O y más WAL por `full_page_writes`. e) Son arquitecturas propias; no se deben trasladar los términos de Oracle. |
