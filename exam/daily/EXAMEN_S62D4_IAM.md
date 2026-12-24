# Examen diario — Semana 62, Día 4: IAM

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 62, Día 4: *IAM*), `FUNDAMENTALS/S62D4_IAM.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database en AWS, Azure y OCI.
- **Temas incluidos (nivel de diseño y análisis de permisos):**
  - Plano de control y plano de datos.
  - Personas, aplicaciones e identidades temporales.
  - Mínimo privilegio y separación de funciones.
  - Políticas en los tres proveedores.
  - Permisos peligrosos y límites de organización.
  - Acceso de emergencia y auditoría.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Redes → Semana 62, Día 5; Terraform → Semana 63.
  - Cifrado, auditoría y secretos en profundidad → Semana 65; seguridad empresarial → Semana 72.
  - Roles de PostgreSQL y Oracle, copias en la nube (Semana 61) y Kubernetes (Semana 58) se dan por conocidos.

---

## Sección teórica

1. ¿Qué protege el plano de control y qué protege el plano de datos?

2. ¿Cómo podría alguien leer los datos sin tener usuario en la base?

3. ¿Por qué se prefieren credenciales temporales?

4. ¿Qué diferencia hay entre autenticación IAM y autorización dentro de la base?

5. En AWS, ¿qué ocurre si una política permite y otra deniega?

6. ¿Qué límite añade una SCP? ¿Concede permisos?

7. ¿Por qué se separan base, claves y copias entre personas?

8. ¿Qué es un acceso justo a tiempo?

9. ¿Por qué no deben compartirse las cuentas de DBA?

---

## Sección práctica

**Ejercicio 1. Valorar permisos.** Explica el daño posible y un control:

a) `rds:DeleteDBInstance`
b) `rds:ModifyDBSnapshotAttribute`
c) `rds:RestoreDBInstanceFromDBSnapshot`
d) `kms:ScheduleKeyDeletion`
e) `rds-db:connect` sobre `*`
f) `secretsmanager:GetSecretValue` sobre `*`

**Ejercicio 2. Leer una política.** Un operador tiene estos permisos:

```json
[
  {"Effect": "Allow", "Action": "rds:*", "Resource": "*",
   "Condition": {"StringEquals": {"aws:ResourceTag/equipo": "dba"}}},
  {"Effect": "Deny", "Action": ["rds:DeleteDBInstance", "rds:DeleteDBSnapshot"], "Resource": "*"}
]
```

a) ¿Puede reiniciar una instancia con la etiqueta `equipo=dba`?
b) ¿Y una con `equipo=erp`?
c) ¿Puede borrar una instantánea de su equipo?
d) ¿Puede compartir una instantánea de su equipo con otra cuenta? ¿Qué cambias?
e) Reescribe la política con menos permisos y MFA para operar.

**Ejercicio 3. Diseñar los accesos.** Hay dos DBAs, un auditor, una aplicación y un responsable de copias.

a) Define un rol para cada uno, con sus límites.
b) ¿Qué está siempre activo y qué requiere aprobación?
c) ¿Quién puede borrar copias? Justifica.
d) Un DBA deja la empresa. Compara la baja con cuentas personales federadas y con una cuenta compartida.
e) Escribe en OCI una política que permita operar bases de un compartimento, sin administrarlas por completo.

**Ejercicio 4. Eliminar contraseñas.** Una aplicación en Kubernetes guarda la clave de RDS en una variable.

a) Describe el recorrido con identidad de aplicación hasta la conexión.
b) Escribe el permiso IAM para un solo usuario de una sola base.
c) Escribe los permisos en PostgreSQL.
d) El token dura 15 minutos. ¿Se corta una conexión ya abierta? ¿Qué hace el pool?
e) Otra aplicación antigua no admite tokens. ¿Qué alternativa propones?

**Ejercicio 5. Responder a un incidente.** A las 02:14, una clave de un script comparte una instantánea de producción con una cuenta desconocida.

a) ¿Qué haces en los primeros 15 minutos?
b) ¿Dónde compruebas quién, desde dónde y qué más hizo?
c) ¿El cifrado con clave propia habría ayudado? Explica.
d) Propón tres controles que lo habrían impedido y uno que lo habría detectado.
e) El sistema de acceso único está caído durante un desastre. Diseña el acceso de emergencia.
f) ¿Qué revisas cada trimestre?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Recursos de la nube; datos dentro del motor. |
| T2 | Restaurando o compartiendo una instantánea. |
| T3 | Caducan y no se guardan en archivos. |
| T4 | Demuestra quién es; los roles deciden qué puede hacer. |
| T5 | Gana la denegación explícita. |
| T6 | Limita el máximo; no concede nada. |
| T7 | Una sola cuenta no puede destruir datos y recuperación. |
| T8 | Permiso temporal, aprobado y registrado. |
| T9 | Se pierde quién hizo cada acción y es difícil retirar el acceso. |
| P1 | a) Pérdida de la base: protección y acceso temporal. b) Fuga: denegar y avisar. c) Leer una copia: limitar destino y permiso. d) Copias irrecuperables: custodio separado. e) Entrar con cualquier usuario: recurso concreto. f) Leer todas las claves: secreto concreto. |
| P2 | a) Sí. b) No, por esta política. c) No: hay denegación. d) Sí: añadir denegación de compartir. e) Lectura general, pocas acciones con etiqueta y MFA, y denegaciones. |
| P3 | a) Operación, lectura, datos mínimos y custodia. b) Lectura; cambios de producción. c) Solo el custodio, y nadie si son inmutables. d) Una baja central; cambiar la clave de todos y perder rastro. e) `Allow group ... to use database-family in compartment ...`. |
| P4 | a) ServiceAccount, rol temporal, token y conexión TLS. b) `rds-db:connect` con recurso y usuario concretos. c) `LOGIN`, `rds_iam` y rol de aplicación. d) No: el token se comprueba al conectar; generar otro para nuevas conexiones. e) Gestor de secretos con rotación e identidad propia. |
| P5 | a) Dejar de compartir, anular la clave, conservar pruebas y avisar. b) CloudTrail e IAM. c) Sí, si la otra cuenta no puede usar la clave. d) Identidad temporal, mínimo privilegio y SCP; alerta del evento. e) Cuenta custodiada, MFA, aviso, prueba y revisión. f) Permisos sin uso, bajas, claves antiguas y excepciones. |
