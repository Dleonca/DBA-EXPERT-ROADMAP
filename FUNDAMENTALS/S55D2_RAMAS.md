# Semana 55 · Día 2 — Automatización e infraestructura como código: Ramas

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Ramas en Git, integración de cambios y estrategias de ramificación para equipos DBA
> **Tecnologías:** Git 2.30+ (`git switch` desde 2.23); plataformas GitHub/GitLab/Bitbucket/Azure DevOps para la protección de ramas.

---

## 1. Introducción

### 1.1 Definición

Una **rama** (*branch*) en Git es un **puntero móvil** a un commit. Crear una rama permite desarrollar un cambio en una **línea de trabajo independiente**, sin afectar a la rama principal, y **integrarlo** después (merge o rebase) cuando esté listo y revisado. Las **estrategias de ramificación** son las convenciones de un equipo sobre qué ramas existen, cuánto viven y cómo se integran y despliegan.

### 1.2 Propósito

- **Aislar** cambios en curso: un DBA modifica la configuración de Patroni mientras otro prepara una migración, sin interferir.
- **Revisar** cada cambio antes de integrarlo (pull requests, día 3).
- **Mantener una rama principal siempre válida** y desplegable.
- **Gestionar versiones** en producción y correcciones urgentes (día 5).
- **Experimentar** sin riesgo.

### 1.3 Importancia y contexto

Las ramas son ligeras en Git (crear una es escribir un puntero de 41 bytes), por lo que se usan constantemente. Para un equipo DBA, una estrategia de ramas sencilla y disciplinada evita configuraciones contradictorias, despliegues de cambios no revisados y conflictos difíciles en scripts y migraciones. Esta lección se apoya en Git (día 1) y prepara los pull requests (día 3).

---

## 2. Fundamentos y conceptos

### 2.1 Ramas, HEAD y ramas remotas

```text
                  A ─── B ─── C            ← main
                               \
                                D ─── E    ← cambio-pg-hba   ← HEAD
```

| Concepto | Descripción |
|---|---|
| **Rama local** | Puntero que avanza al hacer commits estando en ella |
| **HEAD** | Indica la rama actual (o un commit concreto: *detached HEAD*) |
| **Rama remota** (`origin/main`) | Copia local del estado de la rama en el remoto tras el último `fetch` |
| **Rama de seguimiento** (*upstream*) | Rama local asociada a una remota (`git push -u`), usada por `pull`/`push` sin argumentos |

### 2.2 Comandos

| Comando | Función |
|---|---|
| `git branch` / `git branch -a` | Listar ramas locales / también remotas |
| `git switch -c <rama>` | Crear una rama y cambiar a ella |
| `git switch <rama>` | Cambiar de rama |
| `git branch -d <rama>` | Borrar una rama ya integrada (`-D` fuerza) |
| `git merge <rama>` | Integrar otra rama en la actual |
| `git rebase <base>` | Reaplicar los commits de la rama actual sobre otra base |
| `git cherry-pick <commit>` | Copiar un commit concreto a la rama actual |
| `git push -u origin <rama>` | Publicar la rama y establecer el seguimiento |
| `git push origin --delete <rama>` | Borrar la rama remota |
| `git fetch --prune` | Eliminar referencias a ramas remotas borradas |

### 2.3 Formas de integrar

| Método | Resultado | Historia |
|---|---|---|
| **Merge fast-forward** | Si la rama destino no ha avanzado, simplemente se mueve su puntero | Lineal, sin commit de merge |
| **Merge de tres vías** | Commit de merge con dos padres | Conserva la estructura real de ramas |
| **Rebase** | Los commits de la rama se recrean (nuevos hashes) sobre la punta de la base | Lineal; reescribe los commits de la rama |
| **Squash** | Todos los commits de la rama se combinan en uno solo | Lineal y compacta; se pierde el detalle intermedio |
| **Cherry-pick** | Copia commits individuales | Duplica cambios con otros hashes |

```text
Merge:     A─B─C───────M   main          Rebase:   A─B─C─D'─E'   main (tras fast-forward)
                \     /
                 D───E     rama
```

### 2.4 Conflictos

Un **conflicto** ocurre cuando dos ramas modifican las **mismas líneas** (o una borra un archivo que la otra modifica). Git marca el archivo:

```text
<<<<<<< HEAD
max_connections = 400
=======
max_connections = 600
>>>>>>> cambio-erp
```

