# Semana 72 · Día 3 — DBA Senior: Cumplimiento normativo

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Cumplimiento normativo aplicado a plataformas de bases de datos: panorama de obligaciones (protección de datos, ciberseguridad, sector financiero, pagos con tarjeta, información financiera, salud, sector público), de la norma al control técnico, mapeo entre marcos, responsabilidad compartida en la nube, residencia de datos, retención, cumplimiento continuo y como código
> **Tecnologías:** Marcos y normas: RGPD y leyes nacionales de protección de datos, NIS2, DORA, PCI DSS v4.0, SOX (controles de TI), HIPAA, ISO/IEC 27001, SOC 2, ENS; herramientas GRC; políticas como código (Open Policy Agent, AWS Config, Azure Policy); controles de PostgreSQL 14–18 y Oracle Database 19c/23ai. **Este material es técnico y orientativo: la interpretación jurídica corresponde a los responsables legales, de cumplimiento y de protección de datos de cada organización.**

---

## 1. Introducción

### 1.1 Definición

El **cumplimiento** (*compliance*) es la capacidad de una organización de **conocer, aplicar y demostrar** que respeta las obligaciones que le son exigibles: leyes y reglamentos, normas sectoriales, contratos con clientes y proveedores, y sus propias políticas. En una plataforma de bases de datos, el cumplimiento se materializa en **controles técnicos y operativos** concretos (cifrado, control de accesos, auditoría, retención, ubicación de los datos, backups) y en la **evidencia** de que funcionan (día 2).

### 1.2 Propósito

- **Evitar sanciones**, responsabilidades legales y pérdida de licencias para operar.
- **Mantener la confianza** de clientes, socios y reguladores.
- **Habilitar el negocio**: muchos contratos exigen certificaciones o cumplimiento demostrable (PCI DSS para cobrar con tarjeta, SOC 2/ISO 27001 para vender servicios a empresas).
- **Ordenar los controles**: las normas aportan una base sistemática para la seguridad (día 1).

### 1.3 Importancia y contexto

Las bases de datos son donde residen los datos regulados: personales, de salud, financieros, de tarjetas. Las obligaciones legales se traducen, en la práctica, en requisitos sobre **cómo se configuran y operan** esas bases de datos. El DBA senior no interpreta la ley, pero sí debe saber **qué normas aplican a cada sistema**, **qué controles exigen** y **cómo demostrarlos**, y participar en el diseño para que el cumplimiento sea una propiedad de la plataforma y no un esfuerzo manual anual.

---

## 2. Fundamentos y conceptos

### 2.1 Panorama de obligaciones frecuentes

| Ámbito | Norma (ejemplos) | Aplica a | Implicaciones típicas para bases de datos |
|---|---|---|---|
| **Protección de datos personales** | **RGPD** (UE); leyes nacionales (p. ej., LOPDGDD en España, LFPDPPP en México, Ley 1581 en Colombia, LGPD en Brasil) | Tratamiento de datos personales | Minimización, seguridad adecuada al riesgo, cifrado/seudonimización, control de accesos, retención limitada, derechos de los interesados, notificación de brechas, transferencias internacionales (día 4) |
| **Ciberseguridad de entidades esenciales/importantes** | **NIS2** (UE) y su transposición nacional | Sectores críticos y relevantes | Gestión de riesgos, gestión de incidentes y notificación (24 h/72 h), continuidad, seguridad de la cadena de suministro, responsabilidad de la dirección |
| **Resiliencia operativa del sector financiero** | **DORA** (UE, aplicable desde enero de 2025) | Entidades financieras y proveedores TIC críticos | Gestión del riesgo TIC, clasificación y notificación de incidentes graves, pruebas de resiliencia, riesgo de terceros TIC, registro de contratos |
| **Pagos con tarjeta** | **PCI DSS v4.0** (obligatoria íntegramente desde marzo de 2025) | Quien almacena, procesa o transmite datos de titulares de tarjeta | Segmentación del entorno, no almacenar datos de autenticación sensibles, protección del PAN (cifrado, truncado, tokenización), MFA, registro y revisión, gestión de vulnerabilidades |
| **Información financiera** | **SOX** (empresas cotizadas en EE. UU.) y equivalentes | Sistemas que soportan los estados financieros | Controles generales de TI: accesos, cambios, operaciones (día 2) |
| **Salud** | HIPAA (EE. UU.), normativas nacionales | Datos de salud | Salvaguardas administrativas, físicas y técnicas; auditoría de accesos; cifrado |
| **Sector público** | **ENS** (España) y esquemas equivalentes | Administraciones y sus proveedores | Categorización de sistemas y medidas de seguridad proporcionales |
| **Certificaciones voluntarias** | ISO/IEC 27001, SOC 2, ISO/IEC 27701 (privacidad) | Por decisión o exigencia contractual | SGSI, controles, auditorías periódicas |
| **Retención y conservación** | Normativa mercantil, fiscal, laboral, sectorial | Documentos y registros | Plazos mínimos (conservar) y máximos (eliminar) |

