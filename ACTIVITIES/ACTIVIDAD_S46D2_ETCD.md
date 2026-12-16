# Actividad práctica — Semana 46, Día 2: Etcd

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S46D2_ETCD.md`).

## 1. Quórum

Calcula el quórum y el número de fallos tolerados para clústeres etcd de 2, 3, 4 y 5 miembros, y explica por qué no se recomiendan números pares. Después, decide cómo repartir los miembros en estos casos y justifica:

a) Un único CPD.
b) Dos CPD, sin tercera ubicación.
c) Dos CPD y un tercer sitio pequeño disponible para un testigo.

## 2. Partición de red y pérdida de quórum

Describe qué ocurre en etcd y en Patroni cuando:

a) Cae el miembro que es líder Raft de etcd.
b) Una partición de red deja al primario de PostgreSQL en el lado minoritario de etcd.
c) Se pierden dos de los tres miembros de etcd.

Explica por qué la degradación del primario sin quórum es un comportamiento seguro aunque cause indisponibilidad.

## 3. Rendimiento y ubicación

Un clúster etcd coubicado con PostgreSQL sufre elecciones Raft frecuentes y renovaciones fallidas de la clave de líder durante los backups nocturnos. Diagnostica la causa (latencia de disco y red, `fsync`) y propone cambios de ubicación y de almacenamiento. Indica qué métricas supervisarías.

## 4. Operación y seguridad

a) Diseña el backup de etcd y explica qué implica restaurarlo desde un snapshot.
b) Describe cómo sustituirías un miembro averiado.
c) Aparece la alarma `NOSPACE`. Explica su efecto y las acciones (compactar, desfragmentar, desactivar la alarma).
d) Diseña la seguridad de etcd (TLS mutuo, RBAC, red) y explica por qué no modificarías manualmente las claves de Patroni.
e) Indica qué versión de la API debe usar Patroni y por qué.
