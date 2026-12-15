# Semana 71 · Día 2 — DBA Senior: SLA y SLO

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Gestión de niveles de servicio para plataformas de bases de datos: jerarquía SLI–SLO–SLA, acuerdos internos (OLA) y contratos con proveedores (UC), diseño de SLI para disponibilidad, latencia, durabilidad, frescura y recuperación, ventanas de medición, políticas de presupuesto de errores, SLA de servicios cloud, informes y revisión
> **Tecnologías:** Prácticas SRE y ITIL 4 (*Service Level Management*); Prometheus (reglas de registro y alertas por tasa de consumo), Grafana, herramientas de SLO (Sloth, Pyrra, OpenSLO); PostgreSQL 14–18 y Oracle Database 19c/23ai como origen de métricas; SLA de servicios gestionados (RDS/Aurora, Azure, OCI) según sus condiciones vigentes. Complementa S39D1 y S67D3.

---

## 1. Introducción

### 1.1 Definición

La **gestión de niveles de servicio** define, acuerda, mide y revisa la calidad de un servicio en términos que importan a sus usuarios:

| Término | Definición |
|---|---|
| **SLI** (*Service Level Indicator*) | Medida cuantitativa de un aspecto del servicio (proporción de eventos buenos sobre el total) |
| **SLO** (*Service Level Objective*) | Objetivo para un SLI en una ventana de tiempo |
| **SLA** (*Service Level Agreement*) | Acuerdo con un cliente que incluye compromisos de servicio y consecuencias si no se cumplen |
| **OLA** (*Operational Level Agreement*) | Acuerdo entre equipos internos que sustenta un SLA |
| **UC** (*Underpinning Contract*) | Contrato con un proveedor externo que sustenta un SLA (por ejemplo, el SLA del proveedor cloud o el contrato de soporte) |

### 1.2 Propósito

- **Alinear** las expectativas del negocio con lo que la plataforma puede ofrecer y con su coste.
- **Decidir** con datos entre fiabilidad y velocidad de cambio (presupuesto de errores).
- **Priorizar** inversiones (redundancia, rendimiento, automatización).
- **Rendir cuentas** de forma objetiva ante clientes internos y externos.

### 1.3 Importancia y contexto

S39D1 introdujo los conceptos en la planificación de capacidad y S67D3 los aplicó a la **disponibilidad** (nueves, disponibilidad compuesta, presupuesto de errores). Esta lección trata la **gestión de niveles de servicio como práctica**: cómo diseñar SLI y SLO completos para un servicio de base de datos (no solo disponibilidad), cómo redactar SLA y OLA coherentes, cómo encadenarlos con los compromisos de los proveedores y cómo usarlos para gobernar la operación (cambios, día 1; capacidad, día 3; costes, día 4).

---

## 2. Fundamentos y conceptos

### 2.1 Jerarquía y coherencia

```text
 Cliente ──SLA (99,9 % mensual, con créditos)──► Servicio "Pedidos"
              ▲ sustentado por
   SLO interno más exigente (99,95 %) ──► margen para no incumplir el SLA
              ▲ sustentado por
   OLA entre equipos: plataforma de BD (99,97 % del endpoint, respuesta a incidentes SEV1 en 5 min) + red + aplicación
              ▲ sustentado por
   UC: SLA del proveedor cloud de la instancia gestionada; contrato de soporte del motor (S70D4)
```

| Regla | Motivo |
|---|---|
| **SLO más exigente que el SLA** | Margen para detectar y corregir antes de incumplir el compromiso externo |
| **OLA y UC compatibles con el SLA** | Un SLA del 99,99 % no se sostiene sobre componentes en serie de 99,9 % (S67D3) |
| **SLI medidos desde la perspectiva del usuario** | El cliente percibe el servicio de extremo a extremo |
| **Pocos SLO y significativos** | Demasiados objetivos diluyen la atención |

### 2.2 Tipos de SLI para un servicio de base de datos

