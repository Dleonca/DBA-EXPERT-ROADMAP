# Examen diario — Semana 9, Día 1: Linux y kernel

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 9, Día 1: *Linux y kernel*), `FUNDAMENTALS/S9D1_LINUX_KERNEL.md`.
- **Motores involucrados:** Linux como plataforma, con su relación con PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y de configuración básica para el DBA):**
  - Componentes del sistema operativo y distribución; espacio del kernel y de usuario; llamadas al sistema (`fsync`, `mmap`, `futex`…), `strace` y `perf`.
  - Kernel monolítico modular y subsistemas relevantes.
  - Procesos, hilos, memoria virtual y caché de páginas (introducción).
  - IPC: memoria compartida System V y POSIX/`mmap`, semáforos, futex, señales, `ipcs`/`ipcrm`.
  - Parámetros del kernel (`sysctl`, `/etc/sysctl.d/`) y familias `kernel.*`, `vm.*`, `fs.*`, `net.*`.
  - Límites por proceso (`nofile`, `nproc`, `memlock`…) en `limits.conf` frente a unidades de `systemd`.
  - Cómo atraviesan el kernel las operaciones de la base; doble almacenamiento en caché; `fsync` y durabilidad (incluido el comportamiento ante errores).
  - OOM killer, `overcommit_memory` y `oom_score_adj`; interfaces `/proc`, `/sys` y log del kernel.
  - Distribuciones, certificación, RHCK/UEK y paquetes de preinstalación.
  - Memoria compartida de PostgreSQL (`mmap` + segmento candado) frente a Oracle (System V con ASMM, `/dev/shm` con AMM; `ORA-27102`).
  - Valores típicos de parámetros; páginas enormes frente a THP (introducción); arranque hasta el servicio.
  - Versiones del kernel; planificador; cgroups y contenedores; SELinux; responsabilidades compartidas, todo a nivel introductorio.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procesos, señales y `systemd` en detalle → Semana 9, Día 2.
  - Usuarios, permisos y SELinux en detalle → Semana 9, Día 3.
  - Sistemas de archivos, E/S y opciones de montaje → Semana 9, Día 4.
  - Memoria, páginas enormes, NUMA y CPU en detalle → Semana 9, Día 5.
  - Redes y TCP/IP → Semana 10.
  - Instalación de PostgreSQL y Oracle → Semanas 14 y 18; parámetros de memoria → Semanas 15 y 18.
  - Benchmarking, IOPS y capacity planning → Semanas 38 y 39; ASM → Semanas 34 y 49.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica la separación entre espacio del kernel y espacio de usuario. ¿Qué protege? ¿Qué es una llamada al sistema y por qué las bases de datos intentan minimizarlas en los caminos críticos?

2. Explica qué significa que Linux sea un kernel monolítico modular. Relaciona tres subsistemas del kernel con aspectos concretos de una base de datos.

3. ¿Qué es la caché de páginas y por qué un servidor Linux parece tener "poca memoria libre"? Explica el **doble almacenamiento en caché** de PostgreSQL y cómo lo evita Oracle.

4. Compara la memoria compartida System V y la memoria POSIX/`mmap`. ¿Cuál usa PostgreSQL para `shared_buffers` y para qué sirve su pequeño segmento System V? ¿Cuál usa Oracle con ASMM y con AMM?

5. Explica cómo se consultan y modifican los parámetros del kernel, y cómo se hacen permanentes. Describe las cuatro familias de parámetros relevantes.

6. Explica los límites de recursos por proceso, los valores blando y duro, y por qué configurar los límites solo en `limits.conf` no afecta a un servicio arrancado por `systemd`.

7. Explica por qué la latencia de `fsync` determina la latencia del `COMMIT`. ¿Qué ocurre si el almacenamiento miente sobre sus escrituras? ¿Qué problema tiene el comportamiento de Linux ante errores de `fsync`?

8. Explica la sobreasignación de memoria y el OOM killer. ¿Qué consecuencias tiene matar un backend de PostgreSQL o un proceso de segundo plano de Oracle? Enumera las medidas habituales.

