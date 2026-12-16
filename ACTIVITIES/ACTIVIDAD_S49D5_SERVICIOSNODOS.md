# Actividad práctica — Semana 49, Día 5: Servicios y nodos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S49D5_SERVICIOS_Y_NODOS.md`).

## 1. Diseñar servicios

Un clúster RAC de cuatro nodos atiende tres cargas: OLTP de ventas, procesos batch nocturnos e informes. Diseña un servicio por carga con instancias preferidas y disponibles, basándote en la afinidad de datos. Explica por qué la aplicación no debe usar el servicio por defecto (nombre de la base) y cómo priorizarías los servicios con Resource Manager.

## 2. Fallo de una instancia

Cae la instancia 2, preferida del servicio de ventas. Describe qué ocurre con el servicio, qué hace FAN, qué ve un cliente con un pool compatible y qué vería uno sin FAN. Explica qué aportan Application Continuity, TAC y Transaction Guard, qué requisitos tienen y qué ocurre con el servicio cuando la instancia 2 se recupera.

## 3. Mantenimiento sin interrupción

Redacta el procedimiento para parchear el nodo 3 sin interrumpir a los usuarios: reubicación de servicios, drenaje de sesiones, parada de la instancia, aplicación del parche, arranque y vuelta de los servicios. Explica por qué es necesaria la capacidad N-1 y la homogeneidad entre nodos.

## 4. Conexión y ampliación

a) Diseña el descriptor de conexión recomendado por MAA para un cliente que debe conectar a RAC y a un sitio Data Guard, y explica cómo encaja el atributo de rol del servicio.
b) Describe qué cambia en la base al añadir una quinta instancia tras ampliar el clúster (thread de redo, *undo*, SRLs en standbys) y qué herramientas usarías.
c) Diseña la supervisión por servicio (AWR y métricas).
d) Indica qué modelos de gestión están desaprobados y qué precaución tendrías con las opciones de `srvctl` entre versiones.
