# Semana 51 · Día 5 — Alta disponibilidad empresarial y recuperación: Disaster recovery tests

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** Pruebas de recuperación ante desastres (DR tests)
> **Motores:** PostgreSQL (16/17/18) y Oracle Database (19c/23ai). Los conceptos son generales; las pruebas técnicas se indican por motor.

---

## 1. Introducción

### 1.1 Definición

Una **prueba de recuperación ante desastres** es un ejercicio **planificado** que verifica, con evidencia, que la organización es capaz de **recuperar** sus sistemas y datos según el **plan de DR** (día 2) y dentro de los **objetivos RPO/RTO** (día 1), utilizando los **backups, réplicas y procedimientos** reales.

### 1.2 Propósito

- **Demostrar** que la recuperación funciona, en lugar de suponerlo.
- **Medir** el RPO y el RTO reales (RPA/RTA) y compararlos con los objetivos.
- **Descubrir** fallos antes del desastre real: backups incompletos, claves inaccesibles, procedimientos obsoletos, dependencias olvidadas, capacidad insuficiente.
- **Entrenar** a las personas y validar roles, comunicación y toma de decisiones.
- **Aportar evidencia** para auditorías, clientes y reguladores.
- **Mejorar** el plan de forma continua.

### 1.3 Importancia y contexto

Esta semana ha cubierto los objetivos (día 1), los planes (día 2), los backups externos (día 3) y la inmutabilidad (día 4); todo ello carece de valor demostrado sin pruebas. La experiencia del sector muestra que muchos planes de DR **fallan en su primera prueba**: no por la tecnología central, sino por detalles (una credencial caducada, una regla de cortafuegos, un DNS con TTL alto, un paso no documentado). La semana 52 cerrará la etapa con auditoría de backups, pruebas de restauración y failover, runbooks y lecciones aprendidas.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de pruebas

| Tipo | Descripción | Impacto | Valor |
|---|---|---|---|
| **Revisión documental** (*checklist review*) | Verificar que el plan, contactos, inventario y runbooks están completos y vigentes | Ninguno | Detecta omisiones obvias |
| **Ejercicio de mesa** (*tabletop*) | El equipo recorre un escenario hablado: quién decide, qué se hace, qué se necesita | Ninguno | Valida roles, decisiones y comunicación |
| **Recorrido técnico** (*walkthrough*) | Se revisan los pasos técnicos con los ejecutores, comprobando accesos y herramientas sin ejecutar cambios | Mínimo | Detecta problemas de acceso y de procedimiento |
| **Prueba de componente** | Restauración de una base de datos, failover de un clúster, recuperación de una tabla, en entornos aislados | Bajo | Mide RTA/RPA técnicos por componente |
| **Simulación** | Se ejecuta el procedimiento completo en un entorno de pruebas o aislado que simula el desastre | Bajo–medio | Valida el plan técnico de extremo a extremo |
| **Prueba en paralelo** | Se activan los sistemas de DR (por ejemplo, la región B) mientras producción sigue funcionando, verificando que podrían asumir la carga | Medio | Valida la capacidad del sitio DR sin interrumpir |
| **Conmutación real** (*full interruption / cutover*) | Se traslada la producción al sitio DR (switchover controlado) y se opera desde allí un tiempo | Alto | La prueba más realista; requiere madurez |

Un programa de pruebas combina varios tipos con distinta frecuencia.

### 2.2 Pruebas de componente y pruebas de extremo a extremo

| Prueba de componente | Prueba de extremo a extremo |
|---|---|
| "¿Se puede restaurar `pg-erp` desde el repositorio externo?" | "¿Puede el ERP completo funcionar desde la región B?" |
| Responsabilidad del DBA | Coordinación de todos los equipos |
| Frecuente (mensual, incluso automática) | Menos frecuente (semestral, anual) |
| Mide RTA técnico | Mide RTA del servicio, incluidas decisiones y dependencias |

Ambas son necesarias: las de componente aseguran que cada pieza funciona; las de extremo a extremo, que funcionan **juntas**.

