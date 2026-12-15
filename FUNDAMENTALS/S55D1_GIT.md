# Semana 55 · Día 1 — Automatización e infraestructura como código: Git

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Git, control de versiones distribuido, aplicado al trabajo del DBA
> **Tecnologías:** Git 2.30+ (algunos comandos, como `git switch` y `git restore`, existen desde 2.23); plataformas GitHub, GitLab, Bitbucket o Azure DevOps como servidor remoto.

---

## 1. Introducción

### 1.1 Definición

**Git** es un sistema de **control de versiones distribuido**: registra la historia completa de los cambios de un conjunto de archivos (un **repositorio**), permite volver a cualquier estado anterior, saber **quién** cambió **qué**, **cuándo** y **por qué**, trabajar en paralelo en líneas de desarrollo independientes (**ramas**, día 2) y sincronizar el trabajo entre muchas personas y servidores. Cada copia del repositorio contiene la historia completa.

### 1.2 Propósito

Para el DBA, Git es el lugar donde vive todo lo que define y opera la plataforma de bases de datos como **código**:

- Scripts de automatización (Bash, Python: semanas 53–54).
- Scripts SQL y migraciones de esquema (día 4).
- Runbooks y documentación (S52D4).
- Configuración: `postgresql.conf`, `pg_hba.conf`, configuración de Patroni, pgBackRest, parámetros de Oracle, unidades systemd y crontabs (S53D5).
- Infraestructura como código: playbooks de Ansible (semana 56), manifiestos de Kubernetes (semanas 58–59), Terraform.

### 1.3 Importancia y contexto

Sin control de versiones, los scripts viven en el directorio personal de alguien, la configuración se edita a mano en cada servidor y nadie sabe qué cambió antes de un incidente. Con Git, todo cambio queda **registrado, revisado y reversible**, y es la base de la revisión por pares (pull requests, día 3), de la automatización del despliegue y de la **evidencia** para auditorías (S52D1). Esta semana cubre Git (hoy), ramas, pull requests, gestión de scripts SQL y versionado.

---

## 2. Fundamentos y conceptos

### 2.1 Modelo de Git

| Concepto | Descripción |
|---|---|
| **Repositorio** | Directorio con los archivos del proyecto y una carpeta `.git` con toda la historia |
| **Commit** | **Instantánea** completa del proyecto en un momento, con autor, fecha, mensaje y referencia a su(s) commit(s) padre |
| **Hash** | Identificador del commit calculado a partir de su contenido (SHA-1; SHA-256 opcional en versiones recientes); cualquier cambio produce otro hash |
| **Rama** | Puntero móvil a un commit (día 2) |
| **HEAD** | Puntero a la rama (o commit) en la que se está trabajando |
| **Remoto** | Otra copia del repositorio (normalmente en un servidor: `origin`) |
| **Etiqueta (tag)** | Nombre fijo para un commit (versiones, día 5) |

Git guarda **instantáneas**, no diferencias: cada commit apunta a un árbol completo de archivos; los archivos que no cambian se reutilizan (se almacenan una sola vez).

### 2.2 Las tres áreas

```text
 Directorio de trabajo  ──git add──►  Área de preparación (index)  ──git commit──►  Repositorio (.git)
   (archivos editados)                 (lo que irá en el commit)                    (historia)
        ▲                                                                                 │
        └──────────────────────────── git restore / git switch ───────────────────────────┘
```

El **área de preparación** permite construir commits coherentes eligiendo exactamente qué cambios incluir (incluso partes de un archivo con `git add -p`).

### 2.3 Objetos internos

| Objeto | Contenido |
|---|---|
| **blob** | Contenido de un archivo |
| **tree** | Directorio: nombres, permisos y referencias a blobs y trees |
| **commit** | Referencia a un tree, padres, autor, committer, mensaje |
| **tag** (anotada) | Referencia a un commit con autor, fecha, mensaje y firma opcional |

### 2.4 Comandos fundamentales

| Comando | Función |
|---|---|
| `git init` / `git clone <url>` | Crear un repositorio / copiar uno existente |
| `git status` | Estado de las tres áreas |
| `git add <archivo>` / `git add -p` | Preparar cambios (completos / por fragmentos) |
| `git commit -m "mensaje"` | Registrar un commit |
| `git diff` / `git diff --staged` | Cambios no preparados / preparados |
| `git log --oneline --graph` | Historia |
| `git show <commit>` | Detalle de un commit |
| `git blame <archivo>` | Quién cambió cada línea y en qué commit |
| `git restore <archivo>` | Descartar cambios locales de un archivo |
| `git restore --staged <archivo>` | Sacar un archivo del área de preparación |
| `git revert <commit>` | Crear un commit que **deshace** otro (seguro en historia compartida) |
| `git reset` | Mover la rama a otro commit (reescribe historia local; peligroso en ramas compartidas) |
| `git stash` | Guardar temporalmente cambios no confirmados |
| `git fetch` / `git pull` / `git push` | Traer / traer e integrar / enviar cambios al remoto |

