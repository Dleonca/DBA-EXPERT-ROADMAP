# Semana 71 · Día 3 — DBA Senior: Gestión de la capacidad

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** La gestión de la capacidad como práctica operativa y de gobierno a escala de una flota de bases de datos: capacidad de negocio, de servicio y de componentes; gestión de la demanda; plan de capacidad; revisiones periódicas; disparadores y plazos de aprovisionamiento; elasticidad y límites en la nube; consolidación; pruebas de capacidad; informes a la dirección
> **Tecnologías:** ITIL 4 (*Capacity and Performance Management*); Prometheus/Grafana, AWR (Diagnostics Pack), `pg_stat_*`; servicios gestionados (autoescalado de almacenamiento, Aurora Serverless v2, cuotas de los proveedores); herramientas de pruebas de carga (pgbench, HammerDB, Swingbench). Las técnicas de cálculo (teoría de colas, leyes operacionales, proyecciones) se estudiaron en **S39D1** y no se repiten aquí.

---

## 1. Introducción

### 1.1 Definición

La **gestión de la capacidad** es la práctica que asegura que los servicios disponen, **en el momento adecuado y a un coste justificado**, de los recursos necesarios para cumplir sus niveles de servicio actuales y futuros. Mientras la **planificación de capacidad** (S39D1) es la técnica de medir, modelar y proyectar, la gestión de la capacidad es el **proceso organizativo**: quién vigila, con qué frecuencia, cómo se deciden y financian las ampliaciones, cómo se gestiona la demanda y cómo se informa.

### 1.2 Propósito

- **Evitar incidentes** por agotamiento de recursos (disco, conexiones, CPU, IOPS, licencias, cuotas).
- **Cumplir los SLO** de latencia y disponibilidad (día 2) con margen suficiente.
- **Anticiparse** a los plazos de compra, aprovisionamiento o migración.
- **Optimizar el coste** (día 4): evitar tanto el infradimensionamiento como el sobredimensionamiento.
- **Apoyar decisiones de negocio**: ¿qué hace falta para la campaña, la nueva región o la adquisición?

### 1.3 Importancia y contexto

S39D1 dotó al DBA de las herramientas técnicas (vocabulario, colas, leyes de Little y de utilización, proyecciones, AWR, `pg_stat_*`). En el contexto senior y empresarial, el reto es **gobernar decenas o cientos de bases de datos**: priorizar, estandarizar la recogida de datos, integrar la capacidad con los cambios (día 1), los SLO (día 2) y los costes (día 4), y comunicar con la dirección en términos de negocio.

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de la gestión de la capacidad (ITIL)

| Nivel | Pregunta | Ejemplo |
|---|---|---|
| **Capacidad de negocio** | ¿Qué demanda futura generará el negocio? | Duplicar clientes en dos años; nueva línea de producto; campaña de diciembre |
| **Capacidad de servicio** | ¿Qué necesita cada servicio para cumplir sus SLO con esa demanda? | La API de pedidos debe soportar 3 000 tps con p99 < 200 ms |
| **Capacidad de componentes** | ¿Qué recursos concretos hacen falta? | CPU, memoria, IOPS, almacenamiento, conexiones, ancho de banda, licencias |

El valor del DBA senior está en **traducir** entre niveles: de "un 40 % más de pedidos" a "16 vCPU más y 2 TB más en el clúster de pedidos antes de octubre", y de vuelta: "la plataforma actual soporta un 25 % más de crecimiento sin inversión".

### 2.2 Recursos a gestionar en una plataforma de bases de datos

| Recurso | Señales | Consecuencia del agotamiento |
|---|---|---|
| Almacenamiento (datos, índices, WAL/redo, archivados, temporal, backups) | Crecimiento, tendencia, retención | Parada de escrituras (S70D3) |
| CPU | Utilización, cola de ejecución, AAS frente a núcleos | Latencia creciente no lineal |
| Memoria | Ratio de aciertos de caché, working set, swap | Más E/S, OOM |
| E/S (IOPS, rendimiento, latencia) | `await`, límites del volumen cloud, créditos de ráfaga | Latencia, bloqueo de commits |
| Conexiones / sesiones | Uso frente a máximo, pool | Errores de conexión |
| Red | Ancho de banda de replicación, entre zonas/regiones | Retraso de réplicas (S68D1) |
| Identificadores y contadores | Edad de XID (wraparound), secuencias cerca del máximo, `int4` en claves | Fallos de escritura |
| Licencias | Núcleos/procesadores licenciados (S39D1) | Incumplimiento o límites de crecimiento |
| Cuotas del proveedor cloud | Límites de instancias, vCPU, almacenamiento, IOPS por cuenta/región | Imposibilidad de ampliar o de hacer failover a otra región |
| Capacidad de las personas | Carga operativa del equipo | Operación degradada |

