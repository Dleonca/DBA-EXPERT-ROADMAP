# Actividad práctica — Semana 68, Día 4: Quorum

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S68D4_QUORUM.md`).

## 1. Mayoría y tolerancia

Calcula el quórum y los fallos tolerados con 2, 3, 4, 5 y 7 votantes, y explica la fórmula N = 2f + 1. Explica por qué la intersección de quórums garantiza que no haya dos decisiones contradictorias y por qué dos votantes no toleran ningún fallo.

## 2. Colocación de votantes

Para cada distribución de un clúster etcd de cinco miembros, indica qué ocurre si se pierde cada sitio y si la distribución es aceptable:

a) 5 miembros en un único CPD.
b) 3 en el CPD A y 2 en el CPD B.
c) 2 en A, 2 en B y 1 testigo en un tercer sitio.

Explica por qué ningún dominio de fallo debe tener la mayoría y qué papel tienen los testigos y árbitros.

## 3. Los tres quórums

Distingue el quórum de liderazgo, el de durabilidad y el de pertenencia, y relaciónalos con: etcd para Patroni, `synchronous_standby_names` con `ANY k`, el modo de quórum de Patroni (y su requisito de versión), los discos de votación de Clusterware y el observer de FSFO. Explica qué ocurre si se configura `ANY 2` y solo queda una réplica disponible.

## 4. Pérdida de quórum y fencing

a) Explica qué ocurre en cada sistema cuando se pierde el quórum y por qué es un comportamiento seguro.
b) Explica por qué "el quórum evita el split-brain en la decisión, pero el fencing lo evita en la práctica" y qué mecanismos de fencing usarías.
c) Razona sobre una partición entre dos centros con el testigo accesible solo desde uno de ellos.
d) Diseña las pruebas del quórum y la supervisión de la salud del sistema de quórum.
