# Semana 51 · Día 2 — Alta disponibilidad empresarial y recuperación: DR plans

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Planes de recuperación ante desastres (DR plans)
> **Motores:** PostgreSQL (16/17/18) y Oracle Database (19c/23ai). Los conceptos son generales; los procedimientos se indican por motor.

---

## 1. Introducción

### 1.1 Definición

Un **plan de recuperación ante desastres** (*Disaster Recovery Plan*, DRP) es un documento **operativo**, aprobado y mantenido, que establece **cómo** una organización restaura sus sistemas de información tras un incidente grave: quién decide, quién actúa, con qué criterios se activa, en qué orden se recuperan los sistemas, con qué procedimientos, cómo se comunica y cómo se vuelve a la normalidad.

La parte que corresponde a las bases de datos es un componente esencial del DRP, pero no funciona aislada: depende de la infraestructura, la red, las aplicaciones, la identidad y las personas.

### 1.2 Propósito

- **Reducir el RTO** eliminando la improvisación: decisiones y pasos preparados de antemano.
- **Cumplir el RPO** con procedimientos que aprovechen correctamente los mecanismos técnicos.
- **Evitar errores** bajo presión (promover la base de datos equivocada, perder datos al restaurar sobre producción, olvidar el cercado del sitio original).
- **Coordinar** a los equipos (DBA, sistemas, redes, aplicaciones, seguridad, negocio, proveedores).
- **Demostrar** capacidad de recuperación ante auditorías y reguladores.

### 1.3 Importancia y contexto

El día 1 definió los objetivos (RPO/RTO); este tema define **cómo** se alcanzan cuando ocurre el desastre. Un plan no probado o desactualizado es casi tan peligroso como no tenerlo, por eso el día 5 trata las pruebas. Para el DBA, el DRP es el lugar donde todo lo aprendido sobre backups, recuperación y alta disponibilidad se convierte en **procedimientos ejecutables**.

---

## 2. Fundamentos y conceptos

### 2.1 Continuidad del negocio y recuperación ante desastres

| Concepto | Alcance |
|---|---|
| **BCP** (*Business Continuity Plan*) | Cómo la organización mantiene sus **procesos de negocio** durante y después de una disrupción (personas, instalaciones, proveedores, procesos manuales alternativos, comunicación) |
| **DRP** (*Disaster Recovery Plan*) | Cómo se recuperan los **sistemas de TI** que soportan esos procesos |
| **Plan de respuesta a incidentes** (seguridad) | Cómo se gestiona un incidente de seguridad (detección, contención, erradicación); en ransomware, se coordina estrechamente con el DRP |
| **Runbooks** | Procedimientos técnicos detallados paso a paso para tareas concretas, referenciados por el DRP |

Marcos de referencia habituales: **ISO 22301** (gestión de la continuidad), **ISO/IEC 27031** (preparación de las TIC para la continuidad), **NIST SP 800-34** (planificación de contingencias). Sectores regulados tienen requisitos propios (por ejemplo, en la Unión Europea, el reglamento **DORA** para entidades financieras exige pruebas de resiliencia operativa digital).

### 2.2 Estrategias de DR

| Estrategia | Descripción | RTO / RPO típicos | Coste |
|---|---|---|---|
| **Backup y restauración** | Backups en otro sitio; la infraestructura se construye o activa al ocurrir el desastre | Horas–días / horas | Bajo |
| **Pilot light** (infraestructura mínima encendida) | Los datos se replican al sitio DR; los servidores de aplicación están apagados o mínimos | Decenas de minutos–horas / minutos | Medio-bajo |
| **Warm standby** | Entorno DR funcionando a escala reducida con datos replicados | Minutos / segundos–minutos | Medio-alto |
| **Activo-activo / multisitio** | Varios sitios atendiendo tráfico simultáneamente | Segundos / ~0 | Alto |

