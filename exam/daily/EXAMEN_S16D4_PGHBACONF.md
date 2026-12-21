# Examen diario — Semana 16, Día 4: pg_hba.conf

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 16, Día 4: *pg_hba.conf*), `FUNDAMENTALS/S16D4_PG_HBA_CONF.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Formato de una regla y tipos de conexión (`local`, `host`, `hostssl`, `hostnossl`, `hostgssenc`).
  - Campos de base (`replication`, `sameuser`, `@archivo`, expresiones regulares), de usuario (`+grupo`) y de dirección (CIDR, IPv6, `samehost`, `samenet`, nombres de host).
  - Métodos de autenticación y sus opciones (`scram-sha-256`, `peer`, `cert`, `gss`, `ldap`, `radius`, `pam`, `oauth`, `trust`, `reject`) y `clientcert`.
  - `pg_ident.conf` (mapas, expresiones regulares, validación); inclusiones.
  - Carga y aplicación; información usada en la evaluación; poolers y doble autenticación.
  - Evaluación paso a paso; LDAP en modo enlace simple y búsqueda+enlace; Kerberos; `peer` en la administración local.
  - Diseño por bloques; diferencias por entorno; ciclo de cambios; diagnóstico de fallos de autenticación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Configuración de TLS en el servidor y certificados de cliente en detalle → Semana 16, Día 5.
  - Seguridad de Oracle (listener, nodos válidos) → Semana 21.
  - Replicación física → Semana 44; PgBouncer en alta disponibilidad → Semana 50.
  - Automatización y control de versiones de la configuración → Semanas 55 y 56.
  - IAM en la nube y seguridad avanzada → Semanas 62, 65 y 72.

---

## Sección teórica

1. Explica la diferencia entre `host`, `hostssl` y `hostnossl`. ¿Por qué una regla `hostssl` no coincide con una conexión sin TLS?

2. ¿Por qué el valor `replication` del campo de base no coincide con `all`? ¿Cómo se tratan las conexiones de replicación lógica?

3. Explica la ventaja de `+grupo` en el campo de usuario. ¿Qué riesgos tienen `samenet` y los nombres de host?

4. Compara los métodos `scram-sha-256`, `peer`, `cert`, `gss`, `ldap` y `oauth`. ¿Qué añade `clientcert=verify-full` a una regla?

5. Explica `pg_ident.conf`: para qué métodos sirve, cómo funcionan las expresiones regulares y qué ocurre sin mapa.

6. ¿Cuándo se lee `pg_hba.conf`, qué ocurre si tiene errores al recargar y al arrancar, y a qué conexiones afecta un cambio?

7. ¿Por qué con un pooler hay dos autenticaciones? ¿Qué dirección ve PostgreSQL y dónde debe hacerse el control por dirección del cliente final?

8. Compara los modos de LDAP enlace simple y búsqueda+enlace. ¿Qué limitaciones tiene LDAP respecto a los roles y a la contraseña?

9. Explica el flujo de Kerberos (GSSAPI) y sus requisitos. ¿Por qué `peer` no puede falsificarse?

---

## Sección práctica

**Ejercicio 1. Diseñar `pg_hba.conf`.** Un servidor de producción tiene: administración local por los DBA; una réplica en `10.20.0.31`; PgBouncer en `10.0.4.10`; la aplicación `app_erp` (vía PgBouncer); personas autenticadas con Kerberos desde la red de administración `10.0.100.0/24`; monitoreo desde `10.0.50.5`.

a) Escribe las reglas ordenadas por bloques, con tipo, base, usuario, dirección y método.
b) ¿Qué rechazos explícitos prioritarios incluirías?
c) ¿Cómo garantizarías que todas las conexiones remotas usan TLS?
d) ¿Cómo harías que la regla de las personas no cambie al incorporar a alguien nuevo?
e) ¿Qué mapa de `pg_ident.conf` necesitas para Kerberos con reino `EMPRESA.LOCAL`?
f) ¿Cómo mantendrías la misma estructura en desarrollo y preproducción?

**Ejercicio 2. Evaluación.** Con las reglas (en este orden):

```text
local    all          all                         peer
hostssl  replication  replicador  10.20.0.31/32   scram-sha-256
hostssl  erp          +erp_users  10.0.4.0/24     scram-sha-256
host     all          postgres    0.0.0.0/0       reject
hostssl  all          all         10.0.0.0/8      ldap ldapserver=dc01 ldapprefix="uid=" ldapsuffix=",ou=personas,dc=empresa,dc=local"
host     all          all         0.0.0.0/0       reject
```

Indica qué regla se aplica y el resultado:

a) `ana` (miembro de `erp_users`) a `erp` desde `10.0.4.20` con TLS.
b) `ana` a `informes` desde `10.0.4.20` con TLS.
c) `postgres` desde `10.0.4.20` con TLS a `erp`.
d) `replicador` desde `10.20.0.31` pidiendo conexión de replicación sin TLS.
e) `ana` a `erp` desde `10.0.4.20` con TLS y contraseña incorrecta: ¿se prueba la regla LDAP?
f) ¿Qué problema tiene el orden de la regla de `postgres`?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y qué comprobar:

a) `no pg_hba.conf entry for host "10.0.4.10", user "ana", database "erp", SSL off`.
b) `password authentication failed` para un usuario recién migrado de MD5.
c) `Peer authentication failed for user "postgres"` al ejecutar `psql -U postgres` como el usuario del SO `mgarcia`.
d) `GSSAPI authentication failed` solo desde un servidor concreto.
e) `LDAP authentication failed` tras renovar el certificado del controlador de dominio.
f) Las conexiones desde los clientes finales aparecen todas con la dirección del pooler.

**Ejercicio 4. Ciclo de cambios.** Hay que añadir una regla para una nueva aplicación.

a) Describe los seis pasos del ciclo de cambios.
b) ¿Qué vistas usarías para validar antes de recargar?
c) ¿Por qué mantener una sesión administrativa abierta durante el cambio?
d) ¿Qué pruebas harías después de recargar?
e) ¿Cómo afectan las inclusiones (16+) al orden de las reglas?

**Ejercicio 5. Métodos de autenticación.** Elige el método adecuado y justifica:

a) Scripts de mantenimiento ejecutados por el usuario `postgres` del SO en el propio servidor.
b) Una réplica física.
c) Personas de una organización con Active Directory e inicio de sesión único.
d) Una aplicación sin contraseña estática, con certificados emitidos por la CA interna.
e) Una organización con un proveedor de identidad OpenID Connect y PostgreSQL 18.
f) ¿Qué precauciones exige LDAP en cuanto al cifrado de los dos tramos?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | host: TCP con o sin TLS; hostssl: solo TLS; hostnossl: solo sin TLS. El tipo forma parte de la coincidencia. |
| T2 | replication solo cubre la replicación física y es explícita para no abrirla por accidente con all. La lógica cuenta como una conexión normal a la base. |
| T3 | Las reglas no cambian al alterar las pertenencias. samenet puede ser más amplia de lo esperado; los nombres de host dependen del DNS (doble resolución) y son lentos. |
| T4 | SCRAM: contraseña; peer: usuario del SO local; cert: certificado; gss: Kerberos; ldap: el directorio valida la contraseña; oauth (18): tokens. clientcert exige además un certificado válido con CN coincidente. |
| T5 | peer, ident, cert, gss, sspi, oauth con `map=`: identidad externa → roles; `/` regex con `\1`; sin mapa debe coincidir exactamente. |
| T6 | Al arrancar y recargar; con errores al recargar se mantiene el anterior y se registra; al arrancar impide el inicio; solo a las conexiones nuevas. |
| T7 | Cliente→pooler (auth_type, auth_file/auth_query) y pooler→PG. PG ve la dirección del pooler: el control va en el pooler o en el firewall. |
| T8 | Simple: DN = prefijo + usuario + sufijo. Búsqueda+enlace: cuenta de servicio, busca el DN y se enlaza. El rol debe existir (LDAP no crea roles ni pertenencias) y la contraseña viaja por ambos tramos: TLS en los dos. |
| T9 | Tique del dominio → tique de servicio postgres/host@REINO → keytab → mapeo del reino. Requiere DNS y relojes sincronizados. peer obtiene el usuario del kernel. |
| P1 | a) local peer (admins) → reject de postgres por red → hostssl replication 10.20.0.31/32 cert/scram → hostssl erp app_erp 10.0.4.10/32 scram → hostssl all +dba 10.0.100.0/24 gss map=kerberos → hostssl all svc_monitoreo 10.0.50.5/32 scram → reject final IPv4/IPv6. b) postgres por red, hostnossl. c) Solo hostssl y reject final. d) +grupo. e) `kerberos /^(.*)@EMPRESA\.LOCAL$ \1`. f) Misma estructura cambiando direcciones y credenciales. |
| P2 | a) Regla 3: SCRAM. b) Regla 5: LDAP. c) Regla 4: reject. d) Ninguna hostssl coincide: regla 6 reject. e) No: la primera coincidencia decide. f) Está bien antes de la LDAP; debería ir en el bloque de rechazos prioritarios (y ser hostssl/host). |
| P3 | a) Llega desde el pooler sin TLS: regla para el pooler o TLS. b) Verificador MD5 con SCRAM: volver a fijar la contraseña. c) mgarcia ≠ postgres: mapa en pg_ident o ejecutar como postgres. d) Keytab, nombre de servicio, DNS o reloj de ese servidor. e) TLS con el directorio (confianza en la CA). f) Pooler: control en PgBouncer o en el firewall. |
| P4 | a) Repositorio con revisión → despliegue → validar → recargar → probar (permitido y denegado) → sesión abierta. b) `pg_hba_file_rules`, `pg_ident_file_mappings`. c) Para revertir si se pierde el acceso. d) Que la nueva conexión funcione y una no autorizada siga rechazada. e) Las reglas incluidas se insertan en la posición de la directiva. |
| P5 | a) peer local. b) cert o SCRAM con hostssl replication. c) gss (Kerberos/AD). d) cert (o clientcert=verify-full). e) oauth con validador. f) TLS cliente→PG (hostssl) y PG→directorio (ldaps/ldaptls). |
