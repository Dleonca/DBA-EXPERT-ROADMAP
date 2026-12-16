# Actividad práctica — Semana 26, Día 3: Diagnóstico

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S26D3_DIAGNOSTICO.md`).

## 1. Clasificar y delimitar

Para cada aviso, clasifica el problema (disponibilidad, rendimiento, errores, recursos, datos, replicación/alta disponibilidad) y escribe la primera pregunta que harías y tres datos que pedirías para delimitarlo:

a) "La aplicación de pedidos da *timeout* desde las 9:40."
b) "El informe de ventas muestra totales duplicados para ayer."
c) "La réplica de informes lleva una hora de retraso."
d) "El volumen de datos está al 97 %."

## 2. Recorrer las capas

En el caso a) del punto anterior, el equipo de la aplicación afirma que "es la base de datos". Describe cómo recorrerías las capas (aplicación, red, *pool*, sesiones, motor, SO, almacenamiento) para comprobar si el tiempo realmente se gasta en la base, qué fuente usarías en cada capa para PostgreSQL y para Oracle, y qué dato te haría descartar la base como causa.

## 3. Mitigar o resolver

Una base Oracle está bloqueada por una cadena de sesiones y el negocio presiona para reiniciar la instancia de inmediato.

- Indica qué evidencias capturarías antes (y cuánto tiempo dedicarías).
- Compara reiniciar la instancia con terminar la sesión cabeza de la cadena: efecto inmediato, qué no resuelve y coste en evidencias.
- Explica por qué no darías el incidente por cerrado tras restaurar el servicio.

## 4. Errores de diagnóstico

Revisa este resumen de un incidente y señala al menos cinco errores de método según el material: "Vimos la CPU alta y pensamos que era una consulta mala, así que buscamos solo datos que lo confirmaran. No miramos si hubo despliegues. Reiniciamos sin capturar nada. Como la proporción de aciertos de caché era del 99 %, descartamos la E/S. Durante el incidente usamos ASH, aunque no tenemos licencia. El informe final no incluye acciones preventivas". Para cada error, propone la práctica correcta.
