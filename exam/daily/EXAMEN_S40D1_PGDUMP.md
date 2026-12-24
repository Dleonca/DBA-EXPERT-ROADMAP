# Examen diario — Semana 40, Día 1: pg_dump

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 40, Día 1: *pg_dump*), `FUNDAMENTALS/S40D1_PG_DUMP.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Backup lógico; objetos de base de datos, globales y configuración.
  - Consistencia mediante un *snapshot* MVCC.
  - Formatos de salida, secciones y compatibilidad entre versiones.
  - Permisos y `pg_dumpall`.
  - Bloqueos, DDL concurrente y transacción larga.
  - Volcado paralelo, compresión y volcado desde una réplica.
  - Limitaciones como estrategia de copia.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `pg_restore` en detalle → Semana 40, Día 2; copias selectivas → Día 3; copias físicas → Día 4; `pg_basebackup` → Día 5.
  - Archivado de WAL y PITR → Semana 41; Data Pump → Semana 64.
  - MVCC (Semana 28), `VACUUM` y bloqueos se dan por conocidos.

---

## Sección teórica

1. ¿Qué elementos de un clúster no incluye `pg_dump`? ¿Cómo completas la copia lógica?

2. ¿Cómo consigue `pg_dump` una copia consistente sin detener las escrituras?

3. ¿A qué instante corresponden los datos de un volcado que empieza a las 02:00 y termina a las 05:00? ¿Qué implica para el RPO?

4. Compara los cuatro formatos de salida. ¿Cuáles elegirías en producción?

5. ¿Por qué los índices y las claves foráneas se colocan en la sección *post-data*?

6. ¿Qué versión de `pg_dump` usarías para migrar de PostgreSQL 14 a 17? ¿Qué ocurre si usas la 14 contra un servidor 17?

7. ¿Por qué un volcado de varias horas favorece la hinchazón en todo el clúster?

8. ¿Cómo garantiza el volcado paralelo que todos los trabajadores ven los mismos datos?

9. ¿Por qué `pg_dump` complementa, pero no sustituye, a la copia física con archivado?

---

## Sección práctica

**Ejercicio 1. Diseñar una copia lógica completa.** Un clúster de PostgreSQL 17 tiene las bases `ventas` (300 GB) y `rrhh` (5 GB), 40 roles y dos tablespaces.

a) Escribe los comandos necesarios para copiarlo todo.
b) Justifica el formato elegido para cada base.
c) ¿Qué archivos copiarías aparte?
d) ¿Con qué rol lo ejecutarías sin ser superusuario? ¿Qué limitación encontrarías con los globales?
e) `rrhh` tiene seguridad a nivel de fila. ¿Qué ocurre por defecto y qué riesgo tiene `--enable-row-security`?

**Ejercicio 2. Estimar el paralelismo.** Una base tiene una tabla de 600 GB y otras 30 que suman 300 GB. Cada trabajador procesa 100 GB por hora y el servidor soporta cuatro sin degradarse.

a) Calcula la duración en serie.
b) Calcula el reparto ideal con `-j 4`.
c) ¿Cuál es el mínimo real y por qué?
d) ¿Mejoraría con `-j 8`?
e) ¿Cuántas conexiones consume `-j 4` y qué formato exige?

**Ejercicio 3. Resolver un bloqueo.** A las 02:00 empieza el volcado. A las 03:00 un despliegue ejecuta `ALTER TABLE pedidos ADD COLUMN …`. A las 03:01 la aplicación deja de responder al consultar `pedidos`.

a) Explica la cadena de bloqueos, con sus modos.
b) ¿Por qué falla una simple `SELECT`, si es compatible con el volcado?
c) ¿Qué sesión cancelarías primero?
d) ¿Qué ajuste de sesión habría protegido a la aplicación?
e) ¿Qué protege `--lock-wait-timeout` y qué no protege?

**Ejercicio 4. Volcar desde una réplica.** El equipo traslada el volcado a una réplica en espera activa.

a) ¿Qué ventaja obtiene?
b) El volcado se cancela por conflicto con la recuperación. ¿Por qué?
c) Compara las dos soluciones y su coste.
d) ¿Qué riesgo hay si la réplica lleva 40 minutos de retraso?
e) Escribe el comando con cuatro trabajadores y espera máxima de 30 segundos.

**Ejercicio 5. Revisar decisiones.** Explica el problema y propón una corrección:

a) "Hacemos `pg_dump` diario a las 02:00; el RPO exigido es de 15 minutos."
b) "Usamos `--inserts` para que la copia sea más compatible." El destino es PostgreSQL.
c) "El formato *custom* protege los datos porque no es legible."
d) "La restauración terminó, pero todas las consultas van lentas." Versión 16.
e) "El script comprueba que el archivo existe; con eso basta."
f) "Con `--compress=zstd:9`, la CPU del servidor de base de datos se saturará." El volcado se ejecuta en otra máquina.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Roles, tablespaces y configuración del servidor. `pg_dumpall -g` y copia de archivos. |
| T2 | Transacción `REPEATABLE READ`: todas las lecturas usan el mismo *snapshot*. |
| T3 | Al inicio, las 02:00. Lo posterior no está: el RPO es el intervalo entre volcados. |
| T4 | Texto, archivo único con índice, directorio con volcado paralelo y tar. *Custom* o *directory*. |
| T5 | Construirlos y validarlos tras la carga es más rápido que mantenerlos fila a fila. |
| T6 | La 17, la del destino. La 14 rechaza un servidor más nuevo. |
| T7 | Su *snapshot* frena el horizonte de limpieza. |
| T8 | El proceso principal exporta su *snapshot* y los demás lo importan. |
| T9 | No permite recuperar a un punto en el tiempo y la restauración crece con el tamaño. |
| P1 | a) `pg_dumpall -g` y un `pg_dump` por base. b) `-Fd -j` para `ventas`; `-Fc` para `rrhh`. c) `postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf` y `pg_ident.conf`. d) `pg_read_all_data`; no accede a los hashes: `--no-role-passwords` o un rol privilegiado. e) Falla si el rol no puede omitir las políticas; la opción produce una copia parcial. |
| P2 | a) 9 horas. b) 2,25 horas. c) 6 horas: el reparto es por tabla y la mayor la vuelca un único trabajador. d) No: el límite es esa tabla. e) 5; *directory*. |
| P3 | a) Volcado con `ACCESS SHARE`; `ALTER` espera `ACCESS EXCLUSIVE`; las consultas se encolan detrás. b) Entra en conflicto con la petición en espera. c) El `ALTER TABLE`: libera la cola sin perder el volcado. d) `lock_timeout` en el despliegue. e) La espera del propio volcado, no la de las demás sesiones. |
| P4 | a) Descarga de lectura al primario. b) El WAL por aplicar elimina versiones que el volcado aún necesita. c) `max_standby_streaming_delay`: más retraso; `hot_standby_feedback`: hinchazón en el primario. d) La copia tiene ese retraso añadido. e) `pg_dump -h … -Fd -j 4 --lock-wait-timeout=30s -f …`. |
| P5 | a) Puede perder hasta un día: física con archivado. b) Mucho más lento al restaurar: `COPY`. c) Está comprimido, no cifrado: cifrar y restringir acceso. d) Faltan estadísticas: `ANALYZE`. e) Comprobar código de salida, contenido y restauraciones de prueba. f) La compresión consume CPU del cliente. |
