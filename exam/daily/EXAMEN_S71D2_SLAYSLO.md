# Examen diario — Semana 71, Día 2: SLA y SLO

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 71, Día 2: *SLA y SLO*), `FUNDAMENTALS/S71D2_SLA_Y_SLO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y gobierno):**
  - SLI, SLO, SLA, OLA y contratos con proveedores.
  - Definición precisa de un indicador.
  - Ventanas de medición.
  - Presupuesto de errores y su política.
  - Alertas por ritmo de consumo.
  - Informes, revisión y errores de diseño.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Capacidad → Semana 71, Día 3; costos → Día 4; documentación → Día 5.
  - Cumplimiento y gestión de riesgos → Semana 72.
  - RPO y RTO (Semana 51), alertas (Semana 60), disponibilidad en serie y presupuesto de errores básico (Semana 67), latencia y percentiles (Semana 68), incidentes (Semana 70) y gestión de cambios (Semana 71, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre SLI, SLO y SLA?

2. ¿Qué es un OLA y con quién se acuerda?

3. ¿Por qué el SLO debe ser más exigente que el SLA?

4. ¿Por qué «PostgreSQL está arriba» no es un buen indicador?

5. ¿Qué diferencia hay entre una ventana móvil y una de calendario?

6. ¿Por qué un presupuesto de errores necesita una política acordada?

7. ¿Por qué no se propone un SLO del 100 %?

8. ¿Qué ventaja tiene alertar por ritmo de consumo del presupuesto?

9. ¿Por qué el SLA del proveedor de nube no garantiza el tuyo?

---

## Sección práctica

**Ejercicio 1. Definir indicadores.** Para cada servicio escribe un SLI, dónde se mide y un objetivo razonable:

a) Escrituras de la base de pedidos
b) Tiempo de respuesta de la API de pedidos
c) Datos recientes en las réplicas de lectura
d) Carga nocturna del data warehouse
e) Backups que de verdad se pueden restaurar

**Ejercicio 2. Calcular el presupuesto.** El SLO es 99,95 % en 30 días.

a) ¿Cuántos minutos de caída total permite?
b) Hay 40 millones de transacciones. ¿Cuántas pueden fallar?
c) Fallaron 12.000. ¿Qué parte del presupuesto se consumió?
d) El 0,72 % de las peticiones está fallando ahora. ¿Cuántas veces más rápido de lo sostenible se consume?
e) A ese ritmo, ¿cuánto dura un presupuesto completo?

**Ejercicio 3. Comprobar un compromiso.** Ventas quiere ofrecer un 99,9 % mensual. El servicio depende en serie de un balanceador (99,99 %), una aplicación (99,9 %) y una base gestionada (99,95 %).

a) Calcula la disponibilidad conjunta.
b) ¿Está respaldado el compromiso?
c) Propón dos opciones.
d) ¿Qué SLO interno pondrías si se logra respaldar el 99,9 %?
e) El proveedor paga créditos si falla. ¿Cubren el daño del negocio?

**Ejercicio 4. Aplicar la política.** Escribe:

a) Qué cambios se permiten con más del 50 %, menos del 25 % y 0 % del presupuesto
b) Qué ocurre si un solo incidente consume el 35 %
c) Una alerta de consumo rápido con dos ventanas. Explica para qué sirve cada una.
d) Qué responder a producto si pide un cambio de riesgo con el presupuesto agotado
e) Tres exclusiones del SLA redactadas sin ambigüedad

**Ejercicio 5. Analizar casos.**

a) Se cumplen todos los SLO, pero los usuarios se quejan. ¿Qué revisas?
b) Un SLO se incumple cada mes y nadie se queja. ¿Qué propones?
c) La latencia media es 40 ms y hay quejas de lentitud. ¿Qué falta medir?
d) El equipo tiene 45 SLO. ¿Qué haces?
e) El informe mensual dice: objetivo 99,9 %, resultado 99,94 %. Calcula el presupuesto consumido y escribe el comentario para la dirección.
f) `replay_lag` sale vacío en una réplica. ¿Significa que no cumple? Explica cómo lo tratas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Medida; objetivo interno; compromiso con consecuencias. |
| T2 | Acuerdo entre equipos internos que sostiene el servicio. |
| T3 | Da margen para actuar antes de incumplir. |
| T4 | No muestra si el usuario puede trabajar. |
| T5 | Experiencia reciente; periodo del contrato que se reinicia. |
| T6 | Sin consecuencias pactadas solo es un número. |
| T7 | Es irreal e impide cambiar. |
| T8 | Avisa según el daño al usuario, con menos ruido. |
| T9 | Es solo una parte de la cadena y compensa con créditos. |
| P1 | a) Transacciones de sonda correctas sobre totales. b) Porcentaje bajo un umbral, medido en la API. c) Tiempo con retraso menor que un límite. d) Días terminados antes de una hora. e) Restauraciones de prueba correctas y en plazo. Objetivos razonados. |
| P2 | a) 21,6. b) 20.000. c) 60 %. d) 14,4 veces. e) Unas 50 horas. |
| P3 | a) Cerca de 99,84 %. b) No. c) Añadir redundancia, rebajar el compromiso o aceptar el riesgo con el negocio. d) Más alto, por ejemplo 99,95 %. e) Normalmente no. |
| P4 | a) Normales; bajo riesgo; solo fiabilidad. b) Postmortem obligatorio según la política. c) La larga confirma el daño y la corta indica que sigue. d) Aplazar o decidir según lo pactado. e) Preaviso, límites y causas concretas. |
| P5 | a) Indicador o punto de medida mal elegido. b) Revisar si es demasiado estricto y su coste. c) Percentiles altos. d) Dejar pocos, ligados a recorridos críticos. e) 60 %; cumple, con margen y riesgos claros. f) No necesariamente: puede faltar actividad; tratar el nulo y comprobar conexión. |