Una misma base de datos puede estar sujeta a varias normas a la vez (por ejemplo, una base de datos de clientes de un banco: RGPD, DORA, PCI DSS y retención mercantil).

### 2.2 De la norma al control

```text
 Norma / requisito legal          "Medidas técnicas adecuadas para garantizar la confidencialidad" (RGPD art. 32)
   ↓ interpretación (legal, cumplimiento, seguridad)
 Política interna                 "Los datos personales clasificados como confidenciales se cifran en reposo y en tránsito"
   ↓
 Estándar técnico                 "TDE o cifrado de volumen con claves gestionadas por KMS; TLS 1.2+ obligatorio"
   ↓
 Control implantado               Configuración de la base de datos, pg_hba.conf con hostssl, keystore/KMS
   ↓
 Evidencia                        Informe de conformidad, configuración, pg_stat_ssl / V$ENCRYPTION_WALLET
   ↓
 Verificación                     Auditoría interna/externa (día 2)
```

El DBA trabaja sobre todo en los tres últimos niveles, pero debe entender el origen de cada control para aplicarlo con criterio (y para cuestionar controles que no cumplen su objetivo).

### 2.3 Mapeo entre marcos

Muchas normas exigen controles parecidos. Un **marco de controles unificado** evita implantar y auditar lo mismo varias veces:

| Control unificado | RGPD | PCI DSS v4.0 | ISO 27001:2022 (Anexo A) | NIS2 / DORA |
|---|---|---|---|---|
| Control de accesos y mínimo privilegio | Art. 32 (seguridad) | Requisitos 7 y 8 | 5.15–5.18, 8.2–8.5 | Gestión de riesgos, control de accesos |
| Cifrado de datos sensibles | Art. 32 (cifrado y seudonimización) | Requisitos 3 y 4 | 8.24 | Medidas técnicas de seguridad |
| Registro y supervisión | Art. 32, responsabilidad proactiva | Requisito 10 | 8.15, 8.16 | Detección de incidentes |
| Gestión de vulnerabilidades y parches | Art. 32 | Requisitos 6 y 11 | 8.8 | Gestión de vulnerabilidades |
| Backups y continuidad | Art. 32 (disponibilidad y resiliencia, restauración) | Requisito 12 (planes) | 8.13, 5.29–5.30 | Continuidad del negocio / resiliencia |
| Gestión de incidentes y notificación | Arts. 33–34 | Requisito 12.10 | 5.24–5.28 | Notificación de incidentes |
| Gestión de cambios | — | Requisito 6.5 | 8.32 | — |

Las referencias son orientativas; el mapeo exacto se mantiene en la herramienta GRC con el área de cumplimiento.

### 2.4 Alcance: qué sistemas están sujetos

- **Inventario y clasificación** de datos (día 4, S71D5): solo se puede cumplir sobre lo que se conoce.
- **Reducción del alcance**: la forma más eficaz de cumplir PCI DSS es reducir los sistemas que tocan datos de tarjeta (tokenización, segmentación); lo mismo vale para datos personales (minimización, seudonimización).
- **Copias y derivados**: réplicas, backups, entornos de pruebas, exportaciones, DW y logs que contienen datos regulados también están en alcance.