Resolución: decidir el contenido correcto (no siempre una de las dos versiones), eliminar los marcadores, `git add` y completar el merge o el rebase (`git rebase --continue`). En configuraciones y migraciones, **un conflicto es una señal de que dos personas cambiaron lo mismo**: debe resolverse hablando, no eligiendo "la mía".

---

## 3. Arquitectura: estrategias de ramificación

### 3.1 Comparación

| Estrategia | Ramas | Integración | Adecuada para |
|---|---|---|---|
| **Trunk-based** | `main` + ramas muy cortas (horas/días) | Frecuente; *feature flags* para lo incompleto | Equipos con CI sólida y despliegue continuo |
| **GitHub Flow** | `main` + ramas de cambio | Pull request → merge a `main` → despliegue | La mayoría de equipos DBA y de plataforma |
| **GitLab Flow (por entornos)** | `main` + `preproduccion` + `produccion` | Promoción de cambios entre ramas de entorno | Despliegues con entornos que avanzan a distinto ritmo |
| **GitFlow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Ciclos de versión planificados | Productos con versiones publicadas y mantenidas en paralelo |
| **Ramas de versión** | `main` + `release/x.y` mantenidas | Correcciones en la rama de versión y en `main` | Varias versiones en producción a la vez |

### 3.2 Recomendación para un equipo DBA

- **GitHub Flow** (o trunk-based con ramas cortas) para scripts, configuración, runbooks y herramientas: `main` es siempre la versión válida; cada cambio en una rama corta con pull request.
- **Despliegue por entornos** mediante **etiquetas o pipelines** (día 5) más que por ramas de larga vida, que tienden a divergir.
- Las **migraciones de esquema** siguen la estrategia del repositorio de la aplicación a la que pertenecen.

### 3.3 Convenciones de nombres

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `feat/` | Nueva funcionalidad o script | `feat/reporte-capacidad-oracle` |
| `fix/` | Corrección | `fix/check-lag-timeout` |
| `config/` | Cambio de configuración | `config/pg-erp-work-mem` |
| `rb/` | Runbook | `rb/rb-ora-08-fra` |
| `hotfix/` | Corrección urgente | `hotfix/pgbackrest-retencion` |
| Referencia a ticket | Trazabilidad | `config/CHG-2026-0412-retencion` |

### 3.4 Protección de ramas

Las plataformas permiten **proteger** ramas como `main`:

| Regla | Efecto |
|---|---|
| Prohibir push directo | Todo cambio entra por pull request |
| Revisiones obligatorias (n aprobaciones, CODEOWNERS) | Revisión por pares (día 3) |
| Comprobaciones de CI obligatorias | No se integra si fallan las pruebas o los linters |
| Rama actualizada antes de integrar | Las pruebas se ejecutan sobre el resultado final |
| Prohibir push forzado y borrado | La historia oficial no se reescribe |
| Commits firmados | Verificación de autoría |
| Historia lineal | Solo squash o rebase |

---

## 4. Funcionamiento interno

### 4.1 Qué es realmente una rama

Una rama es un archivo en `.git/refs/heads/<nombre>` (o una entrada en `packed-refs`) que contiene el hash de un commit. `HEAD` es un archivo que normalmente contiene `ref: refs/heads/main`. Hacer un commit crea el objeto commit (cuyo padre es el commit actual) y mueve el puntero de la rama. Por eso crear y borrar ramas es instantáneo y barato.

### 4.2 Base común y merge de tres vías

Para integrar dos ramas, Git busca su **ancestro común** (*merge base*) y compara cada rama con él:

- Si solo una rama cambió una zona → se toma ese cambio.
- Si ambas cambiaron zonas distintas → se combinan.
- Si ambas cambiaron la misma zona de forma distinta → **conflicto**.

El merge es **textual**: Git no entiende la semántica. Dos cambios sin conflicto textual pueden ser **incompatibles lógicamente** (por ejemplo, una rama baja `shared_buffers` y otra sube `max_connections` y `work_mem`, y juntas agotan la memoria; dos migraciones con el mismo número de versión). Por eso son necesarias la revisión y las pruebas sobre el resultado integrado.

### 4.3 Rebase: ventajas y riesgos

