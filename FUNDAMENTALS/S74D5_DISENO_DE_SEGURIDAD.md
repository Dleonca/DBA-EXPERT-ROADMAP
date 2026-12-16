# Semana 74 · Día 5 — Proyecto final: Diseño de seguridad

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** 5 de 5 de la semana de diseño (Requerimientos → Arquitectura → Dimensionamiento → Selección de motores → **Diseño de seguridad**)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica al proyecto lo estudiado en S65 (controles técnicos) y S72 (seguridad empresarial, auditorías, cumplimiento, protección de datos y riesgos).

---

## 1. Objetivo de la fase

Diseñar los **controles de seguridad y protección de datos** de la plataforma, derivados de la clasificación de los datos, de las normas aplicables (S74D1 §6.5), de las amenazas y de la arquitectura (S74D2) y los motores elegidos (S74D4), de forma que:

- cada requerimiento de seguridad y cumplimiento tenga un **control** concreto, implantable en PostgreSQL y en Oracle;
- los controles sean **verificables** (evidencias para la auditoría de S77D3);
- los riesgos residuales estén **identificados y aceptados** por sus propietarios.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido mínimo |
|---|---|---|
| E5.1 | **Clasificación de datos por base de datos** | Categorías, columnas sensibles, normas aplicables |
| E5.2 | **Modelo de amenazas** | Activos, amenazas, vectores y controles por sistema |
| E5.3 | **Arquitectura de red y segmentación** | Zonas, flujos permitidos, puntos de acceso administrativo |
| E5.4 | **Modelo de identidades y accesos** | Roles, cuentas de servicio, acceso privilegiado, autenticación |
| E5.5 | **Cifrado y gestión de claves y secretos** | En reposo, en tránsito, backups; KMS, rotación |
| E5.6 | **Auditoría, registro y detección** | Qué se audita, dónde se envía, casos de uso del SIEM |
| E5.7 | **Protección de datos** | Minimización, enmascaramiento, seudonimización, retención, derechos, transferencias |
| E5.8 | **Línea base de configuración y parches** | Controles verificables por motor |
| E5.9 | **Matriz de cumplimiento** | Requisito normativo → control → evidencia |
| E5.10 | **Riesgos residuales y excepciones** | Con propietario y caducidad |

---

## 3. Método paso a paso

### Paso 1 — Clasificar los datos

A partir de E1.5 y del inventario de esquemas: qué tablas y columnas contienen datos personales, financieros, de tarjeta, categorías especiales; quién es el propietario; qué normas aplican (S72D4).

### Paso 2 — Modelar amenazas

Para cada sistema: activos (datos, credenciales, backups), actores (atacante externo, interno, proveedor), vectores (credenciales robadas, inyección SQL, configuración expuesta, ransomware, copias en no producción) y controles (S72D1 §2.4). STRIDE es una ayuda útil para sistematizar.

### Paso 3 — Diseñar controles por capas

Red → identidad y acceso → motor → datos → detección → recuperación (S72D1 §3.1), aplicando mínimo privilegio, separación de funciones, defensa en profundidad y confianza cero.

### Paso 4 — Concretar por motor

Cada control con su implantación en PostgreSQL y en Oracle (y las licencias que requiere).

### Paso 5 — Mapear contra normas y requerimientos

Matriz de cumplimiento (S72D3): requisito → control → evidencia → responsable → frecuencia.

### Paso 6 — Evaluar riesgo residual

Riesgos que quedan tras los controles; aceptación por el propietario o controles adicionales (S72D5).

---

## 4. Plantillas

### 4.1 Ficha de control

```text
ID:            CTL-ACC-03
Control:       Acceso administrativo a bases de datos solo mediante PAM con acceso temporal y MFA
Requisitos:    RNF-SEG-02, PCI DSS (MFA para administración), ISO 27001 A.8.2, DORA (gestión de accesos)
Implantación:  PostgreSQL: superusuario y roles operativos solo vía PAM; pg_hba restringido a bastiones
               Oracle: SYSDBA/SYSBACKUP/SYSDG solo vía PAM; cuentas nominales con perfiles
Evidencia:     Informe de sesiones PAM + alerta SIEM de conexiones privilegiadas sin sesión PAM (cero)
Frecuencia:    Continua; revisión mensual
Responsable:   Seguridad (PAM) / DBA (configuración)
```

