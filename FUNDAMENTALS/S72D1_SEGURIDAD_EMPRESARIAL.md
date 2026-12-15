# Semana 72 · Día 1 — DBA Senior: Seguridad empresarial

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** La seguridad de las plataformas de bases de datos como programa empresarial: gobierno y roles, marcos de referencia, arquitectura de seguridad (defensa en profundidad, confianza cero), gobierno de identidades y accesos privilegiados, líneas base de configuración, gestión de vulnerabilidades y parches, detección y respuesta, seguridad en el ciclo de desarrollo y en la cadena de suministro, y métricas
> **Tecnologías:** Marcos ISO/IEC 27001:2022 y 27002, NIST Cybersecurity Framework 2.0, CIS Controls y CIS Benchmarks; PostgreSQL 14–18 (roles predefinidos, `pg_hba.conf`, pgaudit, RLS), Oracle Database 19c/23ai (Unified Auditing, Database Vault, privilegios de esquema en 23ai, Data Safe); gestión de accesos privilegiados (PAM), SIEM, monitorización de actividad de bases de datos (DAM). Los controles técnicos detallados se estudiaron en **S65** (cifrado, certificados, auditoría, hardening, secretos).

---

## 1. Introducción

### 1.1 Definición

La **seguridad empresarial** de las bases de datos es el conjunto de **políticas, procesos, roles, arquitecturas y controles técnicos** con los que una organización protege la **confidencialidad, integridad y disponibilidad** de sus datos a escala de toda su plataforma, de forma sistemática, medible y alineada con sus riesgos y obligaciones. Mientras S65 se centró en controles concretos (cifrado, TLS, auditoría, hardening, secretos), aquí se trata cómo **organizarlos como programa**: quién decide, con qué marco, cómo se garantiza que se aplican a cientos de bases de datos y cómo se mide su eficacia.

### 1.2 Propósito

- **Proteger** los activos de datos frente a amenazas externas e internas.
- **Aplicar controles coherentes** en toda la flota (no depender de la diligencia de cada administrador).
- **Demostrar** a auditores, reguladores y clientes que los controles existen y funcionan (días 2–3).
- **Reducir el riesgo** a un nivel aceptado por la dirección (día 5).
- **Responder** eficazmente a incidentes de seguridad (S70).

### 1.3 Importancia y contexto

Las bases de datos concentran los activos más valiosos —datos personales, financieros, propiedad intelectual— y son el objetivo final de muchos ataques (robo de datos, ransomware, fraude interno). El DBA senior es a la vez **custodio técnico** de los datos y **socio del área de seguridad** (CISO, SOC, protección de datos). Esta semana aborda la dimensión empresarial: seguridad (día 1), auditorías (día 2), cumplimiento (día 3), protección de datos (día 4) y gestión de riesgos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Principios

| Principio | Aplicación a bases de datos |
|---|---|
| **Mínimo privilegio** | Cada cuenta con los permisos estrictamente necesarios; sin `SUPERUSER`/`DBA` para aplicaciones |
| **Defensa en profundidad** | Varias capas: red, identidad, motor, datos (cifrado, enmascaramiento), auditoría, backups inmutables |
| **Separación de funciones** | Quien administra no audita; quien desarrolla no despliega solo en producción; DBA sin acceso libre a datos de negocio cuando sea posible |
| **Confianza cero** (*zero trust*) | Ninguna conexión es confiable por estar "dentro" de la red: autenticación fuerte, autorización explícita, cifrado y verificación continua |
| **Seguro por defecto** | Plantillas y líneas base seguras; lo inseguro requiere excepción |
| **Asumir la brecha** | Diseñar detección, contención y recuperación (backups inmutables, S51D4) |
| **Seguridad proporcional al riesgo** | Controles según la clasificación de los datos y la criticidad (día 5) |

### 2.2 Gobierno y roles

