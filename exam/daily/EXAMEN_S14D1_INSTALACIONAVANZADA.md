# Examen diario — Semana 14, Día 1: Instalación avanzada

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 14, Día 1: *Instalación avanzada*), `FUNDAMENTALS/S14D1_INSTALACION_AVANZADA.md`.
- **Motores involucrados:** PostgreSQL (versión de la comunidad sobre Linux).
- **Temas incluidos (nivel de planificación e instalación):**
  - Versiones mayores y menores; ciclo de publicación, soporte de 5 años y licencia.
  - Distribuciones de PostgreSQL y métodos de instalación (paquetes de la distribución, PGDG, compilación, contenedores, operadores, servicio gestionado).
  - Componentes de una instalación (servidor, cliente, `libpq`, contrib, JIT, desarrollo, extensiones).
  - Paquetes PGDG en Red Hat (rutas, servicio, módulo AppStream) y en Debian (`postgresql-common`, clúster `main`, `pg_wrapper`).
  - Opciones de compilación y `pg_config`.
  - Qué ocurre al instalar los paquetes; actualizaciones menores; requisitos de instalación para actualizaciones mayores.
  - Configuración regional e intercalaciones (libc, ICU, builtin) y riesgos de cambiar las bibliotecas.
  - Memoria compartida y SO (páginas enormes, THP, *overcommit*, `RemoveIPC`).
  - Planificación previa, separación de volúmenes, sumas de verificación, entornos sin Internet, consideraciones de contenedores, automatización.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Varios clústeres por servidor → Semana 14, Día 2; `initdb` en detalle → Semana 14, Día 3; `pg_ctl` y `systemd` → Semana 14, Día 4; directorios del clúster → Semana 14, Día 5.
  - `postgresql.conf`, memoria y conexiones → Semana 15; roles, `pg_hba.conf` y TLS → Semana 16.
  - Copias de seguridad → Semanas 40 y 41; replicación → Semanas 44 a 46.
  - Automatización con Ansible → Semana 56; Docker, Kubernetes y operadores → Semanas 57 a 59; servicios gestionados → Semanas 61 y 62.
  - Ejecución de `pg_upgrade` y migraciones → Semana 64.

---

## Sección teórica

1. Explica la diferencia entre versión mayor y versión menor de PostgreSQL desde la versión 10. ¿Qué implica cada una para el formato de los datos y para el procedimiento de actualización?

2. Describe el ciclo de publicación y la política de soporte del proyecto. ¿Qué consecuencias tiene para planificar una instalación nueva y sus actualizaciones?

3. Compara los métodos de instalación: paquetes de la distribución, repositorios PGDG, compilación y contenedores. ¿Cuándo es adecuado cada uno?

4. ¿Por qué se dice que la instalación (binarios) es independiente de los clústeres? Enumera los componentes de una instalación.

5. Compara la instalación PGDG en Red Hat y en Debian: rutas de binarios, ubicación de la configuración, creación del clúster, servicio y herramientas.

6. ¿Para qué sirve `pg_config`? ¿Qué opciones de compilación son imprescindibles o recomendables en producción y cuáles no deben usarse?

7. Explica por qué la intercalación afecta a los índices y el riesgo de cambiar de versión de glibc o ICU. ¿Qué aporta el proveedor builtin?

8. Explica las recomendaciones sobre páginas enormes, THP, *overcommit* y `RemoveIPC` para un servidor de PostgreSQL.

9. ¿Por qué se recomienda separar el WAL en un volumen propio? Enumera los demás volúmenes que conviene separar y el motivo.

---

## Sección práctica

**Ejercicio 1. Planificación.** Una organización va a instalar PostgreSQL para una aplicación nueva en RHEL 9, sin acceso a Internet en los servidores.

a) ¿Qué criterios usarías para elegir la versión mayor?
b) ¿Qué fuente de paquetes recomendarías y cómo la harías disponible sin Internet? ¿Qué verificación no debe omitirse?
c) ¿Qué paso es necesario en RHEL 9 antes de usar PGDG y por qué?
d) Enumera los paquetes que instalarías para un servidor con `pg_stat_statements`, JIT y la extensión pg_cron.
e) Indica dónde quedarán los binarios, el directorio de datos por defecto, el servicio y la configuración.
f) Enumera cinco áreas de decisión de la planificación previa.

**Ejercicio 2. Debian frente a Red Hat.** Un DBA acostumbrado a Red Hat instala `postgresql-17` en Ubuntu.

a) ¿Qué ocurre automáticamente que no ocurría en Red Hat?
b) ¿Dónde buscará la configuración y dónde estará realmente?
c) ¿Qué riesgo tiene el clúster creado automáticamente y cómo lo evitarías?
d) ¿Qué herramientas de `postgresql-common` usaría para listar, crear y controlar clústeres?
e) ¿Qué hace `pg_wrapper`?

**Ejercicio 3. Actualizaciones.** Analiza:

a) Describe los pasos de una actualización menor de 17.2 a 17.5. ¿Por qué hay que leer las notas de todas las versiones intermedias?
b) ¿Por qué hay que reiniciar y en qué orden se actualiza una configuración con réplicas?
c) ¿Cuál es la vuelta atrás de una actualización menor?
d) ¿Qué requisitos de instalación tiene `pg_upgrade` para pasar de la 16 a la 17?
e) Un clúster 16 sin sumas de verificación se va a actualizar a la 18. ¿Qué hay que tener en cuenta?
f) ¿Qué riesgo tiene trasladar un clúster a un servidor con otra versión del SO y cómo se detecta?

