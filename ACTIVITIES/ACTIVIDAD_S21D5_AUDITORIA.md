# Actividad práctica — Semana 21, Día 5: Auditoría

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S21D5_AUDITORIA.md`).

1. **Estrategia de auditoría.** Un banco debe cumplir estos requisitos de auditoría. Para cada uno, diseña la política adecuada (auditoría unificada con condición, política predefinida, auditoría de usuarios administrativos o auditoría de grano fino con `DBMS_FGA`) y justifica:
   - a) Registrar todas las sentencias que ejecutan los administradores.
   - b) Registrar quién consulta la columna `saldo` de la tabla `cuenta` cuando el saldo supera 100 000.
   - c) Registrar los inicios de sesión fallidos.
   - d) Detectar cuándo la cuenta de la aplicación se conecta desde un programa que no es el servidor de aplicaciones.
   - e) Registrar los cambios de estructura (DDL) en el esquema de producción.

2. **Modo mixto o modo puro.** Explica la diferencia entre la auditoría unificada y la tradicional, y entre el modo mixto y el modo puro de la auditoría unificada. Describe cómo comprobarías en qué modo está una base y qué políticas están activas, y qué implicaría pasar a modo puro en una base heredada que usa la auditoría tradicional.

3. **Rendimiento y volumen.** Una política que audita todos los `SELECT` sobre la base genera millones de registros por día y el tablespace se llena. Explica el impacto en el rendimiento de evaluar y registrar cada sentencia auditada y cómo rediseñarías las políticas para auditar solo lo necesario (condiciones, objetos concretos, acciones concretas). Describe cómo medirías el volumen generado por cada política.

4. **Ciclo de vida y protección del registro.** Diseña la gestión del registro unificado: tablespace propio, archivado periódico fuera de la base, purga con `DBMS_AUDIT_MGMT` con marca de tiempo de archivado, y protección del registro frente a los propios administradores. Explica qué auditoría es obligatoria y no puede desactivarse. Por último, compara la auditoría de Oracle con las opciones de PostgreSQL estudiadas antes (registro del servidor frente a una extensión de auditoría).
