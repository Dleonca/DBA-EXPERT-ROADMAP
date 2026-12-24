# Semana 71 · Día 5 — DBA Senior: Documentación

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Documentación de plataformas de bases de datos: tipos de documentos (arquitectura, decisiones, estándares, inventario, fichas de servicio, runbooks, diccionario de datos, cumplimiento), audiencias, documentación como código, generación automática desde el catálogo del motor, diagramas, mantenimiento, búsqueda y gobierno
> **Tecnologías:** Markdown/AsciiDoc en repositorios Git, generadores de sitios (MkDocs, Docusaurus, Antora), wikis (Confluence), diagramas como código (Mermaid, PlantUML, Structurizr/C4), herramientas de documentación de esquemas (SchemaSpy, tbls); comentarios del catálogo (`COMMENT ON` en PostgreSQL y Oracle) y vistas del diccionario de datos. Complementa S52D4 (runbooks).

---

## 1. Introducción

### 1.1 Definición

La **documentación** de una plataforma de bases de datos es el conjunto de información escrita, versionada y accesible que explica **qué existe, por qué es así, cómo funciona, cómo se opera y quién es responsable**. Abarca desde la arquitectura y las decisiones de diseño hasta los procedimientos operativos, el inventario, el diccionario de datos y las evidencias de cumplimiento.

### 1.2 Propósito

| Objetivo | Ejemplo |
|---|---|
| **Operar con fiabilidad** | Runbooks que permiten a la guardia actuar a las 3 de la madrugada (S52D4, S70) |
| **Reducir la dependencia de personas** | El conocimiento no se va con quien deja el equipo |
| **Acelerar la incorporación** | Una persona nueva entiende la plataforma en días, no en meses |
| **Tomar mejores decisiones** | Las decisiones pasadas y su contexto están registradas |
| **Cumplir y auditar** | Evidencias de controles, políticas y procedimientos (S65) |
| **Coordinar** | Los equipos de aplicación saben cómo usar la plataforma y qué esperar de ella (SLO, día 2) |

### 1.3 Importancia y contexto

A lo largo de la semana aparecieron documentos clave: registros de cambio (día 1), especificaciones de SLO (día 2), planes de capacidad (día 3) y análisis de costes (día 4); la semana 70 añadió cronologías y postmortems. Esta lección organiza la documentación como un **sistema** con tipos, audiencias, ciclo de vida y propietarios. Para el DBA senior, una documentación útil y actualizada es una de las herramientas de mayor impacto y una señal de madurez del equipo.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de documentación (marco Diátaxis)

| Tipo | Orientado a | Pregunta que responde | Ejemplo de base de datos |
|---|---|---|---|
| **Tutorial** | Aprendizaje | ¿Cómo empiezo? | "Primeros pasos con la plataforma PostgreSQL interna" |
| **Guía práctica** (*how-to*) | Tarea | ¿Cómo hago X? | "Cómo solicitar una réplica de lectura", runbooks |
| **Referencia** | Información | ¿Qué es exactamente X? | Parámetros estándar, inventario, diccionario de datos |
| **Explicación** | Comprensión | ¿Por qué es así? | Arquitectura de alta disponibilidad y sus compromisos |

Mezclar tipos en un mismo documento (por ejemplo, un runbook lleno de explicaciones históricas) lo hace menos útil para cada propósito.

### 2.2 Catálogo de documentos de una plataforma de bases de datos

| Documento | Contenido | Audiencia |
|---|---|---|
| **Arquitectura de la plataforma** | Componentes, topologías, alta disponibilidad, DR, redes, seguridad, diagramas | Equipo, arquitectura, auditoría |
| **Registros de decisiones de arquitectura (ADR)** | Decisión, contexto, alternativas, consecuencias | Equipo, futuros miembros |
| **Estándares** | Versiones soportadas, configuración base, nomenclatura, seguridad, patrones de cambio (día 1) | Equipo, desarrollo |
| **Inventario / CMDB** | Bases de datos, versiones, propietarios, criticidad, entorno, ubicación, dependencias | Operaciones, gestión |
| **Fichas de servicio** | Por servicio de datos: propietario, SLO, topología, RPO/RTO, contactos, dependencias, runbooks | Guardia, equipos de producto |
| **Runbooks** (S52D4) | Procedimientos operativos y de incidentes paso a paso | Guardia, operaciones |
| **Diccionario de datos** | Tablas, columnas, significado de negocio, clasificación de datos (personales, sensibles) | Desarrollo, analítica, protección de datos |
| **Guías para usuarios de la plataforma** | Cómo conectarse, buenas prácticas, límites, cómo pedir cambios | Equipos de desarrollo |
| **Documentación de cumplimiento** | Políticas, controles, evidencias (backups probados, revisiones de acceso, auditoría) | Auditoría, seguridad |
| **Postmortems y lecciones aprendidas** (S70D5, S52D5) | Incidentes y aprendizaje | Toda la organización técnica |
| **Planes** (capacidad, DR, costes) | Días 3–4, S51 | Dirección, equipo |

