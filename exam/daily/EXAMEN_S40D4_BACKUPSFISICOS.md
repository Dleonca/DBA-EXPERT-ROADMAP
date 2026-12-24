# Examen diario — Semana 40, Día 4: Backups físicos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 40, Día 4: *Backups físicos*), `FUNDAMENTALS/S40D4_BACKUPS_FISICOS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Contenido de `PGDATA` y limitaciones de una copia física.
  - Copia difusa, páginas rotas y papel del WAL.
  - Copia en frío, en caliente y mediante *snapshot* de almacenamiento.
  - API de bajo nivel, `backup_label` y `tablespace_map`.
  - Exclusiones; completa, diferencial e incremental.
  - LSN y nombres de segmentos; *checksums* y manifiesto.
  - RPO, RTO y regla 3-2-1; visión general de la restauración.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `pg_basebackup` e incrementales nativas en detalle → Semana 40, Día 5.
  - Configuración del archivado, objetivos de recuperación y líneas de tiempo → Semana 41.
  - RMAN → Semana 42; estrategias de recuperación ante desastres → Semana 51.
  - WAL y *checkpoints* (Semana 29) se dan por conocidos.

---

## Sección teórica

1. Compara la copia física y la lógica en versión, granularidad, hinchazón y velocidad de restauración.

2. ¿Por qué una copia de archivos en caliente es inconsistente y cómo se corrige?

3. ¿Qué es una página rota y qué papel tienen las imágenes completas de página?

4. ¿Qué información contiene `backup_label`? ¿Qué puede ocurrir si se pierde?

5. ¿Por qué debe permanecer abierta la sesión de `pg_backup_start()`? ¿Qué cambió en la versión 15?

6. ¿Cuándo es fiable por sí solo un *snapshot* de almacenamiento?

7. Compara copia completa, diferencial e incremental al restaurar.

8. ¿Por qué los *checksums* son importantes para las copias, si no reparan nada?

9. ¿Por qué verificar una copia no sustituye a restaurarla?

---

## Sección práctica

**Ejercicio 1. Calcular el WAL imprescindible.** Una copia empieza en `A/3F000028` y termina en `A/44000100`, en la línea de tiempo 1, con segmentos de 16 MB.

a) Escribe el nombre del primer y del último segmento.
b) ¿Cuántos segmentos son necesarios y cuánto ocupan?
c) Falta el cuarto. ¿Se puede restaurar la copia?
d) ¿Sirven los segmentos anteriores al primero? ¿Y los posteriores al último?
e) ¿Qué garantiza `wait_for_archive => true`?

**Ejercicio 2. Corregir un procedimiento.** Un script de PostgreSQL 16 hace lo siguiente:

```text
psql -c "SELECT pg_start_backup('diario')"
rsync -a /pgdata/16/main/ /backups/diario/
psql -c "SELECT pg_stop_backup()"
rm -f /backups/diario/backup_label
```

a) Enumera al menos cinco errores.
b) ¿Por qué no basta con cambiar los nombres de las funciones?
c) ¿Dónde se guarda el contenido devuelto por `pg_backup_stop()`?
d) Indica seis elementos que hay que excluir o tratar aparte, con su motivo.
e) El clúster tiene dos tablespaces. ¿Qué se debe añadir?
f) ¿Qué recomendarías en lugar de mantener este script?

**Ejercicio 3. Evaluar *snapshots*.** `PGDATA` está en el volumen A, `pg_wal` en el B y un tablespace en el C. El script toma un *snapshot* de cada uno, con unos segundos de diferencia.

a) ¿Es válida la copia por sí sola? Razónalo con un ejemplo de fallo.
b) Propón dos formas de hacerla válida.
c) Los *snapshots* permanecen en la misma cabina. ¿Qué riesgo queda?
d) ¿Cómo aplicarías la regla 3-2-1 con inmutabilidad?
e) ¿Qué ventaja tienen sobre `rsync` en una base de 20 TB?

