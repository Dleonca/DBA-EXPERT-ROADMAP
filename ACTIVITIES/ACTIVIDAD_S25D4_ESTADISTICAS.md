# Actividad práctica — Semana 25, Día 4: Estadísticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S25D4_ESTADISTICAS_ORACLE.md`).

## 1. Lo que la tarea automática no cubre

Identifica, para cada escenario, por qué la tarea automática de estadísticas no basta y qué harías:

a) Una carga diurna a las 10:00 inserta 50 millones de filas y las consultas de las 11:00 usan planes malos.
b) Cada día se crea una partición nueva de `EVENTOS` y el primer día sus consultas son muy lentas.
c) Una columna de fecha creciente hace que las consultas por "hoy" se estimen como de cero filas.
d) La tarea aparece como `STOPPED` cada noche y varias tablas grandes nunca se procesan.
e) Una tabla de trabajo se vacía y se llena varias veces al día.

## 2. "La consulta empezó a ir lenta"

Una consulta crítica pasó de 2 segundos a 4 minutos desde esta mañana. Siguiendo la guía de diagnóstico del material, describe qué comprobarías en cada paso, qué vistas usarías y qué opciones tienes de corrección inmediata y de fondo.

## 3. Gestionar el riesgo de publicar

El equipo quiere recopilar estadísticas nuevas en un sistema financiero crítico antes del cierre de mes. Diseña un procedimiento que reduzca el riesgo usando estadísticas pendientes, restauración y SPM. Explica además por qué el efecto de las estadísticas nuevas no es inmediato en los cursores existentes y qué harías si fuera urgente.

## 4. Estrategia para tablas particionadas

Diseña la estrategia de estadísticas para una tabla particionada de 8 TB con particiones diarias, de las que solo se modifican las de los últimos 3 días. Incluye: estadísticas incrementales, copia a particiones nuevas, bloqueo de las históricas (y cómo documentarlo), retención del historial en `SYSAUX`, y en qué momento del proceso de carga recopilarías.
