# Semana 72 · Día 2 — DBA Senior: Auditorías

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Las auditorías como proceso de verificación independiente de una plataforma de bases de datos: tipos (internas, externas, de certificación, regulatorias, de licencias), ciclo de vida, controles generales de TI, evidencias que aporta el DBA, muestreo, hallazgos y planes de acción, preparación continua y automatización de evidencias
> **Tecnologías:** Marcos de auditoría (ISO 19011, ISO/IEC 27001, SOC 2, controles generales de TI para SOX, PCI DSS); evidencias de PostgreSQL 14–18 (pgaudit, catálogo, pgBackRest) y Oracle Database 19c/23ai (Unified Auditing, RMAN, `DBA_FEATURE_USAGE_STATISTICS`); herramientas GRC. La **auditoría técnica del motor** (registro de eventos) se estudió en **S65D3**; aquí se trata la auditoría como **proceso de verificación**.

---

## 1. Introducción

### 1.1 Definición

Una **auditoría** es un **examen sistemático, independiente y documentado** para obtener evidencias y evaluarlas de forma objetiva, con el fin de determinar en qué medida se cumplen unos **criterios** (políticas, normas, contratos, leyes). En una plataforma de bases de datos, se verifica que los controles de seguridad, operación y cumplimiento **existen, están bien diseñados y funcionan de forma efectiva** durante un periodo.

Conviene distinguir dos significados de "auditoría":

| Término | Significado |
|---|---|
| **Auditoría de base de datos** (S65D3) | Función técnica del motor que registra eventos (conexiones, DDL, accesos) |
| **Auditoría** (este tema) | Proceso de verificación realizado por auditores, que usa, entre otras, las evidencias de la auditoría técnica |

### 1.2 Propósito

- **Dar confianza** a la dirección, reguladores, clientes y socios sobre los controles.
- **Detectar debilidades** antes de que se conviertan en incidentes o sanciones.
- **Obtener o mantener certificaciones** (ISO 27001, SOC 2, PCI DSS) necesarias para el negocio.
- **Cumplir obligaciones** legales y contractuales (día 3).
- **Verificar el uso de licencias** (auditorías de fabricantes).

### 1.3 Importancia y contexto

Para un DBA senior, las auditorías son recurrentes: auditoría interna, auditoría financiera (controles de TI que soportan los estados financieros), certificaciones, clientes que auditan a su proveedor, auditorías de licencias de Oracle. Bien gestionadas, son un mecanismo de mejora; mal preparadas, consumen semanas de trabajo y generan hallazgos evitables. La clave es la **preparación continua**: operar de forma que las evidencias existan siempre.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de auditoría

| Tipo | Quién | Criterios | Ejemplos |
|---|---|---|---|
| **Interna** | Auditoría interna (tercera línea, S72D1) | Políticas internas, marcos, riesgos | Revisión anual de la gestión de accesos a bases de datos |
| **Externa financiera** | Auditor de cuentas | Controles generales de TI (ITGC) que soportan la información financiera (SOX en empresas sujetas) | Accesos, cambios y operación de las bases de datos del ERP |
| **De certificación** | Entidad certificadora | ISO/IEC 27001, ENS, etc. | Auditoría de certificación y de seguimiento del SGSI |
| **De atestación** | Firma auditora | SOC 1/SOC 2 (informes tipo I o tipo II) | Informe SOC 2 tipo II para clientes de un servicio SaaS |
| **De cumplimiento sectorial** | Evaluador cualificado o autoevaluación | PCI DSS, normativa sanitaria o financiera | Entorno de datos de titulares de tarjeta |
| **Regulatoria** | Autoridad (protección de datos, supervisor financiero) | Ley o reglamento | Inspección tras una brecha de datos |
| **De cliente / segunda parte** | Cliente sobre su proveedor | Contrato, cuestionarios | Cuestionario de seguridad de un cliente corporativo |
| **De licencias** | Fabricante (por ejemplo, Oracle) | Contrato de licencias | Revisión del despliegue y uso de opciones |
| **Técnica / pruebas de seguridad** | Equipo interno o externo | Buenas prácticas | Pruebas de intrusión, evaluación de configuración |

