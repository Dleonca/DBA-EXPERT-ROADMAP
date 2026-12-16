# Semana 78 · Día 4 — Evaluación final: Diseño de arquitectura (guía de preparación)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** **guía de preparación** para la evaluación de diseño de arquitectura de bases de datos a partir de un caso. Reúne el método, los marcos de decisión, el catálogo de patrones con referencias a las semanas, la forma de presentar un diseño y los criterios de valoración. No contiene casos para resolver ni preguntas; el caso Grupo Veltara (S74) se usa como referencia de un diseño completo.

---

## 1. Qué se evalúa

La capacidad de **diseñar una arquitectura de datos completa y justificada** a partir de requisitos de negocio, en un tiempo limitado:

| Dimensión | Qué se espera demostrar |
|---|---|
| Análisis | Extraer requisitos funcionales y no funcionales, supuestos y restricciones del caso |
| Patrones | Elegir patrones de datos, disponibilidad, distribución e integración adecuados |
| Motores | Justificar PostgreSQL, Oracle (u otra opción) por sistema con criterios explícitos |
| Cuantificación | Dimensionar de forma razonada; verificar RPO/RTO y latencias |
| Seguridad y cumplimiento | Incorporar controles proporcionales a los datos y a las normas |
| Operación y coste | Considerar operabilidad, equipo, licencias y TCO |
| Comunicación | Presentar con claridad: diagramas, decisiones, compromisos y riesgos |

---

## 2. Criterios de valoración

| Nivel | Descripción |
|---|---|
| **Insuficiente** | Diseño centrado en la tecnología sin relación con los requisitos; puntos únicos de fallo; sin cifras |
| **Suficiente** | Cubre los requisitos principales con patrones correctos; justificación básica |
| **Notable** | Requisitos trazados a decisiones; resiliencia verificada por escenario; dimensionamiento razonado; seguridad incluida |
| **Excelente** | Además, analiza alternativas y compromisos (CAP/PACELC, coste, latencia), identifica riesgos y supuestos, y propone cómo validar el diseño |

---

## 3. Método para diseñar bajo tiempo limitado

```text
 1. Leer el caso y extraer (10 %)    sistemas, datos, usuarios y ubicación, volúmenes y picos, SLO/RPO/RTO, normas, restricciones
 2. Aclarar supuestos (5 %)          explicitar lo que falta (y por qué se supone así)
 3. Patrones (25 %)                  propiedad de los datos, HA por escenario (nodo/zona/región/lógico), distribución, integración
 4. Motores y despliegue (15 %)      criterios eliminatorios y ponderados por sistema
 5. Cuantificar (15 %)               dimensionamiento de orden de magnitud; RPO/RTO esperados frente a requeridos; latencias
 6. Seguridad y operación (15 %)     clasificación, controles clave, backups, monitorización, automatización
 7. Riesgos y validación (10 %)      riesgos principales, supuestos críticos y cómo se probarán
 8. Presentar (5 %)                  diagrama, tabla de decisiones, matriz de resiliencia, riesgos
```

Los porcentajes orientan el reparto del tiempo; lo esencial es no pasar al motor antes de tener claros los requisitos y los patrones (S74D2 §7).

---

## 4. Marcos de decisión que conviene dominar

| Marco | Uso en el diseño | Semanas |
|---|---|---|
| SLI/SLO/SLA, presupuesto de errores, nueves | Traducir el negocio en objetivos medibles | S67D3, S71D2 |
| RPO y RTO por escenario | Elegir replicación, backups y DR | S51D1, S74D1 |
| Disponibilidad compuesta (serie/paralelo) | Verificar que los componentes sostienen el objetivo | S67D3, S71D2 §6.4 |
| CAP y PACELC | Explicar qué se sacrifica ante particiones y en funcionamiento normal | S67D3 |
| Modelos de consistencia y garantías de sesión | Decidir lecturas en réplicas | S67D2 |
| Quórum (2f+1, intersección) y consenso | Diseñar failover seguro y durabilidad | S68D4–D5 |
| Latencia (1 ms/100 km, viajes de ida y vuelta) | Ubicar aplicaciones, primarios y réplicas | S68D3 |
| Ley de Little, colas, leyes operacionales | Dimensionar con margen | S39D1 |
| TCO y licencias | Comparar alternativas | S71D4, S74D4 |
| Gestión de riesgos | Priorizar y documentar riesgos residuales | S72D5 |

---

## 5. Catálogo de patrones (con referencias)

### 5.1 Disponibilidad y recuperación

| Necesidad | Patrón | Semanas |
|---|---|---|
| RPO 0 ante fallo de nodo/zona | Líder único + réplicas síncronas por quórum en zonas distintas; failover con consenso (Patroni + DCS) o FSFO | S46, S48, S68D4, S76 |
| RPO 0 ante pérdida de sitio cercano | SYNC a un sitio a < ~100 km (Data Guard Max Availability, réplica síncrona) | S68D1, S68D3 |
| DR regional | Standby asíncrona en otra región (standby cluster, Data Guard ASYNC); failover manual o con árbitro en tercera región | S50D5, S68D1–D2 |
| Escalado de lecturas | Réplicas de lectura con consistencia eventual o lecturas condicionadas por LSN | S67D2 |
| Escalado activo–activo con almacenamiento compartido | Oracle RAC (+ Data Guard para el sitio) | S49 |
| Errores lógicos y ransomware | Backups con PITR, copias inmutables en cuenta/sitio separado, réplica retrasada | S41, S43, S51D4 |

