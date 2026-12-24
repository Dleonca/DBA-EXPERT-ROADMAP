# Examen diario — Semana 71, Día 3: Capacidad

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 71, Día 3: *Capacidad*), `FUNDAMENTALS/S71D3_CAPACIDAD.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de planificación y gobierno):**
  - Capacidad de negocio, de servicio y de componentes.
  - Recursos que se agotan, incluidos contadores y cuotas.
  - Gestión de la demanda.
  - Plazos y disparadores.
  - Margen, fallo de un nodo y pruebas.
  - Consolidación, nube y plan de capacidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Costos → Semana 71, Día 4; documentación → Día 5.
  - Gestión de riesgos → Semana 72; migraciones críticas → Semana 73.
  - Proyección y modelos de crecimiento (Semana 39), vacuum y XID, AWR, réplicas, particionamiento (Semana 67), multirregión (Semana 68), gestión de cambios y SLO (Semana 71, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre capacidad de negocio, de servicio y de componentes?

2. ¿Por qué «días hasta agotarse» es mejor que «porcentaje usado»?

3. ¿Qué es un disparador de ampliación y cómo se calcula?

4. ¿Por qué se dimensiona para el pico y no para la media?

5. Nombra tres formas de ganar capacidad sin comprar recursos.

6. ¿Por qué hay que contar con la pérdida de un nodo?

7. ¿Qué riesgos tiene el autoescalado de disco sin límite?

8. ¿Por qué se guardan al menos 13 meses de métricas?

9. ¿Qué ventajas y riesgos tiene consolidar bases?

---

## Sección práctica

**Ejercicio 1. Calcular fechas.** Un volumen de 4.000 GB tiene 2.800 GB usados y crece 20 GB al día.

a) ¿Cuántos días faltan para llenarse?
b) Comprar disco tarda 45 días y quieres 20 de margen. ¿Cuándo debías empezar?
c) En la nube se amplía en un día, con el mismo margen. ¿Cuándo empiezas?
d) ¿Qué harías mientras llega el disco?
e) El crecimiento se duplica en campaña. ¿Cómo cambia tu plan?

**Ejercicio 2. Pasar del negocio a la CPU.** Hoy hay 300.000 pedidos al día. Cada 1.000 pedidos suponen 0,04 sesiones activas en hora pico. Se espera un 50 % más y una campaña que duplica el pico.

a) Calcula las sesiones activas previstas en un pico normal.
b) Calcúlalas en campaña.
c) Con un uso máximo del 60 %, ¿cuántos núcleos hacen falta?
d) Hay 40 núcleos. Propón tres opciones, con plazo y riesgo.
e) ¿Cómo compruebas que el 0,04 es fiable?

**Ejercicio 3. Vigilar contadores y límites.**

a) Una clave `integer` va por 1.500 millones y suma 3 millones al día. ¿Cuántos días quedan?
b) ¿Por qué hay que empezar mucho antes el cambio a `bigint`?
c) Escribe una consulta de PostgreSQL que muestre la edad de XID por base.
d) Tres nodos trabajan al 60 % y uno cae. ¿Qué uso tendrán los otros dos, si la carga se reparte por igual?
e) La región de DR tiene cuota para la mitad de la carga. ¿Qué pasaría en un failover?

**Ejercicio 4. Probar antes de la campaña.** Indica qué prueba usas y qué mides:

a) Comprobar que se cumple el SLO con la carga prevista
b) Encontrar el punto en que el sistema se satura
c) Detectar un problema que aparece tras muchas horas
d) Comprobar un failover con carga máxima
e) ¿Por qué no basta una prueba con una base pequeña?

**Ejercicio 5. Presentar el plan.**

a) Escribe un resumen de cinco líneas para la dirección con el caso del Ejercicio 2.
b) Clasifica en rojo, ámbar o verde: 20 días restantes y plazo de 30; 50 días y plazo de 30; 200 días y plazo de 30. Explica la regla.
c) Una instancia compartida sufre por una base que consume toda la CPU. ¿Qué propones en PostgreSQL y en Oracle?
d) Hubo cuatro ampliaciones de emergencia en un año. ¿Qué indica y qué cambias?
e) La previsión fue de 500 GB y el crecimiento real, de 650. ¿Qué error hubo y qué haces?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Demanda futura; necesidad para cumplir; recursos concretos. |
| T2 | Tiene en cuenta el ritmo de crecimiento. |
| T3 | Fecha de agotamiento menos plazo y margen. |
| T4 | El servicio falla en el pico. |
| T5 | Optimizar, mover cargas, limitar, archivar o separar. |
| T6 | Los demás deben absorber su carga. |
| T7 | Coste alto y crecimiento oculto. |
| T8 | Permite comparar con la misma época del año anterior. |
| T9 | Mejor uso y menos coste; vecino ruidoso y mayor impacto. |
| P1 | a) 60. b) Hace 5 días. c) Dentro de 39 días. d) Limpiar, archivar o reducir retención con seguridad. e) Recalcular por periodos y adelantar el disparador. |
| P2 | a) 18. b) 36. c) 60. d) Optimizar, ampliar o separar lecturas, con compromisos. e) Compararlo con otros periodos y la campaña anterior. |
| P3 | a) Unos 215. b) Reescritura, aplicaciones y pruebas. c) `age(datfrozenxid)` en `pg_database`, ordenada. d) 90 %, con latencia en riesgo. e) No podría asumir la carga: pedir cuota y probar. |
| P4 | a) Carga; latencia y errores. b) Estrés; punto de saturación. c) Resistencia; tendencias de memoria, bloat o WAL. d) Fallo bajo carga; recuperación y SLO. e) Cambian caché, planes y duración. |
| P5 | a) Riesgo, fecha, opciones y recomendación en lenguaje de negocio. b) Rojo, ámbar y verde; menor que el plazo, menor que dos plazos y resto. c) Límites por rol o pool, o separar; Resource Manager. d) Falta de anticipación: tendencias y revisiones. e) Real un 30 % mayor: revisar supuestos y modelo. |
