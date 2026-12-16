# Actividad práctica — Semana 8, Día 2: Bloques anónimos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S8D2_BLOQUES_ANONIMOS.md`).

1. **Predecir el resultado.** Para cada secuencia ejecutada en SQL\*Plus con autocommit desactivado, indica qué cambios quedan pendientes, cuáles se revierten y cuáles quedan confirmados, y explica por qué según la atomicidad a nivel de llamada:
   - a) `UPDATE` (A) fuera del bloque → bloque anónimo con `INSERT` (B) e `INSERT` (C) que falla sin manejador.
   - b) Lo mismo que a), pero el bloque tiene `EXCEPTION WHEN OTHERS THEN DBMS_OUTPUT.PUT_LINE(SQLERRM);`.
   - c) Un bloque que hace `INSERT` (B), `COMMIT`, `INSERT` (C) y falla en una sentencia posterior sin manejador.

   Compara el caso a) con lo que ocurriría en un bloque `DO` de PostgreSQL.

2. **Script de despliegue idempotente.** Escribe un bloque anónimo para un despliegue que cree la tabla `tarifa` y añada la columna `vigente_hasta` a la tabla `contrato`, de modo que pueda ejecutarse varias veces sin fallar. Decide si comprobarás antes en el diccionario o capturarás el error concreto con una excepción con nombre (`PRAGMA EXCEPTION_INIT`), y justifica la elección. Añade qué directiva de SQL\*Plus usarías para que el script se detenga y devuelva un código de error al sistema operativo si algo falla.

3. **Privilegios: el script funciona, el procedimiento no.** Un DBA prueba un bloque anónimo que lee `DBA_USERS` y funciona. Lo convierte en un procedimiento almacenado con el mismo código y la compilación falla diciendo que la tabla o vista no existe. Explica la causa según el material (roles en bloques anónimos frente a unidades con derechos del propietario) y qué tendría que hacerse para que el procedimiento funcione.

4. **Bloques anónimos enviados por aplicaciones.** Una aplicación envía miles de bloques anónimos por minuto con los valores escritos directamente en el texto (`BEGIN registrar(1234, 'ABC'); END;`). Explica qué efecto tiene sobre la shared pool, cómo lo detectarías desde las vistas del diccionario y cómo lo corregirías con variables de enlace. Distingue claramente las variables de enlace de las variables de sustitución de SQL\*Plus (`&variable`) y explica por qué estas últimas no resuelven el problema.
