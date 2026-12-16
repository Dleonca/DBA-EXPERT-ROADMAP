# Actividad práctica — Semana 58, Día 1: Kubernetes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S58D1_KUBERNETES.md`).

## 1. Modelo declarativo

Explica el modelo declarativo y el bucle de reconciliación de Kubernetes, y el papel de cada componente (API server, etcd, scheduler, kubelet, controladores). Describe qué ocurre, componente a componente, desde que se aplica un StatefulSet de PostgreSQL hasta que su Pod está en marcha.

## 2. ¿Deployment o StatefulSet?

Un equipo desplegó PostgreSQL con un Deployment de dos réplicas que comparten un volumen, esperando "alta disponibilidad". Explica todos los problemas de ese diseño, por qué se usan StatefulSets (o un operador) para bases de datos y por qué la recreación de Pods no es alta disponibilidad de la base.

## 3. Planificación y disrupciones

Diseña la planificación de los Pods de un clúster PostgreSQL de tres instancias en un clúster Kubernetes con tres zonas: requests y limits, antiafinidad, reparto por zonas, nodos dedicados y un PodDisruptionBudget. Explica qué ocurre en cada caso:

a) Un nodo deja de responder (y por qué el StatefulSet no recrea inmediatamente el Pod en otro nodo).
b) Se drena un nodo para actualizarlo.
c) Se actualiza la versión del clúster nodo a nodo.

## 4. Operación y seguridad

a) Describe el diagnóstico básico de un Pod de base de datos que no arranca (`describe`, eventos, logs).
b) Explica qué riesgos tiene un acceso a la API con permisos amplios para las bases de datos.
c) Explica qué aporta GitOps a la gestión de bases de datos en Kubernetes.
d) Explica por qué un clúster local (kind, minikube) no reproduce producción y por qué los backups deben estar fuera del clúster.
e) Resume en qué casos tiene sentido ejecutar bases de datos en Kubernetes según el material.