### 2.2 Diseño y efectividad de los controles

| Prueba | Pregunta | Ejemplo |
|---|---|---|
| **Diseño** | ¿El control, tal como está definido, mitiga el riesgo? | ¿La política exige revisión trimestral de accesos privilegiados? |
| **Implantación** (tipo I) | ¿Existe en un momento dado? | ¿Hay un procedimiento y una herramienta? |
| **Efectividad operativa** (tipo II) | ¿Funcionó de forma consistente durante el periodo auditado? | ¿Se hicieron las cuatro revisiones trimestrales del año, con evidencia? |

Un control bien diseñado que no se ejecuta con regularidad (o no deja evidencia) es, para un auditor, un control **no efectivo**.

### 2.3 Controles generales de TI (ITGC) aplicados a bases de datos

| Dominio | Controles típicos | Evidencias del DBA |
|---|---|---|
| **Acceso lógico** | Altas/bajas autorizadas, mínimo privilegio, revisiones periódicas, cuentas privilegiadas controladas, contraseñas/autenticación | Listados de usuarios y roles, aprobaciones, revisiones firmadas, registros de PAM |
| **Gestión de cambios** | Cambios autorizados, probados y aprobados; separación entre desarrollo y producción | Registros de cambio (S71D1), *pull requests*, despliegues, auditoría DDL vinculada a cambios |
| **Operaciones** | Backups, monitorización de trabajos, gestión de incidentes | Informes de backups, pruebas de restauración (S52D2), incidentes (S70) |
| **Seguridad de la configuración** | Líneas base, parches | Informes de conformidad, historial de parches (S72D1) |
| **Registro y supervisión** | Auditoría de acciones privilegiadas y su revisión | Configuración de auditoría, envío al SIEM, revisiones de eventos |

### 2.4 Evidencias

| Atributo | Significado |
|---|---|
| **Suficiente** | Cantidad adecuada (muestras representativas del periodo) |
| **Adecuada / pertinente** | Relacionada con el control evaluado |
| **Fiable** | Generada por el sistema, con fecha, difícil de alterar; mejor que una declaración |
| **Completa** | La población de la que se extrae la muestra es completa (todos los cambios, todos los usuarios) |
| **Trazable** | Se puede reproducir: consulta usada, momento, quién la extrajo |

Tipos: **documental** (políticas, procedimientos), **registros del sistema** (logs, listados), **observación** (el auditor presencia la ejecución), **reejecución** (el auditor repite el control), **entrevista** (la menos fiable por sí sola).

### 2.5 Muestreo

- El auditor solicita la **población completa** (por ejemplo, todos los cambios en producción del año) y selecciona una **muestra** (por ejemplo, 25 cambios) para verificar cada uno.
- La **completitud de la población** es crítica: si el listado de cambios se extrae del sistema de tickets, el auditor puede contrastarlo con la auditoría DDL de la base de datos para comprobar que no hay cambios fuera del proceso.
- Los controles automáticos pueden probarse con muestras pequeñas (a menudo una, verificando la configuración y su invariabilidad); los manuales requieren muestras mayores.

---

## 3. Arquitectura del proceso de auditoría

### 3.1 Ciclo de vida

```text
 Planificación → Alcance y criterios → Solicitud de información (PBC) → Trabajo de campo (pruebas, entrevistas, muestras)
   → Hallazgos preliminares → Discusión con los responsables → Informe → Plan de acción → Seguimiento y cierre
```

| Fase | Papel del DBA |
|---|---|
| Planificación y alcance | Identificar sistemas en alcance (bases de datos del ERP, del entorno de tarjetas...), aclarar la arquitectura |
| Solicitud de información (*Prepared By Client*, PBC) | Preparar listados, configuraciones y evidencias con método reproducible |
| Trabajo de campo | Explicar controles, ejecutar consultas ante el auditor, aportar muestras |
| Hallazgos preliminares | Verificar los hechos, aportar contexto o evidencias adicionales |
| Plan de acción | Proponer acciones realistas con responsables y fechas |
| Seguimiento | Implantar y evidenciar la corrección |

