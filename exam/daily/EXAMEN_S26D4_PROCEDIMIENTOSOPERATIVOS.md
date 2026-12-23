# Examen diario — Semana 26, Día 4: Procedimientos operativos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 26, Día 4: *Procedimientos operativos*), `FUNDAMENTALS/S26D4_PROCEDIMIENTOS_OPERATIVOS.md`.
- **Motores involucrados:** transversal; los ejemplos se aplican a PostgreSQL y a Oracle Database.
- **Temas incluidos (nivel de diseño y gestión operativa):**
  - Documentación operativa (inventario, arquitectura, configuración de referencia, objetivos, contactos).
  - Estructura de un procedimiento (*runbook*).
  - Gestión de cambios (estándar, normal, emergencia), incidentes y problemas; análisis posterior sin culpables.
  - Catálogo mínimo de procedimientos; automatización y control de versiones; credenciales operativas.
  - Por qué fallan los procedimientos; ensayos de recuperación.
  - Indicadores (MTTD, MTTR, cambios con incidencia); traspasos; lista "listo para producción".
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Repaso de la etapa → Semana 26, Día 5.
  - Ejecución de copias, restauraciones y conmutaciones → Semanas 40 a 50.
  - RPO, RTO y planes de recuperación ante desastres en profundidad → Semanas 51 y 52 (aquí solo se usan como dato de la documentación).
  - Bash, Git y Ansible en práctica → Semanas 53 a 56.

---

## Sección teórica

1. Enumera los documentos operativos básicos y la pregunta que responde cada uno. ¿Por qué la documentación desactualizada es peor que no tenerla?

2. Describe las secciones de un *runbook*. ¿Qué diferencia un paso bien escrito de uno ambiguo?

3. ¿Qué prueba demuestra que un procedimiento está completo?

4. Compara los cambios estándar, normales y de emergencia. ¿Qué no se omite nunca, ni en una emergencia?

5. Distingue incidente y problema. ¿Cuándo se cierra cada uno?

6. ¿Qué es un análisis posterior sin culpables y por qué mejora la fiabilidad?

7. ¿Qué comprobaciones debe hacer un *script* operativo antes de ejecutar nada?

8. ¿Qué demuestra cada tipo de ensayo de recuperación? ¿Por qué no basta con comprobar que las copias terminan correctamente?

9. Explica MTTD, MTTR y la tasa de cambios con incidencia. ¿Qué mejorarías si el MTTD es alto y el MTTR bajo?

---

## Sección práctica

**Ejercicio 1. Escribir un procedimiento.** Redacta el *runbook* resumido para "ampliar el espacio de un tablespace de Oracle" o "responder a `pg_wal` casi lleno en PostgreSQL" (elige uno). Incluye:

a) Propósito, alcance e impacto.
b) Requisitos previos y comprobaciones.
c) Pasos con su resultado esperado.
d) Un punto de decisión con condición para abortar.
e) Vuelta atrás.
f) Verificación final con criterios objetivos.

**Ejercicio 2. Criticar un procedimiento.** Analiza este texto y enumera sus defectos con la corrección:

> *"Parche trimestral. Avisar a Marta. Hacer copia. Parar la base, instalar el parche, arrancar. Comprobar que todo va bien. Si algo falla, llamar a Marta. (2019)"*

a) Defectos de estructura.
b) Defectos de los pasos.
c) Dependencia de personas.
d) Vigencia.
e) Reescribe la verificación final con cuatro criterios objetivos.

**Ejercicio 3. Clasificar.** Indica el tipo de cambio (estándar, normal, emergencia) y qué registro exige:

a) Crear un usuario con un perfil ya aprobado.
b) Cambiar `shared_buffers` en producción.
c) Terminar una sesión que bloquea todas las ventas.
d) Aplicar la RU de octubre.
e) Ampliar un volumen al 98 % a las 03:00.
f) Durante la congelación de fin de año, un equipo pide añadir una columna. ¿Qué haces?

**Ejercicio 4. Incidente.** Un servicio crítico estuvo caído 74 minutos: se detectó a los 31 minutos por la llamada de un cliente, el técnico de guardia no tenía acceso al servidor y el procedimiento de arranque citaba una ruta que ya no existe.

