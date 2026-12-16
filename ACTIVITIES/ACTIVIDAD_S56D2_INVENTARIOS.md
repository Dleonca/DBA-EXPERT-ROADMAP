# Actividad práctica — Semana 56, Día 2: Inventarios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S56D2_INVENTARIOS.md`).

## 1. Diseñar el inventario

Diseña el inventario de producción de una plataforma con: dos clústeres PostgreSQL con Patroni (uno de 3 nodos y otro de 2 más un etcd de 3 nodos), cuatro servidores Oracle con Data Guard (dos primarios y dos standbys) y dos HAProxy, repartidos en dos CPD. Define los grupos por las dimensiones del material (entorno, motor, versión, clúster, función, ubicación, criticidad) y qué variables irían en `group_vars` y `host_vars`.

## 2. Roles dinámicos

Un compañero creó grupos estáticos `pg_primarios` y `pg_replicas`. Tras un failover, un playbook aplica un cambio destinado al primario sobre la antigua réplica. Explica el error de diseño, cómo descubrirías el rol en tiempo de ejecución (por ejemplo, con `group_by`) y qué ganas con ello.

## 3. Comprobar antes de actuar

Antes de una operación en producción, describe cómo verificarías el alcance (`--graph`, `--list-hosts`), qué patrones de selección de hosts usarías para limitarla a un clúster concreto y por qué `hosts: all` es peligroso en inventarios grandes. Diseña una comprobación previa que aborte si el número de hosts no coincide con lo esperado.

## 4. Fuentes y seguridad

a) Compara inventarios estáticos y dinámicos (por ejemplo, desde AWS o una CMDB) y explica de qué dependen los dinámicos.
b) Explica cómo derivarías grupos con el plugin `constructed` y por qué importa el orden alfabético de procesamiento.
c) Explica cómo representarías un host con varias instancias de base de datos.
d) Explica cómo conciliarías el inventario de Ansible con el inventario DBA o la CMDB y cómo protegerías el inventario (secretos, acceso).