| Ventajas | Riesgos |
|---|---|
| Historia lineal y legible | Reescribe commits (nuevos hashes) |
| La rama se prueba sobre la base actualizada | Hacerlo sobre ramas compartidas obliga a otros a rehacer su trabajo |
| `git rebase -i` permite limpiar commits antes de revisar | Los conflictos se resuelven commit a commit |

Regla: rebase de **ramas propias no compartidas** sí; de ramas compartidas, no.

### 4.4 Ramas de larga vida

Cuanto más tiempo vive una rama, más **diverge** de la principal: más conflictos, más riesgo de incompatibilidades y revisiones más difíciles. Mitigaciones: ramas cortas, integrar `main` en la rama con frecuencia, dividir cambios grandes en pasos pequeños integrables (por ejemplo, el patrón expand/contract en migraciones, día 4).

---

## 5. Conceptos técnicos importantes

### 5.1 Ramas y entornos de bases de datos

| Antipatrón | Problema | Alternativa |
|---|---|---|
| Una rama por entorno que se edita por separado (`prod` con cambios que no están en `main`) | Configuraciones divergentes; correcciones que no llegan a todos | Una sola fuente (`main`) con parámetros por entorno; promoción por etiquetas/pipelines |
| Rama de larga vida con muchas migraciones | Conflictos de numeración y de orden | Migraciones pequeñas e integradas pronto |
| Hotfix aplicado solo en producción | La siguiente versión lo revierte | Hotfix en `main` (o en la rama de versión y luego en `main`) |

### 5.2 Correcciones urgentes (hotfix)

```text
1. Rama desde lo que está en producción (etiqueta de la versión desplegada).
2. Cambio mínimo + revisión acelerada (pero revisión).
3. Despliegue y etiqueta de versión de corrección (día 5).
4. Integración del cambio en main (merge o cherry-pick) para que no se pierda.
```

### 5.3 Migraciones de esquema en ramas paralelas

Dos ramas que añaden migraciones pueden:

- Usar el **mismo número de versión** (conflicto en la herramienta de migraciones, no siempre en Git).
- Aplicarse en **orden distinto** en desarrollo y en producción.

Mitigaciones: versiones basadas en marca de tiempo, comprobación en CI de numeración única y orden, y aplicación de migraciones en una base de datos de prueba a partir de `main` integrado (día 4).

### 5.4 Worktrees

`git worktree add ../hotfix hotfix/x` permite tener **varias ramas abiertas a la vez** en directorios distintos del mismo repositorio, útil para atender un hotfix sin abandonar el trabajo en curso.

---

## 6. Ejemplos ilustrativos

### 6.1 Cambio de configuración en una rama

```bash
git switch main && git pull
git switch -c config/CHG-2026-0420-pg-erp-autovacuum
vim config/postgresql/erp/postgresql.conf          # ajustar autovacuum_vacuum_cost_limit
git commit -am "pg-erp: subir autovacuum_vacuum_cost_limit a 2000

Tablas de facturación con dead tuples > 20 % (informe semanal de 14-12)."
git push -u origin config/CHG-2026-0420-pg-erp-autovacuum
```

**Qué representa:** un cambio aislado, nombrado con su referencia de cambio, publicado para su revisión antes de llegar a `main`.

### 6.2 Actualizar una rama con los cambios de `main`

```bash
git fetch origin
git rebase origin/main          # rama propia, no compartida: historia lineal
# ... resolver conflictos si los hay ...
git push --force-with-lease     # actualizar la rama remota de forma segura
```

**Qué representa:** la rama se pone al día antes de la revisión; `--force-with-lease` evita sobrescribir cambios que otra persona haya subido a la rama mientras tanto.

### 6.3 Resolución de un conflicto en `pg_hba.conf`

```text
<<<<<<< HEAD
hostssl  replication  replicador  10.20.1.0/24   scram-sha-256
=======
hostssl  replication  replicador  10.20.0.0/16   scram-sha-256
>>>>>>> config/red-dr
```

**Qué representa:** `main` restringió la red de replicación a una subred y la rama amplió el rango para el sitio de DR. Ninguna versión es "la correcta" por sí sola: la resolución puede ser **dos líneas** (la subred local y la subred concreta de DR), acordada entre ambos autores y con la regla mínima necesaria.

### 6.4 Hotfix desde la versión en producción