Para las bases de datos, las estrategias de pilot light y warm standby se corresponden con **réplicas en el sitio DR** (standby cluster de Patroni, standby de Data Guard); la de backup y restauración, con **repositorios remotos** (día 3).

### 2.3 Contenido de un DRP

| Sección | Contenido |
|---|---|
| **Propósito y alcance** | Sistemas cubiertos, escenarios, exclusiones |
| **Objetivos** | RPO/RTO por sistema y escenario (día 1) |
| **Roles y responsabilidades** | Coordinador del DR, responsable de la decisión de activación, equipos técnicos, comunicación, sustitutos |
| **Contactos** | Personas, proveedores, soporte de fabricantes, con alternativas (fuera de los sistemas que pueden caer) |
| **Criterios de activación** | Cuándo se declara el desastre y quién lo hace (por ejemplo, "pérdida del CPD principal sin previsión de recuperación en 1 hora") |
| **Escalado** | Niveles y tiempos |
| **Inventario y dependencias** | Sistemas, bases de datos, versiones, ubicaciones, mapa de dependencias |
| **Orden de recuperación** | Prioridades (infraestructura base → identidad → bases de datos tier 0 → aplicaciones...) |
| **Procedimientos** | Referencias a runbooks por escenario y sistema |
| **Comunicación** | Interna, clientes, reguladores; plantillas |
| **Vuelta a la normalidad** | *Failback*, reconstrucción de la protección, cierre del incidente |
| **Pruebas y mantenimiento** | Calendario de pruebas, revisión tras cambios, control de versiones del plan |
| **Anexos** | Diagramas, configuraciones, credenciales de emergencia (en ubicación segura), listas de verificación |

### 2.4 Escenarios típicos

| Escenario | Características |
|---|---|
| Pérdida de un servidor o del almacenamiento | Local; normalmente cubierto por la alta disponibilidad |
| Pérdida del centro de datos / región | Requiere el sitio DR |
| Corrupción de datos (física o lógica) | Puede replicarse; requiere recuperación a un punto anterior |
| Error humano grave | PITR, Flashback |
| **Ransomware / compromiso de seguridad** | El sitio DR y los backups pueden estar afectados; requiere backups inmutables y un entorno limpio; coordinación con seguridad (análisis forense, no restaurar el malware) |
| Fallo de un proveedor (nube, red, software) | Dependencias externas |
| Pérdida de personal clave | Documentación, formación cruzada |

---

## 3. Arquitectura: la parte de bases de datos del DRP

### 3.1 Inventario

Para cada base de datos:

| Dato | Ejemplo |
|---|---|
| Nombre, motor, versión | `pg-erp`, PostgreSQL 17.2 / `ORCL`, Oracle 19.24 |
| Tier, RPO/RTO por escenario | Tier 1, ... |
| Arquitectura | Patroni 3 nodos + standby cluster región B / RAC 2 nodos + Data Guard |
| Ubicaciones | CPD, región, hosts |
| Backups | Herramienta, repositorios, retención, cifrado, inmutabilidad |
| Dependencias | Aplicaciones que la usan, integraciones, otras bases de datos |
| Identificadores críticos | DBID (Oracle), `system_identifier` (PostgreSQL), nombres de stanza, de configuración Data Guard |
| Claves y secretos necesarios | Keystore TDE, claves de cifrado de backups, wallets (ubicación segura y accesible en el DR) |
| Responsables | Técnico y de negocio |

### 3.2 Orden de recuperación

```text
1. Red, DNS, identidad (directorio, gestión de secretos), herramientas de acceso
2. Almacenamiento / infraestructura de virtualización o nube en el sitio DR
3. Servicios de soporte de base de datos (DCS/etcd, Grid Infrastructure, repositorios de backup)
4. Bases de datos tier 0 → tier 1 → ...
5. Aplicaciones y middleware (en el orden de sus dependencias)
6. Integraciones, interfaces con terceros, procesos batch
7. Supervisión, backups en el nuevo sitio
```