### 2.3 Atributos de una buena documentación

| Atributo | Significado |
|---|---|
| **Correcta y actual** | Refleja el estado real (fecha de última revisión visible) |
| **Encontrable** | Un lugar conocido, buscable, con enlaces desde alertas, tickets y paneles |
| **Con propietario** | Alguien responde de su exactitud |
| **Adecuada a la audiencia** | Nivel técnico y tipo de documento correctos |
| **Concisa y estructurada** | Plantillas, títulos claros, pasos numerados |
| **Versionada** | Historial de cambios y revisiones |
| **Verificable** | Los procedimientos se prueban (simulacros, S52) |

### 2.4 Documentación generada frente a escrita

| Generada automáticamente | Escrita por personas |
|---|---|
| Inventario (desde la monitorización, la nube, Terraform) | Arquitectura y su razonamiento |
| Esquemas y relaciones (desde el catálogo) | Decisiones (ADR) |
| Configuración real (desde Ansible/Patroni/Terraform) | Runbooks y guías |
| Diccionario técnico (columnas, tipos, restricciones) | Significado de negocio (comentarios) |
| Métricas y SLO (paneles) | Postmortems |

Regla: **generar todo lo que pueda generarse** (siempre actual) y **escribir lo que solo las personas saben** (el porqué, el contexto, el significado).

---

## 3. Arquitectura de la documentación

### 3.1 Documentación como código

```text
 repositorio "plataforma-datos-docs" (o carpeta docs/ junto al código de infraestructura)
 ├── arquitectura/      visión general, alta disponibilidad, DR, red, seguridad (+ diagramas como código)
 ├── decisiones/        ADR-0001-..., ADR-0002-...
 ├── estandares/        versiones, configuracion-base, nomenclatura, cambios-de-esquema
 ├── servicios/         una ficha por servicio de datos (bd-pedidos.md, dw-finanzas.md)
 ├── runbooks/          incidentes y operaciones (enlazados desde las alertas)
 ├── guias/             para equipos de desarrollo
 ├── postmortems/       PM-2026-112.md ...
 ├── generado/          inventario, esquemas (producido por la canalización; no editar a mano)
 └── mkdocs.yml         sitio publicado internamente con búsqueda
```

| Ventaja | Descripción |
|---|---|
| Revisión | Cambios por *pull request*, revisados como el código |
| Historial | Quién cambió qué y por qué |
| Cercanía al código | La documentación se actualiza en el mismo cambio que la infraestructura |
| Automatización | Comprobación de enlaces, plantillas, generación de secciones, publicación |
| Búsqueda | Sitio estático con búsqueda o integración con el buscador corporativo |

Las wikis siguen siendo útiles para contenido colaborativo y menos técnico; lo importante es **un lugar canónico** para cada tipo de documento.

### 3.2 Diagramas

| Enfoque | Uso |
|---|---|
| **Modelo C4** (contexto, contenedores, componentes, código) | Niveles de detalle coherentes para distintas audiencias |
| **Diagramas como código** (Mermaid, PlantUML, Structurizr) | Versionados, revisables, generables |
| Diagramas de topología | Primario/réplicas, zonas, regiones, flujos de replicación y backup |
| Diagramas de flujo de datos | Origen, transformaciones y destinos (también para protección de datos) |
| Modelos entidad–relación | Generados desde el catálogo (SchemaSpy, tbls) |

Un diagrama debe indicar su **fecha** y su **alcance**, y preferiblemente generarse o validarse contra el estado real.

