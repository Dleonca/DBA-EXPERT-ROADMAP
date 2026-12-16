# Semana 74 · Día 6 — Proyecto final: Diseño técnico (hito de integración)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** guía del **hito de integración de la semana 74**. No introduce teoría nueva: consolida los cinco entregables de la semana (S74D1 Requerimientos, S74D2 Arquitectura, S74D3 Dimensionamiento, S74D4 Selección de motores, S74D5 Diseño de seguridad) en un **documento de diseño técnico** revisado y aprobado, que es la entrada de la implementación (semana 75).
> **Caso:** Grupo Veltara (empresa ficticia, S74D1).

---

## 1. Objetivo del hito

Obtener un **documento de diseño técnico (DDT)** único, coherente y aprobado que:

- reúna las decisiones de las cinco fases sin contradicciones;
- añada los **estándares técnicos** necesarios para implementar de forma homogénea (versiones, configuración base, nomenclatura, extensiones, entornos);
- defina el **plan de implantación** y la **estrategia de pruebas** que se ejecutarán en las semanas 75–77;
- deje registradas las **cuestiones abiertas** y los **riesgos** con responsables;
- supere una **revisión formal de diseño** con decisión de ir/no ir a la implementación.

---

## 2. Entregables del hito

| ID | Entregable | Contenido |
|---|---|---|
| E6.1 | **Documento de diseño técnico (DDT)** | Estructura de §4, consolidando E1–E5 |
| E6.2 | **Informe de coherencia entre fases** | Resultado de las comprobaciones cruzadas de §3.2 y correcciones aplicadas |
| E6.3 | **Estándares técnicos de la plataforma** | Versiones, configuración base, nomenclatura, extensiones, entornos |
| E6.4 | **Plan de implantación** | Oleadas, dependencias, hitos y ventanas (incluida la migración de VELCORE y la actualización del DW) |
| E6.5 | **Estrategia de pruebas** | Qué se probará en S77 y con qué criterios, a partir de la trazabilidad |
| E6.6 | **Registro de cuestiones abiertas y riesgos** | Con responsable y fecha |
| E6.7 | **Acta de revisión de diseño** | Revisores, observaciones, decisión de ir/no ir y condiciones |

---

## 3. Método

### 3.1 Pasos

```text
 1. Reunir los entregables E1–E5 en su última versión
 2. Comprobar la coherencia entre fases (§3.2) y corregir en la fase de origen
 3. Completar los estándares técnicos que la implementación necesita (§4, sección 9)
 4. Redactar el plan de implantación y la estrategia de pruebas
 5. Consolidar cuestiones abiertas y riesgos
 6. Revisión de diseño con los revisores (§3.3); incorporar observaciones
 7. Aprobación (acta) y congelación de la versión 1.0 del DDT; cambios posteriores mediante control de cambios
```

### 3.2 Comprobaciones de coherencia entre fases

| Comprobación | Fases | Pregunta |
|---|---|---|
| Cobertura de sistemas | D1 ↔ D2 ↔ D3 ↔ D4 ↔ D5 | ¿Todos los sistemas del catálogo aparecen en la arquitectura, el dimensionamiento, la selección y la seguridad? |
| Resiliencia | D1 ↔ D2 ↔ D3 | ¿Los RPO/RTO de la matriz de resiliencia cumplen los requeridos? ¿Los tiempos de restauración del dimensionamiento los respaldan? |
| Patrones y motor | D2 ↔ D4 | ¿El motor y el despliegue elegidos soportan los patrones (quórum síncrono, standby regional, réplicas de lectura, CDC)? |
| Capacidad y topología | D2 ↔ D3 | ¿Nodos, réplicas, DR y repositorios dimensionados coinciden con la topología? |
| Coste | D3 ↔ D4 ↔ D5 | ¿El TCO incluye todos los recursos del dimensionamiento y las licencias que exigen los controles de seguridad? |
| Seguridad y arquitectura | D2 ↔ D5 | ¿Los flujos permitidos y las zonas de red coinciden con las integraciones? ¿Están evaluadas las transferencias internacionales? |
| Licencias | D4 ↔ D5 | ¿Cada control con licencia (TDE, Database Vault, packs) está presupuestado o descartado con riesgo aceptado? |
| Trazabilidad | D1 → D5 | ¿Cada requerimiento "Must" tiene decisión de diseño y prueba prevista? |
| Restricciones | D1 ↔ D4 | ¿Se respetan certificaciones, plazos (RS-06) y equipo (RS-04)? |

