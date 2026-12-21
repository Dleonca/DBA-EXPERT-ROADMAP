# Examen diario — Semana 3, Día 5: Comparación de motores

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 3, Día 5: *Comparación de motores*), `FUNDAMENTALS/S3D5_COMPARACION_MOTORES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database. MySQL/MariaDB y SQL Server solo como contexto del mercado, sin evaluar su funcionamiento.
- **Temas incluidos (nivel conceptual y de criterio profesional):**
  - Dimensiones de comparación y por qué no existe un motor superior en abstracto.
  - Taxonomía según el modelo de desarrollo: código abierto comunitario frente a comercial de un vendor.
  - Comparar no es traducir término por término.
  - Comparación arquitectónica consolidada de la semana.
  - Licenciamiento: licencia PostgreSQL; ediciones SE2/EE, opciones con coste adicional y Oracle Database Free.
  - Diferencias de alta disponibilidad (replicación y orquestación externa frente a Data Guard y RAC), de backup (utilidades modulares frente a RMAN) y de extensibilidad (extensiones frente a PL/SQL, paquetes y opciones).
  - Cumplimiento del estándar SQL como indicador de reescritura; portabilidad del código procedural; DBaaS.
  - TCO, planificación de migraciones y validez limitada de los benchmarks.
  - Lectura de los ejemplos ilustrativos (versión, planes, función simple); no se pide escribir código.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Tipos de datos por motor → Semana 4, Día 1.
  - SQL avanzado → Semanas 5 y 6.
  - Programación en PL/pgSQL y PL/SQL → Semanas 7, 8 y 12.
  - Interpretación de planes de ejecución → Semanas 13, 36 y 37.
  - Comparación de motores en producción → Semana 26, Día 1.
  - Backup y recuperación (`pg_dump`, `pg_basebackup`, RMAN) → Semanas 40 a 43.
  - Replicación, Patroni, Data Guard y RAC → Semanas 44 a 49.
  - Extensiones de PostgreSQL → Semana 69.
  - Migraciones entre motores y la nube → Mes 17 (Semanas 67 a 70).
  - No se evalúan costes concretos de licencias ni reglas contractuales de conteo de núcleos.

---

## Sección teórica

1. ¿Por qué el material sostiene que no existe un motor superior en abstracto? ¿Qué riesgo tiene evaluar un motor por una sola dimensión?

2. Enumera al menos seis dimensiones de comparación y explica qué evalúa cada una.

3. Explica la diferencia entre un motor de código abierto con gobernanza comunitaria y un motor comercial de un vendor. ¿Qué determina esa distinción y qué no determina?

4. ¿Por qué "comparar" no es "traducir término por término"? Usa como ejemplo autovacuum frente a undo.

5. Explica el modelo de licenciamiento de PostgreSQL y el de Oracle, incluido el concepto de **opción con coste adicional**. ¿Por qué una recomendación de motor que ignora el licenciamiento está incompleta?

6. Compara cómo resuelven la alta disponibilidad PostgreSQL y Oracle. ¿Qué capacidad de Oracle no tiene equivalente nativo en PostgreSQL y cómo compensa PostgreSQL esa diferencia?

7. Compara la filosofía de las herramientas de backup y la de extensibilidad de ambos motores.

8. ¿Por qué el cumplimiento del estándar SQL es un indicador de cuánto SQL habrá que reescribir y no una medida de calidad? ¿Por qué PL/pgSQL y PL/SQL no son intercambiables aunque se parezcan?

9. ¿Por qué usar un DBaaS no elimina la necesidad de comprender la arquitectura del motor? ¿Qué responsabilidades conserva el DBA?

---

## Sección práctica

**Ejercicio 1. Clasificar diferencias.** Para cada afirmación, indica la dimensión de comparación a la que pertenece y si describe a PostgreSQL, a Oracle o a ambos:

a) El licenciamiento puede calcularse por procesador o por usuario nombrado.
b) La consistencia de lectura se apoya en versiones dentro de la propia tabla.
c) Permite añadir tipos de datos e índices sin modificar el núcleo.
d) Ofrece un clúster activo-activo sobre almacenamiento compartido.
e) Centraliza backup y recuperación en una herramienta integrada.
f) El modelo de ejecución predeterminado es un proceso por conexión.
g) No tiene ediciones oficiales; las diferencias de soporte provienen de terceros.

**Ejercicio 2. Recomendación fundamentada.** Una startup con presupuesto limitado, un equipo con experiencia en Linux y código abierto, datos geoespaciales y la necesidad de un primario con una réplica para tolerancia a fallos pide una recomendación de motor.

a) Pondera al menos cuatro dimensiones relevantes para el caso.
b) Indica qué motor recomendarías y justifícalo sin apoyarte en preferencias personales.
c) Identifica qué piezas adicionales tendría que administrar el equipo y qué coste no aparece en la licencia.

**Ejercicio 3. Evaluar una migración.** Una empresa quiere migrar de Oracle Enterprise Edition a PostgreSQL "para ahorrar licencias". La base usa 400 paquetes PL/SQL, Data Guard, RAC con dos nodos y SQL con `DECODE` y `DUAL`.

a) Elabora el inventario de funcionalidades sin equivalente directo que el DBA debe identificar.
b) Explica por qué el ahorro de licencias no garantiza un TCO menor.
c) Describe el impacto organizacional (no técnico) que debe anticiparse.
d) ¿Qué rediseño exige la sustitución de RAC según el material?

**Ejercicio 4. Fuentes y evidencia.** Analiza cada situación desde el enfoque profesional del material:

a) Un comercial presenta un benchmark donde su motor es tres veces más rápido que el otro.
b) Un informe interno de comparación de motores es de hace cinco años.
c) Un gerente interpreta por su cuenta las reglas de conteo de núcleos de Oracle en un entorno virtualizado.
d) La documentación interna describe "los tablespaces y segmentos de PostgreSQL" sin aclarar la correspondencia.

**Ejercicio 5. Leer los ejemplos ilustrativos.** A partir de los fragmentos del material:

a) ¿Qué información adicional devuelve la consulta de versión en Oracle frente a `SELECT version();` en PostgreSQL, y por qué es relevante?
b) Explica la diferencia de mecanismo entre `EXPLAIN (ANALYZE, BUFFERS)` y `EXPLAIN PLAN FOR` seguido de `DBMS_XPLAN.DISPLAY`. ¿Qué precaución implica la opción `ANALYZE`?
c) Identifica tres diferencias de sintaxis entre las funciones `calcular_bono` en PL/pgSQL y en PL/SQL que impiden su portabilidad directa.
*(No se pide ejecutar ni escribir código.)*

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cada motor optimiza para ciertos escenarios, con un modelo de licencia y un ecosistema propios. Una sola dimensión ("gratis", "benchmark") lleva a conclusiones poco confiables. |
| T2 | Licenciamiento, arquitectura, estándar SQL, extensibilidad, alta disponibilidad, herramientas, soporte y ciclo de vida, perfil de carga, cada una con su descripción correcta. |
| T3 | Comunidad sin propietario y licencia permisiva frente a código cerrado con funcionalidades según edición. Determina la evolución, quién decide la hoja de ruta y los costes; no determina la calidad técnica. |
| T4 | Hay que identificar primero qué problema resuelve cada mecanismo. Autovacuum y undo resuelven la consistencia con diseños distintos, y hay que reconocer cuándo no existe contraparte. |
| T5 | PostgreSQL: licencia permisiva sin regalías; el coste está en infraestructura y soporte. Oracle: SE2/EE, funciones solo en EE y opciones con coste adicional, más Free restringida. Una funcionalidad incluida en un motor puede costar aparte en el otro. |
| T6 | PostgreSQL: streaming y replicación lógica, con primario-standby y orquestación externa (Patroni). Oracle: Data Guard y RAC (activo-activo), sin equivalente nativo en PG. PostgreSQL compensa con más piezas que administrar y sin coste de licencia. |
| T7 | Utilidades modulares (`pg_dump`, `pg_basebackup` + WAL) frente a RMAN integrado. `CREATE EXTENSION` (PostGIS, `pg_stat_statements`) frente a PL/SQL, `DBMS_*` y opciones con licencia. |
| T8 | Ningún motor implementa el estándar al 100 %, y las extensiones propietarias exigen adaptación. PL/pgSQL y PL/SQL comparten la estructura de bloques pero su sintaxis no es compatible. |
| T9 | Las diferencias arquitectónicas persisten. El DBA conserva el diseño del esquema, el ajuste de consultas, la capacidad y la interpretación de métricas. |
| P1 | a) Licenciamiento, Oracle. b) Arquitectura, PostgreSQL. c) Extensibilidad, PostgreSQL. d) Alta disponibilidad, Oracle (RAC). e) Backup, Oracle (RMAN). f) Arquitectura, ambos (PG backend; Oracle Dedicated por defecto). g) Licenciamiento o soporte, PostgreSQL. |
| P2 | Coste, habilidades del equipo, extensibilidad (PostGIS) y alta disponibilidad con primario-standby. PostgreSQL se justifica por los requisitos. Piezas adicionales: orquestación (por ejemplo, Patroni). Costes ocultos: soporte, personal e infraestructura (TCO). |
| P3a | Paquetes PL/SQL que requieren reescritura, Data Guard (sustituir por replicación), RAC (sin equivalente nativo), sintaxis propietaria (`DECODE`, `DUAL`) y posibles jobs o tipos propietarios. |
| P3b | El TCO incluye reescritura del código, rediseño de la alta disponibilidad, capacitación y herramientas. |
| P3c | Desarrolladores, equipos de monitoreo y procesos de backup ya establecidos. |
| P3d | Pasar a un modelo primario-standby con orquestación; el activo-activo no es nativo en PostgreSQL. |
| P4 | a) Validez limitada: depende de la carga; hay que hacer pruebas propias representativas. b) Las comparaciones caducan y deben fecharse y revisarse. c) Zona de alto riesgo: validar con la documentación oficial y asesoría contractual. d) Ambigüedad terminológica: separar el vocabulario o aclarar la correspondencia. |
| P5 | a) Oracle muestra la edición, que determina las funcionalidades disponibles. b) PostgreSQL devuelve el plan directamente; Oracle lo guarda en una tabla de planes y lo muestra con `DBMS_XPLAN`. `ANALYZE` ejecuta realmente la consulta. c) Delimitadores `$$` y `LANGUAGE plpgsql`; `RETURNS` frente a `RETURN`; `NUMERIC` frente a `NUMBER`; `IS`; `CREATE OR REPLACE` (se aceptan tres cualesquiera). |
