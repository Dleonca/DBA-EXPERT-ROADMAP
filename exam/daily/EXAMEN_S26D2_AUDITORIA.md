# Examen diario — Semana 26, Día 2: Auditoría

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 26, Día 2: *Auditoría*), `FUNDAMENTALS/S26D2_AUDITORIA.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño de controles y evidencias):**
  - Diferencia entre registro operativo, auditoría, monitoreo de seguridad, controles y evidencias.
  - Marcos de referencia (visión general) y mapa de controles técnicos.
  - Política de auditoría común para ambos motores.
  - Protección del registro; evaluación de la configuración (CIS, DBSAT, STIG).
  - Revisión periódica de accesos; revisión de eventos de auditoría.
  - Accesos privilegiados; privacidad en los propios registros.
  - Comparación de capacidades de auditoría.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diagnóstico → Semana 26, Día 3; procedimientos operativos → Día 4.
  - Auditoría de copias de seguridad → Semana 52; observabilidad centralizada → Semana 60; IAM → Semana 62.
  - TDE, Database Vault, Audit Vault y cumplimiento en profundidad → Semanas 65 y 72.
  - Sintaxis de políticas unificadas (ya evaluada en la Semana 21, Día 5) y de roles (Semana 16) se da por conocida.
  - No se evalúa la interpretación legal de ninguna norma.

---

## Sección teórica

1. Distingue registro operativo, auditoría, monitoreo de seguridad y evidencia, con un ejemplo de cada uno.

2. ¿Qué papel tiene el DBA respecto a los marcos normativos y quién determina cuáles aplican a cada base?

3. Explica la separación de funciones aplicada a la auditoría. ¿Por qué el administrador auditado no debe controlar el registro?

4. ¿Por qué hay que alertar también sobre la ausencia de eventos de auditoría esperados?

5. ¿Por qué normalmente no se audita toda la actividad de las cuentas de aplicación? ¿Qué se audita en su lugar?

6. Compara las capacidades de auditoría de PostgreSQL y Oracle en mecanismo, condiciones, grano fino y protección frente al administrador.

7. ¿Qué diferencia hay entre un CIS Benchmark y DBSAT?

8. ¿Qué riesgos de privacidad tienen los propios registros de auditoría y cómo se mitigan en cada motor?

9. ¿Por qué la sincronización horaria es un control de auditoría?

---

## Sección práctica

**Ejercicio 1. Política común.** Define, para ambos motores, cómo auditarías:

a) Inicios de sesión fallidos.
b) Toda la actividad de las cuentas de DBA.
c) Cambios de cuentas y privilegios.
d) DDL en producción.
e) Lecturas de la tabla de salarios desde fuera de la aplicación.
f) Exportaciones masivas de datos.
g) Cambios en la configuración de la auditoría.

**Ejercicio 2. Revisión de accesos.** Hay que realizar la revisión trimestral de una base con 180 cuentas.

a) Describe los pasos y quién interviene en cada uno.
b) ¿Qué datos extraerías por cuenta? ¿Qué dato no ofrece PostgreSQL de forma nativa y cómo lo obtendrías?
c) Un responsable no responde en el plazo. ¿Qué haces con esas cuentas?
d) ¿Qué evidencias conservarías?
e) ¿Con qué frecuencia revisarías las cuentas privilegiadas y por qué?

**Ejercicio 3. Hallazgos.** Un auditor presenta estos hallazgos. Valora el riesgo y propón la corrección:

a) Cuatro DBA comparten la contraseña de `SYS` y de `postgres`.
b) `pg_hba.conf` contiene `host all all 10.0.0.0/8 trust`.
c) Los registros de pgAudit se guardan solo en el propio servidor, con acceso de los DBA.
d) `APP_USER` tiene el rol `DBA` en Oracle.
e) Los registros contienen números de documento en los parámetros de las sentencias.
f) Un DDL en producción de hace un mes no corresponde a ningún cambio aprobado.
g) No hay constancia de pruebas de restauración.

**Ejercicio 4. Protección del registro.** Diseña el tratamiento de los registros de auditoría de 25 bases.

a) ¿Dónde y cómo los enviarías?
b) ¿Quién tendría acceso de lectura y quién de escritura?
c) Define cinco reglas automáticas de detección.
d) ¿Cómo contrastarías la actividad privilegiada con los cambios aprobados?
e) ¿Cómo fijarías la retención?

**Ejercicio 5. Accesos privilegiados.** Diseña el modelo de acceso de los DBA.

a) ¿Cómo trabajarían con cuentas personales en cada motor?
b) ¿Cuándo se permite usar `postgres` o `SYS` y con qué control?
c) Indica el privilegio específico, en lugar de superusuario, para: monitoreo, copias, cancelar sesiones y gestionar Data Guard.
d) ¿Cómo gestionarías una credencial de emergencia?
e) ¿Qué evidencia demostraría que el modelo se cumple?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Diagnóstico (registro del servidor, *alert log*); rendición de cuentas (pgAudit, auditoría unificada); detección casi en tiempo real (reglas en un SIEM); demostración de que un control funciona (informes, actas). |
| T2 | Traducirlos en controles técnicos y aportar evidencias; los determina el área de cumplimiento. |
| T3 | Quien administra no debe poder alterar ni borrar lo que registra su actividad: envío externo, `AUDIT_ADMIN`/`AUDIT_VIEWER`. |
| T4 | Una auditoría desactivada o interrumpida no genera errores, solo silencio. |
| T5 | Por volumen y poco valor. Lo que sale de su patrón y el acceso a objetos sensibles desde fuera de la aplicación. |
| T6 | Extensión sobre el registro frente a nativa; por rol y objeto frente a `WHEN`; no nativo frente a FGA; envío externo frente a separación de funciones y auditoría obligatoria (además del envío). |
| T7 | Lista de comprobaciones de configuración segura por motor y versión frente a herramienta de Oracle que recopila configuración, usuarios y privilegios e informa de hallazgos. |
| T8 | Datos personales y contraseñas en sentencias y parámetros: `log_parameter_max_length = 0`, `pgaudit.log_parameter = off`, `\password`; valorar `SQL_BINDS`. Acceso restringido y retención ajustada. |
| T9 | Sin una hora común no se pueden correlacionar eventos ni sostener una cronología. |
| P1 | a) `FATAL` de autenticación / `ORA_LOGON_FAILURES`. b) pgAudit por rol / `ACTIONS ALL ONLY TOPLEVEL` por usuario. c) Clase `ROLE` / `ORA_ACCOUNT_MGMT`, `ORA_SECURECONFIG`. d) Clase `DDL` / política de acciones DDL. e) pgAudit de objeto / política por objeto con condición o FGA. f) Conexiones de `pg_dump` y `COPY TO` / componente `DATAPUMP`. g) Alertas sobre parámetros / auditoría obligatoria. |
| P2 | a) Extraer (DBA) → enviar y validar (responsables) → ejecutar (DBA) → evidenciar. b) Roles y privilegios efectivos, estado, autenticación, último acceso: PostgreSQL no lo registra; desde los registros de conexión. c) Escalar y retirar o bloquear los no confirmados según la política. d) Extracción, respuestas y cambios. e) Más frecuente: mayor impacto. |
| P3 | a) Alto: sin trazabilidad; cuentas personales y genéricas solo en emergencia. b) Crítico: acceso sin autenticación; SCRAM/TLS y reglas específicas. c) Alto: el auditado puede alterarlos; envío externo. d) Alto: privilegios mínimos por rol. e) Medio/alto: no registrar parámetros, restringir y depurar. f) Alto: investigar y documentar; reforzar la gestión de cambios. g) Alto: copias no demostradas; programar ensayos. |
| P4 | a) Repositorio central o inmutable, casi en tiempo real, con *buffer*. b) Lectura: auditores y seguridad; los DBA sin escritura ni borrado. c) P. ej.: ráfagas de fallos, actividad privilegiada fuera de horario, privilegios elevados, acceso sensible desde orígenes no previstos, auditoría desactivada o silenciosa. d) Cada DDL o cambio de privilegios con un cambio aprobado. e) La que exija la norma, ni más ni menos. |
| P5 | a) Rol personal con `SET ROLE` / cuenta personal con privilegios o *proxy*. b) Emergencias y tareas que lo exigen, con acceso local y auditado. c) `pg_monitor` / `SELECT_CATALOG_ROLE`; `SYSBACKUP` (o `REPLICATION`); `pg_signal_backend`; `SYSDG`. d) Custodiada, con uso registrado y rotación posterior. e) Registros sin uso de cuentas genéricas salvo casos justificados, revisiones de accesos. |
