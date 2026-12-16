# Actividad práctica — Semana 12, Día 3: SQL dinámico

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S12D3_SQL_DINAMICO.md`).

1. **¿Está justificado?** Para cada necesidad, decide si usarías SQL dinámico o una alternativa del material (SQL estático, consulta con filtros opcionales, macro SQL, vista) y justifícalo:
   - a) Un buscador de clientes con 6 filtros opcionales.
   - b) Un procedimiento que hace `ANALYZE` o recopila estadísticas de todas las tablas de un esquema.
   - c) Una consulta con el nombre de la tabla fijo y un único filtro por identificador.
   - d) Un informe que debe devolver columnas que solo se conocen en tiempo de ejecución.

   Para d), explica qué ofrece `DBMS_SQL` en Oracle frente a `EXECUTE IMMEDIATE`.

2. **Buscador con filtros opcionales.** Diseña el buscador del caso 1-a en ambos motores construyendo la sentencia dinámicamente: solo se añaden las condiciones de los filtros recibidos, los valores siempre van como variables de enlace (`USING`) y los identificadores, si los hubiera, se validan. Explica qué ventaja tiene sobre la forma estática `(:p IS NULL OR col = :p)` en cuanto a planes de ejecución, y qué efecto tendría sobre la shared pool de Oracle o la planificación de PostgreSQL si los valores se concatenaran como literales.

3. **Inyección SQL.** Para cada fragmento, explica la vulnerabilidad con un valor de ejemplo malicioso, qué podría lograr el atacante y cómo lo corregirías:
   - a) Un procedimiento Oracle con derechos del definidor que concatena un nombre de tabla recibido como parámetro.
   - b) Una función PostgreSQL que construye un `ORDER BY` con el nombre de una columna recibido del usuario.
   - c) Un procedimiento Oracle que concatena una fecha convertida implícitamente a texto (inyección lateral por NLS).

   Enumera después las reglas de seguridad completas del material para el SQL dinámico.

4. **Operación y auditoría.** Analiza y propone acción:
   - a) Un procedimiento con derechos del definidor que ejecuta SQL dinámico falla con "tabla o vista no existe" aunque el propietario tiene el privilegio a través de un rol. Explica la causa.
   - b) Un DDL dinámico dentro de un procedimiento confirma inesperadamente el trabajo previo en Oracle: explica por qué y qué ocurriría en PostgreSQL.
   - c) Describe cómo auditarías el código existente de una base de datos para encontrar SQL dinámico potencialmente inseguro.
   - d) Explica cómo generarías y ejecutarías sentencias de mantenimiento desde `psql` sin escribir un bloque PL/pgSQL.