| Dimensión | SLI (eventos buenos / eventos totales) | Fuente |
|---|---|---|
| **Disponibilidad** | Sondas o transacciones correctas / totales; minutos con el endpoint de escritura aceptando transacciones | Sondas sintéticas, métricas de la aplicación |
| **Latencia** | Consultas/transacciones con duración < umbral / totales (por percentil) | Aplicación, proxy, `pg_stat_statements` (aproximado) |
| **Corrección / errores** | Transacciones sin error del servidor / totales | Aplicación, logs |
| **Durabilidad** | Transacciones confirmadas no perdidas / confirmadas (pérdida en failover, RPO) | Análisis de incidentes, retraso de replicación síncrona |
| **Frescura** (réplicas, datos analíticos) | Tiempo con retraso de réplica < X s / tiempo total; cargas del DW completadas antes de la hora acordada | `pg_stat_replication`, `V$DATAGUARD_STATS`, orquestador ETL |
| **Protección de datos** | Días con backup correcto y verificado / días; pruebas de restauración superadas (S52) | Herramienta de backup, pruebas |
| **Recuperabilidad** | Restauraciones/failovers de prueba dentro del RTO / totales (S51D5, S52D3) | Simulacros |
| **Servicio a los equipos** (DBaaS interno) | Solicitudes estándar atendidas en < N horas | ITSM |

### 2.3 Especificación de un SLI

Un SLI bien definido especifica:

- **Qué se mide**: por ejemplo, transacciones de escritura de la API de pedidos.
- **Dónde**: en el balanceador, en el cliente o en la sonda (no en el servidor de base de datos si se quiere la visión del usuario).
- **Qué es "bueno"**: respuesta sin error de servidor y en < 300 ms.
- **Qué se excluye**: tráfico de pruebas, errores del cliente (4xx), mantenimiento anunciado si el SLA lo excluye.
- **Agregación**: proporción en la ventana.

### 2.4 Ventanas de medición

| Ventana | Ventajas | Inconvenientes |
|---|---|---|
| **Móvil** (últimos 28/30 días) | Refleja la experiencia reciente; buena para decisiones operativas | No coincide con periodos contractuales |
| **De calendario** (mes natural, trimestre) | Coincide con facturación y SLA | Se "reinicia": un incidente el día 30 pesa distinto que el día 1 |

Práctica común: SLO operativo con ventana móvil; SLA con ventana de calendario.

---

## 3. Arquitectura: del SLO a la operación

### 3.1 Presupuesto de errores y política

```text
 Presupuesto de errores = (1 − SLO) × eventos (o tiempo) de la ventana
 Ejemplo: SLO 99,9 % de 50 millones de transacciones/mes → 50 000 transacciones fallidas toleradas
```

| Estado del presupuesto | Política (ejemplo) |
|---|---|
| > 50 % restante | Cambios normales; experimentación permitida |
| 25–50 % | Cambios de riesgo medio/alto revisados con más rigor |
| < 25 % | Solo cambios de bajo riesgo y de fiabilidad |
| Agotado | Congelación de cambios no esenciales hasta recuperar; prioridad a acciones de postmortem (S70D5) |
| Incidente que consume > 20 % en un evento | Postmortem obligatorio |

La política debe estar **acordada de antemano** entre el equipo de producto y el de plataforma; sin acuerdo, el presupuesto de errores es solo un número.

### 3.2 Alertas basadas en SLO

| Tipo | Lógica | Ejemplo (SLO 99,9 %, ventana 30 días) |
|---|---|---|
| Consumo rápido | Tasa de consumo alta en ventana corta y confirmada en otra más corta | 14,4× en 1 h y 5 min → aviso (consume 2 % del presupuesto en 1 h) |
| Consumo moderado | — | 6× en 6 h y 30 min → aviso |
| Consumo lento | — | 1× en 3 días → ticket |

Ventajas frente a alertas por umbral técnico: avisan en proporción al **impacto en los usuarios**, con menos falsos positivos (S67D3, S70D2).

### 3.3 Componentes de un SLA

