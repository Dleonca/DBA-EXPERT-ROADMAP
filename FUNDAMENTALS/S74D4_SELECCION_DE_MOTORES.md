# Semana 74 · Día 4 — Proyecto final: Selección de motores

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** 4 de 5 de la semana de diseño (Requerimientos → Arquitectura → Dimensionamiento → **Selección de motores** → Diseño de seguridad)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Es la fase que responde directamente al enunciado del proyecto final: **justificar por qué se elige cada motor para diferentes necesidades**.
> **Aviso:** las cifras económicas son **ilustrativas** para el ejercicio; las licencias y precios reales deben validarse con los documentos vigentes del fabricante y con el área de compras (S71D4).

---

## 1. Objetivo de la fase

Elegir, para cada base de datos de la arquitectura (S74D2), el **motor, la versión y el modelo de despliegue** (autogestionado o servicio gestionado) mediante un proceso **explícito, ponderado y trazable** que considere la adecuación funcional, los requisitos de disponibilidad y rendimiento, las restricciones (certificaciones, licencias), el coste total a tres años, los riesgos y las capacidades del equipo. El resultado debe poder **defenderse** ante la dirección y ante el tribunal del proyecto (semana 78).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido mínimo |
|---|---|---|
| E4.1 | **Criterios de selección y pesos** | Criterios eliminatorios y ponderados, acordados antes de puntuar |
| E4.2 | **Alternativas por sistema** | Opciones consideradas (motor, versión, despliegue) |
| E4.3 | **Matrices de evaluación** | Puntuaciones justificadas por criterio |
| E4.4 | **Análisis de coste (TCO a 3 años)** | Licencias, soporte, infraestructura, personas, migración |
| E4.5 | **Análisis de riesgos de la elección** | Riesgos de cada opción elegida y mitigaciones |
| E4.6 | **Decisiones (ADR) por sistema** | Motor, versión, despliegue y justificación |
| E4.7 | **Principios de uso de cada motor** | Cuándo usar PostgreSQL y cuándo Oracle en la organización (guía para futuros sistemas) |
| E4.8 | **Actualización de la trazabilidad** | Requerimientos ↔ capacidades del motor elegido |

---

## 3. Método paso a paso

### Paso 1 — Definir criterios antes de mirar las opciones

| Tipo | Criterio | Ejemplos |
|---|---|---|
| **Eliminatorio** | Certificación del fabricante del paquete | ERP y TAR (RS-01) |
| Eliminatorio | Capacidades obligatorias | RPO 0 zonal, replicación entre regiones, auditoría, cifrado |
| **Ponderado** | Adecuación funcional | JSONB, texto completo, particionado, PL/SQL existente |
| Ponderado | Disponibilidad y recuperación | Patrones de S74D2 (quórum, standby regional, failover automático) |
| Ponderado | Rendimiento y escalabilidad | Carga del pico de diseño (S74D3) |
| Ponderado | Coste total a 3 años | Licencias, soporte, infraestructura, operación (S71D4) |
| Ponderado | Riesgo de licencias y dependencia | Auditorías, reglas de la nube, estrategia de salida (DORA) |
| Ponderado | Capacidades del equipo | Experiencia, formación, contratación |
| Ponderado | Operabilidad y automatización | Herramientas, IaC, monitorización, ecosistema |
| Ponderado | Seguridad y cumplimiento | Controles nativos (S72) |
| Ponderado | Esfuerzo y riesgo de migración | Desde la situación actual (S73) |

Los pesos se acuerdan con arquitectura, negocio y finanzas **antes** de puntuar, para evitar ajustar los pesos a una preferencia previa.

### Paso 2 — Enumerar alternativas realistas

Para cada sistema, 2–4 alternativas: motores (PostgreSQL, Oracle; otras si aportan algo diferencial), versiones y modelos de despliegue (autogestionado en máquinas virtuales, en Kubernetes con operador, servicio gestionado, en CPD propio).

### Paso 3 — Puntuar con evidencias

Escala 1–5 por criterio con una **justificación** por celda (referencias a requerimientos, pruebas de concepto, documentación, experiencia). Una prueba de concepto corta es la mejor evidencia para los criterios dudosos.

