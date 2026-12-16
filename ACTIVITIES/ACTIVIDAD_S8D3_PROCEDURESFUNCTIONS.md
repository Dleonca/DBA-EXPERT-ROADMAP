# Actividad práctica — Semana 8, Día 3: Procedures y functions

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S8D3_PROCEDURES_FUNCTIONS.md`).

1. **Diseñar la interfaz.** Diseña (cabeceras, modos de parámetros y tipo de retorno, sin el cuerpo completo) los subprogramas de una API de base de datos para un banco:
   - a) Abrir una cuenta y devolver su número.
   - b) Consultar el saldo de una cuenta, usable dentro de un `SELECT`.
   - c) Transferir un importe entre dos cuentas, informando del resultado.
   - d) Obtener los movimientos de una cuenta en un rango de fechas para usarlos en un `FROM`.

   Para cada uno, decide si es procedimiento o función, qué modos (`IN`, `OUT`, `IN OUT`) tienen sus parámetros y si el subprograma debe confirmar la transacción o dejarlo al llamador. Justifica según la sección de diseño de interfaces del material.

2. **Derechos del propietario frente a derechos del invocador.** Para cada caso, decide si usarías `AUTHID DEFINER` o `AUTHID CURRENT_USER` y explica por qué:
   - a) Un procedimiento que permite a los cajeros registrar depósitos sin tener privilegios directos sobre la tabla de movimientos.
   - b) Una utilidad genérica que cuenta filas de cualquier tabla que el usuario que la llama pueda leer.

   Después explica el riesgo de escalada de privilegios de un procedimiento con derechos del propietario que ejecuta SQL dinámico construido con parámetros, y qué protecciones del material aplicarías (`ACCESSIBLE BY`, privilegio `INHERIT PRIVILEGES`, validación de entradas).

3. **Funciones llamadas desde SQL.** Una consulta que recorre 2 millones de clientes llama en el `SELECT` a una función PL/SQL que consulta una tabla de tipos de cambio. Explica el costo de llamar a funciones PL/SQL desde SQL, y compara las opciones del material para reducirlo: `DETERMINISTIC`, caché de resultados (`RESULT_CACHE`), caché de subconsultas escalares (envolver la llamada en `SELECT ... FROM dual`) y macros SQL. Para cada opción, indica en qué condición sería correcta y en cuál podría devolver resultados equivocados.

4. **Transacciones autónomas.** Un equipo quiere usar transacciones autónomas en tres lugares: (a) para registrar errores aunque la transacción principal se revierta; (b) para confirmar una parte de una transferencia antes de que termine el resto; (c) para evitar el error de tabla mutante en un trigger. Evalúa cada uso según las buenas prácticas del material, indicando cuál es legítimo y cuál introduce riesgos de integridad, y por qué.
