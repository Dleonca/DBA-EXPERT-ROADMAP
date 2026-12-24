# Examen diario — Semana 46, Día 2: Etcd

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 46, Día 2: *Etcd*), `FUNDAMENTALS/S46D2_ETCD.md`.
- **Motores involucrados:** PostgreSQL gestionado con Patroni; etcd como almacén distribuido.
- **Temas incluidos (nivel de diseño y operación):**
  - Consenso y Raft: papeles, términos, elección y replicación.
  - Quórum y tolerancia a fallos.
  - *Leases* y transacciones condicionales.
  - Particiones de red y ubicación de los miembros.
  - Sensibilidad al disco y a la red.
  - Mantenimiento, copias, sustitución de miembros y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - HAProxy → Semana 46, Día 3; secuencia de *failover* → Día 4; modo *failsafe* y *split-brain* → Día 5.
  - etcd dentro de Kubernetes → Semana 58; sistemas distribuidos → Semana 67.
  - Patroni (Semana 46, Día 1) se da por conocido.

---

## Sección teórica

1. ¿Qué dos propiedades busca el consenso?

2. Diferencia el líder Raft y el líder de Patroni.

3. ¿Cuándo se considera confirmada una escritura en etcd?

4. ¿Cómo se elige un nuevo líder Raft?

5. ¿Por qué se usan números impares de miembros?

6. ¿Qué es un *lease* y cómo lo usa Patroni?

7. ¿Por qué dos réplicas que compiten a la vez no pueden obtener ambas la clave?

8. ¿Por qué un miembro aislado en minoría deja de atender lecturas linealizables, y por qué es correcto?

9. ¿Por qué un disco lento en etcd puede provocar un cambio de primario en PostgreSQL?

---

## Sección práctica

**Ejercicio 1. Calcular el quórum.**

a) Completa quórum y fallos tolerados para 1, 2, 3, 4 y 5 miembros.
b) ¿Por qué pasar de 3 a 4 no mejora la tolerancia?
c) ¿Por qué dos miembros son peor opción que uno?
d) Con tres miembros y uno averiado, ¿cuántos fallos más se toleran?
e) ¿Qué coste tiene pasar a siete?

**Ejercicio 2. Analizar la ubicación.** Indica qué ocurre si cae el centro A:

a) Tres miembros en A.
b) Dos en A y uno en B.
c) Uno en A, uno en B y uno en C.
d) Dos en A, dos en B y uno en C.
e) La empresa solo tiene dos centros y exige cambio automático. ¿Qué le falta y cómo de grande debe ser?

**Ejercicio 3. Interpretar el estado.**

```text
| ENDPOINT  | DB SIZE | IS LEADER | RAFT TERM | RAFT INDEX |
| etcd1     |  2.1 MB |      true |       214 |     982311 |
| etcd2     |  2.1 MB |     false |       214 |     982311 |
| etcd3     |  2.1 MB |     false |       214 |     979004 |
```

Ayer el término era 14. En el registro aparece `slow fdatasync`.

a) ¿Qué indica el aumento del término?
b) ¿Qué indica el índice de `etcd3`?
c) ¿Hay quórum?
d) etcd comparte disco con PostgreSQL. ¿Qué relación tiene y qué propones?
e) ¿Qué síntomas buscas en Patroni?

**Ejercicio 4. Resolver averías.**

a) Se pierde el disco de `etcd3`. Ordena y escribe los pasos.
b) ¿Qué tolerancia hay durante la sustitución?
c) Caen `etcd2` y `etcd3` a la vez. ¿Qué hace el primario PostgreSQL?
d) No se pueden recuperar. ¿Qué dos vías hay para reconstruir etcd y qué precaución exige Patroni?
e) etcd rechaza escrituras con una alarma `NOSPACE`. ¿Qué causa tiene y cómo se corrige?

**Ejercicio 5. Operar con seguridad.**

a) Un compañero borra la clave `leader` "para forzar un cambio". Explica qué puede ocurrir y qué debería hacer.
b) ¿Qué diferencia hay entre los puertos 2379 y 2380, y quién debe acceder a cada uno?
c) Patroni no ve las claves que muestra una herramienta antigua. ¿Qué versión de la API sospechas?
d) Escribe la copia de etcd y su verificación.
e) Propón cuatro tareas de mantenimiento con su motivo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Todos deciden lo mismo y se avanza mientras haya mayoría. |
| T2 | Coordina etcd; es el primario PostgreSQL. Son elecciones distintas. |
| T3 | Cuando la mayoría la ha guardado en disco. |
| T4 | Sin latidos, un seguidor aumenta el término, pide votos y gana con mayoría. |
| T5 | Uno más par no aumenta los fallos tolerados. |
| T6 | Permiso con caducidad; la clave de líder desaparece si no se renueva. |
| T7 | La creación es condicional y atómica. |
| T8 | Podría dar datos antiguos y causar una mala decisión. |
| T9 | Retrasa la confirmación, provoca elecciones y puede impedir renovar la clave. |
| P1 | a) 1-0, 2-0, 2-1, 3-1 y 3-2. b) El quórum también sube. c) Exige ambos: el doble de puntos de fallo. d) Ninguno. e) Más latencia y complejidad. |
| P2 | a) Sin quórum. b) B queda en minoría: sin cambio automático. c) Quedan dos: continúa. d) Quedan tres de cinco: continúa. e) Una tercera ubicación con un testigo pequeño. |
| P3 | a) Muchas elecciones: inestabilidad. b) Está atrasado. c) Sí. d) La carga retrasa el guardado: disco dedicado o servidores separados. e) Fallos al renovar, degradaciones y cambios de líder. |
| P4 | a) `member remove`, `member add`, directorio vacío, estado `existing` y arrancar. b) Ningún fallo adicional. c) No renueva y se degrada: no hay primario. d) Restaurar una copia o crear uno vacío donde se registren los agentes; evitar inicializar de nuevo PostgreSQL. e) Cuota superada: compactar, desfragmentar, desactivar la alarma y vigilar. |
| P5 | a) Elección e interrupción inesperadas: usar `patronictl switchover`. b) Clientes y miembros; restringir cada uno. c) API v2 frente a v3, con datos separados. d) `etcdctl snapshot save` y `etcdutl snapshot status`. e) Compactar, desfragmentar uno a uno, copias, cuota, versiones o certificados. |
