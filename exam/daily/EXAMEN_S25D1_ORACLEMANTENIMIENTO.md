# Examen diario — Semana 25, Día 1: Oracle mantenimiento

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 25, Día 1: *Oracle mantenimiento*), `FUNDAMENTALS/S25D1_MANTENIMIENTO_ORACLE.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de planificación y operación):**
  - Lo que Oracle automatiza (tareas automáticas, AWR, ADR, Scheduler, FRA, *undo*) y qué debe vigilarse.
  - Tareas que requieren al DBA (parcheo, inválidos, auditoría, papelera, registros, espacio, copias, cuentas, certificados).
  - Parcheo recurrente (RU, MRP, fuera del sitio, `datapatch`, *standby-first*, *rolling*).
  - Calendario orientativo; herramientas de comprobación (ORAchk, Health Monitor, RMAN `VALIDATE`).
  - Preparación de una intervención; comparación de objetos inválidos antes y después.
  - Comprobación de salud y umbrales; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Segmentos → Semana 25, Día 2; tablespaces → Día 3; estadísticas → Día 4; tareas automáticas y ventanas → Día 5.
  - Procedimientos operativos y diagnóstico comparado → Semana 26.
  - RMAN y restauración → Semanas 42 y 43; Data Guard → Semanas 47 y 48; RAC → Semana 49.
  - Actualización de versión → Semana 64.

---

## Sección teórica

1. ¿Qué mecanismos de mantenimiento automatiza Oracle? Elige cuatro e indica qué debe vigilar el DBA en cada uno.

2. ¿Qué registros no se purgan solos y qué ocurre si se olvidan?

3. Explica qué es una RU y la función de OPatch y de `datapatch`. ¿Qué queda incompleto si se olvida `datapatch`?

4. ¿Qué ventajas tiene el parcheo fuera del sitio frente al parcheo en el sitio?

5. ¿En qué orden se parchea una configuración con Data Guard y dónde se ejecuta `datapatch`?

6. ¿Por qué hay que guardar la lista de objetos inválidos antes de una intervención, si siempre hay alguno?

7. Compara ORAchk, Health Monitor y `RMAN VALIDATE`: qué comprueba cada uno.

8. ¿Por qué debe revisarse periódicamente `DBA_FEATURE_USAGE_STATISTICS`?

9. ¿Qué tareas de mantenimiento son imprescindibles en PostgreSQL y no existen en Oracle, y viceversa?

---

## Sección práctica

**Ejercicio 1. Calendario.** Asigna una frecuencia a cada tarea y justifícala:

a) Revisar el registro de alertas y la copia del día.
b) Validar la base y las copias con RMAN.
c) Aplicar la RU.
d) Recoger estadísticas de objetos fijos.
e) Purgar la auditoría.
f) Revisar cuentas de servicio próximas a caducar.
g) Prueba de restauración.

**Ejercicio 2. Preparar una RU.** Hay que aplicar la RU a una base 19c con una *standby* física.

a) Enumera los pasos de preparación antes de la ventana.
b) Describe la secuencia de parcheo con *standby-first*.
c) ¿Qué verificarías al terminar?
d) Aparecen 14 objetos inválidos que no estaban antes. ¿Qué haces?
e) `opatch lspatches` muestra la RU, pero `DBA_REGISTRY_SQLPATCH` no. Interpreta y corrige.
f) ¿Cuál sería la vuelta atrás si se usó un *home* nuevo?

**Ejercicio 3. Comprobación de salud.** Interpreta cada resultado e indica acción y prioridad:

a) La FRA está al 94 % y el espacio reclamable es del 40 %.
b) La FRA está al 94 % y el espacio reclamable es del 1 %.
c) `DBA_REGISTRY` muestra un componente `INVALID`.
d) `V$DATABASE_BLOCK_CORRUPTION` devuelve dos filas.
e) `V$RESOURCE_LIMIT` indica un máximo alcanzado del 97 % de `PROCESSES`.
f) La cuenta `APP_USER` caduca en 9 días.
g) La última RU aplicada tiene cinco trimestres.

**Ejercicio 4. Espacio olvidado.** Un servidor se queda sin espacio en `/u01`, donde están los *homes* y el diagnóstico.

a) ¿Qué elementos revisarías y dónde están?
b) ¿Cuáles tienen purga automática y cuáles no?
c) ¿Cómo liberarías espacio de forma segura en cada uno?
d) ¿Qué prevendría que se repita?

**Ejercicio 5. Programa de mantenimiento.** Analiza:

a) Propón diez indicadores para un informe diario de salud.
b) ¿Qué información dejarías registrada en cada intervención?
c) ¿Cómo limitarías el impacto de una operación de mantenimiento en horario de uso?
d) Compara el parcheo y los repositorios que hay que purgar en Oracle y en PostgreSQL.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | P. ej.: tareas automáticas (que terminen en su ventana), AWR (espacio en `SYSAUX`), ADR (espacio de diagnóstico), FRA (que la política permita liberar), *undo* (`ORA-01555`/`30036`), historial de estadísticas. |
| T2 | El texto del registro de alertas, `listener.log` y los archivos de `adump`; además, auditoría y papelera. Llenan el sistema de archivos o los tablespaces. |
| T3 | Parche trimestral acumulativo; OPatch actualiza los binarios; `datapatch`, el SQL de la base y de cada PDB. Sin él, binarios y diccionario quedan en niveles distintos. |
| T4 | Menor parada (el *home* se prepara antes) y vuelta atrás sencilla regresando al *home* anterior. |
| T5 | *Standby* primero → conmutar → antiguo primario; `datapatch` solo en el primario, cuando ambos *homes* están parcheados (el *redo* lo propaga). |
| T6 | Para distinguir los que ya lo estaban de los que ha invalidado la intervención. |
| T7 | Buenas prácticas, parches y riesgos conocidos; diccionario, bloques, *redo* y *undo*; integridad física y lógica de archivos y copias. |
| T8 | Registra funcionalidades usadas, algunas con licencia adicional: detecta usos accidentales. |
| T9 | PostgreSQL: `VACUUM`, XID/MultiXact. Oracle: `datapatch`, inválidos, purgas de AWR/auditoría/ADR/papelera, revisión de licencias. |
| P1 | a) Diaria. b) Mensual (copias, semanal o mensual). c) Trimestral tras pruebas. d) Tras el parche o cambios, con carga representativa. e) Mensual (o diaria automatizada) tras archivar. f) Semanal. g) Trimestral. |
| P2 | a) Prueba en no producción, estimación, copia válida, espacio, Data Guard sincronizado, lista de inválidos, OPatch actualizado, vuelta atrás definida. b) Parchear la *standby*, conmutar, parchear el antiguo primario, `datapatch` en el primario. c) `opatch lspatches`, `DBA_REGISTRY_SQLPATCH`, componentes `VALID`, inválidos comparados, servicios, Data Guard. d) `utlrp.sql` y analizar `DBA_ERRORS` de los que queden. e) Falta `datapatch`: ejecutarlo. f) Volver al *home* anterior (y revertir el SQL con `datapatch`). |
| P3 | a) Baja/media: Oracle puede liberar; vigilar. b) Alta: riesgo de parada del archivado; copiar y borrar archivados o ampliar. c) Alta: recompilar e investigar. d) Crítica: identificar los objetos y recuperar los bloques. e) Alta: investigar conexiones y ampliar con reinicio planificado. f) Alta: cambiar la contraseña de forma controlada y revisar el perfil. g) Alta: fuera de política; planificar. |
| P4 | a) *Homes* y parches antiguos, ADR (trazas e incidentes), registros de alertas y del *listener*, `adump`. b) Automática: trazas e incidentes del ADR; no: textos del registro, *listener*, `adump`, *homes*. c) `adrci purge`, rotación, `DBMS_AUDIT_MGMT`, `opatch util deleteinactivepatches` y retirar *homes* sin uso. d) Trabajos programados y alertas de espacio. |
| P5 | a) Registro de alertas, tablespaces, FRA, copias, inválidos, componentes, trabajos fallidos, corrupción, límites, Data Guard, cuentas. b) Qué, cuándo, quién, resultado y número de cambio. c) Operaciones en línea, `DDL_LOCK_TIMEOUT`, Resource Manager, por partes. d) RU + `datapatch` + inválidos frente a binarios; AWR, auditoría, ADR, papelera… frente a registros y `cron.job_run_details`. |