| Componente | Contenido |
|---|---|
| Alcance | Servicios, entornos y funciones cubiertos |
| Métricas y objetivos | Disponibilidad, tiempos de respuesta a incidentes por severidad, RPO/RTO, etc. |
| Método de medición | Fuente, frecuencia, cálculo (evitar ambigüedades) |
| Exclusiones | Mantenimiento anunciado (con preaviso y límites), causas del cliente, fuerza mayor |
| Horario de servicio | 24×7, horario laboral, festivos |
| Responsabilidades del cliente | Uso conforme, aplicaciones con reintentos, notificación de incidentes |
| Consecuencias | Créditos de servicio, planes de mejora, derecho de rescisión |
| Informes y revisión | Periodicidad, foro de revisión, procedimiento de modificación |

### 3.4 SLA de proveedores cloud

| Aspecto | Consideración |
|---|---|
| Qué cubren | Disponibilidad del servicio gestionado según su definición (por ejemplo, instancia Multi-AZ accesible), no el rendimiento ni los errores de la aplicación |
| Configuraciones | El SLA suele depender de la configuración (una sola zona frente a Multi-AZ/zona redundante) |
| Compensación | Créditos sobre la factura, normalmente muy inferiores al coste de negocio de la caída |
| Reclamación | Suele requerir que el cliente la solicite con evidencias en un plazo |
| Exclusiones | Mantenimiento, causas del cliente, funciones en vista previa |

El SLA del proveedor es un **UC**: un componente más en serie del cálculo, no una garantía del SLA propio. Las condiciones exactas deben consultarse en los documentos vigentes de cada proveedor.

---

## 4. Funcionamiento interno: diseño de SLO para una plataforma de base de datos

### 4.1 Proceso de definición

1. **Identificar a los usuarios** del servicio y sus recorridos críticos (crear pedido, consultar saldo, informe diario).
2. **Elegir SLI** que representen esos recorridos (disponibilidad, latencia, frescura...).
3. **Medir la situación actual** durante semanas (línea base).
4. **Proponer objetivos** realistas a partir de la línea base, del impacto en el negocio y del coste de mejorar (S67D3).
5. **Acordar** con el negocio la política de presupuesto de errores.
6. **Implantar** cálculo, paneles y alertas.
7. **Revisar** periódicamente (trimestral): ¿el SLO refleja la satisfacción de los usuarios? ¿es demasiado laxo o demasiado estricto?

### 4.2 SLO de servicios de base de datos: ejemplos por tipo de carga

| Servicio | SLO propuestos |
|---|---|
| OLTP crítico (pedidos) | Disponibilidad de escritura 99,95 % (30 días móviles); 99 % de transacciones < 200 ms; RPO 0 ante fallo de nodo, < 1 min ante pérdida de región; RTO < 2 min (nodo) |
| Réplicas de lectura (catálogo) | 99,9 % del tiempo con retraso < 5 s; 99 % de consultas < 50 ms |
| Data warehouse | Carga diaria completada antes de las 06:00 en el 99 % de los días; 95 % de consultas de informes < 10 s |
| Plataforma DBaaS interna | 99,9 % de disponibilidad de las instancias; aprovisionamiento estándar en < 30 min el 95 % de las veces; backups verificados el 100 % de los días |

### 4.3 Medición de la durabilidad y la recuperabilidad

- La **durabilidad** rara vez se mide como un SLI continuo; se gestiona como objetivo (RPO) y se verifica:
  - con replicación síncrona/quórum (S68D4) cuando el RPO es 0;
  - con el retraso de replicación y del archivado (S68D1) cuando es > 0;
  - en cada failover, registrando la pérdida real.
- La **recuperabilidad** se mide con **pruebas**: porcentaje de pruebas de restauración y de failover que cumplen el RTO (S51D5, S52D2–D3). Un SLO de backups "correctos" sin pruebas de restauración es engañoso.

### 4.4 Errores de diseño frecuentes

