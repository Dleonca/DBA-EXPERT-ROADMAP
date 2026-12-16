# Actividad práctica — Semana 7, Día 1: Funciones en PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S7D1_FUNCIONES_POSTGRESQL.md`).

1. **Clasificar la volatilidad.** Para cada función de una aplicación de facturación, decide si debe declararse `IMMUTABLE`, `STABLE` o `VOLATILE`, y justifica qué optimizaciones gana o pierde con esa elección (uso en índices, integración en línea, evaluación por fila):
   - a) Calcula el IVA de un importe con una tasa fija escrita en el código.
   - b) Calcula el IVA leyendo la tasa vigente de una tabla `parametro`.
   - c) Genera un número de factura usando una secuencia.
   - d) Normaliza un NIT quitando puntos y guiones.
   - e) Devuelve el nombre del día de la semana de una fecha según la configuración regional de la sesión.

   Para la e), explica qué riesgo tendría declararla `IMMUTABLE` "para poder indexarla", según la sección sobre la falsa inmutabilidad.

2. **Diseñar la firma de una función.** Diseña (solo la cabecera y los atributos, no el cuerpo completo) una función que devuelva las facturas pendientes de un cliente entre dos fechas, de forma que se comporte como una "vista parametrizada". Decide: lenguaje, tipo de retorno (`SETOF`, `TABLE`), tratamiento de NULL (`STRICT` o no), volatilidad y si conviene que sea integrable en línea. Justifica cada decisión y explica qué cambiaría en el plan de una consulta que la usa si fuera una "caja negra" para el optimizador.

3. **Seguridad de una función privilegiada.** El equipo necesita que los usuarios de soporte puedan reiniciar el contador de intentos fallidos de un cliente sin tener permiso de `UPDATE` sobre la tabla. Diseña la solución con `SECURITY DEFINER` y enumera todas las protecciones que el material considera obligatorias (fijar `search_path`, revocar `EXECUTE` a `PUBLIC`, propietario adecuado, validación de parámetros). Explica qué ataque sería posible si no se fija el `search_path`.

4. **Administrar funciones existentes.** Al heredar una base de datos con 400 funciones, debes hacer un diagnóstico. Describe qué consultarías en el catálogo `pg_proc` para encontrar funciones con atributos de riesgo (`SECURITY DEFINER` sin `search_path`, `LEAKPROOF`, volatilidad sospechosa), cómo identificarías las más costosas con las estadísticas de ejecución de funciones (y qué parámetro hay que activar) y qué problema podrían causar las sobrecargas al hacer `CREATE OR REPLACE` con una lista de argumentos distinta.
