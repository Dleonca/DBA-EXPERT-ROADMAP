# Examen diario — Semana 12, Día 3: SQL dinámico

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 12, Día 3: *SQL dinámico*), `FUNDAMENTALS/S12D3_SQL_DINAMICO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño, seguridad y rendimiento):**
  - Cuándo está justificado el SQL dinámico; elementos de una sentencia dinámica y cómo incorporarlos con seguridad.
  - Oracle: `EXECUTE IMMEDIATE` (`INTO`, `BULK COLLECT`, `USING`, `RETURNING`), `OPEN ... FOR`, enlace por posición frente a por nombre, `COMMIT` implícito del DDL; `DBMS_SQL` y su conversión a `REF CURSOR`.
  - PostgreSQL: `EXECUTE ... USING`, `RETURN QUERY EXECUTE`, `FOR ... IN EXECUTE`, `PREPARE`/`EXECUTE` SQL, `format(%I/%L/%s)`, `\gexec`.
  - Alternativas (macros SQL, funciones SQL integrables, vistas, particionamiento, `CASE`, generación en el despliegue).
  - SQL estático frente a dinámico (validación, dependencias, invalidación, plan, privilegios).
  - Literales frente a variables de enlace y `CURSOR_SHARING`; planificación del SQL dinámico en PostgreSQL.
  - Derechos del definidor y del invocador (roles deshabilitados en Oracle; `search_path` en PostgreSQL).
  - Validación de identificadores (`regclass`, `DBMS_ASSERT`, lista blanca).
  - Variantes de inyección (incluidas la de segundo orden y la lateral por NLS); diagnóstico de errores; DDL dinámico y transacciones.
  - Reglas de seguridad; auditoría del código dinámico; rendimiento; búsquedas con filtros opcionales; SQL dinámico para administración.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PL/SQL avanzado → Semana 12, Día 4; bulk processing → Semana 12, Día 5.
  - SQL tuning y planes → Semana 13; cursor sharing y CBO → Semana 32.
  - Roles, privilegios y auditoría → Semanas 16 y 21.
  - Particionamiento → Semana 68.
  - Seguridad avanzada → Semanas 65 y 72.
  - No se pide escribir código completo.

---

## Sección teórica

1. ¿Cuándo está justificado el SQL dinámico y cuándo no? Enuncia la regla general del material.

2. Explica cómo incorporar con seguridad cada elemento variable de una sentencia: valores, identificadores, palabras clave, fragmentos arbitrarios y literales en DDL.

3. Explica las particularidades de `EXECUTE IMMEDIATE` en Oracle: enlace por posición frente a por nombre, lo que no pueden sustituir las variables de enlace, el punto y coma final y el efecto del DDL.

4. ¿Cuándo es necesario `DBMS_SQL` en lugar del SQL dinámico nativo? ¿Qué aporta su conversión a `REF CURSOR`?

5. Compara el SQL estático y el dinámico en validación, dependencias, invalidación, plan y privilegios.

6. Explica el efecto de concatenar literales en la *library cache* de Oracle y los valores de `CURSOR_SHARING`. ¿Por qué el impacto de los literales en rendimiento es menor en PostgreSQL, y por qué siguen siendo imprescindibles los parámetros?

7. Explica cómo afectan los derechos del definidor al SQL dinámico en cada motor. ¿Por qué un SQL dinámico vulnerable en una rutina con derechos del definidor es tan grave?

8. Explica las técnicas de validación de identificadores en cada motor. ¿Por qué comprobar que el objeto existe no basta?

9. Explica la inyección de segundo orden y la inyección lateral por NLS. ¿Por qué ningún tipo de valor debe concatenarse?

---

## Sección práctica

**Ejercicio 1. Revisar código inseguro.** Identifica la vulnerabilidad y propón la forma segura:

a) `EXECUTE 'SELECT * FROM cliente WHERE nombre = ''' || p_nombre || '''';` (PostgreSQL).
b) Un procedimiento de Oracle que construye `'DELETE FROM ' || p_tabla`.
c) Una función que recibe `p_dir` y concatena `' ORDER BY fecha ' || p_dir`.
d) Un procedimiento de Oracle que concatena una variable `DATE` en el texto de la consulta.
e) Un proceso nocturno que construye SQL dinámico con nombres de clientes guardados en una tabla.
f) Un procedimiento `AUTHID DEFINER` del esquema administrador que ejecuta un SQL dinámico construido con un parámetro.

**Ejercicio 2. Búsqueda con filtros opcionales.** Una pantalla tiene diez criterios opcionales.

a) Explica el problema del enfoque estático con `(:x IS NULL OR col = :x)`.
b) Describe el enfoque dinámico con solo los filtros presentes y por qué debe seguir usando parámetros.
c) En Oracle, las variables de enlace se asocian por posición. Describe la técnica habitual para incluir siempre todos los parámetros.
d) ¿Cuántos textos distintos genera el enfoque dinámico y por qué no es un problema?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) Una aplicación Oracle llena la *library cache* de cursores de un solo uso y sufre contención.
b) Un procedimiento de Oracle con SQL dinámico falla al ejecutarse con `ORA-01031` aunque el propietario tiene el privilegio a través de un rol.
c) Una función PL/pgSQL `SECURITY DEFINER` con SQL dinámico usa objetos no calificados y un usuario consigue que use una tabla suya.
d) Un error de SQL dinámico no indica qué sentencia se construyó. ¿Qué prácticas de diagnóstico propone el material?
e) Una función PL/pgSQL intenta ejecutar `CREATE INDEX CONCURRENTLY` con `EXECUTE` y falla.
f) Un procedimiento de Oracle ejecuta `EXECUTE IMMEDIATE 'CREATE TABLE ...'` en mitad de una transacción con cambios que el usuario quería revertir.

**Ejercicio 4. Elegir la técnica.** Indica si usarías SQL estático, dinámico nativo, `DBMS_SQL` o una alternativa, y por qué:

a) Filtrar pedidos por cliente con un valor variable.
b) Generar `GRANT SELECT` para todas las tablas de un esquema.
c) Una herramienta que exporta el resultado de cualquier consulta sin conocer sus columnas.
d) Consultar "la tabla del mes" (`ventas_2026_12`).
e) Reutilizar la lógica de una consulta parametrizada sin coste por fila en Oracle 21c.
f) Ordenar por una de tres columnas fijas elegida por el usuario.

**Ejercicio 5. Scripts administrativos.** Diseña un script que elimine las particiones de más de 24 meses.

a) ¿De qué catálogo obtendrías los nombres en cada motor?
b) ¿Cómo construirías los nombres de forma segura?
c) Enumera las buenas prácticas del material para estos scripts (simulación, registro, etc.).
d) ¿Cómo ejecutarías en PostgreSQL sentencias generadas que no admiten transacciones?
e) ¿Qué priorizarías en una auditoría del código dinámico existente?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Está justificado cuando varía la estructura (tablas, columnas, listas, DDL en PL/SQL, filtros opcionales, columnas desconocidas); los valores no. SQL estático siempre que se pueda; en el dinámico, valores como parámetros. |
| T2 | Valores con `USING`; identificadores validados y entrecomillados (`%I`, `quote_ident`, `ENQUOTE_NAME`); palabras clave por lista blanca; nunca fragmentos del exterior (interfaz estructurada); literales en DDL con `%L` o `ENQUOTE_LITERAL`. |
| T3 | En SQL se enlaza por posición (un nombre repetido cuenta dos veces); en bloques PL/SQL, por nombre. Los binds no sustituyen identificadores, palabras clave ni DDL. Sin punto y coma salvo bloques PL/SQL. El DDL hace COMMIT implícito. |
| T4 | Columnas o binds desconocidos hasta la ejecución, analizar una vez y ejecutar muchas, describir sin ejecutar. `TO_REFCURSOR` combina el enlace flexible con devolver un REF CURSOR. |
| T5 | Estático: validado al compilar (o en la 1.ª ejecución en PG), dependencias registradas, invalidación, plan cacheado, privilegios al compilar. Dinámico: todo en ejecución, sin dependencias, errores al ejecutar, plan por EXECUTE (PG) o compartido por texto exacto (Oracle). |
| T6 | Un cursor padre por literal: hard parses y library cache llena. EXACT (por defecto), FORCE (remedio con efectos), SIMILAR (obsoleto). PG no tiene caché compartida y planifica en cada EXECUTE; los parámetros evitan la inyección y aseguran tipos correctos. |
| T7 | Oracle con DEFINER: roles deshabilitados, solo privilegios directos. PG DEFINER: fijar `search_path`. La inyección actúa con los privilegios del propietario. |
| T8 | `format('%I')`/`quote_ident`, `regclass`/`to_regclass`; `DBMS_ASSERT.ENQUOTE_NAME`, `SIMPLE_SQL_NAME`, `SQL_OBJECT_NAME`; lista blanca. Un objeto válido de otro esquema también puede ser indebido: limitar qué objetos. |
| T9 | Segundo orden: un dato guardado se concatena después. NLS: fechas o números convertidos a texto con NLS manipulables. Los binds eliminan la conversión a texto. |
| P1 | a) Inyección: `= $1 USING p_nombre`. b) Por identificador: `DBMS_ASSERT` y lista blanca. c) Por palabra clave: CASE con lista blanca. d) Inyección lateral: bind. e) Segundo orden: binds y validación. f) Escalada: binds, validación, privilegios mínimos o CURRENT_USER. |
| P2 | a) Un único plan para todas las combinaciones, sin índices óptimos. b) Añadir solo los filtros presentes, con valores como parámetros. c) Incluir siempre todos los binds (`(1=1 OR :x IS NULL)`) en los filtros ausentes. d) Uno por combinación usada, pocas en la práctica. |
| P3 | a) Literales: binds (`CURSOR_SHARING = FORCE` como paliativo). b) Roles deshabilitados en DEFINER: GRANT directo. c) `search_path` no fijado: `SET search_path` y calificar. d) Construir el texto en una variable y registrarlo, CONTEXT, `FORMAT_ERROR_BACKTRACE`, probarlo con EXPLAIN. e) Las funciones están dentro de una transacción: `\gexec` o un script. f) COMMIT implícito: separar el DDL. |
| P4 | a) Estático. b) Dinámico generado desde el catálogo. c) `DBMS_SQL`. d) Dinámico o particionamiento declarativo. e) Macro SQL. f) CASE en ORDER BY estático o dinámico con lista blanca. |
| P5 | a) `pg_inherits`/`pg_partitioned_table`; `DBA_TAB_PARTITIONS` (`HIGH_VALUE`). b) `%I`/`regclass`; `DBMS_ASSERT`. c) Generar como texto para revisar (simulación), entrecomillar, registrar cada sentencia y su resultado. d) `\gexec` desde psql o scripts. e) Rutinas DEFINER con propietarios privilegiados ejecutables por usuarios poco privilegiados. |