| Rol | Responsabilidad |
|---|---|
| **Dirección / comité de seguridad** | Apetito de riesgo, políticas, recursos |
| **CISO** | Programa de seguridad, estrategia, informes a la dirección |
| **Delegado de protección de datos (DPO)** | Cumplimiento de la normativa de protección de datos (día 4) |
| **Propietarios de datos (negocio)** | Clasificación, aprobación de accesos, retención |
| **Equipo de seguridad / SOC** | Monitorización, detección, respuesta, pruebas de seguridad |
| **DBA / equipo de plataforma** | Implantación y operación de los controles técnicos, evidencias, colaboración en incidentes |
| **Desarrollo** | Aplicaciones seguras (inyección SQL, gestión de credenciales, mínimo privilegio) |
| **Auditoría interna** | Verificación independiente (día 2) |

Modelo de **tres líneas**: la primera (operaciones, DBA) gestiona los riesgos; la segunda (seguridad, cumplimiento, riesgos) define y supervisa; la tercera (auditoría interna) verifica de forma independiente.

### 2.3 Marcos de referencia

| Marco | Uso |
|---|---|
| **ISO/IEC 27001:2022** | Sistema de gestión de la seguridad de la información (SGSI), certificable; controles del Anexo A (93 controles en 4 temas) |
| **ISO/IEC 27002:2022** | Guía de implantación de los controles |
| **NIST Cybersecurity Framework 2.0** | Funciones Gobernar, Identificar, Proteger, Detectar, Responder, Recuperar |
| **CIS Controls v8** | Controles priorizados (grupos de implantación) |
| **CIS Benchmarks** | Líneas base de configuración por producto (PostgreSQL, Oracle Database, SO, nube) |
| **DISA STIG** | Guías de configuración (ámbito de defensa de EE. UU., usadas como referencia) |
| **Normas sectoriales y nacionales** | PCI DSS, ENS (España), NIS2, DORA (día 3) |

### 2.4 Amenazas principales para bases de datos

| Amenaza | Vectores típicos | Controles clave |
|---|---|---|
| Robo de datos por atacante externo | Credenciales robadas, inyección SQL, servicios expuestos, vulnerabilidades sin parchear | Red privada, autenticación fuerte, parches, mínimo privilegio, monitorización |
| Ransomware y destrucción | Acceso privilegiado comprometido, cifrado o borrado de datos y backups | Backups inmutables y aislados (S51D4), PAM, segmentación, detección |
| Abuso interno | Privilegios excesivos, cuentas compartidas, acceso a datos sin necesidad | Separación de funciones, auditoría, Database Vault/controles equivalentes, revisiones de acceso |
| Exposición accidental | Copias de producción en entornos no productivos, backups sin cifrar, configuraciones públicas en la nube | Enmascaramiento (día 4), cifrado, políticas en la nube |
| Credenciales filtradas | Secretos en código, repositorios, logs | Gestión de secretos (S65D5), rotación, detección de secretos |
| Cadena de suministro | Extensiones, imágenes, herramientas o dependencias comprometidas | Fuentes confiables, firma, inventario (S69D3) |
| Denegación de servicio | Consultas abusivas, agotamiento de conexiones | Límites, pools, `statement_timeout`, Resource Manager |

---

## 3. Arquitectura de seguridad de la plataforma

### 3.1 Capas de defensa

```text
 Gobierno y personas      políticas, formación, separación de funciones, revisiones de acceso
 Perímetro y red          subredes privadas, sin IP pública, grupos de seguridad/listas, endpoints privados, bastión
 Identidad y acceso       IdP corporativo (SSO/MFA para personas), PAM, cuentas de servicio con secretos gestionados, mínimo privilegio
 Motor                    configuración endurecida (CIS), roles, autenticación SCRAM/Kerberos/certificados, TLS obligatorio
 Datos                    cifrado en reposo (TDE/volumen), cifrado de columnas, RLS/VPD, enmascaramiento y redacción
 Detección                auditoría (pgaudit, Unified Auditing), SIEM, DAM, alertas de comportamiento anómalo
 Recuperación             backups cifrados, inmutables y aislados; DR; restauraciones probadas
```