### 2.3 Escenarios a probar (bases de datos)

| Escenario | Prueba técnica |
|---|---|
| Caída del primario | Failover automático (Patroni, Data Guard FSFO), medición de RTA y RPA |
| Pérdida del sitio | Promoción del standby cluster / failover a la standby remota; redirección |
| Error lógico | PITR en servidor auxiliar / Flashback / `RECOVER TABLE`; extracción y reintroducción |
| Corrupción | Block media recovery (Oracle), restauración de un datafile, reconstrucción de réplicas |
| Pérdida de todas las réplicas y del sitio | Restauración completa desde el repositorio externo |
| **Ransomware** | Restauración desde backups **inmutables** en un **entorno limpio**, sin acceso a las credenciales de producción, con verificación del contenido |
| Pérdida de claves o configuraciones | Restauración usando las claves custodiadas (keystore TDE, clave del repositorio) y la documentación |
| Pérdida de personal clave | Ejecución del runbook por alguien que no lo escribió |

### 2.4 Criterios de éxito

Antes de la prueba se definen criterios **medibles**:

- RTA ≤ RTO del escenario.
- RPA ≤ RPO del escenario.
- Integridad de los datos verificada (comprobaciones técnicas y funcionales).
- Procedimiento ejecutado sin pasos no documentados (o, si los hubo, registrados como hallazgos).
- Comunicación y escalado según el plan.
- Vuelta a la situación normal sin incidencias.

---

## 3. Arquitectura: programa de pruebas

### 3.1 Calendario orientativo

| Prueba | Frecuencia orientativa |
|---|---|
| Verificación automática de backups (integridad, continuidad de WAL/redo) | Diaria |
| Restauración automática de una base de datos en entorno aislado (rotando sistemas) | Semanal/mensual |
| PITR de prueba (recuperación de una tabla) | Mensual/trimestral |
| Switchover planificado en el sitio principal | Mensual/trimestral |
| Failover provocado (prueba de caos) en preproducción | Trimestral |
| Ejercicio de mesa de desastre del sitio y de ransomware | Semestral |
| Simulación de DR de extremo a extremo | Semestral/anual |
| Conmutación real al sitio DR | Anual (según madurez y criticidad) |
| Restauración desde copia inmutable/fuera de línea en entorno limpio | Anual (como mínimo) |

Los requisitos normativos de algunos sectores pueden imponer frecuencias y tipos de prueba (por ejemplo, programas de pruebas de resiliencia operativa digital en el sector financiero europeo).

### 3.2 Roles en una prueba

| Rol | Responsabilidad |
|---|---|
| **Responsable de la prueba** | Planificación, aprobación, coordinación, informe |
| **Ejecutores** | DBA, sistemas, redes, aplicaciones |
| **Observadores / cronometradores** | Registro de tiempos y hallazgos |
| **Responsables de negocio** | Validación funcional, aceptación de resultados |
| **Seguridad** | En escenarios de ransomware y en el uso de credenciales de emergencia |
| **Equipo de vuelta atrás** | Preparado para restaurar la situación normal si la prueba falla |

### 3.3 Entornos

| Entorno | Uso |
|---|---|
| **Aislado** (red separada, sin conexión con producción) | Restauraciones, PITR, ransomware: sin riesgo de interferir con producción |
| **Preproducción** idéntica | Pruebas de failover y caos |
| **Sitio DR real** | Simulaciones y conmutaciones |
| **Producción** | Switchovers y conmutaciones controladas |

Los entornos aislados deben impedir efectos secundarios: archivado hacia el repositorio de producción, suscripciones lógicas, trabajos programados, envío de correos o integraciones (S41D4).

---

## 4. Funcionamiento interno: ciclo de una prueba

### 4.1 Fases

