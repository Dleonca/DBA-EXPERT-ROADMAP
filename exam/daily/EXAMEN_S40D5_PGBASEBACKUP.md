# Examen diario — Semana 40, Día 5: pg_basebackup

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 40, Día 5: *pg_basebackup*), `FUNDAMENTALS/S40D5_PG_BASEBACKUP.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Protocolo de replicación y requisitos del servidor.
  - Inclusión del WAL: *stream*, *fetch* y *none*.
  - Slots temporales y permanentes.
  - Formatos, compresión, destinos y tablespaces.
  - *Checkpoint* inicial, límite de velocidad y supervisión.
  - Manifiesto, `pg_verifybackup` y páginas corruptas.
  - Copia desde una réplica; incrementales con `pg_combinebackup` (17 o superior).
  - Límites frente a herramientas especializadas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estrategia PostgreSQL → Semana 40, Día 6 (no se evalúa).
  - Archivado de WAL y PITR → Semana 41; administración de réplicas → Semana 44; automatización → Semana 53.
  - Fundamentos de la copia física (Semana 40, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué requisitos debe cumplir el servidor para aceptar `pg_basebackup`?

2. Compara `-X stream`, `-X fetch` y `-X none`. ¿Cuál es más robusto?

3. ¿Qué significa que una copia sea autosuficiente? ¿Permite recuperar a cualquier instante?

4. ¿Qué diferencia hay entre el slot temporal y el creado con `-C -S`? ¿Qué riesgo tiene el segundo?

5. Compara la compresión en el cliente y en el servidor.

6. ¿Por qué puede parecer que la copia no avanza al principio?

7. ¿Qué comprueba `pg_verifybackup`? ¿Qué limitación tenía antes de la versión 18?

8. ¿Cómo sabe el servidor qué bloques enviar en una incremental?

9. ¿Qué capacidades faltan en `pg_basebackup` para una estrategia empresarial completa?

---

## Sección práctica

**Ejercicio 1. Preparar y ejecutar.** El servidor de copias es `10.0.5.20`; el origen, `db01`, con PostgreSQL 17.

a) Escribe la creación del rol y la línea de `pg_hba.conf`.
b) ¿Qué significa `replication` en esa línea? ¿Bastaría con `all`?
c) Escribe el comando: formato tar, WAL en *streaming*, compresión zstd en el servidor y progreso.
d) ¿Cuántos `max_wal_senders` consume?
e) ¿Cómo comprobarás la copia en esta versión, dado el formato elegido?

**Ejercicio 2. Medir el impacto.** El clúster ocupa 1,2 TB (1.200.000 MB) y se limita a `--max-rate=80M`. Se generan 5 MB/s de WAL. Usa 1 MB por cada M de la opción.

a) Calcula la duración aproximada.
b) ¿Cuánto WAL se genera durante la copia?
c) Con `-X fetch` y `wal_keep_size = 20GB`, ¿qué puede ocurrir y cuándo te enterarías?
d) ¿Aumentar `-j` reduciría el tiempo?
e) ¿Qué ventaja y qué inconveniente tiene `-c fast`?
f) ¿Qué vista muestra el avance y sus fases?

**Ejercicio 3. Crear una réplica.** Se ejecuta en `db02`:

```text
pg_basebackup -h db01 -U backup_repl -D /pgdata/17/main -Fp -X stream -C -S replica_db02 -R -P
```

a) Explica qué aportan `-C -S` y `-R`.
b) ¿Qué archivos y parámetros se generan?
c) El proyecto se cancela y `db02` nunca arranca. Se generan 8 GB de WAL por hora y quedan 200 GB libres en `db01`. ¿Cuándo se llena el disco?
d) ¿Cómo lo corriges y qué parámetro limita ese riesgo?
e) La copia falla al 60 %. ¿Se puede aprovechar el directorio? ¿Qué queda por limpiar en el origen antes de repetir el mismo comando?

**Ejercicio 4. Incrementales.** Domingo: completa. De lunes a sábado: incremental respecto a la copia anterior.

a) ¿Qué parámetros activas en el origen y desde cuándo?
b) Escribe la incremental del martes.
c) Escribe la reconstrucción del estado del miércoles.
d) Se pierde el directorio del martes. ¿Qué días se pueden restaurar?
e) `wal_summary_keep_time` vale 2 días y la incremental se retrasa tres. ¿Qué ocurre?
f) Propón un diseño que limite el daño si se pierde un eslabón.

**Ejercicio 5. Resolver incidencias.** Indica la causa y la acción:

a) `FATAL: no pg_hba.conf entry for replication connection from host "10.0.5.20"`.
b) `checksum verification failed in file "base/16384/24576", block 118`.
c) Al copiar en el mismo servidor en formato *plain*, el comando falla por un directorio de tablespace que ya contiene archivos.
d) El script guarda siempre el directorio y ha conservado copias incompletas durante una semana.
e) Una copia hecha con `-X none` no arranca y no existe archivo de WAL.
f) La copia desde una réplica refleja datos de hace tres horas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Rol con `REPLICATION`, entrada `replication`, `max_wal_senders` y `wal_level` adecuado. |
| T2 | En paralelo, al final o sin incluir. *Stream*: no depende de la retención. |
| T3 | Lleva el WAL necesario para ser consistente; solo hasta el fin de la copia. |
| T4 | Desaparece al terminar; el permanente retiene WAL si nadie lo consume. |
| T5 | Más red y CPU del cliente; menos red y CPU del servidor. |
| T6 | Espera a que termine un *checkpoint* distribuido. |
| T7 | Archivos, tamaños, *checksums* y WAL frente al manifiesto. No admitía tar directamente. |
| T8 | Resúmenes de WAL y manifiesto de la copia anterior. |
| T9 | Paralelismo, retención, catálogo, cifrado, repositorios remotos y PITR automatizado. |
| P1 | a) `CREATE ROLE … LOGIN REPLICATION PASSWORD …`; `host replication backup_repl 10.0.5.20/32 scram-sha-256`. b) Conexiones de replicación física; `all` no las incluye. c) `-Ft -X stream --compress=server-zstd:5 -P`. d) 2. e) Extraer los tar y ejecutar `pg_verifybackup`; además, restaurar en pruebas. |
| P2 | a) 15.000 s ≈ 4 h 10 min. b) ≈ 75 GB. c) Se recicla WAL necesario: falla al final. d) No existe: transfiere por una conexión; subir el límite o usar otra herramienta. e) Empieza antes, con un pico de escritura. f) `pg_stat_progress_basebackup`. |
| P3 | a) Slot permanente que evita huecos; configuración de réplica. b) `standby.signal`; `primary_conninfo` y `primary_slot_name` en `postgresql.auto.conf`. c) Unas 25 horas. d) `pg_drop_replication_slot`; `max_slot_wal_keep_size`. e) No: descartarlo; comprobar si quedó el slot y eliminarlo, porque `-C` fallaría si ya existe. |
| P4 | a) `summarize_wal = on` y una retención suficiente, antes de la completa. b) `--incremental=` con el manifiesto del lunes. c) `pg_combinebackup -o …` con domingo, lunes, martes y miércoles, en orden. d) Domingo y lunes. e) Faltan resúmenes: falla y hay que hacer otra completa. f) Completas más frecuentes, varias incrementales respecto a la completa y copias duplicadas. |
| P5 | a) Falta la entrada: añadirla y recargar. b) Página dañada en el origen: investigar hardware y objeto, y conservar copias anteriores. c) Usa las rutas originales: remapear con `-T`. d) No comprueba el código de salida: descartar si no es cero, alertar y verificar. e) No es restaurable: usar `-X stream`. f) Réplica retrasada: comprobar el retraso antes de copiar o usar el primario. |
