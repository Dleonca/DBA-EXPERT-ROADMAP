# Actividad práctica — Semana 63, Día 1: Terraform

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S63D1_TERRAFORM.md`).

## 1. Leer un plan

Interpreta cada línea de un `terraform plan` (descrita en palabras) y decide si la aprobarías:

a) `~ update in-place`: cambia la ventana de mantenimiento de la instancia RDS.
b) `-/+ must be replaced`: la instancia RDS de producción se reemplaza porque cambió su identificador.
c) `+ create`: una nueva alarma de almacenamiento libre.
d) `- destroy`: el parameter group personalizado de producción.

Explica por qué un reemplazo de una base de datos puede implicar perder datos y qué protecciones lo evitarían.

## 2. Proteger las bases de datos

Diseña las protecciones de una instancia RDS de producción gestionada con Terraform: `prevent_destroy`, protección contra borrado del proveedor, instantánea final, estado separado para producción, permisos que impidan ejecutar `destroy` en el directorio equivocado y controles automáticos sobre los planes. Explica para qué sirve cada meta-argumento de ciclo de vida del material y el riesgo de abusar de `ignore_changes`.

## 3. Responsabilidades y desviaciones

Clasifica cada tarea como **Terraform**, **herramienta de migraciones** o **runbook/CLI imperativo**, y justifica:

a) Crear la instancia, su red y sus alarmas.
b) Añadir una columna a una tabla.
c) Ejecutar un failover de Multi-AZ.
d) Hacer un PITR tras un error lógico.
e) Cambiar el tamaño de la instancia.

Después, explica qué ocurre en el siguiente plan si un DBA cambió manualmente un parámetro en la consola, y cómo lo resolverías.

## 4. Trabajo en equipo

a) Describe el flujo de trabajo en equipo: plan en el PR, revisión, apply del plan revisado desde el pipeline tras aprobación.
b) Explica cómo importarías una base de datos existente creada a mano (1.5+).
c) Explica por qué no deben guardarse secretos en el código y por qué el estado también los contiene.
d) Explica qué debes evaluar sobre la licencia de Terraform y la alternativa OpenTofu.
e) Compara Terraform con las otras herramientas del material y propón una organización del repositorio de infraestructura de bases de datos.