```text
1. PLANIFICACIÓN
   · Objetivo, escenario, alcance, tipo de prueba.
   · Criterios de éxito (RTO/RPO, verificaciones).
   · Riesgos, plan de vuelta atrás, ventana, comunicación, aprobación.
   · Preparación: entornos, accesos, cronometraje, plantillas de registro.

2. EJECUCIÓN
   · Inicio declarado; registro de tiempos de cada paso.
   · Ejecución de los runbooks tal como están escritos.
   · Registro de desviaciones, pasos no documentados, problemas.

3. VERIFICACIÓN
   · Integridad técnica (arranque, consistencia, amcheck/VALIDATE, recuentos).
   · Validación funcional (responsables de negocio).
   · Medición de RPA (último dato recuperado frente al momento del "desastre").

4. VUELTA A LA NORMALIDAD
   · Failback o desmontaje del entorno de prueba; limpieza segura de datos.

5. ANÁLISIS E INFORME
   · RTA/RPA frente a objetivos; hallazgos clasificados por gravedad.
   · Acciones correctivas con responsable y fecha.
   · Actualización del plan y de los runbooks.

6. SEGUIMIENTO
   · Cierre de acciones; repetición de la prueba si hubo fallos graves.
```

### 4.2 Medición durante la prueba

| Medida | Cómo |
|---|---|
| **RTA** | Hora de inicio del escenario → hora de servicio restablecido (verificado) |
| **RTA por fase** | Detección, decisión, recuperación técnica, redirección, validación |
| **RPA** | Diferencia entre el momento del "desastre" y la última transacción presente tras la recuperación (por ejemplo, con una tabla de latido o marcas de transacciones de prueba) |
| **Integridad** | Comprobaciones definidas (recuentos, sumas de control, `pg_amcheck`, RMAN `VALIDATE`) |
| **Desviaciones** | Pasos no documentados, errores, esperas |

### 4.3 Hallazgos típicos

| Hallazgo | Ejemplo |
|---|---|
| Accesos | Credenciales de emergencia caducadas; MFA vinculado a un dispositivo de una persona ausente |
| Red | Reglas de cortafuegos no replicadas en el sitio DR; DNS con TTL de 24 h |
| Datos | Falta un segmento de WAL/archived log en el repositorio externo; backup sin la última tabla nueva |
| Claves | Keystore TDE o clave del repositorio no disponibles en el DR |
| Capacidad | El sitio DR no soporta la carga real |
| Documentación | Runbook con rutas o nombres antiguos; paso implícito que solo conocía su autor |
| Dependencias | La aplicación depende de un servicio no replicado (almacenamiento de archivos, cola, servicio de identidad) |
| Tiempos | El RTA real duplica el RTO por la fase de decisión o por la restauración desde almacenamiento de archivo |

Cada hallazgo es un éxito de la prueba: se descubrió antes del desastre real.

---

## 5. Conceptos técnicos importantes

### 5.1 Automatización de pruebas de restauración

Las pruebas de componente repetitivas se automatizan para obtener evidencia continua:

- Selección del sistema y del backup a probar (rotando).
- Provisión de un entorno aislado (infraestructura como código).
- Restauración (y PITR a un punto aleatorio dentro de la ventana).
- Verificaciones automáticas (arranque, consistencia, `pg_amcheck`/`VALIDATE`, recuentos frente a referencias).
- Medición de tiempos y generación de un informe.
- Destrucción segura del entorno.

### 5.2 Pruebas de caos

La **ingeniería del caos** introduce fallos de forma controlada (apagar nodos, cortar redes, saturar recursos) para verificar que los mecanismos de alta disponibilidad reaccionan como se espera. Para bases de datos:

- Empezar en preproducción, con hipótesis explícitas ("al aislar el primario, se promueve la réplica síncrona en menos de 60 s y no hay pérdida de datos").
- Limitar el radio de impacto y tener un mecanismo de parada.
- Medir con clientes de prueba (S50D4).
- Avanzar a producción solo con madurez y aprobación.

### 5.3 Pruebas específicas de ransomware

