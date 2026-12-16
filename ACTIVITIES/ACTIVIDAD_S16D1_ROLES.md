# Actividad práctica — Semana 16, Día 1: Roles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S16D1_ROLES.md`).

1. **Diseñar la estructura de roles.** Diseña la estructura de roles de una aplicación de recursos humanos siguiendo el patrón recomendado del material: un rol propietario de los objetos sin capacidad de inicio de sesión, roles de grupo para lectura y para lectura y escritura, roles de inicio de sesión para la aplicación, para dos analistas y para un proceso de copias. Dibuja el diagrama de pertenencias e indica en cada rol sus atributos (`LOGIN`, `INHERIT`, `CREATEROLE`, `BYPASSRLS`, etc.). Explica por qué el rol que usa la aplicación no debería ser el propietario de las tablas.

2. **Herencia y `SET ROLE`.** Para cada caso, explica qué privilegios tiene efectivamente la sesión y por qué:
   - a) `ana` es miembro de `rh_lectura`, con herencia activada.
   - b) `ana` es miembro de `rh_admin` sin herencia; ejecuta una consulta sin hacer `SET ROLE`.
   - c) `ana` ejecuta `SET ROLE rh_admin` y luego crea una tabla: ¿quién es el propietario?
   - d) Una función `SECURITY DEFINER` propiedad de `rh_owner` es ejecutada por `ana`.

   Explica la diferencia entre `session_user` y `current_user` en c) y d).

3. **Roles predefinidos y mínimo privilegio.** Para cada servicio, elige el rol predefinido adecuado en lugar de `SUPERUSER` y justifica:
   - a) La herramienta de monitoreo que lee estadísticas y la actividad de todas las sesiones.
   - b) El proceso de copias lógicas que debe leer todas las tablas.
   - c) Un operador que debe poder cancelar consultas de otros usuarios.
   - d) Un equipo de soporte que debe crear y gestionar usuarios sin ser superusuario (cambio de `CREATEROLE` en la versión 16).

   Explica qué capacidades del material consideras peligrosas y cómo las inventariarías en un clúster heredado.

4. **Baja de un rol y comparación con Oracle.** Un desarrollador que deja la empresa posee 40 tablas y varias funciones, y `DROP ROLE` falla. Describe el procedimiento completo de baja (reasignar la propiedad, eliminar privilegios, hacerlo en cada base de datos) y por qué hace falta repetirlo en cada base. Por último, compara el modelo de roles de PostgreSQL (rol único que puede ser usuario y grupo) con la separación entre usuarios, esquemas y roles de Oracle.
