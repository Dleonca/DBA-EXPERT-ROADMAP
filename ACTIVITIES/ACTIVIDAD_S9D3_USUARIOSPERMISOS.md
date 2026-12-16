# Actividad práctica — Semana 9, Día 3: Usuarios y permisos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S9D3_USUARIOS_PERMISOS.md`).

1. **Diseñar las cuentas del sistema operativo.** Una empresa instalará Oracle y PostgreSQL en servidores distintos y quiere separación de funciones: un equipo instala y parchea el software, otro administra las bases de datos, otro solo hace copias de seguridad y otro solo consulta los registros. Diseña los usuarios y grupos del sistema operativo para cada motor (incluidos los grupos administrativos de Oracle como `oinstall`, `dba`, `backupdba` y similares), indica qué miembros tendría cada grupo y justifica qué riesgo reduce cada separación.

2. **Leer y decidir permisos.** Para cada archivo o directorio, indica el propietario, el grupo y los permisos que debería tener, y explica qué ocurriría si fueran más abiertos:
   - a) El directorio de datos de PostgreSQL.
   - b) El archivo `pg_hba.conf`.
   - c) El archivo de contraseñas `.pgpass` de la cuenta que hace copias de seguridad.
   - d) El wallet o archivo de contraseñas de Oracle.
   - e) El binario `oracle`, que necesita un bit especial: explica cuál y por qué.

   Indica también qué `umask` usarías para las cuentas de servicio y cómo afecta a los archivos de copia de seguridad que generan.

3. **Autenticación del sistema operativo.** Explica paso a paso cómo funciona la autenticación `peer` en PostgreSQL y la autenticación del sistema operativo en Oracle (conexión `/ as sysdba`). Para una política de seguridad que exige que nadie entre como superusuario de la base sin dejar rastro personal, propone una configuración: un mapa de usuarios en PostgreSQL y una decisión sobre la autenticación del sistema operativo en Oracle. Indica qué ventaja y qué riesgo tiene cada opción.

4. **Diagnosticar "permission denied".** Tras mover el directorio de datos de PostgreSQL a un nuevo volumen, el servicio no arranca y el registro muestra "permission denied", aunque los permisos de la carpeta final son correctos. Describe el procedimiento de diagnóstico ruta por ruta que propone el material (permisos de cada directorio padre, identidad efectiva del proceso) y cómo comprobarías si la causa es SELinux. Explica la solución en cada caso. Por último, diseña la regla de `sudo` restringida que permitiría al operador de copias ejecutar únicamente el script de respaldo como usuario de la base, sin obtener una shell completa.
