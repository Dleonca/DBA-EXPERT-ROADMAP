# Examen diario — Semana 3, Día 2: Arquitectura de Oracle Database

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 3, Día 2: *Oracle arquitectura*), `FUNDAMENTALS/S3D2_ORACLE_ARQUITECTURA.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL no se evalúa.
- **Temas incluidos (nivel conceptual y de arquitectura general):**
  - Database frente a instance.
  - SGA y sus componentes: buffer cache, shared pool, redo log buffer, large pool y pools opcionales.
  - PGA, UGA y la idea general de la gestión automática de memoria.
  - Proceso cliente, proceso servidor y procesos en segundo plano (DBWn, LGWR, CKPT, SMON, PMON, ARCn, LREG, entre otros).
  - Dedicated server frente a shared server.
  - Estructuras físicas: data files, control files, online y archived redo logs, temp files, SPFILE y PFILE.
  - Estructuras lógicas: tablespace → segmento → extent → bloque.
  - Multitenant: CDB, `CDB$ROOT`, `PDB$SEED`, PDB, usuarios comunes y locales, servicios.
  - Flujo de una consulta y de un DML; undo, redo, `COMMIT` y checkpoint.
  - Recuperación de instancia y los estados NOMOUNT, MOUNT y OPEN.
  - Diccionario de datos, vistas `V$`, ARCHIVELOG y FRA; RAC, Data Guard y RMAN solo como identificación de su propósito.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Instancia frente a base de datos como comparación entre motores → Semana 3, Día 3.
  - Procesos y memoria frente al sistema operativo → Semana 3, Día 4.
  - Comparación de motores → Semana 3, Día 5.
  - PL/SQL → Semana 8.
  - Transacciones, aislamiento y locks → Semana 11.
  - Instalación, creación de instancias, SGA/PGA y procesos background en la práctica → Semana 18.
  - SQL*Plus, parámetros, SPFILE/PFILE, startup y shutdown en la práctica, alert log → Semana 19.
  - Tablespaces, datafiles, control files, redo y undo (administración) → Semana 20.
  - Usuarios, roles y privilegios → Semana 21.
  - Diccionario y vistas dinámicas en la práctica → Semana 23.
  - Internals de memoria y de undo/redo → Semanas 31 y 33.
  - Procesamiento SQL, parsing y CBO → Semana 32.
  - RMAN y recuperación → Semanas 42 y 43; Data Guard → Semanas 47 y 48; RAC → Semana 49.
  - No se pide escribir consultas ni comandos.

---

## Sección teórica

1. Explica la diferencia entre **database** e **instance** en Oracle. ¿Por qué puede existir una instancia iniciada sin la base de datos abierta?

2. Describe la función del **Database Buffer Cache** y la del **Shared Pool**. ¿Por qué el uso de variables bind se relaciona con la eficiencia del Shared Pool?

3. Explica la diferencia crítica entre **DBWn** y **LGWR**. ¿Por qué la durabilidad de un `COMMIT` se apoya en LGWR y no en DBWn?

4. Compara **PGA** y **UGA**. ¿Dónde se ubica la UGA en *dedicated server* y dónde en *shared server*, y por qué importa?

5. Explica la jerarquía lógica **tablespace → segmento → extent → bloque** y su relación con los data files. ¿Por qué un tablespace no es un data file?

6. ¿Qué contiene un **control file** y por qué se recomienda multiplexarlo? ¿Qué ocurre si se pierden todas sus copias?

7. Compara **redo** y **undo** según su propósito, uso principal, almacenamiento y procesos relacionados. ¿Por qué no son intercambiables?

8. Describe los estados **NOMOUNT**, **MOUNT** y **OPEN**. ¿Qué archivo se lee o se abre en cada uno?

9. En la arquitectura multitenant, explica el papel de `CDB$ROOT`, `PDB$SEED` y las PDB. ¿Por qué una PDB no equivale a una instancia independiente?

---

## Sección práctica

**Ejercicio 1. Clasificar componentes.** Clasifica cada elemento como *memoria (SGA o PGA)*, *proceso*, *archivo físico* o *estructura lógica*, y explica su función en una línea:

a) Library Cache
b) CKPT
c) Online redo log group
d) Extent
e) SQL Work Area
f) SPFILE
g) SMON
h) Temp file
i) Segmento de undo
j) LREG

**Ejercicio 2. Recorrido de un DML.** Una aplicación ejecuta:

```sql
UPDATE employees SET salary = salary * 1.05 WHERE department_id = 10;
COMMIT;
```

a) Describe en orden lo que ocurre desde la recepción hasta la confirmación, indicando dónde intervienen el undo, el redo, el buffer cache, LGWR y DBWn.
b) Mientras la transacción está abierta, otra sesión consulta esos empleados. ¿Qué valores ve y qué mecanismo lo permite?
c) La instancia cae inmediatamente después del `COMMIT`. Explica qué hace Oracle al abrir de nuevo (roll forward y roll back).
*(Ejemplo ilustrativo del material; no se pide ejecutarlo.)*

**Ejercicio 3. Diagnóstico de situaciones.** Indica la causa probable según el material y la acción o riesgo que el DBA debe considerar:

a) Una consulta de reporte de dos horas falla con `ORA-01555: snapshot too old`.
b) La base deja de aceptar cambios y el archivado se detiene; la Fast Recovery Area está al 100 %.
c) Un DBA crea usuarios y tablas y luego descubre que la aplicación no los ve; se había conectado a la CDB.
d) Tras reiniciar el servidor, la aplicación no puede usar su PDB aunque la instancia está iniciada.
e) Los tres miembros de cada grupo de redo están en el mismo disco físico.

**Ejercicio 4. Modelo de conexión.** Una empresa tiene 3.000 sesiones de una aplicación web con actividad intermitente y otra aplicación batch con 20 sesiones de procesamiento intensivo.

a) Explica cómo funcionan *dedicated server* y *shared server*.
b) Razona qué modelo podría evaluarse para cada aplicación y qué precaución señala el material.
c) Explica cómo cambia la ubicación de la memoria de sesión en cada caso.

**Ejercicio 5. Creencias erróneas.** Explica por qué cada afirmación es incorrecta:

a) "Con ARCHIVELOG activado ya no necesitamos backups."
b) "RAC y Data Guard son lo mismo: ambos dan alta disponibilidad."
c) "CKPT escribe los bloques sucios en los data files."
d) "Si cada PDB es una base de datos independiente, cada una tiene su propia SGA."
e) "Después de `COMMIT`, los cambios ya están escritos en los data files."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Database = archivos físicos. Instance = SGA, PGA y procesos. En NOMOUNT la instancia existe sin control file abierto, y los archivos existen aunque la instancia esté detenida. |
| T2 | Buffer cache = caché de bloques, con dirty buffers que DBWn escribe después. Shared pool = library cache, data dictionary cache y SQL compartido. Las variables bind permiten reutilizar cursores y reducen el parse. |
| T3 | LGWR escribe redo; DBWn escribe bloques. El commit espera a que LGWR persista el redo, y los bloques pueden escribirse después. |
| T4 | PGA = memoria privada del proceso (work areas, áreas SQL privadas). UGA = estado de la sesión: en la PGA con dedicated server, en la SGA (large o shared pool) con shared server. Afecta al consumo de memoria y a la escalabilidad. |
| T5 | Un segmento pertenece a un tablespace y sus extents pueden estar en varios data files de ese tablespace. El tablespace es lógico, el data file es físico, y cada data file pertenece a un solo tablespace. |
| T6 | Contiene nombre e identificador, data files, redo logs, checkpoints y metadatos para montar. Se multiplexa porque es imprescindible para MOUNT; perder todas las copias impide montar y exige una recuperación especializada. |
| T7 | Redo: rehacer, para recuperación y durabilidad, en buffer y redo logs, mediante LGWR y ARCn. Undo: revertir y dar consistencia de lectura, en el undo tablespace. Son necesarios ambos. |
| T8 | NOMOUNT: lee PFILE/SPFILE, asigna la SGA e inicia procesos. MOUNT: abre el control file. OPEN: abre data files y redo logs, con recuperación si procede. |
| T9 | Root = metadatos y usuarios comunes, no datos de negocio. Seed = plantilla. PDB = base portable con su diccionario lógico. Todas comparten la SGA y los procesos de la CDB. |
| P1 | a) SGA/shared pool (SQL y planes compartidos). b) Proceso (coordina checkpoints y actualiza cabeceras y control file). c) Archivo físico (redo, log switch). d) Lógica (bloques contiguos asignados de una vez). e) PGA (sort y hash). f) Archivo (parámetros binarios). g) Proceso (recuperación de instancia). h) Archivo (temporal, temporary tablespace). i) Lógica (undo). j) Proceso (registro en el listener). |
| P2a | Parse y validación → localizar bloques (cache o lectura) → generar undo → generar redo → modificar en memoria (dirty) → `COMMIT`: LGWR escribe redo → DBWn escribe después. |
| P2b | Ve los valores anteriores, reconstruidos con undo (consistencia de lectura) y sin esperar. |
| P2c | Roll forward con redo para aplicar lo confirmado y roll back de lo no confirmado. Interviene SMON. |
| P3a | El undo necesario fue sobrescrito; revisar la retención de undo. |
| P3b | La FRA llena detiene el archivado; requiere dimensionamiento, monitorización y retención. |
| P3c | Contenedor equivocado: verificar servicio y contenedor actual antes de operar. |
| P3d | La PDB no se abre automáticamente si no se configuró así. |
| P3e | Un único dominio de fallo: un fallo del disco pierde el grupo completo. Hay que multiplexar en ubicaciones independientes. |
| P4a | Dedicated: un proceso por conexión. Shared: dispatchers y colas con un conjunto de servidores compartidos. |
| P4b | Shared server puede evaluarse para muchas sesiones intermitentes; dedicated para el batch intensivo. Shared server no es automáticamente más rápido: debe evaluarse. |
| P4c | UGA en la PGA (dedicated) o en la SGA, large pool (shared). |
| P5 | a) Hacen falta backups válidos más archived logs. b) RAC: varias instancias sobre una base, frente a fallos de nodo. Data Guard: standby para desastres. c) CKPT actualiza cabeceras; DBWn escribe. d) Comparten la instancia. e) Se persiste el redo; DBWn escribe después. |