| Aspecto | Qué se verifica |
|---|---|
| Acceso independiente | Que el equipo puede acceder al repositorio inmutable **sin** credenciales del entorno de producción |
| Puntos de recuperación | Que existen backups anteriores a la ventana de infección supuesta |
| Entorno limpio | Que puede construirse un entorno aislado con imágenes verificadas |
| Restauración completa | Base de datos + WAL/redo + claves desde copias protegidas |
| Verificación de contenido | Búsqueda de objetos, usuarios o código sospechoso; comparación con referencias |
| Tiempos | RTA del escenario (normalmente el mayor de todos) |

### 5.4 Evidencia y auditoría

El informe de cada prueba debe contener: fecha, escenario, alcance, participantes, criterios, tiempos medidos, RPA/RTA, resultados de las verificaciones, hallazgos, acciones correctivas y aprobación. Conservado en el tiempo, demuestra la **mejora continua** del programa.

---

## 6. Ejemplos ilustrativos

### 6.1 Plan de prueba (resumen)

```text
PRUEBA DR-2026-04 — Pérdida de la región A (simulación con conmutación real)
Sistemas: ERP (pg-erp, PostgreSQL 17) y Facturación (ORCL, Oracle 19c)
Tipo: conmutación real a la región B durante 48 h, con failback planificado
Ventana: sábado 2026-12-19 06:00–10:00 UTC (conmutación); lunes 06:00 (failback)
Criterios de éxito:
  · RTA ≤ 60 min (servicio ERP y Facturación operativos y validados)
  · RPA = 0 (conmutación planificada: switchover, sin pérdida)
  · Integridad: comprobaciones FN-03 (ERP) y FN-07 (Facturación) superadas
  · Backups operativos en la región B antes de las 12:00
Vuelta atrás: si a las 08:30 no se cumplen los criterios, switchback a la región A (RB-01).
Aprobado por: Dir. Operaciones TI, Dir. Financiero, CISO.
```

**Qué representa:** una prueba con objetivo, alcance, criterios medibles, plan de vuelta atrás y aprobación de los responsables.

### 6.2 Prueba automatizada de restauración (PostgreSQL)

```bash
#!/usr/bin/env bash
# Restauración semanal automatizada desde el repositorio externo con PITR a un punto aleatorio
set -euo pipefail
STANZA=pg-erp
DEST=/restore_test/pg-erp
TARGET=$(date -u -d "-$((RANDOM % 72)) hours" '+%Y-%m-%d %H:%M:%S+00')
inicio=$(date +%s)

pgbackrest --stanza=$STANZA --repo=2 --pg1-path=$DEST --delta \
  --type=time --target="$TARGET" --target-action=promote \
  --archive-mode=off restore                 # el clúster restaurado no archiva

pg_ctl -D $DEST -o "-p 5499 -c listen_addresses=localhost" -w -t 7200 start
psql -p 5499 -d erp -Atc "SELECT now();"
pg_amcheck -p 5499 --all --heapallindexed -j 8
psql -p 5499 -d erp -f /opt/dr_tests/comprobaciones_erp.sql > /var/log/dr_tests/erp_$(date +%F).txt

fin=$(date +%s)
echo "PITR a '$TARGET' completado en $(( (fin - inicio) / 60 )) min" | tee -a /var/log/dr_tests/resumen.log
pg_ctl -D $DEST -m fast stop
rm -rf "$DEST"
```

**Qué representa:** una prueba semanal que verifica la restaurabilidad desde el repositorio externo a un punto aleatorio de las últimas 72 horas, con comprobaciones estructurales y funcionales y medición del tiempo. Se ejecuta en un servidor aislado; el clúster restaurado no archiva (`--archive-mode=off`, opción de pgBackRest) y escucha solo localmente. Opciones según la versión de pgBackRest.

### 6.3 Prueba de restauración en otro host (Oracle)

