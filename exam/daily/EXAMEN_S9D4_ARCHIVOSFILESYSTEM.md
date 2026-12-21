# Examen diario — Semana 9, Día 4: Archivos y filesystem

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 9, Día 4: *Archivos y filesystem*), `FUNDAMENTALS/S9D4_ARCHIVOS_FILESYSTEM.md`.
- **Motores involucrados:** Linux, con la distribución y E/S de los archivos de PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo y de diseño de almacenamiento):**
  - Jerarquía FHS; tipos de archivo.
  - Inodos, enlaces duros y simbólicos; archivos borrados aún abiertos; agotamiento de inodos.
  - Pila de almacenamiento (dispositivos, particiones, RAID, multipath, LVM); LVM y sus ventajas; niveles de RAID.
  - Sistemas de archivos (XFS, ext4, Btrfs, ZFS, NFS, tmpfs, ACFS) y *journaling*; montaje, `fstab` y opciones (`noatime`, barreras, `_netdev`, `hard`).
  - Ruta de E/S y modos (con búfer, directa, `O_DSYNC`, asíncrona); planificadores de E/S.
  - Distribución de los archivos de PostgreSQL (`pg_wal` separado, tablespaces, archivado) y de Oracle (OFA, multiplexación, FRA); ASM a nivel conceptual.
  - Consumidores de espacio; durabilidad paso a paso en cada motor; efectos de un volumen lleno; ampliación en caliente.
  - Lectura anticipada, tamaño de bloque y alineación.
  - Monitoreo de E/S (`iostat`, `await`, `%util`); herramientas de espacio; cachés de escritura protegidas o volátiles.
  - Instantáneas y su consistencia; errores típicos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Memoria, `vm.dirty_*` y CPU en detalle → Semana 9, Día 5.
  - NFS y red → Semana 10.
  - Directorios y archivos en la instalación de PostgreSQL → Semana 14, Día 5.
  - Tablespaces, almacenamiento físico y páginas de PostgreSQL → Semana 17.
  - Archivos físicos de Oracle, datafiles, control files y redo → Semanas 18 y 20.
  - Internals de WAL y archivado → Semana 29; segmentos, extents y ASM → Semana 34.
  - IOPS, latencia y benchmarking → Semana 38; I/O y capacity planning → Semana 39.
  - Copias de seguridad y backups físicos → Semanas 40 a 43; ranuras de replicación → Semana 44; ASM avanzado → Semana 49.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica qué es un inodo y por qué no contiene el nombre del archivo. Compara enlaces duros y simbólicos. ¿Por qué borrar un archivo abierto no libera espacio? ¿Cómo puede un sistema de archivos quedarse sin espacio útil teniendo bloques libres?

2. Describe la pila de almacenamiento, desde el archivo hasta la cabina. ¿Qué aporta cada capa (RAID, multipath, LVM)?

3. Compara los niveles de RAID 0, 1, 5, 6 y 10. ¿Por qué RAID 5 penaliza las escrituras pequeñas y qué nivel se recomienda para OLTP?

4. Compara XFS, ext4 y Btrfs para archivos de bases de datos. ¿Qué es el *journaling* y qué garantiza (y qué no) sobre los datos de la base?

5. Explica las opciones de montaje `noatime`, barreras de escritura, `_netdev` y `hard`. ¿Por qué no deben desactivarse las barreras y por qué `soft` es peligroso en NFS? ¿Por qué se usan UUID en `fstab`?

6. Compara la E/S con búfer, la E/S directa y la E/S asíncrona. ¿Qué modo usa cada motor por defecto?

7. Explica los planificadores de E/S `none` y `mq-deadline` y cuándo usar cada uno.

8. ¿Por qué se recomienda ubicar `pg_wal` en un volumen separado? ¿Qué recomienda OFA sobre los archivos de control y los redo logs?

9. Explica la diferencia entre una caché de escritura protegida y una volátil. ¿Por qué esta última rompe la durabilidad aunque la base haga `fsync`?

---

## Sección práctica

**Ejercicio 1. Diseñar el almacenamiento.** Diseña la distribución de volúmenes para:

a) Un servidor PostgreSQL OLTP con mucho tráfico de escritura: datos, WAL, registros, temporales, archivado y copias.
b) Un servidor Oracle sin ASM siguiendo OFA: software, datos, control files, redo logs y FRA.
c) ¿Qué nivel de RAID y qué sistema de archivos elegirías para cada caso? Justifica.
d) Escribe conceptualmente las líneas de `fstab` para el volumen de datos y para un recurso NFS de copias, con sus opciones.
e) ¿Qué planificador de E/S usarías si los volúmenes son NVMe locales?

**Ejercicio 2. Volumen lleno.** Analiza las consecuencias y la acción en cada caso:

a) `pg_wal` se llena porque el `archive_command` falla desde hace dos días.
b) `pg_wal` crece sin parar y existe una ranura de replicación de una réplica eliminada hace meses.
c) En Oracle, la FRA se llena.
d) El volumen de datos de PostgreSQL se llena.
e) Un DBA borra los archivos de log antiguos de PostgreSQL para liberar espacio, pero `df` no cambia.
f) `df -h` muestra espacio libre, pero no pueden crearse archivos nuevos.

**Ejercicio 3. Ampliar y verificar.** Analiza:

a) Describe los pasos para ampliar en caliente un volumen LVM con XFS que contiene el directorio de datos.
b) Tras la ampliación, se quiere reducir el volumen. ¿Es posible con XFS?
c) ¿Cómo se amplía el espacio en ASM?
d) ¿Qué herramientas usarías para ver dispositivos, LVM, montajes con sus opciones y espacio por directorio?
e) ¿Por qué los discos de ASM necesitan reglas de `udev` o ASMFD?

