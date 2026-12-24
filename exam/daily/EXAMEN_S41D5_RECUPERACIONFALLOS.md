# Examen diario — Semana 41, Día 5: Recuperación ante fallos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 41, Día 5: *Recuperación ante fallos*), `FUNDAMENTALS/S41D5_RECUPERACION_ANTE_FALLOS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de respuesta a incidentes):**
  - RPO y RTO; clasificación de fallos.
  - Recuperación automática tras caída y su duración.
  - Muerte de un proceso, `pg_wal` lleno y agotamiento de XID.
  - Pérdida de almacenamiento, corrupción y error lógico.
  - Herramientas de último recurso y sus consecuencias.
  - Preservar antes de actuar; *runbooks* y análisis posterior.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Simulación PITR → Semana 41, Día 6 (no se evalúa).
  - *Failover* y réplicas en detalle → Semanas 44 y 46; desastres de sitio → Semana 51; catálogo de *runbooks* → Semana 52.
  - Archivado, PITR, objetivos y validación (Semana 41, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. Diferencia RPO y RTO. ¿Qué componentes técnicos determinan cada uno?

2. ¿Por qué una caída de la instancia no exige restaurar una copia?

3. ¿Por qué PostgreSQL desconecta a todos los usuarios cuando muere un solo proceso de sesión?

4. ¿Qué parámetros acotan la duración de la recuperación tras caída? ¿Qué equilibrio plantean?

5. ¿Por qué una réplica no protege ante un `DROP TABLE`? ¿Qué variante ofrece cierta protección?

6. ¿Por qué no hay que borrar archivos de `pg_wal` cuando se llena el disco?

7. ¿Qué hace `pg_resetwal` y por qué es un último recurso?

8. ¿Qué garantía del almacenamiento necesita la recuperación tras caída?

9. ¿Por qué hay que conservar el estado dañado antes de repararlo?

---

## Sección práctica

**Ejercicio 1. Clasificar y elegir.** Indica la categoría, el mecanismo y si los datos en disco están intactos:

a) Corte eléctrico en el servidor.
b) `UPDATE clientes SET email = NULL` confirmado.
c) `invalid page in block 18231 of relation base/16384/24611`.
d) El volumen de datos ha desaparecido, pero `pg_wal` está en otro volumen intacto.
e) `database is not accepting commands that assign new transaction IDs…`
f) Un atacante cifra el servidor y el repositorio de copias conectado a él.

**Ejercicio 2. Interpretar una caída.**

```text
LOG:  server process (PID 48211) was terminated by signal 9: Killed
LOG:  all server processes terminated; reinitializing
LOG:  redo starts at B/7A0012F8
LOG:  invalid record length at B/7C3F1A20: expected at least 24, got 0
LOG:  database system is ready to accept connections
```

a) Explica la secuencia y la causa más probable.
b) ¿Es un error la cuarta línea?
c) ¿Se han perdido transacciones confirmadas? ¿Y las que estaban abiertas?
d) ¿Dónde confirmarías la causa y qué cambiarías?
e) Con una reaplicación de 80 MB/s, estima el peor caso con 16 GB de WAL y con 64 GB. ¿Qué consecuencia tiene subir `max_wal_size`? (1 GB = 1.024 MB.)

**Ejercicio 3. Perder el volumen de datos.** A las 11:05 se pierde el volumen de `PGDATA`. El último segmento archivado es de las 10:41, porque el archivado iba con retraso. `pg_wal` está en otro volumen intacto. La última copia base es de anoche y no hay réplica.

a) ¿Cuál es tu primera acción?
b) Escribe el procedimiento y los comandos principales.
c) ¿Qué objetivo de recuperación configuras?
d) Calcula la pérdida con y sin los segmentos rescatados.
e) ¿Qué cambiaría si hubiera una réplica asíncrona al día?
f) ¿Qué tareas quedan tras abrir el servicio?

**Ejercicio 4. Tratar la corrupción.** Aparece `invalid page in block 18231 of relation base/16384/24611`.

