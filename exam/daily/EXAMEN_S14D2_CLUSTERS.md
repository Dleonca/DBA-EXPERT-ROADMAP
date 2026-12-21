# Examen diario — Semana 14, Día 2: Clusters

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 14, Día 2: *Clusters*), `FUNDAMENTALS/S14D2_CLUSTERS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación (CDB/PDB).
- **Temas incluidos (nivel de diseño y operación):**
  - Jerarquía clúster–base–esquema y su aislamiento.
  - Catálogos compartidos frente a catálogos locales y sus consecuencias (roles, extensiones, `pg_dump` frente a `pg_dumpall --globals-only`).
  - Bases plantilla (`template1`, `template0`, `postgres`).
  - Identidad de un clúster (`PGDATA`, puerto, identificador del sistema, `cluster_name`, versión mayor).
  - El clúster como unidad de operación; recursos que comparten las bases.
  - Varios clústeres en un servidor: motivos, inconvenientes y gestión en Debian (`postgresql-common`) y Red Hat.
  - Comparación con Oracle; conexión a una base; `CREATE DATABASE` por dentro; memoria con varios clústeres.
  - Criterios de diseño (esquemas, bases, clústeres); límites por base y rol; privilegios iniciales; monitoreo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `initdb` en detalle → Semana 14, Día 3; unidades de `systemd` → Semana 14, Día 4; estructura de `PGDATA` → Semana 14, Día 5.
  - Parámetros de memoria y conexiones → Semana 15; roles, privilegios y `pg_hba.conf` → Semana 16.
  - Tablespaces y VACUUM → Semana 17; congelamiento y *wraparound* → Semanas 28 y 30.
  - Arquitectura CDB/PDB de Oracle → Semana 18.
  - Copias y PITR → Semanas 40 y 41; replicación → Semanas 44 y 45; PgBouncer → Semana 50.

---

## Sección teórica

1. Describe la jerarquía clúster, base de datos y esquema. ¿De qué se aísla cada nivel? ¿Puede una sesión consultar objetos de otra base del mismo clúster?

2. Distingue los catálogos compartidos de los locales. ¿Qué consecuencias tiene para los roles, los privilegios sobre objetos, las extensiones y las copias lógicas?

3. Explica la función de `template1`, `template0` y `postgres`. ¿Cuándo hay que usar `template0`?

4. ¿Qué elementos identifican a un clúster? ¿Qué particularidad tiene el identificador del sistema respecto a las copias y réplicas? ¿Para qué sirve `cluster_name`?

5. ¿Qué operaciones tienen granularidad de clúster y cuáles de base? ¿Cuál es la consecuencia más importante para la recuperación?

6. ¿Qué recursos comparten las bases de un clúster y qué implica cada uno?

7. Compara las razones para separar aplicaciones en clústeres distintos con las razones para usar varias bases en un clúster. ¿Qué inconvenientes tienen varios clústeres por servidor?

8. Compara un clúster de PostgreSQL con una CDB de Oracle. ¿Por qué la analogía solo es válida a grandes rasgos?

9. Describe los pasos de una conexión a una base del clúster. ¿Por qué los *poolers* agrupan conexiones por pareja base-usuario?

---

## Sección práctica

**Ejercicio 1. Diseño.** Indica si usarías esquemas, bases o clústeres, y justifícalo:

a) Módulos de ventas, inventario y contabilidad de un ERP que se consultan entre sí.
b) Dos aplicaciones independientes con el mismo equipo de operación y la misma ventana de mantenimiento.
c) Una aplicación certificada solo en PostgreSQL 15 y otra que necesita la 17.
d) Una aplicación con requisitos de PITR independientes de otra aplicación.
e) Un SaaS con 5.000 clientes pequeños.
f) Un sistema de nóminas con requisitos de aislamiento fuerte de seguridad.

**Ejercicio 2. Recursos compartidos.** Un clúster aloja las bases `erp`, `informes` y `web`.

a) Un proceso de carga en `informes` retrasa la réplica de las tres bases. ¿Por qué?
b) La aplicación `web` agota las conexiones y `erp` no puede conectar. ¿Qué mecanismos aplicarías?
c) Los analistas de `informes` necesitan más `work_mem` y un tiempo máximo de sentencia. ¿Cómo lo configurarías sin afectar al resto?
d) Hay que recuperar solo la base `erp` a las 10:00 de ayer. Describe el procedimiento.
e) Hay que aplicar una versión menor que exige reiniciar. ¿A quién afecta?
f) ¿Qué consultarías para conocer la actividad, las conexiones y la edad de congelamiento por base?

**Ejercicio 3. Plantillas y creación de bases.** Analiza:

a) Un DBA instaló `pg_trgm` en `template1`. ¿Qué efecto tiene?
b) Se necesita una base con una configuración regional distinta de la de `template1`. ¿Qué hay que hacer y por qué?
c) `CREATE DATABASE nueva TEMPLATE plantilla_app` falla porque hay sesiones conectadas. ¿Por qué?
d) Explica la diferencia entre las estrategias `WAL_LOG` y `FILE_COPY`.
e) ¿Puede ejecutarse `CREATE DATABASE` dentro de una transacción?

**Ejercicio 4. Varios clústeres en un servidor.** Se crea un segundo clúster de la versión 17 en un servidor que ya tiene uno.

a) En Debian, ¿qué herramienta usarías para crearlo, listarlo y controlarlo? ¿Dónde se decide si arranca con el sistema?
b) En Red Hat, ¿qué pasos son necesarios (servicio, datos, puerto, SELinux, cortafuegos)?
c) El servidor tiene 128 GB. El clúster A tiene `shared_buffers` de 24 GB y el B de 16 GB. ¿Qué debes planificar en conjunto? ¿Qué ocurre con las páginas enormes?
d) ¿Cómo distinguirías los procesos de cada clúster en `ps`?
e) ¿Cómo comprobarías desde una sesión a qué clúster estás conectado?

**Ejercicio 5. Seguridad.** En un clúster con varias aplicaciones:

a) ¿Qué privilegios tiene `PUBLIC` sobre una base nueva y qué cambió en PostgreSQL 15 respecto al esquema `public`?
b) ¿Qué endurecimiento aplicarías por base y en `pg_hba.conf`?
c) Un rol de la aplicación A puede conectarse a la base de la aplicación B. ¿Por qué ocurre?
d) ¿Por qué los nombres de rol deben ser únicos en todo el clúster y qué implica para la convención de nombres?
e) ¿Cómo copiarías los roles y tablespaces al migrar el clúster con copias lógicas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Clúster: aislado por completo. Base: una sesión se conecta a una sola (otra solo con fdw o dblink). Esquema: espacio de nombres combinable en las consultas. |
| T2 | Compartidos: `pg_database`, `pg_authid`, `pg_tablespace`… Locales: `pg_class`, `pg_proc`, `pg_extension`… Roles globales; privilegios por base; extensiones con CREATE EXTENSION por base; pg_dump por base y globales con pg_dumpall -g. |
| T3 | template1: plantilla por defecto (lo que se instale se hereda). template0: intacta, sin conexiones, para otra codificación o locale. postgres: base vacía de conexión, sin función especial. |
| T4 | PGDATA, puerto/socket, identificador del sistema, cluster_name, versión mayor, timeline. Copias y réplicas comparten el identificador. cluster_name aparece en ps y es el application_name de las réplicas. |
| T5 | Clúster: arranque, parámetros, shared_buffers, WAL, basebackup, PITR, streaming, pg_upgrade. Base: pg_dump, replicación lógica, VACUUM. No se recupera físicamente una base sola. |
| T6 | Procesos de fondo, shared_buffers, max_connections, WAL, horizonte parcial, contador de XID, configuración, roles y versión. Un problema o carga de una base afecta a todas. |
| T7 | Clústeres: versiones, ciclos de vida, recuperación y replicación independientes, recursos, seguridad. Bases: eficiencia y administración simple. Inconvenientes: memoria compartida sumada, puertos, monitoreo y copias multiplicados, competencia por CPU y E/S. |
| T8 | Ambos contienen varias bases, pero las bases de PG no se recuperan ni se mueven físicamente por separado y los roles son globales; las PDB tienen PITR, unplug/plug y usuarios locales. |
| T9 | Puerto → postmaster crea un backend → pg_hba → CONNECT y datallowconn → vinculado a la base toda la sesión. Una conexión solo sirve para una base. |
| P1 | a) Esquemas. b) Bases. c) Clústeres (versiones). d) Clústeres (PITR por clúster). e) Esquemas o columna de inquilino. f) Clústeres o servidores distintos. |
| P2 | a) WAL compartido. b) `ALTER DATABASE/ROLE … CONNECTION LIMIT`, conexiones reservadas. c) `ALTER DATABASE informes SET work_mem` / `ALTER ROLE … IN DATABASE … SET statement_timeout`. d) PITR del clúster completo en otro lugar y extraer erp (pg_dump). e) A todas las bases. f) `pg_stat_database`, `pg_stat_activity` por datname, `age(datfrozenxid)`. |
| P3 | a) Todas las bases nuevas creadas desde template1 la tendrán. b) TEMPLATE template0, porque los índices de texto dependen del locale. c) La plantilla no debe tener sesiones durante la copia. d) WAL_LOG copia bloque a bloque con WAL (por defecto desde 15); FILE_COPY copia archivos con checkpoints. e) No. |
| P4 | a) pg_createcluster / pg_lsclusters / pg_ctlcluster; `start.conf`. b) Unidad adicional o drop-in con su PGDATA, initdb, puerto distinto y cluster_name, etiquetas SELinux y puerto en SELinux y firewall. c) Suma de memorias compartidas + memoria privada de las conexiones + caché del SO; `nr_hugepages` para ambos. d) cluster_name en el título de los procesos. e) `cluster_name`, `data_directory`, `port`, `pg_control_system()`. |
| P5 | a) CONNECT y TEMPORARY; desde 15 sin CREATE en public, que pertenece a pg_database_owner. b) REVOKE CONNECT FROM PUBLIC y GRANT a los roles de la aplicación; reglas por base y rol en pg_hba. c) Los roles son globales y PUBLIC tiene CONNECT. d) Son objetos globales: prefijos por aplicación. e) `pg_dumpall --globals-only`. |