### 3.2 Gobierno de identidades y accesos (IAM/IGA)

| Práctica | Descripción |
|---|---|
| **Identidades nominales** | Cada persona con su cuenta (no cuentas compartidas como `postgres` o `SYS` para el trabajo diario) |
| **Autenticación centralizada** | LDAP/Kerberos/Entra ID/IAM del proveedor (S62D4), MFA para accesos administrativos |
| **Roles por función** | Roles de lectura, escritura, propietario de esquema, operador, auditor; asignación mediante grupos |
| **Cuentas de servicio** | Una por aplicación, credenciales en el gestor de secretos, rotación, sin acceso interactivo |
| **Acceso privilegiado (PAM)** | Bóveda de credenciales, acceso **justo a tiempo** (*JIT*) con aprobación, sesiones grabadas, rotación tras uso |
| **Revisiones de acceso** | Periódicas (trimestrales para privilegiados): el propietario de los datos confirma cada acceso |
| **Altas, bajas y cambios** (*joiner-mover-leaver*) | Integración con RR. HH./IdP: retirada inmediata de accesos al cambiar de puesto o salir |
| **Acceso de emergencia** (*break-glass*) | Cuenta con credenciales selladas, uso auditado y revisado (S65D5) |

### 3.3 Líneas base y gestión de la configuración segura

| Elemento | Práctica |
|---|---|
| Línea base | Derivada de CIS Benchmarks/STIG adaptada a la organización (S65D4) |
| Implantación | Infraestructura como código y gestión de configuración (Ansible, Terraform, operadores, S56/S63) |
| Verificación continua | Escaneos de configuración (InSpec, OpenSCAP, Oracle Data Safe *security assessment*, herramientas CSPM en la nube) |
| Desviaciones | Corrección automática o excepción documentada con fecha de caducidad (día 5) |

### 3.4 Gestión de vulnerabilidades y parches

| Motor | Publicación de correcciones | Práctica |
|---|---|---|
| PostgreSQL | Versiones menores trimestrales programadas (y extraordinarias si hay vulnerabilidades graves) con correcciones de seguridad y errores; cada versión mayor se soporta 5 años | Aplicar versiones menores con rapidez (rolling, S56D3); planificar actualizaciones mayores antes del fin de soporte |
| Oracle | **Critical Patch Update** trimestral (enero, abril, julio, octubre) y Release Updates (RU) | Evaluar las CVE y su puntuación CVSS; aplicar RU en ciclos definidos; Data Guard Standby-First, RAC rolling |
| Extensiones, herramientas, SO, imágenes | Avisos de cada proyecto o proveedor | Inventario (S69D3), escaneo de imágenes de contenedores |
| Servicios gestionados | El proveedor aplica parches según ventanas de mantenimiento | Configurar ventanas, seguir avisos, actualizar versiones mayores antes de su retirada |

Plazos objetivo según la gravedad (por ejemplo, críticas en 15–30 días, altas en 30–60) y seguimiento de excepciones.

### 3.5 Detección y respuesta

| Componente | Función |
|---|---|
| Auditoría del motor (S65D3) | Registro de conexiones, privilegios, DDL, accesos a datos sensibles |
| **SIEM** | Correlación de eventos de bases de datos con red, identidad y sistemas; casos de uso de detección |
| **DAM** (*Database Activity Monitoring*) | Monitorización independiente del DBA (agentes o análisis de red) con políticas sobre accesos sensibles; Oracle Data Safe ofrece funciones relacionadas en la nube |
| Casos de uso | Acceso fuera de horario, volumen anómalo de lectura, uso de cuentas privilegiadas, cambios de privilegios, desactivación de la auditoría, múltiples fallos de autenticación |
| Respuesta | Procedimiento de incidentes de seguridad con el SOC/CSIRT (S70D2): contención (bloqueo de cuentas, aislamiento de red), preservación de evidencias, recuperación |

