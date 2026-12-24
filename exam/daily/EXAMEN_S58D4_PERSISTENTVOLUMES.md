# Examen diario — Semana 58, Día 4: Persistent Volumes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 58, Día 4: *Persistent Volumes*), `FUNDAMENTALS/S58D4_PERSISTENT_VOLUMES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y protección):**
  - PV, PVC y StorageClass.
  - Modos de acceso, enlace y recuperación.
  - Almacenamiento en red, distribuido y local.
  - Zonas y StatefulSets.
  - Ampliación e instantáneas.
  - Prevención y recuperación de borrados.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - ConfigMaps y Secrets → Semana 58, Día 5; copias con operadores → Semana 59.
  - Alertas y Prometheus → Semana 60; discos de cada nube → Semanas 61 y 62.
  - Kubernetes, Pods y Services (Semana 58, Días 1 a 3), volúmenes de Docker (Semana 57), PITR y E/S se dan por conocidos.

---

## Sección teórica

1. ¿Qué relación hay entre StorageClass, PVC y PV?

2. ¿Qué diferencia hay entre RWO y RWOP?

3. ¿Por qué RWX no permite dos instancias PostgreSQL sobre los mismos datos?

4. ¿Qué ocurre al borrar un PVC con `Delete` y con `Retain`?

5. ¿Qué problema evita `WaitForFirstConsumer`?

6. ¿Qué se gana y qué se pierde con discos locales?

7. ¿Por qué suele bastar la replicación de la base y no se replica también el almacenamiento?

8. ¿Qué condición necesita una instantánea para ser útil con datos y WAL separados?

9. ¿Por qué una instantánea no sustituye a una copia externa?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** El clúster usa un StatefulSet con `volumeClaimTemplates`. Indica qué ocurre con los datos:

a) Se borra el Pod `pg-0`.
b) Se reduce de tres a dos réplicas, con la política por defecto.
c) Se elimina el StatefulSet, con la política por defecto.
d) Se borra el PVC, sin Pod que lo use y con `Delete`.
e) Se borra el *namespace*, con `Retain`.
f) Falla el nodo de una instancia con disco local.

**Ejercicio 2. Definir el almacenamiento.**

a) Escribe una StorageClass para producción: conserva el disco, espera al Pod, permite ampliar y cifra.
b) Escribe dos plantillas de PVC: 200 GiB para datos y 50 GiB para WAL.
c) ¿Por qué `PGDATA` suele apuntar a un subdirectorio?
d) El PVC está en `Pending` y no existe ningún Pod. ¿Es un error con `WaitForFirstConsumer`?
e) Con tres instancias, ¿cuánto almacenamiento se reserva? ¿Qué falta en ese total?

**Ejercicio 3. Ampliar el WAL.** El volumen de WAL de 50 GiB está al 90 % y crece 2 GiB por hora.

a) Calcula el tiempo restante.
b) Escribe el comando para ampliarlo a 100 GiB.
c) ¿Qué requisito debe cumplir la StorageClass?
d) ¿Basta con cambiar `volumeClaimTemplates`?
e) ¿Qué causas investigas mientras tanto?
f) Pasado el incidente, piden reducirlo a 50 GiB. Responde.

**Ejercicio 4. Diseñar entre zonas.** Tres zonas, discos zonales y un objetivo de continuidad ante la pérdida de una zona.

a) ¿Puede el Pod trasladarse con su disco a otra zona?
b) Propón el diseño completo.
c) El disco se creó en la zona A y el Pod solo puede ejecutarse en la B. ¿Qué configuración lo causó?
d) Compara bloques en red y NVMe local para una base con muchas escrituras.
e) Escribe dos pruebas de rendimiento antes de elegir.

**Ejercicio 5. Recuperar datos.** Alguien borra el PVC de `pg-erp-0`. El PV está en `Released`.

a) ¿Qué política tenía? ¿Dónde están los datos?
b) Escribe los pasos para volver a usarlo.
c) ¿Qué compruebas antes de arrancar la instancia si ya hay otro primario?
d) Escribe un `VolumeSnapshot` y explica dos usos.
e) Da cuatro medidas para que no se repita.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Clase; solicitud; almacenamiento real, uno a uno con la solicitud. |
| T2 | Un nodo; un único Pod. |
| T3 | Un directorio de datos pertenece a una sola instancia. |
| T4 | Se elimina el disco; se conserva y se recupera a mano. |
| T5 | Crear el disco en una zona incompatible con el Pod. |
| T6 | Latencia baja; los datos quedan atados al nodo. |
| T7 | Ya hay varias copias; duplicarlo encarece cada escritura. |
| T8 | Que se tomen de forma atómica o se coordinen con el motor. |
| T9 | Comparte sistema, región o permisos. |
| P1 | a) Se conservan. b) Se conserva el PVC. c) Se conservan. d) Se pierden. e) Desaparece el PVC, queda el disco. f) Esa copia puede perderse; quedan las réplicas. |
| P2 | a) `Retain`, `WaitForFirstConsumer`, `allowVolumeExpansion` y parámetro de cifrado del proveedor. b) Dos plantillas con clase y modo exclusivo. c) `lost+found` impide un directorio vacío. d) No: espera a un consumidor. e) 750 GiB; copias, crecimiento e instantáneas. |
| P3 | a) Quedan 5 GiB: 2,5 horas. b) `kubectl patch pvc` con `storage: 100Gi`. c) `allowVolumeExpansion: true`. d) No: hay que cambiar cada PVC. e) Slot inactivo, archivado fallido o carga masiva. f) No se reduce: crear otro y migrar. |
| P4 | a) No. b) Una instancia y un disco por zona, reparto obligatorio, replicación y copias externas. c) `Immediate`. d) Movilidad e instantáneas frente a latencia baja y dependencia de réplicas. e) `pg_test_fsync` y `fio`. |
| P5 | a) `Retain`; en el disco original. b) Quitar `claimRef` y crear un PVC con `volumeName`. c) Línea temporal y rol: no arrancarlo como segundo primario; usar `pg_rewind` o clonar. d) Clon de pruebas y ensayo de restauración. e) RBAC, `Retain`, copias, revisión y runbook. |
