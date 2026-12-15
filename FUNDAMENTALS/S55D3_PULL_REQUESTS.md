# Semana 55 · Día 3 — Automatización e infraestructura como código: Pull requests

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Pull requests, revisión de código e integración continua para cambios DBA
> **Tecnologías:** GitHub (pull requests, Actions), GitLab (merge requests, CI/CD), Bitbucket, Azure DevOps. Herramientas de análisis: ShellCheck, ruff, SQLFluff, Squawk; contenedores de PostgreSQL y Oracle para pruebas. Los nombres y opciones varían por plataforma.

---

## 1. Introducción

### 1.1 Definición

Un **pull request** (PR; en GitLab, **merge request**, MR) es una **solicitud para integrar** los cambios de una rama en otra (normalmente `main`), gestionada en la plataforma de Git. Reúne en un único lugar: el **diff** de los cambios, la **descripción** y el motivo, la **revisión** por otras personas (comentarios, aprobaciones, peticiones de cambios), el resultado de las **comprobaciones automáticas** (integración continua, CI) y el **registro** de la decisión de integrar.

### 1.2 Propósito

- **Detectar errores** antes de que lleguen a producción (un segundo par de ojos y la automatización).
- **Compartir conocimiento**: el equipo conoce los cambios y aprende del trabajo de los demás.
- **Aplicar estándares** (estilo, seguridad, prácticas de migración).
- **Dejar evidencia** de quién aprobó qué y por qué: control de cambios auditable (S52D1).
- **Automatizar comprobaciones** que las personas no pueden hacer de forma fiable (análisis estático, pruebas en bases de datos efímeras).

### 1.3 Importancia y contexto

En el trabajo del DBA, un error en un script de limpieza, una regla de `pg_hba.conf` o una migración que bloquea una tabla grande puede causar un incidente grave. El PR es el **punto de control** entre el cambio y su despliegue. Esta lección se apoya en Git y en las ramas (días 1–2) y prepara la gestión de scripts SQL (día 4), cuya revisión tiene particularidades propias.

---

## 2. Fundamentos y conceptos

### 2.1 Ciclo de vida de un PR

```text
 Rama con cambios ─► Abrir PR (borrador) ─► CI automática ─► Revisión ─► Cambios solicitados?
                                                                  │            │ sí
                                                                  │            ▼
                                                                  │      Nuevos commits ─► CI ─► Revisión
                                                                  ▼ aprobado + CI verde
                                                    Integrar (merge / squash / rebase)
                                                                  ▼
                                                    Despliegue (manual o automático) ─► borrar rama
```

### 2.2 Elementos de un PR

| Elemento | Contenido |
|---|---|
| **Título** | Resumen claro del cambio |
| **Descripción** | Qué, por qué, cómo se probó, riesgos, plan de vuelta atrás, referencias (cambio, incidencia) |
| **Diff** | Cambios línea a línea |
| **Revisores** | Asignados manualmente o por **CODEOWNERS** |
| **Comprobaciones** | Resultados de CI (verde/rojo) |
| **Conversaciones** | Comentarios en líneas concretas, sugerencias, resolución |
| **Etiquetas** | Tipo, riesgo, sistema afectado |
| **Estado** | Borrador, abierto, aprobado, integrado, cerrado |

### 2.3 Métodos de integración

| Método | Resultado en `main` | Cuándo |
|---|---|---|
| **Merge commit** | Todos los commits de la rama + commit de merge | Conservar la historia detallada |
| **Squash and merge** | Un único commit con todos los cambios | Historia limpia, un commit por PR (frecuente en equipos DBA) |
| **Rebase and merge** | Los commits de la rama, reescritos linealmente | Historia lineal conservando commits individuales |

### 2.4 CODEOWNERS

Archivo que asigna **propietarios** por ruta; la plataforma los solicita como revisores automáticamente y puede exigir su aprobación:

