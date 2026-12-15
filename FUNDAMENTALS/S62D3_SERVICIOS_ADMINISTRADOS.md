# Semana 62 · Día 3 — Cloud, migraciones y seguridad empresarial: Servicios administrados

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Servicios de bases de datos administrados: modelos, responsabilidades, evaluación, comparación entre proveedores y el papel del DBA
> **Tecnologías:** AWS (RDS, Aurora), Azure (Database for PostgreSQL – Flexible Server, Oracle Database@Azure), Google Cloud (Cloud SQL, AlloyDB), OCI (Base Database, Exadata, Autonomous, Database with PostgreSQL). Las características de cada servicio cambian con frecuencia: las comparaciones son orientativas y deben verificarse.

---

## 1. Introducción

### 1.1 Definición

Un **servicio de base de datos administrado** (*managed database service*, DBaaS) es una oferta en la que un proveedor opera por el cliente la infraestructura y una parte variable de las tareas de administración de una base de datos (instalación, parches, backups, alta disponibilidad, monitorización básica), exponiendo una **API** y una consola para su ciclo de vida. El cliente sigue siendo responsable de los **datos**, el **diseño**, el **acceso** y, en distinta medida, del **rendimiento** y la **configuración**.

### 1.2 Propósito

- **Reducir el esfuerzo operativo** de tareas repetitivas y de bajo valor diferencial.
- **Acelerar** el aprovisionamiento (minutos en lugar de semanas).
- **Obtener capacidades** (HA entre zonas, PITR, réplicas entre regiones) sin construirlas.
- **Alinear** la base de datos con el modelo de consumo y automatización de la nube.

### 1.3 Importancia y contexto

Los días 1–2 y la semana 61 describieron servicios concretos. Esta lección da el **marco** para evaluarlos y compararlos, entender qué cambia en el trabajo del DBA y decidir **cuándo** conviene un servicio administrado, un servicio autónomo, una base de datos en Kubernetes con operador (S59) o una instalación autogestionada. Es una decisión técnica, económica y organizativa que el DBA debe saber argumentar.

---

## 2. Fundamentos y conceptos

### 2.1 Espectro de modelos

| Modelo | Quién gestiona qué | Ejemplos |
|---|---|---|
| **On-premise autogestionado** | Todo el cliente | Servidores propios (Etapas I–IV) |
| **IaaS** (base de datos en VMs cloud) | Proveedor: hardware, virtualización, red física. Cliente: SO, motor, backups, HA | PostgreSQL/Oracle en EC2, Azure VMs, OCI Compute |
| **Plataforma propia en Kubernetes** | Proveedor/equipo de plataforma: Kubernetes. Operador: ciclo de vida de la base de datos. Cliente/DBA: configuración y operación del operador | CloudNativePG, Zalando, PGO (S59) |
| **DBaaS con acceso al SO** | Proveedor: infraestructura, automatización asistida. Cliente: decide parches, tiene SYSDBA/root | OCI Base Database, Exadata Database Service, RDS Custom |
| **DBaaS administrado (PaaS)** | Proveedor: SO, motor, parches, backups, HA. Cliente: configuración permitida, esquemas, usuarios, rendimiento | RDS, Aurora, Azure Flexible Server, Cloud SQL, AlloyDB, OCI Database with PostgreSQL |
| **DBaaS autónomo / serverless** | Proveedor: además ajuste, escalado, índices; cliente: datos, acceso, aplicaciones | Autonomous Database, Aurora Serverless v2, otros serverless |

Cuanto más gestionado es el servicio, **menos control** y **menos trabajo operativo** hay, y más importante es conocer sus **límites**.

### 2.2 Matriz de responsabilidades

