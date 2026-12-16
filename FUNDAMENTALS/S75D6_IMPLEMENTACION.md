# Semana 75 · Día 6 — Proyecto final: Implementación (hito de integración)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Tipo de documento:** guía del **hito de integración de la semana 75**. No introduce teoría nueva: consolida los resultados de la semana (S75D1 PostgreSQL producción, S75D2 Oracle producción, S75D3 Usuarios y datos, S75D4 Rendimiento, S75D5 Automatización) en un **informe de implementación** con la revisión de lo construido frente al diseño técnico aprobado (S74D6) y la decisión sobre los siguientes pasos.
> **Caso:** Grupo Veltara (empresa ficticia, S74D1).

---

## 1. Objetivo del hito

Demostrar, con evidencias, que la plataforma **se ha implantado conforme al diseño técnico** (o con desviaciones aprobadas) y que está lista para la **semana de integración** (S76: alta disponibilidad, backups, recuperación y monitorización probados de extremo a extremo):

- documentar **lo construido** (*as-built*) y compararlo con el diseño;
- registrar y aprobar las **desviaciones**;
- cerrar o actualizar las **condiciones** de la revisión de diseño (S74D6 §5.7);
- verificar la **preparación** de cada sistema implantado;
- **traspasar** a operaciones lo que ya está en producción;
- decidir el **paso a la integración** y la fecha prevista de puesta en servicio de los sistemas nuevos.

---

## 2. Entregables del hito

| ID | Entregable | Contenido |
|---|---|---|
| E6.1 | **Informe de implementación** | Resumen, alcance completado, estado por sistema, evidencias |
| E6.2 | **Documentación *as-built*** | Inventario real (nodos, versiones, parámetros, endpoints), generado desde la automatización (S75D5) |
| E6.3 | **Registro de desviaciones** | Diferencias con el DDT, motivo, impacto, aprobación |
| E6.4 | **Estado de condiciones y cuestiones abiertas** | C-01…C-04 y CA/RK de S74D6 actualizados |
| E6.5 | **Revisión de preparación por sistema** | Listas de S75D1 §6.6 y equivalente Oracle, completadas |
| E6.6 | **Traspaso a operaciones** | Lo que ya opera en producción (Oracle de la oleada 1), runbooks, guardias, accesos |
| E6.7 | **Acta del hito** | Decisión de paso a S76 y condiciones |

---

## 3. Método

### 3.1 Pasos

```text
 1. Generar el inventario as-built desde el código y desde los propios sistemas (no a mano)
 2. Comparar con el DDT (versiones, topologías, tamaños, parámetros, controles) → registro de desviaciones
 3. Reunir evidencias de cada fase (validaciones de carga, mediciones de rendimiento, informes DBSAT, prueba de reconstrucción)
 4. Actualizar condiciones, cuestiones abiertas y riesgos
 5. Completar las listas de preparación por sistema
 6. Preparar el traspaso a operaciones de lo que ya está en producción
 7. Revisión del hito con plataforma, seguridad, operaciones y negocio → acta
```

### 3.2 Comprobaciones de conformidad con el diseño

| Área | Pregunta | Fuente de la evidencia |
|---|---|---|
| Topología | ¿Nodos, zonas, regiones y roles según S74D2? | Estado de Terraform, `patronictl list`, configuración del Broker |
| Tamaños | ¿vCPU, RAM, IOPS y almacenamiento según S74D3 (o desviación aprobada)? | Inventario as-built |
| Versiones | ¿PostgreSQL 18.x, Patroni, Oracle 19c RU, extensiones según el estándar? | Inventario as-built |
| Configuración | ¿Parámetros del estándar y desviaciones registradas (S75D4)? | Configuración dinámica de Patroni, `V$PARAMETER`, repositorio |
| Seguridad | ¿TLS, SCRAM, roles, auditoría, TDE, packs según licencias? | Controles de línea base, DBSAT, informes del SIEM |
| Datos | ¿Cargas validadas y aceptadas? | Informes de validación (S75D3) |
| Rendimiento | ¿Objetivos preliminares cumplidos? | Informe de S75D4 |
| Automatización | ¿Plataforma reproducible desde el código? | Prueba de reconstrucción (S75D5) |

