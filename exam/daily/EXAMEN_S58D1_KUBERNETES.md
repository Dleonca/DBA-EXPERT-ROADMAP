# Examen diario — Semana 58, Día 1: Kubernetes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 58, Día 1: *Kubernetes*), `FUNDAMENTALS/S58D1_KUBERNETES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de fundamentos y criterio):**
  - Estado deseado y reconciliación.
  - Componentes del clúster y objetos principales.
  - Deployment y StatefulSet.
  - Colocación, interrupciones y fallo de un nodo.
  - Diagnóstico con `kubectl`.
  - Condiciones para ejecutar bases de datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Pods y *probes* → Semana 58, Día 2; Services → Día 3; Persistent Volumes → Día 4; ConfigMaps y Secrets → Día 5.
  - Operadores en detalle → Semana 59; Kubernetes administrado en la nube → Semanas 61 y 62.
  - Docker (Semana 57), Ansible (Semana 56), quórum y *split-brain* (Semana 46) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre aplicar una vez un estado y reconciliarlo de forma continua?

2. ¿Qué función tienen el servidor de API, etcd, el planificador y el kubelet?

3. ¿Qué garantiza un StatefulSet que no garantiza un Deployment?

4. ¿Qué no sabe hacer un StatefulSet con una base de datos?

5. ¿Para qué sirven las etiquetas y los selectores?

6. ¿Por qué un Pod de StatefulSet puede no recrearse solo cuando falla su nodo?

7. ¿Qué protege un PodDisruptionBudget y qué no protege?

8. ¿Qué aporta un operador?

9. ¿Por qué la recreación de un Pod no sustituye a las réplicas de la base?

---

## Sección práctica

**Ejercicio 1. Elegir el objeto.** Indica qué objeto de Kubernetes usarías:

a) PgBouncer con tres copias intercambiables.
b) Tres instancias PostgreSQL con identidad propia.
c) Un informe cada noche.
d) Un agente de logs en cada nodo.
e) Una prueba de restauración que se ejecuta una vez.
f) Separar los permisos y cuotas de producción y pruebas.

**Ejercicio 2. Colocar un clúster.** Hay tres instancias y seis nodos, repartidos en tres zonas.

a) Escribe la regla que impide dos instancias en el mismo nodo.
b) Escribe la que las reparte entre zonas.
c) Un nodo falla y no queda ninguno válido. ¿Qué estado muestra el Pod y por qué puede ser correcto?
d) Escribe un PodDisruptionBudget que permita interrumpir una sola instancia.
e) Se vacían dos nodos a la vez. ¿Qué ocurre con las expulsiones?

**Ejercicio 3. Diagnosticar.** Indica el primer comando y dos causas:

a) `Pending`
b) `CrashLoopBackOff`
c) `ContainerCreating` durante diez minutos
d) `OOMKilled`
e) El Pod funciona, pero la aplicación no conecta

**Ejercicio 4. Actuar ante un nodo perdido.** El nodo de `pg-0` deja de responder. `pg-0` aparece en `Terminating` desde hace 15 minutos.

a) ¿Por qué Kubernetes espera?
b) Un compañero propone forzar el borrado del Pod. ¿Qué riesgo hay?
c) ¿Qué confirmas antes de hacerlo?
d) Había dos réplicas y un gestor de alta disponibilidad. ¿Cómo cambia la urgencia?
e) ¿Y si `pg-0` era la única instancia?

**Ejercicio 5. Revisar una propuesta.**

> «Producción tendrá un StatefulSet de PostgreSQL con tres réplicas. Kubernetes se encarga de la alta disponibilidad, así que no hacen falta Patroni ni copias externas.»

a) Encuentra tres errores.
b) ¿Qué contienen al inicio esos tres Pods si nadie configura la replicación?
c) Reescribe la propuesta con los elementos mínimos.
d) ¿Qué preguntas adicionales haces si la base es Oracle?
e) Escribe los comandos para crear un espacio de nombres, comparar un cambio, aplicarlo y ver los eventos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La reconciliación corrige diferencias sin que nadie la ejecute otra vez. |
| T2 | Entrada y validación; estado; elección de nodo; ejecución en el nodo. |
| T3 | Nombre, red, volumen y orden estables. |
| T4 | Replicar, elegir primario, conmutar o copiar. |
| T5 | Relacionar objetos y elegir los Pods de destino. |
| T6 | No sabe si el original sigue vivo y escribiendo. |
| T7 | Interrupciones voluntarias; no un fallo real. |
| T8 | Conocimiento operativo: réplicas, conmutación, copias y cambios. |
| T9 | Es lenta y depende del mismo volumen. |
| P1 | a) Deployment. b) StatefulSet u operador. c) CronJob. d) DaemonSet. e) Job. f) Namespaces, con RBAC y cuotas. |
| P2 | a) `podAntiAffinity` por `hostname`. b) `topologySpreadConstraints` por zona. c) `Pending`: evita juntar instancias. d) `maxUnavailable: 1` y selector del clúster. e) La segunda espera hasta que el clúster se recupere. |
| P3 | a) `describe`: recursos, afinidad o volumen. b) `logs --previous`: configuración, permisos o versión. c) `describe`: imagen o volumen. d) `describe`: límite bajo o parámetros altos. e) Service, *endpoints*, estado listo o política de red. |
| P4 | a) No puede confirmar la muerte del original. b) Dos procesos sobre los mismos datos o doble identidad. c) Que el nodo está apagado o aislado. d) Debe promover una réplica; reparar el Pod es menos urgente. e) Hay caída: confirmar el apagado, mover el volumen o restaurar. |
| P5 | a) StatefulSet no replica, no conmuta y no sustituye las copias. b) Tres bases independientes. c) Operador o Patroni, almacenamiento fiable, reparto, copias externas y pruebas. d) Soporte, licencia, versión y operador. e) `create namespace`, `diff`, `apply` y `get events`. |
