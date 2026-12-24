# Examen diario — Semana 45, Día 4: DDL y sincronización

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 45, Día 4: *DDL y sincronización*), `FUNDAMENTALS/S45D4_DDL_Y_SINCRONIZACION.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de planificación y ejecución):**
  - Elementos que no se replican.
  - Tolerancia del suscriptor a diferencias de esquema.
  - Orden de despliegue de cambios.
  - Secuencias e identidades.
  - Alta y resincronización de tablas.
  - Actualización de versión mayor, corte y vuelta atrás.
  - Verificación de la consistencia.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Conflictos de datos y `SKIP` → Semana 45, Día 5.
  - `pg_upgrade` y estrategias de migración → Semana 64; cambios en línea → Semana 71; automatización con Git → Semana 55.
  - Publicaciones y suscripciones (Semana 45, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué se añade una columna primero en el suscriptor y se elimina primero en el publicador?

2. ¿Qué diferencias de esquema tolera el suscriptor y cuál detiene la replicación?

3. ¿Por qué falla una aplicación tras el corte si no se ajustan las secuencias?

4. ¿Qué ocurre con las columnas `IDENTITY` replicadas?

5. ¿Qué ventaja tiene crear los índices secundarios después de la copia inicial? ¿Qué índice debe existir antes?

6. ¿Sirve un *event trigger* para replicar DDL? ¿Para qué es útil?

7. ¿Qué es un cambio compatible hacia atrás (*expand/contract*) y por qué encaja con la replicación?

8. ¿Por qué hay que comparar los datos sin escrituras en curso?

9. ¿Para qué sirve la replicación inversa tras una migración?

---

## Sección práctica

**Ejercicio 1. Ordenar los cambios.** Indica el orden entre publicador (P) y suscriptor (S), y los riesgos:

a) Añadir `canal_venta text`.
b) Eliminar `fax`.
c) Renombrar `importe` a `total`.
d) Ampliar una columna de `integer` a `bigint`.
e) Añadir en S una columna `cargado_en timestamptz NOT NULL`, que no existe en P.
f) Añadir un índice solo para informes en S.

**Ejercicio 2. Resolver una parada.** En el suscriptor aparece:

```text
ERROR: logical replication target relation "ventas.pedidos" is missing replicated column: "canal_venta"
```

a) ¿Qué ocurrió?
b) ¿Qué tablas dejan de actualizarse?
c) Escribe la corrección. ¿Hay que reiniciar algo o recuperar datos?
d) ¿Qué vigilas en el publicador mientras tanto?
e) Propón dos medidas para que no se repita.

**Ejercicio 3. Preparar las secuencias.** Tras detener las escrituras, `pedidos_id_seq` está en 1.284.331 en el publicador y en 1 en el suscriptor.

a) ¿Qué error aparecería al abrir el suscriptor sin ajustar?
b) Escribe el ajuste con un margen de 1.000.
c) ¿Qué valor devolverá el siguiente `nextval`, con incremento 1?
d) ¿Qué efecto tiene el margen sobre los identificadores?
e) Un compañero hizo el ajuste tres horas antes del corte. ¿Qué riesgo hay?

**Ejercicio 4. Planificar el corte.** Se migra de PostgreSQL 16 a 18.

a) Ordena: redirigir la aplicación, detener escrituras, comprobar retraso cero, `ANALYZE`, ajustar secuencias, copia inicial, validar datos, crear esquema, eliminar la suscripción.
b) Escribe la comprobación de retraso cero.
c) El pendiente queda en 312 bytes y no baja, sin escrituras de la aplicación. ¿Qué puede significar y cómo lo confirmas?
d) ¿Qué elementos hay que trasladar aparte del esquema y los datos?
e) Diseña la vuelta atrás si aparece un fallo dos horas después de abrir.
f) ¿Qué criterio usarías para cancelar el corte?

**Ejercicio 5. Verificar y reparar.** `ventas.clientes` tiene 48.211 filas en P y 48.207 en S.

a) ¿Qué descartas antes de afirmar que hay divergencia?
b) ¿Bastaría con que coincidieran los recuentos? Propón algo más.
c) Escribe la huella de la tabla y di qué puede provocar una diferencia falsa.
d) Escribe la secuencia para resincronizar solo esa tabla.
e) ¿Qué avisas a los usuarios del suscriptor durante la reparación?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tolera columnas de más, pero no que le falte una publicada. |
| T2 | Columnas extra, orden, índices y tipos convertibles; una columna ausente. |
| T3 | La secuencia devuelve valores ya usados: clave duplicada. |
| T4 | Llegan los valores, pero su secuencia local no avanza. |
| T5 | Se construyen más rápido; el de la clave o identidad de réplica. |
| T6 | No aplica nada en el destino; registra y detecta cambios no coordinados. |
| T7 | Añadir, migrar y retirar en fases; ambos esquemas conviven sin error. |
| T8 | El retraso normal parecería una divergencia. |
| T9 | El servidor antiguo sigue actualizado y permite volver. |
| P1 | a) S y después P. b) P y después S. c) Columna nueva en ambos, escritura doble y retirada posterior. d) S primero; vigilar reescritura y `binary`. e) Fallan los `INSERT`: necesita `DEFAULT` o admitir nulos. f) Solo S, sin problema. |
| P2 | a) La columna se añadió antes en el publicador. b) Todas las de la suscripción. c) `ADD COLUMN` en S; se reanuda sola y sin pérdida si el *slot* sigue válido. d) WAL retenido. e) Migraciones coordinadas y comparación de esquemas o registro de DDL. |
| P3 | a) Violación de clave primaria. b) `setval('ventas.pedidos_id_seq', 1285331, true)`. c) 1.285.332. d) Deja un hueco inofensivo. e) La secuencia siguió avanzando: el margen puede no bastar. |
| P4 | a) Esquema, copia, `ANALYZE` y validación; detener, retraso cero, secuencias, redirigir y eliminar la suscripción. b) `pg_current_wal_lsn()` menos `confirmed_flush_lsn`. c) WAL sin cambios publicados: latido replicado o comparación de datos. d) Roles, extensiones, configuración, tareas y permisos. e) Publicación inversa con `copy_data = false`, creada antes de abrir, y secuencias en el antiguo. f) Validación fallida o superar el tiempo de la ventana. |
| P5 | a) Retraso o copia sin terminar, filtro de la publicación y escrituras en curso. b) No: huellas, agregados o comparación por rangos. c) `md5(string_agg(… ORDER BY id))`; formatos de fecha, zona horaria u orden de columnas. d) `DROP TABLE` de la publicación, `REFRESH`, `TRUNCATE`, `ADD TABLE` y `REFRESH`. e) La tabla estará vacía o incompleta hasta terminar. |