---

## 4. Plantillas

### 4.1 Registro de desviaciones

| ID | Elemento | Diseño (DDT) | Implantado | Motivo | Impacto | Aprobado por |
|---|---|---|---|---|---|---|

### 4.2 Estado por sistema

| Sistema | Fase | Construido | Datos | Rendimiento | Seguridad | HA/Backups/Monitor. (S76) | Estado |
|---|---|---|---|---|---|---|---|

---

## 5. Ejemplo resuelto: informe de implementación de Grupo Veltara

### 5.1 Resumen (E6.1)

```text
 INFORME DE IMPLEMENTACIÓN — Semana 75 (oleadas 0, 1 y 2 del plan S74D6)

 Completado:
  - Fundamentos (oleada 0): red y enlaces dedicados, cuentas cloud, PAM, SIEM, gestor de secretos, repositorios y
    canalizaciones de infraestructura, configuración y migraciones.
  - Oracle (oleada 1): RU vigente en ERP/TAR/DWH; DWH actualizado a 19c (carga nocturna 04:40); standby de TAR en
    Barcelona sincronizada; TDE en TAR (impacto +3,9 % en autorizaciones); línea base y DBSAT sin hallazgos críticos.
  - PostgreSQL (oleada 2): clústeres de catálogo (UE-1 + réplicas en MX-1), fidelización (UE, LATAM) e ingesta TPV
    (UE, LATAM) construidos con código; catálogo y saldos de fidelización cargados y validados; rendimiento preliminar
    dentro de objetivos; prueba de concepto de VELCORE (inventario) completada.

 Pendiente para la integración (S76): DR regional de PostgreSQL (standby clusters en UE-2), FSFO de TAR con tres sitios,
 backups y restauraciones probadas de todas las bases de datos nuevas, monitorización y alertas operativas.

 Puesta en servicio prevista de catálogo, fidelización e ingesta TPV: tras el hito de Integración (S76D6).
```

### 5.2 Estado por sistema (E6.1)

| Sistema | Oleada | Construido | Datos | Rendimiento | Seguridad | HA / backups / monitorización | Estado |
|---|---|---|---|---|---|---|---|
| CAT (UE-1, MX-1) | 2 | ✔ | ✔ carga validada | ✔ p95 búsqueda 18 ms | ✔ | Pendiente S76 | Listo para integración |
| FID (UE, LATAM) | 2 | ✔ | ✔ saldos conciliados | ✔ | ✔ RLS y enmascaramiento | Pendiente S76 | Listo para integración |
| TPV (UE, LATAM) | 2 | ✔ | — (sin datos previos) | ✔ 140 tickets/s, p99 9 ms | ✔ | Pendiente S76 | Listo para integración |
| DWH | 1 | ✔ 19c | ✔ | ✔ carga 04:40 | ✔ sin packs | RMAN cifrado ✔; restauración C-02 ✔ | **En producción** |
| TAR | 1 | ✔ 3 sitios, TDE | — | ✔ +3,9 % | ✔ TDE, auditoría | FSFO tres sitios: S76D2 | **En producción** (DR regional pendiente de prueba) |
| ERP | 1 | ✔ RU | — | — | ✔ | Sin cambios | En producción |
| PED, CLI, INV | 3–4 | Plantillas listas | Prueba de concepto INV ✔ | ✔ reserva p99 4,1 ms (PoC) | — | — | Planificadas |

### 5.3 Registro de desviaciones (E6.3)