### Paso 4 — Calcular el TCO

A tres años, mismas condiciones de servicio para todas las alternativas: licencias y soporte, infraestructura, almacenamiento y backups, red, personal, formación, migración (S71D4).

### Paso 5 — Analizar sensibilidad y riesgos

- ¿Cambia la decisión si se modifican los pesos razonablemente (±20 %)?
- ¿Qué riesgos introduce la opción ganadora y cómo se mitigan?

### Paso 6 — Decidir y documentar

ADR por sistema o grupo de sistemas; principios generales de uso de cada motor para la organización.

---

## 4. Plantillas

### 4.1 Matriz de evaluación

| Criterio | Peso | Opción A | Justificación A | Opción B | Justificación B |
|---|---|---|---|---|---|
| Eliminatorios | — | Cumple / No | | Cumple / No | |
| Criterio 1 | % | 1–5 | | 1–5 | |
| ... | | | | | |
| **Total ponderado** | 100 % | | | | |

### 4.2 ADR de selección

```markdown
# ADR-SEL-NN: Motor para [sistema]
## Contexto (requerimientos, restricciones, dimensionamiento)
## Alternativas y resultado de la evaluación (matriz resumida)
## Decisión (motor, versión, despliegue)
## Justificación (3–5 razones principales)
## Consecuencias, riesgos y mitigaciones
## Condiciones de revisión (cuándo reevaluar)
```

---

## 5. Ejemplo resuelto: selección de motores en Grupo Veltara

### 5.1 Criterios y pesos acordados (E4.1)

| Criterio | Peso |
|---|---|
| Adecuación funcional | 20 % |
| Disponibilidad y recuperación (patrones de S74D2) | 15 % |
| Rendimiento y escalabilidad | 10 % |
| Coste total a 3 años | 20 % |
| Riesgo de licencias y dependencia | 10 % |
| Capacidades del equipo | 10 % |
| Operabilidad y automatización | 5 % |
| Seguridad y cumplimiento | 5 % |
| Esfuerzo y riesgo de migración | 5 % |

Eliminatorios: certificación del fabricante (paquetes), RPO/RTO alcanzables con la topología de S74D2, controles de seguridad obligatorios (S74D1 §6.5).

### 5.2 Sistemas condicionados por certificación: ERP y TAR

| Sistema | Resultado del criterio eliminatorio | Decisión |
|---|---|---|
| ERP | El fabricante certifica solo Oracle Database | **Oracle Database 19c EE** (actual), en CPD, Data Guard; evaluar 23ai cuando el fabricante la certifique |
| TAR | El fabricante certifica Oracle 19c y 23ai | **Oracle Database 19c EE** en CPD con Data Guard SYNC (Maximum Availability) y Fast-Start Failover; **actualización a 23ai planificada en el año 2** (versión de soporte a largo plazo con capacidades adicionales), tras certificación del paquete en la versión concreta y pruebas |

Para estos sistemas no hay elección de motor: la evaluación se limita a versión, despliegue y opciones (por ejemplo, Active Data Guard o Far Sync se descartan por coste: el RPO 0 ante pérdida de CPD se consigue con SYNC directo a CPD2, a 25 km, con impacto de latencia aceptable, S68D3).

### 5.3 Dominios que sustituyen a VELCORE: pedidos, clientes e inventario

Alternativas:

- **A.** PostgreSQL 18 autogestionado en máquinas virtuales de la nube con Patroni (quórum síncrono, standby cluster regional).
- **B.** PostgreSQL 18 como servicio gestionado del proveedor cloud (despliegue multizona y réplicas entre regiones).
- **C.** Oracle Database 19c/23ai EE en máquinas virtuales de la nube (actualización de VELCORE, reutilizando el código PL/SQL).
- **D.** Base de datos SQL distribuida con consenso (compatible con PostgreSQL).