### 2.5 Mensajes de commit

Un buen mensaje explica **qué** y, sobre todo, **por qué**:

```text
pgbackrest: reducir retención diferencial a 4 copias en pg-erp

El repositorio repo1 superó el 85 % de ocupación (alerta del 12-12).
Con 4 diferenciales se mantiene el RPO de 24 h acordado y se liberan ~600 GB.
Ref: CHG-2026-0412
```

- Primera línea breve (≈ 50–72 caracteres), en imperativo, que resuma el cambio.
- Cuerpo con el motivo, el contexto y referencias (cambio, incidencia, ticket).
- Commits **pequeños y coherentes**: un cambio lógico por commit facilita la revisión y la reversión.

---

## 3. Arquitectura

### 3.1 Modelo distribuido con un remoto central

```text
         Servidor (GitHub / GitLab / ...)  ← fuente de verdad, permisos, PR, CI
               ▲          ▲          ▲
          push │ fetch    │          │
               │          │          │
       DBA 1 (clon)   DBA 2 (clon)   Servidor de automatización (clon de solo lectura)
```

- Cada clon tiene la historia completa: se puede trabajar sin conexión.
- El **remoto central** es la referencia oficial: aplica permisos, protecciones de ramas, revisiones y automatización (días 2–3).
- Los servidores de bases de datos **no** deberían editar el repositorio: reciben versiones desplegadas (semana 56).

### 3.2 Qué versionar y qué no

| Versionar | No versionar |
|---|---|
| Scripts, código, SQL, migraciones | **Contraseñas, claves, tokens, wallets, certificados privados** |
| Configuración (plantillas con variables) | Datos de las bases de datos, dumps, backups |
| Runbooks y documentación | Archivos generados (logs, informes, `__pycache__`, entornos virtuales) |
| Inventario (sin secretos) | Archivos grandes binarios (usar almacenamiento de artefactos o Git LFS) |
| Pruebas y configuración de CI | Configuración local personal |

El archivo **`.gitignore`** declara los patrones que Git debe ignorar.

### 3.3 Secretos en el repositorio

Un secreto confirmado queda **en la historia** aunque se borre en un commit posterior, y está en **todos los clones**. Si ocurre:

1. **Revocar o rotar** el secreto inmediatamente (es lo único que realmente lo neutraliza).
2. Eliminarlo de la historia (`git filter-repo` o BFG) y forzar la actualización del remoto, coordinando con todos los que tengan clones.
3. Revisar el acceso que pudo producirse.

Prevención: `.gitignore`, ganchos (*hooks*) y escáneres de secretos (gitleaks, detect-secrets, la protección de la plataforma) en local y en CI.

---

## 4. Funcionamiento interno

### 4.1 Integridad

Cada objeto se identifica por el hash de su contenido; un commit incluye el hash de su árbol y de sus padres. Modificar cualquier archivo o commit pasado cambia todos los hashes posteriores, por lo que la historia es **verificable**: no puede alterarse sin que se note. Con **commits y etiquetas firmados** (GPG, SSH o S/MIME) se verifica además la identidad del autor.

### 4.2 Sincronización con el remoto

| Comando | Efecto |
|---|---|
| `git fetch` | Descarga commits nuevos del remoto y actualiza las ramas remotas (`origin/main`) **sin** tocar el trabajo local |
| `git pull` | `fetch` + integración (merge o rebase, según configuración) en la rama actual |
| `git push` | Envía los commits locales; falla si el remoto tiene commits que no se tienen localmente (hay que integrarlos primero) |
| `git push --force-with-lease` | Sobrescribe la rama remota solo si no ha cambiado desde el último `fetch` (más seguro que `--force`) |

### 4.3 Deshacer cambios

| Situación | Comando |
|---|---|
| Descartar cambios locales de un archivo | `git restore archivo` |
| Corregir el último commit (aún no publicado) | `git commit --amend` |
| Deshacer un commit ya publicado | `git revert <commit>` (nuevo commit inverso) |
| Volver la rama local a un commit anterior | `git reset --soft/--mixed/--hard <commit>` (con cuidado; `--hard` descarta cambios) |
| Recuperar algo "perdido" | `git reflog` (historial de movimientos de HEAD, local) |

Regla: **no reescribir historia ya compartida** (reset, rebase, amend sobre commits publicados) salvo acuerdo explícito.

### 4.4 Finales de línea y permisos