```text
# .github/CODEOWNERS (en GitLab: CODEOWNERS en la raíz, docs/ o .gitlab/)
*                         @org/equipo-dba
/config/patroni/          @org/dba-postgresql
/config/oracle/           @org/dba-oracle
/runbooks/                @org/equipo-dba @org/guardia
/sql/migraciones/erp/     @org/dba-postgresql @org/equipo-erp
```

---

## 3. Arquitectura

### 3.1 Integración continua (CI) para cambios DBA

```text
 PR abierto / actualizado
     │
     ▼
 Pipeline de CI
  ├── Análisis estático
  │     ├── ShellCheck (Bash)            ├── ruff / mypy (Python)
  │     ├── SQLFluff (estilo SQL)        ├── Squawk (riesgos de migraciones PostgreSQL)
  │     ├── yamllint / validación de esquemas (Patroni, Ansible)
  │     └── Escáner de secretos (gitleaks)
  ├── Pruebas unitarias (pytest, Bats)
  ├── Pruebas con base de datos efímera
  │     ├── Contenedor PostgreSQL → aplicar migraciones desde cero y sobre la versión actual
  │     ├── Contenedor/PDB Oracle → ídem
  │     ├── Pruebas de esquema (pgTAP, utPLSQL)
  │     └── Validar configuración (postgres -C, pg_hba en un servidor de prueba)
  └── Informe en el PR (anotaciones, resumen, artefactos)
```

Las comprobaciones **obligatorias** se configuran en la protección de la rama (día 2): sin CI verde no se integra.

### 3.2 Qué automatizar y qué revisar a mano

| Automatizar (CI) | Revisión humana |
|---|---|
| Sintaxis, estilo, errores comunes | Intención: ¿resuelve el problema correcto? |
| Secretos | Diseño y alternativas |
| Que las migraciones se aplican sin error | Impacto en producción: bloqueos, tiempo, volumen de datos |
| Patrones peligrosos conocidos (Squawk) | Plan de despliegue y vuelta atrás |
| Pruebas existentes | Riesgos no cubiertos por las pruebas |
| Numeración de migraciones | Legibilidad y mantenibilidad |

### 3.3 Plantilla de PR

Una plantilla (`.github/pull_request_template.md`, `.gitlab/merge_request_templates/`) guía al autor para incluir la información que el revisor necesita.

---

## 4. Funcionamiento interno

### 4.1 La revisión

| Rol | Responsabilidades |
|---|---|
| **Autor** | PR pequeño y enfocado; descripción completa; autorrevisión del diff antes de pedir revisión; responder a todos los comentarios; no integrar sin aprobación |
| **Revisor** | Revisar en un plazo razonable; distinguir **bloqueantes** de **sugerencias**; preguntar en lugar de suponer; comprobar el impacto operativo; aprobar solo lo que entiende |

Tipos de comentarios:

| Tipo | Ejemplo |
|---|---|
| **Bloqueante** | "Este `ALTER TABLE ... ADD COLUMN ... DEFAULT now()` reescribe la tabla en PG < 11; ¿qué versión hay en producción?" |
| **Pregunta** | "¿Por qué 30 s de `lock_timeout` y no 5 s?" |
| **Sugerencia** | "Podría usar `pg_scalar` de la biblioteca común." |
| **Nit** (detalle menor) | "Falta un salto de línea al final." |

### 4.2 Tamaño de los PR

La eficacia de la revisión cae con el tamaño: un PR de 50 líneas recibe una revisión cuidadosa; uno de 2000, una aprobación superficial. Dividir:

- Refactorización separada de los cambios de comportamiento.
- Migraciones en pasos (expand/contract, día 4).
- Configuración por sistema o por entorno.

### 4.3 Bases de datos efímeras en CI

- Un servicio de contenedor (por ejemplo, la imagen oficial de PostgreSQL en la versión de producción) se levanta para cada ejecución del pipeline.
- Se aplican las migraciones **desde cero** (detecta errores de orden y dependencias) y **sobre una copia del esquema actual** (detecta incompatibilidades con el estado real).
- Para Oracle se usan imágenes de contenedor (por ejemplo, Oracle Database Free) o una PDB clonada en un servidor de CI; el tiempo de arranque es mayor.
- La versión de la base de datos de CI debe coincidir con la de producción (la sintaxis y el comportamiento cambian entre versiones).