| Criterio (peso) | A. PG autogestionado | B. PG gestionado | C. Oracle en la nube | D. SQL distribuido |
|---|---|---|---|---|
| Funcional (20 %) | 4 — modelo relacional y extensiones necesarias (pgaudit, pg_partman, pg_trgm) | 4 — ídem, extensiones según la lista del proveedor | 5 — máxima compatibilidad con el código actual | 3 — compatibilidad parcial con PostgreSQL; diferencias de comportamiento |
| Disponibilidad (15 %) | 5 — quórum ANY 1, failover con consenso, standby cluster entre regiones bajo control propio (S68D4) | 4 — multizona y réplicas entre regiones gestionadas; menos control sobre quórum y procedimientos | 4 — Data Guard entre zonas; sin FSFO entre regiones sin observador adicional; RAC no disponible en la mayoría de nubes públicas | 5 — RPO 0 y failover automático nativos |
| Rendimiento (10 %) | 4 — suficiente con escalado vertical (S74D3: 48 vCPU para pedidos-eu) | 4 — ídem | 4 — ídem | 3 — latencia de escritura de consenso; ventaja solo con más escala |
| Coste 3 años (20 %) | 4 — sin licencias; soporte opcional; operación propia | 3 — prima del servicio gestionado sobre ~740 vCPU | 1 — licencias EE para ~740 vCPU con las reglas de la nube (equivalencias vCPU/licencia) + opciones | 2 — licencias o suscripción del producto |
| Licencias y dependencia (10 %) | 5 — portable entre nubes y CPD (estrategia de salida, DORA) | 3 — dependencia del proveedor | 1 — riesgo de auditoría, reglas de nube | 2 — dependencia de un producto específico |
| Equipo (10 %) | 3 — 2 DBA con experiencia + formación y 1 incorporación (RS-04) | 4 — menor carga operativa | 5 — experiencia actual del equipo | 1 — tecnología nueva para todos |
| Operabilidad (5 %) | 3 — más trabajo propio (IaC, Patroni, backups) | 5 — parches, backups y failover gestionados | 3 — operación conocida, pero en nube sin servicios gestionados | 3 |
| Seguridad (5 %) | 4 — pgaudit, TLS, RLS; cifrado de volumen/KMS | 4 — ídem + integración IAM | 5 — Unified Auditing, TDE (con licencia Advanced Security) | 3 |
| Migración (5 %) | 2 — Oracle → PostgreSQL (código PL/SQL, semántica, S73D1) | 2 — ídem | 4 — actualización homogénea | 2 |
| **Total ponderado** | **3,95** | 3,65 | 3,40 | 2,75 |

Cálculo de A: 0,20×4 + 0,15×5 + 0,10×4 + 0,20×4 + 0,10×5 + 0,10×3 + 0,05×3 + 0,05×4 + 0,05×2 = 3,95.

Sensibilidad: con la operabilidad y el equipo al doble de peso (10 % y 20 %, restando 15 puntos al coste), **A y B empatan (3,85)**; el desempate se resuelve por los criterios con más peso en los requerimientos: control del quórum y de los procedimientos de failover regional (S74D2) y portabilidad (estrategia de salida). **C** solo empata con A (4,0) si el coste baja al 5 % y la adecuación funcional sube al 35 %, lo que contradice M4. La decisión es sensible a la capacidad operativa del equipo: de ahí la condición de revisión.

**Decisión**: **PostgreSQL 18 autogestionado con Patroni** en máquinas virtuales de la nube (UE-1, MX-1, DR en UE-2). Condición de revisión: si la carga operativa supera la capacidad del equipo tras el primer año, reevaluar B para las bases de datos menos críticas.

### 5.4 Catálogo, fidelización e ingesta TPV

