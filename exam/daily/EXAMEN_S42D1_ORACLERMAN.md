# Examen diario — Semana 42, Día 1: Oracle RMAN

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 42, Día 1: *Oracle RMAN*), `FUNDAMENTALS/S42D1_ORACLE_RMAN.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración profesional):**
  - Archivos que RMAN respalda y archivos que no.
  - SCN; copias consistentes e inconsistentes.
  - Incrementales de nivel 0 y 1, diferenciales y acumulativas.
  - Componentes: canales, dispositivos, FRA y repositorio.
  - Configuración persistente, retención, obsoletos y caducados.
  - Detección de corrupción y *Block Change Tracking*.
  - Comandos de mantenimiento y supervisión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Backup sets* → Semana 42, Día 2; copias imagen → Día 3; archivado → Día 4; catálogo → Día 5.
  - Restauración y recuperación en detalle → Semana 43; Data Guard → Semana 47.
  - Arquitectura de Oracle, redo y ASM se dan por conocidos.

---

## Sección teórica

1. ¿Qué archivos de una base Oracle no respalda RMAN? ¿Cómo se protege cada uno?

2. ¿Qué es el SCN y qué papel tiene al recuperar los archivos de datos?

3. Diferencia una copia consistente y una inconsistente. ¿Qué modo exige la segunda?

4. ¿Por qué una copia `FULL` no puede servir de base para incrementales, si contiene los mismos bloques que un nivel 0?

5. Diferencia *obsolete* y *expired*. ¿Qué comando trata cada caso?

6. Compara `REDUNDANCY 2` y `RECOVERY WINDOW OF 14 DAYS`. ¿Cuál expresa mejor un requisito de negocio?

7. ¿Por qué RMAN no necesita `BEGIN BACKUP` para copiar en caliente?

8. ¿Qué problema resuelve *Block Change Tracking*? ¿Reduce el tamaño de las incrementales?

9. ¿Por qué RMAN prefiere aplicar incrementales antes que redo?

---

## Sección práctica

**Ejercicio 1. Comparar estrategias incrementales.** El domingo se hace un nivel 0 de 1.000 GB. Cada día cambian 50 GB de bloques distintos de los anteriores. Hay copia de nivel 1 de lunes a sábado.

a) Calcula el tamaño de las incrementales de la semana con el método diferencial y con el acumulativo.
b) La base se pierde el viernes, después de su copia. ¿Qué copias se aplican con cada método?
c) ¿Cuántos GB de incrementales se aplican en cada caso?
d) En la realidad, muchos bloques cambian varios días. ¿Cómo afecta eso a la comparación?
e) ¿Cuál recomiendas si el RTO es la prioridad?

**Ejercicio 2. Escribir la configuración.** Requisitos: recuperar a cualquier instante de los últimos 14 días, 4 canales, *backup sets* comprimidos, copia automática del archivo de control y borrado de *archived logs* solo tras respaldarlos dos veces en cinta.

a) Escribe los comandos `CONFIGURE`.
b) `CONTROL_FILE_RECORD_KEEP_TIME` vale 7 y no hay catálogo. ¿Qué problema aparece?
c) Escribe la estrategia semanal con `PLUS ARCHIVELOG` y explica qué añade esa cláusula.
d) ¿Qué edición exige el paralelismo?
e) ¿Con qué privilegio te conectarías y por qué no con `SYSDBA`?

**Ejercicio 3. Interpretar el historial.**

| Inicio | Tipo | Estado | Minutos | Entrada | Salida |
| --- | --- | --- | --- | --- | --- |
| Domingo 01:00 | DB INCR | COMPLETED | 142 | 1,82 TB | 412 GB |
| Lunes 01:00 | DB INCR | COMPLETED | 135 | 1,82 TB | 20 GB |
| Martes 01:00 | DB INCR | FAILED | 6 | 8 GB | 2 GB |

a) ¿Por qué la incremental del lunes dura casi lo mismo que el nivel 0?
b) Escribe la solución y di qué proceso interviene.
c) El martes ha fallado. ¿Dónde buscas la causa?
d) Mañana habrá una incremental diferencial. ¿Respecto a qué copia será?
e) ¿Se ha perdido capacidad de recuperación por el fallo?

**Ejercicio 4. Mantener el repositorio.**

a) Alguien borró archivos de copia con `rm`. ¿Qué cree RMAN y qué ejecutas?
b) Se restauraron en disco copias que RMAN no conoce. ¿Cómo las registras?
c) ¿Qué comprueba `RESTORE DATABASE VALIDATE` y qué no demuestra?
d) ¿Qué comprueba `BACKUP VALIDATE CHECK LOGICAL DATABASE` y dónde deja el resultado?
e) ¿Qué diferencia hay entre `REPORT NEED BACKUP` y `REPORT OBSOLETE`?

**Ejercicio 5. Resolver casos.**

a) Una base en NOARCHIVELOG debe copiarse sin pararla. Responde al responsable.
b) La FRA está al 96 %, con un 3 % recuperable. ¿Qué riesgo hay y qué opciones tienes?
c) La copia falla por un bloque corrupto y un compañero propone `SET MAXCORRUPT`. ¿Qué respondes?
d) Se pierden todos los discos: hay copias en cinta, pero nadie guardó el *password file*, el *wallet* ni `tnsnames.ora`. ¿Qué consecuencias tiene?
e) Se activó la compresión `MEDIUM` y el cifrado en disco. ¿Qué comprobarías con el departamento de licencias?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | *Online redo*, por multiplexación; temporales, se recrean; contraseñas, red y *wallet*, aparte. |
| T2 | Reloj lógico; la recuperación aplica redo hasta que todos los archivos son coherentes. |
| T3 | Montada tras un cierre limpio o con la base abierta. ARCHIVELOG. |
| T4 | No queda registrada como nivel 0, referencia de las incrementales. |
| T5 | No necesaria según la política; no encontrada en el dispositivo. `DELETE OBSOLETE`; `CROSSCHECK` y `DELETE EXPIRED`. |
| T6 | Número de copias frente a cualquier instante de un periodo. La ventana. |
| T7 | Conoce el formato de bloque y relee los fraccionados. |
| T8 | Evita leer todos los bloques. No: reduce la lectura. |
| T9 | Sustituye bloques completos en vez de repetir cada cambio. |
| P1 | a) 300 GB y 50 + 100 + … + 300 = 1.050 GB. b) Nivel 0 y cinco diferenciales; nivel 0 y una acumulativa. c) 250 GB en ambos. d) La acumulativa contiene cada bloque una vez: aplica menos y ocupa menos de lo calculado. e) Acumulativa, o diferencial con niveles 0 más frecuentes. |
| P2 | a) Ventana de 14 días, `PARALLELISM 4 BACKUP TYPE TO COMPRESSED BACKUPSET`, `CONTROLFILE AUTOBACKUP ON` y `BACKED UP 2 TIMES TO DEVICE TYPE SBT`. b) Se pueden perder registros de copias aún necesarias: subirlo por encima de la ventana. c) Nivel 0 y nivel 1; añade el redo generado antes y durante la copia. d) Enterprise. e) `SYSBACKUP`: mínimo privilegio. |
| P3 | a) Lee todos los bloques, aunque escriba pocos. b) `ENABLE BLOCK CHANGE TRACKING`; CTWR. c) `V$RMAN_OUTPUT`, `V$RMAN_STATUS` o el registro del trabajo. d) La del lunes. e) No, si están los *archived logs*: solo habrá más redo que aplicar. |
| P4 | a) Que existen; `CROSSCHECK` y `DELETE EXPIRED`. b) `CATALOG START WITH`. c) Que las copias se leen; no prueba el arranque, el tiempo ni el procedimiento. d) Corrupción física y lógica; `V$DATABASE_BLOCK_CORRUPTION`. e) Archivos sin copia suficiente; copias que sobran. |
| P5 | a) No es posible: activar ARCHIVELOG exige una parada breve. b) Se detendrá el archivado y la base: respaldar y borrar, ampliar o revisar la retención. c) Ocultaría el daño: identificarlo y repararlo antes. d) Sin *wallet*, las copias cifradas son irrecuperables; el resto se rehace con retraso. e) Advanced Compression y Advanced Security. |