### 3.2 Hallazgos

| Elemento | Descripción |
|---|---|
| **Condición** | Lo que se encontró ("3 de 25 cambios sin aprobación registrada") |
| **Criterio** | Lo que debería ser ("todo cambio en producción requiere aprobación previa") |
| **Causa** | Por qué ocurrió ("cambios de emergencia sin registro posterior") |
| **Efecto / riesgo** | Consecuencia potencial ("cambios no autorizados en datos financieros") |
| **Recomendación** | Acción sugerida |
| **Clasificación** | Alta/media/baja; en auditoría financiera: deficiencia, deficiencia significativa, debilidad material |
| **Respuesta de la dirección** | Acción comprometida, responsable y fecha |

### 3.3 Auditorías de licencias de Oracle

| Aspecto | Descripción |
|---|---|
| Quién | El área de servicios de licencias de Oracle (históricamente LMS, actualmente con otra denominación) o un tercero autorizado |
| Qué se revisa | Servidores donde está instalado el software, núcleos/procesadores, virtualización, ediciones, **uso de opciones y packs**, usuarios |
| Herramientas | Scripts de recogida proporcionados por el fabricante, que leen, entre otras, `DBA_FEATURE_USAGE_STATISTICS`, registro de opciones y datos del hardware |
| Riesgos habituales | Uso de packs de gestión (Diagnostics/Tuning) sin licencia, opciones activadas por defecto y usadas, virtualización que obliga a licenciar más núcleos, entornos no productivos no licenciados |
| Preparación | Inventario propio de despliegue y uso (gestión de activos de software), control del acceso a opciones, revisión periódica con el área de licencias; respuestas coordinadas por compras/legal |

### 3.4 Preparación continua (*audit readiness*)

| Práctica | Descripción |
|---|---|
| **Matriz de controles** | Cada control con su descripción, responsable, frecuencia, evidencia y ubicación |
| **Evidencias automáticas** | Informes generados periódicamente y archivados (listados de usuarios, revisiones, backups, parches, conformidad) |
| **Repositorio de evidencias** | Ubicación central, con fechas e integridad (almacenamiento inmutable o con control de versiones) |
| **Autoevaluaciones** | Pruebas internas periódicas de los controles antes de la auditoría |
| **Monitorización continua de controles** | Detección automática de fallos de control (usuario con privilegios no aprobados, backup fallido sin incidente) |
| **Calendario de auditorías** | Planificación anual de auditorías previstas |

---

## 4. Funcionamiento interno: evidencias de bases de datos

### 4.1 Evidencias habituales y su origen

| Evidencia solicitada | PostgreSQL | Oracle |
|---|---|---|
| Usuarios y roles con privilegios | `pg_roles`, `pg_auth_members`, privilegios por objeto | `DBA_USERS`, `DBA_ROLE_PRIVS`, `DBA_SYS_PRIVS`, `DBA_TAB_PRIVS` |
| Cuentas privilegiadas | Roles con `rolsuper`, `rolcreaterole`, `rolbypassrls` | Usuarios con `DBA`, privilegios `ANY`, `SYSDBA` (`V$PWFILE_USERS`) |
| Política de autenticación | `pg_hba.conf`, `password_encryption`, integración LDAP/Kerberos | Perfiles (`DBA_PROFILES`), verificación de contraseñas, autenticación externa |
| Configuración de auditoría | `pgaudit.*`, `log_*`, destino de logs | `AUDIT_UNIFIED_ENABLED_POLICIES`, `AUDIT_UNIFIED_POLICIES` |
| Registro de acciones privilegiadas | Logs de pgaudit en el SIEM | `UNIFIED_AUDIT_TRAIL` / SIEM |
| Cambios de esquema en el periodo | Auditoría DDL / disparadores de eventos, historial de migraciones (Flyway/Liquibase) | Unified Auditing de DDL, historial de migraciones |
| Backups y pruebas de restauración | pgBackRest `info`, informes de pruebas | `V$RMAN_BACKUP_JOB_DETAILS`, catálogo RMAN, informes de pruebas |
| Versión y parches | `version()`, historial de actualizaciones | `DBA_REGISTRY_SQLPATCH`, `opatch lspatches` |
| Cifrado | Configuración de cifrado de volúmenes/TLS (`pg_stat_ssl`) | `V$ENCRYPTION_WALLET`, `DBA_ENCRYPTED_COLUMNS`, tablespaces cifrados |

