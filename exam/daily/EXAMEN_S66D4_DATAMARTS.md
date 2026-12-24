# Examen diario — Semana 66, Día 4: Data Marts

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 66, Día 4: *Data Marts*), `FUNDAMENTALS/S66D4_DATA_MARTS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Tipos de Data Mart.
  - Dimensiones conformadas y matriz de bus.
  - Vistas, agregados y refresco.
  - Seguridad por área, fila y columna.
  - Publicación y frescura.
  - Riesgos y ciclo de vida.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Grano, claves sustitutas y cambio lento → Semana 66, Día 5; diseño analítico → Día 6 (no se evalúa).
  - Costes y documentación → Semana 71; protección de datos → Semana 72.
  - Vistas, roles y seguridad por filas básicas, alertas (Semana 60), OLAP y Data Warehouse (Semana 66, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un Data Warehouse y un Data Mart?

2. ¿Qué diferencia hay entre un mart dependiente y uno independiente?

3. ¿Qué es una dimensión conformada?

4. ¿Para qué sirve la matriz de bus?

5. ¿Cuándo basta con un mart hecho de vistas?

6. ¿Qué necesita y qué ventaja da `REFRESH ... CONCURRENTLY`?

7. ¿Qué significa publicar los datos de forma atómica?

8. ¿Por qué hay que mostrar la fecha de los datos?

9. ¿Qué aporta una capa semántica común?

---

## Sección práctica

**Ejercicio 1. Elegir la implementación.** Justifica:

a) Ventas consulta el Data Warehouse con pocos usuarios y buenos tiempos
b) 300 usuarios abren cada mañana el mismo resumen mensual
c) Recursos Humanos necesita aislar las nóminas del resto
d) Marketing quiere su propia copia desde el CRM, sin pasar por el Data Warehouse
e) Finanzas necesita datos del Data Warehouse y un fichero propio

**Ejercicio 2. Diseñar la matriz de bus.** Los procesos son ventas, devoluciones, inventario y compras.

a) Dibuja la matriz con cinco dimensiones.
b) ¿Qué dimensiones deben ser comunes a los cuatro procesos?
c) Ventas usa el código de producto antiguo e Inventario usa el nuevo. ¿Qué consecuencia hay?
d) Propón cuál construir primero y por qué.
e) ¿Quién debe ser responsable de la dimensión `producto`?

**Ejercicio 3. Combinar procesos.** Del producto A hay dos líneas de venta (60 y 40) y tres de devolución (5, 5 y 10).

a) ¿Cuáles son los totales correctos?
b) Se unen ambas tablas de hechos directamente por producto y se suma. Calcula los totales obtenidos.
c) Explica el error.
d) Escribe la consulta correcta.
e) ¿Qué ocurre con un producto que tiene devoluciones y no ventas? Ajusta la unión.

**Ejercicio 4. Construir `mart_ventas` en PostgreSQL.**

a) Escribe el esquema y un rol que solo pueda leer el mart.
b) Una vista lee tablas de `dw`. ¿Necesita el usuario permiso sobre ellas? Explica.
c) Escribe un agregado por mes y región que se refresque sin bloquear lecturas.
d) Una vista nueva, creada por otro rol, no es visible para los lectores. ¿Por qué puede ocurrir?
e) Diseña una tabla de control con la última publicación correcta.

**Ejercicio 5. Proteger y mantener.**

a) Escribe una política para que cada delegación vea su región, según `app.region`.
b) El usuario puede ejecutar `SET app.region = 'Sur'`. ¿Qué riesgo hay y qué cambias?
c) ¿A quién no se aplica la política por defecto?
d) ¿Qué función equivalente tiene Oracle?
e) El refresco falló y el informe muestra datos de anteayer sin aviso. Propón tres mejoras.
f) Hay 45 marts y 20 no se usan. ¿Cómo decides cuáles retirar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Integra la organización; responde a un área. |
| T2 | Usa datos ya integrados; toma los suyos y puede divergir. |
| T3 | Mismo significado, claves y atributos en varios marts. |
| T4 | Ver qué procesos comparten dimensiones y planificar. |
| T5 | Volumen y tiempos aceptables sin copiar. |
| T6 | Índice único; permite leer mientras se refresca. |
| T7 | Se ve todo lo nuevo o todo lo anterior. |
| T8 | Para no decidir con datos antiguos sin saberlo. |
| T9 | Una sola definición de cada métrica. |
| P1 | a) Vistas. b) Agregado refrescado. c) Base o servicio separado. d) Riesgo de silo: alimentarlo desde el Data Warehouse. e) Híbrido con reglas comunes. |
| P2 | a) Procesos en filas y dimensiones en columnas. b) Fecha y producto. c) No se pueden comparar bien: unificar claves. d) El de más valor y datos accesibles, normalmente ventas. e) Un responsable único con acuerdo de las áreas. |
| P3 | a) 100 y 20. b) 300 y 40. c) Cada venta se repite por cada devolución y al revés. d) Agregar cada tabla por producto y unir después. e) Se pierde con unión interna: usar `FULL JOIN` y ceros. |
| P4 | a) `CREATE SCHEMA`, rol, `USAGE` y `SELECT`. b) No por defecto: usa los permisos del propietario. c) Vista materializada, índice único y refresco concurrente. d) Los permisos por defecto dependen de quién crea. e) Mart, fecha de datos, publicación, filas y calidad. |
| P5 | a) Activar RLS y comparar con `current_setting`. b) Ver otra región: fijar el contexto en una capa que no controle o usar su rol. c) Propietario, superusuarios y `BYPASSRLS`. d) VPD. e) Fecha visible, alerta y publicación solo si es correcta. f) Uso, dueño, coste y dependencias; avisar y archivar antes de borrar. |