a) Escribe la consulta que identifica el objeto. ¿En qué base debes ejecutarla?
b) Resulta ser un índice. ¿Cómo lo reparas y qué compruebas antes?
c) Resulta ser una tabla. ¿Qué plan sigues?
d) Un compañero activa `zero_damaged_pages` en producción "para que funcione". ¿Qué consecuencias tiene?
e) ¿En qué se diferencia de `ignore_checksum_failure`?
f) ¿Qué investigas fuera de PostgreSQL y qué harías si las copias recientes también están dañadas?

**Ejercicio 5. Resolver y documentar.**

a) `pg_wal` está lleno y el servidor no arranca. Ordena los pasos.
b) Tras arrancar, un slot inactivo retiene 182 GB. ¿Qué compruebas, qué ejecutas y cómo lo previenes?
c) Hay riesgo de agotar los XID. ¿Qué elementos pueden impedir la congelación y qué ejecutas?
d) Redacta un *runbook* de 8 a 10 pasos para la pérdida del volumen de datos, con al menos un punto de decisión.
e) ¿Dónde debe estar guardado ese *runbook* y qué información debe incluir?
f) Enumera las secciones del análisis posterior y explica por qué se redacta sin culpables.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Pérdida de datos y tiempo sin servicio. Archivado, replicación y copias; tamaño, WAL, réplicas y preparación. |
| T2 | Los datos siguen en disco y el WAL rehace lo confirmado desde el último *checkpoint*. |
| T3 | No puede garantizar que la memoria compartida esté intacta. |
| T4 | `max_wal_size` y `checkpoint_timeout`: menos E/S habitual frente a más tiempo de recuperación. |
| T5 | Reproduce también el error. Una réplica con `recovery_min_apply_delay`. |
| T6 | Pueden ser necesarios para arrancar o no estar archivados. |
| T7 | Reinicia el WAL y `pg_control`: datos posiblemente incoherentes; solo para extraer y reconstruir. |
| T8 | Que lo sincronizado con `fsync` sea realmente persistente. |
| T9 | Muchas acciones son irreversibles; conserva evidencia y WAL. |
| P1 | a) Caída: recuperación automática; sí. b) Error lógico: PITR en auxiliar; íntegros, pero incorrectos. c) Corrupción: aislar y reparar; parcialmente. d) Pérdida de almacenamiento: copia, archivo y WAL rescatado; no. e) Agotamiento de recursos: `VACUUM`; sí. f) Seguridad: copias aisladas o inalterables; no fiables. |
| P2 | a) Un proceso terminado, reinicio general y recuperación: falta de memoria. b) No: marca el fin del WAL válido. c) No; las abiertas se anulan. d) `dmesg` o *journal*; `work_mem`, conexiones, *overcommit* y la consulta. e) ≈ 205 s (3,4 min) y ≈ 819 s (13,7 min): más RTO ante caídas. |
| P3 | a) Copiar `pg_wal` a un lugar seguro. b) Volumen nuevo, copia base, WAL rescatado en `pg_wal`, `restore_command`, `recovery.signal` y arranque. c) Ninguno. d) Casi nada; 24 minutos. e) Promoverla: menor RTO y pérdida limitada a lo no replicado. f) Archivado, copia base nueva, réplica, comprobaciones y análisis. |
| P4 | a) `pg_filenode_relation(0, 24611)::regclass`, en la base con OID 16384. b) `REINDEX … CONCURRENTLY`; que la tabla esté íntegra. c) PITR en auxiliar, extraer y reemplazar o comparar. d) Las filas de esas páginas se pierden. e) Usa el contenido aunque el *checksum* falle: puede leer datos corruptos. f) Hardware y almacenamiento; buscar una copia anterior y combinar lo rescatable. |
| P5 | a) No borrar WAL, ampliar o liberar otros archivos, arrancar, corregir la causa y vigilar. b) Que el consumidor no exista; `pg_drop_replication_slot`; `max_slot_wal_keep_size` y alerta. c) Transacciones antiguas, preparadas o slots; `VACUUM` sin `FULL` en las tablas más antiguas. d) Declarar, decidir sobre la réplica, preservar, restaurar, verificar, abrir y cerrar. e) Accesible sin el sistema caído; rutas, contactos, comandos, RPO y RTO medidos. f) Cronología, causa, impacto, acciones; favorece la información completa y la mejora. |