### 3.3 Inventario y CMDB

| Atributo por base de datos | Fuente preferente |
|---|---|
| Identificador, motor, versión, edición | Descubrimiento automático (exporters, API cloud, OEM) |
| Entorno, criticidad, servicio, propietario, centro de coste | Etiquetas (día 4) / registro de servicios |
| Topología (primario, réplicas, DR) | Patroni/operadores, Data Guard Broker |
| Ubicación (zona, región, CPD) | API cloud / infraestructura como código |
| Copias de seguridad y retención | Herramienta de backup |
| Datos personales o sensibles | Clasificación de datos (diccionario) |
| Fin de soporte de la versión | Calendario de versiones de PostgreSQL / Oracle Lifetime Support |
| Dependencias (aplicaciones, integraciones, FDW/enlaces) | Registro manual + descubrimiento de conexiones |

### 3.4 Diccionario de datos y comentarios en el catálogo

- Ambos motores permiten **comentarios** en tablas, columnas y otros objetos (`COMMENT ON`), que se almacenan en el catálogo, viajan con el esquema (migraciones) y pueden extraerse automáticamente.
- El diccionario de negocio (significado, propietario del dato, clasificación) puede vivir en los comentarios, en un catálogo de datos (herramientas de gobierno del dato) o en ambos sincronizados.

---

## 4. Funcionamiento interno: ciclo de vida de la documentación

### 4.1 Creación con plantillas

| Documento | Plantilla mínima |
|---|---|
| ADR | Título, estado, fecha, contexto, decisión, alternativas consideradas, consecuencias |
| Ficha de servicio | Propietario, descripción, SLO, topología, RPO/RTO, dependencias, contactos, runbooks, riesgos conocidos |
| Runbook | Síntoma/alerta, impacto, verificación, pasos, verificación posterior, vuelta atrás, escalamiento (S52D4) |
| Estándar | Alcance, regla, justificación, excepciones y cómo solicitarlas, fecha de revisión |
| Postmortem | Estructura de S70D5 |

### 4.2 Mantenimiento

| Práctica | Descripción |
|---|---|
| **Definición de terminado** | Un cambio (día 1) no está terminado hasta actualizar la documentación afectada |
| **Revisión periódica** | Fecha de última revisión y propietario en cada documento; revisión trimestral de runbooks críticos |
| **Revisión tras uso** | Después de cada incidente, la guardia corrige el runbook usado (S70D5) |
| **Detección de obsolescencia** | Documentos sin revisar en > N meses marcados automáticamente |
| **Pruebas** | Simulacros que ejecutan runbooks reales (S52, día 6 de S70) |
| **Retirada** | Eliminar o archivar documentos obsoletos (un documento incorrecto es peor que ninguno) |

### 4.3 Encontrabilidad

- **Enlaces desde donde se necesitan**: anotación `runbook_url` en cada alerta (S70D1), enlace a la ficha de servicio desde el panel de Grafana y desde el ticket, enlace al estándar desde las plantillas de migración.
- **Nombres predecibles** y estructura estable.
- **Búsqueda** integrada en el sitio de documentación.
- **Página de inicio** por audiencia (guardia, desarrolladores, auditoría).

### 4.4 Documentación y seguridad

| Aspecto | Práctica |
|---|---|
| Secretos | Nunca en la documentación (contraseñas, claves): referencias al gestor de secretos (S65D5) |
| Información sensible | Topologías detalladas, procedimientos de emergencia y vulnerabilidades con acceso restringido |
| Datos personales | No incluir datos reales en ejemplos; usar datos ficticios |
| Acceso en emergencias | Los runbooks deben estar accesibles aunque fallen los sistemas habituales (copia fuera de la plataforma afectada) |

---

## 5. Conceptos técnicos importantes

### 5.1 Documentación orientada a la operación

| Necesidad de la guardia | Documento |
|---|---|
| ¿Qué es este sistema y a quién afecta? | Ficha de servicio |
| ¿Qué hago con esta alerta? | Runbook enlazado en la alerta |
| ¿A quién escalo? | Matriz de escalamiento (S70D4) |
| ¿Cómo está construido? | Arquitectura y diagrama de topología |
| ¿Qué cambió recientemente? | Calendario de cambios (día 1) |
| ¿Pasó antes? | Postmortems y errores conocidos |

