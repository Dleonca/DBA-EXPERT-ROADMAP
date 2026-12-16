# Semana 77 · Día 5 — Proyecto final: Documentación

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de verificación (Pruebas de carga → Pruebas de fallos → Auditoría → Capacidad → **Documentación** → hito Simulacro empresarial)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Organiza y completa la **documentación final** de la plataforma con el sistema de documentación de S71D5 (tipos, documentación como código, generación automática, mantenimiento) y prepara el **dossier del proyecto** que se usará en la semana 78.

---

## 1. Objetivo de la fase

Dejar la plataforma **documentada para operarla, auditarla, evolucionarla y defenderla**:

- documentación **operativa** completa (fichas de servicio, runbooks, procedimientos) para las guardias;
- documentación de **arquitectura y decisiones** actualizada con lo construido y lo aprendido (desviaciones, resultados de pruebas);
- **evidencias** organizadas para auditorías externas;
- un **dossier del proyecto** que resuma el recorrido (requerimientos → diseño → implementación → integración → verificación) para la defensa técnica (S78D5);
- un proceso de **mantenimiento** que evite que todo esto quede obsoleto.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E5.1 | **Mapa de la documentación** | Estructura, ubicación canónica, audiencia y propietario de cada tipo |
| E5.2 | **Documentación de arquitectura actualizada** | DDT v1.x con desviaciones y resultados, diagramas, índice de ADR |
| E5.3 | **Documentación operativa** | Fichas de servicio, catálogo de runbooks, manual de operación, matriz de escalamiento |
| E5.4 | **Documentación generada** | Inventario, configuración, esquemas y diccionario de datos generados automáticamente |
| E5.5 | **Repositorio de evidencias** | Organizado por control y periodo (S72D2) |
| E5.6 | **Dossier del proyecto** | Documento de síntesis para la dirección y para la defensa |
| E5.7 | **Proceso de mantenimiento** | Propietarios, revisiones, definición de terminado, indicadores |
| E5.8 | **Revisión de calidad de la documentación** | Pruebas de uso real (una persona no autora ejecuta runbooks) |

---

## 3. Método paso a paso

### Paso 1 — Inventariar lo que existe

Reunir todo lo producido en las semanas 74–77 (diseño, implementación, integración, pruebas, auditoría) y clasificarlo por tipo (Diátaxis, S71D5 §2.1) y audiencia.

### Paso 2 — Definir la estructura y el lugar canónico

Repositorio de documentación como código (S71D5 §3.1) con sitio publicado y búsqueda; un único lugar por tipo de documento; enlaces desde alertas, tickets y paneles.

### Paso 3 — Actualizar la arquitectura con la realidad

- El DDT aprobado (v1.0) se actualiza a una versión que refleje las **desviaciones aprobadas** (DV-01 a DV-06), los cambios derivados de las pruebas (pooler, backups desde la réplica fuera del quórum, consolidación de LATAM, catálogo en MX-1) y los **resultados medidos**.
- Nuevos ADR para las decisiones tomadas durante la implementación.

### Paso 4 — Completar la documentación operativa

- Ficha de servicio por sistema (S71D5 §6.4).
- Catálogo de runbooks enlazados desde las alertas (S76D5), probados en los ensayos y pruebas de fallos.
- Manual de operación de la plataforma (rutinas diarias, semanales, mensuales; calendario de pruebas; contactos).

### Paso 5 — Automatizar lo generable

Inventario, configuración real, versiones, topologías, esquemas y diccionario de datos generados desde los sistemas y el código (S75D5, S71D5 §6.5).

### Paso 6 — Construir el dossier del proyecto

Síntesis de 15–25 páginas con referencias a los documentos detallados (§5.6).

### Paso 7 — Revisar con usuarios reales

Una persona de guardia que no participó ejecuta en preproducción tres runbooks solo con la documentación; se corrigen las lagunas.

### Paso 8 — Establecer el mantenimiento

Propietarios, fecha de revisión visible, definición de terminado en los cambios (S71D1), revisión tras incidentes y pruebas, indicadores (S71D5 §5.2).

---

## 4. Plantillas

### 4.1 Mapa de la documentación

| Tipo | Documento | Audiencia | Ubicación | Propietario | Revisión |
|---|---|---|---|---|---|

### 4.2 Índice del dossier del proyecto

```text
 1. Resumen ejecutivo (problema, solución, resultados, coste, riesgos, siguientes pasos)
 2. Contexto y requerimientos clave (S74D1)
 3. Arquitectura y decisiones principales (S74D2, S74D4; ADR)
 4. Por qué PostgreSQL y por qué Oracle en cada sistema (S74D4 §5.9)
 5. Seguridad y cumplimiento (S74D5, S77D3)
 6. Implementación: lo construido y las desviaciones (S75D6)
 7. Resiliencia demostrada: integración y pruebas de fallos (S76D6, S77D2)
 8. Rendimiento y capacidad medidos (S77D1, S77D4)
 9. Operación: monitorización, backups, recuperación, runbooks (S76)
10. Coste: estimado, real y caso de negocio (S74D4, S77D4)
11. Lecciones aprendidas y riesgos abiertos
12. Siguientes pasos (oleadas 3–5, Black Friday, reevaluación del DW)
 A. Índice de documentos y evidencias
```