| ID | Elemento | Diseño | Implantado | Motivo | Impacto | Aprobado por |
|---|---|---|---|---|---|---|
| DV-01 | Watchdog de Patroni | Dispositivo de watchdog de hardware | Módulo `softdog` del kernel | El tipo de VM no expone un watchdog virtual | Protección algo menor ante bloqueos del kernel; aceptable con `safety_margin` y monitorización | Líder técnico + seguridad |
| DV-02 | `synchronous_commit` en TPV | `on` (estándar) | `remote_write` para el rol de carga | Latencia de commit (S75D4) | Riesgo de pérdida mínima ante fallo simultáneo de dos zonas, mitigado por reenvío de tiendas | Propietario TPV |
| DV-03 | IOPS de los volúmenes de inventario (plantilla) | 16 000 | 20 000 | Prueba de concepto: picos de checkpoint con 6 300 actualizaciones/s | +coste de almacenamiento (~4 %) | Responsable de plataforma |
| DV-04 | `COMPATIBLE` del DWH | Elevar tras la estabilización | Mantenido en 12.2.0 hasta superar el cierre mensual | Conservar la vuelta atrás (S73D4) | Ninguno (temporal) | DBA Oracle |
| DV-05 | Ahorro por licencias de VELCORE | 80 k€/año (S74D4) | ~55 k€/año | La cancelación parcial del soporte implica un recálculo del soporte de las licencias restantes (CA-02) | Caso de negocio actualizado (−25 k€/año) | Finanzas |

### 5.4 Condiciones y cuestiones abiertas (E6.4)

| ID | Descripción | Estado |
|---|---|---|
| C-01 / CA-01 | Base legal del DR de datos LATAM en UE-2 | **Abierta** — dictamen del DPO previsto antes de la oleada 3; alternativa preparada (DR solo con backups en MX-1 y RTO ampliado) |
| C-02 | Prueba de restauración completa del DW ≥ 400 MB/s | **Cerrada** — restauración de 14 TB en el servidor de pruebas de Barcelona a 430 MB/s antes de la actualización (extrapolado a 26 TB: ~17 h < 24 h) |
| C-03 / CA-02 | Validación contractual de licencias | **Cerrada** — reasignación aprobada; ahorro ajustado (DV-05) |
| C-04 | Plan de formación PostgreSQL | **Cerrada** — plan aprobado; 4 DBA formados; incorporación de un DBA PostgreSQL completada |
| CA-03 | Proveedor de soporte comercial de PostgreSQL | **Cerrada** — contrato de 2 años firmado |
| RK-01 | Complejidad de la migración de VELCORE | **Rebajado a MEDIO** tras la prueba de concepto (S75D3 §6.7) |
| RK-02 | Experiencia en PostgreSQL | **MEDIO** — mitigación en curso (formación, soporte, simulacros en S77) |
| RK-03 | Retirada de VELCORE antes de noviembre del año 2 | **MEDIO** — plan viable con 2 personas adicionales en el T4 del año 1 (pendiente de aprobación) |

### 5.5 Evidencias reunidas (E6.1)

| Evidencia | Fase | Ubicación |
|---|---|---|
| Inventario as-built generado | S75D5 | Repositorio de documentación (`generado/`) |
| Listas de preparación de cada clúster PostgreSQL | S75D1 | Repositorio de evidencias |
| Informe de AutoUpgrade e informe de estabilización de planes del DWH | S75D2, S75D4 | Repositorio de evidencias |
| Estado del Broker de TAR (tres sitios) y estado de TDE | S75D2 | Repositorio de evidencias |
| Informes DBSAT y de conformidad con la línea base | S75D2, S75D5 | Repositorio de evidencias |
| Matriz de accesos implantada y primera revisión | S75D3 | Repositorio de evidencias |
| Informes de validación de cargas (catálogo, fidelización) | S75D3 | Repositorio de evidencias |
| Informe de la prueba de concepto de VELCORE | S75D3 | Repositorio del proyecto |
| Mediciones de rendimiento preliminares y registro de ajustes | S75D4 | Repositorio del proyecto |
| Prueba de reconstrucción de un clúster desde el código | S75D5 | Registro de la canalización |

