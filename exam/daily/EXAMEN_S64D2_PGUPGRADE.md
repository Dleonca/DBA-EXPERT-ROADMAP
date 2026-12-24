# Examen diario — Semana 64, Día 2: pg_upgrade

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 64, Día 2: *pg_upgrade*), `FUNDAMENTALS/S64D2_PG_UPGRADE.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de ejecución y riesgo):**
  - Funcionamiento de la actualización.
  - Modos de transferencia y vuelta atrás.
  - Requisitos y comprobaciones previas.
  - Réplicas, slots y archivado.
  - Tareas posteriores.
  - Cambios en las versiones 17 y 18.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Migración lógica → Semana 64, Día 3; actualización de Oracle → Día 4.
  - Gestión de cambios → Semana 71.
  - Elección de métodos (Semana 64, Día 1), pgBackRest y PITR (Semanas 40 y 41), replicación (Semana 44), Patroni y operadores se dan por conocidos.

---

## Sección teórica

1. ¿Qué reutiliza `pg_upgrade` y qué vuelve a crear?

2. ¿Por qué el tiempo puede depender del número de objetos y no del tamaño?

3. ¿Qué diferencia hay entre `--link` y `--clone` si algo falla?

4. ¿Qué comprueba `--check` y cuándo se puede ejecutar?

5. ¿Por qué se necesita una copia verificada incluso con `--copy`?

6. ¿Sirven las copias antiguas para recuperar el clúster nuevo a un instante? Explica.

7. ¿Por qué se debe crear una copia completa después?

8. ¿Qué cambia con las estadísticas en PostgreSQL 18?

9. ¿Por qué debes leer las notas de todas las versiones intermedias?

---

## Sección práctica

**Ejercicio 1. Elegir el modo.** Indica cuál usas y qué vuelta atrás queda:

a) 80 GB, espacio libre y parada de una noche
b) 2 TB en XFS con *reflink* y parada corta
c) 2 TB sin *reflink*, sin espacio y con copia verificada
d) Actualización a PostgreSQL 18 con la parada mínima y vuelta atrás desde copia
e) Los datos antiguos y nuevos están en sistemas de archivos distintos. ¿Qué modo queda descartado?

**Ejercicio 2. Preparar la actualización.** Pasa de la versión 13 a la 17.

a) Escribe la comprobación previa con las rutas de ambos clústeres.
b) `--check` indica que faltan bibliotecas. ¿Dónde miras y qué haces?
c) El clúster antiguo no usa checksums y el nuevo sí. ¿Qué ocurre y qué dos soluciones hay?
d) Hay dos transacciones preparadas. ¿Por qué importa y qué haces antes de cerrarlas?
e) ¿Qué ensayas con una copia y qué mides?

**Ejercicio 3. Ordenar la ventana.** Coloca los pasos en orden y corrige lo que falte:

```text
abrir tráfico · parar aplicaciones · borrar el clúster antiguo · pg_upgrade ·
estadísticas · arrancar el nuevo · parar el antiguo · copia completa · pruebas
```

a) Escribe el orden correcto.
b) Indica en qué paso ya no puedes volver con `--link`.
c) Añade tres pasos que falten.
d) ¿Qué configuración no se traslada sola?
e) El servidor nuevo no arranca por un parámetro desconocido. ¿Qué haces?

**Ejercicio 4. Actualizar con réplicas.** Hay un primario, dos réplicas y pgBackRest.

a) ¿Pueden las réplicas seguir funcionando después de actualizar el primario?
b) Escribe la orden que reconstruye una réplica.
c) ¿Cuánto tiempo queda el sistema sin redundancia? ¿Cómo reduces el riesgo?
d) ¿Qué ocurre con los slots físicos?
e) Escribe los pasos posteriores para recuperar el archivado y las copias.

**Ejercicio 5. Resolver problemas.**

a) Tras arrancar con `--link`, las pruebas fallan. Un compañero arranca el clúster antiguo. ¿Qué respondes?
b) Las consultas van diez veces más lentas al abrir. ¿Causa más probable y solución?
c) Una extensión funciona con su versión anterior. ¿Qué falta?
d) También se cambió de servidor y de sistema operativo. ¿Qué índices compruebas?
e) Se ejecutó `delete_old_cluster.sh` a la hora de terminar. ¿Qué riesgo hay?
f) Escribe cuatro consultas o comprobaciones para aceptar la actualización.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Archivos de datos; catálogo del sistema. |
| T2 | Con enlace o clon casi no copia datos, pero recrea el catálogo. |
| T3 | El antiguo deja de servir al arrancar el nuevo; queda intacto. |
| T4 | Incompatibilidades sin cambiar datos; con el antiguo activo. |
| T5 | Protege ante error humano, disco o corrupción. |
| T6 | No: empieza otra historia de WAL. |
| T7 | Es la primera base para recuperar el clúster nuevo. |
| T8 | Conserva estadísticas del optimizador; se completan las que falten. |
| T9 | Los cambios incompatibles se acumulan. |
| P1 | a) `--copy`; el antiguo intacto. b) `--clone`; intacto. c) `--link`; copia tras arrancar. d) `--swap`; solo copia. e) `--link`; también clonar o intercambiar requiere el mismo sistema. |
| P2 | a) `-b`, `-B`, `-d`, `-D` y `--check`. b) `loadable_libraries.txt`: instalar o retirar. c) Se rechaza: crear sin checksums o activarlos antes en el antiguo. d) Impiden actualizar: identificar dueño y confirmar o deshacer. e) Proceso, aplicación, vuelta atrás y tiempos. |
| P3 | a) Copia, parar aplicaciones, parar antiguo, actualizar, arrancar, estadísticas, pruebas, abrir y borrar días después. b) Al arrancar el nuevo. c) Configuración, extensiones y nueva copia. d) Archivos de configuración y acceso. e) Leer el log y retirar o sustituir el parámetro. |
| P4 | a) No: hay que reconstruirlas o seguir el método documentado. b) `pg_basebackup` con `-R` y slot. c) Hasta terminar la reconstrucción: ensayar, paralelizar y vigilar. d) Se recrean. e) Actualizar la configuración, comprobar archivado, copia completa y prueba. |
| P5 | a) No usar ambos: comparten archivos; restaurar la copia. b) Faltan estadísticas: analizar por etapas. c) `ALTER EXTENSION UPDATE`. d) Los de texto: versión, `amcheck` y reindexar. e) Se pierde la vuelta atrás rápida. f) Versión, extensiones, estadísticas, datos, réplicas y copia. |
