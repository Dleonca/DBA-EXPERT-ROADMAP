# Examen diario — Semana 40, Día 2: pg_restore

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 40, Día 2: *pg_restore*), `FUNDAMENTALS/S40D2_PG_RESTORE.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de administración profesional):**
  - Restaurar como reconstrucción; la tabla de contenidos.
  - Modos de salida, base de destino y requisitos previos.
  - Restauración paralela y sus límites.
  - Comportamiento ante errores y atomicidad.
  - Restauración de solo datos.
  - Listas `-L` para un control fino.
  - Rendimiento, ajustes temporales y pasos posteriores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño de copias selectivas → Semana 40, Día 3; restauración física → Día 4 y Semana 41.
  - Validación sistemática de restauraciones → Semanas 41 y 52; migraciones → Semana 64.
  - `pg_dump` (Semana 40, Día 1) se da por conocido.

---

## Sección teórica

1. ¿Por qué restaurar suele tardar mucho más que volcar?

2. ¿Qué contiene la tabla de contenidos y para qué usa `pg_restore` las dependencias?

3. ¿Qué diferencia hay entre `pg_restore -d ventas` y `pg_restore -C -d postgres`?

4. ¿Por qué conviene crear la base de destino a partir de `template0`?

5. Enumera cinco requisitos que debe cumplir el servidor de destino.

6. ¿Cómo se comporta `pg_restore` por defecto ante un error? ¿Qué peligro tiene?

7. ¿Con qué opciones y formatos es incompatible `-j`? ¿Por qué?

8. ¿Qué restaura exactamente `pg_restore -t pedidos` y qué deja fuera?

9. ¿Qué paso posterior es imprescindible antes de abrir la base a los usuarios?

---

## Sección práctica

**Ejercicio 1. Estimar una restauración paralela.** Duración de cada tarea:

| Tabla | Carga | Índice único |
| --- | --- | --- |
| T1 | 60 min | 40 min |
| T2 | 20 min | 10 min |
| T3 | 15 min | 5 min |
| T4 | 10 min | 5 min |

a) Calcula la duración en serie.
b) Calcula el mínimo con `-j 4` y explica el camino crítico.
c) ¿Ayudaría `-j 8`?
d) Si los 40 minutos de T1 fueran dos índices de 25 y 15, ¿cuál sería el nuevo mínimo?
e) ¿Qué parámetros del servidor podrían acelerar la creación de un índice enorme?

**Ejercicio 2. Recuperar una tabla borrada.** Alguien ejecutó `DROP TABLE ventas.pedidos` a las 11:00. Existe un volcado *custom* de las 02:00.

a) Describe el procedimiento con una base auxiliar y escribe los comandos.
b) ¿Por qué no restaurar directamente en producción?
c) ¿Qué entradas de la lista debes conservar además de la tabla y sus datos?
d) ¿Qué datos se han perdido y cómo podrías recuperarlos con lo que tienes?
e) ¿Qué revisarías en las tablas que referenciaban a `pedidos`?

**Ejercicio 3. Interpretar el resultado.** Una restauración termina con `warning: errors ignored on restore: 3`:

```text
ERROR: role "app_ventas" does not exist
ERROR: could not create unique index "clientes_email_key"
ERROR: extension "postgis" is not available
```

a) ¿Qué código de salida devuelve? ¿Se puede entregar la base?
b) Valora la gravedad de cada error.
c) ¿Cómo corregirías cada uno?
d) ¿Con qué opciones evitarías llegar a este estado?
e) ¿Cómo comprobarías que la restauración es válida, más allá de los errores?

**Ejercicio 4. Refrescar desarrollo.** Hay que cargar el volcado de producción en `ventas_dev`, donde no existen los roles ni los tablespaces, y sin los datos de la tabla `auditoria` (400 GB), aunque sí su estructura.

a) Escribe los comandos.
b) ¿Qué línea exacta de la lista comentas y cuál no?
c) Un compañero añade `--clean`. ¿Qué comprobarías antes?
d) El volcado está en formato texto. ¿Qué posibilidades pierdes y cómo lo cargarías de forma segura?
e) ¿Qué riesgo de privacidad queda pendiente?

**Ejercicio 5. Acelerar una carga grande.** Se restauran 800 GB en un servidor nuevo, todavía sin servicio.

a) Propón cinco ajustes temporales y explica qué mejora cada uno.
b) ¿Por qué es aceptable `synchronous_commit = off` en este caso?
c) ¿Qué consecuencia tiene usar `wal_level = minimal` sobre las copias físicas anteriores?
d) Redacta la lista de pasos posteriores, en orden.
e) Con `--data-only` sobre tablas con claves foráneas aparecen errores. Explica qué hace `--disable-triggers` y su riesgo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Repite el trabajo: carga, índices, validación de restricciones y WAL. |
| T2 | Una entrada por objeto con tipo, propietario, sección y dependencias; para ordenar y paralelizar. |
| T3 | Restaura dentro de una base existente; crea la base con su nombre original y restaura en ella. |
| T4 | Evita colisiones con objetos añadidos a `template1`. |
| T5 | Roles, tablespaces, extensiones, versión, codificación, espacio y permisos. |
| T6 | Continúa y lo resume al final: puede faltar una restricción sin que nadie lo note. |
| T7 | `--single-transaction`, tar y entrada estándar: varias conexiones y acceso aleatorio al archivo. |
| T8 | La tabla y sus datos; no índices, restricciones ni *triggers*. |
| T9 | Recoger estadísticas con `ANALYZE` o `vacuumdb --analyze-in-stages`. |
| P1 | a) 165 min. b) 100 min: carga e índice de T1 son consecutivos. c) No. d) 85 min: los dos índices en paralelo tras la carga. e) `maintenance_work_mem` y `max_parallel_maintenance_workers`. |
| P2 | a) `pg_restore -l`, editar la lista, `createdb -T template0`, `pg_restore -L`, validar y copiar. b) Permite comparar y filtrar sin mezclar datos. c) Secuencia, valor por defecto o tipos, claves, índices, *triggers*, permisos y esquema. d) Lo cambiado desde las 02:00; solo por otras fuentes, como tablas relacionadas o la aplicación. e) Si se usó `CASCADE`, sus claves foráneas desaparecieron; filas huérfanas. |
| P3 | a) Distinto de cero; no sin revisar. b) Propiedad y permisos; integridad en riesgo; faltan tipos y tablas dependientes. c) Restaurar globales; buscar duplicados y su causa, como un cambio de *collation*; instalar la extensión. d) `--exit-on-error` o `--single-transaction`. e) Recuentos, restricciones e índices comparados con el origen y prueba de la aplicación. |
| P4 | a) `pg_restore -l`, editar y `pg_restore --no-owner --no-privileges --no-tablespaces -j 4 -L …`. b) `TABLE DATA … auditoria`; no la línea `TABLE`. c) El destino: elimina objetos. d) Selección y paralelismo; `psql -v ON_ERROR_STOP=1 --single-transaction`. e) Datos personales reales: enmascarar antes de abrir el acceso. |
| P5 | a) `-j`, `maintenance_work_mem`, `max_wal_size`, `synchronous_commit`, autovacuum u otros, con su efecto. b) Ante un fallo se repite la restauración. c) El WAL no sirve para avanzar desde ellas: nueva copia base. d) Revisar errores, `VACUUM (ANALYZE)`, revertir ajustes, copia física, validar y abrir. e) Desactiva también la validación de claves: quedan posibles filas huérfanas bajo responsabilidad del DBA. |