| Sistema | Necesidad diferencial | Evaluación resumida | Decisión |
|---|---|---|---|
| CAT | Atributos variables (RF-CAT-01), búsqueda con acentos y errores (RF-CAT-02), réplicas de lectura en otra región | PostgreSQL: **JSONB + índices GIN, texto completo con `unaccent` y `pg_trgm`** (S69D1–D2) cubren los requisitos sin un motor de búsqueda externo; Oracle: JSON y Oracle Text también los cubren, pero con licencias en la nube; motor de búsqueda dedicado: mejor relevancia pero otro sistema que operar y sincronizar | **PostgreSQL 18** (Patroni + réplicas de lectura en MX-1); reevaluar un motor de búsqueda dedicado si la relevancia o las facetas lo exigen |
| FID | Escrituras pequeñas y frecuentes, saldo consistente | PostgreSQL cubre el patrón transaccional | **PostgreSQL 18** |
| TPV | Buffer de entrada con alta tasa de inserción y retención corta | PostgreSQL con particionado diario y `pg_partman` (S67D4); alternativa: solo plataforma de eventos (sin base de datos) — se descarta porque se necesitan consultas operativas sobre los tickets recientes | **PostgreSQL 18** |

### 5.5 Data warehouse

Alternativas:

- **A.** Oracle Database 19c EE (actualización in situ desde 12.2 con AutoUpgrade, S64D4), reutilizando licencias y Partitioning.
- **B.** PostgreSQL 18 con particionado declarativo y extensiones analíticas en CPD o nube.
- **C.** Servicio analítico en la nube (almacén de datos gestionado / *lakehouse*).

| Criterio (peso) | A. Oracle 19c | B. PostgreSQL | C. Servicio analítico cloud |
|---|---|---|---|
| Funcional (20 %) | 5 — paralelismo, particionado, compresión, vistas materializadas con reescritura | 3 — particionado y paralelismo adecuados; menos capacidades analíticas avanzadas a 26 TB | 5 — almacenamiento columnar, escalado elástico |
| Disponibilidad (15 %) | 4 — RMAN; standby opcional | 4 | 5 |
| Rendimiento (10 %) | 4 | 3 — requiere diseño cuidadoso y pruebas a 26 TB | 5 |
| Coste 3 años (20 %) | 3 — licencias existentes; soporte anual (~16 licencias EE + Partitioning) | 4 — sin licencias; hardware/infraestructura | 3 — consumo variable; transferencia de datos desde CPD |
| Licencias y dependencia (10 %) | 2 | 5 | 2 |
| Equipo (10 %) | 5 | 3 | 2 |
| Operabilidad (5 %) | 4 | 3 | 5 |
| Seguridad (5 %) | 5 | 4 | 4 |
| Migración (5 %) | **5 — homogénea, urgente por fin de soporte (M1)** | 2 — migración heterogénea de 14–26 TB y de los procesos ETL | 2 — nueva plataforma y procesos |
| **Total ponderado** | **4,00** | 3,55 | 3,80 |

**Decisión**: **Oracle 19c a corto plazo** (actualización en el año 1 para salir de 12.2) y **evaluación en el año 2 de la migración del DW** a una plataforma de menor coste de licencias (B o C) mediante una prueba de concepto con datos reales. Esta decisión es clave para M4 (ver §5.7).

### 5.6 Modelo de despliegue y versiones (resumen)

| Sistema | Motor y versión | Despliegue | HA / DR |
|---|---|---|---|
| PED, CLI, INV, FID, TPV (UE y LATAM) | PostgreSQL 18 | Autogestionado en VM de la nube; Patroni + DCS de consenso; poolers | Quórum síncrono 3 zonas; standby cluster en UE-2 |
| CAT | PostgreSQL 18 | Ídem | Ídem + réplicas de lectura en MX-1 |
| ERP | Oracle 19c EE | CPD1/CPD2 | Data Guard (async) |
| TAR | Oracle 19c EE → 23ai (año 2) | CPD1/CPD2 + Barcelona | Data Guard SYNC (CPD2) + async (Barcelona), FSFO |
| DWH | Oracle 19c EE (desde 12.2) → reevaluación año 2 | CPD1 | RMAN + copias inmutables (standby si las pruebas de restauración no cumplen el RTO, S74D3) |

Criterio de versión de PostgreSQL: la versión mayor estable más reciente con al menos una versión menor publicada al comenzar la implementación, dentro de su ventana de soporte de cinco años; todas las bases de datos PostgreSQL en la misma versión mayor.

### 5.7 Coste total a tres años (E4.4, ilustrativo)

