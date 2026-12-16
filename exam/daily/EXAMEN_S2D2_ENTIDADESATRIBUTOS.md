# Examen diario — Semana 2, Día 2: Entidades y atributos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 2, Día 2: *Entidades y atributos*), `FUNDAMENTALS/S2D2_ENTIDADES_ATRIBUTOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a nivel conceptual. Se cubren el control de dominio (`CREATE DOMAIN` frente a la ausencia de un equivalente en Oracle), las columnas generadas o virtuales, las vistas de catálogo donde se registran las columnas y las equivalencias generales de tipos.
- **Temas incluidos (nivel conceptual e introductorio):**
  - Entidad, instancia, tabla y fila; criterios para identificar una entidad.
  - El límite entre entidad y atributo según el negocio.
  - Tipos de entidad: fuerte, débil y asociativa.
  - Clasificación de atributos por divisibilidad, número de valores, forma de obtención e identificación u obligatoriedad.
  - Dominio frente a tipo de dato; regla de integridad de entidad.
  - Mecanismos de control de dominio (tipo, `CHECK`, `CREATE DOMAIN`).
  - `NULL` y la lógica de tres valores.
  - Atributo derivado: calculado en la consulta frente a columna generada o virtual.
  - Equivalencias generales de tipos entre motores.
  - Lectura de los ejemplos ilustrativos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cardinalidad, grado, relaciones recursivas y ternarias → Semana 2, Día 3.
  - Superclave, restricciones en detalle y estados de las restricciones → Semana 2, Día 4.
  - Normalización → Semana 2, Día 5.
  - Tipos de datos en profundidad, integridad, DDL y restricciones en la práctica → Semana 4 (Mes 1).
  - Subtipos y tipos de objeto en PL/SQL → Semana 8 (Mes 2).
  - Catálogos de PostgreSQL y diccionario de Oracle en profundidad → Semanas 22 y 23 (Mes 6).
  - Indexación de columnas virtuales y diseño de índices → Semana 35 (Mes 9).
  - No se pide escribir DDL ni consultas al catálogo.

---

## Sección teórica

1. Explica la diferencia entre **entidad**, **instancia**, **tabla** y **fila**. ¿Por qué es un error tratar siempre "entidad" y "tabla" como sinónimos exactos?

2. Enumera los criterios del material para decidir si un elemento del negocio debe modelarse como entidad. ¿Cuál es la pregunta de fondo que los resume?

3. El material afirma que el límite entre entidad y atributo depende del negocio. Explícalo con el ejemplo de la dirección de un cliente.

4. Explica los cuatro criterios de clasificación de los atributos y por qué un mismo atributo puede pertenecer a varias categorías a la vez. Pon un ejemplo.

5. Explica la diferencia entre **dominio** y **tipo de dato**. ¿Por qué el tipo de dato, por sí solo, no basta para hacer cumplir una regla de negocio?

6. Explica la **regla de integridad de entidad**. ¿Qué hace internamente el motor al declarar una clave primaria para hacerla cumplir?

7. ¿Por qué `NULL` no equivale a cero, a una cadena vacía ni a falso? Explica la lógica de tres valores y por qué `columna = NULL` no se comporta como se espera.

8. Compara las dos formas de obtener un atributo derivado sin almacenarlo sin control: calcularlo en la consulta o usar una columna generada o virtual. Indica las diferencias entre PostgreSQL y Oracle en este punto.

9. ¿Por qué el material advierte que las equivalencias de tipos entre PostgreSQL y Oracle son solo una guía? Menciona dos ejemplos de diferencia de comportamiento.

---

## Sección práctica

**Ejercicio 1. ¿Entidad o atributo?** Para cada elemento, decide si lo modelarías como atributo o como entidad independiente y justifícalo con los criterios del material:

a) "Marca" de un producto, cuando solo se necesita mostrar su nombre en la ficha.
b) "Marca" de un producto, cuando cada marca tiene país de origen, proveedor asociado y estado de contrato.
c) "Correo electrónico" de un cliente, que hoy es único pero el negocio planea permitir varios.
d) "Sucursal" en la que trabaja un empleado, cuando las sucursales tienen dirección, horario y gerente.

**Ejercicio 2. Clasificar atributos.** Para la entidad `EMPLEADO`, clasifica cada atributo según los cuatro criterios del material (divisibilidad, número de valores, forma de obtención y función u obligatoriedad):

- `numero_empleado`
- `nombre_completo` (nombre y apellidos)
- `fecha_ingreso`
- `antiguedad_anios`
- `idiomas_que_habla`
- `telefono_secundario`

**Ejercicio 3. Definir dominios.** Para cada atributo, describe su dominio de negocio y el mecanismo con que lo controlarías en PostgreSQL y en Oracle, sin escribir DDL:

a) `estado_factura`, con valores PENDIENTE, PAGADA y ANULADA, usado en cinco tablas distintas.
b) `porcentaje_descuento`, entre 0 y 50.
c) `activo`, un valor verdadero o falso.
d) `codigo_postal`, que se repite en direcciones de clientes, proveedores y sucursales.

