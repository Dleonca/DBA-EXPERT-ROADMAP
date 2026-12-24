# Examen diario — Semana 57, Día 2: Imágenes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 57, Día 2: *Imágenes*), `FUNDAMENTALS/S57D2_IMAGENES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de construcción y criterio):**
  - Capas, etiquetas y *digests*.
  - Registros y réplica de imágenes.
  - Dockerfile, caché y varias etapas.
  - Imagen oficial de PostgreSQL e imágenes de Oracle.
  - Ordenación de texto y cambio de imagen.
  - Vulnerabilidades, firmas y secretos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Volúmenes → Semana 57, Día 3; redes → Día 4; Compose → Día 5.
  - Kubernetes → Semana 58; `pg_upgrade` en detalle → Semana 64; gestión de secretos → Semana 65.
  - Docker (Semana 57, Día 1), versionado (Semana 55) e índices se dan por conocidos.

---

## Sección teórica

1. ¿Qué es una capa y por qué ahorra espacio?

2. Diferencia `postgres:17`, `postgres:17.2`, `postgres:latest` y un *digest*.

3. ¿Por qué conviene copiar las imágenes externas a un registro interno?

4. ¿Cuándo se ejecutan los scripts de `/docker-entrypoint-initdb.d/`?

5. ¿Por qué una clave borrada en una instrucción posterior del Dockerfile sigue expuesta?

6. ¿Qué ventaja tiene una construcción en varias etapas?

7. ¿Qué riesgo hay al pasar los datos existentes de Debian a Alpine?

8. ¿Qué diferencia hay entre cambiar una versión menor y una mayor de PostgreSQL?

9. ¿Qué dejas en la imagen y qué configuras al ejecutar?

---

## Sección práctica

**Ejercicio 1. Revisar un Dockerfile.**

```dockerfile
FROM postgres:latest
ENV POSTGRES_PASSWORD=Prod2026
COPY . /app
RUN apt-get update
RUN apt-get install -y postgresql-17-pgaudit build-essential
COPY erp_produccion.dump /datos/
USER root
```

a) Encuentra siete problemas.
b) Reescríbelo con la extensión `pgaudit`.
c) Escribe un `.dockerignore` con cuatro entradas útiles.
d) ¿Qué parámetro falta al ejecutar para que `pgaudit` funcione?
e) La imagen ya se publicó con la contraseña. ¿Qué haces?

**Ejercicio 2. Elegir la etiqueta.** Indica qué forma usarías y por qué:

a) Producción.
b) Una prueba de cinco minutos.
c) Un pipeline que debe dar siempre el mismo resultado.
d) Un servicio usa `postgres:17`. Se recrea el contenedor meses después. ¿Qué puede cambiar?
e) Un servicio usa `postgres:latest` con datos de la versión 17. Se publica la 18. ¿Qué ocurre?

**Ejercicio 3. Investigar un índice.** Tras cambiar la imagen base, una búsqueda por `nombre` no encuentra una fila que sí existe.

a) Da la causa probable.
b) Escribe la consulta que compara la versión de ordenación registrada con la actual.
c) ¿Qué riesgo hay para las restricciones únicas?
d) Escribe la corrección, en el orden correcto.
e) ¿Por qué no basta con actualizar la versión registrada?
f) ¿Cómo lo evitas en el futuro?

**Ejercicio 4. Construir y publicar.**

a) Ordena: firmar, construir, publicar, analizar, probar, desplegar.
b) Escribe los comandos de construcción con base actualizada y análisis que se detenga ante fallos graves.
c) Hay una vulnerabilidad crítica sin corrección disponible. ¿Qué haces?
d) Explica qué ventaja tiene desplegar por *digest*.
e) No has cambiado tu Dockerfile en seis meses. ¿Por qué debes reconstruir la imagen?

**Ejercicio 5. Decidir con Oracle y PostgreSQL.**

a) Compara tres orígenes para una imagen de Oracle.
b) Hay que aplicar una actualización de Oracle. ¿Entras en el contenedor o reconstruyes la imagen? ¿Qué puede quedar pendiente en la base?
c) Un compañero elige Alpine para PostgreSQL porque es más pequeño. Responde.
d) Cambias un script de inicialización y reinicias, pero no ocurre nada. Explica.
e) Diseña la etiqueta de una imagen interna con PostgreSQL 17.2 y la tercera revisión de tus extensiones.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambio de archivos inmutable que comparten varias imágenes. |
| T2 | Mayor móvil; menor, reconstruible; la más reciente; contenido exacto. |
| T3 | Disponibilidad, control, análisis y versiones aprobadas. |
| T4 | Solo al crear el clúster, con el directorio vacío. |
| T5 | Permanece en la capa anterior. |
| T6 | El resultado no incluye compiladores. |
| T7 | Cambia la ordenación: índices de texto inconsistentes. |
| T8 | Formato compatible; exige una actualización o migración. |
| T9 | Software y valores comunes; recursos, secretos y datos propios. |
| P1 | a) `latest`, clave, contexto completo, compiladores, datos reales, `apt` separado y sin limpiar, extensión ligada a la 17, sin metadatos. b) Base fijada, una instrucción `RUN`, limpieza y sin secretos. c) `.git`, copias, `.env` y secretos. d) `shared_preload_libraries`. e) Cambiar la clave, retirar la imagen y revisar accesos. |
| P2 | a) Versión exacta y *digest* o etiqueta interna inmutable. b) Versión adecuada, sin datos valiosos. c) *Digest*. d) Versión menor y base. e) No arranca con esos datos. |
| P3 | a) Distinta biblioteca o versión de ordenación. b) `pg_database` y `pg_database_collation_actual_version`. c) Admitir duplicados. d) Reindexar, resolver duplicados y después `REFRESH COLLATION VERSION`. e) Solo quita el aviso; el índice sigue mal. f) Mantener la base o planificar el reindexado; valorar ICU o `builtin`. |
| P4 | a) Construir, analizar, probar, publicar, firmar y desplegar. b) `docker build --pull` y `trivy image --exit-code 1 --severity ...`. c) Evaluar la exposición, mitigar y registrar una excepción con fecha. d) Se ejecuta exactamente lo probado. e) Parches de la base y del motor. |
| P5 | a) Registro de Oracle, construcción propia y comunidad: soporte, control y uso. b) Reconstruir; puede faltar `datapatch` en la base existente. c) Riesgo de ordenación y diferencias; importa más la compatibilidad. d) El directorio ya tenía datos. e) Por ejemplo, `17.2-ext.3`. |
