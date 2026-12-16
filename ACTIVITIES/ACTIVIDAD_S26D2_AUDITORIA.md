# Actividad práctica — Semana 26, Día 2: Auditoría

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S26D2_AUDITORIA.md`).

## 1. Registro, auditoría o monitoreo

Clasifica cada necesidad como **registro**, **auditoría** o **monitoreo**, y justifica brevemente:

a) Saber por qué la base se reinició anoche.
b) Demostrar a un regulador quién modificó la tabla de tipos de interés el mes pasado.
c) Recibir un aviso cuando el uso de conexiones supere el 80 %.
d) Probar que ningún administrador accedió a los datos de pacientes fuera de un cambio aprobado.

## 2. Mapa de controles

Una auditoría externa revisará estas áreas: gestión de accesos, accesos privilegiados, separación de funciones, autenticación, configuración segura y registro. Para cada área, indica qué evidencia aportarías en PostgreSQL y en Oracle, y qué hallazgo típico esperarías encontrar si no se hubiera aplicado nada de lo visto en el material.

## 3. Política de auditoría común

Diseña una política de auditoría común para ambos motores, centrada en riesgos (no "auditar todo"). Indica:

- Qué categorías de eventos incluirías y por qué.
- Cómo la implementarías en cada motor (herramienta o mecanismo, sin escribir la configuración completa).
- Cómo protegerías el registro frente a los propios administradores, qué harías con la hora de las distintas fuentes y qué alerta configurarías si la auditoría deja de llegar.
- Cómo evitarías que el propio registro exponga datos personales o contraseñas.

## 4. Accesos privilegiados

Diagnostica esta situación y propone las correcciones: "los cuatro DBA comparten la cuenta `postgres` y la contraseña de `SYS`; el monitoreo usa una cuenta superusuario; los desarrolladores tienen escritura en producción 'por si hay urgencias'; la revisión de accesos se envía a los responsables cada año, pero nadie responde". Incluye qué roles o privilegios separados usarías en cada motor y cómo contrastarías la actividad privilegiada con los cambios aprobados.