---

## 4. Funcionamiento interno: seguridad en el ciclo de vida

### 4.1 Seguridad en el desarrollo y en los cambios

| Práctica | Descripción |
|---|---|
| Consultas parametrizadas | Prevención de inyección SQL (sin concatenar entradas en SQL) |
| Privilegios de la aplicación | Propietario del esquema distinto del usuario de la aplicación; la aplicación sin DDL |
| Revisión de migraciones | Cambios de privilegios y objetos sensibles revisados (S71D1) |
| Análisis estático y de secretos | En la canalización CI |
| Datos de prueba | Sin datos reales de producción sin enmascarar (día 4) |
| Modelado de amenazas | En el diseño de nuevos servicios de datos (STRIDE u otro) |

### 4.2 Seguridad en la nube

| Aspecto | Consideración |
|---|---|
| Modelo de responsabilidad compartida | El proveedor protege la infraestructura; el cliente, la configuración, identidades, datos y accesos (S62) |
| Configuración de servicios | Sin acceso público, cifrado con claves gestionadas por el cliente cuando se requiera, snapshots no compartidos públicamente |
| Identidades del proveedor | IAM con mínimo privilegio para operar bases de datos; autenticación IAM a la base de datos donde se soporte |
| Detección de configuraciones inseguras | Herramientas CSPM, reglas de configuración, políticas como código |
| Registro | Registros de auditoría de la API del proveedor (quién modificó la instancia, quién copió un snapshot) |

### 4.3 Cadena de suministro

- Paquetes de repositorios oficiales firmados (PGDG, Oracle).
- Imágenes de contenedores construidas internamente o de fuentes verificadas, escaneadas y firmadas (S57–S59).
- Inventario de componentes (SBOM) de la plataforma: motor, extensiones, herramientas.
- Evaluación de proveedores y servicios (día 5, riesgo de terceros).

### 4.4 Controles específicos de los motores para seguridad empresarial

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Restringir a los administradores | Separar `SUPERUSER` de roles operativos; roles predefinidos (`pg_monitor`, `pg_read_all_data`, `pg_maintain` en 17+) | **Database Vault** (realms, reglas de comandos, separación de funciones) |
| Privilegios administrativos separados | Roles específicos | `SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC` en lugar de `SYSDBA` |
| Privilegios de mínimo alcance | `GRANT` por objeto/esquema, privilegios por defecto | Privilegios de esquema (23ai), roles seguros |
| Análisis de privilegios usados | Revisión de `pg_roles`, `information_schema.role_table_grants` | **Privilege Analysis** (`DBMS_PRIVILEGE_CAPTURE`) |
| Evaluación de seguridad | Escáneres externos, CIS | **DBSAT** (Database Security Assessment Tool), Data Safe |
| Seguridad a nivel de fila | RLS | VPD, Label Security |

---

## 5. Conceptos técnicos importantes

### 5.1 Métricas del programa de seguridad

| Métrica | Uso |
|---|---|
| % de bases de datos conformes con la línea base | Cobertura de configuración segura |
| Tiempo medio de aplicación de parches críticos | Exposición a vulnerabilidades |
| Bases de datos con versiones fuera de soporte | Riesgo técnico |
| Cuentas privilegiadas y % con acceso JIT | Superficie de ataque |
| % de revisiones de acceso completadas a tiempo | Gobierno de accesos |
| Cuentas huérfanas o compartidas detectadas | Higiene de identidades |
| % de bases de datos con auditoría enviada al SIEM | Capacidad de detección |
| Tiempo de detección de incidentes de seguridad | Eficacia de la detección |
| Hallazgos de auditoría abiertos (día 2) | Deuda de control |

