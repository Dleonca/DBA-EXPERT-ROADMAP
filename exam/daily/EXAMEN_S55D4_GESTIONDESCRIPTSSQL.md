# Examen diario — Semana 55, Día 4: Gestión de scripts SQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 55, Día 4: *Gestión de scripts SQL*), `FUNDAMENTALS/S55D4_GESTION_DE_SCRIPTS_SQL.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y ejecución segura):**
  - Tipos de scripts y enfoques de migración.
  - Flyway, Liquibase y tabla de control.
  - Inmutabilidad, orden y reejecución.
  - Diferencias transaccionales entre motores.
  - Bloqueos y patrón *expand/contract*.
  - Correcciones de datos y desviaciones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Versionado de productos → Semana 55, Día 5.
  - Despliegue con Ansible → Semana 56; migraciones entre plataformas → Semana 64; operaciones en línea y EBR en profundidad → Semana 71.
  - Git, ramas y pull requests (Semana 55, Días 1 a 3), transacciones y bloqueos se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una migración versionada y una repetible?

2. ¿Por qué no se modifica una migración que ya se aplicó?

3. Compara el enfoque por migraciones y el enfoque por estado.

4. ¿Qué información guarda la tabla de control y para qué se usa?

5. ¿Qué cambia si una migración de tres sentencias DDL falla en la tercera, en PostgreSQL y en Oracle?

6. ¿Por qué un `ALTER TABLE` instantáneo puede detener una aplicación?

7. Explica los cuatro pasos de *expand/contract*.

8. ¿Por qué la aplicación no debe conectarse con el usuario de migraciones?

9. ¿Qué es una desviación de esquema y cómo aparece?

---

## Sección práctica

**Ejercicio 1. Clasificar y nombrar.** Indica el tipo de script y un nombre de archivo:

a) Crear la tabla `auditoria.eventos`.
b) Cambiar la vista `facturas_pendientes`.
c) Corregir 1.214 fechas erróneas, una sola vez.
d) Mantener el catálogo de estados de factura.
e) Consultar los bloqueos actuales.

**Ejercicio 2. Escribir migraciones de PostgreSQL.** Añade `estado` a `facturas`, con valores permitidos e índice, sin detener la aplicación.

a) Escribe la columna y la restricción, con límites de espera.
b) Escribe el índice. ¿Por qué va en un archivo separado?
c) Escribe la validación posterior.
d) El índice falló a mitad y ahora `IF NOT EXISTS` no da error. ¿Qué compruebas y qué haces?
e) La tabla tiene 60 millones de filas. Se rellenan 10.000 por lote; cada lote tarda 0,5 s y espera otros 0,5 s. Calcula el tiempo.

**Ejercicio 3. Escribir la versión de Oracle 19c.**

a) Añade la columna de forma que el script se pueda repetir.
b) Añade la restricción sin validar los datos existentes.
c) Fija la espera máxima del DDL.
d) ¿Por qué conviene una sola DDL por migración?
e) Se reemplaza un paquete. ¿Qué dos problemas pueden aparecer y qué compruebas después?

**Ejercicio 4. Renombrar sin parada.** `clientes.tel` debe llamarse `clientes.telefono`. La aplicación tiene varias instancias que se actualizan poco a poco.

a) ¿Por qué falla un `RENAME COLUMN` directo?
b) Describe los pasos y qué versión de la aplicación acompaña a cada uno.
c) ¿Cómo mantienes iguales las dos columnas durante la transición?
d) ¿Cómo compruebas que ya puedes borrar la antigua?
e) La aplicación nueva falla tras el tercer paso. ¿Hay que revertir el esquema?

**Ejercicio 5. Resolver incidencias.**

a) `flyway validate` indica que cambió el *checksum* de una migración antigua.
b) Durante una urgencia se creó un índice a mano en producción.
c) Una migración agotó `lock_timeout`. ¿Qué haces?
d) Escribe una corrección segura de datos: recuento, respaldo, cambio, verificación y decisión.
e) La aplicación recibe «permiso denegado» en una tabla nueva.
f) Dos despliegues se ejecutan a la vez. ¿Qué mecanismo lo controla y qué revisas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Una sola vez y en orden; se aplica de nuevo cuando cambia. |
| T2 | Los entornos dejarían de coincidir: se corrige con otra. |
| T3 | Pasos exactos; estado final con diferencias generadas, que requieren revisión. |
| T4 | Versión, *checksum*, fecha y resultado; decide pendientes y detecta cambios. |
| T5 | Se puede revertir entera; las dos primeras quedan aplicadas. |
| T6 | Espera un bloqueo y las sesiones nuevas esperan detrás. |
| T7 | Añadir, migrar datos y escritura, cambiar lectura y eliminar. |
| T8 | Privilegio mínimo: la aplicación no necesita DDL. |
| T9 | Diferencia con el repositorio causada por cambios manuales. |
| P1 | a) Versionada `V`. b) Repetible `R`. c) Operativo, con ticket. d) Repetible e idempotente. e) Diagnóstico, solo lectura. |
| P2 | a) `lock_timeout`, `ADD COLUMN` y `CHECK ... NOT VALID`. b) `CREATE INDEX CONCURRENTLY`; no admite transacción. c) `VALIDATE CONSTRAINT`. d) Índice inválido en `pg_index`: eliminarlo y repetir. e) 6.000 lotes, 6.000 s = 1 h 40 min. |
| P3 | a) Consultar `USER_TAB_COLUMNS` o capturar `ORA-01430`. b) `ENABLE NOVALIDATE`. c) `DDL_LOCK_TIMEOUT`. d) Cada una confirma: facilita repetir tras un fallo. e) Objetos inválidos y `ORA-04068`; `DBA_OBJECTS`. |
| P4 | a) Las instancias antiguas siguen usando `tel`. b) Añadir; escribir en ambas y rellenar; leer la nueva; borrar en otra versión. c) Escritura doble de la aplicación o trigger temporal, con comprobación. d) Sin versiones antiguas ni consultas que la usen. e) No: las dos columnas siguen disponibles. |
| P5 | a) Averiguar la diferencia, restaurar el archivo y crear otra migración; no reparar a ciegas. b) Crear una migración idempotente que lo registre. c) Buscar la transacción que bloquea y reintentar en mejor momento. d) Transacción, respaldo y `COMMIT` solo si coinciden los recuentos. e) Falta `GRANT` o privilegios por defecto. f) Bloqueo de la herramienta; revisar la tabla de control y el resultado. |
