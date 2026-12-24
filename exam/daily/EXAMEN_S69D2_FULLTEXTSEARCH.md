# Examen diario — Semana 69, Día 2: Full-text search

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 69, Día 2: *Full-text search*), `FUNDAMENTALS/S69D2_FULL_TEXT_SEARCH.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Del texto a los términos.
  - `tsvector`, `tsquery` y configuraciones.
  - Índices GIN y GiST.
  - Relevancia y resaltado.
  - Trigramas y errores de escritura.
  - Oracle Text y su mantenimiento.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Extensiones y vectores en profundidad → Semana 69, Día 3; FDW → Día 4; datos externos → Día 5.
  - Protección de datos → Semana 72.
  - Índices, planes, tareas programadas (Semana 53), consistencia (Semana 67) y JSONB (Semana 69, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre `LIKE '%palabra%'` y la búsqueda de texto completo?

2. ¿Qué son las palabras vacías y por qué se quitan?

3. ¿Qué es la raíz de una palabra y para qué sirve al buscar?

4. ¿Qué guardan `tsvector` y `tsquery`?

5. ¿Por qué documento y consulta deben usar la misma configuración de idioma?

6. ¿Qué es un índice invertido?

7. ¿Qué ventaja tiene `websearch_to_tsquery` con texto escrito por usuarios?

8. ¿Por qué ordenar por relevancia puede ser caro?

9. ¿Por qué un documento nuevo puede no aparecer en Oracle Text?

---

## Sección práctica

**Ejercicio 1. Construir la búsqueda en PostgreSQL.** `articulos(id, titulo, cuerpo)` contiene textos en español.

a) Escribe una columna generada con el título más importante que el cuerpo.
b) Escribe el índice.
c) Escribe una búsqueda de los artículos que contengan «copia» y «seguridad», pero no «nube».
d) Escribe la búsqueda de la frase «base de datos».
e) Muestra los 10 más relevantes con un fragmento resaltado, sin resaltar todos los resultados.

**Ejercicio 2. Elegir la técnica.** Indica qué usarías:

a) Buscar informes por palabras, con sus plurales
b) Encontrar «Gonzales» cuando el cliente es «González»
c) Buscar `ILIKE '%2026-A%'` en códigos
d) Autocompletar al escribir las primeras letras
e) Encontrar textos de significado parecido sin palabras comunes

**Ejercicio 3. Corregir errores.**

a) `CREATE INDEX ... USING gin (to_tsvector(cuerpo))` falla. Explica y corrige.
b) `to_tsquery('spanish', 'copia de seguridad')` da error. Explica y corrige.
c) Los textos se guardaron con `spanish` y se buscan con `english`. ¿Qué ocurre?
d) Buscar «el» no devuelve nada. ¿Es un fallo?
e) ¿Qué función usas para ver cómo se procesa cada palabra?

**Ejercicio 4. Configurar Oracle Text.**

a) Escribe un índice CONTEXT sobre `descripcion` que se sincronice al confirmar.
b) Escribe una consulta con `CONTAINS` y `SCORE`.
c) Una carga masiva fragmenta el índice al sincronizar cada confirmación. ¿Qué cambias?
d) Hay que buscar en título y descripción. ¿Qué elemento lo permite?
e) ¿Qué tarea periódica reduce la fragmentación?

**Ejercicio 5. Diagnosticar y decidir.**

a) Una búsqueda de un término muy común devuelve 800.000 filas y tarda 12 segundos en ordenarse. Propón tres mejoras.
b) `ts_headline` consume casi toda la CPU. Corrige la consulta.
c) Las búsquedas GIN se vuelven lentas tras muchas inserciones y mejoran después de `VACUUM`. Explica.
d) La empresa pide facetas, sinónimos avanzados y millones de búsquedas al día. ¿Qué recomiendas y qué nuevo problema aparece?
e) Hay textos en español, inglés y francés en la misma tabla. ¿Cómo la diseñas?
f) ¿Cómo comprobarías que la búsqueda devuelve buenos resultados, además de ser rápida?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Compara caracteres; busca términos con reglas de idioma. |
| T2 | Muy frecuentes; no ayudan a distinguir. |
| T3 | Forma común; encuentra variantes. |
| T4 | Términos y posiciones del texto; términos y operadores. |
| T5 | Si no, las raíces pueden no coincidir. |
| T6 | De cada término a los documentos que lo contienen. |
| T7 | Acepta escritura libre sin errores de sintaxis. |
| T8 | Calcula cada coincidencia y después ordena. |
| T9 | El índice aún no se ha sincronizado. |
| P1 | a) `setweight`, configuración explícita y `coalesce`. b) GIN. c) `@@` con dos términos y negación. d) `phraseto_tsquery` o comillas web. e) Ordenar y limitar antes de `ts_headline`. |
| P2 | a) Texto completo. b) Trigramas. c) GIN de trigramas. d) Prefijo o trigramas. e) Vectores. |
| P3 | a) Depende de un ajuste: indicar el idioma. b) Faltan operadores: usar `websearch_to_tsquery` o `plainto_tsquery`. c) Faltan resultados. d) No: palabra vacía. e) `ts_debug`. |
| P4 | a) `CTXSYS.CONTEXT` y `SYNC (ON COMMIT)`. b) `CONTAINS(..., 1) > 0` y `SCORE(1)`. c) Sincronización manual o cada cierto tiempo. d) `MULTI_COLUMN_DATASTORE`. e) `CTX_DDL.OPTIMIZE_INDEX`. |
| P5 | a) Filtrar por fecha, guardar `tsvector` y exigir más términos. b) Aplicarlo solo tras `LIMIT`. c) Crece la lista pendiente. d) Motor dedicado; sincronización y consistencia. e) Columna de idioma y configuración por fila. f) Consultas reales con resultados esperados y revisión de usuarios. |
