# Examen diario — Semana 17, Día 1: Tablespaces PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 17, Día 1: *Tablespaces PostgreSQL*), `FUNDAMENTALS/S17D1_TABLESPACES.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de diseño y operación):**
  - Tablespaces predefinidos (`pg_default`, `pg_global`).
  - Creación, modificación, eliminación y cambio de ubicación; privilegio `CREATE`.
  - Dónde se crean los objetos (`TABLESPACE`, `default_tablespace`, tablespace por defecto de la base, `temp_tablespaces`); los índices no heredan el tablespace.
  - Tablespace de una base (`ALTER DATABASE ... SET TABLESPACE`); opciones de coste por tablespace.
  - Catálogo y estructura física (subdirectorio de versión y `pg_upgrade`).
  - Movimiento de objetos (`ALTER TABLE ... SET TABLESPACE`, `ALL IN TABLESPACE`, `REINDEX CONCURRENTLY ... TABLESPACE`, `pg_repack`, particiones).
  - Tablespaces, copias y réplicas (`--tablespace-mapping`, `CREATE TABLESPACE` en réplicas, pérdida de un volumen, `--no-tablespaces`).
  - Creación de un objeto y movimiento de una tabla por dentro; temporales con varios tablespaces.
  - Cuándo usarlos; riesgos operativos; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Almacenamiento físico de las relaciones → Semana 17, Día 2; páginas y tuplas → Semana 17, Día 3; VACUUM → Semanas 17 (Días 4 y 5).
  - Tablespaces, datafiles y cuotas de Oracle → Semana 20.
  - Reindexación y bloat en mantenimiento → Semana 24.
  - Copias con `pg_basebackup` → Semana 40; réplicas físicas → Semana 44.
  - Particionamiento → Semana 68; operaciones en línea → Semana 71.

---

## Sección teórica

1. ¿Qué contienen `pg_default` y `pg_global`? ¿Puede usarse `pg_global` para objetos de usuario?

2. Enumera los requisitos de `CREATE TABLESPACE` y su efecto físico. ¿Por qué no existe `ALTER TABLESPACE ... LOCATION` y cómo se cambia la ubicación?

3. ¿Cuándo se puede eliminar un tablespace? ¿Por qué no basta con vaciarlo en la base actual?

4. Explica los mecanismos que determinan dónde se crea un objeto. ¿Heredan los índices el tablespace de su tabla?

5. ¿Cómo reparte `temp_tablespaces` la E/S temporal? ¿Para qué se usa?

6. ¿Para qué sirven las opciones de coste por tablespace? Da un ejemplo de su uso.

7. ¿Por qué la estructura física incluye un subdirectorio `PG_<versión>_<catversion>`?

8. Compara los métodos de movimiento de objetos entre tablespaces y su bloqueo. ¿Qué implica mover una tabla grande con `ALTER TABLE ... SET TABLESPACE`?

9. Explica las implicaciones de los tablespaces para las copias físicas, las réplicas y la pérdida de un volumen.

---

## Sección práctica

**Ejercicio 1. Diseño.** Un servidor tiene un volumen NVMe para datos activos, un volumen de alta capacidad en discos lentos para datos históricos y un volumen rápido dedicado a temporales.

a) ¿Qué tablespaces crearías y con qué opciones de coste?
b) ¿Qué privilegios concederías y a quién?
c) ¿Cómo configurarías el uso del volumen de temporales?
d) ¿Cómo harías que las particiones históricas nuevas se creen en el tablespace adecuado?
e) ¿Qué riesgos operativos añade este diseño y cómo los mitigarías?

**Ejercicio 2. Movimientos.** Analiza:

a) Hay que mover una tabla de 200 GB a otro tablespace en producción sin parar la aplicación. ¿Qué opciones tienes?
b) ¿Cómo moverías solo los índices de una tabla sin bloquear las escrituras?
c) ¿Qué efecto tiene en el WAL y en las réplicas mover una tabla?
d) Hay que mover todas las tablas de un tablespace a otro en una base. ¿Qué comando usarías y qué aporta `NOWAIT`?
e) Una base completa debe pasar a otro tablespace por defecto. ¿Qué requisitos y coste tiene?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) `DROP TABLESPACE historico` falla aunque en la base actual está vacío.
b) Un usuario recibe un error de permisos al crear una tabla sin cláusula `TABLESPACE`.
c) Tras un `CREATE TABLESPACE` en el primario, una réplica física detiene la aplicación del WAL.
d) Una restauración en el entorno de pruebas falla porque no existen las rutas de los tablespaces.
e) El volumen de un tablespace se ha perdido. ¿Puede descartarse el tablespace y seguir funcionando?
f) Un tablespace lleno detiene las escrituras de una aplicación.

**Ejercicio 4. Copias y restauraciones.** Analiza:

a) ¿Cómo restaurarías una copia de `pg_basebackup` en formato `plain` en otro servidor con rutas distintas?
b) ¿Cómo restaurarías un volcado lógico en un servidor sin los tablespaces del origen?
c) ¿Por qué dos clústeres del mismo servidor no pueden compartir una ruta de tablespace, salvo en un caso?
d) ¿Qué ocurre si un tablespace se crea dentro de `PGDATA`?

**Ejercicio 5. Criterios y comparación.** Analiza:

a) Valora cada uso: almacenamiento heterogéneo, temporales dedicados, separar índices de tablas, organizar los objetos de cada aplicación, cuotas por aplicación, copia parcial del clúster.
b) ¿Cuándo son normalmente innecesarios los tablespaces?
c) Compara los tablespaces de PostgreSQL y Oracle en naturaleza, obligatoriedad, organización interna, cuotas, transporte y recuperación.
d) ¿Por qué no conviene trasladar prácticas de tablespaces de Oracle a PostgreSQL?
e) ¿Qué funciones y catálogos usarías para inventariar los tablespaces, su ubicación, su tamaño y los objetos que contienen?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | pg_default: base/ (bases y objetos por defecto); pg_global: global/ (catálogos compartidos). pg_global no admite objetos de usuario. |
| T2 | Superusuario, directorio existente, vacío, del usuario postgres, ruta absoluta, fuera de transacción. Crea PG_<v>_<cat> y el enlace en pg_tblspc. Para cambiarla: detener, mover y actualizar el enlace. |
| T3 | Solo vacío en todas las bases del clúster, porque cada base tiene su subdirectorio en él. |
| T4 | Cláusula TABLESPACE, default_tablespace, tablespace por defecto de la base, temp_tablespaces. No: los índices usan el indicado, default_tablespace o el de la base. |
| T5 | Elige uno al azar por transacción y rota entre ellos; para tablas y archivos temporales en volúmenes dedicados. |
| T6 | Que el optimizador conozca cada almacenamiento: históricos con random_page_cost 4 y NVMe con 1.1. |
| T7 | Para que en pg_upgrade el clúster antiguo y el nuevo compartan la ubicación sin mezclar archivos. |
| T8 | SET TABLESPACE: ACCESS EXCLUSIVE durante la copia; ALL IN TABLESPACE: bloqueos sucesivos; REINDEX CONCURRENTLY TABLESPACE y pg_repack: bloqueos breves. La tabla queda indisponible durante la copia. |
| T9 | La copia física incluye todos (tar uno por tablespace; plain en las mismas rutas o con -T); las réplicas necesitan las rutas; la pérdida de un volumen daña el clúster y obliga a recuperar desde copia. |
| P1 | a) nvme (random_page_cost 1.1, eic alto), historico (4), temp. b) GRANT CREATE a erp_owner (y temp a quien corresponda). c) temp_tablespaces = 'temp'. d) Tablespace de la tabla padre como valor por defecto de las particiones nuevas (o cláusula TABLESPACE). e) Más puntos de fallo, rutas que hay que mapear, monitoreo: documentar, monitorizar y usar las mismas rutas por entorno. |
| P2 | a) pg_repack con tablespace o ventana de mantenimiento. b) REINDEX CONCURRENTLY … TABLESPACE. c) WAL proporcional al tamaño, archivado y retraso de las réplicas. d) ALTER TABLE ALL IN TABLESPACE a SET TABLESPACE b; NOWAIT falla en lugar de esperar los bloqueos. e) ALTER DATABASE SET TABLESPACE: sin conexiones y con copia física (lento). |
| P3 | a) Tiene objetos en otras bases. b) default_tablespace sin CREATE: conceder o cambiar el parámetro. c) La ruta no existe en la réplica: crearla o mapearla. d) Usar --tablespace-mapping o --no-tablespaces. e) No: recuperar desde copia. f) Monitorizar y ampliar el volumen. |
| P4 | a) `pg_basebackup -T antigua=nueva` (o ajustar los enlaces). b) `pg_restore --no-tablespaces`. c) Colisión de archivos; excepto pg_upgrade gracias al subdirectorio de versión. d) Problemas con copias y herramientas (PostgreSQL lo advierte). |
| P5 | a) Legítimo; legítimo; poco útil; no (para eso están esquemas y bases); no hay cuotas; no es posible. b) Con volúmenes ampliables en la nube, LVM o SAN. c) PG: directorio, opcional, un archivo por relación, sin cuotas, sin transporte, recuperación del clúster; Oracle: lógico con datafiles, obligatorio, segmentos, cuotas, transportables, recuperación por archivo. d) La diferencia conceptual es grande. e) pg_tablespace, pg_tablespace_location, pg_tablespace_size, pg_class.reltablespace, pg_database.dattablespace. |