### 4.2 Matriz de cumplimiento

| Requisito | Control(es) | Evidencia | Responsable | Frecuencia |
|---|---|---|---|---|
| ... | CTL-... | ... | ... | ... |

---

## 5. Ejemplo resuelto: diseño de seguridad de Grupo Veltara

### 5.1 Clasificación de datos (E5.1)

| Base de datos | Nivel | Datos sensibles (ejemplos de columnas) | Normas |
|---|---|---|---|
| `clientes-{eu,latam}` | Confidencial | `nombre`, `email`, `telefono`, `direccion`, `fecha_nacimiento`, `documento_identidad`, consentimientos | RGPD, leyes de México y Colombia, normativa portuguesa |
| `pedidos-{eu,latam}` | Confidencial | Direcciones de envío, importes, **token de pago** (sin PAN) | RGPD y equivalentes; fuera del alcance de PCI DSS por tokenización |
| `fidelizacion-{eu,latam}` | Confidencial | Identificador de cliente, hábitos de compra (perfilado) | RGPD (perfilado y consentimiento) |
| `inventario`, `catalogo` | Interno | Sin datos personales | ISO 27001 |
| `tpv-ingesta` | Confidencial | Tickets con identificador de fidelización; últimos 4 dígitos de tarjeta | RGPD; PCI DSS: sin PAN completo |
| `tar` | **Restringido** | Cuentas de tarjeta, movimientos, datos de solvencia; **PAN cifrado** | DORA, PCI DSS (entorno de titulares de tarjeta), RGPD, normativa bancaria |
| `erp` | Confidencial | Datos financieros, proveedores, nóminas agregadas | Normativa mercantil y fiscal, controles internos |
| `dwh` | Confidencial | Clientes **seudonimizados**, ventas, riesgos agregados | RGPD |

### 5.2 Modelo de amenazas (E5.2, extracto)

| Amenaza | Sistemas | Controles principales |
|---|---|---|
| Robo de datos de clientes con credenciales de aplicación comprometidas | CLI, PED, FID | Mínimo privilegio (sin acceso masivo innecesario), límites de conexión, detección de lecturas masivas en el SIEM, cifrado, segmentación |
| Inyección SQL en la web | PED, CAT | Consultas parametrizadas (requisito de desarrollo), cuenta de aplicación sin DDL ni acceso a otros esquemas |
| Ransomware que alcanza bases de datos y backups | Todos | Backups inmutables en otra cuenta/ubicación (S51D4), PAM, MFA, segmentación de la red de backups |
| Abuso interno de administradores | TAR, CLI | Separación de funciones, auditoría fuera del alcance del DBA, PAM con grabación, Database Vault en TAR (evaluado) |
| Exposición en entornos no productivos | CLI, PED, TAR | Prohibición de copias sin enmascarar; enmascaramiento verificado (S72D4) |
| Configuración insegura en la nube | Bases de datos en la nube | Políticas como código (sin IP pública, cifrado obligatorio), CSPM (S72D3) |
| Compromiso de un proveedor TIC | TAR, nube | Gestión de riesgo de terceros (DORA), cifrado con claves propias, estrategia de salida (S74D4: portabilidad) |
| Intercepción de tráfico en enlaces | Replicación, CDC, aplicaciones | TLS obligatorio en todas las conexiones de bases de datos; cifrado de enlaces |

### 5.3 Red y segmentación (E5.3)

```text
 Nube UE-1 / MX-1 / UE-2 (por región)
  ├─ Subred de aplicaciones ──(puertos de BD solo hacia el pooler)──► Subred de datos (pooler, PostgreSQL, DCS)
  ├─ Subred de administración (bastiones + PAM) ──(SSH/psql vía PAM)──► Subred de datos
  ├─ Subred de datos ──(replicación: solo entre nodos del clúster y hacia la región DR)──►
  └─ Subred de datos ──(backups)──► almacenamiento de objetos vía endpoint privado (bloqueo de objetos)
 CPD1/CPD2
  ├─ Zona TAR (entorno de titulares de tarjeta, segmentada): solo desde aplicaciones del core y procesador de tarjetas
  ├─ Zona ERP/DWH
  └─ Enlaces dedicados con la nube: solo flujos de CDC y lotes definidos (S74D2 §5.4)
 Sin direcciones públicas en ninguna base de datos; reglas de denegación por defecto; flujos documentados y revisados
```

