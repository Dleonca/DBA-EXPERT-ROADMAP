# Actividad práctica — Semana 55, Día 5: Versionado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S55D5_VERSIONADO.md`).

## 1. SemVer en la práctica

La herramienta `dbacheck` está en la versión 2.4.1. Indica la siguiente versión para cada cambio y justifica:

a) Se corrige un error en el cálculo del retraso de réplicas.
b) Se añade una nueva comprobación opcional sin cambiar las existentes.
c) Se cambia el formato de salida JSON del que dependen otros equipos.
d) Se actualiza una dependencia interna sin cambios visibles.

Explica qué es la "interfaz pública" de una herramienta y por qué SemVer depende de definirla. Indica qué esquema usarías para versionar la configuración desplegada.

## 2. Publicar y promover

Describe el proceso de publicar una versión de las herramientas DBA: etiqueta anotada, changelog, construcción única del artefacto y promoción de la misma versión por todos los entornos. Explica por qué nunca se mueve ni se reutiliza una etiqueta y qué problema causa usar `latest` en imágenes o dependencias.

## 3. Compatibilidad esquema–aplicación

Explica la compatibilidad N-1 entre esquema y aplicación, y diseña una comprobación de versión mínima del esquema al arrancar una aplicación o herramienta. Explica cómo expondrías la versión en los programas, los logs, la configuración desplegada y la API, y cómo registrarías los despliegues.

## 4. Ciclo de vida de los motores

Diseña la política de actualizaciones de los motores de la organización: inventario de versiones (cómo lo obtendrías), parches trimestrales de PostgreSQL y RU de Oracle (incluido el paso posterior que requiere Oracle), pasos adicionales que pueden indicar las notas de versión menores de PostgreSQL, extensiones y actualización de versiones mayores antes del fin de soporte. Indica dónde consultarías las fechas de fin de soporte y por qué.
