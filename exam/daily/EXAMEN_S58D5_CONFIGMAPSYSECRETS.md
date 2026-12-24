# Examen diario — Semana 58, Día 5: ConfigMaps y Secrets

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 58, Día 5: *ConfigMaps y Secrets*), `FUNDAMENTALS/S58D5_CONFIGMAPS_Y_SECRETS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de configuración segura):**
  - Contenido y formas de consumo.
  - Propagación de cambios, recarga y reinicio.
  - Base64, cifrado en reposo y RBAC.
  - Secretos fuera de Git.
  - Rotación de contraseñas y certificados.
  - Wallets y credenciales de Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Despliegue de laboratorio → Semana 58, Día 6 (no se evalúa).
  - Operadores en detalle → Semana 59; IAM → Semana 62; cifrado, certificados y secretos en profundidad → Semana 65.
  - Kubernetes, Pods, Services y volúmenes (Semana 58, Días 1 a 4), Vault en Ansible (Semana 56) y Git (Semana 55) se dan por conocidos.

---

## Sección teórica

1. ¿Qué datos van en un ConfigMap y cuáles en un Secret?

2. ¿Por qué base64 no protege una contraseña?

3. ¿Qué diferencia hay entre recibir un Secret como variable y como archivo?

4. ¿Qué ocurre con cada forma de consumo cuando cambia el objeto?

5. ¿Por qué el permiso de crear Pods puede dar acceso a los Secrets?

6. ¿Qué guarda Git al usar External Secrets y qué guarda al usar Sealed Secrets?

7. ¿Por qué cambiar un Secret no cambia por sí solo la contraseña en la base?

8. ¿Por qué se evita `ALTER SYSTEM` en un entorno declarativo?

9. ¿Qué diferencia hay entre PostgreSQL y Oracle al rotar la contraseña de un mismo usuario?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica ConfigMap o Secret y la forma de consumo:

a) `work_mem` y `log_min_duration_statement`
b) Contraseña de replicación
c) Reglas de `pg_hba.conf`
d) Clave privada TLS
e) `tnsnames.ora` sin credenciales
f) Wallet de Oracle

**Ejercicio 2. Revisar un manifiesto.** Está publicado en Git:

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: erp-config }
data:
  DB_HOST: pg-1
  DB_USER: postgres
  DB_PASSWORD: RXJwMjAyNiE=
```

a) Encuentra cinco problemas.
b) Un compañero dice que la contraseña está cifrada. Escribe el comando que demuestra lo contrario.
c) ¿Qué haces primero con esa contraseña?
d) Reescribe la solución con un Secret, sin guardar su valor en Git.
e) Escribe el montaje como archivo, en solo lectura y con permisos adecuados.

**Ejercicio 3. Predecir un cambio.** La configuración se monta como archivo. Indica qué falta para que se aplique:

a) Se cambia `work_mem` en el ConfigMap.
b) Se cambia `shared_buffers`.
c) El archivo se montó con `subPath`.
d) El valor se recibe como variable de entorno.
e) Se renueva el certificado del servidor.
f) Escribe la consulta que muestra los parámetros pendientes de reinicio.

**Ejercicio 4. Rotar sin cortar.** La aplicación tiene 40 Pods y usa `app_erp`.

a) Un cambio simple de contraseña: ¿qué falla y en qué momento?
b) Diseña la rotación con dos usuarios y escribe el SQL principal.
c) ¿Cómo garantizas que ambos tienen los mismos permisos y que los objetos nuevos no dependen de uno solo?
d) Escribe la comprobación antes de retirar el usuario anterior.
e) ¿Qué mecanismo usarías en Oracle?
f) El operador externo sincroniza cada hora. ¿Cómo afecta al plan?

**Ejercicio 5. Proteger el acceso.**

a) Escribe un Role y su RoleBinding para que solo el equipo DBA lea los Secrets de `bases-datos`.
b) Una aplicación de otro *namespace* necesita su contraseña. ¿Cómo se la entregas?
c) ¿Por qué importa proteger las copias de etcd?
d) Diseña un certificado de 90 días con renovación automática y los nombres correctos. ¿Qué alerta añades?
e) Un certificado se renovó, pero los clientes siguen viendo el anterior. ¿Qué compruebas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Configuración sin secreto; credenciales y claves. |
| T2 | Es una codificación reversible sin clave. |
| T3 | Visible en el entorno y fija; archivo con permisos y actualizable. |
| T4 | Variable y `subPath`, no cambian; archivo normal, sí con retraso. |
| T5 | Un Pod puede montar cualquier Secret de su *namespace*. |
| T6 | Una referencia; el valor cifrado. |
| T7 | Son sistemas distintos: hay que cambiar el rol y los clientes. |
| T8 | Guarda valores fuera de Git y crea diferencias. |
| T9 | Una contraseña válida; periodo con dos en versiones compatibles. |
| P1 | a) ConfigMap, archivo. b) Secret, archivo. c) ConfigMap, archivo revisado. d) Secret TLS, archivo restringido. e) ConfigMap. f) Secret, archivos. |
| P2 | a) Secreto en ConfigMap y Git, base64, superusuario, Pod concreto y sin *namespace*. b) `base64 -d`: se lee `Erp2026!`. c) Cambiarla. d) ExternalSecret u opción cifrada, usuario propio y Service `-rw`. e) `secret`, `readOnly` y `defaultMode` compatible con el usuario. |
| P3 | a) Esperar la propagación y recargar. b) Reinicio planificado. c) Recrear el Pod. d) Reiniciar el Pod. e) Recargar PostgreSQL. f) `pg_settings` con `pending_restart`. |
| P4 | a) Fallan las conexiones nuevas de los Pods con la clave antigua. b) Cambiar B, mover la aplicación, comprobar y rotar A. c) Rol de grupo sin inicio de sesión y propietario común. d) Sin sesiones de A en `pg_stat_activity` y sin trabajos ocasionales. e) `PASSWORD_ROLLOVER_TIME`. f) Forzar o esperar la sincronización antes de reiniciar y verificarla. |
| P5 | a) `secrets` con lectura y vínculo al grupo. b) Secret propio en su *namespace*, sincronizado desde el gestor. c) Contienen los Secrets. d) Nombres de los Services, renovación anticipada y aviso de caducidad. e) Archivo montado, `subPath`, recarga y certificado que presenta el servidor. |
