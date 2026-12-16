# Actividad práctica — Semana 17, Día 2: Almacenamiento físico

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S17D2_ALMACENAMIENTO_FISICO.md`).

1. **Tamaño por componentes.** Una tabla `documento` ocupa 180 GB en total. Explica cómo descompondrías ese tamaño en sus componentes (datos del *heap*, tabla TOAST y su índice, índices de la tabla, mapa de espacio libre y mapa de visibilidad) con las funciones de tamaño del material. Describe qué conclusión sacarías si el 80 % del tamaño está en TOAST y qué decisiones de diseño podrías revisar (estrategia de almacenamiento y compresión por columna).

2. **Un `UPDATE` masivo y el tamaño de la tabla.** Una tabla de 50 GB recibe un `UPDATE` que modifica todas sus filas. Explica qué ocurre con el tamaño de la tabla y de sus índices, por qué la tabla no vuelve a su tamaño original tras `VACUUM` y qué papel tienen el mapa de espacio libre y el mapa de visibilidad después de la operación. Diferencia la hinchazón exacta de la aproximada y cómo medirías cada una.

3. **Decisiones de diseño físico.** Para cada tabla, decide qué ajuste físico del material aplicarías y justifica:
   - a) Una tabla de sesiones de usuario cuyas filas se actualizan constantemente en columnas no indexadas: valora el `fillfactor`.
   - b) Una tabla de eventos de 2 000 millones de filas que crece por fecha y se consulta por rangos de fecha: valora un índice BRIN frente a un B-tree.
   - c) Una columna con documentos JSON de 50 KB que casi nunca se leen en las consultas habituales: valora la estrategia de almacenamiento de la columna.
   - d) Una columna de texto muy comprimible: valora el método de compresión.

4. **Recuperar espacio.** Una tabla tiene un 60 % de hinchazón y el disco se está llenando. Compara las opciones del material para recuperar espacio (`VACUUM`, `VACUUM FULL`, reconstrucción en línea con herramientas externas, crear y sustituir) en cuanto a espacio liberado al sistema operativo, bloqueos, espacio adicional necesario durante la operación y tiempo. Decide cuál usarías en una tabla de producción en uso continuo y explica cuándo una relación puede reducir su tamaño en disco sin reescribirse.
