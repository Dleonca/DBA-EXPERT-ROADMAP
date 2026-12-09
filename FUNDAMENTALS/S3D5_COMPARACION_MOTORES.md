# Comparación de motores de bases de datos

> **Alcance de este documento:** los detalles arquitectónicos de PostgreSQL y Oracle Database (procesos, memoria, instancia, almacenamiento) ya se desarrollaron en [S3D1](S3D1_PostgreSQL_Arquitectura.md), [S3D2](S3D2_ORACLE_ARQUITECTURA.md), [S3D3](S3D3_INSTANCIA_BASEDATOS.md) y [S3D4](S3D4_PROCESOS_MEMORIA.md). Este documento no repite esas descripciones; las utiliza como base para construir un **marco de comparación** que un DBA pueda aplicar al evaluar, seleccionar o migrar entre motores, con PostgreSQL y Oracle Database como caso de estudio central y referencias puntuales a otros motores relacionales (MySQL, SQL Server) cuando aportan contexto.

---

## 1. Introducción

**Comparar motores de bases de datos** es la actividad de evaluar sistemáticamente dos o más sistemas gestores de bases de datos (RDBMS u otros) según criterios técnicos, operativos y económicos relevantes para una decisión concreta: elegir un motor para un proyecto nuevo, justificar o planificar una migración, o simplemente entender qué garantías y limitaciones ofrece el motor que ya se administra frente a las alternativas del mercado.

Esta comparación no es un ejercicio académico de "cuál es mejor": en la práctica profesional, **no existe un motor superior en abstracto**. Cada motor representa un conjunto de decisiones de diseño e ingeniería optimizadas para ciertos escenarios, con un modelo de licenciamiento y un ecosistema de soporte que condicionan su adecuación a un contexto específico (tamaño de la organización, presupuesto, requisitos regulatorios, perfil del equipo técnico, cargas de trabajo previstas).

Para un DBA, dominar la comparación de motores es importante por varias razones:

- Permite **fundamentar técnicamente** una recomendación de motor para un proyecto nuevo, en lugar de basarla en preferencia o costumbre.
- Es la base de cualquier **proyecto de migración** (por ejemplo, de Oracle a PostgreSQL, motivado frecuentemente por costos de licenciamiento), donde hay que anticipar qué funcionalidades no tienen equivalente directo.
- Ayuda a **transferir conocimiento** entre motores: entender qué conceptos son generales de los RDBMS y cuáles son específicos de una implementación evita errores de razonamiento al pasar de administrar uno a administrar otro.
- En organizaciones con **entornos poliglotas** (varios motores convivendo), permite al DBA comunicarse con precisión sobre qué motor hace qué, sin mezclar terminología.

---

## 2. Fundamentos y conceptos

### 2.1. Dimensiones de comparación

Comparar motores de forma rigurosa exige separar la evaluación en dimensiones independientes, en lugar de emitir un juicio global. Las dimensiones más relevantes para un DBA son:

| Dimensión | Qué evalúa |
|---|---|
| **Modelo de licenciamiento y costo** | Si el motor es de código abierto, comercial, o un híbrido; cómo se calcula el costo (por núcleo, por usuario, por instancia, gratuito); qué funcionalidades requieren licencias o paquetes adicionales. |
| **Arquitectura interna** | Modelo de procesos/hilos, gestión de memoria, mecanismo de concurrencia (MVCC, bloqueo, undo), motor de almacenamiento. |
| **Cumplimiento de estándares SQL** | Grado de adherencia al estándar SQL (ISO/IEC 9075) y alcance de las extensiones propietarias del lenguaje. |
| **Extensibilidad** | Capacidad de añadir tipos de datos, funciones, lenguajes procedurales o módulos sin modificar el núcleo del motor. |
| **Alta disponibilidad y recuperación ante desastres** | Mecanismos nativos de replicación, clustering y conmutación por error disponibles, y si requieren licenciamiento adicional. |
| **Herramientas y ecosistema** | Disponibilidad de herramientas de administración, monitoreo, migración y la comunidad o soporte vendor que respalda el motor. |
| **Soporte y ciclo de vida** | Política de versiones, duración del soporte, canales de soporte oficial (comunidad, soporte comercial, ambos). |
| **Perfil de carga óptimo** | Para qué tipo de carga (OLTP, OLAP, HTAP, embebida, distribuida) está diseñado principalmente el motor. |

