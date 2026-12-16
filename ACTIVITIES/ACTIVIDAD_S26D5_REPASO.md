# Actividad práctica — Semana 26, Día 5: Repaso

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S26D5_REPASO_ETAPA_II.md`).

## 1. Equivalencias

Construye una tabla con al menos ocho funciones administrativas de la etapa (por ejemplo: archivo de parámetros, control de acceso por red, limpieza de versiones, historial de rendimiento, sesiones, planificador de trabajos, auditoría, recuperación de espacio) e indica el mecanismo de PostgreSQL y el de Oracle. Marca las filas en las que **no** existe un equivalente directo y explica qué implica para la operación.

## 2. Errores frecuentes

Para cada error, explica su origen conceptual y la práctica correcta:

a) Subir `max_connections` ante una saturación de conexiones.
b) Usar `SHUTDOWN ABORT` como forma habitual de parar Oracle.
c) Un único miembro por grupo de *redo*.
d) Cuentas de servicio con el mismo perfil de contraseñas que las personas.
e) Reiniciar antes de diagnosticar.
f) Dejar sin límite las sesiones `idle in transaction`.

## 3. Razonamiento integrado

Elige **dos** de estos escenarios y, para cada uno, describe la secuencia de razonamiento (qué comprobarías primero, qué hipótesis plantearías, qué herramientas de la etapa usarías y qué acciones de mitigación y de fondo propondrías):

- "El ERP en PostgreSQL va cada semana más lento y el disco crece."
- "La base Oracle se detuvo de madrugada."
- "La auditoría pide demostrar quién puede modificar los datos de nóminas."
- "Tras la recopilación nocturna, un informe crítico de Oracle tarda diez veces más."

## 4. Puesta en producción

Hay que poner en producción un nuevo PostgreSQL para una aplicación crítica. Recorre el ciclo de vida de un servidor visto en la etapa (construcción, configuración, seguridad, almacenamiento, mantenimiento, observabilidad, operación) y, para cada fase, escribe la decisión principal que tomarías y su justificación en una o dos líneas.
