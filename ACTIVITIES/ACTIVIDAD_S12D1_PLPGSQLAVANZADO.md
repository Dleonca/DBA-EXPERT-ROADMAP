# Actividad práctica — Semana 12, Día 1: PL/pgSQL avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S12D1_PLPGSQL_AVANZADO.md`).

1. **Una API en una sola llamada.** Una tienda en línea envía cada pedido como un documento JSON con la cabecera del cliente y un arreglo de líneas. Diseña una función PL/pgSQL `registrar_pedido(p_pedido jsonb)` que inserte la cabecera y todas las líneas en una sola llamada y devuelva el identificador del pedido. Describe cómo extraerías las líneas del JSON con operaciones por conjuntos (sin un bucle por línea), qué validaciones harías y qué tipo compuesto o registro usarías para devolver un resultado estructurado. Explica qué ventaja tiene esta API frente a que la aplicación haga una llamada por línea.

2. **Tipos avanzados.** Para cada necesidad, decide qué capacidad de PL/pgSQL usarías (arreglos con `FOREACH`, tipos polimórficos, `VARIADIC`, tipos compuestos) y justifica la elección:
   - a) Una función que recibe una lista de identificadores de productos y aplica un descuento a todos.
   - b) Una función de utilidad que devuelve el mayor de N valores de cualquier tipo comparable.
   - c) Una función que acepta un número variable de etiquetas como argumentos separados.
   - d) Una función que devuelve a la vez el total, el impuesto y el descuento calculados.

3. **Estado de sesión, contexto y notificaciones.** PostgreSQL no tiene paquetes. Diseña: (a) cómo pasarías a los triggers de auditoría el usuario real de la aplicación (que se conecta con un usuario técnico compartido) usando parámetros de configuración propios, y qué cuidado hay que tener con los pools de conexiones; (b) cómo usarías `pg_notify` para avisar a una caché de la aplicación de que cambió una tabla de precios, explicando cuándo se entrega la notificación respecto al `COMMIT`.

4. **Calidad y rendimiento del código.** Analiza y propone acción:
   - a) Una función con un error de nombre de columna se crea sin problemas y falla en producción semanas después. Explica la compilación perezosa y cómo detectarías el error antes con `plpgsql_check`.
   - b) Una función rápida con la mayoría de los clientes se vuelve muy lenta con un cliente que tiene el 40 % de los pedidos: explica el problema del plan genérico con datos sesgados y cómo lo resolverías.
   - c) Diseña una prueba unitaria con pgTAP para la función del punto 1 indicando qué casos probarías.
   - d) Propón cómo organizarías y versionarías el código PL/pgSQL de una aplicación con 300 funciones sin paquetes (esquemas, convenciones, despliegue).