Evaluar un motor solo por una dimensión —por ejemplo, "es gratuito" o "es más rápido en un benchmark"— produce conclusiones poco confiables. Una comparación profesional pondera varias dimensiones según el contexto real del proyecto.

### 2.2. Taxonomía de motores relacionales según su modelo de desarrollo

Para situar a PostgreSQL y Oracle dentro del panorama más amplio de motores relacionales:

- **Código abierto, gobernanza comunitaria:** PostgreSQL es desarrollado por una comunidad global sin una única empresa propietaria; el código es libre bajo la licencia PostgreSQL (de tipo permisiva, similar a BSD/MIT). MySQL/MariaDB también pertenecen a esta categoría, aunque con modelos de gobernanza distintos entre sí (MySQL tiene una edición comunitaria y una comercial bajo Oracle Corporation; MariaDB es un fork comunitario de MySQL).
- **Comercial, propiedad de un vendor:** Oracle Database es desarrollado y licenciado por Oracle Corporation; Microsoft SQL Server es desarrollado y licenciado por Microsoft. El código fuente no es público y el acceso a funcionalidades avanzadas depende de la edición y las licencias adquiridas.

Esta distinción no determina por sí sola la calidad técnica de un motor, pero sí determina **cómo evoluciona, quién decide su hoja de ruta, y cuál es la estructura de costos** asociada a usarlo en producción — un factor que, en la práctica empresarial, pesa tanto como las capacidades técnicas.

### 2.3. Por qué "comparar" no es "traducir término por término"

Un error conceptual frecuente al comparar motores es asumir que cada característica de un motor tiene un equivalente exacto en otro, con un simple cambio de nombre. Ya se identificaron varios ejemplos de esto en documentos anteriores: el mecanismo de `autovacuum` de PostgreSQL y el undo de Oracle resuelven el mismo problema general (consistencia de lectura ante concurrencia) con diseños fundamentalmente distintos (ver [S3D4](S3D4_PROCESOS_MEMORIA.md) §3.1). Una comparación rigurosa identifica **qué problema resuelve** cada mecanismo antes de buscar su equivalente, y reconoce explícitamente cuándo un motor no tiene una contraparte directa para algo que el otro sí ofrece.

---

## 3. Arquitectura y componentes

### 3.1. Comparación arquitectónica consolidada: PostgreSQL vs. Oracle Database

La siguiente tabla consolida, a modo de referencia rápida, las diferencias arquitectónicas ya desarrolladas en detalle en los documentos anteriores de esta semana, sin repetir sus explicaciones.

| Componente / aspecto | PostgreSQL | Oracle Database | Documento de referencia |
|---|---|---|---|
| Relación instancia-base de datos | Una instancia administra un *cluster* con varias bases de datos | Una instancia (memoria + procesos) se asocia a una base de datos física (o a una CDB con varias PDB) | [S3D3](S3D3_INSTANCIA_BASEDATOS.md) |
| Modelo de ejecución | Proceso backend dedicado por conexión | Dedicated Server (predeterminado) o Shared Server (opcional) | [S3D4](S3D4_PROCESOS_MEMORIA.md) |
| Memoria compartida | Un bloque único (`shared_buffers` + estructuras internas) | SGA subdividida en componentes con nombre propio (Buffer Cache, Shared Pool, etc.) | [S3D1](S3D1_PostgreSQL_Arquitectura.md), [S3D2](S3D2_ORACLE_ARQUITECTURA.md) |
| Concurrencia multiversión | MVCC con versiones de tuplas dentro de la propia tabla | MVCC basado en información de undo en tablespaces separados | [S3D1](S3D1_PostgreSQL_Arquitectura.md) §4.7, [S3D2](S3D2_ORACLE_ARQUITECTURA.md) §4.3 |
| Registro de transacciones | WAL (`pg_wal`) | Redo log (online redo logs + archived redo logs) | [S3D1](S3D1_PostgreSQL_Arquitectura.md) §5.1, [S3D2](S3D2_ORACLE_ARQUITECTURA.md) §3.3.3 |
| Mantenimiento de espacio | `autovacuum`/`VACUUM` | No tiene equivalente directo; el espacio se gestiona mediante segmentos/extents y undo | [S3D1](S3D1_PostgreSQL_Arquitectura.md) §4.7 |
| Arquitectura multi-base en una instancia | Varias bases de datos lógicas en un mismo cluster | Multitenant: una CDB con varias PDB (desde 12c; obligatorio desde 21c) | [S3D3](S3D3_INSTANCIA_BASEDATOS.md) |