**Ejercicio 4. Sistema operativo y contenedores.** Indica la causa y la corrección:

a) Tras cerrar la sesión SSH del usuario `postgres`, el servidor falla por pérdida de semáforos.
b) El OOM killer termina un proceso de PostgreSQL y todas las conexiones se reinician.
c) El servidor sufre picos de latencia atribuidos a la compactación de memoria.
d) Un contenedor de PostgreSQL falla en consultas paralelas por falta de memoria compartida.
e) Un contenedor es terminado por cgroups bajo carga.
f) Se cambia la etiqueta de la imagen de `postgres:16` a `postgres:17` y el contenedor no arranca.

**Ejercicio 5. Estandarización.** Diseña el estándar de instalación de la organización.

a) ¿Qué elementos debe documentar el estándar?
b) ¿Qué comprobarías automáticamente tras cada instalación?
c) ¿Qué herramientas de infraestructura como código podrías usar y qué ventaja aportan?
d) ¿Qué debe registrar el inventario?
e) ¿Qué ventaja tienen los directorios versionados de PGDG para las actualizaciones mayores?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mayor (17): funcionalidades y posible cambio de formato; requiere pg_upgrade, volcado o replicación. Menor (.4): correcciones sin cambio de formato; se sustituyen los binarios y se reinicia. |
| T2 | Una mayor al año, menores trimestrales, 5 años de soporte. Elegir una reciente (con una o dos menores en entornos conservadores), planificar la mayor antes del EOL y aplicar las menores con regularidad. |
| T3 | Distribución: integrada, pero pocas versiones. PGDG: todas las versiones, menores rápidas, paralelas. Compilación: control total con mantenimiento propio. Contenedores: reproducibles, con retos de almacenamiento y actualización. |
| T4 | Una instalación puede servir a varios clústeres. Servidor, cliente, libpq, contrib, JIT, desarrollo, documentación y extensiones de terceros. |
| T5 | RH: `/usr/pgsql-17/bin`, configuración en PGDATA, sin clúster creado, `postgresql-17.service`, `postgresql-17-setup`. Debian: `/usr/lib/postgresql/17/bin`, `/etc/postgresql/17/main`, clúster main creado e iniciado, `postgresql@17-main`, `pg_lsclusters`, etc. |
| T6 | Muestra las opciones de compilación (diagnóstico, compilar extensiones). Imprescindible o recomendable: openssl, systemd, lz4/zstd, icu, debug. No usar: cassert; cambiar blocksize o segsize. |
| T7 | El orden de los índices de texto depende de la intercalación; si cambia la biblioteca (glibc 2.28), los índices pueden quedar corruptos y devolver resultados erróneos, y hay que reindexar. builtin es estable entre plataformas. |
| T8 | Páginas enormes con shared_buffers grandes (`try`/`on`, tamaño calculado). THP desactivado. `overcommit_memory=2` frente al OOM killer. Usuario de sistema para que RemoveIPC no borre la memoria compartida. |
| T9 | E/S secuencial y sensible a la latencia; si se llena, el servidor se detiene, y aislado no le afecta el crecimiento de los datos. Datos, temporales, logs, archivado y copias. |
| P1 | a) Soporte restante, funcionalidades, compatibilidad de extensiones y aplicaciones. b) PGDG con réplica interna (reposync/Pulp/Satellite, Nexus) y firmas GPG. c) `dnf module disable postgresql` para no mezclar fuentes. d) `postgresql17`, `-server`, `-libs`, `-contrib`, `-llvmjit`, `pg_cron_17`. e) `/usr/pgsql-17/bin`, `/var/lib/pgsql/17/data`, `postgresql-17.service`, configuración en PGDATA. f) Versión, fuente, SO, almacenamiento, seguridad, clúster, extensiones, topología. |
| P2 | a) Se crea e inicia el clúster 17/main. b) En `/etc/postgresql/17/main`, no en el directorio de datos. c) Locale, codificación, ubicación o sumas no planificadas: desactivarlo en `createcluster.conf` y crearlo a mano. d) pg_lsclusters, pg_createcluster, pg_ctlcluster. e) Ejecuta el cliente de la versión adecuada al clúster. |
| P3 | a) Notas → actualizar paquetes y extensiones → reiniciar → acciones adicionales; pueden exigir reconstruir índices. b) Los procesos usan los binarios antiguos; réplicas primero y luego el primario (o conmutar). c) Reinstalar los binarios anteriores. d) Binarios de ambas versiones, mismas extensiones y clúster nuevo compatible. e) Deben coincidir las sumas: `--no-data-checksums` o activarlas antes. f) glibc o ICU distintas corrompen índices de texto: advertencias de versión de intercalación; reindexar y `REFRESH COLLATION VERSION`. |
| P4 | a) RemoveIPC con un usuario no de sistema: crearlo como usuario de sistema. b) El postmaster reinicia todos los procesos: overcommit=2. c) THP: desactivarlo. d) /dev/shm de 64 MB: `--shm-size`. e) shared_buffers + work_mem×conexiones superan el límite: dimensionar. f) Cambio de formato: pg_upgrade o el mecanismo del operador. |
| P5 | a) Versiones, rutas, puertos, nombres de clústeres, parámetros base, extensiones, usuarios. b) Versión, opciones de compilación, extensiones, parámetros del SO, permisos, servicio. c) Ansible, Terraform, Salt, Puppet: instalaciones reproducibles y revisadas. d) Versión y clústeres por servidor con fecha de EOL. e) Instalar la nueva versión junto a la antigua sin conflictos. |
