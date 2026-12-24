# Examen diario — Semana 50, Día 2: Balanceo

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 50, Día 2: *Balanceo*), `FUNDAMENTALS/S50D2_BALANCEO.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Balanceo por conexión, por consulta y en la aplicación.
  - Separación de lecturas y escrituras.
  - Coherencia de las lecturas en réplicas.
  - Algoritmos de reparto y conexiones persistentes.
  - `libpq` con varios servidores, HAProxy, Pgpool-II y DNS.
  - Límites de escalado, réplicas por perfil y errores frecuentes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PgBouncer → Semana 50, Día 3; *failover* automatizado → Día 4; replicación geográfica → Día 5.
  - Servicios de Kubernetes → Semanas 58 y 59; bases distribuidas → Semana 67.
  - Retraso (Semana 44, Día 5) y HAProxy básico (Semana 46, Día 3) se dan por conocidos.

---

## Sección teórica

1. Compara el balanceo por conexión y por consulta. ¿Qué necesita saber cada uno?

2. ¿Por qué un `SELECT` no siempre puede ir a una réplica? Da tres casos.

3. Explica el problema de leer las propias escrituras y dos soluciones.

4. ¿Qué son las lecturas monotónicas y cómo se consiguen?

5. ¿Por qué se recomienda *least connections* para bases de datos?

6. ¿Por qué el reparto queda desigual cuando se recupera una réplica y hay *pools* persistentes?

7. ¿Qué diferencia hay entre `read-write` y `prefer-standby` en `target_session_attrs`?

8. ¿Por qué añadir réplicas no aumenta la capacidad de escritura?

9. ¿Por qué Pgpool-II y Patroni no deben gestionar a la vez el *failover*?

---

## Sección práctica

**Ejercicio 1. Decidir el destino.** Primario o réplica, y por qué:

a) Listado de productos.
b) `SELECT nextval('pedidos_seq')`.
c) Saldo que se muestra justo después de una transferencia.
d) Informe mensual de 25 minutos.
e) `SELECT … FOR UPDATE`.
f) Lectura dentro de una transacción que ya ha hecho un `INSERT`.

**Ejercicio 2. Escribir las conexiones.** Servidores `pg1`, `pg2` y `pg3`; base `erp`.

a) Cadena para escrituras con un máximo de 3 s por intento.
b) Cadena para lecturas, con réplicas preferentes y orden aleatorio. ¿Qué versión de cliente exige?
c) ¿Qué ocurre con cada una si solo queda el primario?
d) ¿Qué no comprueba `libpq` que sí comprueba HAProxy con Patroni?
e) Un cliente recibe `cannot execute INSERT in a read-only transaction`. Da dos causas.

**Ejercicio 3. Garantizar la lectura.** Un usuario guarda su dirección y al recargar ve la antigua. El retraso normal es de 200 ms y en picos llega a 8 s.

a) Explica el fallo.
b) El equipo propone leer del primario durante 5 s tras escribir. ¿Es suficiente?
c) Diseña una solución con LSN: escribe la consulta en cada servidor.
d) ¿Qué hace la aplicación si la réplica no llega a tiempo?
e) ¿Qué coste tendría usar `remote_apply` para todas las escrituras?

**Ejercicio 4. Calcular la capacidad.** La carga es de 24.000 lecturas/s y 3.000 escrituras/s. Una réplica soporta 10.000 lecturas/s.

a) ¿Cuántas réplicas hacen falta, sin margen?
b) ¿Y para soportar la pérdida de una?
c) Hay cuatro réplicas. Con reparto uniforme, ¿cuánto atiende cada una? ¿Y si cae una?
d) Las escrituras se duplican y el primario se satura. ¿Ayuda una quinta réplica?
e) Tras recuperar una réplica, recibe solo el 3 % de las conexiones. Propón la corrección.

**Ejercicio 5. Corregir la configuración.**

```text
listen pg_replicas
    bind *:5001
    balance roundrobin
    server pg1 10.0.4.11:5432 check
    server pg2 10.0.4.12:5432 check
    server pg3 10.0.4.13:5432 check
```

a) Señala tres problemas.
b) Escribe la versión corregida, con exclusión por más de 8 MB de retraso.
c) ¿Qué ocurre con las lecturas si ninguna réplica cumple? Propón un respaldo que funcione aunque cambie el primario.
d) Los informes se cancelan al azar en `pg3`. ¿Qué réplica y qué ajuste propones?
e) ¿Qué dos métricas demuestran que el balanceo funciona?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Asigna toda la conexión sin leer SQL; debe interpretar cada sentencia. |
| T2 | Funciones que escriben, bloqueos, transacción con cambios o dato reciente. |
| T3 | La réplica no ha aplicado el cambio; leer del primario o esperar al LSN. |
| T4 | No volver a datos más antiguos; mantener la sesión en una réplica. |
| T5 | Las conexiones duran tiempos distintos. |
| T6 | El reparto se decide al conectar; las antiguas no se mueven. |
| T7 | Exige aceptar escrituras; prefiere réplica y admite el primario. |
| T8 | Todas aplican todos los cambios de un único primario. |
| T9 | Pueden tomar decisiones contrarias y crear dos primarios. |
| P1 | a) Réplica. b) Primario: modifica la secuencia. c) Primario o réplica con garantía. d) Réplica de informes. e) Primario: bloquea. f) Primario: debe ver su cambio. |
| P2 | a) `host=pg1,pg2,pg3 target_session_attrs=read-write connect_timeout=3`. b) `prefer-standby` y `load_balance_hosts=random`; cliente 16 o superior. c) Ambas usan el primario. d) Quién es el líder según el consenso y el retraso. e) Usa la conexión de lectura o el nodo se ha degradado. |
| P3 | a) Se leyó una réplica retrasada. b) No en picos de 8 s. c) `pg_current_wal_insert_lsn()` en el primario; comparar `pg_last_wal_replay_lsn()` en la réplica. d) Leer del primario tras un límite. e) Más latencia en cada `COMMIT` y dependencia de la réplica. |
| P4 | a) 3. b) 4. c) 6.000/s; 8.000/s. d) No: reducir o repartir escrituras. e) Limitar la vida de las conexiones, por ejemplo con `max_lifetime`. |
| P5 | a) Incluye el primario sin distinguirlo, solo comprueba TCP y no controla el retraso. b) `leastconn`, `httpchk` a `/replica?lag=8MB`, puerto 8008 y cierre de sesiones. c) Queda vacío; segundo grupo con `/read-only` o `/primary`. d) Réplica dedicada con `max_standby_streaming_delay` alto y `nofailover`. e) Conexiones por nodo y proporción de lecturas en réplicas. |