Un DRP de base de datos que asume que "la red y las credenciales estarán disponibles" puede fallar en el primer paso.

### 3.3 Runbooks de base de datos

Un runbook debe ser **ejecutable por un técnico competente que no lo escribió**, bajo presión:

| Elemento | Descripción |
|---|---|
| Objetivo y escenario | "Activar el DR de `pg-erp` en la región B tras pérdida de la región A" |
| Precondiciones | Qué debe comprobarse antes (estado del sitio DR, retraso, autorización) |
| Pasos numerados | Comandos exactos, con el sistema/host donde se ejecutan y el resultado esperado |
| Puntos de decisión | "Si el retraso es mayor de X → consultar al responsable antes de continuar" |
| Verificaciones | Comprobaciones tras cada paso crítico |
| Vuelta atrás | Qué hacer si un paso falla |
| Tiempos esperados | Para detectar desviaciones |
| Registro | Hoja para anotar horas, decisiones y resultados (evidencia y análisis posterior) |

### 3.4 Disponibilidad del propio plan

El DRP y los runbooks deben estar disponibles **cuando los sistemas principales no lo están**: copias en el sitio DR, copias fuera de línea (impresas o en dispositivos controlados), repositorios independientes. Lo mismo para las credenciales de emergencia (*break-glass*), almacenadas en un gestor de secretos replicado o en sobres sellados según la política de seguridad.

---

## 4. Funcionamiento interno: ejecución del DRP

### 4.1 Fases

```text
1. DETECCIÓN Y EVALUACIÓN
   · Alerta o notificación del incidente.
   · Evaluación inicial: alcance, sistemas afectados, previsión de recuperación local.

2. DECLARACIÓN / ACTIVACIÓN
   · Aplicar los criterios de activación; decisión del responsable designado.
   · Convocatoria del equipo de DR; apertura del registro del incidente.

3. CONTENCIÓN (si es un incidente de seguridad)
   · Aislar sistemas comprometidos; preservar evidencias; NO restaurar sobre sistemas infectados.

4. RECUPERACIÓN
   · Ejecutar los runbooks en el orden establecido.
   · Verificar cada sistema (técnica y funcionalmente).
   · Registrar RPA/RTA.

5. REANUDACIÓN DEL SERVICIO
   · Redirección de usuarios; comunicación.
   · Restablecer la protección en el nuevo sitio (backups, réplicas).

6. VUELTA A LA NORMALIDAD (failback)
   · Planificada, cuando el sitio original esté disponible y verificado.

7. CIERRE Y LECCIONES APRENDIDAS
   · Informe, análisis de causa raíz, acciones de mejora, actualización del plan.
```

### 4.2 Decisiones críticas para las bases de datos

| Decisión | Consideraciones |
|---|---|
| ¿Esperar a que el sitio principal se recupere o activar el DR? | RTO frente al tiempo estimado de recuperación local; pérdida de datos asíncrona al activar el DR |
| ¿Qué punto de recuperación? | Último disponible (pérdida de sitio) o anterior al incidente (corrupción, error, ransomware) |
| ¿Qué copia usar? | Réplica (rápida) o backup (necesario si la réplica también está afectada) |
| ¿Cómo evitar dos primarios? | Cercado del sitio original antes o durante la activación |
| ¿Qué datos se han perdido y cómo se reconcilian? | Evaluación del RPA; procesos de reconciliación con negocio |

### 4.3 Ransomware: particularidades

| Aspecto | Implicación para las bases de datos |
|---|---|
| El atacante puede tener credenciales administrativas | Las réplicas y backups accesibles con esas credenciales pueden estar cifrados o borrados → backups **inmutables** y **aislados** (día 4) |
| El malware puede estar latente | Restaurar en un **entorno limpio y aislado** (*clean room*), verificar antes de reconectar |
| Momento de la infección incierto | Elegir un punto de recuperación anterior a la infección (análisis forense), lo que puede aumentar la pérdida de datos |
| Preservación de evidencias | No destruir los sistemas afectados antes de que seguridad lo autorice |
| Comunicación y obligaciones legales | Notificaciones a autoridades y afectados según la normativa |

