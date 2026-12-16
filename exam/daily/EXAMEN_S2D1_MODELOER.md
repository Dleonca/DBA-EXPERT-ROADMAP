# Examen diario — Semana 2, Día 1: Modelo ER

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 2, Día 1: *Modelo ER*), `FUNDAMENTALS/S2D1_MODELO_ER.md`. También se revisaron los índices de `S2D2`–`S2D5` para no adelantar la profundidad de los días siguientes.
- **Motores involucrados:** PostgreSQL y Oracle Database, solo para mostrar que un mismo modelo lógico se implementa con tipos y sintaxis distintos (lectura de los ejemplos ilustrativos).
- **Temas incluidos (visión general del modelo, nivel conceptual):**
  - Propósito del modelo ER y su independencia del motor.
  - Entidad, atributo y relación; entidades fuertes y débiles.
  - Tipos de atributo (simple, compuesto, multivaluado, derivado, clave) y su transformación habitual.
  - Tipos de clave (candidata, primaria, alterna, foránea, compuesta, natural y sustituta), a nivel de definición.
  - Cardinalidad (1:1, 1:N, N:M), participación (mín., máx.) y entidad asociativa.
  - Notaciones de Chen y Crow's Foot.
  - Niveles conceptual, lógico y físico, y las nueve reglas generales de transformación.
  - Acciones referenciales (`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`) ligadas a reglas de negocio.
  - Relación entre el modelo ER y la normalización, solo a nivel de diferencia.
  - Lectura de los ejemplos ilustrativos (identidad, claves foráneas y tabla asociativa).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Instancia frente a tabla, dominio de un atributo, `CREATE DOMAIN`, columnas generadas, `NULL` y lógica de tres valores → Semana 2, Día 2.
  - Grado de una relación, relaciones recursivas y ternarias, verificación diferida e índices sobre claves foráneas → Semana 2, Día 3.
  - Superclave, estados de las restricciones en Oracle y restricciones diferibles → Semana 2, Día 4.
  - Formas normales (1FN–BCNF) y dependencias funcionales → Semana 2, Día 5.
  - Tipos de datos, DDL y restricciones en la práctica → Semana 4 (Mes 1).
  - Triggers y secuencias en programación → Semanas 7 y 8 (Mes 2).
  - Diseño de índices → Semana 35 (Mes 9).
  - No se pide escribir DDL ni dibujar diagramas con herramientas.

---

## Sección teórica

1. ¿Por qué el modelo ER es una técnica **conceptual** e independiente del motor? ¿Qué ventaja económica tiene detectar errores de diseño en esta etapa?

2. Explica qué es una **entidad débil** y por qué el término no implica menor importancia para el negocio. Usa un ejemplo distinto al de empleado y beneficiario.

3. Clasifica y explica la transformación habitual de cada tipo de atributo: simple, compuesto, multivaluado, derivado y clave. ¿Por qué un atributo derivado no suele almacenarse?

4. Diferencia **clave candidata**, **clave primaria** y **clave alterna**. ¿Por qué una clave alterna debe protegerse con `UNIQUE`?

5. Compara **clave natural** y **clave sustituta**: ventajas, riesgos y la restricción adicional que suele exigir la sustituta.

6. Explica la diferencia entre **cardinalidad** y **participación**. ¿Cómo se traduce la participación en una restricción concreta sobre una columna de clave foránea?

7. ¿Por qué una relación N:M no puede representarse con una clave foránea simple? Explica por qué la entidad asociativa no es un simple artefacto técnico.

8. Describe los niveles **conceptual**, **lógico** y **físico**. ¿Cuál de ellos es el único específico de un motor y qué decisiones se toman en él?

9. Explica la diferencia entre el **modelo ER** y la **normalización**. *(No se pide aplicar formas normales; se estudian en el Día 5.)*

---

## Sección práctica

**Ejercicio 1. Identificar elementos.** Lee esta descripción de negocio:

> "Una clínica registra pacientes, identificados por su número de documento, con nombre, fecha de nacimiento, dirección (calle, número y ciudad) y uno o varios teléfonos. Cada paciente puede tener muchas citas, y cada cita corresponde a un solo paciente y a un solo médico. Un médico atiende muchas citas. Cada cita puede generar varias prescripciones, que se numeran dentro de cada cita y no tienen sentido fuera de ella."

a) Identifica las entidades y clasifica cada una como fuerte o débil.
b) Clasifica los atributos del paciente según su tipo e indica cuál sería un atributo derivado posible.
c) Indica la cardinalidad y la participación (mín., máx.) de las relaciones paciente–cita, médico–cita y cita–prescripción.

**Ejercicio 2. Aplicar las reglas de transformación.** Usando el caso del Ejercicio 1, describe en el nivel lógico (sin tipos de datos ni sintaxis) cómo quedaría cada elemento según las reglas del material:

a) Los teléfonos del paciente.
b) La dirección del paciente.
c) La relación paciente–cita (en qué tabla va la clave foránea y si admitiría `NULL`).
d) La entidad prescripción (qué clave primaria tendría).

**Ejercicio 3. Interpretar Crow's Foot.** Interpreta cada línea en términos de cardinalidad y participación:

```text
(1) DEPARTAMENTO ||------o< EMPLEADO
(2) PERSONA      ||------o| PASAPORTE
(3) PEDIDO       ||------|< LINEA_PEDIDO
```

