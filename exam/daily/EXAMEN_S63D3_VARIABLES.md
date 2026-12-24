# Examen diario — Semana 63, Día 3: Variables

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 63, Día 3: *Variables*), `FUNDAMENTALS/S63D3_VARIABLES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database gestionados en la nube.
- **Temas incluidos (nivel de diseño y validación):**
  - Tipos, valores por defecto y precedencia.
  - Validaciones y valores derivados.
  - Separación de entornos.
  - Valores sensibles.
  - `count` y `for_each`.
  - Salidas como contrato.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estado en detalle → Semana 63, Día 4; módulos y pruebas → Día 5.
  - Gestión de secretos en profundidad → Semana 65.
  - Terraform y providers (Semana 63, Días 1 y 2), variables de Ansible (Semana 56), Git y versiones (Semana 55) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre variable, valor local y salida?

2. ¿Qué ocurre si una variable obligatoria no recibe valor en un pipeline?

3. ¿Qué valor gana si coinciden el valor por defecto, `terraform.tfvars` y `-var`?

4. ¿Qué ventaja tiene validar en el plan y no al aplicar?

5. ¿Por qué una variable `tier` puede ser mejor que diez opciones sueltas?

6. ¿Qué hace `sensitive` y qué no hace?

7. ¿Qué diferencia hay entre un valor sensible y uno efímero?

8. ¿Por qué se prefiere `for_each` a `count` para varias bases?

9. ¿Por qué cambiar una salida puede romper a otro equipo?

---

## Sección práctica

**Ejercicio 1. Resolver la precedencia.** La variable `clase` tiene:

```text
default                        db.t4g.medium
TF_VAR_clase                   db.m7g.large
terraform.tfvars               db.r7g.large
produccion.auto.tfvars         db.r7g.xlarge
```

a) ¿Qué valor se usa con `terraform plan`?
b) ¿Y con `-var 'clase=db.r7g.2xlarge'`?
c) ¿Y si se borran los dos archivos?
d) El pipeline define `TF_VAR_clase` y su valor no se aplica. Explica.
e) ¿Cómo haces que sea evidente qué valor usa producción?

**Ejercicio 2. Escribir y validar.**

a) Declara `entorno`, con tres valores permitidos.
b) Declara `retencion_dias`, entre 7 y 35, con un valor seguro.
c) Exige alta disponibilidad en producción. ¿Qué versión de Terraform necesitas?
d) Declara un mapa de bases con clase, almacenamiento y retención opcional.
e) Escribe los valores de producción para `erp` y `crm`.

**Ejercicio 3. Derivar la política.** Tier 0 usa 35 días y copia en otra región; tier 2 usa 14 días y no tiene copia externa.

a) Escribe un valor local que resuelva la política.
b) Escribe el nombre `pg-<sistema>-<entorno>` y las etiquetas.
c) Un equipo pide una variable para hacer pública su base. Responde.
d) Otro equipo necesita cambiar `work_mem`. ¿Cómo lo permites con control?
e) Escribe una salida con los datos de conexión, sin credenciales.

**Ejercicio 4. Evitar una pérdida.** Hay tres réplicas creadas con `count` sobre la lista `["a", "b", "c"]`. Se elimina `"b"`.

a) ¿Qué pasa con los índices?
b) ¿Qué réplicas pueden verse afectadas y por qué?
c) Reescribe el recurso con `for_each`.
d) ¿Qué ocurre ahora al quitar `"b"`?
e) ¿Qué riesgo tiene cambiar de `count` a `for_each` en recursos que ya existen?

**Ejercicio 5. Proteger y separar.**

a) `produccion.tfvars` contiene `password = "Erp2026"` y está en Git. ¿Qué haces?
b) Propón tres formas de no guardar una contraseña en el estado.
c) Compara directorios por entorno y workspaces para producción.
d) Alguien aplicó en producción los valores de pruebas. Da tres medidas para impedirlo.
e) Otro equipo necesita el endpoint. Compara leer tu estado y publicar un parámetro.
f) ¿Qué archivos `.tfvars` guardas en Git y cuáles no?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entrada; cálculo interno; valor expuesto. |
| T2 | Pide un valor; con `-input=false` falla. |
| T3 | `-var`. |
| T4 | Se detecta antes de cambiar nada. |
| T5 | Aplica una política completa y coherente. |
| T6 | Oculta en pantalla; no evita que se guarde. |
| T7 | El efímero no queda en plan ni estado. |
| T8 | Identifica por nombre y no por posición. |
| T9 | Otros proyectos dependen de su nombre y forma. |
| P1 | a) `db.r7g.xlarge`. b) `db.r7g.2xlarge`. c) `db.m7g.large`. d) Los archivos tienen más prioridad. e) Un archivo explícito por entorno y el plan visible. |
| P2 | a) `contains` y mensaje claro. b) Número, límites y valor por defecto. c) Condición con ambas variables; 1.9 o posterior. d) `map(object)` con `optional`. e) Mapa con dos claves y tipos correctos. |
| P3 | a) Mapa por tier y selección. b) Interpolación y etiquetas comunes. c) No: es un estándar fijo. d) Parámetros adicionales validados. e) Host, puerto, base y referencia al secreto. |
| P4 | a) `c` pasa del índice 2 al 1. b) La de `c` y la última: cambian o se destruyen. c) `toset` y `each.key`. d) Solo se elimina esa réplica. e) Cambian las direcciones: mover las entradas antes de aplicar. |
| P5 | a) Cambiar la clave, retirarla y revisar historial y estado. b) Servicio gestionado, identidad o argumento de solo escritura. c) Separación clara; mismo código y más riesgo de confusión. d) Credenciales, carpetas y aprobación separadas, más validación. e) Da acceso a todo; comparte solo lo necesario. f) Los de entorno sin secretos; no los personales ni los que contienen claves. |
