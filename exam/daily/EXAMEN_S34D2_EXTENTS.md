# Examen diario — Semana 34, Día 2: Extents

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 34, Día 2: *Extents*), `FUNDAMENTALS/S34D2_EXTENTS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Mapas de bits de espacio en los archivos (gestión local).
  - Tamaños de extensión con `AUTOALLOCATE` y `UNIFORM`.
  - Asignación paso a paso y liberación de extensiones.
  - Segmento de ordenación del tablespace temporal.
  - Recorte de extensiones en cargas directas paralelas.
  - Espacio libre y fragmentación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Formato del bloque → Semana 34, Día 3; búsqueda de bloques para insertar → Día 4; ASM → Día 5.
  - Planificación de capacidad → Semana 39.
  - Particionamiento → Semana 68.
  - Administración de tablespaces y *Resumable* (Semana 25, Día 3) y segmentos (Semana 34, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Cómo registra un tablespace con gestión local qué espacio está libre? ¿Qué ventaja tiene sobre el diccionario?

2. ¿Qué representa cada bit del mapa en `UNIFORM` y en `AUTOALLOCATE`?

3. ¿Por qué `AUTOALLOCATE` aumenta el tamaño de las extensiones a medida que crece el segmento?

4. Compara `AUTOALLOCATE` y `UNIFORM` en previsibilidad, desperdicio y fragmentación.

5. ¿Qué operaciones devuelven extensiones al tablespace y cuáles no?

6. ¿Por qué `MOVE` necesita temporalmente más espacio que el segmento original?

7. ¿Por qué el tablespace temporal "siempre está lleno" y qué debes vigilar en su lugar?

8. ¿Qué es el recorte de extensiones en una carga paralela y por qué no funciona con `UNIFORM`?

9. ¿Cuándo importa la fragmentación del espacio libre y cuándo es irrelevante?

---

## Sección práctica

**Ejercicio 1. Contar extensiones.** Usa el comportamiento habitual de `AUTOALLOCATE` (64 KB hasta 1 MB; 1 MB hasta 64 MB; 8 MB hasta 1 GB; 64 MB después).

a) ¿Cuántas extensiones tendrá un segmento de 200 MB?
b) ¿Y uno de 5 GB?
c) ¿Cuántas tendría el de 200 MB con `UNIFORM SIZE 1M`? ¿Y con `UNIFORM SIZE 64M`, y cuánto espacio ocuparía?
d) Un esquema tiene 12.000 tablas de unos 20 KB. ¿Cuánto espacio mínimo necesita con cada una de las tres opciones?
e) ¿Puedes basar un script en esos umbrales exactos?

**Ejercicio 2. Liberar espacio.** Una tabla de 80 GB contiene solo 5 GB de datos útiles tras un borrado masivo.

a) Indica el efecto sobre las extensiones de: `DEALLOCATE UNUSED`, `SHRINK SPACE`, `MOVE`, `TRUNCATE … REUSE STORAGE`.
b) ¿Cuánto espacio libre adicional exige `MOVE` y cuánto `SHRINK`?
c) Se recargará por completo cada noche con el mismo volumen. ¿Qué variante de `TRUNCATE` elegirías?
d) Tras liberar las extensiones, el archivo de datos sigue midiendo lo mismo. ¿Por qué? ¿Qué puede impedir reducirlo?
e) Un `DROP TABLE` no ha liberado espacio. ¿Qué ha ocurrido?

**Ejercicio 3. Diagnosticar el temporal.** A las 10:00 el equipo recibe la alerta "TEMP al 100 %". `V$SORT_SEGMENT` muestra: `TOTAL_EXTENTS = 40.000`, `USED_EXTENTS = 120`, `FREE_EXTENTS = 39.880`, con extensiones de 1 MB.

a) ¿Hay un problema? Calcula el uso real.
b) Explica por qué el monitor informa de un 100 %.
c) ¿Qué consulta debería usar la alerta?
d) A las 11:00 aparece `ORA-01652` con `USED_EXTENTS = 40.000`. ¿Cómo encuentras al responsable?
e) ¿Cuándo tiene sentido `SHRINK SPACE` en el temporal?

**Ejercicio 4. Carga paralela.** Una carga `INSERT /*+ APPEND PARALLEL(16) */` escribe 10 GB en un tablespace `UNIFORM SIZE 64M`, todas las noches. Supón que la última extensión de cada servidor queda, de media, medio vacía.

a) ¿Cuánto espacio se desperdicia por carga?
b) ¿Y en un año?
c) ¿Qué cambiaría con `AUTOALLOCATE`?
d) ¿Qué efecto secundario tendrían los recortes en los tamaños de extensión?
e) ¿Se aprovechará ese hueco en la carga siguiente? Justifícalo.

**Ejercicio 5. Seguir una asignación.** Un `INSERT` necesita una extensión de 8 MB. El tablespace tiene dos archivos: el primero, con huecos libres de 3 MB como máximo; el segundo, lleno, pero autoextensible con 2 GB de margen. Hay además 20 GB de objetos en la papelera.

a) Describe las opciones de Oracle y qué puede ocurrir.
b) ¿Por qué no sirven los huecos del primer archivo, aunque sumen 500 MB?
c) ¿Dónde se anota la nueva extensión y qué bloques se modifican?
d) Si todo fallara, ¿qué error recibiría la aplicación si el segmento es una tabla? ¿Y un índice?
e) Escribe una consulta que muestre el mayor hueco libre por tablespace.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mapas de bits en cada archivo: cambios locales, sin tablas del diccionario ni su contención. |
| T2 | Una extensión uniforme; 64 KB. |
| T3 | Los pequeños ocupan poco y los grandes tienen pocas extensiones. |
| T4 | Tamaños variables, poco desperdicio y huecos dispares; tamaño fijo, mínimo de una extensión y cualquier hueco reutilizable. |
| T5 | `TRUNCATE`, `DROP … PURGE`, `SHRINK`, `DEALLOCATE`, `MOVE` y `REBUILD` al terminar. No: `DELETE` ni `DROP` a la papelera. |
| T6 | Copia los datos a un segmento nuevo y libera el antiguo solo al final. |
| T7 | El segmento de ordenación conserva las extensiones para reutilizarlas. Uso real por sesión y extensiones usadas. |
| T8 | Reducir la última extensión de cada servidor a lo usado. `UNIFORM` exige un tamaño único. |
| T9 | Al reducir archivos (espacio ocupado al final) o si no hay un hueco contiguo suficiente; irrelevante con `UNIFORM`. |
| P1 | a) 16 + 63 + 17 = 96. b) 16 + 63 + 120 + 64 = 263. c) 200; 4, con 256 MB. d) ≈ 750 MB, ≈ 11,7 GB y 750 GB. e) No: no es un contrato documentado; consultar `DBA_EXTENTS`. |
| P2 | a) Libera solo por encima de la marca de agua (poco o nada); compacta, baja la marca y libera; segmento nuevo compacto; vacía y conserva todas. b) Unos 5 GB más los índices si se reconstruyen; prácticamente nada, aunque genera *undo* y *redo*. c) `REUSE STORAGE`. d) El espacio vuelve al tablespace; una extensión ocupada al final impide `RESIZE`. e) Está en la papelera: `PURGE`. |
| P3 | a) No: 120 MB de 40 GB (0,3 %). b) Mide extensiones asignadas al segmento, no en uso. c) `DBA_TEMP_FREE_SPACE` o `V$SORT_SEGMENT` con extensiones usadas. d) `V$TEMPSEG_USAGE` con `V$SESSION`, por espacio y `SQL_ID`. e) Tras un pico excepcional que no se repetirá. |
| P4 | a) 16 × 32 MB = 512 MB. b) ≈ 182 GB. c) Se recortaría en unidades de 64 KB. d) Tamaños no estándar. e) No: las cargas directas escriben por encima de la marca de agua. |
| P5 | a) Ampliar el segundo archivo o purgar la papelera; en cualquier caso, el `INSERT` probablemente funcione. b) La extensión debe ser contigua. c) Mapa de bits del archivo, mapa de extensiones de la cabecera y L1 nuevos. d) `ORA-01653` y `ORA-01654` (o suspensión con *Resumable*). e) `DBA_FREE_SPACE` con `MAX(bytes)` agrupado por `tablespace_name`. |