**Ejercicio 4. Estimar el RTO y el RPO.** La copia base es de 2 TB y se restaura a 400 MB/s. Se generan 300 GB de WAL al día, que se aplican a 100 MB/s. La copia es diaria y el WAL se archiva al menos cada 5 minutos. (1 TB = 1.000 GB.)

a) Calcula la copia, la aplicación en el peor caso y el total.
b) ¿Cuál es el RPO aproximado si se pierde el servidor completo?
c) Si la copia base fuera semanal, ¿cuál sería el peor caso?
d) El objetivo es de 60 minutos. ¿Qué dos vías explorarías?
e) ¿Qué tiempos has omitido en el cálculo?

**Ejercicio 5. Resolver casos.** Explica la causa y la acción:

a) Una copia de la 16 no arranca con los binarios de la 17.
b) Tras restaurar, una tabla *unlogged* está vacía.
c) Tras restaurar en otro sistema operativo, algunas búsquedas por texto no encuentran filas que sí existen.
d) El servidor restaurado no arranca y menciona un `postmaster.pid`.
e) Las copias de los últimos 30 días contienen la misma página corrupta. ¿Cómo lo habrías detectado antes?
f) Hay que recuperar solo una de las seis bases del clúster y solo se dispone de una copia física. Describe el procedimiento.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Misma versión mayor, clúster entero, copia la hinchazón y es más rápida; la lógica, al contrario. |
| T2 | Los archivos se leen en momentos distintos; se reaplica todo el WAL del intervalo. |
| T3 | Bloque copiado a medias; la imagen completa del WAL lo sustituye. |
| T4 | LSN de inicio, *checkpoint*, origen y línea de tiempo. Se empezaría desde un punto erróneo: corrupción silenciosa. |
| T5 | La copia está ligada a ella y se anula si se cierra. Desapareció el modo exclusivo y cambiaron los nombres. |
| T6 | Si es atómico y simultáneo para datos, WAL y tablespaces. |
| T7 | Por sí sola; completa y última diferencial; completa y toda la cadena. Más el WAL en todos los casos. |
| T8 | Detectan la corrupción antes de que solo queden copias dañadas. |
| T9 | Comprueba archivos, no el procedimiento, la configuración ni la usabilidad de los datos. |
| P1 | a) `000000010000000A0000003F` y `000000010000000A00000044`. b) 6; 96 MB. c) No: no se alcanza la consistencia. d) Los anteriores, no; los posteriores permiten avanzar más. e) Que el WAL necesario está archivado antes de dar la copia por terminada. |
| P2 | a) Funciones inexistentes en la 16, sesiones distintas, sin exclusiones, WAL no garantizado, borrado de `backup_label`, sin control de errores o en el mismo servidor. b) La primera sesión se cierra al acabar cada `psql`. c) En la raíz de la copia, no en `PGDATA` de producción. d) `postmaster.pid` y `.opts`, `pg_wal`, `pg_replslot`, temporales, `pg_stat_tmp`, `pg_subtrans` u otros. e) Copiar sus rutas y guardar `tablespace_map`. f) `pg_basebackup` o una herramienta especializada. |
| P3 | a) No: una página de C puede reflejar WAL que no está en B. b) Grupo de consistencia, o API de copia con el WAL del intervalo. c) Se pierde todo con la cabina. d) Tres copias, dos soportes, una externa y con retención inalterable. e) Se toma casi al instante. |
| P4 | a) 5.000 s ≈ 83 min; 3.000 s = 50 min; ≈ 133 min. b) Unos 5 minutos. c) 7 días de WAL: 350 min; ≈ 433 min en total. d) Restaurar más rápido, copias más frecuentes o una réplica. e) Detección, decisión, aprovisionamiento, validación y reconexión. |
| P5 | a) Es propia de una versión mayor: usar binarios 16. b) Comportamiento esperado: no se registra en WAL. c) Otra versión de las reglas de ordenación: `REINDEX`. d) Debió excluirse; comprobar que no hay un servidor activo y retirarlo de la copia. e) *Checksums*, verificación y restauraciones periódicas. f) Restaurar el clúster completo en otro servidor y trasladar la base con `pg_dump`. |