**Ejercicio 4. Leer los ejemplos.** Observa este fragmento, del mismo nivel que los ejemplos ilustrativos del material:

```sql
-- PostgreSQL
CREATE TABLE contrato (
    id_contrato   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_inicio  DATE NOT NULL,
    fecha_fin     DATE,
    duracion_dias INTEGER GENERATED ALWAYS AS (fecha_fin - fecha_inicio) STORED
);
```

a) ¿Qué tipo de atributo es `duracion_dias` y qué garantiza el motor sobre él?
b) ¿Qué ocurre si una aplicación intenta asignar un valor a `duracion_dias` en un `INSERT`?
c) `fecha_fin` admite `NULL`. Explica qué significa para el negocio y qué valor tomaría `duracion_dias` en ese caso, aplicando la lógica de `NULL`.
d) ¿Qué equivalente ofrece Oracle y en qué se diferencia en cuanto al almacenamiento?
*(No se pide escribir DDL.)*

**Ejercicio 5. Auditar un esquema heredado.** Recibes estas tablas sin documentación:

- `cliente(id, nombre, telefonos)`, donde `telefonos` guarda "3001234567, 3109876543".
- `venta(numero, fecha, total, edad_cliente_al_comprar)`, sin clave primaria declarada.
- `producto(codigo, nombre, estado)`, donde `estado` es texto libre y contiene "activo", "Activo", "ACT" y "inactivo".

Identifica en cada tabla el problema de diseño según el material y propón la corrección conceptual.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entidad e instancia son conceptuales; tabla y fila son físicas. Normalmente una entidad se traduce en una tabla, pero no todo elemento de los requisitos se convierte en entidad o tabla. |
| T2 | Información propia, varias instancias, varios atributos, identificador propio, relaciones con otras entidades, relevancia para el negocio. Pregunta de fondo: ¿hay que almacenar información independiente sobre él? |
| T3 | La dirección puede ser un atributo compuesto o una entidad propia si un cliente tiene varias direcciones que se administran por separado (facturación, envío). |
| T4 | Divisibilidad (simple o compuesto), número de valores (monovalorado o multivaluado), obtención (almacenado o derivado) y función u obligatoriedad (clave, obligatorio u opcional). Los criterios se combinan, por ejemplo simple, monovalorado y obligatorio. |
| T5 | El tipo define una categoría general del motor; el dominio es una regla específica del negocio. Hacen falta `CHECK` o dominios definidos para hacerla cumplir. |
| T6 | Toda tabla debe tener una clave primaria y ninguna parte de ella puede ser `NULL`. La PK combina unicidad con una no nulidad implícita en cada columna. |
| T7 | `NULL` = ausencia de información. Una comparación con `NULL` da *desconocido*, por lo que se usa `IS NULL`/`IS NOT NULL`. |
| T8 | En la consulta: siempre consistente, pero se recalcula cada vez. Columna generada: el motor garantiza la consistencia. PostgreSQL 12+: `STORED` (almacenada, sin asignación directa). Oracle: columna virtual, no almacenada por defecto e indexable. |
| T9 | La correspondencia es conceptual y no garantiza el mismo comportamiento interno. Ejemplos: `DATE` de Oracle incluye hora; el booleano no es nativo en SQL de Oracle hasta 23c; `UUID` no tiene tipo nativo en Oracle. |
| P1 | a) Atributo; b) entidad (información y relaciones propias); c) hoy atributo, pero la señal de multivaluado sugiere anticipar una tabla o entidad; d) entidad. Cada caso justificado con los criterios. |
| P2 | `numero_empleado`: simple, monovalorado, almacenado, clave. `nombre_completo`: compuesto. `fecha_ingreso`: simple, almacenado, obligatorio. `antiguedad_anios`: derivado. `idiomas_que_habla`: multivaluado. `telefono_secundario`: opcional. |
| P3 | a) `CREATE DOMAIN` reutilizable en PostgreSQL; en Oracle, `CHECK` repetido o una tabla de referencia, porque no hay equivalente. b) `CHECK` en ambos. c) `BOOLEAN` en PostgreSQL; en Oracle, `NUMBER(1)`/`CHAR(1)` con `CHECK` (o `BOOLEAN` desde 23c). d) Dominio reutilizable en PostgreSQL y en Oracle otra estrategia. |
| P4a | Atributo derivado implementado como columna generada almacenada; el motor lo mantiene siempre consistente con sus columnas base. |
| P4b | El motor lo impide: no se puede asignar directamente. |
| P4c | Contrato sin fecha de fin conocida (vigente o indefinido). El resultado sería `NULL` por la propagación de `NULL` en la expresión. |
| P4d | Columna virtual con `GENERATED ALWAYS AS`, no almacenada por defecto (se calcula al acceder). |
| P5 | `cliente`: atributo multivaluado aplanado en una columna → tabla de teléfonos. `venta`: sin clave primaria, viola la integridad de entidad; además, `edad_cliente_al_comprar` es un derivado almacenado sin control. `producto`: dominio no controlado → `CHECK`, dominio o tabla de referencia. |
