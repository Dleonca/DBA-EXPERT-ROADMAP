# Examen diario — Semana 64, Día 1: Migraciones PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 64, Día 1: *Migraciones PostgreSQL*), `FUNDAMENTALS/S64D1_MIGRACIONES_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de planificación y elección):**
  - Tipos y métodos de migración.
  - Evaluación previa.
  - Fases, corte y vuelta atrás.
  - Exportación y restauración en paralelo.
  - Validación y estadísticas.
  - Orden del texto y servicios gestionados.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - pg_upgrade en detalle → Semana 64, Día 2; migración lógica en detalle → Día 3; Oracle → Días 4 y 5; cambio entre motores → Día 6 (no se evalúa).
  - Gestión de cambios → Semana 71.
  - Copias lógicas y físicas, replicación (Semanas 44 y 45), runbooks (Semana 52) y servicios en la nube (Semanas 61 y 62) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre cambiar de versión menor y de versión mayor?

2. ¿Por qué la replicación física no sirve para pasar de PostgreSQL 13 a 17?

3. ¿Qué método depende más del tamaño de la base? ¿Por qué?

4. ¿Con qué versión de `pg_dump` exportas y por qué?

5. ¿Qué contiene `pg_dumpall --globals-only` que no contiene `pg_dump`?

6. ¿Por qué pueden fallar los índices de texto al cambiar de sistema operativo?

7. ¿Por qué las consultas pueden ir lentas justo después de restaurar?

8. ¿Qué es el punto de no retorno?

9. ¿Por qué no basta con comparar el número de filas?

---

## Sección práctica

**Ejercicio 1. Elegir el método.** Justifica cada elección:

a) 17.1 a 17.4 en el mismo servidor
b) 20 GB, de la versión 13 a la 17, con una noche disponible
c) 3 TB, de la 13 a la 17, en el mismo servidor y con 30 minutos de parada
d) 1 TB, de un servidor propio a RDS, con 10 minutos de parada
e) Cambio de servidor con la misma versión y sistema
f) Cambio de codificación de `LATIN1` a `UTF8`

**Ejercicio 2. Evaluar el origen.**

a) Escribe la consulta que lista las extensiones.
b) Escribe la consulta que encuentra tablas sin clave primaria.
c) ¿Para qué método importa ese resultado?
d) Aparecen 40.000 objetos grandes y una función en `plpython3u`. ¿Qué implica para RDS?
e) ¿Qué otras cuatro cosas inventarías?

**Ejercicio 3. Calcular la parada.** Hay 600.000 MB. La exportación avanza a 200 MB/s y la carga de datos a 120 MB/s. Los índices tardan 40 minutos y las estadísticas, 10. La ventana es de 2 horas.

a) Calcula el tiempo total si las fases son consecutivas.
b) ¿Cabe en la ventana?
c) Propón tres formas de reducirlo sin cambiar de método.
d) ¿Qué método propones si la ventana no cambia?
e) ¿Por qué debes ensayar aunque el cálculo encaje?

**Ejercicio 4. Escribir la migración.** Pasa `erp` de la versión 13 a la 17 en otro servidor.

a) Escribe la exportación de roles y de la base en paralelo.
b) Escribe la creación y la restauración en el destino.
c) Escribe el paso de estadísticas.
d) ¿En qué momento detienes las escrituras y por qué?
e) Escribe una comprobación del contenido de `facturas`.

**Ejercicio 5. Dirigir el corte.**

a) Escribe un runbook de diez líneas, con horas, responsables y comprobaciones.
b) Define tres condiciones para continuar y dos para abandonar.
c) A los 25 minutos de abrir, hay un fallo grave. ¿Qué ocurre con los datos nuevos si vuelves?
d) Dos aplicaciones siguen escribiendo en el origen. ¿Cómo lo evitas?
e) Tras mover los archivos a otro sistema, una búsqueda por nombre no encuentra una fila existente. ¿Qué compruebas y corriges?
f) ¿Cuándo retiras el servidor antiguo?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambiar programas y reiniciar; convertir catálogo o datos. |
| T2 | Los archivos y el WAL deben ser de la misma versión mayor. |
| T3 | Exportar y restaurar: copia todas las filas. |
| T4 | La del destino: conoce ambas versiones. |
| T5 | Roles y tablespaces. |
| T6 | Puede cambiar el orden que usó el índice. |
| T7 | Faltan estadísticas y la caché está vacía. |
| T8 | Volver ya exige perder o trasladar datos. |
| T9 | Puede coincidir el número y variar el contenido. |
| P1 | a) Binarios y reinicio. b) Exportar y restaurar. c) `pg_upgrade` con enlace o clon. d) Replicación lógica o DMS. e) Standby y promoción. f) Migración lógica. |
| P2 | a) `pg_extension`. b) Tablas sin restricción de tipo `p`. c) Replicación lógica. d) No se replican lógicamente y el lenguaje no está disponible: adaptar. e) Tamaño, roles, codificación, parámetros, trabajos o ritmo de WAL. |
| P3 | a) 50, 83, 40 y 10: unos 183 minutos. b) No. c) Paralelismo, ajustes temporales, tubería o menos datos antiguos. d) Lógica o `pg_upgrade`, según destino. e) Red, índices y errores cambian el resultado. |
| P4 | a) `pg_dumpall` y `pg_dump -Fd -j`. b) Roles, `createdb` y `pg_restore -j` con parada ante error. c) `vacuumdb --analyze-in-stages`. d) Antes de exportar: los cambios posteriores no viajan. e) Recuento y suma ordenada en ambos lados. |
| P5 | a) Orden, tiempos, validación y vuelta atrás. b) Datos iguales y pruebas correctas; tiempo superado o error grave. c) Se pierden salvo replicación inversa o reconciliación. d) Cerrar sesiones, retirar acceso y cambiar destino. e) Versión de collation, `amcheck` y reindexación. f) Tras validar, tener copias nuevas y acabar el plazo acordado. |
