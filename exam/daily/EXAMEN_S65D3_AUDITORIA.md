# Examen diario — Semana 65, Día 3: Auditoría

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 65, Día 3: *Auditoría*), `FUNDAMENTALS/S65D3_AUDITORIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y aplicación):**
  - Qué eventos auditar.
  - pgAudit de sesión y de objetos.
  - Auditoría unificada de Oracle.
  - Auditoría por condición.
  - Envío, protección y purga de registros.
  - Volumen, privacidad y alertas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Bastionado → Semana 65, Día 4; gestión de secretos → Día 5; auditoría de infraestructura → Día 6 (no se evalúa).
  - Gestión de incidentes → Semana 70; auditorías y cumplimiento → Semana 72.
  - Roles y privilegios, logs centralizados y alertas (Semana 60), IAM (Semana 62) y cifrado (Semana 65, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué preguntas debe poder responder un registro de auditoría?

2. ¿Por qué no conviene auditar todo?

3. ¿Por qué una cuenta compartida reduce el valor de la auditoría?

4. ¿Qué diferencia hay entre auditoría de sesión y de objetos en pgAudit?

5. ¿Qué limitación tiene `log_statement` frente a pgAudit?

6. ¿Qué diferencia hay entre crear y activar una política en Oracle?

7. ¿Qué permite la auditoría por condición (`DBMS_FGA`)?

8. ¿Por qué los registros deben salir pronto del servidor?

9. ¿Por qué la ausencia de registros también debe generar una alerta?

---

## Sección práctica

**Ejercicio 1. Decidir qué auditar.** Indica prioridad y mecanismo en PostgreSQL y en Oracle:

a) Inicios de sesión fallidos
b) Concesión del rol DBA
c) Consultas a la tabla de nóminas
d) Borrado de una tabla
e) Todas las consultas de un catálogo público de productos

**Ejercicio 2. Configurar pgAudit.** Interesan los cambios de roles y estructura, las lecturas y borrados de `rrhh.nominas` y toda la actividad de `dba_lopez`.

a) Escribe los parámetros generales. ¿Cuál necesita reinicio?
b) Escribe la auditoría de objetos de `rrhh.nominas`.
c) Escribe la auditoría completa de `dba_lopez`.
d) Con esa configuración, ¿queda registrado un `INSERT` de la aplicación en `rrhh.nominas`? Explica.
e) ¿Por qué se deja `pgaudit.log_parameter` desactivado?

**Ejercicio 3. Configurar Oracle.**

a) Activa la política de fallos de inicio de sesión, solo para los fallos.
b) Crea y activa una política que registre lecturas y cambios en `rrhh.nominas`.
c) Limita la auditoría a accesos desde fuera de `10.40.16.10`. Explica qué ventaja y qué riesgo tiene.
d) Crea una auditoría por condición para salarios mayores de 100.000.
e) Escribe la consulta de políticas activas.

**Ejercicio 4. Calcular el volumen.** Cada registro ocupa 500 bytes. Usa 1 GB = 1.000.000.000 bytes.

a) Auditar todos los `SELECT` produce 2.000 registros por segundo. Calcula los GB diarios.
b) Auditar solo las tablas sensibles produce 5 por segundo. Calcula los MB diarios.
c) Calcula el espacio de cada opción durante 365 días.
d) ¿Qué opción eliges y qué dejas de ver?
e) ¿Qué datos personales pueden aparecer en los registros y cómo lo evitas?

**Ejercicio 5. Investigar y proteger.**

a) `app_erp` se conectó con `psql` a las 02:00 y leyó nóminas. ¿Qué datos reúnes y con quién hablas?
b) Un superusuario ejecuta `ALTER ROLE dba_lopez RESET pgaudit.log`. ¿Cómo lo detectas?
c) Una base no envía registros desde hace 40 minutos. Da tres causas posibles.
d) Escribe el orden correcto para purgar la auditoría de Oracle sin perder evidencias.
e) ¿Quién debe administrar los registros y por qué no el mismo DBA?
f) Escribe cinco reglas de alerta con su urgencia.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Quién, qué, cuándo, desde dónde, sobre qué y con qué resultado. |
| T2 | Cuesta rendimiento y espacio, y oculta lo importante. |
| T3 | No identifica a la persona. |
| T4 | Por tipo de sentencia; por objeto y privilegio. |
| T5 | No detalla objetos ni sentencias dentro de funciones. |
| T6 | Definirla no registra nada hasta aplicarla. |
| T7 | Registrar solo ciertas filas o columnas. |
| T8 | Quien controla el servidor podría borrarlos. |
| T9 | Puede estar desactivada o rota. |
| P1 | a) Alta: log de conexiones y política predefinida. b) Muy alta: clase `role` y gestión de cuentas. c) Alta: objetos y política o FGA. d) Alta: `ddl` y política de acciones. e) Baja: normalmente no se audita. |
| P2 | a) `pgaudit.log`, `pgaudit.role`, conexiones y prefijo; `shared_preload_libraries` exige reinicio. b) Rol sin acceso y `SELECT` y `DELETE` concedidos. c) `ALTER ROLE ... SET pgaudit.log = 'all'`. d) No: el auditor no tiene `INSERT` ni se audita esa clase. e) Podría guardar valores personales. |
| P3 | a) `AUDIT POLICY ... WHENEVER NOT SUCCESSFUL`. b) Dos sentencias: crear y activar. c) Condición con `SYS_CONTEXT`; menos volumen, pero no ve abusos desde la aplicación. d) `DBMS_FGA.ADD_POLICY` con condición y columnas. e) `AUDIT_UNIFIED_ENABLED_POLICIES`. |
| P4 | a) 86,4 GB. b) 216 MB. c) Unos 31.536 GB y 78,8 GB. d) La segunda; lecturas de tablas no sensibles. e) Valores en el texto: parámetros, no registrarlos y limitar acceso. |
| P5 | a) Origen, programa, usuario externo, consultas y volumen; seguridad y responsable de la aplicación. b) La clase `role` y una alerta sobre cambios de auditoría. c) Desactivada, envío caído, disco, red o servidor parado. d) Enviar, comprobar recepción, marcar fecha y purgar hasta ella. e) Un equipo separado: el auditado no debe alterarlos. f) Fallos repetidos, privilegios, cambios de auditoría, acceso sensible y ausencia de datos. |
