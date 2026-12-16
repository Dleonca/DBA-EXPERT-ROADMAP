# Examen diario — Semana 2, Día 5: Normalización 1FN–BCNF

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 2, Día 5: *Normalización 1FN-BCNF*), `FUNDAMENTALS/S2D5_NORMALIZACION_1FN_2FN_3FN_BCNF.md`.
- **Motores involucrados:** el razonamiento de normalización es independiente del motor. PostgreSQL y Oracle Database solo aparecen para materializar el resultado (claves, `UNIQUE`) y para mencionar las vistas materializadas como alternativa a la desnormalización.
- **Temas incluidos (nivel conceptual y de análisis):**
  - El problema de la redundancia y las anomalías de actualización.
  - Dependencia funcional como regla de negocio, no como patrón observado en los datos.
  - Superclave, clave candidata, atributos primos y no primos.
  - Dependencias completa, parcial y transitiva.
  - Jerarquía 1FN → 2FN → 3FN → BCNF y los pasos del análisis.
  - Violaciones y corrección por descomposición en cada forma normal.
  - Claves candidatas superpuestas y el caso "en 3FN pero no en BCNF".
  - Unión sin pérdida y conservación de dependencias.
  - Normalización frente al modelo ER; desnormalización como decisión consciente; 3FN como objetivo habitual.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - DDL de tablas y restricciones en la práctica → Semana 4 (Mes 1).
  - `JOIN` y consultas complejas → Semana 5 (Mes 2).
  - Vistas materializadas (creación y refresco) → Semana 6, Día 5 (Mes 2).
  - Triggers como mecanismo de sincronización → Semanas 7 y 8 (Mes 2).
  - Planes de ejecución y coste real de los `JOIN` → Semanas 13, 32 y 36.
  - Diseño de índices → Semana 35 (Mes 9).
  - Modelado dimensional y OLAP en profundidad → Semana 66 (Mes 17).
  - JSON/JSONB como modelo semiestructurado → Semana 69 (Mes 17).
  - No se pide escribir DDL ni consultas.

---

## Sección teórica

1. ¿Qué problema resuelve la normalización? Explica por qué la redundancia no es solo un desperdicio de espacio y nombra las anomalías que provoca.

2. Define **dependencia funcional**. ¿Por qué el material insiste en que las dependencias se derivan de las reglas de negocio y no de una muestra de datos? Pon un ejemplo de dependencia aparente que no lo sea.

3. Define **atributo primo** y **atributo no primo**. ¿Por qué las definiciones formales de 2FN, 3FN y BCNF se expresan con estos conceptos y no solo con "la clave primaria"?

4. Explica la diferencia entre dependencia **completa**, **parcial** y **transitiva**. ¿Qué forma normal elimina cada tipo problemático?

5. ¿Por qué una tabla cuya clave primaria tiene un solo atributo cumple automáticamente 2FN si ya cumple 1FN?

6. Explica la diferencia entre 3FN y BCNF en términos de la condición sobre el determinante. ¿En qué situación concreta una tabla puede estar en 3FN sin estar en BCNF?

7. Explica las propiedades de **unión sin pérdida** y **conservación de dependencias**. ¿Cuál de ellas puede tener que sacrificarse al forzar BCNF y por qué esto hace que 3FN sea el objetivo habitual?

8. El material afirma que un buen modelo ER tiende a producir tablas en 3FN. Entonces, ¿para qué sirve la normalización formal?

9. Enumera los cinco aspectos que el DBA debe evaluar antes de desnormalizar. ¿Por qué una desnormalización sin un mecanismo de sincronización es una "inconsistencia latente"?

---

## Sección práctica

**Ejercicio 1. Detectar violaciones de 1FN.** Explica por qué cada estructura viola 1FN y describe su corrección conceptual:

a) `proveedor(id, nombre, correos)`, donde `correos` contiene "ventas@x.com; soporte@x.com".
b) `orden(id, fecha, item1, item2, item3, item4)`.
c) Una tabla de registros de log sin ningún atributo o combinación que identifique cada fila.

Explica además cuándo guardar una estructura serializada (como JSON) no constituye una violación de 1FN según el material.

**Ejercicio 2. Analizar dependencias y normalizar hasta 3FN.** Considera la tabla:

`prestamo(id_socio, id_libro, fecha_prestamo, nombre_socio, telefono_socio, titulo_libro, id_editorial, nombre_editorial)`

Reglas de negocio: un socio puede tomar prestado el mismo libro en distintas fechas; cada libro pertenece a una sola editorial.

a) Propón la clave candidata.
b) Enumera las dependencias funcionales y clasifica cada una como completa, parcial o transitiva.
c) Indica qué formas normales cumple la tabla y cuáles no.
d) Describe la descomposición hasta 3FN (tablas, claves y claves foráneas), sin escribir DDL.

**Ejercicio 3. 3FN frente a BCNF.** Una academia registra:

`asignacion(alumno, instrumento, profesor)`

Reglas: un alumno puede estudiar varios instrumentos; cada profesor enseña un solo instrumento; un instrumento puede tener varios profesores; cada alumno tiene un profesor por cada instrumento que estudia.