Supuestos ilustrativos: soporte anual de una licencia de procesador Oracle EE ≈ 10 k€; opciones y packs proporcionales; factor de núcleo 0,5 para los procesadores x86 de los servidores actuales; precios de nube de lista sin descuentos de compromiso.

| Partida (anual, régimen estable) | Situación actual | Diseño propuesto (años 1–2) | Diseño con DW migrado (año 3) |
|---|---|---|---|
| Soporte Oracle EE — ERP (2 × 24 núcleos → 24 licencias) | 240 k€ | 240 k€ | 240 k€ |
| Soporte Oracle EE — TAR (2 × 32 núcleos → 32 licencias) | 320 k€ | 320 k€ | 320 k€ |
| TAR standby Barcelona (16 núcleos → 8 licencias **reasignadas** desde VELCORE) | — | 80 k€ | 80 k€ |
| Soporte Oracle EE — VELCORE (2 × 16 núcleos → 16 licencias) | 160 k€ | 0 (retirada; 8 licencias reasignadas, soporte de las otras 8 cancelado) | 0 |
| Soporte Oracle EE + Partitioning — DWH (16 + 16) | 200 k€ | 200 k€ | 0 |
| Packs de gestión (Diagnostics/Tuning) en ERP y TAR | 155 k€ | 180 k€ (incluye standby de Barcelona) | 180 k€ |
| Soporte comercial de PostgreSQL (opcional, para la plataforma crítica) | — | 90 k€ | 110 k€ |
| **Total licencias y soporte de bases de datos** | **1 075 k€** | **1 110 k€ (+3 %)** | **930 k€ (−13 %)** |

**Ajuste derivado del diseño de seguridad (S74D5):** el cifrado TDE exigido para TAR requiere la opción **Advanced Security** en sus 40 licencias de procesador (32 de CPD1/CPD2 + 8 de Barcelona), ≈ 130 k€/año ilustrativos. Con ella, los totales pasan a **≈ 1 240 k€ (+15 %)** en los años 1–2 y **≈ 1 060 k€ (−1 %)** en el año 3. Es un coste de cumplimiento (PCI DSS, DORA) que no puede eliminarse y que refuerza las conclusiones siguientes.

Lectura honesta del análisis (para la defensa):

- La sustitución de VELCORE por PostgreSQL **ahorra licencias**, pero el nuevo DR regional de TAR (exigido por DORA) y el soporte de PostgreSQL lo compensan en los años 1–2.
- El objetivo M4 (−25 %) **no se alcanza** solo con estas decisiones: requiere además migrar el DW (−200 k€) **y** varias de estas medidas: renegociar el soporte de los packs (uso real revisado con `DBA_FEATURE_USAGE_STATISTICS`, S71D4), prescindir del soporte comercial de PostgreSQL cuando el equipo madure, o reducir núcleos licenciados de ERP/TAR con servidores de mayor rendimiento por núcleo (S71D4).
- La cancelación parcial del soporte de licencias Oracle está sujeta a las políticas contractuales del fabricante (posible recálculo del soporte restante): validar con compras **antes** de comprometer el ahorro.
- El coste de infraestructura en la nube (~740 vCPU, almacenamiento, transferencia) es una partida nueva que se compara con la amortización de los servidores de VELCORE y del CPD liberado; se presenta por separado en el caso de negocio.

### 5.8 Riesgos de la elección (E4.5)

| Riesgo | Mitigación |
|---|---|
| Experiencia limitada en PostgreSQL en producción (RI-02) | Formación del equipo, incorporación de un DBA PostgreSQL, soporte comercial los dos primeros años, runbooks y simulacros (S77) |
| Migración de VELCORE más costosa (RI-01) | Evaluación con Ora2Pg y prueba de concepto de los módulos más complejos antes de comprometer fechas (S73D1); migración por dominios |
| Carga operativa de la plataforma autogestionada | Automatización completa (IaC, Ansible, Patroni), estándares únicos; reevaluar el servicio gestionado al año |
| Ahorro de licencias no materializado | Validación contractual previa; seguimiento trimestral del caso de negocio |
| DW en Oracle con licencias caras a largo plazo | Prueba de concepto de migración en el año 2 con criterios de éxito definidos |
| Dependencia de extensiones de terceros | Solo extensiones del catálogo aprobado (S69D3) disponibles también en otras plataformas |

