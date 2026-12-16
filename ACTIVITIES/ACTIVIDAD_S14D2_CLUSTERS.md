# Actividad práctica — Semana 14, Día 2: Clusters

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S14D2_CLUSTERS.md`).

1. **Objetos globales y de cada base.** Clasifica cada objeto como global del clúster o propio de una base de datos, y explica qué consecuencia tiene esa clasificación al copiar o restaurar una sola base:
   - a) Roles y usuarios.
   - b) Tablas y esquemas.
   - c) Tablespaces.
   - d) Extensiones instaladas.
   - e) Las propias bases de datos y sus propiedades.
   - f) El WAL.

2. **¿Bases, esquemas o clústeres?** Para cada escenario, decide si separarías con esquemas dentro de una base, con bases dentro de un clúster o con clústeres distintos, y justifica según lo que comparten las bases de un clúster (memoria, WAL, procesos, configuración, reinicio, copias físicas, replicación):
   - a) Diez clientes de una aplicación SaaS con el mismo modelo de datos y volúmenes pequeños.
   - b) Una aplicación crítica de pagos y una de reportes internos que hoy están en el mismo servidor.
   - c) Una aplicación que necesita otra versión mayor de PostgreSQL.
   - d) Los módulos de ventas e inventario de un ERP que hacen consultas cruzadas constantemente.

3. **Plantillas y configuración por base.** Explica el papel de `template0` y `template1` y qué ocurre por dentro al ejecutar `CREATE DATABASE`. Diseña cómo personalizarías `template1` para que toda base nueva tenga ciertas extensiones y privilegios endurecidos, y explica cuándo usarías `template0` (por ejemplo, para crear una base con otra configuración regional). Describe también qué privilegios iniciales tiene una base nueva y cuáles revocarías.

4. **Operar varios clústeres en un servidor.** Un servidor alojará dos clústeres de la misma versión. Describe cómo los gestionarías en Debian (`postgresql-common`) y en la familia Red Hat (unidades propias), qué tendrías que diferenciar (puerto, directorio de datos, nombre del clúster, memoria) y cómo identificarías los procesos de cada uno con `cluster_name`. Explica qué riesgo de memoria existe si cada clúster se dimensiona como si estuviera solo, y cómo repartirías las conexiones y los parámetros entre bases y roles. Compara brevemente el concepto de clúster con la organización de Oracle (CDB/PDB).