Regla: las incoherencias se corrigen **en el entregable de origen** (y se versiona), no solo en el DDT.

### 3.3 Revisión de diseño

| Revisor | Foco |
|---|---|
| Arquitectura empresarial | Coherencia con la estrategia y los estándares |
| Seguridad (CISO) y DPO | Controles, cumplimiento, transferencias, riesgos residuales |
| Operaciones / DBA no autores | Operabilidad, runbooks, monitorización, carga del equipo |
| Propietarios de negocio | Niveles de servicio, plan de implantación, ventanas |
| Finanzas / compras | Coste, licencias, compromisos contractuales |
| Equipos de aplicación | Impacto en las aplicaciones (migración, reintentos, conexiones) |

Resultado posible: **aprobado**, **aprobado con condiciones** (acciones con fecha antes o durante la implementación) o **no aprobado** (rehacer y nueva revisión).

---

## 4. Estructura del documento de diseño técnico

```text
 0. Control del documento (versión, autores, revisores, estado, historial)
 1. Resumen ejecutivo (problema, solución, decisiones clave, coste, riesgos principales, decisión solicitada)
 2. Alcance, objetivos y criterios de éxito                     ← S74D1
 3. Requerimientos (resumen y referencia al catálogo completo)   ← S74D1
 4. Arquitectura (contexto, lógica, despliegue, integración, acceso, operación) ← S74D2
 5. Resiliencia (matriz por sistema y escenario)                 ← S74D2, S74D3
 6. Dimensionamiento (resumen de recursos, supuestos, validación) ← S74D3
 7. Selección de motores (decisiones, justificación, TCO)        ← S74D4
 8. Seguridad y cumplimiento (controles, matriz, riesgos residuales) ← S74D5
 9. Estándares técnicos de la plataforma                         ← nuevo en el hito (E6.3)
10. Plan de implantación                                         ← nuevo en el hito (E6.4)
11. Estrategia de pruebas                                        ← nuevo en el hito (E6.5)
12. Operación (monitorización, backups, guardias, runbooks, documentación) ← S74D2 + S71
13. Cuestiones abiertas, riesgos y dependencias                  ← todas las fases (E6.6)
14. Registro de decisiones (índice de ADR)                       ← S74D2, S74D4
 A. Anexos: matriz de trazabilidad, diagramas, hojas de dimensionamiento, matrices de evaluación
```

---

## 5. Ejemplo resuelto: DDT de Grupo Veltara (extractos)

### 5.1 Resumen ejecutivo (sección 1)

```text
 Problema: VELCORE (Oracle 12.2, sin soporte) y el DW 12.2 suponen riesgo de seguridad y continuidad; VELCORE se saturó en
 Black Friday 2025; la experiencia online en México y Colombia sufre latencias de 130–180 ms; el coste de licencias crece.

 Solución: plataforma híbrida.
   - Nube (UE-1, MX-1, DR en UE-2): PostgreSQL 18 autogestionado con Patroni para pedidos, clientes, inventario,
     catálogo, fidelización e ingesta de tiendas; propiedad regional de los datos por país; RPO 0 ante fallo de nodo o zona.
   - CPD propios: Oracle 19c para ERP y core de tarjetas (certificación de los fabricantes), con Data Guard; el core de
     tarjetas con RPO 0 ante pérdida de CPD y nuevo DR en Barcelona (DORA); DW actualizado a Oracle 19c.

 Coste: el coste de licencias y soporte no baja en los años 1–2 (+15 % ilustrativo, por el DR de tarjetas exigido por DORA
 y el cifrado obligatorio); el objetivo −25 % requiere la migración del DW (decisión en el año 2) y medidas adicionales.

 Riesgos principales: migración heterogénea de VELCORE; experiencia en PostgreSQL; transferencias internacionales del DR.

 Decisión solicitada: aprobar el diseño v1.0 y el inicio de la implementación (oleada 1) con las condiciones de §5.7.
```

### 5.2 Informe de coherencia (E6.2)