### 5.2 Indicadores

| Indicador | Uso |
|---|---|
| % de alertas críticas con runbook | Preparación operativa |
| % de servicios con ficha completa | Cobertura |
| Documentos con revisión vencida | Obsolescencia |
| % de tablas/columnas con comentario en esquemas críticos | Calidad del diccionario |
| Hallazgos de documentación en postmortems ("el runbook estaba desactualizado") | Eficacia del mantenimiento |
| Tiempo de incorporación de nuevas personas | Utilidad global |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Documentación dispersa en correos, chats y carpetas personales | Nadie la encuentra |
| Documentos sin propietario ni fecha | Obsolescencia invisible |
| Escribir a mano lo que puede generarse | Inventarios y esquemas desactualizados |
| Explicar el qué sin el porqué | Decisiones revertidas por desconocimiento del contexto |
| Runbooks no probados | Fallan en el incidente |
| Secretos en la documentación | Riesgo de seguridad |
| Documentación excesiva y redundante | Contradicciones, coste de mantenimiento |
| Documentar solo al final del proyecto | Información perdida o incompleta |

### 5.4 Cultura de documentación

- Valorar la documentación como parte del trabajo (no como tarea secundaria): revisarla en los *pull requests*, reconocerla en las evaluaciones.
- El DBA senior **da ejemplo** y establece plantillas, estructura y revisiones.
- Escribir para el lector que llegará después (a menudo, uno mismo dentro de seis meses).

---

## 6. Ejemplos ilustrativos

### 6.1 Registro de decisión de arquitectura (ADR)

```markdown
# ADR-0014: Replicación síncrona por quórum en bd-pedidos

- Estado: Aceptada
- Fecha: 2026-12-10
- Responsables: equipo plataforma-datos (A. Ruiz, L. Gómez)

## Contexto
El SLO de bd-pedidos exige RPO 0 ante el fallo de un nodo (SLO-PED-03). Con una sola réplica síncrona
(`FIRST 1`), su caída bloquea los commits o fuerza la degradación a asíncrono. Latencia p99 de commit actual: 3 ms.

## Decisión
Tres nodos en tres zonas (un primario y dos réplicas) con `synchronous_mode: quorum` de Patroni 4 (`ANY 1`), según S68D4.

## Alternativas consideradas
1. `FIRST 1` con `synchronous_mode_strict`: bloqueo de commits si cae la réplica síncrona.
2. Asíncrona: incumple RPO 0.
3. Servicio gestionado con almacenamiento replicado: descartado por requisitos de extensiones (ADR-0009).

## Consecuencias
- (+) Tolera la caída de una réplica sin bloquear ni perder datos confirmados.
- (−) Una instancia adicional (+X €/mes, ver análisis de costes CST-2026-11).
- (−) Requiere Patroni ≥ 4.0: actualización planificada en CHG-2026-1310.
- Revisar si cambia el SLO o la topología de zonas.
```

**Qué representa:** el registro del **porqué**: contexto, alternativas y consecuencias (técnicas y de coste), enlazado con el SLO, otras decisiones y el cambio que la implanta; evita que dentro de un año alguien "simplifique" la topología sin conocer el requisito.

### 6.2 Comentarios en el catálogo y extracción del diccionario (PostgreSQL)

```sql
COMMENT ON TABLE ventas.pedidos IS 'Pedidos de clientes. Propietario del dato: Dirección Comercial. Retención: 10 años.';
COMMENT ON COLUMN ventas.pedidos.estado IS 'Estado del ciclo de vida: PENDIENTE, PAGADO, ENVIADO, CANCELADO.';
COMMENT ON COLUMN ventas.clientes.email IS '[DATO PERSONAL] Correo de contacto. Base legal: contrato. Seudonimizar en entornos no productivos.';

-- Diccionario generado
SELECT c.table_schema, c.table_name, c.column_name, c.data_type, c.is_nullable,
       col_description(format('%I.%I', c.table_schema, c.table_name)::regclass, c.ordinal_position) AS descripcion
FROM   information_schema.columns c
WHERE  c.table_schema = 'ventas'
ORDER  BY c.table_name, c.ordinal_position;
```

