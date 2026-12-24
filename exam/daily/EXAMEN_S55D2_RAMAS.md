# Examen diario — Semana 55, Día 2: Ramas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 55, Día 2: *Ramas*), `FUNDAMENTALS/S55D2_RAMAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, mediante su configuración y sus migraciones.
- **Temas incluidos (nivel de análisis y decisión):**
  - Ramas, `HEAD` y ramas remotas.
  - *Merge*, *rebase*, *squash* y *cherry-pick*.
  - Conflictos textuales y lógicos.
  - Estrategias y nombres de ramas.
  - Protección de `main`.
  - Correcciones urgentes y entornos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Revisión e integración continua en detalle → Semana 55, Día 3; migraciones en detalle → Día 4; etiquetas y versiones en detalle → Día 5.
  - Despliegue con Ansible → Semana 56.
  - Git básico (Semana 55, Día 1) se da por conocido.

---

## Sección teórica

1. ¿Qué es realmente una rama y por qué es tan barato crearla?

2. Compara el resultado de *merge*, *rebase* y *squash*.

3. ¿Por qué no se debe hacer *rebase* de una rama compartida?

4. ¿Cómo decide Git si hay un conflicto?

5. ¿Por qué dos cambios sin conflicto pueden ser incompatibles?

6. ¿Qué estrategia recomiendas a un equipo DBA pequeño y por qué?

7. ¿Qué problema crea una rama de larga vida?

8. ¿Por qué es mala idea mantener una rama editable por cada entorno?

9. ¿Qué reglas pondrías a la rama `main`?

---

## Sección práctica

**Ejercicio 1. Interpretar la historia.**

```text
A───B───C───F    main
     \
      D───E      config/autovacuum
```

a) ¿Cuál es el ancestro común?
b) ¿Se puede integrar con *fast-forward*? ¿Por qué?
c) Dibuja el resultado de un *merge*.
d) Dibuja el resultado de un *rebase* de la rama sobre `main`. ¿Qué commits cambian de hash?
e) ¿Cuántos commits nuevos aparecen en `main` con *squash*?

**Ejercicio 2. Resolver conflictos.**

```text
<<<<<<< HEAD
hostssl  erp  app  10.10.1.0/24  scram-sha-256
=======
hostssl  erp  app  10.10.0.0/16  scram-sha-256
>>>>>>> config/nueva-red
```

a) ¿Qué quiere cada versión?
b) ¿Qué preguntas antes de resolver?
c) La red nueva es 10.10.8.0/24. Escribe el resultado.
d) Escribe los comandos para terminar, según sea *merge* o *rebase*.
e) ¿Cómo cancelarías la operación si no estás seguro? Explica el principio, aunque no recuerdes la opción exacta.

**Ejercicio 3. Detectar conflictos lógicos.** Git integra sin avisos:

a) Una rama sube `max_connections` de 300 a 600; otra sube `work_mem` de 16 a 64 MB. Calcula el máximo orientativo antes y después, con un uso de `work_mem` por conexión.
b) Dos archivos usan la versión `V2026.12.15.1` con descripciones distintas.
c) Una rama renombra una función de la biblioteca; otra añade una llamada con el nombre antiguo.
d) ¿Qué control detecta cada caso antes de integrar?
e) ¿Por qué ayuda exigir que la rama esté actualizada?

**Ejercicio 4. Atender una urgencia.** Producción usa la etiqueta `v2.7.0`. `main` contiene además trabajo sin probar. Hay que corregir el destino de las copias.

a) ¿Desde dónde creas la rama? Escribe el comando.
b) Enumera los pasos hasta el despliegue.
c) ¿Qué ocurre si no llevas la corrección a `main`?
d) ¿Cómo la llevas?
e) Tienes otro cambio a medias en tu directorio. Da dos formas de atender la urgencia sin perderlo.

**Ejercicio 5. Organizar el equipo.** Seis DBA, dos entornos y ramas que duran cinco semanas.

a) Elige la estrategia y la duración máxima de las ramas.
b) Propón nombres para: corrección de `check_lag`, cambio de retención CHG-0412 y *runbook* de FRA.
c) ¿Cómo gestionas las diferencias entre preproducción y producción sin ramas separadas?
d) Un cambio necesita dos meses. ¿Cómo lo divides?
e) Escribe los comandos para actualizar una rama propia con `main` y publicarla de forma segura.
f) ¿Qué haces con las ramas ya integradas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un puntero a un commit; no copia archivos. |
| T2 | Conserva la unión; recrea los commits en línea; los reduce a uno. |
| T3 | Cambia los hashes y rompe el trabajo de otros. |
| T4 | Compara ambas ramas con su ancestro común y busca cambios distintos en la misma zona. |
| T5 | Git compara texto, no significado. |
| T6 | `main` válida y ramas cortas revisadas: es sencilla. |
| T7 | Diverge, acumula conflictos y dificulta la revisión. |
| T8 | Las configuraciones se separan y las correcciones se pierden. |
| T9 | Sin envío directo ni forzado, revisión y comprobaciones obligatorias. |
| P1 | a) B. b) No: `main` avanzó con C y F. c) Commit M con padres F y E. d) D' y E' después de F; cambian D y E. e) Uno. |
| P2 | a) Una red limitada; todo el rango. b) Qué servidores necesitan acceso y quién lo aprueba. c) Dos líneas `/24`, sin marcadores. d) `git add` y `git commit`, o `git rebase --continue`. e) Volver al estado anterior sin confirmar; `--abort`. |
| P3 | a) ≈ 4,7 GB (4.800 MB) y 37,5 GB (38.400 MB); puede usarse más de una vez por consulta. b) La herramienta de migraciones falla. c) La llamada falla al ejecutarse. d) Revisión de memoria, comprobación de duplicados y pruebas. e) Se prueba el resultado integrado. |
| P4 | a) Desde lo desplegado: `git switch -c hotfix/... v2.7.0`. b) Cambio mínimo, revisión, prueba, versión `v2.7.1` y despliegue. c) La próxima versión recupera el error. d) *Merge* o *cherry-pick*, con revisión. e) `git stash` o `git worktree`. |
| P5 | a) GitHub Flow o equivalente, ramas de pocos días. b) `fix/`, `config/CHG-...` y `rb/`. c) Una fuente con variables por entorno. d) Pasos pequeños, compatibles e integrables. e) `fetch`, `rebase origin/main`, pruebas y `push --force-with-lease`. f) Borrarlas en local y remoto y limpiar referencias. |
