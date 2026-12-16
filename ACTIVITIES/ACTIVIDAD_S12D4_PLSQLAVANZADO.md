# Actividad práctica — Semana 12, Día 4: PL/SQL avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S12D4_PLSQL_AVANZADO.md`).

1. **Elegir la capacidad adecuada.** Para cada necesidad de una empresa de logística en Oracle, decide qué capacidad avanzada usarías (`DBMS_SCHEDULER`, Advanced Queuing / Transactional Event Queues, `DBMS_PIPE` / `DBMS_ALERT`, ACL de red, redefinición basada en ediciones, JSON en PL/SQL, LOB) y justifica:
   - a) Ejecutar cada noche un proceso de cierre con dependencias, reintentos e historial de ejecución.
   - b) Publicar el evento "envío despachado" para que otro sistema lo consuma solo si la transacción se confirma.
   - c) Llamar desde PL/SQL a un servicio web de seguimiento de paquetes.
   - d) Desplegar una nueva versión de 40 paquetes sin interrumpir a los usuarios conectados.
   - e) Recibir y procesar documentos JSON de varios megabytes con el detalle de cada envío.

2. **Parámetros, compilación y llamadas desde SQL.** Una API recibe y devuelve colecciones de 100 000 elementos como parámetros `IN OUT` y es lenta. Explica el costo de la copia de parámetros, qué hace `NOCOPY` y qué riesgo introduce si el procedimiento falla a mitad. Explica también qué hace el optimizador del compilador de PL/SQL según su nivel, y cómo reducirías el costo de una función PL/SQL llamada desde SQL con `PRAGMA UDF` o una función en la cláusula `WITH`.

3. **Memoria y diagnóstico.** Un proceso PL/SQL consume cada vez más PGA hasta fallar. Describe qué estructuras del material pueden hacer crecer la memoria (colecciones grandes, LOB temporales no liberados, variables de paquete) y cómo lo diagnosticarías desde las vistas del diccionario. Después, ante un proceso lento, describe cómo usarías el perfilador jerárquico, PL/Scope y la pila de llamadas para localizar el problema.

4. **Seguridad y despliegue.** Analiza y propone acción:
   - a) Explica qué riesgos de seguridad tienen `UTL_HTTP`, `DBMS_PIPE` y el planificador si se conceden sin control, y cómo los limitarías.
   - b) Describe un procedimiento de despliegue de código PL/SQL en producción que reduzca las invalidaciones y los errores de estado de paquete.
   - c) Explica cómo funciona el paso de sesiones de una edición a otra en EBR y qué papel tienen las vistas de edición.
   - d) Diseña una prueba unitaria con utPLSQL para el proceso de cierre del punto 1-a.
