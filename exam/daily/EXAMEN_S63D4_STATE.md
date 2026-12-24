# Examen diario — Semana 63, Día 4: State

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 63, Día 4: *State*), `FUNDAMENTALS/S63D4_STATE.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database gestionados en la nube.
- **Temas incluidos (nivel de operación y recuperación):**
  - Contenido y función del estado.
  - Backend remoto, bloqueo y versiones.
  - División del estado.
  - Mover, importar y dejar de gestionar.
  - Desviaciones y recuperación.
  - Protección de datos sensibles.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño de módulos → Semana 63, Día 5.
  - Infraestructura declarativa → Semana 63, Día 6 (no se evalúa); gestión de secretos → Semana 65.
  - Terraform, providers y variables (Semana 63, Días 1 a 3), IAM (Semana 62) y runbooks (Semana 52) se dan por conocidos.

---

## Sección teórica

1. ¿Para qué necesita Terraform un estado si ya tiene el código?

2. ¿Por qué el estado debe tratarse como un secreto?

3. ¿Qué evita el bloqueo?

4. ¿Cuándo es seguro usar `force-unlock`?

5. ¿Por qué no basta un archivo local para un equipo?

6. ¿Qué diferencia hay entre borrar un recurso y dejar de gestionarlo?

7. ¿Qué ventaja tiene un bloque `moved` frente a `state mv`?

8. ¿Qué hace `apply -refresh-only` y qué no modifica?

9. ¿Por qué se divide el estado?

---

## Sección práctica

**Ejercicio 1. Elegir la acción.**

a) Ver los recursos registrados
b) Cambiar el nombre de un recurso en el código
c) Pasar una base a otro proyecto sin borrarla
d) Incorporar una base restaurada
e) Aceptar la zona nueva tras un failover legítimo
f) Recuperar el estado de ayer

**Ejercicio 2. Diseñar el almacenamiento.**

a) Escribe un backend S3 cifrado y con bloqueo.
b) Define cuatro protecciones del bucket.
c) Propón las rutas para red, ERP, permisos del ERP y preproducción.
d) Define dos roles: uno para planificar y otro para aplicar.
e) ¿Dónde creas el bucket si todavía no existe ningún estado remoto?

**Ejercicio 3. Predecir el plan.** Indica qué propone Terraform y qué haces:

a) Se cambió un parámetro en la consola
b) Alguien borró la instancia desde la consola
c) Se renombró `aws_db_instance.erp` a `aws_db_instance.principal` sin más cambios
d) Hay una base creada a mano que nadie registró
e) Se borró del código un recurso que debe seguir existiendo

**Ejercicio 4. Reconciliar después de un incidente.** Se restauró `pg-erp-prod` en `pg-erp-pitr` y la aplicación ya usa la nueva.

a) ¿Qué sabe Terraform de cada instancia?
b) ¿Qué peligro hay si alguien aplica el código antiguo?
c) Escribe los bloques para olvidar la antigua e importar la nueva.
d) ¿Qué plan esperas antes de aprobar?
e) Añade tres pasos al runbook de recuperación.

**Ejercicio 5. Resolver fallos.**

a) El pipeline se canceló y aparece «state locked». Escribe tu procedimiento.
b) Se corrompió el estado hace una hora. Recupéralo y explica qué compruebas.
c) Se restauró un estado de hace dos días. El plan quiere crear una base que ya existe. ¿Qué haces?
d) Una persona descargó el estado de producción a su portátil. ¿Qué riesgo hay y qué cambias?
e) Diseña una comprobación diaria que distinga entre sin cambios, desviación y error.
f) Hay un único estado con red y 40 bases. Propón un plan para dividirlo sin recrear nada.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Relaciona cada bloque con su objeto real. |
| T2 | Puede contener contraseñas, claves y conexiones. |
| T3 | Dos escrituras simultáneas. |
| T4 | Cuando se confirma que no hay ejecución activa. |
| T5 | No se comparte, no bloquea bien y se puede perder. |
| T6 | Desaparece el objeto; solo se olvida en Terraform. |
| T7 | Se revisa en Git y sigue el flujo normal. |
| T8 | Actualiza el registro; no cambia la infraestructura. |
| T9 | Menos impacto, permisos separados y planes rápidos. |
| P1 | a) `state list`. b) `moved`. c) `removed` sin destruir e importar en destino. d) `import`. e) `apply -refresh-only`. f) Versión anterior del backend. |
| P2 | a) Bucket, ruta, cifrado y `use_lockfile`. b) Versiones, clave propia, sin acceso público y registro. c) Rutas por entorno y componente. d) Lectura; escritura solo desde el pipeline. e) Configuración inicial separada, protegida y documentada. |
| P3 | a) Volver al código: decidir cuál es correcto. b) Crear una vacía: detener y restaurar. c) Destruir y crear: añadir `moved`. d) Nada: importarla. e) Destruirlo: usar `removed` con `destroy = false`. |
| P4 | a) Conoce la antigua; ignora la nueva. b) Modificar o recrear la equivocada. c) `removed` sin destrucción, `import` y código de la nueva. d) Una importación, sin creación ni destrucción. e) Congelar aplicaciones, reconciliar y verificar el plan. |
| P5 | a) Buscar ejecución, confirmar final, liberar y planificar. b) Restaurar versión, conservar la dañada y revisar el plan. c) Importarla; no aplicar la creación. d) Fuga de secretos: retirar copia, rotar si procede y limitar permisos. e) `-detailed-exitcode`: 0, 2 y 1. f) Inventario, copia, traslado por grupos y plan vacío en ambos lados. |
