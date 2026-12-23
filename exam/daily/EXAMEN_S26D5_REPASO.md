# Examen diario — Semana 26, Día 5: Repaso

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 26, Día 5: *Repaso*), `FUNDAMENTALS/S26D5_REPASO_ETAPA_II.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de integración de las Semanas 14 a 26):**
  - Mapa de la etapa: administración de PostgreSQL (mes 4), de Oracle (mes 5), operación y mantenimiento (mes 6).
  - Ciclo de vida de un servidor en producción, de la preparación a la evolución.
  - Hilos transversales: configuración, seguridad, almacenamiento, mantenimiento, observabilidad, operación.
  - Equivalencias entre motores; principios que se repiten; errores frecuentes y su origen.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Internals de PostgreSQL → Semanas 27 a 30; de Oracle → Semanas 31 a 34.
  - Índices, planificadores, benchmarking y capacidad → Semanas 35 a 39.
  - Copias y recuperación → Semanas 40 a 43; replicación y alta disponibilidad → Semanas 44 a 52.
  - Automatización → Semanas 53 a 56; contenedores y observabilidad → Semanas 57 a 60.
  - Solo se evalúa lo estudiado hasta la Semana 26, Día 4.

---

## Sección teórica

1. Describe las diez fases del ciclo de vida de un servidor en producción y pon un ejemplo de tarea en cada motor para tres de ellas.

2. "Las decisiones iniciales pesan". Cita dos decisiones difíciles de revertir en cada motor y explica por qué.

3. Compara cuándo se aplica un cambio de parámetro en cada motor y cómo se comprueba el valor en vigor y su origen.

4. Explica cómo se materializa la defensa en profundidad en ambos motores, desde la red hasta la auditoría.

5. Relaciona dónde guarda cada motor las versiones anteriores de las filas con su mantenimiento, sus errores típicos y el coste de un `ROLLBACK`.

6. "Lo automático se vigila". Explica qué ocurre en cada motor cuando el mecanismo automático no llega a completarse.

7. ¿Por qué los contadores acumulados solo son útiles como diferencias? ¿Qué los pone a cero en cada motor?

8. ¿Qué técnicas permiten realizar mantenimiento en línea en cada motor y qué red de seguridad las acompaña?

9. Elige tres errores frecuentes de la etapa y explica el concepto que ignora quien los comete.

---

## Sección práctica

**Ejercicio 1. Equivalencias.** Indica el equivalente en el otro motor y una diferencia operativa importante:

a) `pg_hba.conf`.
b) Archivo de *redo* en línea.
c) `pg_stat_activity`.
d) Perfil de Oracle.
e) `pg_stat_statements`.
f) FRA.
g) PDB.
h) Registro de alertas.

**Ejercicio 2. Poner en producción.** Se va a desplegar la misma aplicación sobre PostgreSQL y sobre Oracle.

a) Decide y justifica las opciones de creación de cada motor (codificación, intercalación, sumas de verificación / CDB, juego de caracteres, multiplexación).
b) Propón el modelo de cuentas: propietario, aplicación, personas y monitoreo.
c) Enumera los parámetros que revisarías primero en cada uno.
d) ¿Qué mantenimiento dejarías programado antes del primer día?
e) ¿Qué evidencias exigirías para declararla "lista para producción"?

**Ejercicio 3. Caso integrado: PostgreSQL.** Lunes 09:00. La aplicación recibe `sorry, too many clients already`; las tablas principales han crecido un 60 % en dos semanas; hay una sesión `idle in transaction` desde el viernes y nadie recibió alertas.

a) Explica cómo pueden relacionarse los síntomas y cuáles podrían ser independientes.
b) ¿Qué capturas antes de actuar?
c) Ordena las acciones inmediatas.
d) Un compañero propone subir `max_connections` a 2.000. Responde.
e) Indica las correcciones de fondo en configuración, aplicación y monitoreo.
f) ¿Cómo recuperarías el espacio después?

**Ejercicio 4. Caso integrado: Oracle.** Martes 02:40. La base acepta conexiones, pero nada se confirma; el registro de alertas muestra `ORA-19815` desde las 23:00; la copia nocturna falló; un proceso masivo genera *redo* sin parar; la cuenta de servicio de la aplicación aparece `EXPIRED(GRACE)`.

a) Identifica el problema que detiene la base y los que son independientes.
b) ¿Qué acción inmediata restaura el servicio con menor riesgo?
c) ¿Por qué no debes borrar archivos con el sistema operativo?
d) ¿Qué investigarías sobre la copia y el proceso masivo?
e) ¿Qué harás con la cuenta de servicio y qué error de diseño revela?
f) ¿Qué alertas habrían evitado el incidente?

**Ejercicio 5. Juicio profesional.** Valora cada afirmación (correcta, incorrecta o depende) y argumenta:

a) "Reconstruimos todos los índices cada mes en ambos motores para mantener el rendimiento."
b) "Usamos `SHUTDOWN ABORT` porque es más rápido y no se pierden datos confirmados."
c) "Autovacuum consume recursos, así que lo desactivamos y ejecutamos `VACUUM` los domingos."
d) "La aplicación usa el rol `DBA` para evitar problemas de permisos."
e) "El informe AWR es la mejor forma de investigar un pico de 40 segundos."
f) "Con las copias en verde todos los días, tenemos garantizada la recuperación."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Preparación, creación, configuración, seguridad, almacenamiento, puesta en producción, operación, mantenimiento, cambios e incidentes, evolución; con ejemplos correctos. |
| T2 | Intercalación, sumas de verificación o tamaño de segmento de WAL; juego de caracteres, tamaño de bloque, `COMPATIBLE`. Cambiarlas exige volcar y recargar, reescribir o migrar. |
| T3 | Contextos (reinicio, recarga, sesión) frente a estático, inmediato, diferido, sesión, PDB. `pg_settings`/`pg_file_settings` frente a `V$PARAMETER`/`V$SPPARAMETER`. |
| T4 | Cortafuegos y `pg_hba.conf`/*listener*; autenticación fuerte y TLS; mínimo privilegio; auditoría protegida fuera del alcance del administrador. |
| T5 | En la tabla: `VACUUM`, hinchazón, XID, `ROLLBACK` casi inmediato. En el *undo*: retención, `ORA-01555`/`ORA-30036`, `ROLLBACK` proporcional al trabajo. |
| T6 | Autovacuum insuficiente: hinchazón, estadísticas antiguas y riesgo de XID. Ventanas que no terminan: objetos sin estadísticas y peores planes. |
| T7 | Acumulan desde un origen: solo la diferencia describe un intervalo. PostgreSQL: caída, parada inmediata o `pg_stat_reset`; Oracle: reinicio de la instancia. |
| T8 | `CONCURRENTLY`, `pg_repack`; `ONLINE`, `SHRINK`, `MOVE ONLINE`, redefinición. `lock_timeout`/`DDL_LOCK_TIMEOUT`, estadísticas pendientes, comprobaciones previas y vuelta atrás. |
| T9 | P. ej.: `idle in transaction` sin límite (horizonte), subir `max_connections` (coste de la conexión), un solo miembro de *redo* (punto único de fallo), AWR sin licencia. |
| P1 | a) *Listener*, `sqlnet.ora` y cuentas; primera coincidencia. b) WAL; sin multiplexación nativa. c) `V$SESSION`; esperas acumuladas solo en Oracle. d) Sin equivalente nativo: externo o extensiones. e) `V$SQLSTATS`; nativa frente a extensión. f) Sin equivalente: destino de archivado externo y `pg_wal`. g) Base del clúster; sin recuperación ni movilidad independientes. h) Registro del servidor; configurable y con sentencias. |
| P2 | a) UTF8, intercalación estable, sumas activadas / CDB, `AL32UTF8`, control y *redo* multiplexados, `ARCHIVELOG`. b) Propietario sin acceso (rol `NOLOGIN` / solo esquema), aplicación con mínimos, cuentas personales, monitoreo con `pg_monitor` / `SELECT_CATALOG_ROLE`. c) Memoria, conexiones, WAL y autovacuum / SGA, PGA, procesos, *redo*, *undo*, FRA. d) Autovacuum por tabla, secuencias / ventanas, purgas, estadísticas. e) Restauración probada, monitoreo, accesos revisados, procedimientos. |
| P3 | a) La sesión retiene el horizonte (hinchazón) y puede retener bloqueos que alargan transacciones y saturan conexiones; la saturación también podría deberse a falta de *pool*. b) Sesiones, bloqueos, `backend_xmin`, registro. c) Entrar con conexión reservada → identificar y terminar la sesión → comprobar que bajan las conexiones → vacíos. d) No resuelve la causa y aumenta memoria y contención (además exige reinicio): *pool* y límites. e) Tiempos máximos; cierre de transacciones; alertas de antigüedad y conexiones. f) `VACUUM` y, si el espacio no se reutilizará, `pg_repack`. |
| P4 | a) FRA llena: el archivado se detiene. Copia fallida y proceso masivo contribuyen; la cuenta es independiente. b) Ampliar `DB_RECOVERY_FILE_DEST_SIZE` si hay espacio, o copiar y borrar archivados con RMAN. c) RMAN y el archivo de control no lo sabrían, y podrían perderse archivados necesarios. d) Por qué falló la copia y si el volumen de *redo* es legítimo; pausarlo si procede. e) Rotar la contraseña de forma controlada; usa un perfil de personas: perfil de servicio. f) FRA al 80–85 %, fallo de copia, cuentas próximas a caducar. |
| P5 | a) Incorrecta: solo donde se mida; en Oracle rara vez. b) Lo de los datos es cierto, pero exige recuperación y no es la parada habitual: `IMMEDIATE`. c) Incorrecta: hinchazón y vacíos forzosos; se ajusta. d) Incorrecta: mínimo privilegio. e) Incorrecta: se diluye; ASH o muestreo. f) Incorrecta: solo una restauración probada lo demuestra. |
