# Examen diario — Semana 52, Día 1: Auditoría de backups

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 52, Día 1: *Auditoría de backups*), `FUNDAMENTALS/S52D1_AUDITORIA_DE_BACKUPS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de evaluación y criterio):**
  - Supervisión, pruebas y auditoría.
  - Política de copias como criterio.
  - Dimensiones, fases y evidencia.
  - Conciliación del inventario y puntos ciegos.
  - Comprobaciones técnicas en ambos motores.
  - Hallazgos, gravedad, indicadores y muestreo.
  - Independencia y revisión de accesos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Pruebas de restauración en detalle → Semana 52, Día 2; pruebas de *failover* → Día 3; *runbooks* → Día 4; lecciones aprendidas → Día 5.
  - Automatización de comprobaciones → Semanas 53 y 54; IAM → Semana 62; seguridad avanzada → Semanas 65 y 72.
  - Herramientas de copia (Semanas 41 y 42), copias externas e inmutabilidad (Semana 51) se dan por conocidos.

---

## Sección teórica

1. ¿Qué pregunta responden la supervisión, las pruebas de restauración y la auditoría?

2. ¿Por qué no se puede auditar sin una política de copias?

3. ¿Por qué se concilian tres listas de bases de datos y no solo dos?

4. ¿Qué hace que una evidencia sea fiable? Da un ejemplo bueno y uno malo.

5. ¿Por qué el catálogo de RMAN no demuestra por sí solo que todas las bases tienen copia?

6. ¿Por qué el auditor no debe revisar los sistemas que administra?

7. ¿Cuándo se usa muestreo y cuándo se revisa el 100 %?

8. ¿Por qué el permiso para restaurar también es un riesgo de seguridad?

9. ¿Qué aporta la auditoría continua y qué no puede sustituir?

---

## Sección práctica

**Ejercicio 1. Conciliar el inventario.**

```text
CMDB:            VENTAS, RRHH, STOCK, WEB
Descubrimiento:  VENTAS, RRHH, WEB, PILOTO
Con copia:       VENTAS, STOCK, WEB (última copia correcta de WEB: hace 15 días)
```

a) Clasifica cada base según su situación.
b) Asigna una gravedad a cada hallazgo y justifícala.
c) ¿Qué preguntarías sobre PILOTO antes de decidir?
d) ¿Puedes borrar sin más las copias de STOCK?
e) Propón un control que evite que vuelva a ocurrir con bases nuevas.

**Ejercicio 2. Obtener evidencias.** Escribe la consulta o el comando:

a) PostgreSQL: antigüedad del último WAL archivado y número de fallos.
b) pgBackRest: estado de las copias y comprobación de su integridad.
c) RMAN: retención configurada, archivos que necesitan copia y operaciones no recuperables.
d) Oracle: modo de archivado, `FORCE LOGGING` y conservación de registros en el control file.
e) ¿Qué demuestra una sola lectura del estado del archivado y qué falta para cubrir todo el año?

**Ejercicio 3. Calcular indicadores.** Hay 40 bases de producción; 38 tienen copia configurada. Se ejecutaron 1.140 copias y 1.117 terminaron bien. De 12 bases críticas, 9 tienen copia externa inmutable.

a) Calcula la cobertura.
b) Calcula el porcentaje de copias correctas. ¿Cumple un objetivo del 99 %?
c) Calcula el porcentaje de bases críticas con copia inmutable.
d) ¿Cuál de los tres resultados atenderías primero y por qué?
e) El responsable dice: «Casi un 98 % es un buen dato». ¿Qué información falta para valorarlo?

**Ejercicio 4. Redactar un hallazgo.** La política exige retención de 35 días. En `pg-crm`, las copias cubren 35 días, pero una regla del almacenamiento borra los WAL a los 14.

a) ¿Cuál es la ventana real de recuperación hasta cualquier punto?
b) ¿Qué gravedad le das?
c) Redacta el hallazgo: criterio, condición, evidencia, riesgo, recomendación, responsable y fecha.
d) El responsable no está de acuerdo. ¿Cómo lo resuelves?
e) ¿Cómo compruebas después que se ha corregido?

**Ejercicio 5. Planificar la auditoría.** Hay 200 bases: 10 críticas, 40 importantes y 150 secundarias. Tienes dos semanas.

a) Enumera las fases.
b) Define qué revisarás en todas y qué por muestreo.
c) Elige la muestra y justifica los casos de riesgo que incluyes.
d) Escribe seis preguntas sobre los accesos al repositorio.
e) Aparece una excepción aprobada, pero caducada hace un año. ¿Qué haces?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Si hoy terminó bien; si se puede restaurar a tiempo; si el conjunto cumple la política con evidencia. |
| T2 | Falta el criterio con el que comparar. |
| T3 | Lo declarado, lo real y lo protegido pueden diferir entre sí. |
| T4 | Verificable, fechada y obtenida directamente; una consulta frente a «siempre funciona». |
| T5 | Las bases no registradas no aparecen. |
| T6 | Pierde objetividad y puede pasar por alto sus propios errores. |
| T7 | Muestreo en pruebas costosas; todo lo automatizable se revisa por completo. |
| T8 | Permite leer todos los datos y extraerlos. |
| T9 | Detección diaria; no sustituye la revisión de gobierno, accesos y pruebas. |
| P1 | a) VENTAS correcta; RRHH sin copia; STOCK con copia, pero no encontrada; WEB desactualizada; PILOTO no registrada ni protegida. b) RRHH crítica; WEB alta; PILOTO según sus datos; STOCK media o baja. c) Propietario, tipo de datos y uso. d) No: confirmar baja, retención legal y propietario. e) Alta obligatoria y conciliación automática. |
| P2 | a) `pg_stat_archiver`. b) `info`, `check` y `verify`. c) `SHOW RETENTION POLICY`, `REPORT NEED BACKUP` y `REPORT UNRECOVERABLE`. d) `V$DATABASE` y `control_file_record_keep_time`. e) Solo el momento; falta el histórico de supervisión. |
| P3 | a) 95 %. b) ≈ 97,98 %: no. c) 75 %. d) Las dos bases sin copia: pueden perderse por completo. e) Qué bases fallaron, si fueron seguidas y si se repitieron con éxito. |
| P4 | a) Unos 14 días. b) Alta: incumple la recuperación prometida. c) Los siete elementos, con datos concretos. d) Revisar juntos la evidencia y registrar la discrepancia. e) Revisar la regla y probar un PITR antiguo, cuando exista WAL suficiente. |
| P5 | a) Planificación, conciliación, revisión, evidencia de recuperación, hallazgos, informe y seguimiento. b) Todas: cobertura, antigüedad y archivado; muestra: restauraciones. c) Las 10 críticas, muestra aleatoria y bases nuevas, migradas o con excepción. d) Quién borra, cambia, restaura, comparte credenciales, las guarda y revisa registros. e) Tratarla como incumplimiento: corregir o aprobar de nuevo con fecha. |
