# Actividad práctica — Semana 14, Día 3: initdb

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S14D3_INITDB.md`).

1. **Decisiones de `initdb` y su reversibilidad.** Para cada decisión que se toma al inicializar un clúster, indica qué valor recomendarías para producción y si se puede cambiar después (fácilmente, con esfuerzo o solo recreando el clúster):
   - a) Codificación de caracteres.
   - b) Configuración regional (`LC_COLLATE`, `LC_CTYPE`).
   - c) Proveedor de intercalación (libc, ICU o el integrado).
   - d) Sumas de verificación de datos.
   - e) Método de autenticación inicial.
   - f) Ubicación del directorio de WAL.

   Explica por qué el material considera el proveedor de intercalación "la decisión más duradera".

2. **Escribir el estándar de inicialización.** Redacta el estándar de inicialización documentado de tu organización: el comando `initdb` (o su envoltorio de la distribución) con todas sus opciones para un clúster de producción en español, quién lo ejecuta, qué se verifica después y dónde queda registrado. Justifica cada opción y explica por qué el aviso de `trust` que muestra `initdb` debe tomarse en serio.

3. **Lo que crea `initdb`.** Describe paso a paso qué hace `initdb`: qué archivos lee, qué directorios y archivos crea, qué bases de datos crea y con qué contenido, y qué archivos de configuración genera. Indica cómo verificarías después las decisiones tomadas en un clúster existente que no inicializaste tú (codificación, intercalación, sumas de verificación).

4. **Cambios posteriores y relación con la replicación.** Analiza cada situación:
   - a) Un clúster de 2 TB se creó sin sumas de verificación y ahora se quieren activar: explica qué opción ofrece el material, qué requisito tiene (clúster detenido) y cuánto tiempo de parada podría implicar.
   - b) El clúster usa una intercalación estable, pero una base nueva necesita ordenación lingüística en español: explica cómo la crearías sin recrear el clúster.
   - c) Se va a montar una réplica física: explica qué decisiones de `initdb` deben coincidir entre primario y réplica y por qué la réplica no se inicializa con `initdb`.
