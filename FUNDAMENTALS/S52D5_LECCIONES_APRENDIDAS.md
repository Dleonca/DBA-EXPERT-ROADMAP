# Semana 52 · Día 5 — Alta disponibilidad empresarial y recuperación: Lecciones aprendidas

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Lecciones aprendidas (revisiones post-incidente y mejora continua) y síntesis de la Etapa IV
> **Motores:** PostgreSQL y Oracle Database. Los conceptos son generales.

---

## 1. Introducción

### 1.1 Definición

Las **lecciones aprendidas** son el proceso estructurado mediante el cual una organización **analiza** lo ocurrido en un incidente, una prueba o un cambio (lo que funcionó y lo que no), **identifica** sus causas y factores contribuyentes, y **convierte** ese conocimiento en **acciones concretas** que mejoran los sistemas, los procedimientos y las personas. Su forma más conocida es la **revisión post-incidente** (*post-incident review* o *postmortem*).

### 1.2 Propósito

- **Evitar la repetición** de incidentes con la misma causa.
- **Reducir el impacto** (RTO, RPO, alcance) de los incidentes futuros.
- **Mejorar** runbooks, planes de DR, monitorización, arquitectura y formación.
- **Compartir conocimiento** entre equipos.
- **Construir una cultura** de aprendizaje y transparencia, en lugar de una de culpa y ocultación.

### 1.3 Importancia y contexto

Este día cierra la Etapa IV. Todo lo estudiado (backups, recuperación, replicación, alta disponibilidad, DR, auditoría, pruebas, runbooks) produce **información** cada vez que se usa: incidentes reales, pruebas de restauración, simulacros de failover, auditorías. Las lecciones aprendidas son el mecanismo que transforma esa información en **mejora**. Sin él, las organizaciones repiten los mismos errores; con él, cada incidente hace al sistema más robusto. El documento termina con una **síntesis** de la etapa.

---

## 2. Fundamentos y conceptos

### 2.1 Cuándo hacer una revisión

| Desencadenante | Ejemplo |
|---|---|
| Incidente con impacto en el servicio o en los datos | Caída de la base de datos, pérdida de datos, failover no previsto |
| Incidente evitado por poco (*near miss*) | `pg_wal` al 95 % detectado a tiempo; backup que casi expira sin copia |
| Prueba de DR, restauración o failover con hallazgos | RTA fuera de objetivo; runbook incorrecto |
| Cambio que salió mal o requirió vuelta atrás | Actualización fallida |
| Auditoría con hallazgos graves | Base de datos sin backup |
| Incidente de seguridad | Acceso no autorizado, ransomware |

Los **near misses** son especialmente valiosos: muestran las debilidades sin haber pagado el coste.

### 2.2 Cultura sin culpa (*blameless*)

| Principio | Significado |
|---|---|
| **El objetivo es mejorar el sistema**, no encontrar culpables | Las personas actuaron con la información y las herramientas que tenían |
| **Los errores humanos son síntomas** | Si una persona pudo ejecutar un comando destructivo en producción por error, el problema es que el sistema lo permitió sin salvaguardas |
| **Transparencia** | Si contar lo ocurrido tiene consecuencias personales, la información se oculta y se pierde el aprendizaje |
| **Responsabilidad por las acciones de mejora** | Sin culpa no significa sin responsables: cada acción tiene propietario y fecha |

### 2.3 Causas, factores contribuyentes y desencadenantes

| Concepto | Definición | Ejemplo |
|---|---|---|
| **Desencadenante** | Evento que inicia el incidente | Un proceso batch generó 300 GB de WAL |
| **Causa(s) raíz** | Condiciones sin las cuales el incidente no habría ocurrido (o no con ese impacto) | El archivado llevaba 3 días fallando por credenciales caducadas, sin alerta |
| **Factores contribuyentes** | Condiciones que aumentaron el impacto o retrasaron la recuperación | Runbook desactualizado; guardia sin acceso al repositorio |
| **Factores mitigantes** | Lo que limitó el daño | La réplica síncrona permitió un failover sin pérdida |

