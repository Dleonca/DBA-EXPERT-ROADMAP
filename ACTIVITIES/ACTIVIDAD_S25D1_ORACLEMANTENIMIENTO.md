# Actividad práctica — Semana 25, Día 1: Oracle mantenimiento

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S25D1_MANTENIMIENTO_ORACLE.md`).

## 1. Automatizado, pero vigilado

Clasifica cada elemento en **Oracle lo automatiza (hay que vigilarlo)** o **requiere acción del DBA**, y para cada uno indica qué vigilarías o qué harías:

a) Recopilación de estadísticas del optimizador.
b) Aplicación de las RU trimestrales.
c) Rotación del registro del *listener*.
d) Purga de AWR.
e) Cuentas de servicio cuya contraseña caduca.
f) Validación de las copias de seguridad.

## 2. Comprobación de salud

Diseña una comprobación de salud diaria con al menos diez indicadores (fuente y umbral). Después, prioriza estos hallazgos de un lunes por la mañana y justifica el orden:

- FRA al 92 % (con poco espacio reclamable).
- Dos objetos inválidos que ya lo estaban la semana pasada.
- La cuenta `APP_FACTURAS` caduca en 5 días.
- `V$RESOURCE_LIMIT` muestra `PROCESSES` al 83 %.
- Un bloque corrupto en `V$DATABASE_BLOCK_CORRUPTION`.
- La última RU aplicada es de hace tres trimestres.

## 3. Aplicar una RU

Describe el procedimiento de parcheo de una RU en una base con Data Guard, siguiendo el enfoque del material (fuera del sitio, *standby-first*). Indica qué paso posterior es imprescindible en el diccionario, qué vistas consultarías para verificarlo y por qué compararías la lista de objetos inválidos antes y después en lugar de mirar solo el resultado final.

## 4. Oracle frente a PostgreSQL

Un DBA que viene de PostgreSQL pregunta "¿dónde configuro el *vacuum* en Oracle?" y "¿qué repositorios internos tengo que purgar?". Responde comparando ambos motores en: limpieza de versiones, estadísticas, parches, repositorios internos que crecen, riesgo de agotamiento de identificadores y herramientas de revisión.