- Windows usa CRLF y Linux LF: los scripts de Bash con CRLF fallan en Linux (`$'\r': command not found`). Se controla con `.gitattributes` (`*.sh text eol=lf`).
- Git guarda el bit de **ejecución** de los archivos: los scripts deben confirmarse con permiso de ejecución (`git update-index --chmod=+x script.sh` si se trabaja desde Windows).

---

## 5. Conceptos técnicos importantes

### 5.1 Configuración

```bash
git config --global user.name  "Nombre Apellido"
git config --global user.email "nombre@empresa.example"
git config --global init.defaultBranch main
git config --global pull.rebase true          # integrar con rebase al hacer pull (opción de equipo)
git config --global core.autocrlf input       # en Linux/macOS; en Windows suele usarse true
```

Niveles: `--system`, `--global` (usuario), `--local` (repositorio), de menor a mayor prioridad.

### 5.2 Ganchos (hooks)

Scripts que Git ejecuta en eventos (`pre-commit`, `commit-msg`, `pre-push`...). Usos para el DBA: impedir commits con secretos, ejecutar ShellCheck, `ruff` o un linter de SQL antes de confirmar. El framework **pre-commit** facilita compartir estos ganchos en el equipo. Los ganchos locales pueden saltarse: los mismos controles deben repetirse en CI (día 3).

### 5.3 Git como evidencia y diagnóstico

| Pregunta | Herramienta |
|---|---|
| ¿Qué cambió en la configuración de Patroni antes del incidente? | `git log -p --since="2026-12-01" -- patroni/` |
| ¿Quién añadió esta regla en `pg_hba.conf` y por qué? | `git blame` + `git show` |
| ¿Qué commit introdujo un error? | `git bisect` (búsqueda binaria en la historia) |
| ¿Qué estaba desplegado el día X? | Etiquetas de versión (día 5) |

### 5.4 Repositorios: uno o varios

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **Monorepositorio DBA** (scripts, SQL, configuración, runbooks) | Visión única, cambios coordinados | Permisos menos granulares; crece mucho |
| **Varios repositorios** (por aplicación, por tipo) | Permisos y ciclos independientes | Coordinación entre repositorios |

Las **migraciones de esquema de una aplicación** suelen vivir en el repositorio de **esa aplicación** (se despliegan con ella); las herramientas y la configuración de plataforma, en repositorios del equipo DBA (día 6: repositorio DBA).

---

## 6. Ejemplos ilustrativos

### 6.1 Estructura de un repositorio del equipo DBA

```text
dba-plataforma/
├── README.md
├── .gitignore
├── .gitattributes
├── .pre-commit-config.yaml
├── bin/                     # scripts Bash (S53)
├── lib/                     # biblioteca común Bash
├── python/                  # herramientas Python (S54)
├── sql/
│   ├── postgresql/          # consultas de diagnóstico, vistas de monitorización
│   └── oracle/
├── config/
│   ├── patroni/             # plantillas de patroni.yml (sin contraseñas)
│   ├── pgbackrest/
│   ├── postgresql/          # postgresql.conf / pg_hba.conf por perfil
│   └── systemd/             # unidades y timers
├── runbooks/                # RB-PG-xx, RB-ORA-xx (S52D4)
├── inventario/              # inventario.yaml (sin secretos)
└── tests/
```

**Qué representa:** todo lo que el equipo usa para operar la plataforma, en un único lugar versionado, revisable y desplegable.

### 6.2 `.gitignore` y `.gitattributes`

```text
# .gitignore
*.log
*.dump
*.backup
.venv/
__pycache__/
*.pyc
.env
*.env.local
wallet/
*.p12
*.key
*.pem
!config/ca/ca-publica.pem
reportes/generados/
```

```text
# .gitattributes
*.sh    text eol=lf
*.py    text eol=lf
*.sql   text eol=lf
*.yml   text eol=lf
*.yaml  text eol=lf
*.xlsx  binary
```

**Qué representa:** se excluyen logs, dumps, entornos virtuales, archivos de entorno y material criptográfico (con una excepción explícita para una CA pública); los scripts se normalizan a LF para que funcionen en Linux aunque se editen en Windows.

### 6.3 Flujo de trabajo diario

```bash
git switch main
git pull                                   # traer lo último
git switch -c rb-pg-11-actualizacion       # rama para el cambio (día 2)
vim runbooks/RB-PG-11.md
git add -p runbooks/RB-PG-11.md            # revisar y preparar fragmento a fragmento
git commit -m "RB-PG-11: añadir comprobación de credenciales del repositorio externo

Lección del PIR-2026-031: el fallo de archivado se debía a credenciales caducadas."
git push -u origin rb-pg-11-actualizacion  # publicar la rama y abrir un pull request (día 3)
```