En sistemas complejos rara vez hay **una** causa: el modelo del **queso suizo** describe cómo varias capas de defensa, cada una con agujeros, se alinean para permitir el incidente.

### 2.4 Técnicas de análisis

| Técnica | Descripción | Uso |
|---|---|---|
| **5 porqués** | Preguntar "¿por qué?" sucesivamente hasta llegar a causas sistémicas | Incidentes con una cadena causal clara |
| **Diagrama de Ishikawa** (causa-efecto) | Clasificar causas por categorías (personas, procesos, tecnología, entorno, proveedores) | Incidentes con muchas causas posibles |
| **Línea de tiempo** | Reconstrucción cronológica detallada de eventos, decisiones y señales | Siempre: base de todo análisis |
| **Árbol de fallos** | Descomposición lógica de las condiciones que producen el fallo | Fallos técnicos complejos |
| **Análisis de barreras** | Qué controles existían, cuáles fallaron y por qué | Fallos de controles (backups, alertas, permisos) |

---

## 3. Arquitectura: el proceso de revisión post-incidente

### 3.1 Fases

```text
1. RECOPILACIÓN (en las 24–72 h siguientes, con la información fresca)
   · Logs, métricas, alertas, registros del incidente (S51D2), conversaciones, comandos ejecutados.
2. LÍNEA DE TIEMPO
   · Eventos técnicos + decisiones humanas + comunicaciones, con horas exactas.
3. REUNIÓN DE REVISIÓN
   · Participantes del incidente + facilitador neutral; enfoque sin culpa.
   · ¿Qué ocurrió? ¿Qué esperábamos? ¿Qué funcionó? ¿Qué no? ¿Por qué?
4. ANÁLISIS
   · Causas raíz, factores contribuyentes y mitigantes; técnicas de la sección 2.4.
5. ACCIONES
   · Concretas, con propietario, fecha y criterio de cierre; priorizadas.
6. DOCUMENTO
   · Informe post-incidente publicado (con el nivel de detalle adecuado a cada audiencia).
7. SEGUIMIENTO
   · Revisión periódica del estado de las acciones hasta su cierre; verificación de su eficacia.
8. DIFUSIÓN
   · Compartir lecciones con otros equipos; actualizar formación y base de conocimiento.
```

### 3.2 Contenido del informe post-incidente

| Sección | Contenido |
|---|---|
| Resumen | Qué ocurrió, impacto, duración, estado actual (2–3 párrafos) |
| Impacto | Usuarios/servicios afectados, duración, datos perdidos o en riesgo, coste estimado, RTA/RPA frente a objetivos |
| Línea de tiempo | Eventos con horas (detección, escalado, decisiones, acciones, recuperación) |
| Causas raíz y factores | Análisis |
| Qué funcionó bien | Para reforzarlo |
| Qué no funcionó | Detección, respuesta, recuperación, comunicación |
| Acciones | Tabla con descripción, tipo, propietario, fecha, estado |
| Lecciones | Conclusiones generalizables |
| Anexos | Gráficos, logs relevantes, referencias |

### 3.3 Calidad de las acciones

| Mala acción | Buena acción |
|---|---|
| "Tener más cuidado" | "Añadir confirmación obligatoria y modo simulación al script de promoción (RB-DR-02)" |
| "Revisar los backups" | "Crear alerta si `pg_stat_archiver.last_failed_time` es posterior a `last_archived_time` durante > 15 min" |
| "Mejorar la documentación" | "Actualizar RB-ORA-08 con el paso de respaldo de archived logs a SBT y probarlo en el game day de enero" |
| "Formar al equipo" | "Ejecutar un ejercicio de mesa del escenario de FRA llena con la guardia de febrero" |

Criterios **SMART**: específicas, medibles, asignadas, realistas y con fecha. Se priorizan las que **eliminan la causa** o **añaden una barrera automática** sobre las que dependen de que las personas "recuerden".

