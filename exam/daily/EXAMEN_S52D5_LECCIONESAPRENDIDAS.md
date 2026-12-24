# Examen diario — Semana 52, Día 5: Lecciones aprendidas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 52, Día 5: *Lecciones aprendidas*), `FUNDAMENTALS/S52D5_LECCIONES_APRENDIDAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y mejora):**
  - Cuándo revisar un incidente y cultura sin culpa.
  - Desencadenante, causas, factores y mitigantes.
  - Línea de tiempo, 5 porqués, Ishikawa y análisis de barreras.
  - Informe y comunicación.
  - Calidad, prioridad y seguimiento de las acciones.
  - Indicadores y conversión en estándares.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Evaluación integral → Semana 52, Día 6 (no se evalúa).
  - Automatización de acciones → Semanas 53 a 56; supervisión → Semana 60; seguridad avanzada → Semanas 65 y 72.
  - Archivado de WAL, FRA, Data Guard y *runbooks* se dan por conocidos.

---

## Sección teórica

1. ¿Por qué conviene revisar también los incidentes evitados por poco?

2. ¿Qué significa una revisión sin culpa y por qué no equivale a falta de responsabilidad?

3. Diferencia desencadenante, causa raíz, factor contribuyente y factor mitigante.

4. ¿Por qué «error humano» no es una conclusión suficiente?

5. ¿Cuándo usarías los 5 porqués y cuándo un diagrama de Ishikawa?

6. ¿Por qué la línea de tiempo es la base de cualquier análisis?

7. Ordena de mayor a menor eficacia: formación, barrera automática, eliminación del riesgo y procedimiento.

8. ¿Por qué se deben registrar también las cosas que funcionaron bien?

9. ¿Por qué una lección solo está aprendida cuando cambia el sistema?

---

## Sección práctica

**Ejercicio 1. Analizar un incidente de Oracle.**

```text
Lunes 22:00      Empieza a fallar la copia de archived logs (disco de copias lleno, sin alerta)
Martes 23:00     Un proceso mensual genera el triple de redo
Miércoles 06:30  Alerta: FRA al 95 %
Miércoles 07:05  ORA-00257: se bloquean las sesiones que escriben
Miércoles 07:20  La guardia inicia el procedimiento (no tenía acceso y tuvo que pedirlo)
Miércoles 07:50  Se libera espacio de forma segura
Miércoles 07:55  Servicio normal, sin pérdida de datos
```

a) Calcula cuánto tiempo estuvo oculto el fallo y cuánto duró el impacto.
b) Calcula el tiempo entre la alerta y la actuación.
c) Identifica desencadenante, causa raíz, dos factores contribuyentes y uno mitigante.
d) Escribe la cadena de porqués, con cuatro niveles como mínimo.
e) ¿Qué barreras existían, cuáles fallaron y cuáles faltaban?

**Ejercicio 2. Mejorar las acciones.** Reescribe cada una con criterio de cierre, responsable y fecha:

a) «Tener más cuidado con los borrados».
b) «Revisar el archivado de PostgreSQL».
c) «Mejorar la documentación de la FRA».
d) «Formar al equipo en *failover*».
e) Clasifica las cuatro nuevas acciones según su eficacia.

**Ejercicio 3. Conducir la reunión.** Una persona ejecutó un `DROP TABLE` en producción creyendo que estaba en pruebas.

a) Escribe tres preguntas adecuadas y dos que evitarías.
b) Un directivo pregunta: «¿Quién ha sido?». Responde.
c) Enumera cuatro condiciones del sistema que permitieron el error.
d) Propón una acción para cada una.
e) ¿Qué información conservarías antes de la reunión y en qué plazo?

**Ejercicio 4. Medir la mejora.** Tres incidentes tuvieron 50, 20 y 35 minutos de recuperación. De 24 acciones comprometidas, 18 se cerraron a tiempo. Hubo 16 problemas encontrados en pruebas y 4 en producción. Dos incidentes tenían la misma causa.

a) Calcula el tiempo medio de recuperación.
b) Calcula el porcentaje de acciones cerradas a tiempo.
c) Calcula el porcentaje de problemas detectados en pruebas. ¿Es buena señal?
d) ¿Qué indica la causa repetida?
e) Escribe una consulta que muestre las acciones vencidas. La tabla es `acciones(pir, accion, propietario, fecha_compromiso, estado)`.

**Ejercicio 5. Escribir el informe y extender la lección.** Usa el incidente del Ejercicio 1.

a) Escribe el resumen para dirección en cinco líneas, sin lenguaje técnico.
b) Enumera las secciones del informe técnico.
c) Escribe cuatro acciones; al menos una debe eliminar el riesgo o crear una barrera automática.
d) Convierte la lección en cinco puntos del estándar de alta de bases de datos, válidos para ambos motores.
e) ¿Cómo comprobarás dentro de tres meses que las acciones han sido eficaces?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Muestran debilidades sin el coste de un incidente real. |
| T2 | Busca causas del sistema; cada mejora tiene responsable y fecha. |
| T3 | Lo que inicia; condición necesaria; lo que empeora; lo que limita. |
| T4 | Hay que explicar qué permitió el error y qué barrera faltaba. |
| T5 | Cadena clara; muchas causas de distintas categorías. |
| T6 | Ordena hechos y descubre retrasos y señales ignoradas. |
| T7 | Eliminación, barrera automática, procedimiento y formación. |
| T8 | Para mantenerlas y reforzarlas. |
| T9 | Un informe sin cambios no evita la repetición. |
| P1 | a) 32 h 30 min hasta la alerta; 50 min. b) 50 min. c) Proceso mensual; copia fallida sin alerta; falta de acceso y alerta tardía; procedimiento seguro sin pérdida. d) Llega a una causa del proceso, no a una persona. e) Alerta de FRA tardía; copia fallida; faltaban alerta de copia, control de capacidad y acceso previo. |
| P2 | a) Permisos mínimos y confirmación. b) Alerta si el fallo es posterior al último éxito durante 15 min. c) Actualizar el *runbook* y probarlo. d) Ejercicio con resultado medido. e) Barreras primero; después procedimiento y formación. |
| P3 | a) Qué veía, qué esperaba y qué habría ayudado; evitar «¿por qué no miraste?» y «¿quién falló?». b) Interesa saber por qué fue posible y cómo evitarlo. c) Permisos amplios, entornos iguales, sin confirmación y credenciales compartidas. d) Una medida concreta por condición. e) Logs, comandos, métricas y conversaciones, en 24 a 72 h. |
| P4 | a) 35 min. b) 75 %. c) 80 %: sí, se descubren antes de afectar al negocio. d) Las acciones no fueron eficaces o no se cerraron. e) Estado distinto de cerrada y fecha anterior a hoy, ordenado por fecha. |
| P5 | a) Qué ocurrió, impacto, causa sencilla, estado y medidas. b) Resumen, impacto, cronología, causas, aciertos, fallos, acciones, lecciones y anexos. c) Alerta de copia, capacidad, acceso de guardia y previsión del proceso mensual. d) Copia, archivado, espacio, prueba de restauración e inventario o *runbook*. e) Provocar el fallo en pruebas, revisar alertas, tiempos y repeticiones. |
