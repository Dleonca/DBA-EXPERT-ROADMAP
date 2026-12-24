# Examen diario — Semana 71, Día 1: Gestión de cambios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 71, Día 1: *Gestión de cambios*), `FUNDAMENTALS/S71D1_GESTION_DE_CAMBIOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de aplicación y criterio):**
  - Cambios estándar, normales y de emergencia.
  - Riesgo y autorización.
  - Registro, ventanas y congelaciones.
  - Vuelta atrás y criterios de abandono.
  - Cambios de esquema seguros en ambos motores.
  - Patrón expandir/contraer, cambios masivos y métricas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SLA y SLO → Semana 71, Día 2; capacidad → Día 3; costos → Día 4; documentación → Día 5.
  - Auditorías y riesgos → Semana 72.
  - Migraciones críticas, rollback de una migración completa y cutover → Semana 73.
  - Bloqueos, índices, replicación, CI/CD y automatización (Semana 56), migraciones (Semana 64) y gestión de incidentes (Semana 70) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un cambio estándar, uno normal y uno de emergencia?

2. ¿Qué factores miras para decidir el riesgo de un cambio?

3. ¿Por qué no conviene que un comité apruebe todos los cambios?

4. ¿Qué diferencia hay entre volver atrás y corregir hacia delante?

5. ¿Por qué un `ALTER TABLE` instantáneo puede parar una aplicación?

6. ¿Qué consigue `lock_timeout` en ese caso?

7. ¿Para qué sirve el patrón expandir/contraer?

8. ¿Por qué se prueba con un volumen de datos parecido al real?

9. ¿Qué indica un porcentaje alto de cambios de emergencia?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica el tipo de cambio, el riesgo y quién autoriza:

a) Crear un usuario con un rol ya definido
b) Cambiar un parámetro que exige reiniciar la base de pagos
c) Crear un índice durante un incidente grave
d) Añadir la partición mensual prevista
e) Cambiar el tipo de una columna en una tabla de 800 millones de filas

**Ejercicio 2. Hacerlo sin parada.** Escribe la forma segura en PostgreSQL y explica el motivo:

a) Crear un índice en `pedidos (cliente_id)`
b) Añadir una clave ajena de `pedidos` a `clientes`
c) Añadir la columna `canal` a `pedidos`
d) Hacer obligatoria la columna `email` de `clientes`
e) La creación del índice falló a la mitad. ¿Qué queda y qué haces?
f) Nombra la forma en línea de crear un índice y de mover una tabla en Oracle.

**Ejercicio 3. Renombrar una columna.** `clientes.telefono` debe llamarse `telefono_movil`, con la aplicación en marcha.

a) Escribe los pasos en orden.
b) ¿Por qué no sirve un simple cambio de nombre?
c) ¿Cómo copias 60 millones de filas sin dañar las réplicas?
d) ¿Qué paso no tiene vuelta atrás fácil?
e) ¿Cuándo lo ejecutas y qué compruebas antes?

**Ejercicio 4. Redactar el registro.** Se creará un índice de 20 GB en producción. En pruebas tardó 15 minutos y el retraso máximo de la réplica fue de 30 segundos.

a) Escribe motivo, riesgo y elementos afectados.
b) Escribe cuatro comprobaciones previas.
c) Escribe tres comprobaciones posteriores.
d) Escribe la vuelta atrás.
e) Escribe dos criterios de abandono con números.

**Ejercicio 5. Mejorar el proceso.**

a) Un `UPDATE` de 90 millones de filas se hizo en una sola transacción. ¿Qué problemas causa?
b) Un DBA cambió un parámetro a mano y no lo anotó. ¿Cómo lo detectas y lo evitas?
c) Hubo 80 cambios en el mes; 12 causaron incidente o reversión. Calcula la tasa de fallo y propón dos mejoras.
d) Propón tres reglas automáticas para revisar migraciones.
e) Alguien quiere cambiar una tabla el día del cierre contable. ¿Qué respondes?
f) ¿Qué harías para que «ampliar un volumen» pase a ser un cambio estándar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Preautorizado y repetible; evaluado y autorizado; urgente con registro posterior. |
| T2 | Impacto, probabilidad, reversibilidad, bloqueos, dependencias, volumen y momento. |
| T3 | Retrasa, agrupa cambios y no reduce por sí solo los fallos. |
| T4 | Deshacer; arreglar porque deshacer es más arriesgado. |
| T5 | Espera su bloqueo y las sesiones nuevas esperan detrás. |
| T6 | Abandona pronto y evita una cola larga. |
| T7 | Cambiar por pasos compatibles y reversibles. |
| T8 | Con pocos datos no se ven duración, bloqueos ni WAL reales. |
| T9 | Falta de planificación o de calidad. |
| P1 | a) Estándar, bajo, sin aprobación individual. b) Normal, medio o alto, responsable o comité. c) Emergencia, autoridad abreviada. d) Estándar. e) Normal, alto, revisión reforzada. |
| P2 | a) `CREATE INDEX CONCURRENTLY`, sin transacción. b) `NOT VALID` y luego `VALIDATE`. c) `lock_timeout`, columna anulable y reintento. d) `CHECK` no validado, validar y `SET NOT NULL`. e) Índice inválido: borrarlo y repetir. f) `ONLINE` en creación y en `MOVE`. |
| P3 | a) Añadir, escribir en ambas, rellenar, leer la nueva, dejar la antigua y borrar. b) La versión en uso dejaría de funcionar. c) Lotes, pausas, control del retraso y reanudación. d) Eliminar la columna antigua. e) Días después, sin lecturas ni escrituras antiguas. |
| P4 | a) Problema medido, riesgo razonado, base y tabla. b) Réplica, espacio, transacciones largas y backup, por ejemplo. c) Índice válido, plan y latencia. d) `DROP INDEX CONCURRENTLY`. e) Límites medibles de retraso y latencia, mayores que lo visto en pruebas. |
| P5 | a) Bloqueos, bloat o undo y retraso. b) Comparar con el repositorio; aplicar solo con la herramienta. c) 15 %; pruebas, revisión o cambios menores. d) `CONCURRENTLY`, `lock_timeout` y aviso por cambio de tipo. e) Aplazar salvo urgencia justificada. f) Documentar, automatizar, probar y preautorizar con límites. |