### 5.4 Identidades y accesos (E5.4)

| Tipo de cuenta | PostgreSQL | Oracle | Control |
|---|---|---|---|
| Propietario del esquema | Rol `NOLOGIN` propietario de los objetos | Esquema sin sesión directa (cuenta bloqueada / *schema-only account* en 18c+) | Nadie se conecta como propietario en el día a día |
| Aplicación | Un rol `LOGIN` por servicio, solo DML sobre su esquema, `CONNECTION LIMIT`, `statement_timeout` (S72D1 §6.1) | Usuario por servicio con privilegios mínimos (sin `ANY`) | Credenciales en el gestor de secretos, rotación trimestral automatizada |
| Personas (DBA, soporte) | Cuentas nominales autenticadas contra el directorio (LDAP/Kerberos) o IAM del proveedor; roles operativos (`pg_monitor`, `pg_signal_backend`) | Cuentas nominales con autenticación centralizada; privilegios administrativos específicos (`SYSBACKUP`, `SYSDG`, `SYSKM`) | MFA; sin superusuario permanente |
| Privilegiadas (superusuario, `SYS`) | Solo mediante PAM con acceso temporal y aprobación | Ídem | Grabación de sesiones; alerta de uso fuera de PAM |
| Replicación, backup, monitorización | Roles dedicados (`REPLICATION`, `pg_monitor`) con certificados | Usuarios dedicados (`SYSBACKUP` para RMAN, monitorización de solo lectura) | Credenciales en el gestor de secretos |
| Analistas del DW | — | Roles por área con acceso a vistas seudonimizadas | Revisión semestral |

Procesos: altas/bajas integradas con el directorio corporativo; **revisiones de acceso trimestrales** para cuentas privilegiadas y semestrales para el resto (S72D2 §4.3); acceso de emergencia sellado y auditado.

### 5.5 Cifrado, claves y secretos (E5.5)

| Ámbito | PostgreSQL (nube) | Oracle (CPD) |
|---|---|---|
| En reposo | Cifrado de volúmenes y de backups con claves gestionadas por el cliente en el KMS del proveedor | **TDE** de tablespaces en TAR (requerido por PCI DSS/DORA; licencia Advanced Security, a incluir en el coste) y cifrado de backups RMAN; ERP y DWH: cifrado de almacenamiento y de backups (TDE evaluado frente a coste) |
| Columnas especialmente sensibles | Documento de identidad: cifrado en la aplicación o con clave del KMS (S65D1) | PAN en TAR: cifrado por el paquete del fabricante + TDE |
| En tránsito | `hostssl` obligatorio, TLS 1.2+, certificados de la CA interna, `sslmode=verify-full` en clientes y replicación (S65D2) | TCPS o cifrado nativo de Oracle Net obligatorio |
| Claves | KMS con rotación anual y separación de funciones (los DBA no administran las claves) | Keystore de TDE (o gestión externa de claves) con `SYSKM` separado |
| Secretos | Gestor de secretos corporativo; credenciales dinámicas donde sea posible (S65D5) | Ídem (incluidas contraseñas de servicios y cartera para scripts) |

### 5.6 Auditoría, registro y detección (E5.6)

| Qué se audita | PostgreSQL (pgaudit) | Oracle (Unified Auditing) |
|---|---|---|
| Conexiones y fallos de autenticación | `log_connections`, `log_disconnections` | Política de inicio de sesión |
| Cambios de privilegios y roles | `pgaudit.log = 'role'` | `GRANT`, `REVOKE`, `ALTER USER` |
| DDL | `pgaudit.log` incluye `ddl` | Acciones DDL |
| Acceso a datos sensibles | Auditoría de objetos (`pgaudit.role`) en tablas clasificadas de `clientes` | Políticas sobre tablas de TAR y datos personales |
| Acciones de administradores | Toda la actividad de roles privilegiados | Auditoría de usuarios administrativos (siempre activa para `SYS` en Unified Auditing) |
| Exportaciones | `COPY ... TO` | Data Pump |

