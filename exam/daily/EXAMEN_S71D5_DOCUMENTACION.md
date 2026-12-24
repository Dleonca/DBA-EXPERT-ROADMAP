# Examen diario — Semana 71, Día 5: Documentación

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 71, Día 5: *Documentación*), `FUNDAMENTALS/S71D5_DOCUMENTACION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y mantenimiento):**
  - Tipos de documento y audiencias.
  - Documentación como código y generada.
  - Registros de decisión (ADR).
  - Fichas de servicio, inventario y diccionario de datos.
  - Comentarios en el catálogo.
  - Revisión, seguridad e indicadores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Gestión operativa → Semana 71, Día 6 (no se evalúa).
  - Auditorías, cumplimiento y protección de datos → Semana 72.
  - Git, runbooks (Semana 52), automatización (Semana 56), gestión de secretos (Semana 65), postmortems (Semana 70) y cambios, SLO, capacidad y costos (Semana 71, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre tutorial, guía práctica, referencia y explicación?

2. ¿Por qué un documento necesita propietario y fecha de revisión?

3. ¿Qué conviene generar de forma automática y qué debe escribir una persona?

4. ¿Para qué sirve un ADR?

5. ¿Qué ventajas tiene guardar la documentación en un repositorio?

6. ¿Por qué un documento incorrecto puede ser peor que ninguno?

7. ¿Para qué sirven los comentarios en tablas y columnas?

8. ¿Por qué un cambio no está terminado hasta actualizar su documentación?

9. ¿Por qué debe haber una copia de los runbooks fuera de la plataforma?

---

## Sección práctica

**Ejercicio 1. Elegir el documento.** Indica qué documento usas y para quién:

a) Saber qué hacer ante la alerta «WAL lleno»
b) Entender por qué hay tres nodos en tres zonas
c) Conocer el dueño y el RTO de una base
d) Saber qué significa la columna `estado`
e) Aprender a pedir una réplica de lectura
f) Ver todas las bases y sus versiones

**Ejercicio 2. Escribir un ADR.** El equipo cambia de copias con `pg_dump` a backups físicos con archivado continuo de WAL. La base ocupa 3 TB y el RPO exigido es de 5 minutos.

a) Escribe título, estado y contexto.
b) Escribe la decisión.
c) Escribe dos alternativas y por qué se descartan.
d) Escribe consecuencias positivas y negativas.
e) Un año después se cambia la decisión. ¿Borras el documento?

**Ejercicio 3. Documentar el esquema.** Tabla `ventas.clientes (cliente_id, email, alta)`.

a) Escribe el comentario de la tabla, con su propietario.
b) Escribe el comentario de `email` e indica que es un dato personal.
c) Escribe una consulta para sacar columnas, tipos y comentarios en PostgreSQL.
d) Nombra las dos vistas que usarías en Oracle.
e) ¿Cómo evitas que las tablas nuevas lleguen sin comentarios?

**Ejercicio 4. Crear una ficha de servicio.** Base de pagos con PostgreSQL, tres nodos, backups diarios y guardia permanente.

a) Escribe la ficha con al menos diez campos. Inventa los datos que falten y márcalos como ejemplo.
b) ¿Qué campos puedes generar de forma automática?
c) ¿Desde dónde la enlazas para encontrarla durante un incidente?
d) ¿Qué datos no debes poner nunca?
e) ¿Quién la revisa y cuándo?

**Ejercicio 5. Mejorar la situación.**

a) Hay información en correos, chats y carpetas personales. Escribe un plan con cuatro pasos.
b) Un runbook falló durante un incidente porque el nombre del servidor había cambiado. ¿Qué haces ahora y qué haces para que no se repita?
c) El inventario se mantiene a mano y tiene 20 bases menos de las reales. ¿Qué propones?
d) Alguien puso una contraseña en una página interna. Escribe los pasos.
e) Hay 50 alertas críticas y 32 tienen runbook. Calcula la cobertura y elige por dónde empezar.
f) El equipo dice que no tiene tiempo para documentar. ¿Qué respondes?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Aprender; hacer; consultar; comprender. |
| T2 | Alguien responde y se ve si está anticuado. |
| T3 | Inventario y esquemas; motivos, decisiones y significado. |
| T4 | Guardar qué se decidió, por qué y con qué efectos. |
| T5 | Historial, revisión y cambios junto al código. |
| T6 | Lleva a actuar mal con confianza. |
| T7 | Dan significado y viajan con el esquema. |
| T8 | Si no, deja de reflejar la realidad. |
| T9 | Puede caer junto con el sistema que se quiere recuperar. |
| P1 | a) Runbook, guardia. b) ADR o arquitectura. c) Ficha de servicio. d) Diccionario. e) Guía práctica, desarrollo. f) Inventario. |
| P2 | a) Tamaño, RPO y límite del método actual. b) Backup físico con WAL, concreto. c) Motivos ligados a RPO, RTO o coste. d) Mejor recuperación; más espacio y operación. e) No: marcar como sustituido y enlazar el nuevo. |
| P3 | a) `COMMENT ON TABLE`. b) `COMMENT ON COLUMN` con marca clara. c) Catálogo con `col_description` o equivalente. d) `ALL_TAB_COLUMNS` y `ALL_COL_COMMENTS`, o variantes `DBA_`. e) Comprobación automática y revisión de migraciones. |
| P4 | a) Dueño, criticidad, versión, SLO, RPO, RTO, backups, dependencias, contactos y runbooks, con datos de ejemplo marcados. b) Versión, nodos, tamaño y backups. c) Alertas, paneles y tickets. d) Contraseñas, claves y datos personales reales. e) Propietario; periodicidad y tras cambios o uso. |
| P5 | a) Elegir lugar, inventariar, mover lo crítico y retirar duplicados. b) Corregir; revisar tras cambios y probar en simulacros. c) Generarlo desde fuentes reales y comparar. d) Cambiar la contraseña, retirarla, revisar historial y accesos, y usar gestor. e) 64 %; por impacto y frecuencia. f) Empezar poco, incluirlo en el trabajo y mostrar el tiempo que ahorra. |