### 2.3 Gestión de la demanda

No toda necesidad de capacidad se resuelve añadiendo recursos:

| Técnica | Ejemplo |
|---|---|
| Optimización | Índices, consultas, particionado, archivado (S66, S67D4) |
| Desplazamiento temporal | Procesos por lotes fuera de las horas pico |
| Limitación y priorización | Pools por servicio, `Resource Manager` de Oracle, límites de conexiones por rol |
| Separación de cargas | Réplicas de lectura, DW para analítica (S66) |
| Ciclo de vida de los datos | Retención, compresión, archivado en almacenamiento barato (S69D5) |
| Acuerdos con el negocio | Calendario de campañas comunicado con antelación |

### 2.4 Plazos de aprovisionamiento y disparadores

```text
 Disparador = momento en que hay que iniciar la ampliación
           = fecha de agotamiento (proyección, S39D1) − plazo de aprovisionamiento − margen de seguridad

 Plazos típicos:
   Ampliar un volumen cloud en línea ..................... minutos (limitado por la frecuencia de modificaciones del proveedor)
   Cambiar la clase de instancia gestionada ............. minutos a horas (failover o reinicio)
   Aumentar cuotas del proveedor ........................ días
   Comprar servidores/almacenamiento on-premises ........ semanas a meses
   Licencias adicionales (presupuesto, contrato) ........ semanas a meses
   Rediseño (particionado, sharding, migración) ......... meses
```

La gestión de la capacidad es, sobre todo, **gestión de plazos**: cuanto mayor el plazo de la acción necesaria, antes hay que detectar la necesidad.

---

## 3. Arquitectura del proceso

### 3.1 Ciclo de gestión de la capacidad

```text
 Recogida continua de métricas (todas las bases de datos, formato común)
   → Análisis y proyección por recurso y servicio (S39D1)
   → Revisión periódica (mensual operativa / trimestral con negocio)
   → Decisiones: optimizar, ampliar, consolidar, rediseñar, aceptar el riesgo
   → Cambios (día 1) y presupuesto (día 4)
   → Verificación (¿la acción resolvió la necesidad?) → recalibrar modelos
```

### 3.2 El plan de capacidad

| Sección | Contenido |
|---|---|
| Resumen ejecutivo | Riesgos principales, inversiones necesarias y fechas |
| Supuestos de negocio | Crecimiento previsto, eventos, nuevos servicios (con su fuente) |
| Situación actual | Utilización y margen por servicio/recurso |
| Proyecciones | Fechas de agotamiento con escenarios (base, optimista, pesimista) |
| Riesgos | Recursos con disparador superado o próximo |
| Acciones propuestas | Optimización, ampliación, consolidación, rediseño; coste y plazo |
| Dependencias | Presupuesto, compras, cambios de arquitectura |
| Seguimiento | Estado de las acciones del plan anterior |

Periodicidad típica: plan anual con revisiones trimestrales y seguimiento mensual de indicadores.

### 3.3 Escala de flota: estandarización

| Práctica | Descripción |
|---|---|
| Inventario único | Todas las bases de datos con propietario, criticidad, entorno, versión (día 5) |
| Métricas homogéneas | Mismo conjunto de métricas de capacidad para todas (exporters, AWR/Statspack) |
| Almacenamiento histórico | Retención de al menos 13 meses para ver estacionalidad anual |
| Paneles de flota | Ordenar por "días hasta agotamiento" y no por utilización actual |
| Umbrales por clase de servicio | Margen mayor para servicios críticos |
| Clasificación de riesgo | Rojo (< plazo de aprovisionamiento), ámbar (< 2× plazo), verde |