### 3.2. Modelo de licenciamiento y ediciones

Esta es una dimensión que no se había desarrollado en los documentos anteriores, centrados en arquitectura técnica, y que es indispensable para una comparación completa.

**PostgreSQL:**

- Se distribuye bajo la **licencia PostgreSQL**, una licencia de código abierto de tipo permisivo (similar en espíritu a la licencia MIT o BSD). Permite uso, modificación y redistribución, incluso con fines comerciales, sin pago de regalías.
- No existen "ediciones" oficiales: el motor es el mismo para cualquier usuario. Las diferencias de soporte provienen de terceros: empresas que ofrecen soporte comercial, distribuciones empaquetadas con herramientas adicionales, o servicios gestionados en la nube (Amazon RDS for PostgreSQL, Google Cloud SQL, Azure Database for PostgreSQL, entre otros).
- El costo principal no es de licencia, sino de **infraestructura y soporte operativo**: personal especializado, soporte comercial opcional, y las herramientas de terceros que se decidan incorporar.

**Oracle Database:**

- Es software **comercial propietario**. Requiere una licencia pagada para uso en producción, salvo en la edición gratuita de uso restringido (**Oracle Database Free**, pensada para desarrollo, aprendizaje y cargas pequeñas, con límites de recursos).
- Se distribuye en **ediciones** con capacidades distintas, entre ellas **Standard Edition 2 (SE2)** y **Enterprise Edition (EE)**. Muchas funcionalidades avanzadas —como particionamiento, Real Application Clusters (RAC), o determinadas opciones de seguridad y rendimiento— están disponibles únicamente en Enterprise Edition, y varias de ellas requieren además una **opción con costo adicional** (*cost option*) sobre la licencia de Enterprise Edition.
- El modelo de costos de Oracle es considerablemente más complejo que el de PostgreSQL: el licenciamiento puede calcularse por procesador o por usuario nombrado, con reglas específicas sobre cómo contar núcleos de CPU según el fabricante y el entorno (físico, virtualizado, en la nube), y las opciones con costo adicional se licencian por separado.

**Implicación para la planificación de un DBA:** una recomendación de motor que ignore el modelo de licenciamiento no está completa. Una funcionalidad que en PostgreSQL es parte del motor base puede, en Oracle, requerir una opción con costo adicional — y esa diferencia puede ser el factor decisivo en un proyecto con presupuesto limitado.

### 3.3. Panorama breve de otros motores relacionales (contexto, no profundidad)

Para situar la comparación en un contexto más amplio sin desviarse del enfoque PostgreSQL/Oracle de este plan de estudio:

- **MySQL / MariaDB:** motores de código abierto, históricamente orientados a aplicaciones web, con un motor de almacenamiento conectable (**InnoDB** es el predeterminado en MySQL moderno). MySQL es propiedad de Oracle Corporation (tras la adquisición de Sun Microsystems); MariaDB es un fork comunitario independiente creado por preocupaciones sobre esa propiedad.
- **Microsoft SQL Server:** motor comercial propietario de Microsoft, con un modelo de licenciamiento y ediciones conceptualmente similar al de Oracle (ediciones Standard y Enterprise, con funcionalidades diferenciadas), fuertemente integrado con el ecosistema de Microsoft.

Estos motores no se desarrollan en profundidad en este documento porque no son el objeto de este plan de estudio; se mencionan para que la comparación PostgreSQL–Oracle no se perciba como el único panorama posible del mercado de RDBMS.

---

## 4. Funcionamiento interno

