# Actividad práctica — Semana 59, Día 3: Patroni en Kubernetes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S59D3_PATRONI_EN_KUBERNETES.md`).

## 1. La API como DCS

Explica cómo usa Patroni la API de Kubernetes como DCS (clave de líder, anotaciones, etiquetas de rol) y compara los modos Endpoints y ConfigMaps. Describe qué ocurre con el líder si se pierde el acceso a la API durante más del `ttl` y qué papel tiene el modo failsafe.

## 2. RBAC y Services

Diseña el RBAC mínimo que necesita Patroni y explica cómo lo verificarías. Después, diseña los Services del primario y de las réplicas para cada modo, explicando por qué con `use_endpoints` el Service del primario no debe tener selector. Explica qué ocurrió en una organización cuyos selectores dejaron de encontrar al primario tras actualizar a Patroni 4.

## 3. ¿Con o sin operador?

Compara tres opciones para PostgreSQL en Kubernetes: Patroni directo con StatefulSet, el operador de Zalando (Spilo) y CloudNativePG. Decide cuál usarías para un laboratorio, para una plataforma de producción con un equipo pequeño y para una organización con automatización propia madura, justificando cada decisión.

## 4. Operación

a) Explica cómo usarías `patronictl` dentro de Kubernetes y por qué, con un operador, los cambios de configuración van en el CR y no en `patronictl edit-config`.
b) Explica por qué un StatefulSet no recrea automáticamente el Pod de un nodo caído y qué implica para la HA.
c) Diseña cómo integrarías sidecars de backup en este esquema.
d) Diseña las pruebas previas a producción (failover, partición de red, caída de la API, modo failsafe).
