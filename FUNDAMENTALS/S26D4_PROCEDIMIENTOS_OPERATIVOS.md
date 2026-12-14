# Procedimientos operativos para la administración de bases de datos

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** los programas de mantenimiento se estudiaron en [S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md) y [S25D1](S25D1_MANTENIMIENTO_ORACLE.md); el método de diagnóstico, en [S26D3](S26D3_DIAGNOSTICO.md); la auditoría y las evidencias, en [S26D2](S26D2_AUDITORIA.md). Este documento estudia la **documentación y los procesos operativos** que convierten el conocimiento técnico en una operación fiable y repetible: la **documentación operativa** (inventario, arquitectura, configuración de referencia, contactos y dependencias); los **procedimientos** (*runbooks*) y su estructura (propósito, alcance, requisitos previos, pasos con verificación, vuelta atrás, criterios de éxito); las **listas de comprobación**; la **gestión de cambios** (estándar, normal, de emergencia; ventanas; aprobación; registro); la **gestión de incidentes** (severidad, roles, comunicación, escalado, guardias) y de **problemas** (causa raíz, análisis posterior sin culpables); los procedimientos de **continuidad** (recuperación ante desastres y su prueba); la **automatización** y el control de versiones de *scripts* y configuración; la **gestión de credenciales** operativas; los **traspasos** de turno y de conocimiento; y los **indicadores** de la operación. Se ilustra con procedimientos para PostgreSQL y Oracle. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c y 23ai/26ai**.

---

## 1. Introducción

Gran parte de los incidentes graves de bases de datos no se deben a la falta de conocimiento técnico, sino a **fallos de proceso**:

- Un cambio aplicado en el servidor equivocado (producción en lugar de pruebas).
- Un paso omitido en un procedimiento hecho de memoria a las tres de la madrugada.
- Una restauración que nunca se había probado y no funciona.
- Un cambio "pequeño" sin registro que nadie relaciona con la incidencia del día siguiente.
- Un único DBA que sabe cómo funciona un sistema y está de vacaciones.

Los **procedimientos operativos** resuelven estos problemas: hacen que las tareas se ejecuten **siempre igual**, por **cualquier** miembro capacitado del equipo, con **verificación** en cada paso, **vuelta atrás** prevista y **registro** de lo hecho. Son además la base de las evidencias que piden las auditorías ([S26D2](S26D2_AUDITORIA.md)).

---

## 2. Fundamentos y conceptos

### 2.1. Documentación operativa

| Documento | Contenido |
| --- | --- |
| **Inventario** | Servidores, instancias, clústeres/CDB, bases/PDB, versiones y parches, edición y opciones (licencias), entorno (producción, preproducción...), criticidad, responsables técnicos y de negocio, ventana de mantenimiento acordada |
| **Arquitectura** | Diagrama de cada sistema: primario, réplicas o *standby*, *pools*, balanceadores, copias, monitoreo, dependencias de aplicaciones; flujos de datos (ETL, replicación lógica, enlaces) |
| **Configuración de referencia** | Parámetros no por defecto y su justificación; configuración del SO; versión controlada y comparada periódicamente con la real |
| **Objetivos de servicio** | Disponibilidad, RPO (pérdida máxima de datos admisible) y RTO (tiempo máximo de recuperación) por sistema |
| **Copias y recuperación** | Política, herramientas, ubicaciones, retención, último ensayo de restauración |
| **Contactos y escalado** | Responsables, equipos de aplicaciones, sistemas, redes, almacenamiento, proveedor (números de contrato de soporte) |
| **Procedimientos** | Catálogo de *runbooks* |
| **Registro de intervenciones e incidentes** | Historial |

La documentación desactualizada es peligrosa: debe tener **propietario**, **fecha de revisión** y actualizarse como parte de cada cambio.

### 2.2. Estructura de un procedimiento (*runbook*)

| Sección | Contenido |
| --- | --- |
| **Identificación** | Nombre, versión, propietario, fecha de última revisión y de última ejecución |
| **Propósito y alcance** | Qué consigue y a qué sistemas aplica (y a cuáles no) |
| **Requisitos previos** | Accesos, herramientas, aprobaciones, ventana, comprobaciones (copia reciente, espacio, réplicas al día) |
| **Impacto** | Interrupción esperada, riesgos, duración estimada |
| **Pasos** | Numerados, con la orden exacta, el **resultado esperado** de cada uno y qué hacer si no coincide |
| **Puntos de decisión** | Condiciones para continuar o abortar |
| **Vuelta atrás** (*rollback*) | Cómo revertir en cada punto |
| **Verificación final** | Criterios objetivos de éxito |
| **Registro** | Qué anotar y dónde |