**Qué representa:** el ciclo básico: actualizar, crear una rama, cambiar, revisar lo que se confirma, escribir un mensaje con el motivo y publicar para revisión.

### 6.4 Investigar un cambio de configuración

```bash
git log --oneline --since="2026-12-01" -- config/postgresql/
# 9f2c1ab postgresql: subir max_connections a 600 en perfil erp
# 41d07e3 pg_hba: permitir red 10.20.0.0/16 para réplicas

git show 9f2c1ab -- config/postgresql/erp/postgresql.conf
git blame -L '/max_connections/,+1' config/postgresql/erp/postgresql.conf
```

**Qué representa:** en un análisis post-incidente (S52D5), Git responde con precisión qué cambió, cuándo, quién lo hizo y con qué justificación.

### 6.5 Configuración de pre-commit

```yaml
# .pre-commit-config.yaml (las versiones deben fijarse a las vigentes)
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: check-yaml
      - id: end-of-file-fixer
      - id: check-added-large-files
      - id: detect-private-key
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks:
      - id: shellcheck
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
```

**Qué representa:** controles automáticos antes de cada commit: YAML válido, claves privadas y secretos detectados, archivos grandes bloqueados, ShellCheck en scripts y ruff en Python.

---

## 7. Git en el contexto de PostgreSQL y Oracle

| Elemento versionado | PostgreSQL | Oracle |
|---|---|---|
| Configuración del servidor | `postgresql.conf`, `pg_hba.conf`, `pg_ident.conf` (o parámetros de Patroni) | Parámetros (`init.ora` de referencia o scripts `ALTER SYSTEM`), `listener.ora`, `tnsnames.ora`, `sqlnet.ora` |
| HA | `patroni.yml`, configuración de HAProxy/PgBouncer | Configuración del Broker (scripts `dgmgrl`), servicios (`srvctl`) |
| Backups | `pgbackrest.conf` | Scripts y configuración de RMAN (`CONFIGURE ...`) |
| Esquema | Migraciones SQL (día 4) | Migraciones SQL/PLSQL (día 4) |
| Código en la base de datos | Funciones PL/pgSQL | Paquetes PL/SQL |

---

## 8. Enfoque profesional DBA

- **Versionar todo** lo que define y opera la plataforma: scripts, SQL, configuración, runbooks, inventario.
- **Nunca** confirmar secretos; usar `.gitignore`, escáneres y ganchos; si ocurre, **rotar** primero.
- **Commits pequeños** con mensajes que expliquen el porqué y referencien cambios o incidencias.
- **No reescribir historia compartida**; deshacer con `git revert`.
- **Normalizar finales de línea** y permisos de ejecución.
- **Usar Git como evidencia** y herramienta de diagnóstico.
- **Desplegar desde el repositorio** (no editar a mano en los servidores).

---

## 9. Consideraciones técnicas

- **La historia es permanente**: eliminar un secreto requiere reescribirla y rotar el secreto.
- **`git reset --hard`** y **`push --force`** pueden destruir trabajo.
- **CRLF** rompe scripts de Bash en Linux.
- **Archivos binarios grandes** degradan el repositorio.
- **Los ganchos locales** no son un control fiable por sí solos (se pueden omitir).
- **Las versiones de Git** difieren en comandos y opciones disponibles.

---

## 10. Resumen conceptual

- **Git** es un control de versiones **distribuido** que guarda **instantáneas** (commits) identificadas por hash, con historia **verificable**.
- **Tres áreas**: directorio de trabajo, área de preparación, repositorio; comandos `add`, `commit`, `diff`, `log`, `restore`, `revert`, `fetch`, `pull`, `push`.
- Para el DBA: versionar **scripts, SQL, configuración, runbooks e inventario**; **nunca secretos**.
- Buenas prácticas: commits pequeños con **mensajes que explican el porqué**, `.gitignore` y `.gitattributes`, **ganchos** y escáneres, **no reescribir historia compartida**.
- Git aporta **trazabilidad**, **reversibilidad**, **evidencia** y la base para **ramas**, **pull requests** y **despliegue automatizado**.

---

## 11. Referencias y documentación

- [Pro Git (libro oficial, gratuito)](https://git-scm.com/book/es/v2)
- [Git — Documentación de referencia](https://git-scm.com/docs)
- [Git — gitignore](https://git-scm.com/docs/gitignore)
- [Git — gitattributes](https://git-scm.com/docs/gitattributes)
- [Git — githooks](https://git-scm.com/docs/githooks)
- [pre-commit](https://pre-commit.com/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [git-filter-repo](https://github.com/newren/git-filter-repo)
