# Examen diario — Semana 40, Día 3: Backups selectivos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 40, Día 3: *Backups selectivos*), `FUNDAMENTALS/S40D3_BACKUPS_SELECTIVOS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño profesional):**
  - Granularidad posible; por qué una copia física no es selectiva.
  - Dependencias entre objetos y claves foráneas.
  - Consistencia temporal y *snapshots* exportados.
  - Selección en la copia frente a selección en la restauración.
  - Patrones, exclusión de datos y reglas en archivo.
  - Tablas particionadas y archivado de particiones.
  - Subconjuntos de filas con `COPY`; privacidad; riesgos y controles.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Copias físicas → Semana 40, Día 4; PITR → Semana 41; Data Pump → Semana 64.
  - Diseño de particionamiento → Semana 68; protección de datos avanzada → Semanas 65 y 72.
  - `pg_dump` y `pg_restore` (Semana 40, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué no basta con copiar los archivos de una tabla para llevarla a otro clúster?

2. ¿Qué incluye y qué no incluye `pg_dump -t pedidos`?

3. ¿En qué se diferencia de `pg_restore -t pedidos`?

4. Dos volcados selectivos son consistentes por separado, pero no juntos. Explícalo.

5. ¿Por qué se prefiere una copia completa con restauración selectiva?

6. ¿Qué diferencia hay entre `-T tabla` y `--exclude-table-data=tabla`?

7. ¿Qué ocurre al volcar con `-t` solo la raíz de una tabla particionada?

8. Diferencia `COPY … TO` y `\copy … TO`. ¿Por qué ninguno es una copia completa?

9. ¿Qué problema evita `--strict-names`?

---

## Sección práctica

**Ejercicio 1. Elegir el mecanismo.** Escribe el comando y justifica la elección:

a) Copiar todo `erp`, sin los datos del esquema `logs`, pero con sus tablas.
b) Entregar a un cliente su esquema `cliente_x`.
c) Volcar `ventas.movimientos`, particionada, con todas sus particiones (PostgreSQL 16).
d) Volcar la tabla `"Ventas"."Pedidos"`, creada con mayúsculas.
e) Exportar a CSV en tu equipo los pedidos de noviembre de 2026.
f) Volcar solo la estructura para el control de versiones.

**Ejercicio 2. Analizar una incoherencia.** Un script ejecuta a las 02:00 `pg_dump -t ventas.pedidos` y a las 02:40 `pg_dump -t ventas.lineas_pedido`. Se crean 50 pedidos por minuto, con tres líneas cada uno.

a) ¿Cuántas líneas huérfanas puede haber aproximadamente?
b) ¿En qué momento de la restauración aparece el problema y con qué efecto?
c) Da la solución más sencilla.
d) Deben ser dos archivos separados. Escribe la solución con un *snapshot* compartido.
e) ¿Qué ocurre si la sesión que lo exportó se cierra antes de que empiece el segundo volcado?

**Ejercicio 3. Resolver dependencias.** `ventas.pedidos` usa el tipo `ventas.estado_pedido`, la función `ventas.calc_iva()` en un valor por defecto, una columna *identity* y una clave foránea a `ventas.clientes`. Se vuelca con `-t ventas.pedidos` y se restaura en una base vacía.

a) Indica qué elementos viajan en el volcado y cuáles no.
b) ¿Cuál es el primer error?
c) Una vez creados el esquema, el tipo y la función, ¿qué falla todavía? ¿Se conservan los datos?
d) Propón un volcado que sea autosuficiente.
e) ¿Por qué hay que probarlo en una base vacía y no en desarrollo?

**Ejercicio 4. Archivar una partición.** Se eliminará `ventas.movimientos_2019` (180 GB) tras archivarla.

a) Ordena los pasos y escribe los comandos.
b) ¿Qué comprobaciones exiges antes del `DROP`?
c) ¿Qué dificultad puede aparecer al restaurarla en una base sin la tabla raíz?
d) ¿Para qué sirve `--load-via-partition-root`?
e) ¿Qué datos anotarías junto al archivo para poder usarlo dentro de cinco años?

**Ejercicio 5. Auditar una estrategia.** Una empresa solo ejecuta cada noche `pg_dump` con una lista de 85 opciones `-t`. La base tiene ahora 112 tablas.

a) ¿Qué ha ocurrido con las 27 restantes y por qué nadie recibió un error?
b) ¿Qué detecta y qué no detecta `--strict-names` aquí?
c) Rediseña la estrategia para que un objeto nuevo quede incluido por defecto.
d) Propón un control automático que compare el volcado con el catálogo.
e) Una tabla "reconstruible" se excluyó y luego resultó que no lo era. ¿Qué exigirías antes de excluir datos?
f) Explica cuándo una copia selectiva cada 15 minutos mejora el RPO y cuándo da una falsa seguridad.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Depende del catálogo, los OID y el estado de las transacciones, comunes al clúster. |
| T2 | Definición, datos, índices, restricciones, *triggers*, permisos y secuencia propia; no el esquema, los tipos, las funciones ni las tablas referenciadas. |
| T3 | Solo la entrada de la tabla y sus datos: no índices ni restricciones. |
| T4 | Cada ejecución usa su propio *snapshot*. |
| T5 | Decide en el momento de la necesidad; lo no copiado no se recupera. |
| T6 | Omite la tabla entera; conserva la definición y omite las filas. |
| T7 | Solo la definición: los datos residen en las particiones. |
| T8 | Escribe en el servidor con privilegios, o en el cliente. No llevan definición, índices ni permisos. |
| T9 | Que un patrón sin coincidencias pase desapercibido. |
| P1 | a) `--exclude-table-data='logs.*'`. b) `-n cliente_x -Fc`. c) `--table-and-children='ventas.movimientos'`. d) `-t '"Ventas"."Pedidos"'`, con las comillas protegidas. e) `\copy (SELECT …) TO … WITH (FORMAT csv, HEADER)`, con fecha desde el 1 de noviembre y anterior al 1 de diciembre. f) `--schema-only`. |
| P2 | a) 40 × 50 × 3 = 6.000. b) Al crear la clave foránea, que falla y deja la base sin esa integridad. c) Un único `pg_dump` con los dos `-t`. d) `REPEATABLE READ`, `pg_export_snapshot()` y `--snapshot` en ambos. e) El identificador deja de ser válido y el volcado falla. |
| P3 | a) Viajan la tabla, los datos, la secuencia y la propia restricción; no el esquema, el tipo, la función ni `clientes`. b) No existe el esquema. c) La clave foránea; sí se conservan. d) Esquema completo con `-n ventas`, o `-t` de ambas tablas junto con los objetos previos. e) En desarrollo las dependencias ya existen y ocultan el fallo. |
| P4 | a) Volcar con `--strict-names`, restaurar en una auxiliar, comparar, `DETACH` y `DROP`. b) Restauración sin errores, recuento y sumas de control iguales, y segunda copia. c) La unión a la raíz falla: queda como tabla independiente. d) Enruta las filas por la raíz si cambia el particionamiento. e) Versión, estructura, recuento, rango, *checksum*, responsable y retención. |
| P5 | a) Se crearon después: ningún patrón las menciona. b) Detecta nombres que ya no existen, no tablas nuevas. c) Copia completa con exclusiones explícitas, o por esquema. d) `pg_restore -l` comparado con `pg_class`, con alerta. e) Procedimiento de reconstrucción probado y aprobado por el responsable. f) Ayuda en tablas independientes y críticas; engaña si dependen de otras no copiadas. |
