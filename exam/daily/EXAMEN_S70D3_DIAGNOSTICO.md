# Examen diario — Semana 70, Día 3: Diagnóstico

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 70, Día 3: *Diagnóstico*), `FUNDAMENTALS/S70D3_DIAGNOSTICO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis bajo presión):**
  - Hipótesis y pruebas que las separan.
  - Cambios recientes.
  - Métodos USE y RED.
  - Recorrido por capas.
  - Patrones de fallo en ambos motores.
  - Sesgos y diagnóstico seguro.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Escalamiento → Semana 70, Día 4; postmortem → Día 5.
  - Gestión de cambios y capacidad → Semana 71.
  - Esperas, bloqueos, planes, vacuum, replicación, monitoreo (Semana 60), latencia (Semana 68), gestión y clasificación de incidentes (Semana 70, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es una hipótesis falsable? Pon un ejemplo.

2. ¿Por qué «¿qué ha cambiado?» es una de las primeras preguntas?

3. ¿Qué mide USE y qué mide RED?

4. ¿Por qué hace falta una línea base?

5. ¿Qué es el bloqueador raíz?

6. ¿Qué indica una CPU normal con pocas sesiones activas mientras el usuario nota lentitud?

7. ¿Qué diferencia hay entre `V$SESSION` y ASH?

8. ¿Qué es el sesgo de confirmación?

9. ¿Cuándo hay suficiente diagnóstico para actuar?

---

## Sección práctica

**Ejercicio 1. Hacer un barrido.** La base PostgreSQL va lenta. Escribe:

a) La consulta que cuenta sesiones por estado y espera
b) La consulta que muestra las transacciones más antiguas y quién las bloquea
c) La comprobación de slots y WAL retenido
d) Cuatro órdenes del sistema operativo y qué miras en cada una
e) Una prueba que separe un problema de la base de uno de la red o la aplicación

**Ejercicio 2. Reconocer patrones en PostgreSQL.** Indica la causa probable, cómo confirmarla y una mitigación:

a) `too many clients` y 380 sesiones `idle in transaction`
b) Muchas sesiones esperan un bloqueo tras un `ALTER TABLE`
c) `pg_wal` crece y hay un slot inactivo
d) Una consulta pasó de 5 ms a 8 segundos esta mañana
e) Todas las conexiones se cortan a la vez y el sistema registra falta de memoria

**Ejercicio 3. Reconocer patrones en Oracle.** Haz lo mismo:

a) Sesiones en `log file switch (archiving needed)`
b) `enq: TX - row lock contention`
c) `ORA-01555` en un informe largo
d) Un `SQL_ID` domina el tiempo y su `plan_hash_value` cambió
e) `ORA-00600`

**Ejercicio 4. Razonar un caso.** La API tarda 4 segundos en lugar de 0,2 desde las 11:05. La CPU de la base y el disco están normales, no hay bloqueos y los tiempos medios de las consultas no cambian. Hubo un despliegue a las 11:00.

a) Escribe tres hipótesis y el dato que descartaría cada una.
b) ¿Cuáles ya están descartadas?
c) ¿Qué miras ahora?
d) El pool pasó de 50 a 10 conexiones y está lleno. ¿Qué concluyes y qué haces?
e) Un compañero quería añadir CPU a la base. ¿Qué habría pasado?

**Ejercicio 5. Diagnosticar con seguridad.**

a) Alguien quiere ejecutar `EXPLAIN ANALYZE` sobre un `DELETE` en producción. Responde.
b) Otro propone terminar sesiones al azar hasta que mejore. Corrige.
c) Una consulta calcula el tamaño de 40.000 tablas en una base saturada. ¿Qué riesgo tiene?
d) El equipo lleva 40 minutos con la misma idea sin pruebas. ¿Qué hace el coordinador?
e) La CPU está al 100 %. Explica por qué puede ser un síntoma y no la causa.
f) Escribe un mensaje al coordinador con hallazgo, confianza, opciones y recomendación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Puede demostrarse falsa: si es bloqueo, habrá esperas de bloqueo. |
| T2 | Muchos incidentes empiezan tras un cambio. |
| T3 | Uso, saturación y errores; ritmo, errores y duración. |
| T4 | Permite saber qué es normal. |
| T5 | Bloquea a otros sin estar bloqueado. |
| T6 | El problema puede estar fuera de la base. |
| T7 | Estado actual; historial de muestras, con licencia. |
| T8 | Buscar solo datos que nos dan la razón. |
| T9 | Cuando permite una mitigación segura. |
| P1 | a) `pg_stat_activity` agrupada. b) `xact_start` y `pg_blocking_pids`. c) `pg_replication_slots` y diferencia de LSN. d) CPU, memoria, disco y espacio. e) Comparar tiempo del servidor y del cliente. |
| P2 | a) Transacciones abiertas: agrupar y cerrar seguras. b) Cola tras el DDL: cancelar raíz y usar `lock_timeout`. c) Retiene WAL: recuperar réplica o eliminar slot tras confirmar. d) Plan cambiado: comparar, estadísticas o revertir. e) OOM: `dmesg`, bajar concurrencia o memoria. |
| P3 | a) Archivado detenido: FRA y espacio. b) Fila bloqueada: buscar y contactar bloqueador. c) Undo insuficiente: retención, espacio o consulta más corta. d) Regresión: fijar plan anterior. e) Error interno: ADR, trazas y soporte. |
| P4 | a) Bloqueo, plan y pool, con dato que los refuta. b) Bloqueos y cambio general de consultas. c) Pool, red y cambio desplegado. d) Cola en el pool: restaurar o revertir y medir. e) Ninguna mejora y tiempo perdido. |
| P5 | a) Ejecuta el borrado: usar `EXPLAIN`. b) Buscar la raíz y confirmar efecto. c) Añade carga y puede esperar bloqueos. d) Pone plazo y cambia de línea. e) Reintentos o mal plan pueden causarla. f) Hechos, nivel de certeza, riesgos y una propuesta. |
