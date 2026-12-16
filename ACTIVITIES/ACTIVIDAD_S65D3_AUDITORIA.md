# Actividad práctica — Semana 65, Día 3: Auditoría

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S65D3_AUDITORIA.md`).

## 1. Política de auditoría basada en riesgo

Diseña la política de auditoría mínima de una base con datos de clientes y pagos: autenticación (éxitos y fallos), cambios de privilegios, DDL, acciones administrativas, accesos a datos sensibles, exportaciones y cambios en la propia auditoría. Indica qué campos debe tener cada registro y explica por qué no auditarías todo.

## 2. Implementación por motor

a) Diseña la configuración de pgAudit combinando auditoría de sesión y de objetos (rol auditor) para la tabla `pagos`. Explica la diferencia entre ambos modos.
b) Diseña las políticas de Unified Auditing en Oracle (predefinidas, propias y condicionales) y una política de Fine-Grained Auditing sobre columnas sensibles.
c) Explica qué ocurre con la auditoría tradicional de Oracle en 23ai.
d) Explica cómo cambia la auditoría en servicios gestionados.

## 3. Protección de los registros

Diseña la centralización y protección de la auditoría: envío inmediato fuera del servidor, almacén inmutable con acceso restringido, purga en origen solo de lo enviado, segregación de funciones y alertas en el SIEM (incluida la ausencia de registros). Explica cómo podría un superusuario o SYSDBA evadir la auditoría y qué controles externos lo compensan.

## 4. Volumen, privacidad y cumplimiento

a) Explica el impacto en rendimiento y volumen de `log_statement = 'all'` y `pgaudit.log = 'all'`, y cómo lo medirías.
b) Explica qué datos personales pueden aparecer en los registros y cómo minimizarlos.
c) Diseña tres reglas de alerta del SIEM sobre la auditoría de bases de datos.
d) Relaciona la política con un ejemplo de requisito de cumplimiento del material.