### 4.2 Reproducibilidad de las evidencias

- Guardar la **consulta** usada, la **fecha/hora**, el **servidor** y **quién** la ejecutó junto al resultado.
- Extraer evidencias con cuentas de solo lectura dedicadas (roles de auditoría).
- Preferir evidencias generadas automáticamente y archivadas en su momento (demuestran el estado **durante** el periodo, no solo al final).
- Las capturas de pantalla son evidencias débiles (sin contexto, fácilmente alterables): mejor exportaciones fechadas con su consulta.

### 4.3 Revisiones de acceso como control clave

```text
 Trimestralmente (privilegiados) / semestralmente (resto):
  1. Extraer usuarios y privilegios de cada base de datos en alcance (automático, con fecha)
  2. Enviar a cada propietario de datos/servicio su listado
  3. El propietario confirma o solicita retirar cada acceso (registro de la decisión)
  4. El DBA retira los accesos no confirmados (cambio registrado)
  5. Se archiva: listado original, respuestas, cambios realizados, listado final
```

Es uno de los controles más auditados y donde más hallazgos se producen (revisiones incompletas, sin evidencia de la retirada, cuentas genéricas sin propietario).

### 4.4 Comportamiento durante el trabajo de campo

| Práctica | Motivo |
|---|---|
| Responder a lo preguntado, con precisión | Evitar ampliaciones de alcance innecesarias y malentendidos |
| No improvisar evidencias ni "arreglar" sobre la marcha sin registrar | Corregir durante la auditoría está bien, pero no oculta que el control falló en el periodo |
| Canalizar solicitudes por el coordinador de la auditoría | Coherencia y seguimiento |
| Explicar controles compensatorios | Si un control falla, otro puede mitigar el riesgo |
| Transparencia | La pérdida de confianza del auditor amplía las pruebas |

---

## 5. Conceptos técnicos importantes

### 5.1 Hallazgos frecuentes en plataformas de bases de datos

| Hallazgo | Causa típica | Prevención |
|---|---|---|
| Cuentas de personas que ya no están en la organización | Bajas no integradas con RR. HH./IdP | Autenticación centralizada, revisiones |
| Cuentas genéricas compartidas para administración | Uso de `postgres`/`SYS` en el trabajo diario | PAM, cuentas nominales |
| Usuarios de aplicación con privilegios excesivos | Comodidad en el desarrollo | Modelo de roles (S72D1), análisis de privilegios |
| Cambios en producción sin registro de cambio | Cambios de emergencia, accesos directos | Proceso de emergencia, detección de cambios DDL (S71D1) |
| Auditoría desactivada o no revisada | Rendimiento, falta de recursos | Auditoría centralizada con casos de uso (S72D1) |
| Backups sin pruebas de restauración documentadas | Pruebas no planificadas | Programa de pruebas (S52D2) |
| Parches atrasados | Falta de ventanas, miedo a regresiones | Política de parches con plazos y rolling |
| Desarrolladores con acceso a producción | Falta de separación de funciones | Acceso JIT, despliegues automatizados |
| Datos de producción en entornos de pruebas | Copias sin enmascarar | Enmascaramiento (día 4) |

### 5.2 Automatización de evidencias (*continuous compliance*)

