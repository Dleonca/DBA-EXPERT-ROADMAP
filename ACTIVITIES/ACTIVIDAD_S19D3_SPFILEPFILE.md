# Actividad práctica — Semana 19, Día 3: SPFILE y PFILE

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S19D3_SPFILE_PFILE.md`).

1. **Orden de búsqueda y archivo en uso.** Explica en qué orden busca Oracle los archivos de parámetros al ejecutar `STARTUP` sin indicar archivo, y qué archivo usaría en cada caso:
   - a) Existen `spfileORCL.ora` e `initORCL.ora` en el directorio por defecto.
   - b) Solo existe `initORCL.ora`, que contiene una única línea `SPFILE='+DATA/...'`.
   - c) No existe ninguno y la instancia es de RAC registrada en Oracle Restart o Clusterware.

   Describe cómo comprobarías qué archivo de parámetros está usando una instancia en marcha.

2. **PFILE frente a SPFILE.** Construye una tabla comparativa (formato, quién lo modifica, persistencia de `ALTER SYSTEM`, ubicación posible en ASM, riesgo de edición manual) y explica por qué editar el SPFILE con un editor de texto lo corrompe. Explica cómo se escribe el SPFILE cuando se ejecuta `ALTER SYSTEM ... SCOPE=SPFILE`.

3. **Recuperar una instancia que no arranca.** Un DBA ejecutó `ALTER SYSTEM SET sga_target = 400G SCOPE=SPFILE` en un servidor de 128 GB y la instancia no arranca. Describe el procedimiento de recuperación paso a paso: crear un PFILE desde el SPFILE (o desde la memoria si la instancia sigue en marcha), corregir el valor, arrancar con el PFILE y recrear el SPFILE. Explica qué harías si el SPFILE se perdió por completo y cómo lo restaurarías desde la copia automática de RMAN.

4. **Buenas prácticas y control de versiones.** Diseña una práctica de gestión de la configuración: copia de seguridad del SPFILE antes de cada cambio, exportación periódica a PFILE para versionarlo en un repositorio y comparación de la configuración de dos entornos (producción y pruebas). Explica cómo funciona un PFILE de redirección hacia un SPFILE en ASM y compara este modelo con la configuración de PostgreSQL (`postgresql.conf` y `postgresql.auto.conf`).
