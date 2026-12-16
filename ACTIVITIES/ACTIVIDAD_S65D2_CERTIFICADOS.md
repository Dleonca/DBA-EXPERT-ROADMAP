# Actividad práctica — Semana 65, Día 2: Certificados

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S65D2_CERTIFICADOS.md`).

## 1. Modos de verificación

Explica qué protege cada valor de `sslmode` en PostgreSQL (`disable`, `prefer`, `require`, `verify-ca`, `verify-full`) y frente a qué ataque es vulnerable. Una aplicación usa `sslmode=require` y el equipo afirma que "la conexión es segura". Analiza la afirmación y propone la configuración correcta, incluido el equivalente en Oracle (`SSL_SERVER_DN_MATCH`).

## 2. Nombres y alta disponibilidad

Un clúster PostgreSQL con Patroni se accede por `pg-erp.empresa.local` (HAProxy), por los nombres de cada nodo y, tras un failover, por un nombre de DR en otra región. Diseña los nombres que debe incluir el SAN del certificado y explica qué ocurriría con `verify-full` si falta alguno.

## 3. Ciclo de vida

a) Compara las fuentes de certificados del material (autofirmados, CA interna, Vault PKI, cert-manager, CA pública) y elige una para la plataforma justificando.
b) Diseña la emisión y renovación automática con certificados de corta duración y recarga sin reinicio.
c) Diseña la supervisión de la caducidad con alertas anticipadas.
d) Explica qué ocurre cuando un proveedor cloud rota su CA y qué deben hacer los clientes.
e) Explica qué se puede hacer cuando un certificado debe revocarse.

## 4. mTLS y errores

a) Diseña la autenticación mutua (mTLS) para la replicación entre nodos PostgreSQL y explica ventajas y precauciones de autenticar con certificados.
b) Diseña el wallet del servidor y el listener TCPS de Oracle.
c) Para cada error, explica la causa: PostgreSQL no arranca con SSL por los permisos de la clave privada; un cliente falla tras renovar el certificado del servidor porque no confía en la nueva CA intermedia; un certificado caducado detiene la aplicación un lunes.
d) Indica qué versión mínima de TLS y qué algoritmos aceptarías.
