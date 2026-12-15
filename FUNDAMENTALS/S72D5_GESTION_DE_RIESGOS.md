# Semana 72 · Día 5 — DBA Senior: Gestión de riesgos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Gestión de riesgos aplicada a plataformas de bases de datos: conceptos (activo, amenaza, vulnerabilidad, probabilidad, impacto), proceso (identificación, análisis, evaluación, tratamiento, seguimiento), métodos cualitativos y cuantitativos, apetito y tolerancia, registro de riesgos, excepciones, riesgos técnicos típicos (obsolescencia, puntos únicos de fallo, concentración de conocimiento, terceros), indicadores clave de riesgo y comunicación a la dirección
> **Tecnologías:** Normas y marcos ISO 31000, ISO/IEC 27005, NIST SP 800-30, FAIR (cuantificación), herramientas GRC; fuentes de datos de PostgreSQL 14–18 y Oracle Database 19c/23ai (inventario, versiones, configuración, pruebas de restauración y failover). Integra lo estudiado en seguridad (día 1), auditorías (día 2), cumplimiento (día 3) y protección de datos (día 4).

---

## 1. Introducción

### 1.1 Definición

El **riesgo** es el **efecto de la incertidumbre sobre los objetivos** (ISO 31000): la posibilidad de que un evento afecte negativamente a la organización, caracterizada por su **probabilidad** y su **impacto**. La **gestión de riesgos** es el proceso continuo de **identificar, analizar, evaluar, tratar, supervisar y comunicar** esos riesgos para mantenerlos dentro de lo que la organización está dispuesta a aceptar.

### 1.2 Propósito

- **Priorizar**: dirigir recursos limitados a los riesgos que más importan.
- **Decidir de forma informada**: qué mitigar, qué transferir, qué aceptar y quién lo acepta.
- **Anticiparse** a incidentes (S70) en lugar de reaccionar.
- **Cumplir** las normas que exigen gestión de riesgos (ISO 27001, NIS2, DORA, RGPD: seguridad "adecuada al riesgo", día 3).
- **Comunicar** con la dirección en su lenguaje: impacto en el negocio, no detalles técnicos.

### 1.3 Importancia y contexto

Esta lección cierra la semana de seguridad empresarial y conecta con todo el Mes 17: los cambios (S71D1), los SLO (S71D2), la capacidad (S71D3) y los costes (S71D4) son decisiones bajo incertidumbre, y los incidentes (S70) son riesgos materializados. El DBA senior conoce los riesgos técnicos reales de la plataforma (una versión que pierde soporte, un DR nunca probado, un único experto en Data Guard) y debe saber **expresarlos, cuantificarlos y llevarlos** a quien puede decidir.

---

## 2. Fundamentos y conceptos

### 2.1 Vocabulario

| Término | Definición | Ejemplo |
|---|---|---|
| **Activo** | Lo que tiene valor para la organización | Base de datos de clientes, servicio de pedidos |
| **Amenaza** | Causa potencial de un incidente | Ransomware, fallo de almacenamiento, error humano |
| **Vulnerabilidad** | Debilidad que una amenaza puede explotar | Backups accesibles con las credenciales de producción |
| **Probabilidad** | Posibilidad de que ocurra en un periodo | "Probable en los próximos 12 meses" / 20 % anual |
| **Impacto** | Consecuencia si ocurre | Pérdida de 2 días de datos, 48 h sin servicio, sanción |
| **Riesgo inherente** | Antes de aplicar controles | — |
| **Control** | Medida que modifica el riesgo | Backups inmutables, PAM |
| **Riesgo residual** | Tras aplicar los controles | — |
| **Apetito de riesgo** | Cantidad y tipo de riesgo que la organización está dispuesta a asumir para lograr sus objetivos | "Tolerancia muy baja a pérdida de datos de clientes" |
| **Tolerancia** | Desviación aceptable respecto a un objetivo concreto | "RPO de hasta 1 minuto en pedidos" |
| **Propietario del riesgo** | Persona con autoridad y responsabilidad para gestionarlo (normalmente del negocio) | Director del área de pedidos |