9. Explica la diferencia entre páginas enormes y páginas enormes transparentes (THP). ¿Por qué las páginas enormes reducen el consumo de las tablas de páginas con una SGA grande?

---

## Sección práctica

**Ejercicio 1. Recorrer el kernel.** Describe lo que ocurre en el kernel en cada operación:

a) Un cliente se conecta a PostgreSQL.
b) Un backend lee un bloque que no está en `shared_buffers` (caso de acierto y de fallo en la caché de páginas).
c) Se confirma una transacción.
d) Un proceso espera un bloqueo de la base.
e) ¿Qué indican `%sy` y `%wa` en `top` o `mpstat`? ¿Qué podría significar un `%sy` muy alto?

**Ejercicio 2. Preparar un servidor para Oracle.** Debes preparar Oracle Linux 9 para Oracle 19c con una SGA de 64 GB y unos 500 procesos.

a) ¿Qué hace el paquete `oracle-database-preinstall-19c` y qué debe revisar el DBA después?
b) ¿Qué parámetros `kernel.*` deben permitir la SGA y los semáforos? ¿Qué errores aparecerían si fueran insuficientes?
c) ¿Por qué se recomienda ASMM con páginas enormes en lugar de AMM?
d) ¿Qué límite de recursos es necesario para usar páginas enormes con la SGA y dónde se configura si la base la arranca `systemd`?
e) ¿Qué diferencia hay entre RHCK y UEK, y por qué importa la certificación?

**Ejercicio 3. Diagnóstico de incidentes.** Indica la causa probable según el material y qué revisarías:

a) PostgreSQL reinicia todas las conexiones de madrugada sin intervención de nadie.
b) Oracle no arranca y muestra `ORA-27102: out of memory` en un servidor con RAM suficiente.
c) Tras una caída de Oracle, quedan segmentos de memoria compartida huérfanos.
d) Se configuró `nofile = 65536` en `limits.conf`, pero el servicio de la base sigue limitado a 1024 descriptores.
e) Una base en un contenedor con límite de memoria es terminada aunque el host tenga memoria libre.
f) PostgreSQL no puede acceder a su directorio de datos tras moverlo a una ruta no estándar, aunque los permisos de usuario son correctos.

**Ejercicio 4. Configuración de memoria para PostgreSQL.** Un servidor dedicado a PostgreSQL tiene 128 GB de RAM.

a) Explica por qué se dimensiona `shared_buffers` en una fracción de la RAM y el papel de `effective_cache_size`.
b) ¿Por qué la documentación recomienda `vm.overcommit_memory = 2` y qué cambia en el comportamiento ante falta de memoria?
c) ¿Cómo se protege al postmaster del OOM killer en la unidad de `systemd`?
d) ¿Necesita PostgreSQL moderno ajustar `kernel.shmmax`? ¿Por qué?
e) ¿Qué consulta de configuración informa del tamaño de memoria compartida necesario para calcular las páginas enormes?

**Ejercicio 5. Responsabilidades y cambios.** Analiza:

a) El equipo de sistemas quiere aplicar una actualización de kernel. ¿Qué papel tiene el DBA? ¿Requiere reinicio? ¿Qué tecnologías permiten parches en caliente?
b) ¿Por qué un "kernel 5.14" de RHEL 9 puede incluir funciones de kernels mucho más recientes?
c) Un compañero propone desactivar SELinux porque PostgreSQL no puede usar un puerto no estándar. ¿Qué es lo correcto?
d) ¿Dónde consultarías los parámetros de arranque del kernel vigentes y el log del kernel tras una caída?
e) Reparte entre administrador de sistemas y DBA: parámetros del kernel, páginas enormes, opciones de montaje y diagnóstico de un OOM.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Kernel con acceso total; procesos con privilegios restringidos: un fallo de proceso no corrompe el kernel ni a otros procesos. Una syscall es una transición controlada con coste; las bases agrupan escrituras y usan E/S asíncrona. |
| T2 | Subsistemas dentro del kernel (rendimiento), con módulos cargables. Ejemplos: memoria y caché/OOM/huge pages; VFS y bloques para archivos y latencia; IPC para la SGA; planificador para procesos por conexión. |
| T3 | Contenido de archivos en memoria que el kernel cede si hace falta. PG cachea el mismo bloque en `shared_buffers` y en la page cache; Oracle usa `O_DIRECT` o ASM. |
| T4 | System V (`shmget`, limitado por `shmmax`/`shmall`) frente a `mmap` anónimo o `/dev/shm`. PG usa `mmap` y el segmento System V como candado contra dos postmasters sobre el mismo directorio. Oracle: System V con ASMM, `/dev/shm` con AMM. |
| T5 | `sysctl`/`/proc/sys`; permanentes en `/etc/sysctl.d/` con `sysctl --system`. `kernel.*` (shm, sem), `vm.*` (swappiness, dirty, overcommit, hugepages), `fs.*` (file-max, aio), `net.*`. |
| T6 | Límites heredados: blando vigente y duro máximo; `ulimit` o `/proc/PID/limits`. `limits.conf` lo aplica PAM a sesiones; `systemd` usa `LimitNOFILE=` y similares. |
| T7 | El COMMIT espera el `fsync` del WAL o redo. Si el dispositivo miente, se pierden datos confirmados o se corrompe la base. Linux puede descartar páginas tras un error y reportarlo una sola vez: PG 12+ hace PANIC y recupera desde el WAL. |
| T8 | Las reservas exceden la RAM; al agotarse, el OOM killer mata el proceso con mayor puntuación. PG reinicia todas las conexiones y recupera; en Oracle cae la instancia. Medidas: dimensionar, `overcommit_memory = 2` en PG, `oom_score_adj`/`OOMScoreAdjust`, revisar `dmesg`. |
| T9 | Huge pages: reservadas, de 2 MB o 1 GB, no intercambiables, menos entradas en tablas de páginas y menos fallos de TLB. THP: automáticas con compactación, desaconsejadas para bases de datos. Cada proceso mapea la SGA con sus propias entradas: con 4 KB son decenas de GB; con 2 MB, mucho menos. |
| P1 | a) La pila TCP acepta y se hace `fork`. b) `pread` → VFS → page cache: copia en memoria, o lectura de bloques con el proceso en estado D. c) `write` + `fsync` del WAL esperando al dispositivo. d) Duerme en semáforo o futex y el planificador ejecuta otro. e) Tiempo en kernel y espera de E/S; un `%sy` alto puede indicar llamadas excesivas o contención. |
| P2 | a) Dependencias, usuario y grupos, sysctl y límites; revisar y completar las huge pages. b) `shmmax`/`shmall`/`shmmni` y `sem`; `ORA-27102`, `ORA-27300..302`. c) AMM usa `/dev/shm`, incompatible con huge pages. d) `memlock`, con `LimitMEMLOCK=` en la unidad. e) Kernel compatible con RH frente al de Oracle (Ksplice); soporte en combinaciones certificadas. |
| P3 | a) OOM killer mató un backend: revisar `dmesg`/`journalctl -k`. b) `shmmax`/`shmall`/`sem` insuficientes o huge pages. c) `ipcs`/`ipcrm`. d) El servicio no lee `limits.conf`: usar `LimitNOFILE` en la unidad. e) OOM del cgroup. f) Etiquetas de SELinux: `semanage fcontext` y `restorecon`. |
| P4 | a) Alrededor del 25 %, dejando la page cache como segundo nivel; `effective_cache_size` informa al optimizador. b) Sin sobreasignación, la reserva falla en el proceso que la pide en lugar de activar el OOM killer. c) `OOMScoreAdjust=-1000`. d) No: usa `mmap`. e) `shared_memory_size_in_huge_pages`. |
| P5 | a) El DBA está informado, valida la certificación y prueba; requiere reinicio salvo Ksplice, kpatch o Livepatch. b) Retroportes. c) Configurar las etiquetas (`semanage port`). d) `/proc/cmdline`; `dmesg -T`/`journalctl -k`. e) Sistemas aplica; el DBA define, calcula y verifica; ambos colaboran en el diagnóstico. |