### 3.4 Jerarquía de controles

```text
Más eficaz
  ▲  Eliminar el riesgo (rediseño: p. ej., backups inmutables que no pueden borrarse)
  │  Barreras automáticas (alertas, validaciones, límites: max_slot_wal_keep_size, watchdog)
  │  Automatización de procedimientos (runbooks como código con salvaguardas)
  │  Procedimientos y listas de verificación (runbooks, checklists)
  │  Formación y concienciación
Menos eficaz
```

---

## 4. Funcionamiento interno: del incidente a la mejora

### 4.1 Ejemplo de cadena de 5 porqués (PostgreSQL)

```text
Incidente: el primario de pg-erp se detuvo por pg_wal lleno; 22 min sin servicio de escritura.

¿Por qué se llenó pg_wal?          Porque no se archivaba el WAL y no se podía reciclar.
¿Por qué no se archivaba?          Porque las credenciales del repositorio externo caducaron hace 3 días.
¿Por qué no se detectó en 3 días?  Porque la alerta de archivado solo saltaba con pg_wal > 90 %.
¿Por qué solo esa alerta?          Porque la monitorización de archivado no estaba en el estándar de alta
                                   de bases de datos (se añadió solo para algunas).
¿Por qué no estaba en el estándar? Porque el estándar no se revisó tras migrar a pgBackRest con
                                   repositorio externo.

Acciones:
 A1 Alerta de fallo de archivado (pg_stat_archiver) en todas las bases de datos      — DBA, 1 semana
 A2 Credenciales del repositorio con identidad federada (sin caducidad manual)        — Plataforma, 1 mes
 A3 Alerta de caducidad de credenciales con 15 días de antelación                     — Seguridad, 2 semanas
 A4 Incluir monitorización de archivado en el estándar de alta y auditar cobertura    — DBA, 2 semanas
 A5 Revisar el estándar tras cada cambio de herramienta (checklist de cambio)         — Arquitectura, 1 mes
```

### 4.2 Ejemplo de Ishikawa (Oracle, failover lento)

```text
Efecto: el failover de Data Guard (FSFO) tardó 6 min frente a 1 min esperado.

Tecnología:  apply lag de 4 min en la standby por consultas de informes (ADG) que saturaban la E/S.
Procesos:    los informes pesados se ejecutaban en la standby objetivo de FSFO.
Personas:    la guardia no conocía el indicador "apply finish time".
Entorno:     el batch nocturno coincidía con la ventana de informes.
Proveedores: —
Medición:    no había alerta de apply lag para la standby objetivo.

Acciones: mover los informes a otra standby (no objetivo de FSFO); ApplyLagThreshold en la standby
objetivo; incluir 'apply finish time' en el panel; formación de la guardia.
```

### 4.3 Aprendizaje desde las pruebas

Las pruebas (días 2 y 3, S51D5) producen hallazgos con **coste cero para el negocio**. Tratarlos con el mismo proceso (análisis, acciones, seguimiento) que los incidentes reales es la forma más eficiente de mejorar. Un programa maduro mide cuántos problemas se descubren en pruebas frente a en producción: idealmente, la mayoría en pruebas.

### 4.4 Indicadores de mejora

| Indicador | Interpretación |
|---|---|
| **MTTD** (*Mean Time To Detect*) | Calidad de la monitorización |
| **MTTR** (*Mean Time To Recover/Resolve*) | Calidad de runbooks, automatización y formación |
| Incidentes repetidos (misma causa) | Eficacia de las acciones |
| % de acciones cerradas en plazo | Disciplina de seguimiento |
| Hallazgos en pruebas frente a en producción | Madurez del programa de pruebas |
| RTA/RPA frente a objetivos en el tiempo | Evolución de la capacidad de recuperación |

---

## 5. Conceptos técnicos importantes

### 5.1 Base de conocimiento

