# Actividad práctica — Semana 8, Día 5: Triggers y excepciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S8D5_TRIGGERS_EXCEPCIONES.md`).

1. **Elegir el tipo de trigger.** Para cada requisito de un sistema de nómina en Oracle, decide el tipo de trigger (DML `BEFORE`/`AFTER`, por fila o por sentencia, compuesto, `INSTEAD OF` o de sistema) y justifica la elección. Indica si el requisito estaría mejor resuelto con otra alternativa del material (restricción, columna virtual, auditoría unificada, valor por defecto):
   - a) Normalizar a mayúsculas el código del empleado y rechazar salarios negativos.
   - b) Registrar quién cambió el salario, el valor anterior y el nuevo.
   - c) Impedir que ningún usuario, salvo el DBA, ejecute `DROP` sobre objetos del esquema de nómina.
   - d) Registrar todos los errores ORA- que se producen en la base de datos.
   - e) Configurar parámetros de sesión cada vez que se conecta el usuario de la aplicación.

   Para la e), indica qué precauciones toma el material con los triggers `LOGON` y por qué un error en ellos es peligroso.

2. **La tabla mutante.** Un trigger por fila sobre `empleado` consulta la misma tabla para comprobar que ningún salario supera en más del triple la media de su departamento, y falla con `ORA-04091`. Explica por qué Oracle lo impide y diseña la solución con un trigger compuesto (qué haría en cada sección de tiempo). Explica además por qué un trigger `BEFORE` puede ejecutarse más de una vez para la misma fila (reinicio de sentencias) y qué efectos no transaccionales, como un correo o una transacción autónoma, quedarían duplicados.

3. **Excepciones: capturar, traducir, registrar.** Diseña el manejo de excepciones de un procedimiento `aplicar_aumento(p_empleado_id, p_porcentaje)`:
   - a) Decide qué errores de Oracle capturarías por nombre (excepciones predefinidas o asociadas con `PRAGMA EXCEPTION_INIT`) y cuáles dejarías propagar.
   - b) Define cómo lanzarías los errores de negocio con `RAISE_APPLICATION_ERROR`, en qué rango de códigos y con qué mensaje.
   - c) Explica cómo registrarías el error con la línea exacta donde se originó (`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` o `UTL_CALL_STACK`) de forma que el registro no se pierda si la transacción se revierte.

4. **Oracle frente a PostgreSQL.** Compara, para un equipo que mantiene ambos motores, cómo se comporta cada uno en estas situaciones, según el material:
   - a) Una excepción capturada dentro de un bloque: qué cambios del bloque se conservan en Oracle y cuáles en PostgreSQL.
   - b) El antipatrón `WHEN OTHERS THEN NULL`: qué riesgo introduce y qué advertencia del compilador de Oracle lo detecta.
   - c) La organización de un trigger: un solo objeto en Oracle frente a función de trigger y trigger en PostgreSQL.
   - d) Desactivar triggers para una carga masiva: sentencias en cada motor y qué comprobarías después.