Destino: SIEM corporativo (fuera del alcance de los DBA), retención 1 año en línea y 5 años archivada para TAR. Casos de uso de detección según S72D1 §6.4 (uso privilegiado sin PAM, lecturas masivas, cambios de privilegios sin cambio aprobado, desactivación de auditoría, fuerza bruta, exportaciones no programadas).

### 5.7 Protección de datos (E5.7)

| Requisito | Diseño |
|---|---|
| Minimización | Revisión de columnas de `clientes` en la migración desde VELCORE: se eliminan 7 campos sin finalidad vigente |
| Entornos no productivos | Copias de producción solo enmascaradas (extensión de enmascaramiento en PostgreSQL; Data Masking o proceso propio en Oracle), verificación automática; datos sintéticos para desarrollo (S72D4) |
| Seudonimización en el DW | Identificadores de cliente sustituidos por HMAC con clave en el gestor de secretos (S72D4 §6.5) |
| Acceso fino | RLS en `clientes` para el centro de atención por país; vistas enmascaradas para soporte |
| Retención | Anonimización de clientes inactivos a los 6 años (trabajo mensual por lotes, S72D3 §6.4); pedidos archivados a los 3 años; tickets TPV eliminados a los 30 días (particiones) |
| Derechos de los interesados | Servicio de exportación y supresión por cliente sobre `clientes`, `pedidos`, `fidelizacion` y propagación al DW |
| Transferencias internacionales | DR de las bases de datos LATAM en UE-2 y réplicas de lectura del catálogo (sin datos personales): **validación del DPO** con base legal y garantías (ADR-002); datos de clientes de la UE no se replican fuera de la UE |
| Logs | `log_parameter_max_length` limitado; sin parámetros completos de consultas en logs enviados al SIEM |
| Brechas | Procedimiento conjunto con el SOC y el DPO; clasificación SEV y plazos (S70D2) |

### 5.8 Línea base y parches (E5.8)

| Control | Verificación automática |
|---|---|
| CIS Benchmark adaptado (PostgreSQL y Oracle) | Escaneo semanal; conformidad ≥ 98 % |
| TLS obligatorio, SCRAM, sin `trust` remoto (PostgreSQL) | Comprobación de `pg_hba.conf` y `password_encryption` |
| Perfiles de contraseña, cuentas por defecto bloqueadas (Oracle) | DBSAT trimestral |
| pgaudit / Unified Auditing activos y enviando al SIEM | Comprobación diaria + alerta si se interrumpe el flujo |
| Parches: PostgreSQL última versión menor; Oracle Release Update trimestral | Plazos de S72D1 §6.5 (críticos ≤ 14–30 días); actualización *rolling* con switchover |
| Sin acceso público y cifrado activado (nube) | Políticas como código en la canalización de infraestructura (S72D3 §6.2) |

### 5.9 Matriz de cumplimiento (E5.9, extracto)

| Requisito | Control | Evidencia |
|---|---|---|
| RGPD art. 32 — cifrado y confidencialidad | CTL-CIF-01 (reposo), CTL-CIF-02 (tránsito) | Informe de conformidad; `pg_stat_ssl`; estado del keystore |
| RGPD art. 5.1.e — limitación del plazo de conservación | CTL-RET-01 (anonimización a 6 años) | Registros del trabajo mensual |
| PCI DSS req. 3 — protección del PAN almacenado (TAR) | TDE + cifrado del paquete; tokenización en PED/TPV | Configuración TDE; revisión del esquema de PED sin PAN |
| PCI DSS req. 8 — MFA para administración | CTL-ACC-03 (PAM + MFA) | Informe PAM + alertas SIEM |
| PCI DSS req. 10 — registro y revisión | CTL-AUD-01 | Casos de uso del SIEM y revisiones |
| DORA — gestión de riesgo TIC, continuidad y pruebas | Arquitectura de S74D2 (TAR RPO 0 CPD, DR Barcelona) + pruebas S77D2 | Informes de pruebas de failover y restauración |
| DORA — riesgo de terceros TIC | Evaluación del proveedor cloud y de los fabricantes; estrategia de salida | Registro de proveedores y contratos |
| ISO 27001 A.8.13 — backups | Backups inmutables y pruebas mensuales | Informes de backup y restauración |
| ISO 27001 A.8.32 — gestión de cambios | Migraciones en CI/CD con revisión (S71D1) | Registro de cambios conciliado con auditoría DDL |