| Error | Consecuencia |
|---|---|
| SLI medido en el servidor ("PostgreSQL arriba") | No refleja la experiencia del usuario |
| SLO = SLA | Sin margen; se incumple el contrato antes de reaccionar |
| SLO del 100 % | Imposible; impide cualquier cambio |
| SLO sin política de presupuesto de errores | Ninguna consecuencia operativa |
| Demasiados SLO | Ruido; nadie los sigue |
| Media en lugar de percentiles para latencia | Oculta la cola (S68D3) |
| SLO fijados sin línea base | Objetivos irreales (siempre incumplidos o siempre cumplidos) |
| SLA con exclusiones ambiguas | Disputas con los clientes |

---

## 5. Conceptos técnicos importantes

### 5.1 Informes de niveles de servicio

| Destinatario | Contenido | Frecuencia |
|---|---|---|
| Equipo de plataforma | SLI en tiempo real, presupuesto restante, alertas | Continuo / semanal |
| Equipos de producto | Cumplimiento de SLO, incidentes que consumieron presupuesto, tendencias | Mensual |
| Dirección | Cumplimiento de SLA, incidentes graves, riesgos, inversiones necesarias | Mensual / trimestral |
| Clientes externos | Informe de SLA, créditos aplicables | Según contrato |

### 5.2 Revisión de niveles de servicio

- **Trimestral**: ¿se cumplen los SLO?, ¿siguen representando lo que importa?, ¿hay quejas de usuarios con SLO cumplidos (SLI mal elegido) o SLO incumplidos sin quejas (objetivo demasiado estricto)?
- Ajustar objetivos con el negocio; un SLO más alto debe justificar su **coste** (día 4).

### 5.3 Relación con otras prácticas

| Práctica | Relación |
|---|---|
| Gestión de cambios (día 1) | Política de presupuesto de errores condiciona los cambios; ventanas de mantenimiento excluidas o no del SLA |
| Capacidad (día 3) | Los SLO de latencia definen el margen de capacidad necesario |
| Costes (día 4) | Cada nueve adicional tiene un coste; los SLO justifican el gasto |
| Incidentes (S70) | Severidad ligada al consumo de presupuesto; postmortems por incumplimiento |
| Arquitectura (S67–S68) | Redundancia, replicación y multirregión dimensionadas según SLO/RPO/RTO |

### 5.4 SLO para servicios internos (plataforma como producto)

Cuando el equipo de bases de datos ofrece una plataforma interna (DBaaS, S59), sus "clientes" son los equipos de producto. Publicar SLO de la plataforma (disponibilidad, aprovisionamiento, tiempos de respuesta a solicitudes) clarifica responsabilidades: qué garantiza la plataforma y qué debe resolver cada aplicación (reintentos, idempotencia, consistencia de lectura).

---

## 6. Ejemplos ilustrativos

### 6.1 Documento de SLO de un servicio de base de datos

```yaml
servicio: bd-pedidos
propietario: equipo-plataforma-datos
usuarios: [api-pedidos, api-pagos]
revision: trimestral (próxima 2027-03-15)
slos:
  - nombre: disponibilidad-escritura
    sli: "Transacciones de sonda (INSERT+SELECT vía el endpoint de escritura) correctas en < 1 s / totales"
    medicion: blackbox exporter cada 10 s desde 3 zonas
    objetivo: 99.95
    ventana: 30d móviles
  - nombre: latencia-transacciones
    sli: "Transacciones de la API de pedidos con tiempo de BD < 200 ms / totales"
    medicion: histograma de la capa de acceso a datos de la API (OpenTelemetry)
    objetivo: 99.0
    ventana: 30d móviles
  - nombre: frescura-replicas
    sli: "Segundos con replay_lag < 5 s en las réplicas de lectura / segundos totales"
    objetivo: 99.9
    ventana: 30d móviles
politica_presupuesto_errores:
  agotado: "solo cambios de fiabilidad; postmortem; revisión con producto"
  incidente_mayor_20pct: "postmortem obligatorio"
excluido: "mantenimiento anunciado con 7 días de preaviso, máximo 2 h/trimestre"
sla_relacionado: "SLA-Pedidos 99,9 % mensual (calendario)"
```

**Qué representa:** un SLO completo: usuarios, SLI medidos desde la perspectiva del usuario con su método, objetivos y ventanas, política de presupuesto acordada, exclusiones y relación con el SLA externo (menos exigente).