Un buen procedimiento puede ejecutarlo **otro** miembro del equipo sin ayuda; si requiere "saber" cosas no escritas, está incompleto.

### 2.3. Gestión de cambios

| Tipo de cambio | Características | Ejemplos |
| --- | --- | --- |
| **Estándar** | Preaprobado, bajo riesgo, procedimiento probado | Ampliar un tablespace o volumen según procedimiento; crear un usuario con perfil estándar |
| **Normal** | Evaluación de riesgo, aprobación, ventana planificada | Parche trimestral, cambio de parámetro estático, reorganización de una tabla grande |
| **Emergencia** | Para restaurar el servicio o evitar un daño inminente; aprobación acelerada y registro posterior | Ampliación urgente por disco lleno, terminar una sesión que bloquea la producción |

| Elemento | Detalle |
| --- | --- |
| Solicitud | Qué, por qué, sistemas, riesgo, plan, vuelta atrás, pruebas realizadas |
| Aprobación | Según el tipo y el riesgo |
| Ventana | Acordada con el negocio |
| Ejecución | Según el procedimiento, con registro |
| Cierre | Resultado, incidencias, verificación |
| Congelación | Periodos sin cambios (cierres contables, campañas) |

### 2.4. Gestión de incidentes

| Elemento | Detalle |
| --- | --- |
| **Severidad** | Por impacto: por ejemplo, S1 (servicio crítico caído), S2 (degradación grave), S3 (impacto limitado), S4 (sin impacto inmediato) |
| **Roles** | Coordinador del incidente, responsable técnico, responsable de comunicación; en incidentes pequeños pueden coincidir |
| **Comunicación** | Actualizaciones periódicas a los afectados con estado, impacto y próximos pasos |
| **Escalado** | Criterios temporales y técnicos para implicar a más personas, a otros equipos o al proveedor |
| **Guardia** | Calendario, procedimientos accesibles, accesos verificados, herramientas listas |
| Cierre | Servicio restaurado y verificado; apertura de un **problema** si la causa no está resuelta |

### 2.5. Gestión de problemas y análisis posterior

| Elemento | Detalle |
| --- | --- |
| **Problema** | Causa subyacente de uno o varios incidentes |
| **Análisis posterior** (*post-mortem*) | Cronología, causa raíz, factores contribuyentes, qué funcionó y qué no, acciones |
| **Sin culpables** (*blameless*) | Se analizan los sistemas y procesos que permitieron el error, no a las personas: favorece la transparencia |
| **Acciones** | Correctivas y preventivas con responsable y fecha, con seguimiento |

---

## 3. Arquitectura y componentes

### 3.1. Catálogo mínimo de procedimientos

| Área | Procedimientos |
| --- | --- |
| **Ciclo de vida** | Instalación y alta de un servidor; creación de una base/PDB; baja de una base |
| **Operación** | Arranque y parada controlados; reinicio por cambio de parámetro; rotación de registros |
| **Accesos** | Alta, modificación y baja de usuarios; revisión periódica; rotación de credenciales de servicio |
| **Espacio** | Ampliación de tablespaces/volúmenes; respuesta a disco o FRA/`pg_wal` llenos |
| **Mantenimiento** | Parcheo; reconstrucción de índices; reorganización; estadísticas tras cargas |
| **Copias** | Verificación diaria; restauración de una tabla, de una base, a un punto en el tiempo; ensayo periódico |
| **Alta disponibilidad** | Conmutación planificada; conmutación por fallo; reinstauración del antiguo primario; reconstrucción de una réplica |
| **Incidentes** | Captura de evidencias ([S26D3](S26D3_DIAGNOSTICO.md)); bloqueos; saturación de conexiones; base que no arranca |
| **Seguridad** | Respuesta a un acceso sospechoso; revocación urgente de accesos |
| **Continuidad** | Recuperación ante desastres en el sitio alternativo |

### 3.2. Automatización y control de versiones

| Práctica | Motivo |
| --- | --- |
| *Scripts* y configuraciones en un **repositorio** con control de versiones | Historial, revisión, recuperación |
| Revisión por pares de los cambios en *scripts* y procedimientos | Calidad |
| *Scripts* **idempotentes** y con modo de simulación | Repetibles y seguros |
| Comprobación del **entorno** al inicio de cada *script* (servidor, instancia, rol primario/réplica) | Evitar ejecutar en el sistema equivocado |
| Herramientas de configuración (Ansible y similares) para servidores y parámetros | Coherencia entre entornos |
| Sin credenciales en los repositorios | Seguridad |
| Pruebas en entornos no productivos | Detectar errores antes |

