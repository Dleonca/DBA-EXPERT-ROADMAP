# Actividad práctica — Semana 63, Día 5: Modules

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S63D5_MODULES.md`).

## 1. Módulo estándar de base de datos

Diseña la interfaz y el contenido de un módulo de servicio `postgres-rds` que encapsule los estándares del equipo DBA: variables mínimas, valores seguros no desactivables (cifrado, red privada, protección contra borrado, TLS, retención), recursos incluidos (instancia, parameter group, alarmas, secretos, réplica opcional) y salidas. Explica qué dejarías configurable y qué no, y por qué.

## 2. Capas y anti-patrones

Explica las capas de módulos para una plataforma de bases de datos y analiza estos anti-patrones, proponiendo la alternativa:

a) Un módulo "navaja suiza" con 120 variables que crea cualquier tipo de base.
b) Un módulo que declara sus propios bloques `provider`.
c) Raíces que usan el módulo sin fijar versión.
d) Un único estado gigante para toda la organización.
e) Un módulo público de la comunidad usado directamente con opciones inseguras.

## 3. Evolución y versionado

a) Diseña el versionado y la publicación del módulo (SemVer, CHANGELOG) y la adopción progresiva en las raíces.
b) Una nueva versión del módulo renombra un recurso interno. Explica cómo evitar que las bases existentes se destruyan y por qué ese cambio debe considerarse incompatible.
c) Explica por qué `prevent_destroy` no admite variables y qué implica para el diseño del módulo.
d) Explica qué cambia en las direcciones de los recursos al usar `count` o `for_each` en módulos.

## 4. Pruebas y políticas

a) Diseña las pruebas del módulo en CI (`terraform test`, tflint, Checkov o Trivy).
b) Diseña dos políticas como código sobre los planes (por ejemplo, prohibir bases públicas o sin cifrar) con OPA/Conftest o Sentinel.
c) Explica cómo ofrecerías autoservicio a los equipos de aplicaciones con revisión del equipo DBA.
d) Diseña la interfaz equivalente para Oracle Autonomous Database.