| Tarea | Autogestionado | IaaS | DBaaS (PaaS) | Autónomo |
|---|---|---|---|---|
| Hardware, centro de datos | Cliente | Proveedor | Proveedor | Proveedor |
| SO, parches del SO | Cliente | Cliente | Proveedor | Proveedor |
| Instalación y parches del motor | Cliente | Cliente | Proveedor (el cliente elige el momento/versión) | Proveedor |
| Backups y PITR | Cliente | Cliente | Proveedor (el cliente configura retención, copias, pruebas) | Proveedor |
| HA y failover | Cliente | Cliente | Proveedor (si se activa) | Proveedor |
| Configuración del motor | Cliente | Cliente | Cliente (parámetros permitidos) | Limitada |
| Ajuste de rendimiento | Cliente | Cliente | Cliente | Parcialmente proveedor |
| Esquema, consultas, índices | Cliente | Cliente | Cliente | Cliente (con ayuda automática) |
| Seguridad de acceso (usuarios, red, cifrado) | Cliente | Cliente | Compartida | Compartida |
| Datos y su clasificación | Cliente | Cliente | Cliente | Cliente |
| Costes | Cliente | Cliente | Cliente | Cliente |

### 2.3 Equivalencias entre proveedores (PostgreSQL)

| Función | AWS | Azure | Google Cloud | OCI |
|---|---|---|---|---|
| PostgreSQL gestionado | RDS for PostgreSQL | Database for PostgreSQL – Flexible Server | Cloud SQL for PostgreSQL | OCI Database with PostgreSQL |
| PostgreSQL "nativo de la nube" | Aurora PostgreSQL | (Elastic clusters / Cosmos DB for PostgreSQL para escalado horizontal) | AlloyDB for PostgreSQL | — |
| HA en región | Multi-AZ instance / cluster; Aurora Replicas | HA zone-redundant | Instancia regional (HA) | Multi-AD |
| Réplicas entre regiones | Cross-region replicas / Aurora Global Database | Geo-réplicas | Réplicas entre regiones | Según servicio |
| Pooler gestionado | RDS Proxy | PgBouncer integrado | Managed connection pooling (según disponibilidad) | — |
| Identidad cloud en la BD | IAM auth | Entra ID | IAM database authentication | IAM (según servicio) |

### 2.4 Equivalencias para Oracle

| Función | AWS | Azure | Google Cloud | OCI |
|---|---|---|---|---|
| Oracle gestionado | RDS for Oracle | — (Oracle Database@Azure) | — (Oracle Database@Google Cloud) | Base Database, Exadata, Autonomous |
| Con acceso al SO | RDS Custom for Oracle, EC2 | VMs | VMs (Bare Metal Solution) | Base Database, Exadata |
| Exadata / Autonomous | Oracle Database@AWS | Oracle Database@Azure | Oracle Database@Google Cloud | Nativo |
| RAC | No en RDS | En Exadata (Oracle Database@Azure) | En Exadata | Sí |

---

## 3. Arquitectura: criterios de evaluación

### 3.1 Evaluación funcional y técnica

| Criterio | Preguntas |
|---|---|
| **Compatibilidad** | ¿Versión, extensiones/opciones, colaciones, funciones (replicación lógica, `pg_cron`, Data Guard) que usa la aplicación? |
| **Disponibilidad** | ¿HA entre zonas? ¿Tiempo de failover? ¿SLA (porcentaje y condiciones)? ¿Comportamiento durante el mantenimiento? |
| **Durabilidad y recuperación** | ¿Retención de PITR? ¿Copias entre regiones/cuentas? ¿Inmutabilidad? ¿Restauración y su tiempo? |
| **DR** | ¿Réplicas entre regiones? ¿RPO/RTO alcanzables? ¿Procedimiento de promoción/switchover? |
| **Rendimiento** | ¿Clases de instancia, almacenamiento (IOPS, latencia), límites? ¿Herramientas de diagnóstico (carga, esperas, top SQL)? |
| **Escalabilidad** | ¿Escalado vertical (con parada?), réplicas de lectura, escalado horizontal? |
| **Seguridad** | ¿Red privada, cifrado con claves del cliente, TLS, identidad cloud, auditoría, certificaciones (ISO 27001, SOC 2, ENS, PCI DSS...)? |
| **Control y limitaciones** | ¿Superusuario/SYSDBA? ¿Acceso a archivos/logs? ¿Parámetros modificables? |
| **Operación** | ¿Ventanas de mantenimiento, control de versiones, fin de soporte, Blue/Green? |
| **Observabilidad** | ¿Métricas, logs, integración con Prometheus/Grafana/SIEM? |
| **Automatización** | ¿API completa, Terraform, operadores? |
| **Portabilidad** | ¿Salida del servicio (exportación lógica, replicación lógica hacia fuera)? |

