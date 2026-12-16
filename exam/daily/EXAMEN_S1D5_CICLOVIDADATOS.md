# Examen diario — Semana 1, Día 5: Ciclo de vida de datos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 1, Día 5: *Ciclo de vida de datos*), `FUNDAMENTALS/S1D5_CICLO_VIDA_DATOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a nivel conceptual: cómo cada uno materializa ciertos tránsitos del ciclo (durabilidad con WAL o redo, archivado con particiones y tablespaces, Heat Map y ADO en Oracle, liberación de espacio con `VACUUM` o reorganización).
- **Temas incluidos (nivel conceptual e introductorio):**
  - DLM e ILM; el dato como activo de valor variable.
  - Ciclo de vida de los datos frente al de la base de datos.
  - Las seis etapas (creación, almacenamiento, uso y procesamiento, compartición, archivado, eliminación) y las responsabilidades del DBA en cada una.
  - Durabilidad mediante el registro de transacciones, a nivel de propósito.
  - Separación de datos calientes y fríos con particionamiento y tablespaces.
  - Heat Map y ADO en Oracle frente al enfoque explícito en PostgreSQL.
  - Eliminación lógica frente a liberación física.
  - Backup, archivado, recovery, PITR (como concepto), retención, derecho al olvido, gobernanza, clasificación, seguridad y *legal hold*.
  - Lectura (no ejecución) de los ejemplos ilustrativos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño relacional, claves y restricciones → Semanas 2 y 4 (Mes 1).
  - Roles, privilegios y autenticación → Semana 16 (PostgreSQL) y Semana 21 (Oracle).
  - Tablespaces, almacenamiento físico, `VACUUM` y autovacuum → Semana 17 (Mes 4); en Oracle, tablespaces, segmentos y espacio → Semanas 20, 25 y 34.
  - WAL, redo y archivado de registros en profundidad → Semanas 20, 29, 41 y 42.
  - Herramientas de backup y recuperación (`pg_dump`, `pg_basebackup`, RMAN, Data Pump, PITR operativo) → Semanas 40–43 (Mes 10); Semana 64.
  - Trabajos programados → Semana 22 (PostgreSQL) y Semanas 23 y 25 (Oracle).
  - Particionamiento en profundidad → Semana 67, Día 4 (Mes 17).
  - Cifrado, auditoría, protección de datos, cumplimiento y gestión de riesgos → Semanas 65 y 72.
  - No se pide escribir DDL, consultas ni comandos de backup.

---

## Sección teórica

1. Explica la idea de que el valor de un dato **no es constante en el tiempo**. Describe las cuatro situaciones de valor por las que puede pasar un mismo registro y qué problema aparece si la infraestructura ignora esa evolución.

2. Distingue el ciclo de vida de los **datos** del ciclo de vida de una **base de datos**. Usa el ejemplo de una migración de Oracle a PostgreSQL para mostrar que uno puede terminar sin que termine el otro.

3. Enumera las seis etapas del ciclo y explica por qué el material aclara que no son estrictamente secuenciales ni excluyentes.

4. ¿Por qué la etapa de **almacenamiento** se considera continua y no un momento puntual?

5. Compara **backup** y **archivado** en propósito, naturaleza, frecuencia y relación con el ciclo de vida. ¿Por qué ninguno sustituye al otro?

6. Explica qué es la **retención de datos**, quién la define y por qué el DBA no puede eliminar información de forma arbitraria. ¿Qué complejidad añade el derecho al olvido?

7. ¿Qué es un ***legal hold*** y qué implica para un proceso automatizado de eliminación?

8. Explica por qué, en la etapa de eliminación, existen en la práctica **dos momentos** distintos. Compara cómo los manifiestan PostgreSQL y Oracle según el material.

9. Explica la relación entre **gobernanza de datos**, **clasificación de datos** y el papel del DBA. ¿Por qué el material insiste en que el DBA ejecuta, pero no define unilateralmente, estas decisiones?

---

## Sección práctica

**Ejercicio 1. Ubicar la etapa y la responsabilidad.** Para cada situación, indica la etapa del ciclo de vida y una responsabilidad del DBA asociada según el material:

a) Un formulario web registra un nuevo cliente en el sistema.
b) El área de contabilidad necesita consultar, sin modificar, la tabla de facturas del área de ventas.
c) Las ventas de hace tres años casi no se consultan, pero deben conservarse.
d) Un proceso nocturno actualiza el inventario a partir de las ventas del día.
e) Han vencido los plazos de conservación de los registros de llamadas de 2015.
f) La base de datos crece un 8 % mensual y el disco está al 70 %.

**Ejercicio 2. Leer los ejemplos.** Observa estos fragmentos, del mismo nivel que los ejemplos ilustrativos del material:

```sql
-- (1)
CREATE TABLE pedidos (
    id          BIGSERIAL,
    total       NUMERIC(10,2),
    fecha       DATE NOT NULL
) PARTITION BY RANGE (fecha);

-- (2)
SELECT * FROM pedidos WHERE fecha < CURRENT_DATE - INTERVAL '7 years';
```

a) ¿Qué ventaja ofrece la estructura (1) para el archivado frente a una tabla sin particiones? Explica el mecanismo descrito en el material sin escribir comandos.
b) ¿Qué hace el fragmento (2) y qué no hace? ¿Por qué es un paso previo y no una acción de eliminación?
c) Antes de actuar sobre los registros devueltos por (2), ¿qué tres comprobaciones del material harías (política, dependencias, *legal hold*)?
*(No se pide escribir DDL ni sentencias de eliminación.)*

