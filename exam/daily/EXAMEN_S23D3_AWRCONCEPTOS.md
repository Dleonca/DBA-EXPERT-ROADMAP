# Examen diario — Semana 23, Día 3: AWR conceptos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 23, Día 3: *AWR conceptos*), `FUNDAMENTALS/S23D3_AWR.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel conceptual, de configuración y de lectura de informes):**
  - Arquitectura (MMON, MMNL, instantáneas, tablas `WRH$`/`WRM$`, `SYSAUX`, vistas `DBA_HIST_*`).
  - Qué se guarda y por qué no se analiza un intervalo que cruza un reinicio.
  - Configuración (intervalo, retención, `TOPNSQL`, `STATISTICS_LEVEL`).
  - Líneas base (fija, ventana móvil, plantillas).
  - Informes (`awrrpt.sql`, `awrddrpt.sql`, `awrsqrpt.sql`...); ADDM.
  - Estructura de un informe y método de lectura.
  - AWR en CDB/PDB y RAC; espacio en `SYSAUX`; ciclo de una instantánea e instantáneas manuales.
  - Licencia y alternativas (Statspack); buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - ASH → Semana 23, Día 4; Scheduler → Día 5.
  - Mantenimiento de `SYSAUX` y ventanas → Semana 25.
  - SQL Tuning Advisor y perfiles SQL → Semana 37.
  - Pruebas de carga y *capacity planning* → Semanas 38 y 39.
  - Active Data Guard → Semanas 47 y 48; RAC → Semana 49.

---

## Sección teórica

1. ¿Qué es una instantánea de AWR y qué procesos intervienen? ¿Dónde se almacena y con qué vistas se consulta?

2. ¿Se guardan las diferencias o los valores acumulados? ¿Por qué no puede analizarse un intervalo que cruce un reinicio de la instancia?

3. Indica los valores por defecto de intervalo y retención, y qué ajustarías en producción. ¿Qué efecto tiene `STATISTICS_LEVEL = BASIC`?

4. Compara la línea base fija, la ventana móvil y las plantillas. ¿Qué ocurre con las instantáneas de una línea base fija al vencer la retención?

5. Relaciona cada necesidad con su *script*: intervalo de una instancia, comparación de periodos, una sentencia concreta, RAC completo, exportar datos para Soporte.

6. ¿Qué hace ADDM, cuándo se ejecuta y qué métrica intenta reducir? ¿Por qué hay que verificar sus recomendaciones?

7. Describe el método de lectura de un informe AWR. ¿Por qué no se debe empezar por las proporciones de eficiencia?

8. ¿Cómo se comporta AWR en una CDB? ¿Qué activa `AWR_PDB_AUTOFLUSH_ENABLED`?

9. ¿Qué licencia requiere AWR, dónde queda registrado su uso y qué alternativa gratuita existe?

---

## Sección práctica

**Ejercicio 1. Leer un informe.** Un informe AWR de una instancia con 16 CPU muestra: *Elapsed* 30 min, *DB Time* 960 min; eventos principales: `db file sequential read` 58 % *DB time* (latencia media 9 ms), `DB CPU` 21 %, `log file sync` 6 %.

a) Calcula las sesiones activas medias e interprétalas frente al número de CPU.
b) ¿Cuál es el componente dominante y qué significa?
c) ¿Qué sección de SQL mirarías primero y por qué no la de *Executions*?
d) ¿Qué sección te diría qué objetos intervienen?
e) ¿Con qué compararías estos datos para saber si son anormales?
f) El usuario afirma que "el *buffer hit ratio* es del 98 %, así que la base va bien". ¿Qué respondes?

**Ejercicio 2. Configuración.** Una base OLTP tiene un cierre mensual pesado y picos de cinco minutos durante el día.

a) Propón intervalo y retención, y justifícalos.
b) ¿Qué líneas base crearías?
c) ¿Qué consecuencia tiene tu propuesta en `SYSAUX` y cómo la vigilarías?
d) ¿Cómo obtendrías un informe exactamente de un proceso por lotes de 12 minutos?
e) ¿Qué limitación tendrá AWR para analizar un pico de 40 segundos?

**Ejercicio 3. Investigar una regresión.** Un informe que tardaba 2 minutos tarda 25 desde el martes.

a) ¿Qué *script* usarías para la sentencia y qué buscarías?
b) ¿Qué vistas históricas contienen sus estadísticas y sus planes?
c) ¿Cómo compararías el lunes con el martes a nivel de instancia?
d) La instancia se reinició el martes a las 03:00. ¿Cómo afecta a la elección de los intervalos?
e) ¿Qué harías si la retención de 8 días ya hubiera purgado el periodo bueno?

**Ejercicio 4. Licencia y alternativas.** Analiza:

a) Una base Standard Edition necesita historial de rendimiento. ¿Qué propones y qué se pierde?
b) ¿Es uso con licencia consultar solo `DBA_HIST_SYSMETRIC_SUMMARY` desde un *script* propio?
c) ¿Cómo evitarías el uso accidental en bases sin licencia?
d) ¿Cómo sabría Oracle en una auditoría que se usó AWR?

**Ejercicio 5. Funcionamiento y comparación.** Analiza:

a) Describe el ciclo de una instantánea, desde que vence el intervalo hasta la purga.
b) ¿Cómo selecciona AWR las sentencias que guarda? ¿Puede faltar una sentencia que te interesa?
c) ¿Qué fracción de las muestras de sesiones activas conserva AWR?
d) Compara AWR con las opciones de PostgreSQL en historial, diagnóstico automático y SQL histórico.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Copia de los valores de muchas vistas `V$` en un instante (`SNAP_ID`); la toma MMON (MMNL vuelca ASH). Tablas `WRH$`/`WRM$` en `SYSAUX`; vistas `DBA_HIST_*`. |
| T2 | Valores acumulados; el informe calcula la diferencia. Un reinicio pone los contadores a cero y la resta no tiene sentido. |
| T3 | 60 minutos y 8 días. Intervalo de 15–30 min con picos y retención de 30–45 días o más (un ciclo de negocio). `BASIC` desactiva AWR. |
| T4 | Par de instantáneas de un periodo de referencia, que no se purga; últimos N días, base de umbrales adaptativos; creación automática futura. Las de la línea base fija se conservan. |
| T5 | `awrrpt.sql`; `awrddrpt.sql`; `awrsqrpt.sql`; `awrgrpt.sql`; `awrextr.sql`. |
| T6 | Analiza cada par de instantáneas consecutivas tras tomarlas, para reducir el *DB time*, con hallazgos cuantificados. La causa raíz puede estar fuera de su alcance (aplicación). |
| T7 | Contexto (duración, *DB time*, AAS frente a CPU) → en qué se va el tiempo → qué SQL lo consume → qué objetos → comparar. Las proporciones engañan y no dicen dónde está el tiempo. |
| T8 | Instantáneas en la raíz con datos de todos los contenedores (`CON_ID`); el parámetro activa instantáneas propias en cada PDB (12.2+, `FALSE` por defecto). |
| T9 | Diagnostics Pack (Enterprise Edition); `DBA_FEATURE_USAGE_STATISTICS`; Statspack. |
| P1 | a) 960/30 = 32 sesiones activas medias, el doble de las CPU: la mayoría espera. b) Lecturas de un bloque (58 %), con latencia de 9 ms: E/S por accesos por índice. c) *SQL ordered by Reads* (y *Elapsed Time*): corresponde al evento dominante; muchas ejecuciones no implican lecturas. d) *Segments by Physical Reads*. e) Línea base o periodo equivalente con `awrddrpt.sql`. f) Una proporción alta no indica dónde se va el tiempo: el 58 % son lecturas físicas. |
| P2 | a) 15 min (o hasta 30) y al menos 35–45 días, para comparar cierres. b) Fija del último cierre correcto y plantilla periódica o de horas punta. c) Más espacio: `awrinfo.sql` y `V$SYSAUX_OCCUPANTS`. d) `CREATE_SNAPSHOT` antes y después. e) Queda diluido en el promedio del intervalo. |
| P3 | a) `awrsqrpt.sql`: cambio de plan (`PLAN_HASH_VALUE`) y variación de lecturas o tiempo por ejecución. b) `DBA_HIST_SQLSTAT`, `DBA_HIST_SQL_PLAN` (y `DBA_HIST_SQLTEXT`). c) `awrddrpt.sql` con intervalos equivalentes. d) Ningún intervalo puede cruzar las 03:00 del martes. e) No es recuperable: ampliar la retención y crear líneas base; buscar datos exportados o copias. |
| P4 | a) Statspack: menos detalle, sin ADDM ni ASH. b) Sí: consultar `DBA_HIST_*` constituye uso (confirmar excepciones en la documentación de licencias). c) `CONTROL_MANAGEMENT_PACK_ACCESS = NONE`. d) `DBA_FEATURE_USAGE_STATISTICS`. |
| P5 | a) MMON lee las `V$` → inserta en `WRH$` → elige SQL → vuelca ASH → lanza ADDM → purga según la retención (salvo líneas base). b) Las que más contribuyen en cada criterio (`TOPNSQL`): sí puede faltar si no destaca. c) Una de cada diez. d) Nativo con licencia frente a herramientas externas; ADDM frente a no nativo; `DBA_HIST_SQLSTAT` frente a instantáneas de `pg_stat_statements`. |
