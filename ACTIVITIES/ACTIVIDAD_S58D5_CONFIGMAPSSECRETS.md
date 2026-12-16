# Actividad práctica — Semana 58, Día 5: ConfigMaps y Secrets

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S58D5_CONFIGMAPS_Y_SECRETS.md`).

## 1. ¿ConfigMap o Secret?

Clasifica cada elemento y justifica cómo lo consumirías (variable de entorno o archivo montado):

a) Parámetros de `postgresql.conf` del clúster.
b) Contraseña del superusuario.
c) Certificado y clave privada TLS del servidor.
d) Reglas de `pg_hba.conf`.
e) Credenciales del repositorio de backups.
f) Wallet de Oracle.

## 2. Mitos y riesgos

Explica por qué cada afirmación es falsa o incompleta:

a) "Los Secrets están cifrados porque están en base64."
b) "Solo quien tiene `get` sobre Secrets puede leerlos."
c) "Si cambio el ConfigMap, PostgreSQL aplica el cambio al instante."
d) "Puedo guardar los Secrets en Git porque el repositorio es privado."
e) "Un backup de etcd no contiene información sensible."

## 3. Gestión profesional de secretos

Diseña la gestión de secretos de bases de datos en un clúster: cifrado en reposo de etcd (KMS), RBAC por namespace, auditoría, gestor externo (External Secrets, CSI o Vault) o Secrets cifrados (Sealed Secrets o SOPS) para GitOps, y qué Secrets crea el operador y quién accede a ellos.

## 4. Rotación y certificados

a) Diseña una rotación de la contraseña de la aplicación sin interrupción usando dos usuarios alternos.
b) Diseña la emisión y renovación de certificados TLS con cert-manager incluyendo los nombres de los Services.
c) Explica cómo se propaga un cambio a un volumen montado, qué no se actualiza (variables de entorno, `subPath`) y cuándo hace falta recargar o reiniciar PostgreSQL.
d) Explica qué limitación de tamaño tienen ConfigMaps y Secrets.