a) Identifica las dependencias funcionales y las claves candidatas.
b) Clasifica los atributos como primos o no primos.
c) Justifica si la tabla cumple 3FN y si cumple BCNF.
d) Propón la descomposición a BCNF y explica qué propiedad de la descomposición debes verificar.

**Ejercicio 4. Diagnosticar un "bug" de aplicación.** El equipo de soporte reporta tres problemas en la tabla `venta(id_venta, id_cliente, nombre_cliente, ciudad_cliente, total)`:

- Al cambiar la ciudad de un cliente, algunas ventas antiguas siguen mostrando la ciudad anterior.
- No se puede registrar un cliente nuevo hasta que haga su primera venta.
- Al eliminar la única venta de un cliente, se pierde su información.

a) Identifica cada anomalía (actualización, inserción o eliminación).
b) Identifica la dependencia que causa el problema y la forma normal violada.
c) Propón la corrección conceptual.

**Ejercicio 5. Evaluar una propuesta de desnormalización.** Para acelerar el listado de pedidos, un desarrollador propone añadir `nombre_cliente` y `total_pedido` (suma de las líneas) como columnas de la tabla `pedido` en un sistema OLTP.

a) Indica qué dependencia funcional se viola deliberadamente con cada columna.
b) Aplica los cinco puntos de evaluación del material a la propuesta.
c) Propón una alternativa que conserve el esquema base normalizado y explica por qué sería preferible en este caso.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La normalización elimina la redundancia que causa inconsistencias. Anomalías de actualización, inserción y eliminación. |
| T2 | A → B si cada valor de A determina un único valor de B. Las dependencias son reglas de negocio. Ejemplo: en los datos de prueba todos los empleados de un departamento tienen el mismo supervisor, pero el negocio no lo garantiza. |
| T3 | Primo = forma parte de alguna clave candidata. Las definiciones dependen de todas las claves candidatas y de las superclaves, no solo de la elegida como primaria. |
| T4 | Completa = depende de toda la clave; parcial = de una parte (la elimina 2FN); transitiva = a través de un no primo (la elimina 3FN). |
| T5 | Sin clave compuesta no puede haber dependencia de una parte de la clave. |
| T6 | 3FN admite X → A si A es primo; BCNF exige que todo determinante sea superclave. Diferencia: claves candidatas superpuestas. |
| T7 | Unión sin pérdida = recuperar exactamente la tabla original; conservación = verificar las dependencias sin hacer `JOIN`. La conservación puede perderse en BCNF, por lo que 3FN es el estándar habitual. |
| T8 | Sirve como verificación: detecta dependencias parciales o transitivas no visibles en el diagrama. |
| T9 | Qué consulta y cuánto cuesta; índices; reescritura del SQL; mecanismo de sincronización y su riesgo; si el caso es analítico o transaccional. Sin mecanismo, la copia redundante acaba divergiendo. |
| P1 | a) Valor no atómico → tabla de correos. b) Grupo repetido → tabla de detalle. c) Filas no identificables → falta identificación única. JSON es aceptable para datos semiestructurados que no participan en el modelo del dominio, pero no si hay que consultarlos o relacionarlos uno a uno. |
| P2a | (`id_socio`, `id_libro`, `fecha_prestamo`). |
| P2b | Completa: la clave → nada adicional (o atributos propios del préstamo). Parciales: `id_socio` → nombre y teléfono; `id_libro` → título y `id_editorial`. Transitiva: `id_libro` → `id_editorial` → `nombre_editorial`. |
| P2c | Cumple 1FN; no cumple 2FN (por lo tanto, tampoco 3FN). |
| P2d | socio(id_socio, …); libro(id_libro, título, id_editorial FK); editorial(id_editorial, nombre); prestamo(id_socio FK, id_libro FK, fecha_prestamo), con PK compuesta. |
| P3a | (alumno, instrumento) → profesor; profesor → instrumento. Claves: (alumno, instrumento) y (alumno, profesor). |
| P3b | Los tres atributos son primos. |
| P3c | Cumple 3FN (el instrumento es primo); no cumple BCNF (profesor no es superclave). |
| P3d | profesor(profesor, instrumento) y alumno_profesor(alumno, profesor). Verificar la unión sin pérdida y advertir que puede perderse la conservación de dependencias. |
| P4a | Actualización, inserción y eliminación, en ese orden. |
| P4b | `id_cliente` → nombre y ciudad, dependencia transitiva respecto de `id_venta`; viola 3FN. |
| P4c | Tabla cliente separada y `venta` con la clave foránea `id_cliente`. |
| P5a | `nombre_cliente`: duplica la dependencia `id_cliente` → nombre. `total_pedido`: derivado de las líneas, redundante. |
| P5b | Medir la consulta, revisar índices y reescritura del SQL, definir el mecanismo de sincronización, y considerar que en OLTP las anomalías son más costosas que el `JOIN` evitado. |
| P5c | Índices adecuados, consulta optimizada o una vista materializada como objeto derivado y refrescable, sin introducir redundancia en las tablas transaccionales. |
