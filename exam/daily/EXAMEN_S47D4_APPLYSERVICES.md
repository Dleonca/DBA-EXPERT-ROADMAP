# Examen diario — Semana 47, Día 4: Apply services

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 47, Día 4: *Apply services*), `FUNDAMENTALS/S47D4_APPLY_SERVICES.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de operación y diagnóstico):**
  - Redo Apply y sus procesos; aplicación en tiempo real.
  - Retraso intencionado y Flashback en la *standby*.
  - Consultas con Active Data Guard.
  - SQL Apply y sus limitaciones.
  - Errores que detienen la aplicación.
  - Actualización con una incremental desde la primaria.
  - Rendimiento, `apply lag` y escrituras perdidas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Switchover* y *failover* → Semana 47, Día 5; Broker y supervisión avanzada del retraso → Semana 48.
  - Aplicación en varias instancias de RAC → Semana 49.
  - Transporte (Semana 47, Día 3) y recuperación (Semana 43) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué se dice que Redo Apply es una recuperación de medios continua?

2. Compara la aplicación en tiempo real y la basada en logs archivados.

3. ¿Qué funciones tienen MRP0, PR00 y los demás PR*nn*?

4. ¿Qué ven las consultas de una *standby* mientras se aplica redo?

5. ¿Qué diferencia hay con PostgreSQL cuando una consulta larga coincide con la aplicación?

6. ¿Qué protege `DELAY` y qué perjudica?

7. ¿Qué limitaciones tiene SQL Apply y cuál es hoy su uso habitual?

8. ¿Qué indica `apply finish time`?

9. ¿Cómo ayuda una *standby* a detectar escrituras perdidas en la primaria?

---

## Sección práctica

**Ejercicio 1. Interpretar el retraso.**

```text
transport lag      +00 00:00:00
apply lag          +00 00:07:42
apply finish time  +00 00:03:15
Average Apply Rate   38904 KB/sec
Maximum Apply Rate   96120 KB/sec
```

La primaria genera picos de 68 MB/s.

a) ¿Hay riesgo de perder datos ahora mismo?
b) ¿Cuánto se alargaría un *failover* por este motivo?
c) ¿Por qué crece el retraso en los picos?
d) ¿Demuestra la tasa máxima que la *standby* puede sostener el pico? Explica.
e) Propón cuatro causas y una comprobación para cada una.

**Ejercicio 2. Calcular la recuperación.** Hay 60 GB pendientes de aplicar. La *standby* aplica 50 MB/s y la primaria genera 20 MB/s. (1 GB = 1.000 MB.)

a) ¿Cuánto tarda en ponerse al día?
b) ¿Y si la primaria genera 50 MB/s?
c) Se producen informes pesados en la *standby* que reducen la aplicación a 30 MB/s. ¿Cuánto tarda?
d) ¿Qué decides sobre los informes?
e) ¿Qué ocurre con el retraso si la *standby* aplica 15 MB/s?

**Ejercicio 3. Usar el retraso.** `ORCL_LIS` tiene `DELAY=120`. A las 10:05 se ejecuta un `DROP TABLE` en la primaria y se descubre a las 11:20.

a) ¿Cuánto margen queda?
b) Escribe la primera orden.
c) Escribe los pasos para obtener la tabla tal como estaba a las 10:04:59.
d) ¿Cómo se lograría lo mismo sin un retraso permanente?
e) Se produce un desastre real y hay que activar `ORCL_LIS`. ¿Qué efecto tiene el retraso y cómo se ignora?

**Ejercicio 4. Resolver paradas.** Indica la causa y escribe la acción principal:

a) `ORA-01274` y archivo `UNNAMED00048`.
b) La *standby* necesita la secuencia 1501, que ya no existe. Versión 19c.
c) Error por falta de espacio al crear un archivo nuevo.
d) `ORA-00752`.
e) En b), un compañero propone reconstruir los 8 TB. ¿Por qué no es la primera opción?

**Ejercicio 5. Dar servicio de consultas.**

a) Escribe los pasos para pasar de montada a `READ ONLY WITH APPLY`. ¿Qué verificas antes?
b) Un informe no puede usar datos con más de 5 segundos de antigüedad. Escribe la solución.
c) La sesión recibe `ORA-03172`. ¿Qué debe hacer la aplicación?
d) Un usuario quiere crear un índice en la *standby* física. Responde y da dos alternativas.
e) Define umbrales de `transport lag` y `apply lag` para una *standby* de alta disponibilidad y para una con retraso de dos horas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Aplica redo a los archivos de datos sin terminar nunca. |
| T2 | Usa los *standby redo logs* al llegar; espera a que se complete el log. |
| T3 | Coordina; lee y reparte el redo; aplican los cambios por bloque. |
| T4 | Un estado consistente en el último SCN de consulta. |
| T5 | Oracle usa undo para la lectura consistente; no cancela por ese conflicto. |
| T6 | Errores lógicos; alarga el cambio de papel. |
| T7 | Tipos y operaciones no admitidos; actualizaciones con poca parada. |
| T8 | Tiempo estimado para aplicar lo ya recibido. |
| T9 | Compara versiones de bloque leídas en la primaria con las suyas. |
| P1 | a) No: todo se ha recibido. b) ≈ 3 min 15 s. c) Aplica menos de lo que se genera. d) No: es un máximo puntual, no una tasa sostenida. e) Disco, CPU, memoria, consultas o carga dispersa, con sus métricas. |
| P2 | a) 60.000 / 30 = 2.000 s ≈ 33 min. b) No se recupera. c) 60.000 / 10 = 6.000 s = 100 min. d) Aplazarlos o llevarlos a otra *standby*. e) Crece 5 MB/s. |
| P3 | a) 45 min, hasta las 12:05. b) `RECOVER MANAGED STANDBY DATABASE CANCEL`. c) Aplicar `UNTIL TIME`, abrir en solo lectura, exportar, montar y reanudar. d) Flashback Database en la *standby*. e) Hay hasta dos horas de redo por aplicar: `NODELAY`. |
| P4 | a) Gestión manual: `CREATE DATAFILE … AS NEW`, `AUTO` y reanudar. b) `RECOVER STANDBY DATABASE FROM SERVICE`. c) Añadir espacio y reanudar. d) Escritura perdida en la primaria: detenerse, analizar y valorar un cambio a la *standby*. e) La incremental solo transfiere lo cambiado. |
| P5 | a) Licencia; cancelar, `OPEN READ ONLY` y reanudar. b) `ALTER SESSION SET standby_max_data_delay = 5`. c) Reintentar o consultar la primaria. d) No es posible: crearlo en la primaria o usar otra réplica con estructura propia. e) Segundos en ambos; transporte de segundos y aplicación de unas dos horas. |