| Práctica | Ejemplo |
|---|---|
| Trabajos programados que extraen y archivan evidencias | Listado mensual de privilegios de todas las bases de datos en un almacenamiento inmutable |
| Paneles de cumplimiento | Conformidad con la línea base, backups verificados, parches |
| Alertas de fallo de control | Nuevo superusuario no aprobado, auditoría desactivada |
| Integración con herramientas GRC | La evidencia se asocia automáticamente al control |
| Políticas como código | Reglas evaluadas en cada cambio de infraestructura (S63) |

### 5.3 Errores frecuentes en la gestión de auditorías

| Error | Consecuencia |
|---|---|
| Preparar las evidencias solo cuando llega el auditor | Evidencias incompletas del periodo, trabajo urgente |
| Controles sin evidencia escrita | Controles considerados no efectivos |
| Poblaciones incompletas | Pérdida de confianza, ampliación de pruebas |
| Planes de acción irreales | Hallazgos repetidos en la siguiente auditoría |
| Tratar al auditor como adversario | Comunicación difícil, hallazgos más severos |
| No vincular hallazgos con la gestión de riesgos | Repetición del mismo problema en otros sistemas |
| Ignorar el uso de opciones de Oracle hasta la auditoría de licencias | Costes inesperados elevados |

### 5.4 Relación con otras prácticas

| Práctica | Relación |
|---|---|
| Seguridad (día 1) | Los controles auditados son, en gran parte, los del programa de seguridad |
| Cumplimiento (día 3) | Las auditorías verifican el cumplimiento |
| Protección de datos (día 4) | Auditorías de privacidad, registros de tratamiento |
| Riesgos (día 5) | Los hallazgos se incorporan al registro de riesgos |
| Cambios (S71D1) y documentación (S71D5) | Fuente principal de evidencias |

---

## 6. Ejemplos ilustrativos

### 6.1 Extracción reproducible de privilegios (PostgreSQL)

```sql
-- Evidencia: roles con capacidad de inicio de sesión y atributos privilegiados
-- Ejecutado por: rol auditor_lectura · Servidor: pg-erp-01 · Fecha: (now() en el resultado)
SELECT now() AS extraido_en, current_setting('cluster_name') AS cluster,
       r.rolname, r.rolcanlogin, r.rolsuper, r.rolcreaterole, r.rolcreatedb, r.rolbypassrls, r.rolreplication,
       r.rolvaliduntil,
       ARRAY(SELECT b.rolname FROM pg_auth_members m JOIN pg_roles b ON b.oid = m.roleid
             WHERE m.member = r.oid ORDER BY 1) AS miembro_de
FROM   pg_roles r
WHERE  r.rolname !~ '^pg_'
ORDER  BY r.rolsuper DESC, r.rolname;
```

```bash
# Exportación fechada al repositorio de evidencias (almacenamiento con retención/inmutabilidad)
psql -X -h pg-erp-01 -U auditor_lectura -d erp --csv -f evidencia_roles.sql \
  > "evidencias/2026-Q4/pg-erp-01_roles_$(date -u +%Y%m%dT%H%M%SZ).csv"
sha256sum evidencias/2026-Q4/pg-erp-01_roles_*.csv >> evidencias/2026-Q4/SHA256SUMS
```

**Qué representa:** una evidencia trazable: la propia consulta incluye fecha y servidor, se ejecuta con un rol de solo lectura, se archiva con un resumen criptográfico (integridad) y la consulta se guarda junto al resultado para poder reproducirla.

### 6.2 Evidencias de usuarios privilegiados y auditoría (Oracle)

```sql
-- Usuarios con privilegios administrativos o de sistema potentes
SELECT grantee, privilege, admin_option FROM dba_sys_privs
WHERE  (privilege LIKE '%ANY%' OR privilege IN ('ALTER SYSTEM', 'ALTER USER', 'CREATE USER', 'DROP USER'))
  AND  grantee NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
ORDER  BY grantee, privilege;

SELECT grantee, granted_role FROM dba_role_privs WHERE granted_role IN ('DBA', 'DATAPUMP_EXP_FULL_DATABASE', 'IMP_FULL_DATABASE');
SELECT username, sysdba, sysoper, sysbackup, sysdg, syskm FROM v$pwfile_users;

-- Políticas de auditoría activas
SELECT policy_name, enabled_option, entity_name, success, failure FROM audit_unified_enabled_policies;
```

