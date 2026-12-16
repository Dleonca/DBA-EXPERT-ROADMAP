# Actividad práctica — Semana 21, Día 3: Privilegios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S21D3_PRIVILEGIOS.md`).

1. **Elegir el privilegio mínimo.** Para cada necesidad, indica el privilegio de sistema, de objeto o de esquema mínimo que concederías y por qué no concederías la alternativa más amplia:
   - a) Un analista debe consultar todas las tablas del esquema `NOMINA`, incluidas las que se creen en el futuro (considera los privilegios de esquema de 23ai frente a 19c).
   - b) Una herramienta de informes debe leer una tabla sin poder bloquear sus filas.
   - c) Un operador debe consultar las vistas de rendimiento y del diccionario.
   - d) La aplicación debe insertar en una tabla de otro esquema.
   - e) Un proceso debe leer archivos de un directorio del servidor.
   - f) Un procedimiento debe llamar a un servicio web externo.

2. **Privilegios `ANY` y `PUBLIC`.** En una auditoría aparecen 15 cuentas con privilegios `ANY` (`SELECT ANY TABLE`, `DROP ANY TABLE`, `EXECUTE ANY PROCEDURE`) y paquetes sensibles ejecutables por `PUBLIC`. Explica el riesgo de cada tipo de privilegio `ANY` y de cada paquete sensible del material concedido a `PUBLIC`. Describe cómo identificarías los privilegios efectivos de un usuario (directos y por roles) y cómo planificarías retirarlos sin romper las aplicaciones.

3. **Análisis de privilegios.** La aplicación de nómina tiene privilegios de más, pero nadie sabe cuáles usa realmente. Diseña cómo usarías el análisis de privilegios (*Privilege Analysis*) para capturar durante un periodo representativo los privilegios utilizados, cómo interpretarías los resultados y cómo pasarías de esa información a un conjunto mínimo de privilegios. Explica qué periodo de captura elegirías y por qué.

4. **Revocación, opciones de concesión y comparación.** Analiza y explica:
   - a) Diferencia entre revocar un privilegio de objeto concedido con `GRANT OPTION` y revocar un privilegio de sistema concedido con `ADMIN OPTION`: qué ocurre con las concesiones en cadena en cada caso.
   - b) Qué controles complementarios del material limitan incluso a usuarios con privilegios (por ejemplo, para proteger datos frente a los administradores).
   - c) Cómo crearías una cuenta de solo lectura usando el privilegio `READ` en lugar de `SELECT`.
   - d) Compara el modelo de privilegios de Oracle con el de PostgreSQL estudiado en la semana 16.
