# Examen diario — Semana 1, Día 1: Rol del DBA

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 1, Día 1), `FUNDAMENTALS/S1D1_ROLDBA.md`.
- **Temas incluidos:** los seis pilares del DBA, los tres planos de administración, áreas de responsabilidad (instalación, seguridad, backup/recuperación, performance tuning, monitoreo, HA/DR, diseño de datos) en su **nivel conceptual/introductorio**, RPO/RTO, tipos de backup (completo/incremental/diferencial), PITR como concepto, y los ejemplos ilustrativos del propio documento (GRANT básico, EXPLAIN conceptual, restricciones básicas).
- **Temas excluidos explícitamente** (pertenecen a semanas/meses posteriores y no se evalúan aquí):
  - Administración real de usuarios, roles y autenticación → Semana 16 (PostgreSQL, Mes 4) y Semana 21 (Oracle, Mes 5).
  - Tuning de consultas, `EXPLAIN ANALYZE` a fondo, CBO → Semana 36-37 (Mes 9).
  - Herramientas concretas de backup (`pg_dump`, RMAN) y PITR operativo → Semanas 40-43 (Mes 10).
  - Replicación, Data Guard, RAC, HA real → Semanas 44-52 (Meses 11-12).
  - Gestión de incidentes, SLA/SLO, auditorías de cumplimiento → Semanas 70-72 (Mes 17).

---

## Sección teórica

1. Según el material, administrar una base de datos implica moverse entre tres "planos" distintos. Nómbralos y, para cada uno, da un ejemplo de un problema de rendimiento que podría originarse allí.

2. Enumera los seis pilares de la responsabilidad del DBA. Elige dos de ellos y describe un escenario donde reforzar uno perjudique al otro (trade-off).

3. Explica la diferencia entre **RPO** y **RTO**. ¿Por qué estas métricas deben acordarse con el negocio y no decidirlas el DBA unilateralmente?

4. Explica la diferencia entre backup **completo**, **incremental** y **diferencial**. ¿Por qué restaurar desde un incremental exige aplicar "la cadena completa" de incrementales, mientras que un diferencial no?

5. ¿Cuál es la diferencia conceptual entre *restore* (restauración) y *recovery* (recuperación), según el documento?

6. El documento afirma: *"un backup que nunca se probó restaurar no es, en la práctica, un backup confiable"*. Relaciona esta afirmación con la distinción entre trabajo **reactivo** y **proactivo** del DBA.

7. Ordena cronológicamente estas etapas del ciclo de vida descrito en el material: *Operación continua*, *Planificación*, *Puesta en operación*, *Provisión e instalación*, *Implementación del modelo de datos*.

---

## Sección práctica

**Ejercicio 1.** Una empresa de retail implementa cifrado en tránsito (TLS) para todas sus conexiones a la base de datos. Tras esto, los reportes nocturnos tardan un 15% más en completarse.
a) ¿Qué pilares de la responsabilidad del DBA se ven afectados, positiva y negativamente, por esta decisión?
b) ¿Es ese 15% de más, por sí solo, un argumento suficiente para desactivar el cifrado? Justifica tu respuesta.

**Ejercicio 2.** Observa el siguiente fragmento (del mismo nivel que los ejemplos ilustrativos del material):

```sql
CREATE ROLE auditoria_lectura;
GRANT CONNECT ON DATABASE finanzas TO auditoria_lectura;
GRANT SELECT ON ALL TABLES IN SCHEMA contabilidad TO auditoria_lectura;

CREATE USER carlos_auditor WITH PASSWORD 'xxxxx';
GRANT auditoria_lectura TO carlos_auditor;
```

a) ¿Qué principio de seguridad descrito en el material se está aplicando aquí?
b) ¿Por qué se otorgan los permisos al rol y no directamente al usuario?
*(No se pide diseñar un esquema de roles completo ni configurar autenticación — eso corresponde a un módulo posterior del plan.)*

**Ejercicio 3.** Una organización define: **RPO = 15 minutos**, **RTO = 2 horas**.
a) Explica en tus propias palabras qué implica cada valor para esa organización.
b) De los tres tipos de backup vistos (completo, incremental, diferencial), ¿cuál(es) serían necesarios como mínimo para poder cumplir un RPO de 15 minutos? Justifica sin especificar comandos de ningún motor (eso se verá en el Mes 10).

**Ejercicio 4.** Clasifica cada tarea según el área de responsabilidad del DBA a la que pertenece (instalación/configuración, seguridad, backup/recuperación, performance tuning, monitoreo/mantenimiento, HA/DR, o diseño de datos):
- Revisar el plan de ejecución de una consulta lenta.
- Configurar un servidor standby.
- Definir las claves foráneas de un nuevo módulo de facturación.
- Ajustar los parámetros de memoria al instalar el motor.
- Registrar quién accedió a una tabla con información de clientes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Menciona infraestructura, motor y plano lógico, con un ejemplo plausible y distinto en cada uno (no solo repetir la definición). |
| T2 | Nombra los 6 pilares correctamente; el trade-off debe mostrar relación causal real entre dos pilares, no una afirmación genérica. |
| T3 | RPO = tolerancia a pérdida de datos (tiempo); RTO = tiempo máximo de inactividad aceptable; justifica por qué son decisiones de negocio, no técnicas. |
| T4 | Incremental = depende del último backup de cualquier tipo (cadena); diferencial = siempre depende del último full. |
| T5 | Restore = recuperar los archivos de backup; recovery = dejar la base en estado consistente aplicando logs pendientes. |
| T6 | Conecta la prueba de restauración con el trabajo proactivo (anticipar antes de que el incidente ocurra), no solo con "hacer backups". |
| T7 | Orden correcto: Planificación → Provisión e instalación → Implementación del modelo de datos → Puesta en operación → Operación continua. |
| P1a | Positivo: seguridad. Negativo: rendimiento. Debe nombrar ambos explícitamente. |
| P1b | No, porque la decisión debe evaluarse contra el requisito de negocio (SLA) y el pilar de seguridad, no solo contra el costo de rendimiento aislado. |
| P2a | Principio de mínimo privilegio. |
| P2b | Facilita auditar/modificar permisos a escala sin repetir lógica usuario por usuario. |
| P3a | RPO 15 min = como máximo 15 minutos de datos perdidos aceptables; RTO 2h = el sistema debe volver a operar en máximo 2 horas. |
| P3b | Un RPO de 15 minutos exige backups incrementales (o un mecanismo continuo tipo PITR/logs), porque un full o diferencial diario no lo cumple por sí solo. |
| P4 | Debe asignar correctamente cada tarea a su área (ej.: plan de ejecución → performance tuning; servidor standby → HA/DR; claves foráneas → diseño de datos; parámetros de memoria al instalar → instalación/configuración; registrar accesos → seguridad). |
