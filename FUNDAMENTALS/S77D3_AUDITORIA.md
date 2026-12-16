# Semana 77 · Día 3 — Proyecto final: Auditoría

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de verificación (Pruebas de carga → Pruebas de fallos → **Auditoría** → Capacidad → Documentación → hito Simulacro empresarial)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Realiza una **auditoría interna** de la plataforma implantada frente a la matriz de cumplimiento del diseño de seguridad (S74D5 §5.9), con el método de S72D2 (auditorías), los controles de S72D1 y S72D4 y la auditoría técnica de S65D3.

---

## 1. Objetivo de la fase

Verificar de forma **independiente y con evidencias** que los controles de seguridad, protección de datos, operación y cumplimiento diseñados **existen, están bien implantados y funcionan** en la plataforma, antes de ampliar su uso (oleadas 3–4) y antes de las auditorías externas (certificación ISO 27001 del grupo, revisión de DORA en Veltara Finanzas, PCI DSS):

- evaluar el **diseño** y la **efectividad operativa** de los controles;
- detectar **desviaciones** y riesgos de licencias;
- emitir **hallazgos** y obtener **planes de acción** con responsables;
- dejar preparada la **evidencia continua** para las auditorías externas.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E3.1 | **Plan de auditoría** | Alcance, criterios, controles a probar, muestras, calendario, auditores |
| E3.2 | **Solicitud de información y evidencias** | Poblaciones completas y evidencias por control |
| E3.3 | **Papeles de trabajo** | Pruebas realizadas por control: método, muestra, resultado |
| E3.4 | **Hallazgos** | Condición, criterio, causa, riesgo, recomendación, clasificación |
| E3.5 | **Respuesta de la dirección y plan de acción** | Acciones con responsable y fecha |
| E3.6 | **Informe de auditoría** | Conclusión por área y global |
| E3.7 | **Mejoras de la evidencia continua** | Controles cuya evidencia debe automatizarse |

---

## 3. Método paso a paso

### Paso 1 — Planificar

- **Alcance**: bases de datos en producción (catálogo, fidelización, TPV, DWH, TAR, ERP), plataformas de soporte (PAM, gestor de secretos, SIEM, repositorios de backup, canalizaciones).
- **Criterios**: matriz de cumplimiento (S74D5), estándares técnicos (S74D6 §5.3), políticas internas.
- **Independencia**: auditores que no participaron en la implantación (auditoría interna o un equipo de seguridad distinto del de la plataforma).
- **Periodo**: desde la puesta en servicio hasta la fecha de la auditoría.

### Paso 2 — Solicitar poblaciones y evidencias

Listados completos generados por el sistema (cuentas, cambios, backups, incidentes, excepciones) y evidencias fechadas y reproducibles (S72D2 §4.2).

### Paso 3 — Probar los controles

| Tipo de prueba | Ejemplo |
|---|---|
| Inspección | Configuración de `pg_hba.conf`, parámetros de auditoría, políticas OPA |
| Reejecución | El auditor ejecuta la consulta de cuentas privilegiadas y la compara con la evidencia aportada |
| Muestreo | 25 cambios de la población → cada uno con aprobación, prueba y registro |
| Observación | Ejecución de una restauración o de una rotación de credenciales en presencia del auditor |
| Conciliación | Auditoría DDL frente a registros de cambio (S72D2 §6.4) |

### Paso 4 — Evaluar y redactar hallazgos

Condición, criterio, causa, riesgo, recomendación y clasificación (alta, media, baja); verificar los hechos con los responsables antes del informe.

### Paso 5 — Plan de acción y seguimiento

Respuesta de la dirección con acciones que corrijan la **causa**; seguimiento hasta el cierre con evidencia.

---

## 4. Plantillas

### 4.1 Papel de trabajo de un control

```text
Control:           [CTL-ACC-03 — acceso administrativo solo vía PAM con MFA]
Criterio:          [S74D5 §5.9; PCI DSS 8; ISO 27001 A.8.2]
Población:         [conexiones con roles privilegiados en el periodo, fuente: SIEM]
Muestra / prueba:  [todas las conexiones privilegiadas (automático) + 10 sesiones PAM revisadas]
Resultado:         [n excepciones]
Conclusión:        Efectivo / Efectivo con observaciones / No efectivo
Evidencias:        [referencias]
```

---

## 5. Alcance y controles auditados en Grupo Veltara (E3.1)