### 3.2 Evaluación económica (coste total)

| Componente | Autogestionado | Administrado |
|---|---|---|
| Infraestructura | Servidores, almacenamiento, red, centro de datos (amortización) | Instancias, almacenamiento, E/S, backups, transferencia |
| Licencias | Motor y sistema (Oracle) | Incluidas o BYOL |
| Personal | Operación completa (instalación, parches, backups, HA, guardias) | Operación reducida (pero no nula) |
| Herramientas | Backup, monitorización, HA | Parcialmente incluidas |
| Riesgo | Incidentes por errores operativos | Dependencia del proveedor, límites |
| Variables ocultas | Capacidad ociosa | Transferencia de datos, E/S (Aurora Standard), réplicas, retención de backups, soporte extendido de versiones antiguas |

El **coste total de propiedad (TCO)** compara ambos escenarios en varios años, incluyendo personal y riesgo, no solo la factura mensual.

### 3.3 Dependencia del proveedor (*lock-in*) y estrategia de salida

| Fuente de dependencia | Mitigación |
|---|---|
| Funciones propietarias (Aurora Global Database, Autonomous, extensiones propias) | Usarlas conscientemente; documentar alternativas |
| Formato de backups del servicio (instantáneas) | **Backups lógicos portables** periódicos (S61D3) |
| Integraciones (IAM, monitorización, red) | Abstracciones (IaC con módulos, observabilidad común) |
| Volumen de datos y coste de transferencia de salida | Planificar la salida (replicación lógica hacia el destino, ventanas) |
| Conocimiento del equipo | Formación en estándares (PostgreSQL/Oracle) además del servicio |

Una **estrategia de salida** documentada (y probada en parte) es una buena práctica y, en algunos sectores, un requisito normativo (por ejemplo, en servicios financieros).

### 3.4 Árbol de decisión simplificado

```text
 ¿Requiere funciones que el servicio gestionado no permite (superusuario, extensiones no soportadas,
  acceso al SO, RAC fuera de Exadata, herramientas propias de backup)?
   ├── Sí → IaaS / Kubernetes con operador / DBaaS con acceso al SO (Base DB, Exadata, RDS Custom)
   └── No
        ¿Requisitos de soberanía/latencia que obligan a on-premise?
          ├── Sí → On-premise / Cloud@Customer / plataforma Kubernetes propia
          └── No
               ¿Se busca automatización máxima y se aceptan restricciones?
                 ├── Sí → Autónomo / serverless
                 └── No → DBaaS administrado (PaaS) con HA, PITR, réplicas según RPO/RTO
```

---

## 4. Funcionamiento interno: el trabajo del DBA con servicios administrados

### 4.1 Lo que el DBA deja de hacer

- Instalar y parchear el sistema operativo y el motor.
- Construir y mantener la HA (Patroni, Data Guard básico), los backups físicos y su almacenamiento.
- Sustituir hardware y gestionar la capacidad física.

### 4.2 Lo que el DBA sigue haciendo (y lo nuevo)

| Área | Actividades |
|---|---|
| **Diseño** | Modelo de datos, índices, particionamiento, elección de servicio, clase y almacenamiento |
| **Rendimiento** | Análisis de consultas y esperas (Performance Insights, Query Store, Performance Hub), ajuste de parámetros permitidos |
| **Fiabilidad** | Configurar HA, backups, copias externas e inmutables, réplicas; **probar** restauraciones y failovers |
| **Seguridad** | Red privada, identidad cloud, roles y privilegios mínimos, cifrado con claves propias, auditoría |
| **Ciclo de vida** | Planificar versiones (menores, mayores, fin de soporte), Blue/Green, migraciones |
| **Costes (FinOps)** | Dimensionamiento, reservas, almacenamiento y E/S, retención de backups, entornos no productivos apagados |
| **Automatización** | IaC (Terraform), pipelines, políticas como código |
| **Gobierno** | Estándares de la organización (etiquetas, configuraciones obligatorias), cumplimiento, inventario multinube |
| **Soporte** | Interlocución con el proveedor en incidentes del servicio |

