# Examen diario — Semana 59, Día 2: CloudNativePG

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 59, Día 2: *CloudNativePG*), `FUNDAMENTALS/S59D2_CLOUDNATIVEPG.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y operación):**
  - Recursos y objetos creados.
  - Gestor de instancia y conmutación.
  - Configuración, almacenamiento y reparto.
  - Copias, programación y PITR.
  - Pooler y clústeres réplica.
  - Operación con `kubectl cnpg`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Patroni en Kubernetes → Semana 59, Día 3; GitOps → Día 4; recuperación de Pods → Día 5.
  - Prometheus → Semana 60; `pg_upgrade` y migraciones → Semana 64.
  - Los nombres de campos dependen de la versión: se acepta la sintaxis de otra versión si es coherente.
  - Operadores (Semana 59, Día 1), Kubernetes (Semana 58), replicación síncrona y PgBouncer se dan por conocidos.

---

## Sección teórica

1. ¿Por qué CloudNativePG no usa Patroni ni un DCS externo?

2. ¿Qué hace el gestor de instancia?

3. ¿Qué diferencia hay entre los Services `-rw`, `-ro` y `-r`?

4. ¿Qué diferencia hay entre `supervised` y `unsupervised`?

5. ¿Por qué la expresión de `ScheduledBackup` puede confundir a quien conoce cron?

6. ¿Qué elementos hacen falta para una recuperación a un instante concreto?

7. ¿Qué diferencia hay entre `promote`, `fencing` e `hibernate`?

8. ¿Qué es un clúster réplica y para qué sirve?

9. ¿Por qué el acceso de superusuario está desactivado por defecto?

---

## Sección práctica

**Ejercicio 1. Escribir un clúster.** Necesitas tres instancias de PostgreSQL 17.2, con 200 GiB para datos y 50 GiB para WAL.

a) Escribe el manifiesto, con base `erp`, propietario `app` y *checksums*.
b) Añade recursos iguales de reserva y límite: 4 CPU y 16 GiB.
c) Añade el reparto en nodos y zonas.
d) Añade cuatro parámetros coherentes con la memoria.
e) ¿Qué Secret usa la aplicación y a qué Service se conecta?

**Ejercicio 2. Programar copias.**

a) Escribe la expresión para una copia diaria a la 01:15.
b) ¿Qué puede significar `15 1 * * *` si se copia sin adaptar?
c) Hay una copia base diaria y el archivado de WAL funciona. ¿Cuál es el RPO aproximado si se pierde todo el clúster?
d) El archivado lleva fallando seis horas. ¿Cómo cambia ese RPO y qué ocurre en `pg_wal`?
e) Escribe los comandos para una copia inmediata y para ver el resultado.

**Ejercicio 3. Recuperar datos.** A las 10:42:30, hora de Madrid en invierno, se borraron facturas de `pg-erp`.

a) Escribe el manifiesto principal de recuperación, hasta las 10:42:00.
b) ¿Por qué importa indicar la zona horaria?
c) ¿Qué le ocurre al clúster original?
d) ¿Cómo devuelves solo las facturas borradas?
e) El clúster nuevo usa el mismo destino y nombre para archivar su WAL. ¿Qué riesgo hay?

**Ejercicio 4. Interpretar el estado.**

```text
Primary instance:  pg-erp-1
Instances:         3    Ready instances: 2
Working WAL archiving: Failing
pg-erp-2   Replay LSN igual al primario   quorum
pg-erp-3   sin datos de replicación
```

a) ¿Está disponible la base? ¿Está protegida?
b) Ordena los dos problemas por urgencia.
c) La réplica síncrona es obligatoria con `any` y número 1. ¿Qué ocurre si también falla `pg-erp-2`?
d) ¿Harías ahora un cambio de primario planificado? Justifica.
e) Escribe los comandos para investigar ambos problemas.

**Ejercicio 5. Predecir y decidir.** Indica qué ocurre o qué eliges:

a) Se cambia `work_mem`.
b) Se cambia `shared_buffers`, con estrategia `unsupervised`.
c) Se cae el operador y, después, el primario.
d) Se vacía el nodo del primario para mantenimiento.
e) La aplicación tiene 200 Pods con 20 conexiones cada uno. Diseña el Pooler y calcula las conexiones de cliente.
f) La región se pierde y existe un clúster réplica. ¿Qué cambias y qué compruebas antes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Usa la API de Kubernetes y el operador toma la decisión. |
| T2 | Arranca PostgreSQL, lo configura, informa de su salud y archiva WAL. |
| T3 | Primario; réplicas; cualquier instancia. |
| T4 | Una persona decide el cambio de primario; lo hace el operador. |
| T5 | Tiene seis campos y empieza por los segundos. |
| T6 | Copia base anterior y WAL continuo hasta el instante. |
| T7 | Cambia el primario; aísla una instancia; detiene el clúster y conserva volúmenes. |
| T8 | Copia continua en otro clúster o región, que se puede promover. |
| T9 | Reduce privilegios y cambios fuera del recurso. |
| P1 | a) `Cluster` con `storage`, `walStorage` y `bootstrap.initdb`. b) QoS Guaranteed. c) Antiafinidad y `topologySpreadConstraints`. d) Por ejemplo, 4 GB de búferes y conexiones moderadas. e) `pg-erp-app`; `pg-erp-rw` o el pooler. |
| P2 | a) `0 15 1 * * *`. b) Falta un campo: se rechaza o se interpreta mal. c) El WAL aún no archivado, normalmente minutos o menos. d) Hasta unas seis horas si se pierde todo; se acumula WAL. e) `kubectl cnpg backup` y `kubectl get backups`. |
| P3 | a) `bootstrap.recovery`, origen y `targetTime` con `+01`. b) Una diferencia de una hora recupera otro momento. c) Sigue intacto. d) Exportar y cargar solo esas filas, validando claves y cambios posteriores. e) Mezclar WAL: usar otra ruta o nombre. |
| P4 | a) Disponible, con menos protección. b) Primero el archivado, por el RPO y el espacio; después, la réplica, sin olvidar que queda una sola. c) Las escrituras esperan, con durabilidad obligatoria. d) No: resolver antes, salvo necesidad. e) `cnpg status`, logs de la instancia y del archivado, eventos y `describe`. |
| P5 | a) Recarga. b) Reinicio por nodos con cambio de primario. c) No hay conmutación hasta que vuelva. d) Cambio de primario y expulsión. e) 4.000 conexiones: varias copias, límite total superior y pocas conexiones reales. f) Desactivar el modo réplica; confirmar que el origen no acepta escrituras y estimar la pérdida. |