### 3.4 Capacidad en la nube

| Aspecto | Consideración |
|---|---|
| **Elasticidad** | Ampliar es rápido, pero no instantáneo ni ilimitado: cambios de clase de instancia con reinicio/failover; ampliación de almacenamiento con periodos de espera entre modificaciones en algunos servicios; el almacenamiento normalmente **no se puede reducir** sin migrar |
| **Autoescalado de almacenamiento** | Evita llenar el disco, pero oculta el crecimiento y aumenta el coste: fijar máximo y alertar |
| **Serverless** (por ejemplo, Aurora Serverless v2) | Ajusta la capacidad de cómputo dentro de un rango; adecuado para cargas variables; vigilar mínimos/máximos y coste |
| **Límites de rendimiento** | IOPS y rendimiento ligados al tipo/tamaño del volumen; créditos de ráfaga que se agotan |
| **Cuotas** | Límites por cuenta/región: incluir en la planificación, especialmente para DR en otra región |
| **Capacidad del proveedor** | Disponibilidad de ciertos tipos de instancia en una zona; reservas de capacidad para eventos críticos |

La nube **reduce los plazos** pero no elimina la gestión de la capacidad: la desplaza hacia límites, cuotas y costes.

---

## 4. Funcionamiento interno

### 4.1 Del crecimiento de negocio al recurso

```text
 Impulsor de negocio: pedidos/día
 Relación medida (regresión, S39D1): cada 1 000 pedidos/día ≈ 0,9 GB/mes de datos + índices y ≈ 0,035 AAS en hora pico
 Previsión del negocio: de 400 000 a 620 000 pedidos/día en 12 meses (+55 %), pico de campaña ×2,2
 Necesidad de CPU:     pico normal 620 × 0,035 ≈ 21,7 AAS; en campaña × 2,2 ≈ 47,7 AAS
                       con utilización objetivo ≤ 60 % → ≈ 80 núcleos (frente a los 48 actuales)
 Necesidad de disco:   620 × 0,9 ≈ 558 GB/mes de crecimiento al final del periodo (más WAL, backups y réplicas)
```

El modelo se valida comparando la predicción con lo observado en periodos anteriores (por ejemplo, la campaña del año pasado).

### 4.2 Margen (*headroom*) y diseño para fallo

| Factor | Efecto en el margen necesario |
|---|---|
| Latencia no lineal cerca de la saturación (S39D1) | Mantener la utilización media muy por debajo del 100 % (por ejemplo, ≤ 60–70 % de CPU en pico) |
| Redundancia N+1 | Tras perder un nodo o una zona, los restantes deben absorber la carga (RAC, réplicas de lectura, S67D3) |
| Failover regional | La región secundaria debe tener capacidad (y cuotas) para el 100 % de la carga (S68D2) |
| Picos y estacionalidad | Dimensionar para el pico relevante (cierre, campaña), no para la media |
| Incertidumbre de la previsión | Margen adicional proporcional a la incertidumbre |

### 4.3 Pruebas de capacidad

| Tipo | Objetivo |
|---|---|
| **Prueba de carga** | Verificar que el sistema cumple los SLO con la carga prevista |
| **Prueba de estrés** | Encontrar el punto de saturación y cómo falla |
| **Prueba de resistencia** (*soak*) | Detectar degradaciones con el tiempo (bloat, fugas, crecimiento de WAL) |
| **Prueba de pico** | Simular ráfagas (campaña) |
| **Prueba de fallo bajo carga** | Failover con carga máxima: ¿los nodos restantes la soportan? |

Herramientas: pgbench con scripts personalizados, HammerDB (TPROC-C/H), Swingbench (Oracle), reproducción de carga real (Oracle **Real Application Testing**: Database Replay, SQL Performance Analyzer, con licencia), o pruebas a nivel de aplicación (k6, JMeter, Gatling).

### 4.4 Consolidación

| Opción | PostgreSQL | Oracle |
|---|---|---|
| Varias bases de datos por instancia | Bases de datos en un clúster (comparten recursos y configuración) | **Multitenant** (CDB con varias PDB; límites de recursos por PDB con Resource Manager) |
| Varias instancias por servidor | Varios clústeres (puertos distintos), contenedores | Varias CDB (menos común) |
| Plataforma compartida | Kubernetes con operadores (S59) | Exadata, Base Database, Autonomous |
| Riesgos | Vecino ruidoso, ventanas de mantenimiento compartidas, mayor radio de impacto | Ídem; licencias calculadas sobre el servidor/núcleos |

