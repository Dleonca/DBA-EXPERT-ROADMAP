# Examen diario — Semana 46, Día 3: HAProxy

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 46, Día 3: *HAProxy*), `FUNDAMENTALS/S46D3_HAPROXY.md`.
- **Motores involucrados:** PostgreSQL gestionado con Patroni; HAProxy como proxy TCP.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Funcionamiento en modo TCP y sus consecuencias.
  - Comprobaciones contra la API de Patroni.
  - Separación de lecturas y escrituras por puerto.
  - Algoritmos, tiempos de espera y límites de conexiones.
  - Comportamiento ante cambios de primario.
  - Alta disponibilidad del propio HAProxy y alternativas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Secuencia completa del *failover* → Semana 46, Día 4; *split-brain* → Día 5.
  - PgBouncer y balanceo avanzado → Semana 50; Prometheus → Semana 60.
  - Patroni y etcd (Semana 46, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué HAProxy en modo TCP no puede distinguir una lectura de una escritura?

2. ¿Quién decide entonces a qué puerto se envía cada consulta?

3. ¿Por qué no basta con comprobar que responde el puerto 5432?

4. ¿Por qué los tres nodos aparecen en los dos grupos, el de escritura y el de lectura?

5. ¿Qué resuelve `on-marked-down shutdown-sessions`?

6. ¿Por qué `leastconn` suele ser mejor que `roundrobin` para lecturas con conexiones largas?

7. ¿Qué dirección de cliente ve PostgreSQL? ¿Qué efecto tiene en `pg_hba.conf`?

8. ¿Por qué un único HAProxy contradice el objetivo de la arquitectura?

9. ¿Qué limitación tiene `target_session_attrs=read-write` frente a consultar `/primary`?

---

## Sección práctica

**Ejercicio 1. Interpretar las comprobaciones.**

```text
10.0.4.11 primary=200 replica=503
10.0.4.12 primary=503 replica=200
10.0.4.13 primary=503 replica=503
```

La comprobación de lectura es `/replica?lag=16MB`.

a) ¿Qué papel tiene cada nodo?
b) Da tres causas posibles para el estado del tercero.
c) ¿Cuántos servidores activos hay en cada grupo?
d) ¿Qué comando de Patroni confirma tu diagnóstico?
e) Si el segundo también supera el retraso, ¿qué pasa con las lecturas y cómo lo evitas?

**Ejercicio 2. Corregir la configuración.**

```text
listen pg_primary
    bind *:5000
    mode tcp
    timeout client 30s
    timeout server 30s
    default-server inter 3s fall 3 rise 2
    server pg1 10.0.4.11:5432 check
    server pg2 10.0.4.12:5432 check
```

a) ¿Qué ocurre con las escrituras?
b) ¿Qué ocurre con conexiones inactivas durante un minuto?
c) ¿Qué ocurre con las conexiones abiertas tras un *switchover*?
d) Escribe el bloque corregido.
e) Añade el bloque de lectura.

**Ejercicio 3. Calcular la interrupción.** Las comprobaciones usan `inter 3s fall 3 rise 2`. El primario cae y Patroni tarda 33 segundos en promover otro nodo.

a) ¿Cuánto tarda HAProxy en retirar el nodo caído, aproximadamente?
b) ¿Cuánto tarda en activar el nuevo?
c) Estima la interrupción de escrituras.
d) ¿Se reduce mucho bajando solo `fall`? Explica.
e) ¿Qué debe hacer la aplicación durante ese tiempo?

**Ejercicio 4. Resolver casos.** Indica causa y solución:

a) Un usuario guarda un dato y no lo ve en la pantalla siguiente.
b) Tras cada cambio, 3.000 conexiones llegan a la vez y el nuevo primario se satura.
c) Todas las comprobaciones fallan después de activar TLS en la API de Patroni.
d) Hay cero servidores activos en escritura y Patroni muestra un líder sano.
e) Hay dos servidores activos en escritura.
f) Un equipo se conecta directamente a la IP de `pg1` "porque va más rápido".

**Ejercicio 5. Diseñar el acceso.**

a) Diseña una entrada sin punto único de fallo, con IP virtual.
b) ¿Qué ocurre con las conexiones existentes cuando la IP cambia de servidor?
c) Escribe las cadenas de conexión de escritura y de lectura.
d) Compara esta solución con una cadena de varios servidores en el cliente.
e) Define tres alertas y su umbral.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Retransmite bytes sin interpretar el protocolo. |
| T2 | La aplicación, con dos conexiones. |
| T3 | También responde en réplicas o en un antiguo primario. |
| T4 | Los papeles cambian; la comprobación activa a los adecuados. |
| T5 | Cierra conexiones que seguirían en el antiguo primario. |
| T6 | Reparte según conexiones abiertas, no por turnos. |
| T7 | La de HAProxy: no permite filtrar por cliente real. |
| T8 | Su caída deja sin acceso a un clúster sano. |
| T9 | Comprueba que acepta escrituras, no que tenga la clave de líder. |
| P1 | a) Primario, réplica apta y nodo no apto. b) Retraso mayor, sin *streaming*, PostgreSQL parado o `noloadbalance`. c) Uno y uno. d) `patronictl list`. e) No queda ninguno: servidor `backup`, por ejemplo el primario. |
| P2 | a) Pueden llegar a réplicas y fallar. b) Se cortan. c) Siguen en el antiguo. d) `httpchk` a `/primary`, estado 200, puerto 8008, cierre de sesiones, tiempos largos y todos los nodos. e) Puerto 5001, `leastconn` y `/replica?lag=…`. |
| P3 | a) ≈ 9 s. b) ≈ 6 s tras la promoción. c) ≈ 39 s más la reconexión. d) No: domina la promoción. e) Reintentar con espera creciente y operaciones repetibles sin duplicar. |
| P4 | a) Leyó de una réplica con retraso: usar el puerto de escritura. b) `maxconn`, colas y reintentos escalonados; agrupador más adelante. c) Usa HTTP sin cifrar: `check-ssl` y certificado. d) Red, puerto 8008, ruta o estado esperado. e) Comprobación incorrecta o dos primarios: investigar de inmediato. f) Escribirá en un nodo que puede dejar de ser primario: prohibirlo por red. |
| P5 | a) Dos HAProxy con `keepalived`. b) Se cortan y deben reabrirse. c) Mismo nombre, puertos 5000 y 5001, con TLS. d) Menos componentes, pero depende del controlador y no consulta el DCS. e) Activos en escritura distintos de uno, réplicas caídas y conexiones cercanas al límite. |
