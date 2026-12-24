# Examen diario — Semana 37, Día 5: SQL Profiles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 37, Día 5: *SQL Profiles*), `FUNDAMENTALS/S37D5_SQL_PROFILES.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de aplicación y gobierno):**
  - Contenido de un perfil: factores de corrección y *outline*.
  - Asociación por firma exacta y coincidencia forzada.
  - Almacenamiento y consulta.
  - Categorías y prueba aislada.
  - Ciclo de vida y transporte.
  - Perfiles manuales.
  - Interacción con líneas base y parches; elección del mecanismo.
  - Envejecimiento y gobierno.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Optimización Oracle integrada → Semana 37, Día 6 (no se evalúa).
  - Pruebas de carga → Semana 38; Data Pump y actualizaciones → Semana 64.
  - SQL Tuning Advisor (Semana 37, Día 4), líneas base (Semana 32, Día 5) y `CURSOR_SHARING` (Semana 32, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué contiene un perfil generado por el asesor? ¿Fija el plan?

2. ¿En qué se diferencia de un perfil manual construido con el *outline* de un plan?

3. ¿Qué diferencia hay entre la firma exacta y la de coincidencia forzada?

4. ¿Cuándo es imprescindible `force_match => TRUE`?

5. ¿Para qué sirven las categorías y el parámetro `SQLTUNE_CATEGORY`?

6. ¿Cómo sabes que una sentencia está usando un perfil?

7. ¿Qué ocurre si una sentencia tiene a la vez un perfil y una línea base, y el plan generado no está aceptado?

8. ¿Por qué un perfil puede volverse perjudicial con el tiempo?

9. ¿Por qué se considera el perfil un parche y no la corrección de fondo?

---

## Sección práctica

**Ejercicio 1. Elegir el mecanismo.** Escoge entre perfil del asesor, perfil manual, línea base, parche SQL o corrección de fondo, y justifícalo:

a) Tras una actualización, una sentencia con variables perdió su buen plan; se quiere recuperar y permitir mejoras verificadas.
b) Una aplicación de terceros genera miles de variantes con literales y algunas eligen un plan pésimo.
c) Una sentencia necesita desactivar una única transformación.
d) La estimación falla por dos columnas correlacionadas que usan 40 sentencias distintas.
e) La estimación falla por una correlación entre tablas y no se puede cambiar el código.
f) La base no tiene Tuning Pack. ¿Qué opciones se descartan?

**Ejercicio 2. Aceptar y probar.** El asesor recomendó un perfil en la tarea `AJUSTE_FACT`. Quieres validarlo en producción sin afectar a nadie.

a) Escribe la aceptación en una categoría de prueba, con nombre descriptivo.
b) ¿Cómo lo activas solo en tu sesión?
c) ¿Qué medirías y con qué valores?
d) ¿Cómo lo pasas a uso general?
e) ¿Qué efecto tiene ese cambio en los cursores existentes?
f) ¿Cómo lo reviertes en segundos si algo va mal?

**Ejercicio 3. Un factor que envejece.** En 2025 el optimizador estimaba 5.000 filas y había 22.000: el perfil aplica un factor de 4,4. En 2026 la tabla se ha triplicado y la proporción real de filas buscadas se ha reducido a la mitad.

a) Calcula la estimación actual sin perfil, suponiendo que su selectividad estimada no ha cambiado, y con perfil.
b) Calcula las filas reales actuales.
c) ¿Qué error hay con y sin perfil?
d) ¿Qué señales verías en el plan?
e) Propón la acción inmediata y la definitiva.

**Ejercicio 4. No se aplica.** Se aceptó un perfil, pero el plan no cambia. Explica cómo comprobarías cada causa:

a) La aplicación usa literales y el perfil es de firma exacta.
b) El perfil está en otra categoría.
c) El perfil está desactivado.
d) Existe una línea base que no acepta el plan nuevo.
e) Es un perfil manual y se eliminó el índice que mencionaba su *outline*.
f) Escribe una consulta que relacione las sentencias en memoria con el perfil que usan.

**Ejercicio 5. Gobernar el inventario.** Encuentras 73 perfiles: 51 se llaman `SYS_SQLPROF_…`, ninguno tiene descripción y 30 son de hace más de cuatro años. Se aproxima un cambio de versión.

a) ¿Cómo averiguas cuáles se usan todavía?
b) ¿Cómo decides si uno aún aporta beneficio?
c) ¿Eliminarías directamente los que no aparecen en memoria?
d) ¿Cómo los trasladas a la base de pruebas de la nueva versión?
e) Redacta cinco reglas para crear perfiles en adelante.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Factores de corrección de estimaciones y, a veces, parámetros. No: el optimizador sigue eligiendo. |
| T2 | El manual lleva las indicaciones completas de un plan: su efecto se acerca a fijarlo. |
| T3 | Texto normalizado con sus literales; texto con los literales sustituidos. |
| T4 | Aplicaciones que generan un texto distinto por cada literal. |
| T5 | Limitar qué sesiones usan un perfil: permiten probarlo de forma aislada. |
| T6 | `Note` del plan o `V$SQL.SQL_PROFILE`. |
| T7 | Se usa el mejor plan aceptado y el nuevo queda pendiente de evolución. |
| T8 | Sus factores se calcularon con datos que han cambiado. |
| T9 | La causa sigue afectando a otras sentencias. |
| P1 | a) Línea base. b) Perfil manual con `force_match`. c) Parche SQL. d) Grupo de columnas: corrige las 40. e) Perfil del asesor. f) Los perfiles y el asesor. |
| P2 | a) `ACCEPT_SQL_PROFILE(task_name => 'AJUSTE_FACT', name => …, category => 'PRUEBA')`. b) `ALTER SESSION SET SQLTUNE_CATEGORY = 'PRUEBA'`. c) Tiempo, lecturas y filas estimadas y reales, con valores frecuentes y raros. d) `ALTER_SQL_PROFILE(…, 'CATEGORY', 'DEFAULT')`. e) Los invalida: nuevo análisis en la siguiente ejecución. f) `ALTER_SQL_PROFILE(…, 'STATUS', 'DISABLED')`. |
| P3 | a) 15.000 y 66.000. b) 22.000 × 3 / 2 = 33.000. c) Con perfil, sobreestima ×2; sin él, subestima ×2,2. d) `Note` con el perfil y `E-Rows` superior a `A-Rows`. e) Compararlo desactivado en una sesión y retirarlo si perjudica; grupo de columnas o nueva tarea de ajuste. |
| P4 | a) Comparar `EXACT_MATCHING_SIGNATURE` y `FORCE_MATCHING_SIGNATURE` con la del perfil y su columna `FORCE_MATCHING`. b) y c) `CATEGORY` y `STATUS` en `DBA_SQL_PROFILES`, y `SQLTUNE_CATEGORY` de la sesión. d) `Note` y planes aceptados en `DBA_SQL_PLAN_BASELINES`. e) Informe de indicaciones no usadas; recrear el índice o el perfil. f) `V$SQL` unida a `DBA_SQL_PROFILES` por `SQL_PROFILE = NAME`. |
| P5 | a) `V$SQL` y `DBA_HIST_SQLSTAT` durante un ciclo completo. b) Medir la sentencia con el perfil y sin él, en una categoría aislada. c) No: desactivarlos primero, observar un ciclo y conservar copia. d) Tabla de transporte, empaquetar, Data Pump y desempaquetar. e) Nombre y descripción con motivo, prueba previa en categoría, beneficio medido, fecha de revisión y tarea para corregir la causa. |