---

## 5. Ejemplo resuelto

### 5.1 Mapa de la documentación de Grupo Veltara (E5.1, extracto)

| Tipo (Diátaxis) | Documento | Audiencia | Ubicación | Propietario | Revisión |
|---|---|---|---|---|---|
| Explicación | DDT v1.2 (arquitectura, decisiones, resiliencia) | Equipo, arquitectura, auditoría | `plataforma-docs/arquitectura/` | Líder técnico | Semestral y por cambio relevante |
| Explicación | Índice de ADR (ADR-001…ADR-014) | Equipo | `plataforma-docs/decisiones/` | Líder técnico | Por decisión |
| Referencia | Estándares técnicos (versiones, parámetros, nomenclatura, extensiones) | Equipo, desarrollo | `plataforma-docs/estandares/` | Responsable de plataforma | Trimestral |
| Referencia | Fichas de servicio (9 sistemas) | Guardia, producto | `plataforma-docs/servicios/` | DBA asignado por servicio | Trimestral |
| Guía práctica | Runbooks (43) | Guardia | `plataforma-docs/runbooks/` (enlazados desde las alertas) | DBA asignado | Tras cada uso y semestral |
| Guía práctica | Manual de operación de la plataforma | Operaciones | `plataforma-docs/operacion/` | Responsable de operaciones | Semestral |
| Tutorial | Guía de uso de la plataforma para equipos de desarrollo | Desarrollo | `plataforma-docs/guias/` | Plataforma | Semestral |
| Referencia (generada) | Inventario, configuración real, versiones, topologías | Todos | `plataforma-docs/generado/` | Automatización | Diaria (automática) |
| Referencia (generada) | Diccionario de datos con clasificación | Desarrollo, DPO, analítica | Sitio generado desde el catálogo | Propietarios de datos | Con cada migración |
| Evidencias | Repositorio por control y periodo | Auditoría | Almacenamiento con retención | Seguridad / DBA | Continua |
| Explicación | Postmortems e informes de pruebas | Organización técnica | `plataforma-docs/postmortems/`, `pruebas/` | Autores | — |

### 5.2 Catálogo de runbooks (E5.3, extracto)

| ID | Runbook | Disparador (alerta) | Probado en | Última revisión |
|---|---|---|---|---|
| RB-PG-02 | Clúster sin líder | `PgSinLider` | S77D2 F-04 (variante) | Tras S77D2 |
| RB-PG-03 | Quórum degradado | `PgQuorumDegradado` | S77D2 F-05 | Tras S77D2 |
| RB-PG-05 | Slot inactivo reteniendo WAL | `PgSlotInactivoRetieneWAL` | S76D5 §6.6 | Tras S76D5 |
| RB-PG-07 | Promoción regional del standby cluster | Decisión de incidente | S76D6 IT-07, S77D2 F-06 | Tras S77D2 (DNS automatizado) |
| RB-PG-09 | DCS sin quórum | `EtcdSinLider` | S77D2 F-04 | Tras S77D2 (prioridad: restaurar el DCS) |
| RB-BK-02 | Archivado retrasado | `ArchivadoRetrasado` | S77D2 F-12 | Tras S77D2 |
| RB-ORA-03 | Observador caído | `OraObservadorCaido` | S77D2 F-08 | Tras S77D2 |
| RB-ORA-04 | Failover de TAR a Barcelona | Decisión de incidente | S76D2 (switchover) | Tras S76D2 |
| RB-CDC-02 | Recreación del conector CDC tras una restauración | Procedimiento | S76D6 IT-06 | Tras S76D6 |
| RC-01…RC-08 | Escenarios de recuperación | Incidente | S76D4 | Tras S76D4 |

### 5.3 Revisión de calidad con usuarios reales (E5.8)

```text
 Prueba: una DBA de guardia incorporada recientemente ejecuta en preproducción, solo con la documentación:
   RB-PG-05 (slot inactivo)     → completado en 12 min ✔
   RB-PG-07 (promoción regional) → bloqueo en el paso 6: el runbook no indicaba dónde se cambia el endpoint del servicio
                                   → corregido con el comando exacto y el enlace a la canalización de DNS
   RC-01 (réplica retrasada)     → completado; sugerencia: añadir la consulta para identificar las filas afectadas → incorporada
 Conclusión: 2 correcciones; repetición satisfactoria
```

**Qué representa:** la única forma de saber si un runbook sirve es que lo use alguien que no lo escribió (S71D5 §2.3, S52D4); las lagunas se corrigen antes de que aparezcan en un incidente real.