### 2.2 Proceso de gestión de riesgos (ISO 31000 / ISO 27005)

```text
 Contexto y criterios (alcance, apetito, escalas)
   → Identificación (¿qué puede pasar?)
   → Análisis (probabilidad, impacto, controles existentes)
   → Evaluación (comparar con criterios: ¿aceptable?)
   → Tratamiento (mitigar, transferir, evitar, aceptar)
   → Seguimiento y revisión (indicadores, cambios de contexto)
   ↕ Comunicación y consulta en todas las fases; registro de todo el proceso
```

### 2.3 Opciones de tratamiento

| Opción | Descripción | Ejemplo de base de datos |
|---|---|---|
| **Mitigar** (reducir) | Aplicar controles que reducen probabilidad o impacto | Réplica en otra región, backups inmutables, parches |
| **Transferir** (compartir) | Trasladar parte del impacto a terceros | Seguro de ciberriesgo, servicio gestionado con SLA, contrato de soporte |
| **Evitar** | Eliminar la actividad que genera el riesgo | Dejar de almacenar números de tarjeta (tokenización) |
| **Aceptar** (retener) | Asumir el riesgo conscientemente, documentado y aprobado por su propietario | Mantener un sistema heredado aislado hasta su retirada |

Transferir no elimina el riesgo: el impacto reputacional y operativo sigue siendo propio, y el proveedor introduce su propio riesgo (riesgo de terceros).

### 2.4 Métodos de análisis

| Método | Descripción | Ventajas | Inconvenientes |
|---|---|---|---|
| **Cualitativo** | Escalas (muy baja–muy alta) para probabilidad e impacto; matriz de calor | Rápido, comprensible | Subjetivo; difícil comparar o sumar riesgos |
| **Semicuantitativo** | Escalas numéricas (1–5) multiplicadas | Ordenación sencilla | Falsa precisión |
| **Cuantitativo** | Frecuencia anual × pérdida esperada (ALE); distribuciones (FAIR, Monte Carlo) | Comparable con costes de controles; lenguaje financiero | Requiere datos y estimaciones calibradas |

Fórmula clásica: **ALE = ARO × SLE** (pérdida anual esperada = frecuencia anual × pérdida por evento). FAIR descompone el riesgo en frecuencia de eventos de pérdida y magnitud de la pérdida, con rangos (mínimo, más probable, máximo) en lugar de valores únicos.

---

## 3. Arquitectura del proceso en la plataforma de datos

### 3.1 Identificación de riesgos

| Fuente | Ejemplos |
|---|---|
| Inventario y arquitectura (S71D5) | Puntos únicos de fallo, versiones fuera de soporte, dependencias |
| Incidentes y postmortems (S70D5) | Factores contribuyentes y condiciones latentes |
| Auditorías y evaluaciones (día 2) | Hallazgos |
| Cumplimiento (día 3) | Requisitos no cumplidos, excepciones |
| Pruebas | Restauraciones o failovers que no cumplen el RTO (S52) |
| Capacidad (S71D3) | Recursos próximos al agotamiento |
| Inteligencia de amenazas | Vulnerabilidades explotadas activamente, tendencias de ataques |
| Talleres con el equipo | "¿Qué nos quita el sueño?" |
| Proveedores | Fin de soporte, cambios contractuales, concentración en un proveedor |

### 3.2 Catálogo de riesgos típicos de plataformas de bases de datos

