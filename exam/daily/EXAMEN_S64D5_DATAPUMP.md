# Examen diario — Semana 64, Día 5: Data Pump

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 64, Día 5: *Data Pump*), `FUNDAMENTALS/S64D5_DATA_PUMP.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de uso y diagnóstico):**
  - Arquitectura, directorios y trabajos.
  - Modos y parámetros.
  - Consistencia de la exportación.
  - Paralelismo y rendimiento.
  - Cambios de esquema y tablespace.
  - Seguridad, control y errores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Migración entre motores → Semana 64, Día 6 (no se evalúa).
  - Cifrado y protección de datos en profundidad → Semanas 65 y 72.
  - Exportación básica, RMAN (Semana 42), undo y redo (Semana 33), migraciones Oracle (Semana 64, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Dónde se escriben los archivos de Data Pump y por qué importa?

2. ¿Para qué sirve la tabla maestra?

3. ¿Qué ocurre si se cierra la terminal durante una exportación?

4. ¿Es consistente una exportación por defecto? Explica.

5. ¿Por qué `FLASHBACK_TIME` puede provocar `ORA-01555`?

6. ¿Por qué se usa `%U` con `PARALLEL`?

7. ¿Por qué Data Pump no sustituye a RMAN?

8. ¿Qué ventaja y qué límite tiene `NETWORK_LINK`?

9. ¿Por qué hay que proteger un archivo de volcado?

---

## Sección práctica

**Ejercicio 1. Elegir el parámetro.** Indica cuál usas para:

a) Exportar solo la estructura
b) Importar `FACT` como `FACT_PRE`
c) Ver las sentencias sin ejecutarlas
d) Exportar solo las facturas de 2026
e) Llevar datos de 19c a una versión 12.2
f) No importar estadísticas

**Ejercicio 2. Preparar y exportar.**

a) Escribe la creación del directorio y sus permisos.
b) Escribe un archivo de parámetros para `FACT` y `COMUN`, consistente, con 8 procesos y archivos de 10 GB.
c) Escribe la orden sin exponer la contraseña.
d) `PARALLEL=8` usa `DUMPFILE=fact.dmp`. ¿Qué problema hay?
e) ¿Cómo estimas el tamaño antes de empezar?

**Ejercicio 3. Importar en preproducción.**

a) Escribe los parámetros para cambiar esquema y tablespaces.
b) `FACT_PRE.FACTURAS` ya existe. Compara `SKIP`, `APPEND`, `TRUNCATE` y `REPLACE`.
c) Los datos incluyen correos reales. ¿Cómo los proteges?
d) Escribe tres tareas posteriores.
e) `DISABLE_ARCHIVE_LOGGING:Y` no reduce el redo en una base con Data Guard. Explica.

**Ejercicio 4. Controlar un trabajo.** `EXP_FACT_MIGRA` afecta a producción a las 08:00.

a) Escribe la consulta que muestra su estado.
b) Escribe cómo te conectas al trabajo y reduces los procesos.
c) Escribe cómo lo detienes para continuar por la noche.
d) ¿Qué diferencia hay entre `STOP_JOB` y `KILL_JOB`?
e) Un trabajo antiguo aparece como `NOT RUNNING`. ¿Qué compruebas antes de limpiarlo?

**Ejercicio 5. Diagnosticar.**

a) `ORA-39002`, `ORA-39070` y `ORA-29283` al empezar
b) `ORA-01555` tras cinco horas
c) `ORA-39083` por un rol inexistente
d) `ORA-12899` al importar en AL32UTF8
e) Los datos cargan en 40 minutos y los índices en 5 horas. ¿Qué cambias?
f) Un informe muestra líneas de facturas sin su factura. La exportación se hizo con usuarios activos y sin `FLASHBACK`. Explica y corrige.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | En el servidor de la base: ruta y permisos deben existir allí. |
| T2 | Guarda el avance y permite reanudar. |
| T3 | El trabajo sigue en el servidor. |
| T4 | Cada tabla sí; el conjunto no. |
| T5 | Necesita versiones antiguas durante toda la exportación. |
| T6 | Crea archivos para que escriban varios procesos. |
| T7 | No aplica redo ni recupera a un instante. |
| T8 | Sin archivos intermedios; depende de la red. |
| T9 | Puede contener todos los datos y estructuras. |
| P1 | a) `CONTENT=METADATA_ONLY`. b) `REMAP_SCHEMA`. c) `SQLFILE`. d) `QUERY`. e) `VERSION`. f) `EXCLUDE=STATISTICS`. |
| P2 | a) `CREATE DIRECTORY` y lectura y escritura. b) Esquemas, directorio, `%U`, tamaño, paralelismo y `FLASHBACK_TIME`. c) `PARFILE` y contraseña interactiva. d) Un solo archivo limita la escritura. e) `ESTIMATE_ONLY`. |
| P3 | a) `REMAP_SCHEMA` y `REMAP_TABLESPACE`. b) Omitir, añadir, vaciar y cargar, o eliminar y recrear. c) `REMAP_DATA` u otra herramienta antes de dar acceso. d) Estadísticas, recompilar y buscar objetos no válidos. e) `FORCE LOGGING` obliga a registrar los cambios. |
| P4 | a) `DBA_DATAPUMP_JOBS`. b) `ATTACH` y `PARALLEL=n`. c) `STOP_JOB` y más tarde `START_JOB`. d) Se puede continuar; se cancela definitivamente. e) Que nadie quiera reanudarlo y su tabla maestra. |
| P5 | a) Directorio, ruta y permisos del sistema. b) Undo, retención, horario o rapidez. c) Crear el rol y repetir lo necesario. d) El texto crece: ampliar columnas o usar caracteres. e) Más paralelismo y memoria, o crearlos aparte. f) Cada tabla refleja otro momento: usar SCN o tiempo común. |
