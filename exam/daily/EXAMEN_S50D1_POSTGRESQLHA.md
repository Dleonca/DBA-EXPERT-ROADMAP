# Examen diario — Semana 50, Día 1: PostgreSQL HA

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 50, Día 1: *PostgreSQL HA*), `FUNDAMENTALS/S50D1_POSTGRESQL_HA.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de arquitectura):**
  - Niveles de disponibilidad y tiempo de parada permitido.
  - Amenazas y mecanismo que protege de cada una.
  - Capas de una solución de alta disponibilidad.
  - Herramientas de gestión y decisiones de diseño.
  - Dimensionamiento, mantenimiento y actualizaciones.
  - Observabilidad, errores de diseño y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Balanceo → Semana 50, Día 2; PgBouncer → Día 3; *failover* automatizado → Día 4; replicación geográfica → Día 5.
  - RPO y RTO formales → Semana 51; operadores de Kubernetes → Semana 59; `pg_upgrade` en detalle → Semana 64.
  - Replicación (Semanas 44 y 45), Patroni, etcd y HAProxy (Semana 46) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué cada «nueve» adicional cuesta más que el anterior?

2. ¿Por qué una réplica no protege de un `DELETE` erróneo? ¿Qué lo hace?

3. Ordena las capas de una solución de alta disponibilidad y explica la función de cada una.

4. ¿Por qué tres nodos dan más margen que dos durante un mantenimiento?

5. Compara Patroni y `repmgr` en cuanto al consenso.

6. ¿Qué ocurre con las escrituras si se pierde la mayoría de etcd?

7. ¿Por qué una réplica candidata debe tener los mismos recursos que el primario?

8. ¿Por qué una actualización menor puede hacerse por nodos y una mayor no de la misma forma?

9. ¿Qué diferencia hay entre una arquitectura redundante y una disponibilidad demostrada?

---

## Sección práctica

**Ejercicio 1. Asociar amenaza y protección.** Indica el mecanismo principal:

a) Se bloquea el proceso de PostgreSQL.
b) Se avería el servidor primario.
c) Un despliegue borra una columna.
d) Un ataque cifra los servidores y las copias en línea.
e) Arde el centro de datos.
f) Hay que instalar un parche del sistema operativo.

**Ejercicio 2. Calcular la disponibilidad.** Durante un año hubo 4 *failovers* de 45 s, 12 *switchovers* de 8 s y una parada de 50 minutos.

a) Calcula la parada total en minutos.
b) El límite anual es de 52,6 minutos para el 99,99 % y de 4,4 horas para el 99,95 %. ¿Qué nivel se cumple?
c) Sin la parada larga, ¿se cumpliría el 99,99 %?
d) ¿Se cumpliría el 99,999 % (5,3 minutos)? ¿Qué margen quedaría?
e) ¿Dónde invertirías primero para mejorar?

**Ejercicio 3. Revisar un diseño.** Dos nodos PostgreSQL en el mismo centro, réplica síncrona estricta, etcd de dos miembros, un HAProxy y copias en el disco del primario.

a) Encuentra cinco debilidades.
b) ¿Qué ocurre si cae la réplica?
c) ¿Qué ocurre si cae un miembro de etcd?
d) Dibuja o describe el diseño corregido.
e) ¿Qué riesgo sigue existiendo aunque lo corrijas dentro de ese centro?

**Ejercicio 4. Planificar el mantenimiento.** Clúster `pg-erp`: `pg1` primario, `pg2` síncrona y `pg3` asíncrona.

a) Escribe los pasos y órdenes para pasar de 17.2 a 17.3.
b) ¿Cuál es la única interrupción de escritura?
c) ¿Qué compruebas entre un nodo y el siguiente?
d) Para pasar a una versión mayor con una parada de un minuto, ¿qué método propones? Da dos requisitos.
e) ¿Cuándo elegirías `pg_dump` y `pg_restore`?

**Ejercicio 5. Observar y probar.**

a) Indica una métrica o consulta para el papel, la replicación, etcd, el enrutamiento y las copias.
b) ¿Qué alerta avisa de que no hay exactamente un primario?
c) Define una matriz con cinco pruebas: frecuencia y resultado esperado.
d) Una prueba tarda 41 s y otra, seis meses después, 95 s. ¿Qué haces?
e) Las réplicas sirven lecturas al 70 % de CPU cada una. ¿Qué ocurre al perder una de las dos?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Exige eliminar fallos cada vez más raros, con más redundancia y complejidad. |
| T2 | Lo replica; copias con PITR o réplica con retraso. |
| T3 | Datos y copias, replicación, gestión, enrutamiento, conexiones y aplicación. |
| T4 | Mientras uno está parado queda una réplica. |
| T5 | Consenso externo con quórum; sin él, exige testigos y aislamiento cuidadosos. |
| T6 | El primario se degrada y deja de aceptarlas, salvo modo especial. |
| T7 | Debe soportar toda la carga al asumir el papel. |
| T8 | Misma versión mayor y formato compatible; la mayor cambia el formato. |
| T9 | Solo las pruebas muestran tiempos y comportamientos reales. |
| P1 | a) Reinicio automático. b) Réplica con *failover*. c) PITR. d) Copias inmutables o desconectadas. e) Réplica y copias en otro sitio. f) Mantenimiento por nodos con *switchover*. |
| P2 | a) 3 + 1,6 + 50 = 54,6 min. b) 99,95 %. c) Sí: 4,6 min. d) Sí, con solo 0,7 min de margen. e) En evitar la parada larga y su causa. |
| P3 | a) Un sitio, etcd de dos, un HAProxy, réplica única estricta y copias junto a los datos. b) Se bloquean las escrituras. c) Se pierde el quórum. d) Tres nodos, tres miembros de etcd, dos HAProxy con VIP y copias externas. e) La pérdida del sitio completo. |
| P4 | a) Réplicas una a una, `patronictl switchover` y antiguo primario. b) El *switchover*. c) Estado, retraso, versión y réplica síncrona. d) Replicación lógica a un clúster nuevo; identidad de réplica, secuencias y DDL controlado. e) Bases pequeñas con parada aceptable. |
| P5 | a) API de Patroni, `pg_stat_replication`, estado de etcd, HAProxy y `pg_stat_archiver`. b) Número de primarios activos distinto de uno. c) *Switchover*, caída, red, quórum y PITR, con objetivo medible. d) Buscar qué cambió y corregir antes de aceptar el nuevo tiempo. e) La otra necesitaría un 140 %: saturación. |
