# Actividad práctica — Semana 3, Día 2: Arquitectura de Oracle Database

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S3D2_ORACLE_ARQUITECTURA.md`).

1. **Ubicar cada elemento en su lugar.** Clasifica los siguientes elementos en cuatro grupos: memoria (indicando si pertenece a la SGA o a la PGA), procesos, estructuras físicas y estructuras lógicas. Para cada uno, escribe en una línea su función principal: Database Buffer Cache, Shared Pool, Redo Log Buffer, área de ordenación de una sesión, DBWn, LGWR, CKPT, SMON, PMON, ARCn, control file, online redo log, data file, temp file, data block, extent, segmento, tablespace.

2. **DML paso a paso.** Describe, en una secuencia numerada, qué ocurre en la instancia cuando una sesión ejecuta `UPDATE empleados SET salario = salario * 1.05 WHERE departamento = 30;` y luego `COMMIT`. Indica en qué momento intervienen el undo, el redo, el Database Buffer Cache, LGWR y DBWn. Después explica por qué, tras el `COMMIT`, los data files pueden no contener todavía el nuevo valor y por qué la transacción sigue siendo durable.

3. **Redo frente a undo.** Para cada situación, decide si la resuelve el redo, el undo o ambos, y justifica en una o dos líneas:
   - a) Otra sesión consulta el salario mientras el `UPDATE` anterior aún no se ha confirmado.
   - b) La sesión ejecuta `ROLLBACK` en lugar de `COMMIT`.
   - c) El servidor se apaga de golpe justo después del `COMMIT`.
   - d) La base de datos está en `NOARCHIVELOG` y se pierde un disco con data files: el equipo quiere recuperar los cambios de los últimos tres días.

4. **Arranque y multitenant.** Una CDB con dos PDB no arranca y se queda en estado `MOUNT`. Explica qué estructuras ya se han leído y cuáles no en ese estado, y qué tipo de archivo podría estar causando el problema según la fase de arranque descrita en el material (`NOMOUNT`, `MOUNT`, `OPEN`). Después explica qué componentes comparten las dos PDB por estar en la misma CDB, qué implica eso para la memoria y los procesos, y cómo se conectaría una aplicación a una PDB concreta.
