# Examen diario — Semana 56, Día 4: Variables

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 56, Día 4: *Variables*), `FUNDAMENTALS/S56D4_VARIABLES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y diseño):**
  - Tipos y lugares de definición.
  - *Facts* y variables mágicas.
  - Precedencia y convenciones.
  - Filtros, cálculos y fusión de diccionarios.
  - Ansible Vault y gestores de secretos.
  - Validación y prevención de fugas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño y prueba de roles → Semana 56, Día 5.
  - Secretos en Kubernetes → Semana 58; IAM y nubes → Semanas 61 y 62; seguridad avanzada → Semanas 65 y 72.
  - Ansible, inventarios y playbooks (Semana 56, Días 1 a 3), memoria de PostgreSQL y de Oracle se dan por conocidos.

---

## Sección teórica

1. ¿Por qué debe entrecomillarse `pg_version: 17.10`?

2. ¿Qué diferencia hay entre `defaults/main.yml` y `vars/main.yml` de un rol?

3. ¿Qué gana siempre y por qué no debe usarse para la configuración permanente?

4. ¿Qué son los *facts* y qué ventaja tienen para dimensionar la memoria?

5. ¿Para qué sirven `groups` y `hostvars`?

6. ¿Qué diferencia hay entre `default` y `mandatory`?

7. ¿Qué protege Ansible Vault y qué deja de proteger cuando se ejecuta el playbook?

8. ¿Qué ventaja tiene un gestor de secretos externo?

9. ¿Por qué se usa el prefijo `vault_` y una variable en claro que lo referencia?

---

## Sección práctica

**Ejercicio 1. Resolver la precedencia.** `pg_max_connections` está definida así en el inventario de producción:

```text
defaults del rol                 100
group_vars/all                   200
group_vars/postgresql            300
group_vars/pg_erp                400
host_vars/db03                   250
```

`db01` y `db03` están en `pg_erp`; `db11`, en `pg_crm`. Ambos grupos son hijos de `postgresql`.

a) Valor en `db01`.
b) Valor en `db03`.
c) Valor en `db11`.
d) Se añade `-e pg_max_connections=500`. ¿Qué valores quedan?
e) Sin `-e`, alguien define 150 en `vars/main.yml` del rol. ¿Qué ocurre?
f) Escribe el comando para comprobar el valor efectivo de `db03`.

**Ejercicio 2. Calcular con *facts*.** Un servidor tiene `memtotal_mb: 65536` y 16 CPU.

a) Escribe la expresión de `shared_buffers` como el 25 % y calcula el resultado.
b) Escribe la de `effective_cache_size` como el 70 % y calcula el resultado.
c) ¿Por qué se usa `| int`?
d) El servidor aloja además otra base. ¿Qué haces con el cálculo?
e) `gather_facts` está desactivado. ¿Qué ocurre?

**Ejercicio 3. Combinar parámetros.**

```yaml
pg_parametros_base:   {work_mem: 16MB, log_min_duration_statement: 1000, max_wal_senders: 10}
pg_parametros:        {work_mem: 64MB, max_connections: 400}
```

a) Escribe la fusión y su resultado.
b) ¿Qué ocurre si inviertes el orden?
c) ¿Qué ventaja tiene frente a copiar todos los parámetros en cada clúster?
d) Escribe un bucle Jinja2 que genere las reglas de replicación para todos los nodos de `pg_erp`.
e) Se añade un nodo al inventario. ¿Qué archivos cambian y en qué servidores hay que ejecutar?

**Ejercicio 4. Proteger secretos.**

```yaml
# group_vars/pg_erp.yml
replicador_password: Rep2026!
```

```yaml
- name: Usuario de replicación
  community.postgresql.postgresql_user:
    name: replicador
    password: "{{ replicador_password }}"
```

a) Encuentra tres problemas.
b) Reorganiza los archivos con Vault.
c) Corrige la tarea.
d) La clave ya se publicó en Git. ¿Qué haces primero?
e) Un compañero propone pasarla con `-e`. ¿Por qué no?
f) `patroni.yml` contiene la clave en el servidor. ¿Con qué permisos se despliega?

**Ejercicio 5. Validar y modelar.**

a) Escribe un `assert` para: versión 16 o 17, conexiones entre 20 y 2.000 y nombre de clúster válido.
b) Escribe la lista de dos bases Oracle con SID, SGA, PGA y servicios.
c) Escribe el bucle que las recorre y muestra solo el SID.
d) `pg_ssl: no` llega como booleano y la plantilla escribe `ssl = False`. ¿Qué ocurre y cómo lo controlas?
e) Una variable obligatoria falta en un clúster. ¿Prefieres un valor por defecto o un error? Justifica.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Como número se convierte en 17.1. |
| T2 | Personalizable, prioridad baja; interna, por encima del inventario. |
| T3 | `-e`: oculta un valor que no está en el repositorio. |
| T4 | Datos reales de cada servidor: el cálculo se adapta. |
| T5 | Conocer otros hosts y sus variables. |
| T6 | Usa una alternativa; exige que exista. |
| T7 | El archivo guardado; no la salida ni los archivos desplegados. |
| T8 | Rotación, auditoría y acceso central. |
| T9 | Se sabe qué secretos existen sin ver el valor. |
| P1 | a) 400. b) 250. c) 300. d) 500 en todos. e) 150 en todos: supera al inventario. f) `ansible-inventory --host db03` o `ansible db03 -m debug -a "var=..."`; el primero no incluye los valores del rol. |
| P2 | a) 16.384 MB. b) 45.875 MB. c) Convierte texto o decimales en enteros. d) Valor propio en el inventario, teniendo en cuenta toda la memoria usada. e) No existen los datos y falla, salvo caché o recogida expresa. |
| P3 | a) `base` con `combine(pg_parametros)`; `work_mem` 64 MB y el resto de ambos. b) `work_mem` vuelve a 16 MB. c) Solo se ven las diferencias y hay una base común. d) Recorrer `groups['pg_erp']` y usar `ansible_host` de `hostvars`. e) La configuración de acceso de todos los nodos, no solo del nuevo. |
| P4 | a) Clave en claro, sin `no_log` y versionada. b) `vault.yml` cifrado y referencia en `main.yml`. c) `no_log: true` y privilegios adecuados. d) Cambiarla. e) Queda en historial, procesos y registros. f) `0600` y propietario `postgres`. |
| P5 | a) Lista de versiones, comparación con `int` y patrón. b) Lista de diccionarios. c) `loop` y `loop_control.label`. d) PostgreSQL acepta `false`, pero conviene un formato explícito como `on` u `off` y validarlo. e) Error si una suposición es peligrosa; valor por defecto si es seguro. |