### 6.2 Reglas de registro y alertas por tasa de consumo (Prometheus)

```yaml
groups:
- name: slo-bd-pedidos
  rules:
  - record: slo:sonda_error_ratio:rate5m
    expr: 1 - (sum(rate(probe_bd_ok_total{servicio="bd-pedidos"}[5m])) / sum(rate(probe_bd_total{servicio="bd-pedidos"}[5m])))
  - record: slo:sonda_error_ratio:rate1h
    expr: 1 - (sum(rate(probe_bd_ok_total{servicio="bd-pedidos"}[1h])) / sum(rate(probe_bd_total{servicio="bd-pedidos"}[1h])))
  - alert: BdPedidosConsumoRapidoPresupuesto
    expr: slo:sonda_error_ratio:rate1h > (14.4 * 0.0005) and slo:sonda_error_ratio:rate5m > (14.4 * 0.0005)
    labels: { severity: critical, team: dba }
    annotations:
      summary: "bd-pedidos consume el presupuesto de errores 14,4× más rápido de lo sostenible"
```

**Qué representa:** el SLI calculado con reglas de registro y una alerta de consumo rápido (con SLO 99,95 %, el presupuesto es 0,05 % = 0,0005); la doble ventana evita avisos por picos breves y permite que la alerta se apague pronto al resolverse. Herramientas como Sloth o Pyrra generan estas reglas a partir de una especificación. Los nombres de métricas son ilustrativos.

### 6.3 Informe mensual de cumplimiento

```text
 Informe de niveles de servicio — Plataforma de bases de datos — Noviembre 2026
 Servicio        SLO / objetivo                  Resultado    Presupuesto consumido   Estado
 bd-pedidos      Disponibilidad escritura 99,95  99,962 %     76 %                    Cumple (vigilancia)
 bd-pedidos      Latencia < 200 ms 99,0          99,31 %      69 %                    Cumple
 bd-pedidos      Frescura réplicas 99,9          99,97 %      30 %                    Cumple
 dw-finanzas     Carga antes de 06:00 99 %       28/30 días   —                       NO CUMPLE (2 retrasos)
 dbaas-interno   Aprovisionamiento < 30 min 95%  97,8 %       —                       Cumple
 Incidentes que más consumieron: INC-2026-1104 (SEV2, 31 % del presupuesto de bd-pedidos) — postmortem PM-112
 Acciones: dw-finanzas → paralelizar carga de hechos de ventas (CHG-2026-1288, enero)
 SLA externo Pedidos (99,9 % mensual): 99,962 % → cumplido, sin créditos
```

**Qué representa:** un informe que combina cumplimiento, consumo de presupuesto, incidentes responsables y acciones, y que muestra la relación entre los SLO internos y el SLA externo.

### 6.4 Cálculo de un SLA compuesto con proveedores (UC)

```text
 SLA ofrecido al cliente: 99,9 % mensual para Pedidos
 Cadena en serie (S67D3):
   Balanceador gestionado (SLA del proveedor)              99,99 %
   Aplicación en 3 zonas (medido)                          99,98 %
   Base de datos gestionada Multi-AZ (SLA del proveedor)   99,95 %
   Proveedor de identidad (SLA)                            99,95 %
 Producto ≈ 0,9999 × 0,9998 × 0,9995 × 0,9995 ≈ 99,87 %   → por debajo del 99,9 % comprometido
 Conclusión: el SLA de 99,9 % no está respaldado por los UC; opciones: rebajar el SLA, añadir redundancia
             (réplica en otra región, caché de identidad), o asumir el riesgo con conocimiento del negocio.
```

**Qué representa:** la verificación de que los compromisos externos son coherentes con los de los componentes; los SLA de los proveedores son límites superiores "contractuales", no la disponibilidad real (que puede ser mejor o peor). Las cifras son ilustrativas.

### 6.5 SLI de frescura de réplicas con datos del motor

