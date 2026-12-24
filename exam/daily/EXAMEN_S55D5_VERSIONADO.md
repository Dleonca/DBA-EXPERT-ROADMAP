# Examen diario — Semana 55, Día 5: Versionado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 55, Día 5: *Versionado*), `FUNDAMENTALS/S55D5_VERSIONADO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de control y trazabilidad):**
  - Versionado semántico y por fecha.
  - Etiquetas, registro de cambios y artefactos.
  - Promoción de una misma versión.
  - Dependencias fijas y registro de despliegues.
  - Compatibilidad entre esquema y aplicación.
  - Versiones, soporte y parches de los motores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Repositorio DBA → Semana 55, Día 6 (no se evalúa).
  - Ansible → Semana 56; imágenes de contenedor en detalle → Semana 57; procedimientos de actualización mayor → Semana 64.
  - Git, ramas, pull requests y migraciones (Semana 55, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué comunica cada número de una versión `MAYOR.MENOR.PARCHE`?

2. ¿Cuándo prefieres una versión por fecha?

3. ¿Por qué se usan etiquetas anotadas y no se mueven?

4. ¿Qué significa «construir una vez, desplegar muchas»?

5. ¿Por qué se fijan las dependencias y qué riesgo tiene `latest`?

6. ¿Para qué sirve registrar los despliegues si ya existe Git?

7. ¿Por qué el esquema nuevo debe funcionar con la aplicación anterior?

8. ¿Qué diferencia hay entre una versión mayor y una menor de PostgreSQL?

9. ¿Qué es un Release Update de Oracle y cómo se comprueba cuál está aplicado?

---

## Sección práctica

**Ejercicio 1. Calcular versiones.** La versión actual es `2.7.1`. Para cada cambio, considerado por separado, da la siguiente:

a) Se corrige el tratamiento de un retraso nulo.
b) Se añade una opción opcional para Oracle.
c) Cambia el formato JSON de salida y los clientes deben adaptarse.
d) Se corrige un error y se añade un reporte.
e) Se publica una versión candidata del cambio incompatible.
f) Escribe un mensaje de commit convencional para a), b) y c).

**Ejercicio 2. Publicar.** Vas a publicar `dba-tools 2.8.0`.

a) Escribe los comandos para crear y enviar la etiqueta.
b) Escribe el registro de cambios con tres apartados.
c) ¿Qué genera el proceso automático y cómo compruebas su integridad?
d) Descubres un error una hora después. Un compañero propone mover la etiqueta. ¿Qué haces?
e) ¿Cómo sabe el equipo qué versión escribió un log?

**Ejercicio 3. Analizar un despliegue.**

```text
desarrollo     2.8.0   construido desde main el 10-12
preproducción  2.8.0   construido desde main el 12-12
producción     2.8.0   construido desde main el 15-12
requirements.txt: psycopg[binary]
```

a) ¿Son iguales los tres despliegues? Justifica.
b) Encuentra dos defectos más.
c) Diseña el flujo correcto.
d) Define los campos del registro de despliegues.
e) El 12 de diciembre a las 03:00 hubo un fallo. ¿Qué consultas para saber qué versión estaba activa?

**Ejercicio 4. Mantener la compatibilidad.** El esquema se actualiza antes que la aplicación.

a) La versión 5 de la aplicación necesita una columna nueva. ¿Cómo comprueba que existe la migración?
b) ¿Qué ocurre si la migración borra una columna que usa la versión 4?
c) ¿En qué despliegue se borra?
d) Hay que volver de la versión 5 a la 4. ¿Qué condición evita revertir el esquema?
e) ¿Por qué comparar las versiones `2026.9.1` y `2026.12.1` como texto da un resultado erróneo?

**Ejercicio 5. Gestionar los motores.**

```text
pg-erp   PostgreSQL 17.2
pg-crm   PostgreSQL 13.18
pg-bi    PostgreSQL 16.4, pendiente 16.6
ORCL     Oracle 19.25.0.0.0
```

a) Interpreta cada número de versión.
b) Ordena las acciones por urgencia y justifícalas; indica qué fecha debes verificar en una fuente oficial.
c) Escribe las consultas para obtener la versión y las extensiones de PostgreSQL.
d) Escribe las consultas equivalentes de Oracle, incluidos los parches SQL.
e) Describe una actualización menor con réplica y poca interrupción.
f) ¿Por qué no se puede pasar de PostgreSQL 13 a 17 cambiando solo los binarios?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Incompatible; función compatible; corrección compatible. |
| T2 | Configuración, migraciones o publicaciones periódicas. |
| T3 | Guardan autor, fecha y mensaje; una versión siempre debe ser el mismo contenido. |
| T4 | El artefacto probado es exactamente el que llega a producción. |
| T5 | Resultado repetible; puede cambiar sin aviso. |
| T6 | Git no dice qué estaba instalado, dónde ni desde cuándo. |
| T7 | Durante el despliegue conviven y puede haber vuelta atrás. |
| T8 | Funciones y formato interno nuevos; solo correcciones con el mismo formato. |
| T9 | Conjunto trimestral de correcciones; `VERSION_FULL`, `DBA_REGISTRY_SQLPATCH` y OPatch. |
| P1 | a) `2.7.2`. b) `2.8.0`. c) `3.0.0`. d) `2.8.0`. e) `3.0.0-rc.1`. f) `fix:`, `feat:` y `feat!:` o `BREAKING CHANGE`. |
| P2 | a) `git tag -a v2.8.0 -m ...` y `git push origin v2.8.0`. b) Añadido, cambiado y corregido. c) Paquete y SHA-256. d) Publicar `2.8.1`. e) Incluir versión y commit en cada ejecución. |
| P3 | a) No necesariamente: `main` pudo cambiar. b) Dependencia sin versión y sin etiqueta o artefacto único. c) Etiquetar, construir una vez y promover. d) Producto, versión, destino, hora, responsable, cambio y resultado. e) El último despliegue correcto anterior a esa hora en ese entorno. |
| P4 | a) Consultar la tabla de control al arrancar. b) Fallan las instancias antiguas. c) En uno posterior, cuando nadie la use. d) Cambios solo aditivos y compatibles. e) Compara caracteres y pone `9` después de `12`: comparar números. |
| P5 | a) Mayor y menor en PostgreSQL; familia 19c y RU 25. b) `pg-crm` por soporte; después `pg-bi` y revisión de RU; comprobar fechas y versiones actuales. c) `server_version` y `pg_extension`. d) `V$INSTANCE` y `DBA_REGISTRY_SQLPATCH`. e) Probar, actualizar la réplica, cambiar de rol y actualizar el antiguo primario. f) El formato de datos cambia: `pg_upgrade`, copia lógica o replicación lógica. |
