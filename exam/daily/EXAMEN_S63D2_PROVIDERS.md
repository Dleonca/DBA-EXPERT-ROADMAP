# Examen diario — Semana 63, Día 2: Providers

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 63, Día 2: *Providers*), `FUNDAMENTALS/S63D2_PROVIDERS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database en AWS, Azure y OCI.
- **Temas incluidos (nivel de configuración y riesgo):**
  - Función, origen y versión de un proveedor.
  - Archivo de bloqueo.
  - Autenticación sin claves en el código.
  - Alias para varias regiones o cuentas.
  - Proveedor de PostgreSQL.
  - Actualizaciones y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Variables → Semana 63, Día 3; estado en detalle → Día 4; módulos → Día 5.
  - Gestión de secretos → Semana 65; extensiones de PostgreSQL → Semana 69.
  - Terraform básico (Semana 63, Día 1), IAM y redes (Semana 62), roles y permisos de PostgreSQL se dan por conocidos.

---

## Sección teórica

1. ¿Qué hace el proveedor y qué hace el núcleo de Terraform?

2. ¿Qué versiones permite `~> 5.80`? ¿Y `~> 5.80.0`?

3. ¿Por qué `.terraform.lock.hcl` se guarda en Git?

4. ¿Qué diferencia hay entre un proveedor oficial, uno de socio y uno comunitario?

5. ¿Para qué sirve un alias?

6. ¿De dónde debe obtener sus credenciales un proveedor?

7. ¿Por qué el proveedor de PostgreSQL necesita acceso de red?

8. ¿Qué revisas antes de subir a una versión mayor?

9. ¿Cómo sabes si un argumento obliga a reemplazar una base?

---

## Sección práctica

**Ejercicio 1. Elegir el proveedor.**

a) Autonomous Database
b) Azure Flexible Server
c) Roles y permisos dentro de PostgreSQL
d) Paneles de Grafana
e) Instalación de un operador en Kubernetes
f) Índices de la aplicación

**Ejercicio 2. Escribir la configuración.**

a) Declara los proveedores de AWS y PostgreSQL con versiones limitadas.
b) Configura AWS en Irlanda, Fráncfort y una cuenta separada para copias.
c) Escribe una réplica de `aws_db_instance.erp` en Fráncfort.
d) ¿Qué ocurre si olvidas `provider = aws.dr`?
e) ¿Por qué la réplica usa una clave de cifrado de su región?

**Ejercicio 3. Corregir errores.** Indica la causa y la solución:

a) `provider "aws" { access_key = "AKIA..." }` está en Git
b) Tu plan y el del servidor de CI no muestran los mismos cambios
c) `timeout while waiting for state to become 'available'`
d) El proveedor de PostgreSQL no conecta durante el primer plan
e) En la red cerrada, `init` no encuentra los proveedores

**Ejercicio 4. Gestionar roles.** Terraform administra los permisos del ERP.

a) Escribe un rol de permisos y un rol de conexión con autenticación IAM.
b) Escribe los permisos sobre las tablas del esquema `erp`.
c) Una migración crea una tabla nueva y la aplicación no puede leerla. ¿Qué falta?
d) ¿Por qué separas esta configuración de la que crea la instancia?
e) Alguien concede un permiso manual con `GRANT`. ¿Qué puede ocurrir en el siguiente plan?

**Ejercicio 5. Actualizar con seguridad.** Se propone pasar el proveedor de AWS de la versión 5 a la 6 en 25 bases.

a) Escribe el procedimiento en seis pasos.
b) El plan de preproducción muestra dos cambios que nadie pidió. ¿Qué haces?
c) El plan de producción muestra un reemplazo. ¿Qué haces?
d) Se propone un proveedor comunitario con un solo autor y sin cambios en tres años. Evalúalo.
e) ¿Cómo limitas el daño si un proveedor queda comprometido?
f) Argo CD y Terraform modifican el mismo clúster PostgreSQL. Explica el problema.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Habla con la API; calcula el grafo y los cambios. |
| T2 | Desde 5.80 y menor que 6.0; desde 5.80.0 y menor que 5.81. |
| T3 | Todos usan la misma versión y se comprueba su integridad. |
| T4 | Quién lo mantiene y qué confianza ofrece. |
| T5 | Varias regiones, cuentas o credenciales. |
| T6 | Del entorno, un rol o una identidad temporal. |
| T7 | Se conecta por SQL a la base. |
| T8 | Guía de cambios, copias y planes en todos los entornos. |
| T9 | Documentación del recurso y texto del plan. |
| P1 | a) `oracle/oci`. b) `azurerm`. c) `cyrilgdn/postgresql`. d) `grafana/grafana`. e) `helm`. f) Ninguno: migraciones. |
| P2 | a) `source` y `version` en ambos. b) Uno por defecto y dos alias, con `assume_role` en el de copias. c) `provider`, ARN de origen y clase. d) Usa la región por defecto: error o lugar incorrecto. e) Las claves normales pertenecen a una región. |
| P3 | a) Clave expuesta: anularla y usar un rol. b) Versiones distintas: guardar el bloqueo. c) Operación larga: ampliar `timeouts` y comprobar el estado real. d) La base aún no existe o no hay red: separar. e) Espejo o registro privado. |
| P4 | a) Uno sin `LOGIN` y otro con `rds_iam`. b) `postgresql_grant` con permisos necesarios. c) Permisos por defecto del dueño correcto. d) Ciclos, accesos y riesgos distintos. e) Se detecta y se propone retirar si ese permiso está gestionado. |
| P5 | a) Leer guía, rama, bloqueo, planes, prueba y avance por entornos. b) Explicarlos o fijar valores antes de aplicar. c) Detener y buscar otra solución. d) No usarlo en producción sin revisión o alternativa. e) Versiones y hashes, permisos mínimos y red limitada. f) Se deshacen cambios mutuamente: un solo responsable. |
