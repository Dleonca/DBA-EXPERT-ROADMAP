# Actividad práctica — Semana 59, Día 2: CloudNativePG

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S59D2_CLOUDNATIVEPG.md`).

## 1. Declarar un clúster de producción

Diseña (en palabras, sin el YAML completo) el `Cluster` de producción `pg-erp`: número de instancias y reparto por zonas, sincronía (durabilidad frente a disponibilidad), almacenamiento de datos y WAL, parámetros, `pg_hba`, roles y bases gestionados declarativamente, backups con el método recomendado para la versión, monitorización y recursos. Explica por qué `ALTER SYSTEM` está deshabilitado y qué parámetros no puedes fijar.

## 2. Objetos creados

Enumera los objetos que crea el operador para `pg-erp` (Pods, PVC, Services, Secrets, etc.) y explica qué Service usaría la aplicación para escribir, para leer y para leer de cualquier instancia. Explica qué etiquetas son importantes y por qué los números de instancia no se reutilizan.

## 3. Backups y recuperación

a) Diseña los backups programados y bajo demanda: almacenamiento externo, retención, cifrado y la sintaxis de seis campos de `ScheduledBackup`.
b) Describe la restauración PITR en un **clúster nuevo** tras un error lógico y por qué no se restaura sobre el clúster existente.
c) Explica cómo usarías un clúster réplica para DR entre regiones.
d) Explica qué cambio de método de backup debes planificar en versiones recientes.

## 4. Operación diaria

a) Explica qué harías con el plugin `kubectl cnpg` para: ver el estado, promover una réplica, aislar (fencing) una instancia y generar un informe.
b) Describe cómo harías el mantenimiento de un nodo de Kubernetes con instancias del clúster.
c) Explica cómo se hacen las actualizaciones menores y qué alternativa valorarías para una actualización mayor in situ con parada.
d) Explica para qué usarías el recurso `Pooler`.
