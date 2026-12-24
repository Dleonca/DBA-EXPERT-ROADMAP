# Examen diario — Semana 59, Día 5: Recuperación de pods

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 59, Día 5: *Recuperación de pods*), `FUNDAMENTALS/S59D5_RECUPERACION_DE_PODS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diagnóstico y recuperación):**
  - Capas de recuperación.
  - Fallo de contenedor, Pod, nodo, zona y región.
  - Conmutación y redundancia.
  - Aislamiento y nodos sin respuesta.
  - Reconstrucción de réplicas.
  - Errores lógicos, pruebas y métricas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Clúster de laboratorio → Semana 59, Día 6 (no se evalúa).
  - Alertas → Semana 60; gestión formal de incidentes → Semana 70.
  - Kubernetes (Semana 58), operadores (Semana 59, Días 1 a 4), PITR, `pg_rewind` y runbooks se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre recuperar un Pod y recuperar el servicio?

2. ¿Qué capa actúa cuando falla un contenedor, un nodo, una réplica y todo el clúster?

3. ¿Por qué hay que diagnosticar antes de borrar un Pod o un PVC?

4. ¿Por qué un Pod puede quedar en `Terminating` cuando cae su nodo?

5. ¿Qué pérdida puede haber en un cambio de primario con replicación asíncrona?

6. ¿Qué hace el aislamiento de una instancia y qué cuidado exige con el primario?

7. ¿Por qué recrear Pods no resuelve un borrado de datos?

8. ¿Qué significa recuperar la redundancia?

9. ¿Qué cambia si el almacenamiento es local?

---

## Sección práctica

**Ejercicio 1. Elegir la respuesta.** Indica qué hace el sistema y qué haces tú:

a) Se elimina el Pod de una réplica.
b) El primario muere por falta de memoria y vuelve en 15 segundos.
c) Se pierde el PVC de una réplica.
d) Se borra una tabla en producción.
e) Cae el operador CloudNativePG y todo lo demás funciona.
f) Se pierde la región.

**Ejercicio 2. Tratar un nodo caído.** `worker-2` está `NotReady`. `pg-erp-1` aparece en `Terminating` y `pg-erp-2` es el nuevo primario. El almacenamiento es de red.

a) ¿Está disponible el servicio? ¿Cuál es el riesgo actual?
b) Ordena: liberar el nodo, confirmar el apagado, comprobar el primario, comprobar la redundancia.
c) Escribe el comando que marca el nodo como fuera de servicio.
d) ¿Por qué no basta con que el nodo no responda a la red?
e) ¿Qué cambia si el disco era local?
f) Las tres instancias estaban en zonas distintas. ¿Dónde puede volver `pg-erp-1`?

**Ejercicio 3. Reconstruir una réplica.** `pg-erp-3` no puede seguir al primario porque falta WAL.

a) Enumera cuatro comprobaciones antes de destruir nada.
b) Escribe la reconstrucción en CloudNativePG y en Patroni.
c) Se copian 600 GB a 150 MB/s. Calcula el tiempo de la copia.
d) ¿Qué otro proceso sigue después de la copia?
e) ¿Cómo evitas que vuelva a ocurrir?

**Ejercicio 4. Resolver un volumen lleno.** El Pod entra en `CrashLoopBackOff`:

```text
PANIC: could not write to file "pg_wal/xlogtemp.123": No space left on device
```

a) ¿Cuáles son las dos causas principales que investigas?
b) Un compañero propone borrar archivos de `pg_wal`. Responde.
c) ¿Dónde amplías el volumen si se usa GitOps?
d) Escribe los comandos de diagnóstico.
e) ¿Qué alerta y qué límite añades?

**Ejercicio 5. Diseñar y medir una prueba.** Se elimina el Pod del primario durante una carga:

```text
10:00:00  Pod eliminado
10:00:08  Última escritura fallida detectada por el cliente
10:00:21  Réplica promovida
10:00:29  Primera escritura correcta
10:14:00  Antiguo primario sincronizado como réplica
```

a) Calcula el tiempo hasta el nuevo primario, la interrupción de escritura y el tiempo hasta recuperar la redundancia.
b) ¿Qué dato falta para conocer la pérdida real y cómo lo obtienes?
c) El objetivo es 30 segundos. ¿Se cumple? ¿Con qué margen?
d) Diseña dos pruebas más duras que eliminar un Pod.
e) Escribe el runbook breve para `CrashLoopBackOff`, en seis pasos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El servicio puede continuar en otra instancia mientras el Pod vuelve. |
| T2 | kubelet; planificación y conmutación; operador; copias o DR. |
| T3 | Puede ser la única copia buena o el primario. |
| T4 | Nadie confirma que el proceso ha terminado. |
| T5 | Transacciones confirmadas que no llegaron a la réplica. |
| T6 | Detiene PostgreSQL y conserva los datos; no se promueve otro automáticamente. |
| T7 | El borrado ya se replicó: hace falta PITR. |
| T8 | Volver al número previsto de instancias sincronizadas. |
| T9 | La instancia no se traslada: vuelve el nodo o se clona. |
| P1 | a) Se recrea con su PVC; comprobar. b) Reinicio o conmutación; investigar la memoria. c) Reconstruir desde el primario. d) PITR en otro clúster. e) Sin conmutación: restaurar el operador pronto. f) Promover el DR, tras aislar el origen, o restaurar. |
| P2 | a) Sí; falta una copia. b) Comprobar primario, confirmar apagado, liberar y comprobar. c) `kubectl taint nodes worker-2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`. d) Puede seguir vivo y escribir en el disco. e) Clonar una nueva si el nodo no vuelve. f) En otro nodo de su zona, por el disco zonal. |
| P3 | a) Rol, primario sano, otra réplica o copia, y espacio. b) `kubectl cnpg destroy pg-erp 3`; `patronictl reinit`. c) Unos 4.000 s: 67 min. d) Aplicar el WAL generado mientras tanto. e) Slot con límite, archivado accesible y alerta de retraso. |
| P4 | a) Slot inactivo y archivado fallido. b) No: puede hacer imposible la recuperación. c) En el recurso, mediante Git. d) `logs --previous`, `cnpg status`, `get pvc` y `describe`. e) Aviso de espacio y crecimiento; `max_slot_wal_keep_size`. |
| P5 | a) 21 s; hasta 29 s desde la eliminación; 14 min. b) Transacciones confirmadas y ausentes: identificadores consecutivos en el cliente. c) Sí, por 1 s: margen insuficiente. d) Apagar el nodo, cortar la red o una zona. e) Rol, estado, logs anteriores, causa, corrección y verificación. |