```bash
git switch -c hotfix/pgbackrest-repo2 v2.7.0       # etiqueta desplegada en producción
vim config/pgbackrest/pgbackrest.conf
git commit -am "pgbackrest: corregir endpoint de repo2 tras migración del almacenamiento"
git tag -a v2.7.1 -m "Hotfix: endpoint repo2"
git push origin hotfix/pgbackrest-repo2 v2.7.1
# Integración en main mediante pull request (o cherry-pick) para no perder la corrección
```

**Qué representa:** la corrección parte exactamente de lo desplegado, se versiona como corrección (día 5) y vuelve a `main`.

### 6.5 Detectar migraciones duplicadas en CI

```bash
# Falla si dos archivos de migración comparten versión (formato Flyway V<version>__<desc>.sql)
dup=$(ls migraciones/ | sed -n 's/^V\([0-9_.]*\)__.*/\1/p' | sort | uniq -d)
if [[ -n "$dup" ]]; then
  echo "Versiones de migración duplicadas: $dup" >&2
  exit 1
fi
```

**Qué representa:** una comprobación que detecta un conflicto **lógico** que Git no ve (dos ramas con la misma versión de migración en archivos distintos).

---

## 7. Ramas en el contexto de PostgreSQL y Oracle

| Situación | PostgreSQL | Oracle |
|---|---|---|
| Cambio de parámetros | Rama con `postgresql.conf`/config de Patroni; revisión del impacto (reinicio necesario o no: `pg_settings.context`) | Rama con scripts `ALTER SYSTEM ... SCOPE=SPFILE/BOTH`; revisión de parámetros estáticos (requieren reinicio) |
| Código en la base de datos | Funciones PL/pgSQL en archivos `CREATE OR REPLACE` | Paquetes PL/SQL; Edition-Based Redefinition permite versiones paralelas del código en la propia base de datos |
| Pruebas de la rama | Base de datos efímera (contenedor) | Base de datos o PDB de prueba (clonado de PDB) |

---

## 8. Enfoque profesional DBA

- **Trabajar siempre en ramas** para los cambios; `main` protegida y siempre válida.
- **Elegir una estrategia sencilla** (GitHub Flow / trunk-based) y aplicarla con disciplina.
- **Ramas cortas**, integradas con frecuencia; dividir los cambios grandes.
- **Nombrar las ramas** con tipo y referencia de cambio.
- **Resolver conflictos con criterio**, hablando con el autor del otro cambio.
- **Evitar ramas por entorno** que divergen; promover versiones.
- **Integrar siempre los hotfixes** en la rama principal.
- **Detectar conflictos lógicos** en CI (migraciones duplicadas, configuración inválida).

---

## 9. Consideraciones técnicas

- **El merge es textual**: no detecta incompatibilidades semánticas.
- **Rebase reescribe** commits: no aplicarlo a ramas compartidas.
- **`--force`** puede destruir trabajo ajeno; usar `--force-with-lease`.
- **Ramas de larga vida** acumulan divergencia y conflictos.
- **La protección de ramas** depende de la plataforma y de su configuración.
- **Squash** simplifica la historia pero pierde el detalle de los commits intermedios.

---

## 10. Resumen conceptual

- Una **rama** es un puntero móvil a un commit; **HEAD** indica la rama actual; las ramas son baratas.
- Integración: **fast-forward**, **merge de tres vías**, **rebase**, **squash**, **cherry-pick**; los **conflictos** surgen al cambiar las mismas líneas.
- Estrategias: **trunk-based**, **GitHub Flow**, flujo por entornos, **GitFlow**, ramas de versión; para equipos DBA, ramas cortas sobre `main` protegida.
- **Protección de ramas**: PR obligatorio, revisiones, CI, sin push forzado.
- Riesgos: **ramas largas**, **conflictos lógicos** (migraciones duplicadas, configuración incompatible), **ramas por entorno** divergentes, hotfixes no integrados.

---

## 11. Referencias y documentación

- [Pro Git (capítulo 3: Ramificaciones en Git)](https://git-scm.com/book/es/v2)
- [Git — git-merge](https://git-scm.com/docs/git-merge)
- [Git — git-rebase](https://git-scm.com/docs/git-rebase)
- [Git — git-worktree](https://git-scm.com/docs/git-worktree)
- [GitHub Docs — About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitLab Docs — Protected branches](https://docs.gitlab.com/ee/user/project/repository/branches/protected.html)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)
