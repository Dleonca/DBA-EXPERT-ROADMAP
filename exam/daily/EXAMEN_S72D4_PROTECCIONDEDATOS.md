# Examen diario — Semana 72, Día 4: Protección de datos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 72, Día 4: *Protección de datos*), `FUNDAMENTALS/S72D4_PROTECCION_DE_DATOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño e implantación):**
  - Tipos de datos personales y principios.
  - Seudonimización y anonimización.
  - Enmascaramiento estático y dinámico.
  - Descubrimiento y clasificación.
  - Acceso por filas y columnas.
  - Datos de prueba, derechos de las personas y copias.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Gestión de riesgos → Semana 72, Día 5; auditoría integral → Día 6 (no se evalúa).
  - Migraciones críticas → Semana 73.
  - Vistas, roles, cifrado y secretos (Semana 65), data warehouse (Semana 66), extensiones (Semana 69), diccionario de datos (Semana 71) y seguridad, auditorías y cumplimiento (Semana 72, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. ¿Cuándo un dato es personal, aunque no incluya el nombre?

2. ¿Qué diferencia hay entre seudonimizar y anonimizar?

3. ¿Por qué un hash simple del correo no lo anonimiza?

4. ¿Qué diferencia hay entre enmascaramiento estático y dinámico?

5. ¿Qué es la minimización?

6. ¿Qué diferencia hay entre dar permisos por columna y usar RLS?

7. ¿A qué roles no se aplica la RLS por defecto?

8. ¿Por qué ocultar un valor en pantalla no siempre impide deducirlo?

9. ¿Por qué los logs pueden contener datos personales?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica el tipo de dato y una medida de protección:

a) `email`
b) `alergias`
c) `codigo_postal`, `fecha_nacimiento` y `sexo` juntos
d) `iban`
e) `notas`, un texto libre de atención al cliente

**Ejercicio 2. Limitar el acceso en PostgreSQL.** Tabla `clientes (cliente_id, nombre, email, telefono, region)`.

a) Permite a `rol_atencion` leer solo `cliente_id`, `nombre` y `region`.
b) Activa RLS y crea una política para que vea solo su región.
c) ¿Qué instrucción aplica las políticas también al propietario de la tabla?
d) ¿Qué riesgo hay si la persona puede cambiar la variable que indica su región?
e) Nombra el mecanismo de Oracle para filtrar filas y el que oculta parte de un valor.

**Ejercicio 3. Preparar datos de prueba.** Desarrollo pide una copia de 500 GB de producción.

a) Escribe los pasos seguros.
b) ¿Por qué se enmascara antes de salir de la zona protegida?
c) El mismo cliente aparece en cuatro tablas. ¿Qué propiedad debe tener el enmascaramiento?
d) ¿Cómo compruebas que no quedó ningún correo real?
e) Propón dos alternativas a copiar los 500 GB.

**Ejercicio 4. Llevar datos al data warehouse.** Analítica necesita unir compras de una misma persona, pero no saber quién es.

a) Propón cómo crear el identificador.
b) ¿Dónde guardas la clave y quién accede a ella?
c) ¿Cómo generalizas la fecha de nacimiento y el código postal?
d) ¿Siguen siendo datos personales? Justifica.
e) Un informe por municipio y edad muestra un grupo de una persona. ¿Qué haces?

**Ejercicio 5. Atender casos.**

a) Una persona pide todos sus datos. Escribe los pasos y qué necesitas tener preparado.
b) Pide que se borren. ¿Qué haces con réplicas, DW y backups?
c) Tras una restauración reaparece una persona borrada. ¿Qué faltó?
d) Se descubre una copia de producción en el portátil de un desarrollador. ¿Qué haces?
e) Escribe seis preguntas para revisar una tabla nueva con datos personales.
f) Se registran todos los parámetros de las consultas. ¿Qué propones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Si permite identificar a alguien, solo o combinado. |
| T2 | Se puede revertir con información separada; no se puede razonablemente. |
| T3 | Se prueban correos conocidos hasta encontrar el mismo resultado. |
| T4 | Cambia una copia; cambia lo que se muestra. |
| T5 | Usar solo los datos necesarios. |
| T6 | Limita campos; limita filas. |
| T7 | Superusuarios, `BYPASSRLS` y propietario sin `FORCE`. |
| T8 | Los filtros de búsqueda pueden revelar información. |
| T9 | Pueden guardar valores de consultas y errores. |
| P1 | a) Personal: acceso limitado o máscara. b) Categoría especial: protección reforzada. c) Identificación indirecta: generalizar. d) Financiero: ocultar o cifrar. e) Puede contener de todo: buscar y limitar. |
| P2 | a) `GRANT SELECT` con columnas, sin permiso previo de tabla. b) Activación y `CREATE POLICY ... USING`. c) `FORCE ROW LEVEL SECURITY`. d) Vería otras regiones: fijarla en una capa de confianza. e) VPD y Data Redaction. |
| P3 | a) Autorizar, extraer a zona segura, enmascarar, verificar, entregar y borrar temporales. b) El dato real no debe llegar a un entorno débil. c) Consistencia entre tablas. d) Búsqueda por patrón y comparación, incluido texto libre. e) Subconjunto y datos sintéticos. |
| P4 | a) HMAC con clave secreta. b) Gestor de secretos, fuera del DW y con acceso mínimo. c) Año o rango; provincia. d) Sí: la organización puede relacionarlos. e) Agrupar o suprimir grupos pequeños. |
| P5 | a) Verificar identidad, localizar, exportar y registrar; mapa de datos. b) Propagar, respetar obligaciones y dejar caducar las copias. c) Registro de supresiones y repetición tras restaurar. d) Avisar, contener, conservar pruebas y evaluar brecha. e) Necesidad, acceso, plazo, copias, pruebas y borrado. f) Limitar contenido, acceso y conservación. |