### 5.2 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Seguridad "perimetral" únicamente | Un atacante dentro de la red accede libremente |
| Aplicaciones conectadas como superusuario/propietario | Inyección SQL con control total |
| Cuentas compartidas para administración | Sin trazabilidad ni responsabilidad |
| Parches retrasados indefinidamente | Exposición a vulnerabilidades conocidas |
| Auditoría local que el propio DBA puede borrar | Sin evidencia ante abuso interno |
| Backups accesibles con las mismas credenciales que producción | Ransomware destruye también los backups |
| Copias de producción en desarrollo | Exposición de datos personales |
| Excepciones sin caducidad | Riesgo permanente aceptado sin control |
| Controles sin medición | No se sabe si funcionan |

### 5.3 El DBA en el programa de seguridad

- Traduce políticas en **controles técnicos implantables** y automatizados.
- Mantiene la **línea base** y el **inventario** de la flota.
- Aporta **evidencias** para auditorías y cumplimiento.
- Colabora con el SOC en **casos de uso de detección** e incidentes.
- Señala los **riesgos técnicos** (versiones obsoletas, privilegios excesivos, datos expuestos) a la gestión de riesgos.
- Acepta ser **supervisado**: separación de funciones y auditoría independiente también sobre los administradores.

---

## 6. Ejemplos ilustrativos

### 6.1 Modelo de roles con mínimo privilegio (PostgreSQL)

```sql
-- Roles funcionales (sin login)
CREATE ROLE erp_lectura NOLOGIN;
CREATE ROLE erp_escritura NOLOGIN;
CREATE ROLE erp_propietario NOLOGIN;            -- propietario de los objetos; nadie se conecta con él

GRANT USAGE ON SCHEMA ventas TO erp_lectura, erp_escritura;
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO erp_lectura;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA ventas TO erp_escritura;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_propietario IN SCHEMA ventas GRANT SELECT ON TABLES TO erp_lectura;
ALTER DEFAULT PRIVILEGES FOR ROLE erp_propietario IN SCHEMA ventas
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO erp_escritura;

-- Cuenta de servicio de la aplicación (credencial en el gestor de secretos), sin DDL
CREATE ROLE app_pedidos LOGIN IN ROLE erp_escritura CONNECTION LIMIT 200;
ALTER ROLE app_pedidos SET statement_timeout = '30s';

-- Personas: cuentas nominales vía grupos del IdP (LDAP/Kerberos), con roles operativos sin superusuario
CREATE ROLE dba_operador NOLOGIN IN ROLE pg_monitor, pg_signal_backend;
GRANT dba_operador TO "ana.ruiz";
```

**Qué representa:** separación entre propietario de los objetos, aplicación (solo DML) y personas (roles operativos sin superusuario); los privilegios por defecto garantizan que las tablas futuras hereden el modelo. El uso de `SUPERUSER` queda reservado a un acceso privilegiado gestionado (PAM/JIT).

### 6.2 Separación de funciones en Oracle

```sql
-- Administradores con privilegios administrativos específicos en lugar de SYSDBA
GRANT SYSBACKUP TO usr_backup;          -- operador de RMAN
GRANT SYSDG     TO usr_dataguard;       -- gestión de Data Guard
GRANT SYSKM     TO usr_claves;          -- gestión del keystore de TDE

-- Análisis de privilegios realmente usados por una aplicación (incluido en Enterprise Edition; verificar licencia)
BEGIN
  DBMS_PRIVILEGE_CAPTURE.CREATE_CAPTURE(name => 'cap_app_pedidos', type => DBMS_PRIVILEGE_CAPTURE.G_CONTEXT,
    condition => 'SYS_CONTEXT(''USERENV'',''SESSION_USER'') = ''APP_PEDIDOS''');
  DBMS_PRIVILEGE_CAPTURE.ENABLE_CAPTURE('cap_app_pedidos');
END;
/
-- ... tras un ciclo de negocio representativo:
EXEC DBMS_PRIVILEGE_CAPTURE.DISABLE_CAPTURE('cap_app_pedidos');
EXEC DBMS_PRIVILEGE_CAPTURE.GENERATE_RESULT('cap_app_pedidos');
SELECT * FROM dba_unused_privs WHERE capture = 'cap_app_pedidos';
```

