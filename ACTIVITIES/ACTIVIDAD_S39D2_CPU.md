# Actividad práctica — Semana 39, Día 2: CPU

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S39D2_CPU.md`).

## 1. Utilización frente a saturación

Un servidor de 16 núcleos muestra un 85 % de utilización de CPU y una *run queue* media de 40. Otro servidor muestra un 85 % de utilización y una *run queue* de 6. Explica la diferencia entre utilización y saturación, qué indica cada caso y qué métricas del SO consultarías para distinguir si la carga es CPU-bound o I/O-bound.

## 2. CPU que no produce trabajo

Tras un aumento del 30 % de la concurrencia, la CPU pasó del 50 % al 90 %, pero las transacciones por segundo solo aumentaron un 5 %. Explica qué fenómeno indica, qué métrica usarías para detectarlo (coste de CPU por transacción) y qué causas de contención del material investigarías en PostgreSQL y en Oracle.

## 3. Causas de CPU alta

Para cada situación, identifica la causa de consumo de CPU y la corrección:

a) Una aplicación genera consultas con literales y Oracle muestra mucho `hard parse elapsed time`.
b) Una consulta corta de PostgreSQL pasa la mitad de su tiempo en compilación JIT.
c) Una consulta hace 2.000 millones de lecturas lógicas para devolver 50 filas, con un ratio de aciertos del 99,9 %.
d) Un servidor con SGA de 200 GB sin huge pages tiene CPU de sistema elevada.
e) Una máquina virtual muestra tiempo de CPU "robado" alto.

## 4. Medir CPU en Oracle

a) Explica la diferencia entre `DB time` y `DB CPU`, y qué indica una relación `DB CPU / DB time` del 80 %.
b) ASH muestra muchas sesiones `ON CPU`, pero `DB CPU` del modelo de tiempo es bastante menor. Explica la discrepancia ("CPU + Wait for CPU") y qué concluyes.
c) Compara con `CPU_COUNT` cómo saber si la instancia está usando todas sus CPU, y qué papel tiene ese parámetro en el *instance caging*.
