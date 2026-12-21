# Examen diario — Semana 19, Día 3: SPFILE y PFILE

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 19, Día 3: *SPFILE y PFILE*), `FUNDAMENTALS/S19D3_SPFILE_PFILE.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de operación y recuperación):**
  - PFILE (sintaxis, prefijo de instancia, lectura por el cliente, `IFILE`).
  - SPFILE (formato binario, escritura por la instancia, ubicación, consulta).
  - Orden de búsqueda al arrancar; PFILE de redirección.
  - Conversiones (`CREATE SPFILE FROM PFILE`, `CREATE PFILE FROM SPFILE`, `FROM MEMORY`).
  - SPFILE en ASM, RAC, Oracle Restart y Data Guard.
  - Copias del SPFILE (copia automática de RMAN, `BACKUP SPFILE`, exportación periódica).
  - Recuperación de un SPFILE perdido o con un valor que impide arrancar.
  - Escritura del SPFILE por `ALTER SYSTEM`; qué ocurre en `STARTUP` con cada archivo.
  - PFILE frente a SPFILE; buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Fases de arranque y modos de parada → Semana 19, Día 4; alert log → Semana 19, Día 5.
  - ASM en profundidad → Semana 34.
  - RMAN (configuración, copias, restauración) → Semanas 42 y 43.
  - Data Guard → Semanas 47 y 48; RAC y Clusterware → Semana 49.

---

## Sección teórica

1. Describe la sintaxis de un PFILE y el significado de `*.parametro` frente a `ERP1.parametro`. ¿Quién lee el PFILE en `STARTUP PFILE=` y qué implica?

2. ¿Por qué no se guardan en el PFILE los cambios de `ALTER SYSTEM`? ¿Qué alcance es posible con una instancia arrancada desde PFILE?

3. Describe el SPFILE: formato, quién lo lee y escribe, dónde puede estar y cómo se consulta. ¿Por qué no debe editarse con un editor de texto?

4. ¿En qué orden busca la instancia el archivo de parámetros al arrancar sin indicarlo? ¿Qué cambia con Oracle Restart o RAC?

5. ¿Qué es un PFILE de redirección y cuándo se usa?

6. Explica `CREATE SPFILE FROM PFILE`, `CREATE PFILE FROM SPFILE` y `CREATE PFILE/SPFILE FROM MEMORY`. ¿Para qué sirve cada una?

7. ¿Cómo se configura el SPFILE en RAC y en Data Guard?

8. ¿Qué mecanismos de copia del SPFILE existen?

9. Describe cómo escribe `ALTER SYSTEM ... SCOPE = BOTH` en el SPFILE. ¿Qué ocurre si el SPFILE no es accesible en ese momento?

---

## Sección práctica

**Ejercicio 1. Recuperación.** Describe el procedimiento para cada situación:

a) El SPFILE se borró por error con la instancia en marcha.
b) El SPFILE se perdió con la instancia detenida y hay copia automática de RMAN.
c) No hay ninguna copia del SPFILE.
d) Tras `ALTER SYSTEM SET sga_target = 400G SCOPE = SPFILE` la instancia no arranca porque el servidor tiene 256 GB.
e) Un administrador editó el SPFILE con `vi` y la instancia ya no arranca.
f) Tras un parcheo fuera del sitio, la instancia arranca con otros parámetros.

**Ejercicio 2. Diagnóstico.** Indica la causa y la acción:

a) `SHOW PARAMETER spfile` aparece vacío.
b) `STARTUP PFILE='/tmp/initERP.ora'` falla aunque el archivo existe en el servidor de base de datos y el comando se lanza desde un equipo remoto.
c) Existen `spfileERP.ora` e `initERP.ora` en `dbs`; un DBA cambia el PFILE y no ve efecto al reiniciar.
d) Un `ALTER SYSTEM ... SCOPE = BOTH` devuelve error, pero el valor cambió en memoria.
e) En un servidor con ASM, el directorio `dbs` solo contiene un `initERP.ora` de una línea.
f) Un administrador no encuentra el SPFILE en `$ORACLE_HOME/dbs`.

**Ejercicio 3. Entornos especiales.** Analiza:

a) ¿Cómo se registra y consulta la ubicación del SPFILE con Oracle Restart?
b) ¿Qué entradas son comunes y cuáles específicas en un SPFILE de RAC? Da ejemplos de parámetros específicos.
c) ¿Cómo cambiarías un parámetro solo en la instancia 2 de un RAC?
d) ¿Comparten SPFILE el primario y la *standby* de Data Guard?
e) ¿Por qué en RAC se usa un SPFILE único compartido?

**Ejercicio 4. Buenas prácticas y control de cambios.** Diseña el procedimiento para cambiar un parámetro estático en producción.

a) ¿Qué copias harías antes?
b) ¿Cómo aplicarías el cambio?
c) ¿Cómo verificarías el resultado tras el reinicio?
d) ¿Qué harías si la instancia no arranca?
e) ¿Cómo mantendrías un historial legible y comparable entre entornos?

**Ejercicio 5. Comparación.** Analiza:

a) Compara PFILE y SPFILE en formato, edición, persistencia, ubicación compartida, copia automática y quién los lee.
b) Compara el SPFILE de Oracle con la configuración de PostgreSQL en archivo principal, cambios desde SQL, edición manual, validación y copia.
c) ¿Qué equivale en PostgreSQL a `CREATE PFILE FROM SPFILE` para revisar la configuración efectiva?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | parametro=valor, listas, comillas, #, IFILE; * = todas las instancias, ERP1 = una. Lo lee el cliente: el archivo debe estar en la máquina donde se ejecuta el cliente. |
| T2 | El PFILE es texto leído por el cliente y la instancia no lo escribe; solo SCOPE=MEMORY. |
| T3 | Binario con suma de verificación, leído y escrito por la instancia, en dbs, ORACLE_BASE_CONFIG/dbs o ASM; SHOW PARAMETER spfile, V$SPPARAMETER. Editarlo lo corrompe. |
| T4 | spfile<SID>.ora → spfile.ora → init<SID>.ora; el primero que exista. Con Restart o RAC se usa la ubicación registrada (srvctl). |
| T5 | PFILE con solo SPFILE='ruta': para un SPFILE en ASM o compartido. |
| T6 | Crear un SPFILE desde texto; exportar a texto legible (revisión, comparación); generar desde los valores actuales de la instancia (rescate). |
| T7 | RAC: un SPFILE compartido con *.param y SIDn.param (INSTANCE_NUMBER, THREAD, UNDO_TABLESPACE). DG: cada base con su SPFILE, parámetros de rol coherentes (broker). |
| T8 | Autobackup de RMAN, BACKUP SPFILE, CREATE PFILE periódico versionado y copia antes de cambios. |
| T9 | Valida, aplica en memoria (si es dinámico), escribe atómicamente con suma de verificación y registra en el alert. Si no es accesible falla, aunque la memoria pudo cambiar: comprobar el resultado. |
| P1 | a) CREATE SPFILE FROM MEMORY. b) NOMOUNT con PFILE mínimo (DB_NAME) y RESTORE SPFILE FROM AUTOBACKUP; reiniciar. c) Reconstruir un PFILE desde el alert y crear el SPFILE. d) CREATE PFILE FROM SPFILE, corregir, STARTUP PFILE y recrear el SPFILE. e) Restaurar una copia o reconstruirlo (PFILE desde copia o alert). f) No se copiaron el SPFILE y orapw al nuevo home: copiarlos. |
| P2 | a) Arrancó con PFILE: crear SPFILE y reiniciar. b) El PFILE lo lee el cliente: debe estar en su máquina. c) spfile<SID> tiene prioridad sobre init<SID>. d) SPFILE inaccesible (permisos, ASM). e) PFILE de redirección a ASM. f) Home de solo lectura (ORACLE_BASE_CONFIG/dbs) o en ASM. |
| P3 | a) srvctl add/modify database -spfile; srvctl config database -db ERP. b) *.param comunes; ERP1/ERP2 para INSTANCE_NUMBER, THREAD, UNDO_TABLESPACE. c) ALTER SYSTEM … SID='ERP2'. d) No: cada uno el suyo. e) Coherencia entre instancias. |
| P4 | a) Copia del SPFILE y CREATE PFILE FROM SPFILE. b) ALTER SYSTEM … SCOPE=SPFILE COMMENT='cambio' y reinicio planificado. c) SHOW PARAMETER/V$PARAMETER y alert log. d) Arrancar con el PFILE corregido o con la copia y recrear el SPFILE. e) Exportar a PFILE periódicamente y versionarlo. |
| P5 | a) Texto/binario; editor/ALTER SYSTEM; no/sí; solo redirección/sí; no/sí; cliente/instancia. b) SPFILE frente a postgresql.conf; SCOPE frente a auto.conf; solo PFILE frente a conf; exportar a PFILE frente a pg_file_settings/postgres -C; RMAN frente a gestión de configuración. c) pg_settings / pg_file_settings. |
