# Examen diario — Semana 56, Día 2: Inventarios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 56, Día 2: *Inventarios*), `FUNDAMENTALS/S56D2_INVENTARIOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y control del alcance):**
  - Hosts, grupos y jerarquías.
  - Variables de grupo y de host.
  - Inventarios por entorno.
  - Patrones de selección y `--limit`.
  - Roles de base de datos descubiertos en ejecución.
  - Inventarios dinámicos, CMDB y conciliación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Playbooks y orquestación → Semana 56, Día 3; precedencia y Vault → Día 4; roles de Ansible → Día 5.
  - Servicios de nube → Semanas 61 y 62.
  - Ansible básico (Semana 56, Día 1), Patroni y Data Guard se dan por conocidos.

---

## Sección teórica

1. ¿Qué ventaja tiene que un servidor pertenezca a varios grupos?

2. ¿Por qué conviene un inventario separado para cada entorno?

3. ¿Por qué es peligroso un grupo fijo llamado `pg_erp_primario`?

4. ¿Qué hace `--limit` y qué no puede hacer?

5. ¿Dónde pones una variable de un clúster y dónde una excepción de un servidor?

6. ¿Qué ventaja y qué riesgo tiene un inventario dinámico basado en etiquetas?

7. ¿Qué diferencia hay entre el inventario de Ansible y la CMDB?

8. ¿Cómo se representa un servidor con tres bases Oracle?

9. ¿Qué compruebas siempre antes de actuar en producción?

---

## Sección práctica

**Ejercicio 1. Seleccionar servidores.** El grupo `postgresql` contiene `pg_erp` y `pg_crm`:

```text
pg_erp:  db01 (madrid)  db02 (madrid)  db03 (barcelona)
pg_crm:  db11 (madrid)  db12 (barcelona)
```

Existen los grupos `cpd_madrid` y `cpd_barcelona`. Indica qué servidores selecciona:

a) `postgresql:!pg_crm`
b) `pg_erp:&cpd_madrid`
c) `postgresql:&cpd_madrid:!pg_erp`
d) `pg_erp[0]`
e) Un playbook con `hosts: pg_erp`, ejecutado con `--limit pg_crm`
f) Escribe el patrón para todas las bases PostgreSQL de Barcelona.

**Ejercicio 2. Escribir el inventario.** Producción tiene un clúster PostgreSQL de tres nodos, tres etcd, dos HAProxy, un repositorio de copias y dos servidores Oracle.

a) Escríbelo en YAML, con dirección y ubicación en los nodos de PostgreSQL.
b) Escribe el `group_vars` del clúster, con cuatro variables útiles.
c) Escribe el `host_vars` de un servidor con dos bases Oracle.
d) ¿Dónde guardas preproducción?
e) ¿Qué datos no deben aparecer en claro?

**Ejercicio 3. Descubrir el rol.** Hay que reiniciar las réplicas y nunca el primario.

a) Escribe la tarea que consulta la API de Patroni en cada nodo.
b) Escribe la creación de los grupos según el rol.
c) Escribe la cabecera de la *play* que actúa sobre las réplicas.
d) Hay un *failover* entre el descubrimiento y la acción. ¿Qué añades?
e) ¿Cómo obtendrías el rol en Oracle?

**Ejercicio 4. Comprobar antes de ejecutar.**

a) Escribe el comando que muestra el árbol del grupo `pg_erp`.
b) Escribe el que muestra las variables finales de `db03`.
c) Escribe el que muestra los servidores afectados por un playbook con límite.
d) El resultado incluye un servidor inesperado. ¿Qué investigas?
e) Un playbook usa `hosts: all`. ¿Qué objetas?

**Ejercicio 5. Resolver incidencias.**

a) Un servidor nuevo lleva dos meses sin copias porque nadie lo añadió. Propón prevención y detección.
b) En la nube, un servidor de pruebas tiene la etiqueta `Entorno: produccion`. ¿Qué puede ocurrir?
c) La CMDB tiene 82 servidores; Ansible, 78; el descubrimiento, 85. ¿Qué haces?
d) Se quieren grupos automáticos por ubicación, criticidad y versión. ¿Qué usas y qué necesita leer?
e) El inventario se genera desde la CMDB, que hoy no responde. ¿Qué riesgo hay y cómo te preparas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Permite elegir por motor, clúster, sitio, versión o entorno. |
| T2 | Un error en pruebas no alcanza producción; separa valores y permisos. |
| T3 | Deja de ser cierto tras un cambio de rol. |
| T4 | Reduce el alcance del playbook; no lo amplía. |
| T5 | `group_vars` del clúster; `host_vars`, documentada. |
| T6 | Se actualiza solo; una etiqueta incorrecta cambia el alcance. |
| T7 | Conexión y configuración; propietario, servicio y objetivos. |
| T8 | Un host con una lista de bases como variable. |
| T9 | Inventario, servidores afectados y cambios previstos. |
| P1 | a) db01, db02, db03. b) db01, db02. c) db11. d) db01. e) Ninguno. f) `postgresql:&cpd_barcelona`. |
| P2 | a) Grupos por motor, clúster y componente. b) Nombre, versión, *stanza* y criticidad. c) Lista con SID, `ORACLE_HOME` y servicio. d) En otro inventario con sus variables. e) Contraseñas, claves y *tokens*. |
| P3 | a) `uri` a `:8008/patroni` con `register`. b) `group_by` con el valor de `role`. c) Grupo de réplicas y un nodo cada vez. d) Comprobar el rol de nuevo justo antes. e) `DATABASE_ROLE` en `V$DATABASE`. |
| P4 | a) `ansible-inventory --graph pg_erp`. b) `ansible-inventory --host db03...`. c) `ansible-playbook ... --limit ... --list-hosts`. d) Grupos, patrones, etiquetas y fuentes combinadas. e) Alcance excesivo: usar un grupo explícito. |
| P5 | a) Alta obligatoria con inventario y conciliación periódica. b) Recibir cambios de producción o acceder a sus secretos. c) Comparar nombres, explicar cada diferencia y fijar una fuente principal. d) Plugin `constructed`; variables del inventario, incluidas las de `group_vars`. e) No ejecutar con datos vacíos; copia reciente validada y aviso. |