### 4.1. Cómo difieren en alta disponibilidad y recuperación ante desastres

La forma en que cada motor resuelve la continuidad del negocio es una de las diferencias con más peso práctico en una decisión de selección o migración.

**PostgreSQL:**

- **Replicación física en streaming:** un servidor standby recibe y aplica WAL continuamente desde el primario, de forma nativa en el motor desde hace varias versiones.
- **Replicación lógica:** permite replicar cambios a nivel de tabla mediante publicaciones y suscripciones (ver [S3D1](S3D1_PostgreSQL_Arquitectura.md) §5.6).
- No existe, de forma nativa en el motor base, un equivalente directo a un clúster activo-activo multi-instancia sobre el mismo almacenamiento compartido (como Oracle RAC); los mecanismos de alta disponibilidad de PostgreSQL se basan principalmente en el modelo primario-standby, orquestado frecuentemente con herramientas externas (como Patroni) para automatizar la conmutación por error.

**Oracle Database:**

- **Oracle Data Guard:** mecanismo nativo de bases de datos standby (físicas o lógicas) con conmutación planificada (*switchover*) o ante fallo (*failover*) — ver [S3D2](S3D2_ORACLE_ARQUITECTURA.md) §5.7.
- **Oracle RAC (Real Application Clusters):** permite que varias instancias, en nodos distintos, accedan concurrentemente a la misma base de datos física, coordinadas mediante Cache Fusion — ver [S3D2](S3D2_ORACLE_ARQUITECTURA.md) §5.6. Esta capacidad de clúster activo-activo sobre almacenamiento compartido no tiene equivalente nativo en PostgreSQL.
- Tanto Data Guard como RAC son funcionalidades que, según la edición y el contexto de licenciamiento, pueden implicar costo adicional sobre Enterprise Edition.

**Lectura profesional de esta diferencia:** Oracle ofrece, de forma nativa y dentro de un único producto, un espectro más amplio de topologías de alta disponibilidad (incluido el clustering activo-activo). PostgreSQL logra una resiliencia comparable en muchos escenarios combinando su replicación nativa con herramientas de orquestación del ecosistema, lo cual añade piezas adicionales a administrar, pero sin el costo de licenciamiento asociado a las opciones equivalentes de Oracle.

### 4.2. Cómo difieren en herramientas de backup y recuperación

- **PostgreSQL** ofrece `pg_dump`/`pg_restore` para backup lógico y `pg_basebackup` para backup físico base, combinables con archivado de WAL para *point-in-time recovery* (PITR) — ver [S3D1](S3D1_PostgreSQL_Arquitectura.md) §7.5. Estas son herramientas de línea de comandos incluidas en la distribución estándar del motor.
- **Oracle** centraliza el backup y la recuperación en **RMAN (Recovery Manager)**, una herramienta más integrada con el catálogo de la base de datos, que gestiona backups completos, incrementales, validación y catálogo de recuperación — ver [S3D2](S3D2_ORACLE_ARQUITECTURA.md) §5.8.

Ambos enfoques cubren el mismo objetivo funcional (backups consistentes y recuperación a un punto en el tiempo), pero con una filosofía de herramienta distinta: PostgreSQL con utilidades más simples y modulares; Oracle con una herramienta única más integrada y con más funcionalidades incorporadas de fábrica.

### 4.3. Cómo difieren en extensibilidad

- **PostgreSQL** está diseñado explícitamente para ser extensible: el mecanismo de **extensiones** (`CREATE EXTENSION`) permite añadir tipos de datos, funciones, índices y lenguajes procedurales adicionales sin modificar el núcleo del motor. Ejemplos ampliamente usados en producción incluyen `PostGIS` (datos geoespaciales) o `pg_stat_statements` (estadísticas de ejecución de consultas). Esta extensibilidad es, en gran medida, lo que explica por qué PostgreSQL se describe a veces como una plataforma de datos más que como "solo" un RDBMS.
- **Oracle** permite extender funcionalidad principalmente mediante **PL/SQL** (su lenguaje procedural propio), paquetes propios (como `DBMS_*`), y **opciones** con licenciamiento independiente (como Oracle Spatial and Graph para datos geoespaciales). La extensión del propio motor mediante código de terceros que se integre al núcleo no es un patrón habitual ni soportado de la misma manera que en PostgreSQL.