### 5.9 Principios de uso de cada motor en Grupo Veltara (E4.7)

| Usar **Oracle Database** cuando... | Usar **PostgreSQL** cuando... |
|---|---|
| Un paquete de software solo está certificado en Oracle (ERP, TAR) | El sistema es de desarrollo propio o el fabricante certifica PostgreSQL |
| Se necesitan capacidades sin equivalente práctico en el ecosistema PostgreSQL para ese caso (por ejemplo, RAC para escalado activo–activo de escritura sobre almacenamiento compartido, Database Vault, Active Data Guard con requisitos concretos) y su coste está justificado | Los requisitos se cubren con el núcleo y extensiones aprobadas (JSONB, texto completo, particionado, replicación lógica, RLS) |
| Ya existen licencias amortizadas y la migración no aporta valor suficiente frente a su riesgo | El coste de licencias o el riesgo de licenciamiento en la nube es determinante |
| El equipo y los procesos operativos del sistema dependen de herramientas Oracle (RMAN, Data Guard, AWR) y el sistema es crítico y estable | Se necesita portabilidad entre nubes y CPD (estrategia de salida) o despliegue en muchas regiones |
| — | Se prevén muchas instancias (plataforma interna, DBaaS) donde el coste por instancia es decisivo |

Estos principios no son dogmas: cada nuevo sistema pasa por la matriz de evaluación con los mismos criterios.

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Criterios y pesos previos | Acordados y registrados antes de puntuar |
| Alternativas reales | Al menos dos alternativas viables por sistema (salvo eliminatorios) |
| Justificación por celda | Cada puntuación con argumento o evidencia |
| TCO completo y honesto | Mismas condiciones de servicio, incluidos personal y migración; limitaciones explícitas |
| Sensibilidad | Comprobada la robustez frente a cambios razonables de pesos |
| Riesgos | Riesgos de la opción elegida con mitigaciones |
| Coherencia | Decisiones compatibles con requerimientos, arquitectura y dimensionamiento |
| Defendible | ADR claros con condiciones de revisión |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Elegir por preferencia personal y ajustar la matriz después | Decisión no defendible |
| Ignorar las certificaciones de los paquetes | Sistema sin soporte del fabricante |
| Comparar solo el precio de licencias | TCO incompleto (personas, migración, operación) |
| Suponer que "PostgreSQL es gratis" | Infravalorar formación, soporte y operación |
| Suponer que las licencias Oracle se trasladan igual a la nube | Incumplimiento o sobrecoste (S71D4) |
| Prometer ahorros sin validación contractual | Caso de negocio fallido |
| No prever condiciones de revisión | Decisiones que no se revisan aunque cambie el contexto |
| Usar demasiadas tecnologías distintas | Complejidad operativa para un equipo pequeño |

---

## 8. Conexión con las siguientes fases

| Fase | Qué toma de esta |
|---|---|
| S74D5 Diseño de seguridad | Controles disponibles en cada motor y licencias (TDE, Database Vault, pgaudit) |
| S75D1–D2 PostgreSQL y Oracle en producción | Versiones, despliegue, configuración base |
| S75D3 Usuarios y datos | Migración de VELCORE (Oracle → PostgreSQL) y actualización del DW |
| S76 | HA específica de cada motor (Patroni, Data Guard) |
| S78D4–D5 | Defensa de las decisiones de diseño |

---

## 9. Referencias del curso y documentación

- Comparación de motores en producción: S26D1 · Costes y licencias: S71D4
- JSONB, texto completo, extensiones: S69D1–D3 · Particionado y sharding: S67D4–D5
- Migraciones críticas y heterogéneas: S73D1–D2 · Data warehouse: S66D3
- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- [Oracle Database Licensing Information User Manual 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- Oracle. *Lifetime Support Policy: Oracle Technology Products* y *Licensing Oracle Software in the Cloud Computing Environment* (documentos vigentes en oracle.com)
- [Patroni — documentación](https://patroni.readthedocs.io/)