**Ejercicio 4. Durabilidad y rendimiento.** Analiza:

a) Describe paso a paso lo que ocurre en PostgreSQL desde la escritura del WAL hasta la confirmación del `COMMIT`.
b) Describe cómo escriben LGWR y DBWn en Oracle con `FILESYSTEMIO_OPTIONS = SETALL`.
c) `pg_test_fsync` muestra decenas de miles de `fsync` por segundo en un SSD de consumo. ¿Qué sospecharías?
d) `iostat` muestra `w_await` de 25 ms en el volumen del WAL y `%util` del 60 % en un NVMe. ¿Cómo se interpreta? ¿Es `%util` fiable en NVMe?
e) ¿Por qué las páginas de 8 KB y la alineación de particiones importan?

**Ejercicio 5. Instantáneas y errores típicos.** Analiza:

a) ¿Es consistente una instantánea LVM de un único volumen con datos y WAL? ¿Y si los datos y el WAL están en volúmenes distintos?
b) ¿Cuál es el procedimiento seguro para tomar una copia con instantáneas en cada motor?
c) Identifica el problema en cada caso: dispositivos en `fstab` referenciados por `/dev/sdb`; copias en el mismo volumen que los datos; Btrfs para archivos de datos; RAID 5 para OLTP de escritura intensa; datos en el volumen de `/var`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El inodo guarda metadatos y bloques; el directorio asocia nombre con inodo. Duro: mismo inodo, sin cruzar sistemas de archivos. Simbólico: guarda una ruta y puede romperse. El inodo se libera al cerrarse el archivo (`lsof +L1`). Se pueden agotar los inodos (ext4 los fija al crearlo). |
| T2 | Archivo → FS → LVM → multipath/RAID → bloques → HBA/red → cabina o discos. RAID: redundancia. Multipath: rutas redundantes. LVM: volúmenes flexibles e instantáneas. |
| T3 | 0 sin protección; 1 espejo; 5 paridad (leer y escribir datos y paridad en cada escritura pequeña); 6 doble paridad; 10 espejos repartidos, recomendado para OLTP. |
| T4 | XFS es el preferido para archivos grandes y E/S paralela (no reducible); ext4 es adecuado (inodos fijos, reserva del 5 %); Btrfs, por CoW, fragmenta y no se recomienda. El *journaling* protege los metadatos del FS; la integridad de los datos de la base la da su propio WAL o redo. |
| T5 | `noatime` evita escrituras por lectura. Las barreras ordenan el vaciado de cachés: sin ellas hay riesgo ante cortes de corriente. `_netdev` espera a la red. `hard` reintenta; `soft` produce errores silenciosos y corrupción. `/dev/sdX` cambia entre arranques. |
| T6 | Búfer: page cache (PG). Directa: `O_DIRECT` sin cache (Oracle). Asíncrona: `libaio`/`io_uring` (Oracle; PG 18 con `io_method`). |
| T7 | `none` sin reordenar, para NVMe, SSD y LUN que ya reordenan; `mq-deadline` ordena con plazos, buena opción general. |
| T8 | Aísla la E/S secuencial y sincronizada del WAL de la aleatoria de datos, y el riesgo de llenado. OFA: control files multiplexados en volúmenes distintos; redo con dos miembros en volúmenes distintos, de baja latencia y separados de los datos. |
| T9 | La protegida (batería o NVRAM) conserva los datos tras un corte. La volátil confirma antes de persistir: se pierden datos confirmados o se corrompe la base (SSD de consumo sin PLP). |
| P1 | a) Volúmenes separados para datos, `pg_wal` de baja latencia, logs y temporales; archivado y copias fuera del servidor. b) `/u01` software, `/u02` datos, control y redo multiplexados en volúmenes distintos, `/u03` FRA. c) RAID 10 y XFS. d) UUID, `xfs defaults,noatime`; NFS `rw,hard,_netdev,nofail`. e) `none`. |
| P2 | a) WAL acumulado y PANIC al llenarse: arreglar el archivado y vigilar. b) La ranura retiene WAL: eliminarla y fijar `max_slot_wal_keep_size`. c) Bloqueo del archivado (`ORA-00257`): ampliar o purgar según RMAN. d) Fallan las operaciones que extienden archivos; la instancia sigue. e) Archivos aún abiertos: `lsof +L1`. f) Sin inodos libres (`df -i`). |
| P3 | a) Añadir disco o ampliar la LUN, `pvresize`/`vgextend`, `lvextend -r`. b) No: crear un volumen nuevo y mover. c) `ALTER DISKGROUP … ADD DISK` con reequilibrio automático. d) `lsblk -f`, `pvs`/`vgs`/`lvs`, `findmnt`, `du`. e) Propietarios y permisos persistentes; ASMFD además protege contra escrituras ajenas. |
| P4 | a) `write` en page cache → `fdatasync` → barreras o FUA vacían la cache del dispositivo → confirmación. b) Directa y asíncrona en todos los miembros del redo (`log file sync`) y en los datafiles; sin page cache. c) La cache miente sobre las escrituras (sin PLP). d) Latencia alta para el WAL; `%util` no es fiable en dispositivos paralelos. e) Evitar que una escritura afecte a dos bloques físicos (lectura-modificación-escritura). |
| P5 | a) Sí, si es atómica (equivale a un corte de corriente); con varios volúmenes, no, salvo instantánea de grupo de consistencia. b) `pg_backup_start`/`stop` con WAL archivado; `ALTER DATABASE BEGIN/END BACKUP` o RMAN. c) Nombres inestables; pérdida de ambas cosas ante un fallo; fragmentación; latencia de escritura; un llenado de `/var` detiene la base. |
