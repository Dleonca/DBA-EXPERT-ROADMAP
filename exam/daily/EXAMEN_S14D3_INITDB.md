# Examen diario — Semana 14, Día 3: initdb

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 14, Día 3: *initdb*), `FUNDAMENTALS/S14D3_INITDB.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de decisión y ejecución):**
  - Requisitos de ejecución (usuario, directorio vacío, permisos, configuraciones regionales, espacio).
  - Opciones principales (`-D`, `-X`, `-U`, `-A`, `-E`, `--locale`, `--locale-provider`, `-k`, `--wal-segsize`, `-g`, `-c`...).
  - Codificación (`UTF8`, heredadas, `SQL_ASCII`).
  - Configuración regional y sus categorías (`LC_COLLATE`, `LC_CTYPE` y las modificables).
  - Proveedor de intercalación (libc, ICU, builtin, `C`) y estrategia de intercalación por defecto estable.
  - Autenticación inicial (riesgo de `trust`).
  - Archivos que intervienen (`postgres.bki`, scripts, plantillas) y lo que crea `initdb` (`pg_control`, `PG_VERSION`, bases, configuración).
  - Paso a paso (*bootstrap*, modo de usuario único, `template0`/`postgres`, sincronización).
  - Envoltorios de las distribuciones y del contenedor oficial.
  - Cambios posteriores sobre decisiones de `initdb` y su coste.
  - Decisiones recomendadas para producción; estándar documentado; relación con réplicas y copias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arranque y parada con `pg_ctl` y `systemd` → Semana 14, Día 4; estructura detallada de `PGDATA` → Semana 14, Día 5.
  - Parámetros de `postgresql.conf` → Semana 15.
  - Métodos de autenticación y `pg_hba.conf` en detalle → Semana 16.
  - Internals del WAL y del catálogo → Semanas 27 y 29.
  - `pg_basebackup` y réplicas → Semanas 40 y 44.
  - Contenedores → Semana 57; migración con `pg_upgrade` → Semana 64.

---

## Sección teórica

1. Enumera los requisitos para ejecutar `initdb` y el motivo de cada uno. ¿Por qué nunca como `root`?

2. Explica las opciones `-D`, `-X`, `-A`, `-k`, `--wal-segsize` y `-g`. ¿Qué valor se aplica a la autenticación si no se indica `-A`?

3. ¿Por qué se recomienda `UTF8`? ¿Por qué `SQL_ASCII` no es realmente una codificación y qué riesgo tiene?

4. Explica las categorías de la configuración regional. ¿Cuáles no pueden cambiarse en una base existente y por qué?

5. Compara los proveedores libc, ICU y builtin. ¿Por qué se dice que el proveedor de intercalación es la decisión más duradera?

6. Describe la estrategia de usar una intercalación estable por defecto e intercalaciones lingüísticas solo donde se necesitan. ¿Qué ventaja tiene?

7. ¿Qué crea `initdb`? Explica el contenido de `global/pg_control` y de `postgresql.auto.conf`.

8. Describe los pasos internos de `initdb`, incluidos el modo *bootstrap* y el modo de usuario único. ¿Cómo elige `initdb` los valores iniciales de `max_connections` y `shared_buffers`?

9. ¿Por qué una réplica física no se crea con `initdb`? ¿Qué propiedades hereda una réplica o un clúster restaurado desde una copia física?

---

## Sección práctica

**Ejercicio 1. Diseñar el `initdb` de producción.** Un clúster PostgreSQL 17 en RHEL 9 tendrá los datos en `/pgdata/17/erp` y el WAL en `/pgwal/17/erp`; la aplicación necesita ordenar nombres en español solo en algunos informes.

a) Enumera las opciones que usarías y justifica cada una.
b) ¿Qué proveedor y configuración regional por defecto elegirías y cómo atenderías el orden en español?
c) ¿Qué métodos de autenticación inicial fijarías?
d) ¿Cómo pasarías estas opciones mediante el envoltorio de PGDG y por qué conviene usarlo?
e) ¿Qué verificarías tras la creación y dónde lo registrarías?
f) ¿Cuándo elegirías segmentos de WAL de 64 MB?

**Ejercicio 2. Errores de `initdb`.** Indica la causa probable y la corrección:

a) `initdb: error: cannot be run as root`.
b) `initdb: error: directory "/pgdata/17/erp" exists but is not empty`.
c) `invalid locale name: "es_CO.UTF-8"`.
d) `encoding "LATIN1" does not match locale "es_CO.UTF-8"`.
e) El clúster se creó con la advertencia `enabling "trust" authentication for local connections`.
f) Una herramienta de copias que se ejecuta con otro usuario no puede leer el directorio de datos.

**Ejercicio 3. Cambios posteriores.** Indica el procedimiento y su coste:

a) Activar sumas de verificación en un clúster de 2 TB con dos réplicas.
b) Mover el WAL a otro volumen.
c) Cambiar la codificación de una base de `LATIN1` a `UTF8`.
d) Cambiar el proveedor de intercalación por defecto del clúster.
e) Cambiar el tamaño de segmento de WAL. ¿Qué precauciones tomarías?

**Ejercicio 4. Envoltorios.** Compara cómo se inicializa un clúster en:

a) Red Hat con PGDG (comando y variable de opciones).
b) Debian con `pg_createcluster` (opciones y archivo de valores por defecto).
c) El contenedor oficial (cuándo se ejecuta y qué variables usa).
d) ¿Qué hay que ajustar después si se ejecuta `initdb` directamente en lugar del envoltorio?

**Ejercicio 5. Decisiones e intercalación.** Analiza:

a) Un clúster se creó con libc en RHEL 7 y se traslada con réplica física a RHEL 9. ¿Qué riesgo hay y por qué?
b) ¿Qué riesgo similar tiene ICU?
c) ¿Qué ventajas e inconvenientes tiene la configuración regional `C` para los usuarios y el rendimiento?
d) Al cargar con `pg_dump` los datos de un clúster en otro creado con `initdb`, ¿tienen el mismo identificador del sistema? ¿Por qué importa?
e) Al hacer `pg_upgrade` de un clúster 16 sin sumas de verificación a uno 18, ¿qué opción de `initdb` hay que usar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Usuario propietario (el servidor rechaza root; propiedad de los archivos), directorio vacío (no sobrescribe), permisos 0700/0750, locale generado en el SO, espacio. |
| T2 | Directorio de datos; WAL externo con enlace; métodos de pg_hba; sumas de verificación; tamaño de segmento; acceso de grupo de lectura. Sin -A se usa trust. |
| T3 | Representa todo Unicode. SQL_ASCII no valida ni convierte: codificaciones mezcladas imposibles de interpretar. |
| T4 | COLLATE (orden), CTYPE (clasificación), MESSAGES/MONETARY/NUMERIC/TIME (modificables como parámetros). COLLATE y CTYPE se fijan por base porque los índices de texto dependen de ellos. |
| T5 | libc depende de glibc; ICU es rica y versionada; builtin es estable y no lingüística. Cambiarla exige un clúster nuevo o migrar los datos. |
| T6 | Estable (builtin C.UTF-8 o C) por defecto e ICU en las columnas o consultas que lo necesitan: menos riesgo ante cambios del SO y menos índices afectados. |
| T7 | Directorios, PG_VERSION, pg_control, catálogos compartidos, template0/1, postgres, superusuario, configuración, pg_hba e ident, WAL inicial. pg_control: identificador, versión del catálogo, tamaños, sumas, estado. auto.conf vacío para ALTER SYSTEM. |
| T8 | Comprobaciones → directorios → PG_VERSION → pruebas de parámetros → postgresql.conf → bootstrap con postgres.bki → modo single (superusuario, vistas, information_schema, intercalaciones…) → template0 y postgres → pg_hba → sync. Arranca pruebas para elegir el mayor valor admitido (hasta 100 y 128 MB). |
| T9 | Se copia el primario con pg_basebackup: hereda el identificador, las sumas, el tamaño de segmento y los locales. |
| P1 | a) `-D`, `-X /pgwal/…`, `-E UTF8`, provider, `-k`, `--auth-local=peer --auth-host=scram-sha-256`, `-c cluster_name=…`. b) builtin C.UTF-8 (o C) por defecto e ICU es-x-icu en las columnas o consultas de informes. c) peer y scram-sha-256. d) `PGSETUP_INITDB_OPTIONS` con postgresql-17-setup: coherente con el servicio y las rutas. e) pg_controldata y pg_database, registrados en el estándar. f) Sistemas con mucho WAL (menos archivos y archivado). |
| P2 | a) Ejecutar como postgres. b) Vaciarlo o usar otro directorio. c) Generar el locale en el SO. d) Usar UTF8 o un locale compatible. e) Corregir pg_hba (peer/scram) y recargar. f) Usar `-g` (0750) o grupo. |
| P3 | a) `pg_checksums --enable` con el clúster detenido; reescribe todo (horas); en cada nodo o reconstruir las réplicas. b) Detener, mover y crear el enlace: parada breve. c) Base nueva desde template0 y volcado/carga o replicación lógica. d) Clúster nuevo y migración completa. e) `pg_resetwal --wal-segsize` tras un apagado limpio y con copia previa: último recurso. |
| P4 | a) `postgresql-17-setup initdb` con `PGSETUP_INITDB_OPTIONS`. b) `pg_createcluster 17 nombre -- opciones` o `createcluster.conf`. c) El entrypoint lo ejecuta si el volumen está vacío: `POSTGRES_INITDB_ARGS`, `POSTGRES_INITDB_WALDIR`, `POSTGRES_USER`/`PASSWORD`. d) El servicio (PGDATA) y la configuración. |
| P5 | a) Cambio de orden en glibc 2.28: índices de texto corruptos que hay que reindexar. b) Cambios de versión de ICU obligan también a reindexar. c) Rápido y estable, pero con orden poco natural (mayúsculas primero, acentos al final). d) No: es un clúster distinto; importa para réplicas y herramientas que lo identifican. e) `--no-data-checksums` (o activarlas antes en el antiguo). |