- Los informes post-incidente se almacenan en un repositorio **consultable** (por sistema, causa, tecnología).
- Las lecciones generalizables se transforman en **estándares** (por ejemplo, "toda base de datos nueva incluye alertas de archivado, slots y backup"), **checklists** de cambio y **runbooks**.
- Se revisan periódicamente los incidentes para detectar **patrones** (por ejemplo, muchos incidentes relacionados con credenciales o con cambios no coordinados de esquema en la replicación lógica).

### 5.2 Comunicación del informe

| Audiencia | Contenido |
|---|---|
| Equipos técnicos | Detalle completo: línea de tiempo, logs, análisis, acciones técnicas |
| Dirección | Resumen, impacto, causas en lenguaje no técnico, acciones y riesgos residuales |
| Clientes / reguladores (si aplica) | Lo exigido contractual o legalmente, revisado por los responsables correspondientes |

### 5.3 Errores frecuentes del proceso

| Error | Consecuencia |
|---|---|
| Buscar un culpable | Se oculta información; no se corrigen las causas sistémicas |
| Parar en la primera causa ("error humano") | Las barreras ausentes siguen ausentes |
| Acciones vagas o sin propietario | No se ejecutan |
| No hacer seguimiento | Las acciones se olvidan; el incidente se repite |
| Revisiones solo de incidentes graves | Se pierden los aprendizajes de near misses y pruebas |
| Informes que nadie lee | El conocimiento no se difunde |

---

## 6. Ejemplos ilustrativos

### 6.1 Plantilla de informe post-incidente

```markdown
# PIR-2026-031 — Primario de pg-erp detenido por pg_wal lleno

**Fecha del incidente:** 2026-12-08 · **Duración del impacto:** 22 min (escrituras)
**Gravedad:** Alta · **Estado:** Acciones en curso · **Facilitador:** ...

## Resumen
## Impacto (servicios, usuarios, datos, RTA/RPA frente a objetivos)
## Línea de tiempo (UTC)
| Hora | Evento / decisión | Fuente |
## Causas raíz y factores contribuyentes
## Qué funcionó bien
## Qué no funcionó
## Acciones
| Nº | Acción | Tipo (eliminar/barrera/automatizar/procedimiento/formación) | Propietario | Fecha | Estado |
## Lecciones aprendidas
## Anexos
```

**Qué representa:** una estructura uniforme que facilita escribir, leer y comparar informes.

### 6.2 Línea de tiempo (extracto)

```text
Hora (UTC)  Evento                                                             Fuente
----------  -----------------------------------------------------------------  -------------------
12-05 03:10 Caducan las credenciales del repositorio repo2                      Registro del IdP
12-05 03:11 Primer fallo de archive-push (repo2); repo1 sigue OK               Log de pgBackRest
            (archivado configurado para exigir ambos repositorios)
12-05..08   Acumulación de WAL en pg_wal (sin alerta)                           Métricas de disco
12-08 01:02 Inicio del batch mensual (300 GB de WAL)                            Planificador
12-08 02:47 Alerta pg_wal > 90 %                                                Monitorización
12-08 02:55 Guardia inicia RB-PG-11                                             Registro del incidente
12-08 03:01 PANIC: could not write to file "pg_wal/xlogtemp..."                  Log de PostgreSQL
12-08 03:04 Patroni reinicia PostgreSQL; falla por espacio                       Log de Patroni
12-08 03:09 Ampliación del volumen de pg_wal (RB-INF-07)                         Registro del incidente
12-08 03:14 Credenciales de repo2 renovadas; archivado se reanuda               Log de pgBackRest
12-08 03:23 PostgreSQL arranca; escrituras restablecidas                         Log de PostgreSQL
```

**Qué representa:** la reconstrucción que revela que el problema empezó tres días antes del impacto (y que la alerta llegó tarde), base del análisis de la sección 4.1.

### 6.3 Seguimiento de acciones

```sql
-- Tabla de acciones en el sistema de gestión del equipo
SELECT pir, accion, propietario, fecha_compromiso, estado,
       CASE WHEN estado <> 'CERRADA' AND fecha_compromiso < current_date THEN 'VENCIDA' END AS alerta
FROM   mejora.acciones_pir
WHERE  estado <> 'CERRADA'
ORDER  BY fecha_compromiso;
```