---

## 5. Conceptos técnicos importantes

### 5.1 Runbooks por motor y escenario (índice típico)

| Runbook | PostgreSQL | Oracle |
|---|---|---|
| Failover local | Verificación de Patroni; failover manual si el automático no ocurre | Data Guard Broker `FAILOVER`; FSFO |
| Activación del sitio DR | Promoción del standby cluster; redirección (DNS/HAProxy) | Failover a la standby remota; servicios por rol |
| Restauración completa desde backup | pgBackRest/Barman `restore` + recuperación | RMAN `RESTORE`/`RECOVER` (con control file desde autobackup si es necesario) |
| PITR por error lógico | Restauración en auxiliar + `recovery_target_*` + extracción | Flashback / `RECOVER TABLE` / DBPITR |
| Restauración en entorno aislado (ransomware) | Desde repositorio inmutable, en red aislada | RMAN desde almacenamiento inmutable / Recovery Appliance |
| Reincorporación del sitio original | `pg_rewind` / reconstrucción | Reinstate / recreación de la standby |
| Failback | Switchover entre clústeres | Switchover de Data Guard |

### 5.2 Mantenimiento del plan

| Desencadenante | Acción |
|---|---|
| Cambio de arquitectura (nuevo nodo, nueva región, nueva versión) | Actualizar inventario y runbooks |
| Nuevo sistema o cambio de tier | Incorporar al plan |
| Cambio de personas o roles | Actualizar contactos y responsables |
| Prueba o incidente real | Incorporar lecciones aprendidas |
| Revisión periódica (por ejemplo, semestral) | Verificar vigencia completa |

El plan debe estar bajo **control de versiones**, con fecha de última revisión y aprobación.

### 5.3 Automatización y "runbooks como código"

- Los pasos repetibles (promoción, redirección, verificaciones) pueden automatizarse (scripts, Ansible, herramientas de orquestación) y versionarse.
- La automatización reduce el RTO y los errores, pero los **puntos de decisión** (activar el DR, elegir el punto de recuperación) suelen seguir siendo humanos.
- La automatización debe **probarse** igual que los procedimientos manuales y disponer de alternativa manual documentada.

### 5.4 Indicadores del programa de DR

| Indicador | Ejemplo |
|---|---|
| Sistemas con RPO/RTO definidos | 100 % de tier 0–1 |
| Sistemas con runbook actualizado | Revisado en los últimos 6 meses |
| Pruebas realizadas frente a planificadas | Por trimestre |
| RTA/RPA frente a objetivos | Por sistema |
| Acciones correctivas abiertas | Antigüedad y estado |

---

## 6. Ejemplos ilustrativos

### 6.1 Criterios de activación (extracto de un DRP)

```text
ACTIVACIÓN DEL DR — Plataforma de datos ERP

Se declara el desastre y se activa el sitio DR (región B) cuando se cumpla ALGUNA de:
  a) Indisponibilidad total de la región A con previsión de recuperación > 45 min.
  b) Pérdida o corrupción del almacenamiento de producción sin recuperación local posible
     dentro del RTO.
  c) Incidente de seguridad confirmado que comprometa la región A (decisión conjunta con el CISO).

Autoridad de activación: Director de Operaciones de TI (sustitutos: Responsable de Infraestructura,
Responsable de Plataforma de Datos).
Plazo para la decisión: 15 min desde la confirmación del escenario.
La activación se registra en el diario del incidente con hora y responsable.
```

**Qué representa:** criterios objetivos y una autoridad clara, que evitan el retraso más habitual del RTO: la indecisión.

### 6.2 Runbook: activación del DR de PostgreSQL (extracto)

