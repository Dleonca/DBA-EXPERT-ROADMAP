# Actividad práctica — Semana 22, Día 4: Conexiones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S22D4_CONEXIONES.md`).

## 1. "Subamos `max_connections`"

A las 10:05 la aplicación empieza a recibir errores de "demasiados clientes". El equipo de desarrollo había ampliado el *pool* de cada instancia de 20 a 60 la semana pasada "porque la base estaba lenta", y el autoescalado ha levantado 12 instancias. Piden subir `max_connections` de 300 a 1000.

Reconstruye la cadena de causas (efecto en cascada), explica por qué subir el límite no resuelve el problema y propone tres medidas alternativas del material.

## 2. Nadie puede entrar a mirar

Durante ese incidente, ni la herramienta de monitoreo ni el DBA pudieron conectarse. Diseña la reserva de conexiones para evitarlo: qué parámetros y qué rol predefinido usarías, para quién, y qué límites por rol (`CONNECTION LIMIT`) pondrías a las aplicaciones.

## 3. Elegir la técnica de drenaje

Para cada mantenimiento, elige la técnica más adecuada del material y justifica:

a) Cambiar un parámetro que requiere reinicio, con 30 segundos de corte aceptables.
b) Una operación de 20 segundos en la que la aplicación no debe recibir errores, con PgBouncer delante.
c) Mover la base `ventas` a otro servidor: desde ahora no deben entrar conexiones nuevas a ella.
d) Bloquear temporalmente a un equipo concreto que lanza consultas pesadas desde una subred.

Para el caso b), indica qué comprobarías antes de ejecutar `PAUSE`.

## 4. Errores intermitentes y reconexiones

Una aplicación sufre errores intermitentes de "conexión cerrada" por las mañanas, y tras cada reinicio programado de la base el servidor recibe miles de intentos de conexión por segundo.

Diagnostica ambos fenómenos y acuerda con el equipo de la aplicación una lista de requisitos para su *pool* (tamaño, vida máxima, validación, reintentos, `application_name`) y para el servidor (*keepalives*). Justifica cada punto.
