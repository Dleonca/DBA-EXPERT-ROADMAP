# Examen diario — Semana 72, Día 2: Auditorías

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 72, Día 2: *Auditorías*), `FUNDAMENTALS/S72D2_AUDITORIAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de preparación y evidencia):**
  - Tipos de auditoría.
  - Diseño y efectividad de los controles.
  - Evidencias, poblaciones y muestras.
  - Fases y papel del DBA.
  - Hallazgos y planes de acción.
  - Preparación continua y licencias de Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cumplimiento → Semana 72, Día 3; protección de datos → Día 4; gestión de riesgos → Día 5; auditoría integral → Día 6 (no se evalúa).
  - Pruebas de restauración (Semana 52), auditoría del motor (Semana 65), gestión de cambios, costes y documentación (Semana 71) y seguridad empresarial (Semana 72, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre una auditoría interna y una de certificación?

2. ¿Qué diferencia hay entre un control bien diseñado y uno que funciona?

3. ¿Qué hace que una evidencia sea fiable?

4. ¿Por qué importa que la población esté completa?

5. ¿Por qué una captura de pantalla es una evidencia débil?

6. ¿Qué partes tiene un hallazgo bien escrito?

7. ¿Qué es un control compensatorio?

8. ¿Por qué no basta con preparar las evidencias cuando llega el auditor?

9. ¿Qué suele revisar una auditoría de licencias de Oracle?

---

## Sección práctica

**Ejercicio 1. Preparar evidencias.** Indica qué entregas y de dónde sale:

a) Usuarios con privilegios en PostgreSQL
b) Usuarios con el rol `DBA` en Oracle
c) Backups correctos durante el trimestre
d) Una restauración probada
e) Cambios de esquema del año
f) Parches aplicados en Oracle

**Ejercicio 2. Extraer una evidencia reproducible.** En PostgreSQL:

a) Escribe una consulta con fecha de extracción, nombre del rol, login, superusuario y creación de roles.
b) ¿Con qué cuenta la ejecutas?
c) ¿Qué cuatro datos guardas junto al resultado?
d) ¿Cómo demuestras que el archivo no ha cambiado?
e) ¿Por qué conviene repetirla cada mes?

**Ejercicio 3. Responder a una prueba.** El auditor pide todos los cambios del año y elige 25. Tres no tienen aprobación.

a) Calcula el porcentaje de la muestra que falla.
b) ¿Cómo compruebas que la lista de cambios estaba completa?
c) Escribe el hallazgo: condición, criterio, causa, riesgo y recomendación. Marca como supuesto lo que no se conoce.
d) Un compañero propone crear ahora las tres aprobaciones con fecha antigua. Responde.
e) Propón un plan que corrija la causa.

**Ejercicio 4. Diseñar una revisión de accesos.**

a) Escribe los pasos.
b) ¿Quién decide si un acceso continúa?
c) El responsable no contesta. ¿Qué haces?
d) Se detectaron 4 accesos incorrectos en 32 cuentas. Calcula el porcentaje.
e) ¿Qué documentos archivas?

**Ejercicio 5. Resolver situaciones.**

a) La política exige una revisión trimestral y solo hay evidencia de dos en el año. ¿Qué concluirá el auditor?
b) Una evidencia muestra un usuario de más. Alguien quiere borrarlo antes de entregar la lista. ¿Qué haces?
c) El auditor pregunta por los backups y un compañero empieza a hablar de otros problemas. ¿Qué recomiendas?
d) Aparece uso de un pack de Oracle sin licencia. ¿A quién avisas y qué preparas?
e) El mismo hallazgo se repite por tercer año. ¿Qué falló?
f) Escribe tres filas de una matriz de controles, con frecuencia, responsable y evidencia.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La hace la propia organización; la hace una entidad para certificar. |
| T2 | La idea es correcta; además se ejecuta siempre y deja prueba. |
| T3 | Sale del sistema, con fecha y difícil de alterar. |
| T4 | Si faltan casos, la muestra no representa la realidad. |
| T5 | Falta contexto y se altera con facilidad. |
| T6 | Condición, criterio, causa, riesgo y recomendación. |
| T7 | Otra medida que reduce el mismo riesgo. |
| T8 | Hay que demostrar todo el periodo. |
| T9 | Instalaciones, núcleos, edición, opciones, packs y usuarios. |
| P1 | a) `pg_roles` y pertenencias. b) `DBA_ROLE_PRIVS`. c) Informes de la herramienta. d) Acta con fecha, tiempo y resultado. e) Registros de cambio y auditoría DDL. f) `DBA_REGISTRY_SQLPATCH` u `opatch`. |
| P2 | a) `now()` y atributos de `pg_roles`. b) Lectura dedicada a auditoría. c) Consulta, servidor, fecha y persona. d) Hash guardado aparte o almacenamiento inmutable. e) Muestra el estado durante el periodo. |
| P3 | a) 12 %. b) Compararla con la auditoría DDL. c) Cinco partes claras y supuestos marcados. d) No: sería falsificar pruebas; explicar el fallo. e) Bloqueo sin aprobación y registro posterior de emergencias, con responsable y fecha. |
| P4 | a) Extraer, enviar, decidir, retirar y archivar. b) Propietario del dato o servicio. c) Recordar, escalar y retirar según la política. d) 12,5 %. e) Lista inicial, respuestas, cambios y lista final. |
| P5 | a) No funcionó durante todo el periodo. b) Entregar la verdad y corregir con registro. c) Responder con precisión, sin ocultar información pertinente. d) Licencias, compras y legal; uso, fechas y contexto. e) Se corrigió el síntoma o no hubo seguimiento. f) Controles medibles y evidencias localizables. |
