# Examen diario — Semana 73, Día 4: Rollback

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 73, Día 4: *Rollback*), `FUNDAMENTALS/S73D4_ROLLBACK.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y decisión):**
  - Vuelta atrás antes y después de abrir el destino.
  - Punto de no retorno.
  - Replicación inversa, switchback y puntos de restauración.
  - Criterios, autoridad y momentos de decisión.
  - Vuelta atrás con pérdida y corrección hacia delante.
  - Ensayo, secuencias y conservación del origen.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Runbook completo de cutover e hipercuidado → Semana 73, Día 5; migración simulada → Día 6 (no se evalúa).
  - Proyecto final → Semana 74 en adelante.
  - Data Guard (Semanas 47 y 48), `pg_upgrade`, replicación lógica y AutoUpgrade (Semana 64), escalamiento (Semana 70), vuelta atrás de un cambio normal (Semana 71) y migración y validación (Semana 73, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué es más fácil volver antes de abrir escrituras en el destino?

2. ¿Qué es el punto de no retorno?

3. ¿Para qué sirve la replicación inversa?

4. ¿Por qué aumentar `COMPATIBLE` en Oracle limita la vuelta atrás?

5. ¿Qué diferencia hay entre `pg_upgrade` con copia y con `--link` al querer volver?

6. ¿Qué se pierde al volver a un punto de restauración?

7. ¿Por qué los criterios se escriben antes del cambio?

8. ¿Qué es el sesgo de coste hundido?

9. ¿Cuándo puede ser mejor corregir que volver?

---

## Sección práctica

**Ejercicio 1. Elegir la vuelta atrás.** Indica el método y si se pierden datos:

a) La validación falla y el destino aún no se ha abierto
b) PostgreSQL migrado con replicación lógica; hace 6 horas que se escribe en el destino y hay replicación inversa al día
c) Oracle migrado con Data Guard, misma versión
d) Actualización de Oracle con punto de restauración garantizado; hubo 2 horas de escrituras
e) `pg_upgrade --link` y el clúster nuevo ya arrancó

**Ejercicio 2. Escribir los procedimientos.**

a) Escribe los pasos para volver antes de abrir el destino.
b) Escribe los pasos para volver después, con replicación inversa.
c) ¿Por qué la suscripción inversa se crea sin copiar los datos?
d) ¿En qué momento exacto debe crearse?
e) ¿Por qué hay que quitar antes la replicación de ida?

**Ejercicio 3. Ajustar secuencias.** En el destino, `pedidos_id_seq` va por 845.200. En el origen quedó en 840.000.

a) ¿Qué pasará si vuelves sin ajustarla?
b) Escribe el ajuste en el origen, con un margen de 1.000.
c) ¿Qué valor dará la siguiente llamada a `nextval`, si la secuencia avanza de uno en uno?
d) ¿Por qué se deja un margen?
e) ¿Cuándo se ejecuta?

**Ejercicio 4. Fijar decisiones.** La ventana va de 02:00 a 06:00. Volver tarda 40 minutos y quieres 20 de margen.

a) ¿Cuál es la última hora para decidir la vuelta atrás?
b) Escribe cuatro criterios de activación con números o hechos claros.
c) ¿Quién decide antes de abrir el destino y quién después?
d) A las 04:55, el equipo dice «nos faltan diez minutos» por tercera vez. ¿Qué haces?
e) Define un punto de no retorno para un sistema con cierre mensual.

**Ejercicio 5. Resolver casos.**

a) El destino lleva 5 horas abierto, no hay replicación inversa y los datos parecen dañados. Escribe tres opciones para el negocio.
b) Una consulta va lenta por falta de un índice. ¿Vuelves o corriges?
c) Durante el periodo de vuelta atrás se quiere añadir una columna en el destino. ¿Qué riesgo hay?
d) La replicación inversa lleva dos días parada. ¿Qué cambia en tu plan?
e) Nadie ensayó la vuelta atrás porque «es sencilla». ¿Qué respondes?
f) Se volvió al sistema antiguo sin pérdida. Escribe el mensaje a los usuarios y los siguientes pasos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El destino aún no tiene datos propios. |
| T2 | Momento en que volver deja de ser posible o razonable. |
| T3 | Mantener el origen al día con lo escrito en el destino. |
| T4 | Impide abrir los mismos ficheros con la versión anterior. |
| T5 | El clúster antiguo se conserva; con enlaces deja de ser seguro al arrancar el nuevo. |
| T6 | Todo lo escrito después. |
| T7 | Evita decisiones bajo presión. |
| T8 | Seguir porque ya se ha invertido mucho esfuerzo. |
| T9 | Causa conocida, arreglo rápido y seguro, o vuelta con pérdida. |
| P1 | a) Reabrir el origen; no. b) Volver por la réplica inversa; no, si está al día. c) Switchover de vuelta; no. d) Flashback; sí, esas 2 horas. e) Backup o réplica conservada; sí, si no se guardan los cambios. |
| P2 | a) Decidir, bloquear destino, abrir origen, redirigir, comprobar y avisar. b) Decidir, parar escrituras, retraso cero, secuencias, redirigir y comprobar. c) Ambos lados ya son iguales. d) Sin escrituras, tras sincronizar y antes de abrir. e) Evitar que los cambios vuelvan en círculo. |
| P3 | a) Claves repetidas. b) `setval` con 846.200. c) 846.201. d) Protege de valores ya usados. e) Con el destino sin escrituras y antes de abrir el origen. |
| P4 | a) 05:00. b) Datos, función crítica, latencia, tiempo o estabilidad. c) Responsable del cambio; junto con el negocio. d) Aplicar el límite y volver si no se cumple el criterio. e) Tras superar el cierre y con aprobación formal. |
| P5 | a) Corregir allí, volver reconciliando o volver con pérdida; tiempo y riesgo de cada una. b) Corregir, con plazo y medida. c) Puede romper la réplica inversa. d) La vuelta sin pérdida no está garantizada: repararla y avisar. e) Sin prueba no se conoce ni el tiempo ni el resultado. f) Estado, impacto y próximo aviso; causa, plan y nuevo ensayo. |