---

## 5. Conceptos técnicos importantes

### 5.1. Cumplimiento del estándar SQL

El estándar SQL (ISO/IEC 9075) define un conjunto de características que un motor "compatible" debería implementar, organizadas en niveles de conformidad. Ningún RDBMS comercial o de código abierto implementa el estándar al 100%; cada uno combina un subconjunto del estándar con extensiones propietarias.

- **PostgreSQL** es reconocido por una adherencia comparativamente alta al estándar SQL en sus funcionalidades centrales, con extensiones propias bien documentadas (como operadores y tipos de datos adicionales) que generalmente no contradicen el estándar, sino que lo complementan.
- **Oracle** también cubre una porción extensa del estándar, pero con un conjunto más amplio de extensiones propietarias de sintaxis (por ejemplo, la cláusula `DUAL`, variantes de `DECODE` frente a `CASE`, o diferencias en la sintaxis de paginación de resultados entre versiones) que no son directamente portables a otros motores sin adaptación.

Para un DBA que migra entre motores, el cumplimiento del estándar es un indicador de **cuánto SQL de aplicación necesitará reescribirse**, no una medida de calidad del motor.

### 5.2. Portabilidad del código procedural

- PostgreSQL soporta varios **lenguajes procedurales**: `PL/pgSQL` (el más usado, similar en espíritu a PL/SQL), y mediante extensiones, `PL/Python`, `PL/Perl`, entre otros.
- Oracle usa **PL/SQL** como su lenguaje procedural propio e integrado.

`PL/pgSQL` y `PL/SQL` comparten una sintaxis de bloques estructurados (`BEGIN`/`END`, declaración de variables, cursores, manejo de excepciones) que facilita la comprensión conceptual al pasar de un motor a otro, pero **no son compatibles entre sí**: un procedimiento escrito en PL/SQL no se ejecuta en PostgreSQL sin reescritura, y viceversa. Los proyectos de migración entre estos motores dedican con frecuencia un esfuerzo considerable específicamente a la conversión de código procedural.

### 5.3. Ofertas de base de datos administrada (DBaaS) en la nube

Ambos motores están disponibles como servicios administrados en los principales proveedores de nube, lo cual añade una dimensión adicional a la comparación: el proveedor se encarga de tareas operativas (parcheo, backups, alta disponibilidad básica), a cambio de menor control sobre la configuración de bajo nivel.

- PostgreSQL está disponible, entre otros, como Amazon RDS for PostgreSQL, Amazon Aurora PostgreSQL (una reimplementación del motor de almacenamiento compatible con la interfaz de PostgreSQL), Google Cloud SQL for PostgreSQL y Azure Database for PostgreSQL.
- Oracle Database está disponible como Oracle Autonomous Database (con capacidades de autoadministración, como ajuste y parcheo automatizados) y Oracle Base Database Service, ambos dentro de Oracle Cloud Infrastructure (OCI); Oracle también permite licenciar el motor para ejecutarlo en infraestructura propia dentro de otras nubes, sujeto a sus términos de licenciamiento.

La disponibilidad de un motor como servicio administrado no elimina la necesidad de comprender su arquitectura: un DBA sigue siendo responsable del diseño del esquema, el ajuste de consultas, la estrategia de capacidad y la interpretación de métricas, incluso cuando el proveedor administra la infraestructura subyacente.

---

## 6. Ejemplos ilustrativos

Los siguientes ejemplos muestran cómo se observa, en cada motor, información equivalente para fines de comparación. Son ilustrativos: no constituyen un benchmark ni una guía de migración paso a paso.

### 6.1. Consultar la versión y edición del motor

**PostgreSQL:**

```sql
SELECT version();
```

Devuelve una cadena con la versión del motor y detalles de compilación. PostgreSQL no tiene "ediciones": la salida identifica únicamente la versión.

**Oracle:**

```sql
SELECT banner_full
FROM v$version;
```

