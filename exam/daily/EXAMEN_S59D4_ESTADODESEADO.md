# Examen diario — Semana 59, Día 4: Estado deseado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 59, Día 4: *Estado deseado*), `FUNDAMENTALS/S59D4_ESTADO_DESEADO.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de control de cambios):**
  - Enfoque declarativo e imperativo.
  - `spec`, `status`, generaciones y condiciones.
  - Bucle de reconciliación.
  - GitOps y desviaciones.
  - Propiedad, borrado en cascada y `prune`.
  - Cambios seguros y clúster de DR.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Recuperación de Pods → Semana 59, Día 5.
  - Terraform y su estado → Semana 63; gestión formal de cambios → Semana 71.
  - Ansible (Semana 56), Git y pull requests (Semana 55), CloudNativePG y Patroni en Kubernetes (Semana 59, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre «promueve `pg-erp-2`» y «debe haber tres instancias»?

2. ¿Qué indican `generation` y `observedGeneration`?

3. ¿Qué significa que un controlador actúe según el estado y no según el evento?

4. ¿Qué diferencia hay entre Ansible y un operador al corregir una desviación?

5. ¿Qué dos bucles hay cuando se usan GitOps y un operador?

6. ¿Por qué el nombre del primario actual no debe estar en Git?

7. ¿Qué hacen `selfHeal` y `prune`?

8. ¿Qué es el borrado en cascada y por qué importa para una base?

9. Si se pierde el clúster de Kubernetes, ¿qué recuperas con Git y qué no?

---

## Sección práctica

**Ejercicio 1. Predecir la acción.** Se cambia el recurso del clúster. Indica qué hará el operador y si hay interrupción:

a) `instances` pasa de 3 a 4.
b) `work_mem` pasa de 16 MB a 32 MB.
c) `max_connections` pasa de 300 a 500.
d) El almacenamiento pasa de 200 GiB a 300 GiB.
e) El almacenamiento pasa de 300 GiB a 200 GiB.
f) La memoria del Pod pasa de 16 GiB a 32 GiB.

**Ejercicio 2. Seguir un cambio.**

```text
generation: 18
observedGeneration: 17
Ready=True
```

a) ¿Se ha aplicado el cambio?
b) ¿Por qué `Ready=True` no basta?
c) Pasan 20 minutos y sigue igual. Enumera cuatro comprobaciones.
d) Escribe los comandos para ver las generaciones, esperar el estado listo y comprobar el valor en PostgreSQL.
e) Otro compañero quiere aplicar ya un segundo cambio. Responde.

**Ejercicio 3. Tratar desviaciones.** Indica qué ocurrirá y cómo se hace correctamente:

a) Alguien edita el recurso con `kubectl edit` para fijar dos instancias. Argo CD tiene `selfHeal: true`.
b) Se ejecuta `ALTER SYSTEM SET work_mem`.
c) Se cambia un parámetro con `patronictl edit-config`.
d) La aplicación crea una tabla.
e) En una emergencia nocturna hay que cambiar un parámetro y Git no está disponible.
f) Un autoescalador y Git gestionan `instances`. ¿Qué síntoma ves y cómo lo resuelves?

**Ejercicio 4. Proteger las bases.** Un pull request elimina por error `pg-erp.yaml`. Argo CD tiene `prune: true` y la clase de almacenamiento usa `Delete`.

a) Describe la cadena de consecuencias.
b) Enumera cinco protecciones, desde Git hasta las copias.
c) Escribe la política de sincronización corregida y la anotación de protección.
d) ¿Qué cambia si la clase usa `Retain`?
e) ¿Qué comprobación automática añadirías al pull request?

**Ejercicio 5. Diseñar el repositorio.**

a) Clasifica dentro o fuera de Git: versión de PostgreSQL, contraseña, política de copias, datos, `pg_hba`, métricas, referencia a un secreto, primario actual.
b) Propón la estructura de carpetas para dos sistemas y dos entornos.
c) Un cambio reinicia producción. ¿Qué escribe el autor en el pull request?
d) Escribe el esquema de un clúster de DR y señala la línea que cambia en un desastre.
e) ¿Por qué ese cambio de una línea no es suficiente como plan?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Una acción; un resultado que se mantiene. |
| T2 | Versión del deseo; última versión procesada. |
| T3 | Un evento perdido no impide corregir después. |
| T4 | En la siguiente ejecución; de forma continua. |
| T5 | De Git a la API; de la API a la base real. |
| T6 | Cambia durante el funcionamiento y lo decide el gestor. |
| T7 | Revierte cambios manuales; elimina lo que falta en Git. |
| T8 | Borrar el propietario borra sus objetos, quizá los volúmenes. |
| T9 | La definición; los datos requieren copias o réplicas externas. |
| P1 | a) Clona una réplica; no. b) Recarga; no. c) Reinicio por nodos; breve corte al cambiar de primario. d) Amplía; normalmente no. e) Se rechaza o no es posible. f) Recrea Pods por turnos; breve corte. |
| P2 | a) No se ha procesado todavía. b) Puede reflejar el estado anterior. c) Operador, logs, eventos, permisos o validación. d) `jsonpath`, `kubectl wait` y `SHOW`. e) Esperar a que converja el primero. |
| P3 | a) Se revierte; hacerlo en Git. b) Se rechaza o se sobrescribe; usar el recurso. c) El operador puede revertirlo. d) No es una desviación; usar migraciones. e) Cambio autorizado, registrado, pausa controlada de la sincronización y Git en cuanto vuelva. f) El valor oscila: un solo propietario o ignorar ese campo. |
| P4 | a) Se elimina el recurso, los Pods, los PVC y los discos. b) Revisión, sin `prune`, permisos, `Retain` y copias inmutables. c) `prune: false` y `Delete=false`. d) Quedan los discos, pero hay parada y trabajo manual. e) Bloquear eliminaciones de clústeres sin aprobación especial. |
| P5 | a) Dentro: versión, copias, `pg_hba` y referencia; fuera: el resto. b) Separación por sistema y entorno. c) Efecto, ventana, pruebas, comprobación y vuelta atrás. d) `replica.enabled` de `true` a `false`. e) Hay que decidir, aislar el origen, medir la pérdida, redirigir y comprobar. |