```sql
-- PostgreSQL (en el primario): réplicas que cumplen el umbral de frescura en este momento
SELECT application_name,
       extract(epoch FROM replay_lag) AS lag_s,
       (coalesce(extract(epoch FROM replay_lag), 0) < 5) AS cumple
FROM   pg_stat_replication;

-- Oracle Data Guard (en la standby): retraso de aplicación
SELECT name, value, time_computed FROM v$dataguard_stats WHERE name = 'apply lag';
```

**Qué representa:** las fuentes de datos para el SLI de frescura; un exporter las muestrea periódicamente y el SLI se calcula como proporción de muestras que cumplen el umbral. `replay_lag` puede ser nulo cuando no hay actividad: debe tratarse explícitamente.

---

## 7. Fuentes de SLI en PostgreSQL y Oracle

| SLI | PostgreSQL | Oracle |
|---|---|---|
| Disponibilidad | Sondas externas; `pg_up` del exporter | Sondas externas; métricas de OEM |
| Latencia | Instrumentación de la aplicación; `pg_stat_statements` (media, desviación) | Instrumentación; `V$SQLSTATS`, ASH/AWR (Diagnostics Pack) |
| Errores | Logs (`log_min_messages`), contadores de rollback | Alert log, `V$SYSSTAT` (user rollbacks) |
| Frescura | `pg_stat_replication`, `pg_last_xact_replay_timestamp()` | `V$DATAGUARD_STATS` |
| Backups | pgBackRest/Barman (estado, verificación) | `V$RMAN_BACKUP_JOB_DETAILS`, catálogo RMAN |
| Recuperabilidad | Resultados de pruebas de restauración | Resultados de pruebas (RMAN `RESTORE VALIDATE`, restauraciones reales) |

---

## 8. Enfoque profesional DBA

- **Diseñar SLI orientados al usuario** para disponibilidad, latencia, frescura, durabilidad y recuperabilidad.
- **Fijar SLO a partir de líneas base**, impacto en el negocio y coste, más exigentes que el SLA.
- **Acordar políticas de presupuesto de errores** y aplicarlas a la gestión de cambios.
- **Verificar la coherencia** entre SLA, OLA y UC (incluidos los SLA de los proveedores cloud).
- **Alertar por tasa de consumo** del presupuesto.
- **Informar** a cada audiencia y **revisar** los SLO trimestralmente.
- **Publicar SLO de la plataforma** interna para clarificar responsabilidades.

---

## 9. Consideraciones técnicas

- **Los SLA de proveedores** cubren su definición de disponibilidad y compensan con créditos limitados.
- **Las ventanas móviles y de calendario** dan resultados distintos.
- **Un SLO del 100 %** no es alcanzable ni deseable.
- **Los SLI medidos en el servidor** no incluyen red ni aplicación.
- **La durabilidad y la recuperabilidad** se verifican con pruebas y análisis de incidentes.
- **Las condiciones contractuales** concretas deben consultarse en los documentos vigentes.

---

## 10. Resumen conceptual

- **SLI** (medida) → **SLO** (objetivo interno) → **SLA** (compromiso con consecuencias), sustentados por **OLA** (internos) y **UC** (proveedores).
- **SLI** para bases de datos: disponibilidad, latencia, errores, durabilidad, frescura, protección de datos, recuperabilidad.
- **Especificación** precisa (qué, dónde, qué es bueno, exclusiones) y **ventanas** móviles o de calendario.
- **Presupuesto de errores** con **política** acordada; **alertas por tasa de consumo**.
- **SLA**: alcance, métricas, medición, exclusiones, horario, responsabilidades, consecuencias, revisión; los SLA cloud son UC.
- **Informes** por audiencia, **revisión** trimestral y SLO de plataforma interna.

---

## 11. Referencias y documentación

- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [OpenSLO — especificación](https://openslo.com/)
- [Sloth — generador de SLO para Prometheus](https://sloth.dev/)
- AXELOS. *ITIL 4: Service Level Management Practice Guide*
- [Amazon RDS Service Level Agreement](https://aws.amazon.com/rds/sla/)
- [PostgreSQL — Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring.html)