**Qué representa:** privilegios administrativos acotados por función (un operador de backups no necesita ver datos) y el análisis de privilegios para retirar los que la aplicación nunca usa, acercándose al mínimo privilegio con datos y no con suposiciones. Database Vault añadiría restricciones incluso sobre usuarios con privilegios de sistema.

### 6.3 Verificación de la línea base en la flota

```yaml
# Control de línea base (conceptual, estilo InSpec/Ansible assert) para PostgreSQL
controles:
  - id: PG-01
    titulo: "TLS obligatorio para conexiones remotas"
    comprobacion: "pg_hba.conf sin entradas 'host' (solo 'hostssl') para direcciones no locales; ssl = on"
  - id: PG-02
    titulo: "Autenticación SCRAM"
    comprobacion: "password_encryption = scram-sha-256; sin métodos 'md5', 'password' ni 'trust' remotos"
  - id: PG-03
    titulo: "Auditoría activa y centralizada"
    comprobacion: "shared_preload_libraries contiene pgaudit; pgaudit.log incluye role,ddl; logs enviados al SIEM"
  - id: PG-04
    titulo: "Sin aplicaciones con superusuario"
    comprobacion: "SELECT rolname FROM pg_roles WHERE rolsuper AND rolcanlogin → solo cuentas aprobadas (PAM)"
  - id: PG-05
    titulo: "Versión con soporte y última menor"
    comprobacion: "server_version_num >= mínima aprobada por la política de parches"
informe: "% de conformidad por base de datos; desviaciones → ticket o excepción con caducidad"
```

**Qué representa:** la línea base convertida en controles verificables automáticamente en toda la flota, con informe de conformidad; es la forma de pasar de "configuramos bien los servidores" a "demostramos que el 98 % cumple y estas son las excepciones".

### 6.4 Casos de uso de detección para el SIEM

| Caso de uso | Fuente | Lógica | Respuesta |
|---|---|---|---|
| Uso de cuenta privilegiada sin ticket JIT | pgaudit / Unified Auditing + PAM | Conexión de `postgres`/`SYS` sin sesión PAM asociada | Alerta SOC SEV2 |
| Lectura masiva de datos sensibles | Auditoría de objetos sensibles | > N filas de tablas clasificadas por una cuenta personal en 1 h | Investigación |
| Cambios de privilegios fuera de cambio aprobado | Auditoría DDL/`GRANT` | `GRANT`/`ALTER ROLE` sin cambio asociado | Alerta y reversión |
| Desactivación de la auditoría | Auditoría y configuración | `pgaudit` retirado, `NOAUDIT`, cambios en políticas | Alerta crítica |
| Fuerza bruta | Logs de autenticación | Muchos fallos de autenticación por origen | Bloqueo en red, investigación |
| Exportación de datos | Auditoría (`COPY ... TO`, Data Pump) | Exportaciones no programadas | Investigación |

**Qué representa:** la auditoría (S65D3) solo aporta seguridad si alguien la analiza: los casos de uso convierten eventos en detecciones accionables para el SOC.

### 6.5 Política de parches con plazos

```text
 POLÍTICA DE PARCHES DE BASES DE DATOS (extracto)
 Fuentes: avisos de seguridad de PostgreSQL, Oracle Critical Patch Update, avisos de extensiones/herramientas/SO.
 Evaluación: en 5 días laborables desde la publicación (CVSS, exposición, explotación conocida).
 Plazos máximos de implantación en producción:
   Crítica explotable / expuesta ............ 14 días
   Crítica / alta ........................... 30 días
   Media .................................... siguiente ciclo trimestral
 Versiones mayores: actualizar antes del fin de soporte del proyecto/fabricante (planificación con 12 meses de antelación).
 Excepciones: aprobadas por el responsable del servicio y seguridad, con controles compensatorios y fecha de caducidad.
 Indicadores: % en plazo, exposición media en días, bases de datos fuera de soporte.
```