---

## 3. Arquitectura del cumplimiento en la plataforma

### 3.1 Responsabilidad compartida en la nube

| Capa | Servicio gestionado (PaaS) | IaaS (base de datos autogestionada) |
|---|---|---|
| Física, hipervisor, red del proveedor | Proveedor | Proveedor |
| SO y parches del motor | Proveedor (en ventanas configuradas por el cliente) | Cliente |
| Configuración del motor (parámetros, auditoría) | Compartida (lo que el servicio permite) | Cliente |
| Red del cliente, acceso público, grupos de seguridad | Cliente | Cliente |
| Identidades, cuentas, privilegios | Cliente | Cliente |
| Datos: clasificación, cifrado (claves), retención | Cliente | Cliente |
| Evidencias de cumplimiento | Informes del proveedor (SOC 2, ISO, PCI) para su parte + evidencias del cliente | Cliente (y proveedor para la capa física) |

Los informes y certificaciones del proveedor (por ejemplo, su atestación PCI DSS o SOC 2) **no** certifican la configuración del cliente.

### 3.2 Residencia y transferencias de datos

| Aspecto | Consideración |
|---|---|
| Ubicación primaria | Región del servicio y de las réplicas |
| Copias | Backups, réplicas de DR (S68), snapshots copiados entre regiones |
| Acceso remoto | El acceso de personal o del proveedor desde otro país puede constituir transferencia |
| Proveedores y subencargados | Soporte del fabricante con acceso a datos (por ejemplo, volcados enviados al soporte, S70D4) |
| Controles | Elegir regiones dentro de la jurisdicción para DR; cifrado con claves controladas por el cliente; cláusulas contractuales; minimizar datos en diagnósticos enviados a terceros |

### 3.3 Retención y eliminación

| Requisito | Implicación técnica |
|---|---|
| Plazo mínimo de conservación | Datos y backups accesibles durante N años (archivado, S69D5) |
| Plazo máximo / limitación del plazo de conservación (RGPD) | Eliminación o anonimización tras el plazo, también en réplicas, backups, DW y entornos de prueba |
| Derecho de supresión | Eliminación de datos de una persona; tratamiento en backups (normalmente: no restaurar los datos suprimidos y dejar que los backups caduquen según su ciclo, con procedimiento documentado) |
| Bloqueo legal (*legal hold*) | Suspender la eliminación ante litigios o investigaciones |

El particionado por fecha (S67D4) y las políticas de ciclo de vida facilitan ambos extremos: conservar lo necesario y eliminar lo caducado de forma eficiente y demostrable.

### 3.4 Cumplimiento continuo y como código

```text
 Requisitos → controles unificados → reglas evaluables automáticamente
   - Infraestructura: "ninguna instancia de BD con acceso público", "cifrado activado", "backups con retención ≥ 35 días"
       (AWS Config, Azure Policy, OCI Cloud Guard, OPA sobre planes de Terraform)
   - Motor: "TLS obligatorio", "pgaudit/Unified Auditing activo", "sin cuentas con contraseña caducada" (escáneres, InSpec)
   - Proceso: "cambios con aprobación", "revisiones de acceso completadas" (ITSM/GRC)
 → Evaluación continua → panel de cumplimiento → alertas y tickets ante desviaciones → evidencias archivadas
```

| Ventaja | Descripción |
|---|---|
| Prevención | Las políticas bloquean configuraciones no conformes en la creación (S63) |
| Detección rápida | Desviaciones detectadas en horas, no en la auditoría anual |
| Evidencia continua | Historial de conformidad del periodo completo (día 2) |
| Escalabilidad | Mismas reglas para cientos de bases de datos |

---

## 4. Funcionamiento interno: requisitos frecuentes y su implantación

### 4.1 Requisitos de PCI DSS relevantes para bases de datos (selección)

