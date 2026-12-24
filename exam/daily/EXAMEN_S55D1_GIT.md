# Examen diario — Semana 55, Día 1: Git

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 55, Día 1: *Git*), `FUNDAMENTALS/S55D1_GIT.md`.
- **Motores involucrados:** ninguno de forma directa; se aplica a scripts y configuración de PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de comprensión y uso seguro):**
  - Commits, áreas de Git, objetos e integridad.
  - Mensajes y commits coherentes.
  - Formas de deshacer cambios.
  - Sincronización con el remoto.
  - Qué se versiona, secretos y ganchos.
  - Investigación de cambios y archivos multiplataforma.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estrategias de ramas, *merge* y *rebase* → Semana 55, Día 2; pull requests e integración continua → Día 3; scripts SQL → Día 4; versiones → Día 5.
  - Despliegue con Ansible → Semana 56.
  - Bash (Semana 53), Python (Semana 54) y *runbooks* (Semana 52) se dan por conocidos.

---

## Sección teórica

1. ¿Qué guarda un commit y por qué se dice que es una instantánea?

2. ¿Para qué sirve el área de preparación?

3. ¿Por qué cambiar un commit antiguo altera los posteriores?

4. ¿Qué diferencia hay entre `git fetch` y `git pull`?

5. ¿Cuándo usarías `git revert` y cuándo `git reset`?

6. ¿Por qué borrar una contraseña en un commit nuevo no resuelve el problema?

7. ¿Qué debe explicar el cuerpo de un mensaje de commit?

8. ¿Por qué los ganchos locales no bastan como control?

9. ¿Por qué un servidor de base de datos no debería editar el repositorio?

---

## Sección práctica

**Ejercicio 1. Elegir el comando.** Indica el comando y su riesgo:

a) Descartar los cambios no guardados de `backup.sh`.
b) Sacar un archivo del área de preparación sin perder los cambios.
c) Corregir el mensaje del último commit, que no se ha publicado.
d) Deshacer un commit que ya está en el remoto.
e) Recuperar un commit que desapareció tras un `reset --hard`.
f) Preparar solo dos de los cinco cambios de un archivo.

**Ejercicio 2. Decidir qué se versiona.** Clasifica cada elemento y explica qué harías:

a) Plantilla de `patroni.yml` con variables.
b) `erp_2026-12-15.dump`.
c) Wallet de Oracle.
d) Runbook de FRA llena.
e) `.env` con la clave del correo.
f) Escribe un `.gitignore` para estos casos.

**Ejercicio 3. Responder a una fuga.** Un compañero publicó ayer la contraseña de `replicador`. Esta mañana la borró en otro commit.

a) ¿Quién puede leerla todavía?
b) Ordena las acciones y justifica la primera.
c) ¿Qué debes coordinar si se reescribe la historia?
d) ¿Qué revisas en la base de datos?
e) Propón tres controles preventivos en momentos distintos.

**Ejercicio 4. Investigar un incidente.** `max_connections` subió de 400 a 600 y el servidor se quedó sin memoria.

a) Escribe el comando que muestra los cambios de `config/postgresql/` desde el 1 de diciembre.
b) Escribe los que muestran quién cambió la línea y el commit completo.
c) El mensaje dice «cambios». ¿Qué información falta?
d) Reescribe el mensaje.
e) El servidor tiene 600, pero el repositorio dice 400. ¿Qué significa y qué haces?

**Ejercicio 5. Resolver problemas.**

a) `git push` se rechaza porque el remoto tiene commits nuevos. ¿Qué haces?
b) Un compañero propone `git push --force`. ¿Qué puede ocurrir?
c) Un script editado en Windows falla en Linux con `$'\r': command not found`. Da la causa y la prevención.
d) El script llega sin permiso de ejecución. Escribe la corrección.
e) Un commit contiene un arreglo, un cambio de formato y un *runbook* nuevo. ¿Qué problema crea?
f) Propón la estructura de un repositorio para el equipo DBA.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El estado completo, con autor, fecha, mensaje y padres. |
| T2 | Elegir qué cambios forman un commit coherente. |
| T3 | El hash incluye el contenido y los padres. |
| T4 | Descarga sin tocar el trabajo; descarga e integra. |
| T5 | Historia compartida; historia local no publicada. |
| T6 | Sigue en la historia y en los clones: hay que rotarla. |
| T7 | El motivo, el contexto y la referencia del cambio. |
| T8 | Se pueden saltar: hay que repetirlos en un control central. |
| T9 | Rompe el flujo revisado y crea diferencias; debe recibir versiones. |
| P1 | a) `git restore`; se pierden. b) `git restore --staged`; sin riesgo. c) `commit --amend`; cambia el hash. d) `git revert`; puede haber conflicto. e) `git reflog` y volver al commit; es local y temporal. f) `git add -p`. |
| P2 | a) Sí. b) No: repositorio de copias. c) No: gestor de secretos. d) Sí. e) No: secreto externo. f) `*.dump`, `wallet/` y `.env`, como mínimo. |
| P3 | a) Quien tenga acceso a la historia o a un clon. b) Rotar, avisar, limpiar la historia y revisar accesos: solo rotar la anula. c) La actualización forzada y los clones existentes. d) Conexiones de `replicador`, su origen y las réplicas. e) Ignorar archivos, gancho local y escáner central. |
| P4 | a) `git log -p --since="2026-12-01" -- config/postgresql/`. b) `git blame` y `git show`. c) Motivo, sistema, efecto y referencia. d) Resumen breve y cuerpo con razón y cambio. e) Cambio manual: averiguar, decidir y registrar o revertir. |
| P5 | a) Traer, integrar, comprobar y enviar. b) Borrar del remoto el trabajo ajeno. c) Finales CRLF: `.gitattributes` con `eol=lf`. d) `git update-index --chmod=+x`. e) Dificulta revisar y revertir por separado. f) Scripts, SQL, configuración, *runbooks*, inventario y pruebas. |