| Riesgo | Causa / vulnerabilidad | Consecuencia |
|---|---|---|
| Pérdida de datos irrecuperable | Backups no probados, no aislados o con retención insuficiente | Pérdida permanente, interrupción del negocio |
| Ransomware que alcanza los backups | Mismas credenciales/red para producción y backups | Imposibilidad de recuperar |
| Indisponibilidad prolongada | Punto único de fallo, DR no probado, RTO real desconocido | Pérdida de ingresos, incumplimiento de SLA |
| Obsolescencia | Versiones sin soporte (sin parches de seguridad) | Vulnerabilidades, incompatibilidades, migraciones urgentes |
| Brecha de datos personales | Privilegios excesivos, copias sin enmascarar, configuración expuesta | Sanciones, notificaciones, reputación |
| Concentración de conocimiento | Una sola persona domina RAC/Data Guard/Patroni | Respuesta lenta a incidentes, dependencia |
| Dependencia de un proveedor | Servicio gestionado o motor sin estrategia de salida | Costes, interrupciones, bloqueo |
| Incumplimiento de licencias | Uso de opciones/packs de Oracle sin licencia | Coste económico elevado |
| Agotamiento de capacidad | Crecimiento no previsto, contadores (XID, `int4`) | Parada de escrituras |
| Cambios fallidos | Procesos débiles de cambio | Incidentes recurrentes |
| Riesgo de terceros | Proveedor de soporte o cloud comprometido o con fallos | Interrupciones, brechas |

### 3.3 Registro de riesgos

| Campo | Contenido |
|---|---|
| ID y título | Breve y descriptivo (escenario: "causa → evento → consecuencia") |
| Activos y servicios afectados | Vinculados al inventario |
| Descripción del escenario | Amenaza, vulnerabilidad, evento, impacto |
| Controles existentes | Y su eficacia |
| Probabilidad e impacto (inherente y residual) | Según escalas acordadas |
| Nivel de riesgo | Resultado de la evaluación |
| Propietario del riesgo | Persona con autoridad (negocio) |
| Tratamiento | Opción elegida y plan (acciones, responsables, fechas, coste) |
| Riesgo objetivo | Nivel esperado tras el tratamiento |
| Indicadores (KRI) | Métricas que alertan de su evolución |
| Fecha de revisión | Periodicidad según el nivel |
| Estado e historial | Cambios en la valoración y decisiones |

### 3.4 Gobierno

| Elemento | Práctica |
|---|---|
| Apetito de riesgo | Definido por la dirección; traducido a criterios operativos (por ejemplo, "riesgos altos requieren plan aprobado en 30 días") |
| Niveles de aprobación | Quién puede aceptar cada nivel de riesgo (los riesgos altos, la dirección) |
| Comité de riesgos | Revisión periódica de riesgos principales y decisiones |
| Integración | Gestión de riesgos tecnológicos dentro del marco de riesgos corporativo |
| Revisión | Trimestral para riesgos altos; anual para todos; también ante cambios relevantes |

---

## 4. Funcionamiento interno

### 4.1 Escalas cualitativas (ejemplo)

| Nivel | Probabilidad (12 meses) | Impacto |
|---|---|---|
| 1 — Muy baja | < 5 % | Sin efecto apreciable para clientes; < 10 k€ |
| 2 — Baja | 5–20 % | Degradación menor; < 100 k€; sin datos personales afectados |
| 3 — Media | 20–50 % | Interrupción de horas de un servicio importante; < 1 M€; datos personales limitados |
| 4 — Alta | 50–80 % | Interrupción de un día de servicios críticos; < 10 M€; notificación regulatoria |
| 5 — Muy alta | > 80 % | Interrupción de días, pérdida de datos críticos, sanciones graves; > 10 M€ |

```text
 Matriz (probabilidad × impacto)
            Impacto →   1     2     3     4     5
 Prob. 5               M     A     A     C     C
 Prob. 4               B     M     A     A     C
 Prob. 3               B     M     M     A     A
 Prob. 2               B     B     M     M     A
 Prob. 1               B     B     B     M     M
 B = bajo · M = medio · A = alto · C = crítico
```

Las escalas deben definirse **con la organización** (umbrales económicos según su tamaño) y aplicarse de forma consistente.

### 4.2 Cuantificación: ejemplo de razonamiento