| Área | Controles (S74D5) | Método principal |
|---|---|---|
| Accesos | Cuentas nominales, sin superusuarios permanentes, PAM/MFA, revisiones de acceso, credenciales dinámicas | Reejecución de consultas, conciliación con el directorio, revisión de sesiones PAM |
| Configuración segura | Línea base CIS, TLS/SCRAM, sin acceso público, parches en plazo | Informes de conformidad, inspección, versiones |
| Cifrado y claves | Cifrado en reposo (volúmenes, TDE en TAR), en tránsito, backups; separación de `SYSKM` | Inspección, `pg_stat_ssl`, `V$ENCRYPTION_WALLET` |
| Auditoría y detección | pgaudit / Unified Auditing al SIEM, casos de uso, revisión | Muestras de eventos, pruebas de detección |
| Protección de datos | RLS, privilegios de columna, enmascaramiento en no producción, retención, seudonimización en el DW | Inspección, muestreo de datos de preproducción |
| Cambios | Migraciones en CI/CD con revisión, conciliación de DDL | Muestreo y conciliación |
| Backups y recuperación | Política, inmutabilidad, pruebas de restauración (S76D3–D4) | Inspección y observación |
| Resiliencia | Pruebas de failover y DR (S77D2) | Revisión de informes |
| Licencias | Uso de opciones y packs Oracle conforme a las licencias | `DBA_FEATURE_USAGE_STATISTICS`, `CONTROL_MANAGEMENT_PACK_ACCESS` |

---

## 6. Ejemplo resuelto

### 6.1 Reejecución: cuentas con privilegios elevados (PostgreSQL, todos los clústeres)

```sql
-- Ejecutada por el auditor con un rol de solo lectura en cada clúster (y comparada con la evidencia mensual archivada)
SELECT current_setting('cluster_name') AS cluster, rolname, rolsuper, rolcreaterole, rolbypassrls, rolcanlogin
FROM   pg_roles
WHERE  (rolsuper OR rolcreaterole OR rolbypassrls) AND rolname !~ '^pg_'
ORDER  BY rolname;
```

```text
 Resultado (5 clústeres + standby clusters):
  postgres        rolsuper  login  → esperado (solo vía PAM; contraseña rotada tras cada uso)          ✔
  replicador      —                → sin privilegios elevados                                           ✔
  despliegue_ci   rolcreaterole    → esperado (canalización de migraciones; credencial dinámica)       ✔
  l.gomez         rolsuper  login  → NO ESPERADO en pg-fidelizacion-latam                               ✘ → H-01
```

**Qué representa:** el auditor no se fía solo de la evidencia aportada: reejecuta la consulta en todos los clústeres y encuentra una cuenta nominal con superusuario que no debería existir (creada durante la puesta en servicio para resolver un problema y no retirada).

### 6.2 Conciliación de cambios y uso de opciones Oracle

```text
 Conciliación DDL (pgaudit/Unified Auditing en el SIEM) frente a registros de cambio, periodo de 6 semanas:
  1 284 sentencias DDL en producción → 1 281 vinculadas a ejecuciones de la canalización con cambio aprobado
  3 sentencias sin cambio asociado: CREATE INDEX CONCURRENTLY en pg-catalogo-eu durante el hipercuidado (urgencia de rendimiento)
  → H-02 (cambio de emergencia sin registro posterior)
```

```sql
-- DWH: uso de funciones sujetas a licencia (el DWH no tiene Diagnostics/Tuning Pack)
SELECT name, detected_usages, last_usage_date
FROM   dba_feature_usage_statistics
WHERE  name IN ('AWR Report', 'Automatic Workload Repository', 'ADDM', 'SQL Tuning Advisor', 'SQL Monitoring and Tuning pages')
  AND  detected_usages > 0;
-- Resultado: 'AWR Report' con 2 usos (fecha de la estabilización de la actualización) → H-03
SHOW PARAMETER control_management_pack_access;    -- DIAGNOSTIC+TUNING: valor por defecto, aplicado al regenerar el spfile en la actualización, en lugar de NONE → causa de H-03
```

**Qué representa:** dos de las comprobaciones más reveladoras (S72D2 §4, §6.4): la conciliación detecta cambios fuera del proceso y la revisión del uso de funciones detecta un riesgo de licencias (informes AWR generados en el DWH porque el parámetro de acceso a packs volvió a su valor por defecto al regenerar el spfile durante la actualización, pese a que el estándar de S75D2 exige `NONE`, y ningún control lo verificaba; S71D4). Los nombres de las funciones en `DBA_FEATURE_USAGE_STATISTICS` dependen de la versión.

### 6.3 Muestreo de protección de datos en preproducción

```sql
-- En la copia de preproducción de fidelización: ¿quedan datos personales reales?
SELECT count(*) FILTER (WHERE email !~ '@ejemplo\.invalid$')           AS emails_no_enmascarados,
       count(*) FILTER (WHERE telefono ~ '^\+?(34|351|52|57)[0-9]{9,10}$') AS telefonos_con_formato_real,
       count(*)                                                         AS total
FROM   fidelizacion.socios;
-- Resultado: 0 / 0 / 1 482 330 ✔  · Verificación automática archivada en cada copia ✔
-- Excepción: tabla fidelizacion.reclamaciones (texto libre) contiene 312 correos y teléfonos reales en el campo "comentario" → H-04
```

