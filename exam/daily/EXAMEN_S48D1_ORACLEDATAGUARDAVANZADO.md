# Examen diario — Semana 48, Día 1: Oracle Data Guard avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 48, Día 1: *Oracle Data Guard avanzado*), `FUNDAMENTALS/S48D1_ORACLE_DATA_GUARD_AVANZADO.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de diseño):**
  - Niveles de arquitectura MAA.
  - Topologías: varias *standbys*, cascada, Far Sync y retraso.
  - Capacidades y licencia de Active Data Guard.
  - Redirección de DML.
  - Data Guard con multitenant y con RAC.
  - Parches, actualizaciones con `DBMS_ROLLING` y migraciones.
  - Flashback coordinado y protección contra corrupción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Broker en detalle → Semana 48, Día 2; Fast-Start Failover → Día 3; modos de protección → Día 4; retraso → Día 5.
  - Funcionamiento interno de RAC → Semana 49; planes de desastre → Semana 51; migraciones en general → Semana 64.
  - Data Guard básico (Semana 47) se da por conocido.

---

## Sección teórica

1. ¿Qué añade cada nivel MAA, de Bronze a Platinum? ¿Por qué no elegir siempre el más alto?

2. ¿Cuándo conviene una cascada en lugar de varios destinos directos?

3. ¿Cómo combina Far Sync distancia y protección? ¿Qué ocurre si se pierde junto con la primaria?

4. ¿Por qué la redirección de DML no sirve para una carga transaccional?

5. ¿Por qué no se puede actualizar una *standby* física a otra versión mayor mientras recibe redo de la primaria?

6. ¿Qué papel tiene la *standby* lógica transitoria en `DBMS_ROLLING`?

7. En multitenant, ¿qué cambia de papel por defecto: una PDB o todo el CDB? ¿Qué consecuencia tiene?

8. ¿Por qué una corrupción física de la primaria no suele propagarse a la *standby*?

9. ¿Qué debe ocurrir en la *standby* si la primaria se retrocede con Flashback y se abre con `RESETLOGS`?

---

## Sección práctica

**Ejercicio 1. Elegir la topología.** Propón una para cada caso e indica si exige una opción con licencia:

a) Pérdida cero, con la *standby* a 900 km.
b) Doce réplicas de lectura en otra región, con poco tráfico desde la primaria.
c) Conmutación rápida en la misma ciudad y protección regional.
d) Copias RMAN sin cargar la primaria, sin seguimiento de bloques en la *standby*.
e) Errores humanos frecuentes que se descubren en menos de una hora.

**Ejercicio 2. Configurar Far Sync.** `ORCL_MAD` envía a `FS_MAD`, y esta a `ORCL_LIS`.

a) Escribe el destino de la primaria.
b) Escribe el destino de la Far Sync. Explica su `VALID_FOR`.
c) ¿Qué archivos tiene y cuáles no tiene una Far Sync?
d) ¿Puede asumir el papel de primaria? Justifica.
e) El equipo la coloca en la misma sala que la primaria. ¿Qué riesgo queda?

**Ejercicio 3. Valorar la redirección.** Un informe en la *standby* hace una consulta de 10 minutos y un `INSERT` de registro. Otro proceso hace 20.000 `INSERT` seguidos. Cada `INSERT` redirigido tarda 40 ms.

a) ¿Es adecuada para el informe?
b) ¿Cuánto añade al segundo proceso?
c) Escribe la orden que la activa en la sesión.
d) ¿Por qué la sesión espera a que el cambio se aplique en la *standby*?
e) ¿Dónde ejecutarías el segundo proceso?

**Ejercicio 4. Planificar una actualización.** De 19c a una versión mayor. Hay Active Data Guard y el negocio admite 5 minutos de corte.

a) Ordena: `SWITCHOVER`, `BUILD_PLAN`, actualizar la futura primaria, `FINISH_PLAN`, `INIT_PLAN`, `START_PLAN`.
b) ¿En qué paso se produce el corte?
c) ¿Qué compruebas antes sobre los tipos de datos?
d) ¿Cómo se actualiza la antigua primaria?
e) ¿Por qué no sirve aquí *Standby-First Patch Apply*?

**Ejercicio 5. Revisar una propuesta.** Un proveedor propone: «Primaria RAC, *standby* remota abierta para informes, Far Sync y redirección de DML. Todo está incluido en Enterprise Edition. No hacen falta Flashback ni simulacros».

a) ¿Qué elementos necesitan licencia adicional?
b) ¿Por qué hace falta Flashback Database?
c) ¿Por qué hacen falta simulacros?
d) La primaria tiene dos nodos y la *standby*, uno. ¿Es posible? ¿Qué riesgo tiene?
e) Una PDB se enchufa desde otro CDB. ¿Qué debe preverse?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Copias; RAC o réplica local; Data Guard remoto; GoldenGate y continuidad. El coste debe responder al RPO y RTO. |
| T2 | Muchas réplicas o sitios lejanos: menos carga y tráfico en la primaria. |
| T3 | Recibe de forma síncrona cerca y reenvía lejos; puede perderse el redo no reenviado. |
| T4 | Cada cambio viaja a la primaria y vuelve por el redo. |
| T5 | Redo Apply exige versiones compatibles en ambos lados. |
| T6 | Aplica SQL desde la versión antigua mientras usa la nueva. |
| T7 | Todo el CDB: sus PDB cambian de papel juntas. |
| T8 | Se transmite redo, no bloques, y se valida al recibirlo y aplicarlo. |
| T9 | Retroceder antes de ese punto y seguir la nueva *incarnation*. |
| P1 | a) Far Sync cercana: Active Data Guard. b) Cascada; Active Data Guard para leer mientras aplica. c) *Standby* local síncrona y remota asíncrona: sin opción. d) RMAN en la *standby* con catálogo: sin opción. e) Flashback o *standby* con retraso: sin opción. |
| P2 | a) `SERVICE=FS_MAD SYNC AFFIRM`, `(ONLINE_LOGFILES,PRIMARY_ROLE)`. b) `SERVICE=ORCL_LIS ASYNC`, `(STANDBY_LOGFILES,STANDBY_ROLE)`: reenvía lo recibido. c) Tiene control file y *standby redo logs*; no tiene archivos de datos. d) No: carece de datos. e) Un mismo desastre destruye ambas. |
| P3 | a) Sí: escritura ocasional. b) 800 s ≈ 13 min. c) `ALTER SESSION ENABLE ADG_REDIRECT_DML`. d) Para ver sus propios cambios. e) En la primaria. |
| P4 | a) `INIT`, `BUILD`, `START`, actualizar, `SWITCHOVER`, `FINISH`. b) En el `SWITCHOVER`. c) Que SQL Apply los admita. d) Arranca con los binarios nuevos y aplica el redo de la actualización. e) Solo cubre parches certificados, no una versión mayor. |
| P5 | a) RAC y Active Data Guard: informes con aplicación, Far Sync y redirección. b) Reincorporar la antigua primaria y deshacer errores. c) Validar capacidad, procedimiento y personas. d) Sí; menos capacidad y disponibilidad tras el cambio. e) Copiar sus archivos a la *standby*. |