### 5.10 Riesgos residuales y excepciones (E5.10)

| ID | Riesgo residual | Valoración | Tratamiento | Propietario |
|---|---|---|---|---|
| RR-01 | DBA con acceso técnico a datos de clientes en PostgreSQL (sin equivalente nativo a Database Vault) | Medio | Aceptar con controles compensatorios: PAM, grabación, auditoría al SIEM, revisión mensual | CISO / DPO |
| RR-02 | Transferencia internacional de datos LATAM a UE-2 para DR | Medio | Mitigar: validación legal y garantías contractuales; cifrado con claves propias | DPO |
| RR-03 | TDE no aplicado en ERP y DWH (solo cifrado de almacenamiento y backups) | Bajo–medio | Aceptar con revisión anual (coste de Advanced Security frente a riesgo) | Dir. Financiera / CISO |
| RR-04 | Plataforma PostgreSQL autogestionada: parches dependen del equipo | Medio | Mitigar: automatización y plazos con indicadores (S72D1 §5.1) | Responsable de plataforma |

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Basado en la clasificación | Cada base de datos tiene nivel y controles proporcionales |
| Amenazas cubiertas | Cada amenaza relevante tiene controles en varias capas |
| Concreción por motor | Cada control tiene implantación en PostgreSQL y en Oracle, con licencias identificadas |
| Mínimo privilegio y separación de funciones | Modelo de cuentas sin superusuarios permanentes ni cuentas compartidas |
| Detección | Auditoría fuera del alcance de los administradores, con casos de uso |
| Protección de datos | Minimización, no producción, seudonimización, retención, derechos, transferencias |
| Cumplimiento trazable | Matriz requisito → control → evidencia |
| Riesgos residuales | Identificados, valorados y con propietario |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Diseñar la seguridad al final o como lista genérica | Controles no proporcionales ni verificables |
| Controles sin implantación concreta por motor | Brechas entre el diseño y la realidad |
| Olvidar backups, réplicas, DR, logs y no producción | Datos expuestos fuera del sistema principal |
| Asumir controles con licencia (TDE, Database Vault) sin presupuestarlos | Diseño inviable o coste no previsto |
| Auditoría local que los DBA pueden modificar | Sin evidencia ante abuso interno |
| No evaluar transferencias internacionales del DR | Incumplimiento normativo |
| Riesgos residuales sin aceptación formal | Responsabilidad difusa |

---

## 8. Conexión con las siguientes fases

| Fase | Qué toma de esta |
|---|---|
| S74D6 Diseño técnico | Consolidación de las cinco fases en el documento de diseño técnico aprobado |
| S75D1–D3 | Configuración segura, modelo de roles, enmascaramiento en la migración |
| S76D5 Monitoreo | Integración con el SIEM y alertas de seguridad |
| S77D3 Auditoría | Verificación de los controles con la matriz de cumplimiento |
| S78D5 Defensa técnica | Justificación del diseño de seguridad |

---

## 9. Referencias del curso y documentación

- Cifrado, certificados, auditoría, hardening y secretos: S65D1–S65D5
- Seguridad empresarial, auditorías, cumplimiento, protección de datos y riesgos: S72D1–S72D5
- Clasificación de incidentes de seguridad: S70D2
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [PostgreSQL — Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
- [pgAudit](https://github.com/pgaudit/pgaudit)
- [Oracle Database Security Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database Advanced Security Guide 19c (TDE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [PCI Security Standards Council — PCI DSS v4.0](https://www.pcisecuritystandards.org/)