**Qué representa:** el enmascaramiento de columnas estructuradas funciona, pero el **texto libre** escapa a las reglas: es el error frecuente señalado en S72D4 §5.3, detectado por la auditoría.

### 6.4 Hallazgos (E3.4) y plan de acción (E3.5)

| ID | Hallazgo | Riesgo | Clasificación | Acción (responsable, fecha) |
|---|---|---|---|---|
| H-01 | Cuenta nominal con superusuario permanente en `pg-fidelizacion-latam` (creada en la puesta en servicio) | Acceso privilegiado sin PAM ni trazabilidad reforzada | **Alta** | Retirada inmediata (hecho); alerta en el SIEM ante cualquier `ALTER ROLE ... SUPERUSER`; control diario automatizado (DBA, 2 semanas) |
| H-02 | 3 índices creados en producción sin registro de cambio (urgencia en el hipercuidado) | Cambios no autorizados; pérdida de trazabilidad | Media | Procedimiento de cambio de emergencia con registro posterior en 24 h y conciliación semanal automática (Responsable de cambios, 1 mes) |
| H-03 | Uso de AWR en el DWH sin Diagnostics Pack; parámetro de acceso a packs no conforme | Coste de licencias en una auditoría del fabricante | **Alta** | `CONTROL_MANAGEMENT_PACK_ACCESS = NONE` (hecho); valoración con compras y licencias; control de línea base que verifica el parámetro (DBA Oracle, 2 semanas) |
| H-04 | Datos personales en texto libre (`reclamaciones.comentario`) en preproducción | Exposición de datos personales (RGPD) | **Alta** | Regla de enmascaramiento del campo (sustitución completa); escaneo de patrones en texto libre como parte de la verificación de cada copia (DBA + DPO, 2 semanas) |
| H-05 | Revisión de accesos trimestral sin evidencia de retirada de 2 accesos rechazados | Control de accesos no efectivo | Media | Flujo de revisión con cierre automático del ticket de retirada (Seguridad, 1 mes) |
| H-06 | Rotación de certificados probada en PostgreSQL, no documentada para TCPS de Oracle | Caducidad no controlada | Baja | Runbook y alerta de caducidad para Oracle (DBA Oracle, 1 mes) |

### 6.5 Conclusión del informe (E3.6)

```text
 INFORME DE AUDITORÍA INTERNA — Plataforma de Datos Grupo Veltara
 Controles evaluados: 42 · Efectivos: 35 · Efectivos con observaciones: 4 · No efectivos: 3 (H-01, H-03, H-04)
 Áreas: accesos (con observaciones) · configuración segura (efectivo) · cifrado (efectivo) · auditoría y detección (efectivo) ·
        protección de datos (con observaciones) · cambios (con observaciones) · backups y recuperación (efectivo) ·
        resiliencia (efectivo) · licencias (no efectivo, corregido)
 Conclusión global: SATISFACTORIO CON OBSERVACIONES. Los hallazgos de prioridad alta deben estar cerrados y verificados
 antes del inicio de la oleada 3 y de la auditoría de certificación ISO/IEC 27001.
 Buenas prácticas destacadas: inmutabilidad de backups con cuenta separada; pruebas de fallos con hipótesis y medición del RPO;
 evidencias automáticas diarias.
```

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Independencia | Auditores ajenos a la implantación |
| Basada en criterios | Controles de la matriz de cumplimiento y estándares |
| Evidencias fiables | Poblaciones completas, reejecución y conciliación, no solo documentos |
| Hallazgos bien formulados | Condición, criterio, causa, riesgo, recomendación |
| Acciones sobre la causa | Correcciones del proceso, no solo del síntoma |
| Licencias incluidas | Uso de opciones y packs Oracle revisado |
| Mejora de la evidencia continua | Controles automatizados derivados de los hallazgos |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Auditarse a uno mismo | Puntos ciegos |
| Aceptar evidencias preparadas sin reejecutar | Hallazgos no detectados |
| Revisar solo el diseño y no la efectividad | Controles que no funcionan en la práctica |
| Olvidar el texto libre en la protección de datos | Datos personales expuestos |
| Ignorar las licencias | Costes inesperados en una auditoría del fabricante |
| Planes de acción que solo corrigen el caso concreto | Hallazgos repetidos |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S77D5 Documentación | Políticas, procedimientos y evidencias actualizados |
| S77D6 Simulacro empresarial | Estado de los hallazgos como condición |
| Auditorías externas | Evidencia continua y hallazgos cerrados |
| S78 Defensa técnica | Demostración del cumplimiento y de la gestión de hallazgos |

---

## 10. Referencias

- Auditorías: S72D2 · Seguridad empresarial: S72D1 · Protección de datos: S72D4 · Auditoría técnica: S65D3 · Licencias: S71D4
- ISO 19011:2018 — *Directrices para la auditoría de sistemas de gestión*
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [Oracle Database Licensing Information User Manual 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [pgAudit](https://github.com/pgaudit/pgaudit)
