# Actividad práctica — Semana 70, Día 1: Gestión de incidentes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S70D1_GESTION_DE_INCIDENTES.md`).

## 1. Los primeros 15 minutos

A las 09:12 la aplicación de pagos empieza a devolver errores de "demasiadas conexiones" y el monitoreo muestra la CPU de la base al 100 %. Describe lo que harías en los primeros 15 minutos: declaración del incidente, nombramiento del coordinador, separación de roles (coordinación, diagnóstico, comunicación), canal del incidente, primera comunicación y captura de evidencias. Explica por qué es importante tener reservadas conexiones administrativas.

## 2. Mitigar primero

Para cada acción, indica si es una mitigación segura y reversible, si requiere decisión explícita o si debe evitarse, y justifica:

a) Reiniciar la instancia sin capturar nada.
b) Terminar la sesión que bloquea a cientos de transacciones.
c) Hacer failover a la réplica asíncrona con unos segundos de retraso.
d) Desactivar temporalmente un trabajo batch que satura la base.
e) Borrar archivos de WAL para liberar espacio.

Explica por qué se mitiga antes de buscar la causa raíz y qué evidencias se pierden al reiniciar.

## 3. Disciplina y comunicación

a) Explica la regla de "una acción a la vez, anunciada y registrada" y por qué es importante.
b) Redacta la primera comunicación del incidente para la dirección, sin jerga.
c) Diseña una cronología del incidente con los campos mínimos.
d) Explica cómo se cierra un incidente y qué se hace con los cambios aplicados durante la mitigación.

## 4. Guardias y métricas

a) Diseña una guardia sostenible: avisos accionables, runbooks, accesos de emergencia probados y rotaciones.
b) Redacta una regla de aviso accionable (en palabras) con su runbook asociado.
c) Define MTTD, MTTA, MTTM y MTTR y explica cómo los usarías para mejorar.
d) Explica la relación de la gestión de incidentes con la gestión de problemas y los postmortems, y qué cambia en un incidente de seguridad.