```text
-- Servidor aislado, sin conectividad con producción ni con el catálogo de producción
RMAN> SET DBID 2847561930;
RMAN> STARTUP NOMOUNT;
RMAN> RUN {
        ALLOCATE CHANNEL c1 DEVICE TYPE SBT PARMS 'SBT_LIBRARY=/u01/app/oracle/lib/libopc.so, SBT_PARMS=(OPC_PFILE=/u01/app/oracle/dbs/opcTEST.ora)';
        RESTORE SPFILE TO PFILE '/tmp/initORCL.ora' FROM AUTOBACKUP;
      }
-- Ajustar el pfile (rutas, memoria, sin destinos de archivado remotos) y reiniciar en NOMOUNT con él
RMAN> RUN {
        ALLOCATE CHANNEL c1 DEVICE TYPE SBT PARMS '...';
        RESTORE CONTROLFILE FROM AUTOBACKUP;
        ALTER DATABASE MOUNT;
        SET NEWNAME FOR DATABASE TO '/u05/oradata/ORCL/%b';
        SET UNTIL TIME "TO_DATE('2026-12-18 23:00:00','YYYY-MM-DD HH24:MI:SS')";
        RESTORE DATABASE;
        SWITCH DATAFILE ALL;
        RECOVER DATABASE;
      }
RMAN> ALTER DATABASE OPEN RESETLOGS;
RMAN> VALIDATE CHECK LOGICAL DATABASE;
```

**Qué representa:** la recuperación completa desde el almacenamiento externo (por ejemplo, el inmutable) en un host independiente, usando solo el DBID, el autobackup y las claves custodiadas (el keystore TDE debe estar disponible si se usa cifrado transparente). Se miden los tiempos de cada fase. En un entorno aislado, esta base de datos de prueba no debe registrarse en el catálogo de producción.

### 6.4 Prueba de failover de Data Guard con FSFO (preproducción)

```text
1. DGMGRL> SHOW FAST_START FAILOVER;      -- "ready"
2. Iniciar cliente de prueba de escritura (marca de tiempo por segundo).
3. En la primaria: SHUTDOWN ABORT (simula caída).
4. Cronometrar: failover automático, servicio por rol en la nueva primaria, reconexión del cliente.
5. Verificar RPA: última marca presente en la nueva primaria frente a la hora del SHUTDOWN ABORT.
6. Arrancar la antigua primaria (STARTUP MOUNT) y verificar el reinstate automático.
7. Registrar tiempos y resultados.
```

**Qué representa:** una prueba de componente del failover automático de Oracle, con medición de RTA, RPA y reinstate.

### 6.5 Informe de resultados (extracto)

```text
PRUEBA DR-2026-04 — Resultados
                                   Objetivo   Medido     Resultado
RTA ERP                            60 min     47 min     OK
RTA Facturación                    60 min     71 min     NO CUMPLE
RPA                                0          0          OK
Integridad (FN-03, FN-07)          100 %      100 %      OK
Backups en región B antes de 12:00 Sí         Sí (11:20) OK

Hallazgos:
 H1 (Alta)  El servicio por rol 'fact_rw' no arrancó en ORCL_LIS: falta en la configuración de
            Oracle Restart del sitio B. +18 min de diagnóstico. Acción: añadir y verificar (DBA, 15/01).
 H2 (Media) TTL del registro DNS db-fact = 3600 s; algunos clientes tardaron en redirigir.
            Acción: TTL 60 s (Redes, 10/01).
 H3 (Baja)  Runbook DR-ORA-02 paso 6 hace referencia a una ruta antigua del wallet.
            Acción: actualizar (DBA, 08/01).
Próxima prueba: repetir el escenario de Facturación tras cerrar H1 y H2 (fecha prevista 2027-02).
```

**Qué representa:** un informe que mide frente a los objetivos, clasifica los hallazgos, asigna acciones y programa la repetición: el ciclo de mejora continua del programa de DR.

---

## 7. Comparación entre motores

