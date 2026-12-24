# Examen diario — Semana 67, Día 3: Disponibilidad

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 67, Día 3: *Disponibilidad*), `FUNDAMENTALS/S67D3_DISPONIBILIDAD.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de cálculo y diseño):**
  - SLI, SLO, SLA y presupuesto de errores.
  - MTBF, MTTR y disponibilidad compuesta.
  - CAP y PACELC.
  - Dominios de fallo y redundancia.
  - Tiempo real de una conmutación.
  - Degradación controlada y medición.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Particionamiento → Semana 67, Día 4; sharding → Día 5.
  - Multi-region, quorum y consenso → Semana 68; incidentes → Semana 70; gestión de SLA y capacidad → Semana 71.
  - Alta disponibilidad (Semanas 46 a 50), RPO y RTO (Semana 51), pruebas (Semana 52), alertas (Semana 60) y consistencia (Semana 67, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre SLI, SLO y SLA?

2. ¿Por qué «el proceso está arrancado» es un mal indicador?

3. ¿Qué dos caminos hay para mejorar la disponibilidad?

4. ¿Por qué dos nodos en el mismo armario pueden no servir?

5. ¿Qué elección plantea CAP y cuándo?

6. ¿Qué añade PACELC?

7. ¿Qué diferencia hay entre disponibilidad y RPO?

8. ¿Por qué la redundancia no protege de un `DELETE` erróneo?

9. ¿Para qué sirve un presupuesto de errores?

---

## Sección práctica

**Ejercicio 1. Calcular el presupuesto.** El objetivo es 99,95 % en 30 días.

a) ¿Cuántos minutos de parada permite?
b) Hubo paradas de 45 segundos, 8 minutos y 14 minutos. ¿Se cumple?
c) ¿Cuánto se excede o queda?
d) ¿Qué decides sobre los cambios previstos para la próxima semana?
e) Una parada planificada de 14 minutos no se quiere contar. ¿Qué respondes?

**Ejercicio 2. Calcular una cadena.** Balanceador 99,99 %, aplicación 99,9 % y base de datos 99,5 %. Todos son necesarios.

a) Calcula la disponibilidad total.
b) ¿Qué componente mejoras primero?
c) Se añade un segundo nodo de base de datos, independiente y también de 99,5 %. Calcula su disponibilidad teórica conjunta.
d) ¿Por qué el valor real será menor?
e) Hay un solo balanceador propio. ¿Qué concepto describe el problema?

**Ejercicio 3. Mejorar el tiempo de recuperación.** Una base falla cada 90 días y tarda 2 horas en volver. La operación es continua.

a) Calcula la disponibilidad con MTBF de 2.160 horas.
b) Con conmutación automática tarda 3 minutos. Calcula de nuevo.
c) Divide esos 3 minutos en etapas.
d) La base vuelve en 20 segundos, pero la aplicación falla 6 minutos. Da tres causas.
e) Escribe tres mejoras del lado de la aplicación.

**Ejercicio 4. Analizar una partición.** Hay dos centros. El primario está en CPD1 y la réplica en CPD2.

a) Se corta la red entre ellos y no hay testigo. ¿Qué opciones existen y qué riesgo tiene cada una?
b) Se añade un testigo en un tercer sitio y CPD1 queda aislado. ¿Qué debe ocurrir?
c) ¿Qué sucede con los usuarios que siguen conectados a CPD1?
d) Clasifica ese comportamiento según CAP.
e) Compara Maximum Protection y Maximum Availability cuando la standby no responde.

**Ejercicio 5. Diseñar el servicio.** Una tienda quiere 99,95 % y puede aceptar pedidos pendientes durante unos minutos.

a) Dibuja la arquitectura, con zonas y sin puntos únicos de fallo.
b) Define un SLI que represente al usuario.
c) Describe qué hace la aplicación si no hay primario.
d) ¿Cómo aplicas parches sin gastar el presupuesto?
e) La dirección pide 99,999 %. ¿Qué preguntas y qué explicas?
f) ¿Qué pruebas demuestran que el diseño funciona?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Medida; objetivo interno; compromiso con consecuencias. |
| T2 | Puede estar lento, bloqueado o inaccesible. |
| T3 | Fallar menos y recuperarse antes. |
| T4 | Comparten corriente y red. |
| T5 | Consistencia o disponibilidad, durante una partición. |
| T6 | Sin partición, se elige entre latencia y consistencia. |
| T7 | Tiempo de servicio; datos que se pueden perder. |
| T8 | El borrado también se replica: hace falta PITR. |
| T9 | Decidir entre hacer cambios o mejorar fiabilidad. |
| P1 | a) 21,6. b) No: suman 22,75. c) Se excede 1,15 minutos. d) Aplazar los de riesgo y corregir causas. e) Depende de lo acordado, pero el usuario la percibe. |
| P2 | a) Cerca de 99,39 %. b) La base. c) 99,9975 %. d) Conmutación, fallos comunes y errores humanos. e) Punto único de fallo. |
| P3 | a) Cerca de 99,91 %. b) Cerca de 99,998 %. c) Detectar, decidir, promover, redirigir y reconectar. d) DNS guardado, conexiones muertas o sin reintentos. e) Reintentos, tiempos máximos y pool que valide. |
| P4 | a) Parar escrituras o mantener ambos con riesgo de dos primarios. b) CPD2 obtiene mayoría y promueve; CPD1 deja de escribir. c) Pierden escritura hasta conectar con CPD2. d) Consistencia frente a disponibilidad. e) El primario se detiene; continúa con menor protección. |
| P5 | a) Tres zonas, réplica, coordinación y accesos redundantes. b) Porcentaje de operaciones correctas y rápidas. c) Encolar con clave única y leer de réplicas. d) Nodo a nodo con cambio controlado. e) Impacto y coste; unos 26 segundos al mes y toda la cadena. f) Caída de nodo, zona, testigo y balanceador, medidas desde el usuario. |