**Qué representa:** las consultas que responden a las preguntas habituales del auditor sobre accesos privilegiados y registro de actividad; se completan con la evidencia de que los eventos llegan al SIEM y de que alguien los revisa. Los paréntesis de la primera consulta son necesarios: `AND` tiene precedencia sobre `OR`, y sin ellos la exclusión de usuarios mantenidos por Oracle solo se aplicaría a una de las condiciones. La consulta no incluye los privilegios recibidos a través de roles (se completan con `DBA_ROLE_PRIVS`).

### 6.3 Matriz de controles (extracto)

| ID | Control | Frecuencia | Responsable | Evidencia | Ubicación |
|---|---|---|---|---|---|
| DB-AC-01 | Altas de acceso a BD de producción con aprobación del propietario | Por solicitud | DBA | Ticket aprobado + cambio | ITSM |
| DB-AC-02 | Revisión de accesos privilegiados | Trimestral | Propietarios + DBA | Listado, respuestas, retiradas | Repositorio de evidencias |
| DB-AC-03 | Uso de cuentas privilegiadas solo vía PAM | Continuo | Seguridad | Informe de sesiones PAM + alertas SIEM sin excepciones | SIEM |
| DB-CM-01 | Cambios en producción autorizados | Por cambio | Responsable de cambios | Registro de cambio + auditoría DDL conciliada | ITSM + SIEM |
| DB-OP-01 | Backups completados y verificados | Diario | DBA | Informe de pgBackRest/RMAN | Repositorio |
| DB-OP-02 | Prueba de restauración | Mensual | DBA | Informe de prueba (S52D2) | Repositorio |
| DB-SC-01 | Conformidad con la línea base | Semanal | DBA | Informe automático (S72D1) | Panel de cumplimiento |
| DB-SC-02 | Parches en plazo | Mensual | DBA | Informe de versiones y excepciones | Repositorio |

**Qué representa:** la base de la preparación continua: cada control tiene frecuencia, responsable, evidencia y ubicación conocidas; ante una auditoría, la respuesta a "muéstreme el control DB-AC-02 del tercer trimestre" es inmediata.

### 6.4 Conciliación de cambios DDL con registros de cambio

```sql
-- PostgreSQL: DDL registrados por pgaudit (importados del SIEM a una tabla de análisis) sin cambio asociado
SELECT a.momento, a.usuario, a.comando, a.objeto
FROM   auditoria.ddl_prod a
LEFT   JOIN cambios.registro c
       ON a.momento BETWEEN c.inicio_ventana AND c.fin_ventana AND a.servidor = ANY (c.servidores)
WHERE  a.momento >= DATE '2026-01-01' AND c.id IS NULL
ORDER  BY a.momento;
```

**Qué representa:** la prueba de completitud que un auditor puede realizar (o que el equipo realiza antes que él): toda acción DDL en producción debe corresponder a un cambio autorizado; los resultados son cambios no autorizados o errores de registro que hay que explicar. La estructura de las tablas es ilustrativa.

### 6.5 Hallazgo y plan de acción

```text
 HALLAZGO AUD-2026-07 — Prioridad: MEDIA
 Condición: en la revisión de accesos del T3, 4 de 31 cuentas con privilegios de escritura en la base de datos de
            nóminas correspondían a personas que habían cambiado de departamento entre 2 y 5 meses antes.
 Criterio: Política de control de accesos §4.3 — los accesos se retiran en 5 días laborables tras un cambio de puesto.
 Causa: los cambios de puesto (a diferencia de las bajas) no generan una notificación automática al equipo de BD;
        las cuentas son locales de la base de datos, no gestionadas por el IdP.
 Riesgo: acceso indebido a datos personales y salariales.
 Respuesta de la dirección:
   1. Retirada inmediata de las 4 cuentas (realizado 12/11, evidencia CHG-2026-1255).
   2. Migración de la autenticación de la BD de nóminas a grupos del IdP (Kerberos/LDAP) — 31/03/2027 — Responsable DBA.
   3. Revisión mensual (en lugar de trimestral) hasta completar la acción 2 — Responsable propietario de datos.
```