**Qué representa:** el significado de negocio y la clasificación de datos viven junto al esquema (se versionan con las migraciones) y se extraen para generar el diccionario; las columnas marcadas como datos personales alimentan también los procesos de protección de datos.

### 6.3 Comentarios y diccionario en Oracle

```sql
COMMENT ON TABLE ventas.pedidos IS 'Pedidos de clientes. Propietario del dato: Dirección Comercial. Retención: 10 años.';
COMMENT ON COLUMN ventas.clientes.email IS '[DATO PERSONAL] Correo de contacto. Seudonimizar en no productivos.';

SELECT c.table_name, c.column_name, c.data_type, c.nullable, cc.comments
FROM   all_tab_columns c
LEFT   JOIN all_col_comments cc
       ON cc.owner = c.owner AND cc.table_name = c.table_name AND cc.column_name = c.column_name
WHERE  c.owner = 'VENTAS'
ORDER  BY c.table_name, c.column_id;
```

**Qué representa:** el mismo mecanismo en Oracle, con las vistas del diccionario (`ALL_TAB_COLUMNS`, `ALL_COL_COMMENTS`, `ALL_TAB_COMMENTS`); en 23ai existen además anotaciones (*annotations*) para metadatos estructurados en los objetos.

### 6.4 Ficha de servicio

```markdown
# Ficha de servicio: bd-pedidos

| Campo | Valor |
|---|---|
| Descripción | Base de datos transaccional de pedidos y pagos |
| Propietario técnico / negocio | Equipo plataforma-datos / Dirección Comercial |
| Criticidad | Alta (SEV1 si no acepta escrituras) |
| Motor y versión | PostgreSQL 17.6 — Patroni 4.0 — 3 nodos (zonas a, b, c) |
| SLO | Disponibilidad escritura 99,95 %; latencia < 200 ms 99 %; ver SLO-PED |
| RPO / RTO | 0 / 2 min (nodo) · < 1 min / 30 min (región, réplica en eu-west-3) |
| Backups | pgBackRest: completo semanal, diferencial diario, WAL continuo; retención 35 días; prueba de restauración mensual |
| Dependencias | etcd (3 zonas), PgBouncer, pasarela de pago (vía aplicación), DW (replicación lógica) |
| Usuarios | api-pedidos, api-pagos, carga DW |
| Runbooks | conexiones-agotadas, failover-manual, replicacion-retrasada, pg_wal-lleno |
| Escalamiento | Guardia DBA → DBA senior → proveedor de soporte (contrato SUP-2026-04) |
| Riesgos conocidos | Tabla `lineas_pedido` con clave `integer` al 61 % (PRB-2026-090) |
| Última revisión | 2026-12-01 (L. Gómez) |
```

**Qué representa:** la "página única" que necesita cualquier persona que interviene en el servicio, especialmente la guardia: qué es, cuánto importa, cómo está construido, qué se promete, cómo se recupera, de qué depende, qué hacer y a quién llamar.

### 6.5 Inventario generado y diagrama como código

```bash
#!/usr/bin/env bash
# generar_inventario.sh — produce docs/generado/inventario.md desde los nodos registrados (ilustrativo)
echo "| Clúster | Nodo | Rol | Versión | Tamaño | Generado |" >  docs/generado/inventario.md
echo "|---|---|---|---|---|---|"                               >> docs/generado/inventario.md
for host in $(cat inventario_hosts.txt); do
  psql -h "$host" -d postgres -XAt -F '|' -c "
    SELECT current_setting('cluster_name'), inet_server_addr(),
           CASE WHEN pg_is_in_recovery() THEN 'réplica' ELSE 'primario' END,
           current_setting('server_version'),
           (SELECT pg_size_pretty(sum(pg_database_size(datname))) FROM pg_database), now()::date" | sed 's/^/| /; s/$/ |/' >> docs/generado/inventario.md
done
```

````markdown
```mermaid
flowchart LR
  app[api-pedidos] --> pgb[PgBouncer x2]
  pgb --> p[(pg-a1 primario)]
  p -- síncrona ANY 1 --> r1[(pg-b1)]
  p -- síncrona ANY 1 --> r2[(pg-c1)]
  r1 -- asíncrona --> dr[(pg-dr1 eu-west-3)]
  p -. WAL .-> repo[(pgBackRest repo S3)]
```
````

