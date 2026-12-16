# Actividad práctica — Semana 46, Día 3: HAProxy

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S46D3_HAPROXY.md`).

## 1. Chequeos de salud

Un HAProxy chequea solo si el puerto 5432 de cada nodo acepta conexiones TCP. Explica por qué es un error en un clúster Patroni, qué endpoints de la API REST de Patroni usarías para el backend de escritura y para el de lectura, y cómo excluirías réplicas con demasiado retraso. Indica qué riesgo tiene un filtro de retraso muy estricto en el backend de lectura.

## 2. Comportamiento en un failover

Describe qué ocurre con las conexiones de la aplicación durante un failover cuando HAProxy está bien configurado: detección (`inter`, `fall`, `rise`), cambio de servidor activo y cierre de las sesiones en el antiguo primario. Explica qué pasa si falta `on-marked-down shutdown-sessions` y cómo deben alinearse estos tiempos con los de Patroni.

## 3. Diseño de la capa de acceso

Diseña la capa de acceso para una aplicación con 40 instancias y pools de conexiones:

- Puertos separados de lectura y escritura y el acuerdo con los desarrolladores.
- Alta disponibilidad del propio HAProxy (VIP con keepalived o HAProxy local).
- Timeouts de inactividad acordes con los pools.
- Límite de conexiones y uso de un pooler.
- Efecto en `pg_hba.conf` y en la auditoría de que PostgreSQL vea la IP de HAProxy.

## 4. Supervisión y alternativas

a) Define las alertas críticas sobre el número de servidores UP en cada backend.
b) Diseña una prueba de failover que mida la interrupción real vista por la aplicación.
c) Compara HAProxy con una cadena de conexión multi-host sin proxy: ventajas y qué protección se pierde frente a un primario aislado.
d) Explica por qué la aplicación debe implementar reintentos aunque la capa de acceso sea perfecta.