La consolidación mejora la utilización y reduce costes de licencias y operación, pero exige **aislamiento de recursos** y planificación conjunta.

---

## 5. Conceptos técnicos importantes

### 5.1 Indicadores de gestión de la capacidad

| Indicador | Uso |
|---|---|
| Recursos en rojo/ámbar (días hasta agotamiento < plazo) | Riesgo actual |
| Incidentes causados por capacidad | Eficacia del proceso (objetivo: cero) |
| Ampliaciones de emergencia | Falta de anticipación |
| Precisión de las previsiones (previsto frente a real) | Calidad de los modelos |
| Utilización media de la flota | Eficiencia (y oportunidad de ahorro, día 4) |
| Recursos sobredimensionados | Coste evitable |

### 5.2 Comunicación con la dirección

- Expresar en **términos de negocio**: "con el crecimiento previsto, el sistema de pedidos alcanzará su límite en septiembre; la campaña de noviembre no sería viable sin ampliar".
- Presentar **opciones con coste, plazo y riesgo**: optimizar (bajo coste, resultado incierto), ampliar (coste conocido), rediseñar (alto coste, solución duradera).
- Mostrar la **tendencia** y la precisión de previsiones anteriores para generar confianza.

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Vigilar la utilización actual en vez del tiempo hasta agotamiento | Sorpresas con recursos de crecimiento rápido |
| Ignorar plazos de aprovisionamiento y cuotas | Necesidad detectada demasiado tarde |
| Dimensionar para la media | Saturación en los picos |
| Olvidar la capacidad tras un fallo (N+1, región DR) | Failover que provoca otro incidente |
| Autoescalado sin límites ni alertas | Costes descontrolados, crecimiento oculto |
| Retención de métricas corta | Sin estacionalidad anual |
| Ampliar sin optimizar | Coste creciente que oculta problemas de diseño |
| No incluir contadores (XID, secuencias, `int4`) | Fallos de escritura imprevistos |
| Plan de capacidad sin supuestos de negocio documentados | Previsiones sin fundamento |

### 5.4 Relación con otras prácticas

| Práctica | Relación |
|---|---|
| SLO (día 2) | Definen el rendimiento objetivo y, por tanto, el margen |
| Cambios (día 1) | Las ampliaciones son cambios; los cambios de aplicación alteran la demanda |
| Costes (día 4) | Cada decisión de capacidad tiene coste; la optimización libera presupuesto |
| Incidentes (S70) | Incidentes de capacidad alimentan el plan |
| Arquitectura (S67–S68) | Cuando la ampliación vertical se agota: particionado, réplicas, sharding |

---

## 6. Ejemplos ilustrativos

### 6.1 Panel de flota: días hasta agotamiento del almacenamiento (PromQL)

```promql
# Días hasta llenar el volumen de datos, con la tendencia de los últimos 14 días (solo si crece)
(
  node_filesystem_avail_bytes{mountpoint="/pgdata"}
  /
  clamp_min(-deriv(node_filesystem_avail_bytes{mountpoint="/pgdata"}[14d]), 1)
) / 86400
```

```yaml
# Alerta: menos días que el plazo de aprovisionamiento + margen
- alert: AlmacenamientoBDAgotamientoProximo
  expr: |
    (node_filesystem_avail_bytes{mountpoint="/pgdata"} /
     clamp_min(-deriv(node_filesystem_avail_bytes{mountpoint="/pgdata"}[14d]), 1)) / 86400 < 30
  for: 6h
  labels: { severity: warning, team: dba, category: capacity }
```

**Qué representa:** el indicador central de la gestión de capacidad de almacenamiento a escala: no "porcentaje usado", sino **días restantes** según la tendencia, comparados con el plazo de la acción; ordenar la flota por esta métrica pone arriba los riesgos reales. La tendencia lineal es una aproximación (S39D1 trata modelos con estacionalidad).

### 6.2 Contadores que se agotan (PostgreSQL)

