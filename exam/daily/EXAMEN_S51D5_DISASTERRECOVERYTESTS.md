# Examen diario — Semana 51, Día 5: Disaster recovery tests

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 51, Día 5: *Disaster recovery tests*), `FUNDAMENTALS/S51D5_DISASTER_RECOVERY_TESTS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de planificación y evaluación):**
  - Tipos de prueba y su impacto.
  - Pruebas de componente y de extremo a extremo.
  - Escenarios, criterios de éxito y calendario.
  - Entornos aislados y efectos secundarios.
  - Medición de RTA y RPA.
  - Hallazgos, informe y acciones.
  - Automatización y pruebas de *ransomware*.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Simulación empresarial → Semana 51, Día 6 (no se evalúa).
  - Auditoría, pruebas detalladas de restauración y *failover*, *runbooks* y lecciones aprendidas → Semana 52.
  - Automatización en Bash y Ansible → Semanas 53 y 56.
  - RPO y RTO, planes, copias externas e inmutabilidad (Semana 51, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué un plan no probado es solo una suposición?

2. Diferencia ejercicio de mesa, simulación, prueba en paralelo y conmutación real.

3. ¿Por qué no basta con probar cada componente por separado?

4. ¿Por qué los criterios de éxito se fijan antes de la prueba?

5. ¿Qué peligros tiene restaurar una copia de producción en un entorno mal aislado?

6. ¿Por qué debe ejecutar el procedimiento alguien que no lo escribió?

7. ¿Por qué un hallazgo puede considerarse un buen resultado?

8. ¿Qué distingue una prueba de *ransomware* de una restauración normal?

9. ¿Cómo se limita el riesgo de una prueba de caos?

---

## Sección práctica

**Ejercicio 1. Elegir la prueba.** Indica tipo, entorno y frecuencia:

a) Comprobar que los responsables saben quién decide.
b) Comprobar que la copia de `pg-erp` se puede restaurar.
c) Comprobar que la región B soporta la carga, sin parar producción.
d) Comprobar que la empresa puede trabajar dos días desde la región B.
e) Comprobar que el Fast-Start Failover responde.

**Ejercicio 2. Medir.** Prueba de caída del sitio; RTO de 60 minutos y RPO de 1 minuto.

```text
06:00:00 se simula la caída      06:04:00 llega la alerta
06:22:00 se decide activar       06:31:00 base disponible en B
06:44:00 clientes redirigidos    06:58:00 negocio valida
Último latido presente en B: 05:59:21
```

a) Calcula el RTA y cada fase.
b) Calcula el RPA.
c) ¿Se cumplen los objetivos? ¿Con qué margen?
d) ¿Qué fase mejorarías primero?
e) ¿Es correcto dar por terminada la prueba a las 06:31?

**Ejercicio 3. Preparar la restauración aislada.**

a) En PostgreSQL, ¿cómo evitas que la base restaurada archive en el repositorio de producción?
b) Enumera otros cuatro efectos secundarios que hay que bloquear.
c) Escribe las comprobaciones técnicas de PostgreSQL y de Oracle.
d) En Oracle, ordena: `RESTORE CONTROLFILE`, `SET DBID`, `RECOVER DATABASE`, `RESTORE DATABASE`, `RESTORE SPFILE`, `OPEN RESETLOGS`, montar.
e) ¿Por qué no debes registrar esa base en el catálogo de producción?
f) ¿Qué haces con los datos personales al terminar?

**Ejercicio 4. Escribir un informe.** Resultados: ERP, 47 minutos; Facturación, 71; objetivo, 60. Un servicio no arrancó en la región B y costó 18 minutos. El TTL del DNS era de una hora. Una ruta del procedimiento era antigua.

a) ¿Qué sistema incumple y por cuánto?
b) ¿Se habría cumplido sin el fallo del servicio?
c) Clasifica los tres hallazgos por gravedad.
d) Escribe una acción con responsable y fecha para cada uno.
e) ¿Basta con corregirlos? ¿Qué falta?

**Ejercicio 5. Diseñar el programa anual.** Hay dos bases críticas y cinco secundarias.

a) Diseña un calendario con seis pruebas distintas.
b) Escribe el plan resumido de una conmutación real: alcance, criterios, vuelta atrás y aprobación.
c) ¿Qué automatizarías y por qué usarías un punto de recuperación aleatorio?
d) Describe la prueba de *ransomware*, sin usar credenciales de producción.
e) El director propone suspender las pruebas porque «nunca ha pasado nada». Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No se conocen tiempos, accesos ni errores reales. |
| T2 | Conversación; ejecución aislada; sitio secundario junto a producción; traslado real. |
| T3 | Los fallos aparecen también en dependencias, red y coordinación. |
| T4 | Evitan interpretar el resultado a conveniencia. |
| T5 | Archivar, enviar datos, ejecutar tareas o exponer información. |
| T6 | Descubre pasos implícitos y dependencia de una persona. |
| T7 | Se detecta y corrige antes de un desastre real. |
| T8 | Entorno limpio, acceso independiente, punto anterior y análisis del contenido. |
| T9 | Hipótesis, alcance pequeño, forma de parar y preproducción primero. |
| P1 | a) Mesa; semestral. b) Componente, aislado; semanal o mensual. c) En paralelo, región B; semestral. d) Conmutación real; anual. e) Componente, preproducción; trimestral. |
| P2 | a) 58 min: 4, 18, 9, 13 y 14. b) 39 s. c) Sí: 2 min y 21 s. d) Decisión, la más larga. e) No: faltan clientes y validación. |
| P3 | a) `--archive-mode=off`. b) Tareas, suscripciones, correos, integraciones o DNS. c) Arranque, `pg_amcheck` y recuentos; `VALIDATE CHECK LOGICAL DATABASE` y consultas funcionales. d) DBID, spfile, control file, montar, restaurar, recuperar y abrir. e) Tiene el mismo DBID y confundiría los registros. f) Borrarlos de forma segura o tratarlos según la política. |
| P4 | a) Facturación, 11 min. b) Sí: 53 min. c) Servicio, alta; DNS, media; ruta, baja. d) Corregir y verificar, reducir el TTL y actualizar, con responsable y fecha. e) No: repetir la prueba. |
| P5 | a) Restauración, PITR, *switchover*, mesa, simulación y copia inmutable, con las críticas más a menudo. b) Objetivos medibles, límite horario de vuelta y aprobación del negocio. c) Restauración y verificación; prueba toda la ventana, no solo la última copia. d) Repositorio protegido, credenciales de emergencia, red aislada y revisión. e) La evidencia reduce riesgo y revela cambios; un desastre no es buen momento para aprender. |