### 5.2 Distribución de datos

| Necesidad | Patrón | Semanas |
|---|---|---|
| Tablas muy grandes con ciclo de vida | Particionado por rango con retención | S67D4 |
| Escalado de escrituras más allá de un servidor | Sharding por clave (Citus, sharding en la aplicación, Globally Distributed Database) | S67D5 |
| Usuarios en varias regiones con residencia de datos | Propiedad regional (*home region*) de los datos | S68D2 |
| Datos globales de lectura | Maestro único + réplicas de lectura por región | S68D2 |
| Escrituras globales con RPO 0 | Consenso multirregión (latencia de escritura alta) | S68D2, S68D5 |

### 5.3 Modelado y capacidades

| Necesidad | Patrón | Semanas |
|---|---|---|
| OLTP intensivo | Esquema normalizado, transacciones cortas, índices mínimos necesarios, pooling | S66D1 |
| Analítica | DW con modelo dimensional, cargas incrementales, separado del OLTP | S66D2–D5 |
| Atributos variables | JSONB/JSON con índices adecuados (modelo híbrido) | S69D1 |
| Búsqueda de texto | Texto completo en la base de datos o motor de búsqueda dedicado según requisitos | S69D2 |
| Acceso a otros sistemas | FDW/database links para integración puntual; CDC para datos muy consultados | S69D4–D5 |

### 5.4 Integración

| Necesidad | Patrón | Semanas |
|---|---|---|
| Desacoplar dominios | Eventos asíncronos; una base de datos propietaria por dominio | S74D2 |
| Alimentar DW/búsqueda | CDC desde el log + carga idempotente | S66D3, S73D2 |
| Transacciones entre sistemas | Sagas con compensación en lugar de 2PC entre dominios | S67D1 |
| Integraciones diarias | Lotes con conciliación | S74D2 |

---

## 6. Elección de motor: argumentos que se esperan

| Argumento | Ejemplo |
|---|---|
| Eliminatorio | Paquete certificado solo en Oracle; capacidad imprescindible no disponible |
| Funcional | Extensiones necesarias (PostGIS, pgvector, JSONB) frente a opciones de Oracle (RAC, Database Vault) |
| Disponibilidad | Patrones requeridos y su soporte (quórum con Patroni, FSFO de Data Guard) |
| Coste | Licencias por núcleo y opciones; reglas de licencias en la nube; soporte comercial de PostgreSQL |
| Riesgo y dependencia | Portabilidad, auditorías de licencias, estrategia de salida |
| Equipo | Experiencia, formación, contratación |
| Migración | Coste y riesgo de cambiar desde la situación actual |

Referencia completa: matriz ponderada, sensibilidad y principios de uso de cada motor en S74D4 (§5.3–§5.9).

---

## 7. Cómo presentar el diseño

| Elemento | Contenido mínimo |
|---|---|
| Diagrama de contexto y de despliegue | Sistemas, ubicaciones (regiones/zonas/CPD), flujos, componentes auxiliares (DCS, poolers, observadores) |
| Tabla de decisiones | Sistema → motor → patrón → justificación en una línea |
| Matriz de resiliencia | Sistema × escenario (nodo, zona/CPD, región, lógico) → mecanismo, RPO y RTO esperados frente a requeridos |
| Dimensionamiento | Órdenes de magnitud y supuestos |
| Seguridad | Clasificación de datos y controles clave |
| Operación | Backups, monitorización, automatización |
| Riesgos y supuestos | Los 3–5 principales con mitigación y validación prevista |

Referencia de un diseño completo: S74D1–S74D6 (requerimientos, arquitectura, dimensionamiento, selección, seguridad y diseño técnico de Grupo Veltara).

---

## 8. Errores frecuentes en el diseño

| Error | Consecuencia |
|---|---|
| Empezar por la tecnología | Diseño que no responde a los requisitos |
| "99,99 % para todo" | Sobrecoste y complejidad injustificados |
| Ignorar la latencia entre regiones | Requisitos de respuesta imposibles (S68D3) |
| Failover regional automático sin árbitro | Riesgo de split-brain |
| Olvidar componentes auxiliares | Puntos únicos de fallo (balanceador, DCS, pooler) |
| Confundir réplica y backup | Sin protección frente a errores lógicos y ransomware |
| No cuantificar | Diseño inverificable |
| No presentar alternativas ni compromisos | Decisiones que parecen arbitrarias |
| Ignorar licencias y cumplimiento | Diseño inviable o con riesgos legales |

---

## 9. Plan de repaso sugerido

| Día | Contenido |
|---|---|
| 1 | Marcos: SLO, RPO/RTO, disponibilidad compuesta, CAP/PACELC, consistencia (S51D1, S67, S71D2) |
| 2 | Distribución y multirregión: particionado, sharding, home region, latencia, quórum, consenso (S67D4–D5, S68) |
| 3 | HA de cada motor y DR (S46–S51) |
| 4 | Modelado, capacidades avanzadas, integración, migraciones (S66, S69, S73) |
| 5 | Caso completo de referencia: releer S74D1–S74D6 y reconstruir sus decisiones principales a partir de los requisitos |

---

## 10. Referencias

- Diseño del proyecto: S74D1–S74D6 · Sistemas distribuidos: S67 · Replicación geográfica y multirregión: S68
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly)
- [The C4 model](https://c4model.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Oracle Maximum Availability Architecture](https://www.oracle.com/database/technologies/high-availability/maa.html)