```text
 Riesgo: pérdida del clúster de pedidos sin DR regional (solo Multi-AZ en una región)
 Frecuencia de pérdida de región / incidente regional grave (estimación calibrada): 1 cada 10–20 años → ARO ≈ 0,05–0,1
 Impacto por evento: 48–96 h sin pedidos (reconstrucción desde backups en otra región) ×
                     ingresos/hora 50 k€ + penalizaciones + reputación → SLE ≈ 3–6 M€
 ALE ≈ 0,05 × 3 M€ … 0,1 × 6 M€ ≈ 150 k€ – 600 k€ / año
 Control propuesto: réplica en otra región (S68) — coste ≈ 120 k€/año → reduce el impacto a ~2 h (SLE ≈ 0,15 M€)
 ALE residual ≈ 7,5 k€ – 15 k€ / año → reducción del riesgo ≫ coste del control → mitigar
```

Incluso con estimaciones aproximadas, la cuantificación permite comparar el coste del control (S71D4) con la reducción del riesgo y presentar la decisión en términos económicos. Las cifras son ilustrativas; las estimaciones deben hacerse con rangos y, si es posible, con expertos calibrados.

### 4.3 Excepciones y aceptación de riesgos

| Requisito de una aceptación válida | Motivo |
|---|---|
| Descripción clara del riesgo y del control no aplicado | Entender qué se acepta |
| Controles compensatorios | Reducir el riesgo residual |
| Aprobación por quien tiene autoridad según el nivel | Responsabilidad real |
| Fecha de caducidad y revisión | Evitar aceptaciones indefinidas |
| Plan de salida | Cómo y cuándo se corregirá |
| Registro | Trazabilidad para auditorías (día 2) |

El DBA **no acepta riesgos** en nombre del negocio: los identifica, los describe y propone tratamientos; el propietario decide.

### 4.4 Indicadores clave de riesgo (KRI)

| Riesgo | KRI | Umbral de alerta |
|---|---|---|
| Pérdida de datos | Días desde la última prueba de restauración correcta por sistema crítico | > 35 días |
| Obsolescencia | Bases de datos a < 12 meses del fin de soporte / ya sin soporte | > 0 sin plan aprobado |
| Ransomware | % de backups críticos con copia inmutable aislada | < 100 % |
| Brecha de datos | Entornos no productivos con datos reales sin enmascarar | > 0 |
| Concentración de conocimiento | Áreas críticas con < 2 personas capaces de actuar en guardia | > 0 |
| Capacidad | Recursos con días hasta agotamiento < plazo de aprovisionamiento | > 0 |
| Parches | Vulnerabilidades críticas fuera de plazo | > 0 |
| Accesos | Cuentas privilegiadas sin revisión en el trimestre | > 0 |

Los KRI son **indicadores adelantados**: alertan del aumento de un riesgo antes de que se materialice, a diferencia de los indicadores de incidentes (retrospectivos).

---

## 5. Conceptos técnicos importantes

### 5.1 Riesgos de terceros y concentración

| Aspecto | Práctica |
|---|---|
| Evaluación de proveedores | Seguridad, certificaciones, resiliencia, ubicación de datos, subcontratistas |
| Contratos | SLA, notificación de incidentes, auditoría, salida y devolución de datos |
| Concentración | Dependencia de un único proveedor cloud, motor o persona; estrategias de salida (S62D3) |
| Supervisión continua | Revisiones periódicas, seguimiento de incidentes del proveedor |
| Normativa | DORA exige gestión específica del riesgo de terceros TIC (día 3) |

### 5.2 Deuda técnica como riesgo

- La deuda técnica (versiones antiguas, scripts manuales, configuraciones heredadas, documentación ausente) no es solo una ineficiencia: aumenta la **probabilidad** de incidentes y su **impacto**.
- Expresarla como riesgo con propietario, nivel y coste de tratamiento facilita que se priorice frente a nuevas funcionalidades.

### 5.3 Comunicación a la dirección

