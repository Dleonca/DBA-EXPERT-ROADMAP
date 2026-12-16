# Actividad práctica — Semana 58, Día 4: Persistent Volumes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S58D4_PERSISTENT_VOLUMES.md`).

## 1. StorageClass para bases de datos

Diseña una StorageClass dedicada a bases de datos y justifica cada atributo: tipo de disco y rendimiento medido, cifrado, `reclaimPolicy`, `volumeBindingMode` y expansión. Explica qué ocurriría con `reclaimPolicy: Delete` y con `Immediate` en un clúster con varias zonas.

## 2. Modos de acceso y topología

a) Explica los modos de acceso (RWO, RWOP, RWX) y por qué nunca usarías RWX para el directorio de datos.
b) Un nodo de la zona A cae y el Pod de PostgreSQL no puede arrancar en la zona B. Explica la causa (discos zonales) y cómo debe diseñarse la redundancia.
c) Explica el riesgo de los volúmenes locales.

## 3. Operaciones sobre volúmenes

Para cada operación, describe cómo la harías y su limitación:

a) Ampliar el volumen de WAL que se está llenando.
b) Reducir un volumen sobredimensionado.
c) Cambiar el tamaño en `volumeClaimTemplates` esperando que afecte a los PVC existentes.
d) Clonar una base para pruebas con una VolumeSnapshot (y qué hace falta para que sea consistente).
e) Recuperar un PV con `Retain` tras borrar su PVC por error.

## 4. Protección y supervisión

a) Diseña las protecciones contra el borrado de datos (RBAC, `Retain`, políticas de retención del StatefulSet, comportamiento del operador).
b) Diseña la separación de datos y WAL en volúmenes distintos y cuándo se justifica.
c) Explica por qué las instantáneas no sustituyen a los backups externos con PITR.
d) Diseña la supervisión del espacio de los volúmenes y la medición del rendimiento.
e) Explica qué particularidades tiene Oracle Database con almacenamiento en Kubernetes.
