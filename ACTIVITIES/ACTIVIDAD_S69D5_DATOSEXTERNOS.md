# Actividad práctica — Semana 69, Día 5: Datos externos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S69D5_DATOS_EXTERNOS.md`).

## 1. Cargar o virtualizar

Para cada caso, decide entre cargar, virtualizar, replicar (CDC) o exportar, y justifica con frecuencia de consulta, frescura y volumen:

a) Un CSV diario de 2 millones de filas de un proveedor.
b) Archivos Parquet de un lago de datos consultados una vez al trimestre.
c) Logs del servidor que se quieren analizar con SQL.
d) Datos históricos de más de 7 años que casi no se consultan.

## 2. Ingesta robusta

Diseña la ingesta del CSV del caso a) en dos fases: carga masiva en una tabla de staging (y qué opciones de 17+ usarías para tolerar errores), validación, gestión de rechazos y `MERGE` en la tabla final. Explica la diferencia entre `COPY` con archivo y `\copy`, y por qué `pg_execute_server_program` equivale a ejecutar comandos del SO como `postgres`.

## 3. Oracle y almacenamiento de objetos

a) Diseña una tabla externa en Oracle y una descarga con Data Pump.
b) Diseña una tabla híbrida particionada con los históricos en almacenamiento de objetos (19c+) e indica sus requisitos de licencia y de `DBMS_CLOUD`.
c) Explica cómo exportarías e importarías datos con almacenamiento de objetos en RDS/Aurora PostgreSQL.

## 4. Riesgos y gobierno

a) Explica por qué los datos externos quedan fuera de los backups, la replicación y la seguridad de la base (RLS, auditoría) y qué implica para la alta disponibilidad.
b) Explica por qué una tabla externa se lee completa en cada consulta y qué consecuencias tiene.
c) Diseña el control de privilegios de acceso a archivos, programas y credenciales del almacenamiento de objetos.
d) Diseña el gobierno de los datos externos (catálogo, contratos, calidad, linaje, retención, datos personales).
e) Explica por qué separarías la analítica pesada sobre lagos de datos del servidor operacional.
