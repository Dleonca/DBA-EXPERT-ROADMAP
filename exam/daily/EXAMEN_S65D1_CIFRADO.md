# Examen diario — Semana 65, Día 1: Cifrado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 65, Día 1: *Cifrado*), `FUNDAMENTALS/S65D1_CIFRADO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y riesgo):**
  - Cifrado en reposo por capas.
  - Cifrado en tránsito.
  - Claves, rotación y recuperación.
  - Oracle TDE y opciones en PostgreSQL.
  - Cifrado de columnas y de copias.
  - Contraseñas de usuarios.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Certificados en detalle → Semana 65, Día 2; auditoría → Día 3; bastionado → Día 4; gestión de secretos → Día 5.
  - Cumplimiento y protección de datos → Semana 72.
  - Copias con pgBackRest y RMAN (Semanas 40 a 43), recuperación ante desastres (Semana 51) y KMS en la nube (Semanas 61 y 62) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre cifrado y hash?

2. ¿Por qué una contraseña se guarda con hash y no cifrada?

3. ¿Qué es el cifrado de sobre y qué ventaja da al rotar?

4. ¿Por qué el cifrado de disco no protege frente a una cuenta de base de datos robada?

5. ¿Qué protege TDE y qué ve un usuario con permiso de lectura?

6. ¿Qué opciones tiene PostgreSQL comunitario si no incluye TDE?

7. ¿Qué se pierde al cifrar una columna desde la aplicación?

8. ¿Por qué no debes guardar juntas las copias y sus claves?

9. ¿Qué ocurre si se elimina la clave de KMS de una base y de sus copias?

---

## Sección práctica

**Ejercicio 1. Relacionar amenaza y protección.** Indica qué medida ayuda y cuál no:

a) Roban un disco del centro de datos
b) Alguien escucha el tráfico entre la aplicación y la base
c) Un DBA lee números de cuenta con `SELECT`
d) Copian un volcado de `pg_dump` desde un servidor de archivos
e) Una inyección SQL usa la cuenta de la aplicación

**Ejercicio 2. Cifrar con Oracle TDE.**

a) Ordena: abrir el keystore, cifrar el tablespace, crear el keystore, crear la clave maestra, configurar su ubicación.
b) Escribe la orden que cifra `datos_fact` en línea con AES256.
c) Escribe dos consultas para comprobar el resultado.
d) ¿Qué ventaja y qué riesgo tiene *auto-login*?
e) ¿Qué licencia debes revisar?

**Ejercicio 3. Proteger PostgreSQL.**

a) Escribe los parámetros para TLS 1.2 como mínimo y contraseñas SCRAM.
b) Escribe reglas de `pg_hba.conf` para `app_erp` desde `10.40.16.0/20`, solo con TLS, y rechaza el resto.
c) Un usuario conserva una contraseña MD5 tras cambiar el parámetro. ¿Por qué y qué haces?
d) ¿Cómo cifras los datos en disco?
e) ¿Cómo cifras las copias de pgBackRest y dónde guardas la clave?

**Ejercicio 4. Cifrar una columna.** Los IBAN se guardan con `pgcrypto` y se buscan por valor exacto.

a) ¿Para qué se guarda también un HMAC?
b) ¿Por qué el HMAC usa otra clave?
c) ¿Qué búsquedas dejan de funcionar bien?
d) La clave se pasa en la sesión y `log_statement` vale `all`. ¿Qué riesgo hay?
e) ¿Qué cambia si cifra la propia aplicación?

**Ejercicio 5. Resolver situaciones.**

a) La base Oracle de recuperación arranca, pero no puede leer un tablespace. Las copias son correctas. ¿Qué falta?
b) Tras rotar la clave maestra, un compañero quiere borrar los keystores antiguos. Responde.
c) Una auditoría pide «recifrar 8 TB cada año» al rotar la clave maestra. Explica qué se recifra en realidad.
d) Se programa por error la eliminación de una clave de KMS. ¿Qué haces y qué controles faltaban?
e) Diseña la protección de una tabla con tarjetas: reposo, tránsito, copias, claves y entornos de prueba.
f) ¿Cómo pruebas que las copias cifradas se pueden recuperar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El cifrado se revierte con la clave; el hash no. |
| T2 | Solo hay que comprobarla; así no se puede recuperar. |
| T3 | Una clave maestra cifra las de datos: rotarla no exige recifrar todo. |
| T4 | La sesión recibe los datos descifrados. |
| T5 | Archivos y copias; ve los datos en claro. |
| T6 | Volumen, productos de terceros, `pgcrypto` o aplicación. |
| T7 | Rangos, ordenación e índices normales. |
| T8 | Quien roba el conjunto puede leerlo. |
| T9 | Los datos dejan de ser legibles. |
| P1 | a) Volumen o TDE; no TLS. b) TLS; no TDE. c) Cifrar en la aplicación; no TDE. d) Cifrar el archivo o destino; TDE no lo garantiza. e) Consultas seguras y privilegios; el cifrado apenas ayuda. |
| P2 | a) Ubicación, keystore, abrir, clave y tablespace. b) `ALTER TABLESPACE ... ENCRYPTION ONLINE USING 'AES256' ENCRYPT`. c) Vistas del keystore y de tablespaces. d) Abre solo; el archivo vale como la clave. e) Advanced Security, salvo servicios que la incluyen. |
| P3 | a) `ssl`, archivos, versión mínima y `password_encryption`. b) `hostssl` con SCRAM y rechazo final. c) No se convierte: definirla de nuevo. d) LUKS o volumen con KMS. e) `repo1-cipher-type`; gestor de secretos con copia aparte. |
| P4 | a) Buscar sin descifrar todo. b) Una fuga no compromete ambos usos. c) Rangos, orden y texto parcial. d) La clave puede quedar en el log. e) La base nunca recibe clave ni valor en claro. |
| P5 | a) El keystore o el acceso a sus claves. b) No: copias antiguas pueden necesitarlos. c) Las claves de tablespace; los datos requieren otra operación. d) Cancelar en plazo, revisar acceso y alertar. e) TLS, TDE o volumen, columna o token, claves separadas y datos enmascarados. f) Restaurar en otro servidor usando solo las claves custodiadas. |
