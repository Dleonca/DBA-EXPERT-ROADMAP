# Actividad práctica — Semana 17, Día 3: Páginas y tuplas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S17D3_PAGINAS_TUPLAS.md`).

1. **Dibujar una página.** Dibuja una página de 8 kB de una tabla con su cabecera, los punteros de línea, el espacio libre y las tuplas, indicando hacia dónde crece cada zona. Sitúa en el dibujo dónde se guardan las marcas de visibilidad de cada tupla y el mapa de nulos. Explica qué es un TID, por qué los índices apuntan a punteros de línea y no directamente a las tuplas, y qué permite esa indirección durante la poda de la página.

2. **Calcular el tamaño de una fila.** Calcula el tamaño aproximado de una fila de esta tabla con las reglas de alineación y cabecera del material, y luego propone un orden de columnas que reduzca el relleno:

   ```text
   activo     boolean
   id         bigint
   codigo     smallint
   creado_en  timestamptz
   tipo       char(1)
   importe    numeric(12,2)
   cliente_id integer
   ```

   Explica qué cambia en el cálculo cuando varias columnas son NULL y cuánto ahorro supondría el nuevo orden en una tabla de 500 millones de filas.

3. **Inserción, HOT y poda.** Describe qué ocurre a nivel de página en cada paso: (a) se inserta una fila; (b) se actualiza una columna no indexada y hay espacio en la misma página (actualización HOT); (c) se actualiza una columna indexada; (d) otra sesión lee la página después de que las versiones antiguas dejaron de ser visibles para todos (poda); (e) `VACUUM` procesa la página. Indica en qué casos se modifican los índices y en cuáles no.

4. **Inspección y corrupción.** Explica qué información obtendrías con `pageinspect` de la cabecera, los punteros y las tuplas de una página, y por qué es una herramienta para investigar y no para la operación diaria. Después analiza una sospecha de corrupción: qué errores de lectura indicarían un problema a nivel de página, cómo verificarías la integridad estructural de tablas e índices con las herramientas del material y qué papel tienen las sumas de verificación de datos.
