# Examen diario — Semana 63, Día 5: Modules

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 63, Día 5: *Modules*), `FUNDAMENTALS/S63D5_MODULES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database gestionados en la nube.
- **Temas incluidos (nivel de diseño y mantenimiento):**
  - Estructura y uso de un módulo.
  - Interfaz pequeña y valores seguros.
  - Orígenes y versiones.
  - Evolución sin destruir recursos.
  - Pruebas y políticas.
  - Reparto del trabajo entre equipos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Infraestructura declarativa → Semana 63, Día 6 (no se evalúa).
  - Migraciones → Semana 64; seguridad y secretos en profundidad → Semana 65; gestión de cambios → Semana 71.
  - Terraform, providers, variables y estado (Semana 63, Días 1 a 4), versiones (Semana 55) y roles de Ansible (Semana 56) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve un módulo frente a copiar archivos?

2. ¿Qué diferencia hay entre un módulo y una configuración raíz?

3. ¿Por qué el módulo no debe configurar sus proveedores?

4. ¿Por qué algunas opciones no deben ofrecerse como variable?

5. ¿Qué riesgo tiene usar `ref=main`?

6. ¿Cuándo un cambio exige una versión mayor?

7. ¿Qué diferencia hay entre una prueba de plan y una de integración?

8. ¿Por qué se necesitan políticas si el módulo ya es seguro?

9. ¿Por qué un módulo con 80 variables no estandariza?

---

## Sección práctica

**Ejercicio 1. Clasificar la versión.** El módulo está en 2.4.0. Indica la versión siguiente:

a) Añade una alarma opcional
b) Corrige una descripción de alarma
c) Renombra una variable obligatoria
d) Elimina una salida
e) Añade una variable con valor por defecto que no cambia nada
f) Cambia un recurso de nombre, con bloque `moved`

**Ejercicio 2. Diseñar la interfaz.** El módulo creará bases PostgreSQL en RDS.

a) Elige entre seis y ocho entradas y justifícalas.
b) Indica cinco decisiones que quedan fijas.
c) Define las salidas.
d) Escribe la llamada al módulo desde Git, con versión fija.
e) El módulo crea una réplica en otra región. ¿Cómo recibe el segundo proveedor?

**Ejercicio 3. Revisar un módulo.**

```hcl
provider "aws" { region = "eu-west-1" }

variable "publica"  { default = true }
variable "password" { default = "Cambiar123" }

resource "aws_db_instance" "this" {
  identifier          = "pg-app"
  engine              = "postgres"
  instance_class      = "db.r7g.large"
  allocated_storage   = 100
  username            = "admin_bd"
  password            = var.password
  publicly_accessible = var.publica
  skip_final_snapshot = true
}

output "password" { value = var.password }
```

a) Encuentra seis problemas.
b) ¿Qué ocurre si dos sistemas usan este módulo en la misma cuenta y región?
c) Reescribe el recurso con las correcciones principales.
d) ¿Qué variables eliminas y por qué?
e) Escribe una validación para la versión del motor.

**Ejercicio 4. Probar y controlar.**

a) Escribe una prueba de plan que confirme cifrado y retención para tier 0.
b) Escribe una prueba que espere el rechazo de una entrada no permitida.
c) ¿Qué no demuestra una prueba con proveedor simulado?
d) Describe una regla que bloquee cualquier borrado de base, use o no el módulo.
e) Una política nunca falla, ni siquiera con un plan malo. ¿Qué sospechas y cómo la pruebas?

**Ejercicio 5. Adoptar y mantener.** Hay 30 bases creadas sin módulo.

a) Describe cómo pasas la primera al módulo sin recrearla.
b) ¿Qué resultado del plan aceptas y cuál detiene el trabajo?
c) La versión 3.0 cambia un argumento que obliga a reemplazar. ¿Qué decides?
d) Define el orden de adopción entre entornos.
e) Un equipo quiere crear 30 bases con `for_each` en un solo estado. Da una ventaja y dos riesgos.
f) Reparte responsabilidades entre el equipo DBA y los equipos de aplicación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Una sola definición, probada y versionada. |
| T2 | Pieza reutilizable; punto donde se ejecuta y se guarda el estado. |
| T3 | Limita su uso en otras regiones o cuentas. |
| T4 | Permitirían incumplir el estándar. |
| T5 | Cambia sin aviso en el siguiente plan. |
| T6 | Rompe entradas, salidas o recursos existentes. |
| T7 | Comprueba valores; crea recursos reales. |
| T8 | No todos los proyectos usan el módulo. |
| T9 | Cada equipo vuelve a decidirlo todo. |
| P1 | a) 2.5.0. b) 2.4.1. c) 3.0.0. d) 3.0.0. e) 2.5.0. f) 2.4.1 o 2.5.0 si no cambia la interfaz ni los recursos. |
| P2 | a) Sistema, entorno, tier, clase, almacenamiento, red, clientes y avisos. b) Cifrado, red privada, TLS, protección y contraseña gestionada. c) Host, puerto, secreto y grupo de clientes. d) `git::` con `ref` de versión. e) Alias declarado y bloque `providers`. |
| P3 | a) Proveedor interno, acceso público, clave fija, clave expuesta, sin instantánea y sin cifrado; también nombre fijo y falta de protección. b) Chocan por el mismo identificador. c) Nombre derivado, cifrado, red privada, clave gestionada y protecciones. d) `publica` y `password`: rompen el estándar. e) Versiones admitidas con mensaje. |
| P4 | a) `command = plan` y `assert`. b) `expect_failures`. c) Que la API acepte y cree todo correctamente. d) Buscar `delete` por tipo en el plan JSON. e) Puede no estar evaluándose: probarla con un plan que deba fallar. |
| P5 | a) Llamada equivalente y `moved` para cada recurso. b) Sin destrucciones y con cambios explicados; cualquier reemplazo. c) No aplicarla sin una vía de migración. d) Desarrollo, preproducción y producción por grupos. e) Definición única; gran impacto y bloqueo compartido. f) Módulo, estándar y revisión; valores y petición de cambio. |