| Práctica | Ejemplo |
|---|---|
| Escenarios concretos, no jerga | "Si un ransomware cifra el servidor, hoy no podríamos recuperar los pedidos de las últimas 24 h porque los backups están en la misma red" |
| Impacto en el negocio | Horas sin servicio, ingresos, sanciones, clientes afectados |
| Opciones con coste y efecto | Mitigar (coste X, riesgo residual Y), aceptar (riesgo Z) |
| Tendencias | Mapa de calor del trimestre frente al anterior |
| Decisiones explícitas | "Necesitamos que acepten formalmente el riesgo o aprueben el presupuesto" |

### 5.4 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Registro de riesgos como documento estático | Riesgos desactualizados, decisiones sin base |
| Riesgos vagos ("seguridad", "rendimiento") | Imposibles de valorar y tratar |
| Propietario técnico en lugar de propietario de negocio | Nadie con autoridad decide |
| Sin apetito de riesgo definido | Todo es urgente o nada lo es |
| Puntuación sin justificar | Valoraciones arbitrarias |
| Aceptaciones indefinidas | Riesgo permanente sin control |
| Ignorar riesgos de baja probabilidad y alto impacto | Catástrofes no preparadas (pérdida de región, ransomware) |
| No vincular incidentes y hallazgos con el registro | Se repiten problemas conocidos |
| Valorar controles por su existencia y no por su eficacia | Riesgo residual subestimado (DR "existe" pero nunca se probó) |

---

## 6. Ejemplos ilustrativos

### 6.1 Entradas del registro de riesgos

| ID | Escenario | Inh. (P×I) | Controles existentes | Res. (P×I) | Propietario | Tratamiento | Objetivo |
|---|---|---|---|---|---|---|---|
| R-DB-01 | Ransomware con credenciales de administrador cifra producción y backups accesibles en la misma red → pérdida de datos de días | 3×5 Alto | Backups diarios en NAS de la misma red; antivirus | 3×5 Alto | Dir. Operaciones | Mitigar: copia inmutable aislada en otra cuenta (S51D4), PAM, MFA | 2×3 Medio (T2) |
| R-DB-02 | Oracle 12.2 de facturación sin parches de seguridad → explotación de vulnerabilidad conocida | 3×4 Alto | Red aislada, auditoría al SIEM | 2×4 Medio | Dir. Finanzas | Aceptar temporalmente (EXC-2026-014) y migrar en T3 2027 | 1×2 Bajo |
| R-DB-03 | Solo una persona sabe operar Data Guard Broker y FSFO → failover regional lento o erróneo | 3×4 Alto | Runbook parcial | 3×3 Medio | Resp. Plataforma | Mitigar: formación cruzada, simulacros trimestrales, runbook completo | 2×2 Bajo |
| R-DB-04 | Clave `integer` de `lineas_pedido` (61 %) se agota → fallo de inserciones | 2×4 Medio | Alerta de capacidad | 2×4 Medio | Resp. Producto Pedidos | Mitigar: migración a `bigint` con expandir/contraer (S71D1) | 1×1 Bajo |
| R-DB-05 | Uso de Diagnostics Pack sin licencia en 3 bases de datos → coste en auditoría de licencias | 4×3 Alto | Ninguno | 4×3 Alto | Dir. Compras / CIO | Mitigar: `CONTROL_MANAGEMENT_PACK_ACCESS = NONE` o licenciar (S71D4) | 1×3 Bajo |

**Qué representa:** riesgos formulados como escenarios concretos, con valoración inherente y residual, controles reales (valorados por su eficacia), propietario de negocio, tratamiento con plan y nivel objetivo; algunos proceden de incidentes, auditorías o capacidad.

### 6.2 Obtención de KRI de obsolescencia desde el inventario