```sql
-- Edad de XID por base de datos frente al límite (wraparound)
SELECT datname, age(datfrozenxid) AS edad_xid,
       round(100.0 * age(datfrozenxid) / 2000000000, 1) AS pct_limite
FROM   pg_database ORDER BY 2 DESC;

-- Secuencias próximas a su máximo (por ejemplo, columnas integer)
SELECT schemaname, sequencename, data_type, last_value, max_value,
       round(100.0 * last_value / max_value, 1) AS pct_usado
FROM   pg_sequences
WHERE  last_value IS NOT NULL
ORDER  BY pct_usado DESC LIMIT 20;
```

**Qué representa:** recursos de capacidad que no son CPU ni disco y que provocan paradas de escritura si se agotan: la edad de transacciones (vacuum y congelación) y las secuencias/identificadores `integer` (máximo de 2 147 483 647), cuya solución (migrar a `bigint`) requiere planificación y cambios cuidadosos (día 1).

### 6.3 Proyección de CPU con AWR para la revisión trimestral (Oracle, Diagnostics Pack)

```sql
-- Sesiones activas medias (AAS) en la hora de máxima carga de cada semana, últimas 26 semanas
WITH por_hora AS (
  SELECT TRUNC(n.begin_interval_time, 'HH24') AS hora,
         SUM(t.value_delta) / 1e6 / 3600 AS aas
  FROM  (SELECT snap_id, dbid, instance_number,
                value - LAG(value) OVER (PARTITION BY dbid, instance_number, stat_name ORDER BY snap_id) AS value_delta
         FROM   dba_hist_sys_time_model WHERE stat_name = 'DB time') t
  JOIN   dba_hist_snapshot n USING (snap_id, dbid, instance_number)
  WHERE  n.begin_interval_time > SYSDATE - 182 AND t.value_delta > 0
  GROUP  BY TRUNC(n.begin_interval_time, 'HH24'))
SELECT TRUNC(hora, 'IW') AS semana, ROUND(MAX(aas), 1) AS aas_pico
FROM   por_hora GROUP BY TRUNC(hora, 'IW') ORDER BY semana;
```

**Qué representa:** la serie de demanda en pico (AAS = tiempo de base de datos por segundo) que se compara con los núcleos disponibles y se proyecta con la previsión del negocio; requiere retención de AWR suficiente (configurable con `DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS`) y licencia de Diagnostics Pack (alternativa: Statspack). El cálculo supone instantáneas horarias.

### 6.4 Resumen del plan de capacidad trimestral

```text
 PLAN DE CAPACIDAD — Plataforma de bases de datos — Revisión T1 2027
 Supuestos de negocio: +45 % pedidos en 12 meses (Dirección Comercial, 12/2026); apertura de Portugal en mayo
 Estado de la flota (142 bases de datos): rojo 2 · ámbar 7 · verde 133

 Riesgos rojos
  1. pg-erp (pedidos): CPU en pico 71 % → con +45 % y campaña ×2,2 supera la capacidad en octubre.
     Opciones: (a) optimizar 3 consultas principales (–20 % CPU estimado, 4 semanas, sin coste de infraestructura)
               (b) ampliar a clase superior (+32 vCPU, +X €/mes, 1 día con switchover)
               (c) separar lecturas de catálogo a réplicas (6 semanas)
     Recomendación: (a) + (c) antes de julio; (b) como contingencia aprobada para septiembre.
  2. ora-fin (finanzas): FRA crece 4 %/semana por retención de archivados; agotamiento en 6 semanas.
     Acción: ajustar política de retención de RMAN y ampliar FRA 500 GB (CHG en curso).

 Cuotas cloud: vCPU en la región DR al 82 % de la cuota → solicitar aumento (plazo 5–10 días) antes de la prueba de DR de abril.
 Precisión de la previsión anterior: almacenamiento ±8 %, CPU ±15 %.
```

**Qué representa:** el entregable de gobierno: supuestos de negocio con fuente, estado de la flota por riesgo, opciones con coste/plazo/riesgo y recomendación, cuotas cloud y precisión de las previsiones anteriores.

### 6.5 Límites y autoescalado en un servicio gestionado