### 5.4 ADR nuevos durante la implementación (E5.2, extracto)

```markdown
# ADR-012: Consolidación de fidelización e ingesta TPV de LATAM en un clúster
- Estado: Aceptada (S77D4)
## Contexto
CPU medida del 9 % y 12 % en sus clústeres; operación de tres nodos por base de datos pequeña.
## Decisión
Clúster `pg-servicios-latam` con dos bases de datos, 3 nodos de 8 vCPU / 32 GB.
## Alternativas
Mantener separados (más coste y operación); reducir cada uno a 2 vCPU (sin margen ante picos de campaña).
## Consecuencias
(+) Menos nodos y coste; (−) mayor radio de impacto y ventanas de mantenimiento compartidas, aceptadas por ambos propietarios.
```

### 5.5 Proceso de mantenimiento (E5.7)

| Elemento | Regla |
|---|---|
| Definición de terminado de un cambio | Incluye actualizar la ficha de servicio, el runbook o el estándar afectados (S71D1) |
| Tras un incidente o una prueba | El runbook usado se revisa en el postmortem (S70D5) |
| Fecha de revisión | Visible en cada documento; aviso automático al propietario al vencer |
| Documentos generados | Regeneración diaria; nunca se editan a mano |
| Retirada | Documentos obsoletos archivados con nota de sustitución |
| Indicadores | % de alertas críticas con runbook (objetivo 100 %), fichas completas, revisiones vencidas, hallazgos de documentación en postmortems |

### 5.6 Dossier del proyecto: resumen ejecutivo (E5.6, extracto)

```text
 PLATAFORMA DE DATOS GRUPO VELTARA — DOSSIER DEL PROYECTO (versión para la defensa)

 Problema: Oracle 12.2 fuera de soporte en el sistema central y el DW; saturación en Black Friday 2025; latencia en LATAM;
 coste creciente de licencias; obligaciones de DORA.

 Solución: plataforma híbrida. PostgreSQL 18 con Patroni en la nube (UE-1, MX-1, DR en UE-2) para los dominios propios,
 con propiedad regional de los datos; Oracle 19c en los CPD para ERP y tarjetas (certificación de fabricantes) y DW,
 con Data Guard y DR de tarjetas en Barcelona.

 Resultados demostrados:
  - Rendimiento: pico de diseño + 20 % con alta de pedido p99 214 ms (objetivo < 300 ms); saturación al 185–210 % del pico.
  - Resiliencia: 12 pruebas de fallos bajo carga superadas; RPO 0 en fallos de nodo, zona y CPD; nunca dos primarios en
    particiones; promoción regional en 42 min; ERP restaurado en Barcelona en 4 h 50 min con RPO de 3 min.
  - Seguridad: auditoría interna satisfactoria con observaciones (3 hallazgos altos corregidos y verificados).
  - Coste: consumo de la nube un 2 % por debajo de lo estimado; ahorro de licencias inferior al objetivo (−25 %)
    sin la migración del DW: decisión prevista en el año 2.
 Riesgos abiertos: migración de pedidos, clientes e inventario (oleadas 3–4); primer Black Friday en la nueva plataforma.
```

---

## 6. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Completa | Arquitectura, operación, datos, evidencias y dossier |
| Actualizada | Refleja lo construido, las desviaciones y los resultados |
| Encontrable | Lugar canónico, búsqueda, enlaces desde alertas y paneles |
| Usable | Runbooks probados por personas no autoras |
| Generada donde es posible | Inventario, configuración y diccionario automáticos |
| Mantenible | Propietarios, revisiones, definición de terminado, indicadores |
| Defendible | Dossier con resultados medidos y referencias a evidencias |

---

## 7. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Dejar la documentación para el final y escribirla de memoria | Documentos incompletos o incorrectos |
| No actualizar el diseño con las desviaciones | Documentación que contradice la realidad |
| Runbooks que nadie ha probado | Fallan en el incidente |
| Dossier con afirmaciones sin evidencia | Defensa débil |
| Documentos sin propietario ni fecha de revisión | Obsolescencia invisible |
| Secretos o datos personales en la documentación | Riesgo de seguridad (S71D5 §4.4) |

---

## 8. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S77D6 Simulacro empresarial | Los participantes usan esta documentación |
| S78D4–D5 | El dossier es la base del diseño de arquitectura y de la defensa técnica |
| Operación | Documentación viva de la plataforma |

---

## 9. Referencias

- Documentación: S71D5 · Runbooks: S52D4 · Postmortems: S70D5 · Evidencias: S72D2
- [Diátaxis](https://diataxis.fr/) · [Architecture Decision Records](https://adr.github.io/) · [The C4 model](https://c4model.com/)
- [Write the Docs — Docs as Code](https://www.writethedocs.org/guide/docs-as-code/)
