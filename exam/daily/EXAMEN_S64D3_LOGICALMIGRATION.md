# Examen diario — Semana 64, Día 3: Logical migration

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 64, Día 3: *Logical migration*), `FUNDAMENTALS/S64D3_LOGICAL_MIGRATION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de ejecución y corte):**
  - Publicación, suscripción y slot.
  - Objetos que no se replican.
  - Carga inicial y puesta al día.
  - Retraso y WAL retenido.
  - Secuencias, corte y vuelta atrás.
  - Herramientas y seguridad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Migraciones Oracle → Semana 64, Días 4 y 5; cambio entre motores → Día 6 (no se evalúa).
  - Extensiones y datos externos en profundidad → Semana 69.
  - Replicación lógica básica (Semana 45), elección de métodos (Semana 64, Día 1), pg_upgrade (Día 2) y TLS se dan por conocidos.

---

## Sección teórica

1. ¿Por qué la migración lógica permite cambiar de versión mayor?

2. ¿Qué objetos o cambios debes tratar aparte?

3. ¿Para qué se necesita una identidad de réplica?

4. ¿Qué diferencia hay entre la carga inicial y la aplicación de cambios?

5. ¿Por qué el destino debe estar cerrado a las aplicaciones antes del corte?

6. ¿Por qué un destino parado puede llenar el disco del origen?

7. ¿Qué se pierde si `max_slot_wal_keep_size` invalida el slot?

8. ¿Por qué se crean algunos índices después de copiar los datos?

9. ¿Por qué la replicación inversa usa `copy_data = false`?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** La publicación incluye todas las tablas de `erp`:

a) Se añade una columna solo en el origen y después se insertan filas con ella
b) Se actualiza una tabla publicada sin clave primaria ni otra identidad
c) Se ejecuta `nextval` 500 veces en el origen
d) Se guarda un objeto grande
e) Se inserta en el destino una fila con un `id` que luego llega del origen
f) Se refresca una vista materializada en el origen

**Ejercicio 2. Escribir la migración.** Origen PostgreSQL 13; destino PostgreSQL 17.

a) Indica los parámetros del origen y cuál necesita reinicio.
b) Escribe el usuario, con permisos mínimos.
c) Escribe la publicación compatible con la versión 13.
d) ¿Cómo creas el esquema en el destino?
e) Escribe la suscripción, con TLS y sin una contraseña real.

**Ejercicio 3. Calcular el retraso.** La carga inicial dura 4 horas. El origen genera 30 MB/s de WAL. El límite de retención es de 200 GB.

a) ¿Cuánto WAL se acumula durante la carga?
b) ¿Qué ocurre con el límite configurado?
c) Con un límite suficiente, el destino procesa 50 MB/s y el origen sigue a 30 MB/s. ¿Cuánto tarda en ponerse al día?
d) Propón tres formas de reducir ese tiempo.
e) Escribe la consulta que muestra el WAL pendiente de cada slot.

**Ejercicio 4. Diagnosticar.**

a) Tres tablas siguen en estado `d` después de dos horas. ¿Qué significa y qué miras?
b) Los errores de aplicación aumentan y el retraso crece. ¿Dónde buscas la causa?
c) Tras el corte aparece «duplicate key» en `facturas`. ¿Qué paso faltó?
d) Escribe la generación de `setval` para todas las secuencias, con margen.
e) Hay 8.000 transacciones pequeñas por segundo y el retraso no baja. ¿Por qué puede ocurrir y qué haces?

**Ejercicio 5. Realizar el corte.**

a) Escribe los pasos ordenados, desde detener escrituras hasta abrir el destino.
b) ¿Cómo demuestras que no queda ningún cambio pendiente?
c) ¿Cuándo creas el slot de retorno y qué ocurre si lo haces tarde?
d) Dos horas después decides volver. Escribe los pasos.
e) ¿Qué limpias al terminar la migración?
f) Compara replicación nativa, pgcopydb y AWS DMS para 4 TB hacia RDS.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Envía cambios de filas y no archivos internos. |
| T2 | Estructura, secuencias, objetos grandes, roles y configuración. |
| T3 | Encontrar la fila en cambios y borrados. |
| T4 | Copia lo existente; aplica lo confirmado después. |
| T5 | Evita conflictos y diferencias. |
| T6 | El slot conserva WAL hasta que se confirme. |
| T7 | La continuidad: hay que resincronizar. |
| T8 | Mantenerlos durante la carga cuesta más. |
| T9 | Los datos ya existen en el otro lado. |
| P1 | a) Falla la aplicación hasta añadirla en destino. b) El origen rechaza el `UPDATE`. c) El destino no avanza. d) No llega. e) Conflicto: se detiene la aplicación. f) No se replica. |
| P2 | a) `wal_level`, slots y procesos de envío; los tres necesitan reinicio. b) `LOGIN`, `REPLICATION`, uso del esquema y lectura. c) Todas las tablas o una lista. d) `--schema-only` y roles aparte. e) Conexión, publicación y `verify-full`. |
| P3 | a) 432 GB. b) El slot puede quedar invalidado antes de acabar. c) 6 horas. d) Índices después, paralelismo, varias suscripciones o más recursos. e) Diferencia entre LSN actual y confirmado. |
| P4 | a) Siguen copiando: procesos, tamaño, red y errores. b) Log del destino y estadísticas de la suscripción. c) Actualizar secuencias. d) `format` sobre `pg_sequences` con valor más margen. e) Se aplican en serie: dividir, mejorar índices y destino. |
| P5 | a) Cerrar aplicaciones, igualar, validar, secuencias, desactivar, preparar retorno, redirigir y abrir. b) LSN final confirmado, todas las tablas listas y datos iguales. c) Antes de la primera escritura; se perderían cambios para volver. d) Detener destino, igualar, secuencias, desactivar retorno y redirigir. e) Suscripciones, publicaciones, slots, usuario y accesos. f) Control propio; copia rápida; servicio gestionado con validación y límites. |