| Requisito (resumen) | Implantación técnica |
|---|---|
| No almacenar datos de autenticación sensibles tras la autorización (CVV, PIN, banda completa) | Diseño de datos; revisión del esquema y de logs |
| Hacer ilegible el PAN almacenado | Tokenización (preferible: saca el PAN de la base de datos), cifrado fuerte con gestión de claves, truncado, hash con clave |
| Cifrado en tránsito por redes abiertas | TLS |
| Acceso restringido por necesidad de conocer; MFA para accesos al entorno | Roles, PAM, MFA para administradores |
| Registro de accesos a datos de titulares y acciones administrativas; revisión | Auditoría del motor + SIEM + revisión diaria (automatizada) |
| Segmentación del entorno de datos de titulares | Bases de datos de tarjetas aisladas en red y en cuentas/proyectos |
| Gestión de vulnerabilidades y configuración segura | Parches, líneas base (S72D1) |

### 4.2 Requisitos de protección de datos relevantes para bases de datos

| Principio / obligación | Implantación técnica |
|---|---|
| Minimización | Solo las columnas necesarias; sin copias innecesarias |
| Limitación del plazo de conservación | Retención y eliminación automatizadas |
| Integridad y confidencialidad | Cifrado, control de accesos, auditoría, backups |
| Protección de datos desde el diseño y por defecto | Seudonimización, enmascaramiento en no producción, RLS (día 4) |
| Responsabilidad proactiva | Registro de actividades de tratamiento, evaluaciones de impacto (EIPD), evidencias |
| Notificación de brechas (72 h a la autoridad) | Detección, auditoría para delimitar el alcance (S70D2) |
| Derechos de los interesados | Capacidad de localizar, exportar, rectificar y suprimir los datos de una persona |

### 4.3 Requisitos de resiliencia (DORA, NIS2) relevantes para bases de datos

| Requisito (resumen) | Implantación técnica |
|---|---|
| Gestión del riesgo TIC y continuidad | RPO/RTO definidos y probados (S51), arquitectura de alta disponibilidad (S67–S68) |
| Backups y restauración | Backups aislados e inmutables, pruebas periódicas documentadas (S51D4, S52D2) |
| Clasificación y notificación de incidentes | Proceso de incidentes con criterios de severidad alineados con la norma (S70D2) |
| Pruebas de resiliencia | Simulacros de failover y DR, pruebas de seguridad |
| Riesgo de terceros TIC | Evaluación de proveedores cloud y de soporte, estrategias de salida (S62D3), registro de contratos |

### 4.4 Excepciones y controles compensatorios

- Cuando un control no puede aplicarse (sistema heredado sin soporte de TLS, versión antigua imprescindible), se documenta una **excepción**: riesgo, **controles compensatorios** (aislamiento de red, monitorización reforzada), aprobación por el responsable del riesgo y **fecha de caducidad** (día 5).
- PCI DSS v4.0 también contempla un **enfoque personalizado** para cumplir el objetivo de un requisito por otros medios, con análisis de riesgos específico.

---

## 5. Conceptos técnicos importantes

### 5.1 Indicadores de cumplimiento

| Indicador | Uso |
|---|---|
| % de sistemas en alcance conformes con los controles | Estado general |
| Desviaciones abiertas y antigüedad | Deuda de cumplimiento |
| Excepciones vigentes y caducadas | Control de riesgos aceptados |
| Hallazgos de auditoría abiertos | Seguimiento (día 2) |
| Sistemas con datos regulados sin clasificar | Riesgo de alcance desconocido |
| Cumplimiento de plazos de retención/eliminación | Limitación del plazo de conservación |
| Tiempo de respuesta a solicitudes de derechos | Protección de datos |

