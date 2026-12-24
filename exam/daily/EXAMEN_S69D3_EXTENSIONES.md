# Examen diario — Semana 69, Día 3: Extensiones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 69, Día 3: *Extensiones*), `FUNDAMENTALS/S69D3_EXTENSIONES.md`.
- **Motores involucrados:** PostgreSQL, con una comparación breve con Oracle Database.
- **Temas incluidos (nivel de operación y gobierno):**
  - Partes de una extensión.
  - Disponible, instalada y precargada.
  - Instalación, actualización y eliminación.
  - Réplicas, copias y actualizaciones mayores.
  - Seguridad y servicios gestionados.
  - Extensiones propias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - FDW → Semana 69, Día 4; datos externos → Día 5.
  - Gestión de cambios → Semana 71; auditorías y riesgos → Semana 72.
  - `pg_stat_statements` (Semana 40), réplicas (Semana 44), automatización (Semana 56), nube (Semanas 61 y 62), `pg_upgrade` (Semana 64) y auditoría (Semana 65) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una extensión disponible, instalada y precargada?

2. ¿Una extensión instalada en una base de datos sirve para todas? Explica.

3. ¿Por qué algunas extensiones exigen reiniciar el servidor?

4. ¿Por qué hay que instalar el paquete también en las réplicas?

5. ¿Qué contiene el archivo de control?

6. ¿Qué diferencia hay entre actualizar el paquete y ejecutar `ALTER EXTENSION ... UPDATE`?

7. ¿Qué guarda `pg_dump` de una extensión?

8. ¿Por qué una extensión en C es un riesgo mayor que una función SQL?

9. ¿Cómo obtiene Oracle funciones que en PostgreSQL aportan las extensiones?

---

## Sección práctica

**Ejercicio 1. Elegir la extensión.** Indica una para cada necesidad y si requiere precarga:

a) Encontrar las consultas que más tiempo consumen
b) Programar un trabajo cada noche
c) Comprobar la integridad de índices
d) Probar si un índice ayudaría sin crearlo
e) Buscar vectores parecidos

**Ejercicio 2. Instalar en un clúster.** Hay un primario y dos réplicas. Se quiere usar `pg_stat_statements`.

a) Escribe los pasos en orden, indicando en qué nodos se hace cada uno.
b) Escribe la orden que la crea en un esquema dedicado.
c) La vista existe, pero consultarla da error porque la biblioteca no está cargada. ¿Qué faltó?
d) ¿Por qué no hace falta ejecutar `CREATE EXTENSION` en las réplicas físicas?
e) ¿Cómo haces que esté en las bases de datos que se creen en el futuro?

**Ejercicio 3. Inventariar y actualizar.**

a) Escribe una consulta que compare versión instalada y versión disponible.
b) ¿Por qué no basta con ejecutarla en una sola base de datos?
c) Escribe la orden de actualización a la versión 0.8.0 de `vector`.
d) ¿Qué lees y pruebas antes?
e) Alguien propone `DROP EXTENSION postgis CASCADE` y volver a crearla. ¿Qué se perdería?

**Ejercicio 4. Preparar una migración.** Un servidor PostgreSQL 15 usa `pgaudit`, `pg_cron` y una extensión propia en C. Se quiere pasar a la versión 17 en un servicio gestionado.

a) Escribe la lista de comprobaciones.
b) El servicio no admite la extensión propia. Da tres opciones.
c) En una actualización con `pg_upgrade --check` falta una biblioteca. ¿Qué haces?
d) ¿Qué ocurre al restaurar un volcado si la extensión no está disponible?
e) ¿Qué ejecutas después de la actualización?

**Ejercicio 5. Gobernar y proteger.**

a) Un desarrollador pide `plpython3u` para leer archivos. ¿Qué riesgo tiene y qué respondes?
b) Un usuario sin permisos de superusuario ha instalado una extensión. ¿Cómo es posible y cómo lo controlas?
c) Un fallo en una extensión en C reinicia todas las conexiones. Explica.
d) Escribe cinco datos de un catálogo de extensiones aprobadas.
e) Una extensión útil no recibe cambios desde hace cuatro años. ¿Qué decides?
f) Quieres repartir vistas de administración entre 30 servidores. Describe tu extensión y sus archivos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Archivos presentes; creada en una base; cargada al arrancar. |
| T2 | No: se crea en cada base. |
| T3 | Reservan memoria o cambian el servidor al arrancar. |
| T4 | El WAL no copia los archivos del sistema. |
| T5 | Versión, esquema, dependencias y permisos. |
| T6 | Cambia archivos; cambia objetos de la base. |
| T7 | La orden de creación, no sus objetos internos. |
| T8 | Se ejecuta dentro del servidor y puede detenerlo. |
| T9 | Opciones, packs y paquetes del fabricante, según licencia. |
| P1 | a) `pg_stat_statements`, sí. b) `pg_cron`, sí. c) `amcheck`, no. d) `hypopg`, no. e) `pgvector`, no. |
| P2 | a) Paquete y precarga en todos, reinicio controlado y creación en el primario. b) `CREATE EXTENSION ... SCHEMA`. c) `shared_preload_libraries` y reinicio. d) El catálogo llega por WAL. e) Crearla en `template1`. |
| P3 | a) `pg_extension` con `pg_available_extensions`. b) Es distinta por base. c) `ALTER EXTENSION vector UPDATE TO '0.8.0'`. d) Notas, compatibilidad y ensayo con copia. e) Columnas e índices que dependen de ella. |
| P4 | a) Inventario, versiones, precarga, permisos y alternativas. b) Rehacer en SQL, mover a la aplicación o elegir otro servicio. c) Instalar versión compatible o retirar su uso. d) Falla su creación y lo que dependa. e) Actualizar extensiones, `ANALYZE` y pruebas. |
| P5 | a) Acceso al sistema; proponer alternativa fuera de la base. b) Es de confianza y tenía `CREATE`: revisar permisos. c) Se protege la memoria compartida. d) Versión, responsable, motivo, origen y bases. e) No adoptarla o preparar sustitución. f) Control, SQL inicial, SQL de cambio y `Makefile`. |
