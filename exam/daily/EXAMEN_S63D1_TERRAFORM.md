# Examen diario — Semana 63, Día 1: Terraform

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 63, Día 1: *Terraform*), `FUNDAMENTALS/S63D1_TERRAFORM.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database gestionados en la nube.
- **Temas incluidos (nivel de fundamentos y lectura de planes):**
  - Elementos del lenguaje y flujo de trabajo.
  - Dependencias entre recursos.
  - Lectura de un plan.
  - Protección de bases de datos.
  - Desviaciones e importación.
  - Trabajo en equipo y secretos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Providers → Semana 63, Día 2; variables → Día 3; estado en detalle → Día 4; módulos y pruebas → Día 5.
  - Migraciones de esquema en profundidad → Semana 64; gestión de secretos → Semana 65.
  - Git y CI (Semana 55), Ansible (Semana 56), servicios en la nube (Semanas 61 y 62) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre describir un estado final y escribir un script de creación?

2. ¿Qué diferencia hay entre un recurso y una fuente de datos?

3. ¿Cómo sabe Terraform en qué orden crear los recursos?

4. ¿Qué significan `+`, `~`, `-/+` y `-` en un plan?

5. ¿Por qué un reemplazo es tan grave en una base de datos?

6. ¿Qué diferencia hay entre `prevent_destroy` y `deletion_protection`?

7. ¿Por qué se aplica el plan guardado y no uno nuevo?

8. ¿Qué es una desviación y qué propone Terraform al encontrarla?

9. ¿Qué parte del trabajo de una base no debe hacer Terraform?

---

## Sección práctica

**Ejercicio 1. Elegir la herramienta o el comando.**

a) Crear una instancia RDS y su red
b) Configurar PostgreSQL en 20 servidores propios
c) Crear una tabla de la aplicación
d) Ejecutar un failover durante un incidente
e) Ver qué cambió alguien en la consola
f) Incorporar una base creada a mano

**Ejercicio 2. Leer un plan.**

```text
  ~ aws_db_parameter_group.erp    (log_min_duration_statement: "1000" -> "500")
  ~ aws_db_instance.erp           (instance_class: "db.r7g.large" -> "db.r7g.xlarge")
-/+ aws_db_instance.crm           (storage_encrypted: false -> true # forces replacement)
  - aws_cloudwatch_metric_alarm.espacio

Plan: 1 to add, 2 to change, 2 to destroy.
```

a) Explica cada línea en palabras sencillas.
b) ¿Qué cambio puede causar una parada?
c) ¿Qué ocurre con los datos de `crm`?
d) ¿Cómo cifras `crm` sin perder datos?
e) ¿Apruebas este plan? Escribe tu comentario de revisión.

**Ejercicio 3. Escribir la configuración.** Crea una instancia PostgreSQL de producción.

a) Escribe el bloque `terraform` con versión mínima y proveedor.
b) Escribe la instancia con red privada, cifrado, alta disponibilidad y copias.
c) Añade tres protecciones contra el borrado.
d) Resuelve la contraseña sin escribirla ni guardarla.
e) Escribe una salida con la dirección de conexión.

**Ejercicio 4. Resolver situaciones.**

a) Alguien amplió el disco en la consola durante una emergencia. El plan quiere volver al valor anterior. ¿Qué haces?
b) RDS aplicó una versión menor y el plan propone deshacerla. ¿Solución?
c) Se elimina el bloque de una base del código, incluido `prevent_destroy`. ¿Qué ocurre y qué protección queda?
d) Un recurso se crea antes que otro del que depende, pero no hay referencia entre ellos. ¿Qué añades?
e) Una contraseña marcada como `sensitive` no sale en pantalla. ¿Está protegida? Explica.

**Ejercicio 5. Diseñar el flujo del equipo.**

a) Describe el recorrido de un cambio desde la rama hasta producción.
b) ¿Qué comprobación automática bloquea un borrado de base de datos?
c) ¿Por qué los permisos para planificar y aplicar son distintos?
d) Describe la importación de `pg-crm-prod` sin recrearla. ¿Qué plan esperas al final?
e) Un solo proyecto contiene la red y 30 bases. ¿Qué problemas hay y cómo lo divides?
f) ¿Con qué frecuencia buscas desviaciones y quién las corrige?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Terraform calcula las diferencias; el script repite pasos. |
| T2 | Lo gestiona; solo lee algo que ya existe. |
| T3 | Por las referencias y, si faltan, `depends_on`. |
| T4 | Crear, modificar, reemplazar y destruir. |
| T5 | Destruye la base y crea otra vacía. |
| T6 | Detiene Terraform; impide el borrado en la nube. |
| T7 | Ejecuta exactamente lo revisado. |
| T8 | Cambio hecho fuera: propone volver al código. |
| T9 | Tablas, datos y maniobras de emergencia. |
| P1 | a) Terraform. b) Ansible. c) Migraciones. d) CLI con runbook. e) `plan -refresh-only`. f) `import`. |
| P2 | a) Dos modificaciones, un reemplazo y un borrado. b) El cambio de clase, además del reemplazo. c) Se destruyen con la instancia. d) Copia cifrada de una instantánea, restaurar y cambiar. e) No: justificar la alarma y retirar el reemplazo. |
| P3 | a) `required_version` y `required_providers`. b) Argumentos coherentes con producción. c) `prevent_destroy`, `deletion_protection` e instantánea final. d) `manage_master_user_password`. e) `output` con la dirección. |
| P4 | a) Llevar el nuevo tamaño al código. b) `ignore_changes` justificado o actualizar el código. c) Planea destruirla; queda la protección de la nube. d) `depends_on`. e) No: puede seguir en el estado y en el plan. |
| P5 | a) Rama, validación, plan, revisión, aprobación, aplicación y comprobación. b) Buscar `delete` en el plan JSON para tipos de base. c) Leer no exige poder modificar. d) Importar y ajustar hasta no tener cambios. e) Gran impacto y lentitud: separar por entorno y componente. f) A diario; el equipo dueño, con revisión. |
