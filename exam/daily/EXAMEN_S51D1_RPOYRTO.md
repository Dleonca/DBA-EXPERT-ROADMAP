# Examen diario — Semana 51, Día 1: RPO y RTO

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 51, Día 1: *RPO y RTO*), `FUNDAMENTALS/S51D1_RPO_Y_RTO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y decisión):**
  - RPO, RTO, MTD, WRT, RPA y RTA.
  - Objetivos por escenario y análisis de impacto.
  - Niveles de servicio y coste.
  - Mecanismos que determinan cada objetivo.
  - Medición real y estimación de una restauración.
  - Coherencia entre sistemas y factor humano.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Planes de recuperación → Semana 51, Día 2; copias externas → Día 3; inmutabilidad → Día 4; pruebas de desastre → Día 5.
  - Auditoría y *runbooks* → Semana 52.
  - Copias y recuperación (Semanas 40 a 43), Data Guard (Semanas 47 y 48) y PostgreSQL HA (Semana 50) se dan por conocidos.

---

## Sección teórica

1. Diferencia RPO y RTO con un ejemplo de negocio.

2. ¿Qué diferencia hay entre RTO y RTA, y entre RPO y RPA?

3. ¿Por qué debe cumplirse `RTO + WRT ≤ MTD`?

4. ¿Por qué un mismo sistema necesita objetivos distintos para la caída de un servidor y para un *ransomware*?

5. ¿Quién debe fijar los objetivos: el DBA o el negocio? ¿Qué aporta cada uno?

6. ¿Por qué un RPO de 0 no significa que nunca se pierdan datos?

7. ¿Qué parte del RTO no se reduce comprando servidores más rápidos?

8. ¿Por qué el RPA debe vigilarse de forma continua?

9. ¿Qué problema aparece si dos bases de una misma aplicación se recuperan a horas distintas?

---

## Sección práctica

**Ejercicio 1. Elegir la solución.** Propón una para PostgreSQL y otra para Oracle:

a) RPO 0 y RTO de 1 minuto ante la caída de un servidor.
b) RPO de 1 minuto ante la pérdida del sitio.
c) RPO de 15 minutos, sin réplica.
d) RTO de 30 minutos ante un `DROP TABLE`.
e) Base de desarrollo: RPO de 24 horas y RTO de dos días.

**Ejercicio 2. Estimar una restauración.** La base ocupa 3 TB y se restaura a 400 MB/s. Se genera un WAL de 40 GB diarios, que se aplica a 50 MB/s. La copia completa es semanal; en el peor caso hay seis días de WAL. Detección y decisión tardan 20 minutos; validación y redirección, 25. (1 TB = 1.000.000 MB.)

a) Calcula la restauración.
b) Calcula la aplicación en el peor caso.
c) Calcula el total. ¿Se cumple un RTO de 3 horas?
d) Con copia diaria queda un solo día de WAL. ¿Se cumple ahora?
e) Propón otra medida que garantice el objetivo con margen.

**Ejercicio 3. Medir el RPA.**

a) Escribe la consulta de PostgreSQL que muestra el WAL no recibido por la réplica.
b) Escribe la consulta de la antigüedad del último WAL archivado.
c) Indica la vista de Oracle para el retraso de transporte.
d) La réplica va 12 s atrasada y el último WAL se archivó hace 9 minutos. ¿Cuál es el RPA si cae el primario? ¿Y si se pierden primario y réplica?
e) La carga nocturna eleva el retraso a 6 minutos; el RPO es de 1 minuto. ¿Qué haces?

**Ejercicio 4. Calcular la disponibilidad.** El MTBF es de 2.000 horas y el MTTR, de 2 horas.

a) Calcula la disponibilidad.
b) En un año hubo 3 incidentes de 110 minutos. Calcula la disponibilidad anual (525.600 minutos).
c) ¿Se cumplió un 99,95 %?
d) Un incidente tuvo estas fases: detección 25 min, decisión 40, recuperación 30 y validación 15. ¿Dónde actúas primero?
e) Propón dos medidas para esa fase.

**Ejercicio 5. Realizar un análisis de impacto.** Una tienda pierde 4.000 € por hora de parada. Tras 6 horas incumple contratos. Validar los datos tras una recuperación lleva 1 hora.

a) ¿Cuál es el MTD? ¿Qué RTO máximo permite?
b) Una solución cuesta 60.000 € al año y reduce la parada anual prevista de 20 a 2 horas. ¿Compensa económicamente?
c) ¿Qué costes no recoge ese cálculo?
d) Redacta la ficha con cuatro escenarios: RPO, RTO y mecanismo.
e) El director pide «RPO 0 y RTO 0 para todo». ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Datos que se pueden perder; tiempo hasta recuperar el servicio. |
| T2 | Objetivos acordados frente a valores medidos. |
| T3 | La validación también consume tiempo antes de que el daño sea inaceptable. |
| T4 | Los protegen mecanismos distintos, con pérdidas y tiempos distintos. |
| T5 | El negocio decide según impacto; el DBA explica opciones, coste y evidencia. |
| T6 | Se pierden transacciones en curso y los errores también se replican. |
| T7 | Detección, decisión, acceso y conocimiento. |
| T8 | Cambia con la carga, la red y el archivado. |
| T9 | Datos incoherentes entre sí; hay que recuperar al mismo punto o conciliar. |
| P1 | a) Patroni síncrono; Data Guard síncrono con FSFO. b) Réplica remota asíncrona; Data Guard `ASYNC`. c) WAL archivado con `archive_timeout`; *archived logs* con `ARCHIVE_LAG_TARGET`. d) Réplica con retraso; Flashback. e) Copias diarias. |
| P2 | a) 7.500 s = 125 min. b) 240.000 / 50 = 4.800 s = 80 min. c) 250 min ≈ 4 h 10 min: no. d) 13 min de WAL; ≈ 183 min: no, por poco. e) Réplica o mayor velocidad de restauración. |
| P3 | a) `pg_stat_replication` con `pg_wal_lsn_diff`. b) `now() - last_archived_time` en `pg_stat_archiver`. c) `V$DATAGUARD_STATS`. d) 12 s; 9 min. e) Avisar, reducir WAL o ampliar el enlace, o acordar una excepción. |
| P4 | a) 2.000 / 2.002 ≈ 99,90 %. b) 1 − 330 / 525.600 ≈ 99,94 %. c) No. d) En la decisión. e) Criterios de activación y autoridad con sustitutos. |
| P5 | a) 6 h; 5 h. b) Ahorra 72.000 €: sí, 12.000 € netos. c) Reputación, contratos, clientes perdidos y riesgos legales. d) Servidor, sitio, error y ataque, con mecanismo coherente. e) Coste desproporcionado: clasificar sistemas por impacto. |