| Comprobación | Resultado | Acción |
|---|---|---|
| Cobertura de sistemas | 9/9 sistemas en todas las fases | — |
| Resiliencia | Todos cumplen; **DWH** con margen reducido (restauración ~18 h frente a RTO 24 h) | Condición de aprobación C-02: prueba de restauración antes de la puesta en producción del DW 19c |
| ERP región | RTO esperado ~6–8 h frente a 8 h requeridas | Verificar en S77D2; si no cumple, standby en Barcelona (coste) |
| Patrones y motor | PostgreSQL + Patroni soporta quórum (`synchronous_mode: quorum`), standby cluster y réplicas de lectura; Oracle 19c soporta SYNC + FSFO sin Active Data Guard | — |
| Capacidad y topología | Coherentes (≈ 740 vCPU en la nube) | — |
| Coste ↔ seguridad | TDE en TAR exige Advanced Security: **incorporado** al TCO de S74D4 tras S74D5 | Corregido en S74D4 (versión 1.1) |
| Seguridad ↔ arquitectura | DR de bases de datos LATAM en UE-2 implica transferencia internacional | Cuestión abierta CA-01 (DPO) |
| Licencias | Database Vault no presupuestado → riesgo residual RR-01 aceptado con controles compensatorios para PostgreSQL; para TAR, evaluar en el año 2 | Registrado |
| Trazabilidad | 100 % de requerimientos "Must" con decisión; 94 % con prueba asignada | Completar las pruebas de RF-TPV-01 y RF-FID-01 en E6.5 |
| Restricciones | RS-06 (retirar VELCORE antes de noviembre del año 2) compatible con el plan de §5.4 | Sin margen para retrasos > 6 semanas: riesgo RK-03 |

### 5.3 Estándares técnicos de la plataforma (sección 9, E6.3)

**Versiones y componentes**

| Componente | Estándar |
|---|---|
| PostgreSQL | 18.x (misma versión mayor en todas las bases de datos; última versión menor según la política de parches) |
| Alta disponibilidad PostgreSQL | Patroni 4.x con DCS de consenso de 3 miembros por región; `synchronous_mode: quorum`; watchdog obligatorio |
| Pooling | PgBouncer en modo transacción, 2+ instancias por base de datos |
| Backups PostgreSQL | Herramienta de backup con WAL continuo a almacenamiento de objetos inmutable + copia en otra región |
| Oracle | 19c con el último Release Update trimestral; TAR a 23ai en el año 2 |
| HA Oracle | Data Guard Broker; FSFO con observador en tercer emplazamiento para TAR |
| Sistema operativo | Distribución Linux corporativa soportada, misma versión en cada plataforma |

**Configuración base PostgreSQL (valores de partida, ajustables tras S77D1)**

| Parámetro | Valor base | Motivo |
|---|---|---|
| `shared_buffers` | 25 % de la RAM | S74D3 |
| `effective_cache_size` | 70 % de la RAM | Estimación de la caché disponible |
| `max_connections` | 300 (con pooler) | S74D3 §5.7 |
| `wal_level` | `logical` | CDC hacia el DW (S74D2) |
| `max_slot_wal_keep_size` | Limitado según el disco de WAL | Proteger el primario de slots inactivos (S68D1) |
| `password_encryption` | `scram-sha-256` | S74D5 |
| `ssl` / `pg_hba.conf` | Activado / solo `hostssl` remoto | S74D5 |
| `shared_preload_libraries` | `pg_stat_statements, pgaudit` (y las aprobadas en el catálogo) | Observabilidad y auditoría |
| `idle_in_transaction_session_timeout` | 5 min (roles de aplicación) | Lección de S70D5 |
| `log_parameter_max_length` | Limitado | Protección de datos (S74D5) |
| Checksums de datos | Activados al inicializar | Detección de corrupción |

**Configuración base Oracle**

| Elemento | Estándar |
|---|---|
| `FORCE LOGGING` | Activado en bases de datos con Data Guard |
| Protección Data Guard | TAR: Maximum Availability (SYNC a CPD2); ERP: Maximum Performance |
| Auditoría | Unified Auditing en modo puro con políticas de S74D5 |
| Packs de gestión | `CONTROL_MANAGEMENT_PACK_ACCESS` acorde con las licencias de cada base de datos (S71D4) |
| Cifrado | TDE en TAR; cifrado de backups RMAN en todas |
| Recuperación | FRA dimensionada, `DB_FLASHBACK_RETENTION_TARGET` acordado, archivado continuo |

**Nomenclatura y catálogo**