```sql
-- Inventario de la flota (tabla mantenida por el proceso de inventario, S71D5)
SELECT motor, version_mayor, count(*) AS bases_de_datos,
       min(fin_soporte) AS fin_soporte,
       (min(fin_soporte) - current_date) AS dias_restantes,
       CASE WHEN min(fin_soporte) < current_date THEN 'SIN SOPORTE'
            WHEN min(fin_soporte) < current_date + 365 THEN 'RIESGO (< 12 meses)'
            ELSE 'OK' END AS estado
FROM   inventario.bases_de_datos b
JOIN   inventario.ciclo_vida_versiones v USING (motor, version_mayor)
WHERE  b.entorno = 'prod'
GROUP  BY motor, version_mayor
ORDER  BY fin_soporte;
```

**Qué representa:** un KRI calculado automáticamente cruzando el inventario con las fechas de fin de soporte (calendario de versiones de PostgreSQL —cinco años por versión mayor— y la política de soporte de Oracle); alimenta el riesgo de obsolescencia del registro.

### 6.3 Mapa de calor trimestral

```text
 Riesgos de la plataforma de bases de datos — T4 2026 (residuales)
            Impacto →   1       2       3              4                 5
 Prob. 5
 Prob. 4                               R-DB-05
 Prob. 3                               R-DB-03                           R-DB-01
 Prob. 2                                              R-DB-02, R-DB-04
 Prob. 1
 Cambios respecto a T3: R-DB-01 sube (incidentes de ransomware en el sector); R-DB-06 (DR sin probar) cerrado tras simulacro OK.
 Decisiones solicitadas: presupuesto para copia inmutable (R-DB-01); decisión licenciar/desactivar packs (R-DB-05).
```

**Qué representa:** la visión de conjunto para el comité de riesgos: dónde están los riesgos principales, cómo han evolucionado y qué decisiones se necesitan.

### 6.4 Formulario de aceptación de riesgo

```text
 ACEPTACIÓN DE RIESGO RA-2026-009
 Riesgo: R-DB-07 — Base de datos de informes internos sin réplica (instancia única)
 Escenario: fallo de la instancia → informes no disponibles hasta restaurar desde backup (RTO estimado 6 h, RPO 24 h)
 Valoración residual: probabilidad 2 × impacto 2 = BAJO
 Motivo de la aceptación: los informes no son críticos (SLO de disponibilidad 99 %); la réplica costaría 18 k€/año
 Controles compensatorios: backups diarios verificados; prueba de restauración trimestral; datos reconstruibles desde el DW
 Aprobado por: Responsable de Analítica (propietario) — dentro de su nivel de autoridad (riesgos bajos y medios)
 Vigencia: hasta 2027-12-31 o cambio de criticidad del servicio
```

**Qué representa:** aceptar un riesgo es una decisión legítima cuando es proporcional, está documentada, la toma quien tiene autoridad y se revisa; no todo riesgo debe mitigarse (S71D2: fiabilidad proporcional al impacto; S71D4: coste justificado).

### 6.5 Evaluación de eficacia de controles a partir de pruebas

```sql
-- Últimas pruebas de restauración y de failover por sistema crítico (tabla de resultados de pruebas, S52)
SELECT s.servicio, s.criticidad,
       max(p.fecha) FILTER (WHERE p.tipo = 'restauracion' AND p.resultado = 'OK') AS ultima_restauracion_ok,
       max(p.fecha) FILTER (WHERE p.tipo = 'failover'     AND p.resultado = 'OK') AS ultimo_failover_ok,
       bool_or(p.rto_medido_min > s.rto_objetivo_min) FILTER (WHERE p.fecha > current_date - 365) AS algun_rto_incumplido
FROM   inventario.servicios s
LEFT   JOIN pruebas.resultados p USING (servicio)
WHERE  s.criticidad = 'alta'
GROUP  BY s.servicio, s.criticidad
ORDER  BY ultima_restauracion_ok NULLS FIRST;
```

**Qué representa:** el riesgo residual depende de la **eficacia** de los controles, no de su existencia: un DR que nunca se probó o una restauración que incumple el RTO no reduce el riesgo como se supone; los resultados de las pruebas ajustan la valoración del registro.