### 4.3 SLA y realidad operativa

- El **SLA** del proveedor define un porcentaje de disponibilidad (por ejemplo, para configuraciones con HA) y **créditos** si no se cumple; no compensa el impacto en el negocio.
- Suele excluir mantenimientos programados, errores del cliente y configuraciones sin HA.
- La disponibilidad **real** de la aplicación depende también de la red, del comportamiento de los clientes ante failovers y de la arquitectura completa (S51D1).

### 4.4 Mantenimiento impuesto por el proveedor

- Los proveedores **retiran versiones** del motor y de componentes en fechas anunciadas; si el cliente no actualiza, se aplica la actualización automáticamente o se cobra soporte extendido.
- Los mantenimientos del proveedor (parches de seguridad) pueden causar reinicios o failovers en la ventana configurada.
- El DBA debe **suscribirse a las notificaciones** del proveedor (eventos, Health Dashboard, avisos de fin de soporte) e incorporarlas a la planificación.

---

## 5. Conceptos técnicos importantes

### 5.1 Gobierno de una flota multinube

| Práctica | Implementación |
|---|---|
| Inventario único | Repositorio DBA / CMDB con todas las bases de datos (on-premise, cloud, Kubernetes) (S54D4) |
| Estándares por tier | Requisitos mínimos (HA, retención, copias externas, cifrado, monitorización) aplicados con IaC y políticas (AWS Config, Azure Policy, OCI Security Zones) |
| Etiquetado obligatorio | `sistema`, `entorno`, `tier`, `propietario`, `coste` |
| Observabilidad común | Métricas y logs de todos los servicios en la misma plataforma (S60, S61D5) |
| Runbooks por servicio | Procedimientos específicos (failover, restauración, promoción) de cada proveedor (S52D4) |
| Pruebas periódicas | Restauración y DR en cada plataforma (S52) |

### 5.2 Riesgos de los servicios administrados

| Riesgo | Mitigación |
|---|---|
| Configuraciones por defecto inseguras o insuficientes (acceso público, sin HA, retención corta) | Estándares obligatorios + políticas automáticas |
| Pérdida de backups al eliminar recursos | Protección contra borrado, copias en otra cuenta, inmutabilidad (S61D3) |
| Costes descontrolados | Presupuestos, alertas de coste, revisión periódica |
| Incidentes del proveedor | Arquitectura multizona/multirregión según criticidad; DR probada |
| Falta de visibilidad interna | Herramientas de diagnóstico del servicio + exporters con SQL |
| Cambios del proveedor (retirada de funciones/versiones) | Seguimiento de avisos; planificación |

### 5.3 Servicios administrados frente a Kubernetes con operadores

| Aspecto | Servicio administrado | Kubernetes + operador (S59) |
|---|---|---|
| Esfuerzo operativo | Bajo | Medio-alto (plataforma Kubernetes + operador) |
| Control | Limitado | Alto (extensiones, configuración, versiones) |
| Portabilidad | Baja-media | Alta (cualquier Kubernetes) |
| Integración con la plataforma de aplicaciones | Mediante red e IAM | Nativa (mismo clúster, GitOps) |
| Coste | Prima por la gestión | Infraestructura + personal |
| Madurez requerida del equipo | Menor | Mayor (Kubernetes + base de datos) |

### 5.4 Contratos y cumplimiento

- Revisar: ubicación de los datos (regiones), subprocesadores, certificaciones, acuerdos de tratamiento de datos (RGPD), cifrado y control de claves (claves del cliente, HSM), derecho de auditoría, notificación de incidentes, retención y eliminación de datos al terminar el servicio.
- Algunos sectores exigen estrategias de salida, pruebas de continuidad y concentración limitada en un único proveedor.