### 5.2 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Cumplimiento como ejercicio anual de documentación | Controles que no funcionan entre auditorías |
| Desconocer qué sistemas tienen datos regulados | Alcance incompleto, incumplimientos ocultos |
| Olvidar copias, backups, logs y entornos de prueba | Datos regulados fuera de control |
| Asumir que la certificación del proveedor cloud cubre al cliente | Configuración propia sin evidencias |
| Controles distintos por norma para lo mismo | Duplicación de esfuerzo y de auditorías |
| Excepciones permanentes | Riesgo aceptado indefinidamente |
| Retención indefinida "por si acaso" | Incumplimiento de la limitación del plazo y mayor impacto de brechas |
| Enviar datos personales a soporte externo sin control | Transferencias no autorizadas |

### 5.3 El DBA en el cumplimiento

- Identifica qué bases de datos contienen datos regulados y colabora en su **clasificación**.
- Implanta los **controles técnicos** como parte de la plataforma estándar (por defecto, no por petición).
- Automatiza la **verificación y las evidencias**.
- Señala **riesgos y excepciones** con controles compensatorios.
- Diseña la **retención, eliminación y residencia** de los datos en todas sus copias.
- Participa en **evaluaciones de impacto** y revisiones de arquitectura de nuevos tratamientos.

### 5.4 Relación con otras prácticas

| Práctica | Relación |
|---|---|
| Seguridad (día 1) | Fuente de la mayoría de controles técnicos |
| Auditorías (día 2) | Verificación del cumplimiento |
| Protección de datos (día 4) | Obligaciones de privacidad en detalle |
| Riesgos (día 5) | Las normas exigen gestión de riesgos; las excepciones son riesgos aceptados |
| Incidentes (S70) | Plazos de notificación regulatoria |
| Documentación (S71D5) | Políticas, procedimientos, registros |

---

## 6. Ejemplos ilustrativos

### 6.1 Ficha de cumplimiento de una base de datos

```yaml
base_de_datos: pg-clientes-prod
servicio: clientes
propietario_datos: Dirección Comercial
clasificacion: confidencial (datos personales; sin datos de tarjeta — tokenizados en el proveedor de pagos)
normas_aplicables:
  - RGPD / ley nacional de protección de datos (responsable del tratamiento: la organización)
  - DORA (entidad financiera) — sistema clasificado como soporte de función importante
  - ISO/IEC 27001 (dentro del alcance del SGSI)
controles_clave:
  cifrado_reposo: "volumen cifrado con clave KMS gestionada por el cliente"
  cifrado_transito: "hostssl obligatorio, TLS 1.2+"
  accesos: "roles por función; personas vía IdP con MFA; privilegiados vía PAM/JIT"
  auditoria: "pgaudit (role, ddl, read en tablas clasificadas) → SIEM, retención 1 año"
  backups: "pgBackRest cifrado, copia inmutable en otra región de la UE, prueba mensual"
  retencion: "clientes inactivos anonimizados a los 6 años (trabajo mensual); backups 35 días"
  residencia: "producción y DR en regiones de la UE; sin copias fuera de la UE"
  no_produccion: "datos enmascarados (día 4); prohibidas copias de producción sin enmascarar"
excepciones: []
ultima_revision: 2026-11-20
```

**Qué representa:** una vista por base de datos que une clasificación, normas aplicables, controles y su implantación, retención, residencia y excepciones; facilita auditorías, evaluaciones de impacto y decisiones de cambio.

### 6.2 Reglas de cumplimiento como código (OPA/Rego sobre un plan de Terraform)

```rego
package bd.cumplimiento

deny[msg] {
  r := input.resource_changes[_]
  r.type == "aws_db_instance"
  r.change.after.publicly_accessible == true
  msg := sprintf("%s: las bases de datos no pueden ser accesibles públicamente", [r.address])
}

deny[msg] {
  r := input.resource_changes[_]
  r.type == "aws_db_instance"
  not r.change.after.storage_encrypted
  msg := sprintf("%s: el almacenamiento debe estar cifrado", [r.address])
}

deny[msg] {
  r := input.resource_changes[_]
  r.type == "aws_db_instance"
  r.change.after.backup_retention_period < 35
  msg := sprintf("%s: la retención de backups debe ser de al menos 35 días", [r.address])
}
```

