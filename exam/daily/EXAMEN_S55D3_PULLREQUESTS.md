# Examen diario — Semana 55, Día 3: Pull requests

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 55, Día 3: *Pull requests*), `FUNDAMENTALS/S55D3_PULL_REQUESTS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de revisión y criterio):**
  - Ciclo y contenido de un pull request.
  - Revisión humana e integración continua.
  - Propietarios de código y métodos de integración.
  - Bases de datos efímeras y analizadores.
  - Riesgos operativos de los cambios.
  - Control de cambios, urgencias y seguridad del proceso.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Herramientas de migración y patrón *expand/contract* → Semana 55, Día 4; versiones → Día 5.
  - Despliegue con Ansible → Semana 56; contenedores en profundidad → Semana 57; cambios en línea avanzados → Semana 71.
  - Git y ramas (Semana 55, Días 1 y 2), bloqueos e índices se dan por conocidos.

---

## Sección teórica

1. ¿Qué debe explicar la descripción de un pull request?

2. ¿Qué puede comprobar la automatización y qué necesita una persona?

3. ¿Por qué un cambio de 2.000 líneas suele recibir una peor revisión?

4. ¿Para qué sirve CODEOWNERS?

5. ¿Por qué se aplican las migraciones desde cero y también sobre el esquema actual?

6. ¿Por qué la base de CI debe tener la misma versión mayor que producción?

7. ¿Por qué el proceso de revisión no debe conectarse a producción?

8. ¿Cómo sirve un pull request de evidencia para una auditoría?

9. ¿Qué se hace con un cambio urgente aplicado antes de la revisión?

---

## Sección práctica

**Ejercicio 1. Revisar una migración.** `pedidos` tiene 200 millones de filas y escritura constante en PostgreSQL 17.

```sql
ALTER TABLE pedidos ADD COLUMN canal text NOT NULL DEFAULT 'WEB';
CREATE INDEX idx_pedidos_canal ON pedidos (canal);
UPDATE pedidos SET canal = 'TIENDA' WHERE tienda_id IS NOT NULL;
ALTER TABLE pedidos DROP COLUMN origen;
```

a) ¿La primera línea reescribe la tabla? ¿Qué riesgo queda?
b) Explica el problema del índice y su corrección.
c) Explica dos problemas del `UPDATE`.
d) ¿Qué puede romper la última línea?
e) Escribe tres comentarios de revisión: uno bloqueante, una pregunta y una sugerencia.

**Ejercicio 2. Revisar otros cambios.** Indica qué objetas o preguntas:

a) `host all all 0.0.0.0/0 md5` al principio de `pg_hba.conf`.
b) `max_connections = 1000` y `work_mem = 128MB`.
c) Un script con `rm -rf $DIR/*`, sin modo estricto.
d) La retención de copias baja de 35 a 7 días «para ahorrar espacio».
e) `GRANT DBA TO app_facturas` en Oracle.

**Ejercicio 3. Diseñar la integración continua.** El repositorio tiene Bash, Python, SQL y migraciones.

a) Enumera los controles estáticos y la herramienta de cada uno.
b) Describe el trabajo que aplica las migraciones en PostgreSQL efímero.
c) ¿Qué cambia para Oracle?
d) ¿Qué opción de `psql` evita que un error pase inadvertido?
e) ¿Cómo impides integrar si falla un control?
f) Un pull request externo pide acceso a los secretos. ¿Qué haces?

**Ejercicio 4. Escribir el pull request.** Quieres cambiar `archive_timeout` de 300 a 60 segundos en `pg-erp`.

a) Escribe el título y la descripción: qué, por qué, impacto, prueba, despliegue y vuelta atrás.
b) ¿Requiere reinicio?
c) ¿Qué efecto adverso debes mencionar?
d) ¿Quién debe revisarlo?
e) Elige el método de integración si hay ocho commits de pruebas y correcciones.

**Ejercicio 5. Mejorar el proceso.**

a) Los pull requests esperan nueve días. Propón tres medidas.
b) Un revisor aprueba siempre en un minuto. ¿Qué haces?
c) Una discusión lleva 30 comentarios sobre el estilo. ¿Cómo se evita?
d) Un administrador integra sin revisión «porque tiene permiso». ¿Qué riesgo hay y qué control pones?
e) CI está en verde, pero la migración bloqueó producción diez minutos. ¿Por qué no se detectó y qué añades?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Qué, por qué, prueba, riesgo, despliegue y vuelta atrás. |
| T2 | Sintaxis, estilo y pruebas; intención e impacto real. |
| T3 | Cuesta entenderlo y se aprueba de forma superficial. |
| T4 | Asigna revisores según la ruta. |
| T5 | Descubre errores de orden e incompatibilidades con lo existente. |
| T6 | Cambian la sintaxis y el comportamiento. |
| T7 | Código todavía no aprobado podría dañar o filtrar datos. |
| T8 | Registra cambio, pruebas, aprobación y separación de funciones. |
| T9 | Registrarlo y abrir de inmediato la revisión posterior. |
| P1 | a) No, con valor constante; `ACCESS EXCLUSIVE` puede esperar y bloquear: `lock_timeout`. b) Bloquea escrituras: `CONCURRENTLY`, aparte y sin transacción. c) Masivo: bloqueos, WAL, retraso y filas muertas; por lotes. d) Una aplicación que aún usa `origen`. e) Tipos bien distinguidos y con motivo. |
| P2 | a) Demasiado abierta, primera coincidencia, sin TLS y con `md5`. b) Riesgo de memoria y reinicio; valorar un pool. c) Variable vacía y errores ignorados. d) Afecta a política, recuperación e intrusiones antiguas. e) Privilegio excesivo: conceder solo lo necesario. |
| P3 | a) ShellCheck, ruff, SQLFluff, Squawk y escáner de secretos. b) Crear servicio, esperar, aplicar en orden, probar y eliminar. c) Imagen o PDB de prueba y arranque más lento. d) `ON_ERROR_STOP=1`. e) Protección con controles obligatorios. f) No darlos: ejecutar sin privilegios. |
| P4 | a) Todos los apartados, con el RPO como motivo. b) No: basta recargar. c) Más archivos WAL casi vacíos y más espacio o transferencia. d) Responsable de PostgreSQL o de copias, distinto del autor. e) *Squash*. |
| P5 | a) Cambios pequeños, plazo acordado y reparto. b) Conversación, lista de revisión y rotación. c) Formato y analizador automáticos. d) Pierde control y evidencia: aplicar reglas también a administradores o registrar excepciones. e) CI no tenía carga, tamaño ni transacciones largas: prueba realista, límites y revisión. |
