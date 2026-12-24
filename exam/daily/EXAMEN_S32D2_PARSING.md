# Examen diario — Semana 32, Día 2: Parsing

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 32, Día 2: *Parsing*), `FUNDAMENTALS/S32D2_PARSING.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Pasos del análisis y recursos que consume cada uno.
  - `SQL_ID`, texto y firmas de coincidencia.
  - Jerarquía de cachés que evitan analizar.
  - `OPEN_CURSORS` y `SESSION_CACHED_CURSORS`.
  - Análisis fallidos.
  - Medición y coste del análisis duro; patrones de aplicación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Optimizador y transformaciones → Semana 32, Día 3.
  - `CURSOR_SHARING` en detalle, *bind peeking* y cursores adaptativos → Día 4.
  - Planes de ejecución → Día 5; *mutex* y *latches* → Semana 33.
  - Informes AWR (Semana 23, Día 3) y estructura de la *library cache* (Semana 31, Día 3) se dan por conocidos.

---

## Sección teórica

1. Enumera los pasos del análisis e indica qué recurso consume principalmente cada uno.

2. ¿Por qué dos sentencias equivalentes pueden tener `SQL_ID` distintos? Da tres ejemplos.

3. ¿Para qué sirven `FORCE_MATCHING_SIGNATURE` y `EXACT_MATCHING_SIGNATURE`?

4. Ordena de menor a mayor coste las formas de ejecutar una sentencia repetida y di qué ahorra cada nivel.

5. ¿Por qué usar variables de enlace no garantiza por sí solo que la aplicación deje de analizar?

6. Diferencia `OPEN_CURSORS` y `SESSION_CACHED_CURSORS`.

7. ¿Qué tienen de particular los análisis fallidos y por qué pueden ser un problema grave?

8. ¿Qué factores hacen que un único análisis duro tarde segundos?

9. ¿Por qué las conexiones de vida corta empeoran el análisis incluso con variables de enlace?

---

## Sección práctica

**Ejercicio 1. Interpretar estadísticas.** En un intervalo de 10 minutos:

| Estadística | Valor |
| --- | --- |
| `execute count` | 6.000.000 |
| `parse count (total)` | 5.400.000 |
| `parse count (hard)` | 1.200 |
| `parse count (failures)` | 480.000 |
| `session cursor cache hits` | 300.000 |

a) Calcula las tasas por segundo de análisis totales, duros y fallidos.
b) ¿Qué porcentaje de análisis es duro? ¿Es ese el problema?
c) ¿Qué indica la relación entre análisis y ejecuciones?
d) ¿Qué te dice la cifra de la caché de sesión?
e) ¿Cuál es la anomalía más llamativa y cómo encontrarías su origen?
f) Ordena las acciones.

**Ejercicio 2. Comparar tres versiones.** Un servicio ejecuta 2.000 veces por segundo la misma consulta. Un análisis duro cuesta 4 ms de CPU, uno blando 0,06 ms y la ejecución 0,1 ms.

a) Calcula los núcleos de CPU necesarios con literales, con enlaces analizando siempre y sin análisis.
b) ¿Qué ocurriría con la primera versión en un servidor de 8 núcleos?
c) ¿Qué problema adicional, aparte de la CPU, tendría?
d) ¿Qué debe cambiar en el código o en el controlador para llegar a la tercera?
e) ¿Merece la pena pasar de la segunda a la tercera?

**Ejercicio 3. Resolver `ORA-01000`.** Una aplicación falla con este error cada tres horas desde la última versión. `OPEN_CURSORS` es 300.

a) ¿Cuál es la causa más probable?
b) Escribe la consulta que muestre qué sentencias acumulan cursores por sesión.
c) El proveedor propone subir a 5.000. ¿Qué efecto tendría?
d) ¿Cuándo sí sería correcto aumentarlo?
e) ¿Cómo comprobarías que la corrección ha funcionado?

**Ejercicio 4. Corregir patrones.** Para cada patrón, explica el efecto y propón un remedio:

a) `WHERE id IN (:1, :2, … :n)` con *n* variable entre 1 y 900.
b) Un ORM que genera las columnas en distinto orden según la petición.
c) Un proceso que crea y elimina una tabla de trabajo en cada ejecución.
d) `SELECT 1 FROM tabla_opcional` para saber si la tabla existe.
e) Un comentario con un identificador único de petición dentro del texto de cada sentencia.

**Ejercicio 5. Un análisis de 6 segundos.** Un informe con 22 uniones sobre tablas muy particionadas tarda 6 s en analizarse y 1 s en ejecutarse. Tras cada recopilación de estadísticas, 60 usuarios lo ejecutan a la vez.

a) ¿Qué espera mostrarán 59 de ellos?
b) ¿Qué indicador del modelo de tiempo lo delata?
c) Enumera cuatro factores que podrían explicar los 6 s.
d) Propón dos formas de reducir el coste y una de evitar la coincidencia.
e) ¿Serviría la caché de cursores de sesión en este caso?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Sintaxis (CPU); semántica y privilegios (*row cache*); *hash* (CPU); búsqueda de padre e hijo (*mutex*); en el duro, optimización y memoria de la *shared pool*. |
| T2 | Se calcula sobre el texto exacto: mayúsculas, espacios, comentarios, alias o literales. |
| T3 | Agrupar sentencias que solo difieren en literales; agrupar las que difieren en formato. |
| T4 | Cursor abierto o caché del cliente → caché de sesión → blando → duro. Ahorran todo, la búsqueda, la optimización y nada. |
| T5 | Si prepara y cierra en cada ejecución, sigue haciendo análisis blandos. |
| T6 | Máximo de cursores abiertos por sesión, con error al superarlo, frente a cursores cerrados que se recuerdan. |
| T7 | No quedan reutilizables: cada intento repite el coste y consume *shared pool*. |
| T8 | Número de tablas, transformaciones, particiones, estadísticas dinámicas, histogramas, listas enormes. |
| T9 | Cada sesión nueva empieza con su caché vacía, además del coste de conectar. |
| P1 | a) 9.000, 2 y 800 por segundo. b) ≈ 0,02 %: no. c) 0,9 análisis por ejecución: no se reutilizan cursores. d) ≈ 5,6 %: ayuda poco; tamaño, sentencias variadas o sesiones cortas. e) Los fallidos: registro de alertas (19c+), evento 10035 y sesiones con más `parse count (failures)`. f) Corregir los fallidos, reutilizar sentencias, revisar la caché de sesión. |
| P2 | a) ≈ 8,2; ≈ 0,32; 0,2. b) Saturación, sin margen para nada más. c) Inundación de la *shared pool*, contención y posible `ORA-04031`. d) Reutilizar la sentencia preparada o activar la caché de sentencias. e) Ahorra poca CPU, pero reduce contención y llamadas: sí si es sencillo. |
| P3 | a) Fuga: cursores no cerrados en la nueva versión. b) `V$OPEN_CURSOR` agrupada por `sid` y `sql_id` (con el texto), por recuento descendente. c) Retrasa el fallo y consume más memoria. d) Mucho SQL estático de PL/SQL cacheado o necesidad legítima. e) `opened cursors current` estable en el tiempo. |
| P4 | a) Un `SQL_ID` por longitud: colección, tabla temporal o tamaños agrupados. b) Cursores duplicados: normalizar. c) Invalidaciones, análisis duros y DDL: tabla temporal global. d) Análisis fallidos: consultar el diccionario. e) Todas las sentencias son únicas: análisis duros; pasarlo con `DBMS_APPLICATION_INFO`. |
| P5 | a) `cursor: pin S wait on X`. b) `hard parse elapsed time` elevado con pocos duros. c) Uniones, transformaciones, particiones, estadísticas dinámicas o histogramas. d) Dividir o materializar partes, simplificar; ejecutarlo una vez tras recopilar o mantener la invalidación escalonada. e) No: evita la búsqueda, no la optimización tras una invalidación. |
