# Actividad práctica — Semana 73, Día 5: Cutover

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S73D5_CUTOVER.md`).

## 1. El runbook de corte

Redacta un extracto de runbook de corte para una migración de PostgreSQL 13 a 17 con replicación lógica, con las fases del material: preparación (T-30 a T-1), congelación de escrituras y procesos, sincronización final, validación, cambio de conexiones, verificación, apertura y puntos de decisión. Para cada paso, indica responsable, tiempo estimado, criterio de éxito y acción si falla.

## 2. Momento, roles y centro de mando

a) Explica los criterios para elegir el momento del corte (carga, ciclos de negocio, disponibilidad de personas, margen para la vuelta atrás).
b) Diseña los roles del corte y la organización del centro de mando (cronología, tableros, canales).
c) Explica por qué la ventana debe incluir el tiempo de la vuelta atrás y un margen, y por qué no se deben tomar decisiones críticas con equipos agotados.

## 3. Congelación y cambio de conexiones

a) Describe cómo verificarías la ausencia de escrituras en el origen y por qué `default_transaction_read_only` no basta por sí solo.
b) Explica cómo dejarías Oracle en solo lectura para el corte.
c) Explica por qué los trabajos programados y las integraciones son una fuente habitual de errores en el corte y cómo los controlarías.
d) Explica cómo gestionarías una desviación del runbook durante el corte.

## 4. Después del corte

a) Diseña la verificación posterior antes de abrir a los usuarios.
b) Diseña el panel de hipercuidado (indicadores) y su duración según los ciclos de negocio.
c) Redacta los mensajes de comunicación del corte (inicio, avance, finalización).
d) Diseña el informe de cierre (punto de no retorno, retirada del origen, criterios de éxito, lecciones aprendidas) y define indicadores del corte.
e) Explica qué partes del corte automatizarías y cuáles dejarías como decisión humana.
