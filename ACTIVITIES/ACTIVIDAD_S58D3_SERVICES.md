# Actividad práctica — Semana 58, Día 3: Services

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S58D3_SERVICES.md`).

## 1. Services con conciencia de rol

Diseña los Services de un clúster PostgreSQL gestionado por un operador: uno de escritura y uno de lectura. Explica cómo se seleccionan los Pods (etiquetas y endpoints), quién debe gestionar las etiquetas de rol, cómo influyen las readiness probes y qué nombre DNS usaría la aplicación. Explica por qué nunca se conecta a un Pod o a una IP.

## 2. Durante un failover

Describe qué ocurre con el Service de escritura y con las conexiones existentes durante un failover. Explica por qué las conexiones existentes no migran, qué deben implementar los clientes (reintentos, keepalives, tiempos máximos) y por qué el balanceo de un Service es por conexión y no por consulta.

## 3. Aislamiento y exposición

a) Diseña NetworkPolicies con denegación por defecto que solo permitan acceder a la base desde la aplicación, el pooler, el operador y el monitoreo. Explica qué requisito tiene el plugin CNI.
b) Compara NodePort, LoadBalancer interno, Ingress y `port-forward` para acceder a la base desde fuera del clúster, y decide qué usarías para la administración puntual de un DBA.
c) Explica qué ve PostgreSQL como IP de origen y qué implica para `pg_hba.conf`.

## 4. Poolers y bases externas

a) Diseña la colocación de un pooler como Deployment detrás de su propio Service.
b) Diseña un Service interno que apunte a una base Oracle externa al clúster y explica las limitaciones de `ExternalName` (IP, TLS).
c) Explica qué relación tiene Patroni con Kubernetes cuando usa la API como DCS.
d) Explica por qué el sufijo DNS del clúster no siempre es `cluster.local` y qué implica.