**Ejercicio 3. Corregir confusiones.** Explica qué concepto está mal entendido en cada afirmación y corrígela según el material:

a) "No necesitamos política de archivado: tenemos backups diarios desde hace diez años."
b) "Archivamos los pedidos de 2018, así que ya cumplimos con su eliminación."
c) "Borramos al cliente de la tabla `clientes`, así que su derecho al olvido está atendido."
d) "Hicimos un `DELETE` masivo y el disco no liberó espacio; el motor está fallando."
e) "Como DBA, decido que los registros de más de dos años ya pueden eliminarse."

**Ejercicio 4. Archivado en ambos motores.** Una empresa tiene una tabla de transacciones de 2 TB, en PostgreSQL y en Oracle, donde solo se consultan habitualmente los últimos 6 meses.

a) Describe la estrategia conceptual de separación entre datos calientes y fríos que propone el material.
b) Explica qué ofrece Oracle de forma nativa (Heat Map y ADO) y cómo debe construirse el equivalente en PostgreSQL.
c) ¿Qué verificaciones exige el material para que el archivado sea correcto (consistencia, integridad entre tablas, recuperabilidad)?

**Ejercicio 5. Tensión entre obligaciones.** Una persona solicita la eliminación de sus datos (derecho al olvido), pero parte de ellos están sujetos a una obligación legal de conservación de cinco años y, además, existe un *legal hold* por una auditoría en curso.

a) ¿Quién debe resolver esta tensión y por qué no le corresponde al DBA decidirla?
b) Una vez tomada la decisión, enumera todos los lugares donde el DBA debería verificar la presencia de esos datos según el material.
c) ¿Qué riesgo de integridad debe considerar antes de cualquier eliminación?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Crítico y frecuente, luego analítico poco frecuente, luego solo legal y finalmente sin valor ni obligación. Problemas: tablas operativas que crecen indefinidamente y degradan el rendimiento, o eliminación de datos aún exigibles. |
| T2 | El foco es la información frente al sistema que la aloja. En una migración termina el ciclo de la base Oracle, pero los datos continúan en PostgreSQL con su historia y sus obligaciones de retención. |
| T3 | Creación, almacenamiento, uso, compartición, archivado y eliminación. Un dato puede alternar entre uso y compartición, y el almacenamiento ocurre de forma continua; la secuencia es solo un marco de estudio. |
| T4 | Se extiende desde la creación hasta la eliminación: el dato debe seguir persistido y recuperable durante toda su vida. |
| T5 | Backup = copia adicional para recuperarse de fallos, periódica y transversal a todo el ciclo. Archivado = datos originales reubicados por ser fríos; es una etapa del ciclo. Uno protege frente a pérdidas y el otro organiza por valor y uso. |
| T6 | Periodo obligatorio de conservación, definido por las áreas legales o de cumplimiento. El DBA actúa conforme a la política. El derecho al olvido puede exigir eliminar antes del fin de la retención general. |
| T7 | Suspende temporalmente la eliminación programada (litigio, investigación, auditoría) aunque la retención haya vencido. El DBA debe excluir esos datos de cualquier proceso automático. |
| T8 | Eliminación lógica (el dato deja de ser visible) frente a liberación física del espacio. PostgreSQL: MVCC y recuperación del espacio con `VACUUM`/autovacuum. Oracle: reutilización más inmediata dentro del bloque, pero el *high water mark* no baja sin reorganización. |
| T9 | La gobernanza define políticas, propietarios, acceso, retención y eliminación; la clasificación por sensibilidad determina los controles de cada etapa. El DBA implementa las decisiones porque involucran a áreas legales, de seguridad y de negocio. |
| P1 | a) Creación: restricciones y garantías transaccionales. b) Compartición: roles y mínimo privilegio. c) Archivado: estrategia y recuperabilidad. d) Uso y procesamiento: concurrencia y optimización. e) Eliminación: política verificada y dependencias. f) Almacenamiento: anticipar la capacidad. |
| P2a | Permite trasladar una partición antigua a un tablespace más económico o desprenderla para archivarla, sin mover fila por fila. |
| P2b | Solo identifica los registros que superan la retención; no elimina ni archiva nada. Es una verificación previa a cualquier decisión. |
| P2c | Política de retención vigente y autorizada; dependencias referenciales con otras tablas; *legal hold* activo. |
| P3 | a) Backup no es archivado. b) Archivar no es eliminar. c) Quedan copias en backups, réplicas, exportaciones y DW. d) La eliminación lógica no libera espacio de inmediato. e) La retención la define la organización, no el DBA. |
| P4a | Separar las particiones recientes (activas) de las antiguas (frías) y llevar estas a almacenamiento de menor coste. |
| P4b | Oracle: Heat Map registra el patrón de acceso y ADO comprime o mueve automáticamente según políticas. PostgreSQL: combinación explícita de particionamiento declarativo, tablespaces en distintos medios y procesos planificados. |
| P4c | Traslado consistente (sin pérdidas ni duplicados), respeto de las relaciones padre e hija, y prueba periódica de que lo archivado sigue siendo recuperable. |
| P5a | Las áreas legales o de cumplimiento responsables; el DBA escala, porque no es una decisión puramente técnica. |
| P5b | Tabla operativa, respaldos, réplicas, exportaciones, Data Warehouse e integraciones con otros sistemas. |
| P5c | Dependencias referenciales con información que aún debe conservarse. |