### 5.6 Traspaso a operaciones (E6.6)

| Elemento | Contenido del traspaso |
|---|---|
| Sistemas | DWH 19c, TAR (tres sitios con TDE), ERP con RU vigente |
| Runbooks actualizados | Arranque y parada con keystore de TDE, gestión de la standby de Barcelona, procedimiento de actualización con Standby-First, gestión de líneas base de SPM en el DWH |
| Accesos | Cuentas nominales y PAM para el equipo de guardia; procedimiento *break-glass* probado |
| Guardias | Matriz de escalamiento actualizada con Barcelona y el soporte de Oracle (S70D4) |
| Riesgos operativos | Custodia de la contraseña del keystore (`SYSKM`), retención de AWR, FRA del DWH |
| Pendiente | FSFO con tres sitios y pruebas (S76D2) |

### 5.7 Acta del hito (E6.7)

```text
 REVISIÓN DEL HITO DE IMPLEMENTACIÓN — Plataforma de Datos Grupo Veltara
 Participantes: Plataforma de datos, Arquitectura, CISO, DPO, Operaciones, Dir. Negocio Digital, Dir. Comercial, Finanzas
 Conformidad con el DDT: CONFORME CON DESVIACIONES APROBADAS (DV-01 a DV-05)
 Condiciones del diseño: C-02, C-03, C-04 cerradas; C-01 abierta (no bloquea S76; bloquea la oleada 3)
 DECISIÓN: PASO A LA SEMANA DE INTEGRACIÓN (S76) APROBADO
   - Puesta en servicio de catálogo, fidelización e ingesta TPV condicionada al hito de Integración (S76D6):
     DR regional probado, backups y restauraciones verificados, monitorización y alertas operativas.
   - Aprobación de 2 personas adicionales para las oleadas 3–4 → elevar a la dirección (RK-03).
   - Actualizar el caso de negocio con DV-05.
```

---

## 6. Criterios de calidad del hito

| Criterio | Comprobación |
|---|---|
| As-built fiable | Inventario generado desde los sistemas y el código, no manual |
| Conformidad explícita | Cada diferencia con el DDT registrada, justificada y aprobada |
| Evidencias completas | Cada afirmación del informe respaldada por una evidencia localizable |
| Condiciones gestionadas | Estado actualizado de condiciones, cuestiones y riesgos |
| Operación preparada | Traspaso formal de lo que ya está en producción |
| Decisión clara | Acta con decisión, condiciones y responsables |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Declarar la implementación terminada sin comparar con el diseño | Desviaciones ocultas que aparecen en las pruebas o en producción |
| As-built escrito a mano | Documentación que no refleja la realidad |
| Desviaciones aceptadas "de palabra" | Sin trazabilidad para auditoría y defensa |
| Poner en servicio sistemas sin HA, backups ni monitorización probados | Producción sin protección |
| Ignorar el impacto económico de las desviaciones | Caso de negocio desactualizado |
| Traspasar a operaciones sin runbooks ni accesos | Guardias sin capacidad de actuar |

---

## 8. Conexión con el resto del proyecto

| Semana | Uso del informe |
|---|---|
| S76 Integración | Lista de pendientes: DR regional, FSFO, backups, restauraciones, monitorización |
| S77 Pruebas y auditoría | Evidencias, desviaciones y riesgos como entrada |
| S78 Defensa técnica | Historia de la implementación: decisiones, desviaciones y su justificación |

---

## 9. Referencias

- Entregables de la semana: S75D1–S75D5 · Diseño técnico: S74D6
- Documentación as-built: S71D5 · Gestión de cambios y desviaciones: S71D1 · Evidencias: S72D2 · Riesgos: S72D5
- [arc42 — plantilla de documentación de arquitectura](https://arc42.org/)