### 3.3. Gestión de credenciales operativas

| Práctica | Detalle |
| --- | --- |
| Almacén de secretos o herramienta PAM | Custodia, rotación y registro de uso de las credenciales privilegiadas |
| Cuentas personales | Para la trazabilidad ([S26D2](S26D2_AUDITORIA.md), sección 5.1) |
| Credenciales de emergencia (*break-glass*) | Sobre sellado o equivalente digital, con uso registrado y rotación posterior |
| Autenticación local sin contraseña donde sea posible | `peer` en PostgreSQL, `/ AS SYSDBA` con grupo del SO en Oracle |
| *Wallets* / `.pgpass` | Para *scripts* ([S19D1](S19D1_SQLPLUS.md), [S22D5](S22D5_JOBS.md)) |

---

## 4. Funcionamiento interno

### 4.1. Por qué fallan los procedimientos

| Causa | Prevención |
| --- | --- |
| Desactualizados (nuevas versiones, cambios de arquitectura) | Revisión periódica y tras cada cambio relevante; fecha de última ejecución |
| Nunca ejecutados (especialmente los de recuperación) | **Ensayos** programados |
| Ambiguos ("comprobar que todo va bien") | Resultados esperados concretos |
| Sin vuelta atrás | Sección obligatoria |
| Dependientes de una persona | Ejecución por distintos miembros del equipo |
| Ejecutados en el entorno equivocado | Comprobaciones de entorno; indicadores visuales (indicador del *prompt*, colores) |

### 4.2. Ensayos de recuperación

| Ensayo | Frecuencia orientativa | Qué demuestra |
| --- | --- | --- |
| Restauración de una base completa en un entorno aislado | Trimestral | Que las copias sirven y cuánto se tarda (RTO real) |
| Recuperación a un punto en el tiempo | Semestral | Que el archivado de WAL/*redo* está completo |
| Conmutación planificada al *standby*/réplica | Semestral | Que la alta disponibilidad funciona y las aplicaciones reconectan |
| Recuperación ante desastres en el sitio alternativo | Anual | Que el plan de continuidad es ejecutable |
| Restauración de una tabla o de datos concretos | Según necesidad | Rapidez ante errores humanos |

Cada ensayo se documenta con tiempos reales, problemas encontrados y correcciones al procedimiento.

---

## 5. Conceptos técnicos importantes

### 5.1. Indicadores de la operación

| Indicador | Significado |
| --- | --- |
| Disponibilidad frente al objetivo | Cumplimiento del nivel de servicio |
| **MTTD** (tiempo medio de detección) | Calidad del monitoreo |
| **MTTR** (tiempo medio de recuperación) | Calidad de procedimientos y preparación |
| Cambios con incidencia (*change failure rate*) | Calidad de la gestión de cambios |
| Incidentes repetidos | Eficacia de la gestión de problemas |
| Porcentaje de sistemas en la versión/parche de la política | Higiene de parcheo |
| Último ensayo de restauración por sistema | Preparación real |
| Procedimientos revisados en el último año | Vigencia de la documentación |

### 5.2. Traspasos

| Situación | Práctica |
| --- | --- |
| Cambio de turno de guardia | Resumen escrito: incidentes abiertos, cambios en curso, riesgos, tareas pendientes |
| Fin de un incidente largo | Estado, acciones pendientes y responsable |
| Rotación o salida de personas | Documentación de los sistemas a su cargo; sesiones de traspaso; ejecución supervisada de procedimientos |
| Entrada en operación de un sistema nuevo | Lista de comprobación de "listo para producción": monitoreo, copias, procedimientos, documentación, accesos |

### 5.3. Lista de comprobación "listo para producción"

