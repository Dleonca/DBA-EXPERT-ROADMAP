# Actividad práctica — Semana 54, Día 5: API de administración

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S54D5_API_DE_ADMINISTRACION.md`).

## 1. Consumir API existentes

Diseña un cliente para la API REST de Patroni y otro para la Database API de ORDS: verificación TLS, autenticación, tiempos máximos, reintentos (solo en qué métodos) y gestión de credenciales. Explica por qué no reintentarías automáticamente un `POST` de switchover y qué ocurre si se desactiva la verificación TLS "para que funcione".

## 2. Diseñar una API DBA propia

El equipo quiere una API interna que ofrezca: consultar el estado de las bases (lectura), lanzar un `VACUUM` en una tabla (acción) y crear usuarios de solo lectura en entornos de desarrollo (acción). Diseña los endpoints siguiendo los principios REST y la seguridad de los métodos, y explica:

- Por qué las lecturas se sirven desde el repositorio DBA.
- Por qué las acciones deben ser asíncronas, idempotentes y con bloqueo por recurso.
- Cómo autorizarías por rol y entorno, y qué auditarías.

## 3. Operaciones largas y conflictos

Un usuario lanza a la vez dos peticiones de `VACUUM` sobre la misma tabla y una tercera de reindexación. Explica cómo responderías a cada petición, cómo se consulta el estado de una operación asíncrona y qué devuelve la API ante un conflicto. Explica también por qué una operación larga no debe ejecutarse dentro de la petición HTTP.

## 4. Riesgos y operación

a) Enumera los requisitos de seguridad de una API de administración (red, TLS, autenticación, validación, errores sin detalles internos).
b) Explica cómo versionarías y documentarías la API (OpenAPI) y qué observabilidad añadirías.
c) Explica por qué los runbooks deben poder ejecutarse sin la API y cómo reutilizarías los runbooks como código dentro de ella.
d) Explica qué riesgo supone que los endpoints de Patroni u ORDS cambien entre versiones y cómo lo mitigarías.