Además de la versión, la cadena identifica típicamente la edición (por ejemplo, "Enterprise Edition"), un dato relevante porque, como se explicó en la sección 3.2, la edición determina qué funcionalidades están disponibles.

### 6.2. Comparar la forma de inspeccionar un plan de ejecución

**PostgreSQL:**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM empleados WHERE departamento_id = 10;
```

**Oracle:**

```sql
EXPLAIN PLAN FOR
SELECT * FROM empleados WHERE departamento_id = 10;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

Ambos resuelven el mismo propósito conceptual —mostrar la estrategia de ejecución elegida por el optimizador—, pero con mecanismos distintos: PostgreSQL devuelve el plan directamente como resultado de la sentencia `EXPLAIN`; Oracle separa la generación del plan (`EXPLAIN PLAN`, que lo almacena en una tabla de planes) de su visualización (`DBMS_XPLAN.DISPLAY`).

### 6.3. Comparar la sintaxis de una función/procedimiento simple

**PL/pgSQL (PostgreSQL):**

```sql
CREATE FUNCTION calcular_bono(salario NUMERIC)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN salario * 0.10;
END;
$$;
```

**PL/SQL (Oracle):**

```sql
CREATE OR REPLACE FUNCTION calcular_bono(p_salario NUMBER)
RETURN NUMBER
IS
BEGIN
    RETURN p_salario * 0.10;
END;
```

La estructura lógica (encabezado, cuerpo `BEGIN`/`END`, `RETURN`) es reconocible entre ambos, lo cual ilustra el punto de la sección 5.2: la sintaxis es comparable conceptualmente, pero no intercambiable sin adaptación (delimitadores de bloque `$$`, tipos de datos `NUMERIC` vs. `NUMBER`, palabra clave `IS`, entre otras diferencias).

---

## 7. Enfoque profesional DBA

- **Fundamentar la elección de motor en requisitos, no en familiaridad.** Un DBA debe ser capaz de justificar la elección de un motor con base en los requisitos reales del proyecto (presupuesto, necesidades de alta disponibilidad, perfil de carga, cumplimiento regulatorio, habilidades del equipo), no en qué motor conoce mejor personalmente.
- **Evaluar el costo total de propiedad (TCO), no solo el costo de licencia.** El TCO incluye licenciamiento (si aplica), infraestructura, soporte, capacitación del equipo, herramientas de terceros y el costo de oportunidad de la curva de aprendizaje. Una migración a un motor "gratuito" no es automáticamente más económica si implica reescribir una cantidad significativa de código procedural o rediseñar la estrategia de alta disponibilidad.
- **Planificar una migración identificando explícitamente las funcionalidades sin equivalente directo.** Antes de migrar entre motores, un DBA debe inventariar qué características de la base de origen (tipos de datos propietarios, paquetes PL/SQL, jobs programados, opciones de alta disponibilidad) no tienen una contraparte directa en el motor de destino, y decidir cómo se sustituirán o rediseñarán.
- **Distinguir entre documentación de marketing y documentación técnica.** Las comparaciones publicadas por un vendor sobre su propio producto frente a la competencia suelen estar orientadas a resaltar sus fortalezas; la evaluación profesional debe apoyarse en documentación técnica oficial, pruebas propias representativas de la carga real, y, cuando sea posible, en la experiencia de otros equipos con un caso de uso similar.
- **Mantener la terminología separada entre motores al documentar o comunicar decisiones.** Usar un término de un motor (por ejemplo, "tablespace" o "segmento") para describir un concepto de otro motor sin aclarar la correspondencia introduce ambigüedad en la documentación técnica de la organización, especialmente en equipos que administran varios motores simultáneamente.
- **Anticipar el impacto organizacional de una migración, no solo el técnico.** Cambiar de motor afecta a desarrolladores que escriben SQL y código procedural, a equipos de monitoreo que usan herramientas específicas del motor anterior, y a procesos de backup/recuperación ya establecidos; un DBA debe considerar ese impacto más amplio al recomendar o planificar una migración.

---

## 8. Consideraciones técnicas