**Qué representa:** un hallazgo bien formulado (condición, criterio, causa, riesgo) y una respuesta que corrige la causa (integración con el IdP), no solo el síntoma (retirar las cuatro cuentas), con un control compensatorio temporal.

---

## 7. Auditorías en entornos PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Registro técnico de actividad | pgaudit, logs | Unified Auditing |
| Inventario de privilegios | Catálogo `pg_roles`, `pg_auth_members`, privilegios por objeto | `DBA_*_PRIVS`, `V$PWFILE_USERS`, Privilege Analysis |
| Evaluación de configuración | CIS Benchmark, escáneres | DBSAT, Data Safe, CIS Benchmark |
| Auditoría de licencias | No aplica al motor (revisar extensiones/soporte) | Relevante: uso de opciones/packs, núcleos, virtualización |
| Evidencias de backup | pgBackRest/Barman | RMAN, catálogo |
| Servicios gestionados | Informes de cumplimiento del proveedor (SOC 2, ISO) para su parte | Ídem (OCI, AWS) |

---

## 8. Enfoque profesional DBA

- **Conocer los tipos de auditoría** y qué verifica cada una en la plataforma de bases de datos.
- **Mantener una matriz de controles** con evidencias, responsables y frecuencias.
- **Generar evidencias automáticamente**, fechadas, reproducibles e íntegras, durante todo el periodo.
- **Garantizar la completitud** de las poblaciones (conciliación de cambios, inventarios).
- **Ejecutar con rigor** los controles más auditados (revisiones de acceso, cambios, backups, parches).
- **Gestionar los hallazgos** atacando la causa, con planes realistas y seguimiento.
- **Preparar las auditorías de licencias** con inventario y control de uso de opciones.
- **Colaborar con transparencia** con los auditores.

---

## 9. Consideraciones técnicas

- **"Auditoría" técnica (registro) y auditoría como proceso** son cosas distintas pero relacionadas.
- **Un control sin evidencia** se considera no efectivo.
- **Las capturas de pantalla** son evidencias débiles frente a exportaciones fechadas.
- **El uso de opciones de Oracle** queda registrado y se revisa en auditorías de licencias.
- **Los servicios gestionados** aportan informes del proveedor que no cubren la parte del cliente.
- **Corregir durante la auditoría** no elimina el fallo del periodo.

---

## 10. Resumen conceptual

- **Auditoría**: examen sistemático, independiente y documentado frente a criterios; distinta del registro técnico (S65D3).
- **Tipos**: interna, financiera (ITGC), certificación, atestación (SOC), sectorial, regulatoria, de clientes, de licencias, técnica.
- **Controles**: diseño, implantación y **efectividad operativa**; **ITGC** de acceso, cambios, operaciones, configuración y registro.
- **Evidencias** suficientes, pertinentes, fiables, completas y trazables; **muestreo** sobre poblaciones completas.
- **Ciclo**: planificación, PBC, trabajo de campo, hallazgos (condición, criterio, causa, efecto), plan de acción, seguimiento.
- **Preparación continua**: matriz de controles, evidencias automáticas, autoevaluaciones, monitorización de controles; auditorías de **licencias Oracle**.

---

## 11. Referencias y documentación

- ISO 19011:2018 — *Directrices para la auditoría de sistemas de gestión*
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- AICPA — *SOC 2: Trust Services Criteria* (publicaciones del AICPA)
- [PCI Security Standards Council — PCI DSS](https://www.pcisecuritystandards.org/)
- [ISACA — COBIT y recursos de auditoría de TI](https://www.isaca.org/)
- [PostgreSQL — Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [Oracle Database Security Guide 19c — Unified Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/introduction-to-auditing.html)
- [Oracle Database Licensing Information User Manual 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