**Qué representa:** el inventario se regenera periódicamente desde los propios servidores (siempre actual, sin edición manual), y el diagrama de topología vive como texto versionado junto a la documentación, de modo que se revisa en el mismo *pull request* que cambia la arquitectura.

---

## 7. Fuentes de documentación generada en PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Comentarios de objetos | `COMMENT ON`; `obj_description`, `col_description` | `COMMENT ON`; `ALL_TAB_COMMENTS`, `ALL_COL_COMMENTS`; anotaciones (23ai) |
| Estructura del esquema | `information_schema`, `pg_catalog` | `ALL_TABLES`, `ALL_TAB_COLUMNS`, `ALL_CONSTRAINTS` |
| DDL | `pg_dump --schema-only` | `DBMS_METADATA.GET_DDL` |
| Configuración | `pg_settings` (con `source`) | `V$PARAMETER`, `V$SPPARAMETER` |
| Versiones y parches | `version()`, extensiones (`pg_extension`) | `V$VERSION`, `opatch lspatches`, `DBA_REGISTRY_SQLPATCH` |
| Topología | Patroni (`patronictl list`), `pg_stat_replication` | Data Guard Broker (`SHOW CONFIGURATION`), `srvctl` |
| Diagramas ER | SchemaSpy, tbls, herramientas de modelado | SQL Developer Data Modeler, SchemaSpy |

---

## 8. Enfoque profesional DBA

- **Organizar la documentación como un sistema**: tipos, audiencias, lugar canónico y propietarios.
- **Registrar decisiones** con ADR y explicar el porqué.
- **Mantener fichas de servicio** y runbooks enlazados desde alertas y tickets.
- **Generar automáticamente** inventario, esquemas, configuración y topología.
- **Documentar el significado de los datos** y su clasificación en el catálogo.
- **Tratar la documentación como código**: revisión, historial, publicación y comprobaciones.
- **Mantenerla viva**: definición de terminado, revisiones periódicas, corrección tras incidentes, retirada de lo obsoleto.
- **Proteger la información** sensible y garantizar el acceso en emergencias.

---

## 9. Consideraciones técnicas

- **Un documento incorrecto** es más peligroso que la ausencia de documento.
- **Los secretos** no deben aparecer nunca en la documentación.
- **Los runbooks** deben estar accesibles aunque falle la plataforma que documentan.
- **Las anotaciones de Oracle 23ai** amplían los comentarios con metadatos estructurados.
- **La documentación generada** depende de que las fuentes (etiquetas, inventario) sean correctas.
- **Las wikis y los repositorios** pueden convivir con un lugar canónico por tipo.

---

## 10. Resumen conceptual

- **Documentación**: qué existe, por qué, cómo funciona, cómo se opera y quién es responsable.
- **Tipos** (Diátaxis): tutoriales, guías, referencia, explicación; **catálogo**: arquitectura, ADR, estándares, inventario, fichas de servicio, runbooks, diccionario, guías, cumplimiento, postmortems, planes.
- **Atributos**: correcta, encontrable, con propietario, adecuada a la audiencia, concisa, versionada, verificable.
- **Generada frente a escrita**: generar lo posible, escribir el porqué y el significado.
- **Documentación como código**, diagramas (C4, Mermaid), inventario automático, comentarios en el catálogo.
- **Ciclo de vida**: plantillas, definición de terminado, revisiones, corrección tras incidentes, retirada; **seguridad** y **encontrabilidad**.

---

## 11. Referencias y documentación

- [Diátaxis — A systematic approach to technical documentation](https://diataxis.fr/)
- [Architecture Decision Records (adr.github.io)](https://adr.github.io/)
- [The C4 model for visualising software architecture](https://c4model.com/)
- [Write the Docs — Docs as Code](https://www.writethedocs.org/guide/docs-as-code/)
- [PostgreSQL — COMMENT](https://www.postgresql.org/docs/current/sql-comment.html)
- [Oracle Database SQL Language Reference 19c — COMMENT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COMMENT.html)
- Oracle Database 23ai — *SQL Language Reference* y *Development Guide*: anotaciones (*annotations*) de esquema
- [SchemaSpy](https://schemaspy.org/) · [tbls](https://github.com/k1LoW/tbls)
