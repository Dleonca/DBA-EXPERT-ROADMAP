# Actividad práctica — Semana 14, Día 5: Directorios y archivos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S14D5_DIRECTORIOS_ARCHIVOS.md`).

1. **Mapa del directorio de datos.** Dibuja el mapa del directorio de datos de un clúster e indica para cada elemento qué contiene, si crece con la actividad y qué pasaría si se borrara: `base`, `global`, `pg_wal`, `pg_xact`, `pg_multixact`, `pg_tblspc`, `postgresql.auto.conf`, `postmaster.pid`, `PG_VERSION`. Marca con un color los que nunca deben tocarse a mano y explica por qué borrar archivos de `pg_wal` "para liberar espacio" puede dejar el clúster irrecuperable.

2. **De la tabla al archivo.** Explica cómo llegarías desde el nombre de una tabla hasta sus archivos en disco (OID de la base, `relfilenode`, segmentos de 1 GB, mapas de espacio libre y de visibilidad, tabla TOAST). Después explica por qué el `relfilenode` de una tabla cambia tras un `TRUNCATE`, un `VACUUM FULL` o un `CLUSTER`, y qué implica para quien intente localizar archivos "a mano".

3. **El ciclo de vida del WAL.** Describe el ciclo de vida de un segmento de WAL: creación, escritura, punto de control, archivado y reciclaje o eliminación. Para un caso en el que `pg_wal` crece sin control, enumera las causas posibles según el material (fallo del archivado, ranura de replicación inactiva, retención configurada) y cómo comprobarías el estado del archivado y del WAL desde la base.

4. **Mover componentes y vigilar espacio.** Analiza y planifica:
   - a) Hay que mover el WAL a un volumen dedicado más rápido: describe el procedimiento seguro, qué parada exige y qué comprobarías después.
   - b) En Debian, la configuración está fuera del directorio de datos: explica qué implica para las copias de seguridad y para restaurar en otro servidor.
   - c) Los archivos temporales de las consultas llenan el disco durante los informes: explica cómo identificarías los archivos temporales en uso y qué haría falta revisar.
   - d) Propón qué métricas de espacio vigilarías y con qué umbrales para cada directorio.