| Área | Comprobación |
| --- | --- |
| Configuración | Parámetros revisados y documentados; SO preparado |
| Seguridad | Accesos mínimos, autenticación fuerte, TLS, auditoría activa, *benchmark* revisado |
| Copias | Configuradas, verificadas y con una restauración probada |
| Alta disponibilidad | Réplica/*standby* operativa y conmutación probada |
| Monitoreo | Métricas, alertas y responsables configurados |
| Mantenimiento | Tareas programadas (autovacuum ajustado / tareas automáticas y ventanas) |
| Documentación | Inventario, arquitectura, procedimientos específicos |
| Capacidad | Previsión de crecimiento y margen |
| Licencias (Oracle) | Opciones y paquetes revisados |

---

## 6. Ejemplos ilustrativos

### 6.1. Procedimiento: reinicio controlado de PostgreSQL para aplicar un parámetro estático

```text
PROC-PG-007  Reinicio controlado de PostgreSQL                v3 · propietario: equipo DBA · revisado 2026-11
Alcance:      clústeres PostgreSQL 16–18 gestionados por systemd (no aplica a clústeres con Patroni: ver PROC-PG-021)
Requisitos:   cambio aprobado; ventana; acceso sudo al servidor
Impacto:      interrupción de 10–60 s; las sesiones se cortan

1. Verificar el servidor y el rol
   $ hostname ; psql -XAtc "SELECT current_setting('cluster_name'), pg_is_in_recovery()"
   Esperado: nombre del servidor del cambio y 'f' (primario). Si no coincide: ABORTAR.
2. Verificar que la configuración es válida y que el cambio requiere reinicio
   $ psql -XAtc "SELECT name, setting, pending_restart FROM pg_settings WHERE pending_restart"
   $ psql -XAtc "SELECT * FROM pg_file_settings WHERE error IS NOT NULL"
   Esperado: el parámetro previsto con pending_restart = t; ningún error. Si hay errores: corregir y repetir.
3. Comprobar actividad y réplicas
   $ psql -XAtc "SELECT count(*) FROM pg_stat_activity WHERE state <> 'idle' AND backend_type = 'client backend'"
   $ psql -XAtc "SELECT application_name, replay_lag FROM pg_stat_replication"
   Esperado: actividad baja; réplicas con retraso < 10 s.
4. Checkpoint previo (acorta la parada)
   $ psql -XAtc "CHECKPOINT"
5. Reinicio
   $ sudo systemctl restart postgresql-17
6. Verificación
   $ pg_isready ; psql -XAtc "SELECT pg_postmaster_start_time(), current_setting('<parámetro>')"
   $ psql -XAtc "SELECT application_name, state FROM pg_stat_replication"
   Esperado: aceptando conexiones; nuevo valor; réplicas en 'streaming'.
Vuelta atrás: restaurar el valor anterior (ALTER SYSTEM RESET o archivo de configuración versionado) y repetir 4–6.
Registro:     hora de inicio y fin, resultado, número de cambio.
```

### 6.2. Procedimiento: ampliación de un tablespace en Oracle (cambio estándar)

```text
PROC-ORA-012  Ampliación de tablespace                         v4 · cambio estándar preaprobado
1. Confirmar la alerta y la causa (crecimiento normal frente a anomalía)
   SQL> SELECT tablespace_name, used_percent FROM dba_tablespace_usage_metrics WHERE tablespace_name = :ts;
   SQL> -- segmentos que más han crecido (historial propio o DBA_HIST_SEG_STAT si hay licencia)
   Si el crecimiento es anómalo: abrir incidente, NO ampliar sin análisis.
2. Comprobar espacio en ASM / sistema de archivos
   SQL> SELECT name, usable_file_mb FROM v$asm_diskgroup;
   Esperado: espacio suficiente para la ampliación con margen del 20 %.
3. Comprobar la standby (si existe): espacio y STANDBY_FILE_MANAGEMENT = AUTO
4. Ampliar según el tipo
   SQL> ALTER TABLESPACE :ts ADD DATAFILE SIZE 32G AUTOEXTEND ON NEXT 1G MAXSIZE 32767M;    -- smallfile
   SQL> ALTER TABLESPACE :ts RESIZE <nuevo tamaño>;                                         -- bigfile
5. Verificar
   SQL> SELECT used_percent FROM dba_tablespace_usage_metrics WHERE tablespace_name = :ts;
   Standby: comprobar en el registro de alertas que el archivo se creó y la aplicación continúa.
Registro: tamaño anterior y nuevo, motivo, número de cambio.
```

### 6.3. Registro de cambio (plantilla)

```text
Cambio:        CHG-5402 (normal)                Sistemas: pg-erp-prod-01/02 (PostgreSQL 17)
Descripción:   aumentar max_wal_size de 4GB a 16GB (checkpoints solicitados frecuentes)
Justificación: informe pgBadger semanal; 'checkpoints are occurring too frequently'
Riesgo:        bajo; parámetro de recarga (sin reinicio); más espacio en pg_wal (hay 300 GB libres)
Plan:          ALTER SYSTEM + pg_reload_conf() en primario y réplicas; verificar en pg_settings
Vuelta atrás:  ALTER SYSTEM RESET max_wal_size + recarga
Pruebas:       aplicado en preproducción el 2026-12-01 sin incidencias
Ventana:       2026-12-15 10:00 (sin interrupción)    Aprobado por: responsable de plataforma
Cierre:        aplicado 10:04; num_requested estable en las 48 h siguientes
```

### 6.4. Resumen de traspaso de guardia

```text
Guardia saliente → entrante · 2026-12-11 08:00
Incidentes abiertos:  INC-8812 (S3) réplica pg-crm-02 con retraso intermitente; vigilando; siguiente revisión 12:00
Cambios en curso:     CHG-5401 REINDEX CONCURRENTLY de 3 índices en erp (ventana hoy 22:00), procedimiento PROC-PG-015
Riesgos:              FRA de ORAFIN al 78 % (copia de archivados de las 06:00 falló, reintentada OK a las 07:10)
Pendiente:            confirmar con el equipo de aplicaciones la rotación de la contraseña de app_batch (caduca el 2026-12-18)
```

### 6.5. Análisis posterior (extracto)

```text
INC-8790 · S1 · ERP sin servicio 47 min (2026-12-03 10:12–10:59)
Causa raíz:          el volumen de pg_wal se llenó: el archivado fallaba desde hacía 3 días (credencial del almacenamiento de
                     copias caducada) y la alerta de archivado no estaba configurada en este clúster
Factores:            clúster dado de alta sin la lista "listo para producción"; credencial sin vigilancia de caducidad
Qué funcionó:        procedimiento PROC-PG-031 (pg_wal lleno) aplicado en 12 min tras el diagnóstico
Acciones:            alerta de archivado en todos los clústeres (DBA, 2026-12-05) ✔; inventario de credenciales con caducidad
                     (plataforma, 2026-12-20); revisión de altas recientes con la lista de comprobación (DBA, 2026-12-15)
```

---

## 7. Enfoque profesional DBA

- **Documentar** los sistemas (inventario, arquitectura, configuración de referencia, objetivos de servicio, contactos) y mantener la documentación viva.
- **Escribir procedimientos** completos y verificables, con comprobación del entorno, resultados esperados, puntos de decisión y vuelta atrás.
- **Gestionar los cambios** según su tipo, con registro y verificación.
- **Gestionar incidentes y problemas** con roles, comunicación, escalado y análisis posterior sin culpables.
- **Ensayar** las recuperaciones y conmutaciones de forma periódica.
- **Automatizar** con *scripts* versionados, revisados e idempotentes, y **custodiar** las credenciales.
- **Cuidar los traspasos** de guardia y de conocimiento.
- **Medir** la operación con indicadores y mejorar continuamente.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Procedimientos "en la cabeza" de una persona | Dependencia y errores | Documentar y rotar la ejecución |
| Procedimientos de recuperación nunca ensayados | Fallo cuando más se necesitan | Ensayos programados |
| Cambios sin registro | Incidencias sin explicación | Gestión de cambios |
| *Scripts* sin comprobación de entorno | Cambios en el sistema equivocado | Comprobaciones al inicio |
| Documentación sin propietario ni fecha | Desactualización | Propietario y revisión |
| Análisis posteriores que buscan culpables | Ocultación de errores | Enfoque sin culpables |
| Acciones preventivas sin seguimiento | Incidentes repetidos | Responsable y fecha |
| Sistemas nuevos sin lista de comprobación | Huecos de monitoreo o copias | "Listo para producción" |
| Credenciales de emergencia sin control | Uso no registrado | Custodia y rotación |

---

## 9. Resumen conceptual

- Los **procedimientos operativos** convierten el conocimiento técnico en una operación **fiable, repetible y auditable**.
- La **documentación operativa** incluye inventario, arquitectura, configuración de referencia, objetivos de servicio (RPO/RTO), copias, contactos y el catálogo de procedimientos, con propietario y revisión.
- Un **procedimiento** tiene propósito, alcance, requisitos, impacto, pasos con resultado esperado, puntos de decisión, **vuelta atrás**, verificación y registro.
- La **gestión de cambios** distingue cambios estándar, normales y de emergencia; la de **incidentes**, severidades, roles, comunicación y escalado; la de **problemas**, causas raíz y análisis posteriores **sin culpables**.
- Los **ensayos** de recuperación y conmutación demuestran que los procedimientos funcionan.
- La **automatización** versionada, la **custodia de credenciales**, los **traspasos** y los **indicadores** (MTTD, MTTR, cambios fallidos) completan una operación madura.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Server Administration](https://www.postgresql.org/docs/17/admin.html)
- [PostgreSQL 17 — Backup and Restore](https://www.postgresql.org/docs/17/backup.html)
- [Oracle Database 19c — Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Google — Site Reliability Engineering: Managing Incidents y Postmortem Culture](https://sre.google/sre-book/table-of-contents/)
