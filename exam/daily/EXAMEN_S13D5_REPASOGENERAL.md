# Examen diario — Semana 13, Día 5: Repaso general

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 13, Día 5: *Repaso general*), `FUNDAMENTALS/S13D5_REPASO_GENERAL.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, y las capas de sistema operativo y red estudiadas.
- **Temas incluidos (nivel de integración entre temas de las Semanas 1 a 13):**
  - Mapa de la etapa: mes 1 (fundamentos, modelado, arquitectura, esquema), mes 2 (SQL avanzado y programación), mes 3 (sistema operativo, redes, transacciones, código a escala, tuning).
  - El camino completo de una sentencia, desde la resolución DNS hasta el resultado devuelto, y en qué paso interviene cada tema.
  - Hilos transversales: concurrencia, durabilidad y recuperabilidad, rendimiento, seguridad, operación.
  - Diferencias entre PostgreSQL y Oracle que más importan.
  - Principios que se repiten en toda la etapa.
  - Errores frecuentes y las capas que intervienen.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Instalación y configuración de PostgreSQL → Semanas 14 y 15; seguridad y `pg_hba.conf` en operación → Semana 16; tablespaces y VACUUM → Semana 17.
  - Instalación y administración de Oracle (SGA, arranque, almacenamiento, redo, undo, usuarios) → Semanas 18 a 21.
  - Monitoreo, AWR y Scheduler → Semanas 22 y 23; mantenimiento → Semanas 24 y 25.
  - Internals → Semanas 27 a 34; índices avanzados e hints → Semanas 35 a 37.
  - Backups → Semanas 40 a 43; replicación y alta disponibilidad → Semanas 44 a 50.
  - Solo se evalúa lo estudiado hasta la Semana 13, Día 4.

---

## Sección teórica

1. Describe el camino de una consulta desde la aplicación hasta el resultado. Para cada uno de estos pasos, indica qué tema interviene: resolución del nombre, conexión TCP, saludo TLS, autenticación, análisis, optimización, ejecución con instantánea, escritura y `COMMIT`.

2. Explica el hilo conductor de la concurrencia en la etapa. ¿Qué aporta cada pieza: restricciones, MVCC, aislamiento, bloqueos y patrones de transacciones complejas?

3. Explica la frase "durabilidad no es recuperabilidad". ¿Qué técnicas de la etapa intercambian velocidad por recuperabilidad?

4. Explica el hilo conductor del rendimiento: "la eficiencia viene de hacer menos trabajo, no de hacerlo más rápido". Da tres ejemplos de distintas semanas.

5. Explica cómo se aplica la defensa en profundidad y los privilegios mínimos en el sistema operativo, la red y la programación en el servidor.

6. Compara PostgreSQL y Oracle en: dónde se guardan las versiones de fila, coste del `ROLLBACK`, error dentro de una transacción, DDL transaccional y significado de `SERIALIZABLE`.

7. Compara PostgreSQL y Oracle en: comportamiento de un `SELECT` ante un DDL en cola, tratamiento del deadlock, NULL en índices B-tree y caché de planes.

8. Elige cuatro principios que se repiten en la etapa y explica, para cada uno, en qué temas aparece y qué problema evita.

9. ¿Por qué es peligroso suponer que dos motores se comportan igual? Ilustra con dos diferencias que puedan causar errores en una migración.

---

## Sección práctica

**Ejercicio 1. La aplicación no conecta.** Tras una migración de servidor, una aplicación no puede conectarse a PostgreSQL.

a) Ordena las capas que revisarías, de la red a la base.
b) Para cada capa, indica una comprobación y el síntoma típico de su fallo.
c) La conexión funciona sin TLS, pero falla al exigir `verify-full`. ¿Qué causas investigarías?
d) ¿Qué diferencia habría en Oracle en la capa de escucha y de control de acceso?

**Ejercicio 2. Consultas lentas de repente.** Una consulta frecuente pasa de 5 ms a 3 s sin cambios de código.

a) Enumera las causas posibles estudiadas (estadísticas, plan genérico, regresión de plan, bloqueos, recursos del SO).
b) Describe el método para pasar del síntoma a la causa.
c) ¿Qué evidencias distinguen una regresión de plan de una espera por bloqueos?
d) Si la causa es una clave creciente, ¿cómo lo confirmarías en el plan y qué remedio aplicarías en cada motor?
e) ¿Qué medidas no son optimización y por qué?

**Ejercicio 3. Datos incorrectos.** Indica las capas implicadas, la causa probable y el remedio:

a) Aparecen pedidos duplicados tras cortes de red.
b) Las existencias quedan negativas en picos de venta.
c) Dos médicos de guardia se dan de baja a la vez y no queda ninguno.
d) Un proceso nocturno con SQL dinámico borra datos de otro esquema.
e) Las facturas presentan huecos en la numeración.

**Ejercicio 4. Recursos agotados.** Indica las capas implicadas, la causa probable y el remedio:

a) Una tabla de PostgreSQL crece sin parar aunque el número de filas es estable.
b) Un informe de Oracle falla con `ORA-01555`.
c) Una aplicación Java falla con `ORA-01000`.
d) El servidor entra en *swap* durante un proceso PL/SQL nocturno.
e) El disco de `pg_wal` se llena durante una carga masiva.
f) Una aplicación queda bloqueada tras lanzar un `ALTER TABLE` en horario de oficina.

**Ejercicio 5. Diseño integrado.** Diseña la operación "transferir saldo entre cuentas" para una aplicación que se ejecuta en ambos motores.

a) ¿Qué invariantes declararías en la base y cómo?
b) ¿Cómo evitarías carreras y deadlocks?
c) ¿Cómo garantizarías la idempotencia ante reintentos?
d) ¿Dónde residiría la lógica para minimizar viajes y tiempo de bloqueo?
e) ¿Qué diferencias de comportamiento entre motores debe tener en cuenta el código ante errores y deadlocks?
f) ¿Cómo probarías y vigilarías la operación en producción?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | DNS (S10D2) → TCP, puerto y firewall (S10) → TLS (S10D5) → listener/postmaster y proceso (S3, S9D2) → pg_hba y usuarios (S9D3) → análisis y cursor (S12D2/D3) → optimizador (S13) → MVCC (S11D3/D4) → caché y E/S (S9) → bloqueos y versiones (S11D5) → restricciones y triggers (S4, S7, S8) → WAL/redo (S11D1/D2) → fsync (S9D4) → lotes por la red. |
| T2 | Los invariantes declarados no dependen del código; MVCC evita que las lecturas bloqueen; cada nivel permite unas anomalías; los bloqueos resuelven conflictos de escritura y deadlocks; las escrituras condicionales, el orden y la idempotencia completan; transacciones cortas. |
| T3 | Confirmado no implica recuperable: depende de la configuración y el hardware (fsync, cachés, copias). NOLOGGING, UNLOGGED, `synchronous_commit=off`, `wal_level=minimal`. |
| T4 | Medir; pocas sentencias concentran el tiempo; menos lecturas y viajes. P. ej.: conjuntos frente a bucles (S5/S12D5), tamaño de lote (S12D2), índices y estadísticas (S13), confirmación agrupada (S11D1). |
| T5 | SO: cuentas de servicio, permisos, SELinux. Red: firewall, SSH endurecido, TLS con verificación. Código: DEFINER con `search_path`, privilegios directos, binds contra la inyección, ACL de red. |
| T6 | PG: versiones en la tabla con VACUUM, ROLLBACK instantáneo, un error aborta la transacción, DDL transaccional, SSI real. Oracle: undo (`ORA-01555`), ROLLBACK proporcional, solo se revierte la sentencia, DDL con commit implícito, SERIALIZABLE = instantánea. |
| T7 | PG: un DDL en cola bloquea los SELECT; Oracle: sin bloqueo TM, el DDL falla con ORA-00054. Deadlock: PG aborta la transacción; Oracle revierte la sentencia. NULL: PG los indexa; Oracle no indexa claves todo NULL. Planes: PG por sesión; Oracle compartidos. |
| T8 | P. ej.: declarar (S2D4, S4, S13D4: carreras); conjuntos (S5, S12D5: cambios de contexto); transacciones cortas (S11, S13D4: bloqueos y horizontes); binds (S12D3: inyección y hard parse); medir (S13); privilegios mínimos; cambios con vuelta atrás. |
| T9 | Comportamientos distintos causan errores silenciosos. P. ej.: un error de PG aborta toda la transacción frente a la sentencia en Oracle; DDL transaccional frente a commit implícito; NULL en índices; SERIALIZABLE. |
| P1 | a) DNS → TCP/firewall → escucha (`listen_addresses`) → pg_hba → TLS → credenciales. b) Comprobaciones como `dig`/`nslookup`, `ss`/`nc`, logs; síntomas de nombre no resuelto, timeout, connection refused, no pg_hba entry, error de certificado. c) Nombre del certificado (SAN) distinto, CA no confiable, cadena incompleta, certificado caducado. d) Listener y servicios separados, comprobación de nodos válidos y wallets. |
| P2 | a) Estadísticas obsoletas o clave creciente, plan genérico, regresión de plan, bloqueos, memoria o CPU. b) Definir, medir, localizar, entender (plan estimado vs real), corregir, verificar. c) Regresión: más lecturas y otro plan hash; bloqueo: tiempo alto con pocas lecturas y esperas Lock/TX. d) E-Rows ≈1 frente a muchas filas reales en un predicado de fecha reciente; recopilar más a menudo, dinámicas o `SET_COLUMN_STATS`. e) Más caché, más CPU, parámetros globales, hints por todas partes, índice por cada consulta. |
| P3 | a) Reintentos sin idempotencia: clave de idempotencia UNIQUE. b) Comprobar y actuar: UPDATE condicional + CHECK. c) Sesgo de escritura: SERIALIZABLE (PG), materializar el conflicto, advisory locks. d) Inyección por identificador con DEFINER: validar, lista blanca, binds, privilegios mínimos. e) Secuencias no transaccionales: fila contador al final de la transacción. |
| P4 | a) Horizonte retenido (transacciones largas, cursores, slots): cerrarlas, autovacuum. b) Undo insuficiente, cursor largo, fetch across commit: leer rápido, más retención, procesar por conjuntos. c) Fuga de cursores: cerrar recursos. d) Colecciones sin LIMIT: `BULK COLLECT LIMIT`, `PGA_AGGREGATE_LIMIT`. e) Archivado o ranuras atrasados, carga sin lotes: vigilar, lotes, archivado. f) DDL en cola que bloquea lecturas: `lock_timeout`, ventanas, operaciones online. |
| P5 | a) CHECK saldo ≥ 0, FK, UNIQUE de la clave de idempotencia. b) Escritura condicional y bloqueo de ambas cuentas por orden de identificador. c) Clave UUID con UNIQUE. d) Procedimiento o sentencia compuesta, sin esperas externas y efectos después del COMMIT. e) PG aborta la transacción ante un error o deadlock; Oracle solo la sentencia y la aplicación debe hacer rollback; DDL y aislamiento distintos. f) Pruebas concurrentes con retardos y verificación de invariantes; vigilar transacciones largas, esperas, deadlocks, reversiones, `application_name`/MODULE. |
