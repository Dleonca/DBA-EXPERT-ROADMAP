# Examen diario — Semana 45, Día 1: Logical replication

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 45, Día 1: *Logical replication*), `FUNDAMENTALS/S45D1_LOGICAL_REPLICATION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de comprensión y elección):**
  - Replicación física frente a lógica.
  - Decodificación lógica y `pgoutput`.
  - Publicación, suscripción, *slot*, origen e identidad de réplica como conceptos.
  - Procesos y parámetros de ambos lados.
  - Modelo transaccional y aplicación en el suscriptor.
  - Limitaciones, riesgos operativos y casos de uso.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Filtros e identidades en detalle → Semana 45, Día 2; opciones de suscripción → Día 3; DDL y corte de una migración → Día 4; resolución de conflictos → Día 5.
  - Migraciones y `pg_upgrade` → Semana 64; captura de cambios (CDC) → Semana 67.
  - Replicación física y *slots* (Semana 44) se dan por conocidos.

---

## Sección teórica

1. ¿Qué se envía en la replicación lógica y en qué se diferencia de lo que se envía en la física?

2. ¿Por qué la lógica permite versiones mayores distintas y la física no?

3. ¿Para qué consulta el catálogo el proceso que decodifica el WAL?

4. ¿Qué función tienen el *slot* lógico y el origen de replicación? ¿En qué servidor está cada uno?

5. ¿En qué orden se aplican las transacciones? ¿Qué ocurre con las abortadas?

6. ¿Por qué hace falta una identidad de réplica para `UPDATE` y `DELETE`, pero no para `INSERT`?

7. ¿Se disparan los *triggers* del suscriptor? ¿Qué restricciones se comprueban y cuáles no?

8. ¿Por qué esta técnica no es la opción adecuada para alta disponibilidad de todo el clúster?

9. ¿Por qué un *slot* lógico abandonado es más dañino que uno físico sin `xmin`?

---

## Sección práctica

**Ejercicio 1. Elegir el método.** Decide entre física, lógica o ninguna de las dos, y justifica:

a) Réplica completa lista para sustituir al primario.
b) Llevar cinco tablas a una base de informes con índices propios.
c) Pasar de la versión 16 a la 18 con una parada de minutos.
d) Consolidar los pedidos de tres sucursales en una sola base.
e) Protegerse de un `DELETE` erróneo.
f) Escribir en dos servidores las mismas filas a la vez.

**Ejercicio 2. Preparar el publicador.** Base `erp`, esquema `ventas`; suscriptor en `10.0.3.30`.

a) Escribe los parámetros del servidor e indica cuál exige reinicio.
b) Crea el rol con los permisos necesarios y explica para qué sirve cada uno.
c) Escribe la línea de `pg_hba.conf`. ¿Por qué no se pone `replication` en la columna de base de datos?
d) Escribe la publicación y la suscripción mínimas para `clientes` y `pedidos`.
e) La suscripción falla porque las tablas no existen. ¿Qué faltaba?

**Ejercicio 3. Leer la decodificación.**

```text
 BEGIN 912002
 table ventas.clientes: UPDATE: id[integer]:9001 nombre[text]:'Cliente demo 2'
 COMMIT 912002
```

a) ¿Qué diferencia hay entre esta información y el WAL físico?
b) ¿Cómo localiza el suscriptor la fila?
c) Un `UPDATE` cambió 50.000 filas con una sola sentencia. ¿Cuántos cambios se envían?
d) ¿Qué plugin genera esta salida y cuál usan las suscripciones nativas?
e) El *slot* de esta prueba se queda creado. Explica el riesgo y escribe la limpieza.

**Ejercicio 4. Calcular la tolerancia.** El publicador genera 12 GB de WAL por hora y tiene `max_slot_wal_keep_size = 100GB`. El suscriptor se apaga a las 20:00.

a) ¿A qué hora aproximada se invalida el *slot*?
b) ¿Qué consecuencia tiene para la suscripción?
c) Se prevé un mantenimiento de 14 horas. ¿Qué límite mínimo pondrías, con un 25 % de margen?
d) ¿Qué comprobarías antes de subirlo?
e) Además del WAL, ¿qué se retiene y a qué afecta?

**Ejercicio 5. Corregir afirmaciones.**

a) "He creado un índice en el origen; en un momento aparecerá en el destino."
b) "El destino es de solo lectura, así que nadie puede estropearlo."
c) "Como el destino tiene una columna más, la replicación fallará."
d) "Las secuencias se copian con los datos."
e) "Una carga de 200 GB en una sola transacción llegará fila a fila mientras se ejecuta."
f) "Un error en una tabla solo detiene esa tabla."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambios de filas por transacción, no de bloques. |
| T2 | Transmite valores, no el formato interno de los archivos. |
| T3 | Para saber a qué tabla y columnas corresponde cada cambio, tal como eran entonces. |
| T4 | Posición y retención, en el publicador; progreso aplicado, en el suscriptor. |
| T5 | En orden de `COMMIT`; se descartan. |
| T6 | Hay que localizar una fila existente. |
| T7 | No los ordinarios. Se comprueban `CHECK`, `NOT NULL` y claves únicas; no las foráneas. |
| T8 | No replica DDL, secuencias ni roles, y un error la detiene. |
| T9 | Retiene WAL y también el horizonte del catálogo. |
| P1 | a) Física. b) Lógica. c) Lógica. d) Lógica, con claves sin solape. e) Ninguna: el borrado se replica; copias o réplica con retraso. f) Ninguna de forma segura: repartir escrituras u otro producto. |
| P2 | a) `wal_level = logical` (reinicio), *slots*, `walsenders` y límite de retención. b) `REPLICATION` para recibir cambios; `USAGE` y `SELECT` para la copia inicial. c) `hostssl erp …`: se conecta a una base concreta. d) `CREATE PUBLICATION … FOR TABLE` y `CREATE SUBSCRIPTION … CONNECTION … PUBLICATION`. e) Crear el esquema con `pg_dump --schema-only`. |
| P3 | a) Tabla, columnas y valores frente a cambios en bloques. b) Por la identidad de réplica, normalmente la clave primaria. c) 50.000. d) `test_decoding`; `pgoutput`. e) Retiene WAL y catálogo: `pg_drop_replication_slot`. |
| P4 | a) 8,3 h: hacia las 04:20. b) No puede continuar: recrear y resincronizar. c) 14 × 12 = 168; unos 210 GB. d) Espacio libre en el volumen de `pg_wal`. e) `catalog_xmin`: *bloat* del catálogo. |
| P5 | a) El DDL no se replica. b) Se puede escribir: hay que revocar permisos. c) Se acepta, salvo `NOT NULL` sin valor por defecto. d) No: hay que ajustarlas. e) Solo con `streaming`; si no, se envía al confirmar. f) Detiene toda la suscripción. |
