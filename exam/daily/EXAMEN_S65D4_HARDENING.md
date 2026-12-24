# Examen diario — Semana 65, Día 4: Hardening

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 65, Día 4: *Hardening*), `FUNDAMENTALS/S65D4_HARDENING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de aplicación y verificación):**
  - Principios y guías de referencia.
  - Sistema operativo y red.
  - Autenticación y `pg_hba.conf`.
  - Cuentas, perfiles y privilegios.
  - Funciones y paquetes peligrosos.
  - Verificación continua y excepciones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Gestión de secretos → Semana 65, Día 5; auditoría de infraestructura → Día 6 (no se evalúa).
  - Cumplimiento y gestión de riesgos → Semana 72.
  - Roles y privilegios básicos, parches (Semanas 55 y 56), contenedores (Semanas 57 a 59), certificados y auditoría (Semana 65, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué significa reducir la superficie de ataque?

2. ¿Por qué se aplican varias capas y no una sola muy fuerte?

3. ¿Qué aporta una guía CIS y por qué no se aplica a ciegas?

4. ¿Cómo elige PostgreSQL la regla de `pg_hba.conf`?

5. ¿Por qué `COPY ... PROGRAM` equivale casi a tener acceso al sistema?

6. ¿Por qué una función `SECURITY DEFINER` necesita un `search_path` fijo?

7. ¿Qué ventaja da una cuenta de solo esquema en Oracle?

8. ¿Para qué sirve el análisis de privilegios?

9. ¿Por qué hay que repetir la comprobación después de bastionar?

---

## Sección práctica

**Ejercicio 1. Leer `pg_hba.conf`.**

```text
1  local    all   postgres                  peer
2  host     all   all        0.0.0.0/0      scram-sha-256
3  hostssl  erp   app_erp    10.40.16.0/20  scram-sha-256
4  host     all   all        10.0.0.0/8     trust
5  host     all   all        0.0.0.0/0      reject
```

a) `app_erp` se conecta sin TLS desde Internet con la contraseña correcta. ¿Qué ocurre?
b) ¿Llegan a usarse las reglas 3, 4 y 5 para conexiones IPv4?
c) Un compañero borra la regla 2. ¿Qué peligro aparece?
d) Escribe una versión segura, con réplicas y administradores.
e) ¿Cómo compruebas que se cargó sin errores?

**Ejercicio 2. Reducir privilegios en PostgreSQL.**

a) Impide que cualquier usuario se conecte a `erp` y autoriza solo a `app_erp`.
b) En PostgreSQL 14, impide crear objetos en `public`.
c) Corrige `erp.cerrar_mes(date)`, que es `SECURITY DEFINER` y la puede ejecutar cualquiera.
d) Quita a `app_erp` los atributos peligrosos y limita sus conexiones a 200.
e) Escribe la consulta que lista los roles con atributos elevados.

**Ejercicio 3. Bastionar Oracle.**

a) Escribe un perfil para personas: 5 intentos, bloqueo de una hora y contraseña de 90 días.
b) Crea `fact_owner` sin posibilidad de iniciar sesión.
c) Escribe la consulta de cuentas con contraseña por defecto.
d) `UTL_FILE` se puede ejecutar desde `PUBLIC`. ¿Qué haces antes de revocarlo?
e) Describe los pasos para descubrir qué privilegios no usa `APP_FACT`.

**Ejercicio 4. Priorizar hallazgos.** Ordena del más urgente al menos urgente y justifica:

a) Base accesible desde Internet con una regla `trust`
b) Falta un parche publicado hace dos meses
c) La aplicación se conecta como superusuario
d) El servidor muestra su versión en el mensaje de conexión
e) Hay un entorno gráfico instalado en el servidor

**Ejercicio 5. Mantener el nivel.**

a) Escribe cuatro controles automáticos para PostgreSQL, con el resultado esperado.
b) Una aplicación necesita `UTL_FILE`. Redacta la excepción.
c) La captura de privilegios duró una semana. ¿Qué riesgo hay al retirar lo no usado?
d) Un control corregido vuelve a fallar cada mes. ¿Qué investigas?
e) ¿Qué parte bastionas tú en RDS y cuál el proveedor?
f) ¿Cómo das acceso de administrador sin usar siempre `postgres` o `SYS`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Quitar servicios, accesos y funciones que no hacen falta. |
| T2 | Si una falla, otra limita el daño. |
| T3 | Base común probada; puede afectar a la aplicación. |
| T4 | Usa la primera que coincide, aunque falle. |
| T5 | Ejecuta comandos con la cuenta del servidor. |
| T6 | Otro usuario podría colocar objetos falsos. |
| T7 | Nadie puede entrar con el propietario. |
| T8 | Ver con datos qué permisos se usan. |
| T9 | Los cambios y las versiones crean desviaciones. |
| P1 | a) Entra por la regla 2, sin cifrado. b) No: la 2 coincide antes. c) La 4 deja entrar sin contraseña desde la red interna. d) `peer`, `hostssl` por usuario y red, certificados y rechazo final. e) `pg_hba_file_rules` y recarga. |
| P2 | a) `REVOKE ALL ... FROM PUBLIC` y `GRANT CONNECT`. b) `REVOKE CREATE ON SCHEMA public`. c) Fijar ruta, revocar y conceder a un rol. d) `ALTER ROLE` con atributos negativos y límite. e) `pg_roles` por atributos. |
| P3 | a) `CREATE PROFILE` con 5, `1/24` y 90. b) `NO AUTHENTICATION`. c) `DBA_USERS_WITH_DEFPWD`. d) Buscar dependencias, conceder a quien lo use y probar. e) Crear, activar, esperar, detener, generar y consultar. |
| P4 | Orden razonable: a, c, b, e, d. Deben pesar exposición, daño y facilidad; un parche crítico puede subir. |
| P5 | a) Sin `trust` en red, SCRAM, TLS y pocos superusuarios. b) Motivo, riesgo, permiso limitado, responsable y fecha. c) Puede faltar un cierre mensual o anual. d) Qué proceso o plantilla lo revierte. e) Red, cuentas, extensiones y auditoría; sistema y binarios. f) Cuentas nominativas, acceso temporal y registro. |
