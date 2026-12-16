# Actividad práctica — Semana 18, Día 1: Instalación y creación de instancias

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S18D1_INSTALACION_INSTANCIAS.md`).

1. **Decisiones irreversibles.** Para una nueva base Oracle de facturación, clasifica cada decisión según si es irreversible, costosa de cambiar o fácil de cambiar después de crear la base, y propone el valor que elegirías:
   - a) Juego de caracteres de la base.
   - b) Tamaño de bloque estándar.
   - c) Nombre de la base (`DB_NAME`) y nombre único (`DB_UNIQUE_NAME`).
   - d) Arquitectura CDB con PDB frente a no-CDB.
   - e) Tamaño de los grupos de *redo*.
   - f) Ubicación de los archivos de datos (sistema de archivos con OMF o ASM).

   Justifica por qué las irreversibles deben estar en el estándar de instalación.

2. **Preparar el servidor e instalar el software.** Redacta el procedimiento de instalación: preparación del sistema operativo (paquete de preinstalación, grupos y separación de funciones), estructura de directorios según OFA, instalación silenciosa desde una imagen *gold* con la última Release Update y *home* de solo lectura. Explica qué ventajas tiene el parcheo fuera del sitio (*out-of-place*) frente a parchear el *home* en uso, y cuál es el modelo de versiones de Oracle que debes considerar para elegir la versión.

3. **DBCA frente a `CREATE DATABASE`.** Compara la creación de una CDB con DBCA en modo silencioso con la creación manual con `CREATE DATABASE`: qué hace cada uno por dentro, qué archivos y configuración resultan (SPFILE, archivo de contraseñas, `oratab`, archivos de control, *redo*, tablespaces del sistema) y qué scripts adicionales requiere la creación manual. Decide cuál usarías para estandarizar 30 bases y por qué.

4. **Después de crear la base.** Elabora la lista de tareas posteriores a la creación: arranque automático, configuración del entorno, archivo de contraseñas y autenticación administrativa, modo `ARCHIVELOG`, cuentas por defecto, copia de seguridad inicial y verificación de la identidad de la base y la instancia. Para cada tarea, indica qué riesgo cubre. Termina con una comparación breve entre la instalación de Oracle y la de PostgreSQL estudiada en la semana 14.