- **Ninguna comparación de motores es permanente.** Tanto PostgreSQL como Oracle evolucionan activamente: funcionalidades que hoy son una ventaja exclusiva de un motor (como ciertas capacidades de alta disponibilidad o tipos de datos) pueden incorporarse al otro en versiones futuras. Una comparación debe fecharse y revisarse periódicamente, no tratarse como una verdad fija.
- **El licenciamiento de Oracle es un área de alto riesgo si se interpreta informalmente.** Las reglas de conteo de núcleos de CPU, las políticas para entornos virtualizados y en la nube, y el alcance exacto de cada opción con costo adicional cambian con el tiempo y tienen implicaciones contractuales y de auditoría significativas; esta información debe validarse con la documentación de licenciamiento oficial de Oracle y, en decisiones de impacto económico relevante, con asesoría contractual especializada, no solo con documentación técnica.
- **Las comparaciones de rendimiento mediante benchmarks genéricos tienen validez limitada.** El rendimiento relativo entre motores depende fuertemente del tipo de carga, el esquema, la configuración y el hardware; un benchmark publicado por un tercero rara vez representa fielmente la carga de trabajo específica de una organización.
- **La portabilidad de SQL y código procedural nunca es automática entre motores.** Incluso con herramientas de migración asistida, el código procedural (PL/pgSQL, PL/SQL), los tipos de datos propietarios y las extensiones específicas de cada motor casi siempre requieren revisión y adaptación manual.
- **La disponibilidad de un motor como DBaaS no uniforma sus diferencias arquitectónicas.** Ejecutar PostgreSQL u Oracle como servicio administrado en la nube reduce la carga operativa, pero las diferencias de arquitectura, concurrencia y comportamiento interno descritas en este documento y en S3D1–S3D4 siguen siendo válidas y relevantes para el diseño y la optimización.

---

## 9. Resumen conceptual

| Dimensión | PostgreSQL | Oracle Database |
|---|---|---|
| Modelo de licenciamiento | Código abierto, licencia permisiva, sin costo de licencia | Comercial, por edición (SE2/EE) y opciones con costo adicional; existe edición gratuita de uso restringido |
| Gobernanza del desarrollo | Comunidad global | Oracle Corporation |
| Modelo de ejecución | Proceso backend por conexión | Dedicated Server (predeterminado) o Shared Server |
| Memoria compartida | Bloque único (`shared_buffers` + estructuras) | SGA subdividida en componentes (Buffer Cache, Shared Pool, etc.) |
| Mecanismo de consistencia de lectura | MVCC con versiones en la propia tabla + `autovacuum` | MVCC con undo en tablespaces separados |
| Alta disponibilidad nativa | Replicación física/lógica (streaming, primario-standby) | Data Guard (standby) y RAC (clúster activo-activo) |
| Herramienta de backup/recuperación | `pg_dump`, `pg_basebackup` + archivado WAL | RMAN |
| Extensibilidad del núcleo | Extensiones (`CREATE EXTENSION`), ecosistema amplio (PostGIS, etc.) | PL/SQL, paquetes `DBMS_*`, opciones con licencia |
| Lenguaje procedural | PL/pgSQL (y otros vía extensión) | PL/SQL |
| Disponibilidad como DBaaS | RDS, Aurora, Cloud SQL, Azure Database for PostgreSQL | Autonomous Database, Base Database Service (OCI) |
| Criterio de selección típico | Costo total de propiedad bajo, extensibilidad, estándares abiertos | Funcionalidades empresariales integradas, soporte de vendor, continuidad de inversiones existentes en Oracle |

### Documentación oficial

- [PostgreSQL — Licencia oficial del proyecto](https://www.postgresql.org/about/licence/)
- [PostgreSQL — Comparación de características por versión](https://www.postgresql.org/about/featurematrix/)
- [Oracle Database — Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/index.html)
- [Oracle Database — Editions](https://www.oracle.com/database/technologies/appdev/editions.html)
- [Oracle Database Free](https://www.oracle.com/database/free/)
- [ISO/IEC 9075 — SQL Standard (resumen general, Wikipedia como referencia de contexto)](https://en.wikipedia.org/wiki/SQL)
- [PostgreSQL — PL/pgSQL](https://www.postgresql.org/docs/current/plpgsql.html)
- [Oracle — PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/index.html)
