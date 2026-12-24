# Examen diario — Semana 59, Día 3: Patroni en Kubernetes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 59, Día 3: *Patroni en Kubernetes*), `FUNDAMENTALS/S59D3_PATRONI_EN_KUBERNETES.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de funcionamiento y diagnóstico):**
  - API de Kubernetes como DCS.
  - Endpoints, ConfigMaps y clave de líder.
  - Etiquetas, Services y permisos.
  - Pérdida de la API y modo *failsafe*.
  - StatefulSet, Spilo y operadores basados en Patroni.
  - Comparación con CloudNativePG.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estado deseado y GitOps → Semana 59, Día 4; recuperación de Pods → Día 5.
  - Supervisión → Semana 60; consenso en profundidad → Semana 68.
  - Patroni, etcd y *split-brain* (Semana 46), Services y RBAC (Semana 58) y CloudNativePG (Semana 59, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué guarda Patroni en la API de Kubernetes?

2. ¿Cómo evita la API que dos miembros tomen el liderazgo a la vez?

3. ¿Qué diferencia hay entre el modo Endpoints y el modo ConfigMaps para llegar al primario?

4. ¿Por qué el Service del primario no lleva selector con `use_endpoints`?

5. ¿Qué hace el líder si no puede renovar su clave?

6. ¿Qué condición exige el modo *failsafe*?

7. ¿Qué permisos necesita Patroni y para qué?

8. ¿Por qué la alta disponibilidad puede seguir funcionando con el operador caído?

9. ¿Por qué no se debe usar `patronictl edit-config` si un operador gestiona el clúster?

---

## Sección práctica

**Ejercicio 1. Interpretar la clave.**

```text
leader:    pg-erp-1
renewTime: 10:41:57
ttl:       30
```

`loop_wait` es 10 segundos. El Pod `pg-erp-1` deja de funcionar a las 10:42:00.

a) ¿Cuándo caduca la clave?
b) ¿Cuándo puede empezar la elección, aproximadamente?
c) ¿Qué factores añaden tiempo hasta que la aplicación reconecta?
d) Se propone un `ttl` de 5 segundos. ¿Qué riesgo tiene?
e) Escribe los comandos para ver la clave, los roles y el estado de Patroni.

**Ejercicio 2. Diagnosticar el Service.** Indica causa y solución:

a) Tras actualizar Patroni, el Service con selector `role: master` no tiene destinos.
b) Los logs muestran `403 Forbidden` y no hay líder.
c) El Service usa selector y Patroni también escribe sus *endpoints*. El destino cambia sin motivo.
d) Alguien cambió a mano la etiqueta de una réplica a `primary`.
e) Escribe el Service del primario para `use_endpoints` y el de réplicas.

**Ejercicio 3. Analizar la pérdida de la API.** El plano de control falla durante cuatro minutos. Los tres Pods y su red funcionan.

a) Sin *failsafe*, ¿qué ocurre con el primario y con las escrituras?
b) ¿Por qué ese comportamiento es correcto aunque cause una parada?
c) Con *failsafe* activo, ¿qué ocurre?
d) Con *failsafe*, uno de los tres Pods tampoco responde. ¿Qué ocurre?
e) Compara el mismo fallo con CloudNativePG.

**Ejercicio 4. Escribir los elementos.**

a) Escribe un Role con los permisos necesarios.
b) Escribe las variables que toman la IP y el *namespace* del propio Pod.
c) Escribe la *readinessProbe* con la API de Patroni.
d) ¿Por qué cada Pod necesita su propio PVC?
e) Un Pod se recrea con el PVC vacío. ¿Qué hace Patroni?

**Ejercicio 5. Operar y elegir.**

a) Escribe el cambio planificado de `pg-erp-0` a `pg-erp-1` y tres comprobaciones previas.
b) Escribe la reconstrucción de `pg-erp-2`. ¿Qué confirmas antes?
c) Un compañero olvidó `patronictl resume` tras un mantenimiento. ¿Qué consecuencia tiene?
d) El equipo quiere Patroni sin operador en 30 clústeres. Responde.
e) Compara Patroni y CloudNativePG en cuatro aspectos y elige para un equipo experto en Patroni.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Líder, configuración, estado de miembros, cambios pendientes y sincronía. |
| T2 | Actualización condicionada por versión: solo una gana. |
| T3 | Patroni escribe la IP; el Service usa la etiqueta de rol. |
| T4 | Kubernetes y Patroni escribirían los mismos destinos. |
| T5 | Se degrada y deja de aceptar escrituras. |
| T6 | Que el líder alcance a todos los miembros por su API. |
| T7 | Líder y configuración; estado y etiquetas de los Pods. |
| T8 | La decisión la toma Patroni en cada Pod. |
| T9 | El operador puede deshacerlo; el valor real está en su recurso. |
| P1 | a) 10:42:27. b) Desde entonces, en el siguiente ciclo. c) Promoción, *endpoints*, reglas de red y reintentos. d) Cambios innecesarios por pausas breves; debe ser coherente con el ciclo y los reintentos. e) `get endpoints -o yaml`, `get pods -L role` y `patronictl list`. |
| P2 | a) El valor pasó a `primary`: ajustar selector o `leader_label_value`. b) Faltan permisos: Role y ServiceAccount. c) Quitar el selector. d) Tráfico erróneo hasta la corrección; no editar etiquetas. e) Uno sin selector; otro con `role: replica`. |
| P3 | a) Se degrada al agotar el plazo: no hay escrituras. b) No puede saber si otro nodo tomó el liderazgo. c) Sigue como primario si responden todos. d) Se degrada. e) El primario puede seguir sirviendo, pero no hay cambios de rol; depende de la versión. |
| P4 | a) `endpoints` o `configmaps`, `pods` y, si procede, `services`. b) `fieldRef` con `status.podIP` y `metadata.namespace`. c) `httpGet` a `/readiness`, puerto 8008. d) Datos independientes de cada instancia. e) Clona desde el líder o la copia configurada. |
| P5 | a) `patronictl switchover`; salud, retraso y sin pausa. b) `patronictl reinit`; que es réplica y hay otra copia sana. c) No hay conmutación automática. d) Mucho trabajo propio en copias, TLS y cambios: mejor un operador. e) Decisión, DCS, Pods y herramientas; uno basado en Patroni es coherente. |