**Qué representa:** los controles se evalúan **antes** de crear o modificar recursos (en la canalización de Terraform, S63): una configuración no conforme no llega a producción; el historial de evaluaciones sirve como evidencia. La sintaxis corresponde al estilo clásico de Rego; las versiones recientes de OPA usan una sintaxis algo distinta (`deny contains msg if { ... }`).

### 6.3 Verificación de controles en el motor

```sql
-- PostgreSQL: conexiones actuales sin TLS (deberían ser solo locales)
SELECT a.pid, a.usename, a.client_addr, s.ssl, s.version
FROM   pg_stat_activity a JOIN pg_stat_ssl s USING (pid)
WHERE  a.client_addr IS NOT NULL AND NOT s.ssl;

-- PostgreSQL: auditoría configurada
SELECT name, setting FROM pg_settings WHERE name IN ('shared_preload_libraries', 'pgaudit.log', 'log_connections');
```

```sql
-- Oracle: estado del keystore de TDE y tablespaces cifrados
SELECT wrl_type, status, wallet_type FROM v$encryption_wallet;
SELECT tablespace_name, encrypted FROM dba_tablespaces ORDER BY 1;
-- Oracle: sesiones de usuario SIN cifrado nativo de red activo (las conexiones locales y las TLS también aparecen)
-- El cifrado activo muestra el algoritmo: 'AES256 Encryption service adapter for Linux...'
-- La línea 'Encryption service for Linux...' solo indica que el servicio está disponible
SELECT s.sid, s.username, s.machine
FROM   v$session s
WHERE  s.type = 'USER'
  AND  NOT EXISTS (SELECT 1 FROM v$session_connect_info c
                   WHERE  c.sid = s.sid AND c.serial# = s.serial#
                     AND  c.network_service_banner LIKE '%Encryption service adapter%');
-- Oracle: protocolo de la sesión actual ('tcps' si usa TLS)
SELECT SYS_CONTEXT('USERENV', 'NETWORK_PROTOCOL') AS protocolo FROM dual;
```

**Qué representa:** comprobaciones automatizables que demuestran que los controles exigidos (cifrado en tránsito y en reposo, auditoría) están activos; ejecutadas periódicamente en toda la flota, alimentan el panel de cumplimiento.

### 6.4 Retención y anonimización automatizadas

```sql
-- PostgreSQL: anonimizar clientes inactivos desde hace más de 6 años (por lotes)
WITH lote AS (
  SELECT cliente_id FROM clientes
  WHERE  ultima_actividad < now() - interval '6 years' AND NOT anonimizado AND NOT bloqueo_legal
  LIMIT  5000 FOR UPDATE SKIP LOCKED)
UPDATE clientes c
SET    nombre = 'ANONIMIZADO', email = NULL, telefono = NULL, direccion = NULL,
       fecha_nacimiento = date_trunc('year', c.fecha_nacimiento)::date,   -- generalización
       anonimizado = true, anonimizado_en = now()
FROM   lote WHERE c.cliente_id = lote.cliente_id;
```

**Qué representa:** la limitación del plazo de conservación implantada como proceso automático, por lotes (S71D1), respetando los bloqueos legales y conservando datos agregables (año de nacimiento) sin identificar a la persona. La anonimización real exige analizar también otras tablas, réplicas, DW y la posibilidad de reidentificación (día 4); los backups caducan según su retención.

### 6.5 Excepción con controles compensatorios

```text
 EXCEPCIÓN EXC-2026-014 — Sistema heredado de facturación (Oracle 12.2, sin soporte estándar)
 Control incumplido: versiones con soporte y parches de seguridad en plazo (política de parches §2)
 Motivo: aplicación de un tercero certificada solo en 12.2; migración prevista con la nueva versión del producto (T3 2027)
 Riesgo: vulnerabilidades sin corregir; valoración residual MEDIA tras controles compensatorios
 Controles compensatorios: red aislada (solo accesible desde los servidores de aplicación), sin acceso a Internet,
   auditoría de todas las sesiones al SIEM con revisión semanal, cuentas privilegiadas solo vía PAM,
   backups inmutables diarios, evaluación trimestral de vulnerabilidades.
 Aprobado por: responsable del servicio de facturación y CISO — 2026-10-02
 Caducidad: 2027-09-30 (revisión trimestral del plan de migración)
```