---

## 6. Ejemplos ilustrativos

### 6.1 Matriz de decisión para un nuevo sistema

```text
Sistema: "Facturación electrónica" — Tier 1, PostgreSQL, 300 GB, 2 000 TPS pico, RPO 5 min, RTO 30 min
Requisitos: extensiones pg_partman, pgaudit; datos en la UE; integración con aplicaciones en AWS.

Criterio (peso)             RDS PG   Aurora PG   K8s+CNPG (EKS)   EC2 autogestionado
--------------------------  -------  ----------  ---------------  ------------------
Compatibilidad (20)            18        17            20                20
HA / DR (20)                   16        19            17                14
Operación (20)                 18        18            12                 8
Seguridad/cumplimiento (15)    14        14            13                12
Coste 3 años (15)              12        10            11                11
Portabilidad (10)               6         4             9                 9
--------------------------  -------  ----------  ---------------  ------------------
Total (100)                    84        82            82                74
Decisión: RDS for PostgreSQL Multi-AZ DB cluster + réplica entre regiones; backups lógicos semanales a S3
con Object Lock para la estrategia de salida. Revisión en 12 meses.
```

**Qué representa:** una decisión argumentada con criterios ponderados (adaptables a cada organización), que deja constancia del motivo y de las mitigaciones de la dependencia. Las puntuaciones son ilustrativas.

### 6.2 Estándar de la organización para bases de datos administradas (extracto)

```text
ESTÁNDAR DBA-STD-07 — Bases de datos en servicios administrados (v2)
Tier 0–1:
[ ] HA entre zonas activada (Multi-AZ / zone-redundant / multi-AD).
[ ] Sin acceso público; red privada; TLS obligatorio.
[ ] Cifrado con clave gestionada por el cliente (KMS / Key Vault / OCI Vault).
[ ] PITR ≥ 14 días; copia diaria en otra región y en cuenta de backup con inmutabilidad (≥ 35 días).
[ ] Backups lógicos semanales en almacenamiento inmutable (estrategia de salida).
[ ] Protección contra borrado; instantánea final obligatoria.
[ ] Autenticación con identidad cloud para personas; usuarios de aplicación con privilegios mínimos.
[ ] Métricas y logs integrados en la plataforma común; alarmas mínimas (S61D5).
[ ] Prueba de restauración trimestral y de failover semestral registradas.
[ ] Definido en Terraform; etiquetas obligatorias; revisión por PR.
```

**Qué representa:** los aprendizajes de las Etapas IV y V convertidos en requisitos verificables para cualquier proveedor, aplicables con políticas automáticas.

### 6.3 Comprobación automática de cumplimiento (AWS Config / consulta)

```bash
# Instancias RDS sin cifrado, con acceso público o sin Multi-AZ en producción
aws rds describe-db-instances --query "DBInstances[?
   (StorageEncrypted==\`false\` || PubliclyAccessible==\`true\` || MultiAZ==\`false\`)
   && TagList[?Key=='entorno' && Value=='produccion']].[DBInstanceIdentifier,StorageEncrypted,PubliclyAccessible,MultiAZ]" \
  --output table
```

**Qué representa:** una verificación simple del estándar sobre la flota; en la práctica se implementa con reglas gestionadas (AWS Config, Azure Policy, OCI Cloud Guard/Security Zones) que detectan y, en su caso, impiden configuraciones no conformes.

### 6.4 Plan de salida (resumen)

```text
PLAN DE SALIDA — pg-factura (RDS for PostgreSQL)
1. Destino alternativo validado: PostgreSQL 17 en Kubernetes (CNPG) / otro proveedor.
2. Mecanismo: replicación lógica desde RDS hacia el destino (S61D4) + corte planificado;
   alternativa: restauración del backup lógico semanal (RPO 7 días) en caso de indisponibilidad del proveedor.
3. Dependencias propietarias: ninguna crítica (sin funciones exclusivas de Aurora); IAM auth → contraseñas/certificados.
4. Coste de salida estimado: transferencia de 300 GB + doble ejecución durante 2 semanas.
5. Prueba: restauración anual del backup lógico en el destino alternativo (registrada).
```