| Elemento | Convención |
|---|---|
| Clústeres PostgreSQL | `pg-<dominio>-<región>` (por ejemplo, `pg-pedidos-eu`) |
| Bases de datos Oracle | `<sistema><entorno>` y servicios `<sistema>_rw` / `<sistema>_ro` |
| Roles | `<dominio>_lectura`, `<dominio>_escritura`, `<dominio>_propietario`, `app_<servicio>` |
| Extensiones aprobadas | `pg_stat_statements`, `pgaudit`, `pg_partman`, `pg_cron`, `pg_trgm`, `unaccent`, `pgcrypto` y la de enmascaramiento (solo en no producción); cualquier otra requiere revisión (S69D3) |
| Etiquetas de recursos | `servicio`, `equipo`, `entorno`, `centro-coste`, `criticidad` (S71D4) |

**Entornos**

| Entorno | Topología | Datos |
|---|---|---|
| Producción | Completa | Reales |
| Preproducción | Misma topología (3 nodos, multirregión simulada) con tamaños reducidos; pruebas de carga con tamaños de producción en ventanas acordadas | Enmascarados |
| Pruebas | Instancia única por base de datos | Enmascarados / sintéticos |
| Desarrollo | Efímero por rama | Sintéticos |

### 5.4 Plan de implantación (sección 10, E6.4)

| Oleada | Periodo | Contenido | Dependencias |
|---|---|---|---|
| 0 — Fundamentos | Año 1, T1 | Red y enlaces dedicados, cuentas cloud, IaC, PAM, SIEM, gestor de secretos, plantillas de PostgreSQL con Patroni, observabilidad | Aprobación del DDT |
| 1 — Riesgos urgentes | Año 1, T1–T2 | Actualización del DW 12.2 → 19c (AutoUpgrade, S64D4); standby de TAR en Barcelona (DORA); TDE en TAR | Licencias reasignadas; prueba de restauración del DW (C-02) |
| 2 — Sistemas nuevos | Año 1, T2–T3 | Catálogo, fidelización e ingesta TPV en PostgreSQL (UE y LATAM) | Oleada 0 |
| 3 — Migración de VELCORE (LATAM) | Año 1, T4 – Año 2, T1 | Clientes, inventario y pedidos de MX/CO → MX-1 (replicación/CDC, corte de mínima interrupción, S73) | Oleada 2; Black Friday del año 1 aún en VELCORE |
| 4 — Migración de VELCORE (UE) | Año 2, T1–T2 | Clientes, inventario y pedidos de ES/PT → UE-1 | Lecciones de la oleada 3 |
| 5 — Consolidación | Año 2, T3 | Hipercuidado, retirada de VELCORE antes de noviembre (RS-06), actualización de TAR a 23ai, prueba de concepto de migración del DW | Oleadas 3–4 |

El primer Black Friday sobre la nueva plataforma (año 2) exige completar las pruebas de carga (S77D1) antes de octubre del año 2.

### 5.5 Estrategia de pruebas (sección 11, E6.5)

| Tipo de prueba (semana) | Alcance | Criterio de aceptación (de S74D1–D3) |
|---|---|---|
| Carga (S77D1) | Pico de diseño + 20 % en pedidos e inventario; búsquedas del catálogo | p99 alta de pedido < 300 ms; CPU primario ≤ 60 %; retraso DR < 10 s |
| Fallos (S77D2) | Nodo, zona, región, CPD (TAR), pérdida de DCS, corte de enlaces | RPO/RTO de la matriz de resiliencia |
| Restauración (S76D4, S77D2) | PITR de cada sistema; restauración completa del DW y del ERP | Tiempos dentro del RTO |
| Seguridad y auditoría (S77D3) | Línea base, accesos, cifrado, SIEM, enmascaramiento en no producción | Matriz de cumplimiento sin desviaciones críticas |
| Capacidad (S77D4) | Validación de supuestos SD-01 a SD-10 | Desviación ≤ 20 % o replanificación |
| Funcionales de migración (S73) | Validación de datos y procesos de VELCORE | Cero diferencias no explicadas |

### 5.6 Cuestiones abiertas y riesgos (sección 13, E6.6)

