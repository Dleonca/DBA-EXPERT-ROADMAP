# Actividad práctica — Semana 13, Día 5: Repaso general

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S13D5_REPASO_GENERAL.md`) y en los temas de los meses 1 a 3 que resume.

1. **Mapa conceptual de la etapa.** Dibuja un mapa conceptual que conecte los temas de los tres primeros meses alrededor de cinco ejes: concurrencia, durabilidad y recuperabilidad, rendimiento, seguridad y operación. Para cada eje, incluye al menos tres conceptos de semanas distintas (por ejemplo, MVCC, WAL/redo, estadísticas, permisos del sistema operativo, `systemd`) y escribe en cada conexión una frase que explique la relación. Marca con un color distinto los puntos donde PostgreSQL y Oracle se comportan de forma diferente.

2. **Las diferencias que más importan.** Elige seis diferencias entre PostgreSQL y Oracle de las que resume el material (por ejemplo, DDL transaccional, comportamiento ante un error en la transacción, undo frente a versiones en la tabla, `SERIALIZABLE`, cadena vacía y NULL, paquetes). Para cada una, describe un error concreto que cometería un DBA o desarrollador que conoce bien un motor y empieza a trabajar con el otro, y cómo lo evitaría.

3. **Diagnóstico de incidentes integrados.** Para cada incidente, describe tu hipótesis inicial, las evidencias que reunirías (en el sistema operativo, la red y la base), las capas implicadas y la acción correctiva y preventiva. No resuelvas solo el síntoma:
   - a) "La pantalla de facturación tarda 10 segundos desde el despliegue de anoche."
   - b) "El nuevo microservicio no puede conectarse a Oracle desde la red de contenedores."
   - c) "Aparecieron reservas duplicadas de la misma habitación."
   - d) "El disco del WAL de PostgreSQL se llena cada fin de mes."
   - e) "Un usuario de reportes modificó datos que no debía."

4. **Principios y autoevaluación.** El material enumera principios que se repiten en toda la etapa y errores frecuentes con su origen. Elige los cinco principios que consideres más importantes para un DBA en producción y, para cada uno, escribe un caso real o plausible en el que ignorarlo provocaría un incidente. Por último, identifica los tres temas de los meses 1 a 3 en los que te sientes menos seguro y propone cómo los reforzarías antes de continuar.
