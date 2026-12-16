# Actividad práctica — Semana 7, Día 5: Manejo de excepciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S7D5_MANEJO_EXCEPCIONES.md`).

1. **Clasificar errores y decidir qué hacer con ellos.** Para cada error que puede ocurrir en una función PL/pgSQL de pagos, indica su clase de `SQLSTATE` (según la tabla de clases del material), si lo capturarías en el servidor o lo dejarías llegar a la aplicación, y por qué:
   - a) Violación de clave única al registrar un pago duplicado.
   - b) Fallo de serialización en una transacción `SERIALIZABLE`.
   - c) Una regla de negocio: "el pago supera el saldo pendiente".
   - d) División por cero en un cálculo de comisión.
   - e) Cancelación de la sentencia por `statement_timeout`.

   Para la c), diseña cómo lanzarías el error con `RAISE` incluyendo un código propio, un mensaje, un detalle y una sugerencia, para que la aplicación pueda tratarlo sin analizar el texto del mensaje.

2. **Los antipatrones.** Analiza cada fragmento, explica el problema según el material y propone la forma correcta:
   - a) `EXCEPTION WHEN OTHERS THEN NULL;` al final de una función de pagos.
   - b) `EXCEPTION WHEN OTHERS THEN INSERT INTO log_errores ...; RAISE;` con la intención de dejar registro del error.
   - c) Un bucle que procesa 100 000 pagos y abre un bloque `BEGIN ... EXCEPTION ... END` por cada pago dentro de una sola transacción.

   Para la b), indica qué opciones reales tienes para que el registro del error sobreviva a la reversión. Para la c), explica qué son las subtransacciones, qué ocurre cuando se desborda su caché por proceso y por qué el efecto puede notarse especialmente en las réplicas.

3. **Proceso por lotes que aísla los errores.** Diseña un proceso que importe 50 000 pagos de una tabla de staging de forma que un pago inválido no detenga los demás y quede registrado con su error. Decide la granularidad de los bloques protegidos (por elemento, por lote o ninguno) y justifica tu elección considerando el costo de las subtransacciones. Indica cómo obtendrías la información detallada del error con `GET STACKED DIAGNOSTICS` y cómo lo enriquecerías con contexto antes de relanzarlo cuando corresponda.

4. **Diagnóstico desde el servidor y la aplicación.** Un usuario reporta que "a veces el pago falla" y la aplicación solo muestra "error en la base de datos". Describe qué parámetros de registro del servidor configurarías para diagnosticar errores (nivel mínimo de registro, sentencia que provocó el error, formato del log) y qué información esperas encontrar. Después describe cómo debería reaccionar la aplicación ante un fallo de serialización o un *deadlock* (reintento de la transacción completa) y qué límites pondrías a esos reintentos.
