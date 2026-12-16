# Actividad práctica — Semana 21, Día 2: Roles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S21D2_ROLES.md`).

1. **Diseñar roles funcionales.** Diseña los roles de la aplicación de nómina: lectura de datos generales, mantenimiento de empleados, consulta de salarios y administración de la aplicación. Para cada rol, indica qué privilegios contiene, a qué usuarios se concede, si es rol por defecto o se activa explícitamente y si debe estar protegido (por contraseña o como rol de aplicación seguro). Dibuja la jerarquía de roles e indica dónde usarías `ADMIN OPTION` y por qué con cuidado.

2. **Roles predefinidos peligrosos.** Analiza cada concesión encontrada en una base heredada y decide qué harías:
   - a) El usuario de la aplicación tiene el rol `DBA`.
   - b) Los desarrolladores tienen `RESOURCE` y `CONNECT` "porque siempre ha sido así".
   - c) La herramienta de monitoreo tiene `SELECT_CATALOG_ROLE`.
   - d) Una cuenta de operador tiene `EXP_FULL_DATABASE` e `IMP_FULL_DATABASE`.

   Describe la consulta que mostraría, de forma recursiva, todos los roles que tiene un usuario y quién tiene el rol `DBA` directa o indirectamente.

3. **Roles y PL/SQL.** Un procedimiento con derechos del definidor no puede leer una tabla aunque su propietario la consulta sin problemas desde SQL\*Plus. Explica la causa según el material (los roles no cuentan en las unidades con derechos del definidor), cómo lo resolverías sin conceder privilegios excesivos y qué ofrece la concesión de roles a unidades de código. Explica también cómo se calculan los privilegios efectivos de una sesión (privilegios directos, roles activos y `PUBLIC`).

4. **Activación segura y CDB.** Analiza y propone acción:
   - a) Un rol de mantenimiento con privilegios elevados no debe estar activo por defecto: explica cómo lo configurarías y cómo lo activaría el usuario cuando lo necesite.
   - b) El rol de consulta de salarios solo debe activarse desde la aplicación, tras validar al usuario: explica cómo funciona un rol de aplicación seguro.
   - c) Un rol de auditoría debe existir en todas las PDB: explica cómo crearías un rol común y cómo se conceden de forma común o local.
   - d) Compara los roles de Oracle con los de PostgreSQL.
