# Examen diario — Semana 58, Día 3: Services

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 58, Día 3: *Services*), `FUNDAMENTALS/S58D3_SERVICES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Tipos de Service, selectores y *endpoints*.
  - Nombres DNS.
  - Services de escritura y lectura.
  - Conmutación y conexiones existentes.
  - NetworkPolicies y acceso externo.
  - Bases externas al clúster.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Persistent Volumes → Semana 58, Día 4; Secrets y certificados → Día 5.
  - Operadores → Semana 59; redes en la nube → Semana 62.
  - Kubernetes y Pods (Semana 58, Días 1 y 2), HAProxy, PgBouncer y reintentos (Semana 50) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve un Service?

2. ¿Qué diferencia hay entre ClusterIP y un Service *headless*?

3. ¿Cómo elige un Service sus Pods de destino?

4. ¿Qué ocurre con un Pod que deja de estar listo?

5. ¿Por qué el reparto es por conexión y no por consulta?

6. ¿Quién debe cambiar la etiqueta `role` y por qué no una persona?

7. ¿Qué permite Kubernetes por defecto entre Pods y cómo se restringe?

8. ¿Por qué el servidor PostgreSQL no debe exponerse con NodePort en producción?

9. ¿Para qué sirve ExternalName?

---

## Sección práctica

**Ejercicio 1. Predecir los destinos.**

```text
NAME   READY   LABELS
pg-1   1/1     cluster=pg-erp, role=primary
pg-2   1/1     cluster=pg-erp, role=replica
pg-3   0/1     cluster=pg-erp, role=replica
```

Indica los destinos de cada selector:

a) `cluster=pg-erp, role=primary`
b) `cluster=pg-erp, role=replica`
c) `cluster=pg-erp`
d) `cluster=pg-erp, role=standby`
e) `cluster=pg-erp`, en un Service *headless* con `publishNotReadyAddresses: true`
f) ¿Qué ve el cliente en el caso d)?

**Ejercicio 2. Escribir los Services.** Para el clúster `pg-erp`, en `bases-datos`:

a) Escribe el Service de escritura.
b) Escribe el Service de lectura.
c) Escribe el *headless*.
d) Escribe el nombre completo del Service de escritura y el del Pod `pg-erp-0`.
e) Escribe una cadena de conexión desde otro *namespace*, con TLS verificado.
f) Escribe el comando que muestra los destinos reales.

**Ejercicio 3. Analizar una conmutación.** El nodo del primario se apaga. A los 25 segundos hay un nuevo primario, pero una aplicación sigue bloqueada 14 minutos.

a) Ordena: cambio de etiqueta, detección, actualización de *endpoints*, promoción, reconexión.
b) ¿Por qué no se mueven solas las conexiones existentes?
c) Explica los 14 minutos.
d) Propón tres ajustes en el cliente.
e) Dos Pods tienen `role=primary`. ¿Qué hace el Service y qué revisas?

**Ejercicio 4. Restringir el tráfico.** Solo PgBouncer, las propias instancias y la supervisión deben llegar a la base.

a) Escribe la política que deniega la entrada en el *namespace*.
b) Escribe la política que abre 5432 al pooler del *namespace* `erp` y entre instancias.
c) En una regla `from`, ¿qué cambia si `namespaceSelector` y `podSelector` van en el mismo elemento o en dos?
d) Aplicas las políticas y todo sigue conectando. Da dos causas.
e) ¿Qué reglas escribes en `pg_hba.conf`, si cambian las IP de los Pods?

**Ejercicio 5. Dar acceso.** Elige y justifica:

a) Un DBA necesita una consulta puntual desde su equipo.
b) Una aplicación fuera del clúster, en la red interna, necesita escribir.
c) Las aplicaciones del clúster usan un Oracle RAC externo. Escribe el Service.
d) Se necesita la IP real del cliente externo. ¿Qué ajuste usas y qué riesgo tiene?
e) Tres réplicas de lectura, pero una recibe el 80 % de la carga. Da la causa y una mejora.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Dirección estable aunque cambien los Pods. |
| T2 | IP virtual única; direcciones de cada Pod. |
| T3 | Por etiquetas y estado listo. |
| T4 | Sale de los destinos; no se reinicia por ello. |
| T5 | La conexión TCP queda unida a un Pod. |
| T6 | El gestor, junto con la promoción; a mano puede señalar un nodo equivocado. |
| T7 | Todo el tráfico; con NetworkPolicies. |
| T8 | Abre el puerto en todos los nodos. |
| T9 | Nombre interno para un destino externo. |
| P1 | a) pg-1. b) pg-2. c) pg-1 y pg-2. d) Ninguno. e) Los tres. f) Conexión rechazada o agotada, según la red. |
| P2 | a) Selector con `role: primary`. b) Con `role: replica`. c) `clusterIP: None`. d) `pg-erp-rw.bases-datos.svc.cluster.local`; `pg-erp-0.pg-erp.bases-datos.svc.cluster.local`. e) Nombre del Service y `sslmode=verify-full`. f) `kubectl get endpointslices -l kubernetes.io/service-name=...`. |
| P3 | a) Detección, promoción, etiqueta, *endpoints* y reconexión. b) TCP estaba unido al Pod anterior. c) El nodo no cerró la conexión y el cliente esperó retransmisiones. d) *Keepalives*, `tcp_user_timeout`, límites y reintentos. e) Reparte entre ambos: posible *split-brain*; revisar bloqueo y aislar uno. |
| P4 | a) `podSelector: {}` e `Ingress`, sin reglas. b) Selectores de Pod y *namespace*, puerto 5432. c) En uno, deben cumplirse ambos; en dos, basta uno. d) El plugin no las aplica, etiquetas incorrectas u otra política lo permite. e) Rango de Pods, usuario, base y TLS, además de la política. |
| P5 | a) `port-forward`. b) LoadBalancer interno, origen limitado y TLS. c) `ExternalName` hacia el SCAN. d) `externalTrafficPolicy: Local`; se pierde tráfico en nodos sin destino. e) Conexiones persistentes: pooler, renovación o reparto en el cliente. |
