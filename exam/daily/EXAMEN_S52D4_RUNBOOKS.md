# Examen diario — Semana 52, Día 4: Runbooks

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 52, Día 4: *Runbooks*), `FUNDAMENTALS/S52D4_RUNBOOKS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de redacción y evaluación):**
  - Plan, *playbook*, *runbook* y procedimiento estándar.
  - Estructura y principios de redacción.
  - Puntos de decisión, salvaguardas y vuelta atrás.
  - Ciclo de vida, almacenamiento y obsolescencia.
  - Relación con las alertas.
  - Niveles de automatización y métricas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lecciones aprendidas → Semana 52, Día 5.
  - Escritura de scripts en Bash y Python → Semanas 53 y 54; Git → Semana 55; Ansible → Semana 56.
  - Alertas con Prometheus → Semana 60.
  - Archivado, FRA, PITR y conmutaciones (Semanas 41 a 50) se dan por conocidos.

---

## Sección teórica

1. Diferencia plan, *playbook* y *runbook* con un mismo ejemplo.

2. ¿Por qué cada paso debe indicar el lugar y el resultado esperado?

3. ¿Por qué la persona que prueba el documento no debe ser su autora?

4. ¿Qué debe hacer el operador si un paso da un resultado inesperado?

5. ¿Por qué no se escriben contraseñas en un *runbook*? ¿Qué se pone en su lugar?

6. Explica los niveles de automatización del 0 al 3.

7. ¿Qué decisiones no automatizarías y por qué?

8. ¿Qué señales indican que un documento está obsoleto?

9. ¿Qué problema crea una alerta sin *runbook*?

---

## Sección práctica

**Ejercicio 1. Corregir un documento.**

```text
Título: Arreglar WAL
1. Entrar al servidor de siempre.
2. Ver si el disco está lleno.
3. Borrar los archivos viejos de pg_wal.
4. Reiniciar si hace falta y comprobar que todo va bien.
Contraseña de postgres: ********
```

a) Encuentra siete defectos.
b) ¿Cuál es el más peligroso y por qué?
c) Reescribe el procedimiento en seis pasos, con comandos y resultados esperados.
d) Añade un punto de decisión con un criterio numérico.
e) Añade el criterio de escalado.

**Ejercicio 2. Escribir el caso de Oracle.** La alerta dice que la FRA está al 97 %.

a) Escribe la sección «Cuándo usarlo» y la de impacto.
b) Escribe las consultas de diagnóstico.
c) Escribe la decisión: hay espacio recuperable, hay logs sin copia o ninguna de las dos.
d) Da la acción segura para cada caso.
e) Escribe la verificación final y las tareas posteriores.

**Ejercicio 3. Añadir salvaguardas.** Propón una para cada riesgo:

a) Ejecutar la promoción en el servidor equivocado, en ambos motores.
b) Restaurar encima de producción.
c) Promover un segundo primario.
d) Abrir con `RESETLOGS` sin autorización.
e) Usar `pg_resetwal` como solución rápida.

**Ejercicio 4. Revisar un script.** Un script de activación del sitio secundario muestra el estado, pide el número de incidente, funciona en modo simulación por defecto y registra la acción.

a) Explica qué riesgo reduce cada característica.
b) ¿Qué nivel de automatización tiene?
c) ¿Qué comprobaciones añadirías antes de promover? Da tres.
d) El script falla a mitad. ¿Qué debe permitir el diseño?
e) ¿Dónde guardarías el script y el documento para poder usarlos si cae el sitio principal?

**Ejercicio 5. Gestionar el catálogo.**

```text
Alertas definidas: 50     Con runbook: 41
Runbooks: 60              Probados en los últimos 6 meses: 45
RB-PG-05: tiempo esperado 40 min; últimas ejecuciones: 58, 62 y 60 min
```

a) Calcula la cobertura de alertas y el porcentaje de documentos probados.
b) ¿Qué significa el resultado de RB-PG-05? Calcula la media y propón acciones.
c) ¿Cómo eliges qué documento crear primero?
d) Un documento usa `recovery.conf` y `pg_start_backup`. ¿Qué indica y qué haces?
e) Describe el recorrido de un documento, desde su necesidad hasta su automatización.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Estrategia; decisión según situación; pasos concretos. |
| T2 | Evita errores de contexto y permite saber si se puede continuar. |
| T3 | Descubre pasos implícitos y ambigüedades. |
| T4 | Parar, registrar y seguir la decisión prevista o escalar. |
| T5 | Se filtran y caducan; referencia al gestor de secretos. |
| T6 | Manual, asistido, semiautomático con aprobación y automático. |
| T7 | Aceptar pérdida, elegir el punto o activar el desastre: requieren juicio y autoridad. |
| T8 | Nombres antiguos, sintaxis retirada, sin pruebas o desviaciones no incorporadas. |
| T9 | Obliga a improvisar. |
| P1 | a) Título vago, sin contexto, lugar, causa, comandos, resultados, escalado y con contraseña. b) Borrar `pg_wal`: puede impedir el arranque y causar pérdida. c) Identificar el nodo, `pg_stat_archiver`, logs, `check`, corregir la causa y verificar. d) Más del 90 % y sin mejora en 15 min: ampliar. e) A quién, cuándo y con qué datos. |
| P2 | a) Alerta u `ORA-00257`; las sesiones pueden bloquearse. b) `V$RECOVERY_FILE_DEST` y `V$RECOVERY_AREA_USAGE`. c) Condiciones claras y excluyentes. d) Eliminar obsoletos con RMAN; copiar logs y borrar la entrada; ampliar si hay disco. e) Destino `VALID`, archivado y standby; buscar la causa y registrar. |
| P3 | a) `hostname`, `pg_is_in_recovery()` y `V$DATABASE`. b) Usar un auxiliar por defecto y exigir confirmación. c) Comprobar el rol de todos y aislar el anterior. d) Registrar el punto y la aprobación. e) Excluirlo del procedimiento normal y exigir copia previa. |
| P4 | a) Contexto erróneo, falta de autorización, ejecución accidental y falta de trazabilidad. b) Nivel 2. c) Primario aislado, retraso aceptable y réplica sana. d) Reanudar o repetir sin daño y conocer el paso alcanzado. e) Control de versiones con copia en el sitio secundario y otra desconectada. |
| P5 | a) 82 % y 75 %. b) 60 min: la estimación no es realista; analizar fases y actualizar. c) Por impacto y frecuencia. d) Es anterior a cambios de versión: actualizar, probar y revisar otros. e) Necesidad, redacción, revisión, prueba, publicación, uso, mejora y automatización. |