**Qué representa:** las acciones se gestionan como trabajo con fecha y responsable; las vencidas se revisan en la reunión periódica del equipo.

### 6.4 Lecciones convertidas en estándar

```text
ESTÁNDAR DBA-STD-04 — Alta de una base de datos en producción (v3, tras PIR-2026-031 y PIR-2026-022)
[ ] Backup configurado en repositorio local y externo inmutable; primera copia verificada.
[ ] Alertas: fallo de backup, fallo de archivado (> 15 min), pg_wal/FRA > 70 %, slots inactivos,
    retraso de réplicas, caducidad de credenciales del repositorio (15 días).
[ ] Prueba de restauración inicial registrada (dr.pruebas_restauracion).
[ ] Inclusión en el inventario, el DRP y el catálogo de runbooks.
[ ] Checksums de datos / FORCE LOGGING según el motor.
```

**Qué representa:** la forma más duradera de aprendizaje: incorporar la lección al estándar que se aplica a **todas** las bases de datos, no solo a la que sufrió el incidente.

---

## 7. Síntesis de la Etapa IV — Backups, recuperación y alta disponibilidad

### 7.1 Mapa de lo estudiado

| Bloque | Semanas | Conceptos clave |
|---|---|---|
| **Backups en PostgreSQL** | 40 | `pg_dump`/`pg_restore` (lógicos), backups selectivos, backups físicos, `pg_basebackup`, incrementales (PG 17) |
| **Recuperación en PostgreSQL** | 41 | Archivado de WAL, PITR, objetivos de recuperación, validación de restauraciones, recuperación ante fallos |
| **Backups en Oracle** | 42 | RMAN, backup sets, image copies, ARCHIVELOG, catálogo de recuperación |
| **Recuperación en Oracle** | 43 | Recuperación de instancia y de medios, `RESTORE`/`RECOVER`, PITR (DBPITR, TSPITR, `RECOVER TABLE`, Flashback), block media recovery |
| **Replicación física en PostgreSQL** | 44 | Streaming, standbys, slots, síncrona/asíncrona, retraso |
| **Replicación lógica en PostgreSQL** | 45 | Publicaciones, suscripciones, DDL, conflictos |
| **HA en PostgreSQL** | 46, 50 | Patroni, etcd, HAProxy, failover, split-brain, balanceo, PgBouncer, automatización, replicación geográfica |
| **Data Guard** | 47, 48 | Standby física, transporte y aplicación de redo, switchover, Broker, FSFO, modos de protección, lag |
| **RAC** | 49 | Clusterware, ASM, Cache Fusion, servicios y nodos |
| **Recuperación ante desastres** | 51 | RPO/RTO, planes de DR, backups externos, inmutabilidad, pruebas de DR |
| **Operación y mejora** | 52 | Auditoría, pruebas de restauración y failover, runbooks, lecciones aprendidas |

### 7.2 Principios transversales

1. **Los backups protegen frente a lo que la replicación no puede**: errores lógicos, corrupción replicada y ransomware. La replicación protege frente a lo que los backups resuelven demasiado lento: fallos de servidor y de sitio.
2. **El log de transacciones (WAL/redo) es la base de todo**: recuperación tras caída, PITR, replicación física, replicación lógica, Data Guard.
3. **Los objetivos (RPO/RTO) se definen por escenario** y determinan la arquitectura; se **miden**, no se suponen.
4. **La consistencia exige consenso y cercado**: un único primario (DCS con quórum, observer, voting disks, watchdog, autocierre).
5. **La recuperación debe estar disponible cuando todo lo demás falla**: copias externas, inmutables, claves custodiadas, documentación accesible.
6. **Nada está verificado hasta que se prueba**: restauraciones, failovers y DR periódicos, con evidencia.
7. **La resiliencia es de extremo a extremo**: base de datos, enrutamiento, pooling, aplicación, personas y procedimientos.
8. **La mejora es continua**: auditorías, pruebas e incidentes alimentan runbooks, estándares y arquitectura.

