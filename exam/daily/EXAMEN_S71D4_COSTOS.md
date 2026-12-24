# Examen diario — Semana 71, Día 4: Costos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 71, Día 4: *Costos*), `FUNDAMENTALS/S71D4_COSTOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis y gobierno):**
  - Coste total de propiedad (TCO).
  - Factores de coste en la nube.
  - Licencias de Oracle y costes de PostgreSQL.
  - FinOps, etiquetas y economía unitaria.
  - Reservas y dimensionamiento.
  - Coste de la fiabilidad y control continuo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Documentación → Semana 71, Día 5.
  - Auditorías, cumplimiento y gestión de riesgos → Semana 72.
  - Migraciones críticas → Semana 73.
  - Servicios de nube (Semanas 61 y 62), Terraform (Semana 63), migraciones (Semana 64), multirregión (Semana 68), SLO y capacidad (Semana 71, Días 2 y 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es el TCO y por qué no basta con comparar el precio de dos servidores?

2. ¿Por qué PostgreSQL no tiene coste cero?

3. ¿Qué diferencia hay entre las métricas Processor y Named User Plus de Oracle?

4. ¿Por qué una consulta a ASH puede causar un problema de licencias?

5. ¿Para qué sirven las etiquetas de los recursos?

6. ¿Qué diferencia hay entre showback y chargeback?

7. ¿Qué dice el coste por cada 1.000 pedidos que no dice el coste total?

8. ¿Qué parte de la carga conviene reservar y cuál no?

9. ¿Por qué no todos los servicios necesitan la misma fiabilidad?

---

## Sección práctica

**Ejercicio 1. Encontrar gastos.** Indica por qué cuesta dinero y qué revisarías antes de actuar:

a) 300 instantáneas manuales sin fecha de caducidad
b) Una réplica de lectura sin conexiones desde hace dos meses
c) La aplicación en una zona y la base en otra
d) Un volumen de muchas IOPS con un uso máximo del 8 %
e) Desarrollo encendido las 24 horas

**Ejercicio 2. Calcular.**

a) El coste mensual pasa de 8.000 a 10.400 € y los pedidos, de 10 a 16 millones. Calcula el coste por 1.000 pedidos antes y después. ¿Mejora la eficiencia?
b) Un entorno se usa 60 horas de las 168 de la semana. ¿Qué parte del cómputo ahorras si lo apagas el resto?
c) ¿Qué se sigue pagando con la instancia parada?
d) Una instancia cuesta 1.000 € al mes bajo demanda o 650 € reservada durante un año. ¿Desde qué mes de uso compensa la reserva?
e) Solo se necesita durante seis meses. ¿Qué eliges y cuánto cuesta cada opción?

**Ejercicio 3. Reducir una instancia.** La CPU está por debajo del 18 % en el percentil 95 de los últimos 14 días. En el cierre mensual llega al 85 %.

a) ¿La reduces? Justifica.
b) ¿Qué otros cuatro datos miras?
c) ¿Qué puede pasar si la memoria nueva es demasiado pequeña?
d) Propón dos formas de ahorrar sin reducirla.
e) Si se reduce, ¿cómo lo haces con seguridad?

**Ejercicio 4. Controlar licencias de Oracle.**

a) ¿Qué vista muestra las funciones usadas?
b) No hay licencia de Diagnostics Pack. ¿Qué parámetro ajustas y con qué valor?
c) Una opción aparece como usada una vez hace un año. ¿Con quién hablas y qué investigas?
d) ¿Qué riesgo tiene mover la base a un clúster de virtualización grande?
e) Nombra tres formas de reducir el coste de licencias.

**Ejercicio 5. Decidir y comunicar.**

a) Haz la lista de partidas para comparar a tres años Oracle en servidores propios y PostgreSQL gestionado.
b) Alguien propone quitar Multi-AZ a pagos para ahorrar. ¿Qué respondes?
c) Diseña cinco etiquetas obligatorias y explica cómo las impones.
d) El 35 % del gasto no tiene dueño. ¿Qué haces?
e) Escribe tres mensajes cortos sobre costes: para finanzas, para la dirección y para un equipo de producto.
f) Tras una limpieza, el gasto vuelve a subir en seis meses. ¿Qué faltó?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Todos los costes de varios años con el mismo servicio. |
| T2 | Personas, soporte, infraestructura y herramientas. |
| T3 | Núcleos con su factor; usuarios con mínimos. |
| T4 | Usa un pack que necesita licencia y queda registrado. |
| T5 | Saber de quién es cada gasto. |
| T6 | Informar del coste; cargarlo al presupuesto. |
| T7 | Si se trabaja con más o menos eficiencia. |
| T8 | La base estable; no la parte variable. |
| T9 | El gasto depende del daño que evita. |
| P1 | a) Almacenamiento: retención y requisitos legales. b) Instancia completa: DR y picos. c) Transferencia: disponibilidad. d) Rendimiento sin uso: pico y tipo de volumen. e) Cómputo: horario acordado. |
| P2 | a) 0,80 y 0,65 €: mejora. b) Cerca del 64 %. c) Almacenamiento y backups. d) Desde el octavo mes: 7.800 frente a 8.000 €. e) Bajo demanda: 6.000 frente a 7.800 €. |
| P3 | a) No solo con ese dato: el cierre queda fuera o diluido. b) Memoria, E/S, failover, licencias o estacionalidad. c) Más lecturas de disco y latencia. d) Reserva, consultas, almacenamiento o generación nueva. e) Prueba, ventana, medición y vuelta atrás. |
| P4 | a) `DBA_FEATURE_USAGE_STATISTICS`. b) `CONTROL_MANAGEMENT_PACK_ACCESS = NONE`. c) Gestión de licencias; quién, cuándo y si fue automático. d) Puede exigir licenciar más núcleos. e) Edición, consolidación, retirada, menos núcleos o migración. |
| P5 | a) Licencias, soporte, equipos, red, personas, migración y riesgos. b) Comparar ahorro, impacto y SLO; decide el negocio. c) Servicio, equipo, entorno, centro de coste y criticidad, con política automática. d) Identificar, asignar plazo y bloquear nuevos sin etiqueta. e) Previsión; valor y riesgo; coste propio y acción. f) Presupuestos, alertas, políticas y revisión mensual. |