**Qué representa:** la estrategia de salida documentada y parcialmente probada que reduce el riesgo de dependencia y responde a requisitos regulatorios.

---

## 7. PostgreSQL y Oracle en servicios administrados

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Oferta | Muy amplia (todos los proveedores, varias variantes) | RDS for Oracle; servicios nativos en OCI; Oracle Database@ otras nubes |
| Portabilidad | Alta (motor abierto, mismo formato lógico) | Media (Data Pump entre plataformas Oracle; licencias) |
| Funciones propietarias de la nube | Aurora, AlloyDB (compatibles con PostgreSQL) | Autonomous, Exadata |
| Licencias | No aplica | License Included / BYOL; políticas de nubes autorizadas |
| Control máximo | IaaS / Kubernetes | IaaS / Base Database / Exadata |

---

## 8. Enfoque profesional DBA

- **Evaluar con criterios explícitos** (funcionalidad, disponibilidad, recuperación, seguridad, control, coste total, portabilidad) y documentar la decisión.
- **Conocer la matriz de responsabilidades** de cada servicio y cubrir lo que queda en manos del cliente.
- **Definir estándares** por tier para servicios administrados y aplicarlos con políticas e IaC.
- **Mitigar la dependencia** con backups lógicos, estrategias de salida y uso consciente de funciones propietarias.
- **Gestionar costes** (FinOps) y el ciclo de vida impuesto por el proveedor.
- **Mantener la observabilidad y los runbooks** comunes a toda la flota.
- **Seguir siendo experto en el motor**: el servicio administrado no sustituye el conocimiento de PostgreSQL y Oracle.

---

## 9. Consideraciones técnicas

- **Las comparaciones entre proveedores** quedan obsoletas rápidamente: revisarlas periódicamente.
- **El SLA** no cubre el impacto en el negocio ni las configuraciones sin HA.
- **Los costes ocultos** (transferencia, E/S, réplicas, soporte extendido) pueden superar el coste de las instancias.
- **Las funciones propietarias** aumentan la dependencia.
- **Las retiradas de versiones** obligan a planificar actualizaciones.
- **Las licencias de Oracle** en nubes de terceros siguen reglas específicas.

---

## 10. Resumen conceptual

- Los **servicios administrados** trasladan al proveedor la operación de la infraestructura y parte de la administración; el cliente conserva **datos, diseño, acceso, rendimiento, recuperación verificada y costes**.
- **Espectro**: autogestionado → IaaS → Kubernetes con operador → DBaaS con acceso al SO → **DBaaS administrado** → **autónomo/serverless**.
- **Evaluación**: compatibilidad, HA, durabilidad, DR, rendimiento, seguridad, control, operación, observabilidad, automatización, **portabilidad** y **TCO**.
- **Dependencia del proveedor**: backups lógicos, estrategia de salida, uso consciente de funciones propietarias.
- **El DBA** evoluciona hacia diseño, rendimiento, fiabilidad, seguridad, FinOps, automatización y gobierno de una **flota multinube**.

---

## 11. Referencias y documentación

- [AWS — Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Microsoft — Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility)
- [Google Cloud — Cloud SQL for PostgreSQL](https://cloud.google.com/sql/docs/postgres)
- [Google Cloud — AlloyDB for PostgreSQL](https://cloud.google.com/alloydb/docs)
- [Oracle — OCI Database Services](https://docs.oracle.com/en-us/iaas/Content/Database/home.htm)
- [AWS Well-Architected Framework — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [FinOps Foundation — FinOps Framework](https://www.finops.org/framework/)
- EBA — *Guidelines on outsourcing arrangements* y Reglamento (UE) 2022/2554 (DORA): requisitos de estrategias de salida y gestión del riesgo de proveedores TIC en el sector financiero
