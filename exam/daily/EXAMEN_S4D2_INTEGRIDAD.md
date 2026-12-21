# Examen diario — Semana 4, Día 2: Integridad

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 4, Día 2: *Integridad*), `FUNDAMENTALS/S4D2_INTEGRIDAD.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y operativo introductorio):**
  - Validez, consistencia, exactitud y calidad de datos.
  - Niveles de integridad (lógico, transaccional, físico) y las cuatro categorías lógicas.
  - Integridad declarativa frente a procedimental; la base de datos como última línea de defensa; relación con ACID.
  - Mapa de mecanismos por motor.
  - Secuencia de evaluación de restricciones en una escritura.
  - Implementación de la integridad referencial: triggers `RI_FKey_*` y `FOR KEY SHARE` en PostgreSQL; bloqueo TM sin índice en Oracle.
  - Comportamiento ante una caída; `fsync` frente a `synchronous_commit`.
  - Integridad física: checksums, `full_page_writes`, `DB_BLOCK_CHECKSUM/CHECKING`, `DB_LOST_WRITE_PROTECT`, `amcheck`.
  - Tipos de corrupción.
  - Restricciones confiables y no confiables (`NOT VALID`, `NOVALIDATE`, `RELY`); ayuda al optimizador.
  - Condiciones de carrera; reglas entre filas; acciones referenciales.
  - Cargas masivas; integridad en backups y réplicas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Sintaxis DDL/DML → Semana 4, Día 3.
  - Restricciones en detalle (diccionario, nombres, fases para añadirlas) → Semana 4, Día 4.
  - Transacciones, niveles de aislamiento y savepoints → Semana 4, Día 5; Semana 11.
  - Escritura de triggers → Semanas 7 y 8.
  - Locks y deadlocks en profundidad → Semana 11, Día 5; Semana 33.
  - Parámetros y logs del servidor → Semanas 15 y 19.
  - Internals de WAL, redo y undo → Semanas 29 y 33.
  - Índices → Semana 35.
  - Backups, validación, PITR, block media recovery y RMAN → Semanas 40 a 43.
  - Replicación y Data Guard → Semanas 44 a 48.
  - No se pide escribir sentencias ni configurar parámetros.

---

## Sección teórica

1. Diferencia **validez**, **consistencia**, **exactitud** y **calidad de datos**. ¿Cuáles puede garantizar el motor y cuáles no?

2. Explica los tres niveles de integridad (lógico, transaccional y físico) con una amenaza típica y un mecanismo de cada uno.

3. Explica las cuatro categorías clásicas de integridad lógica. ¿Por qué la integridad de negocio es la más difícil de implementar?

4. Compara la integridad declarativa con la procedimental. ¿Por qué el material afirma que la base de datos es la "última línea de defensa" aunque la aplicación valide los datos?

5. ¿Por qué la "C" de ACID no la garantiza el motor por sí solo?

6. Explica cómo implementa PostgreSQL una clave foránea (triggers internos y bloqueo `FOR KEY SHARE`). ¿Qué condición de carrera evita y qué no bloquea?

7. Explica qué ocurre en Oracle al borrar una fila padre cuando la clave foránea de la tabla hija no tiene índice. ¿Qué efecto equivalente tiene en PostgreSQL?

8. Diferencia los efectos de `fsync = off` y de `synchronous_commit = off` en PostgreSQL. ¿Por qué uno puede corromper la base y el otro no?

9. ¿Por qué una restricción en estado `NOT VALID`, `NOVALIDATE` o `RELY` es "una promesa y no una garantía"? ¿Qué riesgo adicional introduce `RELY`?

---

## Sección práctica

**Ejercicio 1. Clasificar reglas.** Para cada regla, indica la categoría de integridad lógica y el mecanismo más adecuado (declarativo o procedimental):

a) Cada pedido debe tener un identificador único y no nulo.
b) Un pedido debe referirse a un cliente existente.
c) El porcentaje de descuento debe estar entre 0 y 50.
d) Un empleado no puede ser su propio jefe.
e) Dos reservas de la misma sala no pueden solaparse en el tiempo.
f) Un socio no puede tener más de tres préstamos activos.
g) Un pedido no puede facturarse antes de despacharse.

**Ejercicio 2. Condición de carrera.** Una aplicación evita correos duplicados consultando primero si el correo existe y luego insertando. Aparecen duplicados en producción.

a) Explica, con la secuencia de dos sesiones, por qué MVCC no detecta el conflicto.
b) Propón las soluciones fiables según el material.
c) Explica por qué el `SERIALIZABLE` de Oracle no protege igual que el de PostgreSQL frente al *write skew*.

**Ejercicio 3. Tipos de corrupción.** Clasifica cada caso (física, lógica del bloque, lógica entre estructuras o lógica de datos) e indica cómo se detectaría:

a) Un sector defectuoso altera los bytes de una página.
b) Un índice apunta a filas que ya no existen en la tabla.
c) Se cargaron pedidos huérfanos con las claves foráneas deshabilitadas.
d) El almacenamiento confirma una escritura que nunca hizo y el bloque conserva una versión anterior válida.
e) Un bug escribe una cabecera de bloque incoherente con un checksum correcto.

**Ejercicio 4. Configuración de integridad física.** Un DBA hereda un servidor PostgreSQL 16 con `fsync = off`, `full_page_writes = off` y sin data checksums, y otro Oracle con `DB_BLOCK_CHECKING = FALSE` y una standby Data Guard.

a) Explica el riesgo de cada parámetro de PostgreSQL y qué cambiarías.
b) ¿Cómo podrían habilitarse los checksums en esa versión?
c) En Oracle, ¿qué evaluarías respecto a `DB_BLOCK_CHECKING` y `DB_LOST_WRITE_PROTECT`, y con qué coste?
d) ¿Qué alertas de monitoreo configurarías en cada motor?

**Ejercicio 5. Backups, réplicas y cargas masivas.** Analiza cada situación:

a) Un backup físico se toma de un clúster con bloques corruptos.
b) Un usuario ejecuta un `DELETE` erróneo en el primario con una standby física.
c) Un proceso ETL desactiva las restricciones para cargar 50 millones de filas y termina con `ENABLE NOVALIDATE`.
d) Un script de carga en PostgreSQL usa `session_replication_role = replica` para acelerar la inserción.
e) Una clave foránea con `ON DELETE CASCADE` entre `cliente` y `factura`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El motor garantiza validez y consistencia; no la exactitud (un dato válido puede ser falso), y la calidad solo parcialmente. |
| T2 | Lógico: errores de aplicación, protegido con tipos y restricciones. Transaccional: fallos a mitad o concurrencia, protegido con ACID y MVCC. Físico: discos o escrituras parciales, protegido con WAL o redo y checksums. |
| T3 | Entidad, referencial, dominio y negocio. La de negocio a veces requiere triggers o la aplicación y depende de otras filas o tablas. |
| T4 | Declarativa: fiable, en el diccionario, útil para el optimizador. Procedimental: flexible, pero depende del código. Muchos clientes, condiciones de carrera, y las aplicaciones cambian mientras los datos permanecen. |
| T5 | Solo hace cumplir las reglas declaradas; una regla no declarada permite confirmar datos incorrectos. |
| T6 | Triggers de sistema en padre e hijo. `FOR KEY SHARE` sobre el padre impide borrarlo o cambiar su clave mientras se inserta el hijo, pero permite actualizar otras columnas. |
| T7 | Bloqueo de tabla compartido sobre toda la tabla hija, con esperas y deadlocks. En PostgreSQL, recorrido completo de la tabla hija en cada borrado. |
| T8 | `fsync = off`: el `COMMIT` no fuerza a disco y una caída puede corromper. `synchronous_commit = off`: puede perder las últimas transacciones confirmadas sin corromper. |
| T9 | Las filas existentes pueden incumplir la regla. `RELY` hace que el optimizador confíe en ella: si es falsa, las consultas devuelven resultados incorrectos. |
| P1 | a) Entidad, PK. b) Referencial, FK. c) Dominio, `CHECK`. d) Negocio, `CHECK` entre columnas de la fila. e) Negocio, `EXCLUDE` en PG o trigger con bloqueo en Oracle. f) Negocio, trigger con bloqueos o `SERIALIZABLE` en PG. g) Negocio, `CHECK` si son columnas de la misma fila. |
| P2 | Cada sesión ve una instantánea sin los cambios no confirmados de la otra. Soluciones: `UNIQUE`, bloqueo explícito, `SERIALIZABLE` (SSI en PG). El de Oracle es aislamiento de instantánea y no detecta el *write skew*. |
| P3 | a) Física, checksums. b) Lógica entre estructuras, `amcheck` o `VALIDATE STRUCTURE CASCADE`. c) Lógica de datos, revalidación o consultas. d) Escritura perdida, `DB_LOST_WRITE_PROTECT` con Data Guard. e) Lógica del bloque, `DB_BLOCK_CHECKING`, `amcheck` o `DBVERIFY`. |
| P4 | a) Riesgo de corrupción tras una caída y de páginas parciales; activar ambos. b) `pg_checksums --enable` con el clúster detenido. c) Coste de CPU según el nivel; lost write protect con la standby. d) PG: errores de checksum en el log y `checksum_failures`. Oracle: `ORA-01578`, `ORA-01110`, `V$DATABASE_BLOCK_CORRUPTION`. |
| P5 | a) El backup hereda la corrupción: validar. b) Se replica: PITR o Flashback. c) Riesgo de huérfanos: revalidar y documentar. d) Desactiva los triggers RI: solo para replicación. e) Borrados en cadena: reservar para relaciones de composición reales. |