```text
RUNBOOK DR-PG-02 — Activación de pg-erp en la región B
Ejecutar en: bastión de la región B (dr-bastion-b). Tiempo esperado: 15–25 min.

1. Confirmar autorización de activación (registro del incidente nº ___).          Hora: ___
2. Verificar el estado del standby cluster:
     patronictl -c /etc/patroni/patroni.yml list
   Esperado: pgB1 "Standby Leader", pgB2 "Replica", ambos streaming/running.
3. Registrar el último WAL recibido (estimación del RPO):
     psql -h pgB1 -c "SELECT pg_last_wal_receive_lsn(), pg_last_xact_replay_timestamp();"
   Anotar: LSN ___  hora ___
4. CERCADO de la región A (si es accesible): deshabilitar el registro DNS de escritura de A
   y bloquear el acceso de aplicaciones (procedimiento NET-07).
   Si A no es accesible, documentarlo y continuar.
5. Promover el clúster DR:
     patronictl -c /etc/patroni/patroni.yml edit-config pg-erp-dr   (eliminar standby_cluster)
   Esperado en 'list': pgB1 "Leader", timeline incrementada.
6. Redirigir: actualizar DNS db-erp.example.local → VIP de la región B (procedimiento NET-08).
7. Verificaciones:
     · escritura de prueba en dba.verificacion_dr;
     · comprobación de la aplicación con el responsable funcional (lista FN-03).
8. Restablecer protección: activar backups pgBackRest en la región B (stanza pg-erp, repo2).
9. Registrar horas de cada paso y RTA total. Informar al coordinador del DR.

Si un paso falla: detener, registrar el error y escalar al responsable de Plataforma de Datos.
```

**Qué representa:** pasos concretos, con el lugar de ejecución, el resultado esperado, el cercado del sitio original, la estimación del RPO y el registro de tiempos para medir el RTA.

### 6.3 Runbook: activación del DR de Oracle con el Broker (extracto)

```text
RUNBOOK DR-ORA-02 — Failover de ORCL a ORCL_LIS (Lisboa)

1. Autorización registrada.
2. dgmgrl /@ORCL_LIS  →  SHOW CONFIGURATION;  SHOW DATABASE ORCL_LIS;
   Anotar Transport Lag y Apply Lag (RPO estimado).
3. Si la primaria ORCL_MAD es accesible y FUNCIONA (escenario de prueba o degradación):
   valorar SWITCHOVER en lugar de FAILOVER.
4. FAILOVER TO ORCL_LIS;           (completo; no usar IMMEDIATE salvo indicación)
5. Verificar: servicios por rol iniciados en ORCL_LIS (srvctl status service -db ORCL_LIS).
6. Comprobar el keystore TDE abierto en ORCL_LIS (V$ENCRYPTION_WALLET).
7. Redirección de clientes: los descriptores con ambas direcciones encuentran el servicio;
   verificar FAN/pools de la aplicación.
8. Backups RMAN en la nueva primaria; catálogo actualizado.
9. Cuando ORCL_MAD vuelva: REINSTATE DATABASE ORCL_MAD (requiere Flashback Database).
```

**Qué representa:** el equivalente para Oracle, con comprobaciones específicas (TDE, servicios por rol, reinstate).

### 6.4 Registro del incidente (plantilla)

```text
Hora (UTC)  Acción / decisión                                   Responsable   Resultado
----------  --------------------------------------------------  ------------  ----------------------
03:12       Alerta: región A sin conectividad                    Monitorización
03:19       Evaluación: proveedor estima > 2 h de recuperación   Guardia infra
03:27       DECLARACIÓN DE DESASTRE (criterio a)                 Dir. Operaciones
03:31       Inicio DR-PG-02 paso 1                               DBA guardia
03:34       RPO estimado: último replay 03:11:52 (≈ 8 s)         DBA guardia
03:41       Promoción pg-erp-dr completada (TL 8)                DBA guardia
03:49       DNS actualizado                                      Redes
03:58       Verificación funcional OK                            App ERP
04:02       Servicio restablecido — RTA = 50 min desde incidente
```

