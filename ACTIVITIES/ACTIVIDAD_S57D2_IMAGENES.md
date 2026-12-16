# Actividad práctica — Semana 57, Día 2: Imágenes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S57D2_IMAGENES.md`).

## 1. Etiquetas y digests

Para cada referencia de imagen, explica qué riesgo tiene y cuál usarías en producción de laboratorio y en CI:

a) `postgres:latest`
b) `postgres:17`
c) `postgres:17.4-bookworm`
d) `postgres@sha256:...` (digest)

Explica por qué solo el digest garantiza el contenido y qué problema causan los límites de descarga de Docker Hub sin un registro espejo.

## 2. Collation y variantes

Un equipo cambió la imagen de su PostgreSQL de la variante Debian a la variante Alpine reutilizando el mismo volumen de datos, y ahora algunas consultas con índices sobre texto devuelven resultados incorrectos. Explica la causa (glibc frente a musl, ordenación), cómo lo detectarías y qué deberías haber hecho. Explica también por qué cambiar la etiqueta de la versión mayor no actualiza el directorio de datos.

## 3. Imagen interna del equipo

Diseña una imagen interna de PostgreSQL con extensiones y certificados de la CA corporativa: imagen base, construcción multietapa para una extensión compilada, buenas prácticas de Dockerfile, qué configuración va en la imagen y qué en tiempo de ejecución, y qué no debe incluirse nunca. Explica por qué las capas y el historial exponen todo lo copiado.

## 4. Cadena de suministro

Diseña el pipeline de la imagen: construcción, escaneo de vulnerabilidades, SBOM, firma, publicación en un registro interno y reconstrucción periódica. Explica qué ocurre con los scripts de `/docker-entrypoint-initdb.d/` si el directorio de datos ya existe, y qué particularidades tiene construir imágenes de Oracle Database.
