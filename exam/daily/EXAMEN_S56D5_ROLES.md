# Examen diario — Semana 56, Día 5: Roles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 56, Día 5: *Roles*), `FUNDAMENTALS/S56D5_ROLES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño reutilizable):**
  - Estructura y formas de uso.
  - Responsabilidad única e interfaz.
  - Valores por defecto y constantes.
  - Validación de argumentos.
  - Roles de configuración y playbooks de operación.
  - Molecule, colecciones, versiones y código de terceros.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Automatización completa de servidores → Semana 56, Día 6 (no se evalúa).
  - Contenedores en profundidad → Semana 57; supervisión → Semana 60; seguridad avanzada → Semanas 65 y 72.
  - Ansible, inventarios, playbooks y variables (Semana 56, Días 1 a 4) y Git (Semana 55) se dan por conocidos.

---

## Sección teórica

1. ¿Qué problema resuelve un rol frente a copiar tareas entre playbooks?

2. ¿Qué contiene cada directorio: `defaults`, `vars`, `tasks`, `handlers`, `templates` y `meta`?

3. ¿Cuándo usas `import_role` y cuándo `include_role`?

4. ¿Por qué un rol no debe contener servidores ni contraseñas de producción?

5. ¿Qué diferencia hay entre un rol de configuración y un playbook de operación?

6. ¿Qué ventaja tiene `argument_specs.yml`?

7. ¿Qué comprueba la fase `idempotence` de Molecule?

8. ¿Por qué se fija la versión de una colección?

9. ¿Qué riesgo tiene un rol descargado de internet?

---

## Sección práctica

**Ejercicio 1. Colocar cada elemento.** Indica el archivo o lugar correcto:

a) Número de copias completas que se conservan, personalizable.
b) Nombre del paquete según la distribución.
c) Plantilla de `pgbackrest.conf`.
d) Recarga de systemd.
e) Contraseña del repositorio de producción.
f) Lista de nodos de `pg_erp`.

**Ejercicio 2. Dividir un rol.** El rol `todo_postgresql` instala paquetes, configura HAProxy, crea las copias, reinicia el primario si cambia un parámetro y contiene las direcciones de producción.

a) Encuentra cuatro problemas de diseño.
b) Propón los roles nuevos y la responsabilidad de cada uno.
c) ¿Qué llevas al inventario?
d) ¿Qué haces con el reinicio?
e) Escribe el playbook que combina los roles sobre los grupos correctos.

**Ejercicio 3. Escribir un rol.** Crea `pgbackrest`.

a) Escribe `defaults/main.yml`, con cinco variables bien nombradas.
b) Escribe las tareas de paquete, directorio y configuración, con permisos.
c) Escribe el *handler* y su notificación.
d) La creación de la *stanza* usa un comando. ¿Cómo evitas repetirla o marcar un cambio falso?
e) Escribe la especificación de argumentos: *stanza* obligatoria, tipo de repositorio de una lista y retención entera.

**Ejercicio 4. Probar el rol.**

a) Ordena las fases principales: aplicar, crear, verificar, comprobar idempotencia, destruir.
b) La segunda aplicación muestra `changed=1`. Da dos causas y cómo las localizas.
c) Escribe dos verificaciones de PostgreSQL.
d) ¿Qué no demuestra una prueba en un solo contenedor respecto a un clúster real?
e) ¿Cuándo se ejecuta Molecule en el flujo de trabajo del equipo?

**Ejercicio 5. Mantener y compartir.**

a) Escribe un `requirements.yml` con una colección pública y otra interna, ambas con versión fija.
b) Renombras `pgbackrest_retencion` como `pgbackrest_retencion_full`. ¿Qué número de versión cambia y cómo ayudas a los usuarios?
c) Enumera seis apartados del README.
d) Quieres usar un rol público de Oracle. ¿Qué revisas antes?
e) Dos roles tienen un *handler* llamado `reiniciar`. ¿Qué puede ocurrir y cómo lo evitas?
f) Enumera tres tareas de un rol de requisitos de Oracle y una que no debería hacer.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Reutilización, una sola corrección, interfaz y pruebas. |
| T2 | Valores personalizables; constantes; acciones; reacciones; plantillas; metadatos y validación. |
| T3 | Conocido al analizar; condicional o repetido en ejecución. |
| T4 | Dejaría de ser reutilizable y expondría datos. |
| T5 | Se puede repetir a menudo; es un procedimiento deliberado y ordenado. |
| T6 | Detecta errores antes de actuar y documenta la interfaz. |
| T7 | Que una segunda aplicación no cambie nada. |
| T8 | Un cambio externo no altera el resultado sin revisión. |
| T9 | Ejecuta código ajeno, a menudo como `root`. |
| P1 | a) `defaults/main.yml`. b) `vars/`, por distribución. c) `templates/`. d) `handlers/main.yml`. e) Vault o gestor, fuera del rol. f) Inventario. |
| P2 | a) Varias responsabilidades, reinicio peligroso, datos de entorno y difícil de probar. b) `postgresql`, `haproxy` y `pgbackrest`, además de los comunes. c) Direcciones, valores y clústeres. d) Dejarlo pendiente y usar un playbook ordenado. e) Una *play* por tipo de grupo. |
| P3 | a) Prefijo `pgbackrest_` y valores razonables. b) `package`, `file` y `template`; configuración `0600`. c) Nombre específico y `daemon_reload`. d) Consultar antes su existencia o usar un `changed_when` preciso. e) `required`, `choices` y `type: int`. |
| P4 | a) Crear, aplicar, idempotencia, verificar y destruir. b) Comando sin control o plantilla con valor variable; `--diff` y nombre de tarea. c) Servicio activo y valor de un parámetro. d) Conmutación, red, varios nodos, carga y hardware. e) En cada pull request que cambie el rol. |
| P5 | a) Nombre, origen y versión o etiqueta. b) Mayor; aviso, notas y compatibilidad temporal. c) Propósito, plataformas, requisitos, variables, ejemplo y límites. d) Tareas, permisos, mantenimiento, licencia, versión y prueba aislada. e) Ejecutar el equivocado: usar prefijos. f) Paquetes, directorios y kernel; no crear ni reiniciar bases de forma inesperada. |