**Qué representa:** evidencia de la ejecución, base del análisis posterior y de la comparación con los objetivos (aquí, la decisión de activación consumió 15 minutos del RTA).

---

## 7. Comparación entre motores

| Aspecto del DRP | PostgreSQL | Oracle |
|---|---|---|
| Activación del sitio DR | Promoción del standby cluster / réplica remota (Patroni) | Failover de Data Guard (Broker), FSFO si aplica |
| Identificadores a documentar | `system_identifier`, stanza de pgBackRest, nombres de clúster Patroni | DBID, `DB_UNIQUE_NAME`, nombre de configuración del Broker |
| Secretos críticos | Credenciales de replicación, claves de cifrado de los repositorios | Keystore TDE, wallets, password file, claves de cifrado de RMAN |
| Reincorporación del sitio original | `pg_rewind` / reconstrucción | Reinstate (Flashback) / recreación |
| Herramientas de verificación | `patronictl`, `pg_stat_*`, pgBackRest `info`/`verify` | `DGMGRL VALIDATE`, RMAN `RESTORE ... VALIDATE` |

---

## 8. Enfoque profesional DBA

- **Participar en el BIA y en el DRP**, aportando la visión de las bases de datos (dependencias, tiempos reales, limitaciones).
- **Mantener el inventario** de bases de datos con su arquitectura, backups, identificadores y secretos.
- **Escribir runbooks ejecutables** por terceros, con comandos exactos, resultados esperados y puntos de decisión.
- **Incluir el cercado** del sitio original y la estimación del RPO en todo procedimiento de activación.
- **Contemplar el ransomware** como escenario propio, en coordinación con seguridad.
- **Asegurar la disponibilidad** del plan, las credenciales de emergencia y las claves fuera de los sistemas afectados.
- **Versionar y revisar** el plan tras cada cambio, prueba o incidente.
- **Automatizar** lo repetible sin eliminar las decisiones humanas críticas.

---

## 9. Consideraciones técnicas

- **Un plan no probado** no garantiza nada (día 5).
- **Las dependencias no inventariadas** (DNS, identidad, secretos, licencias en el sitio DR) son causa frecuente de fracaso.
- **Las claves de cifrado** (TDE, backups) inaccesibles hacen inútiles las copias.
- **La decisión de activación** suele dominar el RTO si no hay criterios claros.
- **En ransomware**, el sitio DR y los backups pueden estar comprometidos.
- **El failback** también es una operación de riesgo y debe planificarse.

---

## 10. Resumen conceptual

- Un **DRP** define cómo se recuperan los sistemas de TI tras un desastre: roles, contactos, **criterios de activación**, **orden de recuperación**, **procedimientos (runbooks)**, comunicación, vuelta a la normalidad, pruebas y mantenimiento.
- Se enmarca en la **continuidad del negocio** (BCP) y en marcos como ISO 22301 y NIST SP 800-34.
- **Estrategias**: backup y restauración, pilot light, warm standby, activo-activo.
- La parte de bases de datos incluye **inventario**, **dependencias**, **identificadores y secretos**, **runbooks por escenario y motor** y el **cercado** del sitio original.
- El **ransomware** exige backups inmutables, entornos limpios y coordinación con seguridad.
- El plan debe estar **disponible fuera de los sistemas afectados**, **versionado**, **revisado** y **probado**.

---

## 11. Referencias y documentación

- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [ISO 22301 — Business continuity management systems](https://www.iso.org/standard/75106.html)
- ISO/IEC 27031 — *Information and communication technology readiness for business continuity* (catálogo de ISO)
- [NIST Cybersecurity Framework — Recover](https://www.nist.gov/cyberframework)
- [Reglamento (UE) 2022/2554 (DORA)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
- [PostgreSQL — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [Patroni — Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html)
- [Oracle Data Guard Broker — Failover / Reinstate](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Oracle Database High Availability Overview and Best Practices (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