Para la línea (2), indica según las reglas del material dónde colocarías la clave foránea y qué restricción adicional necesitaría.

**Ejercicio 4. Elegir la acción referencial.** Para cada regla de negocio, elige la acción referencial adecuada (`RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`) y justifícala a partir de la participación definida:

a) No se puede eliminar un cliente que tenga facturas emitidas.
b) Si se elimina un pedido, sus líneas de pedido dejan de tener sentido.
c) Un empleado puede quedar temporalmente sin departamento si este se elimina.
d) Un compañero propone `CASCADE` en la relación cliente–factura "para que no den errores al borrar". Evalúa la propuesta.

**Ejercicio 5. Leer la implementación en ambos motores.** Observa estos fragmentos, del mismo nivel que los ejemplos ilustrativos del material:

```sql
-- PostgreSQL
CREATE TABLE curso_docente (
    id_curso    INTEGER NOT NULL,
    id_docente  INTEGER NOT NULL,
    horas       NUMERIC(5,1),
    PRIMARY KEY (id_curso, id_docente)
);

-- Oracle
CREATE TABLE docente (
    id_docente NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre     VARCHAR2(100) NOT NULL
);
```

a) ¿Qué tipo de relación resuelve `curso_docente` y qué impide su clave primaria compuesta? ¿Qué representa el atributo `horas`?
b) ¿Qué tipo de clave es `id_docente` y qué mecanismo usa el motor para generarla? ¿Desde qué versión existe esta sintaxis en cada motor?
c) ¿Por qué el material dice que el modelo lógico es el mismo aunque la implementación física difiera?
*(No se pide escribir DDL.)*

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Representa qué información y qué relaciones existen, sin depender del motor. Corregir errores antes de tener tablas, datos y aplicaciones dependientes es más barato. |
| T2 | Dependencia de identificación respecto de una entidad propietaria: no tiene un identificador propio único y combina el suyo con la clave del propietario. Ejemplo válido (líneas de una factura, cuotas de un préstamo, etc.). |
| T3 | Simple → columna; compuesto → varias columnas o tabla aparte; multivaluado → tabla independiente con clave foránea; derivado → se calcula al consultar para evitar inconsistencias; clave → clave primaria. |
| T4 | Candidata = cualquier identificador único posible; primaria = la elegida (sin nulos ni duplicados, una por tabla); alterna = candidatas no elegidas, que siguen siendo únicas en el negocio. |
| T5 | Natural: con significado, pero si cambia se propaga a las claves foráneas. Sustituta: estable, simple y eficiente al indexar, sin significado y con `UNIQUE` sobre la clave natural. |
| T6 | Cardinalidad = cuántas instancias; participación = si es obligatoria u opcional (mín., máx.). La participación determina si la clave foránea es `NOT NULL` o admite `NULL`. |
| T7 | Ninguna tabla puede guardar varias referencias en una sola columna sin romper la atomicidad. La entidad asociativa tiene sentido de negocio y atributos propios de la relación. |
| T8 | Conceptual = entidades y reglas de negocio; lógico = tablas, claves y normalización sin tipos; físico = tipos, restricciones, índices, generación de identificadores, particionado. Solo el físico es específico del motor. |
| T9 | El modelo ER identifica entidades y relaciones; la normalización verifica y ajusta las tablas para eliminar redundancias y anomalías. Son complementarios y uno no garantiza el otro. |
| P1a | Fuertes: paciente, médico, cita. Débil: prescripción respecto de cita. |
| P1b | Documento = clave; nombre y fecha de nacimiento = simples; dirección = compuesta; teléfonos = multivaluado; edad = derivado. |
| P1c | Paciente (0,N)–(1,1) cita; médico (0,N)–(1,1) cita; cita (0,N)–(1,1) prescripción. Se aceptan mínimos justificados de otra forma si la justificación es coherente. |
| P2 | a) Tabla independiente con clave foránea hacia paciente. b) Columnas separadas (o tabla aparte si se relaciona con otras entidades). c) Clave foránea en cita, `NOT NULL` por la participación (1,1). d) Clave compuesta por la clave de cita y el número de prescripción. |
| P3 | (1) Un departamento tiene 0..N empleados y cada empleado pertenece a exactamente uno. (2) Una persona tiene 0..1 pasaporte y cada pasaporte, exactamente una persona: la clave foránea va en pasaporte, con `UNIQUE`. (3) Un pedido tiene 1..N líneas y cada línea pertenece a exactamente un pedido. |
| P4 | a) `RESTRICT`/`NO ACTION`; b) `CASCADE`; c) `SET NULL`, coherente con una participación opcional; d) es un riesgo, porque eliminaría facturas en cadena y la decisión debe salir de la regla de negocio, no de la comodidad. |
| P5a | Resuelve una relación N:M; la clave compuesta impide duplicar el mismo par curso–docente; `horas` es un atributo propio de la relación. |
| P5b | Clave sustituta generada como identidad, apoyada internamente en una secuencia. PostgreSQL 10+ y Oracle 12c+. |
| P5c | Las entidades, relaciones y claves son las mismas; solo cambian tipos y sintaxis (`NUMBER`, `VARCHAR2`, etc.) en el nivel físico. |
