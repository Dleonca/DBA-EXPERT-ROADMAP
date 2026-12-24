# Examen diario — Semana 65, Día 2: Certificados

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 65, Día 2: *Certificados*), `FUNDAMENTALS/S65D2_CERTIFICADOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Contenido y cadena de confianza.
  - Verificación del servidor.
  - Certificados de cliente.
  - Wallets y TCPS en Oracle.
  - Renovación, caducidad y revocación.
  - Nombres y alta disponibilidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditoría → Semana 65, Día 3; bastionado → Día 4; gestión de secretos → Día 5.
  - Cumplimiento → Semana 72.
  - Cifrado (Semana 65, Día 1), replicación (Semana 44), cert-manager (Semana 58), alertas (Semana 60) y redes en la nube (Semana 62) se dan por conocidos.

---

## Sección teórica

1. ¿Qué relación tienen la clave privada, el certificado y la CA?

2. ¿Por qué los nombres deben estar en el SAN?

3. ¿Para qué se usa una CA intermedia?

4. ¿Qué diferencia hay entre `require`, `verify-ca` y `verify-full`?

5. ¿Por qué cifrar sin verificar el servidor no basta?

6. ¿Qué añade un certificado de cliente?

7. ¿Qué ocurre con las conexiones abiertas al recargar un certificado en PostgreSQL?

8. ¿Por qué conviene usar certificados de corta duración?

9. ¿Por qué conviene vigilar el certificado que sirve la base y no solo el archivo?

---

## Sección práctica

**Ejercicio 1. Predecir el resultado.** El certificado contiene `DNS:pg-erp.example.com`. El cliente usa `verify-full`, salvo que se indique otra cosa:

a) Se conecta a `pg-erp.example.com` y confía en la CA
b) Se conecta a la dirección IP
c) No tiene la CA instalada
d) Usa `sslmode=require`, sin CA, contra un servidor falso
e) El certificado caducó ayer

**Ejercicio 2. Crear un certificado de servidor.** El clúster tiene los nodos `db01` y `db02` y el nombre de servicio `pg-erp-rw`, en `example.com`.

a) Escribe el SAN del certificado de cada nodo.
b) ¿Por qué el nombre de servicio va en ambos?
c) ¿Qué uso extendido lleva?
d) ¿Qué archivos entregas al servidor y cuáles al cliente?
e) ¿Qué permisos tiene la clave? ¿Qué ocurre si todos la pueden leer?

**Ejercicio 3. Configurar PostgreSQL.**

a) Escribe los parámetros del servidor, incluida la CA de clientes.
b) Escribe una regla que exija contraseña y certificado para `app_erp`.
c) Escribe una regla de replicación solo con certificado y su asignación en `pg_ident.conf`.
d) Escribe la cadena de conexión de `app_erp`, con todo lo que exige la regla.
e) Escribe la consulta que muestra si la sesión usa TLS.

**Ejercicio 4. Configurar Oracle.**

a) Ordena: importar el certificado firmado, crear el wallet, importar la CA, exportar la solicitud, generar la clave.
b) Escribe la dirección TCPS del listener en el puerto 2484.
c) ¿Qué controla `SSL_CLIENT_AUTHENTICATION`?
d) ¿Qué controla `SSL_SERVER_DN_MATCH` y quién hace esa comprobación?
e) ¿Cuándo retiras el puerto TCP sin cifrar?

**Ejercicio 5. Diagnosticar y planificar.**

a) `certificate does not match host name` aparece solo después de un cambio de primario. Explica.
b) `certificate verify failed` aparece en un solo cliente. ¿Qué dos causas compruebas?
c) Se emitió un certificado de 90 días el 1 de octubre. ¿Cuándo caduca y cuándo salta una alerta de 21 días?
d) El archivo es nuevo, pero los clientes reciben el antiguo. ¿Qué falta?
e) Se filtró la clave de una réplica. Escribe los pasos.
f) RDS anuncia un cambio de CA. ¿Qué preparas y en qué orden?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La clave demuestra la identidad que el certificado declara y la CA firma. |
| T2 | El cliente compara con ellos el host usado. |
| T3 | Emite a diario sin exponer la raíz. |
| T4 | Cifra; añade la CA; añade también el nombre. |
| T5 | Se puede cifrar la conexión con un impostor. |
| T6 | El servidor comprueba también la identidad del cliente. |
| T7 | Siguen; las nuevas usan el nuevo. |
| T8 | Limitan una fuga y obligan a automatizar. |
| T9 | El archivo puede estar renovado y el servicio usar el anterior. |
| P1 | a) Conecta. b) Falla: esa IP no figura. c) Falla. d) Puede conectar: no comprueba identidad. e) Falla. |
| P2 | a) Nombre propio y nombre de servicio. b) Cualquiera puede ser primario. c) `serverAuth`. d) Certificado, intermedias y clave; al cliente, solo la CA. e) `0600`; PostgreSQL no arranca con esa clave. |
| P3 | a) `ssl`, certificado, clave, CA y versión mínima. b) `hostssl`, SCRAM y `clientcert=verify-full`. c) Método `cert` con mapa del CN a `replicador`. d) `verify-full`, CA, certificado y clave de cliente. e) `pg_stat_ssl` filtrada por la sesión. |
| P4 | a) Wallet, clave, solicitud, CA y certificado. b) `PROTOCOL = TCPS`, host y puerto. c) Exigir certificado al cliente. d) Comparar el nombre; el cliente. e) Cuando se compruebe que nadie lo usa. |
| P5 | a) El nuevo nodo no incluye el nombre de servicio. b) CA ausente o antigua, y cadena incompleta para ese cliente. c) 30 de diciembre; 9 de diciembre. d) Recargar y comprobar el servido. e) Revocar o retirar acceso, emitir otra, cambiarla y revisar conexiones. f) Inventario, distribuir la CA nueva junto a la antigua, probar, cambiar el servidor y retirar la antigua. |