```bash
# Amazon RDS: autoescalado de almacenamiento con un máximo explícito (ilustrativo)
aws rds modify-db-instance --db-instance-identifier pg-erp \
  --max-allocated-storage 4000 --apply-immediately

# Consultar cuotas del servicio en la región de DR
aws service-quotas list-service-quotas --service-code rds --region eu-west-1 \
  --query "Quotas[?contains(QuotaName, 'storage') || contains(QuotaName, 'instances')].[QuotaName,Value]" --output table
```

**Qué representa:** el autoescalado evita llenar el disco, pero el máximo explícito impide crecimientos descontrolados (y su coste); las cuotas de la región de DR deben verificarse dentro del plan de capacidad para que un failover regional sea posible. Opciones y nombres según la versión de la CLI.

---

## 7. Gestión de la capacidad en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Historial de rendimiento | Exporters + Prometheus, instantáneas propias de `pg_stat_*` | AWR (Diagnostics Pack), Statspack |
| Métrica de carga de CPU | Sesiones activas, CPU del SO | AAS / DB time |
| Contadores críticos | Edad de XID, secuencias, `int4` | Secuencias, límites de ficheros de datos y tablespaces |
| Limitación de cargas | Límites por rol/base de datos, pools, `statement_timeout` | Resource Manager (CPU, sesiones, paralelismo por consumidor/PDB) |
| Consolidación | Varias bases de datos por clúster, Kubernetes | Multitenant (PDB) con límites de recursos |
| Pruebas de carga | pgbench, HammerDB | Swingbench, HammerDB, Real Application Testing (licencia) |
| Licencias como capacidad | Sin licencias de núcleo (coste de soporte opcional) | Licencias por procesador/usuario (S39D1, día 4) |

---

## 8. Enfoque profesional DBA

- **Traducir** entre capacidad de negocio, de servicio y de componentes.
- **Gestionar plazos**: disparadores = agotamiento − plazo de aprovisionamiento − margen.
- **Estandarizar** métricas, retención e indicadores a escala de flota; priorizar por días hasta agotamiento.
- **Gestionar la demanda** antes de ampliar (optimización, separación, ciclo de vida, limitación).
- **Dimensionar para picos y para fallo** (N+1, región DR, cuotas).
- **Probar la capacidad** con cargas realistas, incluido el fallo bajo carga.
- **Elaborar y revisar el plan de capacidad** con supuestos de negocio y opciones con coste.
- **Vigilar contadores** que se agotan y límites de la nube.

---

## 9. Consideraciones técnicas

- **La elasticidad de la nube** tiene límites (cuotas, tiempos entre modificaciones, almacenamiento no reducible).
- **El autoescalado** debe tener máximos y alertas.
- **AWR y Real Application Testing** requieren licencias en Oracle.
- **Las proyecciones lineales** no capturan estacionalidad ni cambios de comportamiento.
- **La consolidación** aumenta el radio de impacto de los fallos.
- **La capacidad tras un fallo** debe planificarse explícitamente.

---

## 10. Resumen conceptual

- **Gestión de la capacidad**: proceso que asegura recursos suficientes a tiempo y a coste justificado; la planificación técnica está en S39D1.
- **Niveles**: negocio → servicio → componentes; recursos incluidos contadores, licencias y cuotas.
- **Gestión de la demanda** y **plazos de aprovisionamiento** con disparadores.
- **Proceso**: recogida → análisis → revisión → decisión → cambio → verificación; **plan de capacidad** con escenarios y opciones.
- **Flota**: inventario, métricas homogéneas, días hasta agotamiento, clasificación de riesgo.
- **Nube**: elasticidad con límites, autoescalado con máximos, serverless, cuotas; **margen** para picos y fallos; **pruebas** y **consolidación**.

---

## 11. Referencias y documentación

- AXELOS. *ITIL 4: Capacity and Performance Management Practice Guide*
- [Google SRE Book — Software Engineering in SRE (capacity planning)](https://sre.google/sre-book/software-engineering-in-sre/)
- [PostgreSQL — Routine Vacuuming: Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [Oracle Database Performance Tuning Guide 19c (AWR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database Testing Guide 19c (Real Application Testing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/)
- [Amazon RDS — Managing capacity automatically with storage autoscaling](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html)
- [HammerDB — documentación](https://www.hammerdb.com/docs/)
