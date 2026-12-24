# Examen diario — Semana 59, Día 1: Operadores PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 59, Día 1: *Operadores PostgreSQL*), `FUNDAMENTALS/S59D1_OPERADORES_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database (comparación).
- **Temas incluidos (nivel de criterio y adopción):**
  - Patrón operador: CRD, recurso, controlador y permisos.
  - Tareas que automatiza y niveles de capacidad.
  - Modelos de alta disponibilidad.
  - Comparación de operadores.
  - Actualizaciones, copias y recuperación.
  - Riesgos y función del DBA.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - CloudNativePG en detalle → Semana 59, Día 2; Patroni en Kubernetes → Día 3; estado deseado y GitOps → Día 4; recuperación de Pods → Día 5.
  - Supervisión → Semana 60; servicios administrados → Semanas 61 y 62.
  - Kubernetes (Semana 58), Patroni (Semana 46) y PITR (Semana 41) se dan por conocidos.

---

## Sección teórica

1. ¿Qué relación hay entre un CRD, un recurso personalizado y un controlador?

2. ¿Qué diferencia hay entre `spec` y `status`?

3. ¿Qué añade un operador a un StatefulSet?

4. ¿Qué dos modelos existen para decidir una conmutación?

5. ¿Por qué se restaura en un clúster nuevo y no encima del existente?

6. ¿Qué trabajo deja de hacer el DBA y cuál conserva?

7. ¿Por qué la versión del operador también debe fijarse y probarse?

8. ¿Qué riesgo tiene borrar el recurso personalizado?

9. ¿Qué diferencia de enfoque hay entre los operadores de PostgreSQL y el de Oracle?

---

## Sección práctica

**Ejercicio 1. Clasificar tareas.** Indica si la hace normalmente el operador o el DBA:

a) Crear los Services de lectura y escritura.
b) Decidir el RPO y el RTO.
c) Clonar una réplica nueva.
d) Comprobar que la restauración contiene los datos correctos.
e) Renovar los certificados internos.
f) Diseñar un índice para una consulta lenta.

**Ejercicio 2. Leer dos manifiestos.** El primero usa `kind: Cluster` con `instances: 3`. El segundo usa `kind: postgresql` con `numberOfInstances: 3` y `teamId: erp`.

a) ¿Qué operador corresponde a cada uno?
b) ¿Quién decide la conmutación en cada caso?
c) ¿Puedes aplicar el primero con el segundo operador? Justifica.
d) ¿Qué objetos esperas encontrar después de crearlos?
e) Escribe tres comandos para observar lo que ha hecho el operador.

**Ejercicio 3. Elegir un operador.** El equipo domina Patroni y pgBackRest, necesita soporte comercial y tiene poca experiencia con Kubernetes.

a) Enumera ocho criterios de comparación.
b) Compara dos candidatos adecuados.
c) Elige uno y justifica.
d) Diseña una prueba de cuatro semanas, con criterios de aceptación.
e) ¿Qué resultado te haría abandonar la opción?

**Ejercicio 4. Ordenar una actualización.** El clúster tiene un primario y dos réplicas. Se cambia la imagen de 17.1 a 17.2.

a) Ordena los pasos del operador.
b) ¿Cuántas interrupciones de escritura esperas y en qué momento?
c) La primera réplica no arranca. ¿Qué debe hacer el operador y qué haces tú?
d) ¿Sirve el mismo cambio para pasar de la 17 a la 18 en cualquier operador?
e) ¿Qué compruebas antes y después?

**Ejercicio 5. Revisar una propuesta.**

> «Instalamos la última versión del operador en producción. Las copias se guardan en un volumen del mismo clúster. Como hay tres instancias, no probaremos restauraciones. Los parámetros urgentes se cambian con `ALTER SYSTEM`.»

a) Encuentra cinco problemas.
b) ¿Cuál corriges primero y por qué?
c) Reescribe la propuesta.
d) Escribe una lista de ocho comprobaciones antes de producción.
e) El equipo quiere usar lo mismo con Oracle. ¿Qué verificas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Define el tipo; lo declara; lo hace cumplir. |
| T2 | Lo deseado; lo observado. |
| T3 | Conocimiento de replicación, roles, copias y actualizaciones. |
| T4 | Patroni en cada Pod; operador con gestor de instancia. |
| T5 | Conserva el original para comparar y evita sobrescribir. |
| T6 | Tareas repetidas; diseño, validación, rendimiento y diagnóstico. |
| T7 | Puede cambiar el comportamiento o reiniciar todas las bases. |
| T8 | Borrado en cascada de Pods y, según la política, volúmenes. |
| T9 | Alcance, madurez, tipos admitidos y licencia distintos. |
| P1 | a) Operador. b) DBA con el negocio. c) Operador. d) DBA. e) Operador. f) DBA. |
| P2 | a) CloudNativePG; Zalando. b) El operador; Patroni. c) No: cada controlador entiende sus propios CRD. d) Pods, PVC, Services, Secrets y PDB. e) `get` del recurso, `get events` y `logs` del operador. |
| P3 | a) Alta disponibilidad, copias, actualizaciones, seguridad, soporte, comunidad, recuperación y observabilidad. b) Por ejemplo, Crunchy PGO y Percona. c) Coherente con pgBackRest, Patroni y soporte. d) Instalar, fallar, actualizar, restaurar y medir. e) No recuperar datos o no cumplir RPO, RTO o soporte. |
| P4 | a) Réplica, espera, otra réplica, cambio de primario y antiguo primario. b) Una breve, al cambiar el primario. c) Parar sin tocar el resto; revisar logs, eventos e imagen. d) No: depende del operador y necesita un procedimiento mayor. e) Copia, salud, retraso y versión de cada instancia. |
| P5 | a) Versión sin probar, copias en el mismo fallo, réplicas como copia, sin ensayos y cambios fuera del recurso. b) Copias externas y prueba de restauración. c) Corrige cada punto. d) Versión, almacenamiento, reparto, copias, PITR, conmutación, seguridad y supervisión. e) Tipo admitido, soporte, licencia y alta disponibilidad. |