### 4.4 Seguridad del pipeline

- Los PR desde ramas o *forks* no confiables no deben acceder a secretos de producción.
- El pipeline **no** debe conectar con bases de datos de producción durante la revisión.
- Las credenciales del despliegue se usan solo en etapas posteriores a la integración, con aprobación.

---

## 5. Conceptos técnicos importantes

### 5.1 Lista de revisión para cambios DBA

| Área | Preguntas |
|---|---|
| **Migraciones de esquema** | ¿Toma bloqueos exclusivos sobre tablas grandes? ¿Reescribe la tabla? ¿Usa `CREATE INDEX CONCURRENTLY` (PG) / `ONLINE` (Oracle)? ¿Tiene `lock_timeout`? ¿Es compatible con la versión anterior de la aplicación? ¿Cómo se revierte? ¿Cuánto tarda con el volumen de producción? |
| **Configuración** | ¿Requiere reinicio? ¿Afecta a memoria (conexiones × `work_mem`)? ¿Es coherente en todos los nodos del clúster? ¿Afecta a la replicación? |
| **`pg_hba.conf` / red** | ¿Es la regla mínima necesaria? ¿El orden de las reglas cambia qué regla se aplica? ¿Usa `scram-sha-256`/TLS? |
| **Scripts** | ¿Modo estricto, manejo de errores, logging, bloqueos? ¿Destructivo sin salvaguardas? ¿Rutas y variables vacías? |
| **Backups / HA** | ¿Cambia la retención o el RPO? ¿Afecta a la automatización de failover? |
| **Seguridad** | ¿Concede privilegios excesivos? ¿Secretos? ¿Datos personales? |
| **Operación** | ¿Hay runbook o actualización de runbook? ¿Monitorización? ¿Ventana de cambio necesaria? |

### 5.2 Linters específicos de bases de datos

| Herramienta | Función |
|---|---|
| **SQLFluff** | Estilo y errores en SQL (varios dialectos: PostgreSQL, Oracle, etc.); configurable |
| **Squawk** | Detecta operaciones peligrosas en migraciones PostgreSQL (añadir `NOT NULL` sin valor por defecto, crear índices sin `CONCURRENTLY`, cambiar tipos de columna, añadir restricciones sin `NOT VALID`...) |
| **pgTAP** | Pruebas unitarias en PostgreSQL (existencia de objetos, resultados de funciones) |
| **utPLSQL** | Pruebas unitarias de PL/SQL en Oracle |
| **SQLcl / SQL Developer** | Análisis y formateo para Oracle |

### 5.3 PR como control de cambios

Para que un PR sirva como evidencia de control de cambios (ITIL, auditorías, normativas):

- Aprobación de personas distintas del autor (**segregación de funciones**).
- Vinculación con el registro de cambio (CHG) o incidencia.
- Comprobaciones superadas registradas.
- Prohibición de integraciones sin revisión, incluidas las de administradores (o registro explícito de excepciones).

### 5.4 Revisión de cambios de emergencia

En una emergencia puede ser necesario actuar antes de revisar. Práctica habitual: aplicar el cambio mínimo siguiendo el runbook, registrarlo en el incidente, y abrir el PR **inmediatamente después** para su revisión retroactiva e integración en `main` (para que el estado real y el repositorio no diverjan).

---

## 6. Ejemplos ilustrativos

### 6.1 Plantilla de PR para el equipo DBA

```markdown
## Qué cambia
<!-- Resumen del cambio -->

## Por qué
<!-- Motivo, incidencia o cambio relacionado (CHG/INC/PIR) -->

## Sistemas afectados
- [ ] PostgreSQL: …   - [ ] Oracle: …   - [ ] Entornos: dev / pre / prod

## Riesgo e impacto
- Requiere reinicio: sí / no
- Bloqueos / tiempo estimado en producción:
- Compatible con la versión actual de la aplicación: sí / no

## Cómo se ha probado
<!-- CI, entorno de pruebas, resultados -->

## Despliegue y vuelta atrás
<!-- Pasos, ventana, cómo revertir -->

## Runbooks / monitorización
- [ ] Runbook actualizado   - [ ] Alertas revisadas
```