**Qué representa:** el incumplimiento no se oculta: se documenta, se mitiga con controles compensatorios, lo aprueba quien tiene autoridad para aceptar el riesgo y caduca, obligando a revisarlo (día 5).

---

## 7. Controles de cumplimiento en PostgreSQL y Oracle

| Requisito | PostgreSQL | Oracle |
|---|---|---|
| Cifrado en reposo | Cifrado de volumen/sistema de archivos o del servicio gestionado; TDE en distribuciones comerciales | **TDE** (Advanced Security; incluido en ciertos servicios cloud) |
| Cifrado en tránsito | TLS (`hostssl`) | TLS (TCPS) o cifrado nativo de Oracle Net |
| Cifrado/protección de columnas | pgcrypto, tokenización externa | TDE de columnas, Data Redaction, tokenización externa |
| Auditoría | pgaudit | Unified Auditing |
| Control de acceso fino | RLS, privilegios de columna | VPD, Label Security, Database Vault |
| Evaluación de conformidad | CIS Benchmark, escáneres | DBSAT, Data Safe, CIS Benchmark |
| Retención/eliminación | Particionado, trabajos programados (pg_cron) | Particionado, ILM/ADO, `DBMS_SCHEDULER` |

---

## 8. Enfoque profesional DBA

- **Conocer qué normas aplican** a cada base de datos a partir de la clasificación de sus datos.
- **Traducir requisitos en controles técnicos** estándar de la plataforma, aplicados por defecto.
- **Usar un marco de controles unificado** para cumplir varias normas con los mismos controles.
- **Reducir el alcance** (tokenización, segmentación, minimización).
- **Considerar todas las copias** (réplicas, backups, DW, pruebas, logs, soporte externo).
- **Automatizar** la prevención, la verificación y las evidencias (cumplimiento como código).
- **Gestionar retención, eliminación y residencia** de forma demostrable.
- **Documentar excepciones** con controles compensatorios y caducidad.

---

## 9. Consideraciones técnicas

- **La interpretación jurídica** corresponde a los responsables legales y de cumplimiento.
- **Las certificaciones del proveedor cloud** cubren solo su parte de la responsabilidad compartida.
- **Las normas evolucionan** (versiones de PCI DSS, transposición de NIS2, actos delegados de DORA): seguir sus actualizaciones.
- **TDE, Data Redaction y Database Vault** tienen requisitos de licencia en Oracle.
- **La supresión en backups** requiere procedimientos documentados.
- **Los plazos de notificación** de incidentes comienzan cuando se tiene constancia, no cuando se termina el análisis.

---

## 10. Resumen conceptual

- **Cumplimiento**: conocer, aplicar y demostrar el respeto a leyes, normas, contratos y políticas.
- **Panorama**: protección de datos (RGPD y leyes nacionales), NIS2, DORA, PCI DSS v4.0, SOX, salud, ENS, ISO 27001/SOC 2, retención.
- **Cadena**: norma → política → estándar → control → evidencia → verificación; **marco unificado** y mapeo entre normas.
- **Alcance**: inventario y clasificación, reducción del alcance, copias y derivados.
- **Nube**: responsabilidad compartida; **residencia** y transferencias; **retención y eliminación**.
- **Cumplimiento continuo y como código**; **excepciones** con controles compensatorios y caducidad.

---

## 11. Referencias y documentación

- [Reglamento (UE) 2016/679 — RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Directiva (UE) 2022/2555 — NIS2](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- [Reglamento (UE) 2022/2554 — DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
- [PCI Security Standards Council — PCI DSS v4.0](https://www.pcisecuritystandards.org/)
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [Open Policy Agent — documentación](https://www.openpolicyagent.org/docs/latest/)
- [Oracle Database Security Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [PostgreSQL — Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
