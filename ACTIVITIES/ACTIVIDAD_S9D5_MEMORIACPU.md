# Actividad práctica — Semana 9, Día 5: Memoria y CPU

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S9D5_MEMORIA_CPU.md`).

1. **Interpretar la memoria.** Un servidor PostgreSQL de 128 GB muestra en `free` una columna "free" de 3 GB y una "available" de 70 GB; el equipo de infraestructura quiere añadir memoria porque "solo quedan 3 GB libres". Explica, según el material, qué representan las columnas, qué parte ocupa la caché de páginas y si el servidor tiene de verdad falta de memoria. Explica también por qué la suma del RSS de todos los procesos de PostgreSQL da una cifra mayor que la memoria física y qué medida (PSS) usarías en su lugar.

2. **Presupuesto de memoria y páginas enormes.** Elabora el presupuesto de memoria de un servidor dedicado de 64 GB para cada motor: memoria del sistema operativo, memoria compartida (`shared_buffers` / SGA), memoria por sesión (`work_mem`, `maintenance_work_mem` / PGA) y margen de seguridad, suponiendo 300 conexiones. Calcula cuántas páginas enormes de 2 MB habría que reservar para la memoria compartida de cada motor y explica qué ocurre si se reservan menos de las necesarias. Indica qué riesgo de NUMA y qué riesgo de intercambio (*swap*) vigilarías.

3. **Diagnóstico de CPU con la metodología USE.** Aplica utilización, saturación y errores a estos síntomas y decide en cada caso si el cuello de botella es CPU, E/S u otra cosa:
   - a) `vmstat` muestra `us` 85 %, `wa` 1 % y la columna `r` con 40 procesos en un servidor de 16 CPU.
   - b) `wa` 45 %, CPU de usuario baja y la carga media es alta.
   - c) En una máquina virtual, la columna `st` (*steal*) llega al 30 %.
   - d) Muchos cambios de contexto con 2 000 conexiones activas.

   Indica qué señal en la base (eventos de espera, sesiones activas) confirmaría cada diagnóstico.

4. **CPU, paralelismo y licenciamiento.** El equipo propone pasar de 16 a 64 núcleos para acelerar los informes. Analiza: (a) cómo usa la CPU cada motor (un proceso por sesión, paralelismo de consultas) y si más núcleos acelerarían una consulta que se ejecuta en una sola sesión sin paralelismo; (b) qué parámetros de paralelismo revisarías en cada motor; (c) por qué en Oracle el número de núcleos tiene un impacto directo en el costo de licencias y qué consideraciones del material sobre máquinas virtuales y nube aplican.