### 7.3 Equivalencias principales entre motores

| Función | PostgreSQL | Oracle |
|---|---|---|
| Log de transacciones | WAL | Redo (online + archived) |
| Backup físico | `pg_basebackup`, pgBackRest, Barman | RMAN |
| Backup lógico | `pg_dump` | Data Pump |
| PITR | Backup base + WAL + `recovery_target_*` | RMAN `SET UNTIL` + `RESETLOGS`; Flashback |
| Línea histórica tras recuperar | Timeline | Incarnation |
| Réplica física | Streaming replication | Data Guard physical standby |
| Lectura en réplica | Hot standby | Active Data Guard |
| Replicación lógica | Publicaciones/suscripciones | GoldenGate |
| Gestión de HA y failover automático | Patroni + DCS | Broker + Fast-Start Failover |
| Clúster activo-activo | — | RAC |
| Reincorporación del antiguo primario | `pg_rewind` | Reinstate (Flashback) |
| Pooling | PgBouncer | DRCP / pools de cliente |
| Continuidad de la aplicación | Reintentos | FAN, Application Continuity |

---

## 8. Enfoque profesional DBA

- **Realizar revisiones post-incidente** de incidentes, near misses, pruebas y auditorías relevantes, con un enfoque sin culpa.
- **Construir líneas de tiempo precisas** a partir de logs y registros (relojes sincronizados, registros de incidentes).
- **Buscar causas sistémicas** y factores contribuyentes, no solo el desencadenante.
- **Definir acciones SMART**, priorizando la eliminación de riesgos y las barreras automáticas.
- **Hacer seguimiento** hasta el cierre y verificar la eficacia.
- **Convertir lecciones en estándares**, runbooks y formación; compartirlas con otros equipos.
- **Medir la mejora** (MTTD, MTTR, repeticiones, RTA/RPA) a lo largo del tiempo.

---

## 9. Consideraciones técnicas

- **La información se degrada rápido**: recopilar logs y testimonios en los días siguientes al incidente.
- **Los logs con relojes desincronizados** dificultan la línea de tiempo.
- **La retención de logs** debe cubrir el periodo necesario para el análisis (incidentes que empiezan días antes del impacto).
- **Las acciones técnicas** deben pasar por los mismos controles de cambio que cualquier otra modificación.
- **Los informes** pueden contener información sensible (vulnerabilidades, datos): controlar su difusión.

---

## 10. Resumen conceptual

- Las **lecciones aprendidas** convierten incidentes, near misses, pruebas y auditorías en **mejoras concretas**.
- Se basan en una **cultura sin culpa**, **líneas de tiempo** precisas y **análisis de causas** (5 porqués, Ishikawa, barreras, modelo del queso suizo).
- Producen **acciones SMART** con propietario y fecha, priorizadas según la **jerarquía de controles** (eliminar, barreras automáticas, automatización, procedimientos, formación).
- Requieren **seguimiento**, **difusión** y conversión en **estándares** y **runbooks**.
- Se miden con **MTTD**, **MTTR**, repetición de incidentes y evolución de **RTA/RPA**.
- La **Etapa IV** integra backups, recuperación, replicación, alta disponibilidad, recuperación ante desastres y su operación disciplinada en PostgreSQL y Oracle, bajo principios comunes: el log como base, objetivos medidos, un único primario, copias protegidas, pruebas constantes y mejora continua.

---

## 11. Referencias y documentación

- [Google SRE Book — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)
- [NIST SP 800-61 — Incident Response Recommendations (Rev. 3, que sustituye a la Rev. 2)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [ISO 22301 — Business continuity management systems (mejora continua)](https://www.iso.org/standard/75106.html)
- [PostgreSQL — Documentación](https://www.postgresql.org/docs/current/)
- [Oracle Database High Availability Overview and Best Practices (MAA)](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/)