a) Asigna la severidad y los roles que habrían intervenido.
b) Redacta la cronología con los datos disponibles.
c) Distingue causa raíz desconocida y factores contribuyentes.
d) Propón cinco acciones con tipo (correctiva o preventiva), responsable y forma de verificarlas.
e) ¿Qué indicador mejoraría cada acción?
f) Reformula sin culpar: "El técnico no se preparó la guardia".

**Ejercicio 5. Listo para producción.** Se va a poner en producción una base nueva.

a) Elabora una lista de comprobación con al menos diez puntos agrupados por área.
b) ¿Qué puntos bloquearían la entrada en producción si faltan?
c) ¿Qué puntos son específicos de cada motor?
d) ¿Qué incluirías en el traspaso al equipo de guardia?
e) ¿Qué ensayos programarías en el primer año y con qué frecuencia?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Inventario (qué hay), arquitectura (cómo se relaciona), configuración de referencia, objetivos de servicio, copias, contactos, procedimientos, historial. Desactualizada, induce a ejecutar acciones erróneas con confianza. |
| T2 | Identificación, propósito, requisitos, impacto, pasos, decisiones, vuelta atrás, verificación, registro. Orden exacta, resultado esperado y qué hacer si no coincide. |
| T3 | Que otro miembro del equipo lo ejecute sin ayuda. |
| T4 | Preaprobado de bajo riesgo; evaluado, aprobado y con ventana; acelerado para restaurar el servicio. Nunca se omite el registro. |
| T5 | Interrupción o degradación, cerrada al restaurar y verificar el servicio; causa subyacente, cerrada al eliminarla. |
| T6 | Analiza sistemas y procesos en lugar de personas: favorece la transparencia y las mejoras reales. |
| T7 | Servidor, instancia y rol (primario o réplica), requisitos previos; idempotencia y modo de simulación. |
| T8 | Restauración: que las copias sirven y el RTO real; PITR: archivado completo; conmutación: que la alta disponibilidad funciona. Una copia terminada puede no ser restaurable. |
| T9 | Tiempo medio de detección, de recuperación y proporción de cambios con incidencias. Monitoreo y alertas. |
| P1 | Debe contener las seis partes con órdenes concretas y resultados. Oracle: causa del crecimiento, espacio en ASM, *standby*, `RESIZE`/archivo nuevo, ocupación final. PostgreSQL: `pg_stat_archiver`, *slots*, corregir la causa, nunca borrar WAL a mano, descenso verificado. |
| P2 | a) Sin alcance, requisitos, impacto ni vuelta atrás. b) Sin órdenes ni resultados esperados, sin versiones. c) Depende de una persona concreta. d) Sin versión, propietario ni revisión reciente. e) P. ej.: versión correcta, sin inválidos o errores nuevos, réplica al día, aplicación validada. |
| P3 | a) Estándar: registro simple. b) Normal: requiere reinicio, aprobación y ventana. c) Emergencia: registro posterior y evidencias. d) Normal. e) Emergencia (o estándar si está preaprobado). f) Aplazarlo salvo justificación y aprobación excepcional. |
| P4 | a) S1; coordinador, técnico, comunicación. b) Inicio, detección (min 31), intentos y obstáculos, restauración (min 74). c) La causa de la caída no consta: abrir un problema; contribuyen detección tardía, accesos y documentación. d) P. ej.: alerta de disponibilidad, verificación de accesos antes de cada guardia, revisión del procedimiento, ensayo de arranque, investigación de la causa. e) MTTD, MTTR, procedimientos vigentes. f) "El proceso de guardia no verificaba los accesos antes del turno". |
| P5 | a) Configuración, seguridad, copias, alta disponibilidad, monitoreo, mantenimiento, documentación, capacidad, licencias. b) Copias sin restauración probada, sin monitoreo, sin accesos controlados. c) Autovacuum y pool / ventanas, licencias y multiplexación. d) Arquitectura, procedimientos, contactos, riesgos conocidos, accesos. e) Restauración trimestral, PITR y conmutación semestrales, desastre anual. |
