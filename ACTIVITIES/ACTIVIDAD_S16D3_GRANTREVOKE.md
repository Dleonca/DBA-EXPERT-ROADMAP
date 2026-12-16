# Actividad práctica — Semana 16, Día 3: GRANT y REVOKE

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S16D3_GRANT_REVOKE.md`).

1. **Todo lo que hace falta para leer una tabla.** La analista `luis` recibe `GRANT SELECT ON ventas.factura TO luis`, pero sigue sin poder consultarla. Enumera todos los privilegios que necesita en la cadena (conexión a la base, uso del esquema, privilegio sobre la tabla, y sobre secuencias o funciones si aplica) y escribe las sentencias completas. Explica por qué el error persiste si falta uno de ellos aunque el `GRANT` sobre la tabla se haya ejecutado correctamente.

2. **Configurar los privilegios de una aplicación.** Para la aplicación de ventas con un rol propietario, un rol de lectura y otro de lectura y escritura, escribe la configuración completa de privilegios: revocaciones sobre `PUBLIC` (en la base y en el esquema `public`), privilegios sobre los esquemas, las tablas y las secuencias existentes, y privilegios por defecto para los objetos que se creen en el futuro. Explica por qué los privilegios por defecto dependen del rol que crea los objetos y qué error se comete si se configuran para el rol equivocado.

3. **¿Por qué el `REVOKE` "no funciona"?** Para cada caso, explica la causa según el material y cómo lo resolverías:
   - a) Se revocó `SELECT` a `luis`, pero sigue leyendo la tabla.
   - b) Se revocó a `PUBLIC` la ejecución de una función, pero un usuario sigue ejecutándola.
   - c) Se ejecutó `REVOKE` con un rol que no fue quien concedió el privilegio.
   - d) Un rol concedió privilegios con `GRANT OPTION` a otros y ahora hay que quitarlos en cadena.

   Describe cómo leerías las ACL de una tabla y cómo comprobarías los privilegios efectivos de un rol.

4. **Columnas, vistas o seguridad por filas.** Una plataforma multiinquilino guarda datos de varios clientes en las mismas tablas y debe impedir que un cliente vea datos de otro; además, la columna `salario` de la tabla de empleados solo la ven los usuarios de nómina. Decide para cada requisito si usarías privilegios de columna, una vista (incluida la opción con privilegios del invocador de la versión 15) o seguridad por filas, y justifica. Diseña la política de seguridad por filas para el caso multiinquilino e indica qué roles podrían saltársela. Por último, compara brevemente el modelo de privilegios con el de Oracle y explica qué ofrece el privilegio `MAINTAIN` de la versión 17.