**Qué representa:** un compromiso medible que equilibra riesgo y operación; los plazos concretos los fija cada organización según su apetito de riesgo (día 5) y sus obligaciones (día 3).

---

## 7. Seguridad empresarial en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Restricción de administradores | Separación de roles; sin equivalente nativo a Database Vault | Database Vault (licencia según versión/edición), privilegios administrativos específicos |
| Análisis de privilegios | Consultas al catálogo, herramientas externas | Privilege Analysis |
| Evaluación de seguridad | CIS Benchmark, escáneres | DBSAT, Data Safe, CIS Benchmark |
| Auditoría | pgaudit, logs | Unified Auditing |
| Parches | Versiones menores trimestrales | Critical Patch Update trimestral, RU |
| Autenticación centralizada | LDAP, Kerberos/GSSAPI, certificados, IAM en la nube | Kerberos, RADIUS, certificados, integración con directorios (CMU), IAM en la nube |
| Seguridad de datos | RLS, privilegios de columna, pgcrypto | VPD, Label Security, Data Redaction, TDE (Advanced Security) |

---

## 8. Enfoque profesional DBA

- **Organizar la seguridad como programa**, alineado con un marco (ISO 27001, NIST CSF, CIS) y con roles claros.
- **Aplicar mínimo privilegio y separación de funciones**, también a los propios administradores.
- **Gobernar identidades y accesos**: cuentas nominales, PAM/JIT, cuentas de servicio con secretos gestionados, revisiones periódicas.
- **Mantener líneas base verificadas** automáticamente en toda la flota.
- **Gestionar vulnerabilidades y parches** con plazos y excepciones controladas.
- **Alimentar la detección** con auditoría centralizada y casos de uso en el SIEM.
- **Integrar la seguridad** en el desarrollo, los cambios, la nube y la cadena de suministro.
- **Medir** la eficacia del programa e informar.

---

## 9. Consideraciones técnicas

- **Database Vault, Advanced Security y Label Security** tienen requisitos de licencia según versión y edición.
- **La auditoría** debe enviarse fuera del alcance de los administradores para ser fiable.
- **Los servicios gestionados** limitan el acceso de superusuario y trasladan parte de los controles al proveedor.
- **Las líneas base CIS** deben adaptarse al contexto; aplicarlas sin pruebas puede romper servicios.
- **Los plazos de parches** deben equilibrarse con la estabilidad (pruebas, rolling).
- **La confianza cero** requiere identidad fuerte también para las cuentas de servicio.

---

## 10. Resumen conceptual

- **Seguridad empresarial**: políticas, procesos, roles, arquitectura y controles para proteger la confidencialidad, integridad y disponibilidad a escala.
- **Principios**: mínimo privilegio, defensa en profundidad, separación de funciones, confianza cero, seguro por defecto, asumir la brecha.
- **Gobierno**: roles (CISO, DPO, propietarios de datos, SOC, DBA), modelo de tres líneas, marcos (ISO 27001/27002, NIST CSF 2.0, CIS).
- **Arquitectura** por capas; **IAM/IGA** con PAM y JIT; **líneas base** verificadas; **vulnerabilidades y parches** con plazos; **detección** con SIEM/DAM.
- **Ciclo de vida**: desarrollo seguro, nube con responsabilidad compartida, cadena de suministro.
- **Métricas** del programa y papel del DBA como implantador, proveedor de evidencias y socio de seguridad.

---

## 11. Referencias y documentación

- [ISO/IEC 27001:2022 — Information security management systems](https://www.iso.org/standard/27001)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [CIS Controls v8](https://www.cisecurity.org/controls) · [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [PostgreSQL — Security Information](https://www.postgresql.org/support/security/)
- [PostgreSQL — Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)
- [Oracle Database Security Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database Vault Administrator's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dvadm/)
- [Oracle Critical Patch Updates, Security Alerts and Bulletins](https://www.oracle.com/security-alerts/)