**Qué representa:** una estructura que obliga al autor a pensar en el impacto y el plan de vuelta atrás, y da al revisor la información que necesita.

### 6.2 Pipeline de CI (GitHub Actions) con PostgreSQL efímero

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
    branches: [main]

jobs:
  estatico:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: ShellCheck
        run: shellcheck bin/*.sh lib/*.sh
      - name: Python
        run: |
          pip install ruff
          ruff check python/
      - name: SQLFluff
        run: |
          pip install sqlfluff
          sqlfluff lint sql/postgresql --dialect postgres
      - name: Secretos
        uses: gitleaks/gitleaks-action@v2

  migraciones-pg:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17            # misma versión mayor que producción
        env:
          POSTGRES_PASSWORD: ci_solo_pruebas
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres" --health-interval 5s --health-retries 10
    env:
      PGHOST: localhost
      PGUSER: postgres
      PGPASSWORD: ci_solo_pruebas
    steps:
      - uses: actions/checkout@v4
      - name: Squawk (riesgos de migraciones)
        run: |
          npm install -g squawk-cli
          squawk sql/migraciones/erp/*.sql
      - name: Aplicar migraciones desde cero
        run: |
          for f in $(ls sql/migraciones/erp/V*.sql | sort -V); do
            echo "Aplicando $f"
            psql -X -v ON_ERROR_STOP=1 -d postgres -f "$f"
          done
      - name: Pruebas pgTAP
        run: echo "pg_prove contra la base de datos de CI"   # según el proyecto
```

**Qué representa:** dos trabajos obligatorios: análisis estático (Bash, Python, SQL, secretos) y aplicación de migraciones en una base de datos PostgreSQL efímera de la misma versión mayor que producción, con detección de patrones peligrosos. La contraseña es exclusiva del contenedor efímero de CI. (En un proyecto real, las migraciones las aplicaría la herramienta de migraciones del día 4, y las versiones de las acciones se fijarían.)

### 6.3 Comentarios de revisión sobre una migración

```sql
-- V2026_12_15_01__facturas_estado.sql (propuesta)
ALTER TABLE facturas ADD COLUMN estado text NOT NULL DEFAULT 'EMITIDA';
CREATE INDEX idx_facturas_estado ON facturas (estado);
```

```text
Revisor (bloqueante): En PG 11+ el ADD COLUMN con DEFAULT constante no reescribe la tabla,
  pero toma ACCESS EXCLUSIVE: sin lock_timeout puede quedar en cola tras una transacción
  larga y bloquear todas las consultas de facturas. Añadir SET lock_timeout = '5s'.
Revisor (bloqueante): CREATE INDEX sin CONCURRENTLY bloquea las escrituras durante la
  creación (facturas: 180 M filas, ~25 min). Mover a una migración separada con
  CREATE INDEX CONCURRENTLY (no admite transacción).
Revisor (pregunta): ¿La versión actual de la aplicación tolera la columna nueva
  (SELECT * en algún informe)?
```

**Qué representa:** el tipo de revisión que solo una persona con conocimiento operativo hace: impacto de bloqueos, volumen real y compatibilidad con la aplicación (Squawk detectaría el índice sin `CONCURRENTLY`, pero no el contexto).

### 6.4 GitLab CI equivalente (extracto)

```yaml
# .gitlab-ci.yml
stages: [estatico, migraciones]

shellcheck:
  stage: estatico
  image: koalaman/shellcheck-alpine:stable
  script: [shellcheck bin/*.sh lib/*.sh]
  rules: [{ if: '$CI_PIPELINE_SOURCE == "merge_request_event"' }]

migraciones_pg:
  stage: migraciones
  image: postgres:17
  services:
    - name: postgres:17
      alias: db
  variables:
    POSTGRES_PASSWORD: ci_solo_pruebas
    PGHOST: db
    PGUSER: postgres
    PGPASSWORD: ci_solo_pruebas
  script:
    - for f in $(ls sql/migraciones/erp/V*.sql | sort -V); do psql -X -v ON_ERROR_STOP=1 -f "$f"; done
  rules: [{ if: '$CI_PIPELINE_SOURCE == "merge_request_event"' }]
```

**Qué representa:** la misma idea en GitLab: trabajos que se ejecutan en cada merge request, con un servicio de base de datos efímero.

---

## 7. Particularidades por motor

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Base de datos efímera en CI | Imagen oficial `postgres:<versión>` (arranque en segundos) | Imágenes de Oracle Database Free / gvenzl, o PDB clonada (arranque más lento) |
| Linter de migraciones | Squawk, SQLFluff | SQLFluff (dialecto Oracle), SQLcl |
| Pruebas unitarias | pgTAP | utPLSQL |
| Revisión de bloqueos | `ACCESS EXCLUSIVE`, `CONCURRENTLY`, `NOT VALID` + `VALIDATE` | DDL `ONLINE`, `ENABLE NOVALIDATE` + `VALIDATE`, `DDL_LOCK_TIMEOUT` |
| DDL en transacción | Transaccional (se puede revertir) | Commit implícito (no se revierte) |

---

## 8. Enfoque profesional DBA

- **Todo cambio entra por PR**, con `main` protegida y comprobaciones obligatorias.
- **PR pequeños**, con descripción completa (motivo, impacto, pruebas, vuelta atrás) y plantilla.
- **CODEOWNERS** para que revisen los expertos de cada área.
- **CI** con análisis estático, secretos, linters de SQL y migraciones en bases de datos efímeras de la misma versión.
- **Revisión humana centrada en el impacto operativo**: bloqueos, volumen, compatibilidad, reinicios, vuelta atrás.
- **PR como evidencia** de control de cambios, con segregación de funciones.
- **Cambios de emergencia** regularizados con un PR inmediato.

---

## 9. Consideraciones técnicas

- **CI verde no significa seguro en producción**: los volúmenes, la carga y los bloqueos reales no se reproducen en una base de datos vacía.
- **Las versiones** de la base de datos de CI deben coincidir con producción.
- **Los secretos** del pipeline deben estar protegidos frente a PR no confiables.
- **Los PR grandes** reciben revisiones superficiales.
- **Las herramientas** (Squawk, SQLFluff) tienen falsos positivos y negativos: complementan, no sustituyen, la revisión.
- **Las imágenes de Oracle** para CI tienen limitaciones de tamaño y funciones según la edición.

---

## 10. Resumen conceptual

- Un **pull request** solicita integrar una rama y concentra **diff**, **descripción**, **revisión**, **CI** y **decisión**.
- **Métodos de integración**: merge commit, squash, rebase; **CODEOWNERS** asigna revisores por área.
- **CI** para DBA: **ShellCheck**, **ruff**, **SQLFluff**, **Squawk**, **gitleaks**, pruebas (**pgTAP**, **utPLSQL**) y migraciones en **bases de datos efímeras**.
- **Revisión humana**: intención, impacto operativo (bloqueos, volumen, reinicios), compatibilidad y vuelta atrás; comentarios bloqueantes frente a sugerencias.
- El PR es **control de cambios auditable**; las emergencias se regularizan con un PR posterior.

---

## 11. Referencias y documentación

- [GitHub Docs — About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs — About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub Actions — Documentación (guía "Creating PostgreSQL service containers")](https://docs.github.com/en/actions)
- [GitLab Docs — Merge requests](https://docs.gitlab.com/ee/user/project/merge_requests/)
- [Google Engineering Practices — Code Review](https://google.github.io/eng-practices/review/)
- [SQLFluff](https://docs.sqlfluff.com/)
- [Squawk — Linter for Postgres migrations](https://squawkhq.com/)
- [pgTAP](https://pgtap.org/)
- [utPLSQL](https://www.utplsql.org/)