| ID | Tipo | Descripción | Responsable | Fecha |
|---|---|---|---|---|
| CA-01 | Cuestión | Base legal y garantías para el DR de datos LATAM en UE-2 | DPO | Antes de la oleada 3 |
| CA-02 | Cuestión | Validación contractual de la reasignación de 8 licencias de VELCORE y cancelación del soporte restante | Compras | Antes de la oleada 1 |
| CA-03 | Cuestión | Selección del proveedor de soporte comercial de PostgreSQL | Responsable de plataforma | Oleada 0 |
| RK-01 | Riesgo | Complejidad de la migración de VELCORE (RI-01) | Líder técnico | Prueba de concepto en oleada 2 |
| RK-02 | Riesgo | Experiencia en PostgreSQL (RI-02) | Responsable DBA | Plan de formación en oleada 0 |
| RK-03 | Riesgo | Retraso que impida retirar VELCORE antes de noviembre del año 2 (RS-06) | Jefe de proyecto | Seguimiento mensual |
| RK-04 | Riesgo | RTO del DW con margen reducido | DBA Oracle | Condición C-02 |

### 5.7 Acta de revisión de diseño (E6.7)

```text
 REVISIÓN DE DISEÑO — DDT Plataforma de Datos Grupo Veltara v1.0
 Revisores: Arquitectura empresarial, CISO, DPO, Operaciones, Dir. Negocio Digital, CEO Veltara Finanzas, Compras, Desarrollo
 Observaciones principales:
   - DPO: el DR de LATAM en UE-2 queda condicionado a CA-01.
   - Compras: el ahorro de licencias no puede comprometerse sin CA-02.
   - Operaciones: añadir al plan la formación y los simulacros antes de la oleada 3.
 DECISIÓN: APROBADO CON CONDICIONES
   C-01  Resolver CA-01 antes de iniciar la oleada 3 (alternativa: DR de LATAM solo con backups en MX-1 y RTO ampliado).
   C-02  Prueba de restauración completa del DW ≥ 400 MB/s antes de poner en producción el DW 19c; si no, standby del DW.
   C-03  Resolver CA-02 antes de cancelar soporte de licencias.
   C-04  Plan de formación PostgreSQL aprobado en la oleada 0.
 Versión congelada: DDT v1.0 — cambios posteriores mediante el proceso de gestión de cambios (S71D1).
```

---

## 6. Criterios de calidad del hito

| Criterio | Comprobación |
|---|---|
| Consolidado | Un único documento con todas las fases y referencias a los entregables detallados |
| Coherente | Informe de coherencia sin incoherencias abiertas (o registradas como cuestiones) |
| Implementable | Estándares técnicos suficientes para que equipos distintos implanten igual |
| Planificado | Plan de implantación con oleadas, dependencias y restricciones de calendario |
| Verificable | Estrategia de pruebas con criterios derivados de los requerimientos |
| Gobernado | Cuestiones abiertas y riesgos con responsable y fecha |
| Aprobado | Acta con decisión y condiciones; versión congelada |
| Legible | Resumen ejecutivo comprensible para la dirección |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Pegar los cinco entregables sin revisarlos juntos | Contradicciones que aparecen en la implementación |
| Corregir solo el DDT y no las fases de origen | Versiones divergentes |
| Omitir los estándares técnicos | Cada equipo implanta de forma distinta |
| Plan de implantación sin restricciones de negocio (Black Friday, cierres) | Cortes en momentos críticos |
| Ocultar costes o riesgos incómodos | Pérdida de credibilidad en la revisión y en la defensa |
| Revisión solo por los autores | Puntos ciegos no detectados |
| No congelar la versión aprobada | Cambios sin control durante la implementación |

---

## 8. Conexión con el resto del proyecto

| Semana | Uso del DDT |
|---|---|
| S75 Implementación | Estándares técnicos y plan de implantación (oleadas 0–2) |
| S76 HA, backups, recuperación, monitoreo | Matriz de resiliencia, arquitectura operativa |
| S77 Pruebas, auditoría, capacidad, documentación | Estrategia de pruebas, matriz de cumplimiento, supuestos de dimensionamiento |
| S78 Defensa técnica | Resumen ejecutivo, decisiones (ADR), análisis de coste y riesgos |

---

## 9. Referencias

- Entregables de la semana: S74D1, S74D2, S74D3, S74D4, S74D5
- Documentación y ADR: S71D5 · Gestión de cambios: S71D1 · Gestión de riesgos: S72D5 · Migraciones críticas: S73D1–S73D5
- ISO/IEC/IEEE 42010:2022 — *Software, systems and enterprise — Architecture description*
- [arc42 — plantilla de documentación de arquitectura](https://arc42.org/)
