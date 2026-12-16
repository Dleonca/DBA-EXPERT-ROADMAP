# Actividad práctica — Semana 69, Día 3: Extensiones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S69D3_EXTENSIONES.md`).

## 1. Disponible, instalada y cargada

Explica la diferencia entre una extensión disponible, instalada y cargada, y qué componentes tiene una extensión. Para cada extensión, indica si requiere `shared_preload_libraries` (y reinicio) y qué aporta al DBA: `pg_stat_statements`, `amcheck`, `pgaudit`, `auto_explain`, `postgres_fdw`, `pg_partman`.

## 2. Gobierno de extensiones

Diseña el catálogo aprobado de extensiones de la organización: campos (fuente, versión, licencia, mantenimiento, responsable), criterios de aprobación, instalación de paquetes en todos los nodos, esquemas dedicados con privilegios mínimos y gestión de `shared_preload_libraries` como configuración versionada. Explica por qué las extensiones son por base de datos y los paquetes por servidor.

## 3. Ciclo de vida y actualizaciones

a) Tras actualizar el paquete de una extensión en el servidor, la versión instalada en la base sigue siendo la antigua. Explica por qué y cómo la actualizarías.
b) Diseña un inventario de versiones instaladas frente a disponibles.
c) Diseña la comprobación previa de extensiones antes de una actualización mayor o de una migración a un servicio gestionado.
d) Explica qué ocurre con `DROP EXTENSION ... CASCADE`.

## 4. Riesgos y extensibilidad

a) Explica los riesgos de seguridad y estabilidad del código nativo (un fallo en C puede reiniciar todos los procesos), de las extensiones *trusted* y de los lenguajes *untrusted*.
b) Explica qué son los hooks y por qué importa el orden de precarga.
c) Diseña una extensión propia de administración y explica qué ventajas tiene empaquetar herramientas como extensión versionada.
d) Compara la extensibilidad de PostgreSQL con la de Oracle según el material.
