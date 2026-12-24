# Examen diario — Semana 65, Día 5: Secret management

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 65, Día 5: *Secret management*), `FUNDAMENTALS/S65D5_SECRET_MANAGEMENT.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y respuesta):**
  - Inventario y ciclo de vida.
  - Gestores de secretos e identidades.
  - Credenciales dinámicas.
  - Rotación sin interrupción.
  - Secretos en herramientas DBA.
  - Fugas, emergencias y disponibilidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditoría de infraestructura → Semana 65, Día 6 (no se evalúa).
  - Gestión de incidentes → Semana 70; seguridad empresarial → Semana 72.
  - Scripts (Semanas 53 y 54), Git (Semana 55), Ansible (Semana 56), Secrets de Kubernetes (Semana 58), IAM (Semana 62), estado de Terraform (Semana 63) y cifrado (Semana 65, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué secretos usa una plataforma de bases de datos, además de las contraseñas?

2. ¿Por qué no basta con borrar del repositorio una contraseña filtrada?

3. ¿Qué es el «secreto cero» y cómo se resuelve?

4. ¿Qué opción es preferible a guardar mejor una contraseña?

5. ¿Qué diferencia hay entre un secreto dinámico y uno con rotación?

6. ¿Por qué los objetos no deben pertenecer a usuarios dinámicos?

7. ¿Qué riesgo tienen las variables de entorno?

8. ¿Qué debe hacer un pool cuando cambia la contraseña?

9. ¿Por qué el gestor de secretos es una dependencia crítica?

---

## Sección práctica

**Ejercicio 1. Corregir el uso.** Explica el riesgo y propón una alternativa:

a) `psql "postgresql://dba:Clave1@pg-erp/erp"` en un `crontab`
b) `sqlplus monitor/Clave1@FACT` en un script
c) La misma contraseña en desarrollo y producción
d) La clave de pgBackRest guardada solo en el servidor de base de datos
e) Una contraseña de administrador compartida por cinco personas en un chat

**Ejercicio 2. Diseñar credenciales dinámicas.** Hay 40 instancias de una aplicación. Cada credencial dura 1 hora y se renueva hasta un máximo de 8.

a) Explica los pasos, desde la identidad de la aplicación hasta la caducidad.
b) ¿Cuántos usuarios nuevos se crean al día si todas las instancias agotan el máximo?
c) Escribe la sentencia SQL que crearía cada usuario, miembro de `erp_lectura`.
d) ¿Qué ocurre con el pool a las 8 horas si no hace nada?
e) ¿Qué permisos necesita la cuenta de gestión y cómo la proteges?

**Ejercicio 3. Rotar sin parada.**

a) Escribe los pasos con usuarios alternos A y B en PostgreSQL.
b) Escribe las sentencias de Oracle con dos días de transición.
c) ¿Cómo compruebas que nadie usa ya la credencial antigua?
d) Una instancia falla con la contraseña nueva. ¿Qué haces en cada estrategia?
e) ¿Quién lee el secreto del usuario maestro de RDS y cuándo debe volver a leerlo?

**Ejercicio 4. Proteger las herramientas.**

a) Escribe los pasos para que un script use `/@FACT_MON` sin contraseña.
b) Escribe una línea de `.pgpass` de ejemplo y sus permisos.
c) ¿Qué ventaja tiene generarla en memoria con un agente?
d) Propón dos reglas para detectar contraseñas en un repositorio.
e) ¿Cómo evitas que los ejemplos de documentación generen falsas alarmas?

**Ejercicio 5. Responder a una fuga.** La contraseña de replicación estuvo 12 días en un repositorio con 60 personas.

a) ¿Qué permitía esa credencial?
b) Escribe los pasos en orden e indica cuál haces primero.
c) ¿Qué registros revisas y qué buscas?
d) ¿Qué ocurre con las réplicas al cambiarla y cómo lo preparas?
e) El gestor de secretos no responde durante la respuesta. ¿Qué plan debía existir?
f) Propón cuatro indicadores para mejorar y su objetivo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Claves de copias y TDE, claves privadas, tokens y credenciales de nube. |
| T2 | Sigue en la historia y en copias: hay que rotarla. |
| T3 | La primera credencial; usar la identidad de la plataforma. |
| T4 | No tener secreto: identidad o certificado corto. |
| T5 | Se crea por uso y caduca; el otro cambia el valor de una cuenta fija. |
| T6 | Impedirían eliminarlos. |
| T7 | Pueden verse en procesos, inspecciones y registros. |
| T8 | Volver a leerla y recrear conexiones. |
| T9 | Sin él no hay credenciales nuevas. |
| P1 | a) Visible en archivo y procesos: `.pgpass` o identidad. b) Igual: wallet. c) Una fuga afecta a ambos: separar. d) Perder el servidor pierde las copias: gestor y copia aparte. e) Sin autoría: cuentas nominativas y acceso temporal. |
| P2 | a) Autenticarse, política, crear, entregar, renovar y eliminar. b) 120. c) `CREATE ROLE ... LOGIN PASSWORD ... VALID UNTIL ... IN ROLE erp_lectura`. d) Fallan las conexiones nuevas: renovar antes. e) Crear roles y conceder los necesarios; contraseña rotada por el gestor y vigilancia. |
| P3 | a) Rotar B, actualizar secreto, mover instancias, comprobar y retirar A. b) Perfil con `PASSWORD_ROLLOVER_TIME 2`, cambiar clave y cerrar periodo. c) Sesiones e inicios por usuario, o auditoría. d) Volver a A; seguir temporalmente con la antigua. e) Herramientas autorizadas; al conectar o tras fallo de autenticación. |
| P4 | a) Crear wallet, añadir credencial, configurar red y permisos. b) Host, puerto, base, usuario y clave ficticia; `0600`. c) No queda en disco y se actualiza sola. d) URI con contraseña e `IDENTIFIED BY`. e) Marcadores conocidos y excepciones concretas. |
| P5 | a) Copiar todos los datos si la red lo permite. b) Rotar o bloquear, evaluar, investigar, limpiar, recuperar y aprender. c) Conexiones de replicación desde IP desconocidas, fechas y slots nuevos. d) No podrán reconectar con la antigua: actualizar y probar una a una. e) Alta disponibilidad y acceso de emergencia custodiado. f) Secretos en repositorios, antigüedad, cuentas compartidas y tiempo de rotación. |