---

## 7. Fuentes de información de riesgos en PostgreSQL y Oracle

| Riesgo | PostgreSQL | Oracle |
|---|---|---|
| Obsolescencia | `server_version`, calendario de versiones (5 años por versión mayor) | `V$VERSION`, política de soporte (Premier, Extended, Sustaining) |
| Parches | Versión menor frente a la última publicada | `DBA_REGISTRY_SQLPATCH` frente al último RU/CPU |
| Privilegios excesivos | `pg_roles` (superusuarios, `BYPASSRLS`) | `DBA_SYS_PRIVS`, Privilege Analysis |
| Configuración insegura | CIS Benchmark | DBSAT, Data Safe |
| Licencias | Licencias de extensiones | `DBA_FEATURE_USAGE_STATISTICS` |
| Capacidad | Edad de XID, secuencias, espacio | Espacio de tablespaces, FRA, secuencias |
| Recuperabilidad | Resultados de pruebas de restauración/failover | Ídem; `RESTORE VALIDATE`, pruebas de Data Guard |

---

## 8. Enfoque profesional DBA

- **Identificar riesgos técnicos** de forma continua (inventario, incidentes, auditorías, pruebas, capacidad, proveedores).
- **Formularlos como escenarios** concretos y valorarlos con escalas acordadas o cuantificación cuando aporte.
- **Valorar los controles por su eficacia**, demostrada con pruebas.
- **Proponer tratamientos** con coste y efecto; dejar la decisión al propietario de negocio.
- **Gestionar excepciones y aceptaciones** documentadas, con caducidad.
- **Definir y automatizar KRI** que alerten antes de la materialización.
- **Mantener vivo el registro** e integrarlo con incidentes, auditorías y cumplimiento.
- **Comunicar a la dirección** en términos de negocio, con decisiones explícitas.

---

## 9. Consideraciones técnicas

- **Las escalas cualitativas** son subjetivas: definirlas y aplicarlas de forma consistente.
- **La cuantificación** requiere estimaciones con rangos, no falsa precisión.
- **Transferir un riesgo** no elimina su impacto reputacional ni operativo.
- **El riesgo residual** depende de la eficacia real de los controles.
- **Los riesgos de baja probabilidad y alto impacto** requieren atención explícita.
- **La aceptación de riesgos** corresponde al propietario con autoridad suficiente.

---

## 10. Resumen conceptual

- **Riesgo**: efecto de la incertidumbre sobre los objetivos (probabilidad × impacto); **activo, amenaza, vulnerabilidad, control, residual, apetito, tolerancia, propietario**.
- **Proceso**: contexto → identificación → análisis → evaluación → tratamiento → seguimiento, con comunicación y registro.
- **Tratamiento**: mitigar, transferir, evitar, aceptar.
- **Métodos**: cualitativo (matriz de calor), semicuantitativo, cuantitativo (ALE, FAIR).
- **Registro de riesgos**, **excepciones** con caducidad, **KRI** adelantados, gobierno y niveles de aprobación.
- **Riesgos típicos** de bases de datos: pérdida de datos, ransomware, indisponibilidad, obsolescencia, brechas, concentración de conocimiento, proveedores, licencias, capacidad; **comunicación** en términos de negocio.

---

## 11. Referencias y documentación

- ISO 31000:2018 — *Gestión del riesgo. Directrices*
- ISO/IEC 27005:2022 — *Gestión de riesgos de seguridad de la información*
- [NIST SP 800-30 Rev. 1 — Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [FAIR Institute — Factor Analysis of Information Risk](https://www.fairinstitute.org/)
- Hubbard, D.; Seiersen, R. *How to Measure Anything in Cybersecurity Risk* (Wiley, 2.ª ed., 2023)
- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- Oracle. *Lifetime Support Policy: Oracle Technology Products* (documento de políticas en oracle.com)
- [Reglamento (UE) 2022/2554 — DORA (gestión del riesgo TIC)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
