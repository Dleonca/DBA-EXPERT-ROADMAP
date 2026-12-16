# Actividad práctica — Semana 54, Día 3: python-oracledb

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S54D3_PYTHON_ORACLEDB.md`).

## 1. Thin o Thick

Para cada necesidad, decide el modo del controlador y justifica:

a) Herramienta de monitorización en contenedores que se conecta a bases 19c.
b) Conexión a una base 11.2 heredada.
c) Una función que solo está disponible con el cliente de Oracle.
d) Una API ligera desplegada en muchos servidores sin instalar Oracle Client.

Explica qué ocurre si se llama a `init_oracle_client()` después de la primera conexión y qué limitaciones tiene Thin con `sqlnet.ora`.

## 2. Conexión e instrumentación

Diseña el módulo de acceso a Oracle: conexión a servicios con rol para entornos RAC y Data Guard, reintentos, credenciales fuera del código (wallet), usuario con privilegios mínimos, `call_timeout` (y qué pasa con la conexión al vencer) e instrumentación con `module`, `action` y `client_identifier`. Explica qué ganas en el diagnóstico con la instrumentación.

## 3. SQL seguro y transacciones

a) Explica por qué usarías siempre variables bind y cómo validarías un nombre de tablespace contra el diccionario antes de construir una sentencia DDL.
b) Un script inserta 10.000 filas y después ejecuta un `CREATE INDEX`; luego intenta un `rollback` por un error. Explica qué ocurre.
c) Explica cómo obtendrías los mensajes de `DBMS_OUTPUT` de un procedimiento.
d) Explica cómo tratarías los errores `ORA-` y `DPY-` por tipo.

## 4. Rendimiento, tipos y licencias

a) Explica cómo ajustarías `arraysize`/`prefetchrows` para una extracción grande y cómo usarías `executemany` para una carga.
b) Explica los riesgos de tipos con `NUMBER`, fechas sin zona horaria y LOB grandes.
c) Una herramienta consulta `DBA_HIST_SQLSTAT` y `V$ACTIVE_SESSION_HISTORY`. Indica qué licencia requiere y qué alternativa usarías sin ella.
d) Diseña una comprobación del rol de la base y del estado de Data Guard desde Python.
