# Examen diario — Semana 54, Día 3: python-oracledb

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 54, Día 3: *python-oracledb*), `FUNDAMENTALS/S54D3_PYTHON_ORACLEDB.md`.
- **Motores involucrados:** Oracle Database, con comparaciones puntuales con PostgreSQL.
- **Temas incluidos (nivel de desarrollo seguro):**
  - Modos Thin y Thick.
  - Conexión por servicio y credenciales.
  - Variables *bind* e identificadores.
  - Transacciones y confirmaciones implícitas.
  - `arraysize`, `executemany`, pool y PL/SQL.
  - Trazabilidad, tiempos máximos, tipos y errores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Reportes → Semana 54, Día 4; API y ORDS → Día 5.
  - Contenedores → Semana 57; Data Pump y migraciones → Semana 64.
  - psycopg (Semana 54, Día 2), RMAN, Data Guard, RAC y *hard parse* se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre los modos Thin y Thick? Da un caso para cada uno.

2. ¿Por qué se conecta a un servicio y no a un SID?

3. ¿Qué dos ventajas dan las variables *bind* en Oracle?

4. ¿Qué ocurre con los cambios sin confirmar al salir de `with oracledb.connect(...)`? Compara con psycopg.

5. ¿Qué efecto tiene un `CREATE TABLE` en una transacción con cambios pendientes?

6. ¿Qué controla `arraysize` y qué coste tiene aumentarlo?

7. ¿Para qué se rellenan `conn.module` y `conn.action`?

8. ¿Qué diferencia hay entre un error `ORA-` y uno `DPY-`?

9. ¿Por qué se activa `fetch_decimals` para importes?

---

## Sección práctica

**Ejercicio 1. Elegir el modo y la credencial.**

a) Herramienta de inventario dentro de un contenedor.
b) Script local con autenticación del sistema operativo.
c) Conexión con un wallet de contraseñas.
d) Escribe la activación del modo Thick. ¿Cuándo debe llamarse?
e) ¿Qué privilegios das al usuario que solo consulta el espacio?

**Ejercicio 2. Corregir el código.**

```python
import oracledb
conn = oracledb.connect("system/Clave@db01:1521/ORCL")
cur = conn.cursor()
for u in usuarios:
    cur.execute("SELECT count(*) FROM dba_objects WHERE owner = '" + u + "'")
    print(cur.fetchone())
cur.execute("INSERT INTO auditoria VALUES (SYSDATE, 'revision')")
```

a) Encuentra cinco problemas.
b) ¿Qué efecto tiene el bucle en la *shared pool*?
c) Reescribe la conexión con argumentos, credencial externa, límite y trazabilidad.
d) Reescribe la consulta.
e) ¿Queda guardado el `INSERT`? Corrígelo.

**Ejercicio 3. Mejorar el rendimiento.** Cada viaje de red cuesta 2 ms. Ignora el resto del coste.

a) Se leen 100.000 filas con `arraysize` de 100. ¿Cuántos viajes hay y cuánto tardan?
b) ¿Y con `arraysize` de 2.000?
c) Se insertan 50.000 filas una a una. ¿Cuánto tiempo se pierde en la red?
d) Reescríbelo con `executemany` y trata las filas erróneas.
e) ¿Cuándo confirmas si algunas filas fallan? Justifica dos políticas posibles.

**Ejercicio 4. Escribir funciones.**

a) Tablespaces por encima de un umbral, con variable *bind*.
b) Rol de la base y, si es standby, sus retrasos.
c) Llamada a `DBMS_STATS.GATHER_TABLE_STATS` con parámetros por nombre.
d) Validación de un nombre de tabla antes de usarlo en SQL dinámico.
e) Lectura del código y del mensaje de un error de base de datos.

**Ejercicio 5. Diagnosticar.**

a) Aparece `ORA-12514` durante unos segundos en un *switchover*.
b) Aparece `ORA-00942`. ¿Lo reintentas?
c) Una consulta se queda bloqueada durante horas y la herramienta no termina.
d) Un CLOB llega como objeto y no como texto.
e) `V$DATAGUARD_STATS` devuelve `+00 00:02:30`. ¿Qué tipo llega a Python y cómo comparas con 60 segundos?
f) Un script hace `INSERT`, luego `CREATE INDEX` y falla. El desarrollador ejecuta `rollback()` y el `INSERT` sigue. Explica.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sin cliente Oracle, fácil de instalar; con cliente, para funciones o autenticación especiales. |
| T2 | El servicio puede seguir al rol o moverse entre instancias. |
| T3 | Seguridad y reutilización del cursor en la *shared pool*. |
| T4 | Se revierten y se cierra; psycopg confirma si no hay error. |
| T5 | Confirma antes y después: los cambios ya no se pueden revertir. |
| T6 | Filas por viaje; más memoria. |
| T7 | Identifican la herramienta en `V$SESSION`, ASH y AWR. |
| T8 | Del servidor; del controlador. |
| T9 | Evita la imprecisión de `float`. |
| P1 | a) Thin. b) Thick. c) Thick con `externalauth`. d) `init_oracle_client()`, una vez y antes de conectar. e) `CREATE SESSION` y lectura de las vistas necesarias. |
| P2 | a) Clave escrita, usuario `SYSTEM`, SQL concatenado, sin `commit` y sin cierre ni límite. b) Un *hard parse* por valor distinto. c) `with`, secreto externo, `call_timeout` y `module`. d) `owner = :o`, o una consulta agrupada. e) No: `conn.commit()`. |
| P3 | a) 1.000 viajes, 2 s. b) 50 viajes, 0,1 s. c) 100 s. d) `batcherrors=True` y `getbatcherrors()`. e) Confirmar las válidas y registrar las demás, o revertir todo si deben ir juntas. |
| P4 | a) `DBA_TABLESPACE_USAGE_METRICS` con `:umbral`. b) `V$DATABASE` y `V$DATAGUARD_STATS`. c) `callproc` con `keyword_parameters`. d) Patrón estricto y existencia en el diccionario, o `DBMS_ASSERT`. e) `(error,) = e.args`, con `code` y `message`. |
| P5 | a) El servicio cambia de sitio: reintento limitado y nueva conexión. b) No: objeto, esquema o permiso. c) Falta `call_timeout`. d) `fetch_lobs = False` si el tamaño lo permite. e) Texto: convertirlo a 150 s; supera el límite. f) El DDL confirmó el `INSERT` antes de ejecutarse. |