| Prueba | PostgreSQL | Oracle |
|---|---|---|
| Verificación de backups sin restaurar | `pgbackrest verify`, `pg_verifybackup` | `RESTORE ... VALIDATE`, `VALIDATE BACKUPSET`, `RESTORE ... PREVIEW` |
| Restauración completa en otro host | pgBackRest/Barman `restore` + recuperación | RMAN con DBID, autobackup, `SET NEWNAME` |
| PITR de prueba | `recovery_target_*` / opciones de la herramienta | `SET UNTIL` + `RESETLOGS`, Flashback, `RECOVER TABLE` |
| Verificación estructural | `pg_amcheck`, `pg_checksums` | `VALIDATE CHECK LOGICAL`, DBVERIFY |
| Failover de prueba | Patroni (switchover, failover provocado) | Data Guard Broker (`SWITCHOVER`, FSFO), snapshot standby para pruebas funcionales |
| DR de extremo a extremo | Promoción del standby cluster + redirección | Failover/switchover a la standby remota + servicios por rol |

---

## 8. Enfoque profesional DBA

- **Mantener un programa de pruebas** con calendario, tipos de prueba y responsables.
- **Automatizar** las pruebas de restauración de componentes y conservar su evidencia.
- **Definir criterios de éxito medibles** antes de cada prueba.
- **Ejecutar los runbooks tal como están escritos**, idealmente por personas distintas de sus autores.
- **Probar todos los escenarios**, incluidos ransomware (desde copias inmutables, en entorno limpio) y pérdida de claves.
- **Aislar** los entornos de prueba para evitar efectos sobre producción.
- **Medir RPA/RTA** y comparar con los objetivos; informar con transparencia.
- **Gestionar los hallazgos** como acciones con responsable y fecha, y repetir las pruebas fallidas.

---

## 9. Consideraciones técnicas

- **Una prueba que no puede fallar** (demasiado simplificada) no aporta información.
- **Las pruebas en producción** requieren aprobación, plan de vuelta atrás y comunicación.
- **Los entornos aislados** deben impedir efectos secundarios (archivado, integraciones, correos).
- **Los datos restaurados en pruebas** son datos reales: protegerlos y eliminarlos de forma segura.
- **Las pruebas consumen recursos** (infraestructura, tiempo de personas, transferencia de datos): presupuestarlas.
- **Los resultados caducan**: cambios de arquitectura, volumen o personal obligan a repetir.

---

## 10. Resumen conceptual

- Las **pruebas de DR** demuestran con evidencia que la recuperación funciona dentro de los **RPO/RTO**.
- Tipos: **revisión documental**, **ejercicio de mesa**, **recorrido técnico**, **prueba de componente**, **simulación**, **prueba en paralelo** y **conmutación real**.
- Se combinan pruebas **de componente** (frecuentes, automatizables) y **de extremo a extremo** (coordinadas, menos frecuentes).
- Ciclo: **planificación → ejecución → verificación → vuelta a la normalidad → análisis e informe → seguimiento**.
- Se miden **RTA y RPA** por fase y se registran **hallazgos** con acciones correctivas.
- Escenarios clave para bases de datos: caída del primario, pérdida del sitio, error lógico, corrupción, restauración desde repositorio externo, **ransomware** y pérdida de claves.
- La **automatización** y la **ingeniería del caos** aportan evidencia continua; los informes sustentan auditorías y la mejora continua.

---

## 11. Referencias y documentación

- [NIST SP 800-84 — Guide to Test, Training, and Exercise Programs for IT Plans and Capabilities](https://csrc.nist.gov/publications/detail/sp/800-84/final)
- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [ISO 22301 — Business continuity management systems](https://www.iso.org/standard/75106.html)
- [Reglamento (UE) 2022/2554 (DORA) — Pruebas de resiliencia operativa digital](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
- [pgBackRest — User Guide (restore, verify)](https://pgbackrest.org/user-guide.html)
- [PostgreSQL — pg_amcheck](https://www.postgresql.org/docs/current/app-pgamcheck.html)
- [Oracle Database Backup and Recovery User's Guide — Validating Backups / Restoring to a New Host](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Data Guard Broker — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
