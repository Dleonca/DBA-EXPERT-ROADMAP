# Examen diario — Semana 69, Día 5: Datos externos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 69, Día 5: *Datos externos*), `FUNDAMENTALS/S69D5_DATOS_EXTERNOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Consultar en el lugar o cargar.
  - Formatos de archivo.
  - `COPY`, `\copy` y `file_fdw`.
  - Tablas externas de Oracle.
  - Tablas híbridas y almacenamiento de objetos.
  - Seguridad, calidad y copias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Soluciones avanzadas → Semana 69, Día 6 (no se evalúa).
  - Incidentes → Semana 70; costes → Semana 71; protección de datos y riesgos → Semana 72.
  - Data Pump (Semana 64), auditoría (Semana 65), Data Warehouse (Semana 66), particionamiento (Semana 67), extensiones y FDW (Semana 69, Días 3 y 4) se dan por conocidos.

---

## Sección teórica

1. ¿Cuándo conviene consultar un archivo sin cargarlo y cuándo cargarlo?

2. ¿Qué diferencia hay entre `COPY ... FROM 'archivo'` y `\copy`?

3. ¿Por qué `COPY` es más rápido que muchos `INSERT`?

4. ¿Para qué sirve una tabla intermedia (*staging*)?

5. ¿Qué ventaja tiene Parquet frente a CSV para analítica?

6. ¿Qué es un `DIRECTORY` en Oracle?

7. ¿Para qué sirven `BADFILE` y `REJECT LIMIT`?

8. ¿Por qué `pg_execute_server_program` es un permiso peligroso?

9. ¿Incluye el backup de la base los archivos externos? Explica.

---

## Sección práctica

**Ejercicio 1. Elegir la solución.** Justifica:

a) CSV diario de 2 GB que se consulta cientos de veces
b) Archivo de hace ocho años consultado una vez al año
c) Millones de filas para analistas que leen 4 columnas de 80
d) CSV en el portátil de un usuario, sin acceso al servidor
e) Base en un servicio gestionado y archivos en almacenamiento de objetos

**Ejercicio 2. Cargar en PostgreSQL.** Llega `clientes.csv`, separado por `;`, con cabecera.

a) Escribe la tabla intermedia, con columnas de texto.
b) Escribe la carga y la comprobación de la cabecera.
c) Escribe el paso que inserta los nuevos y actualiza los existentes.
d) ¿Dónde guardas las filas no válidas y cómo avisas?
e) El mismo archivo se carga dos veces. ¿Cómo evitas duplicados?

**Ejercicio 3. Usar tablas externas de Oracle.**

a) Escribe las órdenes para crear un directorio y permitir su lectura a `etl`.
b) Nombra las partes de una tabla externa y para qué sirve cada una.
c) La consulta da error porque se superó el límite de rechazos. ¿Qué archivos lees y en qué orden actúas?
d) Escribe la carga por ruta directa en `clientes`.
e) ¿Qué riesgo tiene cargar con `NOLOGGING` si hay una standby?

**Ejercicio 4. Archivar ventas.** Las ventas de más de 5 años ocupan 3 TB y casi no se consultan.

a) Describe los pasos para sacarlas de la base sin perder datos.
b) ¿Qué comprobaciones haces antes de borrar la partición?
c) ¿Cómo las consultas después en Oracle desde la misma tabla?
d) ¿Y en PostgreSQL?
e) ¿Cómo proteges y conservas los archivos?

**Ejercicio 5. Resolver situaciones.**

a) Tras una conmutación, la tabla externa falla porque no existe el archivo. Explica y corrige.
b) Un informe da un resultado distinto porque el archivo se sustituyó durante la lectura. ¿Cómo debe entregarse?
c) Un proveedor cambia el orden de dos columnas y la carga termina bien con datos incorrectos. ¿Qué controles faltaban?
d) Una aplicación tiene `pg_read_server_files`. ¿Qué podría leer?
e) La carga rechaza todos los importes como `1.234,50`. Explica y corrige.
f) Un compañero propone analizar 10 TB de Parquet desde el primario. Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Uso puntual; uso frecuente o con integridad. |
| T2 | Archivo del servidor; archivo del cliente. |
| T3 | Menos viajes y trabajo por fila. |
| T4 | Validar antes de tocar la tabla final. |
| T5 | Lee solo columnas y grupos necesarios, y comprime. |
| T6 | Nombre de la base que apunta a una ruta del servidor. |
| T7 | Guardar filas malas; decidir cuántas se admiten. |
| T8 | Ejecuta programas como el usuario del servidor. |
| T9 | No: necesitan su propia protección. |
| P1 | a) Cargar. b) Consultar en el lugar. c) Parquet y motor analítico. d) `\copy`. e) Extensión o paquete del proveedor. |
| P2 | a) Tabla `UNLOGGED` o temporal con texto. b) `COPY` con `HEADER match` y delimitador. c) `MERGE` u `ON CONFLICT`, con conversión validada. d) Tabla de rechazos, recuento y alerta. e) Clave única y registro de archivos cargados. |
| P3 | a) `CREATE DIRECTORY` y `GRANT READ`. b) Tipo, directorio, reglas, archivo y límite. c) Registro y rechazos; corregir causa y repetir. d) `INSERT /*+ APPEND */ ... SELECT` y confirmar. e) Faltan esos datos en la standby, salvo registro forzado. |
| P4 | a) Exportar, comprobar, copiar en otro lugar, probar lectura y separar. b) Filas, sumas y restauración. c) Tabla híbrida. d) Tabla externa sobre los archivos. e) Cifrado, versiones, permisos y plazo. |
| P5 | a) Era un archivo local: almacenamiento accesible desde todos los nodos. b) Nombre temporal y cambio de nombre final. c) Cabecera, esquema acordado y reglas de valores. d) Configuración, claves y datos accesibles para `postgres`. e) Formato regional: convertir separadores en la tabla intermedia. f) Consume CPU, red y memoria: motor separado. |
