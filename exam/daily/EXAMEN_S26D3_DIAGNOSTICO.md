# Examen diario — Semana 26, Día 3: Diagnóstico

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 26, Día 3: *Diagnóstico*), `FUNDAMENTALS/S26D3_DIAGNOSTICO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, con las capas de sistema operativo y red.
- **Temas incluidos (nivel de método y razonamiento):**
  - Clasificación de los problemas y proceso de diagnóstico en siete fases.
  - Diagnóstico por capas (aplicación, red, *pool*, sesiones, motor, SO, almacenamiento).
  - Análisis basado en el tiempo y patrones de sesiones activas.
  - Árboles de decisión: "va lenta", "no se puede conectar", "no arranca", "el disco se llena".
  - Mitigar frente a resolver; captura de evidencias.
  - Errores de diagnóstico habituales; fuentes por motor.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procedimientos operativos, gestión de incidentes y análisis posterior → Semana 26, Día 4.
  - Internals (latches, *mutex*, *buffer manager*) → Semanas 27 a 33.
  - Optimización de consultas en profundidad → Semanas 36 y 37; cuellos de botella y capacidad → Semana 39.
  - Recuperación de la base → Semanas 41 y 43; replicación → Semanas 44 a 47.
  - Herramientas de observabilidad → Semana 60.

---

## Sección teórica

1. Describe las siete fases del proceso de diagnóstico. ¿Por qué delimitar es previo a medir?

2. ¿Qué preguntas debe responder la fase de delimitación? ¿Por qué "¿qué cambió?" es una de las más valiosas?

3. ¿Por qué el análisis basado en el tiempo es superior al basado en proporciones?

4. Compara cómo se mide el trabajo de la base en Oracle y en PostgreSQL.

5. ¿Qué concluyes si hay pocas sesiones activas y la aplicación está lenta?

6. Distingue mitigar y resolver. ¿Qué mitigaciones destruyen más evidencias?

7. ¿Qué evidencias mínimas capturarías antes de reiniciar una instancia en cada motor?

8. ¿Qué es el sesgo de confirmación en el diagnóstico y cómo se evita?

9. ¿Por qué no deben aplicarse varios cambios a la vez, y qué excepción justificaría la urgencia?

---

## Sección práctica

**Ejercicio 1. Interpretar patrones.** Un servidor tiene 16 CPU. Interpreta cada situación e indica el siguiente paso:

a) 14 sesiones activas, casi todas en CPU.
b) 90 sesiones activas, casi todas en CPU.
c) 60 sesiones activas: 52 en `Lock / transactionid` (PostgreSQL).
d) 40 sesiones activas, la mayoría en `db file sequential read` con latencia media de 25 ms (Oracle).
e) 3 sesiones activas y los usuarios esperan 8 s por pantalla.
f) 35 sesiones en `log file sync`.

**Ejercicio 2. "No se puede conectar".** Ordena las comprobaciones e indica la causa probable de cada mensaje:

a) `Connection refused` (PostgreSQL).
b) `Connection timed out`.
c) `no pg_hba.conf entry for host`.
d) `ORA-12514`.
e) `ORA-12541`.
f) `remaining connection slots are reserved`.
g) ¿Qué secuencia de siete pasos seguirías si solo te dicen "no conecta"?

**Ejercicio 3. "La base va lenta".** A las 10:15 llegan quejas de lentitud general en una base PostgreSQL. `pg_stat_activity` muestra 70 sesiones esperando `Lock / relation` sobre la tabla `pedidos`, una sesión con `ALTER TABLE pedidos …` esperando desde las 10:12 y una sesión `idle in transaction` desde las 09:50.

a) Explica la cadena causal completa.
b) ¿Qué evidencias capturas antes de actuar?
c) ¿Cuál es la mitigación de menor impacto y por qué?
d) ¿Qué dos causas distintas hay que corregir después?
e) ¿Cómo confirmarías que el problema ha desaparecido?
f) Un compañero propuso reiniciar el servidor. ¿Qué respondes?

**Ejercicio 4. "El disco se llena" y "no arranca".** Indica qué comprobarías primero, la causa probable y la acción:

a) PostgreSQL: `pg_wal` ha pasado de 8 GB a 400 GB en un día.
b) Oracle: la base acepta conexiones, pero las transacciones no avanzan y la FRA está al 100 %.
c) PostgreSQL no arranca tras editar la configuración.
d) Oracle no arranca y muestra `ORA-00205`.
e) PostgreSQL lleva 15 minutos arrancando después de un corte de energía.
f) El volumen de diagnóstico de Oracle crece 10 GB por hora.

**Ejercicio 5. Errores de método.** Identifica el error de diagnóstico y la alternativa correcta:

a) "El *hit ratio* bajó al 92 %, así que hay que ampliar la memoria."
b) "El informe de 9 a 17 h no muestra ningún problema, así que a las 11:20 no pasó nada."
c) "Hemos subido la memoria, creado dos índices y reiniciado: ya funciona."
d) "La CPU subió cuando se desplegó la versión nueva; la versión es la culpable, revirtámosla."
e) "Es la base, siempre es la base."
f) Diseña un kit de captura para uno de los dos motores, con el orden de ejecución.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Delimitar, medir, hipótesis, verificar, actuar, confirmar, documentar. Sin delimitar se mide y se resuelve otro problema. |
| T2 | Síntoma, inicio, alcance, cambios recientes. Muchos problemas proceden de un cambio identificable. |
| T3 | Dice dónde se gasta el tiempo que percibe el usuario; una proporción puede ser buena con un rendimiento pésimo. |
| T4 | *DB time*, AAS, modelo de tiempo y ASH frente a muestreo de sesiones activas y `total_exec_time`. |
| T5 | El tiempo no está en la base: aplicación, red o *pool*. |
| T6 | Restaurar el servicio frente a eliminar la causa. Reiniciar la instancia (sesiones, memoria, estadísticas); en menor medida, terminar sesiones. |
| T7 | Sesiones y esperas, bloqueos, sentencias, registro y métricas del SO (`pg_stat_activity`, `pg_locks`, `pg_stat_statements` / `V$SESSION`, `V$LOCK`, `V$SQLSTATS`, *alert log*). |
| T8 | Buscar solo datos que apoyan la hipótesis favorita: buscar los que la refuten y considerar todas las compatibles. |
| T9 | No se sabe qué funcionó ni qué efectos tuvo cada uno. La mitigación urgente, registrando todo. |
| P1 | a) Carga de cálculo sin saturar: sentencias con más CPU. b) CPU saturada: reducir trabajo o concurrencia. c) Contención: cabeza de la cadena. d) Lecturas físicas y almacenamiento lento: SQL con más lecturas y latencia habitual. e) Fuera de la base. f) Latencia del *redo* o confirmaciones excesivas. |
| P2 | a) No escucha en esa dirección o puerto, o parada. b) Cortafuegos o ruta. c) Ninguna regla coincide. d) Servicio no registrado o PDB cerrada. e) *Listener* parado o inaccesible. f) Conexiones agotadas. g) Instancia → escucha → red → autorización → plazas → servicio o base → TLS. |
| P3 | a) La sesión inactiva retiene un bloqueo; el `ALTER` espera por él; las demás se encolan tras el `ALTER`. b) `pg_stat_activity`, `pg_locks`/`pg_blocking_pids`, registro. c) Cancelar el `ALTER` (desbloquea la cola) o terminar la sesión inactiva; justificar. d) Transacción olvidada de la aplicación y DDL sin `lock_timeout` en horario de uso. e) Sin esperas de bloqueo y tiempos normales. f) Destruye evidencias y no corrige la causa. |
| P4 | a) Archivado fallido o *slot* inactivo: corregirlo, nunca borrar WAL a mano. b) Archivado detenido: liberar o ampliar la FRA. c) Error de sintaxis: registro o `postgres -C`. d) Archivo de control inaccesible: *alert log*, montajes y copias. e) Recuperación en curso: esperar y seguir el progreso en el registro. f) Trazas o incidentes repetidos: corregir el error de origen y purgar. |
| P5 | a) Proporciones en lugar de tiempo. b) Promedio largo que oculta picos: intervalos cortos o muestreo. c) Varios cambios a la vez. d) Correlación tomada como causa: buscar el mecanismo (aunque revertir sea una mitigación válida). e) Culpar sin medir: comprobar sesiones activas. f) Sesiones y esperas (varias tomas) → bloqueos → sentencias → registro → SO; como *script* preparado. |
